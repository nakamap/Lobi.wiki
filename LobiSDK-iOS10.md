LobiSDKをiOS10SDKで動作させる方法です。

※ iOS9SDKでビルドしたアプリをiOS10で動作させる場合、下記対処は不要です

## 全SDK共通

#### Info.plist へカメラ・写真利用に関するUsageDescriptionを追加
##### （例） XcodeプロジェクトのInfo.plistにカメラ・写真利用のUsageDescriptionを設定する場合
```
<key>NSCameraUsageDescription</key>
<string>プロフィールの画像設定に使用するため、カメラを利用します。</string>
<key>NSPhotoLibraryUsageDescription</key>
<string>画像投稿又はプロフィールの画像設定に使用するため、写真を利用します。</string>
```

- 上記の設定がない状態で、Xcode8でビルドしたアプリをiOS10で実行すると、   
アプリのカメラ・写真利用時に**クラッシュ**します。（注意！）
- UsageDescription文字列はInfoPlist.stringで多国語対応ができます。   
この場合はInfo.plistのUserDescriptionより優先されます。

##### （例） XcodeプロジェクトのInfo.plistに写真利用のUsageDescriptionを設定した例
```
<key>NSPhotoLibraryUsageDescription</key>
<string>画像投稿又はプロフィールの画像設定に使用するため、写真を利用します。</string>
```
##### （例） 英語版を設定する場合 ： `en.lproj/InfoPlist.string` ファイルの例
```
/* Localized versions of Info.plist keys : eg. English */
NSPhotoLibraryUsageDescription="We use your photos to set profile image";
```

## LobiRec

#### Recの場合は Info.plist へカメラ・マイク利用に関してUsageDescriptionを追加
##### （例） XcodeプロジェクトのInfo.plistにマイク利用のUsageDescriptionを設定する場合
```
<key>NSMicrophoneUsageDescription</key>
<string>音声を録音するため、マイクを利用します。</string>
<key>NSCameraUsageDescription</key>
<string>実況用ワイプのため、カメラを利用します。</string>
```

- 実況用にマイク機能が有効(micEnableがtrue)の場合、マイクUsageDescription追加は必須です。   
- 実況用にワイプ機能が有効(hideFaceOnPreviewがfalse)の場合、カメラUsageDescription追加は必須です。   
- 上記の設定がない状態で、Xcode8でビルドしたアプリをiOS10で実行すると、   
録画開始時に**クラッシュ**します。（注意！）
- UsageDescription文字列はInfoPlist.stringで多国語対応ができます。   
この場合はInfo.plistのUserDescriptionより優先されます。

