- [Lobi Ranking SDK的功用](#1)  
- [Lobi Ranking SDK功能一覽](#2) 
- [已導入之應用程式介紹](#3) 

----

- [Lobi SDK的導入前置流程](#4)  
- [其他框架介紹](#5)  

<a name="1"></a>

# Lobi Ranking SDK的功用

Lobi Ranking提供無須變更遊戲系統，便能於iOS / Android兩平台閱覽之遊戲排行榜。  

![](images/ranking/all.png)

<a name="2"></a>

## Lobi Ranking SDK的功能

- [1. 顯示排行榜一覽](#2.1)  
- [2. 顯示排行榜詳細資訊](#2.2)  
- [3. 使用排行榜API](#2.3)  
- [4. 排行異動通知](#2.4)  

----

<a name="2.1"></a>

### 1. 顯示排行榜一覽

- 可以一覽方式顯示遊戲內所有排行榜。各排行榜可分別設置標題及圖示。  

![](images/ranking/rankinglist.png)  


<a name="2.2"></a>

### 2. 顯示排行榜詳細資訊

- 排行榜種類
	- 全部
	- 本日
	- 本週
	- 上週

![](images/ranking/all.png)
![](images/ranking/today.png)  
![](images/ranking/thisweek.png)
![](images/ranking/lastweek.png)  

- 顯示形式
	- 整數：(123)
	- 固定小數點：(小數點第1位 0.1)
	- 固定小數點：(小數點第2位 0.01)
	- 固定小數點：(小數點第3位 0.001)
	- 時間：(分 00:00)
	- 時間：(秒 00:00:00)
	- 時間：(毫秒 固定小數點第3位 00:00:00.000)

可於管理畫面隨意設定得分單位（如1,000「點」/ 1,000「分」等）。

<a name="2.3"></a>

### 3. 使用排行榜API

利用Lobi Ranking框架的公開API，即可完成排行榜資訊傳輸。  
透過以API取得排行榜的功能，無須使用預設面板，即可安裝 **客製化面板** 。

![](images/ranking/api.png)  
![](images/ranking/tapnin2.png)  
![](images/ranking/tatsunoko.png)    

排行榜API可取得本日、本週、整體及上週為止的排行榜。  
上週排行榜所提供的資訊為不再異動之既定順位。  
您可透過上述數據或玩家的 **排行異動來給予獎勵**，亦可 **呈現出循環賽**。  

<a name="2.4"></a>

### 4. 排行異動通知

當玩家在遊戲中的得分超越朋友，或反被超越時，便會透過通知功能告知相關玩家。  

![](images/ranking/notice.png)  

<a name="3"></a>

## 已導入之應用程式介紹

您可透過下列已完成導入之應用程式，體驗Lobi Ranking SDK。  


- <a href="https://itunes.apple.com/jp/app/id654858084?mt=8" target="_blank">TAP NINJA 2</a>  
<a href="https://itunes.apple.com/jp/app/id654858084?mt=8" target="_blank">![](images/ranking/tapnin2.png)</a>  
於「App Store Best of 2012」獲獎的《TAP NINJA》續作終於登場了！！！小心可別玩上癮囉！！  

- <a href="https://itunes.apple.com/jp/app/id655517893?mt=8" target="_blank">立馬自摸</a>  
<a href="https://itunes.apple.com/jp/app/id655517893?mt=8" target="_blank">![](images/ranking/sugutsumo.jpg)</a>  
1分鐘就自摸！？  
現在立馬自摸，讓點棒堆積成山！！  
速攻型麻將遊戲登場！ 


- <a href="https://itunes.apple.com/jp/app/id649640491?mt=8" target="_blank">我要當英雄！衝呀</a>  
<a href="https://itunes.apple.com/jp/app/id649640491?mt=8" target="_blank">![](images/ranking/herodash.jpg)</a>  
無須登錄的免費遊戲，一根手指就能暢玩  
新型態戰鬥×跳躍動作遊戲！！  

- <a href="https://itunes.apple.com/jp/app/id687816209?mt=8" target="_blank">龍之子大戰【跑酷動作遊戲】</a>  
<a href="https://itunes.apple.com/jp/app/id687816209?mt=8" target="_blank">![](images/ranking/tatsunokoss.jpg)</a>  

龍之子的《科學小飛俠》跟《正義雙俠》等名作英雄，在iPhone應用程式裡的跑酷動作遊戲中登場了！提升英雄等級後，還可進行攻擊唷！
《科學小飛俠CROWDS》的主角「一之瀨初」也將合作參戰！

<a name="4"></a>
## Lobi SDK的導入前置流程

- [Lobi SDK導入流程(iOS)](./iOS-Introduction-LobiSDK-TW)
- [Lobi SDK導入流程(Android)](./Android-Implement-Native-SDK-TW)
- [Lobi Ranking的安裝及導入方法(iOS)](./iOS-Implement-LobiRankingSDK-TW)  
- [Lobi Ranking的安裝及導入方法(Android)](./Android-LobiRankingSDK-Docs-TW)
- [Unity專用Lobi Ranking的安裝及導入方法(iOS)](./iOS-Implement-LobiRankingSDK-Unity-TW)
- [Unity專用Lobi Ranking的安裝及導入方法(Android)](./Android-Implement-LobiRankingSDK-Unity-TW)

----

<a name="5"></a>
# 其他框架介紹

## Lobi Chat

提供您可於遊戲中使用的聊天工具。  

[關於Lobi Chat的詳細功能！](./About-LobiChatSDK-TW)  

## Lobi Rec

提供遊戲實況的錄影功能。  

[關於Lobi Rec的詳細功能！](./About-LobiRecSDK-TW)  


