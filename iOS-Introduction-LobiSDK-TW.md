# Lobi SDK的導入前置流程
- [關於支援的開發環境](#1)
- [確認樣本應用程式](#2)
- [關於NicoNico動畫](#3)
- [申請Lobi Developer帳號](#4)
- [導入](#5)

<a name="1"></a>

## 關於支援的開發環境

Lobi SDK除了Cocoa Touch Framework以外，還支援 Unity / Cocos2d / Cocos2d-x 等等的開發環境。  

![](images/modularize/support.png)  

※Lobi Rec框架支援用OpenGL來做繪圖處理的應用程式。

<a name="2"></a>

## 確認樣本應用程式

Lobi SDK的管理在[https://github.com/kayac/Lobi](https://github.com/kayac/Lobi)內進行。  
以下環境備有安裝了Lobi SDK的樣本專案。  
 
- [Cocos2d / Cocos2d-x](#2.2)  
- [Cocoa Touch Framework GLKit](#2.3)  


[下載zip檔](https://github.com/kayac/Lobi/archive/master.zip)  
或者  
```
git clone git@github.com:kayac/Lobi.git
```  
以git指令將其clone後使用。 

<a name="2.2"></a>

### 關於 Cocos2d / Cocos2d-x 樣本專案的確認

- Cocos2d
	- 可自cocos2d/LobiSDKSample/Sample.xcodeproj確認。  
- Cocos2d-x
	- 可自cocos2d-x/projects/LobiSDKSample/proj.ios/LobiSDKSample.xcodeproj確認。 
	 
![](images/modularize/cocos2d_sample.png)  


<a name="2.3"></a>

### 關於GLKit樣本專案的確認

可自GLKit/GLKitTest.xcodeproj確認。  

![](images/modularize/GLKit_sample.png)  


<a name="3"></a>

## 關於NicoNico動畫

[將錄好的影片分享至NicoNico動畫](https://github.com/kayac/Lobi/wiki/LobiSDK-FAQ-TW#q-%E6%92%AE%E5%BD%B1%E3%81%97%E3%81%9F%E5%8B%95%E7%94%BB%E3%81%AE%E3%83%8B%E3%82%B3%E3%83%8B%E3%82%B3%E5%8B%95%E7%94%BB%E3%81%B8%E3%81%AE%E3%82%B7%E3%82%A7%E3%82%A2%E3%82%92%E6%9C%89%E5%8A%B9%E3%81%AB%E3%81%97%E3%81%9F%E3%81%84)

<a name="4"></a>

## 申請Lobi Developer帳號

- [申請帳號 / 註冊應用程式](#4.1)
- [發行Client ID](#4.2)

<a name="4.1"></a>

### 申請帳號 / 註冊應用程式

使用各LobiSDK時，必須至Lobi Developer申請帳號（免費）。 
請至[https://developer.lobi.co/](https://developer.lobi.co/)進行帳號申請。
LobiSDK帳號申請亦可透過以下   

- Twitter 
- Facebook
- 電子郵件

來進行。  

申請帳號後，可於[dashboard](https://developer.lobi.co/myapps)頁面內，註冊您想使用的Lobi SDK功能（REC、排行榜）。

<a name="4.2"></a>

### 發行Client ID 

完成應用程式的註冊（需完成正式註冊手續）後，[dashboard](https://developer.lobi.co/myapps)頁面內便會顯示已完成註冊之應用程式。

請移動至已註冊之應用程式畫面，並於基本資訊中確認Client ID是否已發行。
本Client ID為導入時，必須記述於程式碼內的ID。  


<a name="5"></a>

## 導入

- 確認與樣本應用程式同放一起的框架
	- LobiCore.framework
	- LobiCore.bundle
	- LobiRec.framework
	- LobiRec.bundle
	- LobiRanking.framework
	- LobiRanking.bundle
- 申請Lobi Developer帳號
- 註冊應用程式
- 發行Client ID 

結束後，我們將詳細說明把程式安裝至導入應用程式的方法。  

- [Lobi REC的安裝及導入方法(iOS)](./iOS-Implement-LobiRecSDK-TW)  
- [Lobi Ranking的安裝及導入方法(iOS)](./iOS-Implement-LobiRankingSDK-TW)  

