# JKWatchface — Japanese Kanji Watch Face for Pebble

> A Japanese-kanji-themed watch face for Pebble smartwatches.  
> All digits and characters are rendered from hand-crafted pixel-art bitmap images.

---

## English

### Overview

JKWatchface replaces ordinary numerals with Japanese kanji characters to display the current time and date. Every digit (0–9), every date unit (月 month, 日 day), and every weekday name (日月火水木金土) is a separate PNG bitmap that is loaded at runtime and composited on screen. Colors are applied dynamically by palette-swapping the bitmaps, so a single set of image files can adapt to any user-chosen color scheme.

---

### Features

| Category | Details |
|---|---|
| **Time display** | Hour and minute, each split into tens and units digits, shown as large kanji numerals |
| **Special expressions** | `:00` on-the-hour, `:30` half-past, and other natural Japanese time readings |
| **Date display** | Month, day, and weekday in kanji (e.g. 4月11日 木) |
| **Theming** | Fully configurable background, text, hour-accent, and minute-accent colors |
| **Animation** | Smooth vertical slide transition (fade-out down / fade-in up) each minute |
| **Multi-platform** | Emery (color 180×180), Basalt (color 144×168), Aplite / Diorite (B&W) |
| **Persistence** | Settings survive watch restarts via Pebble persistent storage |

---

### Image Assets

All visual content lives under `resources/` and is divided into three folders.

#### `resources/time/` — Time digit bitmaps

Each image represents one character used when displaying hours or minutes.

| Filename pattern | Content | Used for |
|---|---|---|
| `u0`–`u10` | Formal kanji numerals (大字 daiji) 零–拾 | Hour digits — large color images (Emery) |
| `u0C`–`u10C` | Same content, smaller color images | Hour digits — smaller screen, color (Basalt) |
| `u0D`–`u10D` | Same content, smaller B&W images | Hour digits — smaller screen, B&W (Aplite / Diorite) |
| `l0`–`l10` | Standard kanji numerals 〇–十 | Minute digits — large color images (Emery) |
| `l0D`–`l10D` | Same content, smaller B&W images | Minute digits — smaller screen, B&W (all non-Emery) |
| `ji.png` / `jiD.png` | 時 (o'clock) | Static label between hour and minute |
| `han.png` / `hanD.png` | 半 (half-past) | Replaces minute section at :30 |

> **Naming rule** — `u` = uppercase → formal kanji numerals **大字** (daiji: 零壱弐参…拾, used for hours); `l` = lowercase → standard kanji numerals (〇一二三…十, used for minutes).  
> No suffix = larger images, full color (Emery 180×180); `C` = smaller images, color (Basalt 144×168); `D` = smaller images, B&W (Aplite / Diorite).

#### `resources/date/` — Date and weekday bitmaps

| Filename pattern | Content | Used for |
|---|---|---|
| `su1`–`su10` | Standard kanji numerals — larger color images | Month digits (Emery) |
| `su*D` | Same content — smaller B&W images | Month digits (Aplite / Diorite / Basalt) |
| `sl1`–`sl10` | Standard kanji numerals — larger color images | Day digits (Emery) |
| `sl*D` | Same content — smaller B&W images | Day digits (Aplite / Diorite / Basalt) |
| `getsu.png` 月 | Month label | Static separator after month number |
| `nichi.png` 日 | Day label | Static separator after day number |
| `ka.png` 火 | Tuesday | Weekday display |
| `sui.png` 水 | Wednesday | Weekday display |
| `moku.png` 木 | Thursday | Weekday display |
| `kin.png` 金 | Friday | Weekday display |
| `do.png` 土 | Saturday | Weekday display |

> `getsu` (月) doubles as both the "month" label and Monday in the weekday slot.  
> `nichi` (日) doubles as both the "day" label and Sunday.

#### `resources/images/`

| File | Purpose |
|---|---|
| `icon_launcher.png` | App menu icon on the Pebble |

---

### Code Architecture

The entire application is a single C file: `src/c/jkwatchface.c`.

#### Key data structures

```
AppState                      — top-level singleton holding all runtime state
├── ThemeConfig               — background / text / hour-accent / minute-accent colors
├── DisplayLayer × 11         — one slot per visible bitmap on screen
│   ├── BitmapLayer *layer    — Pebble layer placed in the window
│   ├── GBitmap *bitmap       — currently loaded PNG resource
│   ├── uint32_t resource_id  — tracks which resource is loaded
│   ├── PropertyAnimation *   — active slide animation (if any)
│   ├── AnimationState        — IDLE / FADE_OUT / FADE_IN
│   ├── GRect base_frame      — resting position on screen
│   └── LayerType             — HOUR / MINUTE_ACCENT / MINUTE_NORMAL / DATE / STATIC
└── bool animation_enabled
```

#### Resource lookup tables

Seven compile-time arrays map integer indices to Pebble resource IDs:

| Array | Index range | Maps to |
|---|---|---|
| `TIME_UPPERCASE_TENS_RESOURCES` | 0–2 | Hour tens digit (blank / 十 / 二) |
| `TIME_UPPERCASE_ONES_RESOURCES` | 0–9 | Hour units digit |
| `TIME_LOWERCASE_TENS_RESOURCES` | 0–5 | Minute tens digit |
| `TIME_LOWERCASE_ONES_RESOURCES` | 0–9 | Minute units digit |
| `DATE_UPPERCASE_ONES_RESOURCES` | 0–9 | Month digit |
| `DATE_LOWERCASE_TENS_RESOURCES` | 0–3 | Day tens digit |
| `DATE_LOWERCASE_ONES_RESOURCES` | 0–9 | Day units digit |
| `WEEK_RESOURCES` | 0–6 (Sun–Sat) | Weekday kanji |

`RESOURCE_ID_NONE (0)` is a sentinel value meaning "show nothing" (e.g. suppress the tens digit when the hour is 1–9).

#### Theme system

1. **Color platforms (Basalt / Emery):** Colors are received as hex values through Pebble `AppMessage`, stored in persistent storage, and applied at runtime by replacing the bitmap palette's red channel (accent) and black channel (text).
2. **B&W platforms (Aplite / Diorite):** A simple dark/light toggle plus an optional hour-accent flag determine the two-color palette.

The function call chain is:  
`AppMessage received` → `theme_load_from_storage` → `theme_resolve_colors` → `display_layer_apply_theme` (iterates all 11 layers)

#### Animation engine

Each minute tick triggers a two-stage animation on every layer whose resource changes:

```
Stage 1 (FADE_OUT): slide layer 5 px downward over 150 ms (EaseIn)
                     → on completion, swap bitmap to new resource
Stage 2 (FADE_IN):  slide layer 5 px upward back to base position over 150 ms (EaseOut)
```

Animation can be disabled via settings to conserve CPU on older hardware.

#### Platform layout

All coordinates are `#define` constants selected at compile time:

| Constant | Emery | Others |
|---|---|---|
| `TIME_IMAGE_SIZE` | 88×88 px | 66×66 px |
| `DATE_IMAGE_SIZE` | 22×22 px | 11×11 px |
| `DATE_ROW_Y` | 199 | 149 |

---

### Configuration

Open the Pebble app → select JKWatchface → Settings. The Clay-based configuration UI (`src/js/app.js`) exposes:

| Setting | Platforms | Description |
|---|---|---|
| Background color | Color | Watch face background |
| Text color | Color | Kanji stroke color |
| Hour accent color | Color | Highlight color for hour digits |
| Minute accent color | Color | Highlight color for minute digits |
| Dark mode | B&W | Toggle between black and white background |
| Hour accent | B&W | Invert hour digit colors for emphasis |
| Animation | All | Enable / disable slide transitions |

---

### Build & Installation

**Requirements:** Pebble SDK 3, Node.js, pebble-clay `^1.0.4`

```bash
# Install dependencies
npm install

# Build
pebble build

# Install on a connected watch
pebble install --phone <PHONE_IP>
```

**Supported platforms:** aplite · basalt · diorite · emery

---

### Project Structure

```
jpkanjiwatchface/
├── src/
│   ├── c/
│   │   └── jkwatchface.c       # All application logic (~840 lines)
│   └── js/
│       ├── app.js              # Clay settings UI handler
│       └── config.json         # Settings schema
├── resources/
│   ├── time/                   # Hour / minute digit bitmaps (u*, l*, ji, han)
│   ├── date/                   # Month / day / weekday bitmaps (su*, sl*, getsu, nichi, ka…)
│   └── images/
│       └── icon_launcher.png
├── package.json                # Pebble project manifest & resource declarations
├── wscript                     # Python-based SDK build script
└── LICENSE                     # MIT
```

---

### License

MIT — see [LICENSE](LICENSE)  
Author: Sloth8497

---
---

## 日本語

# JKWatchface — Pebble 用日本語漢字ウォッチフェイス

> Pebble スマートウォッチ向けの日本語漢字テーマのウォッチフェイスです。  
> すべての数字・文字は手作りのピクセルアートビットマップ画像で描画されます。

---

### 概要

JKWatchface は通常の数字を日本語の漢字に置き換えて現在時刻と日付を表示します。各桁（0〜9）、日付の単位（月・日）、および曜日（日月火水木金土）はそれぞれ独立した PNG ビットマップとして実行時にロードされ、画面に合成されます。色はビットマップのパレット置換によって動的に適用されるため、一セットの画像ファイルでユーザーが選んだカラースキームに柔軟に対応できます。

---

### 機能一覧

| カテゴリ | 詳細 |
|---|---|
| **時刻表示** | 時・分それぞれを十の位と一の位に分けて漢数字の大きな画像で表示 |
| **特殊表現** | `:00`（ちょうど）・`:30`（半）など自然な日本語の時刻読みに対応 |
| **日付表示** | 月・日・曜日を漢字で表示（例：4月11日 木） |
| **テーマ** | 背景色・文字色・時アクセント色・分アクセント色を自由にカスタマイズ可能 |
| **アニメーション** | 毎分、スムーズな縦スライドトランジション（フェードアウト下降 / フェードイン上昇） |
| **マルチプラットフォーム** | Emery（カラー 180×180）・Basalt（カラー 144×168）・Aplite / Diorite（白黒） |
| **設定の永続化** | Pebble の永続ストレージにより、ウォッチ再起動後も設定を保持 |

---

### 画像リソース

すべての画像コンテンツは `resources/` 以下の 3 つのフォルダに格納されています。

#### `resources/time/` — 時刻の桁ビットマップ

時・分の表示に使われる各文字の画像です。

| ファイル名パターン | 内容 | 用途 |
|---|---|---|
| `u0`〜`u10` | 大字（だいじ）零〜拾 — 大きめのカラー画像 | 時の桁（Emery） |
| `u0C`〜`u10C` | 同内容・小さめのカラー画像 | 時の桁・小型スクリーン向けカラー（Basalt） |
| `u0D`〜`u10D` | 同内容・小さめの白黒画像 | 時の桁・小型スクリーン向け白黒（Aplite / Diorite） |
| `l0`〜`l10` | 通常の漢数字 〇〜十 — 大きめのカラー画像 | 分の桁（Emery） |
| `l0D`〜`l10D` | 同内容・小さめの白黒画像 | 分の桁・小型スクリーン向け白黒（Emery 以外） |
| `ji.png` / `jiD.png` | 時（o'clock） | 時と分の間の静的ラベル |
| `han.png` / `hanD.png` | 半（half-past） | :30 のとき分の領域に表示 |

> **命名規則** — `u` = 大文字 → **大字**（だいじ：零壱弐参…拾、時の表示に使用）、`l` = 小文字 → 通常の漢数字（〇一二三…十、分の表示に使用）  
> サフィックスなし = 大きめの画像・フルカラー（Emery 180×180）、`C` = 小さめの画像・カラー（Basalt 144×168）、`D` = 小さめの画像・白黒（Aplite / Diorite）

#### `resources/date/` — 日付・曜日ビットマップ

| ファイル名パターン | 内容 | 用途 |
|---|---|---|
| `su1`〜`su10` | 通常の漢数字 — 大きめのカラー画像 | 月の桁（Emery） |
| `su*D` | 同内容 — 小さめの白黒画像 | 月の桁（Aplite / Diorite / Basalt） |
| `sl1`〜`sl10` | 通常の漢数字 — 大きめのカラー画像 | 日の桁（Emery） |
| `sl*D` | 同内容 — 小さめの白黒画像 | 日の桁（Aplite / Diorite / Basalt） |
| `getsu.png` 月 | 「月」ラベル | 月の数字の後ろに表示する静的区切り |
| `nichi.png` 日 | 「日」ラベル | 日の数字の後ろに表示する静的区切り |
| `ka.png` 火 | 火曜日 | 曜日表示 |
| `sui.png` 水 | 水曜日 | 曜日表示 |
| `moku.png` 木 | 木曜日 | 曜日表示 |
| `kin.png` 金 | 金曜日 | 曜日表示 |
| `do.png` 土 | 土曜日 | 曜日表示 |

> `getsu`（月）は「月ラベル」と「月曜日」の両方を兼ねます。  
> `nichi`（日）は「日ラベル」と「日曜日」の両方を兼ねます。

#### `resources/images/`

| ファイル | 用途 |
|---|---|
| `icon_launcher.png` | Pebble アプリメニュー上のアイコン |

---

### コードアーキテクチャ

アプリケーション全体は単一の C ファイル `src/c/jkwatchface.c` に実装されています。

#### 主要データ構造

```
AppState                      — ランタイム状態を保持するトップレベルシングルトン
├── ThemeConfig               — 背景色 / 文字色 / 時アクセント色 / 分アクセント色
├── DisplayLayer × 11         — 画面上の可視ビットマップ 1 枚につき 1 スロット
│   ├── BitmapLayer *layer    — ウィンドウに配置する Pebble レイヤー
│   ├── GBitmap *bitmap       — 現在ロード中の PNG リソース
│   ├── uint32_t resource_id  — ロード中のリソースを追跡
│   ├── PropertyAnimation *   — アクティブなスライドアニメーション（あれば）
│   ├── AnimationState        — IDLE / FADE_OUT / FADE_IN
│   ├── GRect base_frame      — 画面上の静止位置
│   └── LayerType             — HOUR / MINUTE_ACCENT / MINUTE_NORMAL / DATE / STATIC
└── bool animation_enabled
```

#### リソースルックアップテーブル

7 つのコンパイル時定数配列が整数インデックスを Pebble リソース ID にマッピングします。

| 配列名 | インデックス範囲 | マッピング先 |
|---|---|---|
| `TIME_UPPERCASE_TENS_RESOURCES` | 0–2 | 時の十の位（空白 / 十 / 二） |
| `TIME_UPPERCASE_ONES_RESOURCES` | 0–9 | 時の一の位 |
| `TIME_LOWERCASE_TENS_RESOURCES` | 0–5 | 分の十の位 |
| `TIME_LOWERCASE_ONES_RESOURCES` | 0–9 | 分の一の位 |
| `DATE_UPPERCASE_ONES_RESOURCES` | 0–9 | 月の桁 |
| `DATE_LOWERCASE_TENS_RESOURCES` | 0–3 | 日の十の位 |
| `DATE_LOWERCASE_ONES_RESOURCES` | 0–9 | 日の一の位 |
| `WEEK_RESOURCES` | 0–6（日〜土） | 曜日漢字 |

`RESOURCE_ID_NONE (0)` は「何も表示しない」を意味するセンチネル値です（例：1〜9 時のときに十の位を非表示にする）。

#### テーマシステム

1. **カラープラットフォーム（Basalt / Emery）：** Pebble `AppMessage` 経由で 16 進数の色値を受信し、永続ストレージに保存後、ビットマップパレットの赤チャンネル（アクセント）と黒チャンネル（テキスト）を置き換えて動的に適用します。
2. **白黒プラットフォーム（Aplite / Diorite）：** ダーク / ライトのトグルと、任意の時アクセントフラグによって 2 色パレットを決定します。

処理の流れ：  
`AppMessage 受信` → `theme_load_from_storage` → `theme_resolve_colors` → `display_layer_apply_theme`（11 レイヤー全体をイテレート）

#### アニメーションエンジン

毎分のティックで、リソースが変化するすべてのレイヤーに 2 段階アニメーションが発動します。

```
Stage 1（FADE_OUT）: レイヤーを 5 px 下方向にスライド（150 ms、EaseIn）
                      → 完了後、ビットマップを新しいリソースに差し替え
Stage 2（FADE_IN）:  レイヤーを 5 px 上方向へ元の位置に戻す（150 ms、EaseOut）
```

古いハードウェアの CPU 負荷を抑えるため、設定でアニメーションを無効にできます。

#### プラットフォームレイアウト

すべての座標はコンパイル時に選択される `#define` 定数です。

| 定数名 | Emery | その他 |
|---|---|---|
| `TIME_IMAGE_SIZE` | 88×88 px | 66×66 px |
| `DATE_IMAGE_SIZE` | 22×22 px | 11×11 px |
| `DATE_ROW_Y` | 199 | 149 |

---

### 設定方法

Pebble アプリ → JKWatchface を選択 → 設定を開きます。Clay ベースの設定 UI（`src/js/app.js`）で以下を変更できます。

| 設定項目 | 対応プラットフォーム | 説明 |
|---|---|---|
| 背景色 | カラー | ウォッチフェイスの背景色 |
| 文字色 | カラー | 漢字の筆画の色 |
| 時アクセント色 | カラー | 時の桁のハイライト色 |
| 分アクセント色 | カラー | 分の桁のハイライト色 |
| ダークモード | 白黒 | 背景を黒と白で切り替え |
| 時アクセント | 白黒 | 時の桁の色を反転して強調 |
| アニメーション | 全機種 | スライドトランジションのオン / オフ |

---

### ビルドとインストール

**必要環境：** Pebble SDK 3、Node.js、pebble-clay `^1.0.4`

```bash
# 依存関係のインストール
npm install

# ビルド
pebble build

# 接続中のウォッチにインストール
pebble install --phone <PHONE_IP>
```

**対応プラットフォーム：** aplite · basalt · diorite · emery

---

### プロジェクト構成

```
jpkanjiwatchface/
├── src/
│   ├── c/
│   │   └── jkwatchface.c       # アプリケーションロジック全体（約 840 行）
│   └── js/
│       ├── app.js              # Clay 設定 UI ハンドラ
│       └── config.json         # 設定スキーマ
├── resources/
│   ├── time/                   # 時・分の桁ビットマップ（u*、l*、ji、han）
│   ├── date/                   # 月・日・曜日ビットマップ（su*、sl*、getsu、nichi、ka…）
│   └── images/
│       └── icon_launcher.png
├── package.json                # Pebble プロジェクトマニフェスト＆リソース宣言
├── wscript                     # Python ベースの SDK ビルドスクリプト
└── LICENSE                     # MIT
```

---

### ライセンス

MIT — [LICENSE](LICENSE) 参照  
作者：Sloth8497
