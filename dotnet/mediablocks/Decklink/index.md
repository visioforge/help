---
title: Blackmagic DeckLink SDI/HDMI Capture and Output in C#
description: Capture and render SDI/HDMI video with Blackmagic DeckLink cards using VisioForge Media Blocks SDK. Multi-device support, format detection, keying.
sidebar_label: Blackmagic DeckLink
tags:
  - Media Blocks SDK
  - .NET
  - Windows
  - macOS
  - Linux
  - Capture
primary_api_classes:
  - DecklinkVideoAudioSourceBlock
  - DecklinkAudioSinkSettings
  - DecklinkAudioSourceSettings
  - DecklinkVideoSinkSettings
  - DecklinkVideoSourceSettings

video:
  id: fJ0wVQK4muw
  upload_date: 2026-11-29T11:05:00Z
  duration: PT8M19S
---

# Blackmagic DeckLink Integration with Media Blocks SDK

[Media Blocks SDK .NET](https://www.visioforge.com/media-blocks-sdk-net){ .md-button .md-button--primary target="_blank" }

## Introduction to DeckLink Integration

The VisioForge Media Blocks SDK for .NET provides robust support for Blackmagic DeckLink devices, enabling developers to implement professional-grade audio and video functionality in their applications. This integration allows for seamless capture and rendering operations using DeckLink's high-quality hardware.

Our SDK includes specialized blocks designed specifically for DeckLink devices, giving you full access to their capabilities including SDI, HDMI, and other inputs/outputs. These blocks are optimized for performance and offer a straightforward API for implementing complex media workflows.

### Key Capabilities

- **Audio Capture and Rendering**: Capture and output audio through DeckLink devices
- **Video Capture and Rendering**: Capture and output video in various formats and resolutions
- **Multiple Device Support**: Work with multiple DeckLink devices simultaneously
- **Professional I/O Options**: Utilize SDI, HDMI, and other professional interfaces
- **High-Quality Processing**: Maintain professional video/audio quality throughout the pipeline
- **Combined Audio/Video Blocks**: Simplified handling of synchronized audio and video streams with dedicated source and sink blocks.

## System Requirements

Before using the DeckLink blocks, ensure your system meets these requirements:

- **Hardware**: Compatible Blackmagic DeckLink device
- **Software**: Blackmagic DeckLink SDK or drivers installed

## Record a DeckLink Input to MP4

The console app below records the first DeckLink input to an MP4 file. No `Mode` is set, so the card detects the format of the signal, and `DropNoSignalFrames` drops every frame marked as having no signal, before the card locks onto the signal and after a signal loss. With no input the program says so and ends. Press Enter to stop: `StopAsync` finishes the file.

<!-- vf-compile -->
```csharp
using VisioForge.Core;
using VisioForge.Core.MediaBlocks;
using VisioForge.Core.MediaBlocks.Decklink;
using VisioForge.Core.MediaBlocks.Sinks;
using VisioForge.Core.Types.X.Decklink;

await VisioForgeX.InitSDKAsync();
await using var p = new MediaBlocksPipeline();
p.OnError += (_, e) =>
    Console.WriteLine(e.Message);
var inputs = await DecklinkVideoSourceBlock
    .GetDevicesAsync();
if (inputs.Length == 0)
{
    Console.WriteLine("No DeckLink input");
    return;
}
var sdi = new DecklinkVideoSourceBlock(
    new DecklinkVideoSourceSettings(inputs[0])
    {
        DropNoSignalFrames = true
    });
var mp4 = new MP4OutputBlock("decklink.mp4");
p.Connect(sdi.Output, mp4.CreateNewInput(
    MediaBlockPadMediaType.Video));
if (!await p.StartAsync()) return;
Console.ReadLine();
await p.StopAsync();
```

The same capture with a live preview, the input list and the embedded audio, in a WPF window, uses `DecklinkVideoAudioSourceBlock`, a `TeeBlock`, a `VideoRendererBlock` and `MP4OutputBlock`:

- **[DeckLink Capture WPF](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Blocks%20SDK/_VideoTutorials/decklink-capture-wpf)**: the input list, a live preview and an MP4 recording with the embedded audio.
- **[DeckLink Capture console](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Blocks%20SDK/_VideoTutorials/decklink-capture-short-console)**: the program above.

## Video tutorial

The video builds the WPF sample in Visual Studio: the input list, a live preview of a DeckLink Duo 2 input at 1080p60 and an MP4 recording with the embedded audio.

<div class="video-wrapper">
  <iframe src="https://www.youtube.com/embed/fJ0wVQK4muw?controls=1" frameborder="0" allowfullscreen></iframe>
</div>

## DeckLink Block Types

The SDK provides several block types for working with DeckLink devices:

1. **Audio Sink Block**: For audio output to DeckLink devices.
2. **Audio Source Block**: For audio capture from DeckLink devices.
3. **Video Sink Block**: For video output to DeckLink devices.
4. **Video Source Block**: For video capture from DeckLink devices.
5. **Video + Audio Sink Block**: For synchronized video and audio output to DeckLink devices using a single block.
6. **Video + Audio Source Block**: For synchronized video and audio capture from DeckLink devices using a single block.

Each block type is designed to handle specific media operations while maintaining synchronization and quality.

## Working with DeckLink Audio Sink Block

The DeckLink Audio Sink block enables audio output to Blackmagic DeckLink devices. This block handles the complexities of audio timing and device interfacing.

### Device Enumeration

Before creating an audio sink block, you'll need to enumerate available devices:

```csharp
var devices = await DecklinkAudioSinkBlock.GetDevicesAsync();
foreach (var item in devices)
{
    Console.WriteLine($"Found device: {item.Name}, Device Number: {item.DeviceNumber}");
}
```

This code retrieves all available DeckLink devices that support audio output functionality.

### Block Creation and Configuration

Once you've identified the target device, you can create and configure the audio sink block:

```csharp
// Get the first available device
var deviceInfo = (await DecklinkAudioSinkBlock.GetDevicesAsync()).FirstOrDefault();

// Create settings for the selected device
DecklinkAudioSinkSettings audioSinkSettings = null;
if (deviceInfo != null)
{
    audioSinkSettings = new DecklinkAudioSinkSettings(deviceInfo);
    // Example: audioSinkSettings.DeviceNumber = deviceInfo.DeviceNumber; (already set by constructor)
    // Further configuration:
    // audioSinkSettings.BufferTime = TimeSpan.FromMilliseconds(100);
    // audioSinkSettings.IsSync = true;
}

// Create the block with configured settings
var decklinkAudioSink = new DecklinkAudioSinkBlock(audioSinkSettings);
```

### Key Audio Sink Settings

The `DecklinkAudioSinkSettings` class includes properties like:

- `DeviceNumber`: The output device instance to use.
- `PersistentID`: The device's persistent ID, taken from the device info. When set, the block opens that physical device whatever order the driver enumerates its cards in; leave it at -1 to select by `DeviceNumber`.
- `BufferTime`: Minimum latency reported by the sink (default: 50ms).
- `AlignmentThreshold`: Timestamp alignment threshold (default: 40ms).
- `DiscontWait`: Time to wait before creating a discontinuity (default: 1s).
- `IsSync`: Enables synchronization (default: true).

### Connecting to the Pipeline

The audio sink block includes an `Input` pad that accepts audio data from other blocks in your pipeline:

```csharp
// Example: Connect an audio source/encoder to the Decklink audio sink
audioEncoder.Output.Connect(decklinkAudioSink.Input);
```

## Working with DeckLink Audio Source Block

The DeckLink Audio Source block enables capturing audio from Blackmagic DeckLink devices. It supports various audio formats and configurations.

### Device Enumeration

Enumerate available audio source devices:

```csharp
var devices = await DecklinkAudioSourceBlock.GetDevicesAsync();
foreach (var item in devices)
{
    Console.WriteLine($"Available audio source: {item.Name}, Device Number: {item.DeviceNumber}");
}
```

### Block Creation and Configuration

Create and configure the audio source block:

```csharp
// Get the first available device
var deviceInfo = (await DecklinkAudioSourceBlock.GetDevicesAsync()).FirstOrDefault();

// Create settings for the selected device
DecklinkAudioSourceSettings audioSourceSettings = null;
if (deviceInfo != null)
{
    // create settings object
    audioSourceSettings = new DecklinkAudioSourceSettings(deviceInfo);
    // Further configuration:
    // audioSourceSettings.Channels = DecklinkAudioChannels.Ch2;
    // audioSourceSettings.Connection = DecklinkAudioConnection.Embedded;
    // audioSourceSettings.Format = DecklinkAudioFormat.S16LE; // SampleRate is fixed at 48000
}

// Create the block with the configured settings
var audioSource = new DecklinkAudioSourceBlock(audioSourceSettings);
```

### Key Audio Source Settings

The `DecklinkAudioSourceSettings` class includes properties like:

- `DeviceNumber`: The input device instance to use.
- `PersistentID`: The device's persistent ID, taken from the device info. When set, the block opens that physical device whatever order the driver enumerates its cards in; leave it at -1 to select by `DeviceNumber`.
- `Channels`: Audio channels to capture (e.g., `DecklinkAudioChannels.Ch2`, `Ch8`, `Ch16`). Default `Ch2`.
- `Format`: Audio sample format (e.g., `DecklinkAudioFormat.S16LE`). Default `S16LE`. Sample rate is fixed at 48000 Hz.
- `Connection`: Audio connection type (e.g., `DecklinkAudioConnection.Embedded`, `AES`, `Analog`). Default `Auto`.
- `BufferSize`: Internal buffer size in frames (default: 5).
- `DisableAudioConversion`: Set to `true` to disable internal audio conversion. Default `false`.

### Connecting to the Pipeline

The audio source block provides an `Output` pad that can connect to other blocks:

```csharp
// Example: Connect the audio source to an audio encoder or processor
audioSource.Output.Connect(audioProcessor.Input);
```

## Working with DeckLink Video Sink Block

The DeckLink Video Sink block enables video output to Blackmagic DeckLink devices, supporting various video formats and resolutions.

### Device Enumeration

Find available video sink devices:

```csharp
var devices = await DecklinkVideoSinkBlock.GetDevicesAsync();
foreach (var item in devices)
{
    Console.WriteLine($"Available video output device: {item.Name}, Device Number: {item.DeviceNumber}");
}
```

### Block Creation and Configuration

Create and configure the video sink block:

```csharp
// Get the first available device
var deviceInfo = (await DecklinkVideoSinkBlock.GetDevicesAsync()).FirstOrDefault();

// Create settings for the selected device
// Note: Mode is required and must be specified in the constructor
DecklinkVideoSinkSettings videoSinkSettings = null;
if (deviceInfo != null)
{
    // Mode is required - specify the output video resolution and frame rate
    videoSinkSettings = new DecklinkVideoSinkSettings(deviceInfo, DecklinkMode.HD1080i60)
    {
        VideoFormat = DecklinkVideoFormat.YUV_10bit,
        // Optional: Additional configuration
        // KeyerMode = DecklinkKeyerMode.Internal,
        // KeyerLevel = 128,
        // Profile = DecklinkProfileID.Default,
        // TimecodeFormat = DecklinkTimecodeFormat.RP188Any
    };
}

// Create the block with the configured settings
var decklinkVideoSink = new DecklinkVideoSinkBlock(videoSinkSettings);
```

### Key Video Sink Settings

The `DecklinkVideoSinkSettings` class includes properties like:

- `DeviceNumber`: The output device instance to use (read-only, set via constructor).
- `PersistentID`: The device's persistent ID, taken from the device info. When set, the block opens that physical device whatever order the driver enumerates its cards in; leave it at -1 to select by `DeviceNumber`.
- `Mode`: Specifies the video resolution and frame rate (e.g., `DecklinkMode.HD1080i60`, `HD720p60`). **Required** - must be specified in the constructor. An interlaced mode such as `HD1080i60` accepts a progressive source; the sink weaves it to interleaved fields at the mode's frame rate. A source at the field rate (50p for `HD1080i50`, such as a deinterlaced DeckLink input) is woven two frames into one; other progressive rates go to the mode's frame rate or field rate, whichever is nearer (in `HD1080i50`, 24p becomes 25p, one frame per interlaced frame, and 60p becomes 50p). In the 23.98 NTSC modes every frame is kept whole at 23.98, and 47.95p (a deinterlaced 23.98 source) is woven back two frames into one. An unknown or variable frame rate takes the mode's frame rate. In an interlaced mode the output plays one source frame later than in a progressive one (20 ms for 50p, 40 ms for 25p or 25i). An already-interlaced source is left unchanged.
- `VideoFormat`: Defines the pixel format using `DecklinkVideoFormat` enum (e.g., `DecklinkVideoFormat.YUV_8bit`, `YUV_10bit`). Default `YUV_8bit`.
- `KeyerMode`: Controls keying/compositing options using `DecklinkKeyerMode`. Default `Off`. Keying needs a card and profile that support it — on multi-connector cards such as the DeckLink Duo 2 that is a full-duplex profile (`Profile = DecklinkProfileID.OneSubDeviceFull`). A profile applies to the whole connector group and stays active in the driver after the app exits: in `OneSubDeviceFull` the other sub-devices of the group become inactive (on the DeckLink Duo 2, the other connector of the pair). On Windows, a start with `Internal` or `External` on a device that cannot key in the selected profile fails, and `OnError` names the device, the mode and the profile.
- `KeyerLevel`: Sets the keyer level (0-255). Default `255`.
- `Profile`: Specifies the DeckLink profile to use with `DecklinkProfileID`.
- `TimecodeFormat`: Specifies the timecode format for playback using `DecklinkTimecodeFormat`. Default `RP188Any`.
- `CustomVideoSize`: Optional resize effect to apply before output.
- `CustomFrameRate`: Optional frame rate conversion before output.
- `IsSync`: Enables synchronization (default: true).

**Important**: The `Mode` parameter is required and determines the output frame rate and resolution. If not specified correctly, the DeckLink hardware may output at an unexpected frame rate.

## Working with DeckLink Video Source Block

The DeckLink Video Source block allows capturing video from Blackmagic DeckLink devices, supporting various input formats and resolutions.

### Device Enumeration

Enumerate video capture devices:

```csharp
var devices = await DecklinkVideoSourceBlock.GetDevicesAsync();
foreach (var item in devices)
{
    Console.WriteLine($"Available video capture device: {item.Name}, Device Number: {item.DeviceNumber}");
}
```

### Block Creation and Configuration

Create and configure the video source block:

```csharp
// Get the first available device
var deviceInfo = (await DecklinkVideoSourceBlock.GetDevicesAsync()).FirstOrDefault();

// Create settings for the selected device
DecklinkVideoSourceSettings videoSourceSettings = null;
if (deviceInfo != null)
{
    videoSourceSettings = new DecklinkVideoSourceSettings(deviceInfo);
    
    // Configure video input format and mode
    videoSourceSettings.Mode = DecklinkMode.HD1080i60;
    videoSourceSettings.Connection = DecklinkConnection.SDI; 
    // videoSourceSettings.VideoFormat = DecklinkVideoFormat.Auto; // Often used with Mode=Unknown (format detection)
}

// Create the block with configured settings
var videoSourceBlock = new DecklinkVideoSourceBlock(videoSourceSettings);
```

### Key Video Source Settings

The `DecklinkVideoSourceSettings` class includes properties like:

- `DeviceNumber`: The input device instance to use.
- `PersistentID`: The device's persistent ID, taken from the device info. When set, the block opens that physical device whatever order the driver enumerates its cards in; leave it at -1 to select by `DeviceNumber`.
- `Mode`: Specifies the expected input resolution and frame rate (e.g., `DecklinkMode.HD1080i60`). Default `Unknown`.
- `Connection`: Defines which physical input to use, using `DecklinkConnection` enum (e.g., `DecklinkConnection.HDMI`, `DecklinkConnection.SDI`). Default `Auto`.
- `VideoFormat`: Specifies the video format type for input, using `DecklinkVideoFormat` enum. Default `Auto`. With format detection (`Mode` `Unknown`) the card captures in the detected format and the frames are converted to an explicit `VideoFormat` right after the source, as a fixed `Mode` would capture them.
- `Profile`: Specifies the DeckLink profile using `DecklinkProfileID`. Default `Default`.
- `DropNoSignalFrames`: If `true`, drops frames marked as having no input signal. Default `false`. With `Mode = DecklinkMode.Unknown` the frames before the card first locks onto the signal are dropped either way, so a recording starts in the detected format; set it to also drop the frames of a later signal loss.
- `OutputAFDBar`: If `true`, extracts and outputs AFD/Bar data as Meta. Default `false`.
- `OutputCC`: If `true`, extracts and outputs Closed Captions as Meta. Default `false`.
- `TimecodeFormat`: Specifies the timecode format using `DecklinkTimecodeFormat`. Default `RP188Any`.
- `DisableVideoConversion`: Set to `true` to disable internal video conversion. The conversion to an explicit `VideoFormat` with format detection still runs. Default `false`.
- `EnableAutoDeinterlacing`: Deinterlaces the input in an interlaced `Mode` (`HD1080i50`, `NTSC`, `PAL`, …) and in `Unknown`, where the detected signal decides: an interlaced signal is deinterlaced, a progressive one passes through unchanged. The output runs at the field rate, so 1080i50 becomes 1080p50 and NTSC 59.94p. An interlaced 10-bit (v210) signal comes out as I422_10LE, also with `DisableVideoConversion`. Set to `false` to keep the interlaced frames at the frame rate. Default `true`.

## Working with DeckLink Video + Audio Source Block

The `DecklinkVideoAudioSourceBlock` simplifies capturing synchronized video and audio streams from a single DeckLink device.

### Device Enumeration and Configuration

Device selection is managed through `DecklinkVideoSourceSettings` and `DecklinkAudioSourceSettings`. You would typically enumerate video devices using `DecklinkVideoSourceBlock.GetDevicesAsync()` and audio devices using `DecklinkAudioSourceBlock.GetDevicesAsync()`, then configure the respective settings objects for the chosen device. The `DecklinkVideoAudioSourceBlock` itself also provides `GetDevicesAsync()` which enumerates video sources.

```csharp
// Enumerate video devices (for video part of the combined source)
var videoDeviceInfo = (await DecklinkVideoAudioSourceBlock.GetDevicesAsync()).FirstOrDefault(); // or DecklinkVideoSourceBlock.GetDevicesAsync()
var audioDeviceInfo = (await DecklinkAudioSourceBlock.GetDevicesAsync()).FirstOrDefault(d => d.DeviceNumber == videoDeviceInfo.DeviceNumber); // Example: match by device number

DecklinkVideoSourceSettings videoSettings = null;
if (videoDeviceInfo != null)
{
    videoSettings = new DecklinkVideoSourceSettings(videoDeviceInfo);
    videoSettings.Mode = DecklinkMode.HD1080i60;
    videoSettings.Connection = DecklinkConnection.SDI;
}

DecklinkAudioSourceSettings audioSettings = null;
if (audioDeviceInfo != null)
{
    audioSettings = new DecklinkAudioSourceSettings(audioDeviceInfo);
    audioSettings.Channels = DecklinkAudioChannels.Ch2;
}

// Create the block with configured settings
if (videoSettings != null && audioSettings != null)
{
    var decklinkVideoAudioSource = new DecklinkVideoAudioSourceBlock(videoSettings, audioSettings);

    // Connect outputs
    // decklinkVideoAudioSource.VideoOutput.Connect(videoProcessor.Input);
    // decklinkVideoAudioSource.AudioOutput.Connect(audioProcessor.Input);
}
```

### Block Creation and Configuration

You instantiate `DecklinkVideoAudioSourceBlock` by providing pre-configured `DecklinkVideoSourceSettings` and `DecklinkAudioSourceSettings` objects.

```csharp
// Assuming videoSourceSettings and audioSourceSettings are configured as above
var videoAudioSource = new DecklinkVideoAudioSourceBlock(videoSourceSettings, audioSourceSettings);
```

### Connecting to the Pipeline

The block provides separate `VideoOutput` and `AudioOutput` pads:

```csharp
// Example: Connect to video and audio processors/encoders
videoAudioSource.VideoOutput.Connect(videoEncoder.Input);
videoAudioSource.AudioOutput.Connect(audioEncoder.Input);
```

## Working with DeckLink Video + Audio Sink Block

The `DecklinkVideoAudioSinkBlock` simplifies sending synchronized video and audio streams to a single DeckLink device.

### Device Enumeration and Configuration

Similar to the combined source, device selection is managed via `DecklinkVideoSinkSettings` and `DecklinkAudioSinkSettings`. Enumerate devices using `DecklinkVideoSinkBlock.GetDevicesAsync()` and `DecklinkAudioSinkBlock.GetDevicesAsync()`.

```csharp
var videoSinkDeviceInfo = (await DecklinkVideoSinkBlock.GetDevicesAsync()).FirstOrDefault();
var audioSinkDeviceInfo = (await DecklinkAudioSinkBlock.GetDevicesAsync()).FirstOrDefault(d => d.DeviceNumber == videoSinkDeviceInfo.DeviceNumber); // Example match

DecklinkVideoSinkSettings videoSinkSettings = null;
if (videoSinkDeviceInfo != null)
{
    // Mode is required - specify the output video resolution and frame rate
    videoSinkSettings = new DecklinkVideoSinkSettings(videoSinkDeviceInfo, DecklinkMode.HD1080i60)
    {
        VideoFormat = DecklinkVideoFormat.YUV_8bit
    };
}

DecklinkAudioSinkSettings audioSinkSettings = null;
if (audioSinkDeviceInfo != null)
{
    audioSinkSettings = new DecklinkAudioSinkSettings(audioSinkDeviceInfo);
}

// Create the block
if (videoSinkSettings != null && audioSinkSettings != null)
{
    var decklinkVideoAudioSink = new DecklinkVideoAudioSinkBlock(videoSinkSettings, audioSinkSettings);
    
    // Connect inputs
    // videoEncoder.Output.Connect(decklinkVideoAudioSink.VideoInput);
    // audioEncoder.Output.Connect(decklinkVideoAudioSink.AudioInput);
}
```

### Block Creation and Configuration

Instantiate `DecklinkVideoAudioSinkBlock` with configured `DecklinkVideoSinkSettings` and `DecklinkAudioSinkSettings`.

```csharp
// Assuming videoSinkSettings and audioSinkSettings are configured
var videoAudioSink = new DecklinkVideoAudioSinkBlock(videoSinkSettings, audioSinkSettings);
```

### Connecting to the Pipeline

The block provides separate `VideoInput` and `AudioInput` pads:

```csharp
// Example: Connect from video and audio encoders
videoEncoder.Output.Connect(videoAudioSink.VideoInput);
audioEncoder.Output.Connect(videoAudioSink.AudioInput);
```

## Advanced Usage Examples

### Synchronized Audio/Video Capture

**Using separate source blocks:**

```csharp
// Assume videoSourceSettings and audioSourceSettings are configured for the same device/timing
var videoSource = new DecklinkVideoSourceBlock(videoSourceSettings);
var audioSource = new DecklinkAudioSourceBlock(audioSourceSettings);

// Create an MP4 encoder
var mp4Settings = new MP4SinkSettings("output.mp4");
var sink = new MP4SinkBlock(mp4Settings);

// Create video encoder
var videoEncoder = new H264EncoderBlock();

// Create audio encoder
var audioEncoder = new AACEncoderBlock();

// Connect video and audio sources
pipeline.Connect(videoSource.Output, videoEncoder.Input);
pipeline.Connect(audioSource.Output, audioEncoder.Input);

// Connect video encoder to sink
pipeline.Connect(videoEncoder.Output, sink.CreateNewInput(MediaBlockPadMediaType.Video));

// Connect audio encoder to sink
pipeline.Connect(audioEncoder.Output, sink.CreateNewInput(MediaBlockPadMediaType.Audio));

// Start the pipeline
await pipeline.StartAsync();
```

**Using `DecklinkVideoAudioSourceBlock` for simplified synchronized capture:**
If you use `DecklinkVideoAudioSourceBlock` (as configured in its dedicated section), the source setup becomes:

```csharp
// Assuming videoSourceSettings and audioSourceSettings are configured for the same device
var videoAudioSource = new DecklinkVideoAudioSourceBlock(videoSourceSettings, audioSourceSettings);

// ... (encoders and sink setup as above) ...

// Connect video and audio from the combined source
pipeline.Connect(videoAudioSource.VideoOutput, videoEncoder.Input);
pipeline.Connect(videoAudioSource.AudioOutput, audioEncoder.Input);

// ... (connect encoders to sink and start pipeline as above) ...
```

This ensures that audio and video are sourced from the DeckLink device in a synchronized manner by the SDK.

## Troubleshooting Tips

- **No Devices Found**: Ensure Blackmagic drivers/SDK are installed and up-to-date. Check if the device is recognized by Blackmagic Desktop Video Setup.
- **Format Mismatch**: Verify the device supports your selected video/audio mode, format, and connection type. For sources with `Mode = DecklinkMode.Unknown` (auto-detect), ensure a stable signal is present.
- **Performance Issues**: Check system resources (CPU, RAM, disk I/O). Consider lowering resolution/framerate if issues persist.
- **Signal Detection**: For input devices, check cable connections and ensure the source device is outputting a valid signal.
- **"Unable to build ...Block" errors**: Double-check that all settings are valid for the selected device and mode. Ensure the correct `DeviceNumber` is used if multiple DeckLink cards are present.

## Sample Applications

For complete working examples, refer to these sample applications:

- [DeckLink Capture WPF](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Blocks%20SDK/_VideoTutorials/decklink-capture-wpf): the input list, a live preview and an MP4 recording.
- [DeckLink Demo](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Blocks%20SDK/WPF/CSharp/Decklink%20Demo)

## Conclusion

The Blackmagic DeckLink blocks in the VisioForge Media Blocks SDK provide a powerful and flexible way to integrate professional video and audio hardware into your .NET applications. By leveraging the specific source and sink blocks, including the combined audio/video blocks, you can efficiently implement complex capture and playback workflows. Always refer to the specific settings classes for detailed configuration options.

## Video Transcript

### What we build

Let's capture video from a Blackmagic Design DeckLink card in a C# WPF app, preview it and record it to MP4, with the VisioForge Media Blocks SDK. Here's what we build. A WPF app that lists the inputs of the DeckLink cards in the computer. Pick one and click Start: the card detects the format of the signal by itself, the picture shows in a live preview, and the video with its embedded audio is recorded to an MP4 file. This is the finished app. A DeckLink Duo 2 receives a 1080p60 signal on its first input, and the app shows it while it records.

### Prerequisites

You need Windows 10 or 11, and Visual Studio 2022 or 2026 with the .NET desktop development workload. The project targets .NET 8 or later. Then the hardware: a Blackmagic Design DeckLink card, with the Desktop Video driver installed, and a video source connected to one of its SDI or HDMI inputs.

### Create a WPF project

In Visual Studio, create a new project. Search for WPF, and pick WPF Application for C#. Name the project DecklinkCaptureWpf, choose .NET 10, and click Create.

### Add the NuGet packages

Now add two NuGet packages. The Media Blocks SDK itself, and CrossPlatform Core, the runtime the blocks run on. It carries the DeckLink capture elements and the H.264 and AAC encoders the MP4 file needs. Or use the NuGet Package Manager: right-click the project, Manage NuGet Packages, and install VisioForge.DotNet.MediaBlocks from the Browse tab. Then install the Core package for Windows x64. The Installed tab lists both. These are the x64 packages, so set PlatformTarget to x64 in the project file.

### Build the window in XAML

The window is written in XAML. First the window itself, with two columns and a video view, and the designer draws it right away. Map the VisioForge.Core.UI.WPF namespace to a prefix, here vf. The grid has a column for the controls and one for VideoView1, the preview. The window starts disabled, until the SDK has loaded. Then the controls. A StackPanel in the left-hand column: a combo box for the DeckLink inputs, a text box for the file name, and Start and Stop. Stop starts disabled, until a recording runs. Every handler the XAML names goes into MainWindow.xaml.cs, and the next chapters write them.

### List the DeckLink inputs

MainWindow.xaml.cs starts with these usings: the SDK core, the pipeline, the DeckLink blocks and their settings, the MP4 sink, the tee and the video renderer. Two fields: the pipeline, and the array of inputs Start takes the selected one from. When the window loads, await VisioForgeX.InitSDKAsync once. Then DecklinkVideoSourceBlock.GetDevicesAsync lists the inputs. A card with several connectors, like the DeckLink Duo 2, lists each of them.

### Capture and record

Start does nothing when the list is empty, and disables the window until the pipeline has started. It creates the pipeline, and sends its errors to the title bar. The source settings are made from the selected input. No video mode is set, so the card detects the format of the signal. The audio settings take the input's PersistentID, so the audio comes from the same card as the video. DecklinkVideoAudioSourceBlock reads the video and the audio embedded in the same signal. Why DropNoSignalFrames? With no mode set, the card detects the format of the signal, and until it locks onto it, it sends small frames marked as having no signal. An MP4 file cannot change its frame size after the first frame, so those frames must not reach it. DropNoSignalFrames drops every frame marked as having no signal, before the card locks and after a signal loss, and the recording starts at the real format. A fixed mode works too, but it must match the signal exactly: 59.94 frames per second is not 60. A TeeBlock splits the video in two: one copy goes to a VideoRendererBlock on VideoView1, the preview, the other to an MP4OutputBlock. It encodes H.264 video and AAC audio with the default settings. The audio goes straight to a second input of the same MP4 output. StartAsync returns whether the pipeline started; if it did not, the pipeline is stopped and released. StopAsync awaits the pipeline's StopAsync, which finishes the MP4 file, then DisposeAsync. Stop disables the window, awaits StopAsync, and swaps the buttons back. If the window closes while it records, cancel the close, stop the pipeline so the file is complete, and close again. On that second pass the SDK is released.

### Run it

Run the app. Once the SDK has loaded, the list shows the four inputs of the DeckLink Duo 2. The first input has a 1080p60 signal. Click Start: the card detects the format, the preview runs, and the recording has started. Click Stop, and decklink.mp4 is finished. Here is the file: 1920 by 1080 at 60 frames per second, H.264 video with AAC audio, from the first frame on.

### Common mistakes

A few common mistakes. If the list is empty, the Desktop Video driver is missing. An input can be open in one app at a time, so close Media Express or any other capture app first. A black picture comes from a fixed mode that is not the signal's own, so leave the mode unset. And with no signal on the chosen input, nothing is recorded. Whatever goes wrong, the pipeline reports it in the OnError event.

### Next steps

There are also guides for playing video out through a DeckLink output, for streaming an input over SRT, RTMP or NDI, and for DeckLink capture with the Video Capture SDK. The full source is on GitHub, and the docs are at visioforge.com/help. Thanks for watching.
