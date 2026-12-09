---
title: "Live Streaming Studio in C# .NET: Mix, Record and Stream"
description: Build a live streaming studio in C# - mix camera, screen, video and logo, switch scenes live, record MP4 and stream to YouTube and Facebook at once.
sidebar_label: Live Streaming Studio
tags:
  - Media Blocks SDK
  - .NET
  - Windows
  - Streaming
  - Live Video Compositor
  - YouTube
  - Facebook Live
  - MP4
  - C#
primary_api_classes:
  - LiveVideoCompositor
  - LiveVideoCompositorSettings
  - LVCVideoInput
  - LVCVideoAudioInput
  - LVCAudioInput
  - VideoMixerStream
  - LVCVideoAudioOutput
  - MP4OutputBlock
  - YouTubeOutputBlock
  - FacebookLiveOutputBlock
---

# Live Streaming Studio in C# .NET: Mix, Record and Stream

[Media Blocks SDK .NET](https://www.visioforge.com/media-blocks-sdk-net){ .md-button .md-button--primary target="_blank" }

This guide builds a small live streaming studio on the [Live Video Compositor](../LiveVideoCompositor/index.md)
(LVC). A camera, the screen, a looping video file, a logo and a microphone are mixed into one 1920x1080 program.
Scenes - picture-in-picture, full screen, side by side and a grid - switch while you are live. The program is
previewed, recorded to MP4 and streamed to YouTube Live and Facebook Live at the same time, and each output starts
and stops on its own. If you know OBS Studio, this is the same idea as a few hundred lines of your own C# code.

![The Live Streaming Studio Demo: a code editor captured from the screen, with a video in the bottom-right corner and a logo on top, recording to MP4 and streaming to YouTube Live and Facebook Live](live-streaming-studio-csharp.webp)

```mermaid
graph LR;
    Camera-->LiveVideoCompositor;
    Screen-->LiveVideoCompositor;
    File[Looping video file]-->LiveVideoCompositor;
    Logo-->LiveVideoCompositor;
    Microphone-->LiveVideoCompositor;
    LiveVideoCompositor-->Preview;
    LiveVideoCompositor-->Speakers;
    LiveVideoCompositor-->MP4;
    LiveVideoCompositor-->YouTube[YouTube Live];
    LiveVideoCompositor-->Facebook[Facebook Live];
```

Every input and every output of the compositor runs in its own pipeline. That is what makes a studio possible:
you add a source, start a recording or go live without stopping anything that is already running.

## Requirements

- Windows 10 or 11 and a WPF project; the demo targets `net10.0-windows`.
- NuGet packages: `VisioForge.DotNet.MediaBlocks`, `VisioForge.CrossPlatform.Core.Windows.x64` and
  `VisioForge.CrossPlatform.Libav.Windows.x64`.
- A YouTube or Facebook stream key to go live. Without one, any RTMP server works for testing (see the FAQ).

[Download the free trial](https://www.visioforge.com/media-blocks-sdk-net?from=live-streaming-studio-guide#download)
to run the demo without a license.

## Step 1: Create the compositor

The compositor is configured once: the program size and frame rate, the mixer type and whether it mixes audio. The
preview and the speakers are outputs like any other and start with it.

```csharp
var settings = new LiveVideoCompositorSettings(1920, 1080, VideoFrameRate.FPS_25)
{
    MixerType = LVCMixerType.OpenGL,
    AudioEnabled = true
};

_compositor = new LiveVideoCompositor(settings);
_compositor.OnError += Compositor_OnError;
_compositor.OnAudioVUMeter += Compositor_OnAudioVUMeter;
_compositor.OnRenderStatistics += Compositor_OnRenderStatistics;

// The preview and the speakers are outputs like any other; they start with the compositor.
await _compositor.Output_AddAsync(new LVCVideoViewOutput("Preview", _compositor, VideoView1, autostart: true));
await _compositor.Output_AddAsync(new LVCAudioOutput("Speakers", _compositor, new AudioRendererBlock(), autostart: true));

await _compositor.StartAsync();
```

`VideoView1` is the `VisioForge.Core.UI.WPF.VideoView` control on the window.

| `LVCMixerType` | Use it when |
| --- | --- |
| `OpenGL` | The default: GPU mixing on Windows, macOS and Linux. |
| `D3D11` | GPU mixing through Direct3D 11, Windows only. |
| `CPU` | No GPU acceleration is available, for example in a virtual machine. |

## Step 2: Add the sources

Sources can be added before the start or while the studio is live. Each one gets a rectangle in the program frame;
the scenes in step 3 move them later.

### Camera

The first camera, in Full HD at 25 fps or more if it has that, else HD, else any format from 640x480.

```csharp
var device = (await DeviceEnumerator.Shared.VideoSourcesAsync()).FirstOrDefault();
var format = device.GetHDOrAnyVideoFormatAndFrameRate(out var frameRate);

var settings = new VideoCaptureDeviceSourceSettings(device) { Format = format.ToFormat() };
settings.Format.FrameRate = frameRate;

var info = new VideoFrameInfoX(settings.Format.Width, settings.Format.Height, frameRate);
var camera = new LVCVideoInput($"Camera [{device.DisplayName}]", _compositor,
    new SystemVideoSourceBlock(settings), info, new Rect(0, 0, 1920, 1080), autostart: true);
await _compositor.Input_AddAsync(camera);
```

A PC often lists capture cards and virtual cameras too: pick the device by its `DisplayName` when the first one is
not the camera you want.

### Screen

An area of the screen in physical pixels, captured through Direct3D 11. The area's size is the input's frame size.

```csharp
var settings = new ScreenCaptureD3D11SourceSettings
{
    Rectangle = new Rect(0, 0, 1920, 1080), // left, top, right, bottom
    FrameRate = VideoFrameRate.FPS_25,
    CaptureCursor = false
};

var info = new VideoFrameInfoX(settings.Rectangle.Width, settings.Rectangle.Height, settings.FrameRate);
var screen = new LVCVideoInput("Screen", _compositor, new ScreenSourceBlock(settings), info,
    new Rect(0, 0, 1920, 1080), autostart: true);
await _compositor.Input_AddAsync(screen);
```

### Looping video file

A file brings its video and its audio. `live: false` lets the file decode at its own pace, synchronized to the
compositor's clock, and `Loop` on the input's pipeline restarts it at the end - a background clip or a "starting
soon" loop.

```csharp
var settings = await UniversalSourceSettings.CreateAsync(fileName);
var mediaInfo = settings.GetInfo();

var file = new LVCVideoAudioInput($"File [{Path.GetFileName(fileName)}]", _compositor,
    new UniversalSourceBlock(settings), mediaInfo.GetVideoInfo(), mediaInfo.GetAudioInfo(),
    new Rect(0, 0, 1920, 1080), autostart: true, live: false);

// Restart from the beginning at the end of the file.
file.Pipeline.Loop = true;

await _compositor.Input_AddAsync(file);
```

### Logo

An image is a video input like any other. A high `ZOrder` keeps it above every scene.

```csharp
var settings = new ImageVideoSourceSettings(logoFile);
var info = new VideoFrameInfoX(settings.Width, settings.Height, settings.FrameRate);

// Top-right corner, at most 240 pixels wide.
var width = Math.Min(240, settings.Width);
var height = settings.Height * width / settings.Width;
var rect = new Rect(1920 - 40 - width, 40, 1920 - 40, 40 + height);

var logo = new LVCVideoInput("Logo", _compositor, new ImageVideoSourceBlock(settings), info, rect, autostart: true)
{
    ZOrder = 100
};
await _compositor.Input_AddAsync(logo);
```

### Microphone

WASAPI2 lists every output device as a loopback source as well; `IsLoopback` tells them apart from real inputs.

```csharp
var device = (await DeviceEnumerator.Shared.AudioSourcesAsync(AudioCaptureDeviceAPI.WASAPI2))
    .FirstOrDefault(d => !d.IsLoopback);
var format = device.Formats.First().ToFormat();

var info = new AudioInfoX(format.Format, format.SampleRate, format.Channels);
var microphone = new LVCAudioInput($"Microphone [{device.DisplayName}]", _compositor,
    new SystemAudioSourceBlock(device.CreateSourceSettings(format)), info, autostart: true);
await _compositor.Input_AddAsync(microphone);
```

`Input_AddAsync` returns `false` when an input cannot be added; dispose that input.

## Step 3: Switch scenes live

A scene is nothing but new positions, stacking and opacity for the inputs that are already running. Read an input's
layout with `Input_VideoStream_Get`, change `Rectangle`, `ZOrder` or `Alpha`, and push it back with
`Input_VideoStream_Update`. Nothing restarts, and the recording and the live streams carry on.

```csharp
private enum Scene { PictureInPicture, FullScreen, SideBySide, Grid }

// Video inputs in the order they were added; a scene places them by this order.
private readonly List<LVCInput> _videoInputs = new List<LVCInput>();

private void ApplyScene(Scene scene)
{
    for (var i = 0; i < _videoInputs.Count; i++)
    {
        var stream = _compositor.Input_VideoStream_Get(_videoInputs[i]);
        if (stream == null)
        {
            continue;
        }

        var (rect, visible) = Layout(scene, i);
        stream.Rectangle = rect;
        stream.ZOrder = (uint)i;
        stream.Alpha = visible ? 1.0 : 0.0;
        _compositor.Input_VideoStream_Update(stream);
    }
}

private static (Rect Rect, bool Visible) Layout(Scene scene, int index)
{
    const int W = 1920;
    const int H = 1080;

    switch (scene)
    {
        case Scene.FullScreen:
            return (new Rect(0, 0, W, H), index == 0);

        case Scene.PictureInPicture:
            // The first source fills the frame; the second sits in the bottom-right corner, a third of the size.
            return index == 0
                ? (new Rect(0, 0, W, H), true)
                : (new Rect(W * 2 / 3 - 40, H * 2 / 3 - 40, W - 40, H - 40), index == 1);

        case Scene.SideBySide:
            return (new Rect(index * W / 2, H / 4, (index + 1) * W / 2, H * 3 / 4), index < 2);

        default:
            // 2x2 grid.
            var column = index % 2;
            var row = index / 2 % 2;
            return (new Rect(column * W / 2, row * H / 2, (column + 1) * W / 2, (row + 1) * H / 2), index < 4);
    }
}
```

The logo is not in `_videoInputs`, so it stays where it is in every scene. An input hidden by a scene keeps running
with `Alpha` 0, so switching back to it is instant.

![The grid scene: the screen, Big Buck Bunny and Sintel in three quarters of the program, the logo on top, while the MP4 recording and both live streams keep running](live-streaming-studio-grid.webp)

`Alpha` between 0 and 1 blends an input over the ones below it. The [Live Video Compositor Demo](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Blocks%20SDK/WPF/CSharp/Live%20Video%20Compositor%20Demo)
sets the rectangle, Z-order and alpha of any source by hand:

![The Live Video Compositor Demo: a screen source with a video in the bottom-right corner at Z-order 1 and alpha 0.8, set in the Sources panel and applied with Update source](live-video-compositor-demo-pip.webp)

## Step 4: Record to MP4 and go live

An output added to a running compositor starts in its own pipeline; the other outputs are not touched. Removing it
stops it, finalizes its file or stream and disposes it. That gives every output its own Start and Stop button.

### Record the session to MP4

```csharp
var file = Path.Combine(Environment.GetFolderPath(Environment.SpecialFolder.MyVideos), "studio.mp4");
var mp4 = new LVCVideoAudioOutput("MP4", _compositor,
    new MP4OutputBlock(new MP4SinkSettings(file), new OpenH264EncoderSettings(), new AVENCAACEncoderSettings()),
    autostart: false);

if (!await _compositor.Output_AddAsync(mp4, start: true))
{
    mp4.Dispose();
}

// Later, to stop the recording and finalize the file:
await _compositor.Output_RemoveAsync(mp4.ID);
```

### Stream to YouTube Live

The stream key comes from YouTube Studio. Keep it out of your source code and out of screenshots.

```csharp
var youTube = new LVCVideoAudioOutput("YouTube Live", _compositor,
    new YouTubeOutputBlock(new YouTubeSinkSettings(streamKey), new OpenH264EncoderSettings(), new AVENCAACEncoderSettings()),
    autostart: false);

if (!await _compositor.Output_AddAsync(youTube, start: true))
{
    youTube.Dispose();
}
```

### Stream to Facebook Live

The same pattern with the Facebook output block:

```csharp
var facebook = new LVCVideoAudioOutput("Facebook Live", _compositor,
    new FacebookLiveOutputBlock(new FacebookLiveSinkSettings(streamKey), new OpenH264EncoderSettings(), new AVENCAACEncoderSettings()),
    autostart: false);
await _compositor.Output_AddAsync(facebook, start: true);
```

Both outputs and the MP4 recording run side by side; stop any one of them with `Output_RemoveAsync` and the others
continue. For other platforms use the generic [RTMP output](../../general/network-streaming/rtmp.md).

## Step 5: Show the audio level and the frame rate

`OnAudioVUMeter` reports the level of the mixed program audio, and `OnRenderStatistics` the frame rate the
compositor actually renders next to the configured one. Update the UI through the dispatcher, as below.

```csharp
private void Compositor_OnAudioVUMeter(object sender, VUMeterXEventArgs e)
{
    Dispatcher.BeginInvoke((Action)(() =>
    {
        if (e.MeterData == null || e.MeterData.ChannelsCount == 0)
        {
            return;
        }

        volumeMeterL.Amplitude = (float)e.MeterData.Peak[0];
        volumeMeterL.Update();

        if (e.MeterData.ChannelsCount > 1)
        {
            volumeMeterR.Amplitude = (float)e.MeterData.Peak[1];
            volumeMeterR.Update();
        }
    }));
}

private void Compositor_OnRenderStatistics(object sender, RenderStatisticsEventArgs e)
{
    Dispatcher.BeginInvoke((Action)(() => lbFps.Text = $"{e.ActualFps:F1} / {e.ConfiguredFps:F1}"));
}
```

An actual frame rate well below the configured one means the machine cannot keep up: use a GPU mixer, fewer
sources or a lower program resolution.

## Stop the studio

`StopAsync` stops every input and output and finalizes the MP4 file; `DisposeAsync` releases the compositor.

```csharp
await _compositor.StopAsync();
await _compositor.DisposeAsync();
```

## Demos

- **[Live Streaming Studio Demo](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Blocks%20SDK/WPF/CSharp/Live%20Streaming%20Studio%20Demo)** (WPF) - the studio from this guide: five sources, four scenes, preview, MP4, YouTube Live and Facebook Live.
- **[Live Video Compositor Demo](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Blocks%20SDK/WPF/CSharp/Live%20Video%20Compositor%20Demo)** (WPF) - every LVC source and output type, with the layout of each source set by hand.

Video in the screenshots: [*Big Buck Bunny*](https://peach.blender.org/) and [*Sintel*](https://durian.blender.org/)
© Blender Foundation, [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/).

## FAQ

### Is this an OBS Studio alternative I can build into my own app?

Yes. The compositor gives you the parts OBS is made of - sources, scenes, a mixer, recording and streaming outputs -
as a .NET API, so the studio lives inside your own application with your own UI and logic.

### How do I test streaming without going live on YouTube?

Pass a full `rtmp://` URL instead of the stream key, for example `rtmp://192.168.1.10:1935/test`, and run a local
RTMP server such as [MediaMTX](https://github.com/bluenviron/mediamtx). `YouTubeSinkSettings` and
`FacebookLiveSinkSettings` both accept a full `rtmp://` or `rtmps://` URL in place of the key.

### Does switching scenes interrupt the recording or the stream?

No. A scene only changes the layout of the running inputs through `Input_VideoStream_Update`; the outputs never
stop.

## See also

- [Live Video Compositor reference](../LiveVideoCompositor/index.md)
- [YouTube Live streaming](../../general/network-streaming/youtube.md)
- [Facebook Live streaming](../../general/network-streaming/facebook.md)
- [MP4 output](../../general/output-formats/mp4.md)
