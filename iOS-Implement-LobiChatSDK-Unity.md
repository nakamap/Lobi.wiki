# LobiChat（旧NakamapSDK）の実装・導入方法(iOS)
      
バージョン4.0.0未満のSDK（旧NakamapSDK）をご利用の方は[旧ドキュメント](/iOS-SDK-Docs-Old)を参照してください。

- [LobiChatの概要](#1)
- [Xcodeプロジェクトへのライブラリ追加・プロジェクト設定](#2)
- [プログラムの実装 - Lobi SDKの初期化を行う](#3)
- [プログラムの実装 - external idをつかったサインアップ](#4)
- [プログラムの実装 - ユーザー名/アイコン画像の更新](#5)
- [プログラムの実装 - フレンドの設定](#6)
- [プログラムの実装 - チャットグループ一覧を表示する](#7)
- [プログラムの実装 - チャットグループ作成して表示する](#8)
- [プログラムの実装 - アプリプロフィールへ遷移する処理の登録](#9)
- [よくある質問 - ゲームで使われている名前でサインアップする](#10)
- [よくある質問 - チャットからアプリを開いてメッセージをアプリ側に受け渡す](#11)
- [よくある質問 - Lobiのアカウントが既に存在しているかを取得する](#12)
- [よくある質問 - 公開グループのオン/オフを切り替える](#13)
- [よくある質問 - LobiSDKの多言語化対応](#14)
- [よくある質問 - LobAPIとの連携について](#15)
- [よくある質問 - その他](#16)
- [他のフレームワークの実装・導入](#17)

## 事前にお読みください

- [LobiChatSDKでできる事](./About-LobiChatSDK)
- [Lobi SDK導入までのフロー](./iOS-Introduction-LobiSDK)  
- [Lobi SDK v6.2.0以降の導入方法](./Implement-LobiChatSDK-ExID-Edition)  

<a name="1"></a>

##  LobiChatの概要

LobiChatはiOS/Androidアプリにグループチャットを組み込むためのSDKです。
LobiChatを利用すればアプリのユーザー同士のコミュニケーション機能を簡単に追加することができます。
具体的な利用例としては、以下のものが挙げられます。

- チームメンバー用のチャットなど、特定のユーザーのみが参加できるチャットの提供
- 初心者用質問チャットや情報交換チャットなど、全ユーザーが参加できるチャットの提供

SDKの組み込みはLobiChatSDKフレームワークを既存プロジェクトに追加し、コードを数行追加するだけで完了します。

- 対応OS: iOS 6.0 またはそれ以降のバージョン  
- 対応アーキテクチャ: armv7, armv7s, arm64
- 縦画面のみに対応しています
- 事前に用意いただくファイル・情報

	・ LobiCoreフレームワーク・バンドル (LobiSDK統合フレームワーク)
	・ LobiChatフレームワーク・バンドル
	・ Client ID

### LobiChatフレームワーク構成  

LobiChatフレームワークは以下のファイル群で構成されています。  

#### フレームワークファイル
- LobiChat.framework  
LobiChatのプログラムを含むフレームワーク本体  

#### ヘッダーファイル
- LobiChat.h (LobiChatフレームワーク同梱)

#### バンドルファイル
- LobiChat.bundle  
LobiChatの画像ファイルやローカライズファイル含む、素材をまとめたファイルです。  

### Client ID

Lobi SDKを利用するには、クライアントIDを用意する必要があります。  
クライアントIDは[開発者向けページ](http://developer.lobi.co)にて取得することができます。  
詳しくは[Lobi SDK導入までのフロー](./iOS-Introduction-LobiSDK)を参照してください。  


### LobiSDKが提供するユーザーインターフェース

LobiChatSDKはチャット機能（LobiChat.framework）を提供します。
LobiChatSDKによるチャット機能を導入することのよるユーザーの体験フローの典型例は以下のとおりになります。

### ユーザーが体験するフローの典型例
  <table cellspacing="10" border="0">
    <tr>
      <td>![](images/chat/game_screen.png)</td>
      <td>![](images/chat/login_screen.png)</td>
      <td>![](images/chat/group_list_screen.png)</td>
    </tr>
    <tr>
      <td><center>ゲーム画面</center></td>
      <td><center>利用規約確認画面</center></td>
      <td><center>グループ一覧</center></td>
    </tr>
  </table>

1. ゲーム画面に配置したチャットビューの表示ボタンをタップします。
2. 表示されたボタンを押下して利用規約に同意します。
3. グループ一覧が表示され、チャットを開始することができます。


#### LobiChat

LobiChatクラスは以下の機能を提供します。

- チャットグループ一覧の表示（プライベートグループ・公開グループ）
- チャットグループの作成
- チャットグループを指定してチャット画面の表示

LobiChatクラスによって表示するViewControllerの内部はLobiアプリ本体の提供するチャットシステムを利用しています。

![](images/chat/chat_activity.png)

<a name="2"></a>

## Xcodeプロジェクトへのフレームワーク追加・プロジェクト設定

- [Xcodeプロジェクトの自動設定](#2.0)
- [LobiCoreフレームワークの追加](#2.1)
- [Other Linker Flags の設定](#2.2)
- [Info.plistの設定](#2.3)
- [LobiChatフレームワークの追加](#2.4)
- [依存ライブラリの追加](#2.5)  

<a name="2.0"></a>

### Xcodeプロジェクトの自動設定
LobiSDK v5.3.4 以降では、下記ページの「Xcodeプロジェクトの自動設定」の手順に従うことで、後述の「LobiCoreフレームワークの追加」〜「依存ライブラリの追加」の設定を自動で行うことができます。

- [iOS Implement LobiRecSDK Unity](./iOS-Implement-LobiRecSDK-Unity)


<a name="2.1"></a>

### LobiCoreフレームワークの追加

LobiSDKでは、各機能のチャット / Rec / ランキングを利用する際にLobiCoreフレームワークが必要になります。  
LobiCore.framework、LobiCore.bundleをファイルシステムからドラッグしてXcodeプロジェクトに追加します。  

![](images/modularize/common01.png)  

<a name="2.2"></a>
 
### Other Linker Flags の設定

TARGETSの設定 -> Build SettingsのOther Linker Flags に`-ObjC`が無ければ追加してください。  

![](images/modularize/common02.png)  

<a name="2.3"></a>

### Info.plistの設定

Lobi本体アプリへのアカウントの接続やアプリ間連携のため、URLスキームを設定します。  
`nakamapapp-<クライアントID>`という形式のURLスキームを登録してください。  
クライアントIDの取得は[Lobi SDK導入までのフロー](./iOS-Introduction-LobiSDK)を参照してください。  

![](images/modularize/common03.png)  


<a name="2.4"></a>

### LobiChatフレームワークの追加
※ LobiChatSDKを導入する前に、必ずLobiCore.frameworkが導入されているかどうかを確認してください。
※ LobiCore.frameworkが導入されていないとLobiChatは正しく機能しません。

LobiChat.framework、LobiChat.bundleをファイルシステムからドラッグしてXcodeプロジェクトに追加します。  

![](images/chat/chat-common01.png)  


<a name="2.5"></a>

### 依存ライブラリの追加

プロジェクトのTARGETの設定 -> Build PhasesのLink Binary with Librariesに下記のframeworkを追加してください。  
※iOS4.3を含むiOSをターゲットとする場合、フレームワークをrequiredからoptionalに設定してください。  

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

追加後のライブラリは以下のイメージになります。  

![](images/chat/chat-common02.png)

<a name="2.6"></a>

## インストール手順 - iOS Unity

### Unitypackageの構成

- Lobi.unitypackage  
LobiSDKとUnityプログラムとの連携を行うためのファイルが格納されたUnityパッケージです。  

以下のファイルが含まれます。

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

各フレームワークに必要なコードを使用してください。全てのフレームワークはLobiCoreに依存するため、LobiCore*を含めてください。

（例）Lobiチャットフレームワークを利用する場合に必要なコード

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

（例）LobiRecフレームワークを利用する場合に必要なコード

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

（例）Lobiランキングフレームワークを利用する場合に必要なコード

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

### Unityプロジェクトへの追加

通常のUnityパッケージと同様に`Assets->Import Package->Custom Package...`から`Lobi.unitypackage`を選択し、インポートしてください。  


<a name="3"></a>

## プログラムの実装 - Lobi SDK初期化処理

- [LobiSDKの初期化処理](#3.1)
- [viewControllerの設定](#3.2)
- [URLスキームへの対応処理](#3.3)
- [処理の確認](#3.4)

UnityのViewControllerを取得、また、Lobi SDKを初期化をするために`Classes/UnityAppController.mm`に以下の修正を行ってください


```objectivec

#import "UnityAppController.h"
#import "iPhone_Sensors.h"

...

// Lobi用にヘッダをインポートする
#import <LobiCore/LobiCore.h>
#include "../Libraries/LobiCoreBridge.h"

... 

- (BOOL)application:(UIApplication*)application didFinishLaunchingWithOptions:(NSDictionary*)launchOptions
{
    // UnityのViewControllerを取得する 
    LobiCore_set_root_view_controller_func(UnityGetGLViewController);

    // 初期化を行う
    [LobiCore setupClientId:@"<クライアントID>"
            accountBaseName:@"<デフォルトのユーザ名>"];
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

- `clientID` (必須)  
開発者向けページ([http://developer.lobi.co](http://developer.lobi.co))から取得したIDを指定してください。

- `accountBaseName` (必須)  
LobiSDKにサインアップする際のデフォルトのユーザー名となります。  
ユーザー名が重複している場合には自動的に異なるユーザー名に変更されます。  
例えば、`accountBaseName`を"勇者"とした場合、ユーザー名は"勇者1", "勇者2", "勇者3" ...となります。  
製作アプリにアカウントの概念が存在する場合、そのアカウント名を`accountBaseName`とすることを推奨します。  
アカウントの概念が存在しない場合には固定値を入れることも可能です。  

#### ※LobiSDKの初期化設定は必ず以下のイベントが発生する前までに完了させてください。  

- LobiAPIクラスを利用してAPIを利用する
- LobiCore / LobiChat / LobiRec / LobiRankingが提供するviewを表示する、機能を利用する

<a name="4"></a>

## プログラムの実装 - external idをつかったサインアップ

external idをつかってLobiのチャットにサインアップする方法です。
v6.2.0以降のSDKでは、external idをつかったサインアップが必須となります。

external idの詳細につきましては、下記ドキュメントをご参照下さい。

[Exidとゲームユーザーについて](https://github.com/nakamap/docs/wiki/sdk-account-transfer)

```
LobiCoreAPIBridge.SignupWithBaseName(GAME_OBJECT_NAME, CALLBACK_METHOD_NAME, "UserName", ENCRYPTED_EXTERNAL_ID, ENCRYPTED_IV);

// LobiCoreAPIBridge.SignupWithBaseName 処理終了後呼び出されるコールバック関数です
// 成功時
// message = {"id" : "id_hogehoge", status_code : "0", "result" : {"success" : "1"}}
// 失敗時
// message = {"id" : "id_hogehoge", status_code : "0" 以外, error : "error message"}
// もしくは
// message = {"id" : "id_hogehoge", "error" : "1"}
void SignupWithBaseNameCallback(string message){
    Debug.Log(message);
    // ...
}
```

- GAME_OBJECT_NAME  
  コールバック関数が定義されているゲームオブジェクトの名前です。  

- CALLBACK_METHOD_NAME  
  コールバック関数の名前です。
  
- ENCRYPTED_EXTERNAL_ID  
  暗号化されたexternal idです。
　
- ENCRYPTED_IV  
  暗号化されたivです。

<a name="5"></a>

## プログラムの実装 - ユーザー名/アイコン画像の更新

ログインしているユーザーのユーザー名/アイコン画像を更新する方法です。

```
LobiCoreAPIBridge.UpdateUserName(GAME_OBJECT_NAME, CALLBACK_METHOD_NAME, "newName");
LobiCoreAPIBridge.UpdateUserIcon(GAME_OBJECT_NAME, CALLBACK_METHOD_NAME, "imagePath");
```

- GAME_OBJECT_NAME  
  コールバック関数が定義されているゲームオブジェクトの名前です。  

- CALLBACK_METHOD_NAME  
  コールバック関数の名前です。

<a name="6"></a>

## プログラムの実装 - フレンドの設定

SDK内のフレンドを設定する方法です。

```
string[] friendsList = new string[] {"exid-1","exid-2"};
LobiChatBridge.SetFriendsList(friendsList);
```

<a name="7"></a>

## プログラムの実装 - チャットグループ一覧を表示する。

- [チャットグループ一覧画面表示](#7.1)
- [処理の確認](#7.2)

<a name="7.1"></a>

### チャットグループ一覧画面表示

Lobiのチャットグループ一覧画面（公開グループ一覧・プライベートグループ一覧）を表示するためには`LobiChatBridge.PresentGroupListWithGroupListType`を使います。`GroupListType`には公開グループ一覧（Public）とプライベートグループ一覧（Private）の指定が可能です。

チャットグループ一覧を表示するための任意のボタンを設置し、例に示すように`PresentGroupListWithGroupListType`を実装してください。

```csharp

// 公開グループ一覧の表示
LobiChatBridge.PresentGroupListWithGroupListType(GroupListType.Public);

// プライベートグループ一覧の表示
LobiChatBridge.PresentGroupListWithGroupListType(GroupListType.Private);

```

<a name="7.2"></a>

### 処理の確認
次のことが正しく実行されることを確認してください。 

- 任意に配置したチャットグループ一覧表示用のボタンをタップするとチャットグループ一覧を表示すること。
- グループ一覧（公開グループ一覧・プライベートグループ一覧）が指定した通りに表示すること。
- 初回起動時にグループ一覧上に利用規約に同意する画面が表示されていること。　


<a name="8"></a>

## プログラムの実装 - チャットグループ作成して表示する。

- [グループの作成](#8.1)
- [処理の確認](#8.2)


<a name="8.1"></a>

### グループの作成

任意の名前（重複は不可）を設定してチャットグループを作成することができます。
`CreateGroupWithGroupExId`メソッドは`GroupExID`と`グループ名`を指定してプライベートグループを作成し、作成したViewControllerを表示します

※ `GroupExID`と`グループ名`は導入いただいているゲームの独自のものになります。以下の例のように実装します。


```csharp
LobiChatBridge.CreateGroupWithGroupExId(GAME_OBJECT_NAME, CALLBACK_METHOD_NAME, GROUPEXID, GROUPNAME);
```

- GAME_OBJECT_NAME  
  コールバック関数が定義されているゲームオブジェクトの名前です。  

- CALLBACK_METHOD_NAME  
  コールバック関数の名前です。  

- GROUPEXID  
  指定されたGROUPEXIDが既に存在している場合、グループIDで指定されたチャットグループを返します。  
  指定されたGROUPEXIDが存在しなければ、指定されているグループ名を元にチャットグループを作成します。  

- GROUPNAME  
  作成されるグループ名です。  

> **NOTE**  
> 既にアカウントが作成されている場合は新規アカウントが作成されません。  

```csharp
if (GUI.Button(new Rect(0, 0, 200, 50), "CreateGroupWithGroupExId"))
{
    LobiChatBridge.CreateGroupWithGroupExId(name, "CreateGroupWithGroupExIdCallback", "lobichatsdksampleID", "LobiChatSDKsampleName");
}

// LobiChatBridge.CreateGroupWithGroupExId 処理終了後呼び出されるコールバック関数です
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

### 処理の確認
次のことが正しく実行されることを確認してください。 

- 任意に配置したチャットグループ作成用のボタンをタップするとチャットグループを作成すること。
- 作成したチャットグループを表示すること。
- 初回起動時にグループ一覧上に利用規約に同意する画面が表示されていること。　

<a name="9"></a>

## プログラムの実装 - アプリプロフィールへ遷移する処理の登録

SDK内のユーザープロフィールで、「ゲームプロフィール」ボタンを押下した時に呼び出される処理を登録する方法です。

```
LobiChatBridge.SetGameProfileListener(GAME_OBJECT_NAME, CALLBACK_METHOD_NAME);
```

- GAME_OBJECT_NAME  
  コールバック関数が定義されているゲームオブジェクトの名前です。  

- CALLBACK_METHOD_NAME  
  コールバック関数の名前です。

「ゲームプロフィール」ボタン押下時に、SDKの画面が閉じ、ゲームオブジェクト`GAME_OBJECT_NAME`の`CALLBACK_METHOD_NAME`メソッドが呼ばれます。メソッド内に、アプリのプロフィールへ遷移する処理を記述して下さい。

<a name="4.1"></a>

### アカウントの作成

アカウントを API を用いて作成する場合は以下のコードを使用してください。

```csharp
LobiCoreAPIBridge.SignupWithBaseName(GAME_OBJECT_NAME, CALLBACK_METHOD_NAME,  ACCOUNT_BASE_NAME);
```

- GAME_OBJECT_NAME  
  コールバック関数が定義されているゲームオブジェクトの名前です。  

- CALLBACK_METHOD_NAME  
  コールバック関数の名前です。    

- ACCOUNT_BASE_NAME  
  作成されるユーザ名です。  

> **NOTE**  
> 既にアカウントが作成されている場合は新規アカウントが作成されません。  

```csharp
if (GUI.Button(new Rect(0, 0, 200, 50), "Signup"))
{
    LobiCoreAPIBridge.SignupWithBaseName(name, "SignupWithBaseNameCallback", "id", "Nya-");
}

// LobiCoreAPIBridge.SignupWithBaseName 処理終了後呼び出されるコールバック関数です
// 成功時
// message = {"id" : "id_hogehoge", status_code : "0", "result" : {"success" : "1"}}
// 失敗時
// message = {"id" : "id_hogehoge", status_code : "0" 以外, error : "error message"}
// もしくは
// message = {"id" : "id_hogehoge", "error" : "1"}
void SignupWithBaseNameCallback(string message){
    Debug.Log(message);
    // ...
}
```

LobiAPIの詳細な利用方法は、こちらの[ドキュメント](http://kayac.github.io/Lobi/iOS/LobiSDK/LobiReference/Classes/LobiAPI.html)を参照してください。

<a name="11"></a>

## チャットからアプリを開いてメッセージをアプリ側に受け渡す
**※この機能を利用するためには[こちら](https://developer.lobi.co/myapps)からアプリの設定を変更する必要があります。**  
SDKメニューバーより→[アプリ一覧]→[対象となるアプリ]→[基本情報を編集]→[リンク機能]
リンク機能を有効にしてください。

![](images/chat/activate_link.png)

チャットに「#<文字列>」を含めることで、アプリ側にその文字列を受け渡すことができます。
アプリ側は文字列を受け取るためにAppDelegateに以下のような実装が必要となります。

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
            
            //受け取ったメッセージを処理するコードをここに記述する
            
            return YES;
        }
    }
    return NO;    
}
```

![](images/chat/openApp.png)

<a name="12"></a>

## Lobiのアカウントが既に存在しているかを取得する

Lobiのアカウントが既に存在しているかどうかは`LobiCoreBridge.IsSignedIn()`から取得することができます。
状態に応じた処理を行うには以下のように分岐させます。

```csharp
if (LobiCoreBridge.IsSignedIn()) {    
	// Lobiのアカウントが既に存在している場合の処理
} else {
    // Lobiのアカウントが存在していない場合の処理
}
```

<a name="13"></a>

## 公開グループのオン/オフを切り替える

公開グループの表示/非表示を設定する方法です。
公開グループを非表示にする場合は、以下を実行します。

```
LobiChatBridge.SetPublicChatEnable(false);
```

<a name="14"></a>

## LobiSDKの多言語化対応

LobiSDKは現在、日本語と英語の表記に対応しています。
日本語のみを対象としているゲーム内のLobiSDKにおいて英語しか表示されないといった場合には、導入されるプロジェクト自体のデフォルト言語を変更する必要があります。

下図のようにTARGETのInfoタブより、`Localization native development region`の値を`Japan`に設定し、`Localizations`の値を`Japanese`に変更することで対応可能です。

デフォルトの言語を変更しても日本語のLobiSDKが表示されない場合は、プロジェクトに`InfoPlist.strings`を追加します。

![](images/chat/infoplist_string01.png)

Xcode右のユーティリティを開き、`InfoPlist.strings`のローカライズを行います。

![](images/chat/infoplist_string02.png)

追加したInfoPlist.stringsが言語ごとに作成されます。

多言語対応は以上です。 LobiSDK上で日本語が表示されることを確認してください。

![](images/chat/infoplist_string03.png)

<a name="15"></a>

## LobAPIとの連携について

LobiSDKにはLobiAPIの一部と連携する仕組みが用意されています。
現在提供されている機能は以下のものです。

- スタンプアチーブメント機能
- フレンド管理機能
- グループ管理機能

LobiAPIの仕様は[LobiAPI Class Reference](http://kayac.github.io/Lobi/iOS/LobiSDK/LobiReference/Classes/LobiAPI.html)を参照してください。

<a name="16"></a>

## よくある質問
- [よくある質問](./LobiSDK-FAQ)  

<a name="17"></a>

## 他のフレームワークの実装・導入

- [Lobi RECの実装・導入(iOS)](./iOS-Implement-LobiRecSDK-Unity)  
- [Lobi ランキングの実装・導入(iOS)](./iOS-Implement-LobiRankingSDK-Unity)  
