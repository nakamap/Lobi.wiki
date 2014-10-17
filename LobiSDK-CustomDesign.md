# カスタムデザイン

## iOS


![](images/modularize/iOSDesignCustomize.png)  

### ナビゲーションバーの画像を適用する

`LobiCore.bundle`に以下のファイルを追加してください。

- `lobi_bg_actionbar.png`
- `lobi_bg_actionbar@2x.png`
- `lobi_bg_actionbar-568h@2x.png`
- `lobi_bg_actionbar-ipad.png`
- `lobi_bg_actionbar-ipad@2x.png`

ゲームの画面に従って以下のサイズで作成してください。

- iPhone
	- portrait  : 320x44, 640x88
	- landscape : 480x34, 960x68, 1136x68
- iPad 
	- portrait  : 768x44, 1536x88
	- landscape : 1024x44, 2048x88

----

### 背景画像を適用する

`LobiCore.bundle`に以下のファイルを追加してください。

- `lobi_bg_screen.png`
- `lobi_bg_screen@2x.png`
- `lobi_bg_screen-568h@2x.png`
- `lobi_bg_screen-ipad.png`
- `lobi_bg_screen-ipad@2x.png`

ゲームの画面に従ってサイズを作成してください。

- iPhone
	- portrait  : 320x480, 640x960, 640x1136
	- landscape : 480x320, 960x640, 1136x640
- iPad 
	- portrait  : 768x44, 1536x88
	- landscape : 1024x44, 2048x88


### オペークデザインの適用

ストレッチしても問題ないデザインの場合、以下２点の画像のみ追加してください。（引き延ばして表示されます）

- `lobi_bg_actionbar.png`
- `lobi_bg_screen.png`

----

### 動画投稿画面ボタン

動画投稿画面のボタンデザインは`LobiRec.bundle`内の以下ファイルを差し替えることでカスタムデザインが適用されます。

「プレイ動画を投稿」ボタン

- `btn_green_sub_off.png`
- `btn_green_sub_off@2x.png`

「みんなのプレイ動画をみる」「ヘルプ」ボタン

- `btn_s_sub.png`
- `btn_s_sub@2x.png`


