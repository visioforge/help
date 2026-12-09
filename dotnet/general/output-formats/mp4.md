---
title: MP4 Video Output in C# .NET — H.264, HEVC, AAC Muxing
description: Encoder auto-selection with NVENC/QSV/AMF fallback. File splitting by size, duration, or timecode. Rolling buffer recording and stream muxing. VisioForge SDK.
tags:
  - Video Capture SDK
  - Media Blocks SDK
  - Video Edit SDK
  - .NET
  - MediaBlocksPipeline
  - VideoCaptureCoreX
  - VideoEditCoreX
  - Windows
  - macOS
  - Linux
  - Android
  - iOS
  - Capture
  - Streaming
  - Recording
  - Encoding
  - Editing
  - Webcam
  - MP4
  - H.264
  - H.265
  - MPEG-2
  - AAC
  - MP3
  - C#
  - NuGet
primary_api_classes:
  - MP4Output
  - MP4SplitSinkSettings
  - NVENCH264EncoderSettings
  - AVENCAACEncoderSettings
  - MP4OutputBlock

---

# MP4 file output

[Video Capture SDK .NET](https://www.visioforge.com/video-capture-sdk-net){ .md-button .md-button--primary target="_blank" } [Video Edit SDK .NET](https://www.visioforge.com/video-edit-sdk-net){ .md-button .md-button--primary target="_blank" } [Media Blocks SDK .NET](https://www.visioforge.com/media-blocks-sdk-net){ .md-button .md-button--primary target="_blank" }

MP4 (MPEG-4 Part 14), introduced in 2001, is a digital multimedia container format most commonly used to store video and audio. It also supports subtitles and images. MP4 is known for its high compression and compatibility across various devices and platforms, making it a popular choice for streaming and sharing.

Capturing videos from a webcam and saving them to a file is a common requirement in many applications. One way to achieve this is by using a software development kit (SDK) like VisioForge Video Capture SDK .NET, which provides an easy-to-use API for capturing and processing videos in C#.

To capture video in MP4 format using Video Capture SDK, you need to configure video output format using one of the classes for MP4 output. You can use several available software and hardware video encoders, including Intel QuickSync, Nvidia NVENC, and AMD/ATI APU.

## Cross-platform MP4 output

[VideoCaptureCoreX](#){ .md-button } [VideoEditCoreX](#){ .md-button } [MediaBlocksPipeline](#){ .md-button }

The [MP4Output](https://api.visioforge.org/dotnet/api/VisioForge.Core.Types.X.Output.MP4Output.html?q=MP4Output) class provides a flexible and powerful way to configure MP4 video output settings for video capture and editing operations. This guide will walk you through how to use the MP4Output class effectively, covering its key features and common usage patterns.

MP4Output implements several important interfaces:

- IVideoEditXBaseOutput
- IVideoCaptureXBaseOutput
- Media Block creation

This makes it suitable for both video editing and capture scenarios while providing extensive control over video and audio processing.

### Basic Usage

The simplest way to create an MP4Output instance is using the constructor with a filename:

```csharp
var output = new MP4Output("output.mp4");
```

This creates an MP4Output with default video and audio encoder settings. Audio uses AVENC AAC on Windows, Android and Linux, and the encoder built into the OS (`AppleAACEncoderSettings`) on macOS, Mac Catalyst, iOS and tvOS. The video encoder is picked the first time `Video` is read: NVENC, AMF or QSV when its GStreamer element is available, otherwise OpenH264. A first read before `VisioForgeX.InitSDK()` returns OpenH264.

An available element doesn't prove that the GPU can encode right now: all NVENC sessions can be in use, for example, and the recording then fails. To check first, after `VisioForgeX.InitSDK()`, call `await H264EncoderBlock.CanEncodeAsync((IH264EncoderSettings)output.Video)`. To stay on the CPU, set `output.Video = new OpenH264EncoderSettings()`.

### Video Encoder Configuration

The MP4Output class supports multiple video encoders through its `Video` property. Here are the supported video encoders:

**[H.264 Encoders](../video-encoders/h264.md)**

- OpenH264EncoderSettings (CPU, the default when no GPU encoder is available)
- AMFH264EncoderSettings (AMD)
- NVENCH264EncoderSettings (NVIDIA)
- QSVH264EncoderSettings (Intel Quick Sync)

**[HEVC (H.265) Encoders](../video-encoders/hevc.md)**

- MFHEVCEncoderSettings (Windows only)
- AMFHEVCEncoderSettings (AMD)
- NVENCHEVCEncoderSettings (NVIDIA)
- QSVHEVCEncoderSettings (Intel Quick Sync)

You can check the availability of specific encoders using the `IsAvailable` method:

```csharp
if (NVENCH264EncoderSettings.IsAvailable())
{
    output.Video = new NVENCH264EncoderSettings();
}
```

Example of configuring a specific video encoder:

```csharp
var output = new MP4Output("output.mp4");
output.Video = new NVENCH264EncoderSettings(); // Use NVIDIA encoder
```

### Audio Encoder Configuration

The `Audio` property allows you to specify the audio encoder. Supported audio encoders include:

- [AVENCAACEncoderSettings](../audio-encoders/aac.md) (recommended)
- [MFAACEncoderSettings](../audio-encoders/aac.md) (Windows only)
- [MP3EncoderSettings](../audio-encoders/mp3.md)
- [VOAACEncoderSettings](../audio-encoders/aac.md) (obsolete, prefer `AVENCAACEncoderSettings`)

Example of setting a custom audio encoder:

```csharp
var output = new MP4Output("output.mp4");
output.Audio = new MP3EncoderSettings();
```

The MP4Output class automatically selects appropriate default encoders based on the platform.

### Sample code

Add the MP4 output to the Video Capture SDK core instance:

```csharp
var core = new VideoCaptureCoreX();
core.Outputs_Add(output, true);
```

Set the output format for the Video Edit SDK core instance:

```csharp
var core = new VideoEditCoreX();
core.Output_Format = output;
```

Create a Media Blocks MP4 output instance:

```csharp
using VisioForge.Core.MediaBlocks.Sinks;      // MP4OutputBlock
using VisioForge.Core.Types.X.AudioEncoders;  // AVENCAACEncoderSettings
using VisioForge.Core.Types.X.Sinks;          // MP4SinkSettings
using VisioForge.Core.Types.X.VideoEncoders;  // OpenH264EncoderSettings

var aac = new AVENCAACEncoderSettings();
var h264 = new OpenH264EncoderSettings();
var mp4SinkSettings = new MP4SinkSettings("output.mp4");
var mp4Output = new MP4OutputBlock(mp4SinkSettings, h264, aac);
```

A complete app that previews a webcam and records it to MP4 with this block: [Webcam Preview and MP4 Recording](../../mediablocks/GettingStarted/camera-to-mp4.md).

### File Splitting

The [MP4SplitSinkSettings](https://api.visioforge.org/dotnet/api/VisioForge.Core.Types.X.Sinks.MP4SplitSinkSettings.html) class provides automatic file splitting capabilities, allowing you to split MP4 output into multiple files based on size, duration, or timecode. This class can be used with both `MP4OutputBlock` (which includes encoding) and `MP4SinkBlock` (muxing only). This is particularly useful for:

- Long recording sessions that need to be broken into manageable file sizes
- Creating time-based segments for easier archival or distribution
- Managing disk space by limiting the number of files kept on storage
- Implementing rolling buffer recording where only recent files are retained

!!! note "VideoEditCoreX"

    Splitting is done by `splitmuxsink`, which Media Blocks blocks and `VideoCaptureCoreX` use. `VideoEditCoreX` renders through GStreamer Editing Services, whose `encodebin` cannot segment the output: it refuses `MP4SplitSinkSettings` at start with an error instead of silently writing one file.

**Split by File Size**

Split the output when a file reaches a specific size in bytes:

```csharp
var h264 = new OpenH264EncoderSettings();
var aac = new AVENCAACEncoderSettings();

// Create split sink settings with filename pattern
var splitSettings = new MP4SplitSinkSettings("recording_%05d.mp4");

// Split when file reaches 100 MB (104857600 bytes)
splitSettings.SplitFileSize = 104857600;

// Disable duration-based splitting (default is 1 minute)
splitSettings.SplitDuration = TimeSpan.Zero;

// Create output block
var mp4Output = new MP4OutputBlock(splitSettings, h264, aac);
```

**Split by Duration**

Split the output when a file reaches a specific duration:

```csharp
var h264 = new OpenH264EncoderSettings();
var aac = new AVENCAACEncoderSettings();

// Create split sink settings with filename pattern
var splitSettings = new MP4SplitSinkSettings("recording_%05d.mp4");

// Split every 5 minutes
splitSettings.SplitDuration = TimeSpan.FromMinutes(5);

// Create output block
var mp4Output = new MP4OutputBlock(splitSettings, h264, aac);
```

**Limit Maximum Files**

Control the maximum number of files to keep on disk. Once the limit is reached, the oldest files are automatically deleted:

```csharp
var h264 = new OpenH264EncoderSettings();
var aac = new AVENCAACEncoderSettings();

// Create split sink settings
var splitSettings = new MP4SplitSinkSettings("recording_%05d.mp4");

// Split every 10 minutes
splitSettings.SplitDuration = TimeSpan.FromMinutes(10);

// Keep only the last 6 files (1 hour of recordings)
splitSettings.SplitMaxFiles = 6;

// Create output block
var mp4Output = new MP4OutputBlock(splitSettings, h264, aac);
```

**Split by Timecode**

Split the output based on timecode difference between first and last frame:

```csharp
var h264 = new OpenH264EncoderSettings();
var aac = new AVENCAACEncoderSettings();

// Create split sink settings
var splitSettings = new MP4SplitSinkSettings("recording_%05d.mp4");

// Split when timecode difference reaches 1 hour
// Format: "HH:MM:SS:FF" where FF is frames
splitSettings.SplitMaxSizeTimecode = "01:00:00:00";

// Disable other splitting methods
splitSettings.SplitFileSize = 0;
splitSettings.SplitDuration = TimeSpan.Zero;

// Create output block
var mp4Output = new MP4OutputBlock(splitSettings, h264, aac);
```

**Combined Settings**

You can combine splitting criteria. The file will split when any of the enabled criteria is met:

```csharp
var h264 = new OpenH264EncoderSettings();
var aac = new AVENCAACEncoderSettings();

// Create split sink settings
var splitSettings = new MP4SplitSinkSettings("recording_%05d.mp4");

// Split at 200 MB OR 10 minutes, whichever comes first
splitSettings.SplitFileSize = 209715200; // 200 MB
splitSettings.SplitDuration = TimeSpan.FromMinutes(10);

// Keep only last 12 files
splitSettings.SplitMaxFiles = 12;

// Start numbering from 1 instead of 0
splitSettings.StartIndex = 1;

// Create output block
var mp4Output = new MP4OutputBlock(splitSettings, h264, aac);
```

**Using with MP4SinkBlock**

For scenarios where you already have encoded streams and only need muxing (container creation), use `MP4SinkBlock` with `MP4SplitSinkSettings`:

```csharp
// Create split sink settings
var splitSettings = new MP4SplitSinkSettings("output_%05d.mp4");
splitSettings.SplitDuration = TimeSpan.FromMinutes(5);

// Create MP4 sink block (muxing only, no encoding)
var mp4Sink = new MP4SinkBlock(splitSettings);

// Connect your pre-encoded streams to the sink block
// (connection logic depends on your pipeline structure)
```

**Important Notes:**

- The filename parameter must include a format specifier (like `%05d`) for the file index
- Set `SplitFileSize` to 0 to disable size-based splitting (default is 0)
- The default `SplitDuration` is 1 minute; set to `TimeSpan.Zero` to disable duration-based splitting
- Set `SplitMaxFiles` to 0 to keep all files (default is 0, no deletion)
- When combining criteria, splitting occurs when ANY criterion is met
- The `StartIndex` property controls the initial file number (default is 0)

### Segment events

When recording with `MP4SplitSinkSettings`, both `MP4OutputBlock` and `MP4SinkBlock` raise events around each segment file, so you can name the files yourself and be notified when a segment is finished:

- `OnSegmentFileNameRequested` — raised just before a new segment file is created. Set the event's `FileName` to a custom path (for example, one that embeds the segment start time). Leave it unset to keep the default name built from the location pattern.
- `OnSegmentCreated` — raised when a new segment file has been opened.
- `OnSegmentClosed` — raised when a segment file has been finished and closed. This is the moment to rename the file (for example, to append its end time).

The same events are available on `MPEGTSSinkBlock` — see the [MPEG-TS output](mpegts.md) page.

[`SegmentSinkFileEventArgs`](https://api.visioforge.org/dotnet/api/VisioForge.Core.Types.X.Sinks.SegmentSinkFileEventArgs.html) (passed to `OnSegmentCreated` / `OnSegmentClosed`) properties:

| Property | Type | Description |
| --- | :---: | --- |
| `FileName` | string | Full path of the segment file. |
| `FragmentIndex` | uint | Zero-based index of the segment. |
| `RunningTime` | TimeSpan | Pipeline running time at the event (relative to the pipeline start, not wall-clock time). |
| `FragmentOffset` | TimeSpan? | Running time of the segment start. Reported on `OnSegmentClosed` only; otherwise `null`. |
| `FragmentDuration` | TimeSpan? | Duration of the segment. Reported on `OnSegmentClosed` only; otherwise `null`. |

[`SegmentSinkFileNameEventArgs`](https://api.visioforge.org/dotnet/api/VisioForge.Core.Types.X.Sinks.SegmentSinkFileNameEventArgs.html) (passed to `OnSegmentFileNameRequested`) properties:

| Property | Type | Description |
| --- | :---: | --- |
| `FragmentIndex` | uint | Zero-based index of the segment about to be created. |
| `FileName` | string | Full path to use for the new segment. Set it to override the default name; leave `null`/empty to use the location pattern. |

The following example names each segment from its start time and appends the end time when the segment closes:

```csharp
var splitSettings = new MP4SplitSinkSettings("recording_%05d.mp4")
{
    SplitDuration = TimeSpan.FromMinutes(5)
};

var mp4Sink = new MP4SinkBlock(splitSettings);

// Build a custom name from the segment start time.
mp4Sink.OnSegmentFileNameRequested += (sender, e) =>
{
    e.FileName = Path.Combine(@"c:\recordings", $"rec_{DateTime.Now:yyyyMMdd_HHmmss}_{e.FragmentIndex:D5}.mp4");
};

// Rename the finished file to append the end time.
mp4Sink.OnSegmentClosed += (sender, e) =>
{
    var dir = Path.GetDirectoryName(e.FileName);
    var name = Path.GetFileNameWithoutExtension(e.FileName);
    var ext = Path.GetExtension(e.FileName);
    File.Move(e.FileName, Path.Combine(dir, $"{name}__end_{DateTime.Now:HHmmss}{ext}"));
};
```

!!! note "Threading"

    These events fire on a GStreamer streaming thread, so a handler must not touch UI controls directly — marshal to the UI thread (for example, `Dispatcher.Invoke` in WPF). The file rename inside `OnSegmentClosed` is plain file I/O and is safe to do there.

### Best Practices

**Hardware Acceleration**: When possible, use hardware-accelerated encoders (NVENC, AMF, QSV) for better performance:

```csharp
var output = new MP4Output("output.mp4");
if (NVENCH264EncoderSettings.IsAvailable())
{
    output.Video = new NVENCH264EncoderSettings();
}
```

**Encoder Selection**: Use the provided methods to enumerate available encoders:

```csharp
var output = new MP4Output("output.mp4");
var availableVideoEncoders = output.GetVideoEncoders();
var availableAudioEncoders = output.GetAudioEncoders();
```

On Android and on the Apple platforms the list also carries the device's hardware encoders - `Android H264`, `Android HEVC`, `Android AV1`, `Apple H264`, `Apple HEVC`. On Android an entry appears only when the device's MediaCodec really provides that encoder, so HEVC is offered on the phones that can encode it and on no others.

### Common Issues and Solutions

1. **File Access**: The MP4Output constructor attempts to verify write access by creating and immediately deleting a test file. Ensure the application has proper permissions to the output directory.

2. **Encoder Availability**: Hardware encoders might not be available on all systems. Always provide a fallback:

```csharp
var output = new MP4Output("output.mp4");
if (!NVENCH264EncoderSettings.IsAvailable())
{
    output.Video = new OpenH264EncoderSettings(); // Fallback to software encoder
}
```

3. **Platform Compatibility**: Some encoders are platform-specific. Use conditional compilation or runtime checks when targeting multiple platforms:

```csharp
#if NET_WINDOWS
    output.Audio = new MFAACEncoderSettings();
#else
    output.Audio = new MP3EncoderSettings();
#endif
```

## Windows-only MP4 output

[VideoCaptureCore](#){ .md-button } [VideoEditCore](#){ .md-button }

`The same sample code can be used for Video Edit SDK .NET. Use the VideoEditCore class instead of VideoCaptureCore.`

### CPU encoder or Intel QuickSync GPU encoder  

Create an `MP4Output` object for MP4 output.

```cs
var mp4Output = new MP4Output();
```

Set MP4 mode to `CPU_QSV`.

```cs
mp4Output.MP4Mode = MP4Mode.CPU_QSV;
```

Set video settings.

```cs
mp4Output.Video.Profile = H264Profile.ProfileMain; // H264 profile
mp4Output.Video.Level = H264Level.Level4; // H264 level
mp4Output.Video.Bitrate = 2000; // bitrate

// optional parameters
mp4Output.Video.MBEncoding = H264MBEncoding.CABAC; //CABAC / CAVLC
mp4Output.Video.BitrateAuto = false; // true to use auto bitrate
mp4Output.Video.RateControl = H264RateControl.VBR; // rate control - CBR or VBR
```

Set AAC audio settings.

```cs
mp4Output.Audio_AAC.Bitrate = 192;
mp4Output.Audio_AAC.Version = AACVersion.MPEG4; // MPEG-4 / MPEG-2
mp4Output.Audio_AAC.Output = AACOutput.RAW; // RAW or ADTS
mp4Output.Audio_AAC.Object = AACObject.Low; // type of AAC
```

### Nvidia NVENC encoder  

Create the `MP4Output` object for MP4 output.

```cs
var mp4Output = new MP4Output();
```

Set MP4 mode to `NVENC`.

```cs
mp4Output.MP4Mode = MP4Mode.NVENC;
```

Set the video settings.

```cs
mp4Output.Video_NVENC.Profile = NVENCVideoEncoderProfile.H264_Main; // H264 profile
mp4Output.Video_NVENC.Level = NVENCEncoderLevel.H264_4; // H264 level
mp4Output.Video_NVENC.Bitrate = 2000; // bitrate

// optional parameters
mp4Output.Video_NVENC.RateControl = NVENCRateControlMode.VBR; // rate control - CBR or VBR
```

For HEVC (H.265), set the codec with an HEVC profile and level.

```cs
mp4Output.Video_NVENC.Codec = NVENCEncoder.HEVC;
mp4Output.Video_NVENC.Profile = NVENCVideoEncoderProfile.HEVC_Main;
mp4Output.Video_NVENC.Level = NVENCEncoderLevel.HEVC_41;
```

Set the audio settings.

```cs
mp4Output.Audio_AAC.Bitrate = 192;
mp4Output.Audio_AAC.Version = AACVersion.MPEG4; // MPEG-4 / MPEG-2
mp4Output.Audio_AAC.Output = AACOutput.RAW; // RAW or ADTS
mp4Output.Audio_AAC.Object = AACObject.Low; // type of AAC
```

### CPU/GPU encoders  

Using MP4 HW output, you can use hardware-accelerated encoders by Intel (QuickSync), Nvidia (NVENC), and AMD/ATI.

Create `MP4HWOutput` object for MP4 HW output.

```cs
var mp4Output = new MP4HWOutput();
```

Get available encoders.

```cs
var availableEncoders = VideoCaptureCore.HWEncodersAvailable();
// or
var availableEncoders = VideoEditCore.HWEncodersAvailable();
```

Depending on available encoders, select video codec.

```cs
mp4Output.Video.Codec = MFVideoEncoder.MS_H264; // Microsoft H264
mp4Output.Video.Profile = MFH264Profile.Main; // H264 profile
mp4Output.Video.Level = MFH264Level.Level4; // H264 level
mp4Output.Video.AvgBitrate = 2000; // bitrate

// optional parameters
mp4Output.Video.CABAC = true; // CABAC / CAVLC
mp4Output.Video.RateControl = MFCommonRateControlMode.CBR; // rate control

// many other parameters are available
```

Set audio settings.

```cs
mp4Output.Audio.Bitrate = 192;
mp4Output.Audio.Version = AACVersion.MPEG4; // MPEG-4 / MPEG-2
mp4Output.Audio.Output = AACOutput.RAW; // RAW or ADTS
mp4Output.Audio.Object = AACObject.Low; // type of AAC
```

Now, we can apply MP4 output settings to the core class (VideoCaptureCore or VideoEditCore) and start video capture or editing.

### Apply video capture settings

Set MP4 format settings for output.

```cs
core.Output_Format = mp4Output;
```

Set a video capture mode (or video convert mode if you use Video Edit SDK).

```cs
core.Mode = VideoCaptureMode.VideoCapture;
```

Set a file name (ensure you have to write access rights).

```cs
core.Output_Filename = "output.mp4";
```

Start video capture (convert) to a file.

```cs
await VideoCapture1.StartAsync();
```

Finally, when we're done capturing the video, stop the pipeline and release the resources. `StopAsync()` flushes the muxer and finalises the output file — don't skip it or the MP4 will be unplayable:

```cs
await VideoCapture1.StopAsync();
VideoCapture1.Dispose();
```

### Required redists  

- Video Capture SDK redist [x86](https://www.nuget.org/packages/VisioForge.DotNet.Core.Redist.VideoCapture.x86/) [x64](https://www.nuget.org/packages/VisioForge.DotNet.Core.Redist.VideoCapture.x64/)
- Video Edit SDK redist [x86](https://www.nuget.org/packages/VisioForge.DotNet.Core.Redist.VideoEdit.x86/) [x64](https://www.nuget.org/packages/VisioForge.DotNet.Core.Redist.VideoEdit.x64/)
- MP4 redist [x86](https://www.nuget.org/packages/VisioForge.DotNet.Core.Redist.MP4.x86/) [x64](https://www.nuget.org/packages/VisioForge.DotNet.Core.Redist.MP4.x64/) [ARM64](https://www.nuget.org/packages/VisioForge.DotNet.Core.Redist.MP4.arm64/) (ARM64: `MP4HWOutput` with the Microsoft encoders only; no Intel Quick Sync, NVIDIA or legacy DirectShow MP4 encoders)

---
Visit our [GitHub](https://github.com/visioforge/.Net-SDK-s-samples) page to get more code samples.