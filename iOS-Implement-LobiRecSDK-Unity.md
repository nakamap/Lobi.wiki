# Unity Lobi Rec SDK 導入手順書

- [LobiSDK v5.3.3以前をご利用の場合](./iOS-Implement-LobiRecSDK-Unity-5-2)  

![](images/modularize/rec-common14.png)  

- [Unity 導入準備](#1)
- [インストール手順 - iOS Unity](#2)
	- [Unity 5 での導入](#2.0.1)
	- [Unityプロジェクトへの追加](#2.1)
    - [プレハブの設置](#2.2)
	- [録画コードの実装](#2.3)
	- [プレイ動画シェア画面表示コードの実装](#2.4)
	- [動画一覧画面表示コードの実装](#2.5)
- [Xcodeプロジェクトの自動設定](#3)
- [LobiSDKの多言語化対応](#6)
- [よくある質問](#7)

----

- [他のフレームワークの実装・導入](#7)


## 事前にお読みください

- [Lobi Recでできる事](./About-LobiRecSDK)
- [Lobi SDK導入までのフロー](./iOS-Introduction-LobiSDK)  

<a name="1"></a>

## Unity 導入準備

LobiRecフレームワークではiOSアプリにゲーム実況録画機能を提供します。  

- 対応OS: iOS 5.1 またはそれ以降のバージョン  
- 対応アーキテクチャ: armv7, armv7s, arm64
- 対応API: OpenGL, Metal（Unity4.6.3以降、Unity5.0、Unity5.1）
- 事前に用意いただくファイル・情報
    - LobiCoreフレームワーク・バンドル (LobiSDK統合フレームワーク)
    - LobiRecフレームワーク・バンドル
    - Client ID

### 導入に必要な資材 

- LobiRec.framework  
- LobiRec.bundle  
- LobiCore.framework
- LobiCore.bundle
- Client ID

Lobi SDKを利用するには、クライアントIDを用意する必要があります。  
クライアントIDは[開発者向けページ](http://developer.lobi.co)にて取得することができます。  
詳しくは[Lobi SDK導入までのフロー](./iOS-Introduction-LobiSDK)を参照してください。  

<a name="2"></a>

## インストール手順 - iOS Unity

<a name="2.0.1"></a>
### Unity 5 での導入
Unity 5での導入に関しては、[LobiSDK Unity5](https://github.com/kayac/Lobi/wiki/LobiSDK-Unity5)も合わせてご参照下さい。

### Unitypackageの構成

- Lobi.unitypackage  

LobiSDKとUnityプログラムとの連携を行うためのファイルが格納されたUnityパッケージです。  
全てのフレームワークはLobiCoreに依存するため、LobiCore*を含めてください。  

（例）LobiRecフレームワークを利用する場合に必要なコード  

```
- Plugins/iOS/LobiCoreCommon.h
- Plugins/iOS/LobiCoreAPICommon.h
- Plugins/iOS/LobiCoreAPICommon.m
- Plugins/iOS/LobiCoreBridge.h
- Plugins/iOS/LobiCoreBridge.m
- Plugins/iOS/LobiCoreAPIBridge.m
- Plugins/iOS/LobiRecBridge.h
- Plugins/iOS/LobiRecBridge.m
- Plugins/iOS/LobiUnityAppContoroller.m
- Scripts/LobiCoreBridge.cs
- Scripts/LobiCoreAPIBridge.cs
- Scripts/LobiRecBridge.cs
- Scripts/LobiRecAPIBridge.cs
- Scripts/LobiRec.cs
- Scripts/LobiRec.prefab
- Scripts/LobiRecCamera.cs
```

<a name="2.1"></a>

### Unityプロジェクトへの追加

通常のUnityパッケージと同様に`Assets->Import Package->Custom Package...`から`Lobi.unitypackage`を選択し、インポートしてください。  

<a name="2.2"></a>

### プレハブの設置

`Assets/LobiSDK/Scripts/LobiRec.prefab`をゲームの一番始めのシーンに配置してください。  

録画機能を操作するサンプルのGUIも用意してあります。
`LobiRecScene/LobiRecScene.cs`をメインカメラなどにアタッチしてください。

<a name="2.3"></a>


### 録画コードの実装

録画を開始及び停止したい箇所に以下のコードを記述してください。  

```csharp

using Kayac.Lobi.SDK;
...

public class RecWrapper : object {

    void StartRecoding() {
        LobiRecBridge.SetMicEnable(true);             // 実況用にマイクを有効にする
        LobiRecBridge.SetMicVolume(1.0f);          // マイクの入力音量を指定する
        LobiRecBridge.SetGameSoundVolume(0.2f);    // ゲームの入力音量を指定する
    
        LobiRecBridge.SetLiveWipeStatus(LobiRecBridge.LiveWipeStatus.InCamera);    // 実況用にカメラを有効にする
        LobiRecBridge.SetWipePositionX(100.0f);                                    // 端末左端からの位置を指定する(non-retina)
        LobiRecBridge.SetWipePositionY(100.0f);                                    // 端末上端からの位置を指定する(non-retina)
        LobiRecBridge.SetWipeSquareSize(100.0f);                                   // ワイプのサイズを指定する(non-retina)
    
        LobiRecBridge.SetCapturePerFrame(2);    // 何フレームに一度録画するか指定する。

        LobiRecBridge.StartCapturing();         // 録画を開始する
    }

    void StopRecoding() {
        LobiRecBridge.StopCapturing();          // 録画を停止する
    }
}

```

<a name="2.4"></a>

### プレイ動画シェア画面表示コードの実装

```csharp

using Kayac.Lobi.SDK;
...

public class RecWrapper : object {

    void PresentLobiPost(){
        LobiRecBridge.PresentLobiPost(
            "sample title",          // 動画タイトルを設定します。
            "sample description",    // 動画詳細を設定します。
            123,                     // ゲームで獲得した得点等を設定します。
            "Category"               // 得点に紐づくカテゴリを設定します。
        );
    }
}

```

> **NOTE**  
> カテゴリの詳細は[開発者ページ](http://developer.lobi.co)をご確認ください。

<a name="2.5"></a>

### 動画一覧画面表示コードの実装

```csharp

using Kayac.Lobi.SDK;
...

public class RecWrapper : object {

    void PresentLobiPlay(){
        LobiRecBridge.PresentLobiPlay();
    }
}

```

<a name="3"></a>

### Xcodeプロジェクトの自動設定
Unityメニューの [Edit]-[Lobi Settings] を選択すると、Inspector に Lobi設定画面が表示されます。

![](images/modularize/unity-inspector.png)

「1) cliendID、accountBaseName」を入力し、「2) [iOS enabled]」
のチェックをオンにしてXcodeプロジェクトを出力すると、LobiSDK v5.3.3以前のバージョンで必要だった手順の「Xcodeプロジェクトへの追加」〜「プログラムの実装 - Lobi SDK初期化処理」の設定が自動で実行されます。

ただし、「LobiRecフレームワークの追加」の自動実行には、事前に Unity プロジェクトの"Assets/Plugins/Lobi/iOS"へ必要な bundle ファイルと framework ファイルをインポートする必要があります。

| SDK | 必要なファイル |
|:-----------|:------------|
| 全て | LobiCore.framework、LobiCore.bundle |
| REC | LobiRec.framework、LobiRec.bundle |
| ランキング | LobiRanking.framework、LobiRanking.bundle |

- `clientID` (必須)  
開発者向けページ([http://developer.lobi.co](http://developer.lobi.co))から取得したIDを指定してください。

- `accountBaseName` (必須)  
LobiSDKにサインアップする際のデフォルトのユーザー名となります。  
ユーザー名が重複している場合には自動的に異なるユーザー名に変更されます。  
例えば、`accountBaseName`を"勇者"とした場合、ユーザー名は"勇者1", "勇者2", "勇者3" ...となります。  
製作アプリにアカウントの概念が存在する場合、そのアカウント名を`accountBaseName`とすることを推奨します。  
アカウントの概念が存在しない場合には固定値を入れることも可能です。 
連番部分を含めて1〜20文字になるような文字列を設定してください。

> **NOTE**  
> Lobi.unitypackage ファイルをインポートするときに、使用しない SDK のファイルをインポートすると、Xcode プロジェクトのビルド時にエラーが発生する可能性があります。もしインポートした場合は Unity プロジェクトから削除してください。
>
| 使用しない SDK | 削除するファイル |
|:-----------|:------------|
| REC | ファイル名に"LobiRec"が含まれるファイル |
| ランキング | ファイル名に"LobiRanking"が含まれるファイル |

> **NOTE**  
> アプリ内で `main.mm` の `AppControllerClassName` の値を書換えている場合、Lobi の初期化処理などが実行されないため、Lobi の機能を利用することができません。その場合は、Xcode プロジェクトの `Libraries/LobiUnityAppController.mm` 内の処理を適切な位置へ手動で追加してください。
> 
>

<a name="3.1"></a>

### テストボタンの表示

Lobi設定画面の「3) [Enable test buttons]」のチェックをオンにし、シーンに"Assets/LobiSDK/Scripts/LobiTestButton"プレハブを配置した状態でXcodeプロジェクトを出力すると、ゲーム画面にLobiテスト用のボタンが表示されます。

![](images/modularize/unity-test.png)

<a name="6"></a>

## LobiSDKの多言語化対応

LobiSDKは現在、日本語と英語の表記に対応しています。
日本語のみを対象としているゲーム内のLobiSDKにおいて英語しか表示されないといった場合には、導入されるプロジェクト自体のデフォルト言語を変更する必要があります。

下図のようにTARGETのInfoタブより、`Localization native development region`の値を`Japan`に設定し、`Localizations`の値を`Japanese`に変更することで対応可能です。

デフォルトの言語を変更しても日本語のLobiSDKが表示されない場合は、プロジェクトに`InfoPlist.strings`を追加します。

![](images/chat/infoplist_string01.png)

Xcode右のユーティリティを開き、`InfoPlist.strings`のローカライズを行います。

![](images/chat/infoplist_string02.png)

追加したInfoPlist.stringsが言語ごとに作成されます。

![](images/chat/infoplist_string03.png)

<a name="7"></a>

## よくある質問
- [よくある質問](./LobiSDK-FAQ)  

----

<a name="8"></a>

## 他のフレームワークの実装・導入

- [Lobi ランキングの実装・導入(iOS)](./iOS-Implement-LobiRankingSDK-Unity)  
