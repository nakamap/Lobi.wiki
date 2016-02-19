# Lobi SDK導入までのフロー
- [対応開発環境について](#1)
- [サンプルアプリケーションの確認](#2)
- [ニコニコ動画について](#3)
- [Lobi Developer アカウント登録](#4)
- [導入](#5)

<a name="1"></a>

## 対応開発環境について

Lobi SDKはCocoa Touch Frameworkを始め、Unity / Cocos2d / Cocos2d-x などの開発環境に対応しています。  

![](images/modularize/support.png)  

※Lobi RecフレームワークはOpenGLでの描画処理を行ったアプリケーションに対応しています。

<a name="2"></a>

## サンプルアプリケーションの確認

Lobi SDKは[https://github.com/kayac/Lobi](https://github.com/kayac/Lobi)にて管理されています。  
Lobi SDKが組み込まれたサンプルプロジェクトは以下の環境で用意されています。  
 
- [Cocos2d / Cocos2d-x](#2.2)  
- [Cocoa Touch Framework GLKit](#2.3)  


[zipファイルでダウンロード](https://github.com/kayac/Lobi/archive/master.zip)  
または  
```
git clone git@github.com:kayac/Lobi.git
```  
gitコマンドにてcloneしてご利用ください。  

<a name="2.2"></a>

### Cocos2d / Cocos2d-x サンプルプロジェクトの確認について

- Cocos2d
	- cocos2d/LobiSDKSample/Sample.xcodeprojよりご確認いただけます。  
- Cocos2d-x
	- cocos2d-x/projects/LobiSDKSample/proj.ios/LobiSDKSample.xcodeprojよりご確認いただけます。 
	 
![](images/modularize/cocos2d_sample.png)  


<a name="2.3"></a>

### GLKitサンプルプロジェクトの確認について

GLKit/GLKitTest.xcodeprojよりご確認いただけます。  

![](images/modularize/GLKit_sample.png)  


<a name="3"></a>

## ニコニコ動画について

[撮影した動画のニコニコ動画へのシェアを有効にする](https://github.com/kayac/Lobi/wiki/LobiSDK-FAQ#q-%E6%92%AE%E5%BD%B1%E3%81%97%E3%81%9F%E5%8B%95%E7%94%BB%E3%81%AE%E3%83%8B%E3%82%B3%E3%83%8B%E3%82%B3%E5%8B%95%E7%94%BB%E3%81%B8%E3%81%AE%E3%82%B7%E3%82%A7%E3%82%A2%E3%82%92%E6%9C%89%E5%8A%B9%E3%81%AB%E3%81%97%E3%81%9F%E3%81%84)

<a name="4"></a>

## Lobi Developer アカウント登録

- [アカウント登録 / アプリケーション登録](#4.1)
- [Client IDの発行](#4.2)

<a name="4.1"></a>

### アカウント登録 / アプリケーション登録

各LobiSDKの利用はLobi Developerへのアカウント登録(無料)が必要になります。  
[https://developer.lobi.co/](https://developer.lobi.co/)よりアカウント登録を行ってください。  
LobiSDKのアカウント登録は  

- Twitter 
- Facebook
- メール

での登録を受け付けています。  

Lobi SDKのご利用はアカウント登録後、[ダッシュボード](https://developer.lobi.co/myapps)ページ内にて利用する機能（REC・ランキング）を登録してください。

<a name="4.2"></a>

### Client IDの発行 

アプリケーションの登録(本登録まで行ってください)後、[ダッシュボード](https://developer.lobi.co/myapps)ページに登録いただいたアプリケーションが表示されるようになります。  

登録いただいたアプリケーション画面に遷移し、基本情報内にClient IDが発行されていることを確認してください。  
このClient IDは、導入時にプログラムコード内に記述する必要があるIDです。  


<a name="5"></a>

## 導入

- サンプルアプリケーション同梱のフレームワークの確認
	- LobiCore.framework
	- LobiCore.bundle
	- LobiRec.framework
	- LobiRec.bundle
	- LobiRanking.framework
	- LobiRanking.bundle
- Lobi Developerアカウント登録
- アプリケーション登録
- Client IDの発行  

の完了後、導入アプリへのプログラム実装詳細の説明を行います。

- [Lobi RECの実装・導入方法(iOS)](./iOS-Implement-LobiRecSDK)  
- [Lobi ランキングの実装・導入方法(iOS)](./iOS-Implement-LobiRankingSDK)  

### LobiCore の導入

LobiCore のみを導入する方法について説明します。

- [Xcodeプロジェクトへのフレームワーク追加・プロジェクト設定](#5.1)  
- [プログラムの実装 - Lobi SDK初期化処理](#5.2)  


<a name="5.1"></a>
#### Xcodeプロジェクトへのフレームワーク追加・プロジェクト設定

<a name="5.1.1"></a>
##### LobiCoreフレームワークの追加
  
LobiCore.framework、LobiCore.bundleをファイルシステムからドラッグしてXcodeプロジェクトに追加します。  

![](images/modularize/common01.png)  

<a name="5.1.2"></a>
 
##### Other Linker Flags の設定

TARGETSの設定 -> Build SettingsのOther Linker Flags に`-ObjC`が無ければ追加してください。  

![](images/modularize/common02.png)  

<a name="5.1.3"></a>

##### Info.plistの設定

Lobi本体アプリへのアカウントの接続やアプリ間連携のため、URLスキームを設定します。  
`nakamapapp-<クライアントID>`という形式のURLスキームを登録してください。  
クライアントIDの取得は[Lobi SDK導入までのフロー](./iOS-Introduction-LobiSDK)を参照してください。  

![](images/modularize/common03.png)  

<a name="5.1.4"></a>
##### 依存ライブラリの追加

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
##### iOS9対応

iOS9SDKで動作させる場合は、下記ドキュメントをご参照下さい。

[iOS9対応について](./LobiSDK-iOS9)

<a name="5.2"></a>
#### プログラムの実装 - Lobi SDK初期化処理

<a name="5.2.1"></a>

##### Lobi SDKの初期化処理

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

###### ※LobiSDKの初期化設定は必ず以下のイベントが発生する前までに完了させてください。  

- LobiAPIクラスを利用してAPIを利用する
- LobiCore が提供するviewを表示する、機能を利用する

<a name="5.2.2"></a>

##### viewControllerの設定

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


<a name="5.2.3"></a>

##### URLスキームへの対応処理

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

<a name="5.2.4"></a>

##### アカウントの作成

LobiSDK のアカウントの作成方法およびLobiアプリとの連携方法に関しては、下記ドキュメントをご参照下さい。

[LobiSDKのアカウントについて](./About-LobiAccount)