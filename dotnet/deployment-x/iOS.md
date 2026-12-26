---
title: iOS Deployment Guide for VisioForge .NET Video SDKs
description: Deploy .NET apps to iOS with VisioForge SDK integration, permissions, architecture support, and cross-platform deployment best practices.
tags:
  - Video Capture SDK
  - Media Player SDK
  - Media Blocks SDK
  - Video Edit SDK
  - .NET
  - VideoCaptureCoreX
  - iOS
  - MAUI
  - Capture
  - Encoding
  - C#
  - NuGet
  - Entitlements
primary_api_classes:
  - VideoView
  - IVideoView
  - VideoCaptureCoreX

---

# Apple iOS Deployment Guide

[Video Capture SDK .NET](https://www.visioforge.com/video-capture-sdk-net){ .md-button .md-button--primary target="_blank" } [Video Edit SDK .NET](https://www.visioforge.com/video-edit-sdk-net){ .md-button .md-button--primary target="_blank" } [Media Player SDK .NET](https://www.visioforge.com/media-player-sdk-net){ .md-button .md-button--primary target="_blank" } [Media Blocks SDK .NET](https://www.visioforge.com/media-blocks-sdk-net){ .md-button .md-button--primary target="_blank" }

## Overview

This comprehensive guide walks you through the process of deploying VisioForge SDK-powered applications to Apple iOS devices. The VisioForge SDK provides a powerful framework for building media-rich applications on iOS, offering robust support for video capture, editing, playback, and processing capabilities.

The iOS deployment process involves several key considerations, from package management to permission handling and performance optimization. This document will guide you through each step to ensure a smooth deployment experience.

## System Requirements

Before beginning your iOS deployment process, ensure your development environment meets the following requirements:

### Hardware Requirements

- Apple Mac computer for development (required for iOS app signing)
- iOS device for testing (strongly recommended over simulators)
- Sufficient storage space for development tools and application assets

### Software Requirements

- Apple iOS device running iOS 18.0 or later
- .NET 10 or .NET 11 SDK with the iOS workload (`dotnet workload install ios`); the SDK targets `net10.0-ios` and `net11.0-ios`
- The Xcode version your iOS workload requires (Xcode 26 or later for .NET 10, Xcode 27.2 or later for .NET 11)
- Apple Developer account (required for app signing and distribution)
- JetBrains Rider or Visual Studio Code (Visual Studio for Mac was retired in 2024)

## Architecture Support

The VisioForge SDK for iOS provides native support for both major iOS device architectures:

### ARM64 Support

- Compatible with all modern iOS devices (iPhone X and newer)
- Optimized native libraries for maximum performance
- Hardware-accelerated video processing where supported by the device

## Installation Process

Follow these steps to properly set up and deploy your VisioForge-powered iOS application:

1. Install the .NET SDK and the iOS workload
2. Create a new iOS project in your preferred IDE (JetBrains Rider or Visual Studio Code)
3. Add the required NuGet packages to your project (detailed in the next section)
4. Configure the necessary permissions and entitlements in your app's Info.plist file
5. Implement your application logic using the VisioForge SDK components
6. Build, sign, and deploy your application to test devices

## NuGet Packages

The VisioForge SDK for iOS is distributed through NuGet packages:

### Core Packages

- [VisioForge.DotNet.Core](https://www.nuget.org/packages/VisioForge.DotNet.Core) - Core package containing core classes and UI controls, including video playback and display components. This is platform-independent and can be used in any .NET project.

### UI Packages

Each UI package has the same VideoView controls but different implementations for the target platform:

#### .NET iOS target platform

- [VisioForge.Core](https://www.nuget.org/packages/VisioForge.DotNet.Core) - Contains UI controls and all core classes for the iOS platform.

#### .NET MAUI target platform

- [VisioForge.DotNet.Core.UI.MAUI](https://www.nuget.org/packages/VisioForge.DotNet.Core.UI.MAUI) - Contains UI controls for the MAUI platform.

### Redist Packages

- [VisioForge.CrossPlatform.Core.iOS](https://www.nuget.org/packages/VisioForge.CrossPlatform.Core.iOS) - Contains the core redistribution components required for any iOS application using VisioForge technologies.

You can add these packages using the NuGet Package Manager in your IDE or by adding the following to your project file (use the latest versions):

```xml
<ItemGroup Condition="$(TargetFramework.Contains('-ios'))">
  <PackageReference Include="VisioForge.DotNet.Core" Version="2026.*" />
  <!-- The iOS redist version trails the SDK version on purpose - it tracks the
       GStreamer-iOS rebuild cadence, not the wrapper release. Do not bump it to
       match VisioForge.DotNet.*; there is no 2026.x on nuget.org. -->
  <PackageReference Include="VisioForge.CrossPlatform.Core.iOS" Version="[2026.12.25]"/>
</ItemGroup>
```

Note: Replace version numbers with the latest available releases.

### Computer Vision with OpenCV

For the OpenCV blocks (`VisioForge.Core.MediaBlocks.OpenCV`, `VideoStabilizationBlock` among them), also add:

- [VisioForge.CrossPlatform.OpenCV.iOS](https://www.nuget.org/packages/VisioForge.CrossPlatform.OpenCV.iOS)

The package links one static library with OpenCV inside into your app, for iOS devices and arm64 simulators, and copies the Haar cascade files that `CVFaceDetectBlock`, `CVFaceBlurBlock` and `CVHandDetectBlock` load by default into the app bundle. The SDK registers the plugin at startup; without the package each OpenCV block's `IsAvailable()` returns `false`. In a multi-target MAUI project, keep it inside the `-ios` condition:

```xml
<ItemGroup Condition="$(TargetFramework.Contains('-ios'))">
  <PackageReference Include="VisioForge.CrossPlatform.OpenCV.iOS" Version="[2026.11.12.2]"/>
</ItemGroup>
```

## Required Permissions and Entitlements

iOS applications require explicit permissions for accessing device features like cameras, microphones, and the photo library. Configure these permissions in your app's Info.plist file:

### Camera Access

Every iOS app that uses the SDK needs this key, even one that only plays files. The native runtime contains camera code, and App Store Connect rejects a build without the key with error `ITMS-90683`. iOS shows the text to the user only when the app opens the camera:

```xml
<key>NSCameraUsageDescription</key>
<string>This app requires camera access for video recording</string>
```

### Microphone Access

Required for audio recording:

```xml
<key>NSMicrophoneUsageDescription</key>
<string>This app requires microphone access for audio recording</string>
```

### Photo Library Access

Required for saving videos to the device's photo library:

```xml
<key>NSPhotoLibraryUsageDescription</key>
<string>This app requires access to the photo library to save videos</string>
```

### Example Info.plist Configuration

Here's a complete example of an Info.plist file with all necessary permissions:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>LSRequiresIPhoneOS</key>
    <true/>
    <key>UIDeviceFamily</key>
    <array>
        <integer>1</integer>
        <integer>2</integer>
    </array>
    <key>UIRequiredDeviceCapabilities</key>
    <array>
        <string>arm64</string>
    </array>
    <key>UISupportedInterfaceOrientations</key>
    <array>
        <string>UIInterfaceOrientationPortrait</string>
        <string>UIInterfaceOrientationLandscapeLeft</string>
        <string>UIInterfaceOrientationLandscapeRight</string>
    </array>
    <key>UISupportedInterfaceOrientations~ipad</key>
    <array>
        <string>UIInterfaceOrientationPortrait</string>
        <string>UIInterfaceOrientationPortraitUpsideDown</string>
        <string>UIInterfaceOrientationLandscapeLeft</string>
        <string>UIInterfaceOrientationLandscapeRight</string>
    </array>
    <key>XSAppIconAssets</key>
    <string>Assets.xcassets/appicon.appiconset</string>
    <key>UIApplicationSceneManifest</key>
    <dict>
        <key>UIApplicationSupportsMultipleScenes</key>
        <false/>
        <key>UISceneConfigurations</key>
        <dict>
            <key>UIWindowSceneSessionRoleApplication</key>
            <array>
                <dict>
                    <key>UISceneConfigurationName</key>
                    <string>Default Configuration</string>
                    <key>UISceneDelegateClassName</key>
                    <string>SceneDelegate</string>
                </dict>
            </array>
        </dict>
    </dict>
    <key>NSCameraUsageDescription</key>
    <string>Camera access is required for video recording</string>
    <key>NSMicrophoneUsageDescription</key>
    <string>Microphone access is required for audio recording</string>
    <key>NSPhotoLibraryUsageDescription</key>
    <string>Photo library access is required to save videos</string>
</dict>
</plist>
```

## App Store Privacy Manifest

Apple asks for a privacy manifest from the app and from the third-party SDKs it links. Starting with the release after 2026.12.24, `VisioForge.CrossPlatform.Core.iOS` contains a `PrivacyInfo.xcprivacy` at the root of `GStreamerX.framework`, in the device and in the simulator slice. The native runtime links OpenSSL, which is on Apple's list of SDKs that need a manifest.

Apple also asks for a signature on some third-party SDKs, OpenSSL among them, when they are added as binary dependencies. `GStreamerX.framework` carries no VisioForge signature: the device binaries are unsigned, and the simulator binaries carry only an ad-hoc signature. If App Store Connect reports `ITMS-91065` for `GStreamerX.framework`, write to VisioForge support with the full text of the message.

Your app still needs its own `PrivacyInfo.xcprivacy` at the app root. The .NET runtime requires the file, the static `VisioForge_VAP` library is linked into the app binary, and the native runtime calls `statfs`, a disk-space entry the framework manifest does not declare. A minimal app manifest:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>NSPrivacyTracking</key>
    <false/>
    <key>NSPrivacyTrackingDomains</key>
    <array/>
    <key>NSPrivacyCollectedDataTypes</key>
    <array/>
    <key>NSPrivacyAccessedAPITypes</key>
    <array>
        <dict>
            <key>NSPrivacyAccessedAPIType</key>
            <string>NSPrivacyAccessedAPICategoryFileTimestamp</string>
            <key>NSPrivacyAccessedAPITypeReasons</key>
            <array>
                <string>C617.1</string>
            </array>
        </dict>
        <dict>
            <key>NSPrivacyAccessedAPIType</key>
            <string>NSPrivacyAccessedAPICategorySystemBootTime</string>
            <key>NSPrivacyAccessedAPITypeReasons</key>
            <array>
                <string>35F9.1</string>
            </array>
        </dict>
        <dict>
            <key>NSPrivacyAccessedAPIType</key>
            <string>NSPrivacyAccessedAPICategoryDiskSpace</string>
            <key>NSPrivacyAccessedAPITypeReasons</key>
            <array>
                <string>E174.1</string>
            </array>
        </dict>
    </array>
</dict>
</plist>
```

Add `3B52.1` to `NSPrivacyAccessedAPICategoryFileTimestamp` if your app lets users open files through the document picker.

If your app reads or writes `NSUserDefaults` itself, or uses MAUI `Preferences`, also declare `NSPrivacyAccessedAPICategoryUserDefaults` with reason `CA92.1`.

The iOS runtime also contains references to `NSUserDefaults` (`standardUserDefaults`) and to `activeInputModes`, the list of active keyboards, that no SDK code path calls. The framework manifest therefore declares neither category. App Store Connect can match the API name in the binary, so an `ITMS-91053` email may name UserDefaults or ActiveKeyboards. Declare the category in the app's own manifest only if the app makes that access: `NSPrivacyAccessedAPICategoryUserDefaults` with reason `CA92.1`, as above; for `NSPrivacyAccessedAPICategoryActiveKeyboards`, `54BD.1` requires an app with text fields whose interface changes with the active keyboard, and `3EC4.1` a custom keyboard app. If the reference comes only from `GStreamerX`, no reason applies and the runtime has to drop it; contact VisioForge support.

Add the file to the project as a `BundleResource`:

```xml
<ItemGroup>
  <BundleResource Include="PrivacyInfo.xcprivacy" LogicalName="PrivacyInfo.xcprivacy" />
</ItemGroup>
```

In a Mac Catalyst app, the app manifest goes in the `Contents/Resources` folder of the bundle.

If App Store Connect reports the disk space API in an `ITMS-91053` email, declare `NSPrivacyAccessedAPICategoryDiskSpace` with reason `E174.1` in the app's own manifest, as in the example above.

## Runtime Permission Handling

In addition to declaring permissions in your Info.plist file, you should also request permissions at runtime. Here's an example of how to request camera and microphone permissions:

```csharp
using System.Diagnostics;
using Photos;

// Request camera permission
private async Task RequestCameraPermissionAsync()
{
    var status = await Permissions.RequestAsync<Permissions.Camera>();
    if (status != PermissionStatus.Granted)
    {
        // Handle permission denial
        Debug.WriteLine("Camera permission denied");
    }
}

// Request microphone permission
private async Task RequestMicrophonePermissionAsync()
{
    var status = await Permissions.RequestAsync<Permissions.Microphone>();
    if (status != PermissionStatus.Granted)
    {
        // Handle permission denial
        Debug.WriteLine("Microphone permission denied");
    }
}

// Request photo library permission (iOS specific)
private void RequestPhotoLibraryPermission()
{
    PHPhotoLibrary.RequestAuthorization(status =>
    {
        if (status == PHAuthorizationStatus.Authorized)
        {
            Debug.WriteLine("Photo library access granted");
        }
        else
        {
            Debug.WriteLine("Photo library access denied");
        }
    });
}
```

## SDK Initialization

Properly initialize the VisioForge SDK in your application's lifecycle:

```csharp
// In your AppDelegate or application startup code
// The window SceneDelegate creates is kept here
public override UIWindow? Window { get; set; }

public override bool FinishedLaunching(UIApplication app, NSDictionary options)
{
    // Initialize the VisioForge SDK
    VisioForge.Core.VisioForgeX.InitSDK();
    
    // Your other initialization code
    
    return true;
}

// Clean up on application termination
public override void WillTerminate(UIApplication application)
{
    // Clean up VisioForge SDK resources
    VisioForge.Core.VisioForgeX.DestroySDK();
    
    // Your other cleanup code
}
```

!!! warning "iOS 27: the scene lifecycle is required"
    Apps built with the iOS 27 SDK must adopt the UIKit scene lifecycle. Without `UIApplicationSceneManifest` in `Info.plist`, iOS kills the app at launch, before any UI appears. `InitSDK()` can stay in `FinishedLaunching`, but the window must be created in a `SceneDelegate` from the connecting `UIWindowScene`, not in `FinishedLaunching`.

Add the scene manifest to `Info.plist` (the complete example above already has it):

```xml
<key>UIApplicationSceneManifest</key>
<dict>
    <key>UIApplicationSupportsMultipleScenes</key>
    <false/>
    <key>UISceneConfigurations</key>
    <dict>
        <key>UIWindowSceneSessionRoleApplication</key>
        <array>
            <dict>
                <key>UISceneConfigurationName</key>
                <string>Default Configuration</string>
                <key>UISceneDelegateClassName</key>
                <string>SceneDelegate</string>
            </dict>
        </array>
    </dict>
</dict>
```

Create the window in `SceneDelegate.cs`:

```csharp
[Register("SceneDelegate")]
public class SceneDelegate : UIResponder, IUIWindowSceneDelegate
{
    [Export("window")] public UIWindow? Window { get; set; }

    [Export("scene:willConnectToSession:options:")]
    public void WillConnect(UIScene scene, UISceneSession session, UISceneConnectionOptions connectionOptions)
    {
        if (scene is not UIWindowScene windowScene)
        {
            return;
        }

        // Keep the window in AppDelegate: a scene that reconnects gets the same window back.
        // MainViewController stands for your own root view controller.
        var app = (AppDelegate)UIApplication.SharedApplication.Delegate;
        app.Window ??= new UIWindow(windowScene) { RootViewController = new MainViewController() };
        Window = app.Window;
        Window.WindowScene = windowScene;
        Window.MakeKeyAndVisible();
    }
}
```

### .NET MAUI Apps

In a MAUI app, MAUI creates the window itself, so the native `SceneDelegate` above is not needed. Add the same `UIApplicationSceneManifest`, with `__MAUI_DEFAULT_SCENE_CONFIGURATION__` as the `UISceneConfigurationName` (MAUI looks its configuration up by that name), to `Platforms/iOS/Info.plist` (and to `Platforms/MacCatalyst/Info.plist` if you target Mac Catalyst), keep the template's `AppDelegate : MauiUIApplicationDelegate`, and add an empty `SceneDelegate` next to it:

```csharp
// Platforms/iOS/SceneDelegate.cs, and the same file in Platforms/MacCatalyst/
using Foundation;

[Register("SceneDelegate")]
public class SceneDelegate : MauiUISceneDelegate
{
}
```

The iOS [agent skills](../agent-skills/index.md) (`media-player-sdk-x-ios`, `video-capture-sdk-x-ios`, `media-blocks-sdk-net-ios`) bundle a complete `SceneDelegate.cs` and `Info.plist`.

## Implementation Best Practices

### Using VideoView Controls

The VisioForge SDK provides a `VideoView` control for displaying video content. On iOS `VideoView` is a Metal-accelerated `MTKView` subclass that implements `IVideoView` directly (use `VideoViewGL` if you need the legacy OpenGL-backed `UIView` variant):

```csharp
// Create a VideoView instance — VideoView implements IVideoView, so no casting/helper call is needed
var videoView = new VisioForge.Core.UI.Apple.VideoView(new CGRect(0, 0, UIScreen.MainScreen.Bounds.Width, UIScreen.MainScreen.Bounds.Height));
View.AddSubview(videoView);

// Pass the videoView itself where an IVideoView is expected
var captureCore = new VideoCaptureCoreX(videoView);
```

You can add the VideoView using a storyboard or code.

### Resource Management

iOS devices have limited resources compared to desktop computers. Follow these best practices:

1. Release resources when not in use
2. Use lower resolution settings for real-time processing
3. Implement proper lifecycle management in your ViewControllers
4. Test on actual devices, not just simulators

## Testing and Debugging

### Physical Device Testing

While the iOS simulator can be useful for basic interface testing, it has significant limitations for media applications:

- Simulator may have performance issues during video encoding at high resolutions
- Camera and microphone are not available in the simulator
- Hardware acceleration features may not be available or may behave differently

**Always test your media application on physical iOS devices before release.**

### Common Performance Considerations

When deploying media applications to iOS, consider these performance factors:

1. **Resolution and frame rate:** Lower these settings for better performance on older devices
2. **Encoder selection:** Use hardware-accelerated encoders when available
3. **Memory management:** Implement proper disposal of large objects and monitor memory usage
4. **Battery impact:** Media processing is power-intensive; implement power-saving measures

## Troubleshooting Common Issues

### Permission Denials

If your app can't access the camera or microphone:

1. Verify all required permissions are in your Info.plist
2. Check that you're requesting permissions at runtime before attempting to use the hardware
3. Test if the user has manually denied permissions in iOS Settings

### Library Loading Errors

If you encounter errors loading native libraries:

1. Verify all required NuGet packages are properly installed
2. Check for conflicting package versions
3. Ensure you're targeting the correct iOS architecture (ARM64)

## Additional Resources

- Visit the [VisioForge GitHub repository](https://github.com/visioforge/.Net-SDK-s-samples) for code samples and example projects
- Browse the [VisioForge API documentation](https://api.visioforge.org/dotnet/api/index.html) for comprehensive SDK reference

---
By following this deployment guide, you should be able to successfully create, configure, and deploy VisioForge-powered applications to iOS devices. For specific questions or advanced configuration needs, please contact VisioForge technical support.