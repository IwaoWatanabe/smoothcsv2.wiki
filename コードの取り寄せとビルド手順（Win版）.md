こちらは Windows環境でのビルドと動作確認の手順になります。

## 前提条件

- JDK8の導入済
- ビルドには gradle を利用

gradle を個別に導入せずともパッケージ zip ファイルをファイルを取り寄せて所定の場所に配置する感じです。

## コードの取り寄せ

依存プロジェクトがあります。並行して取り込みます。

```cmd
git clone https://github.com/IwaoWatanabe/smoothcsv-rw.git
git clone https://github.com/IwaoWatanabe/smoothcsv2.git
```

## gradle の取り寄せ

```
mkdir c:\dd\
cd c:\dd
wget https://services.gradle.org/distributions/gradle-5.4.1-bin.zip
```

この場所に取り寄せるのは、`gradle-wrapper.properties` ファイルにその旨の記載があるからで、これを調整すればその必要はありません。
しかしながらローカルに取り寄せることで、２回目以後はオフライン稼働が可能となり、繰り返しビルド操作する上では動作は早くなります。

```
distributionUrl=file:///C:/dd/gradle-5.4.1-bin.zip
```

## ビルド(Windows向け)

オリジナルの作者は macOSで開発されていたようですが、windows向けの定義も含まれていました。
なお macOS版は macOSで操作しないと、JARパッケージが不足してビルドできません。

```cmd
cd smoothcsv2
gradlew.bat :smoothcsv-launcher-win:jar
```

そのまま実行も可能で、 `jar` ターゲットを `run` ターゲットに変えるだけです。

