# Building Against iOS 10
Apple introduced Webview ATS as part of the iOS SDK 10. This requires all apps to use SSL for network calls. The current SDK version still works via HTTP and we must have our customers manually disable ATS to have ads displayed. Update your `Info.plist` with the following:

```xml
    <key>NSAppTransportSecurity</key>
    <dict>
        <key>NSAllowsArbitraryLoads</key>
        <true/>
        <key>NSAllowsArbitraryLoadsInWebContent</key>
        <true/>
    </dict>
```
