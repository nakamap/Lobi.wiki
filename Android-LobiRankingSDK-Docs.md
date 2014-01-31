----

[1 LobiRankingSDK の概要](#1)<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[1.1 LobiRankingSDK へのサインアップ](#1.1)<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[1.2 ユーザーが体験するフローの典型例](#1.2)<br />
[2 インストール手順 - Android ](#2)<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[2.1 LobiRankingSDKライブラリプロジェクトの追加](#2.1)<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[2.2 AndroidManifest.xml の設定](#2.2)<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[2.2.1 SDKのセットアップ](#2.2.1)<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[2.2.2 アカウントの作成](#2.2.2)<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[2.2.3 得点の送信](#2.2.3)<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[2.2.4 ランキング詳細取得](#2.2.4)<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[2.2.5 ランキング一覧の取得](#2.2.5)<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[2.2.6 ランキング画面の表示](#2.2.6)<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[2.2.7 AD ウォールの表示](#2.2.7)<br />


----

<a name="wiki-1"></a>

## 1 LobiRankingSDK の概要

LobiRankingSDKはiOS/Androidアプリにランキング機能を組み込むためのSDKです。

SDKの組み込みはSDKをプロジェクトに追加しランキング送信 API を呼び出すだけです。

- 対応OS: Android 2.3.3 またはそれ以降のバージョン  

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

## 2 インストール手順 - Android 

SDKを利用するにはクライアントIDを用意する必要があります。
クライアントIDは開発者向けページ([http://developer.lobi.co](http://developer.lobi.co))から取得することができます。

<center><img src="images/ios/ranking_developer_page.png" /></center>
Ranking アプリの登録
<center><img src="images/ios/ranking_developer_client_id.png" /></center>
クライアント ID の確認
<center><img src="images/ios/ranking_developer_create_ranking.png" /></center>
ランキングの作成

<a name="wiki-2.1"></a>

### 2.1 LobiRankingSDKライブラリプロジェクトの追加

`SDK/LobiRankingSDK` を eclipse にインポートします。
その後、対象のプロジェクトから `LobiRankingSDK` への参照を追加してください。

<center><img src="images/android/ranking_set_library.png" /></center>

<a name="wiki-2.2"></a>

### 2.2 AndroidManifest.xml の設定

ランキング画面を表示するために以下を追加します。
`CLIENT_ID` は開発者向けページ([http://developer.lobi.co](http://developer.lobi.co))から取得したものと置換してください。

```xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    ...
    >
    <!-- ランキングデータの送受信に使用します -->
    <uses-permission android:name="android.permission.INTERNET"/>

    <application
        ...
        >
        ... 
        <!-- Lobi Ranking Templete START -->
        <!-- ランキング/広告の表示に使用します --> 
        <activity
            android:name="com.kayac.lobi.ranking.sdk.activity.RankingActivity"
            android:configChanges="keyboard|keyboardHidden|orientation|screenSize"
            >
            <intent-filter>
                <action android:name="android.intent.action.VIEW" />
                <category android:name="android.intent.category.DEFAULT" />
                <category android:name="android.intent.category.BROWSABLE" />
                <data android:scheme="nakamapapp-CLIENT_ID" />    <!-- この CLIENT_ID を取得したものと置き換えます -->
            </intent-filter>
        </activity>
        
        <!-- 広告の効果測定の為に使用します -->
        <receiver
            android:name="com.kayac.lobi.ranking.sdk.receiver.PackageAddedReceiver"
            android:exported="true" >
            <intent-filter>
                <action android:name="com.android.vending.INSTALL_REFERRER" />
            </intent-filter>
        </receiver>
        <!-- Lobi Ranking Templete END -->
        ....

```

<a name="wiki-2.2.1"></a>

#### 2.2.1 SDKのセットアップ

アプリ起動時にLobiRankingSDKの設定を行います。
そのために、`android.app.Application` を継承したクラスを作成し、 `onCreate` 内で初期化を行ってください。

```java
import android.app.Application;
import com.kayac.lobi.ranking.sdk.NakamapRanking;
import com.kayac.lobi.ranking.sdk.model.Configuration;

...
public class YourExtendedApplication extends Application {
    @Override
    public void onCreate() {
        /* init lobi sdk */
        NakamapRanking.sharedInstance().setContext(this);
		Configuration.currentConfiguration().setCliendId(CLIENT_ID);
		Configuration.currentConfiguration().setAccountBaseName(ACCOUNT_BASE_NAME);
        ...
    }
    ... 
```
- `CLIENT_ID`
開発者向けページ([http://developer.lobi.co](http://developer.lobi.co))から取得したIDを指定してください。

- `ACCOUNT_BASE_NAME`
LobiRankingSDKにランキングおよび広告画面表示時に自動で作成されるユーザー名となります。
既にユーザ名をアプリ内で設定している場合はその名前を`accountBaseName`とすることを推奨します。
ユーザが個別の名前を持たない場合は適当な名前を指定してください。


> **NOTE**  
> 同じクライアント ID では同じユーザ名を使用することはできません。
> たとえば、`accountBaseName`を"勇者"とした場合、ユーザー名は"勇者1", "勇者2", "勇者3" ...とシステムが自動的にユニークにします。

また、AndroidManifest.xml 内に上記で作成した `android.app.Application` を継承したクラスが使用されるように以下の記述を行います。

```xml
<application
    android:name="YourExtendedApplication"
    ...
    >
```

<a name="wiki-2.2.2"></a>

#### 2.2.2 アカウントの作成

アカウントを API を用いて作成する場合は以下のコードを使用してください。

```java
API.signupWithBaseName(<NAME>,
                       new API.Callback() {
    @Override
    public void onResult(int code, JSONObject response) {
        if(code != API.Callback.SUCCESS){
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


<a name="wiki-2.2.3"></a>

#### 2.2.3 得点の送信

得点を送信する際は以下のコードを記述してください。

```java
/* アカウントが作成済みかチェック */
if(! NakamapRanking.isReady()){
    Log.d("LobiSDK", "アカウントが作成されていません");
    return;
}
else {
    API.sendRanking(<RANKING_ID>,
                    <SCORE>,
                    new API.Callback() {
		@Override
		public void onResult(int code, JSONObject response) {
            if(code != API.Callback.SUCCESS){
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

<a name="wiki-2.2.4"></a>

#### 2.2.4 ランキング詳細取得

ランキング詳細を取得する場合は以下のコードを記述してください。

```java
/* アカウントが作成済みかチェック */
if(! NakamapRanking.isReady()){
    Log.d("LobiSDK", "アカウントが作成されていません");
    return;
}
else {
     API.getRanking(<RANKING_ID>,
                    <TYPE>,
                    <ORIGIN>,
                    <CURSOR>,
                    <LIMIT>,
                    new API.Callback() {
		@Override
		public void onResult(int code, JSONObject response) {
            if(code != API.Callback.SUCCESS){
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

<a name="wiki-2.2.5"></a>

#### 2.2.5 ランキング一覧の取得

指定したユーザのランキング一覧を取得する場合は以下のコードを記述してください。

```java
/* アカウントが作成済みかチェック */
if(! NakamapRanking.isReady()){
    Log.d("LobiSDK", "アカウントが作成されていません");
    return;
}
else {
    /* 自分のランキング一覧を取得する場合 */
    API.getRankingList(<RANKING_ID>,
                       new API.Callback() {
	    @Override
	    public void onResult(int code, JSONObject response) {
            if(code != API.Callback.SUCCESS){
                /* スコアの送信に失敗した場合 */
            }
            else{
                /* スコアの送信に成功した場合 */
            }
        }
    });

    ....
    /* 指定したユーザのランキング一覧を取得する場合 */
    API.getRankingList(<RANKING_ID>,
                       <UID>,
                       new API.Callback() {
	    @Override
	    public void onResult(int code, JSONObject response) {
            if(code != API.Callback.SUCCESS){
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

<a name="wiki-2.2.6"></a>

#### 2.2.6 ランキング画面の表示

ランキング画面を表示させる場合は以下のコードを記述してください。

> **NOTE**  
> アカウントが作成されていない場合、`Configuration.currentConfiguration().setAccountBaseName` に設定された名前を元に自動で新たなアカウントが作成されます。

```java
Intent intent = new Intent(this, RankingActivity.class);
intent.putExtra(RankingActivity.EXTRA_PAGE, RankingActivity.PAGE_RANKING_LIST);
startActivity(intent);
```

<a name="wiki-2.2.7"></a>

#### 2.2.7 AD ウォールの表示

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
> アカウントが作成されていない場合、`Configuration.currentConfiguration().setAccountBaseName` に設定された名前を元に自動で新たなアカウントが作成されます。

```java
Intent intent = new Intent(this, RankingActivity.class);
intent.putExtra(RankingActivity.EXTRA_PAGE, RankingActivity.PAGE_AD_RECOMMEND);
startActivity(intent);
```
