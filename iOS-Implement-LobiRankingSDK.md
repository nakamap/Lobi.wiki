# Lobiランキングの実装・導入方法(iOS)

- [Lobiランキング 導入準備](#1)
- [Xcodeプロジェクトへのライブラリ追加・プロジェクト設定](#2)
- [プログラムの実装 - Lobi SDK初期化処理](#3)
- [プログラムの実装 - LobiランキングAPIの利用](#4)
- [LobiSDKの多言語化対応](#5)

**※[Unity向けLobiランキングの実装・導入方法はこちら](iOS-Implement-LobiRankingSDK-Unity)**

----

- [他のフレームワークの実装・導入](#6)

## 事前にお読みください

- [Lobiランキングでできる事](./About-LobiRankingSDK)
- [Lobi SDK導入までのフロー](./iOS-Introduction-LobiSDK)  

<a name="1"></a>

## Lobiランキング 導入準備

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

## Xcodeプロジェクトへのフレームワーク追加・プロジェクト設定

- [LobiCoreフレームワークの追加](#2.1)
- [Other Linker Flags の設定](#2.2)
- [Info.plistの設定](#2.3)
- [LobiRecフレームワークの追加](#2.4)
- [依存ライブラリの追加](#2.5)  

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

### LobiRankingフレームワークの追加

LobiRanking.framework、LobiRanking.bundleをファイルシステムからドラッグしてXcodeプロジェクトに追加します。  

![](images/modularize/ranking-common01.png)  


<a name="2.5"></a>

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


<a name="3"></a>

## プログラムの実装 - Lobi SDK初期化処理

- [LobiSDKの初期化処理](#3.1)
- [viewControllerの設定](#3.2)
- [URLスキームへの対応処理](#3.3)
- [処理の確認](#3.4)

<a name="3.1"></a>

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
- LobiCore / LobiRec / LobiRankingが提供するviewを表示する、機能を利用する

<a name="3.2"></a>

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


<a name="3.3"></a>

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


<a name="4"></a>

### 4. プログラムの実装 - LobiランキングAPIの利用

LobiランキングフレームワークではサインアップAPI呼び出し時、もしくはランキング画面表示時にアカウントが作成されます。  
フレームワークが作成するアカウントはアプリ用のアカウントであり、Lobi 本体で利用されるメインアカウントと紐付けることができます。  
メインアカウントと紐付けることにより Lobi 本体の友だちとランキングを競うことができます。  

<a name="4.1"></a>

#### 4.1 アカウントの作成

アカウントを API を用いて作成する場合は以下のコードを使用してください。

```objectivec

#import <LobiCore/LobiAPI.h>

/// 中略...

    [LobiAPI signupWithBaseName:@"<アカウント名>"
                     completion:^(LobiNetworkResponse *res)
     {
         if (res.error) {
             return ;
         }

/// サインアップが成功
         
     }];

```

- アカウント名  
作成するアカウントの元になる名前です。既に同一の名前で取得されている場合には、与えられた名前を元にシステムが自動的に接尾辞を割り振りユニークな名前にします。

> **NOTE**  
> 既にアカウントが作成されている場合は新規アカウントが作成されずresがnilで返ります。

<a name="4.2"></a>

#### 4.2 得点の送信

得点を送信する際は以下のコードを記述してください。

```objectivec

#import <LobiRanking/LobiRanking.h>

/// 中略...

/* アカウントが作成済みかチェック */
if (![LobiCore isReady]) {
	NSLog(@"アカウントが作成されていません");
	return;
}
else {

    [LobiAPI sendRanking:@"<ランキングID>"
                   score:<Score>
                 handler:^(LobiNetworkResponse *res)
    {
        if (res.error) {
            return ;
        }

/// ランキングの送信に成功

    }];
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

#### 4.3 ランキング詳細取得

ランキング詳細を取得する場合は以下のコードを記述してください。

```objectivec

#import <LobiRanking/LobiRanking.h>


/* アカウントが作成済みかチェック */
if(![LobiCore isReady]){
    NSLog(@"アカウントが作成されていません");
    return;
}
else {
    [LobiAPI getRanking:@"<ランキングID>"
                   type:<Type>
                 origin:<Origin>
                 cursor:<Cursor>
                  limit:<Limit>
                handler:^(LobiNetworkResponse *res)
    {
        if (res.error) {
            return ;
        }
// ランキング取得成功
    }];
}

```

- ランキングID

開発者向けページ([http://developer.lobi.co](http://developer.lobi.co))で作成したアプリのランキングIDを指定してください。  

- Type
	- `KLRRankingRangeToday`（本日）
	- `KLRRankingRangeWeek`（今週）
	- `KLRRankingRangeAll`（全体）
	- `KLRRankingRangeLastWeek`（先週）  
ランキングの範囲を選択してください。

- Origin  
	- `KLRRankingCursorOriginTop`（先頭）
	- `KLRRankingCursorOriginSelf`（自分中心）  
順位の取得の基準を選択してください。

- Cursor

`KLRRankingCursorOriginTop`を選択時に何位から取得するか指定してください。

- Limit
	- `KLRRankingCursorOriginTop`を選択時  
	Cursor 何人取得するか指定してください
	- `KLRRankingCursorOriginSelf`を選択時  
	前後何人取得するか指定してください
	- `Limit`には200以下の正整数を指定してください。
それ以外の値を指定した場合はリクエストが失敗する可能性があります。


> **NOTE**  
> Originに`KLRRankingCursorOriginSelf`を指定した場合は (Limit に指定した数値 * 2 + 1) 取得します。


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

#### 4.4 ランキング一覧の取得

指定したユーザのランキング一覧を取得する場合は以下のコードを記述してください。

```objectivec

#import <LobiRanking/LobiRanking.h>
...

/* アカウントが作成済みかチェック */
if (![LobiCore isReady]) {
    NSLog(@"アカウントが作成されていません");
    return;
}
else {
    /* 自分のランキング一覧を取得する場合 */
    [LobiAPI getRankingList:<RankingList>
                    handler:^(LobiNetworkResponse *res)
    {
        if (res.error) {
            return;
        }
        
    }];



    /* 指定したユーザのランキング一覧を取得する場合 */
    [LobiAPI getRankingList:<RankingList>
                       user:@"<ユーザID>"
                    handler:^(LobiNetworkResponse *res)
    {
        if (res.error) {
            return ;
        }
        
    }];
}

```

- RankingList
	- `KLRRankingRangeToday`（本日）
	- `KLRRankingRangeWeek`（今週）
	- `KLRRankingRangeAll`（全体）
	- `KLRRankingRangeLastWeek`（先週）  
	ランキングの範囲を選択してください。

- ユーザID
取得するユーザのIDを指定します。

<レスポンス例:成功時>
レスポンスはNSDictionary形式です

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

#### 4.5 ランキング画面の表示

ランキング画面を表示させる場合は以下のコードを記述してください。

> **NOTE**  
> アカウントが作成されていない場合、LobiCoreクラス`setupClientId:accountBaseName:` に設定された名前を元に自動で新たなアカウントが作成されます。

```objectivec

#import <LobiRanking/LobiRanking.h>

- (void)presentRanking
{
	[LobiRanking presentRanking];
}

```

## 組み込みのUIを用いない場合の注意事項

`LobiRankingBridge.PresentRanking();` を使用せずに本ランキング機能をご利用になる場合は、
ランキング表示画面にLobiへのリンク機能を実装していただく必要がございます。

実装手順はこちらの「Lobi 公認コミュニティ」をご参照ください。
https://github.com/kayac/Lobi/wiki/Lobi-OfficialCommunity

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

## 他のフレームワークの実装・導入

- [Lobi RECの実装・導入(iOS)](./iOS-Implement-LobiRecSDK)  

