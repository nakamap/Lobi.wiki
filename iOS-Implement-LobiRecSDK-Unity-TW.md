# Unity Lobi Rec SDK 導入流程說明書

- [使用LobiSDK v5.3.3以下版本時](./iOS-Implement-LobiRecSDK-Unity-5-2-TW)  

![](images/modularize/rec-common14.png)  

- [Unity導入準備](#1)
- [安裝步驟 - iOS Unity](#2)
	- [導入至Unity 5](#2.0.1)
	- [新增至Unity專案](#2.1)
    - [建立預製物件](#2.2)
	- [安裝錄影程式碼](#2.3)
	- [安裝顯示遊戲實況影片的分享畫面之程式碼](#2.4)
	- [安裝顯示影片一覽畫面之程式碼](#2.5)
- [自動設定Xcode專案](#3)
- [LobiSDK多語系支援](#6)
- [問與答](#7)

----

- [其它框架的安裝及導入](#7)


## 請事先閱讀下列內容

- [Lobi Rec的功用](./About-LobiRecSDK-TW)
- [Lobi SDK的導入前置流程](./iOS-Introduction-LobiSDK-TW)   

<a name="1"></a>

## Unity 導入準備

在LobiRec框架下，可提供iOS應用程式遊戲實況錄影功能。  

- 支援OS: iOS 5.1以上的版本 
- 支援架構: armv7, armv7s, arm64
- 需事先準備的檔案與資料
    - LobiCore框架、組件 (LobiSDK整合框架)
    - LobiRec框架、組件
    - Client ID

### 導入時所須的材料 

- LobiRec.framework  
- LobiRec.bundle  
- LobiCore.framework
- LobiCore.bundle
- Client ID

使用Lobi SDK必須備有Client ID。  
Client ID可自[開發人員專屬頁面](http://developer.lobi.co)取得。  
詳細內容請參照[Lobi SDK的導入前置流程](./iOS-Introduction-LobiSDK-TW)。  

<a name="2"></a>

## 安裝步驟 - iOS Unity

<a name="2.0.1"></a>
### 導入至Unity 5
關於導入至Unity 5一事，請一併參照[LobiSDK Unity5](https://github.com/kayac/Lobi/wiki/LobiSDK-Unity5-TW)。

### Unitypackage的結構

- Lobi.unitypackage  

本文件包囊括了讓LobiSDK與Unity程式連動的檔案。
為了與LobiCore相依，請在所有框架中包含LobiCore*。

（例）使用LobiRec框架時所須的程式碼 

```
- Plugins/iOS/LobiCoreCommon.h
- Plugins/iOS/LobiCoreAPICommon.h
- Plugins/iOS/LobiCoreAPICommon.m
- Plugins/iOS/LobiCoreBridge.h
- Plugins/iOS/LobiCoreBridge.m
- Plugins/iOS/LobiCoreAPIBridge.m
- Plugins/iOS/LobiRecBridge.m
- Scripts/LobiCoreBridge.cs
- Scripts/LobiCoreAPIBridge.cs
- Scripts/LobiRecBridge.cs
- Scripts/LobiRecAPIBridge.cs
- Scripts/LobiRec.cs
- Scripts/LobiRec.prefab
- Scripts/LobiRecCamera.cs
```

<a name="2.1"></a>

### 新增至Unity專案

與一般的文件包相同，請由`Assets->Import Package->Custom Package...`選擇`Lobi.unitypackage`以匯入專案。

<a name="2.2"></a>

### 建立預製物件

請將`Assets/LobiSDK/Scripts/LobiRec.prefab`設置於遊戲最初的頁面。    

檔案中已附上用以操作錄影功能之GUI範例。
請將`LobiRecScene/LobiRecScene.cs`與主鏡頭等裝置進行連結（attach）。

<a name="2.3"></a>

### 安裝錄影程式碼

請將下列程式碼，記述於欲開始錄影及結束錄影處。  

```csharp

using Kayac.Lobi.SDK;
...

public class RecWrapper : object {

    void StartRecoding() {
        LobiRecBridge.SetMicEnable(true);             // 開啟實況用麥克風
        LobiRecBridge.SetMicVolume(1.0f);          // 設定麥克風輸入音量
        LobiRecBridge.SetGameSoundVolume(0.2f);    // 設定遊戲輸入音量
    
        LobiRecBridge.SetLiveWipeStatus(LobiRecBridge.LiveWipeStatus.InCamera);    // 開啟實況用鏡頭
        LobiRecBridge.SetWipePositionX(100.0f);                                    // 設定自裝置左端開始的位置(non-retina)
        LobiRecBridge.SetWipePositionY(100.0f);                                    // 設定自裝置上端開始的位置(non-retina)
        LobiRecBridge.SetWipeSquareSize(100.0f);                                   // 設定子畫面的大小(non-retina)
    
        LobiRecBridge.SetCapturePerFrame(2);    // 設定每幾個畫格數錄影一次。

        LobiRecBridge.StartCapturing();         // 開始錄影
    }

    void StopRecoding() {
        LobiRecBridge.StopCapturing();          // 結束錄影
    }
}

```

<a name="2.4"></a>

### 安裝顯示遊戲實況影片的分享畫面之程式碼

```csharp

using Kayac.Lobi.SDK;
...

public class RecWrapper : object {

    void PresentLobiPost(){
        LobiRecBridge.PresentLobiPost(
            "sample title",          // 設定影片標題。
            "sample description",    // 設定影片資訊。
            123,                     // 設定遊戲得分等項目。
            "Category"               // 設定與得分綁定的類別。
        );
    }
}

```

> **NOTE**  
> 有關類別的詳細資訊請參閱[開發人員專屬頁面](http://developer.lobi.co)。

<a name="2.5"></a>

### 安裝顯示影片一覽頁面之程式碼

```csharp

using Kayac.Lobi.SDK;
...

public class RecWrapper : object {

    void PresentLobiPlay(){
        LobiRecBridge.PresentLobiPlay();
    }
}

```

<a name="3"></a>

### 自動設定Xcode專案
選擇Unity選單的 [Edit]-[Lobi Settings] 後，Lobi設定頁面即會顯示於Inspector處。

![](images/modularize/unity-inspector.png)

輸入「1) cliendID、accountBaseName」，勾選「2) [iOS enabled]」並將Xcode專案輸出後，
將會自動執行過去於LobiSDK v5.3.3以下版本中必須自行設定的「新增至Xcode專案」與「安裝程式 - Lobi SDK初始化處理」。

然而，若要自動執行「新增LobiRec框架」，則必須事先將所須的組合檔案與框架檔案匯入到Unity專案的"Assets/Plugins/Lobi/iOS"。

| SDK | 所須的檔案 |
|:-----------|:------------|
| 全部 | LobiCore.framework、LobiCore.bundle |
| REC | LobiRec.framework、LobiRec.bundle |
| 排行榜 | LobiRanking.framework、LobiRanking.bundle |

- `clientID` (必備)  
請指定由開發人員專屬頁面([http://developer.lobi.co](http://developer.lobi.co))所取得的ID。

- `accountBaseName` (必備)  
註冊LobiSDK時所使用的預設使用者名稱。  
當使用者名稱重複時。將會自動變更為不同的使用者名稱。  
例如，當`accountBaseName`取名為「勇者」時，使用者名稱將會變更為「勇者1」、「勇者2」、「勇者3」……以此類推。
製作的應用程式存有帳號概念時，建議將該帳號名稱取為`accountBaseName`。
若應用程式並無帳號概念，也可以輸入固定值。 

> **NOTE**  
> 匯入 Lobi.unitypackage 檔案時，若將不使用的SDK檔案匯入，將可能在組建Xcode專案的時候發生錯誤。若不慎匯入，請將它們從Unity專案中刪除。
>
| 不使用的SDK | 刪除的檔案 |
|:-----------|:------------|
| REC | 檔名含有「LobiRec」的檔案 |
| 排行榜 | 檔名含有「LobiRanking」的檔案 |

> **NOTE**  
> 由於在應用程式內改寫`main.mm`的`AppControllerClassName`數值時，將造成Lobi的初始化處理等不會被執行，故將無法使用Lobi的功能。屆時請將Xcode專案的`Libraries/LobiUnityAppController.mm`內部處理，手動新增到適當的位置。
> 
> 

<a name="3.1"></a>

### 顯示測試按鈕

勾選Lobi設定頁面中的「3) [Enable test buttons]」，並於頁面上建立有"Assets/LobiSDK/Scripts/LobiTestButton"預製物件的狀態下，輸出Xcode專案後，Lobi測試用的按鈕就會顯示於遊戲畫面上。

![](images/modularize/unity-test.png)

<a name="6"></a>

## LobiSDK多語系支援

LobiSDK目前支援日文與英文的顯示。
當遊戲為純日文，而該遊戲內的LobiSDK卻僅顯示英文時，必須變更所導入之專案本身的預設語言。

如下圖所示，從TARGET的Info頁籤，將`Localization native development region`的數值設定為`Japan`，並且將`Localizations`的數值更改為`Japanese`後即可支援。

變更預設語言也無法顯示日文的LobiSDK時，請在專案內新增`InfoPlist.strings`。

![](images/chat/infoplist_string01.png)

開啟Xcode右方的公用程式，執行`InfoPlist.strings`在地化。

![](images/chat/infoplist_string02.png)

新增完畢的InfoPlist.strings將會依照各語言建立。

![](images/chat/infoplist_string03.png)

<a name="7"></a>

## 問與答
- [問與答](./LobiSDK-FAQ-TW)  

----

<a name="8"></a>

## 其他框架的安裝及導入

- [Lobi Ranking的安裝及導入(iOS)](./iOS-Implement-LobiRankingSDK-Unity-TW) 
