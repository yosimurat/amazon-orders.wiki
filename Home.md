## 参考資料・ライブラリ
https://qiita.com/katoy/items/2256ad7b59b8f59161cf
https://github.com/katoy/amazon-orders


## 準備作業
他、最低限のruby実行・開発環境が必要 

selenium-webdriverをインストール（Macの場合)
https://qiita.com/kochizufan/items/905165b92c7e70986f60
```
$ brew update
$ brew install selenium-server-standalone
$ brew install chromedriver
```

imagemagickのインストール （convertコマンドでPDF変換するのに必要）
```
$ brew install imagemagick
```

## 実行方法
Mac端末で実行 Chromeが自動起動して、画面キャプチャが自動で取られます。

```
$ mkdir screenshots
$ ruby amazon.rb {amazonメールアドレス} {パスワード}
$ convert -gravity north -background white  screenshots/order*.png screenshots/1.pdf
```


