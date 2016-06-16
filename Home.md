# /* Git&GitHubのメモ */
## Gitインストール

適当にインストール

## 参考URL

http://techacademy.jp/magazine/6235

## git コマンド

### ローカル : 現在いるディレクトリ配下をgit管理にする

`$ git init`

### ローカル : リモートリポジトリの設定

GitHubの自分のリポジトリページの右上の緑色のボタン「Clone or download」をクリックするとリモートリポジトリのURLが表示される

'$ git remote add origin リモートリポジトリのURL'

### ローカル : ファイルをgit管理に追加する & ファイルの修正をローカルリポジトリに反映

git管理ディレクトリにファイルを配置して

'$ git add ファイル名'

### ローカル : ファイルのコミット

「-m」はコミットログをつけるオプション

'$ git commit -m "コミットログコメント"'

### ローカル : 各ファイルの状態確認

'$ git status'

### ローカル : リモートの変更をローカルに反映

'$ git pull origin master'

### ローカル : ローカルでの変更をリモートに反映

'$ git push origin master'
