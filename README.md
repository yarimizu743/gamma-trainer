# γ計算トレーナー 配布手順

すべてオフラインで動きます。通信は一切しません。

## 方法1：ファイルをそのまま送る（いちばん簡単）
`gamma-trainer.html` を LINE やメールで送る。
受け取った学生はファイルを開くだけ（ブラウザで開く）。

## 方法2：Webに置いてホーム画面アプリにする（おすすめ）
このフォルダの中身（`index.html` `sw.js` `manifest.webmanifest` `icon-192.png` `icon-512.png`）を
静的ホスティングにそのまま置く。無料の例：
- GitHub Pages（リポジトリに置いて Settings → Pages で公開）
- Netlify Drop（https://app.netlify.com/drop にフォルダをドラッグ）
- 大学のWebサーバーの任意のフォルダ

学生は一度URLを開いて「ホーム画面に追加」（iPhone: 共有ボタン → ホーム画面に追加 / Android: メニュー → アプリをインストール）。
以後は電波のない手術室でも普通のアプリのように起動します。

## 更新するとき
`index.html` を差し替えたら `sw.js` の `CACHE='gamma-trainer-v1'` の番号を v2, v3… と上げる。
学生側は次にオンラインで開いたときに自動で新版に入れ替わります。
