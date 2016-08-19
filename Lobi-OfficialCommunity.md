アプリから「Lobi 公認コミュニティページ」と「マルチ募集一覧ページ」を開く方法について説明します。

 - [Lobi 公認コミュニティ](#1)
 - [Lobi マルチ募集一覧](#2)

<a name="1"></a>
# Lobi 公認コミュニティ
 
### 処理内容
 
- プレイヤーの端末にLobiがインストールされているかどうかをチェックします。
	- インストールされている場合、「公認コミュニティURL Scheme」でLobiを開きます。
	- インストールされていない場合、「公認コミュニティ Lobi web URL」をブラウザで開きます。
 
### 実装サンプル
 
実装サンプル内で使用する<ゲームページID>はLobiチームよりご案内差し上げます。  
 

### iOS: Lobiアプリの起動許可

iOS9以降でLobiアプリを起動するために、
`Info.plist`の`LSApplicationQueriesSchemes`に`lobi` を追記して下さい。

### Android: ゲームを起動するためのスキーム(ゲームにもどるボタンの有効化)
~~ゲームにもどるボタンを有効化するために、バックスキームを実装し<ゲームを起動するためのスキーム>をパラメータとして追加していただきます。
※こちらの機能はAndroidのみ対応が必要となります（iOSに関しては、ステータスバーの「前のアプリに戻るボタン」の使用を想定しております）~~  

~~パラメータは~~   
~~backScheme=<ゲームを起動するためのスキーム>~~  
~~ex) backScheme=hogehoge:~~  
~~backSchemeには「:」の付与を忘れないように注意してください~~  
  

※Androidに関しても、Backキーの使用を想定しており、バックスキームは2016年現在は非推奨とさせていただいております。Androidの場合、Lobiアプリ起動のための lobi:// スキームを利用するのに必要な特別な設定はありません。

 
#### iOSの実装サンプル
 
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
 
 
#### Androidの実装サンプル
 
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
				Application.OpenURL("https://web.lobi.co/special/community-lp/<ゲームページID>?backScheme=<ゲームを起動するためのスキーム>");
			} else {
				// Lobi is installed
				launchIntent.Dispose();
				using (AndroidJavaObject gamePageIntent = new AndroidJavaObject("android.content.Intent"))
				using (AndroidJavaClass uri = new AndroidJavaClass("android.net.Uri")) {
					gamePageIntent.Call<AndroidJavaObject>("setAction", "android.intent.action.VIEW");
					gamePageIntent.Call<AndroidJavaObject>("setData", uri.CallStatic<AndroidJavaObject>("parse", "lobi://game_community?gameId=<ゲームページID>&backScheme=<ゲームを起動するためのスキーム>"));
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

<a name="2"></a>
# Lobi マルチ募集一覧

Lobi 公認コミュニティのコードの

```
"...<ゲームページID>"
```
を

```
"...<ゲームページID>&page=multiplay"
```
に変更すると、Lobi マルチ募集一覧ページを開くことができます。
