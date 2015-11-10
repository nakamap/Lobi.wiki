從Nakamap SDK遷移到LobiSDK的範例（啟動）

#遷移方法

* 從專案中刪除Nakamap.bundle, Nakamap.framework
* 依照[Lobi SDK的導入前置流程](https://github.com/kayac/Lobi/wiki/About-LobiChatSDK-TW#lobi-sdk%E5%B0%8E%E5%85%A5%E3%81%BE%E3%81%A7%E3%81%AE%E3%83%95%E3%83%AD%E3%83%BC)設定專案並更改原始碼（※）

※原始碼的變更範例

* 變更Class名稱（NKAPI→LobiAPI等）
* 變更要匯入的標頭檔案（`#import <Nakamap/Nakamap.h>`→`#import <LobiCore/LobiCore.h>`等）
* 顯示未讀資訊
   * 建立一個顯示未讀的View（任意一個可以顯示字串的View）來代替未讀標記（NKBadgeButton）
   * 用下述API取得未讀件數，並更新上述的View顯示

```用以取得未讀件數的API
//取得有聊天訊息未讀的群組數
/**
 * 取得有聊天訊息未讀的群組數。
 * 成功時，response為@{@"count":(NSString *)value}的NSDictionary。
 * 若有10件以上未讀訊息的群組，此時的回應則為@{@"count":@"9+"}。
 */
+ (void)getUnreadGroupCountWithHandler:(LobiNetworkHandler)handler;

/**
 * 指定群組，取得未讀的聊天訊息數。
 * 成功時，response為@{@"count": (NSNumber *)value}的NSDictionary。
 *
 * @param groupExternalID 指定取得未讀聊天訊息數的群組ID。
 */
+ (void)getUnreadCountGroupWithExternalID:(NSString *)externalID
                               completion:(LobiNetworkHandler)handler;
```

#有關啟動Lobi的變更事項

* 變更SDK初始化的方法
* 變更註冊API（如signupWithBaseName:handler:等）的參數所指定的handler的資料型態
* 精簡叫出Lobi頁面的程式碼

※具體的變更範例請參照下列的「程式碼範例」

#程式碼範例

```nakamap SDK的程式碼
// nakamap SDK的初始化（於應用程式啟動時等情況只執行1次）
NKConfiguration *configuration = [NKConfiguration currentConfiguration];
configuration.clientID = @"<Client ID>";
configuration.accountBaseName = @"<預設的使用者名稱>";

-----
// 啟動Nakamap
void (^resBlock)(NKAPIStatusCode code, id response) = ^(NKAPIStatusCode code, id response) {
	if (code == NKAPIStatusCodeSuccess) {
		// 顯示Nakamap的頁面
		NKNakamapViewController *viewController = [[NKNakamapViewController alloc] init];
		viewController.customTransitionEnabled = YES;
		[parent presentModalViewController:viewController animated:YES];
	}
	else {
 		// error
	}
};

if (encryptedID) { 
	// 有ExId時
	[NKAPI signupWithBaseName:@"<預設的使用者名稱>"
		  encryptedExternalID:@"{ENCRYPTED_EXTERNAL_ID}"
						   IV:@"{IV}"
					  handler:resBlock];
}
else { 
	// 無ExId時
	[NKAPI signupWithBaseName:@"<預設的使用者名稱>"
					  handler:resBlock];
}
```


```LobiSDK的程式碼
// LobiSDK的初始化與viewController的設定（於應用程式啟動時等情況只執行1次）
[LobiCore setupClientId:cliendID accountBaseName:accountBaseName];
[LobiCore setRootViewController:self.window.rootViewController];

-----
// 啟動Lobi
void (^resBlock)(LobiNetworkResponse *res) = ^(LobiNetworkResponse *res) {
	if (!res.error) {
		// 顯示公開群組的聊天頁面
		[LobiChat presentGroupListWithGroupListType:LobiChatGroupListTypePublic];
	}
	else {
		// error
	}
};

if (encryptedExternalID) {
	// 有ExId時
	[LobiAPI signupWithBaseName:@"<預設的使用者名稱>"
			encryptedExternalId:@"{ENCRYPTED_EXTERNAL_ID}"
					  encryptIv:@"{IV}"
						handler:resBlock];
}
else {
	// 無ExId時
	[LobiAPI signupWithBaseName:@"<預設的使用者名稱>"
					 completion:resBlock];
}
```