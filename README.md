---
# SPDX-FileCopyrightText: 2017-2024 CERN and the Corryvreckan authors
# SPDX-License-Identifier: CC-BY-4.0 OR MIT
---

<div align="center">

# 🖥️ OnlineMonitor

**Real-time reconstruction monitoring GUI for Corryvreckan**

![Module Type](https://img.shields.io/badge/Module-GLOBAL-4A90D9?style=flat-square)
![Status](https://img.shields.io/badge/Status-Functional-2ECC71?style=flat-square)
![ROOT](https://img.shields.io/badge/Requires-ROOT%20GUI-EE3B3B?style=flat-square)

<br>

🌐 **Language** &nbsp;|&nbsp; 言語選択:&nbsp;&nbsp;
[🇬🇧 English](#-english) &nbsp;·&nbsp; [🇯🇵 日本語](#-日本語)

</div>

---

## 🇬🇧 English

### Overview

OnlineMonitor opens a ROOT-based GUI that displays reconstruction results in real time.
Because Linux permits concurrent read access to files, it can run alongside an active data-taking session, acting as a true online monitor.

Canvases refresh automatically every `update` events **or** every 5 seconds — whichever comes first — so the display stays live even at very low trigger rates.

---

### ✨ Feature Summary

| Feature | Description |
|---|---|
| 📊 **Multi-canvas display** | 17 canvases covering hitmaps, tracking, residuals, correlations, cluster size, timing, L1idC, DUT efficiency, and alignment drift |
| 📈 **Timeline canvas** | Rolling TProfile: clusters/event per detector (top) + tracks/event (bottom) |
| 📉 **Corr Trends canvas** | Per-event ΔX / ΔY global [mm] vs event number — early warning for alignment drift |
| 🔢 **L1idC canvas** | l1idC vs event, wall-clock time vs event, inter-plane sync delta, coincidence rate — DAQ health at a glance |
| 🎯 **Efficiency canvas** | DUT efficiency vs l1idC with the run total, counted exactly as `AnalysisEfficiency` counts it |
| 📏 **Progress bar** | Color-coded event counter (blue → orange → green) toward a configurable target |
| 📺 **Full-screen mode** | Expand any canvas to full display resolution with one click or keypress |
| 💾 **Auto-save** | Periodic canvas export as timestamped PNG |
| ⌨️ **Keyboard shortcuts** | Space, F, S, and digit keys for all common actions |
| 📋 **Status bar** | Live event count, trigger rate, current canvas with its last draw time, and wall-clock time. A draw over 100 ms is also logged as a WARNING |

---

### 🖼️ Canvases

| Canvas | Group | Default content |
|---|---|---|
| **Overview** | Tracking | Reference: cluster charge, hitmap, residual X |
| **Tracking Performance** | Tracking | χ², angle X/Y, χ²/ndf, tracks/event, clusters/track |
| **Residuals X** | Tracking | Local residual X per detector (DUTs excluded) |
| **Residuals Y** | Tracking | Local residual Y per detector (DUTs excluded) |
| **Res Trends** | Tracking | Local residual X (top) / Y (bottom) vs. l1id, all detectors incl. DUTs overlaid like Corr Trends — see **Residual Trend** below |
| **Timeline** | Tracking | Clusters/event per detector (top) + tracks/event (bottom), rolling TProfile |
| **Corr Trends** | Tracking | ΔX / ΔY global [mm] vs event number per non-reference detector — alignment drift monitor |
| **Hitmaps** | Detectors | 2D hitmap per detector |
| **Event Times** | Detectors | Event time distribution per detector (`Correlations` module output) |
| **Cluster Size** | Detectors | Cluster size per detector (MALTA2 has no charge) |
| **L1idC** | Detectors | l1idC vs event, wall-clock timer vs event, inter-plane l1idC delta, coincidence rate |
| **Efficiency** | Detectors | DUT efficiency per l1idC bin (top) and selected tracks per bin (bottom), run total per DUT — see **Efficiency** below. Shown only when `AnalysisEfficiency` runs for the DUT |
| **Correlation 1D X/Y** | Correlations 1D | 1D X and Y correlations per detector |
| **Correlation 2D X/Y** | Correlations 2D | 2D local X and Y correlations per detector |
| **DUTs** | DUTs | Per-DUT canvas: pixel hitmap, local residual X / Y (computed by OnlineMonitor, see **Residual Trend**), chip efficiency map (`AnalysisEfficiency`) — configurable via `dut_plots` |

Plot paths support three substitution keywords:
- `%DETECTOR%` — expanded for every non-auxiliary, non-passive detector
- `%DUT%` — replaced with each configured DUT name
- `%REFERENCE%` — replaced with the reference detector name

Add `"log"` as the draw option to switch the Y axis to a logarithmic scale.

---

### 🔢 Event counter

There are two independent notions of "event" in this module:

- **Displayed Events count** — status bar, progress bar and `target_events`: how much usable statistics
  the run has collected. Counts only **coincident l1ids**: it advances by one
  when every non-DUT, non-auxiliary, non-passive plane has at least one hit in the event. Because
  `EventLoaderMALTA` builds one event per l1id and puts only that l1id's hits on the clipboard, this is
  the same as "the hits on all reference planes share the same l1id". DUTs are exempt, so a DUT
  inefficiency does not stall the count. This is not configurable.
- **Every l1id** (one per `run()` call, coincident or not) — the X-axis of the Timeline / Corr Trends /
  Res Trends canvases, the redraw cadence (`update`), and the status bar's `Rate: X evt/s`. If these
  followed the coincident count, they would all freeze the moment one plane stops (no l1id is
  coincident any more) — exactly when the Timeline should show that plane's clusters/event dropping
  to 0 while the others carry on.

The coincidence-only count exists because Corryvreckan's MALTA2 event definition can overcount: every
l1id becomes an event, even one only a single plane saw (see the module header comment in
`EventLoaderMALTA` and its README).

---

### 📐 Residual Trend

The **Res Trends** canvas overlays a live residual X (top) / Y (bottom) vs. event TProfile per
detector, like Corr Trends (X-axis: every l1id). Unlike the Residuals canvas
(config-driven via `residuals` / `residuals_y`, which exclude DUTs), these trends are added for every detector
including DUTs, and are computed by `OnlineMonitor` itself rather than read from another module's
histogram. They used to share the residuals canvas, which made 20 pads too small to read and slow
to redraw:

- **Non-DUT (reference/tracking) planes**: `Track::getLocalResidual()` — the same quantity
  `Tracking4D` itself fills into `LocalResidualsX`/`Y` — for every track that actually used that
  plane in its fit.
- **DUT planes**: not part of the fit, so `getLocalResidual()` has no entry for them. Computed the
  same way `AnalysisDUT` does instead: the track's local intercept at the DUT minus the closest
  `DUTAssociation`-associated cluster's local position (`Track::getClosestCluster()`). A track with
  no associated DUT cluster that event contributes nothing (not a spurious 0) — a flat or gappy DUT
  trend is a genuine efficiency signal, not missing data.

The DUT canvas's residual X / Y distributions are filled from these same DUT values, which is why
the chain does not need `AnalysisDUT` (it books ~4 GB of histograms the monitor never shows).

Watching this trend live is a quick way to catch drifting alignment or a developing tracking
problem mid-run, without waiting for the end-of-run residual distributions.

---

### 🎯 Efficiency

The **Efficiency** canvas shows each DUT's track-matching efficiency as the run goes on:

- **Top**: efficiency per l1idC bin — one point per bin that has selected tracks, with its
  Clopper-Pearson 68.3 % interval — and the run total as a dashed line. The run total and its
  counts (matched / selected tracks) are written above the plot, one entry per DUT in the DUT's colour.
- **Bottom**: selected tracks per bin, i.e. the statistics behind each point.

How it is counted:

- OnlineMonitor does **not** select tracks itself. After every event it reads how far the
  `<efficiency_module>/<DUT>/eTotalEfficiency` counters (default `AnalysisEfficiency`) have moved,
  and books those tracks at the event's trigger number. The selection is therefore exactly the
  `AnalysisEfficiency` one (χ²/ndf, sensor edge, masked pixels, ROI, ...) with the cuts given in
  the configuration, and the trend adds up to `eTotalEfficiency`. With the cuts of an online
  configuration, the number is comparable to, but not the same as, an offline analysis with other cuts.
- `AnalysisEfficiency` must run for the DUT **before** OnlineMonitor in the configuration. If it
  does not, the DUT is left out of the canvas (and the canvas is not created when no DUT is left);
  the reason is printed at `STATUS` level when the monitor starts.
- X-axis: the trigger number `EventLoaderMALTA` gives the event — `l1idC`, or the 12-bit `l1id`
  (which wraps at 4096) when `use_l1id = true`. It starts at the run's first trigger number;
  bins are `update` triggers wide at first, and are merged as the run grows to stay at about 200.
  Unlike the other trends (Timeline, Corr Trends, Res Trends), this axis is the hardware trigger
  number, not the event counter, so it can be compared directly with the run's trigger count.
- Bins without selected tracks get no point, rather than a 0 that would read as a dead DUT.
- The trend is written to the histogram file as `OnlineMonitor/efficiency_trend_<DUT>` (a
  TProfile: per bin, entries = selected tracks and mean = efficiency).

A track through a part of the DUT that is not read out (a DAQ ROI, or masked double columns) has
no chance of a DUT hit, and counts as a miss. To measure the efficiency of the read-out area only,
give the DUT a corryvreckan `roi` in the geometry file, e.g. `roi = [64, 0], [64, 223], [511, 223], [511, 0]`
(column, row), and leave a few pixels of margin at the edge of the read-out area: tracks right at
the edge are partly lost to the track resolution. Note that `AnalysisEfficiency`'s own log line at
the end of the run counts the tracks outside the `roi` as well; `eTotalEfficiency`, and so this
canvas, does not. The DUT canvas's chip efficiency map shows all tracks and makes such an area easy to spot.

The canvas has no digit key, so that `1`–`9` keep reaching the same canvases as before.

---

### ⌨️ Keyboard Shortcuts

| Key | Action |
|---|---|
| `Space` | Pause / Resume monitoring |
| `F` | Open current canvas in full screen |
| `S` | Save current canvas as timestamped PNG |
| `1` | Overview |
| `2` | Tracking Performance |
| `3` | Residuals X |
| `4` | Residuals Y |
| `5` | Res Trends |
| `6` | Timeline |
| `7` | Corr Trends |
| `8` | Hitmaps |
| `9` | Event Times |

---

### ⚙️ Parameters

#### General

| Parameter | Default | Description |
|---|---|---|
| `update` | `200` | l1ids (coincident or not) between canvas refreshes, at most one refresh per second |
| `canvas_title` | `"Corryvreckan Testbeam Monitor"` | GUI window title |
| `ignore_aux` | `true` | Exclude detectors with auxiliary role |
| `clustering_module` | `"Clustering4D"` | Source module for clustering plots |
| `tracking_module` | `"Tracking4D"` | Source module for tracking plots |
| `efficiency_module` | `"AnalysisEfficiency"` | Module whose `<DUT>/eTotalEfficiency` feeds the Efficiency canvas. It must run before OnlineMonitor |
| `target_events` | `0` | Target number of coincident l1ids for the progress bar (`0` = disabled) |
| `display_max_bins_1d` | `2000` | 1D histograms with more bins are drawn through a coarser display-only copy (`0` = never). The original histogram and the output file are unchanged |
| `display_max_bins_2d` | `300` | Same per axis for 2D histograms |
| `auto_save_interval` | `0` | Auto-save interval in seconds (`0` = disabled) |
| `auto_save_dir` | `"./"` | Output directory for auto-saved PNGs |

#### Canvas overrides

All canvases accept a matrix of `["plot/path", "draw_options"]` rows.

<details>
<summary>Show canvas parameter names</summary>

| Parameter | Canvas |
|---|---|
| `overview` | Overview |
| `dut_plots` | DUTs |
| `tracking` | Tracking Performance |
| `hitmaps` | Hitmaps |
| `residuals` | Residuals X |
| `residuals_y` | Residuals Y |
| `correlation_x` | Correlation 1D X |
| `correlation_y` | Correlation 1D Y |
| `correlation_x2d` | Correlation 2D X |
| `correlation_y2d` | Correlation 2D Y |
| `cluster_size` | Cluster Size |
| `event_times` | Event Times |

</details>

---

### 📝 Configuration Example

```toml
[OnlineMonitor]
update = 200
canvas_title = "Run 00042 — MALTA2 Testbeam"
clustering_module = "ClusteringSpatial"
target_events = 1000000
auto_save_interval = 60
auto_save_dir = "/data/snapshots/"

dut_plots = [["Correlations/%DUT%/hitmap", "colz"], ["OnlineMonitor/dut_residual_x_%DUT%"], ["OnlineMonitor/dut_residual_y_%DUT%"], ["AnalysisEfficiency/%DUT%/chipEfficiencyMap_trackPos_TProfile", "colz"]]
```

---
---

## 🇯🇵 日本語

### 概要

OnlineMonitorはROOTベースのGUIを起動し、再構成結果をリアルタイムで表示するモジュールです。
LinuxはファイルへのConcurrent読み取りアクセスを許可しているため、データ取得中のランと並行して起動でき、真のオンラインモニタリングツールとして機能します。

各キャンバスは`update`イベントごと、または5秒ごと（どちらか早い方）に自動更新されるため、低トリガーレート時でも常に最新の状態を保ちます。

---

### ✨ 機能一覧

| 機能 | 説明 |
|---|---|
| 📊 **マルチキャンバス表示** | ヒットマップ・トラッキング・残差・相関・クラスターサイズ・タイミング・L1idC・DUT効率・アライメントドリフトをカバーする 17 キャンバス |
| 📈 **タイムラインキャンバス** | ローリングTProfile：上段に検出器ごとのclusters/event、下段にtracks/event |
| 📉 **Corr Trends キャンバス** | イベント番号に対する ΔX / ΔY グローバル [mm] — アライメントドリフトの早期検出 |
| 🔢 **L1idC キャンバス** | l1idC vs イベント・実時間 vs イベント・プレーン間 l1idC ズレ・coincidence rate — DAQ 品質を一画面で確認 |
| 🎯 **Efficiency キャンバス** | DUT効率 vs l1idC とランの合計。数え方は`AnalysisEfficiency`とまったく同じ |
| 📏 **プログレスバー** | 目標イベント数に向けた色付きカウンター（青→橙→緑） |
| 📺 **全画面モード** | ワンクリックまたはキー操作で任意のキャンバスをフルディスプレイ解像度に拡大 |
| 💾 **自動保存** | タイムスタンプ付きPNGへの定期キャンバスエクスポート |
| ⌨️ **キーボードショートカット** | よく使う操作をすべてSpace・F・S・数字キーで実行可能 |
| 📋 **ステータスバー** | イベント数・トリガーレート・現在のキャンバスと直近の描画時間・現在時刻をリアルタイム表示。100 msを超えた描画はWARNINGとしてログにも出る |

---

### 🖼️ キャンバス一覧

| キャンバス | グループ | デフォルト表示内容 |
|---|---|---|
| **Overview** | Tracking | リファレンス：クラスター電荷、ヒットマップ、残差X |
| **Tracking Performance** | Tracking | χ²、角度X/Y、χ²/ndf、tracks/event、clusters/track |
| **Residuals X** | Tracking | 検出器ごとのローカル残差X（DUT除く） |
| **Residuals Y** | Tracking | 検出器ごとのローカル残差Y（DUT除く） |
| **Res Trends** | Tracking | ローカル残差X(上段)/Y(下段) vs l1id。DUT含む全検出器をCorr Trendsのように重ね描き — 詳細は下記「Residualトレンド」参照 |
| **Timeline** | Tracking | 検出器ごとのclusters/event（上段）+ tracks/event（下段）ローリング |
| **Corr Trends** | Tracking | 非リファレンス検出器ごとの ΔX / ΔY グローバル [mm] vs イベント番号 — アライメントドリフト検出 |
| **Hitmaps** | Detectors | 検出器ごとの2Dヒットマップ |
| **Event Times** | Detectors | 検出器ごとのイベント時刻分布（`Correlations` モジュール出力） |
| **Cluster Size** | Detectors | 検出器ごとのクラスターサイズ（MALTA2は電荷を持たない） |
| **L1idC** | Detectors | l1idC vs イベント、実時間 vs イベント、プレーン間 l1idC ズレ、coincidence rate — DAQ 品質一覧 |
| **Efficiency** | Detectors | l1idCのビンごとのDUT効率（上段）とビンごとの選ばれたトラック数（下段）、DUTごとのランの合計 — 下記「Efficiency」参照。そのDUTで`AnalysisEfficiency`が動いているときだけ表示 |
| **Correlation 1D X/Y** | Correlations 1D | 検出器ごとの1D相関（X・Y） |
| **Correlation 2D X/Y** | Correlations 2D | 検出器ごとの2Dローカル相関（X・Y） |
| **DUTs** | DUTs | DUTごとのキャンバス: ピクセルヒットマップ、ローカル残差X / Y（OnlineMonitorが計算、「Residualトレンド」参照）、チップ効率マップ（`AnalysisEfficiency`） — `dut_plots`で変更可 |

プロットパスには以下の置換キーワードが使用できます：
- `%DETECTOR%` — Auxiliary・Passive以外の全検出器に展開
- `%DUT%` — 設定された各DUT名に置換
- `%REFERENCE%` — リファレンス検出器名に置換

描画オプションに`"log"`を指定するとY軸を対数スケールに切り替えます。

---

### 🔢 Eventカウンタ

このモジュールには独立した2種類の「event」概念があります。

- **表示上のEvents数** — ステータスバー・プログレスバー・`target_events`。ランで使える統計がどれだけ
  溜まったかを表す。**l1idが揃ったeventだけ**を数える: DUT・Auxiliary・
  Passive以外の全面に1ヒット以上あるeventで+1。`EventLoaderMALTA`は1 l1id = 1 eventを作り、その
  l1idのヒットだけをclipboardに載せるため、これは「全リファレンス面のヒットのl1idが同じ」と等価。
  DUTは条件に含めないので、DUTの非効率でカウントが止まることはない。設定での切り替えはできない。
- **全l1id**(`run()`1回につき1、揃ったかに関わらず) — Timeline / Corr Trends / Res TrendsのX軸、
  再描画のタイミング(`update`)、ステータスバーの`Rate: X evt/s`。これらを揃ったevent数で進めると、
  1面が止まった瞬間(どのl1idも揃わなくなる)にすべて止まってしまう。まさにその時こそ、Timelineで
  止まった面のclusters/eventだけが0に落ちる様子を見せる必要がある。

l1idが揃ったものだけを数えるのは、MALTA2のCorryvreckan event定義が実際より多く数えてしまうため
(1面しか見ていないl1idもeventになる。`EventLoaderMALTA`のREADMEおよびモジュール冒頭コメント参照)。

---

### 📐 Residualトレンド

**Res Trends**キャンバスには、検出器ごとのresidual X(上段) / Y(下段) vs event TProfileが
Corr Trendsのように重ねてライブ表示される(X軸は全l1id)。Residuals
キャンバス(config駆動の`residuals`/`residuals_y`、DUTを除外)とは異なり、これらのトレンドは**DUTも含めた
全検出器**に対して追加され、他モジュールのヒストグラムを読むのではなく`OnlineMonitor`自身が
計算する。以前はResidualsキャンバスに同居していたが、20パッドになり小さすぎて読めず、
再描画も重かったため分離した:

- **非DUT(参照/トラッキング)プレーン**: `Track::getLocalResidual()` — `Tracking4D`自身が
  `LocalResidualsX`/`Y`に埋めているのと同じ量 — を、そのプレーンが実際にフィットに使われた
  track全てについて使用
- **DUTプレーン**: フィットに使われないため`getLocalResidual()`にはエントリが無い。
  `AnalysisDUT`と同じ方法で計算: trackのDUTでのローカル交点から、最も近い
  `DUTAssociation`紐付けクラスタ(`Track::getClosestCluster()`)のローカル位置を引く。
  そのeventで紐付けクラスタが無いtrackは何も寄与しない(見せかけの0にはならない) —
  DUTトレンドが平坦・途切れ途切れになるのは、データ欠損ではなく本物の効率低下のサイン

DUTキャンバスのresidual X / Y分布も、このDUTの値から作っている。そのためchainに`AnalysisDUT`は
不要(モニタが表示しないヒストグラムを約4 GB確保する)。

このトレンドをライブで見ることで、ラン終了後のresidual分布を待たずに、アライメントの
ドリフトやトラッキングの不調をラン中に早期発見できる。

---

### 🎯 Efficiency

**Efficiency**キャンバスは、DUTごとのtrack-matching効率をラン中に表示する。

- **上段**: l1idCのビンごとの効率。選ばれたトラックがあるビンだけに点を打ち、誤差はClopper-Pearsonの
  68.3 %区間。ランの合計を破線で描き、合計の値と数（対応したトラック数 / 選ばれたトラック数）を
  図の上にDUTの色で書く。
- **下段**: ビンごとの選ばれたトラック数（各点の統計）。

数え方:

- OnlineMonitorはトラックを自分では選ばない。各eventのあと、`<efficiency_module>/<DUT>/eTotalEfficiency`
  （既定は`AnalysisEfficiency`）の数がどれだけ増えたかを読み、その分のトラックをそのeventのトリガー番号に
  入れる。そのため選び方（χ²/ndf、センサーの端、マスクした画素、ROI など）は`AnalysisEfficiency`と
  まったく同じで、カットは設定ファイルの値になる。トレンドの合計は`eTotalEfficiency`と一致する。
  onlineの設定のカットで数えるので、別のカットのオフライン解析の値とは近いが同じにはならない。
- 設定ファイルでは、そのDUTの`AnalysisEfficiency`をOnlineMonitorより**前**に置く。ないDUTは
  キャンバスに出ない（1つも残らなければキャンバス自体を作らない）。理由は起動時に`STATUS`で表示する。
- X軸: `EventLoaderMALTA`がeventに付けたトリガー番号 — `l1idC`（`use_l1id = true`のときは12 bitで
  4096で一周する`l1id`）。ランの最初のトリガー番号から始まり、ビンの幅は最初`update`トリガーで、
  ランが伸びるとビンをまとめて約200ビンに保つ。ほかのトレンド（Timeline、Corr Trends、Res Trends）の
  X軸はeventの数だが、この軸はハードウェアのトリガー番号なので、ランのトリガー数とそのまま比べられる。
- 選ばれたトラックがないビンには点を打たない（0を描くと、DUTが止まったように見えるため）。
- トレンドはヒストグラムファイルに`OnlineMonitor/efficiency_trend_<DUT>`（TProfile。ビンごとに
  エントリー数 = 選ばれたトラック数、平均 = 効率）として書く。

DUTの読み出していない場所（DAQのROIや、マスクしたdouble column）を通ったトラックは、DUTのヒットが
出ようがないので、効率の分母に入って取りこぼしとして数えられる。読み出している範囲だけの効率を見るには、
geometryファイルのDUTの節にcorryvreckanの`roi`を書く（例: `roi = [64, 0], [64, 223], [511, 223], [511, 0]`、
（列, 行））。読み出している範囲の端には数画素の余裕をとる（端のすぐ近くのトラックは、トラックの位置の
精度のために一部が読み出していない側に入る）。なお、ランの最後に`AnalysisEfficiency`自身がログに出す
効率は`roi`の外のトラックも数えるが、`eTotalEfficiency`とこのキャンバスは数えない。DUTキャンバスの
チップ効率マップは全トラックを描くので、こうした場所はそこで見つけやすい。

数字キー`1`〜`9`の割り当てを変えないよう、このキャンバスには数字キーを割り当てていない。

---

### ⌨️ キーボードショートカット

| キー | 動作 |
|---|---|
| `Space` | モニタリングの一時停止 / 再開 |
| `F` | 現在のキャンバスを全画面表示 |
| `S` | 現在のキャンバスをタイムスタンプ付きPNGで保存 |
| `1` | Overview へ切り替え |
| `2` | Tracking Performance へ切り替え |
| `3` | Residuals X へ切り替え |
| `4` | Residuals Y へ切り替え |
| `5` | Res Trends へ切り替え |
| `6` | Timeline へ切り替え |
| `7` | Corr Trends へ切り替え |
| `8` | Hitmaps へ切り替え |
| `9` | Event Times へ切り替え |

---

### ⚙️ パラメータ

#### 基本設定

| パラメータ | デフォルト | 説明 |
|---|---|---|
| `update` | `200` | キャンバス更新間隔（揃ったかに関わらず全l1idの数。ただし更新は最大でも1秒に1回） |
| `canvas_title` | `"Corryvreckan Testbeam Monitor"` | GUIウィンドウのタイトル |
| `ignore_aux` | `true` | Auxiliaryロールの検出器を除外する |
| `clustering_module` | `"Clustering4D"` | クラスタリングプロットのソースモジュール名 |
| `tracking_module` | `"Tracking4D"` | トラッキングプロットのソースモジュール名 |
| `efficiency_module` | `"AnalysisEfficiency"` | Efficiencyキャンバスの元にする`<DUT>/eTotalEfficiency`を持つモジュール名。OnlineMonitorより前に置く |
| `target_events` | `0` | プログレスバーの目標値（l1idが揃ったevent数、`0`で無効） |
| `display_max_bins_1d` | `2000` | これより多いビンの1Dヒストグラムは、表示専用の粗いコピーで描画する（`0`で無効）。元のヒストグラムと出力ファイルは変わらない |
| `display_max_bins_2d` | `300` | 2Dヒストグラムの軸ごとの同様の上限 |
| `auto_save_interval` | `0` | 自動保存の間隔（秒、`0`で無効） |
| `auto_save_dir` | `"./"` | 自動保存PNGの出力先ディレクトリ |

#### キャンバス設定

全てのキャンバスは`["プロットパス", "描画オプション"]`の行からなるマトリックスで上書き設定できます。

<details>
<summary>キャンバスパラメータ名一覧を表示</summary>

| パラメータ | キャンバス |
|---|---|
| `overview` | Overview |
| `dut_plots` | DUTs |
| `tracking` | Tracking Performance |
| `hitmaps` | Hitmaps |
| `residuals` | Residuals X |
| `residuals_y` | Residuals Y |
| `correlation_x` | Correlation 1D X |
| `correlation_y` | Correlation 1D Y |
| `correlation_x2d` | Correlation 2D X |
| `correlation_y2d` | Correlation 2D Y |
| `cluster_size` | Cluster Size |
| `event_times` | Event Times |

</details>

---

### 📝 設定例

```toml
[OnlineMonitor]
update = 200
canvas_title = "Run 00042 — MALTA2 Testbeam"
clustering_module = "ClusteringSpatial"
target_events = 1000000
auto_save_interval = 60
auto_save_dir = "/data/snapshots/"

dut_plots = [["Correlations/%DUT%/hitmap", "colz"], ["OnlineMonitor/dut_residual_x_%DUT%"], ["OnlineMonitor/dut_residual_y_%DUT%"], ["AnalysisEfficiency/%DUT%/chipEfficiencyMap_trackPos_TProfile", "colz"]]
```
