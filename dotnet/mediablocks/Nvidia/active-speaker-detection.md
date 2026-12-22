---
title: "NVIDIA Active Speaker Detection: Find Who Speaks in C# .NET"
description: Find which face is speaking and match each audio track to its face on NVIDIA RTX GPUs with NvidiaActiveSpeakerDetectionBlock in Media Blocks SDK.
sidebar_label: Active Speaker Detection
tags:
  - Media Blocks SDK
  - Video Capture SDK
  - .NET
  - Windows
  - Linux
primary_api_classes:
  - NvidiaActiveSpeakerDetectionBlock
  - NvidiaActiveSpeakerDetectionSettings
  - NvidiaActiveSpeakerEventArgs
  - NvidiaActiveSpeakerFace
  - NvidiaActiveSpeakerStateEventArgs

---

# NVIDIA Active Speaker Detection

[Media Blocks SDK .NET](https://www.visioforge.com/media-blocks-sdk-net){ .md-button .md-button--primary target="_blank" }

NVIDIA Active Speaker Detection runs an AI model on an RTX GPU. It finds the faces in the video, works out which one is speaking, and matches each audio track to the face whose lips move with it. You can use it to switch a camera or a layout to whoever is talking, to label speakers in a recording, or to tie a transcript to faces. The SDK runs it through `NvidiaActiveSpeakerDetectionBlock` in Media Blocks pipelines and in `VideoCaptureCoreX`.

The block reports every frame through the `SpeakerDetected` event. It can also draw the faces on the video: a red box while no audio is bound to the face, blue once one is, and green while the face speaks.

## How it works

The detector judges a frame by the sound around it, so it answers each frame about three seconds after it got it. By default the block holds the video and the sound for that time, and each frame leaves together with its result. Playback and recordings start about three seconds late, with audio and video in sync.

The audio comes in one of two ways:

| Mode | Audio inputs | Who speaks when |
| --- | --- | --- |
| `Tracks` (default) | One per speaker, 1 to 5: separate microphones or separate tracks of a recording. | The detector finds it from each track. |
| `Mixed` | One, with every speaker in it. | Your application tells the block, for example from a [speaker diarization](../../general/ai/speaker-diarization.md) of the file. |

Each input has an audio ID. When the detector binds an input to a face, the face reports that ID, so you know whose voice belongs to which face.

## Requirements

| Item | Requirement |
| --- | --- |
| OS | Windows x64, or Linux x64 with GStreamer 1.24 or later (Ubuntu 24.04 and newer) |
| GPU | NVIDIA RTX with Tensor Cores: Turing (RTX 20) or newer |
| Driver | 570.65 or later on Windows, 570.26 or later on Linux |
| NVIDIA runtime | NVIDIA AR SDK 1.2 with the `nvaractivespeakerdetection` feature and its models |
| SDK package | `VisioForge.CrossPlatform.Core.Windows.x64` or `VisioForge.CrossPlatform.Core.Linux.x64` |
| Video | A constant frame rate from 1 to 120 fps and a size from 360x360 to 3840x2160. If the source has a variable rate or one outside that range, put a `VideoRateBlock` before the block. Scale a smaller or larger picture with a `VideoResizeBlock`. |

The SDK packages don't include the NVIDIA runtime. Install it on every machine that runs the block. On Linux the plugin also needs `libcairo2`, which desktop installations already have.

## Install the NVIDIA runtime

1. Download the NVIDIA AR SDK for Windows from NVIDIA NGC and unpack it, for example to `C:\NVIDIA\ARSDK`.
2. Create an NGC API key in your NGC account.
3. In PowerShell, install the feature. The script detects the GPU and downloads the matching models, along with the face detection feature that Active Speaker Detection needs:

```powershell
$Env:NGC_CLI_API_KEY = "<your-ngc-api-key>"
Set-ExecutionPolicy Bypass -Scope Process
cd C:\NVIDIA\ARSDK\features
.\install_feature.ps1 -features nvaractivespeakerdetection
```

4. Tell the SDK where the runtime is, in one of three ways:
    - set `SdkPath` in the settings to the SDK folder;
    - set the `NV_AR_SDK_PATH` environment variable to it;
    - install to the default folder, `%ProgramFiles%\NVIDIA Corporation\NVIDIA AR SDK`.

On Linux, unpack the NVIDIA AR SDK for Linux and install the feature with `features/install_feature.sh`. The default folder there is `/usr/local/ARSDK`. The distribution's GStreamer must also provide `libgstcuda-1.0` and the CUDA elements (`gstreamer1.0-plugins-bad` on Ubuntu).

The runtime loads once per process, from the first folder used. To use another folder, restart the application.

The NVIDIA AR SDK comes with its own NVIDIA license. Read it before you deploy, especially to servers or machines used by several people.

## Check availability

`CheckAvailability` loads the runtime, checks the GPU and driver, and loads the model once. Its status names what is missing:

| Status | Meaning |
| --- | --- |
| `Available` | The block can run with these settings. |
| `PluginNotFound` | The SDK plugin or the GStreamer CUDA plugin (nvcodec) is missing: check the `VisioForge.CrossPlatform.Core` package for your platform, and on Linux GStreamer 1.24 or later with `libgstcuda-1.0`, the `gstreamer1.0-plugins-bad` package and `libcairo2`. |
| `RuntimeNotFound` | No NVIDIA AR SDK in the given or default folder. |
| `FeatureNotInstalled` | The runtime is there, but Active Speaker Detection or the face detection it needs is not. Run `install_feature.ps1`. |
| `ModelNotFound` | The features are there, but their models are missing or were made for another GPU. Run `install_feature.ps1` again on this machine. |
| `GpuNotSupported` | No NVIDIA GPU or driver was found, or the GPU is older than Turing. |
| `DriverNotSupported` | The NVIDIA driver is too old. |
| `Error` | Another failure; `Message` has the details from NVIDIA. |

```csharp
var settings = new NvidiaActiveSpeakerDetectionSettings(new NvidiaActiveSpeakerAudioInput(0))
{
    SdkPath = @"C:\NVIDIA\ARSDK"
};

var availability = NvidiaActiveSpeakerDetectionBlock.CheckAvailability(settings);
if (!availability.IsAvailable)
{
    Console.WriteLine($"{availability.Status}: {availability.Message}");
    return;
}
```

The check takes a few seconds, most of it loading the model. Run it once at startup, not for every pipeline.

## Settings

| Property | Default | Notes |
| --- | --- | --- |
| `Mode` | `Tracks` | `Tracks` or `Mixed`, see above. |
| `Inputs` | empty | One `NvidiaActiveSpeakerAudioInput` (audio ID and an optional name) per audio input, in pad order. `Tracks`: 1 to 5 inputs with different IDs from 0 to 32767. `Mixed`: exactly one. |
| `SpeakerAudioIds` | empty | `Mixed` only: maps each speaker ID of your diarization to the audio ID its face reports. 1 to 5 speakers with different audio IDs. Activity of a speaker not in the map is ignored. |
| `VoiceActivityFilter` | `Vad` | `Tracks` only. `Vad`: voice activity detection on every track. `SilentTracks`: only silent tracks are left out. `None`: any sound counts as speech. `Mixed` needs `Vad`. |
| `Smoothing` | `Default` | Smoothing of the voice activity over time: `Off`, `Low`, `High`. `Default` is low for tracks and high for mixed audio, as in NVIDIA's sample. |
| `ShotChange` | `Auto` | `Auto` finds cuts in the video and starts tracking faces again after each. `None`: the video is one continuous shot. |
| `SyncTolerance` | null | The lowest lip and audio sync score, above 0 and below 1, for a face to count as speaking. Null keeps NVIDIA's default. |
| `MaxSyncFaces` | null | The most faces checked for lip and audio sync per frame, 1 to 255. Null keeps NVIDIA's default. |
| `HoldVideo` | `true` | `true`: frames wait for their results, see [Holding the video](#holding-the-video). |
| `DrawOverlay` | `false` | Draws the faces on the video with their track and audio IDs. Needs `HoldVideo`. |
| `SdkPath` | null | NVIDIA AR SDK folder. Null uses `NV_AR_SDK_PATH`, then the default install folder. |

`Validate()` checks the values. The block constructor calls it and throws `ArgumentOutOfRangeException` or `ArgumentException` with the name of the wrong property. The block keeps its own copy of the settings, so change them before you create the block.

## Events

`StateChanged` says when the model loads and when the first result is out. `NvidiaActiveSpeakerStateEventArgs` carries:

- `State`: `Initializing` while the model loads, `Ready` once the first result is out.
- `Lookahead` and `LookaheadFrames`: how far behind a frame its result comes, about three seconds (89 frames at 30 fps). The block measures them while it holds the video; with `HoldVideo = false` both are zero.
- `Elapsed`: how long the start took.

After a seek the block goes back to `Initializing`.

`SpeakerDetected` fires once per frame, including frames with no face. `NvidiaActiveSpeakerEventArgs` carries:

- `Timestamp`: the position of the frame in the stream.
- `Faces`: one `NvidiaActiveSpeakerFace` per face.

Each `NvidiaActiveSpeakerFace` has:

| Property | Meaning |
| --- | --- |
| `TrackId` | A number that stays with the same face from frame to frame. Numbering starts again after a seek or a restart. |
| `AudioId` | The audio ID bound to the face, or null while none is. |
| `IsSpeaking` | `true` while the face speaks in this frame. |
| `Confidence` | How sure the detector is about the face, 0 to 1. |
| `FaceBox` | The face rectangle in pixels of the frame. |

The events are raised on the pipeline's bus thread, not the UI thread. Copy what you need, pass it to the UI thread and return; don't block in the handler.

## Tracks mode

Each speaker has a microphone or a track of their own. Connect each one to the next audio input of the block. Each audio output passes its input on unchanged, held as long as the video. Connect every audio output, to a muxer, a renderer, or a `NullRendererBlock`.

```mermaid
graph LR;
    UniversalSourceBlock-->NvidiaActiveSpeakerDetectionBlock;
    Track0[UniversalSourceBlock audio 0]-->NvidiaActiveSpeakerDetectionBlock;
    Track1[UniversalSourceBlock audio 1]-->NvidiaActiveSpeakerDetectionBlock;
    NvidiaActiveSpeakerDetectionBlock-->VideoRendererBlock;
    NvidiaActiveSpeakerDetectionBlock-->AudioRendererBlock;
    NvidiaActiveSpeakerDetectionBlock-->NullRendererBlock;
```

```csharp
var pipeline = new MediaBlocksPipeline();

var video = new UniversalSourceBlock(await UniversalSourceSettings.CreateAsync(new Uri("meeting.mp4"), renderAudio: false));
var host = new UniversalSourceBlock(await UniversalSourceSettings.CreateAsync(new Uri("host.wav"), renderVideo: false));
var guest = new UniversalSourceBlock(await UniversalSourceSettings.CreateAsync(new Uri("guest.wav"), renderVideo: false));

var settings = new NvidiaActiveSpeakerDetectionSettings(
    new NvidiaActiveSpeakerAudioInput(0, "Host"),
    new NvidiaActiveSpeakerAudioInput(1, "Guest"))
{
    DrawOverlay = true
};

var detector = new NvidiaActiveSpeakerDetectionBlock(settings);
detector.SpeakerDetected += (s, e) =>
{
    foreach (var face in e.Faces.Where(f => f.IsSpeaking))
    {
        Debug.WriteLine($"{e.Timestamp}: face {face.TrackId} speaks, audio {face.AudioId}");
    }
};

pipeline.Connect(video.VideoOutput, detector.Input);
pipeline.Connect(host.AudioOutput, detector.AudioInputs[0]);
pipeline.Connect(guest.AudioOutput, detector.AudioInputs[1]);

pipeline.Connect(detector.Output, new VideoRendererBlock(pipeline, VideoView1).Input);
pipeline.Connect(detector.AudioOutputs[0], new AudioRendererBlock().Input);
pipeline.Connect(detector.AudioOutputs[1], new NullRendererBlock(MediaBlockPadMediaType.Audio).Input);

await pipeline.StartAsync();
```

To record the result, connect the video output to an encoder and a sink, for example `H264EncoderBlock` with `NVENCH264EncoderSettings` and `MP4SinkBlock`, and the audio outputs to the same sink.

## Mixed mode

One audio input carries every speaker, and your application tells the block who speaks when:

- `SetSpeakerTimeline` takes the whole timeline at once, such as a diarization of the file made beforehand;
- `AddSpeakerActivity(speakerId, start, end)` adds one interval, and `CompleteSpeakerActivity(upTo)` says that all activity up to that position is in. `TimeSpan.MaxValue` means all of it.

Times are positions in the mixed audio. A frame waits until the activity covers it, so a live pipeline has to keep calling `CompleteSpeakerActivity`. You can call these methods before the pipeline starts and from any thread. In tracks mode they throw `InvalidOperationException`.

```csharp
var settings = new NvidiaActiveSpeakerDetectionSettings(new NvidiaActiveSpeakerAudioInput(0))
{
    Mode = NvidiaActiveSpeakerDetectionMode.Mixed
};

// Speakers 0 and 1 of the diarization report audio IDs 0 and 1.
settings.SpeakerAudioIds[0] = 0;
settings.SpeakerAudioIds[1] = 1;

var detector = new NvidiaActiveSpeakerDetectionBlock(settings);
detector.SetSpeakerTimeline(segments);

pipeline.Connect(source.VideoOutput, detector.Input);
pipeline.Connect(source.AudioOutput, detector.AudioInput);
pipeline.Connect(detector.Output, videoRenderer.Input);
pipeline.Connect(detector.AudioOutput, audioRenderer.Input);
```

`segments` is a list of `SpeakerSegment`, for example the timeline a `SpeakerDiarizationBlock` returns after a first pass over the file.

## Holding the video

With `HoldVideo` (the default) frames wait about three seconds for their results. The audio outputs are held as long, so picture and sound stay in sync and each `SpeakerDetected` event comes with its frame.

With `HoldVideo = false` frames go on at once and the results follow about three seconds later. `Timestamp` still names the frame each result belongs to. Use this when you only need the events and the delay matters, for example to switch cameras in a live production that adds its own delay. The overlay needs `HoldVideo`.

#### Block info

Name: NvidiaActiveSpeakerDetectionBlock.

| Pin direction | Media type | Pins count |
| --- | :---: | :---: |
| Input video | Uncompressed video | 1 |
| Output video | Uncompressed video | 1 |
| Input audio | Uncompressed audio | 1 to 5, one per `Inputs` entry |
| Output audio | Uncompressed audio, the input passed on | One per audio input |

## VideoCaptureCoreX

`VideoCaptureCoreX` takes the block in both its video and audio chains. The capture's audio source becomes the first audio input, so set up one input in tracks mode:

```csharp
var block = new NvidiaActiveSpeakerDetectionBlock(
    new NvidiaActiveSpeakerDetectionSettings(new NvidiaActiveSpeakerAudioInput(0)) { DrawOverlay = true });
block.SpeakerDetected += (s, e) => Debug.WriteLine($"{e.Timestamp}: {e.Faces.Count(f => f.IsSpeaking)} speaking");

capture.Video_Processing_AddBlock(block);
capture.Audio_Processing_AddBlock(block);

await capture.StartAsync();
```

Add the block to both chains. If it is in only one, has more than one audio input, or the capture has no video or no audio source, `StartAsync` fails with an error that says which. `MediaPlayerCoreX` does not take the block.

## Troubleshooting

- Run `CheckAvailability` first. Its message names the folder it looked in and what is missing there.
- The pipeline fails at start with a message naming `VideoRateBlock`: the source's frame rate is variable, or constant but below 1 fps or above 120 fps. Put a `VideoRateBlock` with a rate in that range before the block.
- The pipeline fails at start with a message giving the video size: the block takes 360x360 to 3840x2160. Put a `VideoResizeBlock` before it.
- The pipeline does not start or stalls: connect every audio output of the block.
- No face gets an audio ID: the speaker's mouth has to be visible and the audio in step with the video. In tracks mode each track should carry one speaker. For tracks with background noise, try `VoiceActivityFilter.SilentTracks`.
- Mixed mode shows nothing: frames wait for the speaker activity. Call `CompleteSpeakerActivity`, or give the whole timeline with `SetSpeakerTimeline`.
- Errors while running, such as a lost GPU, reach the pipeline's `OnError` event with NVIDIA's error text.

The NVIDIA Active Speaker Detection Demo in the Media Blocks SDK WPF samples shows who speaks. It takes a camera and a microphone, or a file with one audio file per speaker, or a file with its mixed audio and a diarization.

## Platforms

Windows x64 and Linux x64 with an NVIDIA RTX GPU.
