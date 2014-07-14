# LobiChat（旧NakamapSDK）の実装・導入方法(Android / Unity)
      
## 事前にお読みください
- [Android Lobi SDK導入までのフロー](./Android-Introduction-LobiSDK)
- [Unityを使ったAndroidアプリへのLobi SDK組み込み手順](./Android-Implement-Unity-SDK)

<a name="1"></a>

##  LobiChatの概要

LobiChatはiOS/Androidアプリにグループチャットを組み込むためのSDKです。
LobiChatを利用すればアプリのユーザー同士のコミュニケーション機能を簡単に追加することができます。
具体的な利用例としては、以下のものが挙げられます。

- チームメンバー用のチャットなど、特定のユーザーのみが参加できるチャットの提供
- 初心者用質問チャットや情報交換チャットなど、全ユーザーが参加できるチャットの提供

#### LobiChat

LobiChatクラスは以下の機能を提供します。

- チャットグループ一覧の表示（プライベートグループ・公開グループ）
- チャットグループの作成
- チャットグループを指定してチャット画面の表示

LobiChatクラスによって表示するViewControllerの内部はLobiアプリ本体の提供するチャットシステムを利用しています。

![](images/chat/chat_activity.png)

<a name="4"></a>

## プログラムの実装 - チャットグループ一覧を表示する。

- [チャットグループ一覧画面表示](#4.1)
- [処理の確認](#4.2)

<a name="4.1"></a>

### チャットグループ一覧画面表示

Lobiのチャットグループ一覧画面（公開グループ一覧・プライベートグループ一覧）を表示するためには`LobiChatBridge.PresentGroupListWithGroupListType`を使います。`GroupListType`には公開グループ一覧（Public）とプライベートグループ一覧（Private）の指定が可能です。

チャットグループ一覧を表示するための任意のボタンを設置し、例に示すように`PresentGroupListWithGroupListType`を実装してください。

```csharp

// 公開グループ一覧の表示
LobiChatBridge.PresentGroupListWithGroupListType(GroupListType.Public);

// プライベートグループ一覧の表示
LobiChatBridge.PresentGroupListWithGroupListType(GroupListType.Private);

```

<a name="4.3"></a>

### 処理の確認
次のことが正しく実行されることを確認してください。 

- 任意に配置したチャットグループ一覧表示用のボタンをタップするとチャットグループ一覧を表示すること。
- グループ一覧（公開グループ一覧・プライベートグループ一覧）が指定した通りに表示すること。
- 初回起動時にグループ一覧上に利用規約に同意する画面が表示されていること。　


<a name="5"></a>

## プログラムの実装 - チャットグループ作成して表示する。

- [グループの作成](#5.1)
- [処理の確認](#5.2)


<a name="5.1"></a>

### グループの作成

任意の名前（重複は不可）を設定してチャットグループを作成することができます。
`CreateGroupWithGroupExId`メソッドは`GroupExID`と`グループ名`を指定してプライベートグループを作成し、作成したViewControllerを表示します

※ `GroupExID`と`グループ名`は導入いただいているゲームの独自のものになります。以下の例のように実装します。


```csharp
LobiChatBridge.CreateGroupWithGroupExId(GAME_OBJECT_NAME, CALLBACK_METHOD_NAME, GROUPEXID, GROUPNAME);
```

- GAME_OBJECT_NAME  
  コールバック関数が定義されているゲームオブジェクトの名前です。  

- CALLBACK_METHOD_NAME  
  コールバック関数の名前です。  

- GROUPEXID  
  指定されたGROUPEXIDが既に存在している場合、グループIDで指定されたチャットグループを返します。  
  指定されたGROUPEXIDが存在しなければ、指定されているグループ名を元にチャットグループを作成します。  

- GROUPNAME  
  作成されるグループ名です。  

> **NOTE**  
> 既にアカウントが作成されている場合は新規アカウントが作成されません。  

```csharp
if (GUI.Button(new Rect(0, 0, 200, 50), "CreateGroupWithGroupExId"))
{
    LobiChatBridge.CreateGroupWithGroupExId(name, "CreateGroupWithGroupExIdCallback", "lobichatsdksampleID", "LobiChatSDKsampleName");
}

// LobiChatBridge.CreateGroupWithGroupExId 処理終了後呼び出されるコールバック関数です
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

### 処理の確認
次のことが正しく実行されることを確認してください。 

- 任意に配置したチャットグループ作成用のボタンをタップするとチャットグループを作成すること。
- 作成したチャットグループを表示すること。
- 初回起動時にグループ一覧上に利用規約に同意する画面が表示されていること。　

<a name="6"></a>

<a name="4.1"></a>

### アカウントの作成

アカウントを API を用いて作成する場合は以下のコードを使用してください。

```csharp
LobiCoreAPIBridge.SignupWithBaseName(GAME_OBJECT_NAME, CALLBACK_METHOD_NAME, ID, ACCOUNT_BASE_NAME);
```

- GAME_OBJECT_NAME  
  コールバック関数が定義されているゲームオブジェクトの名前です。  

- CALLBACK_METHOD_NAME  
  コールバック関数の名前です。  

- ID  
  コールバック関数のパラメータに含まれる ID です。複数の呼び出しを同時に行う際など、呼び出し元の判別が必要な場合に使用してください。  

- ACCOUNT_BASE_NAME  
  作成されるユーザ名です。  

> **NOTE**  
> 既にアカウントが作成されている場合は新規アカウントが作成されません。  

```csharp
if (GUI.Button(new Rect(0, 0, 200, 50), "Signup"))
{
    LobiCoreAPIBridge.SignupWithBaseName(name, "SignupWithBaseNameCallback", "id", "Nya-");
}

// LobiCoreAPIBridge.SignupWithBaseName 処理終了後呼び出されるコールバック関数です
// 成功時
// message = {"id" : "id_hogehoge", status_code : "0", "result" : {"success" : "1"}}
// 失敗時
// message = {"id" : "id_hogehoge", status_code : "0" 以外, error : "error message"}
// もしくは
// message = {"id" : "id_hogehoge", "error" : "1"}
void SignupWithBaseNameCallback(string message){
    Debug.Log(message);
    // ...
}
```

LobiAPIの詳細な利用方法は、こちらの[ドキュメント](http://kayac.github.io/Lobi/iOS/LobiSDK/LobiReference/Classes/LobiAPI.html)を参照してください。

<a name="7"></a>

## チャットからアプリを開いてメッセージをアプリ側に受け渡す
**※この機能を利用するためには[こちら](https://developer.lobi.co/myapps)からアプリの設定を変更する必要があります。**  
SDKメニューバーより→[アプリ一覧]→[対象となるアプリ]→[基本情報を編集]→[リンク機能]
リンク機能を有効にしてください。

![](images/chat/activate_link.png)

チャットに「#<文字列>」を含めることで、アプリ側にその文字列を受け渡すことができます。
アプリ側は文字列を受け取るためにAppDelegateに以下のような実装が必要となります。

```objectivec
- (BOOL)application:(UIApplication *)application
            openURL:(NSURL *)url
  sourceApplication:(NSString *)sourceApplication
         annotation:(id)annotation
{
    if ([LobiCore handleOpenURL:url])
    {
        if ([LobiChat appFromURL:url])
        {
            NSLog(@"%@",[LobiChat appFromURL:url]);
            
            //受け取ったメッセージを処理するコードをここに記述する
            
            return YES;
        }
    }
    return NO;    
}
```

![](images/chat/openApp.png)

<a name="8"></a>

## Lobiのアカウントが既に存在しているかを取得する

Lobiのアカウントが既に存在しているかどうかは`LobiCoreBridge.IsReady()`から取得することができます。
状態に応じた処理を行うには以下のように分岐させます。

```csharp
if (LobiCoreBridge.IsReady()) {    
	// Lobiのアカウントが既に存在している場合の処理
} else {
    // Lobiのアカウントが存在していない場合の処理
}
```
