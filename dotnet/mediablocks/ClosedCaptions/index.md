---
title: Read and Write CEA-608/708 Closed Captions in C# .NET
description: Read CEA-608/708 closed captions from H.264, H.265 and MPEG-TS video in C# and save SRT or VTT, or write captions from SCC and SRT files into video.
sidebar_label: Closed Captions
tags:
  - Media Blocks SDK
  - .NET
  - Windows
  - macOS
  - Linux
  - Android
  - iOS
primary_api_classes:
  - CCExtractorBlock
  - H264CCExtractorBlock
  - H265CCExtractorBlock
  - ClosedCaptionDecoderBlock
  - ClosedCaptionOverlayBlock
  - CCCombinerBlock
  - H264CCInserterBlock
  - H265CCInserterBlock
  - SCCSourceBlock
  - TextToCaptionBlock
  - CCConverterBlock

---

# Closed Caption Blocks

[Media Blocks SDK .NET](https://www.visioforge.com/media-blocks-sdk-net){ .md-button .md-button--primary target="_blank" }

CEA-608 and CEA-708 are the closed captions of North American TV. They travel inside the video stream, not in a subtitle track, so a player sees them only if it looks for them there. These blocks read captions from video and write new ones into it. Reading gives the text with its times and can draw the captions on the frames. Writing takes the captions from an SCC file or from the text of an SRT file.

| Block | What it does |
| --- | --- |
| `CCExtractorBlock` | Takes the captions off decoded video |
| `H264CCExtractorBlock` | Reads the captions from an encoded H.264 stream |
| `H265CCExtractorBlock` | Reads the captions from an encoded H.265 stream |
| `ClosedCaptionDecoderBlock` | Raises an event with the text of each caption and writes SRT and VTT files |
| `ClosedCaptionOverlayBlock` | Draws the captions on decoded video |
| `CCCombinerBlock` | Attaches a caption stream to the video, frame by frame |
| `H264CCInserterBlock` | Writes the attached captions into an encoded H.264 stream |
| `H265CCInserterBlock` | Writes the attached captions into an encoded H.265 stream |
| `SCCSourceBlock` | Reads the captions of a Scenarist Closed Caption (.scc) file |
| `TextToCaptionBlock` | Turns text, such as the cues of an SRT file, into CEA-608 captions |
| `CCConverterBlock` | Converts a caption stream to another CEA-608/708 format |

## What can be read

`ClosedCaptionDecoderBlock` reads the text of CEA-608 channels CC1 to CC4. Broadcasts with CEA-708 captions usually carry the CEA-608 ones too, and those are read. A stream with CEA-708 captions only gives no text. `ClosedCaptionOverlayBlock` draws both kinds, so it can still show those captions on the video.

## Save the captions of a file to SRT

If you only need the text, read the encoded stream. The video isn't decoded, and a file is processed faster than real time.

```mermaid
graph LR;
    BasicFileSourceBlock-->QTDemuxBlock;
    QTDemuxBlock-->H264CCExtractorBlock;
    H264CCExtractorBlock-->ClosedCaptionDecoderBlock;
```

```csharp
var pipeline = new MediaBlocksPipeline();

var source = new BasicFileSourceBlock("input.mp4");
var demux = new QTDemuxBlock(renderVideo: true, renderAudio: false);
var extractor = new H264CCExtractorBlock();
var decoder = new ClosedCaptionDecoderBlock(new ClosedCaptionDecoderSettings
{
    Channel = ClosedCaptionChannel.CC1,
    OutputSrtPath = "captions.srt",
    OutputVttPath = "captions.vtt"
});

decoder.OnClosedCaptionDecoded += (sender, e) =>
    Console.WriteLine($"{e.StartTime} - {e.EndTime}: {e.Text}");

pipeline.Connect(source.Output, demux.Input);
pipeline.Connect(demux.VideoOutput, extractor.Input);
pipeline.Connect(extractor.Output, decoder.Input);

await pipeline.StartAsync();
```

For H.265 use `H265CCExtractorBlock`. For an MPEG-TS file use `MPEGTSDemuxBlock` instead of `QTDemuxBlock`.

Some MOV files keep the captions in a track of their own. Create the demuxer with `renderSubtitle: true` and connect its `SubtitleOutput` straight to `ClosedCaptionDecoderBlock`.

## Show the captions during playback

`CCExtractorBlock` passes the video on through `Output` and gives the captions on `CaptionOutput`. You can leave `CaptionOutput` unconnected.

```mermaid
graph LR;
    UniversalSourceBlock-->CCExtractorBlock;
    CCExtractorBlock-- video -->ClosedCaptionOverlayBlock;
    ClosedCaptionOverlayBlock-->VideoRendererBlock;
    CCExtractorBlock-- captions -->ClosedCaptionDecoderBlock;
```

```csharp
var pipeline = new MediaBlocksPipeline();

var settings = await UniversalSourceSettings.CreateAsync("input.mp4", renderAudio: false);
var source = new UniversalSourceBlock(settings);
var extractor = new CCExtractorBlock();
var decoder = new ClosedCaptionDecoderBlock();
var overlay = new ClosedCaptionOverlayBlock();
var renderer = new VideoRendererBlock(pipeline, VideoView1);

pipeline.Connect(source.VideoOutput, extractor.Input);
pipeline.Connect(extractor.CaptionOutput, decoder.Input);
pipeline.Connect(extractor.Output, overlay.Input);
pipeline.Connect(overlay.Output, renderer.Input);

await pipeline.StartAsync();
```

`new CCExtractorBlock(removeCaptionMeta: true)` strips the captions from the video it passes on. `ClosedCaptionOverlayBlock` then has nothing to draw.

## Caption events

`OnClosedCaptionDecoded` comes when a caption leaves the screen, because its end time is known only then. On a live stream the text is therefore late by the time the caption was shown. To show captions in time with live video, use `ClosedCaptionOverlayBlock`.

Pop-on and paint-on captions come whole. Roll-up captions, usual on live TV, come line by line: each line once, and it ends where the next one starts.

A seek ends the caption that is on screen. Captions aren't read in reverse playback.

The event is raised on a streaming thread. Return quickly, and switch to the UI thread before you touch the UI.

| Property | Meaning |
| --- | --- |
| `Text` | The caption text. Lines are separated by `\n`. |
| `StartTime`, `EndTime` | When the caption was on screen, in stream time. A caption still on screen when the stream ends gets the time of the last caption data. |
| `Channel` | The channel it came from |

A stream without captions raises no events. Its SRT file is empty, and its VTT file has only the header.

## Settings

### ClosedCaptionDecoderSettings

| Property | Default | Meaning |
| --- | --- | --- |
| `Channel` | `CC1` | The CEA-608 channel to read. One block reads one channel. |
| `OutputSrtPath` | `null` | SRT file to write, or `null` for none. An existing file is overwritten at start. |
| `OutputVttPath` | `null` | WebVTT file to write, or `null` for none. An existing file is overwritten at start. |

A file keeps its captions in time order. After a seek back, a loop or a replay, every caption still raises its event, but only captions later than the last one written are added to the files. If you jump forward and then back, the part you skipped isn't saved.

To read two channels at once, connect the captions to a `TeeBlock` created with `MediaBlockPadMediaType.Subtitle` and give each channel its own decoder.

### ClosedCaptionOverlaySettings

| Property | Default | Meaning |
| --- | --- | --- |
| `Channel` | `CC1` | The CEA-608 channel to draw |
| `Service` | 0 | The CEA-708 service to draw, 1 to 31, instead of `Channel`. 1 is the main one. 0 draws `Channel`. |
| `Timeout` | `null` | How long a caption stays when no more caption data arrives, 16 seconds or more. `null` keeps it until the stream erases it. |

The settings are read when the pipeline starts. A value out of range or a file that can't be created stops the start, and `OnError` says why.

## Write captions into a video file

`CCCombinerBlock` attaches a caption stream to the video, frame by frame. `H264CCInserterBlock` or `H265CCInserterBlock` then writes the captions into the encoded stream, where players and other tools look for them. Put the combiner after the encoder: this order works with any encoder and with B-frames.

```mermaid
graph LR;
    UniversalSourceBlock-->H264EncoderBlock;
    H264EncoderBlock-->CCCombinerBlock;
    SCCSourceBlock-- captions -->CCCombinerBlock;
    CCCombinerBlock-->H264CCInserterBlock;
    H264CCInserterBlock-->MP4SinkBlock;
```

```csharp
var pipeline = new MediaBlocksPipeline();

var settings = await UniversalSourceSettings.CreateAsync("input.mp4", renderAudio: false);
var source = new UniversalSourceBlock(settings);
var encoder = new H264EncoderBlock(new OpenH264EncoderSettings());
var combiner = new CCCombinerBlock();
var captions = new SCCSourceBlock(new SCCSourceSettings("captions.scc"));
var inserter = new H264CCInserterBlock();
var sink = new MP4SinkBlock(new MP4SinkSettings("output.mp4"));

pipeline.Connect(source.VideoOutput, encoder.Input);
pipeline.Connect(encoder.Output, combiner.Input);
pipeline.Connect(captions.Output, combiner.CaptionInput);
pipeline.Connect(combiner.Output, inserter.Input);
pipeline.Connect(inserter.Output, sink.CreateNewInput(MediaBlockPadMediaType.Video));

await pipeline.StartAsync();
```

For H.265 use `HEVCEncoderBlock` and `H265CCInserterBlock`. For MPEG-TS use `MPEGTSSinkBlock` instead of `MP4SinkBlock`.

To write the text of an SRT file, read it with `SubtitleSourceBlock` and turn it into CEA-608 captions with `TextToCaptionBlock`:

```csharp
var subtitles = new SubtitleSourceBlock(new SubtitleSourceSettings("captions.srt"));
var text = new TextToCaptionBlock();

pipeline.Connect(subtitles.Output, text.Input);
pipeline.Connect(text.Output, combiner.CaptionInput);
```

### What is written

- Captions the video already carries are replaced when the video is decoded and encoded again, as in the pipeline above. The log says so once.
- GPU encoders such as NVENC, Quick Sync and Direct3D 12 write the captions the decoder found into the stream themselves, so by default the old captions stay beside the new ones. To replace them, set `CCInsertMode` to `ClosedCaptionInsertMode.Disabled` on `NVENCH264EncoderSettings`, `NVENCHEVCEncoderSettings` or `D3D12H264EncoderSettings` (`QSVH264EncSEIInsertMode.Disabled` or `QSVHEVCEncSEIInsertMode.Disabled` on the Quick Sync settings), or encode with OpenH264, as in the sample.
- An encoded video taken straight from a demuxer, written without encoding it again, keeps the captions in its bitstream. The inserter adds the new captions beside them. While the caption stream runs, every frame carries both, and the SDK and FFmpeg show the new ones; once it ends before the video does, the old captions show again. Other players may pick either. To replace them, decode the video and encode it again before the combiner.
- If `CaptionInput` is not connected, the video passes unchanged, with its own captions.
- Text goes to channel CC1, and each cue is shown whole (pop-on). A row holds 32 characters, so a longer cue is wrapped at a word into more rows.
- CEA-608 carries two characters per video frame, so a caption appears once its last characters are sent: about 0.3 s after the cue starts for a short one, about 1 s for 56 characters. It leaves the screen about as late.
- Letters that CEA-608 does not have, Cyrillic among them, are written as spaces.
- SCC captions keep the channel written in their codes. Only field 1 is written.
- Captions that come late go on the next frames. The combiner holds 30 of them, then drops the oldest.
- When a file is encoded, the video waits for caption data or for the end of the caption stream. A caption branch that never sends anything and never ends holds the video.
- Below 24 fps there are too few frames for the captions, and the longer the text, the later it comes. At 15 fps a 41-character cue appears about 3 s late and flashes for a moment; at 10 fps a cue can be lost. Use 24 fps or more before the encoder, for example with `VideoRateBlock`.

### SCC files that start at one hour

Broadcast SCC files often start at 01:00:00:00. Set `TimeOffset` to minus one hour, and the first caption lands at the start of the video:

```csharp
var captions = new SCCSourceBlock(new SCCSourceSettings("captions.scc")
{
    TimeOffset = TimeSpan.FromHours(-1)
});
```

If the first caption of a file is at one hour or later and `TimeOffset` is zero, a warning in the log names `TimeOffset`. A second warning comes when the video ends before the first caption.

| Property | Default | Meaning |
| --- | --- | --- |
| `Filename` | | The SCC file. A missing file stops the start, and `OnError` says why. |
| `TimeOffset` | `TimeSpan.Zero` | Added to every timecode of the file. Negative moves the captions earlier. |

### Combiner before the encoder

The combiner can also take raw video, before the encoder. The captions then survive only if the encoder keeps them. OpenH264 keeps them, and the inserter after it writes them. NVENC, Quick Sync and Direct3D 12 write them into the stream themselves: put no inserter after them, or every frame carries the captions twice. If your encoder drops them, use the order above.

### Convert between caption formats

`CCConverterBlock` repacks a caption stream into another format: `Cea608Raw`, `Cea608S3341A`, `Cea708CcData` or `Cea708Cdp`. It does not turn CEA-608 text into CEA-708 services. `CCCombinerBlock` converts its input itself, so you need this block only for a caption stream that goes somewhere else.

## Platforms

Reading:

| Platform | `CCExtractorBlock` | `H264CCExtractorBlock`, `H265CCExtractorBlock` | `ClosedCaptionDecoderBlock` | `ClosedCaptionOverlayBlock` |
| --- | :---: | :---: | :---: | :---: |
| Windows | Yes | Yes | Yes | Yes |
| macOS | Yes | Yes | Yes | Yes |
| iOS | Yes | Yes | Yes | Yes |
| Android | Yes | Yes | Yes | No |
| Linux (Ubuntu 24.04) | Yes | No | Yes | No |

Writing:

| Platform | `CCCombinerBlock`, `CCConverterBlock` | `H264CCInserterBlock`, `H265CCInserterBlock` | `SCCSourceBlock`, `TextToCaptionBlock` |
| --- | :---: | :---: | :---: |
| Windows | Yes | Yes | Yes |
| macOS | Yes | Yes | Yes |
| iOS | Yes | Yes | Yes |
| Android | Yes | Yes | No |
| Linux (Ubuntu 24.04) | Yes | No | No |

On Linux the blocks use the GStreamer of the distribution, so a newer one can have more of them. Call the static `IsAvailable()` of a block to check. If something is missing, `StartAsync` returns `false` and `OnError` names the missing element.

## Demo

The Closed Captions Demo in the Media Blocks SDK WPF samples plays a file, lists its captions, draws them on the video and saves an SRT file. It also writes a copy of the video with the captions of an SCC or SRT file.
