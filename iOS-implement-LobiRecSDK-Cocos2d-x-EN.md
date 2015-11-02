# Start guide for iOS Cocos2d-x

- Developers use older than ver.5.3.3, please see [Upgrading guide (Japanese)](./iOS-implement-LobiRecSDK-Cocos2d-x-5-2)

![](images/modularize/rec-common09.png)  


- [Preparing](#1)
- [Library adding to Xcode project](#2)
- [Implement - Initialization of Lobi Rec](#3)
- [Implement - Start/Stop recording](#5)
- [Implement - Share play video](#6)
- [Implement - Tags](#6.1)
- [Implement - video list](#7)
- [Implement - Handling notification](#8)
- [Using multiple language](#9)

----

- [To use the other framework](#10)

## Read me

- [About Lobi Rec (Japanese)](./About-LobiRecSDK)
- [How to install Lobi SDK (Japanese)](./iOS-Introduction-LobiSDK)  
<a name="1"></a>

## Preparing

LobiRec framework make your iOS app recod game play video. 

- OS: iOS 5.1 or later
- Architecture: armv7, armv7s, arm64
- Need to prepare for
    - LobiCore framework, bundle (LobiSDK framework)
    - LobiRec framework, bundle
    - Client ID

### Needed materials

- LobiRec.framework  
- LobiRec.bundle  
- LobiCore.framework
- LobiCore.bundle
- Client ID

First please register Client ID from [Developer website](http://developer.lobi.co).
For more details, please see [How to install Lobi SDK (Japanese)](./iOS-Introduction-LobiSDK).

<a name="2"></a>

## Library adding to Xcode project

- [Adding LobiCore framework](#2.1)
- [Adding LobiRec](#2.2)
- [Setting for Info.plist](#2.3)
- [Adding dependent files](#2.4)  

<a name="2.1"></a>

### Adding LobiCore framework

LobiCore framework is needed to install LobiChat / LobiRec / Lobi Ranking.
Drag LobiCore.framework and LobiCore.bundle from file system and drop to Xcode project.



![](images/modularize/common01.png)  

<a name="2.2"></a>

### Adding LobiRec

Drag LobiRec.framework and LobiRec.bundle from file system and drop to Xcode project.


![](images/modularize/rec-common02.png)  

<a name="2.3"></a>

### Setting for Info.plist

Set URL scheme to connect Lobi app or app each other.
Please make `nakamapapp-<Client ID>`.
To get ClientID, please see [How to install Lobi SDK (Japanese)](./iOS-Introduction-LobiSDK).


![](images/modularize/common03.png)  

<a name="2.4"></a>

### Adding dependent files

Setting for TARGET in project -> Add framework below to Link Binary with Libraries in Build Phases. 
**Please make sure to change framework required to ootional if you target on iOS4.3 or earlier.**


- LobiCore.framework
- libsqlite3.0.dylib
- OpenGLES.framework
- QuartzCore.framework
- MediaPlayer.framework
- MessageUI.framework
- CoreData.framework
- CoreMedia.framework
- Security.framework
- CoreImage.framework (optional)
- StoreKit.framework (optional)
- AVFoundation.framework (optional)
- Foundation.framework (optional)
- AudioToolbox.framework (optional)
- AssetsLibrary.framework (optional)
- UIKit.framework (optional)


<a name="3"></a>

## Implement - Initialization of Lobi Rec

- [Initialization of LobiSDK](#3.1)
- [Setting for viewController](#3.2)
- [Handling URL scheme](#3.3)
- [Reconfirm](#3.4)

<a name="3.1"></a>

### Initialization of LobiSDK

To initialize, import first below header file to AppController.



```objectivec
#import <LobiCore/LobiCore.h>
#import <LobiRec/LobiRec.h>
```  

Initialize LobiSDK / LobiRec when app starts up.
Put code below to AppDelegate `application:didFinishLaunchingWithOptions:` method.

```objectivec
- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions
{
	[LobiCore setupClientId:@"Client ID" accountBaseName:@"user name"];
	[LobiRec useOpenGLES];

```  


![](images/modularize/common04.png)  


- `ClientID` (required)  
Get Client ID from [Developer website](http://developer.lobi.co)

- `accountBaseName` (required)  

This is default user name when you register LobiSDK from developer website.
User name won’t duplicate.
For example, if your `accountBaseName` is ‘David’, user name will be ‘David1’, ‘David2’, ‘David3’. 
And it is reccomended to make your user name same as `accountBaseName` if your app has account or user name. Or, you can put fixed value if your app doesn’t have any idea of account or user name.

- `[LobiRec useOpenGLES]` (required)

Note: Current Cocos2d-x does not support the Metal. Must set API type to OpenGL.

#### Initialization need to be finished when the following event starts 

- Use LobiAPI class
- Use view page on LobiCore / LobiRec / LobiRanking

<a name="3.2"></a>

### Setting for viewController

Set viewController in UIWindow class as `setRootViewController` method of `LobiCore` to show chat or user profile page.

Put following code into `application:didFinishLaunchingWithOptions:` method in AppDelegate.

```objectivec
/// [...]

    viewController = [[RootViewController alloc] initWithNibName:nil bundle:nil];
    viewController.wantsFullScreenLayout = YES;
    viewController.view = __glView;
    
    // Set RootViewController to window
    if ( [[UIDevice currentDevice].systemVersion floatValue] < 6.0)
    {
        // warning: addSubView doesn't work on iOS6
        [window addSubview: viewController.view];
    }
    else
    {
        // use this method on ios6
        [window setRootViewController:viewController];
    }

    [LobiCore setRootViewController:viewController];


```  

![](images/modularize/common06.png)  


<a name="3.3"></a>

### Handling URL scheme

Put following code into AppDelegate to handle URL scheme event.


```objectivec
- (BOOL)application:(UIApplication *)application
            openURL:(NSURL *)url
  sourceApplication:(NSString *)sourceApplication
         annotation:(id)annotation
{
    if ([LobiCore handleOpenURL:url]) {
        return YES;
    }
    return NO;
}
```  

![](images/modularize/common05.png)  

- Please make sure that your app starts when you access "nakamapapp-<Client ID>://" on Safari.


<a name="3.4"></a>

### Reconfirm

- Setting for clientId
- Settign for viewController
- Setting for URL scheme

Confirm recording success after settings above.


```
- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions
{
    // Describe this at first
    // Settings for ClientID, user name
    [LobiCore setupClientId:@"<clientId>" accountBaseName:@"<kayac>"];
    
    
    // initialize cocos2d game screen...
    
    
    // Describe this at last
    // Setting viewController
    [LobiCore setRootViewController:navController_];
    
    // Start recording
    [LobiRec startCapturing];
    
    // After 10sec, stop recording and show share page
    dispatch_after(dispatch_time(DISPATCH_TIME_NOW, (int64_t)(10 * NSEC_PER_SEC)), dispatch_get_main_queue(), ^{
        [LobiRec stopCapturingWithHandler:^{
            [LobiRec presentLobiPostWithTitle:@"WOW"
                               postDescrition:@"COOL"
                                    postScore:100
                                 postCategory:@""
                               prepareHandler:^{
                                   cocos2d::CCDirector::sharedDirector()->stopAnimation();
                               } afterHandler:^{
                                   cocos2d::CCDirector::sharedDirector()->startAnimation();
                               }];
        }];
    });
    return YES;
}
```

<a name="5"></a>

## Implement a program - Start / stop recording

### Start recording

You can start recording anywhen.
Call `+ (void)startCapturing` in LobiRecClass to start



Settings before recording

- `@property (nonatomic, assign) KLVLiveWipeStatus liveWipeStatus;`  
Desplay setting of in-camera-view.

- `@property (nonatomic, assign) CGFloat wipePositionX;`  
Desplay setting of x-coodinate in-camera-view.Please set for each devices.

- `@property (nonatomic, assign) CGFloat wipePositionY;`   
Desplay setting of y-coodinate in camera-view.Please set for each devices.

- `@property (nonatomic, assign) CGFloat wipeSquareSize;`  
Desplay setting for size of in-camera-view.

- `@property (nonatomic, assign) CGFloat gameSoundVolume;`  
Sound setting for game sound level.(0.0 - 1.0)

- `@property (nonatomic, assign) CGFloat afterRecordingVolume;`  
Sound setting for voice sound level.(0.0 - 1.0)

- `@property (nonatomic, assign) CGFloat micVolume;`  
Sound setting for microphone gain level.(0.0 - 1.0)

- `@property (nonatomic, assign) BOOL micEnable;`  
Microphone on/off.

- `@property (nonatomic, assign) BOOL preventSpoiler;`  
The videos will be censored when this property is ‘true’

- `@property (nonatomic, assign) BOOL hideFaceOnPreview;`  
The in-camera view will be unshown when this property is ‘true’

- `@property (nonatomic, assign) NSUInteger capturePerFrame;`  
Setting how many times capture videos to frames in rendering groups.

Create interface to call LobiRec framework from game develop page.(c++)

Interface to start recording.

```objectivec
namespace LobiInterface
{
    void recStart();
```  

Implementation of interface to start recording 

```objectivec
void LobiInterface::recStart()
{
    static int const offset   = 8;
    static int const wipesize = 100;
    [LobiRec sharedInstance].liveWipeStatus  = KLVWipeStatusInCamera;
    [LobiRec sharedInstance].wipeSquareSize  = wipesize;
    [LobiRec sharedInstance].wipePositionX   = offset;
    [LobiRec sharedInstance].wipePositionY   = offset;
    [LobiRec sharedInstance].micEnable       = YES;
    [LobiRec sharedInstance].micVolume       = 1;
    [LobiRec sharedInstance].gameSoundVolume = 1;
    [LobiRec sharedInstance].hideFaceOnPreview = NO;
    [LobiRec sharedInstance].preventSpoiler    = NO;
    [LobiRec sharedInstance].capturePerFrame   = 1;
    [LobiRec startCapturing];
}
```  

### Stop recording


Call `+ (void)stopCapturing` in LobiRecClass to stop recording.




Interface to stop recording  

```objectivec
namespace LobiInterface
{
// [...]

    void recStop();
```  

Implementation of interface to start recording

```objectivec
void LobiInterface::recStop()
{
    [LobiRec stopCapturing];
}
```  

<a name="6"></a>

## Implement - Share play video

Interface to share videos

```objectivec
namespace LobiInterface
{
// [...]

    void presentShare();
```  

Implementation of interface to share videos

```objectivec
void LobiInterface::presentShare()
{
    NSString *postTitle = @"I’d share this video";
    NSString *postDescriotion = @"Great playing video!";
    [LobiRec presentLobiPostWithTitle:postTitle
                       postDescrition:postDescriotion
                            postScore:100
                         postCategory:@""
                       prepareHandler:^{
                           cocos2d::CCDirector::sharedDirector()->stopAnimation();
                       } afterHandler:^{
                           cocos2d::CCDirector::sharedDirector()->startAnimation();
                       }];
}
```  

Use following code to display share video page.

```objectivec
+ (void)presentLobiPostWithTitle:(NSString *)title
                  postDescrition:(NSString *)postDescrition
                       postScore:(int64_t)postScore
                    postCategory:(NSString *)postCategory
                  prepareHandler:(void(^)(void))prepareHandler
                    afterHandler:(void(^)(void))afterHandler;
```

You also can display below as a parameter.

- video title
- comment
- score
- category
- flag for display arert after posting video succeed.
- open handler 
- close handler 



- category

Set Client ID - which you create at [Lobi Developer](https://developer.lobi.co/ja) - as a category .
Category is used to filter videos on video list.




- flag for display arert after posting video succeed.

When user posting video succeed, LobiRec framework displays arert.
You can handle this arert to change flag ‘YES’.

You’ll get the status of posting video to monitor `KLVDismissingPostVideoViewControllerNotification`.


- open handler / close handler

On video share page, it needs to handle cocos2d animation start / stop.

prepareHandler makes animation stop.
`cocos2d::CCDirector::sharedDirector()->stopAnimation();`
  
afterHandler makes animation start.
`cocos2d::CCDirector::sharedDirector()->startAnimation();`

<a name="6.1"></a>

## Implement - Tags

For more details, see [About Lobi Rec video meta-tags](https://github.com/kayac/Lobi/wiki/Lobi-VideoMetaData-EN).


<a name="7"></a>

## Implement - video list

Interface of video list page

```
namespace LobiInterface
{
// [...]

    void presentLobiPlay();
```  

Inplementation for interface of video list page

```
void LobiInterface::presentShare()
{
	// to unshown when recording
    if (![LobiRec sharedInstance].isCapturing) {
        [LobiRec presentLobiPlay];
    }
}
```  

<a name="8"></a>

## Implement - Handling notification

Notification event


- `NSString *const KLVDryingUpInStorageNotification;`  
Notification for the device has less than 200MB free space. It saves nil in userInfo.


- `NSString *const KLVMovieCreatedNotification;`  
Notification when creating POST the status into the server. It saves preview URL - the key is “url” and the domain is  [http://play.lobi.co](http://play.lobi.co) - in userInfo.

- `NSString *const KLVMovieCreatedErrorNotification;`  
Notification when creating POST error occurs. It saves nil in userInfo.


- `NSString *const KLVMovieUploadedNotification;`  
Notification when uploading POST the status. It saves nil in userInfo.

- `NSString *const KLVMovieUploadedErrorNotification;`  
Notification when uploading POST error occurs. It saves nil in userInfo.

- `NSString *const KLVDismissingPostVideoViewControllerNotification;`  
Notification when closing viewController of video post page. It saves video post succeed or not in userInfo.


<a name="9"></a>

## Using multiple language

LobiSDK supports Japanese, English, Taiwanese and Korean.
Please change default language to use multiple language.

Change the value of `Localization native development region` to `Japan` and `Localizations` to `Japanese`.

If it doesn’t show Japanese in LobiSDK, please add `InfoPlist.strings` into your project.



![](images/chat/infoplist_string01.png)

 Open utilities in Xcode, localize `InfoPlist.strings`.

![](images/chat/infoplist_string02.png)

`InfoPlist.strings` will be created for each language.

![](images/chat/infoplist_string03.png)

----

<a name="10"></a>

## Install the other framework

- [Install Lobi Ranking(iOS) (Japanese)](./iOS-Implement-LobiRankingSDK)  
