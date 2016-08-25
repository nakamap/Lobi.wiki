# Android Unity Lobi Rec SDK 導入流程說明書

![](images/modularize/rec-common14.png)  

- [Unity導入準備](#h1-intro)
- [安裝步驟 - Android Unity](#h1-how-to-install)
	- [新增至Unity專案](#h2-import-unitypackage)
    - [建立預製物件](#h2-put-prefab)
    - [動作確認](#h2-how-to-build)
    
- [安裝錄影功能](#h1-implementaion)  
	- [開始錄影與結束錄影](#h2-how-to-record)
	- [顯示遊戲實況影片的上傳畫面](#h2-how-to-post)
	- [顯示影片一覽畫面](#h2-how-to-list)
- [FAQ](#h1-faq)
    - [如何更新Lobi Rec SDK 5.3.0以下的版本](#h2-transfer-530)
    - [錄音速度異常](#h2-output-sampling-rate)
    - [僅部分鏡頭可正常錄影](#h2-camera-script-problem)
    - [在組建時發生UNEXPECTED TOP-LEVEL EXCEPTION](#h2-multiple-dex-files-define)
    - [已於Unity中設定解析度，但錄影時未能正確反映](#h2-output-screen-resolution)
    - [欲開啟分享至NicoNico動畫的功能](#h2-share-with-niconico)
    - [欲開啟多線程渲染以進行錄影](#h2-multithreaded-rendering)
    - [欲安裝至Unity 5中](#h2-unity5)


***************************************************************

若您在導入RecSDK時遇到困難，
歡迎與我們聯絡。  
我們會逐一回覆所有來信。

聯絡我們：[info@lobi.co](mailto:info@lobi.co?subject=Unity%20LobiRecSDK%20for%20Android)

***************************************************************


## 請事先閱讀以下內容

- [Lobi Rec的功用](./About-LobiRecSDK-TW)
- [Lobi SDK的導入前置流程](./Android-Introduction-LobiSDK-TW)  

<a name="h1-intro"></a>

## Android版的注意事項

- 請將**錄影功能預設為關閉**，並由使用者**切換開啟或關閉模式**。
- 請取得裝置是否支援錄影功能的資訊（利用下述的`LobiRecBridge.IsSupported()`取得），
  **若無法支援時，請將錄影功能設定為無法開啟之狀態**。
- **請勿儲存**裝置是否支援錄影功能的標記，
  而是固定經由`LobiRecBridge.IsSupported()`取得資訊。
- [支援Recording SDK的裝置](./Android-Cocos2dx-Support-Devices-TW)  

## Unity 導入準備

LobiRecSDK可提供Android應用程式遊戲實況錄影功能。  

- 支援OS：Android 4.1以上版本 
- 基本系統需求：Android 2.2（不支援錄影）
- 建議Unity版本：4.3, 4.5, 4.7, 5.0, 5.1, 5.2, 5.3, 5.4
- 支援Recording SDK的裝置：[一覽](./Android-Unity-Support-Devices-TW)  
- 需事先準備的檔案與資料
    - Lobi.unitypackage
    - [Client ID](https://github.com/kayac/Lobi/wiki/Android-Introduction-LobiSDK-TW#lobi-developer-%E3%82%A2%E3%82%AB%E3%82%A6%E3%83%B3%E3%83%88%E7%99%BB%E9%8C%B2)

### 將Lobi SDK安裝至Unity project

 - 請使用`Lobi.unitypackage`匯入`LobiCore`與`LobiRec`中的script、plugins，並於`AndroidManifest.xml`中設定client id。
 - 詳細內容請參照[將Lobi SDK安裝至使用Unity之Android應用程式的流程](https://github.com/kayac/Lobi/wiki/Android-Implement-Unity-SDK-TW)。

<a name="h2-put-prefab"></a>

### 建立預製物件

請將`Assets/LobiSDK/Scripts/LobiRec.prefab`設置於遊戲最初的畫面。  

檔案中已附上用以操作錄影功能之GUI範例。
請將`LobiRecScene/LobiRecScene.cs`與主鏡頭等裝置進行連結（attach）。

<a name="h2-how-to-build"></a>

### 動作確認

請將`Player Settings`中的`Device Filter`設定為`FAT`。

結束上述程序後，本SDK即完成安裝。
請試行組建，以確認能否正確運作。

（此外，Unity 4.2以下版本，僅支援透過Eclipse專案進行組建。）

> **NOTE**  
> 您所上傳之影片在更換Client ID前，都將以範例中使用的Client ID進行**公開**，
> 請務必留意。

<a name="h2-set-client-id"></a>

<a name="h1-implementaion"></a>

## 安裝錄影功能

<a name="h2-how-to-record"></a>

### 開始錄影與結束錄影

請將下列程式碼，記述於欲開始錄影及結束錄影處。  
iOS/Android通用。  

```csharp

using Kayac.Lobi.SDK;
...

public class RecWrapper : object {

    void StartRecoding() {
        LobiRecBridge.SetMicEnable(true);          // 開啟實況用麥克風
        LobiRecBridge.SetMicVolume(1.0f);          // 指定麥克風輸入音量
        LobiRecBridge.SetGameSoundVolume(0.2f);    // 指定遊戲輸入音量
    
        LobiRecBridge.SetCapturePerFrame(3);    // 指定每隔幾個畫格數擷取一次。

        LobiRecBridge.StartCapturing();         // 開始錄影
    }

    void StopRecoding() {
        LobiRecBridge.StopCapturing();          // 結束錄影
    }
}

```

<a name="h2-how-to-post"></a>

### 顯示遊戲實況影片的上傳畫面

iOS/Android通用。  

```csharp

using Kayac.Lobi.SDK;
...

public class RecWrapper : object {

    void PresentLobiPost(){
        LobiRecBridge.PresentLobiPost(
            "sample title",          // 設定影片標題。
            "sample description",    // 設定影片詳細資訊。
            123,                     // 設定遊戲得分等項目。
            "Category"               // 設定與得分綁定的類別。
        );
    }
}

```

#### 關於類別

只要利用影片的類別功能，便可使用遊戲端所定義之類別來進行影片整理。

例如以遊戲關卡為類別時，
 - play.lobi.co上的影片資訊，便會顯示關卡名稱。
 - 亦可依遊戲關卡各別建立影片網頁。（例如：[「百龍姬物語」的「1-1 初始之戰」影片一覽](https://play.lobi.co/videos?app=e016a23f2ca26edc59868593c4545e2be04236e2&category=1)）

設定類別時，請至[開發商網站](http://developer.lobi.co/)選擇「REC功能」之「新增類別」。您可於本頁面輸入類別名稱、類別ID、積分等設定，以進行類別定義。

類別名稱為顯示於play.lobi.co上之名稱，類別ID為上傳影片時所指定的內容(`LobiRecBridge.PresentLobiPost`的第4參數)。

此外，針對關卡眾多的遊戲，您可將類別資料彙整為CSV形式，透過匯入功能一次匯入，省去各別新增類別的麻煩。(開發商網站的「REC功能」→「REC 類別 匯入CSV」)

## 安裝程式 - 關於背景資料

上傳遊戲實況影片時，可附加遊戲進行時的各種資訊以便搜尋。

詳細內容請參閱[關於Lobi Rec影片的背景資料功能](https://github.com/kayac/Lobi/wiki/Lobi-VideoMetaData-TW)。

<a name="h4-video-post-callback"></a>
#### 取得影片上傳時的回呼函數

您可透過下列安裝程序，取得影片上傳時的回呼函數。

正確來說，您可於「關閉影片上傳畫面時」取得回呼函數，
透過message傳送的json形式`try_post`參數，
判讀畫面是在完成上傳後關閉，或是因為取消上傳而關閉。

此外，也可透過此參數，判讀影片是否有分享至Twitter、Facebook、Youtube、NicoNico動畫各網站。


```java
public class SampleScene : MonoBehaviour {
    // Use this for initialization
    void Start () {
        // 關閉Lobi影片上傳畫面時（結束上傳或取消上傳）的回呼函數
        LobiRecBridge.RegisterDismissingPostVideoViewNotification(
            name,
            "DismissingPostVideoViewCallback"
        );
    }

    void DismissingPostVideoViewCallback(string message)
    {
        // message為json形式，如下所示
        // {"try_post": 1, "twitter_share": 1, "facebook_share": 0, "youtube_share": 0, "nicovideo_share": 0}
        // 若try_post為1，則表示上傳成功
        // 若twitter_share、facebook_share、youtube_share、nicovideo_share為1，則表示有分享至該社群網站
        Debug.Log(message);
    }
}
```
<a name="h2-how-to-list"></a>

### 顯示影片一覽畫面

iOS/Android通用。

```csharp

using Kayac.Lobi.SDK;
...

public class RecWrapper : object {

    void PresentLobiPlay(){
        LobiRecBridge.PresentLobiPlay();
    }
}

```

若要篩選欲顯示之影片，請對名稱相同的函式進行參數傳遞。

```
LobiRecBridge.PresentLobiPlay(string userExid, string category, bool letsplay, string metaJson)
```
以下為範例。

 - exid為「hoge」的玩家影片一覽：
   -  `LobiRecBridge.PresentLobiPlay("hoge", "", false, "")`
 - 類別為「moge」的影片一覽：
   - `LobiRecBridge.PresentLobiPlay("", "moge", false, "")`
 - 附帶實況的影片一覽：
   -  `LobiRecBridge.PresetnLobiPlay("", "", true, "")`
 - 利用[影片背景資料](https://github.com/kayac/Lobi/wiki/Lobi-VideoMetaData-TW)所篩選的影片一覽：
   - `LobiRecBridge.PresetnLobiPlay("", "", false, "{\"stage\":\"森\",\"boss\":\"龍\"}")`


<a name="h1-faq"></a>

## FAQ

<a name="h2-transfer-530"></a>

### 如何更新Lobi Rec SDK 5.3.0以下的版本

 - 請參閱[遷移指南](https://github.com/kayac/Lobi/wiki/transfer-5.3.0-TW)。
 - 必須刪除舊有Assets、舊有`AndroidManifest.xml`等項目。

<a name="h2-output-sampling-rate"></a>

### 錄音速度異常

`AudioSettings.outputSampleRate`的設定僅限iOS版SDK才有必要，
請勿於Android版中進行該設定。

```csharp
        #if UNITY_IOS || UNITY_IPHONE
		AudioSettings.outputSampleRate = 44100;
        #endif
```

<a name="h2-camera-script-problem"></a>

### 僅部分鏡頭可正常錄影

`Assets/LobiSDK/Scripts/LobiRecCamera.cs`
請將本項目與所有欲執行錄影的鏡頭進行連結（attach）。

<a name="h2-multiple-dex-files-define"></a>

### 在組建時發生UNEXPECTED TOP-LEVEL EXCEPTION

執行組建後，下列錯誤以`stderr`輸出

```
UNEXPECTED TOP-LEVEL EXCEPTION:
java.lang.IllegalArgumentException: already added: Landroid/support/v4/accessibilityservice/AccessibilityServiceInfoCompat$AccessibilityServiceInfoIcsImpl;
```

`android-support-v4.jar`重複。  
請先將`Android/LobiCore/libs/android-support-v4-r13.jar`刪除後，再重新執行組建。

組建後，若發生轉移至LobiRec相關的Activity就會強制結束的情況，有可能是重複的`android-support-v4.jar`太老舊。
請將`android-support-v4.jar`更新為最新版本。

http://developer.android.com/tools/support-library/setup.html


<a name="h2-output-screen-resolution"></a>

### 已於Unity中設定解析度，但錄影時未能正確反映

```csharp
Screen.SetResolution(width, height, true);
```

若您有透過上述項目變更解析度，則必須在**LobiRec預製物件產生前**叫出下列項目。

```csharp
LobiRec.SetResolution(width, height);
```

若有任一個畫面（scene）裡已產生LobiRec預製物件，則無法正確反映LobiRec中的解析度設定。

<a name="h2-share-with-niconico"></a>

### 欲開啟分享至NicoNico動畫的功能

請參閱[問與答](./LobiSDK-FAQ-TW#1.2)。

<a name="h2-multithreaded-rendering"></a>

### 欲開啟多線程渲染以進行錄影

Lobi Rec可支援Unity4.5.3以上版本的多線程渲染（MultiThreaded Rendering）。
請解除與LobiRec預製物件連結（attach）之Script`LobiRec.cs`最前方的註解排除（Comment out）。

<a name="h2-unity5"></a>

### 欲安裝至Unity 5中

Lobi Rec目前僅部分支援Unity5。
預計將於未來的更新版本中支援下列項目。

- Unity 5目前不支援多線程渲染（Multithreaded Rendering）。