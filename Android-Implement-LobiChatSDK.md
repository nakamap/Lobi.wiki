## 1 Chat SDK の概要

LobiChatはiOS/Androidアプリにグループチャットを組み込むためのSDKです。
LobiChatを利用すればアプリのユーザー同士のコミュニケーション機能を簡単に追加することができます。
具体的な利用例としては、以下のものが挙げられます。

- チームメンバー用のチャットなど、特定のユーザーのみが参加できるチャットの提供
- 初心者用質問チャットや情報交換チャットなど、全ユーザーが参加できるチャットの提供

SDKの組み込みは、SDKのライブラリプロジェクトを開発環境に追加し、コードを数行追加するだけで完了します。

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

## 2 インストール手順 - Android 

基本的なSDK組み込み手順については、

- [AndroidネイティブアプリへのLobi SDK組み込み手順](./Android-Implement-Native-SDK)
- [Lobi SDK v6.2.0以降の導入方法](./Implement-LobiChatSDK-ExID-Edition)

を確認して下さい。

ライブラリプロジェクトとして、`LobiCore`・`LobiChat`をインポートして、
組み込み先のアプリでdependenciesに追加すれば、Chat SDKの機能にアクセスできます。

#### 2.1 アカウントの作成

LobiSDKの画面を開く前に、まずはアカウントを作成してください。


```java
LobiCoreAPI.signupWithBaseName(
                       "newAccountBaseName",
                       "encryptedExternalId",
                       "iv",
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

- `newAccountBaseName`  
作成するアカウントの元になる名前です。既に同一の名前で取得されている場合には与えられた名前を元にシステムが自動的に接尾辞を割り振りユニークな名前にします。

以下はアカウントに割り当てるExternal Idに対応する値です。
詳細につきましては、[Exidとゲームユーザーについて](https://github.com/nakamap/docs/wiki/sdk-account-transfer) をご参照下さい。

- `encryptedExternalId`  
暗号化されたExternal IDです。

- `iv`  
暗号化に用いたivです。


> **NOTE**  
> 既にアカウントが作成されている場合は新規アカウントが作成されません。

#### 2.2 プロフィールの設定

アカウント名とアイコン画像を更新する方法です。
以下の関数でそれぞれ、アカウント名とアイコン画像を変更できます。

```java
LobiCoreAPI.updateUserName(String name, APICallback callback);
LobiCoreAPI.updateUserIcon(File icon, APICallback callback);
```

#### 2.3 フレンドの設定

SDK内のフレンドを設定する方法です。

```java
LobiChat.setFriendsList(new String[] {
                       "userExternalId1",
                       "userExternalId2",
                       "userExternalId3"
                       });
```

#### 2.4 SDK内プロフィールからゲーム内プロフィールを開く

SDK内のユーザープロフィールで、「ゲームプロフィール」ボタンを押下した時の処理を登録します。
`LobiCore.setup(Context context);`の直後に呼び出してください。


```java
LobiChat.setGameProfileListener(new LobiChat.GameProfileCallback() {
    @Override
    void onClickGameProfile(String userExternalId) {
        // メソッド内に、アプリのプロフィールへ遷移する処理を記述して下さい。
        // SDK内の「ゲームプロフィール」ボタン押下時に、SDKの画面が閉じてこの関数が呼ばれます。
    }
});
```

#### 2.5 公開グループ機能を無効にする

公開グループ機能を使用しない場合は、以下を実行します。

```java
LobiChat.setPublicChatEnable(false);
```


### チャット一覧画面を表示する

`LobiChat.presentGroupList()`で、Lobiのチャットグループ一覧画面（公開グループ一覧・プライベートグループ一覧）を表示することができます。
また、`LobiChat.presentGroupListWithGroupListType(LobiChat.GroupListType type)`を用いることで、デフォルトで開いているタブの種類を指定して、画面を開くこともできます。

以下はそれぞれ、公開グループ一覧画面・プライベートグループ一覧画面を呼び出すボタンの実装例です。

```java
Button button1 = (Button) findViewById(R.id.button1);
Button button2 = (Button) findViewById(R.id.button2);

button1.setOnClickListener(new OnClickListener() {
    @Override
    public void onClick(View v) {
        // 公開グループ一覧画面を呼び出す
        LobiChat.presentGroupListWithGroupListType(LobiChat.GroupListType.Public);
    }
});

button2.setOnClickListener(new OnClickListener() {
    @Override
    public void onClick(View v) {
        // プライベートグループ一覧画面を呼び出す
        LobiChat.presentGroupListWithGroupListType(LobiChat.GroupListType.Private);
    }
});
```

<a name="4.3"></a>

### 処理の確認
次のことが正しく実行されることを確認してください。 

- チャットグループ一覧表示用のボタンをタップするとチャットグループ一覧を表示すること。
- グループ一覧（公開グループ一覧・プライベートグループ一覧）が指定した通りに表示すること。
- 初回起動時にグループ一覧上に利用規約に同意する画面が表示されていること。　



<a name="5"></a>

## プログラムの実装 - チャットグループ作成して表示する。

- [createGroupWithGroupExid:groupName:handler:メソッドの実装](#5.1)
- [presentChatViewController:メソッドの実装](#5.2)
- [処理の確認](#5.3)


<a name="5.1"></a>

### LobiChat.openChatWithGroupExternalId

任意の名前（重複は不可）を設定してチャットグループを作成することができます。
`LobiChat.openChatWithGroupExternalId`メソッドは`GroupExID`と`グループ名`を指定してプライベートグループを作成し、作成したグループのチャット画面を開きます。
※　指定されたGroupExIDが存在しなければ、指定されているグループ名を元にチャットグループを作成します。
※　指定されたGroupExIDが既に存在している場合、グループIDで指定されたチャットグループを返します。
`GroupExID`と`グループ名`は導入いただいているゲームの独自のものになります。以下の例のように実装します。

ExIDについて  
[https://github.com/nakamap/docs/wiki/ExID](https://github.com/nakamap/docs/wiki/ExID)  

```java
Button button = (Button) findViewById(R.id.button);

button.setOnClickListener(new OnClickListener() {
    @Override
    public void onClick(View v) {
        String externalId = "group_ex_id";
        String groupName = "サンプルグループ";

        // グループを作成して開く
        LobiChat.openChatWithGroupExternalId(externalId, groupName);
    }
});
```

### 処理の確認
次のことが正しく実行されることを確認してください。 

- チャットグループ作成用のボタンをタップするとチャットグループを作成すること。
- 作成したチャットグループを表示すること。
- 初回起動時にグループ一覧上に利用規約に同意する画面が表示されていること。　

<a name="6"></a>

## ゲームで使われている名前でサインアップする

ゲーム側で決定した名前をつかってLobiのチャットにサインアップする方法です。
通常、サインアップの処理はチャット画面を開いた段階で自動的に行われるため、必要はありませんが、ユーザーがゲーム側で使っている名前で明示的にサインアップしたい場合は、以下のメソッドを使います。

```java
String userName = "sample user name";

LobiCoreAPI.signupWithBaseName(userName, new LobiCoreAPI.APICallback() {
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


## Lobiのアカウントが既に存在しているかを取得する

Lobiのアカウントが既に存在しているかどうかは`LobiCore.isSignedIn`から取得することができます。
状態に応じた処理を行うには以下のように分岐させます。

```java
if(! LobiCore.isSignedIn()){
    Log.d("LobiSDK", "アカウントが作成されていません");
    return;
}
```


## 特定のユーザーと、1対1のチャットを始める

`LobiChat.create1on1GroupWithUserExternalId`を使うと、
特定のユーザーと1対1のプライベートグループを作成し、すぐに開くことができます。

ゲーム内で、「このユーザーに話しかける」というような機能を作成したいときに便利です。

話しかけるユーザーの指定には[external ID](https://github.com/nakamap/docs/wiki/ExID)が必要です。

```java
// チャットを開始したい相手のuser external id
String userExid = "sample_friend_exid";

LobiChat.create1on1GroupWithUserExternalId(userExid, new APICallback() {
    @Override
    public void onResult(final int code, final JSONObject response) {
        activity.runOnUiThread(new Runnable() {
            @Override
            public void run() {
                String msg;
                if (code == APICallback.SUCCESS) {
                    msg = String.format("\"%s\"とチャットを開始しました。", userExid);
                } else {
                    try {
                        msg = response.getString("error");
                    } catch (JSONException e) {
                        msg = "unknown error.";
                    }
                            
                }
                Toast.makeText(activity, msg, Toast.LENGTH_SHORT).show();
            }
        });
    }
});
```

## 未読グループ数・未読チャット数を取得する

`LobiChatAPI.getUnreadGroupCount`を使うことで、参加しているグループ全体のなかで、未読のグループがいくつあるかを取得することができます。

また、グループのexidを渡してよびだすことで、特定のグループの未読発言数を取得することもできます。

```java
// 未読のあるグループの数を取得
LobiChatAPI.getUnreadGroupCount(new LobiCoreAPI.APICallback() {
    @Override
    public void onResult(int code, final JSONObject response) {
        // responseの形式は以下
        // 成功時：{ count: 10 }
        // 失敗時：{ error: "network error." }
                
        String error = null;
        int count = 0;
                
        try {
            count = response.getInt("count");
        } catch(JSONException e) { /* なにもしない */ }
        try {
            error = response.getString("error");
        } catch(JSONException e) { /* なにもしない */ }
                
        if (error != null) {
            // error時の処理
        } else {
            // countを画面上に表示する、など
        }
    }
});
```

```java
// 特定のグループの未読チャット数を取得

// グループのexid
String sampleGroupExid = "sampleGroupExid";

LobiChatAPI.getUnreadGroupCount(sampleGroupExid, new LobiCoreAPI.APICallback() {
    @Override
    public void onResult(int code, final JSONObject response) {
        // responseの形式は以下
        // 成功時：{ count: 10 }
        // 失敗時：{ error: "network error." }
                
        String error = null;
        int count = 0;
                
        try {
            count = response.getInt("count");
        } catch(JSONException e) { /* なにもしない */ }
        try {
            error = response.getString("error");
        } catch(JSONException e) { /* なにもしない */ }
                
        if (error != null) {
            // error時の処理
        } else {
            // countを画面上に表示する、など
        }
    }
});
```
