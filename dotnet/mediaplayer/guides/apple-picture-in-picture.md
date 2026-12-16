---
title: Picture in Picture on iOS, tvOS and Mac Catalyst in C#
description: Play video in a Picture in Picture window on iPhone, iPad, Apple TV and Mac Catalyst with VideoViewSampleBuffer and Media Blocks SDK .NET.
sidebar_label: Apple Picture in Picture
order: 9
tags:
  - Media Blocks SDK
  - Media Player SDK
  - .NET
  - MediaBlocksPipeline
  - iOS
  - tvOS
  - Mac Catalyst
  - Playback
  - Picture in Picture
  - HDR
  - C#
primary_api_classes:
  - VideoViewSampleBuffer
  - VideoRendererBlock
  - MediaBlocksPipeline
  - AVPictureInPictureController

---

# Picture in Picture on iOS, tvOS and Mac Catalyst

`VideoViewSampleBuffer` is a video view for iPhone, iPad, Apple TV and Mac Catalyst apps that shows the video through `AVSampleBufferDisplayLayer`, the layer the system's Picture in Picture window takes its picture from. With it, the video a `MediaBlocksPipeline` plays keeps playing in a floating window when the user leaves the app, and the window's play, pause and skip buttons drive the pipeline.

## When to use it instead of VideoView

| | `VideoView` (Metal) | `VideoViewSampleBuffer` |
|---|---|---|
| Picture in Picture | No | Yes |
| Minimum OS | As the SDK | iOS 18, iPadOS 18, tvOS 17, Mac Catalyst 15 |
| HDR10 and HLG on an SDR display | As set by `HDRMode` | Tone-mapped by the layer |
| Subtitles | In the view | Inline only, not in the Picture in Picture window |

Use `VideoViewSampleBuffer` in a player app that should offer Picture in Picture. Keep `VideoView` everywhere else.

## Play a file with Picture in Picture

1. Turn on the **Audio, AirPlay, and Picture in Picture** background mode: add `audio` to `UIBackgroundModes` in `Info.plist`.
2. Set the audio session category to `Playback` when the app starts.
3. Put a `VideoViewSampleBuffer` in the view hierarchy and give it to a `VideoRendererBlock`.
4. Ask the view for an `AVPictureInPictureController` for the pipeline. It returns `null` where the device has no Picture in Picture.

```csharp
using AVFoundation;
using AVKit;
using VisioForge.Core.MediaBlocks;
using VisioForge.Core.MediaBlocks.AudioRendering;
using VisioForge.Core.MediaBlocks.Sources;
using VisioForge.Core.MediaBlocks.VideoRendering;
using VisioForge.Core.Types.X.Sources;
using VisioForge.Core.UI.Apple;

// Once, at start: Picture in Picture keeps playing outside the app only with this category.
AVAudioSession.SharedInstance().SetCategory(AVAudioSessionCategory.Playback);

// The view, in your view controller.
var videoView = new VideoViewSampleBuffer(View.Bounds)
{
    AutoresizingMask = UIViewAutoresizing.FlexibleWidth | UIViewAutoresizing.FlexibleHeight
};
View.AddSubview(videoView);

// The pipeline.
var pipeline = new MediaBlocksPipeline();
var source = new UniversalSourceBlock(await UniversalSourceSettings.CreateAsync(url));
var videoRenderer = new VideoRendererBlock(pipeline, videoView);
var audioRenderer = new AudioRendererBlock();
pipeline.Connect(source.VideoOutput, videoRenderer.Input);
pipeline.Connect(source.AudioOutput, audioRenderer.Input);

// The Picture in Picture controller; null when the device does not support it.
var pip = videoView.CreatePictureInPictureController(pipeline);

await pipeline.StartAsync();

// From a button: open or close the floating window.
if (pip != null)
{
    if (pip.PictureInPictureActive)
    {
        pip.StopPictureInPicture();
    }
    else
    {
        pip.StartPictureInPicture();
    }
}
```

On iPhone and iPad, `pip.CanStartPictureInPictureAutomaticallyFromInline = true` opens the window by itself when the user swipes home while the video plays.

Before you stop and dispose the pipeline, close the window with `StopPictureInPicture()`: the window plays through that pipeline. For the next pipeline in the same view, call `CreatePictureInPictureController` again: it returns the same controller, now driving that pipeline. The view owns the controller and releases it when the view is disposed, so do not dispose it yourself.

## What the Picture in Picture window does

- **Play and pause** call `ResumeAsync` and `PauseAsync` on the pipeline.
- **Skip forward and back** seek the pipeline by the system's interval, kept inside the file's duration.
- **The progress bar** follows the pipeline position. A live stream, which has no duration, shows as live.
- **Return to the app** brings the video back into the view, still playing.

## HDR

HDR10 and HLG streams reach the layer as 10-bit frames with their colour description, and the layer shows them as HDR on an HDR display, inline and in the floating window. On an SDR display the layer tone-maps them itself. For this reason `VideoRendererSettingsX.HDRMode` set to `SDR` has no effect on this view; the log records that once.

The colour range, matrix, transfer function and primaries come from the stream's negotiated caps. Caps with no colour description are read as GStreamer reads them: limited range, BT.709 above 576 lines and BT.601 up to 576. The same defaults fill any field a description leaves unknown, such as the range of an H.264 stream that names only its matrix. A stream whose colour description cannot be read or has no Core Video equivalent is not shown, and the log names its caps.

## Limitations

- **Overlays and subtitles stay in the app.** Subtitle pictures are drawn in a layer above the video, so they show inline but not in the Picture in Picture window, which takes only the video layer.
- **The view shows the frames as decoded.** Effects, rotation and flips belong in the pipeline, before the renderer, as video processing blocks.
- **macOS apps** (`net10.0-macos`) do not have this view; it is for UIKit apps, Mac Catalyst included.

## Sample

- **[MediaPlayer (iOS, tvOS, Mac Catalyst)](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Blocks%20SDK/iOS/MediaPlayer)** — plays a file with a Picture in Picture button.

---

Visit our [GitHub](https://github.com/visioforge/.Net-SDK-s-samples) page to get more code samples.
