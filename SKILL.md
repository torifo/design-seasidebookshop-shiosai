---
name: design-seasidebookshop-shiosai
description: "seaside bookshop landing-page design study — 'shiosai' theme/persona (pure HTML/CSS/JS, no build). Use when designing a 'shiosai'-style seaside bookshop site aesthetic. 朝、波の音で文庫を選ぶ. seaside bookshopの「shiosai」テーマLPのデザイン参照スキル。"
---

# design-seasidebookshop-shiosai

A landing-page **design study** for a fictional **shiosai**-theme seaside bookshop (pure HTML + CSS + vanilla JS, no build, GitHub-Pages ready). Use this as a **style / design-system reference** when building a similar aesthetic.

架空の「shiosai」テーマのseaside bookshop LP デザイン研究。同種の世界観を作るときの**スタイル／デザインシステム参照**として使う。

## When to use / 使いどころ
- **EN:** designing a 'shiosai'-style seaside bookshop site — match its palette, typography and layout discipline.
- **JP:** 「shiosai」系のseaside bookshopサイトを設計するとき。配色・タイポ・レイアウト規律を流用。

## Bundled assets / 同梱アセット
This skill folder is the reference implementation — start from these files:
- `index.html` — the whole page in one file: design tokens (CSS custom properties in `:root`), layout CSS, inline SVG drawings, markup and a few lines of vanilla JS at the end
- `spec.md` — fixed values for the button, header, spacing, text colors, photos and motion
- `DESIGN_LEARNINGS.md` — why it is built this way, and pitfalls to avoid
- `README.md` — brand context and install guide

## Design reference / デザイン参照
_Lifted from the repo README and spec.md._

### Overview
**seaside bookshop design research series** の「湘南の朝の浜辺」ペルソナ作品。

朝の散歩帰りに立ち寄る20〜40代に向けて、文庫、詩、ZINE、写真集を軽い余白と柔らかな色で見せる。

### Brand
| | |
|--|--|
| **Brand** | 汐彩文庫 |
| **Tagline** | 朝、波の音で文庫を選ぶ。 |
| **Aesthetic** | 湘南の朝 × 波打ち際 × ZINE |
| **Target Persona** | 散歩帰りに気軽に立ち寄る20〜40代 |
| **Books** | 文庫、詩集、ZINE、写真集、散歩の本 |
| **Color** | 地は Foam `#e7faf4` + Sand `#fbf0dc`、店先の節だけ `#1d3a42`。飾りは Mint `#2f9c91`・Sun `#e8a949`。文字は別に持つ：写真の上の見出し `#0f5359`、節の見出しと店名 `#1b6d70`、札の大きな見出し `#c95a47`、説明文 `#47636a`、本文 `#1d3a42`。濃い地の上の小見出しは `#f0c36a` |
| **Display Font** | Kiwi Maru（500 だけ。太くしない） |
| **Body Font** | Zen Kaku Gothic New（400 / 700） |

### Design Approach
- ヒーローは朝の海写真を背景に、見出しを空へ、店の説明を砂の上の札へ置く。波の上には文字を重ねない
- 固定ナビは高さ 56px の丸いピル型で、海沿いの小さな看板のように扱う。820px 以下は店名と「メニュー」だけにする
- ボタンは「メニュー」1 つ（文字 14px・高さ 46px・角丸 999px）。節の間隔は 4rem / 6rem の 2 段
- ZINEカードは少し傾け、表紙に線画（貝・朝焼け・海を見る犬）を付けて、手作り冊子の軽さを出す
- 写真は 4 枚。朝の海 → 砂浜で本を開く人 → レモンの冷たい飲み物 → 海に向いたベンチ
- 店先情報は、購入導線ではなく散歩中に立ち寄れる気軽さを優先する
- 目立つ動きは開店時間の「潮の輪」1 か所だけ（見えたら 1 回、弧が引き、夏の夕方まで満ちて、閉店の 15 時へ戻る）

## Tech / 技術
- Vanilla HTML / CSS / JS — single file (`index.html`)
- Google Fonts: Kiwi Maru, Zen Kaku Gothic New
- ビルドツール不要

## How to apply / 適用方法
1. Reuse the custom properties in the `:root` block of `index.html` (color / font / spacing / header / easing tokens, plus the wave and ripple shapes) as the design-system base.
2. Copy the `index.html` layout as the starting structure, then swap brand name, content, drawings and photos (also `canonical`, `og:*` and the favicon, which carry this site's URL and mark).
3. Keep the palette, font pairing and layout discipline described above.

## 流用するときの決まり / Rules when reusing
- **文字の折れ方 / Line breaks** — 最初の見出しは文の切れ目で 2 行に固定し、字の大きさを `min(14.6vw, 14svh)` で幅と高さの両方に合わせる。本文は `word-break: keep-all` と `<wbr>` で折れる所を書く。 / Fix the headline at two lines, size it by both width and height, and write body break points with `keep-all` and `<wbr>`.
- **写真の上の文字 / Text on photos** — 幕を濃くする前に、写真の静かな所（空）へ文字を置く。縦長と横長で切り取りを分け、いちばん悪い画素でも 4.5:1 以上かを測る。説明文は札にのせ、左だけ太い線は付けない。 / Put text on the calm part of the photo first, crop portrait and landscape separately, and measure the worst pixel (4.5:1 or more).
- **色の使い分け / Colors** — 明るい `--mint`・`--sun` は飾りだけ、文字は `--teal`・`--deep`・`--coral`・`--soft`。`--glow` は濃い地の上だけ。 / Bright `--mint` and `--sun` are decoration only; text uses the darker set, and `--glow` stays on the dark ground.
- **メニューの開き方 / Menu** — スマホは `popover`。看板の下へ淡い紙が寄せ、裾の波の形が少し遅れて届く。触れたリンクには、さざ波の線が左から寄せる。 / A pale sheet washes in under the sign and its wavy hem arrives a beat later; links get a ripple line from the left.
- **動きを付ける場所 / Motion** — 潮の輪は開店時間だけに付ける。円に `pathLength="24"` を付け、開いている時間をそのまま `stroke-dasharray` に書く。始まりと終わりを同じ形にして、1 回で止める。 / Tide ring on opening hours only: 24 units per circle, same shape at start and end, one run and then still.
- **やらないこと / Don't** — 夜のバーのような暗さ、重い明朝、カートや会員登録の強調、「ペルソナ」「UI」のような作る側の言葉。本の写真は、開いた頁の文まで読んで選ぶ。 / No bar-like darkness, heavy serif, cart UI or designer jargon; read the pages of any book in a photo before using it.

---
> The brand is fictional (design study) — replace all brand/content. Full context: see **`README.md`**.
