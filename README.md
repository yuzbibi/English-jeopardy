# English Jeopardy（小学校外国語 復習ゲーム）

小学校5・6年生の外国語授業で使える Jeopardy 形式のクイズゲームです。ブラウザだけで動作します（GitHub Pages 公開対応）。

## ファイル構成
- `index.html` — ゲーム本体
- `images/` — 語彙問題で表示するイラスト
- `jeopardy_template.csv` — Google スプレッドシート用の問題ひな形

## フリー素材を入れる場合のファイル名（`images/` 内）
教科書から切り出していた以下の9枚は削除済みです。フリー素材の画像を同じ名前で `images/` フォルダに入れるとそのまま表示されます（`.jpg` を使う場合はスプレッドシートや ✏️ 編集画面でファイル名を変更してください）。

### 6年 2学期
- `images/sportsday.png`（運動会）

### 5年 2学期
- `images/g5_grandfather.png`（おじいさん）
- `images/g5_swim.png`（泳ぐ）
- `images/g5_piano.png`（ピアノを弾く）
- `images/g5_doctor.png`（医者）
- `images/g5_baker.png`（パン屋さん）
- `images/g5_soccer.png`（サッカー）
- `images/g5_cooking.png`（料理）
- `images/g5_ski.png`（スキー）

## GitHub Pages で公開する手順
1. GitHub で新しいリポジトリを作成します（例：`english-jeopardy`）。
2. このフォルダ内の `index.html`、`images/`、`jeopardy_template.csv`、`README.md` をアップロード（または `git push`）します。
3. リポジトリの **Settings → Pages → Branch** で `main`（`/ (root)`）を選んで **Save** します。
4. 数分後に表示される URL（`https://<ユーザー名>.github.io/<リポジトリ名>/`）から、どの端末・クロームブックでも開けるようになります。
