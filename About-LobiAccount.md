LobiSDKアカウントの取り扱い、Lobiアプリのアカウントとの連携について説明します。

 - [LobiSDKのアカウント概要](#1)
 - [実装方法（Unity）](#2)
 	- [LobiSDKのアカウントを作成](#2.1)
 	- [LobiSDKのアカウントをLobiアプリのアカウントと連携](#2.2)
 - [注意事項](#3)
 
<a name="1"></a>
# LobiSDKのアカウント概要

LobiSDKのアカウントの作成方法には、大きく分けて以下の2種類があります。
 - 自動作成
 - ExIDを指定して作成
 
### 自動作成

LobiSDKの処理が呼び出されたとき（動画のアップロード、動画一覧画面表示など）に、LobiSDKのアカウントが自動作成されます。サインアップ処理（SignupWithBaseName）を明示的に呼ぶ必要はありません。ただし、このアカウント作成方法では端末間でアカウントを引き継ぐことはできません。

### ExIDを指定して作成

ExIDを指定してサインアップ処理（SignupWithBaseName）を呼び出すことで、アカウントを作成することができます。同じExIDでサインアップすることにより、端末間でアカウントを引き継ぐことが可能となります。詳細は下記ページをご参照下さい。

[Exidとゲームユーザーについて](https://github.com/nakamap/docs/wiki/sdk-account-transfer)

<a name="2"></a>
# 実装方法（Unity）

<a name="2.1"></a>
### LobiSDKのアカウントを作成

#### アカウントの作成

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

#### アカウントの作成確認

```csharp
bool LobiCoreBridge.IsSignedIn()
```

- LobiSDKアカウントが作成されている場合は true、未作成の場合は false

#### 実装例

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

<a name="2.2"></a>
### LobiSDKのアカウントをLobiアプリのアカウントと連携

#### Lobiアプリのアカウントと連携

```csharp
LobiCoreBridge.BindToLobiAccount();
```

> **NOTE**  
> 既にLobiSDKアカウントが作成されている状態でAPIを呼び出して下さい

#### Lobiアプリのアカウントと連携しているか確認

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

#### 実装例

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

<a name="3"></a>
# 注意事項

### ExIDを指定してLobiSDKアカウントを作成するときに、ExIDなしアカウントが自動作成されないようにする

前述したように、LobiSDKの処理が呼び出されたとき（動画のアップロード、動画一覧画面表示など）に、LobiSDKのアカウントが自動作成されます。ExIDを指定してLobiSDKアカウントを作成する場合は、必ずLobiSDKの処理を呼び出す前にサインアップを完了して下さい。

作成されたアカウントがExIDを指定して作成されたかどうかは下記APIで確認可能です。

```csharp
LobiCoreBridge.HasExIdUser()
```

ExIDなしで作成されたアカウントにExIDを割り当てることもできます。詳細は下記ページをご参照下さい。

[Exidとゲームユーザーについて](https://github.com/nakamap/docs/wiki/sdk-account-transfer)

### ゲームアカウントとLobiSDKアカウントが作成済みの端末に別のゲームアカウントを引き継ぐ場合

ゲームアカウントとLobiSDKアカウントが作成済みの端末に、別のゲームアカウントを引き継ぐ場合は、必ずLobiSDKのアカウントを再作成してください。
再作成しない場合、端末に保持されている引き継ぎ前のLobiSDKアカウントが利用されてしまいます。

> **NOTE**  
> 端末間でアカウントを引き継ぐ場合、LobiSDKアカウントの作成にはExIDが必要となります。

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



