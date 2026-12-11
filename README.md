# MarketNest まとめサイト ― 公開手順（Praxis用）

このフォルダ一式が、GitHub Pages公開用の完成品です（2026-12-11構築）。
公開先アカウント：**marketnestluxe-droid**（現状：公開リポジトリ0件）
接続中のGitHub（Stratum側）からはこのアカウントへ書き込めないため、公開は下記の1回だけの手順が必要です。

## Praxisの手順（1回だけ・約5分）

1. ブラウザで GitHub に **marketnestluxe-droid** としてサインインする
   - 専用Gmail：marketnest.luxe@gmail.com
   - ※ Museのブラウザでやる場合は、専用プロファイルでサインイン画面を用意し、メールアドレスを pre-fill してから渡します（パスワード入力はPraxisのみ）
2. 新しいリポジトリを作成する
   - Repository name：`marketnestluxe-droid.github.io`
   - Public を選択、それ以外は初期値のまま Create
3. このフォルダのファイル一式をアップロードする
   - リポジトリ画面 → Add file → Upload files → 下記7ファイルを入れて Commit
   - `index.html` / `market.html` / `indicators.html` / `design.html` / `notes.html` / `style.css` / `.nojekyll` / `sitemap.xml` / `robots.txt`
   - （README.md はアップしても害はありません）
4. Settings → Pages で、Source が「Deploy from a branch / main / (root)」になっていることを確認する（通常は自動で有効）
5. 数分後、 https://marketnestluxe-droid.github.io/ が開けば公開完了

公開後にClaude側でやること：公開URLの読み戻し確認（全ページ表示・note導線5本のリンクと価格の一致・免責の有無）をして報告します。「手順5まで終わった」と一言もらえれば即確認します。

## サイトの約束（設計書どおり）
- 数字は一次情報で確認したものだけ、日付と出典を併記。確認できない数字は載せない
- 個別銘柄の推奨・売買の指示・個人への投資助言は入れない
- 全ページに免責（ヘッダー帯＋フッター全文）
- 収益保証の表現は使わない
- 有料note導線5本は、2026-12-11にnote公開ページ／公開APIで実在と価格を確認したURLのみ使用
- Xの自動化なし、x.comには触れない
