# Android Cocos2d-x Lobi Rec SDK implementation guide

![](images/modularize/rec-common09.png)  

- [Preparation of Cocos2d-x implementation](#1)
- [Implementation in Cocos2d-x](#2)
- [Implementing Program - Initializing Lobi SDK ](#3)
- [Implementing Program - Start/End recording](#4)
- [Implementing Program - Sharing play video](#5)
- [Implementing Program - Replay video list](#6)
- [Implementing Program - Notification control](#7)
- [Implementing Program - About categories](#8)
- [Implementing Program - About Meta information](#9)
- [FAQ](#10)

***************************************************************

For any questions on Lobi RecSDK implementation, Please send us your query by e-mail. 
We will respond to all queries.

Cotact information: [info@lobi.co](mailto:info@lobi.co?subject=Cocos2d%2dx%20LobiRecSDK%20for%20Android)

***************************************************************

## Introduction

- [Steps of Lobi SDK implementation](./Android-Introduction-LobiSDK-EN)

##  Notes on Android 

- **Disable the recording fuction as default setting** and let users can able to change enable/ disable the recording.
- Scrape the device to confirm the recording function will work ( by using `bool LobiAndroidRec::isSupported()` . See for the detail information below) and
  **If the device does not support the recording function, disable the recording function**
-**Do not save** flag data whether the device is being supported the recording function. Always scrape the device with `bool LobiAndroidRec::isSupported()` .
- [Supported device list](./Android-Cocos2dx-Support-Devices)  

<a name="1"></a>

## Preparation of Cocos2d-x implementation  

LobiRecSDK will enable the play video recording for Android application. 

- Supported OS: Android 4.1 or later.  
- Minimal functional OS: Android 2.2（can not be able to record）
- Supported Cocos2d-x：2.2.x, 3.x
- Tested devices：[List](./Android-Cocos2dx-Support-Devices)  
- Prepare the files and information below  
    - LobiRecSDK  
    - Client ID  

### Architecture of  LobiRecSDK

LobiRecSDK is included at [LobiSDK](https://github.com/kayac/Lobi)

It is consisted of the following files.

#### Android library project

- Android/LobiCore
- Android/LobiRec

#### Cocos2d-x customized files

Android/LobiRec/cocos2dx/java/[Each version of Cocos2d-x]

- `Cocos2dxMusic.java`
- `Cocos2dxSound.java`
- `Cocos2dxRenderer.java`
- `Cocos2dxGLSurfaceView.java`

Android/LobiRec/cocos2dx/cpp

- `LobiRec/LobiAndroidRec.cpp`
- `LobiRec/LobiAndroidRec.h`
- `LobiInterface.cpp`
- `LobiInterface.h`

### Client ID

You need to prepare Client ID to use Lobi SDK.
You can find your Client ID at [Developer website](http://developer.lobi.co).
For details, see [Steps of Lobi SDK implementation](./Android-Introduction-LobiSDK-EN)

<a name="2"></a>

## Implementation in Cocos2d-x  

- [Overwrite the file of Cocos2d-x library project](#2.1)
- [Import to Eclipse](#2.2)

<a name="2.1"></a>

### Overwrite the file of Cocos2d-x library project

If the version of Cocos2d-x which you have downloaded from [http://www.cocos2d-x.org/download](http://www.cocos2d-x.org/download) is

- v2.2.x 
`<COCOS2DX_LIBRARY_ROOT>/cocos2dx/platform/android/java/src/org/cocos2dx/lib`
- v3.0
 `<COCOS2DX_LIBRARY_ROOT>/cocos/2d/platform/android/java/src/org/cocos2dx/lib`
- v3.1 later
 `<COCOS2DX_LIBRARY_ROOT>/cocos/platform/android/java/src/org/cocos2dx/lib`

overwrite the following 4 files

- `Cocos2dxMusic.java`
- `Cocos2dxSound.java`
- `Cocos2dxRenderer.java`
- `Cocos2dxGLSurfaceView.java`

to new files which is being restored as the same file name at

`Android/LobiRec/cocos2dx/java/[Each version of Cocos2d-x]`

The overwritten Cocos2d-x v2.2 library project will be restored at below.
`Android/cocos2d-x/platform/android/java`

> We are now keeping up with AudioEngine and SimpleAudioEngine of Cocos2d-x 3.6 or later.

<a name="2.2"></a>

### Import to Eclipse

Import the following 4 files to Eclipse.

- LobiCore
- LobiRec
- Overwritten Cococs2d-x library projet
- Poroject file of the application

Set the reference relationship of the library project as follows.

- From the Cocos2d-x library project to the application Android project.
- From LobiRec to Cocos2d-x library project.
- From LobiRec to LobiCore

To add reference relationship,
open the properties of the referring project(`Android` > `Library` > `Reference` > `Add...` )and select the reference project.

<a name="3"></a>
 
## Implementing Program - Initializing Lobi SDK 

- [Add files for LobiRecSDK](#3.1)
- [Modify AndroidManifest.xml](#3.2)

<a name="3.1"></a>

### Add files for LobiRecSDK

Put the following 4 files in `Android/LobiRec/cocos2dx/cpp`

- `LobiRec/LobiAndroidRec.cpp`
- `LobiRec/LobiAndroidRec.h`
- `LobiInterface.cpp`
- `LobiInterface.h`

to the following directory
 `<COCOS2DX_PROJECT_ROOT>/Classes`

and add the following files to
`<COCOS2DX_PROJECT_ROOT>/proj.android/jni/Android.mk`

```make
LOCAL_PATH := $(call my-dir)

include $(CLEAR_VARS)

LOCAL_MODULE := game_shared

LOCAL_MODULE_FILENAME := libgame

LOCAL_SRC_FILES := hellocpp/main.cpp \
                   ...

# Add the files to use LobiRecSDK
LOCAL_SRC_FILES += ../../Classes/LobiRec/LobiAndroidRec.cpp ../../Classes/LobiInterface.cpp

LOCAL_C_INCLUDES := $(LOCAL_PATH)/../../Classes                   

LOCAL_WHOLE_STATIC_LIBRARIES := cocos2dx_static cocosdenshion_static
            
include $(BUILD_SHARED_LIBRARY)

$(call import-module,CocosDenshion/android)
$(call import-module,cocos2dx)
```

Add the following code
`<COCOS2DX_PROJECT_ROOT>/proj.android/jni/Application.mk`

```make
# Build for ARMv7-A and x86
APP_ABI := armeabi armeabi-v7a x86
```

<a name="3.2"></a>

### Modify AndroidManifest.xml

Add the following 
to  AnndroidManifest.xml same as  [Integrating to the Native application](./Android-Implement-Native-SDK-EN#edit-androidmanifest)



<a name="4"></a>

## Implementing Program - Recording process

- Processing of confirmation of record-function
- Processing of record-beginning
- Processing of record-ending
- Get the status

**Class architecture**

- `LobiRec/LobiAndroidRec` : A class of wrapping Java method of LobiRecSDK. No need to modify it.
- `LobiInterface` : An interface class to use `LobiAndroidRec`. You can modify the the sample code which is already written in the file. The header file `LobiInterface.h` is as same as iOS.

### Processing of confirmation of record-function

Confrming whether the recording is being supported.

> **NOTE**  
> The list of replay videos can be opened with un-supported devices.


```cpp
bool LobiAndroidRec::isSupported();
```

It will depend on the device’s spec whether the recording will be supported.
[Support information](#1)  

Lobi SDK will connet to the Lobi server to reflect the latest support devices when needed.
The processing of reflect will run asynchronously when the application is opened, and this function always returns  `false` until finishing the processing of reflect.


### Processing of record-beginning

You can able to begin the record of the game-play at any point. Use `LobiAndroidRec::startCapturing()` to begin recording.

The following settings can be set-up before beginning record.

- `LobiAndroidRec::setMicEnable(bool enabled)`  
Set ON/OFF microphone of the device during recording.
- `LobiAndroidRec::setMicVolume(double volume)`  
Set the volume of microphone during recording.(more than 0.0 - recommended around 2.0)  
- `LobiAndroidRec::setGameSoundVolume(double volume)`  
Set the volume of the game sound during recording.(0.0 - 1.0)  
- `LobiAndroidRec::setCapturePerFrame(int frames)`  
Set how many frames when it capture once. If you set bigger numbers, the game performance will be better.

The functions other than the above, which are able for iOS, is not supported for Android.  

You can find the sample of the processing of beginning at `LobiInterface::recStart()`  
You can modify this file according to purposes.

**Sample of integration** ：

```cpp
#include "LobiInterface.h"
...

LobiInterface::recStart();

```


### Processing of record-ending

To finish the recording, call `LobiAndroidRec::stopCapturing()`  

**Sample of integration** ：

```cpp
#include "LobiInterface.h"
...

LobiInterface::recStop();

```

### Get the status

- `bool LobiAndroidRec::hasMovie()` Returns whether there are unsent record files.
- `bool LobiAndroidRec::isCapturing()` Returns whther the recording is in process.

<a name="5"></a>

## Implementing Program - Sharing play video

### Screen of Sharing play video

**Sample of integration** ：

```cpp
#include "LobiInterface.h"
...

LobiInterface::presentShare();
```

<a name="6"></a>

## Implementing Program - Replay video list

### Screen of replay video list

**Sample of integration** ：

```cpp
#include "LobiInterface.h"
...

LobiInterface::presentLobiPlay();
```

<a name="7"></a>

## Implementing Program - Notification control

### Notification control

LobiRecSDK will send `Broadcast Intent` when the following events are happened.
Handle with the notification when you receive it.

- `com.kayac.lobi.libnakamap.rec.LobiRec.ACTION_MOVIE_CREATED`  
The name of notification when the SDK POST play video to the server . The play video data is saved to “Extra” and `com.kayac.lobi.libnakamap.rec.LobiRec.EXTRA_MOVIE_CREATED_URL` will be set as a key. The play video data is a json as below.

```json
{
    "url": "https://play.lobi.co/video/hogehoge",
    "videoId": "hogehoge"
}
```

- `com.kayac.lobi.libnakamap.rec.LobiRec.ACTION_MOVIE_CREATED_ERROR`  
The name of notification to notify if there is an error when you POST the play video information to the Lobi server.

- `com.kayac.lobi.libnakamap.rec.LobiRec.ACTION_MOVIE_UPLOADED`  
The name of notification to nofity when you POST the play video file to the Lobi server.

- `com.kayac.lobi.libnakamap.rec.LobiRec.ACTION_MOVIE_UPLOADED_ERROR`  
The name of notification to notify if there is an error when you POST the play video file to the Lobi server.

- `com.kayac.lobi.libnakamap.rec.LobiRec.ACTION_FINISH_POST_VIDEO_ACTIVITY`  
The name which is sent when share page(`com.kayac.lobi.sdk.rec.activity.RecPostVideoActivity`) is closed.

The data - condition of share page and/or video has posted or not - will be saved to "Extra" and `EXTRA_FINISH_POST_VIDEO_ACTIVITY_TRY_POST` will be set as a key.
The play video data is a json as below.

```
{
    // Verification of posting the play video (1:true / 0:false)
    "try_post": 1,

    // Verification of the sharing ON/OFF setting of each SNS (1:true / 0:false)
    "twitter_share": 1,
    "facebook_share": 0,
    "youtube_share": 0,
    "nicovideo_share": 0
}
```

<a name="8"></a>

## Implementing Program - About categories

The category function will make it easier for the developers to organize the videos by giving original categories.

For example, if you set the name of game-stage as categories, you will able to do such as following.
 - Display the name of game-stage on the play video page at play.lobi.co , 
 - Generate the video list by each game-stage. (ex:List of 「姫ヒャク」of「1-1 はじまりの戦い」)
(https://play.lobi.co/videos?app=e016a23f2ca26edc59868593c4545e2be04236e2&category=1))

To set the original categories, regsiter your developer accout at (http://developer.lobi.co/) and proceed to “REC”>”Add a category”. At “Add a category” page set “Category name”, “Category ID”, “Score” to define the category.

“Category name” will be displayed at play.lobi.co, and “Category ID” will be the function (The fourth argument of `LobiAndroidRec.presentLobiPostWithTitle`) to post play video.

If there is a large amount of game-stage data, there is CSV upload function to make it easier to register.(you can find it at the Lobi developer website at “REC” > “REC CSV upload”)

<a name="9"></a>

## Implementing Program - About Gameplay Metadata 

There is a function to put some meta datas when the game users post the their play videos to let them search the videos.

For details, see [Gameplay Metadata]
(https://github.com/kayac/Lobi/wiki/Lobi-VideoMetaData-EN)

<a name="10"></a>

## FAQ

<a name="h2-multiple-dex-files-define"></a>

### Theres is an error of “Multiple dex files define” and can not build apk file.

An error occurs when building apk file.

```
[xxxx-xx-xx xx:xx:xx - Dex Loader] Unable to execute dex: Multiple dex files define Landroid/support/v4/accessibilityservice/AccessibilityServiceInfoCompat$AccessibilityServiceInfoVersionImpl;
[xxxx-xx-xx xx:xx:xx - xxxxxxxxxx] Conversion to Dalvik format failed: Unable to execute dex: Multiple dex files define Landroid/support/v4/accessibilityservice/AccessibilityServiceInfoCompat$AccessibilityServiceInfoVersionImpl;
```

`android-support-v4.jar` is being duplicated.
Delete `Android/LobiCore/libs/android-support-v4-r13.jar` and try build the apk file again.

It is being duplicated when the system is forced to finish when redirecting to the Activity which is related to LobiRec after building the apk file.
`android-support-v4.jar` may not be the latest.
Update `android-support-v4.jar` to the latest.

http://developer.android.com/tools/support-library/setup.html

<a name="h2-share-with-niconico"></a>

### How can I share the play videos to Niconico Doga

Please see [FAQ](./LobiSDK-FAQ#1.2)

### Does LobiRec support  Android SimpleAudioEngine for v3

Yes. but It doesn’t support Pitch, Pan, and Gain for SE.

### How can I enable or disable wipe.

* `LobiAndroidRec::setLiveWipeStatus(LobiAndroidRec::LIVE_WIPE_STATUS_NONE);`  
Disabling wipe.

* `LobiAndroidRec::setLiveWipeStatus(LobiAndroidRec::LIVE_WIPE_STATUS_IN_CAMERA);`  
Enabling the wipe cam.

* `LobiAndroidRec::setLiveWipeStatus(LobiAndroidRec::LIVE_WIPE_STATUS_ICON);`  
Enabling the wipe icon. (it shows Lobi Rec SDK’s user icon as a wipe)

When it shows wipe icon instead of wipe cam inspite of enabling wipe status - (when `LobiAndroidRec::isFaceCaptureSupported()` is `true`) - your app might fail to get front cam.