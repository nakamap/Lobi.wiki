# LobiChat（原NakamapSDK）的安裝及導入方法(iOS)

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
- [其他框架的安裝及導入](#16)

**※關於[Unity專用LobiChat的安裝及導入方法](iOS-Implement-LobiChatSDK-Unity-TW)**

## 請事先閱讀以下內容

- [LobiChatSDK的功用](./About-LobiChatSDK-TW)
- [Lobi SDK的導入前置流程](./iOS-Introduction-LobiSDK-TW)  
- [Lobi SDK v6.2.0以上版本的導入方法](./Implement-LobiChatSDK-ExID-Edition-TW)  
<a name="1"></a>


##  LobiChat簡介

LobiChat是用以將群組聊天功能，導入iOS/Android應用程式之SDK。
透過LobiChat即可簡單新增應用程式玩家之間的交流功能。
以下為具體應用範例。

- 提供僅限特定玩家加入之聊天功能，如隊員專用之隊頻等。
- 提供全體玩家皆可加入之聊天功能，如初學者發問頻道或資訊交流頻道等。

安裝SDK時，僅需將LobiChatSDK框架加入既有的專案，並且新增幾行程式碼即可完成。

- 支援OS：iOS 6.0以上版本   
- 支援架構：armv7、armv7s、arm64
- 僅支援縱向畫面
- 需事先準備的檔案與資料

	・ LobiCore框架、組件（LobiSDK整合框架）
	・ LobiChat框架、組件
	・ Client ID

### LobiChat框架結構 

LobiChat框架由下列多個檔案建構而成。   

#### 框架檔案
- LobiChat.framework  
包含LobiChat程式的主要框架  

#### 標頭檔案
- LobiChat.h（與LobiChat框架同放一起）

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

- [新增LobiCore框架](#2.1)
- [設定Other Linker Flags](#2.2)
- [設定Info.plist](#2.3)
- [新增LobiChat框架](#2.4)
- [新增相依函式庫](#2.5)  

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

<a name="3"></a>

## 安裝程式 - 執行Lobi SDK初始化

- [LobiSDK初始化處理](#3.1)
- [設定viewController](#3.2)
- [針對URL配置的支援處理](#3.3)
- [確認處理程序](#3.4)

<a name="3.1"></a>

### LobiSDK初始化處理

為執行Lobi SDK初始化，請將下列標頭檔案匯入`AppDelegate.m`中。    

```objectivec
#import <LobiCore/LobiCore.h>
```  

啟動應用程式時，會執行LobiSDK的初始化設定。 
請在AppDelegate的`application:didFinishLaunchingWithOptions:`函式中插入以下程式碼。

```objectivec
- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions
{
	[LobiCore setupClientId:@"Client ID" accountBaseName:@"預設使用者名稱"];

```  

![](images/modularize/common04.png)  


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

<a name="3.2"></a>

### 設定viewController

為顯示LobiSDK的聊天與個人資料畫面等，以`LobiCore`的`setRootViewController`函式設定UIWindow Class所設定的viewController。

請在AppDelegate的`application:didFinishLaunchingWithOptions:`函式中插入以下程式碼。

```objectivec
/// 中間省略……
    
    self.window = [[UIWindow alloc] initWithFrame:[[UIScreen mainScreen] bounds]];
    // Override point for customization after application launch.
    self.window.backgroundColor = [UIColor whiteColor];
    self.window.rootViewController = [[ViewController alloc] init];

    // set the Navigation Controller as the root view controller
	[LobiCore setRootViewController:self.window.rootViewController];
    
    // make main window visible
	[self.window makeKeyAndVisible];
    
	return YES;
}
```  

![](images/modularize/common06.png)  


<a name="3.3"></a>

### 針對URL配置的支援處理

為了掌控因URL配置而不同的事件，請在`AppDelegate.m`中新增以下程式碼。

```objectivec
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

![](images/modularize/common05.png)  

<a name="3.4"></a>

### 確認處理程序

以上即為安裝LobiSDK所需的最低限度安裝。請確認接下來的事項有正確執行。

- 請確認應用程式會在safari存取"nakamapapp-<Client ID>://"後啟動。

<a name="4"></a>

## 安裝程式 - 使用external id進行註冊

使用external id註冊Lobi聊天頻道的方法。
v6.2.0以上版本的SDK必須使用external id註冊。

有關external id的詳細內容，請參照下列文檔。

[有關Exid與遊戲玩家](https://github.com/nakamap/docs/wiki/sdk-account-transfer-TW)

```
#import <LobiCore/LobiAPI.h>
/// 中間省略……
[LobiAPI signupWithBaseName:@"massive"
        encryptedExternalId:@"xxxxxxxxxxxxxxxxxxxxx=="
                  encryptIv:@"yyyyyyyyyyyyyyyyyyyyy=="
                    handler:^(LobiNetworkResponse *res) {
    if(res.error) {
        return;
    }
    // 註冊成功
}];
```

<a name="5"></a>

## 安裝程式 - 更新玩家名稱與大頭貼圖片

更新已註冊玩家的玩家名稱與大頭貼圖片的方法。

```
#import <LobiCore/LobiAPI.h>
/// 中間省略……
[LobiAPI updateUserName:@"newName" completion:^(LobiNetworkResponse *res) {
    if(res.error) {
        return;
    }
    // 成功更新玩家名稱
}];
     
[LobiAPI updateUserIcon:image completion:^(LobiNetworkResponse *res) {
    if(res.error) {
        return;
    }
    // 成功更新大頭貼圖片
}];
```

<a name="6"></a>

## 安裝程式 - 好友設定

SDK內設定好友的方法。

```
#import <LobiChat/LobiChat.h>
/// 中間省略……
[LobiChat setFriendsList:@[@"exid-1", @"exid-2", @"exid-3"]];
```

<a name="7"></a>

## 安裝程式 - 顯示聊天群組一覽。

- [LobiChat的import](#7.1)
- [安裝presentGroupListWithGroupListType函式](#7.2)
- [確認處理程序](#7.3)

<a name="7.1"></a>

### LobiChat的import

匯入`<LobiChat/LobiChat.h>`。  

```objectivec
#import <LobiChat/LobiChat.h>
```  

<a name="7.2"></a>

### presentGroupListWithGroupListType:安裝函式

顯示Lobi聊天群組名單畫面（公開群組名單、私人群組名單）時，需安裝`presentGroupListWithGroupListType:`。`GroupListType`可指定公開群組名單（LobiChatGroupListTypePublic）或私人群組名單（LobiChatGroupListTypePrivate）。

請設置用以顯示聊天群組名單之任意按鈕，並依照範例所示安裝`presentGroupListWithGroupListType:`。

```objectivec
UIButton *button = [UIButton buttonWithType:UIButtonTypeRoundedRect];;
button.frame = CGRectMake(100,100,120,32);
[button setTitle:@"Open Chat Groups" forState:UIControlStateNormal];
[button addTarget:self
           action:@selector(presentPublicGroupList)
 forControlEvents:UIControlEventTouchUpInside];

[self.view addSubview:button];
```


```objectivec
- (void)presentPublicGroupList
{
    // 開啟公開群組一覽
    [LobiChat presentGroupListWithGroupListType:LobiChatGroupListTypePublic];
}

- (void)presentPrivateGroupList
{
    // 開啟私人群組一覽
    [LobiChat presentGroupListWithGroupListType:LobiChatGroupListTypePrivate];
}
```

<a name="7.3"></a>

### 確認處理程序
請確認是否可正確執行下列事項。

- 點擊用以顯示聊天群組名單之任意配置的按鈕後，會顯示聊天群組名單。
- 群組名單（公開群組名單、私人群組名單）是否如同指定顯示。
- 初次開啟群組名單時，會顯示是否同意使用條款的畫面。



<a name="8"></a>

## 安裝程式 - 建立並顯示聊天群組。

- [createGroupWithGroupExid:groupName:handler:安裝函式](#8.1)
- [presentChatViewController:安裝函式](#8.2)
- [確認處理程序](#8.3)


<a name="8.1"></a>

### createGroupWithGroupExid:groupName:handler:安裝函式

可設定任意名稱（不可重複）以建立聊天群組。
透過`createGroupWithGroupExid:groupName:handler:`函式，可指定`GroupExID`與`群組名稱`並建立私人群組，並且以Blocks返還所建立的ViewController。
※　若指定的GroupExID不存在，將以指定的群組名稱為基礎，建立聊天群組。 
※　若指定的GroupExID已存在，將返還群組ID所指定的聊天群組。
`GroupExID`與`群組名稱`皆為所導入之遊戲專屬。安裝範例如下。

關於ExID
[https://github.com/nakamap/docs/wiki/ExID](https://github.com/nakamap/docs/wiki/ExID-TW)  

<a name="8.2"></a>

### presentChatViewController:安裝函式

為顯示以上述`createGroupWithGroupExid:groupName:handler:`函式所建立的ViewController，
必須安裝`presentChatViewController:`函式，
安裝方式如下。

```objectivec
    [LobiChat createGroupWithGroupExid:@"lobichatsdksampleID"
                             groupName:@"LobiChatSDKsampleName"
                               handler:^(UIViewController *viewController) {
                                   if (!viewController) {
                                       // error
                                       return;
                                   }
                                   // 以所返還的ViewController開啟聊天
                                   [LobiChat presentChatViewController:viewController];
                               }];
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

請在安裝了`LobiChatGameProfileDelegate`的Class內，執行`[LobiChat setGameProfileDelegate:self];`。
按下「遊戲個人檔案」按鈕時，便會關閉SDK的畫面並叫出`- (void)onGameProfile:(NSString *)value`。
請於`- (void)onGameProfile:(NSString *)value`內，記述轉移至應用程式個人資料的處理程序。

<a name="10"></a>

## 以遊戲中所使用的名稱進行註冊

以下為使用在遊戲中決定的名稱，註冊Lobi聊天頻道的方法。
通常會自動於開啟聊天畫面時進行註冊，因此並無必要，但倘若玩家希望以遊戲中使用的名稱註冊時，可使用下列函式。

```
[LobiAPI signupWithBaseName:@"massive" completion:^(LobiNetworkResponse *res) {
    if(res.error) {
        return;
    }
    // 註冊成功
}];
```

LobiAPI的詳細使用方法請參照下列[文檔](http://kayac.github.io/Lobi/iOS/LobiSDK/LobiReference/Classes/LobiAPI.html)。

<a name="11"></a>

## 從聊天頻道開啟應用程式，並將訊息交付至應用程式端
**※使用此功能必須由[此處](https://developer.lobi.co/myapps)變更應用程式的設定。** 
請由SDK選單列→[應用程式一覽]→[對象應用程式]→[編輯基本資料]→[連結功能]
來開啟連結功能。

![](images/chat/activate_link.png)

可在聊天訊息包含「#<字串>」之下，將該字串交付至應用程式端。
為了在應用程式端接收字串，AppDelegate必須完成以下的安裝。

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

可從`[LobiCore isSignedIn]`取得Lobi帳號是否已存在的資訊。
為能依情況進行處理，必須使其分岔如下。
您同樣可透過`[LobiCore hasExidUser]`取得附有external id的Lobi帳號是否已存在的資訊。

```objectivec
if ([LobiCore isSignedIn]) {    
    // Lobi帳號已存在的處理方式
} else {
    // Lobi帳號不存在的處理方式
}
```

<a name="13"></a>

## 切換公開群組的開啟與關閉

設定公開群組顯示與否的方法。
若不想顯示公開群組，請執行以下程序。

```objectivec
[LobiChat setPublicChatEnable:false];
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
- 群組管理功能

有關LobiAPI的規格請參照[LobiAPI Class Reference](http://kayac.github.io/Lobi/iOS/LobiSDK/LobiReference/Classes/LobiAPI.html)。

<a name="16"></a>

## 其他框架的安裝及導入

- [Lobi REC的安裝及導入(iOS)](./iOS-Implement-LobiRecSDK-TW)  
- [Lobi Ranking的安裝及導入(iOS)](./iOS-Implement-LobiRankingSDK-TW)  