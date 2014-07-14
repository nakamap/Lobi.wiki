# Unity Lobiランキングの実装・導入方法

![](images/modularize/rec-common14.png)  

## 事前にお読みください
- [Android Lobi SDK導入までのフロー](./Android-Introduction-LobiSDK)
- [Unityを使ったAndroidアプリへのLobi SDK組み込み手順](./Android-Implement-Unity-SDK)

<a name="1"></a>

## Unity 導入準備

LobiランキングフレームワークではiOS/Androidアプリにランキング機能を提供します。 

## ランキング実装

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