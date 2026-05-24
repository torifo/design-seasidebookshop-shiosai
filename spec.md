# 汐彩文庫 — design-seasidebookshop-shiosai Spec

**Status:** Approved  
**Author:** torifo  
**Created:** 2026-05-24  
**Updated:** 2026-05-24

## 1. Overview

### Problem Statement
海辺の軽い書店サイトは、カフェ風の雰囲気だけになりやすく、本の棚や来店理由が曖昧になる。

### Goal
「汐彩文庫」という架空書店を、湘南の朝に開く小さな文庫・ZINEの店として実装する。朝の散歩帰りに、気軽に立ち寄れることがすぐ伝わる体験を作る。

### Non-Goals
- 本格EC
- 夜のバー的な表現
- 高級書店のような重厚感

## 2. User Stories

| ID | Persona | Want to | So that |
|---|---|---|---|
| US-01 | 朝に散歩する近隣客 | 開店時間と雰囲気を知りたい | 散歩の流れで寄れる |
| US-02 | ZINE好きの来店者 | 小冊子の内容と価格を見たい | 気軽に選べる |
| US-03 | 海辺で読む本を探す人 | 軽く読める棚を知りたい | その日の気分で選べる |

## 3. Functional Requirements

| ID | Requirement | Priority |
|---|---|---|
| FR-01 | 海写真を背景にしたヒーロー | P0 |
| FR-02 | ピル型固定ナビ | P1 |
| FR-03 | 朝の棚カード | P0 |
| FR-04 | ZINEカード3点 | P0 |
| FR-05 | 店先情報3カラム | P1 |
| FR-06 | モバイルで1カラム化 | P0 |

## 4. Architecture

```text
index.html
├── nav
├── section.hero
├── section.morning
├── section.zine
├── section.counter
└── footer
```

## 5. Design System

```css
--sand:  #fbf0dc;
--foam:  #e7faf4;
--ink:   #1d3a42;
--mint:  #2f9c91;
--sun:   #e8a949;
--coral: #df7461;
```

## 6. Testing Strategy

| Layer | Scenarios |
|---|---|
| Desktop | ヒーロー背景、ZINEカードの傾き、店先3カラム |
| Mobile | 固定ナビの横幅、カード1列化 |
| Contrast | 画像上コピーの読みやすさ |
