5.3.0以上のLobi SDKにアップデートする際の注意点まとめです。

## iOS(ネイティブ)・iOS Unity

特別な対応は必要ありません。

## Android(ネイティブ)

### ライブラリプロジェクトからの旧SDK削除

ディレクトリ構成やメソッド名、組み込み方が変更になっていますので、
一旦Lobiをlibrary projectから削除してください。

<a name="reduce-android-manifest"></a>
### AndroidManifest.xmlからの旧SDK削除

旧SDKと共通しているActivity等もありますが、パッケージ名が変更されているため、

組み込み先アプリの`AndroidManifest.xml`から、**`com.kayac.lobi.*`以下のactivity・service・receiverは一旦すべて削除してください**。

permissionについては、いままでのSDKから変更はないので、修正の必要はありません。

なお、5.3.0以降のSDKでは、client id・account basenameの設定もAndroidManifestに移っていますので、こちらについては別途、[最新のドキュメント](./Android-Implement-Native-SDK)を参考にしてください。

### Applicationの上書きが不要になります

旧SDKでは、`android.app.Application`を継承したクラスを作成し、そのなかでSDKの初期化を行う必要がありましたが、

5.3.0以降のSDKでは、これが不要になりました。Lobi SDKのメソッドを最初に呼び出す前に、どこかのActivityで`LobiCore.setup(Context context)` を実行すれば問題ありません。

そのため、Lobi SDKのために`Application`を上書きして組み込んでいた方は、これを削除しても問題ありません。(クラスの削除・`AndroidManifest`の`application`要素の`android:name`の削除)

以後、[最新のドキュメント](./Android-Implement-Native-SDK)を参考に組み込んでみてください。

## Android Unity

### Assets/Plugins/Androidの削除

5.3.0より前のSDKを導入されている方は、プロジェクトの`Assets/Plugin/Android/`以下にある、Lobi SDKのディレクトリを削除して下さい。

削除した後、最新のSDKの`Lobi.unitypackage`をimportすれば、Android用のソースコードを最新版にできるはずです。

### AndroidManifest.xmlの削除

`Assets/Plugins/Android/AndroidManifest.xml`というファイルを用意して頂いていたかと思いますが、**5.3.0以降のSDKでは、Unityでこのファイルを作成する必要はありません**。

Lobi以外のSDKやライブラリで使用していないのであれば、ファイルごと削除してしまってもかまいません。

Lobiの部分だけを削除したい場合は、[Android(ネイティブ)の場合](#reduce-android-manifest)を参考に、不要な部分を見つけて削除して下さい。

以後、[最新のドキュメント](./Android-Implement-Unity-SDK)を参考に組み込んでみてください。

## Cocos2d-x RecSDK

### Eclipseへの再インポート

ライブラリプロジェクトが分割されました。Eclipseへインポートした旧SDK（LobiRankingSDK）は削除してください。
新しい分割されたSDKをインポートして、ライブラリの依存関係を設定し直してください。

詳細は
[最新のドキュメント『Eclipseへのインポート』](./Android-Implement-LobiRecSDK-Cocos2d-x#eclipse%E3%81%B8%E3%81%AE%E3%82%A4%E3%83%B3%E3%83%9D%E3%83%BC%E3%83%88)
をご覧ください。

### AndroidManifest.xmlの再設定

旧SDKと共通しているActivity等もありますが、パッケージ名が変更されているため、

組み込み先アプリの`AndroidManifest.xml`から、**`com.kayac.lobi.*`以下のactivity・service・receiverは一旦すべて削除してください**。

なお、5.3.0以降のSDKでは、client id・account basenameの設定もAndroidManifestに移っています。

[ネイティブの場合](Android-Implement-Native-SDK#androidmanifest%E3%81%AE%E7%B7%A8%E9%9B%86)
同様に設定しなおしてください。

### Cocos2d-xのカスタムファイルの再上書き

Cocos2d-xカスタムファイルは`Android/LobiRec/cocos2dx/java`に移動されました。
ファイルに更新があるため、Cocos2d-xライブラリプロジェクトへの上書きを再度行ってください。

詳細は
[最新のドキュメント『Cocos2d-xライブラリプロジェクトのファイルを上書き』](./Android-Implement-LobiRecSDK-Cocos2d-x#cocos2d-x%E3%83%A9%E3%82%A4%E3%83%96%E3%83%A9%E3%83%AA%E3%83%97%E3%83%AD%E3%82%B8%E3%82%A7%E3%82%AF%E3%83%88%E3%81%AE%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB%E3%82%92%E4%B8%8A%E6%9B%B8%E3%81%8D)
をご覧ください。

### Lobi用Applicationの削除

旧SDKでは、`android.app.Application`を継承したクラスを作成し、そのなかでSDKの初期化を行う必要がありましたが、
5.3.0以降のSDKでは、これが不要になりました。

そのため、Lobi SDKのために独自の`Application`を用意していた場合は削除してください。(クラスの削除・`AndroidManifest`の`application`要素の`android:name`の削除)


### C++インタフェースの変更

includeファイルは`Android/LobiRec/cocos2dx/cpp`に移動されました。
以下のようにクラス名が変更されました。

- `KLMVideoCapture` -> `LobiRec/LobiAndroidRec`
- `KLRInterface` -> `LobiInterface`

また`KLRInterface`については関数名も変更され、
`LobiInterface.h`はiOSと共通に利用できるようになりました。

これらのファイルの置き換えと、

- `Classes` 内のLobiRec使用クラス
- `proj.android/jni/Android.mk`

に関して変更が必要です。

詳細は
[最新のドキュメント『LobiRecSDK用ファイルの追加』](./Android-Implement-LobiRecSDK-Cocos2d-x#3.1)
をご覧ください。
