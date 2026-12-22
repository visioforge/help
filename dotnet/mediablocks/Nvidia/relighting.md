---
title: NVIDIA Relighting with HDRI Backgrounds in C# .NET
description: Relight people in video with an HDRI panorama and replace the background on NVIDIA RTX GPUs with NvidiaRelightingBlock in Media Blocks SDK for .NET.
sidebar_label: Relighting
tags:
  - Media Blocks SDK
  - Media Player SDK
  - Video Capture SDK
  - .NET
  - Windows
  - Linux
primary_api_classes:
  - NvidiaRelightingBlock
  - NvidiaRelightingVideoEffect
  - NvidiaRelightingSettings
  - NvidiaRelightingBackgroundMode
  - NvidiaRelightingMatteSource

---

# NVIDIA Relighting

[Media Blocks SDK .NET](https://www.visioforge.com/media-blocks-sdk-net){ .md-button .md-button--primary target="_blank" }

NVIDIA Relighting runs AI models on an RTX GPU to light the person in a video as if they stood inside an HDRI panorama, such as a photo studio or a sunny field. A matte first separates the person from the background. The relit person then goes over the original background, an image you choose, the panorama itself, or nothing. The SDK runs it through `NvidiaRelightingBlock` in Media Blocks pipelines and through `NvidiaRelightingVideoEffect` in `MediaPlayerCoreX` and `VideoCaptureCoreX`.

The frame size, frame rate and timestamps stay as they are, and audio passes through untouched.

![One frame three ways: the source, the person relit by a photo studio panorama over the original background, and the person over the projected panorama](relighting-before-after.webp)

## Requirements

| Item | Requirement |
| --- | --- |
| OS | Windows x64, or Linux x64 with GStreamer 1.24 or later (Ubuntu 24.04 and newer) |
| GPU | NVIDIA RTX with Tensor Cores: Turing (RTX 20) or newer |
| Driver | 570.65 or later |
| NVIDIA runtime | NVIDIA Video Effects (VFX) SDK 1.3 with the `nvvfxrelighting` feature, and `nvvfxgreenscreen` for the AI matte |
| SDK package | `VisioForge.CrossPlatform.Core.Windows.x64` or `VisioForge.CrossPlatform.Core.Linux.x64` |
| Panorama | An equirectangular HDRI, `.hdr` or `.exr`, with a 2:1 aspect ratio |

The SDK packages don't include the NVIDIA runtime. Install it on every machine that runs the effect.

## Install the NVIDIA runtime

1. Download the NVIDIA VFX SDK for Windows from NVIDIA NGC and unpack it, for example to `C:\NVIDIA\VideoFX`.
2. Create an NGC API key in your NGC account.
3. In PowerShell, install the Relighting and AI Green Screen features:

```powershell
$Env:NGC_CLI_API_KEY = "<your-ngc-api-key>"
Set-ExecutionPolicy Bypass -Scope Process
cd C:\NVIDIA\VideoFX\features
.\install_feature.ps1 -features nvvfxrelighting,nvvfxgreenscreen
```

4. Tell the SDK where the runtime is, in one of three ways:
    - set `SdkPath` in the settings to the SDK folder;
    - set the `NV_VIDEO_EFFECTS_PATH` environment variable to it;
    - install to the default folder, `%ProgramFiles%\NVIDIA Corporation\NVIDIA Video Effects`.

If you only use your own matte (see [The matte](#the-matte)), `nvvfxgreenscreen` is not needed.

On Linux, install the NVIDIA VFX SDK for Linux as described in NVIDIA's [Get Started on Linux](https://docs.nvidia.com/maxine/vfx/LinuxVFXSDK/GetStartedonLinux.html) guide and the two features with `features/install_feature.sh`. The default folder there is `/usr/local/VideoFX`. The distribution's GStreamer must also provide `libgstcuda-1.0` and the CUDA elements (`gstreamer1.0-plugins-bad` on Ubuntu).

The runtime loads once per process, from the first folder used. To use another folder, restart the application. One runtime serves Relighting, TrueHDR, Video Super Resolution and Video Frame Generation: install every feature you use into the same folder.

The NVIDIA VFX SDK comes with its own NVIDIA license. Read it before you deploy, especially to servers or machines used by several people.

## Check availability

`CheckAvailability` loads the runtime, checks the GPU and driver, and runs the effect once on a test frame. It checks the AI Green Screen feature only when `MatteSource` needs it. Its status names what is missing:

| Status | Meaning |
| --- | --- |
| `Available` | The effect can run with these settings. |
| `PluginNotFound` | The SDK plugin is missing: check the `VisioForge.CrossPlatform.Core.Windows.x64` or `.Linux.x64` package. |
| `RuntimeNotFound` | No NVIDIA VFX runtime in the given or default folder. |
| `FeatureNotInstalled` | The runtime is there, but the Relighting or AI Green Screen feature is not. `Message` names the missing one. |
| `GpuNotSupported` | The GPU is older than Turing. |
| `DriverNotSupported` | The NVIDIA driver is too old. |
| `Error` | Another failure; `Message` has the details from NVIDIA. |

```csharp
var availability = NvidiaRelightingBlock.CheckAvailability(new NvidiaRelightingSettings
{
    SdkPath = @"C:\NVIDIA\VideoFX"
});

if (!availability.IsAvailable)
{
    Console.WriteLine($"{availability.Status}: {availability.Message}");
    return;
}
```

The check loads the models, which takes a second or two. Run it once at startup, not for every file.

## HDRI panoramas

The light comes from an equirectangular HDRI panorama: a 360° by 180° image with a 2:1 aspect ratio, stored as Radiance HDR (`.hdr`) or OpenEXR (`.exr`). A 2K panorama (2048 x 1024) is enough. Larger files take longer to load.

[Poly Haven](https://polyhaven.com/hdris) publishes hundreds of such panoramas under CC0, free for any use. The NVIDIA Relighting Demo ships three of them.

A file that is missing, has another extension, is not 2:1 or does not decode is refused with its name and the reason. The SDK never stretches a panorama or falls back to a default one.

`Pan` turns the panorama around the person, so the light comes from another side. `VerticalFieldOfView` sets how much of the panorama shows behind the person in the `Environment` background mode.

## Backgrounds

| `BackgroundMode` | What is behind the person |
| --- | --- |
| `Original` | The original background of the frame. Only the person is relit. |
| `Image` | `BackgroundImageFile` (`.png`, `.jpg`, `.jpeg` or `.bmp`), scaled to cover the frame and cropped in the centre. |
| `Environment` | The panorama itself, seen from `Pan` with `VerticalFieldOfView`. |
| `Transparent` | Nothing: the person comes out with the matte in the alpha channel (straight, not premultiplied). Media Blocks only. |

## The matte

The matte tells the effect which pixels are the person.

- `NvidiaRelightingMatteSource.AIGreenScreen` (default) runs NVIDIA AI Green Screen on every frame. `GreenScreenMode` picks `Quality` or `Performance`; `Performance` is faster.
- `NvidiaRelightingMatteSource.InputAlpha` takes the matte from the alpha channel of the incoming video: 255 is the person, 0 is the background. Use it when the matte comes from elsewhere: a chroma key, a segmentation model of your own, or a video with alpha.

## Settings

| Property | Default | Range | Notes |
| --- | --- | --- | --- |
| `HdriFile` | null | | The panorama, `.hdr` or `.exr`, 2:1. Required. |
| `Pan` | 0 | -360 to 360 | Degrees the panorama turns around the person. |
| `VerticalFieldOfView` | 60 | 10 to 170 | Degrees of the panorama shown behind the person in `Environment` mode. |
| `BackgroundMode` | `Original` | | See [Backgrounds](#backgrounds). |
| `BackgroundImageFile` | null | | Background image for `Image` mode. |
| `MatteSource` | `AIGreenScreen` | | See [The matte](#the-matte). |
| `GreenScreenMode` | `Quality` | | `Quality` or `Performance`. |
| `SdkPath` | null | | NVIDIA VFX SDK folder. Null uses `NV_VIDEO_EFFECTS_PATH`, then the default install folder. Set before the pipeline starts. |

Every setting except `SdkPath` can be changed while the video plays. `Validate()` checks the values and the files; the block constructor, `ApplySettings` and the effect call it and throw `ArgumentException` (`ArgumentOutOfRangeException` for a value out of range) naming the wrong property.

## Media Blocks pipeline

```mermaid
graph LR;
    UniversalSourceBlock-->NvidiaRelightingBlock-->H264EncoderBlock-->MP4SinkBlock;
```

Relight a presenter with a studio panorama and put them over a background image:

```csharp
var pipeline = new MediaBlocksPipeline();

var source = new UniversalSourceBlock(await UniversalSourceSettings.CreateAsync(new Uri("presenter.mp4")));

var relighting = new NvidiaRelightingBlock(new NvidiaRelightingSettings
{
    HdriFile = "studio_small_05_2k.hdr",
    BackgroundMode = NvidiaRelightingBackgroundMode.Image,
    BackgroundImageFile = "office.jpg",
});

var encoder = new H264EncoderBlock(new NVENCH264EncoderSettings());
var aac = new AACEncoderBlock();
var sink = new MP4SinkBlock(new MP4SinkSettings("relit.mp4"));

pipeline.Connect(source.VideoOutput, relighting.Input);
pipeline.Connect(relighting.Output, encoder.Input);
pipeline.Connect(encoder.Output, sink.CreateNewInput(MediaBlockPadMediaType.Video));
pipeline.Connect(source.AudioOutput, aac.Input);
pipeline.Connect(aac.Output, sink.CreateNewInput(MediaBlockPadMediaType.Audio));

await pipeline.StartAsync();
```

To turn the light or change the background while the video plays:

```csharp
relighting.Settings.Pan = 90;
relighting.Settings.BackgroundMode = NvidiaRelightingBackgroundMode.Environment;
relighting.ApplySettings();
```

The change applies from the next frame. A new panorama or background image is read and decoded inside `ApplySettings`, on the calling thread; a 2K panorama takes a fraction of a second. If the file cannot be used, the pipeline's `OnError` names it and the reason.

The output is RGBA. In `Transparent` mode keep it in a format with alpha, for example into a compositor or a `VideoSampleGrabberBlock` with `VideoFormatX.RGBA`; an H.264 or HEVC encoder drops the alpha.

#### Block info

Name: NvidiaRelightingBlock.

| Pin direction | Media type | Pins count |
| --- | :---: | :---: |
| Input video | Uncompressed video | 1 |
| Output video | Uncompressed video, RGBA | 1 |

## MediaPlayerCoreX and VideoCaptureCoreX

The same effect works in the X engines:

```csharp
var settings = new NvidiaRelightingSettings
{
    HdriFile = "brown_photostudio_02_2k.hdr",
    BackgroundMode = NvidiaRelightingBackgroundMode.Environment,
};

await capture.Video_Effects_AddOrUpdateAsync(new NvidiaRelightingVideoEffect(settings));
```

To change a setting while the engine runs, change `Settings` on the effect and call `OnUpdateCall()`. The X engines carry no alpha to their renderers and encoders, so `NvidiaRelightingVideoEffect` refuses `Transparent` with an `ArgumentException`; use `NvidiaRelightingBlock` for it.

## Performance

The cost depends on the GPU and hardly on the frame size. On an RTX 4070 Ti we measured about 15 ms per frame for AI Green Screen and relighting together, nearly the same from 480 x 270 to 4K. Loading both models when the first frame arrives took under a second, and each running effect used about 1 GB of GPU memory. Measure on your target hardware: run a file through the block into an encoder and a file sink with no renderer, and divide the frame count by the elapsed time.

The NVIDIA Relighting Demo in the Media Blocks SDK WPF samples takes a camera or a file, lets you pick the panorama, turn the light, switch the background and record to MP4.

## Troubleshooting

- **"The HDRI file ... is 1366x1024; an equirectangular panorama with a 2:1 aspect ratio is required."** The image is not an equirectangular panorama. Use a 2:1 `.hdr` or `.exr`.
- **"The background mode 'image' needs a background image file".** Set `BackgroundImageFile` or pick another `BackgroundMode`.
- **`FeatureNotInstalled`.** Run `install_feature.ps1 -features nvvfxrelighting,nvvfxgreenscreen` in the SDK folder the effect uses.
- **The whole frame is relit, background included.** `MatteSource` is `InputAlpha` and the video has no alpha, so every pixel counts as the person. Use `AIGreenScreen`.

## Platforms

Windows x64 and Linux x64 with an NVIDIA RTX GPU.
