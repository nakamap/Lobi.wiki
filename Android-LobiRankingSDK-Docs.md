## 1 Ranking SDK の概要

Ranking SDKはiOS/Androidアプリにランキング機能を組み込むためのSDKです。

SDKの組み込みはSDKをプロジェクトに追加しランキング送信 API を呼び出すだけです。

- 対応OS: Android 2.3.3 またはそれ以降のバージョン  

### 1.2 ユーザーが体験するフローの典型例

![](images/ios/ranking_scene_01.png)
![](images/ios/ranking_scene_02.png)
![](images/ios/ranking_scene_03.png)  

1. ゲームからランキング表示を押下します。
2. 初回起動時、利用規約同意画面が表示されます。
3. ランキングを閲覧します。

## 2 インストール手順 - Android 

基本的なSDK組み込み手順については、
[AndroidネイティブアプリへのLobi SDK組み込み手順](./Android-Implement-Native-SDK)を確認して下さい。

Cocos2d-xプロジェクトへ組み込む際は[こちら](#cocos2dx)の手順が追加で必要となります。

ライブラリプロジェクトとして、`LobiCore`・`LobiRanking`をインポートして、
組み込み先のアプリでdependenciesに追加すれば、Ranking SDKの機能にアクセスできます。

#### 2.2.2 アカウントの作成

アカウントを API を用いて作成する場合は以下のコードを使用してください。

```java
LobiCoreAPI.signupWithBaseName(<NAME>,
                       new LobiCoreAPI.APICallback() {
    @Override
    public void onResult(int code, JSONObject response) {
        if(code != LobiCoreAPI.APICallback.SUCCESS){
            /* アカウント作成に失敗した場合 */
        }
        else{
            /* アカウント作成に成功した場合 */
        }
    }
});
```

- `NAME`  
作成するアカウントの元になる名前です。既に同一の名前で取得されている場合には与えられた名前を元にシステムが自動的に接尾辞を割り振りユニークな名前にします。

> **NOTE**  
> 既にアカウントが作成されている場合は新規アカウントが作成されません。


#### 2.2.3 得点の送信

得点を送信する際は以下のコードを記述してください。

```java
/* アカウントが作成済みかチェック */
if(! LobiCore.isSignedIn()){
    Log.d("LobiSDK", "アカウントが作成されていません");
    return;
}
else {

   LobiRankingAPI.sendRanking(<RANKING_ID>,
                              <SCORE>,
                              new LobiCoreAPI.APICallback() {
       @Override
       public void onResult(int code, JSONObject response) {
            if(code != LobiCoreAPI.APICallback.SUCCESS){
                /* スコアの送信に失敗した場合 */
            }
            else{
                /* スコアの送信に成功した場合 */
            }
        }
    });
}

```

- `RANKING_ID`  
開発者向けページ([http://developer.lobi.co/myapps](http://developer.lobi.co/myapps))で作成したアプリのランキングIDを指定してください。
- `SCORE`  
整数形式で得点を送ります。詳しくは開発者向けページ([http://developer.lobi.co/myapps](http://developer.lobi.co/myapps))を確認してください。

#### 2.2.4 ランキング詳細取得

ランキング詳細を取得する場合は以下のコードを記述してください。

```java
/* アカウントが作成済みかチェック */
if(! LobiCore.isSignedIn()){
    Log.d("LobiSDK", "アカウントが作成されていません");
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
                /* スコアの送信に失敗した場合 */
            }
            else{
                /* スコアの送信に成功した場合 */
            }
        }
    });
}
```

- `RANKING_ID`  
開発者向けページ([http://developer.lobi.co](http://developer.lobi.co))で作成したアプリのランキングIDを指定してください。
- `TYPE`  
ランキングの範囲を`Range.Today`（本日）,`Range.Week`（今週）,`Range.All`（全体）,`Range.LastWeek`（先週）から選択してください。
- `ORIGIN`  
順位の取得の基準を`CursorOrigin.Top`（先頭）,`CursorOrigin.Self`（自分中心）から選択してください。
- `CURSOR`  
`CursorOrigin.Top`を選択時に何位から取得するか指定してください。
- `LIMIT`  
`CursorOrigin.Top`を選択時`CURSOR`何人取得するか指定してください。`CursorOrigin.Self`を選択時前後何人取得するか指定してください。  
`LIMIT`には200以下の正整数を指定してください。
それ以外の値を指定した場合はリクエストが失敗する可能性があります。

> **NOTE**  
> `ORIGIN`に`CursorOrigin.Self`を指定した場合は (`Limit` に指定した数値 * 2 + 1) 取得します。

<レスポンス例:成功時>
以下のJSON形式です

```java
{
    "cursor" : "1",
    "limit"  : "10",
    "orders" : [
        {
            "display_score" : "12345ほん",
            "icon"          : "https://lobi.co/img/icon/none_user_72.png",
            "is_self"       : "0",
            "name"          : "こぬこ1",
            "rank"          : "1",
            "score"         : "12345",
            "uid"           : "a1f952adefa56fdc2a83a0bc108e77384ff35a46",
        },
        {
            "display_score" : "1234ほん",
            "icon"          : "https://lobi.co/img/icon/none_user_72.png",
            "is_self"       : "1",
            "name"          : "こぬこ2",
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
        "name"       : "しっぽすう",
    },
    "self_order" : {
        "display_score" : "12345ほん",
        "icon"          : "https://lobi.co/img/icon/none_user_72.png",
        "is_self"       : "0",
        "name"          : "こぬこ1",
        "rank"          : "1",
        "score"         : "12345",
        "uid"           : "a1f952adefa56fdc2a83a0bc108e77384ff35a46",
    },
    "total_results" : "10"
}
```

> **NOTE**  
> `self_order`には自分のランキングデータが設定されます。もしユーザがランキングにスコアが投稿してない場合、`self_order`の値は空になります。

#### 2.2.5 ランキング一覧の取得

指定したユーザのランキング一覧を取得する場合は以下のコードを記述してください。

```java
/* アカウントが作成済みかチェック */
if(! LobiCore.isSignedIn()){
    Log.d("LobiSDK", "アカウントが作成されていません");
    return;
}
else {
    /* 自分のランキング一覧を取得する場合 */
    LobiRankingAPI.getRankingList(<RANKING_ID>,
                       new LobiCoreAPI.APICallback() {
	    @Override
	    public void onResult(int code, JSONObject response) {
            if(code != LobiCoreAPI.APICallback.SUCCESS){
                /* スコアの送信に失敗した場合 */
            }
            else{
                /* スコアの送信に成功した場合 */
            }
        }
    });

    ....
    /* 指定したユーザのランキング一覧を取得する場合 */
    LobiRankingAPI.getRankingList(<RANKING_ID>,
                       <UID>,
                       new LobiCoreAPI.APICallback() {
	    @Override
	    public void onResult(int code, JSONObject response) {
            if(code != LobiCoreAPI.APICallback.SUCCESS){
                /* スコアの送信に失敗した場合 */
            }
            else{
                /* スコアの送信に成功した場合 */
            }
        }
    });
}

```

- `TYPE`  
ランキングの範囲を`Range.Today`（本日）,`Range.Week`（今週）,`Range.All`（全体）,`Range.LastWeek`（先週）から選択してください。
- `UID`  
取得するユーザのIDを指定します。

<レスポンス例:成功時>
以下のJSON形式です

```java
{
    "app" : {
        "appstore_uri"  : "http://phobos.apple.com/...",
        "playstore_uri" :"https://play.google.com/store/...",
        "icon"          : "https://lobi.co/img/icon/none_app_120.png",
        "name"          : "ぬこランキング",
        "uid"           : "444323ed3ee431c93e2973af27de611c6571666d"
    },
    "rankings" : [
        {
            "order" : {
                "display_score" : "12345ほん",
                "icon"          : "https://lobi.co/img/icon/none_user_72.png",
                "is_self"       : "0",
                "name"          : "こぬこ1",
                "rank"          : "1",
                "score"         : "12345",
                "uid"           : "a1f952adefa56fdc2a83a0bc108e77384ff35a46",
            },
            "ranking" : {
                "icon"       : "https://lobi.co/img/icon/none_appranking_120.png",
                "id"         : "shippo",
                "join_count" : "100",
                "name"       : "しっぽすう",
            }
        },
        ...
    ]
}
```

> **NOTE**  
> `order`には自分のランキングデータが設定されます。もしユーザがランキングにスコアが投稿してない場合、`order`の値は空になります。

#### 2.2.6 ランキング画面の表示

ランキング画面を表示させる場合は以下のコードを記述してください。

```java
LobiRanking.presentRanking();
```

## 組み込みのUIを用いない場合の注意事項

`LobiRankingBridge.PresentRanking();` を使用せずに本ランキング機能をご利用になる場合は、
ランキング表示画面にLobiへのリンク機能を実装していただく必要がございます。

実装手順はこちらの「Lobi 公認コミュニティ」をご参照ください。
https://github.com/kayac/Lobi/wiki/Lobi-OfficialCommunity

<a name="cocos2dx"></a>

## Cocos2d-x

Cocos2d-xを使ったアプリに組み込む際は、以下の手順が必要です。
この手順を行わないと、以下のエラーログが起動時に表示されます。

> java.lang.UnsatisfiedLinkError: Couldn't load cocos2dcpp: findLibrary returned null

これはRanking SDKがNativeライブラリを用いているためです。

### 追加手順

`proj.android/jni/Application.mk` に以下を追記してください。

```make
# ARMv7-A向けにもビルドする
APP_ABI := armeabi armeabi-v7a
```

> **NOTE**  
> 他のNativeライブラリの関係でARMv7-A向けにビルドしない場合は、
> `LobiRanking/libs/armeabi-v7a` を削除してください。

### 詳細

Ranking SDK ではNativeライブラリを用いています。  
`LobiRanking/libs/armeabi`と`LobiRanking/libs/armeabi-v7a`に格納されており、
それぞれがCPUアーキテクチャのARMv5とARMv7-Aに対応しています。

一方で、Cocos2d-xはデフォルトでARMv7-A向けにビルドしないため、
`proj.android/libs/armeabi`のみが生成されます。

ARMv7-Aの端末では、

- プロジェクト内にARMv7-Aのライブラリがない場合：ARMv5用のライブラリを使う
- プロジェクト内にARMv7-Aのライブラリがある場合：ARMv7-A用のライブラリを使う

という仕様のため、Ranking SDKをインポートし、上記の追加手順を行わないと、
ARMv7-Aの端末ではARMv7-ARanking SDKのライブラリだけが参照でき、
Cocos2d-xのアプリのライブラリ`cocos2dcpp`が参照できない状態になります。
