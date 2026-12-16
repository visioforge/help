---
title: Video Player API for C# .NET — Play, Stream, Embed
description: Embed video and audio playback into your app with VisioForge Media Player SDK .NET. Supports MP4, MKV, RTSP, HLS across Windows, macOS, Linux, and mobile.
sidebar_label: Media Player SDK .NET
order: 13
tags:
  - Media Player SDK
  - .NET
  - DirectShow
  - Windows
  - macOS
  - Linux
  - Android
  - iOS
  - Playback
  - Streaming
primary_api_classes:
  - UniversalSourceSettings
  - MediaPlayerCoreX
  - VideoView

video:
  id: N8AHGRvkYSQ
  upload_date: 2026-12-01T14:41:24Z
  duration: PT10M16S
---

# Media Player SDK for C# .NET — Video Player, Audio Player, and Streaming API

[Media Player SDK .NET](https://www.visioforge.com/media-player-sdk-net){ .md-button .md-button--primary target="_blank" }

## Introduction

The Media Player SDK for .NET is a C# video player API that lets you play video and audio files, network streams (RTSP, HLS, MPEG-DASH), and special content like 360-degree videos in your .NET applications. It replaces low-level DirectShow playback code and Windows Media Player SDK integration with a modern async API — open a file, start playback, and control seeking and volume in a few lines of C#.

The SDK has two playback engines. **MediaPlayerCoreX** is the cross-platform engine: GStreamer-based decoding with hardware acceleration on Windows, macOS, Linux, Android, and iOS. **MediaPlayerCore** is the classic Windows-only engine: DirectShow playback with optional FFMPEG filters or VLC, and DVD support. Whether you need to build a desktop video player, embed media playback in a kiosk app, or stream RTSP feeds from IP cameras, the API covers it.

## Quick Start

### 1. Install NuGet Packages

```bash
dotnet add package VisioForge.DotNet.MediaPlayer
```

Add platform-specific native dependencies:

```xml
<!-- Windows x64 -->
<PackageReference Include="VisioForge.CrossPlatform.Core.Windows.x64" Version="[2026.12.14]"/>
<PackageReference Include="VisioForge.CrossPlatform.Libav.Windows.x64" Version="[2026.12.14]"/>

<!-- macOS -->
<PackageReference Include="VisioForge.CrossPlatform.Core.macOS" Version="[2026.12.14]"/>

<!-- Linux x64 (needs system GStreamer 1.20+) -->
<PackageReference Include="VisioForge.CrossPlatform.Core.Linux.x64" Version="[2026.10.26]"/>
```

On Linux ARM64, `VisioForge.CrossPlatform.Core.Linux.arm64` replaces the `.Linux.x64` package; see [Ubuntu deployment](../deployment-x/Ubuntu.md) for a project fragment that picks one by runtime identifier.

For the full list of packages and UI framework support (WinForms, WPF, MAUI, Avalonia), see the [Installation Guide](../install/index.md).

### 2. Initialize the SDK

Call `InitSDKAsync()` once at application startup before using any playback functionality:

```csharp
using VisioForge.Core;

await VisioForgeX.InitSDKAsync();
```

### 3. Play Video in C# (Minimal Example)

The sample uses the cross-platform **MediaPlayerCoreX** engine (the X API).

```csharp
using VisioForge.Core;
using VisioForge.Core.MediaPlayerX;
using VisioForge.Core.Types.X.Sources;

// Create player instance linked to a VideoView control
var player = new MediaPlayerCoreX(videoView);

// Open a video file
var source = await UniversalSourceSettings.CreateAsync(
    "C:\\Videos\\sample.mp4");
await player.OpenAsync(source);

// Start playback
await player.PlayAsync();

// ... when done:
await player.StopAsync();
await player.DisposeAsync();
```

### 4. Cleanup at Shutdown

```csharp
VisioForgeX.DestroySDK();
```

## Core Workflow

Every media player application follows the same pattern:

1. **Initialize SDK** — `VisioForgeX.InitSDKAsync()` (once per app lifetime)
2. **Create player** — `new MediaPlayerCoreX(videoView)` for video, or without a view for audio-only
3. **Open media** — `await player.OpenAsync(source)` with a file path or stream URL
4. **Play** — `await player.PlayAsync()`
5. **Control playback** — seek with `Position_SetAsync()`, pause with `PauseAsync()`, adjust volume
6. **Stop** — `await player.StopAsync()`
7. **Dispose** — `await player.DisposeAsync()` releases all resources
8. **Destroy SDK** — `VisioForgeX.DestroySDK()` at application shutdown

## Common C# Video Player Scenarios

### Play Video File in C# (MP4, AVI, MKV)

Open and play any supported video file with automatic codec detection:

```csharp
var source = await UniversalSourceSettings.CreateAsync(
    "movie.mp4");
await player.OpenAsync(source);
await player.PlayAsync();
```

See the full tutorial: [Build a Video Player in C#](guides/video-player-csharp.md)

### Play RTSP Stream in C\#

Play live video from IP cameras and RTSP sources. Supports RTSP, HTTP, HLS, and MPEG-DASH:

```csharp
var source = await UniversalSourceSettings.CreateAsync(
    new Uri("rtsp://admin:password@192.168.1.100:554/stream"));
await player.OpenAsync(source);
await player.PlayAsync();
```

### Play HTTP/HTTPS Stream in C\#

`HTTPSourceSettings` opens an HTTP or HTTPS URL through the SDK's own HTTP source, with the request options an IP camera or a CDN often expects: custom headers, cookies, login and password, proxy, User-Agent and timeouts. Use it instead of `UniversalSourceSettings` when the server needs them.

```csharp
var source = new HTTPSourceSettings(new Uri("https://camera.example.com/stream"), isLive: true)
{
    UserID = "user",
    UserPassword = "password",
    UserAgent = "MyApp/1.0",
    Timeout = TimeSpan.FromSeconds(10)
};

// ExtraHeaders is a dictionary, so any number of headers can be added.
source.ExtraHeaders["Referer"] = "https://example.com/";

await player.OpenAsync(source);
await player.PlayAsync();
```

`isLive: true` (the constructor default) tells the source the stream is live: it has no duration and `Position_SetAsync` cannot seek. Open a fixed-length recording with `isLive: false` to get the duration and seeking.

The HTTP source relies on GStreamer's `souphttpsrc`, which ships with the Windows and macOS redistributables, comes from the distribution's GStreamer packages on Linux, and is built into the SDK's GStreamer on Android and iOS.

A live stream behind a bearer token, from a WPF window's `Loaded` handler (`_player` is a `MediaPlayerCoreX` field, `VideoView1` the window's `VideoView`):

```csharp
// In the window's Loaded handler, once per application
await VisioForgeX.InitSDKAsync();

// Answers 401 Unauthorized without the token
var http = new HTTPSourceSettings(new Uri("http://localhost:8080/live.ts"));
http.ExtraHeaders["Authorization"] = "Bearer demo-token";

_player = new MediaPlayerCoreX(VideoView1);
_player.OnError += (_, e) => Dispatcher.InvokeAsync(() => MessageBox.Show(e.Message));

if (await _player.OpenAsync(http))
    await _player.PlayAsync();
```

The complete WPF project: [HTTP source with a bearer token on GitHub](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Player%20SDK%20X/_VideoTutorials/http-source-auth-short-wpf).

A server that refuses the login or the token answers 401 Unauthorized. With a live stream like this one, the player reports it through `OnError` and keeps the stream open, with no `OnStop`. Call `StopAsync` to release it: `OnStop` then fires on a worker thread, so reset the UI through `Dispatcher.InvokeAsync`, as with `OnError`.

The video builds this player in Visual Studio: a WPF window that opens a file behind a login and a live stream behind a bearer token, and shows the 401 when either is missing.

<div class="video-wrapper">
  <iframe src="https://www.youtube.com/embed/N8AHGRvkYSQ?controls=1" frameborder="0" allowfullscreen></iframe>
</div>

Source code of the player from the video: [HTTP source with headers and login on GitHub](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Player%20SDK%20X/_VideoTutorials/http-source-auth-csharp-wpf).

### Audio-Only Playback

Play audio files (MP3, AAC, FLAC, WAV) without a video view:

```csharp
var player = new MediaPlayerCoreX(); // no VideoView needed
var source = await UniversalSourceSettings.CreateAsync(
    "music.mp3");
await player.OpenAsync(source);
await player.PlayAsync();
```

### Extract Frame from Video

Grab a still image from the current playback position:

```csharp
// Save the current frame directly to disk — the simplest path.
bool saved = await player.Snapshot_SaveAsync("screenshot.jpg", SkiaSharp.SKEncodedImageFormat.Jpeg, quality: 85);

// Or grab the raw VideoFrameX for in-memory processing (caller owns the pixel buffer).
var frame = await player.Snapshot_GetAsync();
if (frame != null)
{
    // frame.Data (IntPtr), frame.DataSize, frame.Width, frame.Height, frame.Stride, frame.Format.
    // Free the unmanaged buffer when done:
    frame.Free();
}
```

See: [Get a Specific Frame from a Video File](code-samples/get-frame-from-video-file.md)

### Seeking, Volume, and Speed Control

```csharp
// Seek to a specific position
await player.Position_SetAsync(TimeSpan.FromSeconds(30));

// Get current position and duration
var position = await player.Position_GetAsync();
var duration = await player.DurationAsync();

// Adjust volume (0.0 to 1.0)
player.Audio_OutputDevice_Volume = 0.8;

// Change playback speed (0.25x to 4.0x)
await player.Rate_SetAsync(1.5);
```

### Loop Playback and Segment Play

Play a specific segment of a file or loop continuously:

```csharp
// Enable loop mode
player.Loop = true;

// Play a specific time range
player.Segment_Start = TimeSpan.FromSeconds(10);
player.Segment_Stop = TimeSpan.FromSeconds(60);
```

See: [Loop Mode and Position Range Playback](guides/loop-and-position-range.md)

## Supported Formats

| Category | Formats |
| -------- | ------- |
| Video Containers | MP4, AVI, MKV, WMV, WebM, MOV, TS, MTS, FLV |
| Audio Formats | MP3, AAC, WAV, WMA, FLAC, OGG, Vorbis |
| Video Codecs | H.264, H.265/HEVC, VP8, VP9, AV1, MPEG-2 |
| Streaming Protocols | RTSP, HTTP, HLS, MPEG-DASH |

## Platform Support

| Platform | UI Frameworks | Notes |
| -------- | ------------- | ----- |
| Windows x64 | WinForms, WPF, WinUI, MAUI, Avalonia, Console | Full feature set including DirectShow engine |
| macOS | MAUI, Avalonia, Console | AVFoundation-based rendering |
| Linux x64, ARM64 | Avalonia, Console | GStreamer-based decoding |
| Android | MAUI | Via MAUI integration |
| iOS | MAUI | Via MAUI integration |

Every platform above uses **MediaPlayerCoreX**; the Windows-only **MediaPlayerCore** adds DirectShow playback.

For cross-platform implementations, see the [Avalonia Player Guide](guides/avalonia-player.md) (desktop, includes Linux) or the [.NET MAUI Player Guide](guides/maui-player.md) (mobile + desktop).

## Developer Documentation

### Guides

* [Build a Video Player in C# (WinForms / WPF)](guides/video-player-csharp.md)
* [Build a Video Player in VB.NET](guides/video-player-vb-net.md)
* [Avalonia Player Implementation](guides/avalonia-player.md)
* [.NET MAUI Player](guides/maui-player.md)
* [Android Player Implementation](guides/android-player.md)
* [Loop Mode and Position Range](guides/loop-and-position-range.md)
* [All Guides](guides/index.md)

### Code Examples

* [Get a Frame from a Video File](code-samples/get-frame-from-video-file.md)
* [Play a Fragment of a File](code-samples/play-fragment-file.md)
* [Show the First Frame](code-samples/show-first-frame.md)
* [Memory Playback](code-samples/memory-playback.md)
* [Playlist API](code-samples/playlist-api.md)
* [Reverse Video Playback](code-samples/reverse-video-playback.md)
* [All Code Examples](code-samples/index.md)

### Deployment

* [Deployment Guide](deployment.md)

## Developer Resources

* [Code Samples on GitHub](https://github.com/visioforge/.Net-SDK-s-samples/)
* [API Reference](https://api.visioforge.org/dotnet/api/index.html)
* [Changelog](../changelog.md)
* [End User License Agreement](../../eula.md)
* [Licensing Information](https://www.visioforge.com/licensing)
