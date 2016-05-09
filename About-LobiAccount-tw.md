以下說明如何使用LobiSDK帳號，以及和Lobi應用程式的帳號連動。

 - [LobiSDK的帳號概要](#1)
 - [安裝方法（Unity）](#2)
 	- [建立LobiSDK的帳號](#2.1)
 	- [將LobiSDK的帳號和Lobi應用程式的帳號連動](#2.2)
 - [注意事項](#3)
 
<a name="1"></a>
# LobiSDK的帳號概要

建立LobiSDK帳號的方法，大致可分為以下兩種。
 - 自動建立
 - 指定ExID建立
 
### 自動建立

當LobiSDK的處理被呼叫時（如上傳影片、顯示影片一覽畫面等），將會自動建立LobiSDK的帳號，無需明確地呼叫註冊處理（SignupWithBaseName）。但此建立帳號的方法無法讓帳號繼承到不同裝置。

### 指定ExID建立

可經由指定ExID呼叫註冊處理（SignupWithBaseName）的方式建立帳號。使用相同ExID註冊，可讓帳號繼承到不同的裝置。詳情請參閱下列網頁。

[關於Exid和遊戲玩家](https://github.com/nakamap/docs/wiki/sdk-account-transfer)

<a name="2"></a>
# 安裝方法（Unity）

<a name="2.1"></a>
### 建立LobiSDK的帳號

#### 建立帳號

```csharp
LobiCoreAPIBridge.SignupWithBaseName(GAME_OBJECT_NAME, CALLBACK_METHOD_NAME, ACCOUNT_BASE_NAME, ENCRYPTED_EXTERNAL_ID, ENCRYPT_IV);
```

- GAME_OBJECT_NAME  
	有定義回呼函數的遊戲物件名稱。  

- CALLBACK_METHOD_NAME  
回呼函數的名稱。    

- ACCOUNT_BASE_NAME  
	將建立的使用者名稱。 
	
- ENCRYPTED_EXTERNAL_ID  
	加密過的 external id 。
	
- ENCRYPT_IV  
	iv（加密時會取得的字串）。

> **NOTE**  
> 若帳號已建立，則不會再另外新建帳號。  

#### 確認帳號是否建立

```csharp
bool LobiCoreBridge.IsSignedIn()
```

- LobiSDK帳號已建立的話為 true，未建立的話則為 false。

#### 安裝範例

以下為確認LobiSDK帳號是否已建立，並於未建立時進行註冊處理的安裝範例。

```csharp
void LobiSignup() {
	if (LobiCore.IsSignedIn() == false) {
		// 若無帳號
		LobiCoreAPIBridge.SignupWithBaseName(name, “SignupWithBaseNameCallback”, ...);
	}
}

void SignupWithBaseNameCallback(string message) {
	// message 為 JSON 中的 { “status_code" : "0", … } 。
	// 若 status_code 為 0：成功；若為 0 以外：失敗
	if (/*若message的status_code為0*/) {
		// LobiSDK帳號建立成功時的處理
	}
}
```

<a name="2.2"></a>
### 將LobiSDK的帳號和Lobi應用程式的帳號連動

#### 和Lobi應用程式的帳號連動

```csharp
LobiCoreBridge.BindToLobiAccount();
```

> **NOTE**  
> 請於LobiSDK帳號已建立的狀態下呼叫API

#### 確認是否已和Lobi應用程式的帳號連動

```csharp
LobiCoreAPIBridge.IsBoundWithLobiAccount();
```

- 確認的結果將傳回至下列的delegate。

```csharp
LobiEventReceiver.Instance.IsBoundWithLobiAccountAction = (bool b) => {
	if (b) {
		//若已連動
	}
	else {
		// 若未連動
	}
};
```

#### 安裝範例

以下為確認LobiSDK帳號是否已和Lobi應用程式的帳號連動，並於未連動時進行連動處理的安裝範例。


```csharp
LobiEventReceiver.Instance.IsBoundWithLobiAccountAction = (bool b) => {
	if (b) {
		//若已連動
	}
	else {
		// 若未連動
		LobiCoreBridge.BindToLobiAccount();
	}
};

...

LobiCoreAPIBridge.IsBoundWithLobiAccount();
```

<a name="3"></a>
# 注意事項

### 指定ExID建立LobiSDK帳號的時候，應確保不會自動建立沒有ExID的帳號

如前面所提及，LobiSDK的處理被呼叫時（如上傳影片、顯示影片一覽畫面等），將會自動建立LobiSDK的帳號。故若要指定ExID建立LobiSDK帳號，請務必於呼叫LobiSDK的處理之前完成註冊。

可經由下列的API確認建立好的帳號是否為指定ExID所建立。

```csharp
LobiCoreBridge.HasExIdUser()
```

亦可分配ExID給當初未使用ExID建立的帳號。詳情請參閱下列頁面。

[關於Exid和遊戲玩家](https://github.com/nakamap/docs/wiki/sdk-account-transfer)

### 若要於已建立遊戲帳號和LobiSDK帳號的裝置上繼承其他遊戲帳號

若要於已建立遊戲帳號和LobiSDK帳號的裝置上繼承其他遊戲帳號，請務必先重新建立LobiSDK的帳號。
若不重新建立帳號，裝置繼承之前所擁有的LobiSDK帳號將會被使用。

> **NOTE**  
>若要將帳號繼承到不同裝置上，必須要有ExID建立LobiSDK帳號。

以下為繼承遊戲帳號時的安裝範例。

```csharp

// 繼承遊戲帳號的處理
將持久層的繼承帳號標記設為 true

...

void LobiSignup() {
	if (LobiCore.IsSignedIn() == false || 持久層的繼承帳號標記 == true) {
		// 若沒有帳號，或是需要重新建立時
		LobiCoreAPIBridge.SignupWithBaseName(name, “SignupWithBaseNameCallback”, ...);
	}
}

void SignupWithBaseNameCallback(string message) {
	// message 為 JSON 中的 { “status_code" : "0", … } 。
	// 若 status_code 為 0 ：成功；若為 0 以外：失敗
	if (/*若message的status_code為0*/) {
		將持久層的繼承帳號標記設為 false。
	}
}

```



