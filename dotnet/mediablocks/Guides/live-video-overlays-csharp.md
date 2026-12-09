---
title: "Broadcast Graphics and Live Video Overlays in C# .NET"
description: Add lower thirds, a logo, a ticker, a clock and GIF overlays to a live video mix in C#, update them on air and animate with fade, zoom, pan and squeezeback.
sidebar_label: Broadcast Graphics
tags:
  - Media Blocks SDK
  - .NET
  - Windows
  - Live Video Compositor
  - Overlay
  - Text Overlay
  - Lower Third
  - MP4
  - C#
primary_api_classes:
  - LiveVideoCompositor
  - OverlayManagerText
  - OverlayManagerRectangle
  - OverlayManagerScrollingText
  - OverlayManagerImage
  - OverlayManagerDateTime
  - OverlayManagerGIF
  - OverlayManagerZoom
  - OverlayManagerPan
  - OverlayManagerSqueezeback
  - OverlayManagerFade
---

# Broadcast Graphics and Live Video Overlays in C# .NET

[Media Blocks SDK .NET](https://www.visioforge.com/media-blocks-sdk-net){ .md-button .md-button--primary target="_blank" }

This guide puts broadcast graphics on a live mix built with the [Live Video Compositor](../LiveVideoCompositor/index.md)
(LVC): a lower third with a name and a title, a scrolling news ticker, a logo that fades in and out, a clock and an
animated GIF badge. The graphics change while you are on air, and zoom, pan, squeezeback and fade to black animate
the whole picture. It is what a vision mixer or OBS Studio adds on top of a show, done by a few lines of your own C#.

![The Broadcast Graphics Demo: a lower third, a logo, a clock, an animated LIVE badge and a red news ticker over a video](live-video-overlays-csharp.webp)

```mermaid
graph LR;
    File[Looping video file]-->Mixer[LVC mixer];
    Mixer-->Overlays[Overlay manager];
    Overlays-->Preview;
    Overlays-->MP4;
    Mixer-->Speakers;
```

The compositor draws its overlays after the mixer, on the finished program. Every video output - the preview, an
MP4 file, a YouTube or RTMP stream - therefore carries the same graphics, and you draw them only once.

## Requirements

- Windows 10 or 11 and a WPF project; the demo targets `net10.0-windows`.
- NuGet packages: `VisioForge.DotNet.MediaBlocks`, `VisioForge.CrossPlatform.Core.Windows.x64` and
  `VisioForge.CrossPlatform.Libav.Windows.x64`.
- A video file to use as the program.

[Download the free trial](https://www.visioforge.com/media-blocks-sdk-net?from=live-video-overlays-guide#download)
to run the demo without a license.

## Step 1: Create the program

A 1920x1080 compositor with a preview, the speakers and one looping video file as the whole picture. The
[Live Streaming Studio](live-streaming-studio-csharp.md) guide adds cameras, the screen and scenes to the same
compositor; the graphics below work the same way on top of any mix.

```csharp
var settings = new LiveVideoCompositorSettings(1920, 1080, VideoFrameRate.FPS_25)
{
    MixerType = LVCMixerType.OpenGL,
    AudioEnabled = true
};

_compositor = new LiveVideoCompositor(settings);

await _compositor.Output_AddAsync(new LVCVideoViewOutput("Preview", _compositor, VideoView1, autostart: true));
await _compositor.Output_AddAsync(new LVCAudioOutput("Speakers", _compositor, new AudioRendererBlock(), autostart: true));

// The program: one looping video file, full frame.
var source = await UniversalSourceSettings.CreateAsync(fileName);
var info = source.GetInfo();
var input = new LVCVideoAudioInput("File", _compositor, new UniversalSourceBlock(source), info.GetVideoInfo(), info.GetAudioInfo(),
    new Rect(0, 0, 1920, 1080), autostart: true, live: false);
input.Pipeline.Loop = true;
await _compositor.Input_AddAsync(input);

await _compositor.StartAsync();
```

Overlays are added, updated and removed with `Video_Overlay_Add`, `Video_Overlay_Update`, `Video_Overlay_Remove`
and `Video_Overlay_Clear`, before the start or at any time while the program runs. Coordinates are pixels of the
program frame.

## Step 2: Read the program clock

Every overlay has a `StartTime` and an `EndTime`, and fades and moves have their own start times. They are times on
the compositor's timeline, which `DurationAsync` returns: the time since the compositor started. Read it whenever a
graphic has to start "now".

```csharp
// The compositor's timeline. Overlay start and end times, fades and moves are set on it.
private Task<TimeSpan> NowAsync() => _compositor.DurationAsync();
```

A zero `EndTime` means "no end". An overlay is drawn from `StartTime` until `EndTime`, and the overlay manager hides
it at `EndTime` on its own.

## Step 3: Lower third

A lower third is a background bar and two lines of text. `ZIndex` keeps the text above the bar: elements with a
lower `ZIndex` are drawn first.

```csharp
_lowerThirdBar = new OverlayManagerRectangle(new SKRect(80, 840, 980, 1000))
{
    Color = new SKColor(16, 40, 90, 220),
    ZIndex = 1
};

_lowerThirdName = new OverlayManagerText(edName.Text, 110, 852)
{
    Font = new FontSettings("Segoe UI", "Bold", 48),
    Color = SKColors.White,
    ZIndex = 2
};

_lowerThirdTitle = new OverlayManagerText(edTitle.Text, 110, 924)
{
    Font = new FontSettings("Segoe UI", "Regular", 32),
    Color = new SKColor(140, 198, 63),
    ZIndex = 2
};
```

Put it on air for ten seconds. `Video_Overlay_Update` adds an element the first time and applies the changed
properties after that, so the same call shows it again later.

```csharp
var now = await NowAsync();
foreach (var element in new IOverlayManagerElement[] { _lowerThirdBar, _lowerThirdName, _lowerThirdTitle })
{
    element.StartTime = now;
    element.EndTime = now + TimeSpan.FromSeconds(10);

    // Adds the element the first time, applies the new window after that.
    _compositor.Video_Overlay_Update(element);
}
```

Change the text on air, or take the lower third off before its ten seconds are over:

```csharp
// New text on air, the time window is kept.
_lowerThirdName.Text = edName.Text;
_lowerThirdTitle.Text = edTitle.Text;
_compositor.Video_Overlay_Update(_lowerThirdName);
_compositor.Video_Overlay_Update(_lowerThirdTitle);
```

```csharp
var now = await NowAsync();
foreach (var element in new IOverlayManagerElement[] { _lowerThirdBar, _lowerThirdName, _lowerThirdTitle })
{
    element.EndTime = now;
    _compositor.Video_Overlay_Update(element);
}
```

## Step 4: News ticker

`OverlayManagerScrollingText` draws a band and scrolls its text across it; with `Infinite` the text starts again
when it has scrolled out.

```csharp
// A red band across the bottom; the text scrolls right to left and starts again at the end.
_ticker = new OverlayManagerScrollingText(edTicker.Text, 0, 1020, speed: 4)
{
    Font = new FontSettings("Segoe UI", "Bold", 32),
    Color = SKColors.White,
    BackgroundTransparent = false,
    BackgroundColor = new SKColor(204, 0, 0),
    Width = 1920,
    Height = 60,
    Infinite = true
};

_compositor.Video_Overlay_Add(_ticker);
```

The ticker renders its text once and scrolls that image. After a change of `Text`, call the ticker's own `Update`
so it renders the new text:

```csharp
_ticker.Text = edTicker.Text;
_ticker.Update();
```

Take the ticker off with `_compositor.Video_Overlay_Remove(_ticker)`.

## Step 5: Logo that fades in and out

An image overlay can fade itself: `StartFadeIn` and `StartFadeOut` take a start time on the program clock and a
duration. A PNG keeps its transparency.

```csharp
var now = await NowAsync();
if (cbLogo.IsChecked == true)
{
    if (_logo == null)
    {
        _logo = new OverlayManagerImage(Path.Combine(AssetsFolder, "logo.png"), 1540, 40);
        _compositor.Video_Overlay_Add(_logo);
    }

    // Fade in over one second, and stay.
    _logo.EndTime = TimeSpan.Zero;
    _logo.StartFadeIn(now, TimeSpan.FromSeconds(1));
}
else
{
    // Fade out over one second; the logo is not drawn after EndTime.
    _logo.StartFadeOut(now, TimeSpan.FromSeconds(1));
    _logo.EndTime = now + TimeSpan.FromSeconds(1);
}

_compositor.Video_Overlay_Update(_logo);
```

The same object fades in and out as often as you need. `StartAnimation` moves and resizes an image overlay over a
time span in the same way, for a logo that slides in.

## Step 6: Clock

`OverlayManagerDateTime` is a text overlay that shows the current time, formatted with a .NET date and time format
string and redrawn on every frame. A semi-transparent plate behind it keeps it readable over a bright picture.

```csharp
_clock = new OverlayManagerDateTime(210, 48)
{
    Format = "HH:mm:ss",
    Font = new FontSettings("Segoe UI", "Bold", 36),
    Color = SKColors.White,
    Background = new OverlayManagerBackgroundRectangle { Color = new SKColor(0, 0, 0, 150), Margin = new Rect(10, 2, 10, 2) }
};

_compositor.Video_Overlay_Add(_clock);
```

## Step 7: Animated GIF

An animated GIF plays in a loop at its own frame rate. The demo uses it for a pulsing LIVE badge.

```csharp
_live = new OverlayManagerGIF(Path.Combine(AssetsFolder, "live.gif"), new SKPoint(40, 40));
_compositor.Video_Overlay_Add(_live);
```

`Video_Overlay_Remove` also disposes an image, GIF or SVG overlay: create a new one to show it again.

## Step 8: Animate the picture

Zoom, pan and squeezeback transform the picture drawn before them, and the overlay manager draws in `ZIndex` order.
Give them a `ZIndex` below your graphics and only the video moves; with the same `ZIndex` as the graphics added
earlier, the graphics are zoomed and moved with it.

```csharp
// Zoom, pan and squeezeback transform what is drawn before them, so a ZIndex below
// the graphics moves the picture and leaves the graphics where they are.
private const int PictureZIndex = -1;
```

### Zoom

```csharp
_zoom = new OverlayManagerZoom(1.5, 1.5) { ZIndex = PictureZIndex };
_compositor.Video_Overlay_Add(_zoom);
```

Remove the zoom element to go back to the full picture.

### Pan

A pan moves from one rectangle of the picture to another over its time window, with an easing curve, and holds the
last position after that.

```csharp
// From the full frame to its centre quarter in five seconds; the last position holds after that.
var now = await NowAsync();
_pan = new OverlayManagerPan(
    0, 0, 1920, 1080,
    480, 270, 960, 540,
    now, now + TimeSpan.FromSeconds(5))
{
    Easing = OverlayManagerPanEasing.EaseInOut,
    ZIndex = PictureZIndex
};

_compositor.Video_Overlay_Add(_pan);
```

### Squeezeback

A squeezeback shrinks the live picture into a corner and shows a full-frame backdrop around it - the "up next" or
"credits" look of a TV channel. `AnimateVideo` moves the picture from its first rectangle to the target over the
given time. With `VideoOnTop = true` the picture is drawn over the backdrop; without it the backdrop is drawn over the
picture, which suits a PNG with a transparent window.

![Squeezeback in the Broadcast Graphics Demo: the video shrunk into the top-left corner over an "up next" backdrop, with the badge, clock and ticker still on top](live-video-overlays-squeezeback.webp)

```csharp
var now = await NowAsync();
_squeezeback = new OverlayManagerSqueezeback(Path.Combine(AssetsFolder, "squeezeback.png"), new Rect(0, 0, 1920, 1080))
{
    VideoOnTop = true,
    ZIndex = PictureZIndex
};

_squeezeback.AnimateVideo(new Rect(40, 40, 1320, 760), now, TimeSpan.FromSeconds(1), OverlayManagerPanEasing.EaseInOut);
_compositor.Video_Overlay_Add(_squeezeback);
```

`Rect` takes left, top, right and bottom.

### Fade to black

`OverlayManagerFade` fades the whole program, graphics included, when its `ZIndex` is above them. After a fade out
the frame stays black until a fade in.

```csharp
// A one-second fade of the whole program, graphics included; after a fade out the frame stays black.
if (_fade != null)
{
    _compositor.Video_Overlay_Remove(_fade);
}

var now = await NowAsync();
_fade = new OverlayManagerFade(type, now, now + TimeSpan.FromSeconds(1)) { ZIndex = 10 };
_compositor.Video_Overlay_Add(_fade);
```

`type` is `OverlayManagerFadeType.FadeOut` for the fade to black and `OverlayManagerFadeType.FadeIn` for the way back.

## Step 9: Record the program with its graphics

The graphics are part of the program, so a recording started at any time carries them:

```csharp
var output = new LVCVideoAudioOutput("MP4", _compositor,
    new MP4OutputBlock(new MP4SinkSettings(file), new OpenH264EncoderSettings(), new AVENCAACEncoderSettings()),
    autostart: false);
await _compositor.Output_AddAsync(output, start: true);
```

A YouTube, Facebook or RTMP output added the same way carries them too; the
[Live Streaming Studio](live-streaming-studio-csharp.md) guide shows those outputs.

## Overlays in the Live Video Compositor Demo

The main Live Video Compositor Demo has a minimal overlay row under Controls: add a text, add an image, clear them.
It is the same API on a compositor with any sources and outputs.

![The Live Video Compositor Demo with a text overlay at the bottom left and an image overlay at the top right of the program](live-video-compositor-demo-overlays.webp)

## Demos

- **[Broadcast Graphics Demo](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Blocks%20SDK/WPF/CSharp/Broadcast%20Graphics%20Demo)** (WPF) - the graphics from this guide on a looping video, with MP4 recording.
- **[Live Video Compositor Demo](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Blocks%20SDK/WPF/CSharp/Live%20Video%20Compositor%20Demo)** (WPF) - every LVC source and output type, with text and image overlays.
- **[Live Streaming Studio Demo](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Blocks%20SDK/WPF/CSharp/Live%20Streaming%20Studio%20Demo)** (WPF) - sources, scenes, recording and streaming.

Video in the screenshots: [*Sintel*](https://durian.blender.org/) © Blender Foundation,
[CC BY 3.0](https://creativecommons.org/licenses/by/3.0/).

## FAQ

### Can I add OBS-style graphics to my own .NET application?

Yes. The lower thirds, tickers, logos, clocks and transitions that OBS Studio adds through its sources and plugins
are .NET objects here: you create them in code, change them from your own UI or data, and they reach every output of
your own application without a separate window or program.

### Do the overlays appear in the recording and the stream?

Yes. The overlay manager draws on the mixed program before it is split to the outputs, so the preview, every
recording and every stream show the same graphics.

### Why do my graphics disappear when I zoom or pan?

Zoom, pan and squeezeback transform everything drawn before them. Give them a lower `ZIndex` than the graphics, as
in step 8, and only the video moves.

### I changed the ticker text and nothing happened. Why?

The scrolling text is rendered once into an image. Call `Update()` on the `OverlayManagerScrollingText` after you
change `Text`, as in step 4.

### Can I use an SVG logo?

Yes. `OverlayManagerSVG` takes an SVG file and a position and is added like any other overlay; it stays sharp at any
program resolution.

## See also

- [Live Video Compositor reference](../LiveVideoCompositor/index.md)
- [Overlay Manager block](../VideoProcessing/OverlayManagerBlock.md)
- [Live Streaming Studio in C#](live-streaming-studio-csharp.md)
- [MP4 output](../../general/output-formats/mp4.md)
