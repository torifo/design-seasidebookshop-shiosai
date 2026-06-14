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
- `index.html` — full page markup
- `style.css` — design tokens (CSS custom properties) + layout
- `script.js` — vanilla JS (if present)
- `README.md` — full bilingual doc, brand context and series links

## Design reference / デザイン参照
_Lifted from the repo README — see README.md for the complete, bilingual version._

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
| **Color** | Foam `#e7faf4` + Sand `#fbf0dc` + Mint `#2f9c91` |
| **Display Font** | Kiwi Maru |
| **Body Font** | Zen Kaku Gothic New |

### Design Approach
- ヒーローは朝の海写真を背景に、軽く読めるコピーを重ねる
- 固定ナビは丸いピル型で、海沿いの小さな看板のように扱う
- ZINEカードは少し傾け、手作り冊子の軽さを出す
- 店先情報は、購入導線ではなく散歩中に立ち寄れる気軽さを優先する

## Tech / 技術
- Vanilla HTML / CSS — single file (`index.html`)
- Google Fonts: Kiwi Maru, Zen Kaku Gothic New
- ビルドツール不要

## How to apply / 適用方法
1. Reuse `style.css` custom properties (color / type / spacing tokens) as the design-system base.
2. Copy `index.html` layout as the starting structure, then swap brand name and content.
3. Keep the palette, font pairing and layout discipline described above.

---
> The brand is fictional (design study) — replace all brand/content. Full context: see **`README.md`**.
