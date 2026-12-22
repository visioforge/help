---
title: NVIDIA Video Super Resolution in C# .NET Pipelines
description: Upscale, denoise and deblur video on NVIDIA RTX GPUs with NvidiaVideoSuperResolutionBlock in Media Blocks SDK and the X engines for .NET.
sidebar_label: Video Super Resolution
tags:
  - Media Blocks SDK
  - Media Player SDK
  - Video Capture SDK
  - .NET
  - Windows
  - Linux
primary_api_classes:
  - NvidiaVideoSuperResolutionBlock
  - NvidiaVideoSuperResolutionVideoEffect
  - NvidiaVideoSuperResolutionSettings
  - NvidiaVideoSuperResolutionMode

---

# NVIDIA Video Super Resolution

[Media Blocks SDK .NET](https://www.visioforge.com/media-blocks-sdk-net){ .md-button .md-button--primary target="_blank" }

NVIDIA Video Super Resolution (VSR) runs an AI model on an RTX GPU. It upscales video, or removes noise or blur at the original size. The SDK runs it through `NvidiaVideoSuperResolutionBlock` in Media Blocks pipelines and through `NvidiaVideoSuperResolutionVideoEffect` in `MediaPlayerCoreX` and `VideoCaptureCoreX`.

Frames stay in GPU memory from upload to download. The effect takes 8-bit and 10-bit video. In a Media Blocks pipeline 10-bit video stays 10-bit through the effect, so a 10-bit encoder after it gets 10-bit frames.

## Requirements

| Item | Requirement |
| --- | --- |
| OS | Windows x64, or Linux x64 with GStreamer 1.24 or later (Ubuntu 24.04 and newer) |
| GPU | NVIDIA RTX with Tensor Cores: Turing (RTX 20) or newer. The Streaming modes need Ampere (RTX 30) or newer. |
| Driver | 570.65 or later. Tesla Compute Cluster (TCC) devices need R595 or later. |
| NVIDIA runtime | NVIDIA Video Effects (VFX) SDK 1.3 with the `nvvfxvideosuperres` feature and its models |
| SDK package | `VisioForge.CrossPlatform.Core.Windows.x64` or `VisioForge.CrossPlatform.Core.Linux.x64` |

The SDK packages don't include the NVIDIA runtime. Install it on every machine that runs the effect.

## Install the NVIDIA runtime

1. Download the NVIDIA VFX SDK for Windows from NVIDIA NGC and unpack it, for example to `C:\NVIDIA\VideoFX`.
2. Create an NGC API key in your NGC account.
3. In PowerShell, install the VSR feature. The script detects the GPU and downloads the matching models:

```powershell
$Env:NGC_CLI_API_KEY = "<your-ngc-api-key>"
Set-ExecutionPolicy Bypass -Scope Process
cd C:\NVIDIA\VideoFX\features
.\install_feature.ps1 -features nvvfxvideosuperres
```

4. Tell the SDK where the runtime is, in one of three ways:
    - set `SdkPath` in the settings to the SDK folder;
    - set the `NV_VIDEO_EFFECTS_PATH` environment variable to it;
    - install to the default folder, `%ProgramFiles%\NVIDIA Corporation\NVIDIA Video Effects`.

On Linux, install the NVIDIA VFX SDK for Linux as described in NVIDIA's [Get Started on Linux](https://docs.nvidia.com/maxine/vfx/LinuxVFXSDK/GetStartedonLinux.html) guide and the `nvvfxvideosuperres` feature with `features/install_feature.sh`. The default folder there is `/usr/local/VideoFX`. The distribution's GStreamer must also provide `libgstcuda-1.0` and the CUDA elements (`gstreamer1.0-plugins-bad` on Ubuntu).

The runtime loads once per process, from the first folder used. To use another folder, restart the application.

The NVIDIA VFX SDK comes with its own NVIDIA license. Read it before you deploy, especially to servers or machines used by several people.

## Check availability

`CheckAvailability` loads the runtime, checks the GPU and driver, and runs the effect once on a test frame. Its status names what is missing:

| Status | Meaning |
| --- | --- |
| `Available` | The effect can run with these settings. |
| `PluginNotFound` | The SDK plugin is missing: check the `VisioForge.CrossPlatform.Core.Windows.x64` package. |
| `RuntimeNotFound` | No NVIDIA VFX runtime in the given or default folder. |
| `FeatureNotInstalled` | The runtime is there, but the VSR feature or its models are not. Run `install_feature.ps1`. |
| `GpuNotSupported` | The GPU is older than Turing. |
| `DriverNotSupported` | The NVIDIA driver is too old. |
| `ModeNotSupported` | The mode needs a newer GPU, for example a Streaming mode on Turing. |
| `Error` | Another failure; `Message` has the details from NVIDIA. |

```csharp
var settings = new NvidiaVideoSuperResolutionSettings(1920, 1080)
{
    SdkPath = @"C:\NVIDIA\VideoFX"
};

var availability = NvidiaVideoSuperResolutionBlock.CheckAvailability(settings);
if (!availability.IsAvailable)
{
    Console.WriteLine($"{availability.Status}: {availability.Message}");
    return;
}
```

The check loads the model, which takes a second or two. Run it once at startup, not for every file.

## Modes

| Mode | What it does | Output size |
| --- | --- | --- |
| `Low`, `Medium`, `High`, `Ultra` | Upscale with detail reconstruction | `Width` x `Height` |
| `DenoiseLow` ... `DenoiseUltra` | Remove noise | Input size |
| `DeblurLow` ... `DeblurUltra` | Remove blur | Input size |
| `HighBitrateLow` ... `HighBitrateUltra` | Upscale clean, high-bitrate video | `Width` x `Height`, or input size when 0 |
| `StreamingMedium`, `StreamingUltra` | Upscale compressed streaming video (Ampere or newer) | `Width` x `Height` |

Higher levels give better quality and need more GPU time.

## Settings

| Property | Default | Notes |
| --- | --- | --- |
| `Mode` | `High` | One of `NvidiaVideoSuperResolutionMode`. |
| `Width`, `Height` | 0 | Output size for the upscale modes. Set both, or leave both at 0 to keep the input size. The output cannot be smaller than the input. Denoise and deblur modes require 0. |
| `Strength` | 0.4 | Enhancement strength from 0 (upscale only) to 1. Can be changed while the video plays. |
| `SdkPath` | null | NVIDIA VFX SDK folder. Null uses `NV_VIDEO_EFFECTS_PATH`, then the default install folder. |

`Validate()` checks the values; the block constructor and the effect call it and throw `ArgumentOutOfRangeException` or `ArgumentException` with the name of the wrong property.

For the best quality keep the aspect ratio of the input. NVIDIA recommends an input of at least 360p.

## Media Blocks pipeline

```mermaid
graph LR;
    UniversalSourceBlock-->NvidiaVideoSuperResolutionBlock-->VideoRendererBlock;
```

```csharp
var pipeline = new MediaBlocksPipeline();

var source = new UniversalSourceBlock(await UniversalSourceSettings.CreateAsync(new Uri("input.mp4"), renderAudio: false));

// Upscale 720p to 1080p
var vsr = new NvidiaVideoSuperResolutionBlock(new NvidiaVideoSuperResolutionSettings(1920, 1080, NvidiaVideoSuperResolutionMode.High));

var renderer = new VideoRendererBlock(pipeline, VideoView1);

pipeline.Connect(source.VideoOutput, vsr.Input);
pipeline.Connect(vsr.Output, renderer.Input);

await pipeline.StartAsync();
```

To record the result, connect the block output to an encoder and a sink, for example `H264EncoderBlock` with `NVENCH264EncoderSettings` and `MP4SinkBlock`. For 10-bit video use `HEVCEncoderBlock` with `NVENCHEVCEncoderSettings { Profile = NVENCHEVCProfile.Main10 }`.

To change the strength during playback:

```csharp
vsr.Settings.Strength = 0.8;
vsr.ApplySettings();
```

The mode and the output size are set before the pipeline starts.

#### Block info

Name: NvidiaVideoSuperResolutionBlock.

| Pin direction | Media type | Pins count |
| --- | :---: | :---: |
| Input video | Uncompressed video | 1 |
| Output video | Uncompressed video | 1 |

## MediaPlayerCoreX and VideoCaptureCoreX

The same effect works in the X engines. Add it before playback or capture starts:

```csharp
var settings = new NvidiaVideoSuperResolutionSettings(1920, 1080);
await player.Video_Effects_AddOrUpdateAsync(new NvidiaVideoSuperResolutionVideoEffect(settings));
await player.PlayAsync();
```

`VideoCaptureCoreX` takes the effect the same way through `Video_Effects_AddOrUpdateAsync`. To change the strength while the engine runs, set `Settings.Strength` on the effect and call `OnUpdateCall()`. The effect changes the frame size, so a running `VideoCaptureCoreX` refuses `Video_Effects_AddOrUpdateAsync` for it, and neither engine removes it while running. Stop the engine to change the mode or the size.

## Measure performance

Throughput depends on the GPU, the mode and the input and output sizes. Measure on your target hardware:

- count the frames after the effect with `VideoSampleGrabberBlock` and divide by the elapsed time;
- or run a file through the effect into an encoder and a file sink: with no renderer the pipeline runs as fast as the GPU allows.

Loading the model takes a second or more when the effect starts, so leave the first frame out of the frame rate.

The NVIDIA Video Super Resolution Demo in the Media Blocks SDK WPF samples shows the frame rate and the time to the first frame.

## Platforms

Windows x64 and Linux x64 with an NVIDIA RTX GPU.
