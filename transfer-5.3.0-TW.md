以下彙整將Lobi SDK升級到5.3.0以上版本時的注意事項。

## iOS(原生)・iOS Unity

不須特別做處理。

## Android(原生)

### 從函式庫專案中刪除原有的SDK

目錄結構、函式名稱以及安裝方式皆有變更，
因此請暫時先將Lobi從library project中刪除。

<a name="reduce-android-manifest"></a>
### 從AndroidManifest.xml中刪除原有的SDK

當中雖然也不乏與原有的SDK共通的Activity等，但由於文件包的名稱已有變更，

因此請暫時先從欲安裝SDK的應用程式的`AndroidManifest.xml`中，將**`com.kayac.lobi.*`以下的activity・service・receiver全數刪除**。

至於permission，由於跟以往的SDK相同，故無修正的必要。

另外，5.3.0以上版本的SDK中，client id、account basename的設定也遷移至AndroidManifest，因此這方面請另行參閱[最新文檔](./Android-Implement-Native-SDK-TW)。

### 不需再覆寫Application

原有的SDK需要建立一個繼承`android.app.Application`的Class，然後從中進行SDK的初始化，

然而5.3.0以上版本的SDK，已不再需要這樣做。只要在一開始叫出Lobi SDK的函式前，於某處的Activity中執行`LobiCore.setup(Context context)`即可。

為此，過去為了Lobi SDK而將`Application`覆寫來安裝的使用者，可以將它刪除了。(刪除Class、刪除`AndroidManifest`的`application`元素的`android:name`)

今後，請參考[最新文檔](./Android-Implement-Native-SDK)來進行安裝。

## Android Unity

### 刪除Assets/Plugins/Android

若已導入5.3.0以下版本的SDK，請刪除位於專案中`Assets/Plugin/Android/`下的Lobi SDK目錄。

刪除後，再匯入SDK最新版本的`Lobi.unitypackage`，應該就能將Android專用的原始碼更新到最新版本了。

### 刪除AndroidManifest.xml

以前應該有請各位準備`Assets/Plugins/Android/AndroidManifest.xml`這個檔案，但**5.3.0以上版本的SDK，不需要在Unity下建立此檔案**。

若是沒有在Lobi以外的SDK或函式庫使用，那麼請將整個檔案刪除也沒關係。

若只想刪除Lobi的部分，請參考[Android(原生)的情況](#reduce-android-manifest)，找出不需要的部分並將其刪除。

今後，請參考[最新文檔](./Android-Implement-Unity-SDK-TW)來進行安裝。

## Cocos2d-x RecSDK

### 重新匯入至Eclipse

函式庫專案已被切割。請將匯入至Eclipse裡的原有的SDK（LobiRankingSDK）刪除。
請匯入被切割後的新SDK，並將函式庫的相依關係重新設定。

詳情請參閱
[最新文檔『匯入至Eclipse』](./Android-Implement-LobiRecSDK-Cocos2d-x-TW#eclipse%E3%81%B8%E3%81%AE%E3%82%A4%E3%83%B3%E3%83%9D%E3%83%BC%E3%83%88)。


### 重新設定AndroidManifest.xml

當中雖然也不乏與原有的SDK共通的Activity等，但由於文件包的名稱已有變更，

因此請暫時先從欲安裝SDK的應用程式的`AndroidManifest.xml`中，將**`com.kayac.lobi.*`以下的activity・service・receiver全數刪除**。

另外，5.3.0以上版本的SDK中，client id、account basename的設定也遷移至AndroidManifest裡。

[原生的情況](Android-Implement-Native-SDK-TW#androidmanifest%E3%81%AE%E7%B7%A8%E9%9B%86)
請同樣重新進行設定。

### 重新覆寫Cocos2d-x的自訂檔案

Cocos2d-x自訂檔案被移動到`Android/LobiRec/cocos2dx/java`的位置。
由於檔案有更新，因此請再度對Cocos2d-x函式庫專案進行覆寫。

詳情請參閱
[最新文檔『覆寫Cocos2d-x函式庫專案的檔案』](./Android-Implement-LobiRecSDK-Cocos2d-x-TW#cocos2d-x%E3%83%A9%E3%82%A4%E3%83%96%E3%83%A9%E3%83%AA%E3%83%97%E3%83%AD%E3%82%B8%E3%82%A7%E3%82%AF%E3%83%88%E3%81%AE%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB%E3%82%92%E4%B8%8A%E6%9B%B8%E3%81%8D)。


### 刪除Lobi專用的Application

原有的SDK需要建立一個繼承`android.app.Application`的Class，然後從中進行SDK的初始化，
然而5.3.0以上版本的SDK，已不再需要這樣做。

為此，若是已為Lobi SDK準備了專用的`Application`，請將它刪除。(刪除Class、刪除`AndroidManifest`的`application`元素的`android:name`)


### 變更C++介面

include檔案被移動到`Android/LobiRec/cocos2dx/cpp`的位置。
Class名稱變更如下。

- `KLMVideoCapture` -> `LobiRec/LobiAndroidRec`
- `KLRInterface` -> `LobiInterface`

至於`KLRInterface`也變更了函數名稱，
而`LobiInterface.h`則變成可以和iOS共用。

必須替換掉這些檔案，以及做以下的變更。

- `Classes` 內LobiRec的使用Class
- `proj.android/jni/Android.mk`



詳情請參閱
[最新文檔『新增LobiRecSDK專用的檔案』](./Android-Implement-LobiRecSDK-Cocos2d-x-TW#3.1)。

