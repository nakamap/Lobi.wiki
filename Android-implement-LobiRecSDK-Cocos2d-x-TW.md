# Android Cocos2d-x Lobi Rec SDK 導入流程說明書

![](images/modularize/rec-common09.png)  

- [Cocos2d-x導入準備](#1)
- [導入至Cocos2d-x](#2)
- [安裝程式 - Lobi SDK初始化處理](#3)
- [安裝程式 - 錄影開始／結束](#4)
- [安裝程式 - 遊戲實況影片的分享畫面](#5)
- [安裝程式 - 遊戲過程影片的一覽畫面](#6)
- [安裝程式 - 通知處理](#7)
- [安裝程式 - 關於類別](#8)
- [安裝程式 - 關於背景資料](#9)
- [FAQ](#10)

***************************************************************

若您在導入RecSDK時遇到困難，
歡迎與我們聯絡。  
我們會逐一回覆所有來信。

聯絡我們：[info@lobi.co](mailto:info@lobi.co?subject=Cocos2d%2dx%20LobiRecSDK%20for%20Android)

***************************************************************

## 請事先閱讀以下內容

- [Lobi SDK的導入前置流程](./Android-Introduction-LobiSDK-TW)

## Android版的注意事項

- 請將**錄影功能預設為關閉**，並由使用者**切換開啟或關閉模式**。
- 請取得裝置是否支援錄影功能的資訊（利用下述的`bool LobiAndroidRec::isSupported()`取得），
  **若無法支援時，請將錄影功能設定為無法開啟之狀態**。
- **請勿儲存**裝置是否支援錄影功能的標記，
  而是固定經由`bool LobiAndroidRec::isSupported()`取得資訊。
- [支援Recording SDK的裝置](./Android-Cocos2dx-Support-Devices-TW)  

<a name="1"></a>

## Cocos2d-x 導入準備  

LobiRecSDK可提供Android應用程式遊戲實況錄影功能。  

- 支援OS：Android 4.1以上版本  
- 基本系統需求：Android 2.2（不支援錄影）
- 建議Cocos2dx版本：2.2.x, 3.x
- 支援Recording SDK的裝置：[一覽](./Android-Cocos2dx-Support-Devices-TW)  
- 需事先準備的檔案與資料
    - LobiRecSDK  
    - Client ID  

### LobiRecSDK結構  

LobiRecSDK包含於[LobiSDK](https://github.com/kayac/Lobi)當中。

由下列多個檔案建構而成。  

#### Android 函式庫專案

- Android/LobiCore
- Android/LobiRec

#### Cocos2dx 自訂檔案

Android/LobiRec/cocos2dx/java/各版本編號

- `Cocos2dxMusic.java`
- `Cocos2dxSound.java`
- `Cocos2dxRenderer.java`
- `Cocos2dxGLSurfaceView.java`

Android/LobiRec/cocos2dx/cpp

- `LobiRec/LobiAndroidRec.cpp`
- `LobiRec/LobiAndroidRec.h`
- `LobiInterface.cpp`
- `LobiInterface.h`

### Client ID

使用Lobi SDK必須備有Client ID。 
Client ID可自[開發人員專屬頁面](http://developer.lobi.co)取得。  
詳細內容請參照[Lobi SDK的導入前置流程](./Android-Introduction-LobiSDK-TW)。  

<a name="2"></a>

## 導入至Cocos2d-x  

- [覆蓋Cocos2d-x函式庫專案的檔案](#2.1)
- [匯入至Eclipse](#2.2)

<a name="2.1"></a>

### 覆蓋Cocos2d-x函式庫專案的檔案

針對從[http://www.cocos2d-x.org/download](http://www.cocos2d-x.org/download)取得之Cocos2d-x，

- 若為v2.2.x `<COCOS2DX_LIBRARY_ROOT>/cocos2dx/platform/android/java/src/org/cocos2dx/lib`
- 若為v3.0 `<COCOS2DX_LIBRARY_ROOT>/cocos/2d/platform/android/java/src/org/cocos2dx/lib`
- 若為v3.1以上版本 `<COCOS2DX_LIBRARY_ROOT>/cocos/platform/android/java/src/org/cocos2dx/lib`

請將其中以下4個檔案

- `Cocos2dxMusic.java`
- `Cocos2dxSound.java`
- `Cocos2dxRenderer.java`
- `Cocos2dxGLSurfaceView.java`

以

`Android/LobiRec/cocos2dx/java/Cocos2d-x的版本`

路徑底下相同檔名的4個檔案進行覆蓋。

此外，附上已完成上述覆蓋作業之Cocos2d-x v2.2函式庫專案，於下列路徑。
`Android/cocos2d-x/platform/android/java`

<a name="2.2"></a>

### 匯入至Eclipse

請將以下4個專案匯入至Eclipse。

- LobiCore
- LobiRec
- 已完成覆蓋處理之Cococs2d-x函式庫專案
- 遊戲的Android專案

請將函式庫專案的參照關係設定如下。

- 由遊戲的Android專案 至 Cocos2d-x函式庫專案
- 由Cocos2d-x函式庫專案 至 LobiRec
- 由LobiRec 至 LobiCore

新增參照關係時，
請開啟欲參照專案的內容，依此順序`Android` > `Library` > `Reference` > `Add...` 
選擇參照對象專案。

<a name="3"></a>
 
## 安裝程式 - Lobi SDK初始化處理

- [新增LobiRecSDK專用檔案](#3.1)
- [修正AndroidManifest.xml](#3.2)

<a name="3.1"></a>

### 新增LobiRecSDK專用檔案

請將`Android/LobiRec/cocos2dx/cpp` 路徑底下的4個檔案

- `LobiRec/LobiAndroidRec.cpp`
- `LobiRec/LobiAndroidRec.h`
- `LobiInterface.cpp`
- `LobiInterface.h`

放置於 `<COCOS2DX_PROJECT_ROOT>/Classes` 路徑底下。

然後，
在`<COCOS2DX_PROJECT_ROOT>/proj.android/jni/Android.mk` 中新增以下內容。

```make
LOCAL_PATH := $(call my-dir)

include $(CLEAR_VARS)

LOCAL_MODULE := game_shared

LOCAL_MODULE_FILENAME := libgame

LOCAL_SRC_FILES := hellocpp/main.cpp \
                   ...

# 為了於LobiRecSDK上使用所新增的內容
LOCAL_SRC_FILES += ../../Classes/LobiRec/LobiAndroidRec.cpp ../../Classes/LobiInterface.cpp

LOCAL_C_INCLUDES := $(LOCAL_PATH)/../../Classes                   

LOCAL_WHOLE_STATIC_LIBRARIES := cocos2dx_static cocosdenshion_static
            
include $(BUILD_SHARED_LIBRARY)

$(call import-module,CocosDenshion/android)
$(call import-module,cocos2dx)
```


在`<COCOS2DX_PROJECT_ROOT>/proj.android/jni/Application.mk` 中新增下列內容。

```make
# 也可專為ARMv7-A、x86進行組建
APP_ABI := armeabi armeabi-v7a x86
```


<a name="3.2"></a>

### 修正AndroidManifest.xml

請執行與[安裝至原生應用程式時](./Android-Implement-Native-SDK-TW#androidmanifest%E3%81%AE%E7%B7%A8%E9%9B%86)
相同的步驟，將必要項目新增至AndroidManifest.xml中。


<a name="4"></a>

## 安裝程式 - 錄影處理

- 確認錄影功能支援與否的處理
- 錄影開始處理
- 錄影結束處理
- 取得狀態

**類別（Class）結構**

- `LobiRec/LobiAndroidRec`：包裹LobiRecSDK之Java函式的類別。無須編輯。
- `LobiInterface`：使用`LobiAndroidRec`之介面類別。已安裝為範本，您可直接編輯使用。標頭檔案`LobiInterface.h`與iOS通用。

### 確認錄影功能支援與否的處理

進行是否支援錄影功能的確認。

> **NOTE**  
> 即使不支援的裝置，亦可開啟遊戲過程影片的一覽畫面。


```cpp
bool LobiAndroidRec::isSupported();
```

是否支援錄影功能，依裝置規格而定。  
[支援情況](#1)  

本SDK將視需求進行連線，以回報最新支援情況。  
此回報程序不會於應用程式啟動時同時執行，
在回報程序結束前，本函數固定返還以`false`。


### 錄影開始處理

遊戲錄影可在任何時候執行。要開始錄影就會叫出`LobiAndroidRec::startCapturing()`。  
開始錄影前，可做下列的錄影設定。  

- `LobiAndroidRec::setMicEnable(bool enabled)`  
設定錄影過程中是否允許麥克風輸入。  
- `LobiAndroidRec::setMicVolume(double volume)`  
設定錄影過程中麥克風輸入的音量大小。(0.0以上，推薦值為2.0左右)  
- `LobiAndroidRec::setGameSoundVolume(double volume)`  
設定錄影過程中的遊戲音量大小。(0.0 - 1.0)  
- `LobiAndroidRec::setCapturePerFrame(int frames)`  
設定每隔幾個畫格數擷取一次。設定的值越大，則錄影處理的負荷越小。  

此外，目前Android不支援上述以外的iOS版現有功能。  

遊戲開始處理的安裝範例位於`LobiInterface::recStart()`。  
請視需求調整內容後使用。  

**安裝範例** ：

```cpp
#include "LobiInterface.h"
...

LobiInterface::recStart();

```


### 錄影結束處理

結束錄影時就會叫出`LobiAndroidRec::stopCapturing()`。  

**安裝範例** ：

```cpp
#include "LobiInterface.h"
...

LobiInterface::recStop();

```

### 取得狀態

- `bool LobiAndroidRec::hasMovie()` 返還是否有未傳送之錄影檔。
- `bool LobiAndroidRec::isCapturing()` 返還是否正在執行錄影的資訊。

<a name="5"></a>

## 安裝程式 - 遊戲實況影片的分享畫面

### 遊戲實況影片的分享畫面

**安裝範例** ：

```cpp
#include "LobiInterface.h"
...

LobiInterface::presentShare();
```

<a name="6"></a>

## 安裝程式 - 遊戲過程影片的一覽畫面

### 遊戲過程影片的一覽畫面

**安裝範例** ：

```cpp
#include "LobiInterface.h"
...

LobiInterface::presentLobiPlay();
```

<a name="7"></a>

## 安裝程式 - 通知處理

### 通知處理

LobiRecSDK將於發生下列事件時，進行`Broadcast Intent`的傳送。  
收到通知時請做適當的處理。  

- `com.kayac.lobi.libnakamap.rec.LobiRec.ACTION_MOVIE_CREATED`  
當遊戲實況影片的資訊發佈到伺服器時，此通知名稱將囊括關鍵值為`com.kayac.lobi.libnakamap.rec.LobiRec.EXTRA_MOVIE_CREATED_URL`之上傳影片資訊到Extra並發出通知。影片資訊為json形式，如下所示。

```json
{
    "url": "https://play.lobi.co/video/hogehoge",
    "videoId": "hogehoge"
}
```

- `com.kayac.lobi.libnakamap.rec.LobiRec.ACTION_MOVIE_CREATED_ERROR`  
當遊戲實況影片的資訊發佈到伺服器時發生錯誤，用以進行通知的通知名稱。  

- `com.kayac.lobi.libnakamap.rec.LobiRec.ACTION_MOVIE_UPLOADED`  
當遊戲實況影片的檔案發佈到伺服器時，用以進行通知的通知名稱。   

- `com.kayac.lobi.libnakamap.rec.LobiRec.ACTION_MOVIE_UPLOADED_ERROR`  
當遊戲實況影片的檔案發佈到伺服器時發生錯誤，用以進行通知的通知名稱。    

- `com.kayac.lobi.libnakamap.rec.LobiRec.ACTION_FINISH_POST_VIDEO_ACTIVITY`  
當遊戲實況影片的的分享畫面(`com.kayac.lobi.sdk.rec.activity.RecPostVideoActivity`)關閉時，此通知名稱將囊括上傳畫面的狀態以及是否已嘗試上傳影片的資訊到`EXTRA_FINISH_POST_VIDEO_ACTIVITY_TRY_POST`並發出通知。如下所示，以json形式進行囊括。

```
{
    // 是否已嘗試上傳影片 (1:true / 0:false)
    "try_post": 1,

    // 是否已將社群網站的分享功能設定為ON (1:true / 0:false)
    "twitter_share": 1,
    "facebook_share": 0,
    "youtube_share": 0,
    "nicovideo_share": 0
}
```

<a name="8"></a>

## 安裝程式 - 關於類別

只要利用影片的類別功能，便可使用遊戲端所定義之類別來進行影片整理。

例如以遊戲關卡為類別時，
 - play.lobi.co上的影片資訊，便會顯示關卡名稱。
 - 亦可依遊戲關卡各別建立影片網頁。（例如：[「百龍姬物語」的「1-1 初始之戰」影片一覽](https://play.lobi.co/videos?app=e016a23f2ca26edc59868593c4545e2be04236e2&category=1)）

設定類別時，請至[開發商網站](http://developer.lobi.co/)選擇「REC功能」之「新增類別」。您可於本頁面輸入類別名稱、類別ID、得分等設定，以進行類別定義。

類別名稱為顯示於play.lobi.co上之名稱，類別ID為上傳影片時所指定的內容(`LobiAndroidRec.presentLobiPostWithTitle`的第4參數)。

此外，針對關卡眾多的遊戲，您可將類別資料彙整為CSV格式，透過匯入功能一次匯入，省去各別新增類別的麻煩。(開發商網站的「REC功能」→「REC 類別 載入CSV」)

<a name="9"></a>

## 安裝程式 - 關於背景資料

上傳遊戲實況影片時，可附加遊戲進行時的各種資訊以便搜尋。

詳細內容請參閱[關於Lobi Rec影片的背景資料功能](https://github.com/kayac/Lobi/wiki/Lobi-VideoMetaData-TW)。

<a name="10"></a>

## FAQ

<a name="h2-multiple-dex-files-define"></a>

### Multiple dex files define發生錯誤，無法建立apk檔

於建立apk檔時，發生下列錯誤

```
[xxxx-xx-xx xx:xx:xx - Dex Loader] Unable to execute dex: Multiple dex files define Landroid/support/v4/accessibilityservice/AccessibilityServiceInfoCompat$AccessibilityServiceInfoVersionImpl;
[xxxx-xx-xx xx:xx:xx - xxxxxxxxxx] Conversion to Dalvik format failed: Unable to execute dex: Multiple dex files define Landroid/support/v4/accessibilityservice/AccessibilityServiceInfoCompat$AccessibilityServiceInfoVersionImpl;
```

`android-support-v4.jar`重複。  
請先將`Android/LobiCore/libs/android-support-v4-r13.jar`刪除後，再重新建立apk檔

組建後，若發生轉移至LobiRec相關的Activity就會強制結束的情況，有可能是重複的`android-support-v4.jar`太老舊。
請將`android-support-v4.jar`更新為最新版本。

http://developer.android.com/tools/support-library/setup.html

<a name="h2-share-with-niconico"></a>

### 欲開啟分享至NicoNico動畫的功能

請參閱[問與答](./LobiSDK-FAQ-TW#1.2)。

### 是否支援Cocos2d-x V3.0中的Android SimpleAudioEngine

支援Android SimpleAudioEngine，但不支援SE中的Pitch、Pan、Gain。

