# プラスカーポート LP

2026-10-23: SNS別の入口を追加。掲載用URLと現在のLINE導線は[SNS-LINKS.md](SNS-LINKS.md)を参照。以下の2026-09-29・09-30のLIFF直行の説明は以前の導線の記録。

プラスカーポートの静的ランディングページです。ビルドは不要で、GitHub Pagesからそのまま公開できます。

**次の担当者は最初に[引継ぎメモ](HANDOFF.md)を読んでください。** 価格シミュレーター・LIFF相談のソースと全体引継ぎ書は、別の非公開リポジトリ[`plus-carport-consult`](https://github.com/michishirube-consulting/plus-carport-consult)にあります。

公開サイト：https://michishirube-consulting.github.io/plus-carport/

運営者は、みちしるべコンサルティング株式会社です。プラスカーポートはWeb集客・相談受付・条件整理を担う窓口であり、現地調査、見積もり、契約、施工、保証・アフターサービスは、地域の加盟店・提携施工店が担当します。現在の相談対応エリアは、福岡県を中心とした九州エリア、東海エリア、関東エリアです。

2026-09-21：オーダーカーポートの4つのプラン例を掲載しています。画像は参照写真を入力せず新規生成したもので、「施工実績」とは表示していません。一般住宅になじむ新設カーポートとして、バイクガレージ併設、軽トラック・農具の倉庫併設、屋上デッキ、玄関までつながる屋根を紹介しています。各カードには設計で合わせるポイントを記載し、相談ボタンからプラン別の確認事項と相談文へ引き継ぎます。

2026-09-23：120点ステップとして、ロゴ由来の青を軸にスマホと下層セクションのデザインを統一しました。`public/lp-120.css` は既存CSSの後から読み込む追加レイヤーです。図解は `public/assets/clearance-guide-120.svg`、最後の暮らしの写真はオリジナルのAI生成イメージ `public/assets/final-lifestyle-120.jpg` です。実施工写真・実際の顧客の写真とは表示していません。変更前のローカルコピーは隣の `public-backup-before-120/` に保存してあります。GitHub上ではこの更新の直前コミットへ戻すことで復元できます。

2026-09-29：構成と導線を整理しました。変更前の状態は、この変更の直前のコミットへ戻すことで復元できます。

- LINE のボタンはすべて LIFF の相談画面を直接開きます（以前は多くのボタンがページ途中の相談欄へ移動するだけでした）。カードから押した場合は `plan=two-car` のように見ていたプランを付けて渡します（下の「LINE相談 URL」）。
- 重複していた「設置費用の考え方」は「選ばれる理由」（`#cost`）に、「相談から施工まで」は「相談・施工の運営体制」にまとめました。「相談文をつくってコピーする」欄と `planner.js` は、LIFF の相談画面と二重になるため外しました。
- ファーストビューのスマホの大見出しを PC と同じ「停めやすさから、カーポートを選ぶ。」に、2つ目のボタンを価格シミュレーターへの直接リンクにしました。
- 見出し・ボタン・短い説明文には、文節の切れ目に改行候補の `<wbr>` を入れています（iPhone の Safari で「聞かせてくださ／い。」のような改行を防ぐため）。文言を変えたら `tools/add-wbr.py` を実行し直してください。
- 11枚あった CSS は読み込み順どおり `public/lp.css` 1枚にまとめ、どの要素にも当たらない指定を除きました。写真は WebP に変え（`hero-editorial-fidelity.jpg` だけは OGP 用に JPG を残す）、使っていない画像を削除しました。ユーザー提供の参考画像は `design/` にあります。

2026-12-23：最初の画面と、値段・LINE・見積もりの見せ方を組み直しました。LINE の行き先・SNS 別の入口・検索向けの設定は変えていません。

- 最初の画面は、写真の上に題と2つのボタン（「LINEで無料相談」「本体価格を調べる」）を置く形です。画像は `public/assets/first-view-20261223.webp`（既存の `final-lifestyle-120.webp` をスマホ用に切り出し、下を舗装の柄で伸ばしたもの）と `first-view-ground-20261223.webp` です。新しく生成した画像はありません。
- 右上のメニューは `.first-view-menu`、下に付いてくるボタンが出る位置の基準は `.first-view-actions` です。クラス名を変えるときは `public/script.js` も直してください。
- 本体の参考価格（税込）の表は、価格シミュレーターの表示（2026-12-22）を写したものです。**シミュレーターの価格を変えたら、`public/index.html` の表（`.k-ledger`）・足し算の表（`.k-sum`）・画面の写真（`consult-screen-price-20261222.webp`）と日付も直してください。**
- 「停めやすさ」の3つの章を1つにまとめ、確認の項目は開閉式にしました。オーダーの4つのプラン例は一覧にし、それぞれの相談リンク（`plan` 付き）は残しています。
- LINE に進むボタンの言葉は「LINEで無料相談」、価格シミュレーターは「本体価格を調べる」にそろえました。
- 追加した見た目は `public/lp.css` の最後の「2026-12-23」の部分です。使わなくなった画像（`estimate-editorial-120b.webp`・`parking-plan-photo-120b.webp`・`prepurchase-checks-reference-20260924.webp`）は残してあります。
- 改行候補の `<wbr>` は、新しい文言には手で入れました。

## GitHub Pagesで公開する

既存リポジトリの`main`へプッシュすると、`.github/workflows/pages.yml`が`public/`をGitHub Pagesへ配信します。新しいリポジトリの作成やPages設定のやり直しは不要です。変更前後は[引継ぎメモ](HANDOFF.md)の確認事項に沿って、特にスマホ表示・LINEリンク・計測を点検してください。GitHubの**Actions**で`Deploy Plus Carport to GitHub Pages`の結果を確認します。

## 一般公開前に必ず設定する項目

現在は確認用です。GitHubへアップロードしても、次の設定が終わるまではHTMLの `noindex` により検索エンジンへ登録されない構成です。クローラーが `noindex` を確認できるよう、`robots.txt` ではページのクロール自体は許可しています。

### 1. LINE相談 URL

`public/index.html` の連絡先設定は、現在LIFFの相談画面を開きます。

```html
<script id="contact-config" type="application/json">{"lineUrl":"https://liff.line.me/2008296342-NND2cbRC?mode=direct"}</script>
```

LIFF IDや遷移先を変更する場合は、LINE Developersと別リポジトリの相談アプリ側の設定も合わせて確認してください。LINE公式の友だち追加・UTAGEの配信設定とは別です。

`data-line-direct` を付けたリンクは、`public/script.js` がこの URL に書き換えます。`data-plan` があるリンクは `plan` を付けて開きます（例：`…?mode=direct&plan=two-car`）。値は `one-car`・`two-car`・`bike`・`truck`・`deck`・`entrance`・`custom`・`budget` です。相談アプリ側がこの値を読んで最初の選択を済ませます。読まない版の相談アプリでも、`plan` は無視されるだけで相談はできます。

### 2. 公開前に確定する事業情報

- 実施工写真
- 条件と税込表記を伴う実価格
- みちしるべコンサルティング株式会社の所在地・代表者名・個人情報問い合わせ先
- 実際の保証・資格・施工実績
- 加盟店募集の専用問い合わせ先

確認できていない実績、価格、口コミ、保証は追加しないでください。

### 3. 検索エンジンへの公開

上記の確認後、`public/index.html` のrobots指定を次へ変更します。

```html
<meta name="robots" content="index,follow,max-image-preview:large" />
```

`public/robots.txt` は変更不要です。GitHub Pagesのプロジェクトサイトでは、オリジン直下の `/robots.txt` は別リポジトリの管理範囲になるため、このファイルだけにインデックス制御を依存しないでください。検索公開の切り替えは上記のHTML robots指定で行います。サイトマップは `public/sitemap.xml` です。

## ローカル確認

Pythonが利用できる場合は、リポジトリのルートで次を実行します。

```sh
python3 -m http.server 4173 -d public
```

ブラウザで `http://127.0.0.1:4173/` を開きます。

## ファイル構成

- `public/index.html` — LP本体と検索向け情報
- `public/lp.css` — LP本体のデザイン（後ろに書いた指定ほど優先。変更はファイルの最後に足す）
- `public/styles.css` — プライバシーポリシー・加盟店募集ページのデザイン
- `public/script.js` — CTA・LINE接続・計測イベント
- `public/privacy.html` — 個人情報の利用目的と施工店への情報提供方針
- `public/partners.html` — 加盟店・施工パートナー募集ページ
- `public/robots.txt` — クロール方針とサイトマップURL
- `public/sitemap.xml` — 公開URLのXMLサイトマップ
- `public/assets/` — ロゴと画像（表示用は WebP。`hero-editorial-fidelity.jpg` は OGP 用）
- `design/` — リッチメニューのデザインと、ユーザー提供の参考画像（公開はされない）
- `tools/add-wbr.py` — 見出しなどに文節の改行候補 `<wbr>` を入れ直す（`python3 -m pip install budoux` のあと `python3 tools/add-wbr.py public/index.html`）
- `.github/workflows/pages.yml` — GitHub Pages自動公開

## 公開時の注意

- LINEのボタンクリックは問い合わせ完了ではありません。実際に届いた初回相談数を主KPIとして管理してください。
- ページ内イベントは `dataLayer` に追加されますが、GA4やGTM自体は接続されていません。イベントは `line_outbound_click`（LINE ボタン。`cta_position` と `carport_plan` 付き）と `price_simulator_click`（価格シミュレーターへのリンク）です。
- 既存の住宅・カーポート画像は完成イメージです。オーダー欄の4枚はAI生成の設計イメージです。実績として紹介する際は、施工主体と掲載許可を確認した実写真に差し替えてください。
- 施工店へ相談者の個人データを提供する場合は、事前に本人同意を取得し、法令に従って提供記録を作成・保存してください。
- `public/privacy.html` は現行の事業モデルに合わせた公開用原案です。正式公開前に所在地・代表者・問い合わせ先を追記し、必要に応じて専門家の確認を受けてください。
