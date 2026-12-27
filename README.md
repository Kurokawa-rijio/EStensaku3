# EStensaku3（ES添削）

ESの下書きと添削を、どのAIでも行うための小さな作業場。
EStensaku2 の後継で、決まりはそれぞれ1か所にだけ書く。
参考資料の観点は、重複する助言を1か所にまとめ、新しい観点だけを取り込んである。

## 使い方

1. `templates/es_facts.md` をもとに、自分の事実の正本を `people/<ID>/es_facts.md` に作る。
2. 使うAIに `AGENTS.md` を読ませ、人のID、企業名、イベント名と、設問と字数を渡す。
3. 質問に答えると、下書きと添削結果が出る。提出は自分で行う。

## AIごとの読み方

決まりと手順はAI共通で、`AGENTS.md` が入口である。AIによって読み込ませ方だけが違う。

- リポジトリのファイルを読めるAI（コーディング支援型など）：このフォルダを開き、`AGENTS.md` から読ませる。
- ファイルを添付できるAI：`AGENTS.md`、`docs/手順.md`、`docs/原理.md`、`docs/書き方.md`、`prompts/es_writer.md` と正本を添付する。
- 貼り付けだけのAI：上の順番で中身を貼り、最後に設問と字数を渡す。
- 字数計測と textlint は、実行できる環境でだけ行う。実行できないAIには、点検していない項目を明記させる。

## 中身

| ファイル | 役割 |
|---|---|
| `AGENTS.md` | AI共通の入口。読む順番と、個人情報の扱い |
| `docs/手順.md` | ES作成の手順 |
| `docs/議論と採点.md` | 提案役と反論役の議論と採点 |
| `CLAUDE.md`、`.claude/` | 特定のAI向けの入口。中身は共通ファイルへの参照だけ |
| `docs/原理.md` | ES記述の原理。なぜかと、どう確かめるか |
| `docs/書き方.md` | 書き方の点検表。人事が見る観点を含む |
| `docs/出典.md` | 参考資料の選び方と出典一覧 |
| `templates/es_facts.md` | 事実の正本の形 |
| `templates/es.md` | ESの保存の形 |
| `templates/添削.md` | 本人の添削を記録し、原理や点検表に反映する形 |
| `templates/評価ケース.md` | モデルやプロンプトの変更前後を比べる評価ケースの形 |
| `prompts/es_writer.md` | モデル共通のES作成指示 |
| `.textlintrc.json` | textlintのルール選択。生成後の機械的点検に使う |
| `tools/charcount.py` | 字数を数える道具 |

企業研究、過去ESの取り込み、面接準備、保存先の管理は、このリポジトリの仕事ではない。
必要になったときに、別の作業として行う。

## 字数の数え方

改行は数えず、空白は1字として数える。
`python -m tools.charcount <上限> [file]`

## 個人の情報について

氏名、ES本文、正本は `people/` にだけ置く。`people/` は `.gitignore` 済みで、コミットしない。

## textlint

`npm install` の後、`npx textlint <file>` で実行する。
`preset-japanese` を出発点にし、`preset-ai-writing` はAI出力の定型表現を見つける補助として有効にする。
`preset-ja-technical-writing` は技術文書前提のため、冗長表現や誤用などESでも有効なルールだけを残し、
弱い表現の警告や表記統一のルールは外してある。理由は `.textlintrc.json` の選択そのものに表れている。
警告は修正候補であり、自動修正で本人の意味や言い回しを変えない。
