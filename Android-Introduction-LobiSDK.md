# Lobi SDK導入までのフロー
- [Lobi Developer アカウント登録](#3)
- [導入](#4)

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

 - 組み込み
   - [Android ネイティブ](./Android-Implement-Native-SDK)
   - [Android Unity](./Android-Implement-Unity-SDK)
 - 各種機能の実装
   - Chat機能の実装                                                                        
     - [Android ネイティブ](./Android-Implement-LobiChatSDK)
     - [Android Unity](./Android-Implement-LobiChatSDK-Unity)
   - Ranking機能の実装
     - [Android ネイティブ](./Android-LobiRankingSDK-Docs)
     - [Android Unity](./Android-Implement-LobiRankingSDK-Unity)
   - Rec機能の実装
     - [Android Unity](./Android-Implement-LobiRecSDK-Unity)
     - [Android Cocos2d-x](./Android-implement-LobiRecSDK-Cocos2d-x)