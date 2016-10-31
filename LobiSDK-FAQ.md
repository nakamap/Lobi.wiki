# よくある質問



- [ExID とはなんですか？](#1)

- [ランキングの正確な集計期間を教えてください](#1.1)

- [撮影した動画の、ニコニコ動画へのシェアを有効にしたい](#1.2)

- [ダウンロードしたSDKファイルにチャットSDKが含まれていません](#1.3)

- [動画の撮影時間の上限を教えてください](#1.4)

iOS

- [Xcode プロジェクトをビルドすると「'Lobi○○.h' file not found」エラーが発生します](#2)
- [アプリを起動すると「uncaught exception 'NSInvalidArgumentException', reason: '-[NSURL initFileURLWithPath:]: nil string parameter'」エラーが発生します](#2.1)
- [Lobi SDK の API を呼び出すと「Terminating app due to uncaught exception 'NSInvalidArgumentException', reason: '-[__NSPlaceholderDictionary initWithObjects:forKeys:count:]: attempt to insert nil object from objects[3]'」エラーが発生します](#3)
- [Lobi SDK の機能を使おうとすると「unrecognized selector sent to class XXX」エラーが発生します](#4)
- [Unity で Xcode プロジェクトの自動設定を利用してビルドすると、「error: couldn't parse contents of '/xxx/Info.plist': The data couldn’t be read because it isn’t in the correct format.」エラーが発生します](#5)
- [BuildPipeline.BuildPlayer() を使い、Unity で Xcode プロジェクトの自動設定を利用してビルドすると、「UriFormatException」エラーが発生します](#6)
- [Unity の iOS アプリのファイルサイズを減らしたい](#7)
- [Cocos2d 及び Cocos2d-x でバックグラウンドで音楽を再生中は、そちらを優先したい](#8)
- [録画中画面が真っ暗になる。 （又は） 一部のカメラしか録画されない](#9)

<a name="1"></a>
## Q. ExID とはなんですか？
#### A. 下記ページをご参照ください
ExIDについて  
[https://github.com/nakamap/docs/wiki/ExID](https://github.com/nakamap/docs/wiki/ExID)  

<a name="1.1"></a>
## Q. ランキングの正確な集計期間を教えてください
#### A. それぞれ、以下のとおりです。
 - 今日（0:00 ～ 23:59）
 - 今週（月曜日 0:00 ～ 日曜日 23:59）
 - 先週（先週の月曜日 0:00 ～ 先週の日曜日 23:59）

<a name="1.2"></a>
## Q. 撮影した動画の、ニコニコ動画へのシェアを有効にしたい
#### A. ニコニコOAuthシステム クライアントIDの利用申請が必要です。

##### 1. [ニコニコスマホSDKのご案内](http://info.nicovideo.jp/sdk/)より、

- ニコニコOAuthシステム クライアントIDの作成を選択します。
- 必要項目を全て記入し、クライアントID作成申請を行います。
- フォームに入力したメールドレス宛に登録申請完了通知が届き、別途、クライアント情報が送付されます。
- クライアント情報より下記IDが記されていることを確認します。
	- ニコニコOAuthシステムのクライアントID
	- ニコニコOAuthシステムのクライアントシークレット

##### 2. [登録アプリ一覧](https://developer.lobi.co/ja/apps)画面より、

- ニコニコ動画へアップロード機能を利用するアプリを選択します。
- Rec機能、Rec基本設定を選択します。
- 「ニコニコ動画投稿機能に関する情報」に下記IDを入力してください。
	- ニコニコOAuthシステムのクライアントID
	- ニコニコOAuthシステムのクライアントシークレット

##### 3. LobiRecSDK導入アプリ、「動画投稿画面よりニコニコ動画へ投稿するボタンが表示されていることを確認します。


<a name="1.3"></a>
## Q. ダウンロードしたSDKファイルにチャットSDKが含まれていません
#### A. チャットSDKは、サービス移行をしてインゲームチャットとして生まれ変わりました。
- チャットSDKはサービス移行をしてインゲームチャットとして生まれ変わりました。インゲームチャットについての詳細は以下のリンクよりお問い合わせください
- また従来のコミュニティ機能につきましても公認コミュニティとしてサービス移行いたしました。公認コミュニティについての詳細は以下のリンクよりお問い合わせください。

[お問い合わせ](https://developer.lobi.co/ja/help/chat)

<a name="1.4"></a>
## Q. 動画の撮影時間の上限を教えてください
#### A. 撮影時間の上限はありません。ただし、端末の空き容量が200MB未満になると録画が停止します。

<a name="2"></a>
## Q. Xcode プロジェクトをビルドすると「'Lobi○○.h' file not found」エラーが発生します
#### A1. 組み込んだ Lobi SDK に対応する framework ファイルが Xcode プロジェクトに追加されていない可能性があります

Xcode プロジェクトに、各 SDK の動作に必要なファイルを追加してください。

| SDK | 必要なファイル |
|:-----------|:------------|
| 全て | LobiCore.framework、LobiCore.bundle |
| REC | LobiRec.framework、LobiRec.bundle |
| ランキング | LobiRanking.framework、LobiRanking.bundle |

Unity で Xcode プロジェクトの自動設定を利用する場合は、 Unity プロジェクトの"Assets/Plugins/Lobi/iOS"へ必要な bundle ファイルと framework ファイルをインポートする必要があります。
もし使用しない SDK がある場合は、Unity プロジェクトから関連ファイルを削除してください。
インポート後にも出力した Xcode プロジェクトにファイルが追加されない場合は、Xcode プロジェクトに直接ファイルを追加してください。

| 使用しない SDK | 削除するファイル |
|:-----------|:------------|
| REC | ファイル名に"LobiRec"が含まれるファイル |
| ランキング | ファイル名に"LobiRanking"が含まれるファイル |

BuildPipeline.BuildPlayer() を使って Unity プロジェクトをビルドする場合、第 2 引数には絶対パスを指定してください。

良い例：

```objectivec
 BuildPipeline.BuildPlayer(scenes, "/Users/hoge/fuga/iOS", BuildTarget.iPhone, BuildOptions.None);
```

悪い例（Xcode プロジェクト設定に失敗します）：

```objectivec
 BuildPipeline.BuildPlayer(scenes, "iOS", BuildTarget.iPhone, BuildOptions.None);
```

#### A2. 組み込んだ Lobi SDK の framework ファイルが破損している可能性があります

Xcode 上で `LobiCore.framework` ファイル内の `LobiCore.h` ファイルは参照可能でしょうか？

参照できない場合は、ファイルが破損している可能性があります。他の解凍アプリで SDK を解凍してみてください。（Windows でファイルを解凍すると framework ファイルが破損する可能性があります）

<a name="2.1"></a>
## Q. アプリを起動すると「uncaught exception 'NSInvalidArgumentException', reason: '-[NSURL initFileURLWithPath:]: nil string parameter'」エラーが発生します
#### A. 必要なbundleファイルがXcodeプロジェクトに設定されていない可能性があります
Xcode プロジェクトに各 Lobi SDK の bundle ファイルを追加してください。また、Copy Bundle Resources に bundle ファイルを追加してください。

Unity5.4以降の場合、デフォルトでは bundle ファイルが iOS のビルド対象に設定されておりません。Unity Editor の Inspector 上でbundle ファイルを iOS のビルド対象に設定してください。

<a name="3"></a>
## Q. Lobi SDK の API を呼び出すと「Terminating app due to uncaught exception 'NSInvalidArgumentException', reason: '-[__NSPlaceholderDictionary initWithObjects:forKeys:count:]: attempt to insert nil object from objects[3]'」エラーが発生します
#### A. Lobi SDK 初期化時のパラメーターが不正な可能性があります
以下の Lobi SDK 初期化メソッドで accountBaseName に nil を指定するとエラーが発生します。accountBaseName には必ず文字列（空文字は不可）を指定してください

```objectivec
 (void)setupClientId:(NSString *)clientId accountBaseName:(NSString *)accountBaseName
```

<a name="4"></a>
## Q. Lobi SDK の機能を使おうとすると「unrecognized selector sent to class XXX」エラーが発生します
#### A. Lobi SDK が正しく組み込まれていない、または Lobi SDK が壊れている可能性があります
一度プロジェクトから Lobi SDK を削除し、[SDK の配布ページ](https://github.com/kayac/Lobi) から Lobi SDK を再度取得してプロジェクトに追加してください。

<a name="5"></a>
## Q. Unity で Xcode プロジェクトの自動設定を利用してビルドすると、「error: couldn't parse contents of '/xxx/Info.plist': The data couldn’t be read because it isn’t in the correct format.」エラーが発生します
#### A. Unity の「PlayerSettings」で Default Orientation が Auto Rotation に設定されている場合、現象が発生する可能性があります。下記ページをご参照ください。
[http://forum.unity3d.com/threads/facebook-sdk-build-couldnt-parse-contents.212169/](http://forum.unity3d.com/threads/facebook-sdk-build-couldnt-parse-contents.212169/)

<a name="6"></a>
## Q. BuildPipeline.BuildPlayer() を使い、Unity で Xcode プロジェクトの自動設定を利用してビルドすると、「UriFormatException」エラーが発生します
#### A. BuildPipeline.BuildPlayer() の第 2 引数には絶対パスを指定してください。

良い例：

```objectivec
 BuildPipeline.BuildPlayer(scenes, "/Users/hoge/fuga/iOS", BuildTarget.iPhone, BuildOptions.None);
```

悪い例（Xcode プロジェクトの設定に失敗します）：

```objectivec
 BuildPipeline.BuildPlayer(scenes, "iOS", BuildTarget.iPhone, BuildOptions.None);
```


<a name="7"></a>
## Q. Unity の iOS アプリのファイルサイズを減らしたい
#### A. bundle ファイルを Unity プロジェクトにインポートしないことで、ファイルサイズを削減することが可能です
 Lobi SDK 5.3.4以降、導入ページの [Xcodeプロジェクトの自動設定] では、Unity プロジェクトに bundle ファイルをインポートすることで Xcode のプロジェクト設定を自動的に行う手順をご案内しています。

しかし、Unity プロジェクトに bundle ファイルをインポートすると、bundle ファイル内の画像のテクスチャが生成され、その分アプリサイズが増加してしまいます（約0.1MB）。bundle ファイルは Unity プロジェクトにインポートせず Xcode プロジェクトに手動で追加することで、この増加を防ぐことが可能です。

<a name="8"></a>
## Q. Cocos2d 及び Cocos2d-x でバックグラウンドで音楽を再生中は、そちらを優先したい
#### A. 下記のコードを追加してください。

```objective-c
// Lobi の初期化の前に AudioSession のカテゴリを `AVAudioSessionCategoryAmbient` に変更する。
NSError *error = nil;
[[AVAudioSession sharedInstance] setCategory:AVAudioSessionCategoryAmbient
                                       error:&error];
NSCAssert(error == nil,
          @"[[AVAudioSession sharedInstance] setCategory:AVAudioSessionCategoryAmbient error:&error] fail : %@",
          [error description]);

[LobiCore setupClientId:@"f92bd261db0bf4a1cf277fcee37d26d07d1e06ec"
        accountBaseName:@"kayac"];
```

```objective-c
// マイクが有効な場合は強制的にゲームBGMが鳴動するようにモードを変更し、
// 再度通常のモードへ更新する。
if([LobiRec sharedInstance].micEnable){
    [[CDAudioManager sharedManager] setMode:kAMM_FxPlusMusic];
    [[CDAudioManager sharedManager] setMode:kAMM_FxPlusMusicIfNoOtherAudio];
}
[LobiRec startCapturing];

```

オーディオの状態と端末から再生される音及び録画される音

| バックグラウンドオーディオ | マイク | 端末から再生される音                  | 録画される音                  |
| -------------------------: | -----: | ------------------------------------- | ----------------------------- |
|                       無効 |   無効 | ゲームBGM + ゲームSE                  | ゲームBGM + ゲームSE          |
|                       無効 |   有効 | ゲームBGM + ゲームSE                  | ゲームBGM + ゲームSE + マイク |
|                       有効 |   無効 | バックグラウンドオーディオ + ゲームSE | ゲームSE                      |
|                       有効 |   有効 | ゲームBGM + ゲームSE                  | ゲームBGM + ゲームSE + マイク |

> **NOTE**  
> バックグラウンドオーディオ有効かつマイク有効の場合は、上記に書かれているようにゲームBGMが鳴動するように
> モードを変更してください。その後、ゲームBGM再生させる必要があります。

<a name="9"></a>
## Q. 録画中画面が真っ暗になる。 （又は） 一部のカメラしか録画されない

#### A. Unityから Assets/LobiSDK/Scripts/LobiRecCamera.cs を録画したい全てのカメラにアタッチしてください。

> **NOTE**   
> 全ての Camera に LobiRecCamera.cs をアタッチする必要があります。   
> 通常は、シーンの開始時に LobiRec.cs の AutoRecord() メソッドで、シーン内のすべてのカメラに LobiRecCamera.cs がアタッチされます。   
> しかし、シーンの途中でカメラを追加した場合や、手動で1つのカメラだけにアタッチしている場合では、全てのカメラに LobiRecCamera.cs がアタッチされません。