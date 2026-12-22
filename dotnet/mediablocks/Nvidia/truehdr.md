---
title: NVIDIA TrueHDR for SDR to HDR10 Conversion in C# .NET
description: Convert SDR video to HDR10 on NVIDIA RTX GPUs with NvidiaTrueHdrBlock in Media Blocks SDK and the X engines for .NET, and record HEVC Main10 files.
sidebar_label: TrueHDR
tags:
  - Media Blocks SDK
  - Media Player SDK
  - Video Capture SDK
  - .NET
  - Windows
  - Linux
primary_api_classes:
  - NvidiaTrueHdrBlock
  - NvidiaTrueHdrVideoEffect
  - NvidiaTrueHdrSettings
  - NvidiaTrueHdrMasteringDisplay

---

# NVIDIA TrueHDR

[Media Blocks SDK .NET](https://www.visioforge.com/media-blocks-sdk-net){ .md-button .md-button--primary target="_blank" }

NVIDIA TrueHDR runs an AI model on an RTX GPU that turns SDR video into HDR10. The SDK runs it through `NvidiaTrueHdrBlock` in Media Blocks pipelines and through `NvidiaTrueHdrVideoEffect` in `MediaPlayerCoreX` and `VideoCaptureCoreX`.

The output keeps the input size and frame rate. It is 10-bit video with BT.2020 primaries and the PQ (SMPTE ST 2084) transfer, the color format of HDR10. To keep it as HDR10 in a file, encode it with NVENC HEVC Main10. To see it as HDR, play it on a display with HDR turned on in Windows.

## Requirements

| Item | Requirement |
| --- | --- |
| OS | Windows x64, or Linux x64 with GStreamer 1.24 or later (Ubuntu 24.04 and newer) |
| GPU | NVIDIA RTX with Tensor Cores: Turing (RTX 20) or newer |
| Driver | 570.65 or later |
| NVIDIA runtime | NVIDIA Video Effects (VFX) SDK 1.3 with the `nvvfxtruehdr` feature |
| SDK package | `VisioForge.CrossPlatform.Core.Windows.x64` or `VisioForge.CrossPlatform.Core.Linux.x64` |
| HDR10 file | An NVIDIA GPU with NVENC HEVC 10-bit encoding |
| HDR picture | A display with HDR turned on in Windows display settings |

The SDK packages don't include the NVIDIA runtime. Install it on every machine that runs the effect.

## Install the NVIDIA runtime

1. Download the NVIDIA VFX SDK for Windows from NVIDIA NGC and unpack it, for example to `C:\NVIDIA\VideoFX`.
2. Create an NGC API key in your NGC account.
3. In PowerShell, install the TrueHDR feature:

```powershell
$Env:NGC_CLI_API_KEY = "<your-ngc-api-key>"
Set-ExecutionPolicy Bypass -Scope Process
cd C:\NVIDIA\VideoFX\features
.\install_feature.ps1 -features nvvfxtruehdr
```

4. Tell the SDK where the runtime is, in one of three ways:
    - set `SdkPath` in the settings to the SDK folder;
    - set the `NV_VIDEO_EFFECTS_PATH` environment variable to it;
    - install to the default folder, `%ProgramFiles%\NVIDIA Corporation\NVIDIA Video Effects`.

On Linux, install the NVIDIA VFX SDK for Linux as described in NVIDIA's [Get Started on Linux](https://docs.nvidia.com/maxine/vfx/LinuxVFXSDK/GetStartedonLinux.html) guide and the `nvvfxtruehdr` feature with `features/install_feature.sh`. The default folder there is `/usr/local/VideoFX`. The distribution's GStreamer must also provide `libgstcuda-1.0` and the CUDA elements (`gstreamer1.0-plugins-bad` on Ubuntu).

The runtime loads once per process, from the first folder used. To use another folder, restart the application. One runtime serves TrueHDR, Video Super Resolution and Video Frame Generation: install every feature you use into the same folder.

The NVIDIA VFX SDK comes with its own NVIDIA license. Read it before you deploy, especially to servers or machines used by several people.

## Check availability

`CheckAvailability` loads the runtime, checks the GPU and driver, and runs the effect once on a test frame. Its status names what is missing:

| Status | Meaning |
| --- | --- |
| `Available` | The effect can run with these settings. |
| `PluginNotFound` | The SDK plugin is missing: check the `VisioForge.CrossPlatform.Core.Windows.x64` or `.Linux.x64` package. |
| `RuntimeNotFound` | No NVIDIA VFX runtime in the given or default folder. |
| `FeatureNotInstalled` | The runtime is there, but the TrueHDR feature is not. Run `install_feature.ps1 -features nvvfxtruehdr`. |
| `GpuNotSupported` | The GPU is older than Turing. |
| `DriverNotSupported` | The NVIDIA driver is too old. |
| `Error` | Another failure; `Message` has the details from NVIDIA. |

```csharp
var settings = new NvidiaTrueHdrSettings
{
    SdkPath = @"C:\NVIDIA\VideoFX"
};

var availability = NvidiaTrueHdrBlock.CheckAvailability(settings);
if (!availability.IsAvailable)
{
    Console.WriteLine($"{availability.Status}: {availability.Message}");
    return;
}
```

The check loads the model, which takes a second or two. Run it once at startup, not for every file.

## Settings

| Property | Default | Range | Notes |
| --- | --- | --- | --- |
| `Contrast` | 100 | 0 to 200 | Contrast of the HDR picture. Can be changed while the video plays. |
| `Saturation` | 100 | 0 to 200 | Color saturation. Can be changed while the video plays. |
| `MiddleGray` | 50 | 10 to 100 | Brightness of mid-tones. Can be changed while the video plays. |
| `PeakLuminance` | 650 | 400 to 2000 | Brightest highlight in nits. Set it to the peak brightness of the target display. Can be changed while the video plays. |
| `Debanding` | true | | Smooths banding in gradients. Can be changed while the video plays. |
| `MasteringDisplay` | null | | Mastering display description written to the file. See [HDR10 metadata](#hdr10-metadata). |
| `MaxContentLightLevel` | 0 | 0 to 65535 | MaxCLL in nits written to the file; 0 writes none. |
| `MaxFrameAverageLightLevel` | 0 | 0 to 65535 | MaxFALL in nits; no higher than `MaxContentLightLevel`. |
| `SdkPath` | null | | NVIDIA VFX SDK folder. Null uses `NV_VIDEO_EFFECTS_PATH`, then the default install folder. |

`Validate()` checks the values; the block constructor and the effect call it and throw `ArgumentOutOfRangeException` with the name of the wrong property.

## HDR10 metadata

Every frame the effect produces carries the HDR10 signal tags: BT.2020 primaries, the PQ transfer and the BT.2020 non-constant luminance matrix. The encoder writes them into the file, and players use them to recognise HDR10.

The mastering display (`MasteringDisplay`) and the light levels (`MaxContentLightLevel`, `MaxFrameAverageLightLevel`) are static HDR10 metadata. They describe the display the video was graded on and its brightest pixel and frame. The SDK writes them only when you set them, because it cannot measure them for you: wrong numbers make a TV tone-map the picture worse than no numbers.

```csharp
var settings = new NvidiaTrueHdrSettings
{
    PeakLuminance = 1000,
    MasteringDisplay = NvidiaTrueHdrMasteringDisplay.DisplayP3D65(maxLuminance: 1000, minLuminance: 0.005),
    MaxContentLightLevel = 1000,
    MaxFrameAverageLightLevel = 400,
};
```

`NvidiaTrueHdrMasteringDisplay.DisplayP3D65` fills in the Display P3 primaries with the D65 white point, the usual description of an HDR10 mastering monitor. For another monitor, set `RedX` ... `WhiteY` (CIE 1931 xy) and `MaxLuminance`, `MinLuminance` (nits) yourself.

## Media Blocks pipeline

```mermaid
graph LR;
    UniversalSourceBlock-->NvidiaTrueHdrBlock-->HEVCEncoderBlock-->MP4SinkBlock;
```

Convert an SDR file to an HDR10 MP4 file:

```csharp
var pipeline = new MediaBlocksPipeline();

var source = new UniversalSourceBlock(await UniversalSourceSettings.CreateAsync(new Uri("input.mp4")));

var trueHdr = new NvidiaTrueHdrBlock(new NvidiaTrueHdrSettings { PeakLuminance = 1000 });

// HDR10 needs a 10-bit HEVC encoder
var encoder = new HEVCEncoderBlock(new NVENCHEVCEncoderSettings { Profile = NVENCHEVCProfile.Main10 });
var aac = new AACEncoderBlock();
var sink = new MP4SinkBlock(new MP4SinkSettings("output-hdr10.mp4"));

pipeline.Connect(source.VideoOutput, trueHdr.Input);
pipeline.Connect(trueHdr.Output, encoder.Input);
pipeline.Connect(encoder.Output, sink.CreateNewInput(MediaBlockPadMediaType.Video));
pipeline.Connect(source.AudioOutput, aac.Input);
pipeline.Connect(aac.Output, sink.CreateNewInput(MediaBlockPadMediaType.Audio));

await pipeline.StartAsync();
```

An 8-bit encoder after the block, such as H.264, drops the picture to 8 bit and writes no HDR10 signalling, so the file plays washed out. Use `HEVCEncoderBlock` with `NVENCHEVCEncoderSettings { Profile = NVENCHEVCProfile.Main10 }`.

To preview, connect the block to `VideoRendererBlock`. On Windows with HDR on, the renderer shows the HDR10 picture. On an SDR display, or with `Settings.HDRMode` set to `VideoHDRMode.SDR`, it tone-maps the picture back to SDR for the preview; a recording made at the same time stays HDR10.

To change a creative control during playback:

```csharp
trueHdr.Settings.PeakLuminance = 1500;
trueHdr.Settings.Contrast = 120;
trueHdr.ApplySettings();
```

The mastering display, the light levels and the SDK folder are set before the pipeline starts.

The block can follow `NvidiaVideoSuperResolutionBlock`: upscale first, then convert to HDR10.

#### Block info

Name: NvidiaTrueHdrBlock.

| Pin direction | Media type | Pins count |
| --- | :---: | :---: |
| Input video | Uncompressed video | 1 |
| Output video | Uncompressed video, 10-bit HDR10 (P010) | 1 |

## Input video

The effect works on SDR video. Its input is 8-bit RGBA on the GPU: 10-bit SDR video is converted to 8 bit in front of the effect, and the SDK logs it once. Video that is already HDR (PQ or HLG transfer) is refused with an error, so HDR video is not converted twice.

## MediaPlayerCoreX and VideoCaptureCoreX

The same effect works in the X engines. Add it before playback or capture starts:

```csharp
var settings = new NvidiaTrueHdrSettings { PeakLuminance = 1000 };
await player.Video_Effects_AddOrUpdateAsync(new NvidiaTrueHdrVideoEffect(settings));
await player.PlayAsync();
```

`VideoCaptureCoreX` takes the effect the same way through `Video_Effects_AddOrUpdateAsync`. To change a creative control while the engine runs, change `Settings` on the effect and call `OnUpdateCall()`. The effect changes the video format, so a running `VideoCaptureCoreX` refuses `Video_Effects_AddOrUpdateAsync` for it, and neither engine removes it while running.

With the effect on, every `VideoCaptureCoreX` output that takes video must encode it with NVENC HEVC Main10. Otherwise `StartAsync` returns false and `OnError` names what to set:

```csharp
capture.Outputs_Add(new MP4Output("capture-hdr10.mp4")
{
    Video = new NVENCHEVCEncoderSettings { Profile = NVENCHEVCProfile.Main10 }
}, autostart: true);
```

Live Video Compositor does not take the effect on its composed output. Use `NvidiaTrueHdrBlock` in a Media Blocks pipeline instead.

## Troubleshooting

- **The file plays washed out or grey.** The player or display shows HDR10 as SDR. Check that the file is HEVC Main 10 with the PQ transfer, and play it with HDR turned on.
- **`StartAsync` returns false in `VideoCaptureCoreX`.** An output encodes video with something other than NVENC HEVC Main10; `OnError` names the output.
- **"This input is already HDR".** The source is HDR10 or HLG already. Play it without the effect.
- **`FeatureNotInstalled`.** The runtime folder has no TrueHDR feature: run `install_feature.ps1 -features nvvfxtruehdr` in that folder.

## Measure performance

The cost depends on the GPU and the frame size. Measure on your target hardware: run a file through the effect into an encoder and a file sink with no renderer, so the pipeline runs as fast as the GPU allows, and divide the frame count by the elapsed time. Loading the model takes a second or more when the effect starts, so leave it out of the frame rate.

The NVIDIA TrueHDR Demo in the Media Blocks SDK WPF samples converts a file, shows it, and records an HDR10 MP4 file.

## Platforms

Windows x64 and Linux x64 with an NVIDIA RTX GPU.
