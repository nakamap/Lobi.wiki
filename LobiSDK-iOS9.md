LobiSDKをiOS9SDKで動作させる方法です。

※iOS8SDKでビルドしたアプリをiOS9で動作させる場合、下記対処は不要です

## 全SDK共通

#### LSApplicationQueriesSchemes へのスキーマ追加

`Info.plist`の`LSApplicationQueriesSchemes`に`nakamapapp-<クライアントID>`,`nakamap-sso`,`nakamap`,`lobi` を追記して下さい。

※SDKの起動、Lobi連携に必要な設定となります

#### Bitcodeを無効に設定

現状では、LobiSDKはBitcodeに対応しておりません。

[Build Settings]-[Enable Bitcode] を`NO`に設定して下さい

## RecSDK

#### LSApplicationQueriesSchemes へのスキーマ追加

`Info.plist`の`LSApplicationQueriesSchemes`に`line` を追記して下さい。

※ LINEへのシェアに必要な設定となります

#### App Transport Security の例外設定

ATSを有効にしている場合、ATS の条件を下げる設定を`Info.plist`に記載して下さい。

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
※動画の再生に必要な設定となります