# Unity Lobi Ranking的安裝及導入方法

![](images/modularize/rec-common14.png)  

- [Unity導入準備](#1)
- [安裝步驟 - iOS Unity](#2)
    - [新增至Unity專案](#2.0)
    - [自動設定Xcode專案](#2.1)
    - [新增LobiCore框架](#2.2)
    - [設定Other Linker Flags](#2.3)
    - [設定Info.plist](#2.4)
    - [新增LobiRanking框架](#2.5)
    - [新增相依函式庫](#2.6)
- [安裝程式 - Lobi SDK初始化處理](#3)
- [安裝程式 - 使用Lobi Ranking API](#4)
    - [建立帳號](#4.1)
    - [傳送得分](#4.2)
    - [取得排行榜的詳細資訊](#4.3)
    - [取得排行榜一覽](#4.4)
    - [顯示排行榜畫面](#4.5)
- [LobiSDK多語系支援](#5)
- [問與答](#6)

----

- [其他框架的安裝及導入](#7)


## 請事先閱讀以下內容

- [Lobi Ranking的功用](./About-LobiRankingSDK-TW)
- [Lobi SDK的導入前置流程](./iOS-Introduction-LobiSDK-TW)  

<a name="1"></a>

## Unity 導入準備

LobiRanking框架可提供iOS及Android應用程式排行榜功能。 

- 支援OS: iOS 5.1.1以上版本  
- 支援架構: armv7, armv7s, arm64
- 需事先準備的檔案與資料
	- LobiCore框架、組件 (LobiSDK整合框架)
    - LobiRanking框架、組件
    - Client ID

### LobiRanking框架結構  

LobiRanking框架由下列多個檔案建構而成。   

#### 框架檔案
- LobiRanking.framework  
包含LobiRanking程式的主要框架  

#### 標頭檔案
- LobiRanking.h (與LobiRanking框架同放一起)
- LobiAPI+Ranking.h (與LobiRanking框架同放一起)

#### 組合檔案
- LobiRanking.bundle  
素材整合檔案，包含LobiRanking的圖像檔案與在地化檔案。  

### Client ID

使用Lobi SDK必須備有Client ID。  
Client ID可自[開發人員專屬頁面](http://developer.lobi.co)取得。  
詳細內容請參照[Lobi SDK的導入前置流程](./iOS-Introduction-LobiSDK-TW)。   

<a name="2"></a>

## 安裝步驟- iOS Unity

### Unitypackage結構

- Lobi.unitypackage  
本文件包囊括了讓LobiSDK與Unity程式連動的檔案。   

文件包內包含以下檔案。

- Plugins/iOS/LobiCoreCommon.h
- Plugins/iOS/LobiCoreAPICommon.h
- Plugins/iOS/LobiCoreAPICommon.m
- Plugins/iOS/LobiCoreBridge.h
- Plugins/iOS/LobiCoreBridge.m
- Plugins/iOS/LobiCoreAPIBridge.m
- Plugins/iOS/LobiRecBridge.m
- Plugins/iOS/LobiRankingBridge.m
- Scripts/LobiCoreBridge.cs
- Scripts/LobiCoreAPIBridge.cs
- Scripts/LobiRankingBridge.cs
- Scripts/LobiRankingAPIBridge.cs
- Scripts/LobiRecBridge.cs
- Scripts/LobiRecAPIBridge.cs

請在各框架中使用必要的程式碼。為了與LobiCore相依，請在所有框架中包含LobiCore*。

（例）使用LobiRanking框架時所須的程式碼

```
- Plugins/iOS/LobiCoreCommon.h
- Plugins/iOS/LobiCoreAPICommon.h
- Plugins/iOS/LobiCoreAPICommon.m
- Plugins/iOS/LobiCoreBridge.h
- Plugins/iOS/LobiCoreBridge.m
- Plugins/iOS/LobiCoreAPIBridge.m
- Plugins/iOS/LobiRankingBridge.m
- Scripts/LobiCoreBridge.cs
- Scripts/LobiCoreAPIBridge.cs
- Scripts/LobiRankingBridge.cs
- Scripts/LobiRankingAPIBridge.cs
```

（例）使用LobiRec框架時所須的程式碼

```
- Plugins/iOS/LobiCoreCommon.h
- Plugins/iOS/LobiCoreAPICommon.h
- Plugins/iOS/LobiCoreAPICommon.m
- Plugins/iOS/LobiCoreBridge.h
- Plugins/iOS/LobiCoreBridge.m
- Plugins/iOS/LobiCoreAPIBridge.m
- Plugins/iOS/LobiRecBridge.m
- Scripts/LobiCoreBridge.cs
- Scripts/LobiCoreAPIBridge.cs
- Scripts/LobiRecBridge.cs
- Scripts/LobiRecAPIBridge.cs
```

（例）使用LobiChat框架時所須的程式碼

```
- Plugins/iOS/LobiCoreCommon.h
- Plugins/iOS/LobiCoreAPICommon.h
- Plugins/iOS/LobiCoreAPICommon.m
- Plugins/iOS/LobiCoreBridge.h
- Plugins/iOS/LobiCoreBridge.m
- Plugins/iOS/LobiCoreAPIBridge.m
- Scripts/LobiCoreBridge.cs
- Scripts/LobiCoreAPIBridge.cs
```


<a name="2.0"></a>

### 新增至Unity專案

與一般的文件包相同，請由`Assets->Import Package->Custom Package...`選擇`Lobi.unitypackage`以匯入專案。  

<a name="2.1"></a>
### 自動設定Xcode專案
LobiSDK v5.3.4以上的版本依照下列頁面「自動設定Xcode專案」的步驟進行後，即可自動執行後面所述的「新增LobiCore框架」、「新增相依函式庫」等設定。

- [iOS Implement LobiRecSDK Unity](./iOS-Implement-LobiRecSDK-Unity-TW)

<a name="2.2"></a>

### 新增LobiCore框架

於LobiSDK使用聊天、錄影、排名等各項功能時，必須要有LobiCore框架。  
將LobiCore.framework、LobiCore.bundle自檔案系統拖曳至Xcode專案中以做新增。    

![](images/modularize/common01.png)  


<a name="2.3"></a>
 
### 設定Other Linker Flags

設定TARGETS -> 若Build Settings的Other Linker Flags中沒有`-ObjC`，請新增此程式碼。  

![](images/modularize/common02.png)  

<a name="2.4"></a>

### 設定Info.plist

為連結帳號至Lobi主要應用程式及建立應用程式間的連動性，需設定URL配置。   
請以`nakamapapp-<Client ID>`的形式，登錄URL配置。  
關於如何取得Client ID，請參照[Lobi SDK的導入前置流程](./iOS-Introduction-LobiSDK-TW)。    

![](images/modularize/common03.png)  


<a name="2.5"></a>

### 新增LobiRanking框架

將LobiRanking.framework、LobiRanking.bundle自檔案系統拖曳至Xcode專案中以做新增。

![](images/modularize/ranking-common01.png)  


<a name="2.6"></a>

### 新增相依函式庫

請在專案的TARGET設定 -> Build Phases的Link Binary with Libraries中新增下列framework。  
※若目標為包含iOS4.3版本的iOS，請將框架由required設定為optional。  
  
- LobiCore.framework
- libsqlite3.0.dylib
- OpenGLES.framework
- QuartzCore.framework
- MediaPlayer.framework
- MessageUI.framework
- CoreData.framework
- Security.framework
- CoreImage.framework (optional)
- StoreKit.framework (optional)
- AVFoundation.framework (optional)
- Foundation.framework (optional)
- AudioToolbox.framework (optional)
- AssetsLibrary.framework (optional)
- StoreKit.framework (optional)
- UIKit.framework (optional)

新增完畢的函式庫如以下圖像所示。  

![](images/modularize/rec-common01.png)  


<a name="3"></a>

## 安裝程式 - Lobi SDK初始化處理

- [LobiSDK初始化處理](#3.1)
- [設定viewController](#3.2)
- [針對URL配置的支援處理](#3.3)
- [確認處理程序](#3.4

為取得Unity的ViewController，以及進行Lobi SDK初始化，請對`Classes/UnityAppController.mm`進行以下修正。


```objectivec

#import "UnityAppController.h"
#import "iPhone_Sensors.h"

...

// 匯入Lobi專用的標頭
#import <LobiCore/LobiCore.h>
#include "../Libraries/LobiCoreBridge.h"

... 

- (BOOL)application:(UIApplication*)application didFinishLaunchingWithOptions:(NSDictionary*)launchOptions
{
    // 取得Unity的ViewController 
    LobiCore_set_root_view_controller_func(UnityGetGLViewController);

    // 執行初始化
    [LobiCore setupClientId:@"<Client ID>"
            accountBaseName:@"<預設的使用者名稱>"];
}

- (BOOL)application:(UIApplication *)application
            openURL:(NSURL *)url
  sourceApplication:(NSString *)sourceApplication
         annotation:(id)annotation
{
    if ([LobiCore handleOpenURL:url]) {
        return YES;
    }
    return NO;
}

```

- `clientID` (必備)  
請指定由開發人員專屬頁面([http://developer.lobi.co](http://developer.lobi.co))所取得的ID。

- `accountBaseName` (必備)  
註冊LobiSDK時所使用的預設使用者名稱。  
當使用者名稱重複時。將會自動變更為不同的使用者名稱。  
例如，當`accountBaseName`取名為「勇者」時，使用者名稱將會變更為「勇者1」、「勇者2」、「勇者3」……以此類推。  
製作的應用程式存有帳號概念時，建議將該帳號名稱取為`accountBaseName`。    
若應用程式並無帳號概念，也可以輸入固定值。      

#### ※LobiSDK的初始化設定必須在以下事件發生前執行完畢。  

- 使用LobiAPI Class，並使用API
- 顯示LobiCore / LobiRec / LobiRanking所提供的畫面，以及使用其功能


<a name="4"></a>

### 安裝程式 - 使用LobiRanking API

LobiRanking框架中可於呼叫註冊API，或於顯示排行榜畫面時建立帳號。  
建立框架的帳號乃是應用程式專用的帳號，也可以綁定Lobi本身所使用的主帳號。
透過綁定主帳號，可與Lobi本身的朋友們一起競爭排名。 

<a name="4.1"></a>

### 建立帳號

使用API建立帳號時，請使用以下的程式碼。

```csharp
LobiCoreAPIBridge.SignupWithBaseName(GAME_OBJECT_NAME, CALLBACK_METHOD_NAME, ACCOUNT_BASE_NAME);
```

- GAME_OBJECT_NAME  
	回呼函數所定義之遊戲物件名稱。  

- CALLBACK_METHOD_NAME  
	回呼函數的名稱。   

- ACCOUNT_BASE_NAME  
	所建立的使用者名稱。  

> **NOTE**  
> 建立帳號後，將無法再新增帳號。   

```csharp
if (GUI.Button(new Rect(0, 0, 200, 50), "Signup"))
{
    LobiCoreAPIBridge.SignupWithBaseName(name, "SignupWithBaseNameCallback", "id", "Nya-");
}

// LobiCoreAPIBridge.SignupWithBaseName 結束處理後所叫出的回呼函數
// 成功時
// message = {"id" : "id_hogehoge", status_code : "0", "result" : {"success" : "1"}}
// 失敗時
// message = {"id" : "id_hogehoge", status_code : "0" 以外, error : "error message"}
// 或者
// message = {"id" : "id_hogehoge", "error" : "1"}
void SignupWithBaseNameCallback(string message){
    Debug.Log(message);
    // ...
}
```

<a name="4.2"></a>

### 傳送得分

傳送得分時，請記述以下程式碼。

```csharp
LobiRankingAPIBridge.SendRanking(GAME_OBJECT_NAME, CALLBACK_METHOD_NAME, RANKING_ID, SCORE);
```

- GAME_OBJECT_NAME  
	回呼函數所定義之遊戲物件名稱。  

- CALLBACK_METHOD_NAME  
	回呼函數的名稱。  

- RANKING_ID  
	於管理頁面上所建立的面板ID。  

- SCORE  
	準備上傳的得分。請輸入整數 (System.Int64)。可在各面板之管理頁面設定格式等項目。  

```csharp
if (LobiCoreBridge.IsReady()) {
    /* 確認帳號是否建立完成 */
    LobiRankingAPIBridge.SendRanking(name, "SendRankingCallback", "id", "shippo", 1234);
}

// SendRanking 結束處理後所叫出的回呼函數
// 成功時
// message = {"id" : "id_hogehoge", status_code : "0", "result" : {"success" : "1"}}
// 失敗時
// message = {"id" : "id_hogehoge", status_code : "0" 以外, error : "error message"}
// 或者
// message = {"id" : "id_hogehoge", "error" : "1"}
void SendRankingCallback(string message) {
    Debug.Log(message);
    // ...
}
```

- Ranking ID  
	請指定由開發人員專屬頁面([http://developer.lobi.co](http://developer.lobi.co))所建立的應用程式Ranking ID。  

- Score  
	以整數形式傳送得分。  

- 顯示形式
	- 整數: 
		- 123 (欲顯示值)
		- 123 (傳送值)
	- 固定小數點: 
		- 小數點第1位 1.2 (欲顯示值)
		- 12 (傳送值)
	- 固定小數點:
		- 小數點第2位 1.21 (欲顯示值)
		- 121 (傳送值)
	- 固定小數點: 
		- 小數點第3位 2.342 (欲顯示值)
		- 2342 (傳送值)
	- 時間: 
		- 分 00:59 (欲顯示值)
		- 59 (傳送值)
		- 分 01:05 (欲顯示值)
		- 65 (傳送值)
	- 時間: 
		- 秒 00:00:59 (欲顯示值)
		- 59 (傳送值)
		- 秒 00:01:05 (欲顯示值)
		- 65 (傳送值)
	- 時間: 
		- 毫秒 固定小數點第3位 00:00:00.975 (欲顯示值)
		- 975 (傳送值)
		- 毫秒 固定小數點第3位 00:00:01.075 (欲顯示值)
		- 1075 (傳送值)

<a name="4.3"></a>

### 取得排行榜的詳細資訊

欲取得排行榜的詳細資訊，請記述以下的程式碼。

```csharp
LobiRankingAPIBridge.GetRanking(GAME_OBJECT_NAME, CALLBACK_METHOD_NAME, RANKING_ID, TYPE, RIGIN, CURSOR, LIMIT);
```

- GAME_OBJECT_NAME  
	回呼函數所定義之遊戲物件名稱。  

- CALLBACK_METHOD_NAME  
	回呼函數的名稱。    

- RANKING_ID  
	請指定由開發人員專屬頁面([http://developer.lobi.co](http://developer.lobi.co))所建立的應用程式Ranking ID。   

- TYPE  
	- LobiRankingAPIBridge.RankingRange.Today（本日）
	- LobiRankingAPIBridge.RankingRange.Week（本週）
	- LobiRankingAPIBridge.RankingRange.All（全部）
	- LobiRankingAPIBridge.RankingRange.LastWeek（上週）

	請選擇排行榜區間。  


- ORIGIN  
	- LobiRankingAPIBridge.RankingCursorOrigin.Top（最高名次）
	- LobiRankingAPIBridge.RankingCursorOrigin.Self（我的名次）  

	請選擇取得名次的基準。 

- CURSOR  
	選擇LobiRankingAPIBridge.RankingCursorOrigin.Top時，請指定由哪一位名次開始取得。

- LIMIT  
	選擇LobiRankingAPIBridge.RankingCursorOrigin.Top時，Cursor 請指定取得幾人名次。  
	選擇LobiRankingAPIBridge.RankingCursorOrigin.Self時，請指定取得前後幾人名次。

> **NOTE**  
> 在ORIGIN指定LobiRankingAPIBridge.RankingCursorOrigin.Self時，將會取得 (Limit所指定的數值 * 2 + 1) 。


```csharp
if (LobiCoreBridge.IsReady()) {
    /* 確認帳號是否建立完成 */
    LobiRankingAPIBridge.GetRanking (
		name,
		"GetRankingCallback",
		"id",
		"sippo",
		LobiRankingAPIBridge.RankingRange.All,
		LobiRankingAPIBridge.RankingCursorOrigin.Top,
		1,
		10
	);
}

// GetRanking 結束處理後所叫出的回呼函數
// 成功時
// message = {"id" : "id_hogehoge", status_code : "0", "result" : 下述回應}
// 失敗時
// message = {"id" : "id_hogehoge", status_code : "0" 以外, error : "error message"}
// 或者
// message = {"id" : "id_hogehoge", "error" : "1"}
void GetRankingCallback(string message) {
    Debug.Log(message);
    // ...
}
```

> **NOTE**  
> 在ORIGIN指定LobiRankingAPIBridge.RankingCursorOrigin.Self時，將會取得 (Limit所指定的數值 * 2 + 1) 。

<回應範例:成功時>
回應為下列形式之json文檔。

```json
{
    "cursor" : "1",
    "limit"  : "10",
    "orders" : [
        {
            "display_score" : "12345條",
            "icon"          : "https://lobi.co/img/icon/none_user_72.png",
            "is_self"       : "0",
            "name"          : "小貓1",
            "rank"          : "1",
            "score"         : "12345",
            "uid"           : "a1f952adefa56fdc2a83a0bc108e77384ff35a46",
        },
        {
            "display_score" : "1234條",
            "icon"          : "https://lobi.co/img/icon/none_user_72.png",
            "is_self"       : "1",
            "name"          : "小貓2",
            "rank"          : "2",
            "score"         : "1234",
            "uid"           : "3d442d023d04d8f4735171c614a2d945febd2f30",
        },
        ...
    ],
    "ranking" : {
        "icon"       : "https://lobi.co/img/icon/none_appranking_120.png",
        "id"         : "shippo",
        "join_count" : "100",
        "name"       : "吸尾巴",
    },
    "self_order" : {
        "display_score" : "12345條",
        "icon"          : "https://lobi.co/img/icon/none_user_72.png",
        "is_self"       : "0",
        "name"          : "小貓1",
        "rank"          : "1",
        "score"         : "12345",
        "uid"           : "a1f952adefa56fdc2a83a0bc108e77384ff35a46",
    },
    "total_results" : "10"
}
```


> **NOTE**  
> 在`self_order`裡設定自己的排行榜資料。若玩家沒有上傳得分至排行榜，`self_order`的數值將為空白。


<a name="4.4"></a>

### 取得排行榜一覽

欲取得指定玩家的排行榜一覽時，請記述以下程式碼。

```csharp
/* 取得自己的排行榜一覽時 */
LobiRankingAPIBridge.GetRankingList(GAME_OBJECT_NAME, CALLBACK_METHOD_NAME, TYPE)
/* 取得指定玩家的排行榜一覽時 */
LobiRankingAPIBridge.GetRankingList(GAME_OBJECT_NAME, CALLBACK_METHOD_NAME, TYPE, UID)
```

- TYPE	
	- Range.Today（本日）
	- Range.Week（本週）
	- Range.All（全部）
	- Range.LastWeek（上週）  

	請選擇排行榜區間。  

- UID  
	指定欲取得的玩家ID。

```csharp
if (LobiCoreBridge.IsReady()) {
    /* 確認帳號是否建立完成 */
    LobiRankingAPIBridge.GetRankingList(
		name,
		"GetRankingListCallback",
		"id",
		LobiRankingAPIBridge.RankingRange.All
	);
}

// GetRankingList 結束處理後所叫出的回呼函數
// 成功時
// message = {"id" : "id_hogehoge", status_code : "0", "result" : 下述回應}
// 失敗時
// message = {"id" : "id_hogehoge", status_code : "0" 以外, error : "error message"}
// 或者
// message = {"id" : "id_hogehoge", "error" : "1"}
void GetRankingCallback(string message){
    Debug.Log(message);
    // ...
}
```


```json
{
    "app" : {
        "appstore_uri"  : "http://phobos.apple.com/...",
        "playstore_uri" :"https://play.google.com/store/...",
        "icon"          : "https://lobi.co/img/icon/none_app_120.png",
        "name"          : "貓咪排行榜",
        "uid"           : "444323ed3ee431c93e2973af27de611c6571666d"
    },
    "rankings" : [
        {
            "order" : {
                "display_score" : "12345條",
                "icon"          : "https://lobi.co/img/icon/none_user_72.png",
                "is_self"       : "0",
                "name"          : "小貓1",
                "rank"          : "1",
                "score"         : "12345",
                "uid"           : "a1f952adefa56fdc2a83a0bc108e77384ff35a46",
            },
            "ranking" : {
                "icon"       : "https://lobi.co/img/icon/none_appranking_120.png",
                "id"         : "shippo",
                "join_count" : "100",
                "name"       : "吸尾巴",
            }
        },
        ...
    ]
}
```

> **NOTE**  
> 在`order`裡設定自己的排行榜資料。若玩家沒有上傳得分至排行榜，`order`的數值將為空白。

<a name="4.5"></a>

### 顯示排行榜畫面

欲顯示排行版畫面，請記述下列程式碼。

```csharp
LobiRankingBridge.PresentRanking();
```

<a name="5"></a>

## LobiSDK多語系支援

LobiSDK目前支援以日語及英語撰寫程式。
當遊戲為純日語，而該遊戲內的LobiSDK卻僅顯示英語時，必須變更所導入之專案本身的預設語言。

如下圖所示，從TARGET的Info頁籤，將`Localization native development region`的數值設定為`Japan`，並且將`Localizations`的數值更改為`Japanese`後即可支援。

變更預設語言也無法顯示日語的LobiSDK時，請在專案內新增`InfoPlist.strings`。

![](images/chat/infoplist_string01.png)

開啟Xcode右方的公用程式，執行`InfoPlist.strings`在地化。

![](images/chat/infoplist_string02.png)

新增完畢的InfoPlist.strings將會依照各語言建立。

![](images/chat/infoplist_string03.png)

----

<a name="6"></a>

## 問與答
- [問與答](./LobiSDK-FAQ-TW)  

<a name="7"></a>

## 其他框架的安裝及導入

- [Lobi REC的安裝及導入(iOS)](./iOS-Implement-LobiRecSDK-Unity-TW)  

