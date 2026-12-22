---
title: PIIRedactionBlock — Blur Faces and License Plates in .NET
description: Redact PII in video on-device with PIIRedactionBlock — blur or pixelate faces, license plates, and on-screen text. GDPR/CCPA/BIPA-friendly, no cloud.
sidebar_label: PII Redaction
tags:
  - .NET
  - AI
  - ONNX
  - PII Redaction
  - Video Anonymization
  - Face Blur
  - License Plate Redaction
  - GDPR
  - Privacy
  - VideoCaptureCoreX
  - MediaPlayerCoreX
primary_api_classes:
  - PIIRedactionBlock
  - PIIRedactionSettings
  - PIIFaceRedactionSettings
  - PIIPlateRedactionSettings
  - PIITextRedactionSettings
  - PIIRedactionStyle
  - PIIRegionsRedactedEventArgs
  - PIIRegion
---

# PII Redaction — Blur Faces, License Plates, and On-Screen Text

`PIIRedactionBlock` automatically obscures personally identifiable information in a video stream: it detects
**faces** (YuNet), **vehicle license plates** (FastALPR), and **on-screen text** (PaddleOCR), then blurs,
pixelates, or fills each region in-place — before the frame reaches a renderer, an encoder, or a file. Every
model runs locally on ONNX Runtime, so there is no cloud API call, no per-frame billing, and no video ever
leaves the device. The block *removes* PII: it never identifies a person, faces are located by detection alone,
and on-screen text runs OCR internally only to confirm (and optionally filter) what to redact. Plates are read
only when you list plates to keep visible (see [Keep specific plates visible](#keep-specific-plates-visible));
otherwise they are located by detection alone and no plate text is reported. Any of the three categories can be
enabled independently, and the redaction
style, blur strength, and enabled categories can all be changed while the pipeline is running.

```mermaid
graph LR;
    Source-->PIIRedactionBlock;
    PIIRedactionBlock-->VideoRendererBlock;
    PIIRedactionBlock-. OnRegionsRedacted .->App[Your app];
```

## Usage

The block sits in the middle of a Media Blocks pipeline: it takes video from a source, redacts it, and passes
the cleaned frames on to the next block — a renderer, an encoder, or a file sink. The full example below reads
a file, blurs all three PII categories, previews the result, and reports what was covered on each frame.

```csharp
using System;
using VisioForge.Core.MediaBlocks;
using VisioForge.Core.MediaBlocks.AI;
using VisioForge.Core.MediaBlocks.Sources;
using VisioForge.Core.MediaBlocks.VideoRendering;
using VisioForge.Core.Types.X.AI;
using VisioForge.Core.Types.X.Sources;

// 1. Create the pipeline and a source. A file is used here; a webcam (SystemVideoSourceBlock) or an
//    IP camera (RTSPSourceBlock) plugs in exactly the same way — only the source block changes.
var pipeline = new MediaBlocksPipeline();

var sourceSettings = await UniversalSourceSettings.CreateAsync(
    "input.mp4", renderVideo: true, renderAudio: false);
var source = new UniversalSourceBlock(sourceSettings);

// 2. Configure which PII categories to redact and how they are obscured.
var settings = new PIIRedactionSettings
{
    Style = PIIRedactionStyle.GaussianBlur,   // GaussianBlur (default), Pixelate, or SolidFill
    BlurRadius = 20f,                         // blur strength for GaussianBlur
};

// Faces — YuNet detector (detection only, no identity recognition).
settings.Faces.ModelPath = "face_detection_yunet_2023mar.onnx";

// License plates — FastALPR YOLOv9-T detector (detection only unless LicensePlates.AllowedPlates is set).
settings.LicensePlates.ModelPath = "yolo-v9-t-640-license-plates-end2end.onnx";

// On-screen text — PaddleOCR PP-OCR (detection + recognition). Needs three files.
settings.Text.DetectionModelPath = "ch_PP-OCRv5_mobile_det.onnx";
settings.Text.RecognitionModelPath = "latin_PP-OCRv5_rec_mobile_infer.onnx";
settings.Text.CharacterDictionaryPath = "ppocrv5_latin_dict.txt";

// Turn off any category you don't need — a disabled category needs no model:
// settings.Text.Enabled = false;

var redaction = new PIIRedactionBlock(settings);

// 3. Optional: report what was covered. For a live source the event fires on a background detection thread,
//    for a file on the streaming thread, so marshal to the UI thread before touching UI and keep the handler
//    short. The category and box are reported; plate text only with an allow-list.
redaction.OnRegionsRedacted += (sender, e) =>
{
    int faces = 0, plates = 0, text = 0;
    foreach (var region in e.Regions)
    {
        switch (region.Category)
        {
            case PIICategory.Face: faces++; break;
            case PIICategory.LicensePlate: plates++; break;
            case PIICategory.Text: text++; break;
        }
    }

    Console.WriteLine($"[{e.Timestamp:hh\\:mm\\:ss}] redacted {faces} face(s), {plates} plate(s), {text} text region(s)");
};

// 4. Wire source -> redaction -> renderer and start. VideoView1 is your VideoView control (WPF/WinForms/etc.).
var videoRenderer = new VideoRendererBlock(pipeline, VideoView1);
pipeline.Connect(source.Output, redaction.Input);
pipeline.Connect(redaction.Output, videoRenderer.Input);

await pipeline.StartAsync();

// 5. When the ONNX sessions are up, confirm which hardware backend engaged.
Console.WriteLine($"PII redaction running on: {redaction.ActiveProvider}");

// ... later, on shutdown:
// await pipeline.StopAsync();
// await pipeline.DisposeAsync();
```

Key points about how the block behaves:

- **Redaction always runs**, even with no `OnRegionsRedacted` subscriber — covering the pixels *is* the block's
  output, so the event is purely for reporting/telemetry.
- **At least one category must be enabled with a valid model path**, or `Build` fails and the pipeline does not
  start. Enable only the categories you need; a disabled category loads no model and costs nothing.
- **Each `PIIRegion`** in the event carries its `Category` (`Face`, `LicensePlate`, or `Text`), the padded
  `BoundingBox` in source-frame pixels, and the detection `Score` (0..1). Recognized content is not reported,
  except plate text (`Text`) while an allow-list is set; a plate left visible has `IsRedacted = false`.
- **When detection runs depends on the source** (`DetectionMode`, `Auto` by default). For a file, each frame
  waits until detection on that frame is done and is masked from its own detections. For a camera or another
  live source, detection runs on a background worker so the stream never stalls. See
  [Files and live sources](#files-and-live-sources).
- **To redact straight to a file** instead of previewing, replace `VideoRendererBlock` with an encoder + sink
  (for example an `MP4OutputBlock`); the source → redaction → sink wiring is identical.

## Redaction categories and models

| Category | Detector | Model (license) | Notes |
| --- | --- | --- | --- |
| `Faces` | YuNet | `face_detection_yunet_2023mar.onnx` (MIT) | Detection only — no face is identified or matched. |
| `LicensePlates` | FastALPR YOLOv9-T | `yolo-v9-t-640-license-plates-end2end.onnx` (MIT); `cct_s_v1_global.onnx` (MIT) for the allow-list | Detection only, unless `AllowedPlates` lists plates to keep visible. |
| `Text` | PaddleOCR PP-OCR | detection + recognition + dictionary (Apache-2.0) | Recognition runs only to filter the detector's false positives; by default every recognized text region is redacted. |

The SDK does not ship model weights in the NuGet package — see [Getting the models](#getting-the-models).

Text redaction needs three files (detection model, recognition model, and character dictionary) whenever the
category is enabled. Recognition is required because a text *detector* alone fires on textures and edges, so
detection without recognition would redact most of a real scene; recognition confirms which boxes are actually
text. An optional `ClassificationModelPath` corrects 180°-rotated text.

## Redaction styles

`PIIRedactionSettings.Style` selects how each detected region is obscured:

| `PIIRedactionStyle` | Effect | Related setting |
| --- | --- | --- |
| `GaussianBlur` (default) | Region is replaced with a Gaussian-blurred copy of itself. | `BlurRadius` (sigma, default 20). |
| `Pixelate` | Region is replaced with a coarse mosaic. | `PixelateBlockSize` (cell size in px, default 16). |
| `SolidFill` | Region is painted over with a solid color. | `FillColor` (default black). |

`Style`, `BlurRadius`, `PixelateBlockSize`, and `FillColor` can all be changed while the pipeline runs.

## Key settings

`PIIRedactionSettings`:

| Property | Default | Description |
| --- | --- | --- |
| `Faces` / `LicensePlates` / `Text` | enabled | The three per-category sub-settings objects (see below). |
| `Style` | `GaussianBlur` | Redaction style applied to every region. |
| `BlurRadius` | `20` | Gaussian blur sigma for `GaussianBlur`. |
| `PixelateBlockSize` | `16` | Mosaic cell size, in pixels, for `Pixelate`. |
| `FillColor` | Black | Fill color for `SolidFill`. |
| `RegionPaddingPercent` | `0.15` | Expands each detected box per side (0.15 = 15%) to cover motion between detection cycles. |
| `RegionHoldTimeMs` | `700` | Keeps a region covered this long after the detector stops reporting it, so detector flicker never flashes PII through. |
| `FramesToSkip` | `0` | Frames to skip between detections for a live source (`0` submits every frame). Ignored for files, where every frame is detected. |
| `DetectionMode` | `Auto` | `EveryFrame`: every frame is masked from its own detections (files). `Background`: the stream never waits for detection (live sources). `Auto` picks from the source. See [Files and live sources](#files-and-live-sources). |
| `Provider` / `DeviceId` | `Auto` / `0` | ONNX execution provider and hardware device index. |

Each category exposes its own detector tuning.

Faces (`PIIFaceRedactionSettings`):

| Property | Default |
| --- | --- |
| `Enabled` | `true` |
| `ModelPath` | — |
| `DetectionInputSize` | `320` |
| `ConfidenceThreshold` | `0.5` |
| `NmsThreshold` | `0.3` |
| `MaxFaces` | `50` |

License plates (`PIIPlateRedactionSettings`):

| Property | Default |
| --- | --- |
| `Enabled` | `true` |
| `ModelPath` | — |
| `DetectionInputSize` | `640` |
| `ConfidenceThreshold` | `0.3` |
| `MaxDetections` | `20` |
| `AllowedPlates` | empty |
| `RecognitionModelPath` | — |
| `RecognitionConfidenceThreshold` | `0.9` |

`Text` (`PIITextRedactionSettings`): `Enabled` (`true`), `DetectionModelPath`, `RecognitionModelPath`,
`CharacterDictionaryPath`, optional `ClassificationModelPath`, `TextFilterRegex` (see below), `MaxSideLength`
(`1024`), `BoxThreshold` (`0.3`), `BoxScoreThreshold` (`0.5`), `UnclipRatio` (`1.6`).

The block also exposes read-only diagnostics after it is built: `ActiveProvider` (the execution provider that
actually engaged), `LastInferenceTimeMs` (wall-clock of the most recent detection cycle), and
`DroppedFrameCount` (frames that arrived while the detector was busy — still redacted, just not re-detected).

## Files and live sources

`DetectionMode` decides when detection runs. With `Auto` (the default), the block asks the source on the first
frame whether it is live.

| Source | Mode | What you get |
| --- | --- | --- |
| A file, or another source that is not live (HLS and DASH streams count as not live, even live ones) | `EveryFrame` | Each frame waits for its own detections before it leaves the block, so no frame goes out unmasked and masks never trail a moving face or plate. An export takes as long as detection on every frame. When detection takes longer than one frame, real-time playback of a file (`MediaPlayerCoreX`, or a renderer that syncs to the clock) drops the late video frames and stutters while the audio plays on. `FramesToSkip` is ignored, and `OnRegionsRedacted` fires on the streaming thread for every frame with regions. |
| A camera, an RTSP, SRT, UDP or NDI stream, or another live source | `Background` | Detection runs beside the stream, which never waits for it. Each frame is masked from the most recent detections, and each box is stretched in the direction the object moved between the last two detections. Until the first detection completes, the whole frame is filled with `FillColor` (during reverse playback, all the time). After a seek, the first frame waits for its own detection. A fast object can still reach past its box between detections; raise `RegionPaddingPercent` if it does. |

To override the choice, set `DetectionMode` yourself: `EveryFrame` for a live source you record and nobody
watches live, `Background` for file playback that has to stay smooth, and for HLS or DASH streams, live or not, that have
to play in real time.

To record a file in `EveryFrame` mode, keep the preview unsynced (`IsSync = false` on the renderer): a preview that
syncs to the clock reports frames as late, and the decoder drops them before they reach the recording too. In
`Background` mode it is the other way round: record a file only with a synced preview, because unsynced the video
runs far ahead of detection and the masks come from much older frames.

## Redact only specific text

By default every recognized text region is redacted. Set `Text.TextFilterRegex` to redact only the regions
whose recognized text matches a pattern — for example, blur e-mail addresses and phone numbers while leaving
signage and captions visible:

```csharp
settings.Text.TextFilterRegex =
    @"(\b[\w.%+-]+@[\w.-]+\.[A-Za-z]{2,}\b)|(\+?\d[\d\s().-]{7,}\d)";
```

Recognition still runs regardless (it is what filters non-text detections); the regex only narrows which
recognized regions are covered.

## Keep specific plates visible

Some footage contains plates that may stay visible, such as your own fleet vehicles. List them in
`LicensePlates.AllowedPlates` and point `LicensePlates.RecognitionModelPath` at the FastALPR plate-OCR model
(`cct_s_v1_global.onnx`). While the list has entries, the block reads every detected plate and leaves one
unmasked only when both conditions hold:

- its text equals a listed plate after spaces and dashes are removed, ignoring case (`"AB-123 CD"` matches a
  plate read as `AB123CD`);
- every position the model reads reaches `RecognitionConfidenceThreshold` (default `0.9`). That covers each character
  and each empty position after the text, since a doubtful empty position may be a dropped character. The check
  uses the lowest confidence, so one doubtful position keeps the plate masked.

Any other plate is masked, including a near miss one character off and a plate that could not be read. With an
empty list no plate is read and the block does no extra work. With `Text` on, on-screen text found inside a
visible plate stays visible with it and is reported with `IsRedacted = false` too.

The threshold stops most misreads, not every one: on our test clip the model once read `HW51VSU` as `MW51VSU`
with every character above 0.96. Such a misread keeps the plate masked unless it equals a listed plate exactly.

```csharp
settings.LicensePlates.ModelPath = "yolo-v9-t-640-license-plates-end2end.onnx";
settings.LicensePlates.RecognitionModelPath = "cct_s_v1_global.onnx";
settings.LicensePlates.AllowedPlates = new[] { "AB-123 CD", "XY 987 Z" };

redaction.OnRegionsRedacted += (sender, e) =>
{
    foreach (var region in e.Regions)
    {
        if (region.Category == PIICategory.LicensePlate && region.Text != null)
        {
            Console.WriteLine($"{region.Text}: {(region.IsRedacted ? "masked" : "allowed, left visible")}");
        }
    }
};
```

`OnRegionsRedacted` reports the plates read in each detection cycle: `PIIRegion.Text` holds the recognized text,
and `PIIRegion.IsRedacted` is `false` for a plate left visible. Plate text is reported only while the list has
entries.

To change the list while the pipeline runs, assign a new array; the block uses it from the next detection cycle.
If the list has entries when the block is built and `RecognitionModelPath` is empty, `Build` fails. If you start
with an empty list and fill it later, set `RecognitionModelPath` from the start: without the model no plate can
be read, and every plate stays masked.

Each visible plate adds one plate-OCR inference per detection cycle on the background worker, so watch
`LastInferenceTimeMs` when many plates are in view.

## Getting the models

The SDK does not bundle model weights. Supply your own `.onnx` files, or reuse the ones the demos download on
first run from the samples release into `%UserProfile%/VisioForge/models`:

| File | Category | License |
| --- | --- | --- |
| `face_detection_yunet_2023mar.onnx` | Faces | MIT |
| `yolo-v9-t-640-license-plates-end2end.onnx` | License plates | MIT |
| `cct_s_v1_global.onnx` | License plates (allow-list reading) | MIT |
| `ch_PP-OCRv5_mobile_det.onnx` | Text (detection) | Apache-2.0 |
| `latin_PP-OCRv5_rec_mobile_infer.onnx` | Text (recognition) | Apache-2.0 |
| `ppocrv5_latin_dict.txt` | Text (dictionary) | Apache-2.0 |

These are downloaded from the `onnx-models-v1` release on the
[samples repository](https://github.com/visioforge/.Net-SDK-s-samples/releases/tag/onnx-models-v1), except
`cct_s_v1_global.onnx` (from [fast-plate-ocr](https://github.com/ankandrew/fast-plate-ocr)), which ships next to
the PII Redaction and License Plate Recognition demos. To read the
provider that ONNX Runtime actually selected, check `redaction.ActiveProvider` after the pipeline starts.

## Use with VideoCaptureCoreX and MediaPlayerCoreX

`PIIRedactionBlock` is a video processing block, so it plugs directly into the capture and playback engines —
no manual `MediaBlocksPipeline` required. Add it before you start:

```csharp
var redaction = new PIIRedactionBlock(settings);
redaction.OnRegionsRedacted += Redaction_OnRegionsRedacted;

core.Video_Processing_AddBlock(redaction);       // VideoCaptureCoreX — before StartAsync
// player.Video_Processing_AddBlock(redaction);  // MediaPlayerCoreX — before OpenAsync/PlayAsync

await core.StartAsync();
```

With VideoCaptureCoreX this anonymizes a webcam, IP camera, or capture-card feed as it is previewed, recorded,
or streamed. See [Using AI blocks with VideoCaptureCoreX and MediaPlayerCoreX](x-engines.md) for the shared
processing-block API, insertion order, and lifecycle rules.

## Privacy and compliance

Because every detector runs locally on ONNX Runtime, video and audio frames never leave the device, which
simplifies GDPR / CCPA / BIPA reviews for camera applications. Redaction is destructive — pixels in each region
are overwritten in the frame, so there is no reversible mapping to recover the original. The
`OnRegionsRedacted` event carries categories and boxes. Recognized on-screen text is never included; plate
numbers are included only while you use an allow-list, because the block has to read them to compare.

On live pipelines, detection runs beside the stream to keep it flowing, so the masks come from detections a
few frames old. The block stretches each box along the object's motion and fills the whole frame until the first
detection completes, but a fast object can still show at the edge of its box. If the source resolution jumps
mid-stream (for example adaptive HLS/RTSP), a newly exposed area can briefly leak until the next detection cycle.
For **zero-leak** anonymization, record the live stream first and redact the file: a file runs in `EveryFrame`
mode, so every frame is detected before it is written.

## Use cases

- **Dashcam / bodycam footage** — blur bystander faces and plates before publishing or sharing an incident clip.
- **CCTV and surveillance exports** — anonymize recorded video before handing it to a third party.
- **Video conferencing and screen sharing** — pixelate on-screen text (documents, badges) in a shared feed.
- **FOIA / court / insurance disclosure** — redact identities in released video to satisfy privacy rules.
- **User-generated content** — automatically obscure faces and plates in uploaded videos.
- **Street-level mapping and analytics** — anonymize faces and plates in captured drive footage.

## Troubleshooting

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| The first frames of a live stream are a solid color | The whole frame is filled until the first detection completes | Expected on live sources; it lasts one detection cycle (`LastInferenceTimeMs`). |
| A file export or file preview runs slower than real time | In `EveryFrame` mode each frame waits for its detection | Expected. Enable only the categories you need, use a GPU `Provider`, or set `DetectionMode = Background` to trade exact masks for speed. |
| Too much of the frame is blurred (text) | Detector false positives, or every text region is being redacted | Raise `Text.BoxScoreThreshold`; set `Text.TextFilterRegex` to redact only the patterns you care about. |
| A listed plate is still masked | A character, or an empty position after the text, was read below `RecognitionConfidenceThreshold`, or one character differs from the list | Check `PIIRegion.Text` in `OnRegionsRedacted`; correct the list entry; for small or distant plates raise `DetectionInputSize`. Lower the threshold only if you accept more misreads. |
| A face or plate is missed | `ConfidenceThreshold` too high, or the object is too small for `DetectionInputSize` | Lower the category's `ConfidenceThreshold`; raise `DetectionInputSize` for small/distant objects. |
| A region flickers in and out | Detection cadence too sparse or hold time too short | Lower `FramesToSkip`; raise `RegionHoldTimeMs`; raise `RegionPaddingPercent` for fast motion. |
| Runs on CPU when a GPU is present | Requested provider unavailable in the loaded ONNX Runtime build | Check `redaction.ActiveProvider`; install the matching ONNX Runtime GPU package; set `Provider`/`DeviceId`. |
| Live video stutters | Detection too slow for the frame rate on this hardware | Raise `FramesToSkip`; watch `LastInferenceTimeMs` and `DroppedFrameCount` while tuning. |

## Frequently Asked Questions

### Does PIIRedactionBlock identify people or read license plates?

The block never runs face recognition: faces are located by detection alone. Plates are read only when
`LicensePlates.AllowedPlates` lists plates to keep visible; then each plate's text comes back in
`OnRegionsRedacted`. With the list empty, plates are located by detection alone. On-screen text is recognized
internally only to decide what to redact (and to apply `TextFilterRegex`), and that text is never emitted.

### Can I keep some license plates unmasked?

Yes. Put them in `LicensePlates.AllowedPlates` and set `LicensePlates.RecognitionModelPath`. A plate stays
visible only on an exact match (spaces, dashes and case ignored) with every character and empty position at or
above `RecognitionConfidenceThreshold`; everything doubtful is masked. See
[Keep specific plates visible](#keep-specific-plates-visible).

### Is this GDPR / CCPA / BIPA compliant?

Inference runs entirely on-device, so frames never leave the machine — which is the hard part for camera and
microphone privacy reviews. For output with no unmasked frame, redact files: each frame is detected before it
is written. On live streams the masks come from detections a few frames old. Compliance also depends on your overall data handling — review the applicable
regulations for your jurisdiction.

### Which models do I need, and where do I get them?

Faces need one YuNet model; license plates need one FastALPR model; on-screen text needs a PaddleOCR detection
model, a recognition model, and a character dictionary. Weights are not shipped in the NuGet package — see
[Getting the models](#getting-the-models).

### Can I redact only e-mail addresses and phone numbers, not all text?

Yes. Set `Text.TextFilterRegex` to a pattern; only regions whose recognized text matches are redacted, and all
other on-screen text stays visible.

### Can I turn a category on or off while the video is running?

You can toggle a category off (and back on) live **if it was enabled when the block was built** — the detector
for a category is created only when that category is enabled at build time. To add a category that was disabled
at start, rebuild the block. Style, blur radius, and fill color are all live-adjustable.

### Can I run redaction on the GPU?

Yes. Set `Provider` to `CUDA`, `DirectML`, or `CoreML` (or leave it `Auto`), with `DeviceId` for the GPU index.
If the requested provider is unavailable, ONNX Runtime falls back to CPU; check `ActiveProvider` to confirm
what engaged.

### Is the redaction reversible?

No. Redaction overwrites the pixels in each region directly in the frame, so the original content cannot be
recovered from the output.

## Demos

- **[PII Redaction Demo](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Blocks%20SDK/WPF/CSharp/PII%20Redaction%20Demo)** — WPF Media Blocks pipeline demo (webcam, file, or RTSP source), with allowed plates and MP4 recording.
- **[Player PII Redaction X](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Player%20SDK%20X/WPF/Player%20PII%20Redaction%20X%20WPF)** — MediaPlayerCoreX redaction on file playback (WPF).
- **[Capture PII Redaction X](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Video%20Capture%20SDK%20X/WPF/CSharp/Capture%20PII%20Redaction%20X%20WPF)** — VideoCaptureCoreX redaction on a live camera (WPF).
