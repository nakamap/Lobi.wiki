# Lobi 官方認證社群
 
### 處理內容
 
- 檢視玩家的裝置是否有安裝Lobi。
	- 若有安裝，則以「官方認證社群URL Scheme」開啟Lobi。
	- 若無安裝，則以「官方認證社群 Lobi web URL」開啟瀏覽器。
 
### 安裝樣本
 
Lobi小組將帶您導覽安裝樣本內所使用的<遊戲頁面ID>。
 
### 啟動遊戲所須的配置(scheme)(開啟「回到遊戲」的按鈕功能)
 
為開啟「回到遊戲」的按鈕功能，請安裝背面層(back scheme)，並將<啟動遊戲所須的配置>新增為參數。
 
參數為
 
```
backScheme=<啟動遊戲所須的配置>
ex) backScheme=hogehoge:
 
```
 
#### iOS的安裝樣本
 
```objectivec
- (void)openOfficialCommunity
{
 
	// 請設定Lobi小組帶您導覽的<遊戲頁面ID>。
	// backScheme範例 backScheme=hogehoge:
	NSString *const officialCommunityUrlString       = @"https://web.lobi.co/special/community-lp/<遊戲頁面ID>?backScheme=<啟動遊戲所須的設置>";
	NSString *const officialCommunityUrlSchemeString = @"lobi://game_community?gameId=<遊戲頁面ID>&backScheme=<啟動遊戲所須的設置>";

	// 使用剪貼板讓Lobi初次啟動的時候前往遊戲頁面。
 	UIPasteboard.generalPasteboard.string = @"{\"co.lobi.pasteboard.urlscheme\":\"lobi://game_community?gameId=<遊戲頁面ID>\"}";

 	NSURL *officialCommunityUrl       = [NSURL URLWithString:officialCommunityUrlString];
 	NSURL *officialCommunityUrlScheme = [NSURL URLWithString:officialCommunityUrlSchemeString];
     
 	if ([[UIApplication sharedApplication] canOpenURL:officialCommunityUrlScheme]) {
 		[[UIApplication sharedApplication] openURL:officialCommunityUrlScheme];
 	}
 	else {
 		[[UIApplication sharedApplication] openURL:officialCommunityUrl];
 	}
}
 
```
 
 
#### Android的安裝樣本
 
```java
// 請設定Lobi小組帶您導覽的<遊戲頁面ID>與<啟動遊戲所須的設置>。
private static final String LOBI_GAMEPAGE_ID = "<遊戲頁面ID>";
 
public static void openOfficialCommunity(Context context) {
    PackageManager packageManager = context.getPackageManager();
    Intent launchIntent = packageManager.getLaunchIntentForPackage("com.kayac.nakamap");

    final String uri;
    if (launchIntent == null) {
        // Lobi is not installed
       uri = String.format("https://web.lobi.co/special/community-lp/%s?backScheme=<啟動遊戲所須的設置>", LOBI_GAMEPAGE_ID);
    } else {
        // Lobi is installed
       uri = String.format("lobi://game_community?gameId=%s&backScheme=<啟動遊戲所須的設置>", LOBI_GAMEPAGE_ID);
    }
    context.startActivity(new Intent(
            Intent.ACTION_VIEW, 
            Uri.parse(uri)));
}
```
 
#### Unity的安裝樣本
 
```csharp
// 前往社群用的橋接器
public class CommunityBridge : object {
 
	private void OpenOfficialCommunity_android() {
		using (AndroidJavaClass unityPlayer = new AndroidJavaClass("com.unity3d.player.UnityPlayer"))
		using (AndroidJavaObject currentActivity = unityPlayer.GetStatic<AndroidJavaObject>("currentActivity"))
		using (AndroidJavaObject packageManager = currentActivity.Call<AndroidJavaObject>("getPackageManager")) {
			AndroidJavaObject launchIntent = null;
			try {
				launchIntent = packageManager.Call<AndroidJavaObject>("getLaunchIntentForPackage", "com.kayac.nakamap");
			} catch(System.Exception ex) {
				// nothing to do
			}
            
			if (launchIntent == null) {
				// Lobi is not installed
				Application.OpenURL("https://web.lobi.co/special/community-lp/<遊戲頁面ID>?backScheme=<啟動遊戲所須的設置>");
			} else {
				// Lobi is installed
				launchIntent.Dispose();
				using (AndroidJavaObject gamePageIntent = new AndroidJavaObject("android.content.Intent"))
				using (AndroidJavaClass uri = new AndroidJavaClass("android.net.Uri")) {
					gamePageIntent.Call<AndroidJavaObject>("setAction", "android.intent.action.VIEW");
					gamePageIntent.Call<AndroidJavaObject>("setData", uri.CallStatic<AndroidJavaObject>("parse", "lobi://game_community?gameId=<遊戲頁面ID>&backScheme=<啟動遊戲所須的設置>"));
					currentActivity.Call ("startActivity", gamePageIntent);
				}
			}
		}
	}
 
	public static void officialCommunityHandler() {
		#if UNITY_ANDROID && !UNITY_EDITOR
		OpenOfficialCommunity_android();
		#endif
		#if ((UNITY_IOS || UNITY_IPHONE) && ! UNITY_EDITOR)
		OpenOfficialCommunity_ios();
		#endif
	}
 
	#if ((UNITY_IOS || UNITY_IPHONE) && ! UNITY_EDITOR)
	[DllImport("__Internal")]
	private static extern void OpenOfficialCommunity_ios();
	#endif
}
```
 
#### 支援iOS的Unity環境，請另外製作橋接的介面。
 
```objectivec
void OpenOfficialCommunity_ios()
{
	// 請設定Lobi小組帶您導覽的<遊戲頁面ID>與<啟動遊戲所須的設置>。
	// backScheme例 backScheme=hogehoge:
	NSString *const officialCommunityUrlString       = @"https://web.lobi.co/special/community-lp/<遊戲頁面ID>?backScheme=<啟動遊戲所須的設置>";
	NSString *const officialCommunityUrlSchemeString = @"lobi://game_community?gameId=<遊戲頁面ID>&backScheme=<啟動遊戲所須的設置>";

	// 使用剪貼板讓Lobi初次啟動的時候前往遊戲頁面。
 	UIPasteboard.generalPasteboard.string = @"{\"co.lobi.pasteboard.urlscheme\":\"lobi://game_community?gameId=<遊戲頁面ID>\"}";

	NSURL *officialCommunityUrl       = [NSURL URLWithString:officialCommunityUrlString];
	NSURL *officialCommunityUrlScheme = [NSURL URLWithString:officialCommunityUrlSchemeString];
    
	if ([[UIApplication sharedApplication] canOpenURL:officialCommunityUrlScheme]) {
		[[UIApplication sharedApplication] openURL:officialCommunityUrlScheme];
	}
	else {
		[[UIApplication sharedApplication] openURL:officialCommunityUrl];
	}
}
```