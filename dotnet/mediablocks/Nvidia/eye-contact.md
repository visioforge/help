---
title: NVIDIA Eye Contact and Gaze Estimation in C# .NET Pipelines
description: Redirect the eyes toward the camera or measure where people look on NVIDIA RTX GPUs with NvidiaEyeContactBlock in Media Blocks SDK and VideoCaptureCoreX.
sidebar_label: Eye Contact
tags:
  - Media Blocks SDK
  - Video Capture SDK
  - .NET
  - Windows
  - Linux
primary_api_classes:
  - NvidiaEyeContactBlock
  - NvidiaEyeContactVideoEffect
  - NvidiaEyeContactSettings
  - NvidiaEyeContactGazeEventArgs
  - NvidiaEyeContactFace

---

# NVIDIA Eye Contact

[Media Blocks SDK .NET](https://www.visioforge.com/media-blocks-sdk-net){ .md-button .md-button--primary target="_blank" }

NVIDIA Eye Contact runs an AI model on an RTX GPU. In redirection mode it turns the eyes toward the camera, so a presenter reading notes or watching another window seems to look at the viewer. In estimation mode the picture stays as it is and you get the gaze direction and head pose of each face. The SDK runs it through `NvidiaEyeContactBlock` in Media Blocks pipelines and through `NvidiaEyeContactVideoEffect` in `VideoCaptureCoreX`.

Both modes report every frame through the `GazeEstimated` event. Redirection changes only the eyes; the rest of the frame passes through unchanged, and so do the frame size, frame rate and timestamps.

![The same frame before and after NVIDIA Eye Contact: on the left the man looks to the side, on the right his eyes are turned toward the camera](eye-contact-before-after.webp)

## Requirements

| Item | Requirement |
| --- | --- |
| OS | Windows x64, or Linux x64 with GStreamer 1.24 or later (Ubuntu 24.04 and newer) |
| GPU | NVIDIA RTX with Tensor Cores: Turing (RTX 20) or newer |
| Driver | 570.65 or later on Windows, 570.26 or later on Linux |
| NVIDIA runtime | NVIDIA AR SDK 1.2 with the `nvargazeredirection` feature and its models |
| SDK package | `VisioForge.CrossPlatform.Core.Windows.x64` or `VisioForge.CrossPlatform.Core.Linux.x64` |

The SDK packages don't include the NVIDIA runtime. Install it on every machine that runs the effect.

## Install the NVIDIA runtime

1. Download the NVIDIA AR SDK for Windows from NVIDIA NGC and unpack it, for example to `C:\NVIDIA\ARSDK`.
2. Create an NGC API key in your NGC account.
3. In PowerShell, install the gaze redirection feature. The script detects the GPU and downloads the matching models, along with the face detection and landmark features that gaze redirection needs:

```powershell
$Env:NGC_CLI_API_KEY = "<your-ngc-api-key>"
Set-ExecutionPolicy Bypass -Scope Process
cd C:\NVIDIA\ARSDK\features
.\install_feature.ps1 -features nvargazeredirection
```

4. Tell the SDK where the runtime is, in one of three ways:
    - set `SdkPath` in the settings to the SDK folder;
    - set the `NV_AR_SDK_PATH` environment variable to it;
    - install to the default folder, `%ProgramFiles%\NVIDIA Corporation\NVIDIA AR SDK`.

On Linux, unpack the NVIDIA AR SDK for Linux and install the feature with `features/install_feature.sh`. The default folder there is `/usr/local/ARSDK`. The distribution's GStreamer must also provide `libgstcuda-1.0` and the CUDA elements (`gstreamer1.0-plugins-bad` on Ubuntu).

The runtime loads once per process, from the first folder used. To use another folder, restart the application.

The NVIDIA AR SDK comes with its own NVIDIA license. Read it before you deploy, especially to servers or machines used by several people.

## Check availability

`CheckAvailability` loads the runtime, checks the GPU and driver, and runs the effect once on a test frame. Its status names what is missing:

| Status | Meaning |
| --- | --- |
| `Available` | The effect can run with these settings. |
| `PluginNotFound` | The SDK plugin or the GStreamer CUDA plugin (nvcodec) is missing: check the `VisioForge.CrossPlatform.Core` package for your platform, and on Linux GStreamer 1.24 or later with `libgstcuda-1.0`, the `gstreamer1.0-plugins-bad` package and `libcairo2`. |
| `RuntimeNotFound` | No NVIDIA AR SDK in the given or default folder. |
| `FeatureNotInstalled` | The runtime is there, but gaze redirection or one of the features it needs is not. Run `install_feature.ps1`. |
| `ModelNotFound` | The features are there, but their models are missing or were made for another GPU. Run `install_feature.ps1` again on this machine. |
| `GpuNotSupported` | No NVIDIA GPU or driver was found, or the GPU is older than Turing. |
| `DriverNotSupported` | The NVIDIA driver is too old. |
| `Error` | Another failure; `Message` has the details from NVIDIA. |

```csharp
var settings = new NvidiaEyeContactSettings
{
    SdkPath = @"C:\NVIDIA\ARSDK"
};

var availability = NvidiaEyeContactBlock.CheckAvailability(settings);
if (!availability.IsAvailable)
{
    Console.WriteLine($"{availability.Status}: {availability.Message}");
    return;
}
```

The check loads the model, which takes about a second. Run it once at startup, not for every pipeline. Pipelines already running the effect pause until the check has loaded the model.

## Modes

| Mode | Picture | Events |
| --- | --- | --- |
| `Redirection` (default) | Eyes turned toward the camera | Every frame |
| `Estimation` | Unchanged | Every frame |

You can switch the mode while the video plays. The new mode applies from the next frame, without reloading the model.

## Settings

| Property | Default | Notes |
| --- | --- | --- |
| `Mode` | `Redirection` | `Redirection` or `Estimation`. |
| `MultiPerson` | `false` | `false`: only the largest face is tracked and redirected. `true`: up to 8 faces, all of them redirected and reported. |
| `EyeSizeSensitivity` | 3 | From 2 to 5. Adjusts the redirection to the size of the eyes. |
| `EnableLookAway` | `false` | Makes the eyes look away from the camera now and then, so a long stare looks less fixed. |
| `LookAwayOffsetMax` | 5 | Largest look-away angle, 0 to 10 degrees. |
| `LookAwayIntervalMin` | 100 | Fewest frames between two look-aways, 1 to 600. |
| `LookAwayIntervalRange` | 250 | Random range added to that interval, 1 to 600 frames. |
| `HeadYawThresholdLow`, `HeadYawThresholdHigh` | 25, 30 | Head turn left or right, in degrees. |
| `HeadPitchThresholdLow`, `HeadPitchThresholdHigh` | 15, 25 | Head tilt up or down, in degrees. |
| `GazePitchThresholdLow`, `GazePitchThresholdHigh` | 20, 30 | Gaze up or down, in degrees. |
| `GazeYawThresholdLow`, `GazeYawThresholdHigh` | 20, 30 | Gaze left or right, in degrees. |
| `SdkPath` | null | NVIDIA AR SDK folder. Null uses `NV_AR_SDK_PATH`, then the default install folder. |

The thresholds set where redirection works. Up to the low value the eyes are fully redirected, between the low and high values the redirection fades out, and past the high value the eyes are left as they are. A person who turns away from the camera keeps their own eyes instead of staring at it. Each threshold is from 10 to 35 degrees, and the low value must be below the high one.

`Validate()` checks the values. The block constructor, `ApplySettings()` and the effect call it and throw `ArgumentOutOfRangeException` or `ArgumentException` with the name of the wrong property.

## Gaze events

`GazeEstimated` fires once per frame, including frames with no face. `NvidiaEyeContactGazeEventArgs` carries:

- `Timestamp`: the position of the frame in the stream.
- `FaceDetected`: `true` when at least one face was found.
- `Faces`: one `NvidiaEyeContactFace` per face. Without `MultiPerson` the list has at most one face.

Each `NvidiaEyeContactFace` has:

| Property | Meaning |
| --- | --- |
| `TrackId` | A number that stays with the same person from frame to frame. |
| `FaceBox` | The face rectangle in pixels of the frame. |
| `Confidence` | How sure the model is about the face landmarks, 0 to 1. |
| `GazePitch`, `GazeYaw` | The gaze angles in degrees: pitch up or down, yaw left or right. Both near 0 means the person looks at the camera. |
| `HeadPoseX`, `HeadPoseY`, `HeadPoseZ`, `HeadPoseW` | Head rotation as a unit quaternion in the OpenGL camera axes: X to the right, Y up, Z toward the viewer. |

`GazePitch` and `GazeYaw` are null when the model finds the face but not its gaze: the eyes are closed or covered, or the head is turned too far. They are either both null or both set.

The NVIDIA runtime doesn't number faces, so the SDK does. Each face takes the `TrackId` of the face in the previous frame whose rectangle it overlaps most; a face that overlaps none gets a new number. When two people pass close to each other, their numbers can swap. Numbering starts again at 1 after a seek or a restart.

The event is raised on a streaming thread. Copy what you need, pass it to the UI thread and return; don't block in the handler.

## Media Blocks pipeline

```mermaid
graph LR;
    SystemVideoSourceBlock-->NvidiaEyeContactBlock-->VideoRendererBlock;
```

```csharp
var pipeline = new MediaBlocksPipeline();

var camera = (await DeviceEnumerator.Shared.VideoSourcesAsync())[0];
var format = camera.GetHDVideoFormatAndFrameRate(out var frameRate);
var cameraSettings = new VideoCaptureDeviceSourceSettings(camera) { Format = format.ToFormat() };
cameraSettings.Format.FrameRate = frameRate;
var source = new SystemVideoSourceBlock(cameraSettings);

var eyeContact = new NvidiaEyeContactBlock(new NvidiaEyeContactSettings());
eyeContact.GazeEstimated += (s, e) =>
{
    foreach (var face in e.Faces)
    {
        if (face.GazePitch.HasValue)
        {
            Debug.WriteLine($"{e.Timestamp} #{face.TrackId}: pitch {face.GazePitch:F1}, yaw {face.GazeYaw:F1}");
        }
    }
};

var renderer = new VideoRendererBlock(pipeline, VideoView1);

pipeline.Connect(source.Output, eyeContact.Input);
pipeline.Connect(eyeContact.Output, renderer.Input);

await pipeline.StartAsync();
```

To record the result, connect the block output to an encoder and a sink, for example `H264EncoderBlock` with `NVENCH264EncoderSettings` and `MP4SinkBlock`. Audio doesn't go through the block and stays in sync with the video.

To change settings while the video plays, set them on `Settings` and call `ApplySettings()`:

```csharp
eyeContact.Settings.Mode = NvidiaEyeContactMode.Estimation;
eyeContact.ApplySettings();
```

A mode change applies from the next frame. Any other change loads the model again, and the video waits about half a second for it. Other pipelines running the effect in the same application pause for that load too, because the NVIDIA runtime serves one effect at a time. `SdkPath` is read only when the pipeline starts.

#### Block info

Name: NvidiaEyeContactBlock.

| Pin direction | Media type | Pins count |
| --- | :---: | :---: |
| Input video | Uncompressed video | 1 |
| Output video | Uncompressed video | 1 |

## VideoCaptureCoreX

The same effect works in `VideoCaptureCoreX`. Add it before capture starts and subscribe to its `GazeEstimated` event:

```csharp
var effect = new NvidiaEyeContactVideoEffect(new NvidiaEyeContactSettings());
effect.GazeEstimated += (s, e) => Debug.WriteLine($"{e.Timestamp}: {e.Faces.Count} face(s)");

await capture.Video_Effects_AddOrUpdateAsync(effect);
await capture.StartAsync();
```

To change a setting while capture runs, set it on `effect.Settings` and call `effect.OnUpdateCall()`.

## Troubleshooting

- Run `CheckAvailability` first. Its message names the folder it looked in and what is missing there.
- No faces in the events: the face has to be seen from the front or slightly from the side. Very dark or blurry video lowers `Confidence`, and faces below the model's confidence limit are not reported.
- The face is reported but the eyes are not redirected: the head or the gaze is past the high thresholds. Raise them if the camera sits far from the screen the person looks at.
- The first frame comes late: the model loads when the first frame arrives. Run `CheckAvailability` at startup to catch problems before the pipeline starts.

The NVIDIA Eye Contact Demo in the Media Blocks SDK WPF samples takes a camera or a file, switches modes while running and shows the gaze of each face.

## Platforms

Windows x64 and Linux x64 with an NVIDIA RTX GPU.
