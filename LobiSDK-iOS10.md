LobiSDKをiOS10SDKで動作させる方法です。

※ iOS9SDKでビルドしたアプリをiOS10で動作させる場合、下記対処は不要です

## 全SDK共通

#### Info.plist へカメラ・写真利用に関するUsageDescriptionを追加
<small>（例） XcodeプロジェクトのInfo.plistにカメラ・写真利用のUsageDescriptionを設定する場合</small>
```
	<key>NSCameraUsageDescription</key>
	<string>プロフィールの画像設定に使用するため、カメラを利用します。このメッセージは1回のみ表示されます。</string>
	<key>NSPhotoLibraryUsageDescription</key>
	<string>画像投稿又はプロフィールの画像設定に使用するため、写真を利用します。このメッセージは1回のみ表示されます。</string>
```
- 注意 ： Xcode8でビルドしたアプリをiOS10で実行すると、アプリのカメラ・写真利用時にクラッシュします。
- 参考 ： カメラと写真の利用に関するUsageDescription文字列は、InfoPlist.stringでローカライズ対応ができます。

<small>（例） XcodeプロジェクトのInfo.plistに写真利用のUsageDescriptionを設定した例</small>
```
	<key>NSPhotoLibraryUsageDescription</key>
	<string>画像投稿又はプロフィールの画像設定に使用するため、写真を利用します。</string>
```
<small>（例） 上記UsageDescriptionの英語版を設定する場合 ： `en.lproj/InfoPlist.string` ファイルの例</small>
```
	/* Localized versions of Info.plist keys : eg. English */
	NSPhotoLibraryUsageDescription="We use your photos to set profile image";
```

## LobiRec

### Recの場合は Info.plist へマイク利用に関してUsageDescriptionも追加
<small>（例） XcodeプロジェクトのInfo.plistにマイク利用のUsageDescriptionを設定する場合</small>
```
	<key>NSMicrophoneUsageDescription</key>
	<string>ゲーム録画時に音声も録音するため、マイクを利用します。このメッセージは1回のみ表示されます。</string>
```	
- 注意 ： Xcode8でビルドしたアプリをiOS10で実行すると、録画開始時にクラッシュします。
- 参考 ： 実況用にマイクを有効にする場合は、上記のマイクUsageDescription追加は必須です。（RecのmicEnable）
- 参考 ： マイクの利用に関するUsageDescription文字列は、InfoPlist.stringでローカライズ対応ができます。
