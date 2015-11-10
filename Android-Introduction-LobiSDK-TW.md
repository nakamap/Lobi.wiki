# Lobi SDK的導入前置流程
- [申請Lobi Developer帳號](#3)
- [導入](#4)

<a name="3"></a>

## 申請Lobi Developer帳號

- [申請帳號 / 註冊應用程式](#3.1)
- [發行Client ID](#3.2)

<a name="3.1"></a>

### 申請帳號 / 註冊應用程式

使用LobiSDK時，必須至Lobi Developer申請帳號（免費）。  
請至[https://developer.lobi.co/](https://developer.lobi.co/)進行帳號申請。  
LobiSDK帳號申請亦可透過以下  

- Twitter 
- Facebook
- 電子郵件  

來進行。

申請帳號後，可於[dashboard](https://developer.lobi.co/myapps)Lobi頁面內，註冊您想使用的Lobi SDK功能（REC、排行榜）。

<a name="3.2"></a>

### 發行Client ID 

完成應用程式的註冊（需完成正式註冊手續）後，[dashboard](https://developer.lobi.co/myapps)頁面內便會顯示已完成註冊之應用程式。  

請移動至已註冊之應用程式畫面，並於基本資訊中確認Client ID是否已發行。  
本Client ID為導入時，必須記述於程式碼內的ID。  

<a name="4"></a>

## 導入

 - 安裝
   - [Android原生應用程式](./Android-Implement-Native-SDK-TW)
   - [Android Unity](./Android-Implement-Unity-SDK-TW)
 - 安裝各種功能
   - 安裝Ranking功能
     - [Android原生應用程式](./Android-LobiRankingSDK-Docs-TW)
     - [Android Unity](./Android-Implement-LobiRankingSDK-Unity-TW)
   - 安裝Rec功能
     - [Android Unity](./Android-Implement-LobiRecSDK-Unity-TW)
     - [Android Cocos2d-x](./Android-implement-LobiRecSDK-Cocos2d-x-TW)