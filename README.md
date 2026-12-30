# 汐彩文庫 — design-seasidebookshop-shiosai

> **架空ブランド注記**: 汐彩文庫は本デザイン研究のために作成した架空書店です。実在の店舗・商品ではありません。

**Live**: https://design.seasidebookshop-shiosai.riumu.net/

## Overview

**seaside bookshop design research series** の「湘南の朝の浜辺」ペルソナ作品。

朝の散歩帰りに立ち寄る20〜40代に向けて、文庫、詩、ZINE、写真集を軽い余白と柔らかな色で見せる。

## Brand

| | |
|--|--|
| **Brand** | 汐彩文庫 |
| **Tagline** | 朝、波の音で文庫を選ぶ。 |
| **Aesthetic** | 湘南の朝 × 波打ち際 × ZINE |
| **Target Persona** | 散歩帰りに気軽に立ち寄る20〜40代 |
| **Books** | 文庫、詩集、ZINE、写真集、散歩の本 |
| **Color** | Foam `#e7faf4` + Sand `#fbf0dc` + Mint `#2f9c91`（Mint は飾りだけ）。見出しは `#1b6d70`、写真の上の見出しは `#0f5359` |
| **Display Font** | Kiwi Maru |
| **Body Font** | Zen Kaku Gothic New |

## Design Approach

- ヒーローは朝の海写真を背景に、見出しを空へ、店の説明を砂の上の札へ置く
- 固定ナビは丸いピル型で、海沿いの小さな看板のように扱う。スマホのメニューは、看板の下へ波が寄せるように開く
- ZINEカードは少し傾け、表紙に線画（貝・朝焼け・海を見る犬）を付けて、手作り冊子の軽さを出す
- 店先情報は、購入導線ではなく散歩中に立ち寄れる気軽さを優先する。開店時間は、弧が満ちて引く「潮の輪」で見せる
- 写真は 4 枚。朝の海から、砂浜で本を開く人、冷たい飲み物、海に向いたベンチへ進む

## Tech

- Vanilla HTML / CSS / JS — single file (`index.html`)
- Google Fonts: Kiwi Maru, Zen Kaku Gothic New
- ビルドツール不要

## Local Development

```bash
open index.html
# または
python3 -m http.server 8080
```


## Install as a skill / スキルとして導入

This repo ships a cross-agent **`SKILL.md`** (open standard) usable by both Claude Code and Codex CLI as a design-reference skill. Link the repo into the agent's skills directory:

このリポジトリは Claude Code / Codex CLI 共通の **`SKILL.md`**（オープン標準）を同梱し、デザイン参照スキルとして使えます。

```bash
# Claude Code
ln -s "$(pwd)" ~/.claude/skills/design-seasidebookshop-shiosai
# Codex CLI
ln -s "$(pwd)" ~/.codex/skills/design-seasidebookshop-shiosai
```

Restart the agent; it is matched automatically by the skill's `description` (skill name: `design-seasidebookshop-shiosai`). / エージェント再起動後、`description` に基づき自動マッチします。

## ライセンス

© 2026 torifo. All rights reserved.

無断での利用・改変・再配布はできません。

同梱の `SKILL.md` を手元のエージェントに読ませて、デザインの参考にすることはできます。

写真は Unsplash のもので、[Unsplash License](https://unsplash.com/license) に従います。
