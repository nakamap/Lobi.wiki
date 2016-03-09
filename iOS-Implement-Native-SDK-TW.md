# 安裝Lobi SDK至iOS原生應用程式的步驟

以下說明導入LobiCore的方法。
關於其它SDK的導入方法，請自側邊選單進入各SDK的文檔頁面進行參閱。

- [導入準備](#1)
- [新增框架到Xcode專案及專案設定](#2)  
- [安裝程式 - Lobi SDK初始化處理](#3)  

<a name="1"></a>
## 導入準備

- 支援OS：iOS 5.1 以上的版本  
- 支援架構：armv7、armv7s、arm64
- 事前需準備的檔案與資料
    - LobiCore框架、組件（LobiSDK整合框架）
    - Client ID

### 導入所需資材 

- LobiCore.framework
- LobiCore.bundle
- Client ID

使用Lobi SDK前，必須先準備好Client ID。  
Client ID可在[開發人員專屬頁面](http://developer.lobi.co)中取得。  
詳細請參閱[Lobi SDK的導入前置流程](./iOS-Introduction-LobiSDK-TW)。  

<a name="2"></a>
## 新增框架到Xcode專案及專案設定

### 新增LobiCore框架
  
將LobiCore.framework、LobiCore.bundle從檔案系統拖曳至Xcode專案中以做新增。

![](images/modularize/common01.png)  

### 設定Other Linker Flags 

設定TARGETS-> 若Build Settings的Other Linker Flags中沒有`-ObjC`，請新增此程式碼。 

![](images/modularize/common02.png)  

### 設定Info.plist

為連結帳號至Lobi主要應用程式及建立應用程式間的連動性，需設定URL配置。
請以`nakamapapp-<Client ID>`的形式，登錄URL配置。
關於如何取得Client ID，請參照[Lobi SDK的導入前置流程](./iOS-Introduction-LobiSDK-TW)。

![](images/modularize/common03.png)  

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

<a name="5.1.5"></a>
### iOS9支援

若欲搭配iOS9SDK執行程式，請參閱下列文檔。

[關於iOS9的支援](./LobiSDK-iOS9-TW)

<a name="3"></a>
## 安裝程式 - Lobi SDK初始化處理

### Lobi SDK初始化處理

為執行Lobi SDK初始化，請將下列標頭檔案匯入AppController中。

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


- `clientID` （必備）
請指定由開發人員專屬頁面([http://developer.lobi.co](http://developer.lobi.co))所取得的ID。

- `accountBaseName` （必備）
註冊LobiSDK時所使用的預設使用者名稱。
當使用者名稱重複時，將會自動變更為不同的使用者名稱。
例如，當`accountBaseName`取名為「勇者」時，使用者名稱將會變更為「勇者1」、「勇者2」、「勇者3」……以此類推。
製作的應用程式存有帳號概念時，建議將該帳號名稱取為`accountBaseName`。
若應用程式並無帳號概念，也可以輸入固定值。
請一併考慮連號的部分，設定一組長度在1〜20字內的字串。

#### ※LobiSDK的初始化設定必須在以下事件發生前執行完畢。  

- 使用LobiAPI Class，並使用API
- 顯示LobiCore所提供的畫面，以及使用其功能

### 設定viewController

為顯示LobiSDK的聊天與個人資料畫面等，以`LobiCore`的`setRootViewController`函式設定UIWindow Class所設定的viewController。

請在AppDelegate的`application:didFinishLaunchingWithOptions:`函式中插入下列程式碼。

```objectivec
/// 中間省略……

    self.window = [[UIWindow alloc] initWithFrame:[[UIScreen mainScreen] bounds]];
    // Override point for customization after application launch.
    self.window.backgroundColor = [UIColor whiteColor];
    self.window.rootViewController = [[ViewController alloc] init];
    [LobiCore setRootViewController:self.window.rootViewController];

```  

![](images/modularize/ranking-common02.png)  

### 針對URL配置的支援處理

為了掌控因URL配置而不同的事件，請在AppDelegate中新增以下程式碼。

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

### 建立帳號

關於LobiSDK 的帳號建立方法以及與Lobi應用程式的連動方法，請參閱下列文檔。

[關於LobiSDK的帳號](./About-LobiAccount-TW)
