---
title: NVIDIA Studio Voice Speech Enhancement in C# .NET Apps
description: Remove noise and room echo from speech so it sounds like a studio microphone on NVIDIA RTX GPUs with NvidiaStudioVoiceBlock and VideoCaptureCoreX.
sidebar_label: Studio Voice
tags:
  - Media Blocks SDK
  - Video Capture SDK
  - .NET
  - Windows
  - Linux
primary_api_classes:
  - NvidiaStudioVoiceBlock
  - NvidiaStudioVoiceAudioEffect
  - NvidiaStudioVoiceSettings
  - NvidiaStudioVoiceMode
  - NvidiaStudioVoiceMicProfile

---

# NVIDIA Studio Voice

[Media Blocks SDK .NET](https://www.visioforge.com/media-blocks-sdk-net){ .md-button .md-button--primary target="_blank" }

NVIDIA Studio Voice is an AI model that cleans up speech on an RTX GPU. It removes background noise and room echo and makes a laptop or webcam microphone sound closer to a studio one. The SDK runs it through `NvidiaStudioVoiceBlock` in Media Blocks pipelines and through `NvidiaStudioVoiceAudioEffect` in `VideoCaptureCoreX`.

The block takes audio at any sample rate and channel count. It mixes it down to mono and resamples it to the rate of the model, so the output is always mono. The model delay is removed: the output has the same number of samples as the input, and the speech stays in sync with the video.

## Requirements

| Item | Requirement |
| --- | --- |
| OS | Windows x64, Linux x64 |
| GPU | NVIDIA RTX with Tensor Cores: Turing (RTX 20) or newer |
| Driver | Windows 572.61 or later, Linux 570.26 or later |
| NVIDIA runtime | NVIDIA Audio Effects (AFX) SDK 3.0 with the Studio Voice features and the models for your GPU |
| SDK package | `VisioForge.CrossPlatform.Core.Windows.x64` or `VisioForge.CrossPlatform.Core.Linux.x64` |

The SDK packages don't include the NVIDIA runtime or its models. Install them on every machine that runs the effect.

## Install the NVIDIA runtime

### Windows

1. Download the NVIDIA Audio Effects SDK for Windows from NVIDIA NGC and unpack it, for example to `C:\NVIDIA\AudioFX`.
2. Create an NGC API key in your NGC account.
3. In PowerShell, download the Studio Voice features and models. Without `--gpu_architecture` the script detects the GPU:

```powershell
$Env:NGC_CLI_API_KEY = "<your-ngc-api-key>"
cd C:\NVIDIA\AudioFX\features
powershell -ExecutionPolicy Bypass -File ./download_features.ps1 `
  --effects "studio_voice_high_quality-16k,studio_voice_high_quality-48k,studio_voice_low_latency-48k"
```

Download only the modes you use. High quality needs both its 16 kHz and 48 kHz models. The script also downloads the mic profile model that mic profiles need.

### Linux

1. Download the NVIDIA Audio Effects SDK for Linux from NVIDIA NGC and unpack it, for example to `/opt/nvidia/AudioFX`.
2. Download the Studio Voice models for your GPU:

```bash
export NGC_API_KEY=<your-ngc-api-key>
cd /opt/nvidia/AudioFX/features
./download_features.sh --effects "studio_voice-16k studio_voice-48k"
```

The SDK's own CUDA libraries are found inside its folder; you don't need to add them to `LD_LIBRARY_PATH`.

### Point the SDK at the runtime

Set `SdkPath` in the settings to the AFX SDK folder, or set the `AFX_SDK_ROOT` environment variable to it.

The runtime loads once per process, from the first folder used. To use another folder, restart the application.

The NVIDIA Audio Effects SDK and its models come with their own NVIDIA licenses. The model license allows free production use only on a single-user RTX PC or workstation; servers and machines that serve several users need an NVIDIA AI Enterprise license. Read both licenses before you deploy.

## Check availability

`CheckAvailability` finds the runtime, the feature and the model for this GPU, loads the model and runs it once on a short block of silence. Its status names what is missing:

| Status | Meaning |
| --- | --- |
| `Available` | The effect can run with these settings. |
| `PluginNotFound` | The SDK plugin is missing: check the `VisioForge.CrossPlatform.Core` package for your platform. |
| `RuntimeNotFound` | No AFX runtime in `SdkPath` or `AFX_SDK_ROOT`. |
| `FeatureNotInstalled` | The runtime is there, but the Studio Voice feature for this mode is not. |
| `ModelNotFound` | The feature is there, but not the model for this GPU, sample rate or mic profile. Run the download script again. |
| `GpuNotSupported` | The GPU is older than Turing. |
| `DriverNotSupported` | No NVIDIA driver, or the driver is too old. |
| `Error` | Another failure; `Message` has the details. |

```csharp
var settings = new NvidiaStudioVoiceSettings(NvidiaStudioVoiceMode.LowLatency)
{
    SdkPath = @"C:\NVIDIA\AudioFX"
};

var availability = NvidiaStudioVoiceBlock.CheckAvailability(settings);
if (!availability.IsAvailable)
{
    Console.WriteLine($"{availability.Status}: {availability.Message}");
    return;
}
```

The check loads the model, which takes one to four seconds. Run it once at startup, not for every file.

## Modes

| Mode | Use it for | Delay | Sample rate out |
| --- | --- | --- | --- |
| `LowLatency` | Live microphones, calls, streaming | about 80 ms, 110 ms with a mic profile | 48 kHz |
| `HighQuality` | Files and recordings | about 6 s before the first output | 16 kHz for a 16 kHz source, 48 kHz otherwise |

High quality processes the audio in 6-second chunks, so it is meant for files. Low latency processes 10 ms at a time and suits live audio. In both modes the SDK removes the model's own delay, so the enhanced speech lines up with the original timeline. A live pipeline reports the extra latency to GStreamer, and the sink waits for it.

A file shorter than a chunk keeps its exact length: the tail is completed with silence at the end of the stream.

## Mic profiles

In `LowLatency` mode a mic profile gives the voice the tone of a particular kind of microphone:

`Passthrough` (no profile), `Bright`, `Vibrant`, `Flat`, `Full`, `Thin`, `Warm`.

Profiles need the mic profile model next to the low-latency model. `HighQuality` has no profiles: `Validate()` rejects the combination.

## Settings

| Property | Default | Notes |
| --- | --- | --- |
| `Mode` | `LowLatency` | One of `NvidiaStudioVoiceMode`. |
| `MicProfile` | `Passthrough` | Low-latency mode only. |
| `Bypass` | false | Passes the original audio through, in the same timing. Can be changed while the audio plays, which is handy for an A/B comparison. |
| `SdkPath` | null | AFX SDK folder. Null uses `AFX_SDK_ROOT`. |

`Validate()` checks the values; the block constructor and the effect call it and throw `ArgumentOutOfRangeException` or `ArgumentException` with the name of the wrong property.

## Media Blocks pipeline

```mermaid
graph LR;
    SystemAudioSourceBlock-->NvidiaStudioVoiceBlock-->AudioRendererBlock;
```

```csharp
var pipeline = new MediaBlocksPipeline();

var device = (await DeviceEnumerator.Shared.AudioSourcesAsync())[0];
var microphone = new SystemAudioSourceBlock(device.CreateSourceSettings(device.GetDefaultFormat()));

var studioVoice = new NvidiaStudioVoiceBlock(new NvidiaStudioVoiceSettings(NvidiaStudioVoiceMode.LowLatency));

var speakers = new AudioRendererBlock();

pipeline.Connect(microphone.Output, studioVoice.Input);
pipeline.Connect(studioVoice.Output, speakers.Input);

await pipeline.StartAsync();
```

For a file, use `UniversalSourceBlock` and `HighQuality` mode. To record the result, connect the block output to an encoder and a sink, for example `AACEncoderBlock` and `MP4SinkBlock` next to the video, or `WAVSinkBlock`.

To hear the original audio while the pipeline runs:

```csharp
studioVoice.Settings.Bypass = true;
studioVoice.ApplySettings();
```

The mode, the mic profile and the SDK folder are set before the pipeline starts.

#### Block info

Name: NvidiaStudioVoiceBlock.

| Pin direction | Media type | Pins count |
| --- | :---: | :---: |
| Input audio | Uncompressed audio | 1 |
| Output audio | Uncompressed audio, mono | 1 |

## VideoCaptureCoreX

`VideoCaptureCoreX` takes Studio Voice as an audio effect on the microphone. It runs in `LowLatency` mode only; the effect throws `ArgumentException` for `HighQuality`, which would hold live audio back by 6 seconds.

```csharp
var studioVoice = new NvidiaStudioVoiceAudioEffect(new NvidiaStudioVoiceSettings
{
    MicProfile = NvidiaStudioVoiceMicProfile.Warm
});

capture.Audio_Effects_AddOrUpdate(studioVoice);
await capture.StartAsync();

// Later, to compare with the original:
studioVoice.Settings.Bypass = true;
studioVoice.OnUpdateCall();
```

Add the effect before `StartAsync`, and use `Bypass` to switch it on and off while recording. If you add it during a recording, it converts its output back to the recording's format, and the audio has a gap of one to four seconds while the model loads. Removing it during a recording is refused if it changed the format, which happens with a stereo microphone or one that does not run at 48 kHz. Remove it after the capture stops.

## Measure performance

Loading the model takes one to four seconds when the effect starts. After that, measure on your target hardware:

- count the audio after the block with `AudioSampleGrabberBlock` and compare it with the elapsed time;
- or run a file through the block into a file sink: with no renderer the pipeline runs as fast as the GPU allows.

Each running instance holds its own model in GPU memory.

The NVIDIA Studio Voice Demo in the Media Blocks SDK WPF samples shows the model load time and how fast the audio is processed.

## Platforms

Windows x64 and Linux x64 with an NVIDIA RTX GPU.
