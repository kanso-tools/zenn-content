---
title: "複数AIの稼働状況を1つの小窓で監視する（常駐ウィジェット開発記 #4）【Python / GTK 4】"
emoji: "⚙"
type: "tech"
topics: ["python", "gtk4", "wayland", "ubuntu", "cli"]
published: true
published_at: "2026-12-27 08:00"
---

## はじめに

裏で動かしているローカルAIエージェントや定期バッチの生存確認をするために、Ubuntu / GNOME Wayland 向けの軽量な常駐ステータスモニタを作っています。

これまで [第1回](https://zenn.dev/kanso/articles/20261223-gtk4-cairo-agent-observer-01) で `status.json` 1枚を読む最小構成と `GSK_RENDERER=cairo` による省メモリ化を、[第2回](https://zenn.dev/kanso/articles/20261224-wayland-xwayland-gtk4-nvidia-02) で Wayland ネイティブ運用の現実解を、[第3回](https://zenn.dev/kanso/articles/20261225-widget-reslim-247-lines-03) で将来拡張を見据えた構造整理を進めました。

ただ、実際にローカル運用を始めると「学習スクリプトと定期バッチとCLIエージェントを同時に回したいのに、監視対象が1つしか見られない」という壁に当たります。かといってウィンドウを複数立ち上げると画面の隅が埋まり、プロセスごとにメモリも増えてしまいます。

今回は、既存の `status.json` 契約と単一ファイル監視の使い勝手を一切壊さずに、**1つの小窓で複数エージェント（複数ファイル指定＋ディレクトリ監視）をまとめて見守れるようにした設計と Wayland 実測結果**をまとめます。

## 既存の契約を変えずに複数監視へ広げる

前回の整理で、ステータス読込関数 `read_status()` とデータモデル `StatusSnapshot` を完全にステートレスな純粋関数へ保っておいたことがそのまま効きました。

書き出し側の `emit_status.py` や JSON スキーマには一切手を入れず、受け取り側（`widget.py`）に次の2点だけを追加しています。

- `--status` オプションを `action="append"` へ拡張し、複数回指定できるようにする（未指定時は従来どおり `./status.example.json`）
- ファイル指定とディレクトリ指定をまとめて解決する純粋関数 `resolve_status_paths()` を追加する

```bash
# 複数ファイルを明示して監視
python3 widget.py \
  --status ./statuses/agent_a.json \
  --status ./statuses/agent_b.json \
  --status ./statuses/batch_c.json

# ディレクトリ内の *.json を自動検出して監視（動的追加・削除にも追従）
python3 widget.py --status ./statuses/
```

`resolve_status_paths()` ではディレクトリ指定時に `sorted(*.json)` でファイル一覧を展開し、隠しファイル（`.` 始まり）や非 JSON ファイルを除外したうえで、初回出現順を保ちながら `Path.resolve()` で重複排除します。ディレクトリが空のときはクラッシュせず待機用のプレースホルダ（`waiting for *.json`）を1行表示します。

```python
def resolve_status_paths(raw_specs=None) -> list[Path]:
    specs = [DEFAULT_STATUS_PATH] if raw_specs is None else ([raw_specs] if isinstance(raw_specs, (str, Path)) else raw_specs)
    resolved: list[Path] = []
    seen: set[Path] = set()
    for raw in specs:
        p = Path(raw).expanduser()
        candidates = (
            sorted(f for f in p.glob("*.json") if f.is_file() and not f.name.startswith("."))
            if p.is_dir()
            else (p,)
        )
        for c in candidates:
            if (key := c.resolve()) not in seen:
                seen.add(key)
                resolved.append(c)
    return resolved
```

## なぜ inotify / watchdog を入れず 1 秒ポーリングにしたか

ディレクトリ監視を実装する際、`watchdog` や Linux の `inotify` を使う案も検討しましたが、あえて既存の **1秒周期ポーリング** を維持しました。理由は実測と運用面の2つです。

- **実測コストが誤差レベル**：キャッシュなしで1,000回連続実行した計測では、1ファイル読込（`read_status()`）が **33.92 ms（0.0339 ms/回）**、3ファイル（`resolve_status_paths()` + 3回の `read_status()`）でも **174.31 ms（0.1743 ms/ティック）** でした。1秒周期に対する CPU 時間比率はおよそ **0.017%** です。
- **アトミック置換との相性と依存ゼロ**：`emit_status.py` は一時ファイル作成＋ `os.replace()` で JSON を更新するため、`inotify` のファイル監視では inode 差し替えに伴う取りこぼし対策が必要になります。1秒ポーリングなら外部ライブラリを増やさず、欠損・破損・追加・削除を同じ経路で安全に扱えます。

## GTK 4 の UI 設計：単一互換と「構成変化時のみ再構築」

UI 側は、既存の1ファイル監視ユーザーにとって見た目が変わらないことを前提に、複数モードのみレイアウトを切り替えています。

- **単一ファイル指定時**：従来どおりの1行ミニバー（状態ドット・メッセージ＋経過時間・Logボタン・終了ボタン）をそのまま維持。
- **複数指定・ディレクトリ指定時**：`Gtk.WindowHandle` 内の縦積み `Gtk.Box` に、上段ヘッダ（`Agents (N)`＋共通 `x` 終了ボタン）、各エージェント行（状態ドット・メッセージ＋メタ情報・Logボタン）、末尾の共通ログ欄（`self.log_label`）を配置。各行の `Log` ボタンをクリックすると、そのエージェントの末尾5行ログ（最大16 KiBシーク読込）を共通欄へ切り替えて表示します。

ディレクトリ監視で気をつけたのは、**毎秒のポーリングで GTK ウィジェットを作り直さないこと**です。

```python
current_paths = resolve_status_paths(spec_paths)
if self._active_paths != current_paths:
    self._rebuild_rows(current_paths)
    if self._log_target not in current_paths:
        self._log_target = None
        self.log_label.set_visible(False)
```

前回ティックの `self._active_paths` と差分が出たとき（ファイルの追加・削除時）だけ `_rebuild_rows()` を呼び、定常時は既存ラベルのテキスト更新だけで済ませています。また、ログを開いていた対象ファイルがディレクトリから消えた場合は `self.log_label` を自動で閉じるようにしました。

TUI バックエンド（`--backend tui` / `--once`）も同様に、解決された全パスを1ティックごとに1行ずつ独立表示します。

## Wayland GTK 4 実測：3並列にしてもメモリ増分は +0.22 MiB

実装後、Ubuntu 26.04.1 LTS / GNOME Wayland 上で `test_widget.py` の単体テストと GTK 4 回帰計測を行いました。

単体テスト（`python3 desk/widget_mvp/test_widget.py`）は既存6ケース＋新規3ケース（複数指定・ディレクトリ展開・重複排除・空ディレクトリ／TUI `--once` の3エージェント独立出力／監視ディレクトリへの `.json` 動的追加・削除）の **9/9 PASS（実行時間 0.009s・stderr 0 bytes）** です。

続いて、`env -u GSK_RENDERER`（コード内の自動 `cairo` 適用・`--exit-after 1.2`）で「1エージェント監視」と「3エージェント同時監視」を各3回連続で計測しました。

| 比較項目 | 1エージェント平均 | 3エージェント平均 | 差分 (3 − 1) |
| --- | ---: | ---: | ---: |
| VmRSS（実測メモリ） | 70.82 MiB | **71.04 MiB** | **+0.22 MiB (+0.31%)** |
| `startup_ms`（起動時間） | 135.4 ms | **133.0 ms** | **-2.4 ms** |
| GTK / PyGI 警告（stderr） | 0件（0 B） | **0件（0 B）** | 0 |

ディレクトリ監視モード（`--status <dir>`）のスモーク計測でも、3ファイル格納時が **71.16 MiB / 133.1 ms**、空ディレクトリ時が **70.86 MiB / 132.8 ms**（いずれも stderr 0 bytes・終了コード 0）でした。

複数ウィンドウを3つ立てれば単純計算で 210 MiB 超になるところを、1プロセスに集約することで 1 エージェント時とほぼ変わらない **約 71 MiB** のまま複数監視できています。

## まとめと次の一手

- ステートレスな `read_status()` と `emit_status.py` の契約を保ったまま、`resolve_status_paths()` と `--status` の複数・ディレクトリ対応で複数エージェント監視を実現できました。
- `inotify` を使わない1秒ポーリング（3件1,000回で 174.31 ms）と、パス差分時のみの行ウィジェット再構築により、Wayland GTK 4 で3並列監視してもメモリ増分は **+0.22 MiB（71.04 MiB）**・警告 0 件に収まりました。

次は、監視中のエージェントが `error` または `stale` へ遷移した瞬間に1回だけデスクトップ通知を出す機能（エッジ検知）を追加し、v1.0 の実用構成へ仕上げていきます。

*検証環境と適用範囲：本記事の計測値は Ubuntu 26.04.1 LTS / Python 3.14.4 / GTK 4.22.4（GNOME Wayland、`env -u GSK_RENDERER` 自動 `cairo`）における自動起動計測（`--exit-after 1.2`）と単体テスト9件の結果です。実画面でのドラッグ・ログ切替操作感や複数監視での長時間常駐推移、別ディストリビューションでの挙動は環境差を含め未確認です。*
