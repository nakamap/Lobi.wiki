# Lobi Rec SDK導入までのフロー

- [サンプルアプリケーションの確認](#1)
- [Lobi Developer アカウント登録](#2)
- [導入](#3)

<a name="1"></a>

## サンプルアプリケーションの確認

Lobi Rec SDKは[https://github.com/kayac/Lobi](https://github.com/kayac/Lobi)にて管理されています。  
Lobi Rec SDKが組み込まれたサンプルプロジェクトは以下の環境で用意されています。  

- [Unity](#1.1)
- [Cocos2d](#1.2)
- [Cocos2d-x](#1.3)
- [GLKit](#1.4)

[zipファイルでダウンロード](https://github.com/kayac/Lobi/archive/master.zip)  
または  
```
git clone git@github.com:kayac/Lobi.git
```  
コマンドにてcloneしてご利用ください。  

<a name="1.1"></a>

### Unityサンプルプロジェクトの確認について

gitのファイルサイズの制限のため分割ファイルで提供させて頂いています。  
Unity_XCodeディレクトリ内の cat_sample.sh を起動し、sample.zipを生成してください。  
sample.zipを解凍し、sampleディレクトリ内のUnity-iPhone.xcodeprojよりご確認いただけます。  

<img src="./images/rec/unity_sample.png" />  

<a name="1.2"></a>

### Cocos2dサンプルプロジェクトの確認について

cocos2d/RecTest/RecTest.xcodeprojよりご確認いただけます。  

<img src="./images/rec/cocos2d_sample.png" />  


<a name="1.3"></a>

### Cocos2d-xサンプルプロジェクトの確認について

cocos2dx/projects/RecTest/proj.ios/RecTest.xcodeprojよりご確認いただけます。  

<img src="./images/rec/cocos2d-x_sample.png" />  


<a name="1.4"></a>

### GLKitサンプルプロジェクトの確認について

GLKit/GLKitTest.xcodeprojよりご確認いただけます。  

<img src="./images/rec/GLKit_sample.png" />  


<a name="2"></a>

## Lobi Developer アカウント登録

- [アカウント登録 / アプリケーション登録](#2.1)
- [Client IDの発行](#2.2)

<a name="2.1"></a>

### アカウント登録 / アプリケーション登録

各LobiSDKの利用はLobi Developerへのアカウント登録(無料)が必要になります。  
[https://developer.lobi.co/](https://developer.lobi.co/)よりアカウント登録を行ってください。  
LobiSDKのアカウント登録は  

- Twitter 
- Facebook
- Mail

での登録を受け付けています。  

Lobi Rec SDKのご利用はアカウント登録後、[ダッシュボード](https://developer.lobi.co/myapps)ページ内の[Create Rec Apps](https://developer.lobi.co/myapps/new_rec)ボタンを押下してアプリケーションを登録してください。

<a name="2.2"></a>

### Client IDの発行 

アプリケーションの登録(本登録まで行ってください)後、[ダッシュボード](https://developer.lobi.co/myapps)ページ内Rec Appsセクションに登録いただいたアプリケーションが表示されるようになります。  

登録いただいたアプリケーション画面に遷移し、基本情報内にClient IDが発行されていることを確認してください。  
このClient IDは、導入時にプログラムコード内に記述する必要があるIDです。  


<a name="3"></a>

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
- [Cocos2d (v2.x)](./LobiRecSDK-Cocos2dv2)
- [Cocos2d (v3.x)](./LobiRecSDK-Cocos2dv3)
- [Cocos2d-x (v2.x)](./LobiRecSDK-Cocos2d-xv2)
- [Cocos2d-x (v3.x)](./LobiRecSDK-Cocos2d-xv3)
- [GLKit](./LobiRecSDK-GLKit)











