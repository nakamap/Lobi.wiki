アプリから「Lobi 公認コミュニティページ」を開く方法について説明します。

 - [Lobi 公認コミュニティ](#1)

<a name="1"></a>
# Lobi 公認コミュニティ
 
### 処理内容
「Lobi公認コミュニティページ」は、LobiアプリおよびWebブラウザで表示することができます。

#### Webブラウザで開く

「公認コミュニティ Lobi web URL」を使用します。<br>
ユーザーの使用端末にインストールされているWebブラウザを使用するため、事前に必要な操作はありません。

 `https://web.lobi.co/special/community-lp/<ゲームページID>`

#### Lobiアプリで開く

「公認コミュニティ URL Scheme」を使用します。Lobiアプリが未インストールの場合、動作しません。

`lobi://game_community?gameId=<ゲームページID>`
 
#### ゲームページID
実際にご利用いただく `<ゲームページID>` は、Lobiチームからご案内します。

実装サンプル
---
本サンプルでは、以下のような処理を実装する方法をご説明します。

- ユーザーが使用している端末に、Lobiアプリがインストールされているかどうかを判定
- Lobiアプリがインストールされている場合、「公認コミュニティURL Scheme」でLobiを開く
- Lobiアプリがインストールされていない場合、「公認コミュニティ Lobi web URL」をブラウザで開く 

### 事前準備
動作環境によって、Lobiアプリを起動するための設定が必要な場合があります。

#### iOS

iOS9以降、Lobiアプリを起動するために、起動許可が必要です。<br>
`Info.plist`の`LSApplicationQueriesSchemes`に`lobi` を追記して下さい。

#### Android:

Androidでは、Lobiアプリ起動のために必要な設定は特にありません。

---

### iOSの実装サンプル
 
```objectivec
- (void)openOfficialCommunity
{
	// Lobiチームよりご案内した<ゲームページID>を設定してください。
	NSString *const officialCommunityUrlString       = @"https://web.lobi.co/special/community-lp/<ゲームページID>";
	NSString *const officialCommunityUrlSchemeString = @"lobi://game_community?gameId=<ゲームページID>";

	// Lobi初回起動時にゲームページヘ遷移するためにペーストボードを利用する。
 	UIPasteboard.generalPasteboard.string = @"{\"co.lobi.pasteboard.urlscheme\":\"lobi://game_community?gameId=<ゲームページID>\"}";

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
 
---
 
### Androidの実装サンプル
 
```java
// Lobiチームよりご案内した<ゲームページID>と<ゲームを起動するためのスキーム>を設定してください。
private static final String LOBI_GAMEPAGE_ID = "<ゲームページID>";
 
public static void openOfficialCommunity(Context context) {
    PackageManager packageManager = context.getPackageManager();
    Intent launchIntent = packageManager.getLaunchIntentForPackage("com.kayac.nakamap");

    final String uri;
    if (launchIntent == null) {
        // Lobi is not installed
       uri = String.format("https://web.lobi.co/special/community-lp/%s", LOBI_GAMEPAGE_ID);
    } else {
        // Lobi is installed
       uri = String.format("lobi://game_community?gameId=%s", LOBI_GAMEPAGE_ID);
    }
    context.startActivity(new Intent(
            Intent.ACTION_VIEW, 
            Uri.parse(uri)));
}
```
 
---

### Unityの実装サンプル
 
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
				Application.OpenURL("https://web.lobi.co/special/community-lp/<ゲームページID>");
			} else {
				// Lobi is installed
				launchIntent.Dispose();
				using (AndroidJavaObject gamePageIntent = new AndroidJavaObject("android.content.Intent"))
				using (AndroidJavaClass uri = new AndroidJavaClass("android.net.Uri")) {
					gamePageIntent.Call<AndroidJavaObject>("setAction", "android.intent.action.VIEW");
					gamePageIntent.Call<AndroidJavaObject>("setData", uri.CallStatic<AndroidJavaObject>("parse", "lobi://game_community?gameId=<ゲームページID>"));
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
 
#### Unity環境iOS対応は別途ブリッジするインターフェイスを作ってください。
 
```objectivec
void OpenOfficialCommunity_ios()
{
	// Lobiチームよりご案内した<ゲームページID>を設定してください。
	NSString *const officialCommunityUrlString       = @"https://web.lobi.co/special/community-lp/<ゲームページID>";
	NSString *const officialCommunityUrlSchemeString = @"lobi://game_community?gameId=<ゲームページID>";

	// Lobi初回起動時にゲームページヘ遷移するためにペーストボードを利用する。
 	UIPasteboard.generalPasteboard.string = @"{\"co.lobi.pasteboard.urlscheme\":\"lobi://game_community?gameId=<ゲームページID>\"}";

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
