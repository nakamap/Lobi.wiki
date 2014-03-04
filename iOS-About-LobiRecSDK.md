- [Lobi Rec SDKでできる事](#1)  
- [Lobi Rec SDK 機能一覧](#2)  
- [Lobi Rec SDKのスペック](#3)  
- [ゲーム録画における留意事項](#4)  

＞次のドキュメントは[Lobi Rec SDK導入までのフロー](./iOS-Introduction-LobiRecSDK)です。  

<a name="1"></a>

# Lobi Rec SDKでできる事

<a href="http://www.youtube.com/watch?v=sii-JYsA-rk" target="_blank"><img src="http://img.youtube.com/vi/sii-JYsA-rk/0.jpg"></a>  
<a href="http://www.youtube.com/watch?v=sii-JYsA-rk" target="_blank">Lobi Rec SDKでできる事</a>

## ゲームの実況録画・SNSへシェア

- ゲームシステムは今のままで実況録画機能を導入することができます。  
- Twitter / Facebook / Lobi / Youtube / LINE にゲームリプレイ動画をシェアすることができます。  
- シェアされたリプレイ動画サイトにはアプリへのストアリンクが付けられます。  
<img src="./images/rec/feature-intro.png">


<a name="2"></a>

## Lobi Rec SDK 機能一覧

- [1. 実況録画機能](#2.1)  
- [2. シェア機能](#2.2)  
- [3. アフレコ・ゲームリプレイ動画編集機能](#2.3)  
- [4. ネタバレ防止機能](#2.4)  
- [5. リプレイ動画サイトの提供](#2.5)  

----

<a name="2.1"></a>

### 1. 実況録画機能
- スマホのフロントカメラをつかって実況しながらゲームプレイを録画することができます。  
<img src="./images/rec/face_screen.png">  

- カメラを用いない音声のみの実況や、ユーザが指定したアイコンを使った実況で録画をすることができます。  
<img src="./images/rec/icon_screen.png">  

- 実況機能を使わない、ゲームリプレイ動画のみを生成する機能として使うことができます。  
- ゲームプレイ中の画面にはカメラを使ったワイプを非表示にし、ゲームリプレイ動画のプレビュー時だけにワイプを表示させることができます。  
<img src="./images/rec/face_off_screen.png">
<img src="./images/rec/face_on_screen.png">  



<a name="2.2"></a>

### 2. シェア機能  
- Twitter / Facebook / Lobi / Youtube / LINE にゲームリプレイ動画をシェアすることができます。  
※Youtubeは動画投稿時のみにシェアすることができます。  
<img src="./images/rec/share_screen.png">  



<a name="2.3"></a>

### 3. アフレコ・ゲームリプレイ動画編集機能
- 生成されたゲームリプレイ動画に対して、フロントカメラを使ったアフレコをすることができます。  
- カメラを用いない音声のみのアフレコをすることができます。  
<img src="./images/rec/afrec_screen.png">  

- ゲームリプレイ動画を任意の長さにトリミングすることができます。  
<img src="./images/rec/trim_screen.png">  



<a name="2.4"></a>

### 4. ネタバレ防止機能
- ゲームプレイ中の任意のタイミングで、生成するゲームリプレイ動画にモザイクを入れることができます。  
<img src="./images/rec/spoil_screen.png">  


<a name="2.5"></a>

### 5. リプレイ動画サイトの提供
- シェアされたゲームリプレイ動画はリプレイ動画サイトに投稿され、ゲーム内で閲覧することができます。  
<img src="./images/rec/game_to_list_screen.png">
<img src="./images/rec/list_screen.png">  
<img src="./images/rec/detail_screen.png">
<img src="./images/rec/movie_screen.png">

- リプレイ動画サイトに投稿された動画にコメントをつけたり、SNSへシェアすることができます。  
<img src="./images/rec/comment_on_list_screen.png">
<img src="./images/rec/share_on_list_screen.png">


- ゲームリプレイ動画はスマホのブラウザ、PCのブラウザより[https://play.lobi.co/videos](https://play.lobi.co/videos)にて閲覧することができます。  
<img src="./images/rec/public_list_screen.png">  

- リプレイ動画サイトではiTunes Store / Google Playへのリンクが表示されます。  
<img src="./images/rec/store_screen.png">  
<img src="./images/rec/pc_store_screen.png">  

<a name="3"></a>

## Lobi Rec SDKのスペック - iOS

- 対応OS iOS 5.1以上（iPhone 4s以上 / iPad 3以上推奨）
- 対応開発環境 unity / cocos2d v2.x以上 / cocos2d-x v2.x以上 / iOS GLKit
- 録画時のCPU / メモリ使用量（参考値）
	- CPU 8% - 18%増加
	- メモリ使用量 1.7MB - 2.2MB増加
- 動画の解像度
	- iPhone5 640x1136を最大とした描画先のviewの大きさをそのまま取得し、320x568の動画をサーバに送信します。
	- iPhone4s系 640x960を最大とした描画先のviewの大きさをそのまま取得し、320x480の動画をサーバに送信します。
- エンコード
	- h264リアルタイムエンコーディング
- Lobi Rec SDK組み込みにおけるゲームipaバイナリサイズの増加参考値
	- 1MB以下
- Lobi Rec SDKにてサーバに送信する情報
	- token : アプリとユーザを紐付けるID
	- タイトル : 動画のタイトル
	- 説明 : 動画の説明文
	- スコア : ゲームのスコア
	- スコアID : リプレイ動画サイトにて動画をカテゴリ化するID
	- プレイ時間 : 動画の再生時間
	- 動画サイズ : 動画のデータサイズ
	- 実況有無フラグ : 実況ワイプの有無
	- 音声有無フラグ : 実況音声の有無
	- Facebook連携フラグ : Facebookへのシェア有無
	- Twitter連携フラグ : Twitterへのシェア有無
	- Youtube連携フラグ : Youtubeへのシェア有無
	- 動画データ : 動画データ

<a name="4"></a>

## ゲーム録画における留意事項

アプリ制作のガイドラインとして以下に留意して実装をしてください。  
[https://developer.apple.com/appstore/resources/approval/guidelines.html](https://developer.apple.com/appstore/resources/approval/guidelines.html)  

抜粋    
17.1 プライバシー(Privacy)  
アプリでは、事前に、どのように、どこのデータが使用されるかに関する情報へのアクセスを、ユーザーの許可を得なければ、データを送信することはできません  

17.1: Apps cannot transmit data about a user without obtaining the user's prior permission and providing the user with access to information about how and where the data will be used  

LobiRecSDKでは、録画されたデータを"送信する前"に以下URL利用規約の同意を得ます。  
[http://play.lobi.co/video/terms.html](http://play.lobi.co/video/terms.html)  

この他に、事前にユーザの許可を得ること無くゲームを録画することも17.1ガイドラインに抵触する可能性があります。  
録画を開始する前までに、ユーザに当該ゲームシーンが録画されることを通知し、これに同意できない場合は録画をしないゲームプレイが可能になるよう実装してください。  

<img src="images/rec/conflict_guideline.png" />  


----

＞次のドキュメントは[Lobi Rec SDK導入までのフロー](./iOS-Introduction-LobiRecSDK)です。  
