# Lobi Rec SDK導入までのフロー

- [導入済みアプリケーションの紹介](#1)
- [サンプルアプリケーションの確認](#2)
- [Lobi Developer アカウント登録](#3)
- [導入](#4)

<a name="1"></a>

## 導入済みアプリケーションの紹介

Lobi Rec SDKはゲームシステムを変更すること無く、導入することができます。  
録画開始から終了までをステージで区切るように実装をすることも、また、ユーザに録画開始終了インターフェイスを提供し、ゲームの任意の画面を録画することもできます。  

以下の導入済みアプリよりLobi Rec SDKを体験することができます。  

- <a href="https://itunes.apple.com/jp/app/id694499023?mt=8" target="_blank">姫騎士と最後の百竜戦争</a>  
<a href="https://itunes.apple.com/jp/app/id694499023?mt=8" target="_blank"><img src="./images/rec/hime100.png" /></a>  
斬るキル見切ル！快感カウンターバトルRPG  
タイミングが命とりのバトルアクション！  
モンスターとのバトルは、超シンプル！  
[　　防　御　　]　と　[　　攻　撃　　]　をタイミングよく押して敵をフルボッコしよう！  

- <a href="https://itunes.apple.com/jp/app/id654858084?mt=8" target="_blank">タップ忍者２</a>  
<a href="https://itunes.apple.com/jp/app/id654858084?mt=8" target="_blank"><img src="./images/rec/tapnin2.png" /></a>  
App Store Best of 2012で入賞したあのタップ忍者の続編がついに登場じゃ!!!!ハマりすぎに要注意じゃ！！  
国内初！スマホゲーム実況録画機能追加じゃ！！  

- <a href="https://itunes.apple.com/jp/app/id526347904?mt=8" target="_blank">タップ忍者</a>  
<a href="https://itunes.apple.com/jp/app/id526347904?mt=8" target="_blank"><img src="./images/rec/tapnin1.png" /></a>  
App Store Best of 2012のランニングゲーム部門入賞！！  
+ハマリすぎに要注意!!  
+ファミ通app、4gamer、Gamerなど多数メディアに掲載!  
キミは、どこまで走れるか!?風よりも素早く、誰よりも遠くに駆けぬけろ!!  

- <a href="https://itunes.apple.com/jp/app/id523994263?mt=8" target="_blank">ズバッと射て！</a>  
<a href="https://itunes.apple.com/jp/app/id523994263?mt=8" target="_blank"><img src="./images/rec/shoot_the_monster.png" /></a>  
森に迷い込んだでしまった狩人。しかし、そこはモンスターたちの巣だった!  
襲いくるモンスターを、弓矢でズバズバうちまくろう!  


- <a href="https://itunes.apple.com/jp/app/id588897432?mt=8" target="_blank">ボーナスステージ</a>  
<a href="https://itunes.apple.com/jp/app/id588897432?mt=8" target="_blank"><img src="./images/rec/bonus_stage.png" /></a>  
やばい、これはクセになる！車をボコボコに壊すって気持ちよすぎる！  
さぁ連打するだけで、車をボコボコに壊してスッキリしよう。さらに車を壊し続けると、いろいろな技を覚られるぞ。  
技は全部で、24種類！あの超必殺技も繰り出そう！  

- <a href="https://itunes.apple.com/jp/app/id533736276?mt=8" target="_blank">なぞダン －なぞるだけダンジョン－</a>  
<a href="https://itunes.apple.com/jp/app/id533736276?mt=8" target="_blank"><img src="./images/rec/nazodan.png" /></a>  
RPG史上、最も速く動ける主人公!  
コインや武器をゲットするのも、モンスターとのバトルも、ほんの一瞬。「なぞダン」は、あなたの指を熱くします!  


<a name="2"></a>

## サンプルアプリケーションの確認

Lobi Rec SDKが組み込まれたサンプルプロジェクトは以下の環境で用意されています。  

- [Unity](#2.1)
- [Cocos2d](#2.2)
- [Cocos2d-x](#2.3)
- [GLKit](#2.4)

[zipファイルでダウンロード](https://github.com/kayac/Lobi/archive/master.zip)  
または  
```
git clone git@github.com:kayac/Lobi.git
```  
コマンドにてcloneしてご利用ください。  

<a name="2.1"></a>

### Unityサンプルプロジェクトの確認について

gitのファイルサイズの制限のため分割ファイルで提供させて頂いています。  
Unity_XCodeディレクトリ内の cat_sample.sh を起動し、sample.zipを生成してください。  
sample.zipを解凍し、sampleディレクトリ内のUnity-iPhone.xcodeprojよりご確認いただけます。  

<img src="./images/rec/unity_sample.png" />  

<a name="2.2"></a>

### Cocos2dサンプルプロジェクトの確認について

cocos2d/RecTest/RecTest.xcodeprojよりご確認いただけます。  

<img src="./images/rec/cocos2d_sample.png" />  


<a name="2.3"></a>

### Cocos2d-xサンプルプロジェクトの確認について

cocos2dx/projects/RecTest/proj.ios/RecTest.xcodeprojよりご確認いただけます。  

<img src="./images/rec/cocos2d-x_sample.png" />  


<a name="2.4"></a>

### GLKitサンプルプロジェクトの確認について

GLKit/GLKitTest.xcodeprojよりご確認いただけます。  

<img src="./images/rec/GLKit_sample.png" />  


<a name="3"></a>

## Lobi Developer アカウント登録

- [アカウント登録 / アプリケーション登録](#3.1)
- [Client IDの発行](#3.2)

<a name="3.1"></a>

### アカウント登録 / アプリケーション登録

各LobiSDKの利用はLobi Developerへのアカウント登録(無料)が必要になります。  
[https://developer.lobi.co/](https://developer.lobi.co/)よりアカウント登録を行ってください。  
LobiSDKのアカウント登録は  

- Twitter 
- Facebook
- Mail

での登録を受け付けています。  

Lobi Rec SDKのご利用はアカウント登録後、[ダッシュボード](https://developer.lobi.co/myapps)ページ内の[Create Rec Apps](https://developer.lobi.co/myapps/new_rec)ボタンを押下してアプリケーションを登録してください。

<a name="3.2"></a>

### Client IDの発行 

アプリケーションの登録(本登録まで行ってください)後、[ダッシュボード](https://developer.lobi.co/myapps)ページ内Rec Appsセクションに登録いただいたアプリケーションが表示されるようになります。  

登録いただいたアプリケーション画面に遷移し、基本情報内にClient IDが発行されていることを確認してください。  
このClient IDは、導入時にプログラムコード内に記述する必要があるIDです。  


<a name="4"></a>

## 導入

- サンプルアプリケーション同梱のLobiRecSDKライブラリの確認
	- LobiRecSDK/
		- doc/
			- 各ドキュメントファイル
		- header/
			- 各ヘッダーファイル
		- lib/
			- libLobiRecSDK.a
		- LobiRec.bundle
- Lobi Developerアカウント登録
- アプリケーション登録
- Client IDの発行  

の完了後、導入アプリへのプログラム実装詳細の説明を行います。  
導入するアプリの開発環境を以下から参照してください。


- [Unity](./Unity-LobiRecSDK-Docs)
- [Cocos2d (v2.x)](./iOS-LobiRecSDK-Docs)
- [Cocos2d (v3.x)](./iOS-LobiRecSDK-Docs)
- [Cocos2d-x (v2.x)](./iOS-LobiRecSDK-Docs)
- [Cocos2d-x (v3.x)](./iOS-LobiRecSDK-Docs)
- [GLKit]()











