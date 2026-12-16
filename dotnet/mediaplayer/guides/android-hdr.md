---
title: HDR10 and HLG Video Playback on Android in C# .NET
description: Play HDR10 and HLG video as HDR on Android phones, TVs and boxes with VisioForge Media Blocks SDK .NET, and tone-map it to SDR where HDR is not shown.
sidebar_label: Android HDR Playback
order: 7
tags:
  - Media Blocks SDK
  - Media Player SDK
  - .NET
  - MediaBlocksPipeline
  - Android
  - GStreamer
  - Playback
  - HDR
  - HEVC
  - VP9
  - C#
primary_api_classes:
  - VideoRendererBlock
  - VideoRendererSettingsX
  - UniversalSourceBlock
  - VideoView
  - VideoViewXSurface

---

# HDR10 and HLG Playback on Android

On Android, a `VideoRendererBlock` on a `VideoView` shows an HDR10 or HLG stream as HDR when the display can show it: the device's hardware decoder renders straight into the view, and the display composes the picture in its HDR mode. Where HDR is not shown, the `VideoView` tone-maps the stream to SDR.

## How it works

The renderer decides when the pipeline starts. The HDR output is used when all of these hold:

- `VideoRendererSettingsX.HDRMode` is `Auto` (the default).
- The view is the native `VisioForge.Core.UI.Android.VideoView`, or `VideoViewXSurface` in a .NET MAUI app, on Android 10 (API 29) or later.
- The stream is HDR10 (SMPTE ST 2084, PQ) or HLG (ARIB STD-B67), as its colour tags say, and the display reports that format.
- A hardware decoder of the device takes the stream (for example HEVC Main 10 or VP9 Profile 2), and the app ships the `VisioForge.CrossPlatform.Core.Android` redist of this release or later.
- The renderer's input comes straight from the first video output of a `UniversalSourceBlock`, through `QueueBlock`s at most.
- No MPEG-TS program is chosen: with `UniversalSourceSettings.MPEGTSProgramNumber` set, the stream plays as SDR, because the media information describes only the first program of the file (`HDRInfo.StreamFormat` is then `None`).
- Nothing needs the frames themselves: no rotation or flip, no custom frame rate, no `KeepLastFrame`, and a paid license (a trial or community license draws the trial watermark over the picture). Subtitles do not count: they keep the HDR output.

When one of them does not hold, the stream plays as SDR (see [Tone mapping to SDR](#tone-mapping-to-sdr)), and the log says which one. With `Letterbox` set (the default) the picture keeps its aspect ratio and moves when the view is resized or rotated; with it off, the picture fills the view.

If the hardware decoder cannot be started when playback begins, for example because another app is using all of its instances, the renderer switches to the SDR output before the first frame. The stream then plays as SDR on a software decoder, `HDRInfo.IsHDROutput` turns `false`, and the log records one warning (`OnError` delivers it when `Debug_Mode` is on).

On the HDR output no frame passes through the pipeline, so `Snapshot_Get` returns `null`; set `HDRMode` to `SDR` where snapshots are needed. `MediaPlayerCoreX` plays HDR streams as SDR: its video chain always holds effect and overlay blocks.

## Tone mapping to SDR

When an HDR10 or HLG stream plays as SDR on a `VideoView` (or a `VideoViewXSurface` in a .NET MAUI app), the renderer tone-maps it on the GPU, so the picture keeps its contrast and colours instead of looking grey and washed out. That covers `HDRMode` set to `SDR`, a display that does not report the stream's format (an SDR TV box, an older phone), a hardware decoder that cannot be started, and the other reasons above. `HDRInfo.IsHDROutput` is `false`, and the log says `The HDR10 stream is tone-mapped to SDR.`

- The tone mapping follows ITU-R BT.2390, as on Apple and Windows: highlights are compressed towards the SDR reference white of 203 cd/m², and the BT.2020 colours are converted to BT.709.
- The peak brightness comes from the stream's mastering display metadata, then from its content light level (MaxCLL); a stream with neither, and every HLG stream, is taken as 1000 cd/m².
- The source must be able to tell the stream's format: the renderer's input comes from a `UniversalSourceBlock` through blocks of one video input each (queues, effects, overlays, a tee, as `MediaPlayerCoreX` builds), and no MPEG-TS program is chosen. Other chains show the stream as SDR without tone mapping.
- Only `VideoView` tone-maps. `VideoViewGL`, `VideoViewTX` and the MAUI `VideoViewX` show the HDR stream without it, and the log says so.
- The picture passes the GPU as 8-bit RGB, so a smooth gradient, such as a sky, may show faint bands.
- Low-end OpenGL ES 2.0 GPUs without high-precision fragment shaders, such as the Mali-400 and Mali-450 of many Android TV boxes, show the HDR stream without tone mapping, and the log says so: there it would slow the video to a few frames a second.
- Android 9 TV boxes with an Amlogic chip, such as the Xiaomi Mi Box S, convert the stream to SDR in their own video hardware instead, at full frame rate: with `HDRMode` set to `Auto`, the hardware decoder draws straight into the `VideoView`. The picture fills the view, so this is used only when the view's aspect ratio matches the picture's or `Letterbox` is off, and a later change of `Letterbox` or of the view's size applies from the next start; subtitles keep the GPU path. `Snapshot_Get` returns `null` there, `HDRInfo.IsHDROutput` stays `false`, and while an HDR10 stream plays the box itself dims the rest of the app's screen.
- Subtitles and the trial watermark are tone-mapped together with the picture, so grey or coloured subtitle styles and soft text edges come out brighter; white or yellow text with a black outline looks right.
- `Snapshot_Get` returns the tone-mapped frame, without the subtitles and the trial watermark, which the view draws over it. A community license keeps the trial watermark and the logo in the frame, and a rotation, flip or GL transformation keeps the subtitles and the trial watermark there. SDR streams keep their usual path.

## Subtitles over HDR

Subtitles keep the HDR output. The renderer draws them on a layer of their own above the picture, in SDR, so the text stays at normal brightness over the HDR video and moves with the picture. Embedded tracks and external files (`SubtitleExternalFile`) work in these formats: text such as SRT, ASS/SSA with its own styling, and DVD, Blu-ray (PGS) and DVB bitmaps. An embedded track that needs a parser the layer does not have, such as WebVTT in MP4, works differently: with such a track selected the video plays as SDR, tone-mapped, so the subtitles show, and the log names the reason. Switching to such a track while the video plays leaves it unshown, with a warning in the log. Teletext and closed captions are not shown on Android. `UpdateSubtitleOverlay` changes the offset, the font of plain text and the visibility while the video plays.

```csharp
var settings = await UniversalSourceSettings.CreateAsync(filename, renderAudio: false, renderSubtitle: true);
var source = new UniversalSourceBlock(settings);

var renderer = new VideoRendererBlock(pipeline, videoView) { SubtitleEnabled = true };
pipeline.Connect(source.VideoOutput, renderer.Input);
pipeline.Connect(source.SubtitleOutput, renderer.SubtitleInput);
```

## Code example

```csharp
// videoView: a VisioForge.Core.UI.Android.VideoView in the layout.
var pipeline = new MediaBlocksPipeline();

var settings = await UniversalSourceSettings.CreateAsync(filename, renderAudio: false);
var source = new UniversalSourceBlock(settings);

var renderer = new VideoRendererBlock(pipeline, videoView);
pipeline.Connect(source.VideoOutput, renderer.Input);

await pipeline.StartAsync();

// What the renderer found, and whether it chose the HDR output.
var hdr = renderer.HDRInfo;
Console.WriteLine($"Stream: {hdr.StreamFormat}, display: {hdr.DisplayFormats}, HDR output: {hdr.IsHDROutput}");
```

To keep the SDR path for every stream, set the mode before the pipeline starts:

```csharp
renderer.Settings = new VideoRendererSettingsX { HDRMode = VideoHDRMode.SDR };
```

The HDR format of a file is also in its media info: `VideoStreamInfo.HDRFormat` is `HDR10`, `HLG` or `None`.

## .NET MAUI

The MAUI `VideoViewX` renders into a TextureView on Android, and Android converts HDR in a TextureView to SDR. For HDR, put a `VideoViewXSurface` in the page instead: on Android it renders into a SurfaceView, the native `VideoView`; on iOS, Windows and Mac Catalyst it is a `VideoViewX`. `AddVisioForgeHandlers()` registers it.

```xml
<ContentPage xmlns:my="clr-namespace:VisioForge.Core.UI.MAUI;assembly=VisioForge.Core.UI.MAUI" ...>
    <my:VideoViewXSurface x:Name="videoView" />
</ContentPage>
```

```csharp
// The view the page's handler made; the same conditions as above apply.
var renderer = new VideoRendererBlock(pipeline, videoView.GetVideoView());
```

A SurfaceView is composed by the display, not drawn by the app, so on Android the video in a `VideoViewXSurface` does not follow the view's opacity, scale, rotation or translation animations and is not clipped to a rounded parent. Controls placed over it in the layout stay on top. Use `VideoViewX` where the video has to be animated or blended. A `Background` or `BackgroundColor` set on a `VideoViewXSurface` is not applied, since it would cover the video. Android destroys the view's surface when the view is hidden, its page is replaced or left, or the app goes to the background, and the pipeline drawing into it then goes to the READY state: stop playback before that, and start it again when the view is back. The view can sit in any layout, a `VerticalStackLayout` or `ScrollView` included: on an axis the layout leaves free it takes the picture's size. Start playback with `StartAsync` for that: it gives a view with no surface yet up to 2 seconds to get one, and the synchronous `Start` does not wait. A view that gets none in that time, a hidden one, plays the HDR stream as SDR, and the log says why. SDR streams play in a `VideoViewXSurface` too.

## Device requirements

A phone, tablet, Android TV box or a device driving an external HDR monitor plays HDR only when it reports both of these:

1. **The display's HDR types.** Android lists them in `Display.getHdrCapabilities()` (and, from Android 14, in `Display.Mode.getSupportedHdrTypes()`); the stream's format (HDR10 or HLG) must be among them. On a TV box or an HDMI monitor this comes from the display's EDID: the TV must advertise HDR static metadata for ST 2084 or HLG, and the box must have HDR output enabled. Check it with `adb shell dumpsys display` and look for `HdrCapabilities` with `mSupportedHdrTypes`: 2 is HDR10, 3 is HLG.
2. **A hardware decoder for the stream.** Android's `MediaCodecList` lists the decoders: an HEVC Main 10 or VP9 Profile 2 decoder from the chip vendor (not `c2.android.*` or `OMX.google.*`).

`VideoRendererBlock.HDRInfo` reports what the SDK read from the display (`DisplayFormats`), so the same check can be made from the app.

## Related resources

- [Android Video Player Guide](android-player.md) - Playback on Android with Media Player SDK .NET
- [Android Deployment Guide](../../deployment-x/Android.md) - Packages and set-up for Android
- [Changelog](../../changelog.md) - Latest updates and releases
