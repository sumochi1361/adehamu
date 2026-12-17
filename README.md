# あでハムちゃん：自分のサイトとして公開する手順（GitHub Pages・無料）

このフォルダの6つのファイルを、そのままGitHub Pagesに置くだけで動きます。

- index.html（アプリ本体）
- manifest.webmanifest（ホーム画面に追加したときの名前・アイコンの設定）
- sw.js（一度開けば電波がなくても開けるようにするファイル）
- icon-192.png / icon-512.png / apple-touch-icon.png（アイコン）

README.md（この手順書）はアップロードしなくても大丈夫です。

## 1. GitHubのアカウントを作る
https://github.com で「Sign up」から無料アカウントを作ります。
ここで決めるユーザー名がアドレスに入ります（例：ユーザー名が hamu なら https://hamu.github.io/…）。

## 2. 置き場所（リポジトリ）を作る
1. 右上の「＋」→「New repository」
2. Repository name に `adehamu` と入力
3. 「Public」を選ぶ（無料プランで公開できるのは Public だけです）
4. 「Create repository」

## 3. ファイルをアップロードする
1. できた画面の「uploading an existing file」をクリック
2. このフォルダの6つのファイルをまとめてドラッグ＆ドロップ
3. 下の「Commit changes」を押す

## 4. 公開する
1. リポジトリの「Settings」→ 左の「Pages」
2. 「Build and deployment」の Source を「Deploy from a branch」
3. Branch を「main」「/(root)」にして「Save」
4. 1〜2分待つと、上に `https://ユーザー名.github.io/adehamu/` が表示されます。これがアプリのアドレスです。

## 5. 友達に送る・iPhoneで使う
- 上のアドレスをLINEで送ればOKです。
- iPhoneでは、Safariで開いて「共有ボタン（□↑）」→「ホーム画面に追加」。以後はホーム画面のアイコンから開いてもらうと、記録がその端末にずっと残ります。アプリの中にもこの案内が出ます。

## 6. いまのClaude版からの引っ越し
1. Claude版を開いて「せってい」→「引き継ぎコード」→「コードをコピー」
2. 新しいサイトを開き、最初の画面の「前の記録がある人（引き継ぎコードで続きから）」に貼って「読み込む」
ハムスター・ポイント・タスク・もちもの・ともだちが、そのまま引き継がれます。

## 7. あとからアプリを更新するとき
新しい index.html を、同じリポジトリに「Add file」→「Upload files」で上書きアップロードして「Commit changes」。数分で反映されます。

## 知っておいてほしいこと
- 記録はそれぞれの端末の中に保存されます。機種変更のときは「せってい」の引き継ぎコードを使ってください。
- iPhoneのSafariは、ホーム画面に追加せずに使っていて、しばらく（7日ほど）サイトを開かないと、記録を消すことがあります。ホーム画面に追加して使うのがおすすめです。
- GitHub Pagesは無料ですが、商売（有料販売など）のためのサイトには使えない決まりです。
