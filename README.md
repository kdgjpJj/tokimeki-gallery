# ときめきGallery ♡
超ときめき♡宣伝部の非公式ファン向けWebアプリ（PWA）。iPhone対応。

## 無料版：GitHub Pagesで使う
1. ZIPを展開。GitHubで新規リポジトリを作り、index.html、style.css、app.js、manifest.webmanifest、sw.js、icon-192.png、icon-512.png をリポジトリ直下へアップロード。
2. Settings → Pages → Deploy from a branch → main / (root) → Save。
3. 発行されたURLをSafariで開き、共有ボタン → ホーム画面に追加。
4. 初期状態は無料埋め込みモード。第三者の記事でリンクが確認できた実在の公式投稿6件を登録済み。投稿の現時点での公開・埋め込み可否は未検証。古い投稿も含む。設定で投稿URLとメンバーを追加可能。
5. 無料モードでは投稿内画像はX公式の埋め込みが操作を管理するため、画像タップはXへ移動する場合があります。カード下の「投稿詳細を見る」からアプリ内詳細へ。いいね順と返信の取得は無料モードでは利用できません。
6. 設定で「画面デモ」を選ぶと図形だけのカードをタップして詳細を確認できます。写真・実投稿・実数値ではありません。

## API版（実際の写真タップ・人気順・公開返信）
Node.js 22以上を推奨。依存ライブラリなし。
Xの開発者アカウント・対象APIの利用権限・必要なクレジットが必要。APIの利用条件や料金は https://docs.x.com/ を確認し、支出上限を設定してください。キーをGitHubやHTMLに公開しないでください。

Windows PowerShellでZIP展開先に移動し、次を実行：
```
$env:X_BEARER_TOKEN="ご自身のBearer Token"
node server.mjs
```
macOS/Linux：
```
X_BEARER_TOKEN='ご自身のBearer Token' node server.mjs
```
http://127.0.0.1:8787 を開き、設定で「X API連携」を選択して保存（同じサーバーならURL欄は空欄）。

スマホから利用するには、NodeサーバーをHTTPS対応ホスティングに配置する必要があります。GitHub PagesはNodeサーバーを実行できません。公開ホスティングでは HOST=0.0.0.0、PORT（サービス指定値）、X_BEARER_TOKEN（秘密環境変数）を設定し、node server.mjs を起動。公開する前にホスティング側で認証・アクセス制限を設けて、第三者のAPI利用と課金を防いでください。別サイトに置く場合は ALLOWED_ORIGIN にGitHub Pagesのオリジン（https://ユーザー名.github.io）を設定し、アプリの設定でAPIサーバーのHTTPS URLを入力します。CORSは認証の代わりになりません。公開サーバーには独自の認証を追加するまで個人利用に限定してください。

APIモードでは公式 @sendenbu_staff の直近7日間の画像付き投稿を最大100件取得し、本文の氏名・愛称で分類します。名前がないものは未分類、写真の人物認識はしません。ランキングは取得範囲内のいいね数順です。コメントは詳細で「公開返信を取得」を押して読み込み（直近7日間の最大100候補のうち直接返信、非公開・センシティブ指定は除外）。すべての返信や過去全期間を網羅するものではありません。API呼び出しは15分間メモリキャッシュ、サーバー全体で既定12回/時間に制限。MAX_API_CALLS_PER_HOUR で変更可能。アプリにはXへの書き込み機能はありません。保存するのは投稿ID・URL・分類等のみ。再表示時に公開状況が変わっている場合はXの埋め込みに従います。

## 出典と注意
- X 公式アカウント: https://x.com/sendenbu_staff
- X 埋め込み・表示要件: https://docs.x.com/developer-terms/display-requirements
- 検索: https://docs.x.com/x-api/posts/search/introduction
- 返信: https://docs.x.com/x-api/fundamentals/conversation-id
- 初期URLの掲載元: https://village-v.co.jp/everyday-life/028047/ 、https://ameblo.jp/chotokisen/entry-12808554501.html 、https://misatoaki.jp/choutokimekisendenbu-member-ranking/ 、https://greencity-event.com/ （該当記事）。
- 写真データの同梱はしていません。権利は各権利者に帰属します。実際の投稿表示はXの提供条件・ネット接続・公開状況に依存します。公開・再配布の際にはXの規約、投稿者の権利、必要な許諾を確認してください。
- API連携の実通信は認証情報がないため未検証です。画面・APIエラー処理・分類ロジックのローカル動作はテスト可能です。
