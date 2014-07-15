# Lobi 公認コミュニティ

### 処理内容

- プレイヤーの端末にLobiがインストールされているかどうかをチェックします。
	- インストールされている場合、「公認コミュニティURL Scheme」でLobiを開きます。
	- インストールされていない場合、「公認コミュニティ Lobi web URL」をブラウザで開きます。

### 実装サンプル

実装サンプル内で使用する<カテゴリId>はLobiチームよりご案内差し上げます。  


#### iOSの実装サンプル

```objectivec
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

```java
// Lobiチームよりご案内した<カテゴリId>を設定してください。
private static final String LOBI_CATEGORY_ID = "<カテゴリId>";

public static void openOfficialCommunity(Context context) {
    PackageManager packageManager = context.getPackageManager();
    Intent launchIntent = packageManager.getLaunchIntentForPackage("com.kayac.nakamap");

    final String uri;
    if (launchIntent == null) {
        // Lobi is not installed
        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.ICE_CREAM_SANDWICH) {
            // Lobi Web supports Android 4.0 and newer
            uri = "https://web.lobi.co/category/%s";
        } else {
            uri = "https://lobi.co/sp/official/%s";
        }
    } else {
        // Lobi is installed
        uri = "lobi://public_groups_tree?category=%s";
    }
    context.startActivity(new Intent(
            Intent.ACTION_VIEW, 
            Uri.parse(String.format(uri, LOBI_CATEGORY_ID))));
}
```

#### Unityの実装サンプル

```csharp
// コミュニティ遷移用ブリッジ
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

#### Unity環境iOS対応は別途ブリッジするインターフェイスを作ってください。

```objectivec
void OpenOfficialCommunity_ios()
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
