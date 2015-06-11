# カスタムデザイン

## iOS


![](images/modularize/iOSDesignCustomize.png)  

### ナビゲーションバーの画像を適用する

`LobiCore.bundle`に以下のファイルを追加してください。

- `lobi_bg_actionbar.png`
- `lobi_bg_actionbar@2x.png`
- `lobi_bg_actionbar-568h@2x.png`
- `lobi_bg_actionbar-667h@2x.png`
- `lobi_bg_actionbar@3x.png`
- `lobi_bg_actionbar-ipad.png`
- `lobi_bg_actionbar-ipad@2x.png`

ゲームの画面に従って以下のサイズで作成してください。

- iPhone
	- portrait  : 320x44, 640x88, 750x88, 1242x132
	- landscape : 480x34, 960x68, 1136x68, 1334x68, 2208x132
- iPad 
	- portrait  : 768x44, 1536x88
	- landscape : 1024x44, 2048x88

----

### 背景画像を適用する

`LobiCore.bundle`に以下のファイルを追加してください。

- `lobi_bg_screen.png`
- `lobi_bg_screen@2x.png`
- `lobi_bg_screen-568h@2x.png`
- `lobi_bg_screen-667h@2x.png`
- `lobi_bg_screen@3x.png`
- `lobi_bg_screen-ipad.png`
- `lobi_bg_screen-ipad@2x.png`

ゲームの画面に従ってサイズを作成してください。

- iPhone
	- portrait  : 320x480, 640x960, 640x1136, 750x1334, 1242x2208
	- landscape : 480x320, 960x640, 1136x640, 1334x750, 2208x1242
- iPad 
	- portrait  : 768x1024, 1536x2048
	- landscape : 1024x768, 2048x1536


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


## Android

### ナビゲーションバーの画像を適用する

ライブラリプロジェクトLobiCoreに含まれている、`lobi_bg_actionbar`というdrawableリソースを差し替えてください。デフォルトでは、以下の2ファイルです。

 - `LobiCore/res/drawable-hdpi/lobi_bg_actionbar.png`
 - `LobiCore/res/drawable-xhdpi/lobi_bg_actionbar.png`

----

### ナビゲーションバーの文字色を変更する
 - 動画投稿画面・SNSログイン画面・ヘルプ画面
   - `lobi_action_bar_content_backable.xml`の`TextView`に、`android:textColor`を指定してください。

```
<TextView
    android:id="@+id/lobi_action_bar_title"
    android:layout_width="0dp"
    android:layout_height="wrap_content"
    android:layout_weight="1.0"
    android:layout_gravity="center_vertical"
    android:layout_marginRight="@dimen/lobi_margin_high"
    android:singleLine="true"
    style="@style/lobi_textview_white_very_large_twoline"
    android:textColor="#00f" />
```

 - 動画一覧画面・動画詳細画面
    - `lobi_action_bar_content_menu.xml`の`TextView`に、`android:textColor`を指定してください。

```
<TextView
    android:id="@+id/lobi_action_bar_title"
    style="@style/lobi_textview_white_very_large_twoline"
    android:layout_width="0dp"
    android:layout_height="wrap_content"
    android:layout_gravity="center_vertical"
    android:layout_marginRight="@dimen/lobi_margin_high"
    android:layout_weight="1.0"
    android:singleLine="true"
    android:textColor="#0f0" />
```

----

### 背景画像を適用する

ライブラリプロジェクトLobiRecに含まれている、`lobi_rec_activity_post_video`というlayoutリソースを編集します。縦画面用・横画面用のそれぞれがあるので、ファイルで言うと以下2つです。

 - `LobiRec/res/layout/lobi_rec_activity_post_video.xml`
 - `LobiRec/res/layout-land/lobi_rec_activity_post_video.xml`

編集する箇所は、いちばん外側の`RelativeLayout`要素の、`android:background`プロパティです。

任意の背景色を適用したい場合は、こちらにカラーコードを指定してください。

```
android:background="#ff0000"
```

背景画像を適用したい場合は、別途drawableリソースを追加した上で、同じく`android:backgrouond`で指定してください。

```
android:background="@drawable/lobi_bg_screen"
```

----

### 動画投稿画面ボタン

ライブラリプロジェクトLobiCoreに含まれているdrawableリソースを差し替えます。
以下のファイルが対応しています。`_on`と付いている画像ファイルは、ボタンを押し込んだ時の見た目に使われます。

#### 「プレイ動画を投稿」ボタン

 - `LobiCore/res/drawable-hdpi/lobi_btn_s_green.9.png`
 - `LobiCore/res/drawable-hdpi/lobi_btn_s_green_on.9.png`
 - `LobiCore/res/drawable-xhdpi/lobi_btn_s_green.9.png`
 - `LobiCore/res/drawable-xhdpi/lobi_btn_s_green_on.9.png`

#### 「みんなのプレイ動画をみる」「ヘルプ」ボタン

 - `LobiCore/res/drawable-hdpi/lobi_btn_s_white.9.png`
 - `LobiCore/res/drawable-hdpi/lobi_btn_s_white_on.9.png`
 - `LobiCore/res/drawable-xhdpi/lobi_btn_s_white.9.png`
 - `LobiCore/res/drawable-xhdpi/lobi_btn_s_white_on.9.png`
