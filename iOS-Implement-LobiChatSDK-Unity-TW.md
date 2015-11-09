# LobiChat（原NakamapSDK）的安裝及導入方法(iOS)
      
若您使用4.0.0以下版本的SDK（原NakamapSDK），請參照[原文件](/iOS-SDK-Docs-Old)。

- [LobiChat簡介](#1)
- [新增函式庫至Xcode專案及專案設定](#2)
- [安裝程式 - 執行Lobi SDK初始化](#3)
- [安裝程式 - 使用external id進行註冊](#4)
- [安裝程式 - 更新玩家名稱與大頭貼圖片](#5)
- [安裝程式 - 好友設定](#6)
- [安裝程式 - 顯示聊天群組名單](#7)
- [安裝程式 - 建立並顯示聊天群組](#8)
- [安裝程式 - 登錄轉移至應用程式個人資料的處理程序](#9)
- [問與答 - 以遊戲中使用的名稱進行註冊](#10)
- [問與答 - 從聊天頻道開啟應用程式，並將訊息交付至應用程式端](#11)
- [問與答 - 取得Lobi帳號是否已存在的資訊](#12)
- [問與答 - 切換公開群組的開啟與關閉](#13)
- [問與答 - LobiSDK多語系支援](#14)
- [問與答 - 與LobAPI之連動事宜](#15)
- [問與答 - 其他](#16)
- [其他框架的安裝及導入](#17)

## 請事先閱讀以下內容

- [LobiChatSDK的功用](./About-LobiChatSDK-TW)
- [Lobi SDK的導入前置流程](./iOS-Introduction-LobiSDK-TW)  
- [Lobi SDK v6.2.0以上版本的導入方法](./Implement-LobiChatSDK-ExID-Edition-TW)  

<a name="1"></a>

##  LobiChat簡介

LobiChat是用以將群組聊天功能，安裝至iOS/Android應用程式之SDK。
透過LobiChat即可簡單新增應用程式玩家之間的交流功能。
以下為具體應用範例。

- 提供僅限特定玩家加入之聊天功能，如隊員專用之隊頻等
- 提供全體玩家皆可加入之聊天功能，如初學者發問頻道或資訊交流頻道等。

安裝SDK時，僅需將LobiChatSDK框架加入既有的專案，並且新增幾行程式碼即可完成。

- 支援OS: iOS 6.0 或以上版本  
- 支援架構: armv7, armv7s, arm64
- 僅支援縱向畫面
- 需事先準備的檔案與資料

	? LobiCore框架、組件 (LobiSDK整合框架)
	? LobiChat框架、組件 
	? Client ID

### LobiChat框架結構  

LobiChat框架由下列多個檔案建構而成。  

#### 框架檔案
- LobiChat.framework  
包含LobiChat程式的主要框架

#### 標頭檔案
- LobiChat.h (與LobiChat框架同放一起)

#### 組合檔案
- LobiChat.bundle  
素材整合檔案，包含LobiChat的圖像檔案與在地化檔案。  

### Client ID

使用Lobi SDK必須備有Client ID。  
Client ID可自[開發人員專屬頁面](http://developer.lobi.co)取得。  
詳細內容請參照[Lobi SDK的導入前置流程](./iOS-Introduction-LobiSDK-TW)。  


### LobiSDK所提供的使用者介面

LobiChatSDK可提供聊天功能（LobiChat.framework）。
以下為透過LobiChatSDK導入聊天功能後，供使用者體驗之流程範例。

### 供使用者體驗之流程範例
  <table cellspacing="10" border="0">
    <tr>
      <td>![](images/chat/game_screen.png)</td>
      <td>![](images/chat/login_screen.png)</td>
      <td>![](images/chat/group_list_screen.png)</td>
    </tr>
    <tr>
      <td><center>遊戲畫面</center></td>
      <td><center>使用條款確認畫面</center></td>
      <td><center>群組名單</center></td>
    </tr>
  </table>

1. 點擊遊戲畫面中顯示聊天畫面的按鈕。
2. 按下所顯示的按鈕，同意使用條款。
3. 顯示群組名單後，即可開始聊天。


#### LobiChat

LobiChat Class提供以下功能。

- 顯示聊天群組名單（私人群組、公開群組）
- 建立聊天群組
- 指定聊天群組並顯示聊天畫面

依據LobiChat Class所顯示的ViewController，其內部使用了Lobi主要應用程式所提供的聊天系統。

![](images/chat/chat_activity.png)

<a name="2"></a>

## 新增框架至Xcode專案及專案設定

- [自動設定Xcode專案](#2.0)
- [新增LobiCore框架](#2.1)
- [設定Other Linker Flags](#2.2)
- [設定Info.plist](#2.3)
- [新增LobiChat框架](#2.4)
- [新增相依函式庫](#2.5)  

<a name="2.0"></a>

### 自動設定Xcode專案
LobiSDK v5.3.4以上的版本依照下列頁面「自動設定Xcode專案」的步驟進行後，即可自動執行後面所述的「新增LobiCore框架」、「新增相依函式庫」等設定。

- [iOS Implement LobiRecSDK Unity](./iOS-Implement-LobiRecSDK-Unity-TW)


<a name="2.1"></a>

### 新增LobiCore框架

於LobiSDK使用聊天、錄影、排名等各項功能時，必須要有LobiCore框架。  
將LobiCore.framework、LobiCore.bundle自檔案系統拖曳至Xcode專案中以做新增。  

![](images/modularize/common01.png)  

<a name="2.2"></a>
 
### 設定Other Linker Flags

設定TARGETS -> 若Build Settings的Other Linker Flags中沒有`-ObjC`，請新增此程式碼。  

![](images/modularize/common02.png)  

<a name="2.3"></a>

### 設定Info.plist

為連結帳號至Lobi主要應用程式及建立應用程式間的連動性，需設定URL配置。   
請以`nakamapapp-<Client ID>`的形式，登錄URL配置。 
有關如何取得Client ID，請參照[Lobi SDK的導入前置流程](./iOS-Introduction-LobiSDK-TW)。  

![](images/modularize/common03.png)  


<a name="2.4"></a>

### 新增LobiChat框架
※ 導入LobiChatSDK前，請確認是否已導入LobiCore.framework。
※ 如尚未導入LobiCore.framework，則LobiChat將無法正常運作。

將LobiChat.framework、LobiChat.bundle自檔案系統拖曳至Xcode專案中以做新增。  

![](images/chat/chat-common01.png)  


<a name="2.5"></a>

### 新增相依函式庫

請在專案的TARGET設定 -> Build Phases的Link Binary with Libraries中新增下列framework。  
※若目標為包含iOS4.3版本的iOS，請將框架由required設定為optional。  

- LobiCore.framework
- libsqlite3.0.dylib
- OpenGLES.framework
- QuartzCore.framework
- Security.framework
- MessageUI.framework
- MobileCoreServices.framework
- CoreImage.framework (optional)
- StoreKit.framework (optional)
- AVFoundation.framework (optional)
- Foundation.framework (optional)
- AudioToolbox.framework (optional)
- AssetsLibrary.framework (optional)
- StoreKit.framework (optional)
- UIKit.framework (optional)

新增完畢的函式庫如以下圖像所示。  

![](images/chat/chat-common02.png)

<a name="2.6"></a>

## 安裝步驟 - iOS Unity

### Unitypackage的結構

- Lobi.unitypackage  
本文件包囊括了讓LobiSDK與Unity程式連動的檔案。  

文件包內包含以下檔案。

- Plugins/iOS/LobiCoreCommon.h
- Plugins/iOS/LobiCoreAPICommon.h
- Plugins/iOS/LobiCoreAPICommon.m
- Plugins/iOS/LobiCoreBridge.h
- Plugins/iOS/LobiCoreBridge.m
- Plugins/iOS/LobiCoreAPIBridge.m
- Plugins/iOS/LobiChatBridge.m
- Plugins/iOS/LobiRecBridge.m
- Plugins/iOS/LobiRankingBridge.m
- Scripts/LobiCoreBridge.cs
- Scripts/LobiCoreAPIBridge.cs
- Scripts/LobiChatBridge.cs
- Scripts/LobiChatAPIBridge.cs
- Scripts/LobiRankingBridge.cs
- Scripts/LobiRankingAPIBridge.cs
- Scripts/LobiRecBridge.cs
- Scripts/LobiRecAPIBridge.cs

請在各框架中使用必要的程式碼。為了與LobiCore相依，請在所有框架中包含LobiCore*。

（例）使用LobiChat框架時所須的程式碼

```
- Plugins/iOS/LobiCoreCommon.h
- Plugins/iOS/LobiCoreAPICommon.h
- Plugins/iOS/LobiCoreAPICommon.m
- Plugins/iOS/LobiCoreBridge.h
- Plugins/iOS/LobiCoreBridge.m
- Plugins/iOS/LobiCoreAPIBridge.m
- Plugins/iOS/LobiChatBridge.m
- Scripts/LobiCoreBridge.cs
- Scripts/LobiCoreAPIBridge.cs
- Scripts/LobiChatBridge.cs
- Scripts/LobiChatAPIBridge.cs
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

<a name="2.7"></a>

### 新增至Unity專案

與一般的文件包相同，請由`Assets->Import Package->Custom Package...`選擇`Lobi.unitypackage`以匯入專案。  


<a name="3"></a>

## 安裝程式 - Lobi SDK初始化處理

- [LobiSDK初始化處理](#3.1)
- [設定viewController](#3.2)
- [針對URL配置的支援處理](#3.3)
- [確認處理程序](#3.4)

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
- 顯示LobiCore / LobiChat / LobiRec / LobiRanking所提供的畫面，以及使用其功能

<a name="4"></a>

## 安裝程式 - 使用external id進行註冊

使用external id註冊Lobi聊天頻道的方法。
v6.2.0以上版本的SDK必須使用external id註冊。

有關external id的詳細內容，請參照下列文件。

[有關Exid與遊戲玩家](https://github.com/nakamap/docs/wiki/sdk-account-transfer_EN)

```
LobiCoreAPIBridge.SignupWithBaseName(GAME_OBJECT_NAME, CALLBACK_METHOD_NAME, "UserName", ENCRYPTED_EXTERNAL_ID, ENCRYPT_IV);

// LobiCoreAPIBridge.SignupWithBaseName 處理結束後，被呼叫的回呼函數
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

- GAME_OBJECT_NAME  
  回呼函數所定義的遊戲物件名稱。  

- CALLBACK_METHOD_NAME  
  回呼函數的名稱。
  
- ENCRYPTED_EXTERNAL_ID  
  加密過的external id。
　
- ENCRYPT_IV  
  加密時所產生的iv。

<a name="5"></a>

## 安裝程式 - 更新玩家名稱與大頭貼圖片

更新已登入玩家的玩家名稱與大頭貼圖片的方法。

```
LobiCoreAPIBridge.UpdateUserName(GAME_OBJECT_NAME, CALLBACK_METHOD_NAME, "newName");
LobiCoreAPIBridge.UpdateUserIcon(GAME_OBJECT_NAME, CALLBACK_METHOD_NAME, "imagePath");
```

- GAME_OBJECT_NAME  
  回呼函數所定義的遊戲物件名稱。  

- CALLBACK_METHOD_NAME  
  回呼函數的名稱。

<a name="6"></a>

## 安裝程式 - 好友設定

SDK內設定好友的方法。

```
string[] friendsList = new string[] {"exid-1","exid-2"};
LobiChatBridge.SetFriendsList(friendsList);
```

<a name="7"></a>

## 安裝程式 - 顯示聊天群組名單。

- [顯示聊天群組名單畫面](#7.1)
- [確認處理程序](#7.2)

<a name="7.1"></a>

### 顯示聊天群組名單畫面

顯示Lobi聊天群組名單畫面（公開群組名單、私人群組名單）時，需使用`LobiChatBridge.PresentGroupListWithGroupListType`。`GroupListType`可指定公開群組名單（Public）或私人群組名單（Private）。

請設置用以顯示聊天群組名單之任意按鈕，並依照範例所示安裝`PresentGroupListWithGroupListType`。

```csharp

// 顯示公開群組名單
LobiChatBridge.PresentGroupListWithGroupListType(GroupListType.Public);

// 顯示私人群組名單
LobiChatBridge.PresentGroupListWithGroupListType(GroupListType.Private);

```

<a name="7.2"></a>

### 確認處理程序
請確認是否可正確執行下列事項。 

- 點擊用以顯示聊天群組名單之任意配置的按鈕後，會顯示聊天群組名單。
- 群組名單（公開群組名單、私人群組名單）是否如同指定顯示。
- 初次開啟群組名單時，會顯示是否同意使用條款的畫面。　


<a name="8"></a>

## 安裝程式 - 建立並顯示聊天群組。

- [建立群組](#8.1)
- [確認處理程序](#8.2)


<a name="8.1"></a>

### 建立群組

可設定任意名稱（不可重複）以建立聊天群組。
透過`CreateGroupWithGroupExId`函式，可指定`GroupExID`與`群組名稱`並建立私人群組，顯示所建立之ViewController。

※ `GroupExID`與`群組名稱`皆為所導入之遊戲專屬。安裝範例如下。


```csharp
LobiChatBridge.CreateGroupWithGroupExId(GAME_OBJECT_NAME, CALLBACK_METHOD_NAME, GROUPEXID, GROUPNAME);
```

- GAME_OBJECT_NAME  
  回呼函數所定義的遊戲物件名稱。  

- CALLBACK_METHOD_NAME  
  回呼函數的名稱。  

- GROUPEXID  
  若指定的GROUPEXID已存在，將返還群組ID所指定的聊天群組。  
  若指定的GROUPEXID不存在，將以指定的群組名稱為基礎，建立聊天群組。  

- GROUPNAME  
  所建立的群組名稱。  

> **NOTE**  
> 建立帳號後，將無法再新增帳號。  

```csharp
if (GUI.Button(new Rect(0, 0, 200, 50), "CreateGroupWithGroupExId"))
{
    LobiChatBridge.CreateGroupWithGroupExId(name, "CreateGroupWithGroupExIdCallback", "lobichatsdksampleID", "LobiChatSDKsampleName");
}

// LobiChatBridge.CreateGroupWithGroupExId 處理結束後所叫出的回呼函數
// 成功時
// message = {"status_code” : “0", "result" : {"success" : "1"}};
// 失敗時
// message = {"status_code" : “102", "error" : "1"};
void CreateGroupWithGroupExIdCallback(string message) {
    Debug.Log(message);
    // ...
}
```

<a name="8.3"></a>

### 確認處理程序
請確認是否能正確執行下列事項。 

- 點擊用以建立聊天群組之任意配置的按鈕後，會建立聊天群組。
- 會顯示所建立之聊天群組。
- 初次開啟群組名單時，會顯示是否同意使用條款的畫面。　　

<a name="9"></a>

## 安裝程式 - 登錄轉移至應用程式個人資料的處理程序

於SDK內的玩家個人資料，登錄按下「遊戲個人資料」按鈕時所叫出之處理程序的方法。

```
LobiChatBridge.SetGameProfileListener(GAME_OBJECT_NAME, CALLBACK_METHOD_NAME);
```

- GAME_OBJECT_NAME  
  回呼函數所定義之遊戲物件名稱。  

- CALLBACK_METHOD_NAME  
  回呼函數的名稱。

當按下「遊戲個人資料」按鈕時，便會關閉SDK畫面並叫出遊戲物件`GAME_OBJECT_NAME`的`CALLBACK_METHOD_NAME`函式。請於函式內，記述轉移至應用程式個人資料的處理程序。

<a name="4.1"></a>

### 建立帳號

使用API建立帳號時，請使用以下的程式碼。

```csharp
LobiCoreAPIBridge.SignupWithBaseName(GAME_OBJECT_NAME, CALLBACK_METHOD_NAME,  ACCOUNT_BASE_NAME);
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

// LobiCoreAPIBridge.SignupWithBaseName 處理結束後所叫出的回呼函數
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

關於LobiAPI的詳細使用方式，請參照[本文件](http://kayac.github.io/Lobi/iOS/LobiSDK/LobiReference/Classes/LobiAPI.html)。

<a name="11"></a>

## 從聊天頻道開啟應用程式，並將訊息交付至應用程式端
**※使用此功能必須由[此處](https://developer.lobi.co/myapps)變更應用程式的設定。**  
請由SDK選單列→[應用程式一覽]→[對象應用程式]→[編輯基本資料]→[連結功能]
來開啟連結功能。

![](images/chat/activate_link.png)

可在聊天訊息包含「#<文字列>」之下，將該文字列交付至應用程式端。
為了在應用程式端接收文字列，AppDelegate必須完成以下的安裝。

```objectivec
- (BOOL)application:(UIApplication *)application
            openURL:(NSURL *)url
  sourceApplication:(NSString *)sourceApplication
         annotation:(id)annotation
{
    if ([LobiCore handleOpenURL:url])
    {
        if ([LobiChat appFromURL:url])
        {
            NSLog(@"%@",[LobiChat appFromURL:url]);
            
            //於此記述處理接收訊息的程式碼
            
            return YES;
        }
    }
    return NO;    
}
```

![](images/chat/openApp.png)

<a name="12"></a>

## 取得Lobi帳號是否已存在的資訊

可從`LobiCoreBridge.IsSignedIn()`取得Lobi帳號是否已存在的資訊。
為能依情況進行處理，必須使其分岔如下。

```csharp
if (LobiCoreBridge.IsSignedIn()) {    
	// Lobi帳號已存在的處理方式
} else {
    // Lobi帳號不存在的處理方式
}
```

<a name="13"></a>

## 切換公開群組的開啟與關閉

設定公開群組顯示與否的方法。
若不想顯示公開群組，請執行以下程序。

```
LobiChatBridge.SetPublicChatEnable(false);
```

<a name="14"></a>

## LobiSDK多語系支援

LobiSDK目前支援以日語及英語撰寫程式。
當遊戲為純日語，而該遊戲內的LobiSDK卻僅顯示英語時，必須變更所導入之專案本身的預設語言。

如下圖所示，從TARGET的Info頁籤，將`Localization native development region`的數值設定為`Japan`，並且將`Localizations`的數值更改為`Japanese`後即可支援。

變更預設語言也無法顯示日語的LobiSDK時，請在專案內新增`InfoPlist.strings`。

![](images/chat/infoplist_string01.png)

開啟Xcode右方的公用程式，執行`InfoPlist.strings`在地化。

![](images/chat/infoplist_string02.png)

新增完畢的InfoPlist.strings將會依照各語言建立。

以上是多語系支援的說明。請確認在LobiSDK上可顯示日語。

![](images/chat/infoplist_string03.png)

<a name="15"></a>

## 與LobAPI之連動事宜

LobiSDK備有與部分LobiAPI連動的結構。
目前所提供的功能如下。

- 貼圖成就功能
- 好友管理功能
- 群組管理功能

有關LobiAPI的規格請參照[LobiAPI Class Reference](http://kayac.github.io/Lobi/iOS/LobiSDK/LobiReference/Classes/LobiAPI.html)。

<a name="16"></a>

## 問與答
- [問與答](./LobiSDK-FAQ)  

<a name="17"></a>

## 其他框架的安裝及導入

- [Lobi REC的安裝與導入(iOS)](./iOS-Implement-LobiRecSDK-Unity-TW)  
- [Lobi Ranking的安裝與導入(iOS)](./iOS-Implement-LobiRankingSDK-Unity-TW)  
