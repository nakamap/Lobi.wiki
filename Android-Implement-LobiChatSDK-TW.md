## 1 Chat SDK 簡介

LobiChat是用以將群組聊天功能，導入iOS/Android應用程式之SDK。
透過LobiChat即可簡單新增應用程式玩家之間的交流功能。
以下為具體應用範例。

- 提供僅限特定玩家加入之聊天功能，如隊員專用之隊頻等。
- 提供全體玩家皆可加入之聊天功能，如初學者發問頻道或資訊交流頻道等。

安裝SDK時，僅需新增幾行程式碼，並且將SDK函式庫專案加入開發環境即可完成。

### 供使用者體驗之典型流程範例
  <table cellspacing="10" border="0">
    <tr>
      <td>![](images/chat/game_screen.png)</td>
      <td>![](images/chat/login_screen.png)</td>
      <td>![](images/chat/group_list_screen.png)</td>
    </tr>
    <tr>
      <td><center>遊戲畫面</center></td>
      <td><center>使用條款確認畫面</center></td>
      <td><center>群組名單</center></td>
    </tr>
  </table>

1. 點擊遊戲畫面上顯示聊天畫面的按鈕。
2. 點擊所顯示的按鈕，同意使用條款。
3. 顯示群組名單，可隨時開始聊天。

## 2 安裝流程 - Android 

關於SDK基本安裝流程，

- [將Lobi SDK安裝至Android原生應用程式的流程](./Android-Implement-Native-SDK-TW)
- [Lobi SDK v6.2.0後續版本的導入方式](./Implement-LobiChatSDK-ExID-Edition-TW)

請參閱上述內容。

請先將`LobiCore`、`LobiChat`匯入為函式庫專案，
再於目標應用程式中新增dependencies，即可存取Chat SDK功能。

#### 2.1 建立帳號

在開啟LobiSDK的畫面前，請先建立帳號。


```java
LobiCoreAPI.signupWithBaseName(
                       "newAccountBaseName",
                       "encryptedExternalId",
                       "iv",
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

- `newAccountBaseName`  
用來建立帳號的基礎名稱。若該名稱已被使用，系統將自動以該名稱為基礎，於字尾加入綴字，形成獨特的名稱。

以下為帳號分配到的External Id對應數值。
詳細內容請參見[關於Exid與遊戲玩家](https://github.com/nakamap/docs/wiki/sdk-account-transfer_EN) 。

- `encryptedExternalId`  
加密過的External ID。

- `iv`  
用於加密的iv。


> **NOTE**  
> 建立帳號後，將無法再新增帳號。

#### 2.2 設定個人資料

更新帳號名稱及大頭貼圖片的方式如下，
可利用下列函數分別變更帳號名稱及大頭貼圖片。

```java
LobiCoreAPI.updateUserName(String name, APICallback callback);
LobiCoreAPI.updateUserIcon(File icon, APICallback callback);
```

#### 2.3 好友設定

在SDK中設定好友的方法如下。

```java
LobiChat.setFriendsList(new String[] {
                       "userExternalId1",
                       "userExternalId2",
                       "userExternalId3"
                       });
```

#### 2.4 從SDK內的個人資料，開啟應用程式個人資料

於按下「遊戲個人資料」按鈕時，將處理之數據登錄至SDK內的玩家個人資料中。
`LobiCore.setup(Context context);`請於此程序後，即刻執行呼叫。


```java
LobiChat.setGameProfileListener(new LobiChat.GameProfileCallback() {
    @Override
    void onClickGameProfile(String userExternalId) {
        // 請於函式內，記述轉移至應用程式個人資料的處理程序。
        // 當按下SDK內的「遊戲個人資料」按鈕時，便會關閉SDK畫面並叫出此函數。
    }
});
```

#### 2.5 關閉公開群組功能

不想使用公開群組功能時，請採取下列程序。

```java
LobiChat.setPublicChatEnable(false);
```


### 顯示聊天頻道名單畫面

透過`LobiChat.presentGroupList()`可顯示Lobi的聊天群組名單畫面（公開群組名單、私人群組名單）。
此外，利用`LobiChat.presentGroupListWithGroupListType(LobiChat.GroupListType type)`，可指定預設開啟的頁籤類型並開啟畫面。

以下分別為公開群組名單畫面、私人群組名單畫面的呼叫按鈕安裝範例。

```java
Button button1 = (Button) findViewById(R.id.button1);
Button button2 = (Button) findViewById(R.id.button2);

button1.setOnClickListener(new OnClickListener() {
    @Override
    public void onClick(View v) {
        // 呼叫公開群組名單畫面
        LobiChat.presentGroupListWithGroupListType(LobiChat.GroupListType.Public);
    }
});

button2.setOnClickListener(new OnClickListener() {
    @Override
    public void onClick(View v) {
        // 呼叫私人群組名單畫面
        LobiChat.presentGroupListWithGroupListType(LobiChat.GroupListType.Private);
    }
});
```

<a name="4.3"></a>

### 確認處理程序
請確認是否能正確執行下列事項。 

- 點擊顯示聊天群組名單的按鈕後，會顯示聊天群組名單。
- 群組名單（公開群組名單、私人群組名單）是否如同指定顯示。
- 初次開啟群組名單時，會顯示是否同意使用條款的畫面。　



<a name="5"></a>

## 安裝程式 - 建立並顯示聊天群組。

- [createGroupWithGroupExid:groupName:handler:安裝函式](#5.1)
- [presentChatViewController:安裝函式](#5.2)
- [確認處理程序](#5.3)


<a name="5.1"></a>

### LobiChat.openChatWithGroupExternalId

可設定任意名稱（不可重複）以建立聊天群組。
透過`LobiChat.openChatWithGroupExternalId`函式，可指定`GroupExID`與`群組名稱`，建立私人群組，並開啟所建立的群組聊天畫面。
※　若指定的GroupExID不存在，將以指定的群組名稱為基礎，建立聊天群組。
※　若指定的GroupExID已存在，將返還群組ID所指定的聊天群組。
`GroupExID`與`群組名稱`皆為所導入之遊戲專屬。安裝範例如下。

關於ExID  
[https://github.com/nakamap/docs/wiki/ExID-(EN)](https://github.com/nakamap/docs/wiki/ExID-(EN))  

```java
Button button = (Button) findViewById(R.id.button);

button.setOnClickListener(new OnClickListener() {
    @Override
    public void onClick(View v) {
        String externalId = "group_ex_id";
        String groupName = "範例群組";

        // 建立並開啟群組
        LobiChat.openChatWithGroupExternalId(externalId, groupName);
    }
});
```

### 確認處理程序
請確認是否能正確執行下列事項。 

- 點擊建立聊天群組的按鈕後，可建立聊天群組。
- 所建立之聊天群組是否能正常顯示。
- 初次開啟群組名單時，會顯示是否同意使用條款的畫面。　

<a name="6"></a>

## 以遊戲中所使用的的名稱進行註冊

以下為使用在遊戲中決定的名稱，註冊Lobi聊天頻道的方法。
通常會自動於開啟聊天畫面時進行註冊，因此並無必要，但倘若玩家希望以遊戲中使用的名稱註冊時，可使用下列函式。

```java
String userName = "sample user name";

LobiCoreAPI.signupWithBaseName(userName, new LobiCoreAPI.APICallback() {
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


## 取得Lobi帳號是否已存在的資訊

您可透過`LobiCore.isSignedIn`取得Lobi帳號是否已存在的資訊。
為能依情況進行處理，必須使其分岔如下。

```java
if(! LobiCore.isSignedIn()){
    Log.d("LobiSDK", "尚未建立帳號");
    return;
}
```


## 與特定玩家展開1對1聊天

只要使用`LobiChat.create1on1GroupWithUserExternalId`，
即可建立與特定玩家的1對1私人群組，並且立即開啟畫面。

當您想於遊戲內建立「與此玩家對話」之類功能時，即可利用此便利功能。

指定對話玩家時，需要有[external ID](https://github.com/nakamap/docs/wiki/ExID-(EN))。

```java
// 想展開聊天之對象的user external id
String userExid = "sample_friend_exid";

LobiChat.create1on1GroupWithUserExternalId(userExid, new APICallback() {
    @Override
    public void onResult(final int code, final JSONObject response) {
        activity.runOnUiThread(new Runnable() {
            @Override
            public void run() {
                String msg;
                if (code == APICallback.SUCCESS) {
                    msg = String.format("\"%s\"之後便會展開聊天。", userExid);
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

## 取得未讀群組數、未讀聊天訊息數

利用`LobiChatAPI.getUnreadGroupCount`，即可取得已參加的所有群組中，有多少未讀群組的資訊。

此外，只要送出群組的exid進行呼叫，便可取得特定群組的未讀發言數。

```java
// 取得未讀群組數
LobiChatAPI.getUnreadGroupCount(new LobiCoreAPI.APICallback() {
    @Override
    public void onResult(int code, final JSONObject response) {
        // response的形式如下
        // 成功時：{ count: 10 }
        // 失敗時：{ error: "network error." }
                
        String error = null;
        int count = 0;
                
        try {
            count = response.getInt("count");
        } catch(JSONException e) { /* 什麼都不做 */ }
        try {
            error = response.getString("error");
        } catch(JSONException e) { /* 什麼都不做 */ }
                
        if (error != null) {
            // error時的處理程序
        } else {
            // 將count顯示於畫面上等
        }
    }
});
```

```java
// 取得特定群組的未讀聊天訊息數

// 群組的exid
String sampleGroupExid = "sampleGroupExid";

LobiChatAPI.getUnreadGroupCount(sampleGroupExid, new LobiCoreAPI.APICallback() {
    @Override
    public void onResult(int code, final JSONObject response) {
        // response的形式如下
        // 成功時：{ count: 10 }
        // 失敗時：{ error: "network error." }
                
        String error = null;
        int count = 0;
                
        try {
            count = response.getInt("count");
        } catch(JSONException e) { /* 什麼都不做 */ }
        try {
            error = response.getString("error");
        } catch(JSONException e) { /* 什麼都不做 */ }
                
        if (error != null) {
            // error時的處理程序
        } else {
            // 將count顯示於畫面上等
        }
    }
});
```
