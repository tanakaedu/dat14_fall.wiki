# GitHubのPagesを使う

## GitHub Pagesの作り方
- Githubにログインする(アカウントを作成していなければ作成)
- ページを持たせるリポジトリを作成するか、選択する。
- [branch:master]とあるドロップダウンをクリックして、[gh-pages]という名前のブランチを作成する。
- [+]ボタンを押してindex.htmlファイルを追加。
- index.htmlにコードを書いてコミット。
- http://_username_.github.io/_repository_でアクセスできる。


# milkcocoaを使ってみる
- milkcocoa用のPagesを上記の手順でGitHubに作成する。
- GitHubにindex.htmlを追加して、milkcocoaのチュートリアルのindex.htmlを貼り付けてコミット。
- 同様にして、main.jsを作成して、コピー。
- [milkcocoaのページ](https://mlkcca.com/)を開く。
- milkcocoaに登録して、新しいアプリを登録するか、作成済みのアプリを開く。
- アプリの概要を開き、MilkCocoa APIを利用するためのScriptのタグをコピー。
- コピーしたタグを、GitHubのmain.jsの1行目に上書き。
- main.jsをコミット。

以上で、githubのpages上でmilkcocoaのサンプルが動作する。

