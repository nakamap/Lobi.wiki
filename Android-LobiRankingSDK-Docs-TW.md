## 1 Ranking SDK的簡介

Ranking SDK是用以將排行榜功能，安裝至iOS／Android應用程式之SDK。

安裝SDK時，只需將SDK新增至專案後，叫出傳送排行榜的API即可。

- 支援OS：Android 2.3.3以上版本  

### 1.2 供使用者體驗之典型流程範例

![](images/ios/ranking_scene_01.png)
![](images/ios/ranking_scene_02.png)
![](images/ios/ranking_scene_03.png)  

1. 在遊戲中按下顯示排行榜。
2. 初次啟動時，會顯示是否同意使用條款的畫面。
3. 瀏覽排行榜。

## 2 安裝流程 - Android 

關於SDK基本安裝流程，
請參閱[將Lobi SDK安裝至Android原生應用程式的流程](./Android-Implement-Native-SDK-TW)。

若要安裝至Cocos2d-x專案，則需另外進行[本流程](#cocos2dx)。

請先將`LobiCore`與`LobiRanking`匯入為函式庫專案，
再於目標應用程式中新增dependencies，即可存取Ranking SDK功能。

#### 2.2.2 建立帳號

若要使用API建立帳號，請使用下列程式碼。

```java
LobiCoreAPI.signupWithBaseName(<NAME>,
                       new LobiCoreAPI.APICallback() {
    @Override
    public void onResult(int code, JSONObject response) {
        if(code != LobiCoreAPI.APICallback.SUCCESS){
            /* 建立帳號失敗時 */
        }
        else{
            /* 建立帳號成功時 */
        }
    }
});
```

- `NAME`  
用來建立帳號的基礎名稱。若該名稱已被使用，系統將自動以該名稱為基礎，於字尾加入綴字，形成獨特的名稱。

> **NOTE**  
> 建立帳號後，將無法再新增帳號。


#### 2.2.3 傳送得分

傳送得分時，請記述以下程式碼。

```java
/* 確認帳號是否建立完成 */
if(! LobiCore.isSignedIn()){
    Log.d("LobiSDK", "帳號尚未建立");
    return;
}
else {

   LobiRankingAPI.sendRanking(<RANKING_ID>,
                              <SCORE>,
                              new LobiCoreAPI.APICallback() {
       @Override
       public void onResult(int code, JSONObject response) {
            if(code != LobiCoreAPI.APICallback.SUCCESS){
                /* 傳送得分失敗時 */
            }
            else{
                /* 傳送得分成功時 */
            }
        }
    });
}

```

- `RANKING_ID`  
請至開發人員專屬頁面([http://developer.lobi.co/myapps](http://developer.lobi.co/myapps))指定已建立的應用程式之Ranking ID。
- `SCORE`  
得分將以整數形式傳送，詳細內容請參閱開發人員專屬頁面([http://developer.lobi.co/myapps](http://developer.lobi.co/myapps))。

#### 2.2.4 取得排行榜的詳細資訊

欲取得排行榜的詳細資訊，請記述以下的程式碼。

```java
/* 確認帳號是否建立完成 */
if(! LobiCore.isSignedIn()){
    Log.d("LobiSDK", "帳號尚未建立");
    return;
}
else {
     LobiRankingAPI.getRanking(<RANKING_ID>,
                    <TYPE>,
                    <ORIGIN>,
                    <CURSOR>,
                    <LIMIT>,
                    new LobiCoreAPI.APICallback() {
		@Override
		public void onResult(int code, JSONObject response) {
            if(code != LobiCoreAPI.APICallback.SUCCESS){
                /* 傳送得分失敗時 */
            }
            else{
                /* 傳送得分成功時 */
            }
        }
    });
}
```

- `RANKING_ID`  
請於開發人員專屬頁面(http://developer.lobi.co)指定已建立的應用程式之Ranking ID。
- `TYPE`   
請從`Range.Today`（本日）、`Range.Week`（本週）、`Range.All`（全部）、`Range.LastWeek`（上週）選擇排行榜區間。
- `ORIGIN`  
請從`CursorOrigin.Top`（最高名次）、`CursorOrigin.Self`（我的名次）選擇取得名次的基準。
- `CURSOR`  
選擇`CursorOrigin.Top`時，請指定由哪一位名次開始取得。
- `LIMIT`  
選擇`CursorOrigin.Top`時，`CURSOR`請指定取得幾人名次。選擇`CursorOrigin.Self`時，請指定取得前後幾人名次。

> **NOTE**  
> 在`ORIGIN`指定`CursorOrigin.Self`時，將會取得 (`Limit` 所指定的數值 * 2 + 1) 。

<<回應範例：成功時>
如下列JSON形式所示

```java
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

#### 2.2.5 取得排行榜一覽

欲取得指定玩家的排行榜一覽時，請記述以下程式碼。

```java
/* 確認帳號是否建立完成 */
if(! LobiCore.isSignedIn()){
    Log.d("LobiSDK", "帳號尚未建立");
    return;
}
else {
    /* 取得自己的排行榜一覽時 */
    LobiRankingAPI.getRankingList(<RANKING_ID>,
                       new LobiCoreAPI.APICallback() {
	    @Override
	    public void onResult(int code, JSONObject response) {
            if(code != LobiCoreAPI.APICallback.SUCCESS){
                /* 傳送得分失敗時 */
            }
            else{
                /* 傳送得分成功時 */
            }
        }
    });

    ....
    /* 取得指定玩家的排行榜一覽時 */
    LobiRankingAPI.getRankingList(<RANKING_ID>,
                       <UID>,
                       new LobiCoreAPI.APICallback() {
	    @Override
	    public void onResult(int code, JSONObject response) {
            if(code != LobiCoreAPI.APICallback.SUCCESS){
                /* 傳送得分失敗時 */
            }
            else{
                /* 傳送得分成功時 */
            }
        }
    });
}

```

- `TYPE`  
請從`Range.Today`（本日）、`Range.Week`（本週）、`Range.All`（全部）、`Range.LastWeek`（上週）選擇排行榜區間。
- `UID`  
指定欲取得的玩家ID。

<<回應範例：成功時>
如下列JSON形式所示

```java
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

#### 2.2.6 顯示排行榜畫面

欲顯示排行榜畫面時，請記述以下程式碼。

```java
LobiRanking.presentRanking();
```

<a name="cocos2dx"></a>

## Cocos2d-x

安裝至使用Cocos2d-x的應用程式時，必須進行下列步驟，
若未實行，則啟動時會顯示下列錯誤記錄。

> java.lang.UnsatisfiedLinkError: Couldn't load cocos2dcpp: findLibrary returned null

這是因為Ranking SDK使用了Native函式庫的緣故。

### 新增步驟

請在`proj.android/jni/Application.mk`中，新增下列內容。

```make
# 也可專為ARMv7-A進行組建
APP_ABI := armeabi armeabi-v7a
```

> **NOTE**  
> 若因為其他Native函式庫，導致無法專為ARMv7-A進行組建時，
> 請刪除`LobiRanking/libs/armeabi-v7a`。

### 詳細資訊

Ranking SDK中使用了Native函式庫，  
囊括於`LobiRanking/libs/armeabi`與`LobiRanking/libs/armeabi-v7a`中，
分別支援CPU架構中的ARMv5與ARMv7-A。

此外，由於Cocos2d-x預設值無法專為ARMv7-A進行組建，
因此只會建立`proj.android/libs/armeabi`。

在ARMv7-A的裝置上，

- 若專案內沒有ARMv7-A函式庫時：將使用ARMv5專用的函式庫
- 若專案內有ARMv7-A函式庫時：將使用ARMv7-A專用的函式庫

由於以上規格的關係，若您未匯入Ranking SDK並且進行上述新增步驟，
會造成ARMv7-A的裝置僅可參照ARMv7-ARanking SDK的函式庫，
卻無法參照Cocos2d-x應用程式函式庫`cocos2dcpp`的情況。
