---
title: Deploy VisioForge .NET SDK on macOS — Intel & Apple Silicon
description: Deploy VisioForge .NET SDK apps on macOS. NuGet packages, NSView integration, App Store publishing, and native library setup for Apple Silicon (ARM64).
tags:
  - Video Capture SDK
  - Media Player SDK
  - Media Blocks SDK
  - Video Edit SDK
  - .NET
  - macOS
  - MAUI
  - GStreamer
  - C#
  - NuGet
  - Entitlements
primary_api_classes:
  - VideoView
  - VideoViewGL

---

# Apple macOS Deployment Guide

[Video Capture SDK .NET](https://www.visioforge.com/video-capture-sdk-net){ .md-button .md-button--primary target="_blank" } [Video Edit SDK .NET](https://www.visioforge.com/video-edit-sdk-net){ .md-button .md-button--primary target="_blank" } [Media Player SDK .NET](https://www.visioforge.com/media-player-sdk-net){ .md-button .md-button--primary target="_blank" } [Media Blocks SDK .NET](https://www.visioforge.com/media-blocks-sdk-net){ .md-button .md-button--primary target="_blank" }

## Introduction

VisioForge's powerful .NET SDKs provide comprehensive media processing capabilities for macOS developers. Whether you're building video capture applications, media players, video editors, or complex media processing pipelines, our SDKs offer the tools you need to deliver high-quality solutions on Apple's platforms.

The VisioForge SDK provides comprehensive support for macOS application development using .NET technologies. You can leverage this SDK to build robust media processing applications that run natively on macOS, on Apple Silicon (ARM64).

This guide covers everything you need to know to set up, configure, and deploy applications for macOS and MacCatalyst environments using the VisioForge SDK. Whether you're building traditional macOS applications or cross-platform solutions using frameworks like MAUI or Avalonia, this document will help you navigate the installation and deployment process.

## System Requirements

Before starting the installation and deployment process, ensure your development environment meets the following requirements:

### Hardware Requirements

- Mac computer with Apple Silicon (ARM64); 2026.12.3 is the last release for Intel (x64) Macs
- Minimum 8GB RAM (16GB recommended for video processing)
- Sufficient disk space for development tools and application assets

### Software Requirements

- macOS 12 (Monterey) or later (latest version recommended)
  - macOS Monterey (12.x)
  - macOS Ventura (13.x)
  - macOS Sonoma (14.x)
  - Future macOS releases (with ongoing updates)
- Xcode 12 or later with Command Line Tools installed
- .NET 6.0 SDK or later
- Visual Studio for Mac or JetBrains Rider (recommended IDEs)

To install XCode Command Line Tools, run the following in Terminal:

```bash
xcode-select --install
```

## Architecture Support

The VisioForge SDK for macOS runs on Apple Silicon (ARM64) only. Its native packages ship ARM64 binaries alone, for macOS and Mac Catalyst apps.

### Intel (x64) Support

- Current releases do not run on Intel-based Mac computers
- **2026.12.3 is the last release that runs on Intel Macs.** An app that must still run there keeps the SDK packages at 2026.12.3 and pins the native packages, with exact versions (`[...]`), to their last universal builds: `VisioForge.CrossPlatform.Core.macOS` 2026.11.30, `Core.macOS.Adds` 2026.11.29, `OpenCV.macOS` 2026.11.12.2, `AWS.macOS` 2026.12.2, `Core.iOS` 2026.11.26 and `VisioForge.DotNet.Core.Redist.VideoFingerprinting` 2026.11.17
- An x64 build of an app cannot load the ARM64 native libraries, under Rosetta 2 or otherwise

### Apple Silicon (ARM64) Support

- Native support for M1, M2, and newer Apple Silicon chips
- Optimized ARM64 native libraries for maximum performance
- Hardware acceleration leveraging Apple's Neural Engine where applicable

### Runtime Identifiers

Build for `osx-arm64` (Mac Catalyst: `maccatalyst-arm64`). A Release build of a `net*-macos` app produces both architectures by default, and its x64 half would have no native libraries, so set the identifier explicitly:

```xml
<PropertyGroup>
  <RuntimeIdentifiers>osx-arm64</RuntimeIdentifiers>
  <UseHardenedRuntime>true</UseHardenedRuntime>
</PropertyGroup>
```

`Microsoft.NET.Sdk.Web` projects (Blazor Server and other ASP.NET Core hosts) cannot use that recipe. Release builds a universal `.app` on macOS by default, and a Web project's static web assets manifest is then written only per runtime identifier, while the build that reads it looks in the shared folder: `dotnet build -c Release` fails with `Manifest file at 'obj/Release/net10.0-macos/staticwebassets.build.json' not found`, and setting `RuntimeIdentifiers` explicitly breaks Debug the same way. Pin a single runtime identifier instead — a Web SDK host also needs its own bundle identifier and no server GC:

```xml
<PropertyGroup>
  <ApplicationId>com.example.myapp</ApplicationId>
  <ServerGarbageCollection>false</ServerGarbageCollection>
  <RuntimeIdentifier Condition="$([MSBuild]::IsOsPlatform('OSX')) and '$(RuntimeIdentifier)' == ''">$(NETCoreSdkRuntimeIdentifier)</RuntimeIdentifier>
</PropertyGroup>
```

`dotnet publish -c Release -r osx-arm64` then produces the bundle. Keeping the plural `RuntimeIdentifiers` as well as this line makes the build multi-RID again.

## Core Technologies

VisioForge .NET SDKs leverage several key technologies to deliver high-performance media capabilities on macOS:

### GStreamer Integration

All VisioForge SDKs utilize GStreamer as the underlying framework for video/audio playback and encoding. GStreamer provides:

- Hardware-accelerated media processing
- Broad format compatibility
- Optimized playback pipeline
- Efficient encoding capabilities

The GStreamer components are automatically installed through our redistributable packages, eliminating the need for manual configuration.

## Installation and NuGet Package Deployment

The primary method for deploying VisioForge SDK components to macOS applications is through NuGet packages. These packages include all necessary managed and unmanaged libraries required for your application.

### Essential NuGet Packages

For native macOS applications, add these core packages:

1. **Main SDK Package** (based on your needs):
   - `VisioForge.DotNet.VideoCapture` for camera capture applications
   - `VisioForge.DotNet.VideoEdit` for video editing applications
   - `VisioForge.DotNet.MediaPlayer` for media playback applications
   - `VisioForge.DotNet.MediaBlocks` for advanced media processing pipelines

2. **UI Package**:
   - `VisioForge.DotNet.Core` includes Apple-specific UI controls

3. **Platform Redistributable**:
   - `VisioForge.CrossPlatform.Core.macOS` for native libraries and dependencies
   - `VisioForge.CrossPlatform.Core.macOS.Adds` for additional GStreamer plugins such as SRT and WebRTC, when your application uses them

### macOS Applications

For standard macOS applications targeting the `netX.0-macos` framework (where X represents the .NET version), use the following NuGet package:

- [VisioForge.CrossPlatform.Core.macOS](https://www.nuget.org/packages/VisioForge.CrossPlatform.Core.macOS)

This package contains:

- Native libraries for media processing
- GStreamer components for media playback and encoding
- Interface assemblies for .NET integration
- ARM64 binaries

### Computer Vision with OpenCV

For applications requiring advanced image processing and computer vision capabilities, add:

- [VisioForge.CrossPlatform.OpenCV.macOS](https://www.nuget.org/packages/VisioForge.CrossPlatform.OpenCV.macOS)

The package ships one ARM64 GStreamer plugin with OpenCV linked into it, so there are no separate OpenCV libraries to deploy, plus the Haar cascade files `CVFaceDetectBlock`, `CVFaceBlurBlock` and `CVHandDetectBlock` load by default. It provides the Media Blocks in the `VisioForge.Core.MediaBlocks.OpenCV` namespace:

- Image transformation: `CVDewarpBlock`, `CVDilateBlock`, `CVErodeBlock`
- Edge and feature detection: `CVEdgeDetectBlock`, `CVLaplaceBlock`, `CVSobelBlock`
- Face processing: `CVFaceBlurBlock`, `CVFaceDetectBlock`
- Motion detection: `CVMotionCellsBlock`
- Object recognition: `CVTemplateMatchBlock`, `CVHandDetectBlock`
- Image enhancement: `CVEqualizeHistogramBlock`, `CVSmoothBlock`
- Tracking and overlay: `CVTrackerBlock`, `CVTextOverlayBlock`
- Stabilization: `VideoStabilizationBlock`

### Getting Started with Native macOS Projects

To begin developing native macOS applications with VisioForge SDKs:

1. **Create a new macOS project** in your preferred IDE (Visual Studio for Mac or JetBrains Rider)
2. **Add required NuGet packages** (as detailed above)
3. **Configure project settings** for your target architecture

## MacCatalyst and MAUI Applications

### Cross-Platform Development with .NET MAUI

.NET Multi-platform App UI (MAUI) enables developing applications that run seamlessly across macOS, iOS, Android, and Windows from a single codebase. VisioForge provides comprehensive support for MAUI development through specialized packages and controls.

For MacCatalyst applications (including MAUI projects) targeting the `netX.0-maccatalyst` framework, use:

- [VisioForge.CrossPlatform.Core.macOS](https://www.nuget.org/packages/VisioForge.CrossPlatform.Core.macOS)

This is the same package macOS applications use: from 2026.11.13 onwards it serves Mac Catalyst too (and `VisioForge.CrossPlatform.Core.macOS.Adds` likewise). The former `VisioForge.CrossPlatform.Core.macCatalyst` and `.macCatalyst.Adds` packages are discontinued; replace them with the macOS ones.

For the OpenCV blocks (`VisioForge.Core.MediaBlocks.OpenCV`, `VideoStabilizationBlock` among them), also add [VisioForge.CrossPlatform.OpenCV.macOS](https://www.nuget.org/packages/VisioForge.CrossPlatform.OpenCV.macOS), the same package macOS uses: its plugin runs on Mac Catalyst unchanged. In a multi-target MAUI project, keep it inside the `-maccatalyst` condition, as in the snippet below, so it is not copied into the iOS and Android builds.

### MAUI Package Configuration

For MAUI projects targeting macOS (through MacCatalyst), add these packages:

```xml
<ItemGroup Condition="$(TargetFramework.Contains('-maccatalyst'))">
  <PackageReference Include="VisioForge.CrossPlatform.Core.macOS" Version="[2026.11.30]"/>
  <PackageReference Include="VisioForge.DotNet.Core.UI.MAUI" Version="[2026.12.3]"/>
  <!-- Only for the OpenCV blocks -->
  <PackageReference Include="VisioForge.CrossPlatform.OpenCV.macOS" Version="[2026.11.12.2]"/>
</ItemGroup>
```

### MAUI Project Setup

1. **Initialize SDK in MauiProgram.cs**:

```csharp
builder
  .UseMauiApp<App>()
  .UseSkiaSharp()
  .ConfigureMauiHandlers(handlers => handlers.AddVisioForgeHandlers());
```

2. **Add VideoView Control in XAML**:

```xml
xmlns:vf="clr-namespace:VisioForge.Core.UI.MAUI;assembly=VisioForge.Core.UI.MAUI"

<vf:VideoView Grid.Row="0"
              HorizontalOptions="FillAndExpand"
              VerticalOptions="FillAndExpand"
              x:Name="videoView"
              Background="Black"/>
```

MacCatalyst applications require additional configuration to ensure native libraries are properly included in the application bundle. Add the following custom build target to your project file:

```xml
<Target Name="CopyNativeLibrariesToMonoBundle" AfterTargets="BeforeCodeSign" Condition="$(TargetFramework.Contains('-maccatalyst'))">
    <Message Text="Starting CopyNativeLibrariesToMonoBundle target..." Importance="High"/>

    <Error Condition="'$(AppBundleDir)' == ''" Text="AppBundleDir is empty: the Mac Catalyst app bundle was not created; not copying the native libraries." />
    <PropertyGroup>
        <MonoBundleDir>$(AppBundleDir)/Contents/MonoBundle</MonoBundleDir>
    </PropertyGroup>

    <Message Text="AppBundleDir: $(AppBundleDir)" Importance="High"/>
    <Message Text="MonoBundleDir: $(MonoBundleDir)" Importance="High"/>

    <MakeDir Directories="$(MonoBundleDir)" Condition="!Exists('$(MonoBundleDir)')"/>

    <Copy SourceFiles="@(None-&gt;'%(FullPath)')" DestinationFolder="$(MonoBundleDir)" Condition="'%(Extension)' == '.dylib' Or '%(Extension)' == '.so'">
        <Output TaskParameter="CopiedFiles" ItemName="CopiedNativeFiles"/>
    </Copy>

    <Message Text="Copied native files:" Importance="High" Condition="@(CopiedNativeFiles) != ''"/>
    <Message Text=" - %(CopiedNativeFiles.Identity)" Importance="High" Condition="@(CopiedNativeFiles) != ''"/>

    <Message Text="Finished CopyNativeLibrariesToMonoBundle target." Importance="High"/>
</Target>
```

This target performs several crucial tasks:

1. Identifies the application bundle directory
2. Creates the MonoBundle directory if it doesn't exist
3. Copies all `.dylib` and `.so` native libraries to the MonoBundle directory
4. Outputs diagnostic information for troubleshooting

For complete MAUI integration details, see our dedicated [MAUI](../install/maui.md) documentation page.

## UI Framework Options

The VisioForge SDK supports multiple UI frameworks for macOS development:

### Native macOS UI

For traditional macOS applications, the SDK provides `VideoViewGL` controls that integrate with the native AppKit framework. These controls provide high-performance video rendering using OpenGL.

### MAUI

For cross-platform MAUI applications, use the [VisioForge.DotNet.Core.UI.MAUI](https://www.nuget.org/packages/VisioForge.DotNet.Core.UI.MAUI) package, which provides MAUI-compatible video views.

### Avalonia

For Avalonia UI applications, the [VisioForge.DotNet.Core.UI.Avalonia](https://www.nuget.org/packages/VisioForge.DotNet.Core.UI.Avalonia) package offers Avalonia-compatible video controls.

## Development Environment Setup

### JetBrains Rider Integration

JetBrains Rider provides an excellent development experience for macOS and iOS applications using VisioForge SDKs:

1. Create a new project in Rider targeting macOS or iOS
2. Add the required NuGet packages through the Package Manager
3. Configure project settings for your target platform
4. Add UI controls and implement SDK functionality

For detailed Rider setup instructions, see our [Rider integration guide](../install/rider.md).

### Visual Studio for Mac Setup

Despite its deprecation, Visual Studio for Mac still works for developing macOS and iOS applications with VisioForge SDKs:

1. Create a new project in Visual Studio for Mac
2. Add NuGet packages through the NuGet Package Manager
3. Configure necessary build settings
4. Add UI controls to your application's interface

For detailed Visual Studio for Mac instructions, see our [Visual Studio for Mac guide](../install/visual-studio-mac.md).

## SDK Initialization and Cleanup

X-engines in the VisioForge SDK require explicit initialization and cleanup to manage resources properly:

```csharp
// Initialize SDK at application startup
VisioForge.Core.VisioForgeX.InitSDK();

// Use SDK components...

// Clean up resources before application exit
VisioForge.Core.VisioForgeX.DestroySDK();
```

For asynchronous initialization, use the async variant. Cleanup is synchronous:

```csharp
// Async initialization
await VisioForge.Core.VisioForgeX.InitSDKAsync();

// Cleanup
VisioForge.Core.VisioForgeX.DestroySDK();
```

## Console apps on macOS

A `net10.0-macos` console executable is an AppKit application. Its main thread carries an AppKit synchronization context, and nothing runs an `NSApplication` run loop for it. `async Main` blocks that same thread, so the continuation after the first `await` — `await VisioForgeX.InitSDKAsync()` or `await UniversalSourceSettings.CreateAsync(...)` — never runs. The process hangs and prints nothing.

Clear the context at the start of `Main`, and restore the working directory. The process starts inside the `.app` bundle, so a relative path does not find a file passed from the shell.

```csharp
using System.IO;
using System.Threading;

#if __MACOS__
// A macOS exe has an AppKit context with no run loop; continuations posted to it never run.
SynchronizationContext.SetSynchronizationContext(null);
// The process starts inside the .app bundle; resolve relative paths against the shell's folder.
var shellDir = Environment.GetEnvironmentVariable("PWD");
if (Directory.Exists(shellDir)) Environment.CurrentDirectory = shellDir;
#endif
```

`dotnet run` starts the bundle through `open` unless the project sets `RunWithOpen` to false. `open` passes no `PWD` and shows no output in the terminal.

```xml
<PropertyGroup>
  <RunWithOpen Condition="$([MSBuild]::IsOsPlatform('OSX'))">false</RunWithOpen>
</PropertyGroup>
```

A Blazor Server host that targets `net10.0-macos` needs the same context clear and the same `RunWithOpen` setting. Do not change its working directory: ASP.NET takes the content root from it. It also needs a single `RuntimeIdentifier` instead of the `RuntimeIdentifiers` recipe above, which breaks its static web assets manifest.

## Troubleshooting Common Issues

### Native Library Loading Failures

If your application fails to load native libraries:

1. Verify all required NuGet packages are properly installed
2. Check the application bundle structure to ensure libraries are in the correct location
3. Use the `dtruss` or `otool` commands to diagnose library loading issues
4. Ensure XCode Command Line Tools are properly installed

### MacCatalyst-Specific Issues

For MacCatalyst deployment problems:

1. Verify the CopyNativeLibrariesToMonoBundle target is correctly implemented
2. Check that the MonoBundle directory contains all necessary native libraries
3. Ensure the application has appropriate entitlements for media access

### Performance Optimization

For optimal performance:

1. Enable hardware acceleration when available
2. Adjust video resolution based on device capabilities
3. Close and dispose of SDK objects when no longer needed

## Additional Resources

For code samples, example projects, and more technical resources:

- Visit the [VisioForge GitHub repository](https://github.com/visioforge/.Net-SDK-s-samples) for code samples
- Join the VisioForge developer community for support and discussions

Our samples repository contains comprehensive examples showing:

- Video capture from cameras
- Media playback implementations
- Video editing workflows
- Advanced media processing pipelines

## Conclusion

VisioForge .NET SDKs provide powerful media capabilities for macOS and iOS developers, enabling the creation of sophisticated multimedia applications. By following this installation and deployment guide, you've established the foundation for building high-performance media applications across Apple's platforms.

For any additional questions or support needs, please contact our technical support team or visit our forums for community assistance.

---
*This documentation is regularly updated to reflect the latest SDK features and compatibility information.*