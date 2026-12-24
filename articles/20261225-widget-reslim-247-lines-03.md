---
title: "AIで膨らんだコードを7割削った話（常駐ウィジェット開発記 #3）【Python / GTK 4】"
emoji: "✂️"
type: "tech"
topics: ["python", "gtk4", "linux", "refactoring", "ubuntu"]
published: true
published_at: "2026-12-25 08:00"
---

## はじめに

[第1回](https://zenn.dev/kanso/articles/20261223-gtk4-cairo-agent-observer-01)では `status.json` 1枚を画面の隅で監視する極小ウィジェット（[local-agent-observer](https://github.com/kanso-tools/local-agent-observer)）を作り、`GSK_RENDERER=cairo` でメモリを 205 MiB → 71 MiB へ抑えました。[第2回](https://zenn.dev/kanso/articles/20261224-wayland-xwayland-gtk4-nvidia-02)では Wayland での配置方針を検証し、XWayland へ逃げず Wayland ネイティブ維持と決めました。

ところが、開発の途中で AI に小改修を重ねていった結果、極小ウィジェットのはずの本体 `widget.py` がいつの間にか **897行** まで膨らんでいました。

本記事では、この 897 行のコードを **247行（ピーク比 -72.5%）** まで削ぎ落とした手順と、「AIに改修を任せるとどこが勝手に膨らみやすいのか」という実例・実測データをまとめます。

## 1. なぜ897行まで膨らんだのか：行数推移の全体像

まず、4つのフェーズでの `widget.py` の行数推移です。

| フェーズ | `widget.py` 行数 | ピーク比（対 897行） | 主な内容 |
| :--- | ---: | ---: | :--- |
| 初回 MVP | 688 行 | -23.3% | GTK 4 + Tk/pystray + TUI + 内蔵 self-test |
| 4点小改修（ピーク） | 897 行 | 0.0% | `Gtk.WindowHandle` + `cairo` 既定化 + `StatusPoller` 追加 |
| ステップ① 専用化 | 467 行 | -47.9% | Ubuntu/Linux 専用化（`tk`/`pystray` 削除・`test_widget.py` 分離） |
| ステップ② 再スリム化 | 247 行 | -72.5% | `StatusPoller`・計測足場・冗長ガード撤去（12,277 B） |

特徴的なのは、初回 688 行から「4点の小さな改善」を AI に頼んだだけで **+209行（897行）** も増えたことです。実用機能が大きく増えたわけではなく、AI が「念のため」「効率のため」「計測しやすくするため」と善意で足した周辺コードが積み上がった結果でした。

## 2. 削る前に引いた境界線：拡張計画と Non-Goals

コードを短くするとき、闇雲に行数ゴルフをすると後で壊れやすくなります。そこで今回は、削る前に「将来足す可能性がある機能」と「入れないもの（Non-Goals）」をモジュール先頭に明文化しました。

```python
"""Minimalist local-agent observation widget for Ubuntu/Linux (GTK 4 / TUI).

Planned extensions: (1) multi-agent `--status` watching, (2) 1-shot `error`/`stale` notification.
Non-Goals: cross-platform GUI (`tk`/`pystray`), premature stat cache, embedded benchmark harness.
"""
```

- **残す拡張軸（2点のみ）**：`read_status()` を純粋・ステートレスな関数に保ち、複数 `status.json` 監視や状態遷移（`prev_state != effective_state`）の1回通知だけ数行で足せる構造を維持する。
- **Non-Goals（捨てる軸）**：クロスプラットフォーム GUI 分岐、実測根拠のないキャッシュ層、配布本体へのベンチマーク計測オプション。

この線引きを先に置いたことで、「これは将来使うかもしれないから残そう」という迷いを断ち切れました。

## 3. AIが勝手に膨らませがちな3パターンと削減の実例

実際に 897 行 → 247 行へ削る過程で見えた、AI コーディング特有の肥大化パターンは大きく3つありました。

### パターン①：未検証のクロスプラットフォーム分岐（897 → 467行）

初回版では Ubuntu 実機で検証しているにもかかわらず、Windows / macOS 向けの `tkinter` や `pystray` フォールバック、さらに本体内蔵の `--self-test` を抱え込んでいました。

これらをすべて外して Ubuntu/Linux（GTK 4 + TUI）専用と割り切り、テストを `test_widget.py` へ分離しただけで半分近く（467行）まで減りました。別 OS への移植が必要になった読者は、手元の AI に 247 行の単一ファイルを渡して移植させた方が、未検証の分岐を抱え込むよりずっと確実です。

### パターン②：測らずに入れる「早すぎる最適化」（約88行）

467行版に残っていた最大の膨らみが、`StatusPoller` クラス（約88行）です。1秒ごとに約 200 バイトの `status.json` を読む処理に対し、AI が「毎秒パースするのは無駄」と判断して `stat()` の `mtime`/サイズ比較キャッシュ、`dataclasses.replace()` による経過時間再計算、さらにキャッシュヒット数などの計測カウンタ4種を実装していました。

そこでキャッシュを全撤去し、純粋関数 `read_status()` を素直に1,000回連続実行して測ってみた結果がこちらです。

- `read_status()` 1,000回実行：**33.64 ms**（**0.0336 ms/回**）

1秒に1回のポーリングなら、CPU 占有率は **約 0.003%** です。この負荷を削るために 88 行のステートフルなキャッシュ層を抱えるメリットはなく、撤去したことで将来の複数ファイル監視にも伸ばしやすいシンプルな構造に戻りました。ログ読み込みも、パネルを展開しているときだけ末尾 16 KiB をシークする直接呼び出しに統一しています。

### パターン③：本体に居座る計測足場（約38行）と防衛的ボイラープレート（約94行）

検証中に便利だった `get_process_rss_mib()`、`--exit-after`、`--print-metrics`、起動時間計測の分岐がそのまま配布本体に残っていました（約38行）。

これらは本体から完全に削除し、`widget.py` 側は `create_observer_app()` が `Gtk.Application`（`ObserverApp`）を返すだけに変更しました。計測が必要なときは、`test_widget.py --measure-gtk4` 側から `activate` シグナルへ後付けで差し込みます。

```python
# test_widget.py 側から計測用フックだけを差し込む
def measure_gtk4(status_path: Path, *, exit_after: float = 1.2) -> int:
    t0 = time.monotonic()
    app = widget.create_observer_app(status_path.expanduser())
    from gi.repository import GLib  # type: ignore

    state: dict[str, Optional[float]] = {"startup_ms": None}

    def on_timeout() -> bool:
        rss = get_process_rss_mib()
        elapsed_ms = round((time.monotonic() - t0) * 1000.0, 1)
        print(f"METRICS backend=gtk4 rss_mib={rss} startup_ms={state['startup_ms']} elapsed_ms={elapsed_ms}", flush=True)
        app.quit()
        return False

    def on_activated(_app) -> None:
        state["startup_ms"] = round((time.monotonic() - t0) * 1000.0, 1)
        GLib.timeout_add(max(100, int(exit_after * 1000)), on_timeout)

    app.connect_after("activate", on_activated)
    return int(app.run([]))
```

あわせて、`do_activate()` で必ず生成される `Gtk.Label` への毎フレーム `if self.msg_label is not None:` ガード、不要な描画済みフラグ（`*_rendered_once`）、セッターメソッドの連打（GTK 4 のコンストラクタ引数へ統合）を整理したことで、さらに **約94行** を削減できました。既存の `GSK_RENDERER=cairo` 既定化、`Gtk.WindowHandle` ラップ、TUI フォールバック、CLI オプション互換はすべて維持しています。

## 4. 削減後の回帰実測：軽さも機能も落ちていないか

247行版（および 215行へ整理した `test_widget.py`）で回帰テストと Wayland GTK 4 起動3回連続計測を行いました。

- **検証環境**：Ubuntu 26.04.1 LTS / Python 3.14.4 / GTK 4.22.4 / GNOME Wayland（`env -u GSK_RENDERER`） / NVIDIA GeForce GTX 1650（※本記事の数値は単体テスト6件・`read_status()` 1,000回計測・起動3回計測の確認結果です。247行版での30分連続常駐や物理画面での `Gtk.WindowHandle` ドラッグ操作感は別途確認予定です）

| 項目 | ステップ①（467行版） | ステップ②（247行版） |
| :--- | ---: | ---: |
| `widget.py` 行数 | 467 行 | 247 行（-47.1%） |
| 単体テスト（`test_widget.py`） | 6/6 PASS（stderr 0 B） | 6/6 PASS（stderr 0 B） |
| `read_status()` 1,000回 | —（キャッシュ有り） | 33.64 ms（0.0336 ms/回） |
| Wayland GTK 4 VmRSS（3回平均） | 70.47 MiB | 70.20 MiB |
| Wayland GTK 4 起動時間（3回平均） | 135.1 ms | 133.5 ms |
| GTK / PyGI 警告 | 0 件 | 0 件 |

キャッシュ層も計測足場も削りましたが、`VmRSS`・起動時間とも 467 行版と同等以上（70.20 MiB / 133.5 ms）で、警告ゼロのまま動いています。`test_widget.py` 側では、撤去した `StatusPoller` や `--exit-after` 等が誤って復活していないこともテスト項目に含めました。

## おわりに

AI にコードを書かせると、「念のための分岐」「測らずに入れたキャッシュ」「検証時の足場」が気づかないうちに積み上がり、小規模ツールでもすぐ 800〜1,000 行規模になります。今回の整理で効いたのは次の3点でした。

1. 削る前に「将来足す機能」と「Non-Goals」を数行で明文化する
2. キャッシュや最適化は、素直な実装を1回測ってから要否を決める
3. ベンチマーク用の計測足場は配布本体に混ぜず、テスト側からフックで差し込む

この 247 行版の `widget.py` と `test_widget.py` は、[local-agent-observer](https://github.com/kanso-tools/local-agent-observer) に反映済みです。
