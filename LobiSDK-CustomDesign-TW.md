# 自訂樣式

## iOS


![](images/modularize/iOSDesignCustomize.png)  

### 套用導覽列的圖片

請將以下的檔案新增至`LobiCore.bundle`。

- `lobi_bg_actionbar.png`
- `lobi_bg_actionbar@2x.png`
- `lobi_bg_actionbar-568h@2x.png`
- `lobi_bg_actionbar-667h@2x.png`
- `lobi_bg_actionbar@3x.png`
- `lobi_bg_actionbar-ipad.png`
- `lobi_bg_actionbar-ipad@2x.png`

請依照遊戲的畫面並使用以下的尺寸來建立。

- iPhone
	- portrait  : 320x44, 640x88, 750x88, 1242x132
	- landscape : 480x34, 960x68, 1136x68, 1334x64, 2208x132
- iPad 
	- portrait  : 768x44, 1536x88
	- landscape : 1024x44, 2048x88

----

### 套用背景圖片

請將以下的檔案新增至`LobiCore.bundle`。

- `lobi_bg_screen.png`
- `lobi_bg_screen@2x.png`
- `lobi_bg_screen-568h@2x.png`
- `lobi_bg_screen-667h@2x.png`
- `lobi_bg_screen@3x.png`
- `lobi_bg_screen-ipad.png`
- `lobi_bg_screen-ipad@2x.png`

請依照遊戲的畫面來建立尺寸。

- iPhone
	- portrait  : 320x480, 640x960, 640x1136, 750x1334, 1242x2208
	- landscape : 480x320, 960x640, 1136x640, 1334x686, 2208x1110
- iPad 
	- portrait  : 768x1024, 1536x2048
	- landscape : 1024x768, 2048x1536


### 套用不透明樣式

若是圖片延展也不影響的樣式，請新增以下兩張圖片就好。（圖片將延展開來顯示）

- `lobi_bg_actionbar.png`
- `lobi_bg_screen.png`

----

### 影片上傳頁面按鈕

影片上傳頁面的按鈕樣式可透過替換`LobiRec.bundle`內的以下檔案來套用自訂樣式。

「上傳遊戲實況影片」的按鈕

- `btn_green_sub_off.png`
- `btn_green_sub_off@2x.png`

「觀看大家的遊戲實況影片」「協助」按鈕

- `btn_s_sub.png`
- `btn_s_sub@2x.png`


## Android

### 套用導覽列的圖片

請替換包含於函式庫專案LobiCore裡的一個叫`lobi_bg_actionbar`的drawable資源。預設值為以下的兩個檔案。

 - `LobiCore/res/drawable-hdpi/lobi_bg_actionbar.png`
 - `LobiCore/res/drawable-xhdpi/lobi_bg_actionbar.png`

----

### 變更導覽列的文字顏色
 - 影片上傳頁面、社群網站登入頁面、協助頁面
   - 請於`lobi_action_bar_content_backable.xml`的`TextView`處，指定`android:textColor`。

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

 - 影片一覽頁面、影片資訊頁面
    - 請於`lobi_action_bar_content_menu.xml`的`TextView`處，指定`android:textColor`。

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

### 套用背景圖片

編輯包含於函式庫專案LobiCore裡的一個叫`lobi_rec_activity_post_video`的layout資源。由於直式畫面、橫式畫面都有各自專用的圖，故以檔案來說有以下兩種。

 - `LobiRec/res/layout/lobi_rec_activity_post_video.xml`
 - `LobiRec/res/layout-land/lobi_rec_activity_post_video.xml`

要編輯的地方為最外側的`RelativeLayout`元素的`android:background`屬性。

若想套用任意的背景顏色，請於此處指定色碼。

```
android:background="#ff0000"
```

若想套用背景圖片，請另外新增drawable資源後，同樣以`android:backgrouond`來指定。

```
android:background="@drawable/lobi_bg_screen"
```

----

### 影片上傳頁面按鈕

替換包含於函式庫專案LobiCore裡的drawable資源。
以下檔案為對應的資源。檔名有`_on`的圖檔是用於按鈕按下時的外觀顯示。

#### 「上傳遊戲實況影片」的按鈕

 - `LobiCore/res/drawable-hdpi/lobi_btn_s_green.9.png`
 - `LobiCore/res/drawable-hdpi/lobi_btn_s_green_on.9.png`
 - `LobiCore/res/drawable-xhdpi/lobi_btn_s_green.9.png`
 - `LobiCore/res/drawable-xhdpi/lobi_btn_s_green_on.9.png`

#### 「觀看大家的遊戲實況影片」「協助」按鈕

 - `LobiCore/res/drawable-hdpi/lobi_btn_s_white.9.png`
 - `LobiCore/res/drawable-hdpi/lobi_btn_s_white_on.9.png`
 - `LobiCore/res/drawable-xhdpi/lobi_btn_s_white.9.png`
 - `LobiCore/res/drawable-xhdpi/lobi_btn_s_white_on.9.png`
