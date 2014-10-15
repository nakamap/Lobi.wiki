# Lobi SDK導入までのフロー
- [対応開発環境について](#1)
- [サンプルアプリケーションの確認](#2)
- [ニコニコ動画について](#3)
- [Lobi Developer アカウント登録](#4)
- [導入](#5)

<a name="1"></a>

## 対応開発環境について

Lobi SDKはCocoa Touch Frameworkを始め、Unity / Cocos2d / Cocos2d-x などの開発環境に対応しています。  

![](images/modularize/support.png)  

※Lobi RecフレームワークはOpenGLでの描画処理を行ったアプリケーションに対応しています。

<a name="2"></a>

## サンプルアプリケーションの確認

Lobi SDKは[https://github.com/kayac/Lobi](https://github.com/kayac/Lobi)にて管理されています。  
Lobi SDKが組み込まれたサンプルプロジェクトは以下の環境で用意されています。  
 
- [Cocos2d / Cocos2d-x](#2.2)  
- [Cocoa Touch Framework GLKit](#2.3)  


[zipファイルでダウンロード](https://github.com/kayac/Lobi/archive/master.zip)  
または  
```
git clone git@github.com:kayac/Lobi.git
```  
gitコマンドにてcloneしてご利用ください。  

<a name="2.2"></a>

### Cocos2d / Cocos2d-x サンプルプロジェクトの確認について

- Cocos2d
	- cocos2d/LobiSDKSample/Sample.xcodeprojよりご確認いただけます。  
- Cocos2d-x
	- cocos2d-x/projects/LobiSDKSample/proj.ios/LobiSDKSample.xcodeprojよりご確認いただけます。 
	 
![](images/modularize/cocos2d_sample.png)  


<a name="2.3"></a>

### GLKitサンプルプロジェクトの確認について

GLKit/GLKitTest.xcodeprojよりご確認いただけます。  

![](images/modularize/GLKit_sample.png)  


<a name="3"></a>

## ニコニコ動画について

[撮影した動画のニコニコ動画へのシェアを有効にする](https://github.com/kayac/Lobi/wiki/LobiSDK-FAQ#q-%E6%92%AE%E5%BD%B1%E3%81%97%E3%81%9F%E5%8B%95%E7%94%BB%E3%81%AE%E3%83%8B%E3%82%B3%E3%83%8B%E3%82%B3%E5%8B%95%E7%94%BB%E3%81%B8%E3%81%AE%E3%82%B7%E3%82%A7%E3%82%A2%E3%82%92%E6%9C%89%E5%8A%B9%E3%81%AB%E3%81%97%E3%81%9F%E3%81%84)

<a name="4"></a>

## Lobi Developer アカウント登録

- [アカウント登録 / アプリケーション登録](#4.1)
- [Client IDの発行](#4.2)

<a name="4.1"></a>

### アカウント登録 / アプリケーション登録

各LobiSDKの利用はLobi Developerへのアカウント登録(無料)が必要になります。  
[https://developer.lobi.co/](https://developer.lobi.co/)よりアカウント登録を行ってください。  
LobiSDKのアカウント登録は  

- Twitter 
- Facebook
- メール

での登録を受け付けています。  

Lobi SDKのご利用はアカウント登録後、[ダッシュボード](https://developer.lobi.co/myapps)ページ内にて利用する機能（REC・ランキング）を登録してください。

<a name="4.2"></a>

### Client IDの発行 

アプリケーションの登録(本登録まで行ってください)後、[ダッシュボード](https://developer.lobi.co/myapps)ページに登録いただいたアプリケーションが表示されるようになります。  

登録いただいたアプリケーション画面に遷移し、基本情報内にClient IDが発行されていることを確認してください。  
このClient IDは、導入時にプログラムコード内に記述する必要があるIDです。  


<a name="5"></a>

## 導入

- サンプルアプリケーション同梱のフレームワークの確認
	- LobiCore.framework
	- LobiCore.bundle
	- LobiRec.framework
	- LobiRec.bundle
	- LobiRanking.framework
	- LobiRanking.bundle
- Lobi Developerアカウント登録
- アプリケーション登録
- Client IDの発行  

の完了後、導入アプリへのプログラム実装詳細の説明を行います。  

- [Lobi RECの実装・導入方法(iOS)](./iOS-Implement-LobiRecSDK)  
- [Lobi ランキングの実装・導入方法(iOS)](./iOS-Implement-LobiRankingSDK)  

