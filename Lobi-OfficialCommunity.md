# Lobi 公認コミュニティ

### 処理内容

- プレイヤーの端末にLobiがインストールされているかどうかをチェックします。
	- インストールされている場合、「公認コミュニティURL Scheme」でLobiを開きます。
	- インストールされていない場合、「公認コミュニティ Lobi web URL」をブラウザで開きます。

### 実装サンプル

実装サンプル内で使用するカテゴリIdはLobiチームよりご案内差し上げます。  


#### iOSの実装サンプル

```
- (void)openOfficialCommunity
{
	
	// Lobiチームよりご案内した<カテゴリId>を設定してください。
	NSString *const officialCommunityUrlString       = @"https://web.lobi.co/category/<カテゴリId>";
	NSString *const officialCommunityUrlSchemeString = @"lobi://public_groups_tree?category=<カテゴリId>";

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


#### Androidの実装サンプル

```
```

#### Unityの実装サンプル

```
// コミュニティ遷移用ブリッジ
public class CommunityBridge : object {
 
	private void OfficialCommunityHandler_android() {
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
				Application.OpenURL("https://web.lobi.co/category/<カテゴリId>");
			} else {
				// Lobi is installed
				launchIntent.Dispose();
				using (AndroidJavaObject categoryIntent = new AndroidJavaObject("android.content.Intent"))
				using (AndroidJavaClass uri = new AndroidJavaClass("android.net.Uri")) {
					categoryIntent.Call<AndroidJavaObject>("setAction", "android.intent.action.VIEW");
					categoryIntent.Call<AndroidJavaObject>("setData", uri.CallStatic<AndroidJavaObject>("parse", "lobi://public_groups_tree?category=<カテゴリId>"));
					currentActivity.Call ("startActivity", categoryIntent);
				}
			}
		}
	}
 
	public static void officialCommunityHandler() {
		#if UNITY_ANDROID && !UNITY_EDITOR
		OfficialCommunityHandler_android();
		#endif
		#if ((UNITY_IOS || UNITY_IPHONE) && ! UNITY_EDITOR)
		OfficialCommunityHandler_ios();
		#endif
	}
 
	#if ((UNITY_IOS || UNITY_IPHONE) && ! UNITY_EDITOR)
	[DllImport("__Internal")]
	private static extern void OfficialCommunityHandler_ios();
	#endif
}
```

#### Unity環境iOS対応は別途ブリッジするインターフェイスを作ってください。LobiCommunityBridge.mなど。

``` 
void OfficialCommunityHandler_ios()
{
	// Lobiチームよりご案内した<カテゴリId>を設定してください。
	NSString *const officialCommunityUrlString       = @"https://web.lobi.co/category/<カテゴリId>";
	NSString *const officialCommunityUrlSchemeString = @"lobi://public_groups_tree?category=<カテゴリId>";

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