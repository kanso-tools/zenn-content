---
title: "Waylandで小窓を右下固定しようとしてXWaylandに逃げたら、NVIDIA環境でメモリが71 MiBから161 MiBへ逆戻りした話（開発記 #2）"
emoji: "🪟"
type: "tech"
topics: ["linux", "wayland", "gtk4", "python", "ubuntu"]
published: true
---

## はじめに

[前回の記事](https://zenn.dev/kanso/articles/20261223-gtk4-cairo-agent-observer-01)では、裏で動くローカル処理の生存・進捗を `status.json` 1枚で観察する極小ウィジェット（[local-agent-observer](https://github.com/kanso-tools/local-agent-observer)）を作り、Ubuntu 26.04.1 LTS + GTK 4.0 環境で `GSK_RENDERER=cairo` によりメモリを 205.48 MiB → 70.90 MiB（30分連続常駐 71.40 MiB・平均CPU 0.06%）まで抑えました。

ただ、実用上の課題が1つ残っていました。**GNOME Wayland 環境で小窓を画面右下に固定し、常に最前面（always-on-top）へ置く方法**です。

真っ先に浮かぶ「XWayland に逃げて X11 API で位置と最前面を制御する」案を実機で検証したところ、動くには動いたものの省メモリ化の成果が台無しになる結果が出ました。本記事では、その実測データと最終的に採用した現実解をまとめます。

## 1. Waylandの制約と、3パターンの実機比較

Wayland の標準プロトコル（`xdg-shell`）はコンポジタ主権の設計上、一般アプリ側が「絶対座標へウィンドウを移動する」「自分を常時最前面に固定する」API を持ちません。wlroots 系で使われる `wlr-layer-shell` も GNOME Mutter は非対応です。

そこで、(A) Wayland ネイティブ、(B) XWayland フォールバック、(C) GNOME Wayland 標準運用の3パターンを実機で比較しました（270×44 px、`--exit-after 1.2 --print-metrics`、3回連続計測の平均値）。

- **検証環境**：Ubuntu 26.04.1 LTS / Python 3.14.4 / GTK 4.22.4 / GNOME Shell 50.1（Wayland + XWayland） / NVIDIA GeForce GTX 1650（※メモリ増加幅は NVIDIA 環境での実測であり、Intel / AMD の Mesa 環境では結果が異なる可能性があります）

| パターン | 実測 VmRSS（3回平均） | 起動時間（3回平均） | 自動右下配置・最前面 API | 判断 |
| :--- | :---: | :---: | :--- | :--- |
| **(A) Wayland ネイティブ**（`GSK_RENDERER=cairo`） | **71.12 MiB** | **133.9 ms** | 不可（仕様上 API なし） | 省メモリベースライン |
| **(B) XWayland**（`GDK_BACKEND=x11 GSK_RENDERER=cairo`） | **160.93 MiB**（+89.81 MiB / 約2.26倍） | **221.0 ms**（+87.1 ms / 約1.65倍） | 可（`libX11` + `GdkX11` で受理・非推奨警告あり） | **不採用**（省メモリ利点の過半を喪失） |
| **(C) GNOME Wayland 標準運用**（(A) + `Gtk.WindowHandle` + WM委譲） | **71.12 MiB**（追加 0 MiB） | **133.9 ms**（追加 0 ms） | WM側へ委譲（`Alt+Space` / `toggle-above`） | **採用**（最小依存・最軽量） |

## 2. ボツ検証：XWayland に逃げると何が起きるか

### 追加パッケージゼロで「右下移動＋最前面受理」までは動いた

Ubuntu 標準環境には `wmctrl` も `xdotool` も入っていませんが、`libX11.so.6` は標準同梱されています。Python の `ctypes` から `libX11.so.6` を呼び、`GdkX11.X11Surface.get_xid()` で得たウィンドウIDに `XMoveWindow` と EWMH `_NET_WM_STATE`（`ABOVE` + `STICKY`）を送ったところ、GNOME Shell 50.1（Mutter XWayland）側で座標移動とアトム受理まで動作することを確認できました。

```text
# xprop -id <xid> _NET_WM_STATE の実測結果
_NET_WM_STATE(ATOM) = _NET_WM_STATE_SKIP_PAGER, _NET_WM_STATE_SKIP_TASKBAR, _NET_WM_STATE_ABOVE, _NET_WM_STATE_STICKY
```

### しかし NVIDIA 環境では +89.81 MiB 逆戻りした

ところがメモリを測ると、`GSK_RENDERER=cairo` を指定しているにもかかわらず VmRSS が **71.12 MiB → 160.93 MiB** へ跳ね上がりました。`/proc/self/maps` を比較すると原因がはっきり出ました。

- **Wayland ネイティブ + `cairo`**：プロセス空間に NVIDIA の EGL/GL 共有ライブラリは一切ロードされない。
- **`GDK_BACKEND=x11` + `cairo`**：描画は `cairo` でも、GTK 4 の `GdkX11` ディスプレイ初期化時に EGL/GLX プローブが走り、`libEGL_nvidia.so` や `libnvidia-eglcore.so` などの NVIDIA ドライバ群がまとめてマップされる。

せっかく第1回で 205 MiB → 71 MiB まで削ったのに、自動配置のために XWayland へ逃げるだけで約 +90 MiB 逆戻りしてしまいます。加えて `GdkX11.X11Surface.get_xid()` や `set_skip_taskbar_hint()` は GTK 4.22 時点で `DeprecationWarning`（将来の GTK 5 に向けた廃止予定）も出ます。

以上の実測から、XWayland フォールバックは不採用としました。

## 3. 採用した現実解：Wayland ネイティブ維持＋GNOME 標準委譲

Wayland の設計に逆らって裏技を積むより、責務を次のように割り切る方がシンプルで軽量です。

1. **アプリ側（`widget.py`）**：`win.set_decorated(False)` の枠なし小窓を `Gtk.WindowHandle` でラップする（3行追加）。これでタイトルバーがなくても通常の左ドラッグで好きな隅へ動かせる設計にします（`Log` / `x` ボタンのクリックも妨げません。Wayland 起動・警告ゼロまで確認済みで、次回のコード整理時にリポジトリへ反映し実機での操作感を確認する予定です）。
2. **WM側（GNOME）**：初回に隅へ寄せたあと、フォーカス状態で `Alt+Space` →「常に最前面」を選びます。頻繁に切り替えるなら標準のショートカットを1コマンドで割り当てられます。

```bash
# 「常に最前面」のトグルを任意のショートカットに割り当てる例（GNOME標準機能）
gsettings set org.gnome.desktop.wm.keybindings toggle-above "['<Super><Alt>t']"
```

画面の特定エッジへ強制ドッキングさせたい要件は GNOME Shell 拡張や AppIndicator の領分と割り切ることで、追加メモリ 0 MiB・追加パッケージ 0 個・非推奨 API 0 個のまま 71 MiB ベースラインを守れます。

## おわりに（次回予定）

「Wayland の制約を XWayland で無理やり回避すると、せっかく削ったメモリが +90 MiB 逆戻りする」というのは、実際に `/proc/self/maps` と VmRSS を測ってみて初めて腹落ちした発見でした。

Wayland 方針が固まったので、次回（開発記 #3）は今後の拡張計画を整理したうえで、[local-agent-observer](https://github.com/kanso-tools/local-agent-observer) のコード全体を見直し・スリム化する記録をまとめる予定です。
