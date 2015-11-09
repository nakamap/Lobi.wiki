# LobiChat（原NakamapSDK）的安裝及導入方法(Android / Unity)
      
## 請事先閱讀下列內容
- [Android Lobi SDK的導入前置流程](./Android-Introduction-LobiSDK-TW)
- [將Lobi SDK安裝至使用Unity之Android應用程式的流程](./Android-Implement-Unity-SDK-TW)
- [Lobi SDK v6.2.0後續版本的導入方式](./Implement-LobiChatSDK-ExID-Edition-TW)

<a name="1"></a>

##  LobiChat簡介

LobiChat是用以將群組聊天功能，安裝至iOS/Android應用程式之SDK。
透過LobiChat即可簡單新增應用程式玩家之間的交流功能。
以下為具體應用範例。

- 提供僅限特定玩家加入之聊天功能，如隊員專用之隊頻等
- 提供全體玩家皆可加入之聊天功能，如初學者發問頻道或資訊交流頻道等

#### LobiChat

LobiChat類別提供下列功能。

- 顯示聊天群組名單（私人群組、公開群組）
- 建立聊天群組
- 指定聊天群組並顯示聊天畫面

透過LobiChat類別所顯示的ViewController，其內部所使用之聊天系統為Lobi應用程式本身所提供。

![](images/chat/chat_activity.png)

<a name="4"></a>

## 安裝程式 - 顯示聊天群組名單。

- [顯示聊天群組名單畫面](#4.1)
- [確認處理程序](#4.2)

<a name="4.1"></a>

### 顯示聊天群組名單畫面

顯示Lobi聊天群組名單畫面（公開群組名單、私人群組名單）時，需使用`LobiChatBridge.PresentGroupListWithGroupListType`。`GroupListType`可指定公開群組名單（Public）或私人群組名單（Private）。

請設置用以顯示聊天群組名單之任意按鈕，並依照範例所示安裝`PresentGroupListWithGroupListType`。

```csharp

// 顯示公開群組名單
LobiChatBridge.PresentGroupListWithGroupListType(GroupListType.Public);

// 顯示私人群組名單
LobiChatBridge.PresentGroupListWithGroupListType(GroupListType.Private);

```

<a name="4.3"></a>

### 確認處理程序
請確認是否可正確執行下列事項。

- 點擊用以顯示聊天群組名單之任意配置的按鈕後，會顯示聊天群組名單。
- 群組名單（公開群組名單、私人群組名單）是否如同指定顯示。
- 初次開啟群組名單時，會顯示是否同意使用條款的畫面。　　


<a name="5"></a>

## 安裝程式 - 建立並顯示聊天群組。

- [建立群組](#5.1)
- [確認處理程序](#5.2)


<a name="5.1"></a>

### 建立群組

可設定任意名稱（不可重複）以建立聊天群組。
透過`CreateGroupWithGroupExId`函式，可指定`GroupExID`與`群組名稱`並建立私人群組，顯示所建立之ViewController。

※ `GroupExID`與`群組名稱`皆為所導入之遊戲專屬。安裝範例如下。


```csharp
LobiChatBridge.CreateGroupWithGroupExId(GAME_OBJECT_NAME, CALLBACK_METHOD_NAME, GROUPEXID, GROUPNAME);
```

- GAME_OBJECT_NAME  
  回呼函數所定義之遊戲物件名稱。  

- CALLBACK_METHOD_NAME  
  回呼函數的名稱。  

- GROUPEXID  
  若指定的GROUPEXID已存在，將返還群組ID所指定的聊天群組。 
  若指定的GROUPEXID不存在，將以指定的群組名稱為基礎，建立聊天群組。  

- GROUPNAME  
  所建立的群組名稱。  

> **NOTE**  
> 建立帳號後，將無法再新增帳號。 

```csharp
if (GUI.Button(new Rect(0, 0, 200, 50), "CreateGroupWithGroupExId"))
{
    LobiChatBridge.CreateGroupWithGroupExId(name, "CreateGroupWithGroupExIdCallback", "lobichatsdksampleID", "LobiChatSDKsampleName");
}

// LobiChatBridge.CreateGroupWithGroupExId 處理結束後所叫出的回呼函數
// 成功時
// message = {"status_code” : “0", "result" : {"success" : "1"}};
// 失敗時
// message = {"status_code" : “102", "error" : "1"};
void CreateGroupWithGroupExIdCallback(string message) {
    Debug.Log(message);
    // ...
}
```

<a name="5.3"></a>

### 確認處理程序
請確認是否能正確執行下列事項。 

- 點擊用以建立聊天群組之任意配置的按鈕後，會建立聊天群組。
- 會顯示所建立之聊天群組。
- 初次開啟群組名單時，會顯示是否同意使用條款的畫面。　　

<a name="6"></a>

<a name="4.1"></a>

## 安裝程式 - 使用external id進行註冊

以下為使用external id註冊Lobi聊天頻道的方法。
v6.2.0後續版本的SDK，必須使用external id才能註冊。

關於external id的詳細資訊，請參照下列文件。

[關於Exid與遊戲玩家](https://github.com/nakamap/docs/wiki/sdk-account-transfer_EN)

```
LobiCoreAPIBridge.SignupWithBaseName(GAME_OBJECT_NAME, CALLBACK_METHOD_NAME, "UserName", ENCRYPTED_EXTERNAL_ID, ENCRYPT_IV);

// LobiCoreAPIBridge.SignupWithBaseName 處理結束後所叫出的回呼函數
// 成功時
// message = {"id" : "id_hogehoge", status_code : "0", "result" : {"success" : "1"}}
// 失敗時
// message = {"id" : "id_hogehoge", status_code : "0" 以外, error : "error message"}
// 或者
// message = {"id" : "id_hogehoge", "error" : "1"}
void SignupWithBaseNameCallback(string message){
    Debug.Log(message);
    // ...
}
```

- GAME_OBJECT_NAME  
  回呼函數所定義之遊戲物件名稱。  

- CALLBACK_METHOD_NAME  
  回呼函數的名稱。
  
- ENCRYPTED_EXTERNAL_ID
  加密過的external id。
　
- ENCRYPT_IV
  用於加密的iv。



> **NOTE**  
> 建立帳號後，將無法再新增帳號。  

關於LobiAPI的詳細使用方式，請參照[本文件](http://kayac.github.io/Lobi/iOS/LobiSDK/LobiReference/Classes/LobiAPI.html)。


<a name="7"></a>

## 取得Lobi帳號是否已存在的資訊

您可透過`LobiCoreBridge.IsReady()`取得Lobi帳號是否已存在的資訊。
為能依情況進行處理，必須使其分岔如下。

```csharp
if (LobiCoreBridge.IsReady()) {    
	// Lobi帳號已存在的處理程序
} else {
    // Lobi帳號不存在的處理程序
}
```


## 更新玩家名稱與大頭貼圖片

以下為針對已登入之使用者，更新其玩家名稱與大頭貼圖片的方法。

```
LobiCoreAPIBridge.UpdateUserName(GAME_OBJECT_NAME, CALLBACK_METHOD_NAME, "newName");
LobiCoreAPIBridge.UpdateUserIcon(GAME_OBJECT_NAME, CALLBACK_METHOD_NAME, "imagePath");
```

- GAME_OBJECT_NAME  
  回呼函數所定義之遊戲物件名稱。  

- CALLBACK_METHOD_NAME  
  回呼函數的名稱。


## 登錄轉移至應用程式個人資料的處理程序

於SDK內的玩家個人資料，登錄按下「遊戲個人資料」按鈕時所叫出之處理程序的方法。

```
LobiChatBridge.SetGameProfileListener(GAME_OBJECT_NAME, CALLBACK_METHOD_NAME);
```

- GAME_OBJECT_NAME  
  回呼函數所定義之遊戲物件名稱。  

- CALLBACK_METHOD_NAME  
  回呼函數的名稱。

當按下「遊戲個人資料」按鈕時，便會關閉SDK畫面並叫出遊戲物件`GAME_OBJECT_NAME`的`CALLBACK_METHOD_NAME`函式。請於函式內，記述轉移至應用程式個人資料的處理程序。


## 切換公開群組的開啟與關閉

以下為是否顯示公開群組的設定方法。
不想顯示公開群組時，請採取下列程序。

```
LobiChatBridge.SetPublicChatEnable(false);
```


## 與特定玩家展開1對1聊天

只要使用`LobiChatBridge.Create1on1GroupWithUserExternalId`，
即可建立與特定玩家的1對1私人群組，並且立即開啟畫面。

當您想於遊戲內建立「與此玩家對話」之類功能時，即可利用此便利功能。

指定對話玩家時，需要有[external ID](https://github.com/nakamap/docs/wiki/ExID-(EN))。

```csharp
LobiChatBridge.Create1on1GroupWithUserExternalId(
    name,
    "Create1on1GroupWithUserExternalIdCallback",
    "sample_friend_exid"
);
```
