# しりとりCPU対戦 (word-chain-shiritori)

J:communication / 遊びバケット / 通番 #45 / 2026-05-27 cycle2

## 概要

CPUと対戦するしりとりゲーム。約300語のひらがな名詞辞書を内蔵。
プレイヤーが入力したら CPU が約1秒で次の語を返してくる。

## 機能

- ひらがな入力 + CPU 応答（700〜1300ms）
- 内蔵辞書 約300語（食べ物/動物/物名前/植物・自然/場所/その他カテゴリ）
- しりとりルール:
  - 「ん」で終わったら負け
  - 既出語を使ったら負け
  - 辞書にない語は不受理（負けにならず再入力可）
- 連続記録 / 最高記録 (localStorage)
- ひらがな小書き・伸ばし棒の末尾正規化
- CPU 詰み時はプレイヤー勝利
- リセットボタン

## 操作

- 入力欄にひらがなで単語を入力 → 「送信」または `Enter`
- 「次の文字」表示で次に必要な先頭文字を確認
- 「🔄 リセット」で再戦

## ビジュアル

- 桜色4色グラデ背景（pink→rose）
- chain-item に pop アニメ（scale 0.5→1.1→1）
- プレイヤー語 = amber/pink グラデ、CPU 語 = sky/violet グラデ
- CPU 考え中: pink ドット3つの bouncing アニメ
- 入力欄 focus 時に pink glow

## a11y

- ターン表示・連続記録・チェインに `aria-live="polite"`
- 入力欄に `aria-label="しりとり単語入力（ひらがな）"`
- 送信ボタンに `aria-label="単語を送信"`
- リセットボタンに `aria-label`
- chain-item に `aria-label="あなた: word"` または「CPU: word」
- メッセージ領域に `aria-live="polite"`

## XSS / escape

- CPU 出力単語は内蔵辞書由来だが、必ず `escapeHtml()` 経由で innerHTML
- プレイヤー入力は `escapeHtml()` 経由で innerHTML
- ひらがな範囲のみ受理する正規表現 `/^[ぁ-ゖー]+$/` で事前バリデーション

## localStorage

- `word-chain-shiritori:records` — `{ best: number }` (最高連続記録)

## 辞書

- 約300語のひらがな名詞
- 全て「ん」終わり除外（cleanDict 段階で除外）
- 末尾正規化: 小書き（ぁぃぅぇぉゃゅょっ）→ 大書き、伸ばし棒→直前の母音

## 倫理ガード

商標・詐欺・海賊・暴力要素なし。一般名詞のみ。
人名・地名固有名詞・差別表現なし。

## 依存

Tailwind CDN のみ。外部APIなし、外部辞書ファイルなし、辞書は配列リテラル内蔵。
