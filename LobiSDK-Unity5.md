LobiSDKをUnity5で組み込む方法

#iOS

### Unityプロジェクトの設定
* Unity5.2以降ではMetalに非対応です。Unityプロジェクトの`[PlayerSettings]-[Other Settings]-[Configuration]-[Graphics API]`でOpenGLを選択して下さい。
* `[Assets]-[Plugins]-[iOS]`フォルダー下の`.mファイル`の`[Inspector]-[Platform settings]-[Compile flags]`に`-fno-objc-arc`を設定して下さい。
* `[Edit]-[Project Settings]-[Audio]`の`[Sample Rate]`に`44100`を設定して下さい（※お手数ですが、Android向けにビルドするときは、設定を空欄に戻してください）

### 注意事項
* Unity5.0.0f1では、AppendやReplaceでのビルド時にエラーが発生します。Unity5.0.0p3以降ではエラーが発生しないことを確認しています。

