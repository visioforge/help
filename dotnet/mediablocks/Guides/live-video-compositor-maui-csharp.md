---
title: "Live Video Compositor in .NET MAUI: Phone Live Studio"
description: "Build a mobile live studio in C# with .NET MAUI: phone camera, picture-in-picture clip, logo, MP4 recording and RTMP or YouTube streaming on Android and iOS."
sidebar_label: Mobile Live Studio (MAUI)
tags:
  - Media Blocks SDK
  - .NET
  - MAUI
  - Android
  - iOS
  - macOS
  - Live Video Compositor
  - RTMP
  - YouTube
  - C#
primary_api_classes:
  - LiveVideoCompositor
  - LiveVideoCompositorSettings
  - SystemVideoSourceBlock
  - LVCVideoAudioInput
  - OverlayManagerImage
  - MP4OutputBlock
  - YouTubeOutputBlock
---

# Live Video Compositor in .NET MAUI

[Media Blocks SDK .NET](https://www.visioforge.com/media-blocks-sdk-net){ .md-button .md-button--primary target="_blank" }

This guide builds a small live studio for a phone on the [Live Video Compositor](../LiveVideoCompositor/index.md)
(LVC) and .NET MAUI: the phone camera fills the frame, a video clip plays picture-in-picture in the corner, a logo
sits on top, and the result is recorded to an MP4 file and streamed to an RTMP server or YouTube at the same time.
The same C# code runs on Android, iOS, macOS and Windows.

![LVC Mobile Studio on an iPhone: Big Buck Bunny stands in for the camera and fills the portrait frame, a clip from Sintel plays picture-in-picture in the bottom-right corner, the VisioForge logo is in the top-left corner, and the mixer picker set to CPU and the Stop, Add clip, Record and Go live buttons are under the preview](live-video-compositor-maui-csharp.webp)

```mermaid
graph LR;
    Camera[Phone camera]-->Mixer[LVC mixer];
    Clip[Video clip]-->Mixer;
    Mic[Microphone]-->Mixer;
    Logo[Logo overlay]-->Mixer;
    Mixer-->Preview[VideoView preview];
    Mixer-->MP4[MP4 recording];
    Mixer-->RTMP[RTMP / YouTube];
```

The compositor mixes every input into one program frame. The preview, the recording and the stream are outputs of
that frame: each starts and stops on its own, and none of them restarts the camera.

## Requirements

- A .NET MAUI project with `net10.0-android`, `net10.0-ios` and `net10.0-maccatalyst` heads, plus
  `net10.0-windows10.0.19041.0` on Windows. Android 9 (API 28) or later; iOS 18 and Mac Catalyst 18.2 or later.
- NuGet packages: `VisioForge.DotNet.MediaBlocks`, `VisioForge.DotNet.Core.UI.MAUI` for the `VideoView` control, and
  the redist of each platform: `VisioForge.CrossPlatform.Core.Android`, `VisioForge.CrossPlatform.Core.iOS`,
  `VisioForge.CrossPlatform.Core.macOS`, and `VisioForge.CrossPlatform.Core.Windows.x64` with
  `VisioForge.CrossPlatform.Libav.Windows.x64`. The [MAUI installation guide](../../install/maui.md) shows the
  project file and the `MauiProgram` setup.
- An RTMP server for the stream: YouTube Live, or any server that takes RTMP, such as MediaMTX on your network.

[Download the free trial](https://www.visioforge.com/media-blocks-sdk-net?from=lvc-maui-guide#download) to run the
demo without a license.

## Step 1: Ask for the camera and the microphone

Android grants nothing on its own. Declare both permissions in `Platforms/Android/AndroidManifest.xml`:

```xml
<uses-permission android:name="android.permission.CAMERA" />
<uses-permission android:name="android.permission.RECORD_AUDIO" />
```

and request them at run time, before the first start:

```csharp
await Permissions.RequestAsync<Permissions.Camera>();
await Permissions.RequestAsync<Permissions.Microphone>();
```

iOS and macOS ask the user on the first capture, with the text of `NSCameraUsageDescription` and
`NSMicrophoneUsageDescription` in `Info.plist`. Streaming to a server on the local network also needs
`NSLocalNetworkUsageDescription` on iOS and macOS. The system asks on the first connection, and that first attempt
fails with `No route to host`; once the user allows access, start the stream again.

## Step 2: Create the compositor in the camera's shape

A phone camera delivers its frames turned to the screen, so in portrait the frame is taller than wide. The program
frame takes the camera's upright size: a phone held upright records and streams portrait video.

```csharp
// The back camera of a phone, the first camera anywhere else.
var cameras = await DeviceEnumerator.Shared.VideoSourcesAsync();
var camera = cameras.FirstOrDefault(d => d.Facing == VideoCaptureDeviceFacing.Back) ?? cameras.FirstOrDefault();

var format = camera.GetHDVideoFormatAndFrameRate(out var frameRate);
var cameraSettings = new VideoCaptureDeviceSourceSettings(camera) { Format = format.ToFormat() };
cameraSettings.Format.FrameRate = frameRate;

// A phone camera delivers its frames rotated to the screen: swap width and height in portrait.
var rotation = camera.CalculateVideoRotation();
var portrait = rotation == 90 || rotation == 270;
#if IOS && !MACCATALYST
portrait = cameraSettings.Orientation == IOSVideoSourceOrientation.Portrait
    || cameraSettings.Orientation == IOSVideoSourceOrientation.PortratUpsideDown;
#endif
_width = portrait ? cameraSettings.Format.Height : cameraSettings.Format.Width;
_height = portrait ? cameraSettings.Format.Width : cameraSettings.Format.Height;

var settings = new LiveVideoCompositorSettings(_width, _height, VideoFrameRate.FPS_30)
{
#if IOS || MACCATALYST
    // On Apple, Metal is the default and the fastest mixer (see the FAQ).
    MixerType = LVCMixerType.Metal,
#else
    MixerType = LVCMixerType.OpenGL,
#endif
    AudioEnabled = true,

    // The MAUI VideoView on the page shows the program.
    VideoView = videoView.GetVideoView()
};

_compositor = new LiveVideoCompositor(settings);
```

`GetHDVideoFormatAndFrameRate` picks the camera's 720p format, or the closest smaller one. `MixerType` is the
compositor's engine: `OpenGL` composes on the GPU and is the default on Android; `Metal` composes on the GPU
through Metal and is the default and the fastest one on iOS, iPadOS, macOS and Mac Catalyst (see the FAQ); `CPU`
runs on every platform; `D3D11` is one more option on Windows.

## Step 3: Add the camera and the microphone

The camera is a full-frame input; the microphone an audio input in its own default format.

```csharp
var cameraInfo = new VideoFrameInfoX(_width, _height, frameRate);
_camera = new SystemVideoSourceBlock(cameraSettings);
var cameraInput = new LVCVideoInput("Camera", _compositor, _camera, cameraInfo,
    new Rect(0, 0, _width, _height), autostart: true);
await _compositor.Input_AddAsync(cameraInput);

var microphone = (await DeviceEnumerator.Shared.AudioSourcesAsync()).FirstOrDefault(d => !d.IsLoopback);
if (microphone != null)
{
    var audioFormat = microphone.GetDefaultFormat();
    var microphoneInput = new LVCAudioInput("Microphone", _compositor,
        new SystemAudioSourceBlock(microphone.CreateSourceSettings(audioFormat)),
        new AudioInfoX(audioFormat.Format, audioFormat.SampleRate, audioFormat.Channels), autostart: true);
    await _compositor.Input_AddAsync(microphoneInput);
}
```

Keep `_camera`: step 7 pauses and resumes it on Android.

## Step 4: Put a logo on top

An `OverlayManagerImage` draws a bitmap on the program frame, above every input. The demo ships `logo.png` as a raw
MAUI asset (`Resources/Raw`):

```csharp
using (var stream = await FileSystem.OpenAppPackageFileAsync("logo.png"))
{
    _logoBitmap = SKBitmap.Decode(stream);
    _logo = new OverlayManagerImage(_logoBitmap, 24, 24);
}

_compositor.Video_Overlay_Add(_logo);

await _compositor.StartAsync();
```

The overlay can be added before or after `StartAsync`, and removed with `Video_Overlay_Remove(_logo)`. The bitmap
stays yours: dispose it after the compositor. The [Broadcast Graphics guide](live-video-overlays-csharp.md) shows
text, clocks and animated overlays with the same manager.

## Step 5: Play a clip picture-in-picture

A video file picked by the user becomes a second video input, a third of the frame wide in the bottom-right corner.

```csharp
var file = await FilePicker.PickAsync(new PickOptions { FileTypes = FilePickerFileType.Videos });

#if IOS && !MACCATALYST
var clipSettings = await UniversalSourceSettings.CreateAsync(Foundation.NSUrl.FromFilename(file.FullPath));
#else
var clipSettings = await UniversalSourceSettings.CreateAsync(file.FullPath);
#endif
var info = clipSettings.GetInfo();
var videoInfo = info.GetVideoInfo();

var width = _width / 3;
var height = width * videoInfo.Height / videoInfo.Width;
var rect = new Rect(_width - 24 - width, _height - 24 - height, _width - 24, _height - 24);

// live: false lets the file decode at its own pace, synchronized to the compositor's clock.
var clip = new LVCVideoAudioInput("Clip", _compositor, new UniversalSourceBlock(clipSettings),
    videoInfo, info.GetAudioInfo(), rect, autostart: true, live: false)
{
    ZOrder = 1
};

// Restart the clip at its end.
clip.Pipeline.Loop = true;

await _compositor.Input_AddAsync(clip);
```

`ZOrder = 1` keeps the clip above the camera. The clip's sound is mixed with the microphone.

## Step 6: Record and go live at once

The recording and the stream are two more outputs. Each is added while the compositor runs and removed on its own;
removing the MP4 output finalizes the file while the stream carries on.

```csharp
// The platform's H.264 and AAC encoders: MediaCodec on Android, VideoToolbox on iOS and macOS.
var file = Path.Combine(folder, $"lvc_{DateTime.Now:yyyyMMdd_HHmmss}.mp4");
var recording = new LVCVideoAudioOutput("MP4", _compositor,
    new MP4OutputBlock(new MP4SinkSettings(file), H264EncoderBlock.GetDefaultSettings(), AACEncoderBlock.GetDefaultSettings()),
    autostart: false);
await _compositor.Output_AddAsync(recording, start: true);

// A YouTube stream key, or a full rtmp:// or rtmps:// URL of any server.
var live = new LVCVideoAudioOutput("Live", _compositor,
    new YouTubeOutputBlock(new YouTubeSinkSettings("rtmp://192.168.1.45:1935/live/phone"),
        H264EncoderBlock.GetDefaultSettings(), AACEncoderBlock.GetDefaultSettings()),
    autostart: false);
await _compositor.Output_AddAsync(live, start: true);
```

```csharp
// Stop recording: the MP4 file is finalized, the stream goes on.
await _compositor.Output_RemoveAsync(recording.ID);
```

`YouTubeSinkSettings` takes a bare stream key for YouTube, or the full URL of any RTMP server. On Android the demo
records to the app's Movies folder (`GetExternalFilesDir(Environment.DirectoryMovies)`), which shows over USB; on iOS
to Documents, which the Files app shows once `UIFileSharingEnabled` and `LSSupportsOpeningDocumentsInPlace` are set
in `Info.plist`.

## Step 7: Keep the camera across a pause on Android

Android takes the camera away from an app that goes to the background - and the file picker of step 5 puts the app
there. Release the camera on pause and open it again on resume; the compositor, the recording and the stream keep
running meanwhile.

```csharp
#if ANDROID
Window.Deactivated += (s, e) => _camera?.OnPause();
Window.Activated += (s, e) => _camera?.OnResume();
#endif
```

`OnResume` called on the UI thread opens the camera on a background thread and returns at once; a camera that fails
to open is reported through the compositor's `OnError`.

## Step 8: Stop

`StopAsync` stops every input and output and finalizes a recording still running. Dispose the logo bitmap after the
compositor.

```csharp
await _compositor.StopAsync();
await _compositor.DisposeAsync();
_compositor = null;

_logo.Dispose();
_logoBitmap.Dispose();
```

## Demos

- **[LVC Mobile Studio](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Blocks%20SDK/MAUI/LVC%20Mobile%20Studio)** (MAUI) - the app from this guide: camera, picture-in-picture clip, logo, recording and RTMP or YouTube streaming on Android, iOS, macOS and Windows.
- **[Live Video Compositor](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Blocks%20SDK/MAUI/Live%20Video%20Compositor)** (MAUI) - a camera, a file and a screen source mixed into one preview.
- **[Live Video Compositor Demo](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Blocks%20SDK/WPF/CSharp/Live%20Video%20Compositor%20Demo)** (WPF) - every LVC source and output type on the desktop.

Video in the screenshot: [*Big Buck Bunny*](https://peach.blender.org/), (c) Blender Foundation,
[CC BY 3.0](https://creativecommons.org/licenses/by/3.0/).

## FAQ

### Which mixer should a phone use?

On Android, either; `OpenGL` is the default. On a Samsung Galaxy M55 (Android 14) with a 720x1280 portrait frame,
the OpenGL and CPU mixers both held 30 fps with the camera, a picture-in-picture clip, the logo, an MP4 recording and
an RTMP stream all running.

On iOS, `Metal`, the default there. On an iPhone 12 Pro Max with the same 720x1280 frame, the Metal mixer held
30 fps with the camera, the clip, the logo, an MP4 recording and an RTMP stream all running; the OpenGL mixer gave
8-20 fps. On an iPhone 16 Pro the Metal and the CPU mixers both held 30 fps with everything running.

On macOS, any of them; `Metal` is the default. On a MacBook Pro with an M4 Pro (macOS 27) with a 1280x720 frame,
the Metal, CPU and OpenGL mixers all held 30 fps with the camera, the logo, the clip, an MP4 recording and an RTMP
stream all running.

### How is this different from streaming with OBS Studio?

OBS Studio is a desktop application and has no mobile version. Here the mix, the recording and the stream are API
calls inside your own MAUI app: your own buttons and layout, and the same code on a phone, a tablet and a desktop.

### Can I stream to YouTube and record at the same time?

Yes - step 6 adds both as outputs of one compositor. The video is encoded once per output, so a recording and a stream
use two hardware encoder sessions; the Galaxy M55 in the FAQ above ran both at 30 fps.

### How do I test streaming without a YouTube account?

Run [MediaMTX](https://github.com/bluenviron/mediamtx) on a computer on the same network and stream to
`rtmp://<computer IP>:1935/live/phone`. Open `rtmp://<computer IP>:1935/live/phone` in VLC or check it with `ffprobe`
to see the stream.

### Can the stream be landscape?

Hold the phone sideways before **Start**: the program frame takes the camera's upright size when the compositor is
created, so a landscape phone streams 1280x720.

## See also

- [Live Video Compositor reference](../LiveVideoCompositor/index.md)
- [Live Streaming Studio in C#](live-streaming-studio-csharp.md)
- [Broadcast Graphics and Live Video Overlays in C#](live-video-overlays-csharp.md)
- [Mobile camera controls in C#](mobile-camera-controls-csharp.md)
