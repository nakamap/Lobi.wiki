# Unity Lobiランキングの実装・導入方法

![](images/modularize/rec-common14.png)  

- [Unity 導入準備](#1)
- [インストール手順 - iOS Unity](#2)
    - [Unityプロジェクトへの追加](#2.0)
    - [Xcodeプロジェクトの自動設定](#2.1)
    - [LobiCoreフレームワークの追加](#2.2)
    - [Other Linker Flags の設定](#2.3)
    - [Info.plistの設定](#2.4)
    - [LobiRankingフレームワークの追加](#2.5)
    - [依存ライブラリの追加](#2.6)
- [プログラムの実装 - Lobi SDK初期化処理](#3)
- [プログラムの実装 - LobiランキングAPIの利用](#4)
    - [アカウントの作成](#4.1)
    - [得点の送信](#4.2)
    - [ランキング詳細取得](#4.3)
    - [ランキング一覧の取得](#4.4)
    - [ランキング画面の表示](#4.5)
- [LobiSDKの多言語化対応](#5)
- [よくある質問](#6)

----

- [他のフレームワークの実装・導入](#7)


## 事前にお読みください

- [Lobiランキングでできる事](./About-LobiRankingSDK)
- [Lobi SDK導入までのフロー](./iOS-Introduction-LobiSDK)  

<a name="1"></a>

## Unity 導入準備

LobiランキングフレームワークではiOS/Androidアプリにランキング機能を提供します。 

- 対応OS: iOS 5.1.1 またはそれ以降のバージョン  
- 対応アーキテクチャ: armv7, armv7s, arm64
- 事前に用意いただくファイル・情報
    - LobiCoreフレームワーク・バンドル (LobiSDK統合フレームワーク)
    - LobiRankingフレームワーク・バンドル
    - Client ID

### LobiRankingフレームワーク構成  

LobiRankingフレームワークは以下のファイル群で構成されています。  

#### フレームワークファイル
- LobiRanking.framework  
LobiRankingのプログラムを含むフレームワーク本体  

#### ヘッダーファイル
- LobiRanking.h (LobiRankingフレームワーク同梱)
- LobiAPI+Ranking.h (LobiRankingフレームワーク同梱)

#### バンドルファイル
- LobiRanking.bundle  
LobiRankingの画像ファイルやローカライズファイル含む、素材をまとめたファイルです。  

### Client ID

Lobi SDKを利用するには、クライアントIDを用意する必要があります。  
クライアントIDは[開発者向けページ](http://developer.lobi.co)にて取得することができます。  
詳しくは[Lobi SDK導入までのフロー](./iOS-Introduction-LobiSDK)を参照してください。  

<a name="2"></a>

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


<a name="2.0"></a>

### Unityプロジェクトへの追加

通常のUnityパッケージと同様に`Assets->Import Package->Custom Package...`から`Lobi.unitypackage`を選択し、インポートしてください。  

<a name="2.1"></a>
### Xcodeプロジェクトの自動設定
LobiSDK v5.3.4 以降では、下記ページの「Xcodeプロジェクトの自動設定」の手順に従うことで、後述の「LobiCoreフレームワークの追加」〜「依存ライブラリの追加」の設定を自動で行うことができます。

- [iOS Implement LobiRecSDK Unity](./iOS-Introduction-LobiSDK)

<a name="2.2"></a>

### LobiCoreフレームワークの追加

LobiSDKでは、各機能のチャット / Rec / ランキングを利用する際にLobiCoreフレームワークが必要になります。  
LobiCore.framework、LobiCore.bundleをファイルシステムからドラッグしてXcodeプロジェクトに追加します。  

![](images/modularize/common01.png)  


<a name="2.3"></a>
 
### Other Linker Flags の設定

TARGETSの設定 -> Build SettingsのOther Linker Flags に`-ObjC`が無ければ追加してください。  

![](images/modularize/common02.png)  

<a name="2.4"></a>

### Info.plistの設定

Lobi本体アプリへのアカウントの接続やアプリ間連携のため、URLスキームを設定します。  
`nakamapapp-<クライアントID>`という形式のURLスキームを登録してください。  
クライアントIDの取得は[Lobi SDK導入までのフロー](./iOS-Introduction-LobiSDK)を参照してください。  

![](images/modularize/common03.png)  


<a name="2.5"></a>

### LobiRankingフレームワークの追加

LobiRanking.framework、LobiRanking.bundleをファイルシステムからドラッグしてXcodeプロジェクトに追加します。  

![](images/modularize/ranking-common01.png)  


<a name="2.6"></a>

### 依存ライブラリの追加

プロジェクトのTARGETの設定 -> Build PhasesのLink Binary with Librariesに下記のframeworkを追加してください。  
※iOS4.3を含むiOSをターゲットとする場合、フレームワークをrequiredからoptionalに設定してください。  

- LobiCore.framework
- libsqlite3.0.dylib
- OpenGLES.framework
- QuartzCore.framework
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

### プログラムの実装 - LobiランキングAPIの利用

LobiランキングフレームワークではサインアップAPI呼び出し時、もしくはランキング画面表示時にアカウントが作成されます。  
フレームワークが作成するアカウントはアプリ用のアカウントであり、Lobi 本体で利用されるメインアカウントと紐付けることができます。  
メインアカウントと紐付けることにより Lobi 本体の友だちとランキングを競うことができます。  

<a name="4.1"></a>

### アカウントの作成

アカウントを API を用いて作成する場合は以下のコードを使用してください。

```csharp
LobiCoreAPIBridge.SignupWithBaseName(GAME_OBJECT_NAME, CALLBACK_METHOD_NAME, ID, ACCOUNT_BASE_NAME);
```

- GAME_OBJECT_NAME  
	コールバック関数が定義されているゲームオブジェクトの名前です。  

- CALLBACK_METHOD_NAME  
	コールバック関数の名前です。  

- ID  
	コールバック関数のパラメータに含まれる ID です。複数の呼び出しを同時に行う際など、呼び出し元の判別が必要な場合に使用してください。  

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

<a name="4.2"></a>

### 得点の送信

得点を送信する際は以下のコードを記述してください。

```csharp
LobiRankingAPIBridge.SendRanking(GAME_OBJECT_NAME, CALLBACK_METHOD_NAME, ID, RANKING_ID, SCORE);
```

- GAME_OBJECT_NAME  
	コールバック関数が定義されているゲームオブジェクトの名前です。  

- CALLBACK_METHOD_NAME  
	コールバック関数の名前です。  

- ID  
	コールバック関数のパラメータに含まれる ID です。複数の呼び出しを同時に行う際など、呼び出し元の判別が必要な場合に使用してください。  

- RANKING_ID  
	管理画面で作成したリーダーボードの ID です。  

- SCORE  
	投稿するスコアです。整数 (System.Int64) で入力してください。フォーマット等はリーダーボード毎に管理画面で設定できます。  

```csharp
if (LobiCoreBridge.IsReady()) {
    /* アカウントが作成済みかチェック */
    LobiRankingAPIBridge.SendRanking(name, "SendRankingCallback", "id", "shippo", 1234);
}

// SendRanking 処理終了後呼び出されるコールバック関数です
// 成功時
// message = {"id" : "id_hogehoge", status_code : "0", "result" : {"success" : "1"}}
// 失敗時
// message = {"id" : "id_hogehoge", status_code : "0" 以外, error : "error message"}
// もしくは
// message = {"id" : "id_hogehoge", "error" : "1"}
void SendRankingCallback(string message) {
    Debug.Log(message);
    // ...
}
```

- ランキングID  
	開発者向けページ([http://developer.lobi.co](http://developer.lobi.co))で作成したアプリのランキングIDを指定してください。  

- Score  
	整数形式で得点を送ります。  

- 表示形式
	- 整数値: 
		- 123 (表示したい値)
		- 123 (送信する値)
	- 固定小数点: 
		- 小数点第1桁 1.2 (表示したい値)
		- 12 (送信する値)
	- 固定小数点:
		- 小数点第2桁 1.21 (表示したい値)
		- 121 (送信する値)
	- 固定小数点: 
		- 小数点第3桁 2.342 (表示したい値)
		- 2342 (送信する値)
	- 時間: 
		- 分 00:59 (表示したい値)
		- 59 (送信する値)
		- 分 01:05 (表示したい値)
		- 65 (送信する値)
	- 時間: 
		- 秒 00:00:59 (表示したい値)
		- 59 (送信する値)
		- 秒 00:01:05 (表示したい値)
		- 65 (送信する値)
	- 時間: 
		- ミリ秒 固定小数点第3桁 00:00:00.975 (表示したい値)
		- 975 (送信する値)
		- ミリ秒 固定小数点第3桁 00:00:01.075 (表示したい値)
		- 1075 (送信する値)

<a name="4.3"></a>

### ランキング詳細取得

ランキング詳細を取得する場合は以下のコードを記述してください。

```csharp
LobiRankingAPIBridge.GetRanking(GAME_OBJECT_NAME, CALLBACK_METHOD_NAME, ID, RANKING_ID, TYPE, RIGIN, CURSOR, LIMIT);
```

- GAME_OBJECT_NAME  
	コールバック関数が定義されているゲームオブジェクトの名前です。  

- CALLBACK_METHOD_NAME  
	コールバック関数の名前です。  

- ID  
	コールバック関数のパラメータに含まれる ID です。複数の呼び出しを同時に行う際など、呼び出し元の判別が必要な場合に使用してください。  

- RANKING_ID  
	開発者向けページ(http://developer.lobi.co)で作成したアプリのランキングIDを指定してください。  

- TYPE  
	- LobiRankingAPIBridge.RankingRange.Today（本日）
	- LobiRankingAPIBridge.RankingRange.Week（今週）
	- LobiRankingAPIBridge.RankingRange.All（全体）
	- LobiRankingAPIBridge.RankingRange.LastWeek（先週）

	ランキングの範囲を選択してください。  


- ORIGIN  
	- LobiRankingAPIBridge.RankingCursorOrigin.Top（先頭）
	- LobiRankingAPIBridge.RankingCursorOrigin.Self（自分中心）  

	順位の取得の基準を選択してください。  

- CURSOR  
	LobiRankingAPIBridge.RankingCursorOrigin.Topを選択時に何位から取得するか指定してください。

- LIMIT  
	LobiRankingAPIBridge.RankingCursorOrigin.Topを選択時CURSOR何人取得するか指定してください。  
	LobiRankingAPIBridge.RankingCursorOrigin.Selfを選択時前後何人取得するか指定してください。

> **NOTE**  
> ORIGINにLobiRankingAPIBridge.RankingCursorOrigin.Selfを指定した場合は (Limit に指定した数値 * 2 + 1) 取得します。


```csharp
if (LobiCoreBridge.IsReady()) {
    /* アカウントが作成済みかチェック */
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

// GetRanking 処理終了後呼び出されるコールバック関数です
// 成功時
// message = {"id" : "id_hogehoge", status_code : "0", "result" : 後述するレスポンス}
// 失敗時
// message = {"id" : "id_hogehoge", status_code : "0" 以外, error : "error message"}
// もしくは
// message = {"id" : "id_hogehoge", "error" : "1"}
void GetRankingCallback(string message) {
    Debug.Log(message);
    // ...
}
```

> **NOTE**  
> ORIGINにLobiRankingAPIBridge.RankingCursorOrigin.Selfを指定した場合は (Limit に指定した数値 * 2 + 1) 取得します。

<レスポンス例:成功時>
レスポンスはNSDictionary形式です

```objectivec
@{
    @"cursor" : @"1",
    @"limit"  : @"10",
    @"orders" : @[
        @{
            @"display_score" : @"12345ほん",
            @"icon"          : @"https://lobi.co/img/icon/none_user_72.png",
            @"is_self"       : @"0",
            @"name"          : @"こぬこ1",
            @"rank"          : @"1",
            @"score"         : @"12345",
            @"uid"           : @"a1f952adefa56fdc2a83a0bc108e77384ff35a46",
        },
        @{
            @"display_score" : @"1234ほん",
            @"icon"          : @"https://lobi.co/img/icon/none_user_72.png",
            @"is_self"       : @"1",
            @"name"          : @"こぬこ2",
            @"rank"          : @"2",
            @"score"         : @"1234",
            @"uid"           : @"3d442d023d04d8f4735171c614a2d945febd2f30",
        },
        ...
    ],
    @"ranking" : @{
        @"icon"       : @"https://lobi.co/img/icon/none_appranking_120.png",
        @"id"         : @"shippo",
        @"join_count" : @"100",
        @"name"       : @"しっぽすう",
    },
    @"self_order" : @{
        @"display_score" : @"12345ほん",
        @"icon"          : @"https://lobi.co/img/icon/none_user_72.png",
        @"is_self"       : @"0",
        @"name"          : @"こぬこ1",
        @"rank"          : @"1",
        @"score"         : @"12345",
        @"uid"           : @"a1f952adefa56fdc2a83a0bc108e77384ff35a46",
    },
    @"total_results" : @"10"
}
```

> **NOTE**  
> `self_order`には自分のランキングデータが設定されます。もしユーザがランキングにスコアが投稿してない場合、`self_order`の値は空になります。


<a name="4.4"></a>

### ランキング一覧の取得

指定したユーザのランキング一覧を取得する場合は以下のコードを記述してください。

```csharp
/* 自分のランキング一覧を取得する場合 */
LobiRankingAPIBridge.GetRankingList(GAME_OBJECT_NAME, CALLBACK_METHOD_NAME, ID, TYPE)
/* 指定したユーザのランキング一覧を取得する場合 */
LobiRankingAPIBridge.GetRankingList(GAME_OBJECT_NAME, CALLBACK_METHOD_NAME, ID, TYPE, UID)
```

- TYPE	
	- Range.Today（本日）
	- Range.Week（今週）
	- Range.All（全体）
	- Range.LastWeek（先週）  

	ランキングの範囲を選択してください。  

- UID  
	取得するユーザのIDを指定します。

```csharp
if (LobiCoreBridge.IsReady()) {
    /* アカウントが作成済みかチェック */
    LobiRankingAPIBridge.GetRankingList(
		name,
		"GetRankingListCallback",
		"id",
		LobiRankingAPIBridge.RankingRange.All
	);
}

// GetRankingList 処理終了後呼び出されるコールバック関数です
// 成功時
// message = {"id" : "id_hogehoge", status_code : "0", "result" : 後述するレスポンス}
// 失敗時
// message = {"id" : "id_hogehoge", status_code : "0" 以外, error : "error message"}
// もしくは
// message = {"id" : "id_hogehoge", "error" : "1"}
void GetRankingCallback(string message){
    Debug.Log(message);
    // ...
}
```


```objectivec
@{
    @"app" : @{
        @"appstore_uri"  : @"http://phobos.apple.com/...",
        @"playstore_uri" :"https://play.google.com/store/...",
        @"icon"          : @"https://lobi.co/img/icon/none_app_120.png",
        @"name"          : @"ぬこランキング",
        @"uid"           : @"444323ed3ee431c93e2973af27de611c6571666d"
    },
    @"rankings" : @[
        @{
            @"order" : @{
                @"display_score" : @"12345ほん",
                @"icon"          : @"https://lobi.co/img/icon/none_user_72.png",
                @"is_self"       : @"0",
                @"name"          : @"こぬこ1",
                @"rank"          : @"1",
                @"score"         : @"12345",
                @"uid"           : @"a1f952adefa56fdc2a83a0bc108e77384ff35a46",
            },
            @"ranking" : @{
                @"icon"       : @"https://lobi.co/img/icon/none_appranking_120.png",
                @"id"         : @"shippo",
                @"join_count" : @"100",
                @"name"       : @"しっぽすう",
            }
        },
        ...
    ]
}
```

> **NOTE**  
> `order`には自分のランキングデータが設定されます。もしユーザがランキングにスコアが投稿してない場合、`order`の値は空になります。

<a name="4.5"></a>

### ランキング画面の表示

ランキング画面を表示させる場合は以下のコードを記述してください。

```csharp
LobiRankingBridge.PresentRanking();
```

<a name="5"></a>

## LobiSDKの多言語化対応

LobiSDKは現在、日本語と英語の表記に対応しています。
日本語のみを対象としているゲーム内のLobiSDKにおいて英語しか表示されないといった場合には、導入されるプロジェクト自体のデフォルト言語を変更する必要があります。

下図のようにTARGETのInfoタブより、`Localization native development region`の値を`Japan`に設定し、`Localizations`の値を`Japanese`に変更することで対応可能です。

デフォルトの言語を変更しても日本語のLobiSDKが表示されない場合は、プロジェクトに`InfoPlist.strings`を追加します。

![](images/chat/infoplist_string01.png)

Xcode右のユーティリティを開き、`InfoPlist.strings`のローカライズを行います。

![](images/chat/infoplist_string02.png)

追加したInfoPlist.stringsが言語ごとに作成されます。

![](images/chat/infoplist_string03.png)

----

<a name="6"></a>

## よくある質問
- [よくある質問](./LobiSDK-FAQ)  

<a name="7"></a>

## 他のフレームワークの実装・導入

- [Lobi チャットの実装・導入(iOS)](./iOS-Implement-LobiChatSDK-Unity)  
- [Lobi RECの実装・導入(iOS)](./iOS-Implement-LobiRecSDK-Unity)  

