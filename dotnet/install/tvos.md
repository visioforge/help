---
title: Apple TV (tvOS) Video Playback with VisioForge .NET SDKs
description: "Play video on Apple TV with Media Player SDK .NET and Media Blocks SDK .NET: tvOS 17+, NuGet packages, project settings, VideoView, Siri Remote."
tags:
  - Media Player SDK
  - Media Blocks SDK
  - .NET
  - MediaPlayerCoreX
  - tvOS
  - Apple TV
  - GStreamer
  - C#
  - NuGet
primary_api_classes:
  - VideoView
  - MediaPlayerCoreX
  - VisioForgeX
  - UniversalSourceSettings

---

# Apple TV (tvOS) setup

[Media Player SDK .NET](https://www.visioforge.com/media-player-sdk-net){ .md-button .md-button--primary target="_blank" } [Media Blocks SDK .NET](https://www.visioforge.com/media-blocks-sdk-net){ .md-button .md-button--primary target="_blank" }

This guide sets up a .NET tvOS app that plays video on Apple TV with the cross-platform `MediaPlayerCoreX` engine of Media Player SDK .NET. The playback blocks of Media Blocks SDK .NET run on tvOS the same way.

## What runs on tvOS

- Playback of local files, HTTP and HTTPS streams, HLS and RTSP, with H.264, HEVC, VP9 and AV1 video. AV1 is decoded in software: an 8-bit 2160p60 stream at 15 Mbit/s plays in real time on Apple TV 4K (3rd generation); test high resolutions on older models
- HDR10 and HLG video (HEVC Main 10, VP9 profile 2), decoded in 10 bits and shown in HDR. When the stream gives its frame rate, the `VideoView` asks Apple TV for its dynamic range and frame rate: the TV switches to them when **Match Content** is on in the Apple TV settings (**Video and Audio**) and the TV takes HDR, and the mode goes back when playback stops
- HDR10 and HLG video on a TV that cannot show HDR is tone-mapped to SDR (BT.709) on the GPU, so it keeps its contrast and colors instead of looking washed out. Set `VideoRendererSettingsX.HDRMode` to `VideoHDRMode.SDR` on the `VideoView`'s `RendererSettings` to tone-map on an HDR TV too. Tone mapping follows the stream's mastering display or content light level metadata, and assumes a 1000 cd/m² peak without it
- Dolby Vision profile 8.1 plays as its HDR10 base layer and profile 8.4 as its HLG base layer; the Dolby Vision mode itself is not used. Profile 5, which has no HDR10 or HLG base layer, is refused with an error that names it
- Pause, resume, seeking, stop
- Subtitles: SSA/ASS tracks, embedded or from an external file (`Subtitles_ExternalFile`), keep their fonts, colors and positions; SRT, WebVTT and the other text formats are drawn as text. The `VideoView` draws subtitles as a layer over the video instead of into every frame, so 4K video at 60 fps plays at full rate with subtitles on and HDR video keeps its 10 bits
- The Metal `VideoView` from the `VisioForge.Core.UI.Apple` namespace, shipped in [VisioForge.DotNet.Core](https://www.nuget.org/packages/VisioForge.DotNet.Core)

Not available on tvOS: camera, screen and microphone capture (Video Capture SDK .NET), recording and encoding, and Video Edit SDK .NET.

## Requirements

- An Apple TV with tvOS 17 or later (tested on Apple TV 4K, 3rd generation)
- A Mac with the Xcode version your tvOS workload requires
- The .NET 10 SDK with the tvOS workload: `dotnet workload install tvos`
- An Apple Developer account, to sign the app for the device

## NuGet packages

Add the SDK package and the tvOS redist to the project:

- [VisioForge.DotNet.MediaPlayer](https://www.nuget.org/packages/VisioForge.DotNet.MediaPlayer) or [VisioForge.DotNet.MediaBlocks](https://www.nuget.org/packages/VisioForge.DotNet.MediaBlocks) - both bring `VisioForge.DotNet.Core`. Use a version that lists `net10.0-tvos` among its frameworks on NuGet.
- [VisioForge.CrossPlatform.Core.tvOS](https://www.nuget.org/packages/VisioForge.CrossPlatform.Core.tvOS) - the native engine for Apple TV devices and the arm64 tvOS simulator.

## Project file

The SDK needs the .NET interpreter on tvOS, in Debug and in Release. Without `MtouchInterpreter`, a Release build fails to link.

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <TargetFramework>net10.0-tvos</TargetFramework>
    <OutputType>Exe</OutputType>
    <Nullable>disable</Nullable>
    <ImplicitUsings>true</ImplicitUsings>
    <SupportedOSPlatformVersion>17.0</SupportedOSPlatformVersion>
    <MtouchInterpreter>all</MtouchInterpreter>
  </PropertyGroup>
  <ItemGroup>
    <PackageReference Include="VisioForge.DotNet.MediaPlayer" Version="2026.*" />
    <PackageReference Include="VisioForge.CrossPlatform.Core.tvOS" Version="[2026.12.24]" />
  </ItemGroup>
</Project>
```

## Info.plist

`UIDeviceFamily` 3 is Apple TV. The scene manifest names the `SceneDelegate` that creates the window, and `NSLocalNetworkUsageDescription` is needed to play from media servers on the local network.

```xml
<key>UIDeviceFamily</key>
<array>
    <integer>3</integer>
</array>
<key>UIRequiredDeviceCapabilities</key>
<array>
    <string>arm64</string>
</array>
<key>NSLocalNetworkUsageDescription</key>
<string>Required to connect to media servers on your local network</string>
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

## Initialize the SDK

Call `VisioForgeX.InitSDK()` once at startup, and create the window in the scene delegate:

```csharp
using VisioForge.Core;

[Register("AppDelegate")]
public class AppDelegate : UIApplicationDelegate
{
    public override bool FinishedLaunching(UIApplication application, NSDictionary launchOptions)
    {
        VisioForgeX.InitSDK();
        return true;
    }
}

[Register("SceneDelegate")]
public class SceneDelegate : UIResponder, IUIWindowSceneDelegate
{
    [Export("window")]
    public UIWindow Window { get; set; }

    [Export("scene:willConnectToSession:options:")]
    public void WillConnect(UIScene scene, UISceneSession session, UISceneConnectionOptions connectionOptions)
    {
        if (scene is not UIWindowScene windowScene)
        {
            return;
        }

        // PlayerViewController is the screen below.
        Window = new UIWindow(windowScene) { RootViewController = new PlayerViewController() };
        Window.MakeKeyAndVisible();
    }
}
```

## Play a video

Put a `VideoView` on the screen, create `MediaPlayerCoreX` with it, open the source and play:

```csharp
using VisioForge.Core.MediaPlayerX;
using VisioForge.Core.Types.X.Sources;
using VisioForge.Core.UI.Apple;

public class PlayerViewController : UIViewController
{
    private MediaPlayerCoreX _player;

    private VideoView _videoView;

    public override void ViewDidLoad()
    {
        base.ViewDidLoad();

        _videoView = new VideoView(View.Bounds);
        View.AddSubview(_videoView);
    }

    public override async void ViewDidAppear(bool animated)
    {
        base.ViewDidAppear(animated);

        if (_player != null)
        {
            return;
        }

        _player = new MediaPlayerCoreX(_videoView);
        _player.OnError += (sender, e) => Console.WriteLine(e.Message);

        var source = await UniversalSourceSettings.CreateAsync(NSUrl.FromString("https://test-streams.mux.dev/x36xhzz/x36xhzz.m3u8"));
        if (!await _player.OpenAsync(source) || !await _player.PlayAsync())
        {
            Console.WriteLine("Unable to play the source.");
        }
    }
}
```

`PauseAsync`, `ResumeAsync` and `Position_SetAsync` control playback. Stop and release the player when the screen goes away:

```csharp
await _player.StopAsync();
await _player.DisposeAsync();
_player = null;
```

### The Siri Remote

The play/pause button of the Siri Remote reaches the view controller as a press:

```csharp
public override async void PressesBegan(NSSet<UIPress> presses, UIPressesEvent evt)
{
    foreach (UIPress press in presses)
    {
        if (press.Type == UIPressType.PlayPause)
        {
            // Toggle playback with PauseAsync / ResumeAsync.
            return;
        }
    }

    base.PressesBegan(presses, evt);
}
```

Buttons on the screen are selected with the remote; a click raises `PrimaryActionTriggered` on a `UIButton`.

## Trial and licence data on tvOS

tvOS lets an app write only to its caches and temporary folders, and the system may clear the caches when storage runs low. The SDK keeps its trial data and its licence activation cache in `Library/Caches`. When tvOS clears it, the trial period starts again, and a licensed app validates its licence online on the next start, so the Apple TV needs a network connection then.

## App Store privacy manifest

The tvOS redist carries an Apple privacy manifest inside `GStreamerX.framework` from the release after 2026.12.24, and an app still needs its own `PrivacyInfo.xcprivacy`. See [App Store Privacy Manifest](../deployment-x/iOS.md#app-store-privacy-manifest) for the app's own file and the entries it declares. Your app must also declare `NSPrivacyAccessedAPICategoryUserDefaults` with reason `CA92.1`: on tvOS the SDK's licence code keeps a device identifier in `NSUserDefaults`, inside the app binary, which the framework manifest does not cover.

Apple also asks for a signature on some third-party SDKs, OpenSSL among them, when they are added as binary dependencies. `GStreamerX.framework` carries no VisioForge signature: the device binaries are unsigned, and the simulator binaries carry only an ad-hoc signature. If App Store Connect reports `ITMS-91065` for `GStreamerX.framework`, write to VisioForge support with the full text of the message.

## Build and run

Build for the device with the `tvos-arm64` runtime identifier, signed with your development certificate, or for the simulator with `tvossimulator-arm64`:

```bash
dotnet build -c Release -r tvos-arm64
```

Test playback on a real Apple TV before release.

## Related pages

- [iOS deployment](../deployment-x/iOS.md) - the iOS counterpart, with the same `VideoView` and scene setup
- [Media Player SDK .NET](../mediaplayer/index.md)
- [Media Blocks SDK .NET](../mediablocks/index.md)
