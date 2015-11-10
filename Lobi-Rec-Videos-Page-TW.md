# 關於LobiRec影片一覽頁面

## 特輯影片功能

自v6.4.0版本開始，可藉由設定特輯影片，來顯示可前往具有任意背景資料之影片一覽頁面的橫幅廣告。

如此一來便能顯示像是限時任務之類的橫幅廣告，並且僅會顯示該任務的攻略影片等。

範例：顯示「週五任務」的橫幅廣告時
![](images/rec/event_movie.png)  

### Step 1: 註冊背景資料

使用此功能需要事先在註冊背景資料的時候將id設定好。

請參閱下列的網頁來註冊背景資料。


[註冊ex_id到背景資料](https://github.com/kayac/Lobi/wiki/Lobi-VideoMetaData-TW#%E3%83%A1%E3%82%BF%E3%83%87%E3%83%BC%E3%82%BF%E3%81%B8%E3%81%AEex_id%E3%81%AE%E7%99%BB%E9%8C%B2)


### Step 2: 註冊事件

除了背景資料以外，需要另外註冊一個以特輯影片形式來顯示的橫幅廣告。
註冊有下列兩種方式。

1. 從 developer.lobi.co 的應用程式資訊頁面註冊
2. 透過APi註冊

#### 從應用程式資訊頁面註冊

前往developer.lobi.co，並開啟應用程式資訊頁面。

若REC功能為開啟的狀態，頁面上方的選單會顯示「事件編輯」的按鈕。
若REC功能為關閉的狀態，請將它開啟。

點選事件編輯按鈕，便會前往事件編輯頁面。
依照頁面輸入項目後，按下儲存鈕即可完成註冊。

#### 透過API註冊

使用下列API，即可註冊事件。

```
POST https://thanks.lobi.co/1/app_event
```

##### Request Parameters

```
client_secret: [Str] required 應用程式的client_secret 記載於開發商網站的應用程式詳細資訊頁面中。
type         : [Str] 與 required meta_key 相同值
event_id     : [Str] 於註冊 required meta_key 時一併設定的 id
title        : [Str] 事件標題。若不指定，將使用顯示時所對應的meta的value。
image        : [multipart/form-data] required 橫幅廣告用的圖檔。 1Mbyte以下的 jpeg / png / gif 格式圖檔
```

##### Response

```json
  {
    "success": "1"
  }
```

### Step 3: 指定特輯並開啟影片一覽頁面

自客戶端以下列函式指定特輯影片來開啟影片一覽頁面後，就會顯示一個指定到特輯欄的特輯影片橫幅廣告（此為Unity的範例，但cocos-2d等框架也有相同的函式）。

```
LobiRecBridge.PresentLobiPlayWithEventFields(string eventFields)
```
- `eventFields` (必備)
請以下列形式來指定要顯示在特輯欄的項目。
`"type:event_id1,type:event_id2,..."`

#### 範例：上傳時若設定了如以下的背景資料，該情況下指定特輯影片的方法

```
{
  "stage": {
    "value": "Lobi之森",
    "id": 101
  },
  "party": [
    {
      "value": "小貓",
      "id": 1
    },
    {
      "value": "魯道夫",
      "id": 25
    },
    {
      "value": "奈緒美",
      "id": 1023
    }
  ]
}
```

- 若 eventFields 為 `”stage:101"` ：

`關卡`為`Lobi之森`的影片特輯欄

就會顯示出來。

- 若 eventFields 為 `”party:1,party:25”` ：

`隊伍`中含有`小貓`的影片特輯欄

`隊伍`中含有`魯道夫`的影片特輯欄

上列兩者的特輯欄就會顯示出來。

（若沒有任何影片符合特輯條件，該欄就不會顯示出來）
