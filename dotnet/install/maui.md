---
title: Install VisioForge .NET SDKs in MAUI Apps via NuGet
description: Add video capture, playback, and editing to .NET MAUI apps. NuGet setup for Windows, Android, iOS, and macOS with VisioForge VideoView controls.
tags:
  - Video Capture SDK
  - Media Player SDK
  - Media Blocks SDK
  - Video Edit SDK
  - .NET
  - C++
  - MediaPlayerCoreX
  - Windows
  - macOS
  - Android
  - iOS
  - MAUI
  - Playback
  - C#
  - NuGet
primary_api_classes:
  - VideoView
  - MediaPlayerCoreX

---

# Integrating VisioForge SDKs with .NET MAUI Applications

## Overview

.NET Multi-platform App UI (MAUI) enables developers to build cross-platform applications for mobile and desktop from a single codebase. VisioForge provides comprehensive support for MAUI applications through the `VisioForge.DotNet.Core.UI.MAUI` NuGet package (namespace: `VisioForge.Core.UI.MAUI`), which contains specialized UI controls designed specifically for the .NET MAUI platform.

Our SDKs enable powerful multimedia capabilities across all MAUI-supported platforms:

[Video Capture SDK .NET](https://www.visioforge.com/video-capture-sdk-net){ .md-button .md-button--primary target="_blank" } [Video Edit SDK .NET](https://www.visioforge.com/video-edit-sdk-net){ .md-button .md-button--primary target="_blank" } [Media Blocks SDK .NET](https://www.visioforge.com/media-blocks-sdk-net){ .md-button .md-button--primary target="_blank" } [Media Player SDK .NET](https://www.visioforge.com/media-player-sdk-net){ .md-button .md-button--primary target="_blank" }

!!! tip "Looking for a working tutorial?"
    Once the packages are installed, walk through the [.NET MAUI Video Player Guide](../mediaplayer/guides/maui-player.md) — a full `VideoView` + `MediaPlayerCoreX` implementation with file picker, seek, and volume that runs on iOS, Android, macOS, and Windows from one codebase.

## Getting Started

### Installation

To begin using VisioForge with your MAUI project, install the required NuGet packages:

1. The SDK package for the product you are using - one of:
   - `VisioForge.DotNet.VideoCapture` - camera, screen and IP camera capture (`VideoCaptureCoreX`)
   - `VisioForge.DotNet.MediaPlayer` - file and network playback (`MediaPlayerCoreX`)
   - `VisioForge.DotNet.VideoEdit` - timeline editing and rendering (`VideoEditCoreX`)
   - `VisioForge.DotNet.MediaBlocks` - custom pipelines (`MediaBlocksPipeline`)
2. The core UI package: `VisioForge.DotNet.Core.UI.MAUI` - the `VideoView` control
3. Platform-specific redistributable (detailed in platform sections below)

```xml
<ItemGroup>
  <!-- Replace with the SDK package your app uses. -->
  <PackageReference Include="VisioForge.DotNet.MediaPlayer" Version="2026.*" />
  <PackageReference Include="VisioForge.DotNet.Core.UI.MAUI" Version="2026.*" />
</ItemGroup>
```

`VisioForge.DotNet.Core.UI.MAUI` only supplies the `VideoView` control. On its own it cannot
compile `VideoCaptureCoreX`, `MediaPlayerCoreX` or `VideoEditCoreX` - the SDK package above is
what brings those in.

### SDK Initialization

Proper initialization is essential for the VisioForge SDKs to function correctly within your MAUI application. This process must be completed in your `MauiProgram.cs` file.

```csharp
using SkiaSharp.Views.Maui.Controls.Hosting;
using VisioForge.Core.UI.MAUI;

public static class MauiProgram
{
    public static MauiApp CreateMauiApp()
    {
        var builder = MauiApp.CreateBuilder();
        builder
          .UseMauiApp<App>()
          // Initialize the SkiaSharp package by adding the below line of code
          .UseSkiaSharp()
          // Initialize the VisioForge MAUI package by adding the below line of code
          .ConfigureMauiHandlers(handlers => handlers.AddVisioForgeHandlers())
          // After initializing the VisioForge MAUI package, optionally add additional fonts
          .ConfigureFonts(fonts =>
          {
              fonts.AddFont("OpenSans-Regular.ttf", "OpenSansRegular");
              fonts.AddFont("OpenSans-Semibold.ttf", "OpenSansSemibold");
          });

        // Continue initializing your .NET MAUI App here
        return builder.Build();
    }
}
```

`AddVisioForgeHandlers` registers the `VideoView` handler. It does not load the native stack -
that is a separate call, and it must run before the first `VideoCaptureCoreX`,
`MediaPlayerCoreX`, `VideoEditCoreX` or `MediaBlocksPipeline` is constructed. Without it the
constructor throws `DllNotFoundException` on a clean machine:

```csharp
using VisioForge.Core;

// Async initialization (recommended - the first call builds the GStreamer registry
// and can take hundreds of milliseconds, which would freeze the UI thread).
await VisioForgeX.InitSDKAsync();

// Or synchronous initialization.
VisioForgeX.InitSDK();
```

Release the SDK when the page or the application shuts down:

```csharp
VisioForgeX.DestroySDK();
```

## Using VisioForge Controls in XAML

The `VideoView` control is the primary interface for displaying video content in your MAUI application. To use VisioForge controls in your XAML files:

1. Add the VisioForge namespace to your XAML file:

```xaml
xmlns:vf="clr-namespace:VisioForge.Core.UI.MAUI;assembly=VisioForge.Core.UI.MAUI"
```

2. Add the VideoView control to your layout:

```xaml
<vf:VideoView Grid.Row="0"               
                HorizontalOptions="FillAndExpand"
                VerticalOptions="FillAndExpand"
                x:Name="videoView"
                Background="Black"/>
```

The VideoView control adapts to the native rendering capabilities of each platform while providing a consistent API for your application code.

### Wait for the VideoView before starting

`videoView.GetVideoView()` returns `null` until MAUI has created the view's handler, and on Android and iOS that can still be the case in the page's `Appearing` event. A pipeline built with that `null` shows no video: it logs a warning that the renderer has no video view, or, where the app's GStreamer has no `glimagesink`, fails to start with an error saying so. Await `GetVideoViewAsync()` instead: it returns at once when the view is ready, otherwise as soon as it is.

```csharp
protected override async void OnAppearing()
{
    base.OnAppearing();

    var vv = await videoView.GetVideoViewAsync();
    _pipeline = new MediaBlocksPipeline();
    var renderer = new VideoRendererBlock(_pipeline, vv);
    // ...connect a source to renderer.Input, then await _pipeline.StartAsync()
}
```

## Platform-Specific Configuration

On iOS and Mac Catalyst, leave `PublishTrimmed` unset: the .NET SDK decides when those targets are trimmed, and a project that targets `net11.0-ios` or `net11.0-maccatalyst` fails to build when the property is set (unless `PublishAot` is enabled); control trimming with `MtouchLink` instead. If you added it following an earlier version of this page, remove it.

### Android Implementation

Android requires additional configuration steps to ensure proper operation:

#### 1. Add Java Bindings Library

The VisioForge SDK relies on native Android functionality that requires a custom Java bindings library:

1. Clone the binding library from our [GitHub repository](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/AndroidDependency)
2. Use `VisioForge.Core.Android.X10.csproj` from that folder. It targets `net10.0-android`, and a `net11.0-android` app references it as well.
3. Add the reference to your project file:

```xml
<ItemGroup Condition="$(TargetFramework.Contains('-android'))">
  <ProjectReference Include="..\..\..\AndroidDependency\VisioForge.Core.Android.X10.csproj" />
</ItemGroup>
```

#### 2. Add Android Redistributable Package

Include the Android-specific redistributable package:

```xml
<ItemGroup Condition="$(TargetFramework.Contains('-android'))">
  <PackageReference Include="VisioForge.CrossPlatform.Core.Android" Version="2026.*" />
</ItemGroup>
```

#### 3. Android Permissions

Ensure your AndroidManifest.xml includes the necessary permissions for camera, microphone, and storage access depending on your application's functionality. Common required permissions include:

- `android.permission.CAMERA`
- `android.permission.RECORD_AUDIO`
- `android.permission.READ_EXTERNAL_STORAGE`
- `android.permission.WRITE_EXTERNAL_STORAGE`

### iOS Configuration

iOS integration requires fewer steps but has some important considerations:

#### 1. Add iOS Redistributable

Add the iOS-specific package to your project:

```xml
<ItemGroup Condition="$(TargetFramework.Contains('-ios'))">
  <!-- The iOS redist version trails the SDK version on purpose - it tracks the
       GStreamer-iOS rebuild cadence, not the wrapper release. Do not bump it to
       match VisioForge.DotNet.*; there is no 2026.x on nuget.org. -->
  <PackageReference Include="VisioForge.CrossPlatform.Core.iOS" Version="[2026.12.22]"/>
</ItemGroup>
```

#### 2. Important Notes for iOS Development

- **Minimum iOS version**: set `<SupportedOSPlatformVersion Condition="$([MSBuild]::GetTargetPlatformIdentifier('$(TargetFramework)')) == 'ios'">18.0</SupportedOSPlatformVersion>` in the project. The native iOS libraries are built for iOS 18.0, and the MAUI template defaults to 15.0.
- **Interpreter for XAML (`net10.0-ios` and earlier target frameworks)**: set `<UseInterpreter Condition="$([MSBuild]::GetTargetPlatformIdentifier('$(TargetFramework)')) == 'ios'">true</UseInterpreter>` in the project. Without it, the app can stop at startup with an `aot-only mode` JIT error inside XAML code. This depends on the target framework, not on the installed SDK: a `net11.0-ios` app runs on CoreCLR, where the SDK warns that the property has no effect, so remove it there.
- **Use physical devices**: The SDK requires testing on physical iOS devices rather than simulators for full functionality.
- **Privacy descriptions**: Add the necessary usage description strings in your Info.plist file for camera and microphone access:
  - `NSCameraUsageDescription`
  - `NSMicrophoneUsageDescription`
  - `NSLocalNetworkUsageDescription` — required to reach a server or device on the local network. Without it, iOS 14+ silently drops LAN traffic (no prompt, no error).

### macOS Configuration

For macOS Catalyst applications:

#### 1. Local Network Access

If your application connects to a server or device on the local network, add
`NSLocalNetworkUsageDescription` to the Mac Catalyst `Info.plist`. Without this key, iOS and
Mac Catalyst can silently block local-network traffic without showing a permission prompt.

#### 2. Configure Runtime Identifiers

Mac Catalyst apps run on Apple Silicon Macs only (2026.12.3 is the last release for Intel Macs), so build for `maccatalyst-arm64`:

```xml
<PropertyGroup Condition="$([MSBuild]::IsOSPlatform('osx')) AND '$([System.Runtime.InteropServices.RuntimeInformation]::OSArchitecture)' == 'Arm64' AND $(TargetFramework.Contains('-maccatalyst'))">
  <RuntimeIdentifier>maccatalyst-arm64</RuntimeIdentifier>
</PropertyGroup>
```

#### 3. Interpreter for XAML

For `net10.0-maccatalyst` and earlier target frameworks, enable the interpreter for the same reason as on iOS (see the iOS notes above). Leave it out for `net11.0-maccatalyst`:

```xml
<PropertyGroup>
  <UseInterpreter Condition="$([MSBuild]::GetTargetPlatformIdentifier('$(TargetFramework)')) == 'maccatalyst'">true</UseInterpreter>
</PropertyGroup>
```

#### 4. Add macOS Redistributable

Add the macOS redistributable package - the same package macOS applications use. It carries the native libraries Mac Catalyst needs:

```xml
<!-- Custom NuGet package and target code for maccatalyst to copy NuGet redist files to app file -->
<ItemGroup Condition="$(TargetFramework.Contains('-maccatalyst'))">
  <PackageReference Include="VisioForge.CrossPlatform.Core.macOS" Version="[2026.12.22]" />
</ItemGroup>
```

#### 5. Copy Native Libraries into the App Bundle

Mac Catalyst does not copy these native libraries into the `.app` bundle by itself. Add this target: it runs after the bundle is created and before code signing, and copies every `.dylib` and `.so` into `Contents/MonoBundle`, where the SDK looks for them. Without it the app builds and launches, but the first SDK call throws `DllNotFoundException`:

```xml
<Target Name="CopyNativeLibrariesToMonoBundle" AfterTargets="BeforeCodeSign" Condition="$(TargetFramework.Contains('-maccatalyst'))">
  <Message Text="Starting CopyNativeLibrariesToMonoBundle target..." Importance="High" />
  <Error Condition="'$(AppBundleDir)' == ''" Text="AppBundleDir is empty: the Mac Catalyst app bundle was not created; not copying the native libraries." />
  <PropertyGroup>
    <MonoBundleDir>$(AppBundleDir)/Contents/MonoBundle</MonoBundleDir>
  </PropertyGroup>
  <Message Text="AppBundleDir: $(AppBundleDir)" Importance="High" />
  <Message Text="MonoBundleDir: $(MonoBundleDir)" Importance="High" />
  <MakeDir Directories="$(MonoBundleDir)" Condition="!Exists('$(MonoBundleDir)')" />
  <Copy SourceFiles="@(None-&gt;'%(FullPath)')" DestinationFolder="$(MonoBundleDir)" Condition="'%(Extension)' == '.dylib' Or '%(Extension)' == '.so'">
    <Output TaskParameter="CopiedFiles" ItemName="CopiedNativeFiles" />
  </Copy>
  <Message Text="Copied native files:" Importance="High" Condition="@(CopiedNativeFiles) != ''" />
  <Message Text=" - %(CopiedNativeFiles.Identity)" Importance="High" Condition="@(CopiedNativeFiles) != ''" />
  <Message Text="Finished CopyNativeLibrariesToMonoBundle target." Importance="High" />
</Target>
```

After a build, check the `Contents/MonoBundle` folder inside the `.app`: it should contain the `.dylib` files. The default build hides the target's messages - the .NET 9+ terminal logger does not print them - so to see the copy list, build with `dotnet build -v:d -tl:off` or pass `-bl` and open the `.binlog` in the MSBuild Structured Log Viewer; the target then prints `AppBundleDir:` and every copied file under `Copied native files:`. If the folder has no native libraries, they did not reach the bundle.

For more detailed information about macOS deployment, refer to our [macOS](../deployment-x/macOS.md) documentation page.

### Windows Configuration

For Windows applications, you need to include several redistributable packages:

#### 1. Add Base Windows Redistributables

Include the core Windows packages:

```xml
<ItemGroup Condition="$(TargetFramework.Contains('-windows'))">
  <PackageReference Include="VisioForge.CrossPlatform.Core.Windows.x64" Version="2026.*" />
</ItemGroup>
```

#### 2. Add Extended Codec Support (Optional but Recommended)

For enhanced media format support, include the libAV (FFMPEG) package:

```xml
<ItemGroup Condition="$(TargetFramework.Contains('-windows'))">
  <PackageReference Include="VisioForge.CrossPlatform.Libav.Windows.x64" Version="2026.*" />
</ItemGroup>
```

### Performance Optimization

For optimal performance across platforms:

1. Use hardware acceleration when available
2. Adjust video resolution based on the target device capabilities
3. Consider memory constraints on mobile devices when processing large media files

## Troubleshooting Common Issues

- **Blank video display**: Ensure proper permissions are granted on mobile platforms
- **Missing codecs**: Verify all platform-specific redistributable packages are correctly installed
- **Performance issues**: Check that hardware acceleration is enabled when available
- **Deployment errors**: Confirm runtime identifiers are correctly specified for the target platform

## Conclusion

The VisioForge SDK provides a comprehensive solution for adding powerful multimedia capabilities to your .NET MAUI applications. By following the platform-specific setup instructions and best practices outlined in this guide, you can create rich cross-platform applications with advanced video and audio features.

For additional examples and sample code, visit our [GitHub repository](https://github.com/visioforge/.Net-SDK-s-samples).

## Next Steps

- [.NET MAUI Video Player Guide](../mediaplayer/guides/maui-player.md) — complete `VideoView` tutorial with seek, volume, and file picker
- [Avalonia Player Guide](../mediaplayer/guides/avalonia-player.md) — desktop-first cross-platform alternative (includes Linux)
- [Android Player Guide](../mediaplayer/guides/android-player.md) — Android-only deployment details
