# Unity Lobi Ranking的安裝及導入方法

![](images/modularize/rec-common14.png)  

## 請事先閱讀下列內容
- [Android Lobi SDK的導入前置流程](./Android-Introduction-LobiSDK-TW)
- [將Lobi SDK安裝至使用Unity之Android應用程式的流程](./Android-Implement-Unity-SDK-TW)

<a name="1"></a>

## 安裝排行榜

<a name="4.2"></a>

### 傳送得分

傳送得分時，請記述以下程式碼。

```csharp
LobiRankingAPIBridge.SendRanking(GAME_OBJECT_NAME, CALLBACK_METHOD_NAME, RANKING_ID, SCORE);
```

- GAME_OBJECT_NAME  
	回呼函數所定義之遊戲物件名稱。   

- CALLBACK_METHOD_NAME  
	回呼函數的名稱。 

- RANKING_ID  
	於管理畫面所建立之排行榜的「Ranking ID」。  

- SCORE  
	所上傳的得分。請以整數 (System.Int64) 輸入。可於管理畫面設定各排行榜的格式。  

```csharp
if (LobiCoreBridge.IsReady()) {
    /* 確認帳號是否建立完成 */
    LobiRankingAPIBridge.SendRanking(name, "SendRankingCallback", "shippo", 1234);
}

// SendRanking 結束處理後所叫出的回呼函數
// 成功時
// message = {"id" : "id_hogehoge", status_code : "0", "result" : {"success" : "1"}}
// 失敗時
// message = {"id" : "id_hogehoge", status_code : "0" 以外, error : "error message"}
// 或者
// message = {"id" : "id_hogehoge", "error" : "1"}
void SendRankingCallback(string message) {
    Debug.Log(message);
    // ...
}
```

- 可於管理畫面的「顯示形式」設定中，變更SCORE於畫面上的顯示方式、應傳送數值。請參考下列範例。
	- 整數值: 
		- 123 (欲顯示值)
		- 123 (傳送值)
	- 固定小數點: 
		- 小數點第1位 1.2 (欲顯示值)
		- 12 (傳送值)
	- 固定小數點:
		- 小數點第2位 1.21 (欲顯示值)
		- 121 (傳送值)
	- 固定小數點: 
		- 小數點第3位 2.342 (欲顯示值)
		- 2342 (傳送值)
	- 時間: 
		- 分 00:59 (欲顯示值)
		- 59 (傳送值)
		- 分 01:05 (欲顯示值)
		- 65 (傳送值)
	- 時間: 
		- 秒 00:00:59 (欲顯示值)
		- 59 (傳送值)
		- 秒 00:01:05 (欲顯示值)
		- 65 (傳送值)
	- 時間: 
		- 毫秒 固定小數點第3位 00:00:00.975 (欲顯示值)
		- 975 (傳送值)
		- 毫秒 固定小數點第3位 00:00:01.075 (欲顯示值)
		- 1075 (傳送值)

<a name="4.3"></a>

### 取得排行榜的詳細資訊

欲取得排行榜的詳細資訊，請記述以下程式碼。

```csharp
LobiRankingAPIBridge.GetRanking(GAME_OBJECT_NAME, CALLBACK_METHOD_NAME, RANKING_ID, TYPE, RIGIN, CURSOR, LIMIT);
```

- GAME_OBJECT_NAME  
	回呼函數所定義之遊戲物件名稱。  

- CALLBACK_METHOD_NAME  
	回呼函數的名稱。 

- RANKING_ID  
	請指定由開發人員專屬頁面(http://developer.lobi.co)所建立的Rannking ID。  

- TYPE  
	- LobiRankingAPIBridge.RankingRange.Today（本日）
	- LobiRankingAPIBridge.RankingRange.Week（本週）
	- LobiRankingAPIBridge.RankingRange.All（全部）
	- LobiRankingAPIBridge.RankingRange.LastWeek（上週）

	請選擇排行榜區間。  


- ORIGIN  
	- LobiRankingAPIBridge.RankingCursorOrigin.Top（最高名次）
	- LobiRankingAPIBridge.RankingCursorOrigin.Self（我的名次）  

	請選擇取得名次的基準。  

- CURSOR  
	選擇LobiRankingAPIBridge.RankingCursorOrigin.Top時，請指定由哪一位名次開始取得。

- LIMIT  
	選擇LobiRankingAPIBridge.RankingCursorOrigin.Top時，CURSOR請指定取得幾人名次。
	選擇LobiRankingAPIBridge.RankingCursorOrigin.Self時，請指定取得前後幾人名次。

> **NOTE**  
> 在ORIGIN指定LobiRankingAPIBridge.RankingCursorOrigin.Self時，將會取得 (Limit所指定的數值 * 2 + 1) 。


```csharp
if (LobiCoreBridge.IsReady()) {
    /* 確認帳號是否建立完成 */
    LobiRankingAPIBridge.GetRanking (
		name,
		"GetRankingCallback",
		"sippo",
		LobiRankingAPIBridge.RankingRange.All,
		LobiRankingAPIBridge.RankingCursorOrigin.Top,
		1,
		10
	);
}

// GetRanking 結束處理後所叫出的回呼函數
// 成功時
// message = {"id" : "id_hogehoge", status_code : "0", "result" : 下述回應}
// 失敗時
// message = {"id" : "id_hogehoge", status_code : "0" 以外, error : "error message"}
// 或者
// message = {"id" : "id_hogehoge", "error" : "1"}
void GetRankingCallback(string message) {
    Debug.Log(message);
    // ...
}
```

> **NOTE**  
> 在ORIGIN指定LobiRankingAPIBridge.RankingCursorOrigin.Self時，將會取得 (Limit所指定的數值 * 2 + 1) 。

<回應範例：成功時>
回應為下列形式之json文檔。

```json
{
    "cursor" : "1",
    "limit"  : "10",
    "orders" : [
        {
            "display_score" : "12345條",
            "icon"          : "https://lobi.co/img/icon/none_user_72.png",
            "is_self"       : "0",
            "name"          : "小貓1",
            "rank"          : "1",
            "score"         : "12345",
            "uid"           : "a1f952adefa56fdc2a83a0bc108e77384ff35a46",
        },
        {
            "display_score" : "1234條",
            "icon"          : "https://lobi.co/img/icon/none_user_72.png",
            "is_self"       : "1",
            "name"          : "小貓2",
            "rank"          : "2",
            "score"         : "1234",
            "uid"           : "3d442d023d04d8f4735171c614a2d945febd2f30",
        },
        ...
    ],
    "ranking" : {
        "icon"       : "https://lobi.co/img/icon/none_appranking_120.png",
        "id"         : "shippo",
        "join_count" : "100",
        "name"       : "吸尾巴",
    },
    "self_order" : {
        "display_score" : "12345條",
        "icon"          : "https://lobi.co/img/icon/none_user_72.png",
        "is_self"       : "0",
        "name"          : "小貓1",
        "rank"          : "1",
        "score"         : "12345",
        "uid"           : "a1f952adefa56fdc2a83a0bc108e77384ff35a46",
    },
    "total_results" : "10"
}
```

> **NOTE**  
> 在`self_order`裡設定自己的排行榜資料。若玩家沒有上傳得分至排行榜，`self_order`的數值將為空白。


<a name="4.4"></a>

### 取得排行榜一覽

欲取得指定玩家的排行榜一覽時，請記述以下程式碼。

```csharp
/* 取得自己的排行榜一覽時 */
LobiRankingAPIBridge.GetRankingList(GAME_OBJECT_NAME, CALLBACK_METHOD_NAME, TYPE)
/* 取得指定玩家的排行榜一覽時 */
LobiRankingAPIBridge.GetRankingList(GAME_OBJECT_NAME, CALLBACK_METHOD_NAME, TYPE, UID)
```

- TYPE	
	- Range.Today（本日）
	- Range.Week（本週）
	- Range.All（全部）
	- Range.LastWeek（上週）  

	請選擇排行榜區間。  

- UID  
	指定欲取得的玩家ID。

```csharp
if (LobiCoreBridge.IsReady()) {
    /* 確認帳號是否建立完成 */
    LobiRankingAPIBridge.GetRankingList(
		name,
		"GetRankingListCallback",
		LobiRankingAPIBridge.RankingRange.All
	);
}

// GetRankingList 結束處理後所叫出的回呼函數
// 成功時
// message = {"id" : "id_hogehoge", status_code : "0", "result" : 下述回應}
// 失敗時
// message = {"id" : "id_hogehoge", status_code : "0" 以外, error : "error message"}
// 或者
// message = {"id" : "id_hogehoge", "error" : "1"}
void GetRankingCallback(string message){
    Debug.Log(message);
    // ...
}
```

回應為下列形式之json文檔。

```json
{
    "app" : {
        "appstore_uri"  : "http://phobos.apple.com/...",
        "playstore_uri" :"https://play.google.com/store/...",
        "icon"          : "https://lobi.co/img/icon/none_app_120.png",
        "name"          : "貓咪排行榜",
        "uid"           : "444323ed3ee431c93e2973af27de611c6571666d"
    },
    "rankings" : [
        {
            "order" : {
                "display_score" : "12345條",
                "icon"          : "https://lobi.co/img/icon/none_user_72.png",
                "is_self"       : "0",
                "name"          : "小貓1",
                "rank"          : "1",
                "score"         : "12345",
                "uid"           : "a1f952adefa56fdc2a83a0bc108e77384ff35a46",
            },
            "ranking" : {
                "icon"       : "https://lobi.co/img/icon/none_appranking_120.png",
                "id"         : "shippo",
                "join_count" : "100",
                "name"       : "吸尾巴",
            }
        },
        ...
    ]
}
```

> **NOTE**  
> 在`order`裡設定自己的排行榜資料。若玩家沒有上傳得分至排行榜，`order`的數值將為空白。

<a name="4.5"></a>

### 顯示排行榜畫面

欲顯示排行版畫面時，請記述以下程式碼。

```csharp
LobiRankingBridge.PresentRanking();
```