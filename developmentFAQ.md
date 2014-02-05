----

[1 ゲーム録画におけるガイドライン](#1)<br />


----

<a name="wiki-1"></a>

## 1 ゲーム録画におけるガイドライン

アプリ制作のガイドラインとして以下に留意して実装をしてください。  
[https://developer.apple.com/appstore/resources/approval/guidelines.html#privacy](https://developer.apple.com/appstore/resources/approval/guidelines.html#privacy)  

抜粋    
17.1 プライバシー(Privacy)  
アプリでは、事前に、どのように、どこのデータが使用されるかに関する情報へのアクセスを、ユーザーの許可を得なければ、データを送信することはできません  

17.1: Apps cannot transmit data about a user without obtaining the user's prior permission and providing the user with access to information about how and where the data will be used  

LobiRecSDKでは、録画されたデータを"送信する前"に以下URL利用規約の同意を得ます。  
[http://play.lobi.co/video/terms.html](http://play.lobi.co/video/terms.html)  

この他に、事前にユーザの許可を得ること無くゲームを録画することも17.1ガイドラインに抵触します。  
録画を開始する前までに、ユーザに当該ゲームシーンが録画されることを通知し、これに同意できない場合は録画をしないゲームプレイが可能になるよう実装してください。  

<img src="images/rec/conflict_guideline.png" />  
