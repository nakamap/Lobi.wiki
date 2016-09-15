LobiSDKをUnity5で組み込む方法

#iOS

### Unityプロジェクトの設定
* `[Edit]-[Project Settings]-[Audio]`の`[Sample Rate]`に`44100`を設定して下さい。

### 注意事項
* Unity5.0.0f1では、AppendやReplaceでのビルド時にエラーが発生します。Unity5.0.0p3以降ではエラーが発生しないことを確認しています。
* Unity5.4以降でMetalを使用する場合、録画中にワイプやインジケータを表示すると描画パフォーマンスが低下する問題が確認されています。
その場合、録画用のワイプとインジケータを非表示に設定することにより、パフォーマンス低下を防ぐことが可能です（Unityの場合、インジケータはデフォルトで非表示です）。
``` 
    LobiRecBridge.SetLiveWipeStatus(LobiRecBridge.LiveWipeStatus.None);  // ワイプを非表示に設定
```