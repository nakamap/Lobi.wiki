# iOSネイティブアプリへの Lobi SDK 組み込み手順

LobiCore を導入する方法について説明します。
他のSDKの導入方法については、サイドメニューから各SDKのドキュメントページをご参照下さい。

- [導入準備](#1)
- [Xcodeプロジェクトへのフレームワーク追加・プロジェクト設定](#2)  
- [プログラムの実装 - Lobi SDK初期化処理](#3)  

<a name="1"></a>
## 導入準備

- 対応OS: iOS 5.1 またはそれ以降のバージョン  
- 対応アーキテクチャ: armv7, armv7s, arm64
- 事前に用意いただくファイル・情報
    - LobiCoreフレームワーク・バンドル (LobiSDK統合フレームワーク)
    - Client ID

### 導入に必要な資材 

- LobiCore.framework
- LobiCore.bundle
- Client ID

Lobi SDKを利用するには、クライアントIDを用意する必要があります。  
クライアントIDは[開発者向けページ](http://developer.lobi.co)にて取得することができます。  
詳しくは[Lobi SDK導入までのフロー](./iOS-Introduction-LobiSDK)を参照してください。  

<a name="2"></a>
## Xcodeプロジェクトへのフレームワーク追加・プロジェクト設定

### LobiCoreフレームワークの追加
  
LobiCore.framework、LobiCore.bundleをファイルシステムからドラッグしてXcodeプロジェクトに追加します。  

![](images/modularize/common01.png)  

### Other Linker Flags の設定

TARGETSの設定 -> Build SettingsのOther Linker Flags に`-ObjC`が無ければ追加してください。  

![](images/modularize/common02.png)  

### Info.plistの設定

Lobi本体アプリへのアカウントの接続やアプリ間連携のため、URLスキームを設定します。  
`nakamapapp-<クライアントID>`という形式のURLスキームを登録してください。  
クライアントIDの取得は[Lobi SDK導入までのフロー](./iOS-Introduction-LobiSDK)を参照してください。  

![](images/modularize/common03.png)  

### 依存ライブラリの追加

プロジェクトのTARGETの設定 -> Build PhasesのLink Binary with Librariesに下記のframeworkを追加してください。  
※iOS4.3を含むiOSをターゲットとする場合、フレームワークをrequiredからoptionalに設定してください。  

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

追加後のライブラリは以下のイメージになります。  

![](images/modularize/rec-common01.png)  

<a name="5.1.5"></a>
### iOS9対応

iOS9SDKで動作させる場合は、下記ドキュメントをご参照下さい。

[iOS9対応について](./LobiSDK-iOS9)

<a name="iOS10"></a>
### iOS10対応

iOS10SDKで動作させる場合は、下記ドキュメントをご参照下さい。

[iOS10対応について](./LobiSDK-iOS10)

<a name="3"></a>
## プログラムの実装 - Lobi SDK初期化処理

### Lobi SDKの初期化処理

Lobi SDKを初期化するため、AppControllerに対して以下のヘッダーファイルをインポートしてください。  

```objectivec
#import <LobiCore/LobiCore.h>
```  

アプリ起動時にLobiSDKの初期化設定を行います。  
AppDelegateの`application:didFinishLaunchingWithOptions:`メソッドに以下のコードを挿入してください。  

```objectivec
- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions
{
	[LobiCore setupClientId:@"クライアントID" accountBaseName:@"デフォルトのユーザ名"];

```  

![](images/modularize/common04.png)  


- `clientID` (必須)  
開発者向けページ([http://developer.lobi.co](http://developer.lobi.co))から取得したIDを指定してください。

- `accountBaseName` (必須)  
LobiSDKにサインアップする際のデフォルトのユーザー名となります。  
ユーザー名が重複している場合には自動的に異なるユーザー名に変更されます。  
例えば、`accountBaseName`を"勇者"とした場合、ユーザー名は"勇者1", "勇者2", "勇者3" ...となります。  
製作アプリにアカウントの概念が存在する場合、そのアカウント名を`accountBaseName`とすることを推奨します。  
アカウントの概念が存在しない場合には固定値を入れることも可能です。  
連番部分を含めて1〜20文字になるような文字列を設定してください。

#### ※LobiSDKの初期化設定は必ず以下のイベントが発生する前までに完了させてください。  

- LobiAPIクラスを利用してAPIを利用する
- LobiCore が提供するviewを表示する、機能を利用する

### viewControllerの設定

LobiSDKのチャットやプロフィール画面などを表示するために、UIWindowクラスに設定されるviewControllerを`LobiCore`の`setRootViewController`メソッドで設定します。  

AppDelegateの`application:didFinishLaunchingWithOptions:`メソッドに以下のコードを挿入してください。  

```objectivec
/// 中略...

    self.window = [[UIWindow alloc] initWithFrame:[[UIScreen mainScreen] bounds]];
    // Override point for customization after application launch.
    self.window.backgroundColor = [UIColor whiteColor];
    self.window.rootViewController = [[ViewController alloc] init];
    [LobiCore setRootViewController:self.window.rootViewController];

```  

![](images/modularize/ranking-common02.png)  

### URLスキームへの対応処理

URLスキームによるイベントをハンドルするため、AppDelegateに以下のコードを追加してください。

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

### アカウントの作成

LobiSDK のアカウントの作成方法およびLobiアプリとの連携方法に関しては、下記ドキュメントをご参照下さい。

[LobiSDKのアカウントについて](./About-LobiAccount)