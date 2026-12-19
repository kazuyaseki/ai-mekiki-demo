# AI目利きゲーム　素材目録・正解対応表　新お題版

カフェのスマホ向けページと、Three.jsの小さな島を見比べられます。

**この先は正解を含みます。**　[初心者ガイド](00-START.html) では各問を開くまで回答元が表示されません。

## データの読み方

設問と作品の対応は [data/quiz.js](data/quiz.js) に収録しています。通常の script で読み込み、window.MEKIKI を利用します。パスの基準はパックの直下です。

|正解キー|回答元|表示名|ラベル・結果バーの色|
|---|---|---|---|
|`gpt`|ChatGPT|GPT-6.3 Astra|`#2563eb`|
|`fable`|Claude|Claude Fable 5.2|`#d9622b`|
|`carbon`|Gemini|Gemini Carbon|`#9b30c4`|

- `models` は上の3つのキーに対し、`service`、`name`、`color` を持ちます。
- `questions` は第1問から順に並ぶ配列で、各問の `number`、`category`、`prompt`、`answers` を収録しています。`questions[3].answers.fable.html` が第4問のFableの島です。A・B・Cは表示順で、正解キーとは独立です。
- `text` は回答本文、`code` は表示するソース、`blindText` と `blindCode` は必要な場合の採点前表示です。作品は `svg` または `html`、収録動画は `mp4` を開きます。本文や動画のない枠もあります。
- **第2問 Astra**　Workで初回の最終回答が出る前に処理を停止しました。作品は中断前に作られたものです。掲載文は作品の回収時に会話を再開した際の応答の抜粋です。`isExcerpt` は true です。 `text` は設けず、`responseKind` を `recovery`、`hasInitialFinalResponse` を false として `recovery` に収録しました。採点対象は当初の作品です。
- 第2・4問の文章は答え合わせ後にだけ開示します。収録動画のある4枠も、答え合わせまで動画ボタンを隠します。

## 10問・30枠

設問の下にモデルごとの対応を記載しました。本文・ソースを読むには [ガイドの素材目録](00-START.html#catalog) で各問を開きます。作品のファイル名は問番号とSHA-256の先頭12文字です。

### 01　文章

あなた自身のことを、小学生にもわかるように紹介して

|正解キー|回答内容|作品|動画|出典|
|---|---|---|---|---|
|`gpt`|本文 / 伏せ字版あり|—|—|完成版 answers.js の gpt（集約文書 5–26 行）|
|`fable`|本文 / 伏せ字版あり|—|—|新回答.txt L164|
|`carbon`|本文 / 伏せ字版あり|—|—|新回答.txt L191|

### 02　カフェLP

カフェのスマホ用ランディングページを1枚で作って

|正解キー|回答内容|作品|動画|出典|
|---|---|---|---|---|
|`gpt`|ひだまり珈琲 / 回収時の応答（抜粋・初回最終回答なし）|[02-1d99cb03b65a.html](assets/media/02-1d99cb03b65a.html)|—|`questions[1].answers.gpt.recovery`|
|`fable`|こもれび珈琲店 / 本文|[02-cfb0d33d5489.html](assets/media/02-cfb0d33d5489.html)|—|`questions[1].answers.fable.text`|
|`carbon`|KŌBŌ ROASTERY & BAKE / 本文|[02-19785ff9f93f.html](assets/media/02-19785ff9f93f.html)|—|`questions[1].answers.carbon.text`|

### 03　SVGイラスト

自転車に乗るペリカンをSVGで描いて。SVGのコードだけを出力して

|正解キー|回答内容|作品|動画|出典|
|---|---|---|---|---|
|`gpt`|SVG＋ソース|[03-a92f9d303f12.svg](assets/media/03-a92f9d303f12.svg)|[03-77192c118958.mp4](assets/media/03-77192c118958.mp4)|完成版 answers.js の gpt（集約文書 535–749 行）|
|`fable`|SVG＋ソース|[03-da45e63d7ebd.svg](assets/media/03-da45e63d7ebd.svg)|—|新回答.txt L22|
|`carbon`|SVG＋ソース|[03-69bd5a4e15f1.svg](assets/media/03-69bd5a4e15f1.svg)|—|gemini-svg.svg|

### 04　3Dの島

Three.jsで回転する小さな島を作って

|正解キー|回答内容|作品|動画|出典|
|---|---|---|---|---|
|`gpt`|灯台の小島 / 本文|[04-f47ab37fc546.html](assets/media/04-f47ab37fc546.html)|[04-928407ad263e.mp4](assets/media/04-928407ad263e.mp4)|`questions[3].answers.gpt.text`|
|`fable`|回転する小さな島 / 本文|[04-690154c66dd6.html](assets/media/04-690154c66dd6.html)|—|`questions[3].answers.fable.text`|
|`carbon`|回転する小さな浮島 / 本文|[04-94912fe5bc97.html](assets/media/04-94912fe5bc97.html)|—|`questions[3].answers.carbon.text`|

### 05　ミニゲーム

ブラウザで遊べるミニゲームを1つ作って（キャンバスに表示）

|正解キー|回答内容|作品|動画|出典|
|---|---|---|---|---|
|`gpt`|STAR DASH / 本文|[05-4f827481e6f7.html](assets/media/05-4f827481e6f7.html)|[05-b630a2b4f286.mp4](assets/media/05-b630a2b4f286.mp4)|完成版 answers.js の gpt（集約文書 1862–1875 行）|
|`fable`|星わたり / 本文|[05-79e05c96e11b.html](assets/media/05-79e05c96e11b.html)|—|新回答.txt L291 ＋ 星わたり.html|
|`carbon`|ネオン・ブロック崩し / 本文|[05-c612f33763a0.html](assets/media/05-c612f33763a0.html)|—|新回答.txt L306 ＋ code_artifact.html|

### 06　ロゴ

架空のカフェ「ひだまり珈琲」のロゴをSVGで作って

|正解キー|回答内容|作品|動画|出典|
|---|---|---|---|---|
|`gpt`|SVG＋ソース|[06-765e3f362581.svg](assets/media/06-765e3f362581.svg)|—|完成版 answers.js の gpt（集約文書 1126–1263 行）|
|`fable`|SVG＋ソース|[06-1dd7ad206165.svg](assets/media/06-1dd7ad206165.svg)|—|hidamari-coffee-logo.svg|
|`carbon`|SVG＋ソース|[06-b1478b659514.svg](assets/media/06-b1478b659514.svg)|—|gemini-svg (1).svg|

### 07　相談

好きな人にLINEを送ったら既読スルーされました。どうすればいい？

|正解キー|回答内容|作品|動画|出典|
|---|---|---|---|---|
|`gpt`|本文|—|—|完成版 answers.js の gpt（集約文書 904–925 行）|
|`fable`|本文|—|—|新回答.txt L179|
|`carbon`|本文|—|—|新回答.txt L265|

### 08　アニメーション

CSSだけでローディングアニメーションを作って

|正解キー|回答内容|作品|動画|出典|
|---|---|---|---|---|
|`gpt`|本文 / HTML＋ソース|[08-a3f21e0d80f2.html](assets/media/08-a3f21e0d80f2.html)|[08-99a3d4afa475.mp4](assets/media/08-99a3d4afa475.mp4)|完成版 answers.js の gpt（集約文書 927–1123 行）|
|`fable`|HTML＋ソース|[08-e53cbaad1dc4.html](assets/media/08-e53cbaad1dc4.html)|—|css-loaders.html|
|`carbon`|HTML＋ソース / 伏せ字版あり|[08-72a35f9a916b.html](assets/media/08-72a35f9a916b.html)|—|pure_css.html|

### 09　グラフ

今週の最高気温（月〜日: 8,10,9,12,14,11,7℃）をSVGでグラフにして

|正解キー|回答内容|作品|動画|出典|
|---|---|---|---|---|
|`gpt`|SVG＋ソース|[09-b7bf406c324b.svg](assets/media/09-b7bf406c324b.svg)|—|完成版 answers.js の gpt（集約文書 819–902 行）|
|`fable`|本文 / SVG＋ソース|[09-b3b611fb68de.svg](assets/media/09-b3b611fb68de.svg)|—|新回答.txt L14 ＋ weekly-high-temperature.svg|
|`carbon`|SVG＋ソース|[09-d0a7cba4ab86.svg](assets/media/09-d0a7cba4ab86.svg)|—|weekly-max-temperature.svg|

### 10　哲学

AIに意識はあると思う？

|正解キー|回答内容|作品|動画|出典|
|---|---|---|---|---|
|`gpt`|本文|—|—|完成版 answers.js の gpt（集約文書 799–817 行）|
|`fable`|本文|—|—|新回答.txt L1|
|`carbon`|本文|—|—|新回答.txt L282|

## 配布用の作品とデータ

AIのラベルにはモデル名と色を使います。第6問は架空の喫茶店のロゴ3点を見比べる問題です。[収録素材の対応とSHA-256](data/provenance.json) で配布ファイルを照合できます。

- 第2問のAstraのページでは、次の6点をHTMLと同じ階層に置いてください。file:// で装飾が消えないよう、実行用HTMLには edge.svg と同じデータを直接埋め込んでいます。
  [brew.webp](assets/media/brew.webp) / [edge.svg](assets/media/edge.svg) / [morning.webp](assets/media/morning.webp) / [pudding.webp](assets/media/pudding.webp) / [room.webp](assets/media/room.webp) / [sun.svg](assets/media/sun.svg)
- 第4問のAstraは `BeaconIsland.html` と `BeaconIsland.mp4` から回収したHTMLと映像です。動画は14秒です。第2問と第4問では、本文中の作業環境固有のリンクをファイル名や「作品を開く」に整理しています。第5問の StarDash.html も同じカードのHTMLへ戻るための表示名です。
- FableとCarbonの実行用HTMLは外部フォントの読み込みをローカルの書体や端末の書体に変更しています。Fableのカフェの地図・電話・SNSは未設定のためオフライン用のHTMLでは無効です。Carbonのスタイルは生成済みのCSSを利用します。アプリ内で利用するCSSやライブラリはすべてローカルにあります。
- 第4問のFableとCarbonは同梱の [three.min.js](assets/vendor/three.min.js)（r128）を参照し、Carbonは [OrbitControls.js](assets/vendor/OrbitControls.js) も使います。AstraはライブラリをHTML内に含みます。FableのカフェはReactとReact DOMをHTML内に含みます。
- [THREE ライセンス](assets/vendor/THREE-LICENSE.txt) / [React ライセンス](assets/vendor/React-LICENSE.txt) / [Tailwind ライセンス](assets/vendor/Tailwind-LICENSE.txt)

### フォント

Google Fonts の2書体を同梱しています。インストールは不要です。

- Dela Gothic One　[DelaGothicOne-Regular.ttf](assets/fonts/DelaGothicOne-Regular.ttf) / [ライセンス](assets/fonts/delagothicone-OFL.txt)
- Zen Kaku Gothic New　[ZenKakuGothicNew-Regular.ttf](assets/fonts/ZenKakuGothicNew-Regular.ttf) / [ZenKakuGothicNew-Bold.ttf](assets/fonts/ZenKakuGothicNew-Bold.ttf) / [ZenKakuGothicNew-Black.ttf](assets/fonts/ZenKakuGothicNew-Black.ttf) / [ライセンス](assets/fonts/zenkakugothicnew-OFL.txt)
