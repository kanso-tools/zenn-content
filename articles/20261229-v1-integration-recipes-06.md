---
title: "cronやスクリプトを1行で監視するレシピ（常駐ウィジェット開発記 #6）【Python / GTK 4】"
emoji: "✨"
type: "tech"
topics: ["python", "gtk4", "wayland", "ubuntu", "cli"]
published: true
published_at: "2026-12-29 08:00"
---

## はじめに

裏で動かしているローカル CLI エージェントや定期バッチ、学習スクリプトの稼働状況を画面の片隅で見守るため、Ubuntu / GNOME Wayland 向けの軽量な常駐ステータスモニタ [local-agent-observer](https://github.com/kanso-tools/local-agent-observer) を作ってきました。

これまで [第1回](https://zenn.dev/kanso/articles/20261223-gtk4-cairo-agent-observer-01) で `status.json` 1 枚を読む最小構成と cairo 描画による省メモリ化、[第2回](https://zenn.dev/kanso/articles/20261224-wayland-xwayland-gtk4-nvidia-02) で Wayland ネイティブ運用の検証、[第3回](https://zenn.dev/kanso/articles/20261225-widget-reslim-247-lines-03) で拡張前の構造整理、[第4回](https://zenn.dev/kanso/articles/20261227-multi-agent-status-observer-04) で複数エージェント同時監視、[第5回](https://zenn.dev/kanso/articles/20261228-edge-alert-notification-05) で異常遷移時の 1 回通知を組み込み、v1.0 の機能がひと通り揃いました。

最終回となる今回は、v1.0 のまとめとして「既存の cron・シェルスクリプト・Python バッチへ最小限の手間で組み込む実用連携レシピ」と、Ubuntu での再現手順・実測ハイライトを整理します。

## 1. 連携ルール

監視される側のスクリプトが守るルールは、次の最小スキーマに沿った JSON ファイルをアトミックに更新することだけです。

```json
{
  "agent_name": "local-batch-worker",
  "state": "running",
  "message": "Step 2/4: indexing markdown notes",
  "updated_at": "2026-12-22T07:45:00+00:00",
  "progress": 50,
  "log_path": "./examples/demo_agent.log"
}
```

- `state`：`idle` / `running` / `waiting` / `error` の 4 状態（`running` / `waiting` のまま既定 60 秒無更新だとウィジェット側で自動的に `stale` 扱いになります）
- `progress`：任意（0〜100 の整数）
- `log_path`：任意（ウィジェットの `Log` ボタン押下時に末尾最大 16 KiB から末尾 5 行を表示）

この書き出しを安全に行うため、標準ライブラリのみで動く付属ツール `emit_status.py` を同梱しています。同一ディレクトリに一時ファイル（`.status_*.tmp`）を作って `fsync` 後に `os.replace()` で差し替えるため、1 秒周期で読むウィジェット側が書き込み途中の壊れた JSON を踏む心配がありません。

主な CLI オプションは次のとおりです。

| オプション | 必須 | 説明 |
| :--- | :---: | :--- |
| `--file` | 任意 | 出力先パス（既定: `./status.json`） |
| `--name` | 任意 | 表示名（既定: `local-agent`） |
| `--state` | 必須 | `idle` / `running` / `waiting` / `error` |
| `--message` | 必須 | 1 行のステータス概要 |
| `--progress` | 任意 | 進捗率（0〜100） |
| `--log` | 任意 | `Log` ボタンで末尾表示するログファイルパス |
| `--updated-at` | 任意 | ISO8601 時刻の上書き（既定: 現在の UTC 時刻） |

## 2. 実用連携レシピ 3 選

### シェルスクリプト / cron のラッパー

既存の cron ジョブやシェルスクリプトを監視対象にする場合、コマンドの前後と `trap` に `emit_status.py` を 1 行ずつ差し込むだけで組み込めます。ディレクトリ単位で監視すれば、ジョブごとに `./statuses/<ジョブ名>.json` へ書き出すだけでウィジェット側が自動検出します。

```bash
#!/usr/bin/env bash
set -euo pipefail

STATUS_FILE="$HOME/statuses/nightly_backup.json"
LOG_FILE="$HOME/logs/nightly_backup.log"
EMIT="python3 $HOME/local-agent-observer/emit_status.py"

on_error() {
  local code=$?
  $EMIT --file "$STATUS_FILE" --name "nightly-backup" \
    --state error --message "failed (exit $code)" --log "$LOG_FILE"
  exit "$code"
}
trap on_error ERR

$EMIT --file "$STATUS_FILE" --name "nightly-backup" \
  --state running --message "Step 1/2: syncing files" --progress 10 --log "$LOG_FILE"

# ここに実際のバッチ処理を記述（出力を LOG_FILE へ追記）
rsync -a "$HOME/work/" "$HOME/backup/" >> "$LOG_FILE" 2>&1

$EMIT --file "$STATUS_FILE" --name "nightly-backup" \
  --state idle --message "completed" --progress 100 --log "$LOG_FILE"
```

処理が途中で失敗すると `trap` が非ゼロ終了コードを拾って `state` を `error` へ切り替えます。逆にプロセスがハングして更新が止まった場合は、`running` のまま既定 60 秒経過した時点でウィジェット側が `stale` として検知し、1 回だけデスクトップ通知を出します。

### Python スクリプトへの直接組み込み

Python の学習スクリプトやデータ処理バッチでは、サブプロセスを起動せずに `emit_status.write_status()` を直接呼ぶ方が簡潔です。

```python
from pathlib import Path
from emit_status import write_status

STATUS_PATH = Path.home() / "statuses" / "embed_job.json"
LOG_PATH = Path.home() / "logs" / "embed_job.log"

def run_job(items: list[str]) -> None:
    try:
        total = max(1, len(items))
        for idx, item in enumerate(items, start=1):
            pct = int(idx * 100 / total)
            write_status(
                STATUS_PATH,
                agent_name="embed-job",
                state="running",
                message=f"processing {idx}/{total}: {item}",
                progress=pct,
                log_path=str(LOG_PATH),
            )
            # 実際の処理
        write_status(
            STATUS_PATH,
            agent_name="embed-job",
            state="idle",
            message=f"done ({len(items)} items)",
            progress=100,
            log_path=str(LOG_PATH),
        )
    except Exception as exc:
        write_status(
            STATUS_PATH,
            agent_name="embed-job",
            state="error",
            message=f"{type(exc).__name__}: {exc}",
            log_path=str(LOG_PATH),
        )
        raise
```

`log_path` を渡しておけば、異常が出たときに画面の隅にある `Log` ボタンを押すだけで該当ログの末尾 5 行をその場で確認できます。

### 複数ジョブ常駐監視と SSH からのワンショット確認

デスクトップ側ではステータス配置ディレクトリを指定して起動するだけです。新しい `*.json` が増減しても 1 秒周期で自動追従し、`error` / `stale` への遷移時だけ `Gio.Notification` で 1 回通知します。

```bash
# デスクトップ常駐（ディレクトリ内の *.json を自動検出・異常遷移時に 1 回通知）
python3 widget.py --status "$HOME/statuses/"

# 長時間無更新になりやすい学習ジョブ向けに stale 判定を 5 分へ延長
python3 widget.py --status "$HOME/statuses/" --stale-seconds 300

# デスクトップ通知を抑止して監視表示のみ使う
python3 widget.py --status "$HOME/statuses/" --no-notify

# SSH 先やヘッドレス環境で現在状態だけ 1 回表示する（TUI スナップショット）
python3 widget.py --status "$HOME/statuses/" --once
```

## 3. Ubuntu でのクイックスタート

Ubuntu Desktop 環境では標準同梱の Python 3 と PyGObject（GTK 4.0）だけで動作するため、追加パッケージの導入は不要です。

```bash
git clone https://github.com/kanso-tools/local-agent-observer.git
cd local-agent-observer

# 1. ヘッドレス単体テスト＆読込ベンチマーク実行
python3 test_widget.py

# 2. サンプル status.json を 1 行で作成
python3 emit_status.py --file ./status.json --name "nightly-job" \
  --state running --message "Step 1/3: sync" --progress 33

# 3. TUI で 1 回確認 → デスクトップウィジェット起動
python3 widget.py --status ./status.json --once
python3 widget.py --status ./status.json --backend auto
```

## 4. v1.0 検証結果まとめ

v1.0 実装時点での主な検証結果（Ubuntu 26.04.1 LTS / Python 3.14.4 / GTK 4.22.4 / GNOME Wayland・`env -u GSK_RENDERER` 自動 cairo）は次のとおりです。

| 検証項目 | 実測結果 |
| :--- | :--- |
| 単体テスト（`test_widget.py`） | 13/13 PASS（0.072s・stderr 0 bytes） |
| 1,000 回連続読込（キャッシュなし） | 1 ファイル 33.73 ms / 3 ファイル 177.34 ms |
| Wayland GTK 4（1 並列・3 回平均） | VmRSS 72.71 MiB / 起動 112.7 ms / 警告 0 件 |
| Wayland GTK 4（3 並列・3 回平均） | VmRSS 73.04 MiB（+0.33 MiB） / 起動 111.1 ms / 警告 0 件 |
| 実遷移 `Gio.Notification` 送出経路 | 既定 3 回（VmRSS 72.76 MiB） / `--no-notify` 0 回（72.84 MiB）・警告 0 件 |

なお、単一監視構成の旧版で行った 30 分連続常駐テストでは VmRSS 71.27 → 71.40 MiB・平均 CPU 0.06% を確認しています。

## おわりに

全 6 回を通して、外部ライブラリを増やさず Ubuntu Desktop 標準の構成だけで「`status.json` に書く → 画面の隅に並べて見る → `error` / `stale` に落ちた瞬間だけ 1 回気づく」という最小の観察ループを v1.0 として一区切りつけました。cron やローカルスクリプトの「今動いているのか、静かに止まっているのか分からない」不安を減らす実用部品として、そのまま手元の環境へ組み込んで使ってみてください。

> 検証環境と適用範囲：本記事の計測値は Ubuntu 26.04.1 LTS / Python 3.14.4 / GTK 4.22.4（GNOME Wayland・`env -u GSK_RENDERER` 自動 cairo）での結果です。物理モニタ上での GNOME 通知トースト目視表示や、複数監視・通知有効構成での 30 分以上の連続常駐計測は本検証の範囲外です。
