# Roma Kana Blaster (RKB)

基本設計 — 2026-12-26

## 1. Concept

日本語のローマ字入力に伴う負担を、ゲームを通して軽減する。
日本語の知識や暗記を勝利の必要条件としない。学習は incidental learning として生じればよい。覚えなくても遊べるゲームとする。

出題単位は語彙や表現に限定せず、頻出するキー入力系列と指の運動を考慮したタイピング部品とする。

## 2. Platform

- Repository: `rkb-widget`
- HTML / CSS / JavaScript widget
- GitHub Pages で公開するサーバレス構成
- スマートフォン、タブレット、PC を対象とする
- ゲーム本体と出題データを分離する方針

## 3. Course, Stage and Score

| 項目 | 内容 |
|---|---|
| Course | Hiragana / Katakana / Kanji |
| Stage | ゲームの難易度。コースとは独立して選択できる |
| Score | ゲームの得点。日本語能力の評価値ではない |

## 4. Typing units

| Course | 出題例 | 入力例 |
|---|---|---|
| Hiragana | あ | a |
| Hiragana | しま | shima |
| Hiragana | します | shimasu |
| Hiragana | しましょう | shimashou |
| Hiragana | ですね | desune |
| Hiragana | なんですか | nanndesuka |
| Hiragana | とんで | tonnde |
| Hiragana | のんで | nonnde |
| Katakana | ア | a |
| Katakana | バス | basu |
| Kanji | 山 | yama |
| Kanji | 学校 | gakkou |

漢字の出題は原則として二文字まで。かなのタイピング部品は二文字を超えてよい。文字列の長さに応じて表示サイズを変える。

「してください」「そうですね」などを表現として収集することを目的としない。`shima`、`tonnde`、`nonnde` などの運動系列を重視する。

## 5. Falling objects

- 文字列が画面上部から落下する。
- 最初の約四段は表面（かな・漢字）を表示する。
- 五段目付近から表面と裏面（ローマ字入力例）を繰り返し反転表示する。
- ローマ字をタイプする。Choice は設けない。
- 裏面に入力済みの文字を色で表示する。
- 入力が完了すると落下物が爆発して消える。
- ヒントが出るまで待って入力してもよい。
- 複数の落下物が同時に出現する場合がある。失敗によって落下物が増える場合もあり、一つを消すことで全部を消せる場合もある。
- 複数出題時には異なる種類の文字を混在させる案もある。コースとの関係は実装時に調整する。

```dot
digraph FallingObject {
  rankdir=LR;
  node [shape=box, style=rounded];
  Front [label="表面のみ\nあ"];
  Flip [label="表裏反転\nあ ↔ a"];
  Typing [label="入力進捗を色で表示"];
  Blast [label="爆発・消滅"];
  Ground [label="地上に到達"];
  Front -> Flip [label="落下"];
  Front -> Blast [label="入力完了"];
  Flip -> Typing [label="入力開始"];
  Typing -> Blast [label="入力完了"];
  Flip -> Ground [label="未消去"];
  Typing -> Ground [label="未消去"];
}
```

## 6. People on the ground

地上の人類の動きが危険度を示す。落下物が上方にあるときには地上に戻り、近づくと避難を始める。危険がなくなると再び戻ってくる。

```dot
digraph GroundPeople {
  rankdir=LR;
  node [shape=box, style=rounded];
  Normal [label="地上で生活"];
  Escape [label="避難開始"];
  Shelter [label="避難場所"];
  Normal -> Escape [label="落下物が接近"];
  Escape -> Shelter [label="危険が増す"];
  Escape -> Normal [label="危険解消"];
  Shelter -> Normal [label="危険解消"];
}
```

## 7. Game flow

```dot
digraph Game {
  rankdir=TB;
  node [shape=box, style=rounded];
  Select [label="Course / Stage 選択"];
  Play [label="落下・入力・爆発・避難"];
  Result [label="Score / プレイ結果"];
  Local [label="ローカル記録"];
  Export [label="ログファイル出力"];
  AskQue [label="AskQue に任意提出"];
  Ranking [label="Course / Stage 別ランキング"];
  Select -> Play -> Result -> Local;
  Result -> Select [label="再プレイ"];
  Local -> Export -> AskQue -> Ranking;
}
```

## 8. Records

プレイ結果はローカルに記録し、ログファイルとして出力できるようにする。提出はプレイヤーの意思によって行い、AskQue 側で集計する。ログはゲーム得点の共有を目的とし、日本語能力の認定には使用しない。

## 9. Decisions deferred until implementation

- Stage 数、落下速度、出現間隔、同時落下数
- 反転開始位置、反転周期、入力中の反転の扱い
- 入力済み文字の色、誤入力の処理、許容するローマ字入力の異表記
- 得点計算、複数落下物の消去条件、ゲーム終了条件
- コースと混合出題の関係
- スマートフォンのキーボードと画面配置
- 出題データとログの JSON スキーマ、ローカル保存方式
- AskQue の提出・ランキング実装

数値や演出の詳細は実際にプレイしながら決定する。
