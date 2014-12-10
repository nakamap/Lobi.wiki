# Lobi 公認コミュニティ

### 処理内容

- プレイヤーの端末にLobiがインストールされているかどうかをチェックします。
	- インストールされている場合、「公認コミュニティURL Scheme」でLobiを開きます。
	- インストールされていない場合、「公認コミュニティ Lobi web URL」をブラウザで開きます。

### 実装サンプル

実装サンプル内で使用する<カテゴリId>、<ゲームトップID>はLobiチームよりご案内差し上げます。  

### ゲームを起動するためのスキーム(ゲームにもどるボタンの有効化)

ゲームにもどるボタンを有効化するために、バックスキームを実装し<ゲームを起動するためのスキーム>をパラメータとして追加していただきます。

パラメータは

```
backScheme=<ゲームを起動するためのスキーム>

```

#### iOSの実装サンプル

```objectivec
- (void)openOfficialCommunity
{

	// Lobiチームよりご案内した<カテゴリId>と<ゲームトップID>と<ゲームを起動するためのスキーム>を設定してください。
	NSString *const officialCommunityUrlString       = @"https://web.lobi.co/game/<ゲームトップID>?backScheme=<ゲームを起動するためのスキーム>";
	NSString *const officialCommunityUrlSchemeString = @"lobi://public_groups_tree?category=<カテゴリId>&backScheme=<ゲームを起動するためのスキーム>";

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
// Lobiチームよりご案内した<カテゴリId>と<ゲームトップID>と<ゲームを起動するためのスキーム>を設定してください。
private static final String LOBI_CATEGORY_ID = "<カテゴリId>";
private static final String LOBI_GAMETOP_ID = "<ゲームトップID>";

public static void openOfficialCommunity(Context context) {
    PackageManager packageManager = context.getPackageManager();
    Intent launchIntent = packageManager.getLaunchIntentForPackage("com.kayac.nakamap");

    final String uri;
    if (launchIntent == null) {
        // Lobi is not installed
        uri = String.format("https://web.lobi.co/game/%s?backScheme=<ゲームを起動するためのスキーム>", LOBI_GAMETOP_ID);
    } else {
        // Lobi is installed
        uri = String.format("lobi://public_groups_tree?category=%s&backScheme=<ゲームを起動するためのスキーム>", LOBI_CATEGORY_ID);
    }
    context.startActivity(new Intent(
            Intent.ACTION_VIEW, 
            Uri.parse(uri)));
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
				Application.OpenURL("https://web.lobi.co/game/<ゲームトップID>?backScheme=<ゲームを起動するためのスキーム>");
			} else {
				// Lobi is installed
				launchIntent.Dispose();
				using (AndroidJavaObject categoryIntent = new AndroidJavaObject("android.content.Intent"))
				using (AndroidJavaClass uri = new AndroidJavaClass("android.net.Uri")) {
					categoryIntent.Call<AndroidJavaObject>("setAction", "android.intent.action.VIEW");
					categoryIntent.Call<AndroidJavaObject>("setData", uri.CallStatic<AndroidJavaObject>("parse", "lobi://public_groups_tree?category=<カテゴリId>&backScheme=<ゲームを起動するためのスキーム>"));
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
	// Lobiチームよりご案内した<カテゴリId>と<ゲームトップID>と<ゲームを起動するためのスキーム>を設定してください。
	NSString *const officialCommunityUrlString       = @"https://web.lobi.co/game/<ゲームトップID>?backScheme=<ゲームを起動するためのスキーム>";
	NSString *const officialCommunityUrlSchemeString = @"lobi://public_groups_tree?category=<カテゴリId>&backScheme=<ゲームを起動するためのスキーム>";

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