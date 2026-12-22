---
title: NVIDIA Body Pose Estimation in C# .NET Video Pipelines
description: Track people and get 77 body, hand and foot joints in 2D or 3D on NVIDIA RTX GPUs with NvidiaBodyPoseBlock in Media Blocks SDK and VideoCaptureCoreX.
sidebar_label: Body Pose
tags:
  - Media Blocks SDK
  - Video Capture SDK
  - .NET
  - Windows
  - Linux
primary_api_classes:
  - NvidiaBodyPoseBlock
  - NvidiaBodyPoseVideoEffect
  - NvidiaBodyPoseSettings
  - NvidiaBodyPoseEventArgs
  - NvidiaBodyPosePerson
  - NvidiaBodyPoseJoint

---

# NVIDIA Body Pose

[Media Blocks SDK .NET](https://www.visioforge.com/media-blocks-sdk-net){ .md-button .md-button--primary target="_blank" }

NVIDIA Body Pose runs two AI models on an RTX GPU. One finds the people in each frame and gives each person a track number that follows them from frame to frame. The other estimates 77 joints per person: the spine, the head, the arms, every finger joint, the legs and the feet. In 2D mode you get each joint's position in pixels and a confidence. In 3D mode you also get its position in meters and its rotation, plus the person's rest pose and the root (pelvis) pose. The SDK runs it through `NvidiaBodyPoseBlock` in Media Blocks pipelines and through `NvidiaBodyPoseVideoEffect` in `VideoCaptureCoreX`.

The `PoseEstimated` event reports every frame. The block can also draw each person's box, bones and joints onto the video, one color per track number. With the overlay off, the video passes through unchanged.

## Requirements

| Item | Requirement |
| --- | --- |
| OS | Windows x64, or Linux x64 with GStreamer 1.24 or later (Ubuntu 24.04 and newer) |
| GPU | NVIDIA RTX with Tensor Cores: Turing (RTX 20) or newer |
| Driver | 570.65 or later on Windows, 570.26 or later on Linux |
| NVIDIA runtime | NVIDIA AR SDK 1.2 with the `nvar3dbodyposeestimation` and `nvarbodydetection` features and their models |
| SDK package | `VisioForge.CrossPlatform.Core.Windows.x64` or `VisioForge.CrossPlatform.Core.Linux.x64` |

The SDK packages don't include the NVIDIA runtime. Install it on every machine that runs the block.

## Install the NVIDIA runtime

1. Download the NVIDIA AR SDK for Windows from NVIDIA NGC and unpack it, for example to `C:\NVIDIA\ARSDK`.
2. Create an NGC API key in your NGC account.
3. In PowerShell, install both features. The script detects the GPU and downloads the matching models:

```powershell
$Env:NGC_CLI_API_KEY = "<your-ngc-api-key>"
Set-ExecutionPolicy Bypass -Scope Process
cd C:\NVIDIA\ARSDK\features
.\install_feature.ps1 -features nvar3dbodyposeestimation,nvarbodydetection
```

4. Tell the SDK where the runtime is, in one of three ways:
    - set `SdkPath` in the settings to the SDK folder;
    - set the `NV_AR_SDK_PATH` environment variable to it;
    - install to the default folder, `%ProgramFiles%\NVIDIA Corporation\NVIDIA AR SDK`.

On Linux, unpack the NVIDIA AR SDK for Linux and install the features with `features/install_feature.sh`. The default folder there is `/usr/local/ARSDK`. The distribution's GStreamer must also provide `libgstcuda-1.0` and the CUDA elements (`gstreamer1.0-plugins-bad` on Ubuntu).

The runtime loads once per process, from the first folder used. To use another folder, restart the application.

The NVIDIA AR SDK comes with its own NVIDIA license. Read it before you deploy, especially to servers or machines used by several people.

## Check availability

`CheckAvailability` loads the runtime, checks the GPU and driver, and runs both models once on a test frame. Its status names what is missing:

| Status | Meaning |
| --- | --- |
| `Available` | The block can run with these settings. |
| `PluginNotFound` | The SDK plugin or the GStreamer CUDA plugin (nvcodec) is missing: check the `VisioForge.CrossPlatform.Core` package for your platform, and on Linux GStreamer 1.24 or later with `libgstcuda-1.0` and the `gstreamer1.0-plugins-bad` package. |
| `RuntimeNotFound` | No NVIDIA AR SDK in the given or default folder. |
| `FeatureNotInstalled` | The runtime is there, but body pose estimation or body detection is not. Run `install_feature.ps1`. |
| `ModelNotFound` | The features are there, but their models are missing or were made for another GPU. Run `install_feature.ps1` again on this machine. |
| `GpuNotSupported` | No NVIDIA GPU or driver was found, or the GPU is older than Turing. |
| `DriverNotSupported` | The NVIDIA driver is too old. |
| `Error` | Another failure; `Message` has the details from NVIDIA. |

```csharp
var settings = new NvidiaBodyPoseSettings
{
    SdkPath = @"C:\NVIDIA\ARSDK"
};

var availability = NvidiaBodyPoseBlock.CheckAvailability(settings);
if (!availability.IsAvailable)
{
    Console.WriteLine($"{availability.Status}: {availability.Message}");
    return;
}
```

The check loads both models, which takes a few seconds, longer in 3D. Run it once at startup, not for every pipeline. Other NVIDIA AR effects already running in the application pause while it loads.

## Modes

| Mode | Results | Video delay |
| --- | --- | --- |
| `Pose2D` (default) | Joint positions in pixels with confidence | None |
| `Pose3D` | The 2D results plus 3D positions, rest pose, joint rotations and root pose | 119 frames |

In 3D the NVIDIA model answers a frame 119 frames after it receives it: about 4 seconds at 30 fps, 2.4 seconds at 50 fps. The block holds the video for those 119 frames, so each frame leaves the block together with its own pose and the overlay matches the picture. It reports the delay to the pipeline as latency, so sound stays in sync with the video. At the end of the stream it hands out the frames it still holds. The held frames stay in GPU memory, about 750 MB at 1080p.

A file with sound needs one more block in 3D. The audio reaches the muxer about 119 frames ahead of its video, and the muxer waits for the video. The source's short audio queues fill up, the source stops reading, and the pipeline stalls. Put a `QueueBlock` with no limits on the audio branch, so it holds the sound for the whole delay at any frame rate (119 frames last 4 seconds at 30 fps and 12 seconds at 10 fps):

```csharp
// No limits (0): the queue holds the audio while the video waits in the Body Pose block.
var audioQueue = new QueueBlock(new TeeQueueSettings { MaxSizeBuffers = 0, MaxSizeBytes = 0, MaxSizeTime = 0 });
pipeline.Connect(source.AudioOutput, audioQueue.Input);
pipeline.Connect(audioQueue.Output, audioEncoder.Input);
```

The delay counts as latency only when the video has a fixed frame rate. For video without one, the block logs a warning.

Because of the delay, 3D suits recordings and analysis better than a live preview. Use 2D when you need the result right away.

The mode is read when the pipeline starts. After a seek in 3D the block drops the results it still owes for frames from before the seek, so no frame gets the pose of another frame.

## Settings

| Property | Default | Notes |
| --- | --- | --- |
| `Mode` | `Pose2D` | `Pose2D` or `Pose3D`. Read when the pipeline starts. |
| `MaxPeople` | 0 | 0 estimates every detected person, up to 50. 1 to 50 keeps only that many of the largest people in each frame. Changes on the next frame. |
| `FocalLength` | 0 | The camera's focal length in pixels, which sets the scale of the 3D results. 0 uses the frame diagonal, as NVIDIA does. Changes on the next frame. |
| `DrawOverlay` | `false` | Draws each person's box, bones and joints onto the video. Changes on the next frame. |
| `SdkPath` | null | NVIDIA AR SDK folder. Null uses `NV_AR_SDK_PATH`, then the default install folder. |

`Validate()` checks the values. The block constructor, `ApplySettings()` and the effect call it and throw `ArgumentOutOfRangeException` with the name of the wrong property.

### GPU time

The pose model runs once per person, so the cost grows with the number of people. On an RTX 4070 Ti at 1080p:

| | 2D | 3D |
| --- | --- | --- |
| Detection, per frame | about 3 ms | about 3 ms |
| Pose, per person | about 14 ms | about 37 ms |
| 24 people in the frame | about 430 ms | about 900 ms |

A 720p frame costs about the same as a 1080p one. To keep a live source at full frame rate, limit the number of people with `MaxPeople`. Keeping only the largest people doesn't break the track numbers.

## Pose events

`PoseEstimated` fires once for every frame that leaves the block, including frames with nobody in them. `NvidiaBodyPoseEventArgs` carries:

- `Timestamp`: the position of the frame in the stream. In 3D the event comes 119 frames after the frame entered the block, but the timestamp is still the frame's own.
- `Mode`: the mode the results were estimated in.
- `People`: one `NvidiaBodyPosePerson` per person, largest first when `MaxPeople` limits them.

Each `NvidiaBodyPosePerson` has:

| Property | Meaning |
| --- | --- |
| `TrackId` | NVIDIA's tracking number. It stays with the same person while they stay in view. People who cross closely, or leave and come back, can get a new one. |
| `Box` | The person's rectangle in pixels of the frame. |
| `Keypoints` | 77 `NvidiaBodyPoseKeypoint` entries; the index is the `NvidiaBodyPoseJoint` value. `person[NvidiaBodyPoseJoint.LeftWrist]` gives one joint. |
| `RootTranslation`, `RootRotation` | 3D only: where the pelvis is and how the body is turned. Null in 2D. |

Each `NvidiaBodyPoseKeypoint` has:

| Property | Meaning |
| --- | --- |
| `Joint` | Which joint it is. |
| `X`, `Y` | Position in pixels from the top-left corner of the frame. A hidden joint still gets a position: the model's guess. |
| `Confidence` | About 0 to 1, sometimes slightly above 1. A hidden or guessed joint has a low value. |
| `Position3D` | 3D only: position in meters. |
| `RestPosition` | 3D only: the joint's position in the person's rest pose, in meters. |
| `Rotation` | 3D only: the joint rotation as a unit quaternion (X, Y, Z, W). |

The 3D axes are those of the camera: X to the right, Y down, Z away from the camera. The distances come from the frame and `FocalLength`, not from a calibration, so treat them as estimates. Setting the camera's real focal length in pixels brings them closer to the real scale.

The event is raised on a streaming thread. Copy what you need, pass it to the UI thread and return; don't block in the handler.

### Joints

The joints follow NVIDIA's 77-point layout. Left and right are the person's own: someone facing the camera has their left arm on the right side of the image.

| Values | Joints |
| --- | --- |
| 0 to 10 | `Pelvis`, `Spine1`, `Spine2`, `Spine3`, `Neck1`, `Neck2`, `Head`, `HeadTop`, `HeadCenter`, `HeadLeft`, `HeadRight` |
| 11 to 14 | `LeftClavicle`, `LeftShoulder`, `LeftElbow`, `LeftWrist` |
| 15 to 38 | Left hand: `LeftThumb1` to `LeftThumb4`, then `LeftIndex1` to `LeftIndex5`, `LeftMiddle1` to 5, `LeftRing1` to 5, `LeftPinky1` to 5 |
| 39 to 42 | `RightClavicle`, `RightShoulder`, `RightElbow`, `RightWrist` |
| 43 to 66 | Right hand, in the same order as the left |
| 67 to 71 | `LeftHip`, `LeftKnee`, `LeftAnkle`, `LeftFoot`, `LeftToe` |
| 72 to 76 | `RightHip`, `RightKnee`, `RightAnkle`, `RightFoot`, `RightToe` |

Finger joints are numbered from the wrist outward, and the last one is the tip. The spine runs from `Pelvis` to `Head`, and the four head points hang from `Head`. Each arm runs from `Spine3` through the clavicle, shoulder and elbow to the wrist, and every finger starts at its wrist. Each leg runs from `Pelvis` through the hip, knee, ankle and foot to the toe.

## Overlay

With `DrawOverlay` on, the block draws on the GPU before the frame leaves it: the person's box, a line for every bone and a dot for every joint. Line width and dot size follow the frame height.

Each person gets one of ten colors, chosen by track number, so a person keeps their color while they are tracked. As in NVIDIA's own sample, a joint is drawn only when its confidence is above 0 and it lies inside the box grown by a quarter on each side. The overlay draws no text.

## Media Blocks pipeline

```mermaid
graph LR;
    SystemVideoSourceBlock-->NvidiaBodyPoseBlock-->VideoRendererBlock;
```

```csharp
var pipeline = new MediaBlocksPipeline();

var camera = (await DeviceEnumerator.Shared.VideoSourcesAsync())[0];
var format = camera.GetHDVideoFormatAndFrameRate(out var frameRate);
var cameraSettings = new VideoCaptureDeviceSourceSettings(camera) { Format = format.ToFormat() };
cameraSettings.Format.FrameRate = frameRate;
var source = new SystemVideoSourceBlock(cameraSettings);

var bodyPose = new NvidiaBodyPoseBlock(new NvidiaBodyPoseSettings { MaxPeople = 4, DrawOverlay = true });
bodyPose.PoseEstimated += (s, e) =>
{
    foreach (var person in e.People)
    {
        var wrist = person[NvidiaBodyPoseJoint.RightWrist];
        var head = person[NvidiaBodyPoseJoint.Head];
        if (wrist.Confidence > 0.5 && wrist.Y < head.Y)
        {
            Debug.WriteLine($"{e.Timestamp} #{person.TrackId} raised the right hand");
        }
    }
};

var renderer = new VideoRendererBlock(pipeline, VideoView1);

pipeline.Connect(source.Output, bodyPose.Input);
pipeline.Connect(bodyPose.Output, renderer.Input);

await pipeline.StartAsync();
```

To record the result, connect the block output to an encoder and a sink, for example `H264EncoderBlock` with `NVENCH264EncoderSettings` and `MP4SinkBlock`. Audio doesn't go through the block and stays in sync with the video in both modes. In 3D a file with sound also needs the audio queue described under [Modes](#modes).

To change settings while the video plays, set them on `Settings` and call `ApplySettings()`:

```csharp
bodyPose.Settings.MaxPeople = 1;
bodyPose.Settings.DrawOverlay = false;
bodyPose.ApplySettings();
```

`MaxPeople`, `FocalLength` and `DrawOverlay` apply from the next frame. `Mode` and `SdkPath` are read only when the pipeline starts.

#### Block info

Name: NvidiaBodyPoseBlock.

| Pin direction | Media type | Pins count |
| --- | :---: | :---: |
| Input video | Uncompressed video | 1 |
| Output video | Uncompressed video | 1 |

## VideoCaptureCoreX

The same effect works in `VideoCaptureCoreX`. Add it before capture starts and subscribe to its `PoseEstimated` event:

```csharp
var effect = new NvidiaBodyPoseVideoEffect(new NvidiaBodyPoseSettings { DrawOverlay = true });
effect.PoseEstimated += (s, e) => Debug.WriteLine($"{e.Timestamp}: {e.People.Count} people");

await capture.Video_Effects_AddOrUpdateAsync(effect);
await capture.StartAsync();
```

To change a setting while capture runs, set it on `effect.Settings` and call `effect.OnUpdateCall()`.

## Export to JSON

The SDK doesn't write pose files itself; the event carries everything you need to write your own. The NVIDIA Body Pose Demo writes one JSON object per frame (JSON Lines) in the format of NVIDIA's BodyPose3DApp sample, with the frame timestamp and the joint names added:

```json
{"frame_id": 0, "timestamp_ms": 0, "keypoint_names": ["Pelvis", "Spine1", "..."],
 "detections": [{"tracking_id": 1, "bbox": [742, 138, 296, 890],
   "keypoints_2d": [[889.4, 568.1], "..."], "keypoints_confidence": [0.98, "..."],
   "keypoints_3d": [[0.02, 0.11, 4.37], "..."], "rest_pose": [[0, 0, 0], "..."],
   "joint_rotations": [[0.01, -0.12, 0.02, 0.99], "..."],
   "root_pose": {"rotation": [0.01, -0.12, 0.02, 0.99], "translation": [0.02, 0.11, 4.37]}}]}
```

The 3D fields appear only in 3D mode. The example is wrapped to fit the page; in the file each frame is one line.

## Troubleshooting

- Run `CheckAvailability` first. Its message names the folder it looked in and what is missing there.
- `FeatureNotInstalled` with body pose installed: body detection is a separate feature. Install both.
- The video stutters with many people in the frame: the GPU can't estimate them all in time. Lower `MaxPeople` or use 2D.
- In 3D the first frame arrives seconds after the start: that's the 119-frame delay plus loading the models.
- A 3D recording of a file with sound stops after a few seconds: add the audio `QueueBlock` described under [Modes](#modes).
- With a live microphone in 3D, GStreamer may log `Can't record audio fast enough` once while the block starts. The recording keeps both tracks.
- 3D distances look too large or too small: set `FocalLength` to the camera's focal length in pixels.

The NVIDIA Body Pose Demo in the Media Blocks SDK WPF samples takes a camera or a file, shows the skeletons and a readout per person, records to MP4 and exports the poses to JSONL.

## Platforms

Windows x64 and Linux x64 with an NVIDIA RTX GPU.
