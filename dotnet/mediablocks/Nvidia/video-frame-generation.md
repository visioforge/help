---
title: NVIDIA Video Frame Generation in C# .NET Pipelines
description: Double or quadruple the frame rate of video on NVIDIA RTX GPUs with NvidiaVideoFrameGenerationBlock in Media Blocks SDK and the X engines for .NET.
sidebar_label: Video Frame Generation
tags:
  - Media Blocks SDK
  - Media Player SDK
  - Video Capture SDK
  - .NET
  - Windows
  - Linux
primary_api_classes:
  - NvidiaVideoFrameGenerationBlock
  - NvidiaVideoFrameGenerationVideoEffect
  - NvidiaVideoFrameGenerationSettings
  - NvidiaVideoFrameGenerationMultiplier

---

# NVIDIA Video Frame Generation

[Media Blocks SDK .NET](https://www.visioforge.com/media-blocks-sdk-net){ .md-button .md-button--primary target="_blank" }

NVIDIA Video Frame Generation runs an AI model on an RTX GPU that creates new frames between two frames of the source. With it, 30 fps video plays at 60 or 120 fps. The SDK runs it through `NvidiaVideoFrameGenerationBlock` in Media Blocks pipelines and through `NvidiaVideoFrameGenerationVideoEffect` in `MediaPlayerCoreX` and `VideoCaptureCoreX`.

Every source frame goes out unchanged, at its own timestamp. The generated frames sit at even steps between two source frames, so the video lasts as long as before and stays in sync with the audio. With a variable frame rate each generated frame splits its own interval. The frame size and format don't change; 8-bit and 10-bit video are both supported, and frames stay in GPU memory from upload to download.

## How frames are timed

With a multiplier of M, each source interval from frame A to frame B gets M-1 new frames at A + (B-A)·k/M. The original frame A goes out first, with duration (B-A)/M. The last frame of the stream keeps its own duration.

The effect has to see frame B before it can write the frames between A and B, so the output is one source frame behind the input. Pipeline latency grows by one source frame duration.

No frames are generated across:

- the end of the stream, a seek, a flush or a new segment;
- a change of caps;
- a gap event, or a buffer marked as a discontinuity;
- a timestamp that goes backwards;
- an interval longer than four source frames, or longer than one second when the source has no frame rate.

In these cases the frame before the break goes out alone, with its own duration, and generation starts again from the next pair.

## Requirements

| Item | Requirement |
| --- | --- |
| OS | Windows x64, or Linux x64 with GStreamer 1.24 or later (Ubuntu 24.04 and newer) |
| GPU | NVIDIA RTX with Tensor Cores: Ada (RTX 40) or newer |
| Driver | 570.65 or later |
| NVIDIA runtime | NVIDIA Video Effects (VFX) SDK 1.3 with the `nvvfxvideoframegeneration` feature and its models |
| SDK package | `VisioForge.CrossPlatform.Core.Windows.x64` or `VisioForge.CrossPlatform.Core.Linux.x64` |

The SDK packages don't include the NVIDIA runtime. Install it on every machine that runs the effect. On Linux the distribution's GStreamer must also provide `libgstcuda-1.0` and the CUDA elements (`gstreamer1.0-plugins-bad` on Ubuntu).

## Install the NVIDIA runtime

On Windows:

1. Download the NVIDIA VFX SDK for Windows from NVIDIA NGC and unpack it, for example to `C:\NVIDIA\VideoFX`.
2. Create an NGC API key in your NGC account.
3. In PowerShell, install the feature. The script detects the GPU and downloads the matching models:

```powershell
$Env:NGC_CLI_API_KEY = "<your-ngc-api-key>"
Set-ExecutionPolicy Bypass -Scope Process
cd C:\NVIDIA\VideoFX\features
.\install_feature.ps1 -features nvvfxvideoframegeneration
```

On Linux, install the NVIDIA VFX SDK for Linux as described in NVIDIA's [Get Started on Linux](https://docs.nvidia.com/maxine/vfx/LinuxVFXSDK/GetStartedonLinux.html) guide, then install the `nvvfxvideoframegeneration` feature with `features/install_feature.sh`.

Then tell the SDK where the runtime is, in one of three ways:

- set `SdkPath` in the settings to the SDK folder;
- set the `NV_VIDEO_EFFECTS_PATH` environment variable to it;
- install to the default folder: `%ProgramFiles%\NVIDIA Corporation\NVIDIA Video Effects` on Windows, `/usr/local/VideoFX` on Linux.

The runtime loads once per process, from the first folder used. To use another folder, restart the application.

The NVIDIA VFX SDK comes with its own NVIDIA license. Read it before you deploy, especially to servers or machines used by several people.

## Check availability

`CheckAvailability` loads the runtime, checks the GPU and driver, and generates one test frame. Its status names what is missing:

| Status | Meaning |
| --- | --- |
| `Available` | The effect can run with these settings. |
| `PluginNotFound` | The SDK plugin is missing: check the `VisioForge.CrossPlatform.Core` package for your platform, and on Linux GStreamer 1.24 with `libgstcuda-1.0`. |
| `RuntimeNotFound` | No NVIDIA VFX runtime in the given or default folder. |
| `FeatureNotInstalled` | The runtime is there, but the Video Frame Generation feature or its models are not. Install the feature. |
| `GpuNotSupported` | The GPU is older than Ada (RTX 40). |
| `DriverNotSupported` | The NVIDIA driver is too old. |
| `Error` | Another failure; `Message` has the details from NVIDIA. |

```csharp
var settings = new NvidiaVideoFrameGenerationSettings(NvidiaVideoFrameGenerationMultiplier.X2)
{
    SdkPath = @"C:\NVIDIA\VideoFX"
};

var availability = NvidiaVideoFrameGenerationBlock.CheckAvailability(settings);
if (!availability.IsAvailable)
{
    Console.WriteLine($"{availability.Status}: {availability.Message}");
    return;
}
```

The check loads the model, which takes a second or two. Run it once at startup, not for every file.

## Settings

| Property | Default | Notes |
| --- | --- | --- |
| `Multiplier` | `X2` | `X2` doubles the frame rate, `X4` makes it four times higher. |
| `Quality` | `Medium` | `Low`, `Medium` or `High`. Higher quality needs more GPU time. |
| `AutomaticShotChangeDetection` | `true` | NVIDIA detects scene cuts and repeats the frame instead of blending two scenes. |
| `SdkPath` | null | NVIDIA VFX SDK folder. Null uses `NV_VIDEO_EFFECTS_PATH`, then the default install folder. |

`Validate()` checks the values; the block constructor and the effect call it and throw `ArgumentOutOfRangeException` with the name of the wrong property. The settings apply when the pipeline starts. To change them, stop the pipeline and start it again.

## Media Blocks pipeline

```mermaid
graph LR;
    UniversalSourceBlock-->NvidiaVideoFrameGenerationBlock-->VideoRendererBlock;
```

```csharp
var pipeline = new MediaBlocksPipeline();

var source = new UniversalSourceBlock(await UniversalSourceSettings.CreateAsync(new Uri("input.mp4"), renderAudio: false));

// 30 fps in, 60 fps out
var vfg = new NvidiaVideoFrameGenerationBlock(new NvidiaVideoFrameGenerationSettings(NvidiaVideoFrameGenerationMultiplier.X2));

var renderer = new VideoRendererBlock(pipeline, VideoView1);

pipeline.Connect(source.VideoOutput, vfg.Input);
pipeline.Connect(vfg.Output, renderer.Input);

await pipeline.StartAsync();
```

To record the result, connect the block output to an encoder and a sink, for example `H264EncoderBlock` with `NVENCH264EncoderSettings` and `MP4SinkBlock`. The file gets the new frame rate. For 10-bit video use `HEVCEncoderBlock` with `NVENCHEVCEncoderSettings { Profile = NVENCHEVCProfile.Main10 }`.

#### Block info

Name: NvidiaVideoFrameGenerationBlock.

| Pin direction | Media type | Pins count |
| --- | :---: | :---: |
| Input video | Uncompressed video | 1 |
| Output video | Uncompressed video | 1 |

## MediaPlayerCoreX and VideoCaptureCoreX

The same effect works in the X engines. Add it before playback or capture starts:

```csharp
var settings = new NvidiaVideoFrameGenerationSettings(NvidiaVideoFrameGenerationMultiplier.X2);
await player.Video_Effects_AddOrUpdateAsync(new NvidiaVideoFrameGenerationVideoEffect(settings));
await player.PlayAsync();
```

`VideoCaptureCoreX` takes the effect the same way through `Video_Effects_AddOrUpdateAsync`, and its outputs record at the new frame rate. They sync to the clock even when `Video_Output_IsSync` or `Audio_Output_IsSync` is false, because the generated frames reach them together with their original. The effect changes the frame rate, so a running engine refuses `Video_Effects_AddOrUpdateAsync` for it and doesn't remove it. Stop the engine to add, change or remove the effect. Live Video Compositor doesn't take the effect on its composed output, because its outputs run at the compositor's frame rate.

## Measure performance

The cost depends on the GPU, the frame size, the multiplier and the quality. Measure on your target hardware:

- count the frames after the effect with `VideoSampleGrabberBlock` and divide by the elapsed time;
- or run a file through the effect into an encoder and a file sink: with no renderer the pipeline runs as fast as the GPU allows.

Loading the model takes a second or more when the effect starts, so leave the first frame out of the frame rate.

The NVIDIA Video Frame Generation Demo in the Media Blocks SDK WPF samples shows the output frame rate and the time to the first frame.

## Platforms

Windows x64 and Linux x64 with an NVIDIA RTX 40 series or newer GPU.

## See also

- [NVIDIA Video Super Resolution](video-super-resolution.md): AI upscaling, denoising and deblurring on the same NVIDIA runtime.
