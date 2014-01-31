----

[1 LobiRankingSDK の概要](#1)<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[1.1 LobiRankingSDK へのサインアップ](#1.1)<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[1.2 ユーザーが体験するフローの典型例](#1.2)<br />
[2 インストール手順 - iOS ](#2)<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[2.1 Xcodeプロジェクトへの追加](#2.1)<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[2.2 Info.plistの設定](#2.2)<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[2.2.1 SDKのセットアップ](#2.2.1)<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[2.2.2 URLスキームへの対応](#2.2.2)<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[2.2.3 アカウントの作成](#2.2.3)<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[2.2.4 得点の送信](#2.2.4)<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[2.2.5 ランキング詳細取得](#2.2.5)<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[2.2.6 ランキング一覧の取得](#2.2.6)<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[2.2.7 ランキング画面の表示](#2.2.7)<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[2.2.8 AD ウォールの表示](#2.2.8)<br />


----

<a name="wiki-1"></a>

LobiRankingSDKはLobiRecSDKと統合されました。

> **NOTE**  
> ランキング機能と録画機能を同時に使用される場合はご連絡ください。

## 1 LobiRankingSDK の概要

LobiRankingSDKはiOS/Androidアプリにランキング機能を組み込むためのSDKです。

SDKの組み込みはSDKをプロジェクトに追加しランキング送信 API を呼び出すだけです。

- 対応OS: iOS 5.1.1 またはそれ以降のバージョン  
- 対応アーキテクチャ: armv7, armv7s, arm64

<a name="wiki-1.1"></a>

### 1.1 LobiRankingSDK へのサインアップ

LobiRankingSDKはサインアップ API 呼び出し時、もしくはランキングおよび広告画面表示時にアカウントが作成されます。
SDKが作成するアカウントはアプリ用のアカウントであり、Lobi 本体で利用されるメインアカウントと紐付けることができます。
メインアカウントと紐付けることにより Lobi 本体の友だちとランキングを競うことができます。

> **NOTE**  
> Ranking SDK で作成されたアカウントは Lobi 本体で使用することはできません。

<a name="wiki-1.2"></a>

### 1.2 ユーザーが体験するフローの典型例

</table>
<center>
  <table cellspacing="10" border="0">
    <tr>
      <td><img src="images/ios/ranking_scene_01.png" /></td>
      <td><img src="images/ios/ranking_scene_02.png" /></td>
      <td><img src="images/ios/ranking_scene_03.png" /></td>
    </tr>
    <tr>
      <td><center>ゲーム画面</center></td>
      <td><center>利用規約確認画面</center></td>
      <td><center>ランキング画面</center></td>
    </tr>
  </table>
</center>

1. ゲームからランキング表示を押下します。
2. 初回起動時、利用規約同意画面が表示されます。
3. ランキングを閲覧します。

<a name="wiki-2"></a>

## 2 インストール手順 - iOS 

LobiRankingSDKは以下のファイル群で構成されています。

1. libLobiRankingSDK.a  
LobiRankingSDKのプログラムを含むライブラリ本体

2. ヘッダーファイル  
NakamapRanking.h  
KLRRanking.h  
KLRConfiguration.h  
KLRAPI.h  
KLRRankingViewController.h  
KLMNavigationController.h  
KLMPlayWebViewController.h  
KLMPostVideoViewController.h  
KLMVideoCapture.h  

SDKを利用するにはクライアントIDを用意する必要があります。
クライアントIDは開発者向けページ([http://developer.lobi.co](http://developer.lobi.co))から取得することができます。

<center><img src="images/ios/ranking_developer_page.png" /></center>
Ranking アプリの登録
<center><img src="images/ios/ranking_developer_client_id.png" /></center>
クライアント ID の確認

<a name="wiki-2.1"></a>

### 2.1 Xcodeプロジェクトへの追加

Xcode プロジェクトに追加します。

libLobiRankingSDK.a / headerファイル をファイルシステムからドラッグしてXcodeプロジェクトに追加します。  
また、ビルドターゲットの設定からBuild PhasesのLink Binary with Librariesに下記のframeworkを追加してください。

- libsqlite3.0.dylib
- OpenGLES.framework
- QuartzCore.framework
- CoreVideo.framework
- CoreMedia.framework
- AVFoundation.framework
- Security.framework
- AudioToolbox.framework
- MediaPlayer.framework
- StoreKit.framework(optional)

<a name="wiki-2.2"></a>

### 2.2 Info.plistの設定

Lobi 本体アプリへのアカウントの接続やアプリ間連携のため、URL スキームを設定します。

下図のように`TARGET`のInfoタブより、`URL Types`を編集します。
"nakamapapp-<クライアントID>"という形式のURLスキームを登録してください。

※下図の`NAKAMAP_CLIENT_ID`は、クライアントIDと置き換えてください。

<center><img src="images/ios/plist0.png" /></center>

<a name="wiki-2.2.1"></a>

#### 2.2.1 SDKのセットアップ

アプリ起動時にLobiRankingSDKの設定を行います。

```objectivec
#import "KLRConfiguration.h"
...

- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions
{
    [KLRConfiguration currentConfiguration].clientID        = @"<クライアントID>";
    [KLRConfiguration currentConfiguration].accountBaseName = @"<デフォルトのユーザー名>";
    ...

```

- `clientID`
開発者向けページ([http://developer.lobi.co](http://developer.lobi.co))から取得したIDを指定してください。

- `accountBaseName`
LobiRankingSDKにサインアップする際のデフォルトのユーザー名となります。
ユーザー名が重複している場合には自動的に異なるユーザー名に変更されます。
提供先アプリにアカウントの概念が存在する場合、そのアカウント名を`accountBaseName`とすることを推奨します。
アカウントの概念が存在しない場合には固定値を入れることも可能です。
例えば、`accountBaseName`を"勇者"で固定とした場合、ユーザー名は"勇者1", "勇者2", "勇者3" ...となります。

<a name="wiki-2.2.2"></a>

#### 2.2.2 URLスキームへの対応

Lobi 本体との紐付け後の URL スキームによるイベントをハンドルするため、AppDelegateに以下のコードを記述してください。

```objectivec

#import "NakamapRanking.h"
...

- (BOOL)application:(UIApplication *)application
            openURL:(NSURL *)url
  sourceApplication:(NSString *)sourceApplication
         annotation:(id)annotation
{
    if ([NakamapRanking handleOpenURL:url])
    {
        return YES;
    }
    return NO;
}

```

<a name="wiki-2.2.3"></a>

#### 2.2.3 アカウントの作成

アカウントを API を用いて作成する場合は以下のコードを使用してください。

```objectivec

#import "KLRAPI.h"
...

[KLRAPI signupWithBaseName:@"<NAME>"
                   handler:^(KLRAPIStatusCode code, id response)
 {
     if(code != KLRAPIStatusCodeSuccess){
         /* アカウントの作成に成功した場合 */
         return;
     }
     else {
         /* アカウントの作成に失敗した場合 */
     }
 }];
...

```

- `NAME`  
作成するアカウントの元になる名前です。既に同一の名前で取得されている場合には与えられた名前を元にシステムが自動的に接尾辞を割り振りユニークな名前にします。

> **NOTE**  
> 既にアカウントが作成されている場合は新規アカウントが作成されません。

<a name="wiki-2.2.4"></a>

#### 2.2.4 得点の送信

得点を送信する際は以下のコードを記述してください。

```objectivec

#import "KLRAPI.h"
...

/* アカウントが作成済みかチェック */
if(! [NakamapRanking isReady]){
    NSLog(@"アカウントが作成されていません");
    return;
}
else {
    [KLRAPI sendRanking:@"<RANKING_ID>"
                  score:<SCORE>
                handler:^(KLRAPIStatusCode code, id response)
     {
         if(code != KLRAPIStatusCodeSuccess){
             /* スコアの送信に失敗した場合 */
             return;
         }
         else {
             /* スコアの送信に成功した場合 */
         }
     }];
}
...

```

- `RANKING_ID`  
開発者向けページ([http://developer.lobi.co](http://developer.lobi.co))で作成したアプリのランキングIDを指定してください。
- `SCORE`  
整数形式で得点を送ります。詳しくは開発者向けページ([http://developer.lobi.co](http://developer.lobi.co))を確認してください。

<a name="wiki-2.2.5"></a>

#### 2.2.5 ランキング詳細取得

ランキング詳細を取得する場合は以下のコードを記述してください。

```objectivec

#import "KLRAPI.h"
...

/* アカウントが作成済みかチェック */
if(! [NakamapRanking isReady]){
    NSLog(@"アカウントが作成されていません");
    return;
}
else {
    [KLRAPI getRanking:<RANKING_ID>
                  type:<TYPE>
                origin:<ORIGIN>
                cursor:<CURSOR>
                 limit:<LIMIT>
               handler:^(KLRAPIStatusCode code, id response)
     {
         if(code != KLRAPIStatusCodeSuccess){
             /* ランキング詳細の取得に失敗した場合 */
             return;
         }
         else {
             /* ランキング詳細の取得に成功した場合 */
         }
     }];
}
...

```

- `RANKING_ID`  
開発者向けページ([http://developer.lobi.co](http://developer.lobi.co))で作成したアプリのランキングIDを指定してください。
- `TYPE`  
ランキングの範囲を`KLRRankingRangeToday`（本日）,`KLRRankingRangeWeek`（今週）,`KLRRankingRangeAll`（全体）,`KLRRankingRangeLastWeek`（先週）から選択してください。
- `ORIGIN`  
順位の取得の基準を`KLRRankingCursorOriginTop`（先頭）,`KLRRankingCursorOriginSelf`（自分中心）から選択してください。
- `CURSOR`  
`KLRRankingCursorOriginTop`を選択時に何位から取得するか指定してください。
- `LIMIT`  
`KLRRankingCursorOriginTop`を選択時`CURSOR`何人取得するか指定してください。`KLRRankingCursorOriginSelf`を選択時前後何人取得するか指定してください。

> **NOTE**  
> `ORIGIN`に`KLRRankingCursorOriginSelf`を指定した場合は (`Limit` に指定した数値 * 2 + 1) 取得します。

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


<a name="wiki-2.2.6"></a>

#### 2.2.6 ランキング一覧の取得

指定したユーザのランキング一覧を取得する場合は以下のコードを記述してください。

```objectivec

#import "KLRAPI.h"
...

/* アカウントが作成済みかチェック */
if(! [NakamapRanking isReady]){
    NSLog(@"アカウントが作成されていません");
    return;
}
else {
    /* 自分のランキング一覧を取得する場合 */
    [KLRAPI getRankingList:<TYPE>
                   handler:^(KLRAPIStatusCode code, id response)
     {
         if(code != KLRAPIStatusCodeSuccess){
             /* ランキング詳細の取得に失敗した場合 */
             return;
         }
         else {
             /* ランキング詳細の取得に成功した場合 */
         }
     }];

    ....
    /* 指定したユーザのランキング一覧を取得する場合 */
    [KLRAPI getRankingList:<TYPE>
                      user:<UID>
                   handler:^(KLRAPIStatusCode code, id response)
     {
         if(code != KLRAPIStatusCodeSuccess){
             /* ランキング詳細の取得に失敗した場合 */
             return;
         }
         else {
             /* ランキング詳細の取得に成功した場合 */
         }
     }];
}
...

```

- `TYPE`  
ランキングの範囲を`KLRRankingRangeToday`（本日）,`KLRRankingRangeWeek`（今週）,`KLRRankingRangeAll`（全体）,`KLRRankingRangeLastWeek`（先週）から選択してください。
- `UID`  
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

<a name="wiki-2.2.7"></a>

#### 2.2.7 ランキング画面の表示

ランキング画面を表示させる場合は以下のコードを記述してください。

> **NOTE**  
> アカウントが作成されていない場合、`[KLRConfiguration currentConfiguration].accountBaseName` に設定された名前を元に自動で新たなアカウントが作成されます。

```objectivec

#import "KLRRankingViewController.h"
...

KLRRankingViewController *next = [[KLRRankingViewController alloc] init];
next.page  = KLRRankingPageRankingList;
next.range = KLRRankingRangeAll;

/* 対応状況を確認して ViewController を表示します。 */
if([[viewController class] instancesRespondToSelector:@selector(presentViewController:animated:completion:)]){
    [viewController presentViewController:next animated:YES completion:nil];
}
else{
#pragma clang diagnostic push
#pragma clang diagnostic ignored "-Wdeprecated-declarations"
    [viewController presentModalViewController:next animated:YES];
#pragma clang diagnostic pop
}
...
```

<a name="wiki-2.2.8"></a>

#### 2.2.8 AD ウォールの表示

ランキング画面外から直接表示させる場合は以下のコードを記述してください。

</table>
<center>
  <table cellspacing="10" border="0">
    <tr>
      <td><img src="images/ios/ranking_ad_scene_01.jpg" /></td>
      <td><img src="images/ios/ranking_ad_scene_02.jpg" /></td>
    </tr>
    <tr>
      <td><center>ゲーム画面</center></td>
      <td><center>AD ウォール画面</center></td>
    </tr>
  </table>
</center>


> **NOTE**  
> アカウントが作成されていない場合、`[KLRConfiguration currentConfiguration].accountBaseName` に設定された名前を元に自動で新たなアカウントが作成されます。


```objectivec

#import "KLRRankingViewController.h"
...

KLRRankingViewController *next = [[KLRRankingViewController alloc] init];
next.page = KLRRankingPageADRecommend;

/* 対応状況を確認して ViewController を表示します。 */
if([[viewController class] instancesRespondToSelector:@selector(presentViewController:animated:completion:)]){
    [viewController presentViewController:next animated:YES completion:nil];
}
else{
#pragma clang diagnostic push
#pragma clang diagnostic ignored "-Wdeprecated-declarations"
    [viewController presentModalViewController:next animated:YES];
#pragma clang diagnostic pop
}
...
```
