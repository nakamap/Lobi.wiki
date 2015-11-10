
# LobiChat（原NakamapSDK）v6.2.0以上版本的安裝及導入方法

- [LobiChat v6.2.0以上版本的特色](#1)
 - [使用external id進行註冊](#1.1)
 - [設定玩家名稱與大頭貼圖片](#1.2)
 - [SDK內的好友](#1.3)
 - [從SDK內移動至應用程式的玩家個人資料頁面](#1.4)
- [更新時的注意事項](#2)

## 請事先閱讀以下內容

- [LobiChatSDK的功用](./About-LobiChatSDK-TW)
- [Lobi SDK的導入前置流程](./iOS-Introduction-LobiSDK-TW)  

<a name="1"></a>
##  LobiChat v6.2.0以上版本的特色

LobiChatSDK v6.2.0以上的版本，具有下列特色。

- 建立Lobi使用者時，必須使用Lobi的external id進行註冊
- 可從應用程式端，設定玩家名稱與大頭貼圖片（無法在SDK內變更名稱與大頭貼圖片）
- 可從應用程式端，設定SDK內的好友（無法在SDK內新增、刪除好友）
- 可將玩家個人資料頁面從SDK內移動至應用程式端

以下為各項特色的說明。有關實際安裝方法，請參閱各OS／框架的相關文檔。


<a name="1.1"></a>
### 使用external id進行註冊

雖然SDK在v6.1.x以下版本時，於「不使用external id進行註冊」或「不進行註冊，直接使用聊天功能」的情況下，會自動建立Lobi使用者；但SDK在v6.2.0以上版本時，必須使用Lobi的external id進行註冊。

有關external id的詳細資訊，請參照下列文檔。

[關於Exid與遊戲玩家](https://github.com/nakamap/docs/wiki/sdk-account-transfer-TW)

<a name="1.2"></a>
### 設定玩家名稱與大頭貼圖片

雖然SDK在v6.1.x以下版本時，玩家可以在SDK內編輯名稱與大頭貼圖片；但SDK在v6.2.0以上版本時，只能從應用程式端進行名稱與大頭貼圖片的設定。

<a name="1.3"></a>
### SDK內的好友

雖然SDK在v6.1.x以下版本時，可以在SDK內新增、刪除好友；但SDK在v6.2.0以上版本時，並不支援這些動作。
由於新版SDK是透過應用程式端所指定的external id之使用者來辨識好友，因此藉由這項功能，可以同步更新應用程式內的好友與SDK內的好友。

例如，若您在執行下列程式碼後，開啟SDK畫面，則SDK內的朋友清單上，將顯示使用者`exid-1`與`exid-2`。

```unity
string[] friendsList = new string[] {"exid-1","exid-2"};
LobiChatBridge.SetFriendsList(friendsList);
```

即使之後在應用程式內新增或刪除好友，只要再次叫出上述API，便可更新SDK內的朋友清單。

<a name="1.4"></a>
### 從SDK內移動至應用程式的玩家個人資料頁面

SDK在v6.2.0以上版本時，可在點擊玩家個人資料頁面的「遊戲個人資料」按鈕後，關閉SDK畫面，並移動至應用程式的玩家個人資料頁面。

若要使用本功能，必須登錄在應用程式端點擊「遊戲個人資料」按鈕時的回呼函數（移動至應用程式的玩家個人資料頁面時所須的處理）。若未登錄回呼函數，將不會顯示「遊戲個人資料」按鈕。

![](images/chat/chat-profile.png)

<a name="2"></a>
## 更新時的注意事項

若為LobiChatSDK v6.2.0以上版本，必須使用Lobi的external id進行註冊。
若您在使用v6.1.x以下版本的SDK時，已在沒有external id的情況下建立玩家的話，請分配external id給該玩家。

關於分配external id的方法，請參照下列文檔中的「已在沒有external id的情況下註冊的玩家」。

[關於Exid與遊戲玩家](https://github.com/nakamap/docs/wiki/sdk-account-transfer-TW)