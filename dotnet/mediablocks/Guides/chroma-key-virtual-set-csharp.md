---
title: "Guide to Chroma Key and a Virtual Set in C# and .NET"
description: Key a green or blue screen clip over a screen or video in a live C# mix, tune tolerance and noise, and build a virtual set with the Live Video Compositor.
sidebar_label: Chroma Key (Virtual Set)
tags:
  - Media Blocks SDK
  - .NET
  - Windows
  - Live Video Compositor
  - Chroma Key
  - Green Screen
  - C#
primary_api_classes:
  - LiveVideoCompositor
  - LVCVideoInput
  - ChromaKeySettingsX
  - VideoMixerStreamChromaKey
---

# Chroma Key and a Virtual Set in C# .NET

[Media Blocks SDK .NET](https://www.visioforge.com/media-blocks-sdk-net){ .md-button .md-button--primary target="_blank" }

This guide builds a virtual set on the [Live Video Compositor](../LiveVideoCompositor/index.md) (LVC): a background
- the screen or a looping video - and a green screen clip on top of it, keyed so the background shows through the
green. The key colour, its tolerance and the noise level change while the mix runs, and the key can be switched off
and on. It is what the Chroma Key filter of OBS Studio does, as a property of an input in your own C# application.

![The Chroma Key Demo: a phone on a desk whose green screen is keyed, so the video behind the clip plays inside the phone](chroma-key-virtual-set-csharp.webp)

```mermaid
graph LR;
    Background[Screen or video file]-->Mixer[LVC mixer];
    Clip[Green screen clip]-->Key[Chroma key];
    Key-->Mixer;
    Mixer-->Preview;
```

The key is applied to one input before the mixer, so the mixed program - the preview, a recording, a stream - carries
the keyed picture, and every other input stays as it is.

## Requirements

- Windows 10 or 11 and a WPF project; the demo targets `net10.0-windows`.
- NuGet packages: `VisioForge.DotNet.MediaBlocks`, `VisioForge.CrossPlatform.Core.Windows.x64` and
  `VisioForge.CrossPlatform.Libav.Windows.x64`.
- A green screen (or blue screen) clip, and a video file if the background is not the screen.

[Download the free trial](https://www.visioforge.com/media-blocks-sdk-net?from=chroma-key-guide#download)
to run the demo without a license.

## Step 1: Create the compositor and the background

A 1920x1080 compositor with a preview and the screen as the full-frame background, at the bottom (`ZOrder = 0`). The
[Live Streaming Studio](live-streaming-studio-csharp.md) guide adds cameras, recording and streaming to the same
compositor; the key below works on any of its inputs.

```csharp
var settings = new LiveVideoCompositorSettings(1920, 1080, VideoFrameRate.FPS_25)
{
    MixerType = LVCMixerType.OpenGL,
    AudioEnabled = false
};

_compositor = new LiveVideoCompositor(settings);

await _compositor.Output_AddAsync(new LVCVideoViewOutput("Preview", _compositor, VideoView1, autostart: true));

// The background: the screen, full frame, at the bottom.
var screen = new ScreenCaptureD3D11SourceSettings
{
    Rectangle = new Rect(0, 0, 1920, 1080),
    FrameRate = VideoFrameRate.FPS_25,
    CaptureCursor = false
};

var background = new LVCVideoInput("Screen", _compositor, new ScreenSourceBlock(screen),
    new VideoFrameInfoX(1920, 1080, screen.FrameRate), new Rect(0, 0, 1920, 1080), autostart: true)
{
    ZOrder = 0
};

await _compositor.Input_AddAsync(background);
await _compositor.StartAsync();
```

A looping video file makes the background the same way as the clip in step 2, without the key.

## Step 2: Add the keyed clip

Set `ChromaKey` on the input before `Input_AddAsync`. A `null` value (the default) leaves the input unkeyed; a
`ChromaKeySettingsX` keys it from its first frame. The input can be added before `StartAsync` or, as here, while the
compositor runs.

```csharp
var source = await UniversalSourceSettings.CreateAsync(clipFile, renderAudio: false);
var info = source.GetInfo().GetVideoInfo();

var clip = new LVCVideoInput("Green screen", _compositor, new UniversalSourceBlock(source), info,
    new Rect(0, 0, 1920, 1080), autostart: true)
{
    // On top of the background.
    ZOrder = 1,
    ChromaKey = new ChromaKeySettingsX(new Size(info.Width, info.Height), ChromaKeyColor.Green,
        sensitivity: 20, noiseLevel: 2)
};

// Restart from the beginning at the end of the file.
clip.Pipeline.Loop = true;

await _compositor.Input_AddAsync(clip);
```

`ChromaKey` works with every mixer type - `CPU`, `OpenGL` and `D3D11`. The two numbers are the key's main controls:

| Setting | Range | What it does |
|---------|-------|--------------|
| `Sensitivity` | 0 - 90 | The tolerance, in degrees around the key colour: higher keys more shades of green. |
| `NoiseLevel` | 0 - 64 | Removes the speckle that is left in the keyed area. |

Start from the defaults (20 and 2), raise `Sensitivity` until the whole screen is gone, and stop before the edges of
the subject start to disappear.

## Step 3: Tune the key while the mix runs

`ChromaKey` seeds the input when it is added. To change the key of a running input, get its mixer stream, change it
and push it back:

```csharp
if (_compositor.Input_VideoStream_Get(clip) is VideoMixerStreamChromaKey stream)
{
    stream.UpdateChromaKeySettings(new ChromaKeySettingsX(new Size(info.Width, info.Height), ChromaKeyColor.Green,
        sensitivity: 35, noiseLevel: 4));
    _compositor.Input_VideoStream_Update(stream);
}
```

The demo calls this on every move of its tolerance and noise sliders, so the key follows the slider without a
restart.

## Step 4: Switch the key off and on

`ChromaKeyEnabled` on the same stream turns the key off - the clip is shown as shot, green and all - and back on,
with the same settings:

```csharp
if (_compositor.Input_VideoStream_Get(clip) is VideoMixerStreamChromaKey stream)
{
    stream.ChromaKeyEnabled = false;
    _compositor.Input_VideoStream_Update(stream);
}
```

`Input_RemoveAsync(clip.ID)` takes the keyed clip out of the mix; the background stays.

## Step 5: A blue screen or a custom colour

`ChromaKeyColor.Blue` keys a blue screen. For any other backdrop colour pick `ChromaKeyColor.Custom` and set
`CustomColor`:

```csharp
using SkiaSharp;

var key = new ChromaKeySettingsX(new Size(info.Width, info.Height), ChromaKeyColor.Custom)
{
    CustomColor = SKColor.Parse("#00B140")
};
```

The demo has a colour list (Green, Blue, Custom) and a text box for the custom colour in HTML notation.

## Chroma key in the Live Video Compositor Demo

The main Live Video Compositor Demo has a **Chroma key (green)** check box beside its Add and Remove source buttons.
Check it before adding a source, and that source is keyed with the default green settings - a quick way to try a
green screen clip on top of any mix.

## Demos

- **[Chroma Key Demo](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Blocks%20SDK/WPF/CSharp/Chroma%20Key%20Demo)** (WPF) - the virtual set from this guide: the screen or a video as the background, a keyed clip, live tolerance, noise and colour.
- **[Live Video Compositor Demo](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Blocks%20SDK/WPF/CSharp/Live%20Video%20Compositor%20Demo)** (WPF) - every LVC source and output type, with the chroma key option.
- **[Live Streaming Studio Demo](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Blocks%20SDK/WPF/CSharp/Live%20Streaming%20Studio%20Demo)** (WPF) - sources, scenes, recording and streaming.

Video in the screenshot: the green screen clip
[*Mobile phone featuring a green screen surrounded by several books*](https://mixkit.co/free-stock-video/mobile-phone-featuring-a-green-screen-surrounded-by-several-books-100079/)
from Mixkit, [Mixkit Stock Video Free License](https://mixkit.co/license/#videoFree); the background
[*Big Buck Bunny*](https://peach.blender.org/) © Blender Foundation, [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/).

## FAQ

### Can I key a green screen in my own .NET application, as OBS does?

Yes. The chroma key OBS Studio adds as a filter on a source is the `ChromaKey` property of an input here: you set it
in code, tune it from your own UI, and the keyed picture reaches every output of your application.

### Can I key a camera?

Yes. `ChromaKey` is a property of `LVCVideoInput` and `LVCVideoAudioInput`, whatever block feeds them - a camera, a
capture card, an NDI or RTSP source or a file. Light the green screen evenly and the key needs a lower tolerance.

### The edges of the subject are green. What should I change?

Raise `Sensitivity` a few degrees at a time; if the subject starts to disappear, go back and raise `NoiseLevel`
instead. An unevenly lit screen keys worse than any setting can fix.

### I changed `ChromaKey` on a running input and nothing happened. Why?

`ChromaKey` seeds the input when it is added. A running input is tuned through its stream, as in step 3.

## See also

- [Live Video Compositor reference](../LiveVideoCompositor/index.md)
- [Live Streaming Studio in C#](live-streaming-studio-csharp.md)
- [Broadcast Graphics and Live Video Overlays in C#](live-video-overlays-csharp.md)
