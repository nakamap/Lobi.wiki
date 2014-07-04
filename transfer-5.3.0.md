5.3.0以上のLobi SDKにアップデートする際の注意点まとめです。

## iOS(ネイティブ)・iOS Unity

特別な対応は必要ありません。

## Android(ネイティブ)

### ライブラリプロジェクトからの旧SDK削除

ディレクトリ構成やメソッド名、組み込み方が変更になっていますので、
一旦Lobiをlibrary projectから削除してください。

### AndroidManifest.xmlからの旧SDK削除

旧SDKと共通しているActivity等もありますが、パッケージ名が変更されているため、

組み込み先アプリの`AndroidManifest.xml`から、**`com.kayac.lobi.*`以下のactivity・service・receiverは一旦すべて削除してください**。

permissionについては、いままでのSDKから変更はないので、修正の必要はありません。

以後、[最新のドキュメント](./Android-Implement-Native-SDK)を参考に組み込んでみてください。

## Android Unity

5.3.0より前の、Ranking・REC SDKを導入されている方は、
一旦プロジェクトから `Assets/Plugin/Android/LobiRankingRecSDK` を削除してから、
最新の`Lobi.unitypackage`を開いて下さい。

## Cocos2d-x

AndroidのCocos2d-x版SDKは、**5.3.0〜5.3.1では非対応となっております**。
こちらは近日のアップデートで、対応予定です。