# 問與答



- [ExID是什麼？](#1)

- [排行榜的正確統計期間](#1.1)

- [欲將拍好的影片分享到NicoNico動畫上](#1.2)

- [下載的SDK檔案裡沒有Chat SDK](#1.3)


iOS

- [組建Xcode專案時，會出現「'Lobi○○.h' file not found」的錯誤訊息](#2)
- [啟動應用程式時，會出現「uncaught exception 'NSInvalidArgumentException', reason: '-[NSURL initFileURLWithPath:]: nil string parameter'」的錯誤訊息](#2.1)
- [叫出Lobi SDK的API時，會出現「Terminating app due to uncaught exception 'NSInvalidArgumentException', reason: '-[__NSPlaceholderDictionary initWithObjects:forKeys:count:]: attempt to insert nil object from objects[3]'」的錯誤訊息](#3)
- [欲使用Lobi SDK功能時，卻出現「unrecognized selector sent to class XXX」的錯誤訊息](#4)
- [於Unity使用Xcode專案的自動設定來組建時，會出現「error: couldn't parse contents of '/xxx/Info.plist': The data couldn’t be read because it isn’t in the correct format.」的錯誤訊息](#5)
- [使用BuildPipeline.BuildPlayer()，且於Unity使用Xcode專案的自動設定來組建時，會出現「UriFormatException」的錯誤訊息](#6)
- [如何縮減Unity的iOS應用程式的檔案大小](#7)
- [當使用Cocos2d以及Cocos2d-x於背景撥放音樂時，如何使該功能優先](#8)
- [使用Unity4.6.2p2以上版本無法進行iOS的錄影](#9)

<a name="1"></a>
## Q. ExID是什麼？
#### A. 請參照下列網頁。
關於ExID  
[https://github.com/nakamap/docs/wiki/ExID](https://github.com/nakamap/docs/wiki/ExID-TW)  

<a name="1.1"></a>
## Q. 排行榜的正確統計期間
#### A. 分別如以下所示。
 - 本日（0:00 ～ 23:59）
 - 本週（週一 0:00 ～ 週日 23:59）
 - 上週（上週週一 0:00 ～ 上週週日 23:59）

<a name="1.2"></a>
## Q. 欲將拍好的影片分享到NicoNico動畫上
#### A. 需申請使用NicoNico OAuth系統的Client ID。

##### 1. 自[NicoNico智慧型手機SDK的導覽](http://info.nicovideo.jp/sdk/)網頁，

- 選擇建立NicoNico OAuth系統的Client ID。
- 填入所有必填項目，申請建立Client ID。
- 註冊申請完畢的通知訊息將寄到您於表單中填入的電子郵件地址，還會另外再收到用戶資訊。
- 確認用戶資訊上記載著以下ID。
	- NicoNico OAuth系統的Client ID
	- NicoNico OAuth系統的Client secret

##### 2. 自[註冊應用程式一覧](https://developer.lobi.co/ja/apps)頁面，

- 選擇要使用上傳至NicoNico動畫的功能的應用程式。
- 選擇Rec功能、Rec基本設定。
- 於「NicoNico動畫上傳功能的相關資訊」裡填入下列ID。
	- NicoNico OAuth系統的Client ID
	- NicoNico OAuth系統的Client secret

##### 3. 於LobiRecSDK的導入應用程式中，確認從動畫上傳的頁面上，可以看到「上傳至NicoNico動畫」的按鈕。


<a name="1.3"></a>
## Q. 下載的SDK檔案裡沒有Chat SDK
#### A. Chat SDK在服務移轉後，重生為「遊戲內嵌聊天服務」。
- Chat SDK在服務移轉後，重生為「遊戲內嵌聊天服務」。關於本服務之詳細介紹，請點選下列網址洽詢。
- 此外，過去的社群功能也轉移為官方認證社群服務。關於本服務之詳細介紹，請點選下列網址洽詢。

[聯絡我們](https://developer.lobi.co/ja/help/chat)

<a name="2"></a>
## Q. 組建Xcode專案時，會出現「'Lobi○○.h' file not found」的錯誤訊息
#### A. 有可能是支援您所安裝的Lobi SDK的框架檔案，沒有新增至Xcode專案

請將各SDK執行所須的檔案新增至Xcode專案。

| SDK | 必要的檔案 |
|:-----------|:------------|
| 全部 | LobiCore.framework、LobiCore.bundle |
| REC | LobiRec.framework、LobiRec.bundle |
| 排行榜 | LobiRanking.framework、LobiRanking.bundle |

於Unity使用Xcode專案的自動設定時，需將必要的組合檔案和框架檔案匯入至Unity專案的"Assets/Plugins/Lobi/iOS"。
若有不使用的SDK，請將相關檔案從Unity專案中刪除。
若匯入後檔案依然沒有新增到所輸出的Xcode專案裡，屆時請直接將檔案新增至Xcode專案。

| 不使用的SDK | 刪除的檔案 |
|:-----------|:------------|
| REC | 檔名中含有"LobiRec"的檔案 |
| 排行榜 | 檔名中含有"LobiRanking"的檔案 |

若要使用BuildPipeline.BuildPlayer()來組建Unity專案，請指定絕對路徑給第2參數。

正確的例子：

```objectivec
 BuildPipeline.BuildPlayer(scenes, "/Users/hoge/fuga/iOS", BuildTarget.iPhone, BuildOptions.None);
```

不當的例子（Xcode專案設定失敗）：

```objectivec
 BuildPipeline.BuildPlayer(scenes, "iOS", BuildTarget.iPhone, BuildOptions.None);
```

<a name="2.1"></a>
## Q. 啟動應用程式時，會出現「uncaught exception 'NSInvalidArgumentException', reason: '-[NSURL initFileURLWithPath:]: nil string parameter'」的錯誤訊息
#### A. 有可能是必要的組合檔案沒有被設定在Xcode專案上
請將各Lobi SDK的組合檔案新增至Xcode專案，並且將組合檔案新增至Copy Bundle Resources中。

<a name="3"></a>
## Q. 叫出Lobi SDK的API時，會出現「Terminating app due to uncaught exception 'NSInvalidArgumentException', reason: '-[__NSPlaceholderDictionary initWithObjects:forKeys:count:]: attempt to insert nil object from objects[3]'」的錯誤訊息
#### A. 有可能是Lobi SDK初始化時給的參數不正確
使用以下的Lobi SDK初始化函式來指定nil給accountBaseName，將會出現錯誤訊息。請務必指定字串（不可為空字串）給accountBaseName。

```objectivec
 (void)setupClientId:(NSString *)clientId accountBaseName:(NSString *)accountBaseName
```

<a name="4"></a>
## Q. 欲使用Lobi SDK功能時，卻出現「unrecognized selector sent to class XXX」的錯誤訊息
#### A. 可能是Lobi SDK沒有安裝正確，或是Lobi SDK出現毀損
請暫時將Lobi SDK從專案中移除，並於[SDK的發佈頁面](https://github.com/kayac/Lobi)再次取得Lobi SDK後新增至專案中。

<a name="5"></a>
## Q. 於Unity使用Xcode專案的自動設定來組建時，會出現「error: couldn't parse contents of '/xxx/Info.plist': The data couldn’t be read because it isn’t in the correct format.」的錯誤訊息
#### A. 當Unity的「PlayerSettings」項目中，Default Orientation被設定為Auto Rotation的時候，有可能會出現此現象。請參照下面網頁。
[http://forum.unity3d.com/threads/facebook-sdk-build-couldnt-parse-contents.212169/](http://forum.unity3d.com/threads/facebook-sdk-build-couldnt-parse-contents.212169/)

<a name="6"></a>
## Q. 使用BuildPipeline.BuildPlayer()，且於Unity使用Xcode專案的自動設定來組建時，會出現「UriFormatException」的錯誤訊息
#### A. 請指定絕對路徑給BuildPipeline.BuildPlayer()的第2參數。

正確的例子：

```objectivec
 BuildPipeline.BuildPlayer(scenes, "/Users/hoge/fuga/iOS", BuildTarget.iPhone, BuildOptions.None);
```

不當的例子（Xcode專案設定失敗）：

```objectivec
 BuildPipeline.BuildPlayer(scenes, "iOS", BuildTarget.iPhone, BuildOptions.None);
```


<a name="7"></a>
## Q. 如何縮減Unity的iOS應用程式的檔案大小
#### A. 不將組合檔案匯入至Unity專案，即可縮減檔案大小。
 Lobi SDK 5.3.4以上版本，於導入頁面的 [自動設定Xcode專案] 項目中，有介紹如何將組合檔案匯入至Unity專案，來自動進行Xcode專案設定的步驟。

然而，一旦將組合檔案匯入至Unity專案，組合檔案裡便會隨之產生影像紋理，造成應用程式的檔案大小增加（約0.1MB）。若要避免這種情況發生，可以將組合檔案以手動方式新增至Xcode專案，而非匯入至Unity專案裡。

<a name="8"></a>
## Q. 當使用Cocos2d以及Cocos2d-x於背景撥放音樂時，如何使該功能優先
#### A. 請新增下列程式碼。

```objective-c
//Lobi初始化前，將AudioSession的類別(category)更改為`AVAudioSessionCategoryAmbient`。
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
// 麥克風開啟時，強制變更模式使遊戲BGM得以播放，
// 之後再更新回到一般模式。
if([LobiRec sharedInstance].micEnable){
    [[CDAudioManager sharedManager] setMode:kAMM_FxPlusMusic];
    [[CDAudioManager sharedManager] setMode:kAMM_FxPlusMusicIfNoOtherAudio];
}
[LobiRec startCapturing];

```

音訊的狀態、裝置撥放的聲音以及錄製的聲音

| 背景音訊                   | 麥克風 | 裝置播放的聲音                        | 錄製的聲音                    |
| -------------------------: | -----: | ------------------------------------- | ----------------------------- |
|                       關閉 |   關閉 | 遊戲BGM + 遊戲SE                      | 遊戲BGM + 遊戲SE              |
|                       關閉 |   開啟 | 遊戲BGM + 遊戲SE                      | 遊戲BGM + 遊戲SE + 麥克風     |
|                       開啟 |   關閉 | 背景音訊 + 遊戲SE                     | 遊戲SE                        |
|                       開啟 |   開啟 | 遊戲BGM + 遊戲SE                      | 遊戲BGM + 遊戲SE + 麥克風     |

> **NOTE**  
> 背景音訊與麥克風皆為開啟的狀態下，請如上表所示，更改模式使遊戲BGM得以播放。
> 之後，必須播放遊戲BGM。


<a name="9"></a>
## Q. 使用Unity4.6.2p2以上版本無法進行iOS的錄影
#### A. 目前不支援Metal。
請於Unity專案的`[PlayerSettings]-[Other Settings]-[Configuration]-[Graphics API]`項目，選擇OpenGL。