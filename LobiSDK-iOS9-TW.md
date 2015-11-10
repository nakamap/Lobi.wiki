使LobiSDK於iOS9SDK下執行的方法。

※若要於iOS9下執行iOS8SDK所組建的應用程式，則不需要做下列的處理。

## 所有SDK的共通事項

#### 新增綱要(schema)至 LSApplicationQueriesSchemes

請於`Info.plist`的`LSApplicationQueriesSchemes`中追加`nakamapapp-<Client ID>`,`nakamap-sso`,`nakamap`,`lobi`。

※為了啟動SDK、與Lobi連線的必要設定

#### 將Bitcode設定為無効

目前LobiSDK不支援Bitcode。

請將[Build Settings]-[Enable Bitcode] 設定為`NO`

## RecSDK

#### 新增綱要(schema)至 LSApplicationQueriesSchemes

請於`Info.plist`的`LSApplicationQueriesSchemes`中追加`line`。

※ 為了分享到LINE的必要設定

#### App Transport Security 的例外設定

若ATS為開啟狀態，請於`Info.plist`中記上使ATS條件放寬的設定。

```
<key>NSAppTransportSecurity</key>
<dict>
    <key>NSExceptionDomains</key>
    <dict>
        <key>cloudfront.net</key>
        <dict>
            <key>NSExceptionRequiresForwardSecrecy</key>
            <false/>
            <key>NSIncludesSubdomains</key>
            <true/>
        </dict>
    </dict>
</dict>
```
※為了播放影片的必要設定