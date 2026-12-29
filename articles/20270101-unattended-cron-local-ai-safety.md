---
title: "ローカルAIの空回りと枠枯渇を防ぐ無人運用（cron安全設計レシピ）【Linux / Bash】"
emoji: "⏰"
type: "tech"
topics: ["linux", "cron", "bash", "cli", "aiagent"]
published: true
published_at: "2027-01-01 08:00"
---

## はじめに

ローカルの CLI エージェントを Linux の cron で定期実行し始めると、プロンプトの工夫より先に「運用ガードの欠如」でつまずきます。実際に起こりやすい事故を3つあげておきます。

1. **差分がないのに毎回エージェントが起動する**
2. **長尺タスクや連続実行による定額クォータの枯渇**
3. **完了通知の設計ミスによる空振りノイズや無限ループ**

本記事では、Ubuntu 26.04.1 LTS 上での無人 cron 運用を回すなかで定着した **①ハッシュ比較による 0 トークン SKIP、②二段構えのクォータ停止ガード、③メールによる完了通知** という3つのルールを、汎用 Bash テンプレートと実測値を交えて整理します。

## 1. 差分枠（diff）と定時枠（daily）の二層運用

cron の実行モードを 1 本にまとめると、「変更がなくても死活監視だけは 1 日 1 回走らせたい」という要件と「日中はタスクがない限りトークンを 1 消費もしたくない」という要件が衝突します。そこで、同じラッパースクリプトを引数で 2 モードに分けています。

| モード | 起動タイミング例 | 差分なしの挙動 | 主な役割 |
| :--- | :--- | :--- | :--- |
| diff | 奇数時 15 分（2 時間おき） | 0 トークンで即 SKIP（通知なし） | 新規タスク投入時だけエージェントを実行 |
| daily | 深夜 02:45（1 日 1 回） | 未処理 0 件でも 1 回ヘルスチェック実行 | 環境・同期・残量の定時記録と死活監視 |

crontab 側は次のように 2 行で済みます。

```bash
# 日中の差分バッチ（2時間おき・奇数時15分）
15 9,11,13,15,17,19,21,23 * * * /usr/local/bin/run_agent_batch.sh --mode diff >> "$HOME/logs/agent_batch.log" 2>&1
# 深夜の定時ヘルスチェック（1日1回）
45 2 * * * /usr/local/bin/run_agent_batch.sh --mode daily >> "$HOME/logs/agent_batch.log" 2>&1
```

## 2. 仕組み①：ハッシュ比較による差分なしSKIP

diff モードでは、クラウドストレージ等と同期したタスク指示書（例：`inbox.md`）の SHA-256 先頭 12 桁を計算し、前回正常終了時に保存した `last_inbox_hash` と比較します。一致していれば CLI エージェントを一切起動せず、終了コード 0 で即座に抜けます。

- **多重起動の排他制御**：スクリプト冒頭で `flock -n` を取り、前回のバッチが長引いている間に次の cron 枠が重なっても静かにスキップします。
- **同期コストと空回り削減の実測**：事前 `rclone bisync` の所要時間は変更なし時で約 54.0 秒、更新ありの事後同期でも約 57.3 秒に収まっています。

## 3. 仕組み②：二段構えのクォータ停止ガードと 5 時間枠一時停止

定額制 CLI エージェントを無人運用する場合、「上限 100% まで使い切って個人作業が止まる」事故を防ぐ必要があります。ここでは通常運用の消費上限を **50%** に置き、バッチ開始時の停止ガードを **45%** として説明します。5ptの安全マージンを取る形です。

- **開始時ガード（45%）**：タスク本処理に入る前に CLI の残量チェック（例：`agy usage`）を実行し、週次または 5 時間枠の消費率が 45% 以上（残量 55% 以下）なら本処理へ入らず安全停止します。
- **5 時間枠の一時停止＆自動再開**：重いバッチの途中で 5 時間枠が逼迫した場合は、無理に続行せずリセット時刻まで待機して再開します。5 時間枠は重いバッチが続くと急速に逼迫しやすいため、安全性を確保する上で導入をおすすめします。
- **明示的な上限上書き**：余剰枠を使いたいときだけ、タスク指示書側へ `quota_cap` パラメータを明記して開始時ガードを都度上書きできるようにすると、平時の安全と例外時の柔軟性を両立できます。

## 4. 仕組み③：返信禁止の「片道完了通知」による即時リレー

無人バッチの結果を人間や別側の自動トリガーへ即座に渡したい場合、ポーリングで監視するより「完了直後に 1 通だけ軽量通知メールを送る」方が反応が速く無駄もありません。ただし、安全に回すには 3 つの制約が必須です。

1. **SKIP 経路では送らない**：diff モードで差分なしのSKIP になったときは通知スクリプトを呼ばず、空振り通知をゼロにします。
2. **本文に機密情報やローカル絶対パスを書かない**：件名は固定プレフィックス（例：`[BATCH_DONE] YYYY-MM-DD HH:MM diff_batch`）、本文はステータス（`SUCCESS`）と更新された論理ファイル名程度に留め、成果物本体は同期済みストレージから参照させます。
3. **受信側からの返信を禁止する**：メール受信トリガー側が元のスレッドへ返信すると、同一件名で再発火して無限ループを起こします。「ローカル PC → 完了通知メール → 受信トリガー → ストレージ状態更新のみ」の片道リレーを厳守します。

この構成で実運用した結果、通知メール受信から受信側トリガーの自動起動までの遅延は **約 7〜9 秒**で安定しました。

## 5. 汎用ラッパーテンプレート（Bash）

上記 3 つの仕組みを最小構成でまとめた汎用テンプレートです。CLI コマンド名・同期コマンド・残量取得コマンドを自分の環境に合わせて差し替えればそのまま使えます。

```bash
#!/usr/bin/env bash
set -euo pipefail

MODE="diff"
while [[ $# -gt 0 ]]; do
  case "$1" in
    --mode) MODE="${2:-diff}"; shift 2 ;;
    *) echo "Unknown arg: $1" >&2; exit 2 ;;
  esac
done

WORK_DIR="${WORK_DIR:-$HOME/agent_workspace}"
STATE_DIR="${STATE_DIR:-$HOME/.local/state/agent_batch}"
LOCK_FILE="$STATE_DIR/batch.lock"
HASH_FILE="$STATE_DIR/last_inbox_hash"
INBOX_FILE="$WORK_DIR/inbox.md"
MAX_USAGE_PCT="${MAX_USAGE_PCT:-45}" # 通常上限50%に対する開始時停止ガード

mkdir -p "$STATE_DIR"

# 1. 多重起動防止（前回バッチ実行中なら衝突せず静かに終了）
exec 9>"$LOCK_FILE"
if ! flock -n 9; then
  echo "[$(date -Iseconds)] SKIP: previous batch still running"
  exit 0
fi

# 2. 事前同期（例: rclone bisync 等）
sync_workspace() {
  # 例: rclone bisync "$WORK_DIR" "remote:workspace" --resilient
  :
}
sync_workspace

# 3. 差分なし 0トークン SKIP（diffモードのみ）
CURR_HASH="$(sha256sum "$INBOX_FILE" | cut -c1-12)"
PREV_HASH="$(cat "$HASH_FILE" 2>/dev/null || true)"
if [[ "$MODE" == "diff" && "$CURR_HASH" == "$PREV_HASH" ]]; then
  echo "[$(date -Iseconds)] SKIP: no diff (hash=$CURR_HASH)"
  exit 0
fi

# 4. クォータ開始時停止ガード（消費率 >= 45% で安全停止）
check_quota_guard() {
  # 環境ごとの残量チェックコマンドで消費率(0-100)を取得して判定する
  local used_pct="${CURRENT_USED_PCT:-0}"
  if (( used_pct >= MAX_USAGE_PCT )); then
    echo "[$(date -Iseconds)] HALT: quota guard triggered (${used_pct}% >= ${MAX_USAGE_PCT}%)"
    exit 0
  fi
}
check_quota_guard

# 5. CLIエージェント本処理（タイムアウト付き・ヘッドレス実行）
timeout 1800s your-cli-agent --print "inbox.md の未処理タスクを実行し、結果をレポートへ記録してください"

# 6. 事後同期＆ハッシュ確定
sync_workspace
printf '%s\n' "$CURR_HASH" > "$HASH_FILE"

# 7. 片道完了通知（SKIP経路からは到達しない・返信禁止・本文に機密を書かない）
notify_one_way() {
  local subject="[BATCH_DONE] $(date '+%Y-%m-%d %H:%M') ${MODE}_batch"
  local body="status=SUCCESS mode=${MODE} hash=${CURR_HASH}"
  # 任意のSMTP送信スクリプト等を呼び出す
  printf '%s | %s\n' "$subject" "$body"
}
notify_one_way
```

## まとめ

ローカル CLI エージェントの無人 cron 運用を長期間こわさずに回すコツは、エージェント本体への指示を増やすことではなく、**外側のシェルスクリプトで「空回りしない・枠を食い潰さない・通知がループしない」物理ガードを固めること**です。

- diff（差分起動）と daily（定時ヘルスチェック）を分け、ハッシュ一致時は 0 トークンで即終了する
- flock 多重起動防止と、週次上限／開始時停止ガード＋5 時間枠一時停止で枠枯渇を防ぐ
- 事後同期成功後だけ片道完了通知を送り、SKIP 経路では非送信・受信側返信禁止で無限ループを断つ

### 検証環境と適用範囲

本記事の実測値は Ubuntu 26.04.1 LTS（Kernel 7.0.0-48-generic）・rclone・ローカル CLI エージェント（agy 1.6.4）での単一ホスト環境における運用記録です。複数ホストからの同時書き込み競合やネットワーク障害長期化時の復旧挙動は各環境の同期ツール仕様に依存します。
