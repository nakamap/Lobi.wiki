# Android 原生 Lobi Rec SDK 導入流程說明書

#### 將Lobi SDK新增至應用程式的流程
有關將Lobi SDK新增至應用程式的流程，請參照 [將Lobi SDK安裝至Android原生應用程式的流程](https://github.com/kayac/Lobi/wiki/Android-Implement-Native-SDK-TW) 。

※ 無須初始化(呼叫LobiCore.setup)。
取而代之的是需要呼叫LobiRecNative.setup(安裝流程1)。
<br>

#### 錄影處理的安裝流程
要使用的函式庫為`LobiRec/libs/(armeabi-v7a|x86|armeabi)/liblobirecnative.so`。由於Rec SDK不支援x86, armeabi的裝置，故x86, armeabi版函式庫，只能使用下述用來顯示上傳影片一覽的函式(但即使呼叫其它函式也不會對執行造成影響)。  
`liblobirecnative.so`的標頭檔案為`LobiRecNative.h`。

安裝流程如下所述。

1. 用一開始被呼叫出的Activity來呼叫`LobiRecNative.setup(Activity activity)`(※1)。
2. 為了設定繪圖處理，再利用__GL線程__呼叫`LobiRec_initCapture(int width, int height)`(`width`, `height`為繪圖區域的大小)。
3. GL線程在開始以及結束畫格繪製時，都會如以下呼叫函式。
```
//畫格繪製函式
render() {
    LobiRec_cameraPreRender(); //開始畫格繪製時呼叫

    //
    // 畫格繪製處理
    //

    LobiRec_onEndOfFrame();  //結束畫格繪製時呼叫
}
```

※ 在2.中，會透過通訊來取得裝置是否支援錄影功能的訊息。若有支援，下述的`LobiRec_isSupported()`會在通訊後返還true值。  
以下的流程4、5中，請先確認`LobiRec_isSupported()`的值為true再進行。

4\. 錄影開始時呼叫`LobiRec_initOpenSLAudio(int sampleRate)`、`LobiRec_startCapture()`(※2)。  
5\. 錄影結束時呼叫`LobiRec_stopCapture()`。

---
※1 若使用NativeActivity，需要如下述般安裝繼承了NativeActivity的Activity。

```
import com.kayac.lobi.sdk.rec.nativeinterface.LobiRecNative;

import android.app.NativeActivity;
import android.os.Bundle;

public class MainActivity extends NativeActivity {    
    static {
        System.loadLibrary("lobirecnative");
    }
    
    @Override
    public void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        LobiRecNative.setup(this);
    }
}
```

※2 呼叫`LobiRec_initOpenSLAudio`前產生的AudioPlayer會造成播放的語音不被錄下。處理錄音的AudioPlayer必須在呼叫`LobiRec_initOpenSLAudio`後產生。


<br>
#### 其它設定

* 判定是否為支援錄影功能的裝置。
```
bool LobiRec_isSupported();
```

* 設定麥克風是否可在錄影時輸入。
```
void LobiRec_setMicEnable(bool enabled);
```

* 設定麥克風的音量。`volume`在1.0的時候為100%(1.5則為150%)。
```
void LobiRec_setMicVolume(double volume);
```

* 設定遊戲音效的音量。`volume`在1.0的時候為100%。
```
void LobiRec_setGameSoundVolume(double volume);
```

* 開啟用來上傳錄好影片的Activity。返還的值為Activity是否已開啟。
```
bool LobiRec_openPostVideoActivity(
    char* title,
    char* postDescription,
    long postScore,
    char* postCategory,
    char* postMetadata
);
```

* 開啟用來顯示已上傳影片清單的Activity。返還的值為Activity是否已開啟。
```
bool LobiRec_openLobiPlayActivity(
    char* userExid,
    char* category,
    bool letsplay,
    char* metaJson
);
```

<br>
以下為呼叫方式的參考範例。
    
```
// 錄影開始時呼叫的函式
void startCapturing() {
    if (!LobiRec_isSupported()) {
        LOGW("未支援錄影功能");
        return;
    }
    
    LobiRec_setMicEnable(true);
    LobiRec_setMicVolume(1.0);
    LobiRec_setGameSoundVolume(0.5);
    LobiRec_initOpenSLAudio(24000);
    LobiRec_startCapture();
}

// 呼叫影片上傳畫面的函式
bool openPostVideActivity() {
    return LobiRec_openPostVideoActivity(
        "標題",
        "說明",
        0,
        "類別",
        ""
    );
}

// 查看已上傳影片一覽的函式
bool LobiRec_openLobiPlayActivity() {
    return LobiRec_openLobiPlayActivity(
        "",
        "類別",
        false,
        ""
    )
}
```