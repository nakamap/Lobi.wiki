LobiSDKをUnity5で組み込む方法

#iOS

* 現状ではMetalには非対応です。Unityプロジェクトの`[PlayerSettings]-[Other Settings]-[Configuration]-[Graphics API]`でOpenGLを選択して下さい。
* `[Assets]-[Plugins]-[iOS]`フォルダー下の`.mファイル`の`[Inspector]-[Platform settings]-[Compile flags]`に`-fno-objc-arc`を設定して下さい。
* `[Edit]-[Project Settings]-[Audio]`の`[Sample Rate]`に`44100`を設定して下さい。
* Unity5.0.0f1では、AppendやReplaceでのビルドに失敗します。Unity5.0.0p3以降を使用して下さい。

