5.3.0以上のLobi SDKにアップデートする際の注意点まとめです。
### iOS (ネイティブ)

特別な対応は必要ありません。

### Android (ネイティブ)

ディレクトリ構成やメソッド名、組み込み方が変更になっていますので、
一旦Lobiをlibrary projectから削除した上で、
最新のドキュメントを参考に組み込んでみてください。

### Unity

5.3.0より前の、Ranking・REC SDKを導入されている方は、
一旦プロジェクトから `Assets/Plugin/Android/LobiRankingRecSDK` を削除してから、
最新の`Lobi.unitypackage`を開いて下さい。

### Cocos2d-x

AndroidのCocos2d-x版SDKは、**5.3.0では非対応となっております**。
こちらは近日のアップデートで、対応予定です。