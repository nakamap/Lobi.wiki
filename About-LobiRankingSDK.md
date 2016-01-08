- [Lobi ランキングSDKでできる事](#1)  
- [Lobi ランキングSDK 機能一覧](#2) 
- [導入済みアプリケーションの紹介](#3) 

----

- [Lobi SDK導入までのフロー](#4)  
- [他のフレームワークの紹介](#5)  

<a name="1"></a>

# Lobi ランキングSDKでできる事

Lobi ランキングではゲームシステムを変更すること無くiOS / Android 両プラットフォームで見られるゲームランキングを提供します。  

![](images/ranking/all.png)

<a name="2"></a>

## Lobi Ranking SDK 機能

- [1. ランキング一覧表示](#2.1)  
- [2. ランキング詳細表示](#2.2)  
- [3. ランキングAPIの利用](#2.3)  
- [4. 追い抜き通知](#2.4)  

----

<a name="2.1"></a>

### 1. ランキング一覧表示

- ゲーム内のランキング全てを一覧で表示します。各ランキングにはタイトルとアイコンを設定することができます。  

![](images/ranking/rankinglist.png)  


<a name="2.2"></a>

### 2. ランキング詳細表示

- ランキングの種類
	- 全て
	- 今日
	- 今週
	- 先週

![](images/ranking/all.png)
![](images/ranking/today.png)  
![](images/ranking/thisweek.png)
![](images/ranking/lastweek.png)  

- 表示形式
	- 整数値: (123)
	- 固定小数点: (小数点第1桁 0.1)
	- 固定小数点: (小数点第2桁 0.01)
	- 固定小数点: (小数点第3桁 0.001)
	- 時間: (分 00:00)
	- 時間: (秒 00:00:00)
	- 時間: (ミリ秒 固定小数点第3桁 00:00:00.000)

スコアの単位表記は、管理画面より任意の単位（1,000「点」/ 1,000「ポイント」など）を設定することができます。

<a name="2.3"></a>

### 3. ランキングAPIの利用

ランキングの送受信はLobiランキングフレームワークの公開APIをご利用いただけます。  
APIによるランキング取得機能により、デフォルトのリーダーボードを使わずに、 **カスタマイズしたリーダーボード** を実装することができます。

![](images/ranking/api.png)  
![](images/ranking/tapnin2.png)  
![](images/ranking/tatsunoko.png)    

ランキングAPIでは本日のランキング、今週、全体、先週までの取得が可能です。  
先週のランキングは推移のない確定した情報を返します。  
これらのデータや、プレイヤーの **ランキングの推移を利用してインセンティブをあたえたり**、 **リーグ戦を表現** することもできます。  

<a name="2.4"></a>

### 4. 追い抜き通知

友だちのプレイヤー（※）のスコアを追い抜いたり、追いぬかれたりするとお知らせ機能で対象のプレイヤーに通知されます。  

![](images/ranking/notice.png)  

※Lobiにログイン済（連携済）で、Lobiのアカウントで相互フォローしているプレイヤー

<a name="3"></a>

## 導入済みアプリケーションの紹介

以下の導入済みアプリよりLobi Ranking SDKを体験することができます。  


- <a href="https://itunes.apple.com/jp/app/id654858084?mt=8" target="_blank">タップ忍者２</a>  
<a href="https://itunes.apple.com/jp/app/id654858084?mt=8" target="_blank">![](images/ranking/tapnin2.png)</a>  
App Store Best of 2012で入賞したあのタップ忍者の続編がついに登場じゃ!!!!ハマりすぎに要注意じゃ！！  

- <a href="https://itunes.apple.com/jp/app/id655517893?mt=8" target="_blank">すぐツモ</a>  
<a href="https://itunes.apple.com/jp/app/id655517893?mt=8" target="_blank">![](images/ranking/sugutsumo.jpg)</a>  
1分でツモォ！？  
今すぐツモって点棒ざくざく！！  
速攻タイプの麻雀ゲームが登場！  


- <a href="https://itunes.apple.com/jp/app/id649640491?mt=8" target="_blank">英雄になりたい！ダッシュ</a>  
<a href="https://itunes.apple.com/jp/app/id649640491?mt=8" target="_blank">![](images/ranking/herodash.jpg)</a>  
登録不要&無料で楽しめる、指一本で遊ぶ  
新感覚のバトル×ジャンプアクションゲーム！！  

- <a href="https://itunes.apple.com/jp/app/id687816209?mt=8" target="_blank">タツノコウォーズ【ランナーアクションゲーム】</a>  
<a href="https://itunes.apple.com/jp/app/id687816209?mt=8" target="_blank">![](images/ranking/tatsunokoss.jpg)</a>  

あの『ガッチャマン』や『ヤッターマン』などのタツノコヒーローが登場する爽快ランナーアクションゲームがiPhoneアプリで登場!!ヒーローのレベルをあげると、攻撃もできるようになるぞ！
『ガッチャマンクラウズ』の一ノ瀬はじめもコラボ参戦！

<a name="4"></a>
## Lobi SDK導入までのフロー

- [Lobi SDK導入フロー(iOS)](./iOS-Introduction-LobiSDK)
- [Lobi SDK導入フロー(Android)](./Android-Implement-Native-SDK)
- [Lobi ランキングの実装・導入方法(iOS)](./iOS-Implement-LobiRankingSDK)  
- [Lobi ランキングの実装・導入方法(Android)](./Android-LobiRankingSDK-Docs)
- [Unity向けLobi ランキングの実装・導入方法(iOS)](./iOS-Implement-LobiRankingSDK-Unity)
- [Unity向けLobi ランキングの実装・導入方法(Android)](./Android-Implement-LobiRankingSDK-Unity)

----

<a name="5"></a>
# 他のフレームワークの紹介

## Lobi チャット

ゲームの中で使えるチャットツールを提供します。  

[Lobi チャットでできる事をもっと詳しく！](./About-LobiChatSDK)  

## Lobi Rec

ゲーム実況録画機能を提供します。  

[Lobi Recでできる事もっと詳しく！](./About-LobiRecSDK)  


