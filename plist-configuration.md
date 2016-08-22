# Plist Configuration

The Yieldmo SDK's initial default configuration in your app can be modified through the use of an optional plist file. You can create a `YieldmoConfiguration.plist` file in your Xcode project which can take the following keys:

Key | Type | Default Value
--- | --- | ---
*shouldUseLogging* | **Boolean** | *see [below](#shoulduselogging)
*shouldAutomaticallyFetchLocation* | **Boolean** | `NO`
*shouldUseExternalBrowser* | **Boolean** | `NO`

--------------------

## Configuration Overview

### _shouldUseLogging_

There are several Yieldmo SDK log levels. By default, the log level is set to `YMLogLevelInfo`. This can be modified either through code, or through the `YieldmoConfiguration.plist` file.

If you choose to modify the log level through the plist file, setting `shouldUseLogging` to `YES` changes the initial log level to `YMLogLevelDebug`. Setting `shouldUseLogging` to `NO` changes the initial log level to `YMLogLevelNone`. If you set the log level by calling `setLogLevel`, the log level set through code will take precedence over the log level set initially through plist.

For more information on Yieldmo log levels and how to set the level through code, see our [Logging](logging) page.

------


### _shouldAutomaticallyFetchLocation_

Location can be passed to the Yieldmo SDK via the `setLocation`, which takes a CLLocation object. If you choose to pass the location in this manner, the onus is on you, the developer, to handle all location polling on your end. However, there is an alternate method to pass location information to the Yieldmo SDK without ever calling the `setLocation`. You can pass the location polling responsibility to the SDK itself via `shouldAutomaticallyFetchLocation`.

If you set `shouldAutomaticallyFetchLocation` to `YES` in your `YieldmoConfiguration.plist` file, be sure to also do the following in order for location polling to work correctly:

1. In your `Info.plist` add the key `NSLocationWhenInUseUsageDescription` and set its value to the message you want to give the user about location permissions.

1. In your AppDelegate, add a property to hold a reference to the CLLocationManager:
```objective-c
    @property (strong, nonatomic) CLLocationManager * manager;
```
1. In your AppDelegate's `application:didFinishLaunchingWithOptions:` method add the following:
```objective-c
    self.manager = [[CLLocationManager alloc] init];
    self.manager.delegate = self;
    if ([CLLocationManager authorizationStatus] == kCLAuthorizationStatusNotDetermined) {
      [self.manager requestWhenInUseAuthorization];
    }
```

-----


### _shouldUseExternalBrowser_

The YMPlacementView's default behavior when a user taps on an ad that links to a web URL is to present a modal view controller to display the content in-app. If you would prefer to change this behavior to launch an external web browser instead, you can set `shouldUseExternalBrowser` to `YES`.  We recommend the default method of launching ads in a modal, as it makes it easier for users to return to your app after engaging with an ad. 
