- [Lobi Rec SDKでできる事](#1)  
- [Lobi Rec SDK 機能一覧](#2) 
- [導入済みアプリケーションの紹介](#3) 
- [Lobi Rec SDKのスペック](#4)  
- [ゲーム録画における留意事項](#5)  

----

- [Lobi SDK導入までのフロー](#6)  
- [他のフレームワークの紹介](#7)  

<a name="1"></a>

# Lobi Rec SDKでできる事

<a href="http://www.youtube.com/watch?v=sii-JYsA-rk" target="_blank">![](http://img.youtube.com/vi/sii-JYsA-rk/0.jpg)</a>  
<a href="http://www.youtube.com/watch?v=sii-JYsA-rk" target="_blank">Lobi Rec SDKでできる事</a>

## ゲームの実況録画・SNSへシェア

- ゲームシステムは今のままで実況録画機能を導入することができます。  
- Twitter / Facebook / Lobi / Youtube / LINE にゲームリプレイ動画をシェアすることができます。  
- シェアされたリプレイ動画サイトにはアプリへのストアリンクが付けられます。  
![](images/rec/feature-intro.png)


<a name="2"></a>

## Lobi Rec SDK 機能一覧

- [1. 実況録画機能](#2.1)  
- [2. シェア機能](#2.2)  
- [3. アフレコ・ゲームリプレイ動画編集機能](#2.3)  
- [4. ココそこ機能](#2.4)  
- [5. ネタバレ防止機能](#2.5)  
- [6. スクリーンショット機能](#2.6)  
- [7. リプレイ動画サイトの提供](#2.7)  

----

<a name="2.1"></a>

### 1. 実況録画機能
- スマホのフロントカメラをつかって実況しながらゲームプレイを録画することができます。  
![](images/rec/face_screen.png)  

- カメラを用いない音声のみの実況や、ユーザが指定したアイコンを使った実況で録画をすることができます。  
![](images/rec/icon_screen.png)  

- 実況機能を使わない、ゲームリプレイ動画のみを生成する機能として使うことができます。  
- ゲームプレイ中の画面にはカメラを使ったワイプを非表示にし、ゲームリプレイ動画のプレビュー時だけにワイプを表示させることができます。  
![](images/rec/face_off_screen.png)
![](images/rec/face_on_screen.png)   

<a name="2.2"></a>

### 2. シェア機能  
- Twitter / Facebook / Lobi / Youtube / LINE にゲームリプレイ動画をシェアすることができます。  
※Youtubeは動画投稿時のみにシェアすることができます。  
![](images/rec/share_screen.png)  

<a name="2.3"></a>

### 3. アフレコ・ゲームリプレイ動画編集機能
- 生成されたゲームリプレイ動画に対して、フロントカメラを使ったアフレコをすることができます。
- カメラを用いない音声のみのアフレコをすることができます。  
![](images/rec/afrec_screen.png)  

- ゲームリプレイ動画を任意の長さにトリミングすることができます。  
![](images/rec/trim_screen.png)  


<a name="2.4"></a>

### 4. ココそこ機能
- ゲームリプレイ動画のアフレコ中に、画面上にポインタで示しながら解説することができます。  
![](images/rec/afrec_pointer.png)  


<a name="2.5"></a>

### 5. ネタバレ防止機能
- ゲームプレイ中の任意のタイミングで、生成するゲームリプレイ動画にモザイクを入れることができます。  
![](images/rec/spoil_screen.png)  

<a name="2.6"></a>

### 6. スクリーンショット機能
- ゲームプレイ中の任意のタイミングで、画面のスクリーンショットを取得することができます。  
![](images/rec/afrec_ss.png)  


<a name="2.7"></a>

### 7. リプレイ動画サイトの提供
- シェアされたゲームリプレイ動画は[Lobi Play](https://play.lobi.co/videos)に投稿され、ゲーム内で閲覧することができます。  
![](images/rec/game_to_list_screen.png)
![](images/rec/list_screen.png)  
![](images/rec/detail_screen.png)
![](images/rec/movie_screen.png)

- リプレイ動画サイトに投稿された動画にコメントをつけたり、SNSへシェアすることができます。  
![](images/rec/comment_on_list_screen.png)
![](images/rec/share_on_list_screen.png)


- ゲームリプレイ動画はスマホのブラウザ、PCのブラウザより[Lobi Play](https://play.lobi.co/videos)にて閲覧することができます。  
![](images/rec/public_list_screen.png)  

- リプレイ動画サイトではiTunes Store / Google Playへのリンクが表示されます。  
![](images/rec/store_screen.png)  
![](images/rec/pc_store_screen.png)  


<a name="3"></a>

## 導入済みアプリケーションの紹介

Lobi Rec SDKはゲームシステムを変更すること無く導入することができます。  
録画開始から終了までをステージで区切るように実装をすることも、また、ユーザに録画開始終了インターフェイスを提供し、ゲームの任意の画面を録画することもできます。  

以下の導入済みアプリよりLobi Rec SDKを体験することができます。  

- <a href="https://itunes.apple.com/jp/app/id694499023?mt=8" target="_blank">姫騎士と最後の百竜戦争</a>  
<a href="https://itunes.apple.com/jp/app/id694499023?mt=8" target="_blank">![](images/rec/hime100.png)</a>  
斬るキル見切ル！快感カウンターバトルRPG  
タイミングが命とりのバトルアクション！  
モンスターとのバトルは、超シンプル！  
[　　防　御　　]　と　[　　攻　撃　　]　をタイミングよく押して敵をフルボッコしよう！  

- <a href="https://itunes.apple.com/jp/app/id654858084?mt=8" target="_blank">タップ忍者２</a>  
<a href="https://itunes.apple.com/jp/app/id654858084?mt=8" target="_blank">![](images/rec/tapnin2.png)</a>  
App Store Best of 2012で入賞したあのタップ忍者の続編がついに登場じゃ!!!!ハマりすぎに要注意じゃ！！  
国内初！スマホゲーム実況録画機能追加じゃ！！  

- <a href="https://itunes.apple.com/jp/app/id526347904?mt=8" target="_blank">タップ忍者</a>  
<a href="https://itunes.apple.com/jp/app/id526347904?mt=8" target="_blank">![](images/rec/tapnin1.png)</a>  
App Store Best of 2012のランニングゲーム部門入賞！！  
+ハマリすぎに要注意!!  
+ファミ通app、4gamer、Gamerなど多数メディアに掲載!  
キミは、どこまで走れるか!?風よりも素早く、誰よりも遠くに駆けぬけろ!!  

- <a href="https://itunes.apple.com/jp/app/id523994263?mt=8" target="_blank">ズバッと射て！</a>  
<a href="https://itunes.apple.com/jp/app/id523994263?mt=8" target="_blank">![](images/rec/shoot_the_monster.png)</a>  
森に迷い込んだでしまった狩人。しかし、そこはモンスターたちの巣だった!  
襲いくるモンスターを、弓矢でズバズバうちまくろう!  


- <a href="https://itunes.apple.com/jp/app/id588897432?mt=8" target="_blank">ボーナスステージ</a>  
<a href="https://itunes.apple.com/jp/app/id588897432?mt=8" target="_blank">![](images/rec/bonus_stage.png)</a>  
やばい、これはクセになる！車をボコボコに壊すって気持ちよすぎる！  
さぁ連打するだけで、車をボコボコに壊してスッキリしよう。さらに車を壊し続けると、いろいろな技を覚られるぞ。  
技は全部で、24種類！あの超必殺技も繰り出そう！  

- <a href="https://itunes.apple.com/jp/app/id533736276?mt=8" target="_blank">なぞダン －なぞるだけダンジョン－</a>  
<a href="https://itunes.apple.com/jp/app/id533736276?mt=8" target="_blank">![](images/rec/nazodan.png)</a>  
RPG史上、最も速く動ける主人公!  
コインや武器をゲットするのも、モンスターとのバトルも、ほんの一瞬。「なぞダン」は、あなたの指を熱くします!  

<a name="4"></a>

## Lobi Rec SDKのスペック

### iOS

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

### Android

- 対応OS Android 4.1以上
- 対応開発環境 cocos2d-x v2.2.x以上
- Lobi Rec SDKにてサーバに送信する情報
	- token : アプリとユーザを紐付けるID
	- タイトル : 動画のタイトル
	- 説明 : 動画の説明文
	- スコア : ゲームのスコア
	- スコアID : リプレイ動画サイトにて動画をカテゴリ化するID
	- プレイ時間 : 動画の再生時間
	- 動画サイズ : 動画のデータサイズ
	- 音声有無フラグ : 実況音声の有無
	- Facebook連携フラグ : Facebookへのシェア有無
	- Twitter連携フラグ : Twitterへのシェア有無
	- Youtube連携フラグ : Youtubeへのシェア有無
	- 動画データ : 動画データ

<a name="5"></a>

## ゲーム録画における留意事項

### iOS

アプリの制作において以下のAppleのガイドラインに留意して実装をしてください。  
[https://developer.apple.com/appstore/resources/approval/guidelines.html](https://developer.apple.com/appstore/resources/approval/guidelines.html)  

抜粋    
17.1 プライバシー(Privacy)  
アプリでは、事前に、どのように、どこのデータが使用されるかに関する情報へのアクセスを、ユーザーの許可を得なければ、データを送信することはできません  

17.1: Apps cannot transmit data about a user without obtaining the user's prior permission and providing the user with access to information about how and where the data will be used  

LobiRecSDKでは、録画されたデータを"送信する前"に以下URL利用規約の同意を得ます。  
[http://play.lobi.co/video/terms.html](http://play.lobi.co/video/terms.html)  

この他に、事前にユーザの許可を得ること無くゲームを録画することも17.1ガイドラインに抵触する可能性があります。  
録画を開始する前までに、ユーザに当該ゲームシーンが録画されることを通知し、これに同意できない場合は録画をしないゲームプレイが可能になるよう実装してください。  

![](images/rec/conflict_guideline.png)  

### Android

- **初期設定では録画を無効**にし、ユーザ操作によって**有効・無効が切り替えられる**ようにしてください。
- 端末が録画機能に対応しているかを取得（後述の`bool KLMVideoCapture::isSupported()`を利用）し、
  **対応しない場合はユーザが録画機能を有効にできないように**してください。
- 端末が録画機能に対応しているかのフラグは**保存せず**、
  常に`bool KLMVideoCapture::isSupported()`を用いて取得してください。

<a name="6"></a>
## Lobi SDK導入までのフロー

[Lobi SDK導入フロー(iOS)](./iOS-Introduction-LobiSDK)  
[Lobi RECの実装・導入方法(iOS)](./iOS-Implement-LobiRecSDK)  

[Lobi SDK導入フロー(Android)](./Android-Introduction-LobiSDK)  
[Lobi RECの実装・導入方法(Android, cocos2d-x)](./Android-implement-LobiRecSDK-Cocos2d-x)  


----

<a name="7"></a>
# 他のフレームワークの紹介

## Lobi チャット

ゲームの中で使えるチャットツールを提供します。  

[Lobi チャットでできる事をもっと詳しく！](./About-LobiChatSDK)  

## Lobi ランキング

iOS / Android 両プラットフォームで見られるゲームランキングを提供します。  

[Lobi ランキングでできる事もっと詳しく！](./About-LobiRankingSDK)  

