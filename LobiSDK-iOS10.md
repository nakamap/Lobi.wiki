LobiSDKをiOS10SDKで動作させる方法です。

※iOS9SDKでビルドしたアプリをiOS10で動作させる場合、下記対処は不要です

## 全SDK共通

#### Info.plist へカメラ・写真利用に関するUsageDescriptionを追加

	<key>NSCameraUsageDescription</key>
	<string>カメラの利用に関する案内（InfoPlist.stringで言語別対応可能）</string>
	<key>NSPhotoLibraryUsageDescription</key>
	<string>写真利用に関する案内（InfoPlist.stringで言語別対応可能）</string>

上記を設定しない場合は、アプリのカメラ・写真利用時にクラッシュします。

## LobiRec

#### Recの場合は Info.plist へマイク利用に関してUsageDescriptionも追加

	<key>NSMicrophoneUsageDescription</key>
	<string>マイクの利用に関する案内（InfoPlist.stringで言語別対応可能）</string>
	
上記を設定しない場合は、アプリのマイク利用時にクラッシュします。（録画開始時）
