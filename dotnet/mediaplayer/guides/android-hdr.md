---
title: HDR10 and HLG Video Playback on Android in C# .NET
description: Play HDR10 and HLG video as HDR on Android phones, TVs and boxes with VisioForge Media Blocks SDK .NET, through the hardware decoder.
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

---

# HDR10 and HLG Playback on Android

On Android, a `VideoRendererBlock` on a `VideoView` shows an HDR10 or HLG stream as HDR when the display can show it: the device's hardware decoder renders straight into the view, and the display composes the picture in its HDR mode. Everything else plays as SDR, as before.

## How it works

The renderer decides when the pipeline starts. The HDR output is used when all of these hold:

- `VideoRendererSettingsX.HDRMode` is `Auto` (the default).
- The view is the native `VisioForge.Core.UI.Android.VideoView`, on Android 10 (API 29) or later.
- The stream is HDR10 (SMPTE ST 2084, PQ) or HLG (ARIB STD-B67), as its colour tags say, and the display reports that format.
- A hardware decoder of the device takes the stream (for example HEVC Main 10 or VP9 Profile 2), and the app ships the `VisioForge.CrossPlatform.Core.Android` redist of this release or later.
- The renderer's input comes straight from a `UniversalSourceBlock`, through `QueueBlock`s at most.
- Nothing needs the frames themselves: no subtitles, no rotation or flip, no custom frame rate, no `KeepLastFrame`, and a licensed SDK (the trial mark is drawn into the frames).

When one of them does not hold, the stream plays as SDR, and the log says which one. With `Letterbox` set (the default) the picture keeps its aspect ratio and moves when the view is resized or rotated; with it off, the picture fills the view.

If the hardware decoder cannot be started when playback begins, for example because another app is using all of its instances, the renderer switches to the SDR output before the first frame. The stream then plays as SDR on a software decoder, `HDRInfo.IsHDROutput` turns `false`, and the log records one warning (`OnError` delivers it when `Debug_Mode` is on).

On the HDR output no frame passes through the pipeline, so `Snapshot_Get` returns `null`; set `HDRMode` to `SDR` where snapshots are needed. `MediaPlayerCoreX` plays HDR streams as SDR: its video chain always holds effect and overlay blocks.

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

## Device requirements

A phone, tablet, Android TV box or a device driving an external HDR monitor plays HDR only when it reports both of these:

1. **The display's HDR types.** Android lists them in `Display.getHdrCapabilities()` (and, from Android 14, in `Display.Mode.getSupportedHdrTypes()`); the stream's format (HDR10 or HLG) must be among them. On a TV box or an HDMI monitor this comes from the display's EDID: the TV must advertise HDR static metadata for ST 2084 or HLG, and the box must have HDR output enabled. Check it with `adb shell dumpsys display` and look for `HdrCapabilities` with `mSupportedHdrTypes`: 2 is HDR10, 3 is HLG.
2. **A hardware decoder for the stream.** Android's `MediaCodecList` lists the decoders: an HEVC Main 10 or VP9 Profile 2 decoder from the chip vendor (not `c2.android.*` or `OMX.google.*`).

`VideoRendererBlock.HDRInfo` reports what the SDK read from the display (`DisplayFormats`), so the same check can be made from the app.

## Related resources

- [Android Video Player Guide](android-player.md) - Playback on Android with Media Player SDK .NET
- [Android Deployment Guide](../../deployment-x/Android.md) - Packages and set-up for Android
- [Changelog](../../changelog.md) - Latest updates and releases
