# 自動更新のしくみ

毎朝、プログラムが新しい動画・記事を集めてストックにためる。人が頼んだ時に、ストックからいちばん新しい7日分の候補を選んだ PR が届く。人は PR を確かめてマージするだけ。載せる日が来ると、その朝からページに出る。

## 流れ

```
毎朝 5:10ごろ（日本時間。GitHub の混み具合で遅れる）  GitHub Actions「毎日の収集」
  1. 集める        YouTube（API）と RSS から新しい動画・記事を探す                    scripts/collect.py
                   → config/rules.toml のキーワードで「載せるか」「どこに分けるか」を決める
                   → 載せるものはストックに入れる。ストックも今のルールで見直し、予定に入った品は外す
  2. 記録する      ストック・一度見た URL を collect-data ブランチに記録する（main は変えない。PR はない）
  3. お知らせ      予定（main の data/recipes.json）が残り4日分以下なら、「7日分の候補を出す」を自動で動かして
                   候補の PR を作り、Issue でお知らせする（PR がもうあれば作り直さない）。毎朝 Issue にコメントを足す。
                   7日分を足すと自動で閉じる
  4. 自動マージ    残り1日分になっても候補の PR がマージされていなければ、自動でマージして「ページの公開」を動かす
                   （更新を止めないため。PR がまだ無ければ、作ってすぐマージする）

予定が残り少ない時と、人が頼んだ時   GitHub Actions「7日分の候補を出す」（自動、Actions の画面の Run workflow、または Claude に頼む）
  5. 候補を選ぶ    ストックからいちばん新しい7品（あれば、まとめも1日1件）            scripts/propose.py
                   載せる日: 予定の最後の日の翌日から（今日の1品がまだなければ今日から）
                   選び方: 区分がばらけるように（ページの数が少ない区分から、同じ区分は続けない）
                           → その区分の中で投稿日が新しいもの。未分類は最後
                           タイトルがほぼ同じもの（ショート版と通常版など）は、ページ・予定にあれば選ばない
  6. PR を作る     「7日分の候補（日付 に作成）」という PR が届く
人                 PR を確かめてマージ（料理名・区分を直す、載せたくない品は消す）
                   忘れても、残り1日分になると自動でマージされる。あとから直したい時は data/recipes.json を直す
マージしたら       GitHub Actions「ページの公開」が動く。ページは載せる日が来た品だけを表示する（日本時間で判定）
```

- ストック（`data/stock.json`）と一度見た URL（`data/seen.tsv`）の最新は **collect-data ブランチ**にある。main にあるものは古い
- 一度見た URL は二度と見ない（載せなかったものも、理由と一緒に記録する）
- 候補の PR で消した品はストックに残り、次の候補にまた出ることがある。一度載せた（予定に入れた）品は、次の収集の時にストックから外れる
- 候補の PR をマージしないまま、もう一度候補を頼むと、その PR は新しい内容で置き換わる
- 収集は無料の範囲だけ（YouTube の API は1日10,000の無料枠のうち約2,400を使う。AI の API は使わない）
- 確かめるのは GitHub のスマホアプリでよい。PR とお知らせ（Issue）の通知が届き、マージもアプリからできる

## PR で見るところ

PR の説明に、日ごとの候補（料理名・区分・札・元のタイトルとリンク・投稿日）が書いてある。

- **料理名（`dish`）**: 元のタイトルから自動で作った下書き。おかしければ `data/recipes.json` の該当する行を直す
  - 自動で落とすもの: 【】の飾り、ハッシュタグ（#shorts・#95 などの回数も）、「業務スーパーで発見」、「の作り方」。「〇〇」の作り方 のようにかぎかっこで料理名を示していれば、その中を使う。長い時は料理の言葉がある区切りだけを残す
  - 短冊（縦書き）では、長い料理名は文節の切れ目（「の」「と」「で」「＆」の後など）で自動で2行に分かれる。分け方がおかしければ、料理名の分けたい所に全角の「／」を入れる（例: `焼き鳥と／こんにゃくの甘辛照り焼き`）。「／」は短冊以外では表示されない
  - 半角の英数字・記号（& や 3 など）は、短冊では自動で全角にして縦向きに立てる
- **区分（`section`）**: 「未分類」なら、焼き物・揚げ物・煮物・炒め物・小鉢・〆 のどれかに直す
- **載せたくない**: その行を `data/recipes.json` から消してマージする（`data/seen.tsv` に残るので、二度と拾わない）

直し方がわからなければ、PR の URL を Claude に渡して「この PR の料理名を〇〇に直して」と頼めばよい。

## 最初に人がすること（1回だけ）

### 1. YouTube の API キーを作る

1. https://console.cloud.google.com/ を開き、プロジェクトを作る（名前は `gyosu-sakaba` など）
2. 「API とサービス」→「ライブラリ」で **YouTube Data API v3** を探して「有効にする」
3. 「API とサービス」→「認証情報」→「認証情報を作成」→「API キー」
4. できたキーの「キーを制限」で、「API の制限」を **YouTube Data API v3 だけ** にする
5. キーをコピーする（チャットやファイルには貼らない）

### 2. キーを GitHub に登録する

1. https://github.com/uniiqcode/gyosu-sakaba/settings/secrets/actions を開く
2. 「New repository secret」
3. Name に `YOUTUBE_API_KEY`、Secret にコピーしたキーを貼って保存

### 3. Actions が PR を作れるようにする

1. https://github.com/uniiqcode/gyosu-sakaba/settings/actions を開く
2. 一番下の「Workflow permissions」で **Read and write permissions** を選ぶ
3. **Allow GitHub Actions to create and approve pull requests** にチェックを入れて保存

### 4. GitHub Pages を有効にする

1. https://github.com/uniiqcode/gyosu-sakaba/settings/pages を開く
2. 「Build and deployment」の Source を **GitHub Actions** にする

### 5. 初回を手で動かす

1. https://github.com/uniiqcode/gyosu-sakaba/actions を開く
2. 「ページの公開」→「Run workflow」で、最初の101件のページを公開する（URL は `https://uniiqcode.github.io/gyosu-sakaba/`）
3. 「毎日の収集」→「Run workflow」で収集を試し、「7日分の候補を出す」→「Run workflow」で候補の PR が届けば完了

## 直したいとき

| 直したいこと | ファイル |
|---|---|
| 載せる・載せないの言葉、区分・札・調味料の言葉 | `config/rules.toml` |
| YouTube の検索語、RSS のフィード | `config/sources.toml` |
| 収集の時刻 | `.github/workflows/collect.yml` の `cron`（UTC で書く。日本時間 −9時間） |
| 何日分ずつ候補を出すか | Run workflow の時に日数を入れる（`propose.yml`。ふだんは7） |
| 候補の PR を作る残り日数 | `collect.yml` の最後のステップの `PROPOSE_AT`（今は4） |
| 自動でマージする残り日数 | `collect.yml` の最後のステップの `AUTOMERGE_AT`（今は1） |
| ページの見た目 | `site/template.html` |
| ロゴ・アイコン | `site/assets/`（作り直し方は `design/README.md`） |

ルールを変えたら `python3 -m unittest discover -s tests` で確かめる（GitHub Actions でも毎朝確かめている）。
