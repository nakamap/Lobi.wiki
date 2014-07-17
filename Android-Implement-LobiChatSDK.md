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
[AndroidネイティブアプリへのLobi SDK組み込み手順](./Android-Implement-Native-SDK)を確認して下さい。

ライブラリプロジェクトとして、`LobiCore`・`LobiChat`をインポートして、
組み込み先のアプリでdependenciesに追加すれば、Chat SDKの機能にアクセスできます。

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


### presentGroupListWithGroupListType:メソッドの実装

Lobiのチャットグループ一覧画面（公開グループ一覧・プライベートグループ一覧）を表示するために`presentGroupListWithGroupListType:`を実装する必要があります。`GroupListType`には公開グループ一覧（LobiChatGroupListTypePublic）とプライベートグループ一覧（LobiChatGroupListTypePrivate）の指定が可能です。

チャットグループ一覧を表示するための任意のボタンを設置し、例に示すように`presentGroupListWithGroupListType:`を実装してください。

```objectivec
UIButton *button = [UIButton buttonWithType:UIButtonTypeRoundedRect];;
button.frame = CGRectMake(100,100,120,32);
[button setTitle:@"Open Chat Groups" forState:UIControlStateNormal];
[button addTarget:self
           action:@selector(presentPublicGroupList)
 forControlEvents:UIControlEventTouchUpInside];

[self.view addSubview:button];

```


```objectivec
- (void)presentPublicGroupList
{
    // 公開グループ一覧を開く
    [LobiChat presentGroupListWithGroupListType:LobiChatGroupListTypePublic];
}

- (void)presentPrivateGroupList
{
    // プライベートグループ一覧を開く
    [LobiChat presentGroupListWithGroupListType:LobiChatGroupListTypePrivate];
}
```

<a name="4.3"></a>

### 処理の確認
次のことが正しく実行されることを確認してください。 

- 任意に配置したチャットグループ一覧表示用のボタンをタップするとチャットグループ一覧を表示すること。
- グループ一覧（公開グループ一覧・プライベートグループ一覧）が指定した通りに表示すること。
- 初回起動時にグループ一覧上に利用規約に同意する画面が表示されていること。　



<a name="5"></a>

## プログラムの実装 - チャットグループ作成して表示する。

- [createGroupWithGroupExid:groupName:handler:メソッドの実装](#5.1)
- [presentChatViewController:メソッドの実装](#5.2)
- [処理の確認](#5.3)


<a name="5.1"></a>

### createGroupWithGroupExid:groupName:handler:メソッドの実装

任意の名前（重複は不可）を設定してチャットグループを作成することができます。
`createGroupWithGroupExid:groupName:handler:`メソッドは`GroupExID`と`グループ名`を指定してプライベートグループを作成し、作成したViewControllerをBlocksで返します。
※　指定されたGroupExIDが存在しなければ、指定されているグループ名を元にチャットグループを作成します。
※　指定されたGroupExIDが既に存在している場合、グループIDで指定されたチャットグループを返します。
`GroupExID`と`グループ名`は導入いただいているゲームの独自のものになります。以下の例のように実装します。

ExIDについて  
[https://github.com/nakamap/docs/wiki/ExID](https://github.com/nakamap/docs/wiki/ExID)  

<a name="5.2"></a>

### presentChatViewController:メソッドの実装

上記の`createGroupWithGroupExid:groupName:handler:`メソッドで作成されたViewControllerを表示するために、
`presentChatViewController:`メソッドを実装する必要があります。
以下の例のように実装します。

```objectivec
    [LobiChat createGroupWithGroupExid:@"lobichatsdksampleID"
                             groupName:@"LobiChatSDKsampleName"
                               handler:^(UIViewController *viewController) {
                                   if (!viewController) {
                                       // error
                                       return;
                                   }
                                   // 返ってきたViewControllerでチャットを開く
                                   [LobiChat presentChatViewController:viewController];
                               }];

```

<a name="5.3"></a>

### 処理の確認
次のことが正しく実行されることを確認してください。 

- 任意に配置したチャットグループ作成用のボタンをタップするとチャットグループを作成すること。
- 作成したチャットグループを表示すること。
- 初回起動時にグループ一覧上に利用規約に同意する画面が表示されていること。　

<a name="6"></a>

## ゲームで使われている名前でサインアップする

ゲーム側で決定した名前をつかってLobiのチャットにサインアップする方法です。
通常、サインアップの処理はチャット画面を開いた段階で自動的に行われるため、必要はありませんが、ユーザーがゲーム側で使っている名前で明示的にサインアップしたい場合は、以下のメソッドを使います。

```
[LobiAPI signupWithBaseName:@"massive" completion:^(LobiNetworkResponse *res) {
       if(res.error) {
       		return;
       }
       // サインアップに成功
    }];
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

Lobiのアカウントが既に存在しているかどうかは`[LobiCore isReady]`から取得することができます。
状態に応じた処理を行うには以下のように分岐させます。

```objectivec
if ([LobiCore isReady]) {    
	// Lobiのアカウントが既に存在している場合の処理
} else {
    // Lobiのアカウントが存在していない場合の処理
}
```
