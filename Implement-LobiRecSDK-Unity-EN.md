
# Unity Lobi Rec SDK

![](images/modularize/rec-common14.png)  

- [Requirements](#h1-intro)
- [Installing - Android Unity](#h1-how-to-install)
	- [Importing](#h2-import-unitypackage)
    - [Put LobiRec Prefab](#h2-put-prefab)
    - [Building and Testing](#h2-how-to-build)
    
- [Implementing Recording Feature](#h1-implementaion)  
	- [Start and Stop Recording](#h2-how-to-record)
	- [Post the Recorded Video](#h2-how-to-post)
	- [Video List](#h2-how-to-list)
- [FAQ](#h1-faq)
    - [Upgrading from older than version 5.3.0](#h2-transfer-530)
    - [Recorded sound pitch is something wrong](#h2-output-sampling-rate)
    - [Not all Unity camera objects works](#h2-camera-script-problem)
    - [I got UNEXPECTED TOP-LEVEL EXCEPTION when building my project](#h2-multiple-dex-files-define)
    - [The resolution setting of Unity doesn’t work on recorded videos](#h2-output-screen-resolution)
    - [How to share the video with niconico.com?](#h2-share-with-niconico)
    - [About Multithreaded rendering support](#h2-multithreaded-rendering)



***************************************************************

Thank you for using Lobi.
When you have any question, feel free to contact us!
[info@lobi.co](mailto:info@lobi.co?subject=Unity%20LobiRecSDK%20for%20Android)

***************************************************************


## Notes for Android




- Set the recording feature **DISABLED** by default, and let a player turn on/offthe feature.
- Check the device is supported or not (see `LobiRecBridge.IsSupported()` bellow,) 
  and on unsupported devices, force to set the recording feature disabled.
- Always use `LobiRecBridge.IsSupported()` to check if the device is supported, 
  and don’t save and reuse the returned supporting value in the storage.
- [Tested Devices](./Android-Unity-Support-Devices)  




## Requirements

LobiRecSDK provides the recording feature for your iOS/Android app.

iOS
- Supported OS: iOS 5.1 or later
- Supported Architecture: armv7, armv7s, arm64

Android
- Supported OS: Android 4.1 or later
- Minimum supported OS: Android 2.2 (Only playing a video)
- Recommended OS: Unity: 4.3 or later
- Tested Devices: [List](./Android-Unity-Support-Devices)  
- Files and Data for getting started  
    - Lobi.unitypackage
    - [Client ID](https://github.com/kayac/Lobi/wiki/Android-Introduction-LobiSDK-EN#3.2);

### Importing

 - Import `LobiCore` and `LobiRec` into your project, which are packed in `Lobi.unitypackage`.

iOS

If you don’t use LobiRec and LobiRanking, please remove unused LobiRanking/LobiRec files from imported files list.

ex) LobiRec and common files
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

Android
 -  Set client id in `AndroidManifest.xml`.
 - See: [Lobi SDK Guide for Unity Android Apps](./Android-Implement-Unity-SDK-EN)
 



<a name="h2-put-prefab"></a>

### Put LobiRec Prefab

Put `Assets/LobiSDK/Scripts/LobiRec.prefab` in a first scene, when your game starts.  
LobiRec has a sample GUI to test the recording feature.
Attach `LobiRecScene/LobiRecScene.cs` to an object (eg. Main Camera).

<a name="h2-how-to-build"></a>

### Building and Testing

iOS

Please select [Edit]-[Lobi Settings] and you’ll see Lobi Settings panel in Inspector.

![](images/modularize/unity-inspector.png)

Input “1) cliendID、accountBaseName” and  check “iOS enabled”

Import .bundle files and .framework files into your project "Assets/Plugins/Lobi/iOS".

| SDK | necessary files |
|:-----------|:------------|
| All | LobiCore.framework、LobiCore.bundle |
| REC | LobiRec.framework、LobiRec.bundle |
| Ranking | LobiRanking.framework、LobiRanking.bundle |

iOS-Localize

Lobi SDK supports English/Japanese/Korean/Zh-hans.
 
ex) support Korean
Add `InfoPlist.strings` into your Xcode project.

![](images/chat/infoplist_string01.png)

Select `InfoPlist.strings` and Open the File inspector in Xcode.In the Localization section, click the Localize button and select `Korean`.

![](images/chat/infoplist_string02.png)



iOS-Unity5
- Lobi SDK is not supported Metal. Please set `[PlayerSettings]-[Other Settings]-[Configuration]-[Graphics API]` to OpenGL2.0
- Put -fno-objc-arc in the compile flags of the `.m files` within `[Assets]-[Plugins]-[iOS]`folder (`[Inspector]-[Platform settings]-[Compile flags]`)
- Please set `[Edit]-[Project Settings]-[Audio]` - `[Sample Rate]` to `44100`

Andoird

- Please set `[Player Settings]-[Device Filter]` to `FAT`

That's all for importing LobiRec.
Build and test the recording feature in your game.
(On Unity 4.2, your project needs to be exported to Eclipse)



> **NOTE**  
> It is better to change client id. If not your developing playing movie may be watched from the other Lobi developers.

<a name="h2-set-client-id"></a>



<a name="h1-implementaion"></a>

## Implementing Recording Feature

<a name="h2-how-to-record"></a>

### Start and Stop Recording

 Common API with iOS and Android

```csharp

using Kayac.Lobi.SDK;
...

public class RecWrapper : object {

    void StartRecoding() {
        LobiRecBridge.SetMicEnable(true);          // Setting for voice overlay
        LobiRecBridge.SetMicVolume(2.0f);          // Setting for the microphone recording level
        LobiRecBridge.SetGameSoundVolume(0.2f);    // Setting for the game sounds recording level
    
        LobiRecBridge.SetCapturePerFrame(3);    // Setting for parameter. If set 3, LobiRec captures on every 3 frames.

        LobiRecBridge.StartCapturing();         // Start recording
    }

    void StopRecoding() {
        LobiRecBridge.StopCapturing();          // Stop recording
    }
}

```

<a name="h2-how-to-post"></a>

### Post the Recorded Video

 Common API with iOS and Android

```csharp

using Kayac.Lobi.SDK;
...

public class RecWrapper : object {

    void PresentLobiPost(){
        LobiRecBridge.PresentLobiPost(
            "sample title",          // Video Title
            "sample description",    // Video Description
            123,                     // Score
            "Score Category"         // Score Category
        );
    }
}

```
#### Score Category

You can manage videos by Score Categories.
For example, when you use the stage name as a Score Category:
- It displays the stage name of the video in the player page
- It filters videos by the stage name (ex. [Game:"姫ヒャク" Stage:"1-1 はじまりの戦い" Video List](https://play.lobi.co/videos?app=e016a23f2ca26edc59868593c4545e2be04236e2&category=1))
- **It sorts videos in a stage by scores**

Category feature is managed in [Developer Site](http://developer.lobi.co/en).
(Login and select your App, and click "Add Category" button below in the REC section.)

- `Category Name`: used as the label in the player page
- `Category ID`: used as a parameter of `LobiRecBridge.PresentLobiPost`

You can use the csv file to import multiple categories.

## Gameplay Metadata

You can add various information to a video, which are called "Gameplay Metadata" here.
Gameplay metadata are flexible and very useful to search videos, but not to sort videos by values.

see: [Gameplay Metadata](https://github.com/kayac/Lobi/wiki/Lobi-VideoMetaData-EN)

We highly recommend you to use these metadata.
It will help you to implement the curation system of the videos to players, which gives the most valuable videos at the best timing.


<a name="h4-video-post-callback"></a>
#### Post Video Callback

When a player post or close the Post Video Screen, 
LobiRec sends a JSON message through your registered callback method.

```java
public class SampleScene : MonoBehaviour {

    void Start () {
        // Register your callback method
        LobiRecBridge.RegisterDismissingPostVideoViewNotification(
            name,
            "DismissingPostVideoViewCallback"
        );
    }

    void DismissingPostVideoViewCallback(string message)
    {
        // Example JSON message:
        // {"try_post": 1, "twitter_share": 1, "facebook_share": 0, "youtube_share": 0, "nicovideo_share": 0}
        // If "try_post=1", a player chose to post his/her video. Otherwise, he/she canceled it.
        // If "twitter_share=1", a player chose to share with Tiwtter.
        Debug.Log(message);
    }
}
```


<a name="h2-how-to-list"></a>

### Video List

Common API with iOS and Android  

```csharp

using Kayac.Lobi.SDK;
...

public class RecWrapper : object {

    void PresentLobiPlay(){
        LobiRecBridge.PresentLobiPlay();
    }
}

```

To filter videos, set parameters as below.

```
LobiRecBridge.PresentLobiPlay(string userExid, string category, bool letsplay, string metaJson)
```
Filtering Examples:

 - Video list of the specified user (exid="foo")
   -  `LobiRecBridge.PresentLobiPlay("foo", "", false, "")`
 - Video list of score category (id="bar")
   - `LobiRecBridge.PresentLobiPlay("", "bar", false, "")`
 - Voice overlayed video list
   -  `LobiRecBridge.PresetnLobiPlay("", "", true, "")`
 - Video list of [Gameplay metadata](https://github.com/kayac/Lobi/wiki/Lobi-VideoMetaData-EN)
   - `LobiRecBridge.PresetnLobiPlay("", "", false, "{\"stage\":\"Deep Forest\",\"boss\":\"Red Dragon\"}")`


<a name="h1-faq"></a>

## FAQ

<a name="h2-transfer-530"></a>

### Upgrading from older than version 5.3.0

 - see: [Transfer Guide](https://github.com/kayac/Lobi/wiki/transfer-5.3.0) *Japanese*

<a name="h2-output-sampling-rate"></a>

### Recorded sound pitch is something wrong

On Unity 4, LobiRec SDK for iOS needs to change the value of `AudioSettings.outputSampleRate`.
But for Android, don’t change this value.

```csharp
        #if UNITY_IOS || UNITY_IPHONE
		AudioSettings.outputSampleRate = 44100;
        #endif
```

<a name="h2-camera-script-problem"></a>

### Not all Unity camera objects works

Attach `Assets/LobiSDK/Scripts/LobiRecCamera.cs` to all of Cameras.

<a name="h2-multiple-dex-files-define"></a>


### I got UNEXPECTED TOP-LEVEL EXCEPTION when building my project

When you execute building, the following error message is printed as`stderr`.

```
UNEXPECTED TOP-LEVEL EXCEPTION:
java.lang.IllegalArgumentException: already added: Landroid/support/v4/accessibilityservice/AccessibilityServiceInfoCompat$AccessibilityServiceInfoIcsImpl;
```
Your project has multiplue `android-support-v4.jar`.  
Please delete `Android/LobiCore/libs/android-support-v4-r13.jar`, and build it again.

If your app crashes when the screen of LobiRec is displayed, your `android-support-v4.jar` may be old version.
Please update `android-support-v4.jar`.

http://developer.android.com/tools/support-library/setup.html



<a name="h2-output-screen-resolution"></a>

### The resolution setting of Unity doesn’t work on recorded videos

Following method changes the screen resolution of your app:

```csharp
Screen.SetResolution(width, height, true);
```

In such case, please call the following LobiRec method **before** the instanciation of LobiRec prefab.

```csharp
LobiRec.SetResolution(width, height);
```

If LobiRec prefab had been already instanciated in whichever scene,this setting doesn’t work.

<a name="h2-share-with-niconico"></a>

### How to share the video with niconico.com?

see: [LobiSDK FAQ](./LobiSDK-FAQ#1.2)

<a name="h2-multithreaded-rendering"></a>

### About multithreaded rendering support

LobiRec supports Multithreaded rendering feature of Unity 4.5.3 or later.
Please uncomment the first line of `LobiRec.cs` which is attached to LobiRec prefab.
