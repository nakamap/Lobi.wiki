使用Unity5安裝LobiSDK的方法

#iOS

### 設定Unity專案
* 目前不支援Metal。請於Unity專案的`[PlayerSettings]-[Other Settings]-[Configuration]-[Graphics API]`選擇OpenGL。
* 請於`[Assets]-[Plugins]-[iOS]`資料夾下的`.m檔案`的`[Inspector]-[Platform settings]-[Compile flags]`，設定`-fno-objc-arc`。
* 請於`[Edit]-[Project Settings]-[Audio]`的`[Sample Rate]`設定`44100`（※煩請於組建Android應用程式時，將設定欄位恢復空白）

### 注意事項
* 於Unity5.0.0f1版本下，使用Append或Replace來組建時會發生錯誤。而Unity5.0.0p3以上版本已確認不會有錯誤發生。

