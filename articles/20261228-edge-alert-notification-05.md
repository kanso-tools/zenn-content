---
title: "異常や停滞の瞬間だけ1回通知する（常駐ウィジェット開発記 #5）【Python / GTK 4】"
emoji: "⚡"
type: "tech"
topics: ["python", "gtk4", "wayland", "ubuntu", "cli"]
published: true
published_at: "2026-12-28 08:00"
---

## はじめに

裏で動かしているローカルAIエージェントや定期バッチの生存確認をするために、Ubuntu / GNOME Wayland 向けの軽量な常駐ステータスモニタを作っています。

これまで [第1回](https://zenn.dev/kanso/articles/20261223-gtk4-cairo-agent-observer-01) で `status.json` 1枚を読む最小構成と `GSK_RENDERER=cairo` による省メモリ化を、[第2回](https://zenn.dev/kanso/articles/20261224-wayland-xwayland-gtk4-nvidia-02) で Wayland ネイティブ運用の現実解を、[第3回](https://zenn.dev/kanso/articles/20261225-widget-reslim-247-lines-03) で将来拡張を見据えた構造整理を、そして前回の[第4回](https://zenn.dev/kanso/articles/20261227-multi-agent-status-observer-04)で複数エージェントの同時監視を進めました。

ただ、複数の処理を並べて見守れるようになっても、普段の作業中に画面の隅をずっと凝視しているわけではありません。本当に知りたいのは「問題なく動いている間の経過」ではなく、**どれか1つが `error` で止まった瞬間や、`stale`（無更新停滞）に陥った瞬間**です。

一方で、1秒ごとに `status.json` をポーリングする仕組みのまま単純に「`error` なら通知する」と書いてしまうと、異常が続く限り毎秒通知が連打されて使い物になりません。起動時にすでに `error` や `stale` だったファイルに一斉に反応してしまうのも煩わしいところです。

今回は、外部ライブラリを増やさずに GTK 4 標準の `Gio.Notification` を使い、「正常から異常へ遷移した瞬間だけ1回通知する」エッジ検知を組み込んだ設計と、Ubuntu 26.04 GNOME Wayland での実測結果をまとめます。

## 1. エッジ検知の設計：純粋関数 detect_alert_transitions()

既存の書き出し側（`emit_status.py`）や `status.json` スキーマ、ステートレスな `read_status()` と `resolve_status_paths()` には一切手を加えず、状態遷移の判定だけを純粋関数 `detect_alert_transitions()` として切り出しました。

```python
ALERT_STATES = ("error", "stale")

def detect_alert_transitions(
    prev_states: Optional[dict[Path, str]],
    current_items: Sequence[tuple[Optional[Path], StatusSnapshot]],
) -> tuple[list[tuple[Path, StatusSnapshot]], dict[Path, str]]:
    """Return newly transitioned error/stale items (after baseline tick) and pruned state map."""
    alerts: list[tuple[Path, StatusSnapshot]] = []
    next_states: dict[Path, str] = {}
    for path, snap in current_items:
        if path is None:
            continue
        curr = snap.effective_state
        # 初回観測パスは基準状態の記録のみとし、起動直後の既存 error/stale に対する誤通知を防ぐ。
        if (prev := (prev_states or {}).get(path)) is not None and prev != curr and curr in ALERT_STATES:
            alerts.append((path, snap))
        next_states[path] = curr
    return alerts, next_states
```

この関数で押さえた仕様は次の4点です。

- **初回ティックは基準記録のみ（起動時の誤通知防止）**：初めて見つけたパス（`prev is None`）は現在の状態を `next_states` に記録するだけで発火しません。すでに `error` や `stale` のまま放置されていたファイルがある状態でウィジェットを起動しても、通知が一気に飛び出すのを防ぎます。
- **継続中は再通知しない（連打抑止）**：`prev != curr` を条件にしているため、`error -> error` や `stale -> stale` が続いている間は1秒ごとのポーリングでも再通知されません。
- **正常復帰後の再発火と異種遷移**：一度 `running`・`waiting`・`idle` へ復帰したあとに再び `error` や `stale` へ落ちた場合は改めて1回通知します。また `stale -> error` のように異常の種類が変わった瞬間も通知対象になります。
- **消失パスの自動整理**：ディレクトリ監視でファイルが削除された場合は、そのティックの `next_states` に含まれないため状態マップから自動で消去されます。

TUI モード（`--backend tui`）でも同じ関数で状態マップだけを更新し、通知送出を行わず標準出力を汚さない設計にしています。

## 2. 外部依存ゼロの通知送出：Gio.Notification と安全なフォールバック

デスクトップ通知には `notify-send` のサブプロセス呼び出しや外部通知ライブラリを使わず、すでに読み込んでいる PyGObject / GTK 4 標準の `Gio.Notification` と `Gtk.Application.send_notification()` を採用しました。

```python
def _dispatch_alerts(self, items: Sequence[tuple[Optional[Path], StatusSnapshot]]) -> None:
    alerts, self._prev_states = detect_alert_transitions(self._prev_states, items)
    if not notify:
        return
    for path, snap in alerts:
        # DBus 通知送出失敗時でも常駐バー本体の監視・描画を落とさず継続する。
        try:
            notif = Gio.Notification.new(f"{snap.agent_name} ({snap.effective_state})")
            notif.set_body(snap.message)
            self.send_notification(
                f"alert-{path.resolve().as_posix().strip('/').replace('/', '-')}",
                notif,
            )
        except Exception:
            pass
```

ポイントは次の3つです。

- **通知IDをパスごとに一意化**：`alert-<正規化パス>` を通知IDにすることで、複数エージェントを同時監視していても互いの通知を上書きしません。
- **D-Bus 不在時でも本体を落とさない**：ヘッドレス環境や通知デーモン未起動環境で例外が出ても `try/except` で吸収し、小窓の監視・描画自体は止めません。
- **`--no-notify` による明示オフ**：通知を止めたいときやテスト用途向けに CLI オプション `--no-notify` を追加しました（既定は通知有効、既存の全オプションと互換維持）。

```bash
# 既定（error / stale 遷移時に1回通知）
python3 widget.py --status ./statuses/

# デスクトップ通知を無効化して監視のみ実行
python3 widget.py --status ./statuses/ --no-notify
```

なお、音声再生や Slack / Discord 連携、通知履歴 UI、プロセス再起動をまたぐ永続状態ファイルは Non-Goals として入れていません。「今のセッション中に裏のジョブが異常へ落ちた瞬間だけ気づく」役割に絞っています。

## 3. 単体テストと Wayland GTK 4 実測結果

実装後、Ubuntu 26.04.1 LTS / GNOME Wayland 上で単体テスト・読込性能・GTK 4 回帰計測・実遷移通知経路の検証を行いました。

### 単体テストと読込性能

`python3 desk/widget_mvp/test_widget.py` は既存 9 ケースにエッジ検知・重複抑制・複数並列独立・`--no-notify` と `Gio.Notification` モック・例外フォールバックの 4 ケースを加え、**13/13 ケース PASS（実行時間 0.072s・stderr 0 bytes）** でした。

キャッシュなしの 1,000 回連続読込ベンチマークでも、1 ファイル（`read_status`）が **33.73 ms（0.0337 ms/回）**、3 ファイル（`resolve_status_paths` + 3回の `read_status`）が **177.34 ms（0.1773 ms/ティック）** と、機能追加前と同等の軽さを維持しています。

### Wayland GTK 4 回帰実測（1 並列 vs 3 並列）

`env -u GSK_RENDERER`（コード内の自動 `cairo` 適用・`--exit-after 1.2`）で各 3 回連続計測した平均値です。

| 比較項目 | 1エージェント平均 | 3エージェント平均 | 差分 (3 − 1) |
| --- | ---: | ---: | ---: |
| VmRSS（実測メモリ） | 72.71 MiB | **73.04 MiB** | **+0.33 MiB (+0.45%)** |
| `startup_ms`（起動時間） | 112.7 ms | **111.1 ms** | **-1.6 ms** |
| GTK / PyGI 警告（stderr） | 0件（0 B） | **0件（0 B）** | 0 |

### 実遷移 Gio.Notification 送出経路の検証

さらに 3 エージェント同時監視（`interval_ms=150`）で、`running -> error`（発火1）→ `error -> error`（抑制）＋ `waiting -> stale`（発火2）→ `error -> running`（復帰）→ `running -> error`（再発火3）の遷移シナリオを実セッション D-Bus 上で通しました。

| モード | 実 `send_notification` 呼出回数 | VmRSS | `startup_ms` | エラー / 警告（stderr） |
| --- | ---: | ---: | ---: | ---: |
| 既定（通知有効） | **3回（期待通り）** | 72.76 MiB | 111.1 ms | **0件（0 B）** |
| `--no-notify`（通知無効） | **0回（期待通り）** | 72.84 MiB | 112.9 ms | **0件（0 B）** |

どちらのモードも終了コード `0`・`stderr 0 bytes` で、メモリも約 73 MiB のまま安定しています。

## まとめと次回予定

- 純粋関数 `detect_alert_transitions()` により、起動時の誤通知防止・継続中の連打抑止・正常復帰後の再発火・消失パス整理をステートレスな読込契約のまま実装できました。
- GTK 4 標準の `Gio.Notification` と例外フォールバック、および `--no-notify` の追加により、外部依存ゼロ・Wayland 3 並列 73.04 MiB・警告 0 件のまま実遷移通知経路まで確認できました。

これで v1.0 向けに計画していた2つの拡張（複数エージェント監視・異常遷移時の1回通知）が揃いました。次回（開発記 #6）は v1.0 のまとめとして、`cron` やシェルスクリプト、Python から `emit_status.py` で1行組み込む実用連携レシピと再現手順を整理する予定です。

*検証環境と適用範囲：本記事の計測値は Ubuntu 26.04.1 LTS / Python 3.14.4 / GTK 4.22.4（GNOME Wayland・`env -u GSK_RENDERER` 自動 `cairo`）での結果です。物理モニタ上での GNOME 通知トースト目視表示や通知有効時の 30 分連続常駐計測は本検証の範囲外です。*
