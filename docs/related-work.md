# Roma Kana Blaster (RKB): Related Work

調査記録：2026-12-26

## 1. 調査の目的

RKBは、日本語の語彙や表現の暗記を直接の目的とせず、ゲームを通じてローマ字入力の負担を軽減することを目指す。既存の落下型・攻撃型タイピングゲームと比較し、設計上の共通点と相違点を整理する。

## 2. 比較対象

以下は先の調査で挙げられた候補である。本記録作成時には各リンク、実動作、ソースコードを再検証していないため、機能の記述は暫定的な調査メモとして扱う。

| Game | URL | 比較する機能 |
|---|---|---|
| Sutoringu | https://t3rmian.itch.io/sutoringu | 落下型、日本語文字、ローマ字入力 |
| Kanafall | https://fauxtaku.itch.io/kanafall | かなの落下、コンボ |
| Kana Seito Defense | https://store.steampowered.com/app/3053750/Kana_Seito_Defense/ | タイピングによる防衛 |
| Moji TypeBlade | https://projcrys.itch.io/moji-typeblade | 落下型、特殊能力、記録出力（要確認） |
| kiiboodo | https://github.com/paniszcze/kiiboodo | かな入力、キー操作 |
| KanjiFall | https://github.com/wahnahbe/kanjifall | 落下型、語彙学習 |
| Kotoba | https://www.kotoba.online/ | 日本語学習、落下型 |
| Kitsunewa – Word Rain | https://kitsunewa.com/games/word-rain | 落下位置に応じたローマ字ヒント（要確認） |

## 3. 文献候補

- SBGames 2013 proceedings: https://www.sbgames.org/sbgames2013/proceedings/artedesign/20-dt-paper.pdf — Kana no Senshi, Kana Invaders, Kana Drop, Kana Attack に関する先行事例の確認候補。
- *Game-based Learning Increase Japanese Language Learning through Video Game* (2022): https://thesai.org/Downloads/Volume13No2/Paper_68-Game_based_Learning_Increase_Japanese_Language_Learning.pdf — Typing Japan に関する文献候補。

正式な引用に使用する前に、著者名、書誌情報、本文を確認する。

## 4. RKBの比較軸

| 比較軸 | RKBの設計 | 先行事例の暫定的な把握 |
|---|---|---|
| 落下物 | かな・漢字 | 類似例あり |
| 入力 | ローマ字 | 類似例あり |
| ヒント | 一定位置からかなとローマ字を繰り返し反転 | 落下位置に応じたヒントの候補あり。連続反転は未確認 |
| 入力進捗 | 落下物上の入力済み文字を着色 | 要調査 |
| 出題単位 | 頻出キー入力系列、指の運動 | 同じ設計原理の例は未確認 |
| 地上の人類 | 危険度に応じた避難と帰還 | 同じ演出は未確認 |
| 救済 | 一つの落下物を消すと複数が消える場合がある | 要調査 |
| 難易度 | CourseとStageを分離 | 要調査 |
| 記録 | ローカル保存、AskQueへの任意提出 | 記録出力の候補あり。外部教育システムとの連携は未確認 |

未確認は不存在を意味しない。

## 5. 出題データの設計

語彙や文法の分類だけでなく、キー入力系列の共通性に着目する。

| Kana | Key sequence | 共通系列 |
|---|---|---|
| とんで | `tonnde` | `nnde` |
| のんで | `nonnde` | `nnde` |
| よんで | `yonnde` | `nnde` |
| しま | `shima` | `shima` |
| します | `shimasu` | `shima` |
| しましょう | `shimashou` | `shima` |

ここでのローマ字は発音表記ではなく入力用のキー系列である。許容する入力異形は別途決定する。系列の頻度や運動上の難易度は今後の検証対象とする。

## 6. 設計思想（Graphviz DOT）

```dot
digraph RKB {
  rankdir=LR;
  node [shape=box, style=rounded];
  play [label="Desire to play"];
  action [label="Repeated key sequences"];
  feedback [label="Game feedback"];
  skill [label="Typing automaticity"];
  play -> action -> feedback;
  feedback -> play;
  action -> skill [style=dashed, label="incidental learning"];
}
```

ゲームの勝利は日本語知識だけで決まらない。ヒントを利用して遊び続けることもできる。入力操作の自動化は期待される副次的効果であり、実証済みの効果ではない。

## 7. 今後の確認

各候補の実動作、入力方式、ヒントのタイミング、出題データ、ライセンス、公開日を確認する。RKBの独自性は個々の機能の不存在ではなく、入力負担の軽減を中心に据えた設計全体として検討する。
