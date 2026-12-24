---
title: Live Video Compositor for Real-Time Mixing in C# .NET
description: Mix multiple live video and audio sources in real-time using VisioForge Media Blocks SDK. Dynamic source switching for streaming and recording in C#.
sidebar_label: Live Video Compositor
tags:
  - Media Blocks SDK
  - .NET
  - Windows
  - macOS
  - Linux
  - Android
  - iOS
  - Capture
  - Streaming
primary_api_classes:
  - LiveVideoCompositor
  - LVCVideoInput
  - MediaBlock
  - LVCAudioInput
  - LVCAudioOutput

---

# Live Video Compositor

[Media Blocks SDK .NET](https://www.visioforge.com/media-blocks-sdk-net){ .md-button .md-button--primary target="_blank" }

Live Video Compositor is a part of the [VisioForge Media Blocks SDK .NET](https://www.visioforge.com/media-blocks-sdk-net) that allows you to add and remove sources and outputs in real time to a pipeline.

This allows you to create applications that simultaneously handle multiple video and audio sources.

For example, the LVC allows you to start streaming to YouTube at just the right moment while simultaneously recording video to disk.
Using the LVC, you can create an application similar to OBS Studio.
The [Live Streaming Studio in C#](../Guides/live-streaming-studio-csharp.md) guide builds one step by step: sources, live scenes, MP4 recording and YouTube and Facebook streaming.
The [Broadcast Graphics and Live Video Overlays in C#](../Guides/live-video-overlays-csharp.md) guide adds lower thirds, a ticker, a logo, a clock and animated transitions on top of the mix.
The [Chroma Key and a Virtual Set in C#](../Guides/chroma-key-virtual-set-csharp.md) guide keys a green screen clip over the screen or a video and tunes the key while the mix runs.
The [Multi-Camera Switcher in C#](../Guides/multi-camera-switcher-csharp.md) guide switches NDI, RTSP and DeckLink cameras live, with the audio following the cut, to SDI and an MP4 file at once.
The [Live Video Compositor in .NET MAUI](../Guides/live-video-compositor-maui-csharp.md) guide mixes a phone camera, a picture-in-picture clip and a logo, and records and streams the result over RTMP at once on Android and iOS.

Each source and output has its unique identifier that can be used to add and remove sources and outputs in real time.  

Each source and output has its own independent pipeline that can be started and stopped.

## Features

- Supports multiple video and audio sources
- Supports multiple video and audio outputs
- Setting the position and size of video sources
- Setting the transparency of video sources
- Setting the volume of audio sources

## LiveVideoCompositor class

The `LiveVideoCompositor` is the main class that allows the addition and removal of live sources and outputs to the pipeline. When creating it, it is necessary to specify the resolution and frame rate to use. All sources with a different frame rate will be automatically converted to the frame rate specified when creating the LVC.

`LiveVideoCompositorSettings` allows you to set the video and audio parameters. Key properties include:

- `MixerType`: Specifies the video mixer type (e.g., `LVCMixerType.OpenGL`, `LVCMixerType.D3D11` (Windows only), `LVCMixerType.Metal` (Apple: iOS, iPadOS, macOS, Mac Catalyst), or `LVCMixerType.CPU`). The default is `LVCMixerType.Metal` on iOS, iPadOS, macOS and Mac Catalyst and `LVCMixerType.OpenGL` everywhere else, tvOS included. On iOS OpenGL runs on a compatibility layer over Metal and reads every mixed frame back from the GPU, so at 720x1280 with recording and streaming it falls to 8-20 fps, while the Metal mixer keeps 30 fps. The OpenGL mixer needs a GPU with shader support: on a virtual machine with a basic display adapter or a server without a GPU, `StartAsync` returns `false` and `OnError` gives the reason; use `LVCMixerType.CPU` there. Where the Metal plugin is not in the runtime, as in the iOS Simulator, `LVCMixerType.Metal` mixes on the CPU mixer and logs a warning.
- `AudioEnabled`: A boolean indicating whether the audio stream is enabled.
- `VideoWidth`, `VideoHeight`, `VideoFrameRate`: Define the output video resolution and frame rate.
- `AudioFormat`, `AudioSampleRate`, `AudioChannels`: Define the output audio parameters.
- `AudioMixerLatency`: How long the audio mixer waits for late input before it mixes without it. Default 100 ms; `TimeSpan.Zero` waits only for the latency the inputs report. Read once, when the compositor is constructed.
- `VideoView`: An optional `IVideoView` for rendering video output directly.
- `AudioOutput`: An optional `AudioRendererBlock` for rendering audio output directly.

It is also necessary to set the maximum number of sources and outputs when designing your application, though this is not a direct parameter of `LiveVideoCompositorSettings`.

### Sample code

1. Create a new instance of the `LiveVideoCompositor` class.

```csharp
var settings = new LiveVideoCompositorSettings(1920, 1080, VideoFrameRate.FPS_25);
// Optionally, configure other settings like MixerType, AudioEnabled, etc.
// settings.MixerType = LVCMixerType.OpenGL;
// settings.AudioEnabled = true;
var compositor = new LiveVideoCompositor(settings);
```

2. Add video and audio sources and outputs (see below)
3. Start the pipeline.

```csharp
await compositor.StartAsync();
```

## LVC Video Input

The `LVCVideoInput` class is used to add video sources to the LVC pipeline. The class allows you to set the video parameters and the rectangle of the video source.

You can use any block that has a video output pad. For example, you can use `VirtualVideoSourceBlock` to create a virtual video source or `SystemVideoSourceBlock` to capture video from the webcam.

Key properties for `LVCVideoInput` include:

- `Rectangle`: Defines the position and size of the video source within the compositor's output.
- `ZOrder`: Determines the stacking order of overlapping video sources.
- `ResizePolicy`: Specifies how the video source should be resized if its aspect ratio differs from the target rectangle (`LVCResizePolicy.Stretch`, `LVCResizePolicy.Letterbox`, `LVCResizePolicy.LetterboxToFill`).
- `VideoView`: An optional `IVideoView` to preview this specific input source.

### Usage

When creating an `LVCVideoInput` object, you must specify the `MediaBlock` to be used as the video data source, along with `VideoFrameInfoX` describing the video, a `Rect` for its placement, and whether it should `autostart`. With `autostart: false`, the input waits hidden and silent until you call its `StartAsync()`, and waits again after the compositor is stopped and restarted.

### Sample code

#### Virtual video source

The sample code below shows how to create an `LVCVideoInput` object with a `VirtualVideoSourceBlock` as the video source.

```csharp
var rect = new Rect(0, 0, 640, 480);

var name = "Video source [Virtual]";
var settings = new VirtualVideoSourceSettings();
var info = new VideoFrameInfoX(settings.Width, settings.Height, settings.FrameRate);
var src = new LVCVideoInput(name, _compositor, new VirtualVideoSourceBlock(settings), info, rect, true);
// Optionally, set ZOrder or ResizePolicy
// src.ZOrder = 1;
// src.ResizePolicy = LVCResizePolicy.Letterbox;
if (await _compositor.Input_AddAsync(src))
{
    // added successfully
}
else
{
    src.Dispose();
}
```

#### Screen source

For Desktop platforms, we can capture the screen. The sample code below shows how to create an `LVCVideoInput` object with a `ScreenSourceBlock` as the video source.

```csharp
var settings = new ScreenCaptureDX9SourceSettings();
settings.CaptureCursor = true;
settings.Monitor = 0;
settings.FrameRate = new VideoFrameRate(30);
settings.Rectangle = new Rect(0, 0, 1920, 1080); // (left, top, right, bottom) — full 1920x1080

var rect = new Rect(0, 0, 640, 480);
var name = $"Screen source";
var info = new VideoFrameInfoX(settings.Rectangle.Width, settings.Rectangle.Height, settings.FrameRate);
var src = new LVCVideoInput(name, _compositor, new ScreenSourceBlock(settings), info, rect, true);
// Optionally, set ZOrder or ResizePolicy
// src.ZOrder = 0;
// src.ResizePolicy = LVCResizePolicy.Stretch;
if (await _compositor.Input_AddAsync(src))
{
    // added successfully
}
else
{ 
    src.Dispose(); 
}
```

#### System video source (webcam)

The sample code below shows how to create an `LVCVideoInput` object with a `SystemVideoSourceBlock` as the video source.

We use the `DeviceEnumerator` class to get the video source devices. The first video device will be used as the video source. The first video format of the device will be used as the video format.

```csharp
VideoCaptureDeviceSourceSettings settings = null;

var device = (await DeviceEnumerator.Shared.VideoSourcesAsync())[0];
if (device != null)
{
    var formatItem = device.VideoFormats[0];
    if (formatItem != null)
    {
        settings = new VideoCaptureDeviceSourceSettings(device)
        {
            Format = formatItem.ToFormat()
        };

        settings.Format.FrameRate = dlg.FrameRate;
    }
}

if (settings == null)
{
    MessageBox.Show(this, "Unable to configure video capture device.");
    return;
}

var name = $"Camera source [{device.Name}]";
var rect = new Rect(0, 0, 1280, 720);
var videoInfo = new VideoFrameInfoX(settings.Format.Width, settings.Format.Height, settings.Format.FrameRate);
var src = new LVCVideoInput(name, _compositor, new SystemVideoSourceBlock(settings), videoInfo, rect, true);
// Optionally, set ZOrder or ResizePolicy
// src.ZOrder = 2;
// src.ResizePolicy = LVCResizePolicy.LetterboxToFill;

if (await _compositor.Input_AddAsync(src))
{
    // added successfully
}
else
{
    src.Dispose();
}
```

### Move, resize and fade an input while live

`Rectangle`, `ZOrder` and `ResizePolicy` on `LVCVideoInput` set the input's layout for its first build only; assigning them later does not move it. From then on the layout is a `VideoMixerStream`: read it with `Input_VideoStream_Get`, change `Rectangle`, `ZOrder` or `Alpha`, and push it with `Input_VideoStream_Update`. The change applies to the running mix at once; while the compositor is stopped, the next start uses it.

```csharp
// Picture-in-picture: the screen fills the frame, the camera sits in the bottom-right corner.
var stream = _compositor.Input_VideoStream_Get(cameraInput);
if (stream != null)
{
    stream.Rectangle = new Rect(1280, 720, 1900, 1060); // left, top, right, bottom
    stream.ZOrder = 2;                                  // above the screen source
    stream.Alpha = 0.8;                                 // 0 = transparent, 1 = opaque
    _compositor.Input_VideoStream_Update(stream);
}
```

`Input_VideoStream_Get` returns `null` for an input without video and before the input's first build; until then, set the layout on the `LVCVideoInput` itself.

### Chroma key (green screen) an input

Set `ChromaKey` on an `LVCVideoInput` or `LVCVideoAudioInput` before `Input_AddAsync`: the keyed colour (green, blue or a custom one) becomes transparent, and the inputs with a lower `ZOrder` show through it. It works with every `LVCMixerType`, for an input added before `StartAsync` and for one added while the compositor runs. To tune the key live, cast the input's stream to `VideoMixerStreamChromaKey`, change its settings or `ChromaKeyEnabled`, and push it with `Input_VideoStream_Update`; the stream keeps those values across a stop and a start.

```csharp
var keyedInput = new LVCVideoInput("Green screen", _compositor, greenScreenSource, greenScreenInfo, new Rect(0, 0, 1920, 1080), autostart: true)
{
    ZOrder = 2, // above the background input
    ChromaKey = new ChromaKeySettingsX(new Size(greenScreenInfo.Width, greenScreenInfo.Height), ChromaKeyColor.Green, sensitivity: 30, noiseLevel: 3),
};
await _compositor.Input_AddAsync(keyedInput);

// Later, while live: widen the key, or switch it off with false.
if (_compositor.Input_VideoStream_Get(keyedInput) is VideoMixerStreamChromaKey keyed)
{
    keyed.ChromaKeySettings.Sensitivity = 40; // colour tolerance, 0-90 degrees
    keyed.ChromaKeyEnabled = true;            // false shows the input unkeyed
    _compositor.Input_VideoStream_Update(keyed);
}
```

## LVC Audio Input

The `LVCAudioInput` class is used to add audio sources to the LVC pipeline. The class allows you to set the audio parameters and the volume of the audio source.

You can use any block that has an audio output pad. For example, you can use the `VirtualAudioSourceBlock` to create a virtual audio source or `SystemAudioSourceBlock` to capture audio from the microphone.

### Usage

When creating an `LVCAudioInput` object, you must specify the `MediaBlock` to be used as the audio data source, along with `AudioInfoX` (which requires format, channels, and sample rate) and whether it should `autostart`.

### Sample code

#### Virtual audio source

The sample code below shows how to create an `LVCAudioInput` object with a `VirtualAudioSourceBlock` as the audio source.

```csharp
var name = "Audio source [Virtual]";
var settings = new VirtualAudioSourceSettings();
var info = new AudioInfoX(settings.Format, settings.SampleRate, settings.Channels);
var src = new LVCAudioInput(name, _compositor, new VirtualAudioSourceBlock(settings), info, true);            
if (await _compositor.Input_AddAsync(src))
{
    // added successfully
}
else
{
    src.Dispose();
}
```

#### System audio source (DirectSound in Windows)

The sample code below shows how to create an `LVCAudioInput` object with a `SystemAudioSourceBlock` as the audio source.

We use the `DeviceEnumerator` class to get the audio devices. The first audio device is used as the audio source. The first audio format of the device is used as the audio format.

```csharp
DSAudioCaptureDeviceSourceSettings settings = null;
AudioCaptureDeviceFormat deviceFormat = null;

var device = (await DeviceEnumerator.Shared.AudioSourcesAsync(AudioCaptureDeviceAPI.DirectSound))[0];
if (device != null)
{
    var formatItem = device.Formats[0];
    if (formatItem != null)
    {
        deviceFormat = formatItem.ToFormat();
        settings = new DSAudioCaptureDeviceSourceSettings(device, deviceFormat);
    }
}    

if (settings == null)
{
    MessageBox.Show(this, "Unable to configure audio capture device.");
    return;
}

var name = $"Audio source [{device.Name}]";
var info = new AudioInfoX(deviceFormat.Format, deviceFormat.SampleRate, deviceFormat.Channels);
var src = new LVCAudioInput(name, _compositor, new SystemAudioSourceBlock(settings), info, true);
if (await _compositor.Input_AddAsync(src))
{
    // added successfully
}
else
{
    src.Dispose();
}
```

### Volume and mute per input

`Input_AudioVolume_Set(input, volume)` sets one input's level in the audio mix (0.0 is silence, 1.0 the default, up to 10.0), and `Input_AudioMute_Set(input, mute)` mutes or unmutes it; a muted input keeps its volume for when it is unmuted. Both take any input with an audio leg - `LVCAudioInput` or `LVCVideoAudioInput` - before `StartAsync` or while the compositor runs, and keep the value across a stop and a start; they return `false` for an input without audio in this compositor. The value is dropped when the input is removed.

```csharp
// Audio follows video: only the camera on program is heard.
foreach (var camera in cameras)
{
    _compositor.Input_AudioMute_Set(camera, camera != programCamera);
}

// Or keep a presenter's microphone in the mix at half level.
_compositor.Input_AudioVolume_Set(microphoneInput, 0.5);
```

## LVC Video Output

The `LVCVideoOutput` class is used to add video outputs to the LVC pipeline. You can start and stop the output pipeline independently from the main pipeline.

### Usage

When creating an `LVCVideoOutput` object, you must specify the `MediaBlock` to be used as the video data output, its `name`, a reference to the `LiveVideoCompositor`, and whether it should `autostart` with the main pipeline. An optional processing `MediaBlock` can also be provided. Usually, this element is used to save the video as a file or stream it (without audio).

For video+audio outputs, use the `LVCVideoAudioOutput` class.

You can use the SuperMediaBlock to make a custom block pipeline for video output. For example, you can add a video encoder, a muxer, and a file writer to save the video to a file.

## LVC Audio Output

The `LVCAudioOutput` class is used to add audio outputs to the LVC pipeline. You can start and stop the output pipeline independently from the main pipeline.

### Usage

When creating an `LVCAudioOutput` object, you must specify the `MediaBlock` to be used as the audio data output, its `name`, a reference to the `LiveVideoCompositor`, and whether it should `autostart`.

### Sample code

#### Add an audio renderer

Add an audio renderer to the LVC pipeline. You need to create an `AudioRendererBlock` object and then create an `LVCAudioOutput` object. Finally, add the output to the compositor.

The first device is used as an audio output.

```csharp
var audioRenderer = new AudioRendererBlock((await DeviceEnumerator.Shared.AudioOutputsAsync())[0]); 
var audioRendererOutput = new LVCAudioOutput("Audio renderer", _compositor, audioRenderer, true);
await _compositor.Output_AddAsync(audioRendererOutput, true);
```

#### Add an MP3 output

Add an MP3 output to the LVC pipeline. You need to create an `MP3OutputBlock` object and then create an `LVCAudioOutput` object. Finally, add the output to the compositor.

```csharp
var mp3Output = new MP3OutputBlock(outputFile, new MP3EncoderSettings());
var output = new LVCAudioOutput(outputFile, _compositor, mp3Output, false);

if (await _compositor.Output_AddAsync(output))
{
    // added successfully
}
else
{
    output.Dispose();
}
```

## LVC Video/Audio Output

The `LVCVideoAudioOutput` class is used to add video+audio outputs to the LVC pipeline. You can start and stop the output pipeline independently from the main pipeline.

### Usage

When creating an `LVCVideoAudioOutput` object, you must specify the `MediaBlock` to be used as the video+audio data output, its `name`, a reference to the `LiveVideoCompositor`, and whether it should `autostart`. Optional processing `MediaBlock`s for video and audio can also be provided.

### Sample code

#### Add an MP4 output

```csharp
var mp4Output = new MP4OutputBlock(new MP4SinkSettings("output.mp4"), new OpenH264EncoderSettings(), new MFAACEncoderSettings());

var output = new LVCVideoAudioOutput(outputFile, _compositor, mp4Output, false); 

if (await _compositor.Output_AddAsync(output))
{
    // added successfully
}
else
{
    output.Dispose();
}
```

#### Add a WebM output

```csharp
var webmOutput = new WebMOutputBlock(new WebMSinkSettings("output.webm"), new VP8EncoderSettings(), new VorbisEncoderSettings());
var output = new LVCVideoAudioOutput(outputFile, _compositor, webmOutput, false);

if (await _compositor.Output_AddAsync(output))
{
   // added successfully
}
else
{
    output.Dispose();
}
```

#### Stream to YouTube Live while recording to MP4

Each output starts and stops on its own, so one compositor can record the whole session to disk and go live on YouTube only for the part you choose. `YouTubeOutputBlock` takes the stream key from YouTube Studio and pushes H.264 and AAC to YouTube's RTMP ingest.

```csharp
using VisioForge.Core.LiveVideoCompositorV2;
using VisioForge.Core.MediaBlocks.Sinks;
using VisioForge.Core.Types.X.AudioEncoders;
using VisioForge.Core.Types.X.Sinks;
using VisioForge.Core.Types.X.VideoEncoders;

// Recording: starts with the compositor and runs for the whole session.
var mp4Output = new MP4OutputBlock(
    new MP4SinkSettings("show.mp4"), new OpenH264EncoderSettings(), new AVENCAACEncoderSettings());
var recording = new LVCVideoAudioOutput("Recording", compositor, mp4Output, autostart: true);
await compositor.Output_AddAsync(recording);

// YouTube Live: added now, started when the show goes on air.
var youTubeOutput = new YouTubeOutputBlock(
    new YouTubeSinkSettings(streamKey), new OpenH264EncoderSettings(), new AVENCAACEncoderSettings());
var live = new LVCVideoAudioOutput("YouTube Live", compositor, youTubeOutput, autostart: false);
await compositor.Output_AddAsync(live);

await compositor.StartAsync();

// Go live.
await live.StartAsync();

// End the broadcast; the MP4 recording keeps running.
await live.StopAsync();
```

Keep the stream key out of source code: it lets anyone broadcast to your channel. Facebook Live works the same way with `FacebookLiveOutputBlock` and `FacebookLiveSinkSettings`. More on the YouTube output and its settings: [YouTube streaming](../../general/network-streaming/youtube.md).

## LVC Video View Output

The `LVCVideoViewOutput` class is used to add video view to the LVC pipeline. You can use it to display the video on the screen.

### Usage

When creating an `LVCVideoViewOutput` object, you must specify the `IVideoView` control to be used, its `name`, a reference to the `LiveVideoCompositor`, and whether it should `autostart`. An optional processing `MediaBlock` can also be provided.

### Sample code

```csharp
var name = "[VideoView] Preview";
var videoRendererOutput = new LVCVideoViewOutput(name, _compositor, VideoView1, true);
await _compositor.Output_AddAsync(videoRendererOutput);
```

VideoView1 is a `VideoView` object that is used to display the video. Each platform / UI framework has its own `VideoView` implementation.

You can add several `LVCVideoViewOutput` objects to the LVC pipeline to display the video on different displays.

## Monitoring render frame rate

When composing many inputs at once, the compositor can fall behind the configured `VideoFrameRate` if the CPU or GPU runs out of headroom. Subscribe to `OnRenderStatistics` to read the actual output frame rate and detect drops early:

```csharp
using System.Diagnostics;

compositor.OnRenderStatistics += (sender, e) =>
{
    // Fires roughly twice a second on a threadpool thread.
    Debug.WriteLine($"FPS: {e.ActualFps:F1} / configured {e.ConfiguredFps:F1}, total frames: {e.FramesDelivered}");
};
```

`RenderStatisticsEventArgs` exposes:

- `ActualFps` – measured output frame rate over the last sampling window.
- `ConfiguredFps` – the frame rate requested via `LiveVideoCompositorSettings.VideoFrameRate`.
- `FramesDelivered` – monotonic count of frames produced since the compositor started.
- `LastFrameTimestamp` – PTS of the most recent frame (`TimeSpan.Zero` if none yet).

If `ActualFps` sits noticeably below `ConfiguredFps` for several consecutive ticks, the pipeline is not keeping up — typical causes are too many inputs, oversized source resolutions, a software-only mixer on a heavily loaded CPU, or a slow downstream encoder. Switching `LVCMixerType` to `OpenGL`, `D3D11` or, on Apple platforms, `Metal`, reducing inputs, or dropping source resolution usually restores the configured rate.

Marshal to the UI thread before updating controls, since the event fires on a threadpool thread.

## V1 vs V2

The SDK ships two implementations under different namespaces:

- `VisioForge.Core.LiveVideoCompositorV2` – current, recommended.
- `VisioForge.Core.LiveVideoCompositor` – original implementation, **deprecated** and scheduled for removal in a future release.

Both namespaces expose an identically named `LiveVideoCompositor` class plus the same `LVC*` helpers. Migrating a file is usually a single-line `using` swap:

```csharp
// Before
using VisioForge.Core.LiveVideoCompositor;

// After
using VisioForge.Core.LiveVideoCompositorV2;
```

After switching the `using`, `new LiveVideoCompositor(...)` resolves to the V2 class and the obsolete warnings disappear. The `OnRenderStatistics` event is only available on V2.

### Video effects do not migrate one-to-one

Two differences survive the `using` swap, and both concern `Video_Effects_*`:

- **Scope.** V1 keeps one effects block per channel, sized by `LiveVideoCompositorSettings.VideoChannelCount`, and the `channel` argument selects among them. V2 has no `VideoChannelCount` and a single effects block on the composed output, after the mixer — so its `channel` argument never had anything to select. The overloads that take one are obsolete and forward to the channel-free methods: use `Video_Effects_AddOrUpdateAsync(effect)`, `Video_Effects_Get(name)`, `Video_Effects_RemoveAsync(...)` and `Video_Effects_Clear()`.
- **Effect type.** V1 takes `IBaseVideoEffect`, V2 takes `BaseVideoEffect`. This one is a compile error rather than a silent difference.

To process a single input instead of the whole composition — what V1's per-channel effects did — add a `VideoEffectsBlock` to that input's `ProcessingVideoBlocks`. Those blocks run between the source and the mixer:

```csharp
var input = new LVCVideoInput("camera", compositor, sourceBlock, videoInfo, rect, autostart: true);

var effects = new VideoEffectsBlock();
await effects.AddOrUpdateAsync(new GrayscaleVideoEffect("gray"));
input.ProcessingVideoBlocks.Add(effects);

await compositor.Input_AddAsync(input);
```

---

[Sample application on GitHub](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Blocks%20SDK/WPF/CSharp/Live%20Video%20Compositor%20Demo)
