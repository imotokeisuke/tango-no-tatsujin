# タンゴの達人 セットアップ手順

## 1. Firebaseプロジェクトを作る
1. https://console.firebase.google.com でプロジェクトを作成
2. 「ウェブアプリ(</>)」を追加 → 表示される設定値をコピー

## 2. ★設定値の入力場所★
このフォルダの **`firebase-config.js`** を開き、コピーした値で書き換えます（index.htmlは触らなくてOK）。
`databaseURL` は手順3でRealtime Databaseを作ると表示されるURLを使います。

## 3. Firebase側の設定
- Authentication → 始める → ログイン方法 → **匿名** を有効化
- Realtime Database → データベースを作成（ロケーションは asia-southeast1 推奨）
  → 「ルール」タブに **`database.rules.json` の中身をそのまま貼って「公開」**

## 4. GitHub Pagesで公開
1. GitHubで新しいリポジトリを作成
2. このフォルダの中身（index.html など全部）をリポジトリの直下にアップロード
3. Settings → Pages → Branch を `main` / `(root)` にして Save
4. `https://ユーザー名.github.io/リポジトリ名/` で遊べます
- 認証エラーが出たら: Authentication → 設定 → 承認済みドメイン に `ユーザー名.github.io` を追加

## 5. iPhoneに追加
Safariで開く → 共有 → ホーム画面に追加

## 補足
- 同時に遊べる部屋数に上限はなく、部屋番号ごとにデータが分かれます。6時間たった部屋は自動で削除されます。
- お邪魔に使う画像は index.html 冒頭の `IMGS` にURLを追加できます。
