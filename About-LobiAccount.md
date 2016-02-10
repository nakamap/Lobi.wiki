Lobiアカウントの取り扱いについて説明します。

具体的には、以下の処理について記載します。
 - LobiSDKのアカウントを作成
 - LobiSDKのアカウントをLobiアプリのアカウントと連携
 - 注意事項
 

# Unity

## LobiSDKのアカウントを作成

### アカウントの作成

```csharp
LobiCoreAPIBridge.SignupWithBaseName(GAME_OBJECT_NAME, CALLBACK_METHOD_NAME, ACCOUNT_BASE_NAME, ENCRYPTED_EXTERNAL_ID, ENCRYPT_IV);
```

- GAME_OBJECT_NAME  
	コールバック関数が定義されているゲームオブジェクトの名前です。  

- CALLBACK_METHOD_NAME  
	コールバック関数の名前です。    

- ACCOUNT_BASE_NAME  
	作成されるユーザ名です。 
	
- ENCRYPTED_EXTERNAL_ID  
	暗号化された external id です。
	
- ENCRYPT_IV  
	iv（暗号化時に得られる文字列）です。

> **NOTE**  
> 既にアカウントが作成されている場合は新規アカウントが作成されません。  

### アカウントの作成確認

```csharp
bool LobiCoreBridge.IsSignedIn()
```

- LobiSDKアカウントが作成されている場合は true、未作成の場合は false

### 実装例

LobiSDKアカウントが作成されているか確認し、作成されていない場合にサインアップする処理の実装例は以下のようになります。

```csharp
void LobiSignup() {
	if (LobiCore.IsSignedIn() == false) {
		// アカウントがない場合
		LobiCoreAPIBridge.SignupWithBaseName(name, “SignupWithBaseNameCallback”, ...);
	}
}

void SignupWithBaseNameCallback(string message) {
	// message は JSON で { “status_code" : "0", … } といったものになります。
	// status_code が 0 の場合：成功、0 以外の場合：失敗
	if (/*messageのstatus_codeが0だったら*/) {
		// LobiSDKアカウントの作成に成功したときの処理
	}
}
```

## LobiSDKのアカウントをLobiアプリのアカウントと連携

### Lobiアプリのアカウントと連携

```csharp
LobiCoreBridge.BindToLobiAccount();
```

> **NOTE**  
> 既にLobiSDKアカウントが作成されている状態でAPIを呼び出して下さい

### Lobiアプリのアカウントと連携しているか確認

```csharp
LobiCoreAPIBridge.IsBoundWithLobiAccount();
```

- 確認結果は、下記delegateに返ってきます。

```csharp
LobiEventReceiver.Instance.IsBoundWithLobiAccountAction = (bool b) => {
	if (b) {
		//連携済みの場合
	}
	else {
		// 未連携の場合
	}
};
```

### 実装例

LobiSDKアカウントがLobiアプリのアカウントと連携しているか確認し、連携されていない場合に連携する処理の実装例は以下のようになります。


```csharp
LobiEventReceiver.Instance.IsBoundWithLobiAccountAction = (bool b) => {
	if (b) {
		//連携済みの場合
	}
	else {
		// 未連携の場合
		LobiCoreBridge.BindToLobiAccount();
	}
};

...

LobiCoreAPIBridge.IsBoundWithLobiAccount();
```

## 注意事項

### ゲームアカウントとLobiSDKアカウントが作成済みの端末に別のゲームアカウントを引き継ぐ場合

ゲームアカウントとLobiSDKアカウントが作成済みの端末に、別のゲームアカウントを引き継ぐ場合は、必ずLobiSDKのアカウントを再作成してください。
再作成しない場合、端末に保持されている引き継ぎ前のLobiSDKアカウントが利用されてしまいます。

ゲームアカウントを引き継ぐときの実装例は以下のようになります。

```csharp

// ゲームアカウントを引き継ぐ処理
永続層の引き継ぎアカウントフラグ を true にする

...

void LobiSignup() {
	if (LobiCore.IsSignedIn() == false || 永続層の引き継ぎアカウントフラグ == true) {
		// アカウントがない場合または、再作成する必要がある場合
		LobiCoreAPIBridge.SignupWithBaseName(name, “SignupWithBaseNameCallback”, ...);
	}
}

void SignupWithBaseNameCallback(string message) {
	// messageはJSONで { “status_code" : "0", … } といったものになります。
	// status_code が 0 の場合：成功、0 以外の場合：失敗
	if (/*messageのstatus_codeが0だったら*/) {
		永続層の引き継ぎアカウントフラグ を false にする。
	}
}

```



