LobiSDKをiOS10SDKで動作させる方法です。

※ iOS9SDKでビルドしたアプリをiOS10で動作させる場合、下記対処は不要です

## 全SDK共通

#### Info.plist へカメラ・写真利用に関するUsageDescriptionを追加
######（例） XcodeプロジェクトのInfo.plistにカメラ・写真利用のUsageDescriptionを設定する場合
```
<key>NSCameraUsageDescription</key>
<string>プロフィールの画像設定に使用するため、カメラを利用します。このメッセージは1回のみ表示されます。</string>
<key>NSPhotoLibraryUsageDescription</key>
<string>画像投稿又はプロフィールの画像設定に使用するため、写真を利用します。このメッセージは1回のみ表示されます。</string>
```
<span style="color:red; font-size:2em;">
- 上記の設定がない状態で、Xcode8でビルドしたアプリをiOS10で実行すると、アプリのカメラ・写真利用時に**クラッシュ**します。
</span>
<span style="font-size:2em;">
- カメラと写真の利用に関するUsageDescription文字列は、InfoPlist.stringでローカライズ対応ができます。
</span>

######（例） XcodeプロジェクトのInfo.plistに写真利用のUsageDescriptionを設定した例
```
<key>NSPhotoLibraryUsageDescription</key>
<string>画像投稿又はプロフィールの画像設定に使用するため、写真を利用します。</string>
```
######（例） 英語版を設定する場合 ： `en.lproj/InfoPlist.string` ファイルの例
```
/* Localized versions of Info.plist keys : eg. English */
NSPhotoLibraryUsageDescription="We use your photos to set profile image";
```

## LobiRec

### Recの場合は Info.plist へマイク利用に関してUsageDescriptionも追加
######（例） XcodeプロジェクトのInfo.plistにマイク利用のUsageDescriptionを設定する場合
```
<key>NSMicrophoneUsageDescription</key>
<string>音声を録音するため、マイクを利用します。このメッセージは1回のみ表示されます。</string>
```

<span style="color:red; font-size:2em;">
- 上記の設定がない状態で、Xcode8でビルドしたアプリをiOS10で実行すると、録画開始時に**クラッシュ**します。
</span>
<span style="font-size:2em;">
- 実況用にマイクを有効にした場合は、マイクUsageDescription追加は必須です。（RecのmicEnable）
- マイクの利用に関するUsageDescription文字列は、InfoPlist.stringでローカライズ対応ができます。
</span>
