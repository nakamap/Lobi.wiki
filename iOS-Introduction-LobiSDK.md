# Lobi SDK導入までのフロー
- [対応開発環境について](#1)
- [サンプルアプリケーションの確認](#2)
- [Lobi Developer アカウント登録](#3)
- [導入](#4)

<a name="1"></a>

## 対応開発環境について

Lobi SDKはCocoa Touch Frameworkを始め、Unity / Cocos2d / Cocos2d-x などの開発環境に対応しています。  

<img src="./images/modularize/support.png" />  

※Lobi RecフレームワークはOpenGLでの描画処理を行ったアプリケーションに対応しています。

<a name="2"></a>

## サンプルアプリケーションの確認

Lobi SDKは[https://github.com/kayac/Lobi](https://github.com/kayac/Lobi)にて管理されています。  
Lobi SDKが組み込まれたサンプルプロジェクトは以下の環境で用意されています。  

- [Cocos2d / Cocos2d-x](#2.1)
- [GLKit](#2.2)

[zipファイルでダウンロード](https://github.com/kayac/Lobi/archive/master.zip)  
または  
```
git clone git@github.com:kayac/Lobi.git
```  
コマンドにてcloneしてご利用ください。  

<a name="2.1"></a>

### Cocos2d / Cocos2d-x サンプルプロジェクトの確認について

- Cocos2d
	- cocos2d/LobiSDKSample/Sample.xcodeprojよりご確認いただけます。  
- Cocos2d-x
	- cocos2d-x/projects/LobiSDKSample/proj.ios/LobiSDKSample.xcodeprojよりご確認いただけます。 
	 
<img src="./images/modularize/cocos2d_sample.png" />  


<a name="2.2"></a>

### GLKitサンプルプロジェクトの確認について

GLKit/GLKitTest.xcodeprojよりご確認いただけます。  

<img src="./images/modularize/GLKit_sample.png" />  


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
- メール

での登録を受け付けています。  

Lobi SDKのご利用はアカウント登録後、[ダッシュボード](https://developer.lobi.co/myapps)ページ内にて利用する機能（チャット・REC・ランキング）を登録してください。

<a name="3.2"></a>

### Client IDの発行 

アプリケーションの登録(本登録まで行ってください)後、[ダッシュボード](https://developer.lobi.co/myapps)ページに登録いただいたアプリケーションが表示されるようになります。  

登録いただいたアプリケーション画面に遷移し、基本情報内にClient IDが発行されていることを確認してください。  
このClient IDは、導入時にプログラムコード内に記述する必要があるIDです。  


<a name="4"></a>

## 導入

- サンプルアプリケーション同梱のフレームワークの確認
	- LobiCore.framework
	- LobiCore.bundle
	- LobiChat.framework
	- LobiChat.bundle
	- LobiRec.framework
	- LobiRec.bundle
	- LobiRanking.framework
	- LobiRanking.bundle
- Lobi Developerアカウント登録
- アプリケーション登録
- Client IDの発行  

の完了後、導入アプリへのプログラム実装詳細の説明を行います。  
導入するアプリの開発環境を以下から参照してください。

- [Cocos2d (v2.x)](./LobiRecSDK-Cocos2dv2)
- [Cocos2d (v3.x)](./LobiRecSDK-Cocos2dv3)
- [Cocos2d-x (v2.x)(v3.x)](./LobiRecSDK-Cocos2d-xv2)
- [GLKit](./LobiRecSDK-GLKit)




