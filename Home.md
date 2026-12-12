**サポートドキュメントです**

## アップデート方法

Claude Code で、以下の指示を実行してください。

```
テンプレート（https://github.com/toiee-kameda/claude1page-sys）の main を、このリポジトリの外の一時フォルダに取得し、その中の UPDATE.md の手順に従って、このリポジトリを更新してください
```


## Unsplash API キーの設定方法

macOS で、「このコンピュータ」で、設定アイコンが出ない場合（Claude Desktop Appのバージョン違い？）があります。その方は、「zsh(ゼットシェル)」に、環境変数を設定する方式を使います。以下の作業をしてください。

1. Unsplash の APIキー のページを開いておく
2. ターミナルを開く
3. 以下のコマンドを貼り付け、実行する
```
read "k?Unsplashのアクセスキーを貼り付けてEnter: " && touch ~/.zshrc && cp ~/.zshrc ~/.zshrc.bak && sed -i '' '/^export UNSPLASH_ACCESS_KEY=/d' ~/.zshrc && { [ -z "$(tail -c1 ~/.zshrc)" ] || echo >> ~/.zshrc; } && echo "export UNSPLASH_ACCESS_KEY='$k'" >> ~/.zshrc && unset k && echo "✅ 設定しました。ターミナルを開き直してください"
```
4. Unsplash の APIキーをコピーする
5. ターミナルに戻って、貼り付け（コマンド+v）。※ 何も表示されませんが、貼り付けられています
6. Enterを実行
7. ターミナルの再起動
8. 以下を実行し、設定したAPIキーが現れたらOK
```
echo $UNSPLASH_ACCESS_KEY
```
