---
title: Media Blocks SDK Sources — Webcam, File, RTSP, Screen in C#
description: Connect any input to a Media Blocks pipeline — webcams, video files, RTSP, RTMP, SRT, NDI, Decklink, screen, virtual. C# / .NET device enumeration API.
sidebar_label: Sources
tags:
  - Media Blocks SDK
  - .NET
  - Windows
  - macOS
  - Linux
  - Android
  - iOS
  - Capture
  - Streaming
  - USB
  - UVC
primary_api_classes:
  - VideoRendererBlock
  - MediaBlocksPipeline
  - AudioRendererBlock
  - UniversalSourceBlock
  - PlaylistSourceBlock
  - DeviceEnumerator
  - AndroidUVCSourceBlock

---

# Source Blocks - VisioForge Media Blocks SDK .NET

[Media Blocks SDK .NET](https://www.visioforge.com/media-blocks-sdk-net){ .md-button .md-button--primary target="_blank" }

Source blocks provide data to the pipeline and are typically the first blocks in any media processing chain. VisioForge Media Blocks SDK .NET provides a comprehensive collection of source blocks for various inputs including hardware devices, files, networks, and virtual sources.

File sources such as `ImageVideoSourceSettings` and `DemuxerSourceSettings` accept a local path or a `file:` URI, including `file:///`, `file://localhost/`, and `file:/` forms. URI escapes such as `%20` are decoded when the local file is opened. `FilenameHelper.FileUriToLocalPath` converts these URIs to paths for applications that need to pass them to .NET file APIs, leaving other strings unchanged.

!!! tip "AI coding agents: use the VisioForge MCP server"

    Building this with **Claude Code**, **Cursor**, or another AI coding agent?
    Connect to the public [VisioForge MCP server](../../general/mcp-server-usage.md)
    at `https://mcp.visioforge.com/mcp` for structured API lookups, runnable
    code samples, and deployment guides — more accurate than grepping
    `llms.txt`. No authentication required.

    Claude Code: `claude mcp add --transport http visioforge-sdk https://mcp.visioforge.com/mcp`

## Hardware Source Blocks

### System Video Source

SystemVideoSourceBlock is used to access webcams and other video capture devices.

#### Block info

Name: SystemVideoSourceBlock.

| Pin direction | Media type | Pins count |
| --- | :---: | :---: |
| Output video | uncompressed video | 1 |

#### Enumerate available devices

Use the `DeviceEnumerator.Shared.VideoSourcesAsync()` method to get a list of available devices and their specifications: available resolutions, frame rates, and video formats.
This method returns a list of `VideoCaptureDeviceInfo` objects. Each `VideoCaptureDeviceInfo` object provides detailed information about a capture device.

#### The sample pipeline

```mermaid
graph LR;
    SystemVideoSourceBlock-->VideoRendererBlock;
```

#### Sample code

```csharp
// create pipeline
var pipeline = new MediaBlocksPipeline();

// create video source
VideoCaptureDeviceSourceSettings videoSourceSettings = null;

// select the first device
var device = (await DeviceEnumerator.Shared.VideoSourcesAsync())[0];
if (device != null)
{
    // select the first format (maybe not the best, but it is just a sample)
    var formatItem = device.VideoFormats[0];
    if (formatItem != null)
    {
        videoSourceSettings = new VideoCaptureDeviceSourceSettings(device)
        {
            Format = formatItem.ToFormat()
        };

        // select the first frame rate
        if (formatItem.FrameRateList.Count > 0)
        {
            videoSourceSettings.Format.FrameRate = formatItem.FrameRateList[0];
        }
    }
}

// create video source block using the selected device and format
var videoSource = new SystemVideoSourceBlock(videoSourceSettings);

// create video renderer block
var videoRenderer = new VideoRendererBlock(pipeline, VideoView1);

// connect blocks
pipeline.Connect(videoSource.Output, videoRenderer.Input);

// start pipeline
await pipeline.StartAsync();
```

#### Sample applications

- [Simple Video Capture Demo (WPF)](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Blocks%20SDK/WPF/CSharp/Simple%20Capture%20Demo)

#### Remarks

You can specify an API to use during the device enumeration (refer to the `VideoCaptureDeviceAPI` enum description under `SystemVideoSourceBlock` for typical values). Android and iOS platforms have only one API, while Windows and Linux have multiple APIs.

On Android this block enumerates cameras through Camera2, which sees a USB camera attached over OTG only on devices whose vendor ships the External Camera HAL - and many phones do not. To capture from a USB camera on Android, use the [USB (UVC) Camera Source Block](#usb-uvc-camera-source-block) instead.

On Android 9 and later, many phones hide their ultra-wide and telephoto lenses behind one logical camera that switches lenses as the zoom changes. The device list then also contains each such lens as its own camera, after the cameras the phone lists itself: `LensType` tells them apart (`MultiCamera` for the logical camera, `Wide`, `UltraWide` or `Telephoto` for a lens, judged by its focal length against the main lens of its side, `Unknown` when the camera does not report what tells it or is an external USB camera; Android and iOS only), and `PhysicalCameraId` names the lens. Pick that camera like any other to capture through that one lens, with its own video sizes. It zooms by cropping that lens where the phone allows a crop per lens; otherwise `Camera2Capabilities.MaxDigitalZoom` is 1:

```csharp
var cameras = await DeviceEnumerator.Shared.VideoSourcesAsync();
var ultraWide = cameras.FirstOrDefault(c => c.LensType == VideoCaptureLensType.UltraWide);
```

On Android 10 and later, a phone that does not stream a lens on its own fails the start with an error that says so.

On iOS the device list contains the ultra-wide, telephoto and multi-camera back devices too, after the back and front wide-angle cameras. `LensType` is the camera's own device type: `Wide`, `UltraWide`, `Telephoto`, `MultiCamera` for a dual or triple camera, `Unknown` for an external camera on an iPad. The same code picks the ultra-wide lens on both platforms.

#### Platforms

Windows, macOS, Linux, iOS, Android.

### System Audio Source

SystemAudioSourceBlock is used to access mics and other audio capture devices.

#### Block info

Name: SystemAudioSourceBlock.

| Pin direction | Media type | Pins count |
| --- | :---: | :---: |
| Output audio | uncompressed audio | 1 |

#### Enumerate available devices

Use the `DeviceEnumerator.Shared.AudioSourcesAsync()` method call to get a list of available devices and their specifications.

During device enumeration, you can get the list of available devices and their specifications. You can select the device and its format to create the source settings.

#### The sample pipeline

```mermaid
graph LR;
    SystemAudioSourceBlock-->AudioRendererBlock;
```

#### Sample code

```csharp
// create pipeline
var pipeline = new MediaBlocksPipeline();

// create audio source block
IAudioCaptureDeviceSourceSettings audioSourceSettings = null;

// select first device
var device = (await DeviceEnumerator.Shared.AudioSourcesAsync())[0];
if (device != null)
{
    // select first format
    var formatItem = device.Formats[0];
    if (formatItem != null)
    {
        audioSourceSettings = device.CreateSourceSettings(formatItem.ToFormat());
    }    
}

// create audio source block using selected device and format
var audioSource = new SystemAudioSourceBlock(audioSourceSettings);

// create audio renderer block  
var audioRenderer = new AudioRendererBlock();

// connect blocks
pipeline.Connect(audioSource.Output, audioRenderer.Input);

// start pipeline
await pipeline.StartAsync();
```

#### Capture audio from speakers (loopback)

`LoopbackAudioCaptureDeviceSourceSettings` is available only on Windows; on Linux, record the monitor source of an output instead (see the end of this section). On Windows, use the `LoopbackAudioCaptureDeviceSourceSettings` class to create the source settings for loopback audio capture.

WASAPI2 is used as the default API for loopback audio capture. You can specify the API to use during device enumeration.

```csharp
// create pipeline
var pipeline = new MediaBlocksPipeline();

// create audio source block
var deviceItem = (await DeviceEnumerator.Shared.AudioOutputsAsync(AudioOutputDeviceAPI.WASAPI2)).FirstOrDefault();
if (deviceItem == null)
{
    return;
}

var audioSourceSettings = new LoopbackAudioCaptureDeviceSourceSettings(deviceItem);
var audioSource = new SystemAudioSourceBlock(audioSourceSettings);

// create audio renderer block  
var audioRenderer = new AudioRendererBlock();

// connect blocks
pipeline.Connect(audioSource.Output, audioRenderer.Input);

// start pipeline
await pipeline.StartAsync();
```

WASAPI2 also lists every output device among the audio sources, with `AudioCaptureDeviceInfo.IsLoopback` set. Such an entry from `DeviceEnumerator.Shared.AudioSourcesAsync(AudioCaptureDeviceAPI.WASAPI2)` turned into settings with `CreateSourceSettings()` and passed to `SystemAudioSourceBlock` records what that output plays, the same as `LoopbackAudioCaptureDeviceSourceSettings`. On Linux, `IsLoopback` is also set on the monitor sources of PulseAudio outputs (and of PipeWire through its PulseAudio server), which record what the system plays: take one from `DeviceEnumerator.Shared.AudioSourcesAsync(AudioCaptureDeviceAPI.Pulse)` with `d => d.IsLoopback` and pass the result of its `CreateSourceSettings()` to `SystemAudioSourceBlock`. `IsLoopback`, and recording from these WASAPI2 entries, came in the first release after 2026.11.21; with older releases, use `LoopbackAudioCaptureDeviceSourceSettings` on Windows and pick the Linux monitor by its name, which the sound server translates into the system language.

#### Sample applications

- [Audio Capture Demo](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Blocks%20SDK/WPF/CSharp/Audio%20Capture%20Demo)
- [Simple Capture Demo](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Blocks%20SDK/WPF/CSharp/Simple%20Capture%20Demo)

#### Remarks

You can specify an API to use during the device enumeration. Android and iOS platforms have only one API, while Windows and Linux have multiple APIs.

On Windows, WASAPI (1) capture endpoints (`wasapisrc`) are left out of the device lists by default because they describe the same physical endpoints as the WASAPI2 ones. Set `DeviceEnumerator.Shared.LegacyWasapiDeviceProviderEnabled = true` before enumerating to list them as well, and any later change re-enumerates on the next read - the entries then carry the `[WASAPI]` tag, distinct from `[WASAPI2]`. To capture from one, pass the enumerated device to `WASAPIAudioCaptureDeviceSourceSettings`.

#### Platforms

Windows, macOS, Linux, iOS, Android.

### ASIO Source Block

`ASIOSourceBlock` captures audio from a Steinberg ASIO device with a selected set of input channels and buffer size.

Use it for professional and multi-input audio interfaces: ASIO reaches the driver directly, with a buffer size you choose for low latency, and lets you take individual inputs - for example only the microphone on input 3 - instead of the stereo pair Windows exposes. For an ordinary sound card or a USB headset, `SystemAudioSourceBlock` with WASAPI is simpler and needs no extra driver.

#### Block info

Name: ASIOSourceBlock.

| Pin direction | Media type | Pins count |
| --- | :---: | :---: |
| Output audio | uncompressed audio | 1 |

#### Enumerate available devices

`ASIOSourceBlock.GetDevicesAsync()` returns the ASIO inputs - the same list as `DeviceEnumerator.Shared.AudioSourcesAsync(AudioCaptureDeviceAPI.ASIO)`. `ASIOSourceBlock.IsAvailable()` reports whether the ASIO plugin is present.

#### Sample code

```csharp
var pipeline = new MediaBlocksPipeline();

// ASIO inputs come from the regular device enumerator, filtered by API
var device = (await ASIOSourceBlock.GetDevicesAsync())[0];

var source = new ASIOSourceBlock(new ASIOSourceSettings(device)
{
    Channels = new[] { 0, 1 }, // zero-based; null or empty opens every channel
    BufferSize = 0,             // 0 = the driver's preferred buffer size
});

var renderer = new AudioRendererBlock();
pipeline.Connect(source.Output, renderer.Input);

await pipeline.StartAsync();
```

#### Remarks

- `Channels` takes zero-based input channel indices in ascending order. An index the device does not have stops the start with an error instead of silently opening every channel.
- `BufferSize` is in samples; 0 uses the driver's preferred size. A size outside the driver's range or granularity stops the start with an error.
- An ASIO device can also be passed to `SystemAudioSourceBlock` through `device.CreateSourceSettings(format)`, and to Video Capture SDK .NET (`VideoCaptureCoreX`):

```csharp
var device = (await DeviceEnumerator.Shared.AudioSourcesAsync(AudioCaptureDeviceAPI.ASIO))[0];
videoCapture.Audio_Source = device.CreateSourceSettingsVC();
```

- The device opens at the rate and sample format its driver runs at; the SDK converts them for the next block.

#### Platforms

Windows. Requires the `VisioForge.CrossPlatform.Core.Windows.Adds.x64` package and an installed ASIO driver.

### Basler Source Block

The Basler source block supports Basler USB3 Vision and GigE cameras.
The Pylon SDK or Runtime should be installed to use the camera source.

#### Block info

Name: BaslerSourceBlock.

| Pin direction   |      Media type      | Pins count  |
|-----------------|:--------------------:|:-----------:|
| Output video    |     Uncompressed     |      1      |

#### The sample pipeline

```mermaid
graph LR;
    BaslerSourceBlock-->VideoRendererBlock;
```

#### Sample code

```csharp
var pipeline = new MediaBlocksPipeline();

// get Basler source info by enumerating sources
var sources = await DeviceEnumerator.Shared.BaslerSourcesAsync();
var sourceInfo = sources[0];

// create Basler source    
var source = new BaslerSourceBlock(new BaslerSourceSettings(sourceInfo));

// create video renderer for VideoView
var videoRenderer = new VideoRendererBlock(pipeline, VideoView1);

// connect
pipeline.Connect(source.Output, videoRenderer.Input);

// start
await pipeline.StartAsync();
```

#### Sample applications

- [Basler Source Demo (WPF)](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Blocks%20SDK/WPF/CSharp/Basler%20Source%20Demo)

#### Platforms

Windows (x64). Windows on Arm and 32-bit (x86) apps are not supported: on Windows, Basler pylon SDK supports x64 only. On Linux and macOS, use the [GenICam Source Block](#genicam-source-block).

### Spinnaker/FLIR Source Block

The Spinnaker/FLIR source supports connection to FLIR cameras using Spinnaker SDK.

To use the `SpinnakerSourceBlock`, you first need to enumerate available Spinnaker cameras and then configure the source using `SpinnakerSourceSettings`.

#### Enumerate Devices & `SpinnakerCameraInfo`

Use `DeviceEnumerator.Shared.SpinnakerSourcesAsync()` to get a list of `SpinnakerCameraInfo` objects. Each `SpinnakerCameraInfo` provides details about a detected camera:

- `Name` (string): Unique identifier or name of the camera. Often a serial number or model-serial combination.
- `NetworkInterfaceName` (string): Name of the network interface if it's a GigE camera.
- `Vendor` (string): Camera vendor name.
- `Model` (string): Camera model name.
- `SerialNumber` (string): Camera's serial number.
- `FirmwareVersion` (string): Camera's firmware version.
- `SensorSize` (`Size`): Reports the sensor dimensions (Width, Height). You might need to call a method on `SpinnakerCameraInfo` like `ReadInfo()` (if available, or implied by enumeration) to populate this.
- `WidthMax` (int): Maximum sensor width.
- `HeightMax` (int): Maximum sensor height.

You select a `SpinnakerCameraInfo` object from the list to initialize `SpinnakerSourceSettings`.

#### Settings

The `SpinnakerSourceBlock` is configured using `SpinnakerSourceSettings`. Key properties:

- `Name` (string): The name of the camera (from `SpinnakerCameraInfo.Name`) to use.
- `Region` (`Rect`): The frame size to capture from the camera sensor — pass `new Rect(0, 0, width, height)`. The X and Y offset is not applied yet: the camera keeps the offset it already has, and a non-zero X or Y is reported as a warning.
- `FrameRate` (`VideoFrameRate`): The desired frame rate, a whole number of frames per second (a fractional rate such as 29.97 is refused). Empty keeps the camera's own rate.
- `PixelFormat` (`SpinnakerPixelFormat` enum): The desired pixel format (`RGB` or `GRAY8`). Default `RGB`.
- `OffsetX` (int): X offset for the ROI on the sensor (default 0). Not applied yet; a non-zero value is reported as a warning.
- `OffsetY` (int): Y offset for the ROI on the sensor (default 0). Not applied yet; a non-zero value is reported as a warning.
- `ExposureMinimum` (int): Minimum exposure time for auto-exposure algorithm (microseconds, e.g., 10-29999999). Default 0 (auto/camera default).
- `ExposureMaximum` (int): Maximum exposure time for auto-exposure algorithm (microseconds). Default 0 (auto/camera default).
- `ShutterType` (`SpinnakerSourceShutterType?`): Type of shutter (e.g., `Rolling`, `Global`). Default `null` (the camera's own shutter mode).

Constructor:
`SpinnakerSourceSettings(string name, Rect region, VideoFrameRate frameRate, SpinnakerPixelFormat pixelFormat = SpinnakerPixelFormat.RGB)`

#### Block info

Name: SpinnakerSourceBlock.

| Pin direction | Media type | Pins count |
| --- | :---: | :---: |
| Output video | various | one or more |

#### The sample pipeline

`SpinnakerSourceBlock:Output` &#8594;  `VideoRendererBlock`

#### Sample code

```csharp
var pipeline = new MediaBlocksPipeline();

var sources = await DeviceEnumerator.Shared.SpinnakerSourcesAsync();
var sourceSettings = new SpinnakerSourceSettings(sources[0].Name, new VisioForge.Core.Types.Rect(0, 0, 1280, 720), new VideoFrameRate(10)); 

var source = new SpinnakerSourceBlock(sourceSettings);

var videoRenderer = new VideoRendererBlock(pipeline, VideoView1);
pipeline.Connect(source.Output, videoRenderer.Input);

await pipeline.StartAsync();
```

#### Requirements

- Spinnaker SDK installed.

#### Platforms

Windows (x64). Windows on Arm and 32-bit (x86) apps are not supported: on Windows, Teledyne Spinnaker SDK supports x64 only.

### Allied Vision Source Block

The Allied Vision Source Block enables integration with Allied Vision cameras using the Vimba SDK. It allows capturing video streams from these industrial cameras.

#### Block info

Name: AlliedVisionSourceBlock.

| Pin direction | Media type         | Pins count |
|---------------|:--------------------:|:----------:|
| Output video  | Uncompressed video | 1          |

#### The sample pipeline

```mermaid
graph LR;
    AlliedVisionSourceBlock-->VideoRendererBlock;
```

#### Sample code

```csharp
var pipeline = new MediaBlocksPipeline();

// Enumerate Allied Vision cameras
var alliedVisionCameras = await DeviceEnumerator.Shared.AlliedVisionSourcesAsync();
if (alliedVisionCameras.Count == 0)
{
    Console.WriteLine("No Allied Vision cameras found.");
    return;
}

var cameraInfo = alliedVisionCameras[0]; // Select the first camera

// Create Allied Vision source settings
// Width, height, x, y are optional and depend on whether you want to set a specific ROI
// If null, it might use default/full sensor resolution. Camera.ReadInfo() should be called.
cameraInfo.ReadInfo(); // Ensure camera info like Width/Height is read

var alliedVisionSettings = new AlliedVisionSourceSettings(
    cameraInfo,
    width: cameraInfo.Width, // Or a specific ROI width
    height: cameraInfo.Height // Or a specific ROI height
);

// Optionally configure other settings
alliedVisionSettings.ExposureAuto = VmbSrcExposureAutoModes.Continuous;
alliedVisionSettings.Gain = 10; // Example gain value

var alliedVisionSource = new AlliedVisionSourceBlock(alliedVisionSettings);

// Create video renderer
var videoRenderer = new VideoRendererBlock(pipeline, VideoView1); // Assuming VideoView1 is your display control

// Connect blocks
pipeline.Connect(alliedVisionSource.Output, videoRenderer.Input);

// Start pipeline
await pipeline.StartAsync();
```

#### Requirements

- Allied Vision Vimba SDK must be installed.

#### Sample applications

- Refer to samples demonstrating industrial camera integration if available.

#### Platforms

Windows (x64). Windows on Arm and 32-bit (x86) apps are not supported: on Windows, Allied Vision Vimba X SDK supports x64 only. On Linux and macOS the SDK can load an installed Vimba X, but this is not tested and no `vmbsrc` plugin ships there; use the [GenICam Source Block](#genicam-source-block).

### Intel RealSense Source Block

The Intel RealSense Source Block captures the color, depth and infrared streams of an Intel RealSense depth camera (D400 series, such as the D435) through librealsense. Each enabled stream gets its own output pad. Depth is delivered as a colorized RGB image, ready to display or encode, or as raw 16-bit values (`GRAY16_LE`); `AlignDepthToColor` maps depth onto the color image so that the same pixel shows the same point in both. `GetDistance(x, y)` returns the distance in meters at a pixel of the latest depth frame.

#### Block info

Name: RealSenseSourceBlock.

| Pin direction | Media type | Pins count |
|---------------|:----------:|:----------:|
| Output video (color) | Uncompressed video, RGB | 0 or 1 |
| Output video (depth) | Uncompressed video, RGB or GRAY16_LE | 0 or 1 |
| Output video (infrared) | Uncompressed video, GRAY8 | 0 or 1 |

#### The sample pipeline

```mermaid
graph LR;
    RealSenseSourceBlock-- color -->VideoRendererBlock1;
    RealSenseSourceBlock-- depth -->VideoRendererBlock2;
```

#### Sample code

```csharp
var pipeline = new MediaBlocksPipeline();

// Find the connected cameras and the modes they report.
var cameras = await RealSenseSourceBlock.EnumerateDevicesAsync();
var camera = cameras[0];

// Open color, depth and the left infrared imager at 640x480, 30 fps.
var settings = new RealSenseSourceSettings(camera.SerialNumber)
{
    Color = camera.FindProfile(RealSenseStreamType.Color, 640, 480, 30),
    Depth = camera.FindProfile(RealSenseStreamType.Depth, 640, 480, 30),
    Infrared = camera.FindProfile(RealSenseStreamType.Infrared, 640, 480, 30, 1),
    AlignDepthToColor = true,
    DepthMode = RealSenseDepthMode.Colorized,
};

var realSense = new RealSenseSourceBlock(settings);

// Show color and the colorized depth.
pipeline.Connect(realSense.ColorOutput, new VideoRendererBlock(pipeline, VideoView1) { IsSync = false }.Input);
pipeline.Connect(realSense.DepthOutput, new VideoRendererBlock(pipeline, VideoView2) { IsSync = false }.Input);

await pipeline.StartAsync();

// Later, while frames flow (a timer, an event): the distance in meters at the center of the aligned depth frame.
// It reads 0 until the first depth frame has arrived.
float meters = realSense.GetDistance(320, 240);
```

The stream modes come from the camera: `RealSenseDeviceInfo.Profiles` lists every color, depth and infrared mode it reports, and `FindProfile` returns null for a mode it does not support. With `DepthMode = RealSenseDepthMode.Raw`, multiply a depth value by `DepthScale` to get meters. An output that is not connected is discarded.

#### Requirements

- Windows: the `VisioForge.CrossPlatform.RealSense.Windows.x64` NuGet package for an x64 application, or `VisioForge.CrossPlatform.RealSense.Windows.arm64` for a native ARM64 one (librealsense 2.59.2). No RealSense driver is needed: Windows 10 and 11 open the camera with the built-in USB video driver.
- Linux: librealsense 2.58 or a later 2.x, installed from the RealSense apt repository. The block loads `librealsense2.so`, which the `librealsense2-dev` package provides; the packages also install the udev rules that give a user access to the camera. The `librealsense2-dkms` kernel patches are not needed.

```bash
sudo mkdir -p /etc/apt/keyrings
curl -sSf https://librealsense.realsenseai.com/Debian/librealsenseai.asc | gpg --dearmor | sudo tee /etc/apt/keyrings/librealsenseai.gpg > /dev/null
echo "deb [signed-by=/etc/apt/keyrings/librealsenseai.gpg] https://librealsense.realsenseai.com/Debian/apt-repo $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/librealsense.list
sudo apt-get update
sudo apt-get install librealsense2-dev
```

#### Platforms

Windows (x64), Linux (x64).

Step-by-step guide: [Intel RealSense depth camera in C# .NET](../Guides/realsense-depth-camera-csharp.md) — listing cameras, color and depth preview, distance at a pixel, recording depth to MP4.

### Blackmagic Decklink Source Block

For information about Decklink sources, see [Decklink](../Decklink/index.md).

## File Source Blocks

### Universal Source Block

A universal source that reads a media file or network stream, demuxes it and decodes every track it renders into an output of its own, providing uncompressed data to the connected blocks.

The block supports MP4, WebM, AVI, TS, MKV, MP3, AAC, M4A and many other formats, from local files and from HTTP(S), HLS, DASH, RTSP, RTMP, SRT, UDP, NDI and WebDAV sources. If the FFMPEG redist is available, every decoder in FFMPEG is also supported.

#### Settings

The `UniversalSourceBlock` is configured through `UniversalSourceSettings`. Create the settings with the static factory method `await UniversalSourceSettings.CreateAsync(...)`, which also reads the media information, then build the block: `new UniversalSourceBlock(settings)`.

- **URI/Filename**:
  - `UniversalSourceSettings.CreateAsync(string filename, bool renderVideo = true, bool renderAudio = true, bool renderSubtitle = false)`: Creates settings from a local file path or a URI string (`scheme://` or `data:`). A URL given as a string skips the media information; an address `System.Uri` cannot parse (`srt://:8888` listens on port 8888) and a WebDAV path (`\\server@SSL\...`) work too.
  - `UniversalSourceSettings.CreateAsync(System.Uri uri, bool renderVideo = true, bool renderAudio = true, bool renderSubtitle = false)`: Creates settings from a `System.Uri` (a file URI or a network URI). For iOS, a `Foundation.NSUrl` is used.
  - The `renderVideo`, `renderAudio`, `renderSubtitle` booleans control which streams are processed. The `CreateAsync` method may update these based on actual stream availability in the media file/stream if `ignoreMediaInfoReader` is `false` (default); with `ignoreMediaInfoReader: true` the block plays the first video, audio and subtitle streams the flags ask for.
- `StartPosition` (`TimeSpan?`): Sets the starting position for playback.
- `StopPosition` (`TimeSpan?`): Sets the stopping position for playback.
- `VideoCustomFrameRate` (`VideoFrameRate?`): If set, video frames will be dropped or duplicated to match this custom frame rate.
- `DisableHWDecoders` (bool, default `false`; `CreateAsync` sets `true` on Android): Decode video in software only. Otherwise a hardware decoder (Direct3D 11/12, NVIDIA, Intel Quick Sync, VideoToolbox, VA-API, Android MediaCodec) goes first when the container names a profile it takes, or the media info read for the source names it for VP9 in MKV and WebM (without media info, VP9 there stays in software): H.264 Baseline/Main/High and HEVC Main/Main 10 in MP4, MOV, MKV and RTSP streams, AV1 Main, VP9 profiles 0 and 2; VP8 has no profile and goes to hardware first as well; AV1 without a named profile (IVF, MPEG-TS) also goes to hardware first. Set `false` on Android to use MediaCodec.
- Transparent video: VP8 and VP9 WebM files with an alpha channel keep it, so a transparent clip can be mixed over other video with `VideoMixerBlock`. These files are always decoded in software. On Android and tvOS the alpha channel is dropped and the clip plays opaque; on Linux it needs the `codecalpha` plugin of the system's gst-plugins-bad.
- `MPEGTSProgramNumber` (int): For MPEG-TS streams, specifies the program number to select (default -1, meaning automatic selection or first program).
- `EnableSCTE35` (bool): raises the block's `OnSpliceEvent` for each SCTE-35 splice section of an MPEG-TS stream.
- `AudioPassthrough` (bool): on Android, hands AC-3, E-AC-3 and DTS tracks to the HDMI receiver undecoded when the device reports the format.
- `PreferredAudioStreamIndex` (`int?`), `PreferredAudioLanguage` (string): the audio track an HLS or DASH stream with several tracks plays, as described in [Choose the audio track of an HLS or DASH stream](#choose-the-audio-track-of-an-hls-or-dash-stream).
- `SSLStrict` (bool, default `false`): when `true`, an `https` file source must present a certificate the system trusts for its host name (HLS and DASH streams always check it). By default any certificate is accepted, so an `https` source plays without the check unless you set it to `true` or set `TrustedCertificateSHA256`. `ReadInfoAsync()` and `CreateAsync(System.Uri ...)` read the media information with the same check: pass `sslStrict: true` to the `CreateAsync` overload that takes it.
- `TrustedCertificateSHA256` (string, default `null`): the SHA-256 fingerprint (64 hex digits; case, `:` and spaces ignored) of the one certificate an `https` file source accepts besides those the system trusts, such as a NAS's self-signed certificate the user chose to trust. When set, the certificate is always checked (`SSLStrict` is ignored), and a server showing any other certificate fails before a request is sent, so a password in the address never reaches it. `CreateAsync` reads the media information with the same pin: pass `trustedCertificateSHA256` to its overload. Needs GStreamer 1.24+ with libsoup 3; with an older one only system-trusted certificates pass.
- `UseAdvancedEngine` (bool): read by `UniversalSourceBlockMini` only; `UniversalSourceBlock` ignores it.
- `ReadInfoAsync()`: Asynchronously reads media file information (`MediaFileInfo`). This is called internally by `CreateAsync` unless `ignoreMediaInfoReader` is true.
- `GetInfo()`: Gets the cached `MediaFileInfo`.

```csharp
var settings = await UniversalSourceSettings.CreateAsync("srt://:8888");
var source = new UniversalSourceBlock(settings);
```

An NDI sender plays from an `ndi://` URI: `ndi://<host>:<port>/` connects to the sender's address (the port is required), and `ndi:///<MACHINE (Source)>` finds the sender by its full NDI name, URL-encoded. When the URI has both, the name is used.

```csharp
var settings = await UniversalSourceSettings.CreateAsync(new Uri("ndi://192.168.1.45:5961/"));
var source = new UniversalSourceBlock(settings);
```

#### Choose the audio track of an HLS or DASH stream

An HLS or DASH stream with several audio tracks (languages) plays its default track on `AudioOutputs[0]`, and only that track is downloaded. To play another one, set `PreferredAudioStreamIndex` (its index in `GetInfo().AudioStreams`) or `PreferredAudioLanguage` (an ISO 639-1 or 639-2 code) before creating the block; when both are set, the index wins. The chosen track plays on `AudioOutputs[0]`, and the other audio outputs end with no data. A track the stream does not have plays the default track and logs a warning. A language with a region (`pt-BR`) prefers the track tagged so, then any track in that language. The index counts the tracks of `GetInfo().AudioStreams`; when the stream's demuxer lists another number of audio tracks, the index is not used and the default track plays. The choice needs the GStreamer adaptivedemux2 demuxers (hlsdemux2, dashdemux2, GStreamer 1.22 or later); with the older ones the default track plays. Files ignore both properties: every audio track of a file has its own output, `AudioOutputs[n]` playing `AudioStreams[n]`.

```csharp
var settings = await UniversalSourceSettings.CreateAsync(new Uri("https://example.com/movie/master.m3u8"));

// List the audio tracks
var audio = settings.GetInfo().AudioStreams;
for (var i = 0; i < audio.Count; i++)
{
    Console.WriteLine($"{i}: {audio[i].Codec}, {audio[i].Channels} channels");
}

settings.PreferredAudioStreamIndex = 1;         // the second track
// settings.PreferredAudioLanguage = "fr";      // or by language

var source = new UniversalSourceBlock(settings);
pipeline.Connect(source.AudioOutputs[0], new AudioRendererBlock().Input);
```

#### Block info

Name: UniversalSourceBlock.

| Pin direction | Media type | Pins count |
| --- | :---: | :---: |
| Output video | Uncompressed video | 0…N |
| Output audio | Uncompressed audio | 0…N |
| Output subtitle | Subtitle | 0…N |
| Output metadata | Metadata | 0…N |

`VideoOutput`, `AudioOutput` and `SubtitleOutput` are the first output of each type; `VideoOutputs`, `AudioOutputs` and `SubtitleOutputs` list one output per track.

#### Changes in this release

`UniversalSourceBlock` is now the block that was `UniversalSourceBlockV2`, with the `UniversalSourceSettings` it always took. What changes for code written for the former `UniversalSourceBlock`:

- `GetElement()` returns the source element (for example `filesrc` or `souphttpsrc`), not a decodebin.
- `Output` of an audio-only source is the audio output.
- Each track has its own output (`VideoOutputs`, `AudioOutputs`, `SubtitleOutputs`); `VideoOutput` and `AudioOutput` are the first ones.
- `null` settings throw `ArgumentNullException`.
- `UseAdvancedEngine` is ignored, and the classic engine the settings picked for MPEG-TS sources and on Android is no longer used.

`UniversalSourceBlockV2`, `UniversalSourceSettingsV2` and `MediaBlockType.UniversalSourceBlockV2` remain as obsolete aliases and will be removed in March 2027. `UniversalSourceSettingsV2` keeps its own defaults: `SSLStrict` is `true`, and on Android `DisableHWDecoders` is `true`.

#### The sample pipeline

```mermaid
graph LR;
    UniversalSourceBlock-->VideoRendererBlock;
    UniversalSourceBlock-->AudioRendererBlock;
```

#### Sample code

```csharp
var pipeline = new MediaBlocksPipeline();

var sourceSettings = await UniversalSourceSettings.CreateAsync("test.mp4");
var fileSource = new UniversalSourceBlock(sourceSettings);

var videoRenderer = new VideoRendererBlock(pipeline, VideoView1);
pipeline.Connect(fileSource.VideoOutput, videoRenderer.Input);

var audioRenderer = new AudioRendererBlock();
pipeline.Connect(fileSource.AudioOutput, audioRenderer.Input);            

await pipeline.StartAsync();
```

#### Sample applications

- [Simple Player Demo (WPF)](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Blocks%20SDK/WPF/CSharp/Simple%20Player%20Demo%20WPF)

#### Platforms

Windows, macOS, Linux, iOS, Android.


### Playlist Source Block

`PlaylistSourceBlock` plays a list of files as one continuous video and audio stream. The first frame of a file follows the last frame of the one before it, with no black or repeated frame between them and no gap in the audio. The output can be shown, recorded or streamed like the output of a single file.

#### Block info

Name: PlaylistSourceBlock.

| Pin direction | Media type | Pins count |
| --- | :---: | :---: |
| Output video | Uncompressed video | 1 |
| Output audio | Uncompressed audio | 1 |

#### Settings

`PlaylistSourceSettings`:

- `Items`: the list of `PlaylistItem` objects, in playing order. After the start, change the list through the block.
- `Loop` (bool, default `false`): start again after the last item. To repeat the list, use this property and not `Loop` of the pipeline.
- `VideoStream`, `AudioStream` (bool, default `true`): set one to `false` to have no such output.
- `VideoInfo`, `AudioInfo` (default `null`): the output format. When not set, it is the format of the first item that has the stream. In a long list where no item has audio, every file is looked at before the start: set `AudioInfo`, or `AudioStream` to `false`, to start sooner.
- `PrerollTime` (default 5 seconds): how long before the end of an item the next one is opened. Raise it for files on a slow server.

`PlaylistItem` has `FileNameOrUrl`, or `Source` with full `UniversalSourceSettings`, and optional `Start` and `Stop` positions, which are exact to the frame. `Id` and `Name` are for your application.

#### The sample pipeline

```mermaid
graph LR;
    PlaylistSourceBlock-->VideoRendererBlock;
    PlaylistSourceBlock-->AudioRendererBlock;
```

#### Sample code

```csharp
var pipeline = new MediaBlocksPipeline();

// The first item sets the output format.
var settings = new PlaylistSourceSettings
{
    Items =
    {
        new PlaylistItem("intro.mp4"),
        new PlaylistItem("interview.mov", start: TimeSpan.FromSeconds(10), stop: TimeSpan.FromSeconds(70)),
        new PlaylistItem("https://example.com/outro.mp4"),
    },
    Loop = false,
};

var playlist = new PlaylistSourceBlock(settings);
playlist.OnItemStarted += (s, e) => Console.WriteLine($"Playing {e.Index}: {e.Item.FileNameOrUrl}");
playlist.OnItemError += (s, e) => Console.WriteLine($"Skipped {e.Item.FileNameOrUrl}: {e.Message}");

var videoRenderer = new VideoRendererBlock(pipeline, VideoView1);
pipeline.Connect(playlist.VideoOutput, videoRenderer.Input);

var audioRenderer = new AudioRendererBlock();
pipeline.Connect(playlist.AudioOutput, audioRenderer.Input);

await pipeline.StartAsync();
```

Control it while it plays:

```csharp
await playlist.NextAsync();
await playlist.GoToAsync(0);
await playlist.SeekAsync(TimeSpan.FromSeconds(30)); // position in the file of the current item

playlist.Insert(1, new PlaylistItem("breaking-news.mp4"));
playlist.RemoveAt(2);
playlist.Loop = true;
```

`NextAsync`, `PreviousAsync`, `GoToAsync` and `SeekAsync` return `true` once the new item or position is ready. The current item plays until then, and so does what the renderer has already buffered, so the change is seen up to about a second later. `CurrentItem`, `CurrentIndex`, `ItemPosition` and `ItemDuration` tell what is playing.

#### Files of different formats

All items are converted to one size, frame rate and audio format. A picture of another shape gets black bars. An item without video plays black, an item without audio plays silence. When the audio and the video of an item differ in length by more than 100 ms, the item plays to the end of the longer one.

To choose the format yourself, set it before the start:

```csharp
settings.VideoInfo = new VideoFrameInfoX(1920, 1080, VideoFormatX.NV12, new VideoFrameRate(30));
settings.AudioInfo = new AudioInfoX(AudioFormatX.S16LE, 48000, 2);
```

Set both for a synchronous `Start()`, which cannot open a file to learn the format. `StartAsync()` does not need them.

!!! warning "Lists without audio"

    When no item has audio and `AudioInfo` is not set, the audio output ends at once and the pipeline logs a warning. Playback works, but an MP4 file recorded with that output connected has an empty audio track, and many tools cannot open it. Set `AudioInfo` to record a silent track, or `AudioStream` to `false`. The same applies to `VideoInfo` and `VideoStream`.

#### Files that cannot be played

An item that cannot be opened, or that breaks off, raises `OnItemError` and is skipped. When no item can be opened, `StartAsync()` returns `false` and the pipeline raises `OnError`. `OnPlaylistCompleted` is raised at the end of the list.

#### Limits

- Live sources are not supported.
- `PauseOnStop` of the pipeline is not supported: the start fails with an error. To play the list again, start the pipeline again.
- `Start`, `Stop` and `SeekAsync` need a source that can seek. A link to a server without byte ranges, or to an MKV or WebM file without an index (a live or browser recording, for example), may play only as a whole file; with a range it cannot seek to, it is reported and skipped.
- Two items are open at the same time near a cut, so the device needs to decode two files at once. On a phone with a single hardware decoder the next file may be decoded in software or be skipped.
- HDR is not converted to SDR: do not mix the two in one list.
- Frames pass through system memory. A 4K 60 fps file takes more CPU time than with `UniversalSourceBlock`.
- If the next file is not ready in time, the output pauses. A recording gets no gap.
- On Windows, macOS and tvOS, MP3 files with a LAME tag join without silence. An MP3 without the tag, such as one written by ffmpeg, joins with about 40 ms of silence; use FLAC or WAV for a join without one.

#### Sample applications

- Playlist Demo (WPF), in the `Media Blocks SDK/WPF/CSharp/Playlist Demo` folder of the samples

#### Platforms

Windows, macOS, Linux, iOS, Android.


### Subtitle Source Block

The Subtitle Source Block loads subtitles from a file and outputs them as a subtitle stream, which can then be overlaid on video or rendered separately.

#### Block info

Name: `SubtitleSourceBlock`.

| Pin direction   | Media type         | Pins count  |
|-----------------|:--------------------:|:-----------:|
| Output subtitle | Subtitle data      | 1           |

#### Settings

The `SubtitleSourceBlock` is configured using `SubtitleSourceSettings`. Key properties include:

- `Filename` (string): The path to the subtitle file (.srt, .vtt or .sub).

#### The sample pipeline

```mermaid
graph LR;
    UniversalSourceBlock --> SubtitleOverlayBlock;
    SubtitleSourceBlock --> SubtitleOverlayBlock;
    SubtitleOverlayBlock --> VideoRendererBlock;
    UniversalSourceBlock --> AudioRendererBlock;
```

#### Sample code

```csharp
var pipeline = new MediaBlocksPipeline();

// Create subtitle source settings
var subtitleSettings = new SubtitleSourceSettings("path/to/your/subtitles.srt");
var subtitleSource = new SubtitleSourceBlock(subtitleSettings);

// Example: Overlaying subtitles on a video from UniversalSourceBlock
var fileSource = await UniversalSourceSettings.CreateAsync("path/to/your/video.mp4");
var universalSource = new UniversalSourceBlock(fileSource);

var videoRenderer = new VideoRendererBlock(pipeline, VideoView1);
var audioRenderer = new AudioRendererBlock();

// This is a conceptual overlay. Actual implementation might need a specific subtitle overlay block.
// For simplicity, let's assume a downstream block can consume a subtitle stream,
// or you connect it to a block that renders subtitles on the video.
// Example with a hypothetical SubtitleOverlayBlock:
// var subtitleOverlay = new SubtitleOverlayBlock(); // Assuming such a block exists
// pipeline.Connect(universalSource.VideoOutput, subtitleOverlay.VideoInput);
// pipeline.Connect(subtitleSource.Output, subtitleOverlay.SubtitleInput);
// pipeline.Connect(subtitleOverlay.Output, videoRenderer.Input);
// pipeline.Connect(universalSource.AudioOutput, audioRenderer.Input);

// For a simple player without explicit overlay shown here:
pipeline.Connect(universalSource.VideoOutput, videoRenderer.Input);
pipeline.Connect(universalSource.AudioOutput, audioRenderer.Input);
// How subtitles from subtitleSource.Output are used would depend on the rest of the pipeline design.
// This block primarily provides the subtitle stream.

Console.WriteLine("Subtitle source created. Connect its output to a compatible block like a subtitle overlay or renderer.");

await pipeline.StartAsync();
```

#### Platforms

Windows, macOS, Linux, iOS, Android (Depends on subtitle parsing capabilities).

### Stream Source Block

The Stream Source Block allows reading media data from a `System.IO.Stream`. This is useful for playing media from memory, embedded resources, or custom stream providers without needing a temporary file. The format of the data within the stream must be parsable by the underlying media framework (GStreamer).

#### Block info

Name: `StreamSourceBlock`.
(Pin information is dynamic, similar to `UniversalSourceBlock`, based on stream content. Typically, it would have an output that connects to a demuxer/decoder like `DecodeBinBlock`, or provide decoded audio/video pins if it includes demuxing/decoding capabilities.)

| Pin direction | Media type         | Pins count |
|---------------|:------------------:|:----------:|
| Output data   | Varies (raw stream)| 1          |
| Output video  | Depends on stream  | 0 or 1     |
| Output audio  | Depends on stream  | 0 or 1+    |

#### Settings

The `StreamSourceBlock` is typically instantiated directly with a `System.IO.Stream`. The `StreamSourceSettings` class serves as a wrapper to provide this stream.

- `Stream` (`System.IO.Stream`): The input stream containing the media data. The stream must be readable and, if seeking is required by the pipeline, seekable.
- `MediaStartOffset` (`long`, default `0`): the byte at which the media starts in the stream, for media embedded after a header. Pass it to `new StreamSourceBlock(stream, offset)` or `new StreamSourceBlockWithDecoder(stream, offset)`, or set `StreamSourceSettings.MediaStartOffset`. With `0` the media is read from the stream's first byte, whatever the stream's current position.

#### The sample pipeline

If `StreamSourceBlock` outputs raw data that needs decoding:

```mermaid
graph LR;
    StreamSourceBlock -- Stream Data --> DecodeBinBlock;
    DecodeBinBlock -- Video Output --> VideoRendererBlock;
    DecodeBinBlock -- Audio Output --> AudioRendererBlock;
```

If `StreamSourceBlock` handles decoding internally (less common for a generic stream source):

```mermaid
graph LR;
    StreamSourceBlock -- Video Output --> VideoRendererBlock;
    StreamSourceBlock -- Audio Output --> AudioRendererBlock;
```

#### Sample code

```csharp
var pipeline = new MediaBlocksPipeline();

// Example: Load a video file into a MemoryStream
byte[] fileBytes = File.ReadAllBytes("path/to/your/video.mp4");
var memoryStream = new MemoryStream(fileBytes);

// StreamSourceSettings is a container for the stream.
var streamSettings = new StreamSourceSettings(memoryStream);
// The CreateBlock method of StreamSourceSettings would typically return new StreamSourceBlock(streamSettings.Stream)
var streamSource = streamSettings.CreateBlock() as StreamSourceBlock; 
// Or, more directly: var streamSource = new StreamSourceBlock(memoryStream);

// Create video and audio renderers
var videoRenderer = new VideoRendererBlock(pipeline, VideoView1); // Assuming VideoView1
var audioRenderer = new AudioRendererBlock();

// Connect outputs. Commonly, a StreamSourceBlock provides raw data to a DecodeBinBlock.
var decodeBin = new DecodeBinBlock();
pipeline.Connect(streamSource.Output, decodeBin.Input); // Assuming a single 'Output' pin on StreamSourceBlock
pipeline.Connect(decodeBin.VideoOutput, videoRenderer.Input);
pipeline.Connect(decodeBin.AudioOutput, audioRenderer.Input);

await pipeline.StartAsync();

// Important: Ensure the stream remains open and valid for the duration of playback.
// Dispose of the stream when the pipeline is stopped or disposed.
// Consider this in relation to pipeline.DisposeAsync() or similar cleanup.
// memoryStream.Dispose(); // Typically after pipeline.StopAsync() and pipeline.DisposeAsync()
```

#### Remarks

The `StreamSourceBlock` itself will attempt to read from the provided stream. The success of playback depends on the format of the data in the stream and the availability of appropriate demuxers and decoders in the subsequent parts of the pipeline (often managed via `DecodeBinBlock`).

#### Platforms

Windows, macOS, Linux, iOS, Android.

### Stream Source Block With Decoder

The `StreamSourceBlockWithDecoder` combines stream reading and automatic decoding into a single block. It accepts a `System.IO.Stream` or a file path and automatically demuxes and decodes the content — no additional `DecodeBinBlock` is required.

#### Block info

Name: StreamSourceBlockWithDecoder.

| Pin direction | Media type | Pins count |
| --- | :---: | :---: |
| Output video | Uncompressed video | 0 or 1 |
| Output audio | Uncompressed audio | 0 or 1 |

#### Constructors

```csharp
// From a .NET stream
StreamSourceBlockWithDecoder(Stream stream)

// From a file path
StreamSourceBlockWithDecoder(string filename)
```

The block internally connects a `StreamSourceBlock` to a `DecodeBinBlock`. The `VideoOutput` and `AudioOutput` pads are `null` if the source does not contain the respective media type.

#### The sample pipeline

```mermaid
graph LR;
    StreamSourceBlockWithDecoder -- Video --> VideoRendererBlock;
    StreamSourceBlockWithDecoder -- Audio --> AudioRendererBlock;
```

#### Sample code

```csharp
var pipeline = new MediaBlocksPipeline();

// From a file path
var source = new StreamSourceBlockWithDecoder("C:/media/video.mp4");

// Or from a stream:
// var stream = File.OpenRead("C:/media/video.mp4");
// var source = new StreamSourceBlockWithDecoder(stream);

var videoRenderer = new VideoRendererBlock(pipeline, VideoView1);
pipeline.Connect(source.VideoOutput, videoRenderer.Input);

var audioRenderer = new AudioRendererBlock();
pipeline.Connect(source.AudioOutput, audioRenderer.Input);

await pipeline.StartAsync();
```

The block decodes with GStreamer's `decodebin3`. Set `UseLegacyDecodeBin = true` before starting the pipeline to use the legacy `decodebin` instead. `MediaPlayerCoreX` takes the same switch as `StreamSourceSettings.UseLegacyDecodeBin`. With `decodebin3`, the player can switch audio and video tracks during playback (`Audio_Stream_Select`, `Video_Stream_Select`). With the legacy `decodebin`, these methods return `false`.

#### Platforms

Windows, macOS, Linux, iOS, Android.

### Image Sequence Source Block

The `ImageSequenceSourceBlock` generates a video stream from a sequence of still images stored in a folder. Configurable frame rate and live mode are supported.

#### Block info

Name: ImageSequenceSourceBlock.

| Pin direction | Media type | Pins count |
| --- | :---: | :---: |
| Output video | Uncompressed video | 1 |

#### Settings

The block takes an `ImageSequenceSourceSettings` instance:

Constructor: `ImageSequenceSourceSettings(string folderPath, string filePattern = null)`

| Property | Type | Default | Description |
| --- | --- | :---: | --- |
| `FolderPath` | `string` | required | Folder containing image files |
| `FilePattern` | `string` | auto-detected | Filename pattern (e.g., `image_%05d.jpg`); auto-detected if `null` |
| `StartIndex` | `int` | auto-detected | Starting index of the image sequence; auto-detected from the files a `FilePattern` with one number placeholder in the file name names, otherwise from the first file name in the folder |
| `FrameRate` | `VideoFrameRate` | `FPS_25` | Output frame rate |
| `IsLive` | `bool` | `false` | Treat the source as live. A frame decoded too late can be dropped, which large images at a high frame rate make likely |
| `NumBuffers` | `int` | `-1` | Maximum frames to output (−1 = unlimited) |

Supported image formats: `.jpg`, `.jpeg`, `.png`, `.bmp`, `.gif`, `.tiff`, `.tif`.

The format is detected from the content of the first image, or from its extension when the content is not recognized. The whole sequence is decoded with that format, so all images must share it. The pipeline's `OnError` event fires when no supported format can be determined, when no image in the sequence can be decoded, when fewer frames are decoded than images read because an image is truncated, in another format, or of a kind the decoder does not support, or when `FolderPath`, changed after construction, is `null` or, with no `FilePattern`, holds no image. The event for lost frames fires at the end of the sequence and does not bring them back. A PNG cut short, a JPEG cut before its image data, a CMYK JPEG, or a file of another format is skipped: the images after it still play, each one frame earlier, so the sequence ends one frame sooner for every skipped image. A PNG damaged inside data that is complete, or a JPEG damaged in its frame header or with a sampling layout the decoder does not take, can still stop the sequence at that image, with an "Internal data stream error". An empty file is skipped with no error, and a JPEG or GIF cut inside its image data can still give a frame, which raises no error either.

A sequence ends at the first number with no file. A `FilePattern` may name files with any extension; with no `%` placeholder it names one file, which plays once. Pass the pattern to the constructor if the folder has no image with a supported extension. When `StartIndex` is not set, a `FilePattern` with one `%d`, `%i` or `%u` placeholder in the file name starts at the lowest number that has a file, or at 0 when it names no file; with any other pattern, the number comes from the first image in the folder. In a `FilePattern`, write a literal percent sign as `%%`. Detection from content understands the `%d`, `%i` and `%u` placeholders, with an optional width and zero padding; with any other placeholder the format comes from the extension.

#### The sample pipeline

```mermaid
graph LR;
    ImageSequenceSourceBlock-->VideoRendererBlock;
```

#### Sample code

```csharp
var pipeline = new MediaBlocksPipeline();

var settings = new ImageSequenceSourceSettings("C:/images/sequence/")
{
    FrameRate = VideoFrameRate.FPS_25
};

var imageSource = new ImageSequenceSourceBlock(settings);

var videoRenderer = new VideoRendererBlock(pipeline, VideoView1);
pipeline.Connect(imageSource.Output, videoRenderer.Input);

await pipeline.StartAsync();
```

#### Looping and seeking

`MediaBlocksPipeline.Loop` replays the sequence. `Position_Set`, `StartPosition` and `StopPosition` move to the image at that position, counted from the first image of the sequence at the configured frame rate. `NumBuffers` counts the images from wherever playback starts: the start, every Loop pass and every seek. A seek past the last image, or to an empty range, reads no image and raises no error: without `Loop` it ends playback, with `Loop` the next pass starts.

With `Loop` on, keep `StartPosition` (or a `Position_SetRange` start) inside the sequence and on a readable image: a pass that starts past the last image, or on an image that cannot be read, reads nothing. The pipeline then ends the playback with `OnStop` after one `OnLoop`, and logs a warning.

#### Availability

`ImageSequenceSourceBlock.IsAvailable(settings)` returns `true` if the GStreamer image sequence element is available.

#### Platforms

Windows, macOS, Linux, iOS, Android.

### Animated GIF Source Block

The `AnimatedGIFSourceBlock` generates a video stream from an animated GIF file. It plays the GIF at its own frame delays, as a live stream, and supports looping.

#### Block info

Name: AnimatedGIFSourceBlock.

| Pin direction | Media type | Pins count |
| --- | :---: | :---: |
| Output video | Uncompressed video | 1 |

#### Settings

The block takes an `ImageVideoSourceSettings` instance:

| Property | Type | Default | Description |
| --- | --- | :---: | --- |
| `Filename` | `string` | required | Path to the animated GIF file |
| `IsLive` | `bool` | `false` | Not used: the GIF source is always live |
| `NumBuffers` | `int` | `-1` | Not used by this block |
| `AnimationInfiniteLoop` | `bool` | `true` | Loop the animation indefinitely |
| `FrameRate` | `VideoFrameRate` | `FPS_10` | Not used: the GIF plays at its own frame delays |

#### The sample pipeline

```mermaid
graph LR;
    AnimatedGIFSourceBlock-->VideoRendererBlock;
```

#### Sample code

```csharp
var pipeline = new MediaBlocksPipeline();

var settings = new ImageVideoSourceSettings("C:/media/animation.gif")
{
    AnimationInfiniteLoop = true
};

var gifSource = new AnimatedGIFSourceBlock(settings);

var videoRenderer = new VideoRendererBlock(pipeline, VideoView1);
pipeline.Connect(gifSource.Output, videoRenderer.Input);

await pipeline.StartAsync();
```

#### Availability

`AnimatedGIFSourceBlock.IsAvailable()` returns `true` if the GStreamer animated GIF element is available.

#### Platforms

Windows, macOS, Linux, iOS, Android.

### CDG Source Block

The CDG Source Block is designed to play CD+G (Compact Disc + Graphics) files, commonly used for karaoke. It decodes both the audio track and the low-resolution graphics stream.

#### Block info

Name: CDGSourceBlock.

| Pin direction | Media type         | Pins count |
|---------------|:--------------------:|:----------:|
| Output audio  | Uncompressed audio | 1          |
| Output video  | Uncompressed video | 1          |

#### The sample pipeline

```mermaid
graph LR;
    CDGSourceBlock -- Audio --> AudioRendererBlock;
    CDGSourceBlock -- Video --> VideoRendererBlock;
```

#### Sample code

```csharp
var pipeline = new MediaBlocksPipeline();

// Create CDG source settings
var cdgSettings = new CDGSourceSettings(
    "path/to/your/file.cdg",  // Path to the CDG graphics file
    "path/to/your/file.mp3"   // Path to the corresponding audio file (MP3, WAV, etc.)
);
// If audioFilename is null or empty, audio will be ignored.

var cdgSource = new CDGSourceBlock(cdgSettings);

// Create video renderer
var videoRenderer = new VideoRendererBlock(pipeline, VideoView1); // Assuming VideoView1 is your display control
pipeline.Connect(cdgSource.VideoOutput, videoRenderer.Input);

// Create audio renderer (if audio is to be played)
if (!string.IsNullOrEmpty(cdgSettings.AudioFilename) && cdgSource.AudioOutput != null)
{
    var audioRenderer = new AudioRendererBlock();
    pipeline.Connect(cdgSource.AudioOutput, audioRenderer.Input);
}

// Start pipeline
await pipeline.StartAsync();
```

#### Remarks

Requires both a `.cdg` file for graphics and a separate audio file (e.g., MP3, WAV) for the music.

#### Platforms

Windows, macOS, Linux, iOS, Android.

## Network Source Blocks

### VNC Source Block

The VNC Source Block allows capturing video from a VNC (Virtual Network Computing) or RFB (Remote Framebuffer) server. This is useful for streaming the desktop of a remote machine.

#### Block info

Name: `VNCSourceBlock`.

| Pin direction | Media type         | Pins count |
|---------------|:--------------------:|:----------:|
| Output video  | Uncompressed video | 1          |

#### Settings

The `VNCSourceBlock` is configured using `VNCSourceSettings`. Key properties include:

- `Host` (string): The hostname or IP address of the VNC server.
- `Port` (int): The port number of the VNC server.
- `Password` (string): The password for VNC server authentication, if required.
- `Uri` (string): Alternatively, a full RFB URI (e.g., "rfb://host:port").
- `Width` (int): Desired output width. The block may connect to a VNC server that provides specific dimensions.
- `Height` (int): Desired output height.
- `Shared` (bool): Whether to share the desktop with other clients (default `true`).
- `ViewOnly` (bool): If `true`, no input (mouse/keyboard) is sent to the VNC server (default `false`).
- `Incremental` (bool): Whether to use incremental updates (default `true`).
- `UseCopyrect` (bool): Whether to use copyrect encoding (default `false`).
- `RFBVersion` (string): RFB protocol version (default "3.3").
- `OffsetX` (int): X offset for screen scraping.
- `OffsetY` (int): Y offset for screen scraping.

#### The sample pipeline

```mermaid
graph LR;
    VNCSourceBlock-->VideoRendererBlock;
```

#### Sample code

```csharp
var pipeline = new MediaBlocksPipeline();

// Configure VNC source settings
var vncSettings = new VNCSourceSettings
{
    Host = "your-vnc-server-ip", // or use Uri
    Port = 5900, // Standard VNC port
    Password = "your-password", // if any
    // Width = 1920, // Optional: desired width
    // Height = 1080, // Optional: desired height
};

var vncSource = new VNCSourceBlock(vncSettings);

// Create video renderer
var videoRenderer = new VideoRendererBlock(pipeline, VideoView1); // Assuming VideoView1 is your display control

// Connect blocks
pipeline.Connect(vncSource.Output, videoRenderer.Input);

// Start pipeline
await pipeline.StartAsync();
```

#### Platforms

Windows, macOS, Linux (Depends on underlying GStreamer VNC plugin availability).

### RTSP Source Block

The RTSP source supports connection to IP cameras and other devices supporting the RTSP protocol.

Supported video codecs: H264, HEVC, MJPEG.
Supported audio codecs: AAC, MP3, PCM, G726, G711, and some others if FFMPEG redist is installed.

#### Block info

Name: RTSPSourceBlock.

| Pin direction | Media type | Pins count |
| --- | :---: | :---: |
| Output audio | depends from decoder | one or more |
| Output video | depends from decoder | one or more |
| Output subtitle | depends from decoder | one or more |

#### Settings

The `RTSPSourceBlock` is configured using `RTSPSourceSettings`. Key properties include:

- `Uri`: The RTSP URL of the stream.
- `Login`: Username for RTSP authentication, if required.
- `Password`: Password for RTSP authentication, if required.
- `AudioEnabled`: A boolean indicating whether to attempt to process the audio stream.
- `Latency`: Specifies the buffering duration for the incoming stream (default is 500ms). `LowLatencyMode` uses 150ms, or the explicit `Latency` if you set it to 150ms or less.
- `AllowedProtocols`: Defines the transport protocols to be used for receiving the stream. It's a flags enum `RTSPSourceProtocol` with values:
  - `UDP`: Stream data over UDP.
  - `UDP_Multicast`: Stream data over UDP multicast.
  - `TCP` (Recommended): Stream data over TCP.
  - `HTTP`: Stream data tunneled over HTTP.
  - `EnableTLS`: Encrypt TCP and HTTP with TLS (use `rtsps://` or `httpsps://` in URI).
- `DoRTCP`: Enables RTCP (RTP Control Protocol) for stream statistics and control. Default is `true`. Many cameras use RTCP receiver reports to tell that a client is still watching and drop the session without them, so disable this only for an old server that cannot handle RTCP.
- `ForceCustomKeepAlive`: When `true`, turns off the built-in RTSP keep-alive and sends GET_PARAMETER every 30 seconds instead. Default is `false`. Use it if a camera drops the session under the default keep-alive.
- `RTPBlockSize`: Specifies the size of RTP blocks.
- `UDPBufferSize`: Buffer size for UDP transport.
- `CustomVideoDecoder`: Allows specifying a custom GStreamer video decoder element name if the default is not suitable.
- `UseGPUDecoder`: If set to `true`, the SDK will attempt to use a hardware-accelerated GPU decoder if available.
- `CompatibilityMode`: If `true`, the SDK will not try to read camera information before attempting to play, which can be useful for problematic streams.
- `EnableRAWVideoAudioEvents`: If `true`, enables events for raw (undecoded) video and audio sample data.

It's recommended to initialize `RTSPSourceSettings` using the static factory method `RTSPSourceSettings.CreateAsync(Uri uri, string login, string password, bool audioEnabled, bool readInfo = true)`. This method can also handle ONVIF discovery if the URI points to an ONVIF device service. Setting `readInfo` to `false` enables `CompatibilityMode`.

#### The sample pipeline

```mermaid
graph LR;
    RTSPSourceBlock-->VideoRendererBlock;
    RTSPSourceBlock-->AudioRendererBlock;
```

#### Sample code

```csharp
var pipeline = new MediaBlocksPipeline();

// It's recommended to use CreateAsync to initialize settings
var rtspSettings = await RTSPSourceSettings.CreateAsync(
    new Uri("rtsp://login:pwd@192.168.1.64:554/Streaming/Channels/101?transportmode=unicast&profile=Profile_1"),
    "login", 
    "pwd",
    audioEnabled: true);

// Optionally, configure more settings
// rtspSettings.Latency = TimeSpan.FromMilliseconds(500);
// rtspSettings.AllowedProtocols = RTSPSourceProtocol.TCP; // Prefer TCP

var rtspSource = new RTSPSourceBlock(rtspSettings);

var videoRenderer = new VideoRendererBlock(pipeline, VideoView1);
pipeline.Connect(rtspSource.VideoOutput, videoRenderer.Input);

var audioRenderer = new AudioRendererBlock();
// AudioOutput is null when the source was created with audioEnabled: false or the camera info shows no audio; in compatibility mode with audio on it exists even for a camera without audio.
if (rtspSource.AudioOutput != null)
{
    pipeline.Connect(rtspSource.AudioOutput, audioRenderer.Input);
}

await pipeline.StartAsync();
```

#### Sample applications

- [RTSP Preview Demo](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Blocks%20SDK/WPF/CSharp/RTSP%20Preview%20Demo)
- [RTSP MultiViewSync Demo](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Blocks%20SDK/WPF/CSharp/RTSP%20MultiViewSync%20Demo)

#### Platforms

Windows, macOS, Linux, iOS, Android.

### RTSP RAW Source Block

The `RTSPRAWSourceBlock` connects to an RTSP stream and delivers the **encoded** (undecoded) video and audio data directly. Unlike `RTSPSourceBlock`, no decoding pipeline is created, resulting in lower CPU overhead. Use this block when you need to record, re-stream, or process the raw compressed bitstream.

#### Block info

Name: RTSPRAWSourceBlock.

| Pin direction | Media type | Pins count |
| --- | :---: | :---: |
| Output video | Encoded video (e.g. H.264) | 1 |
| Output audio | Encoded audio (e.g. AAC) | 1 |

#### Settings

Use the factory method `RTSPRAWSourceSettings.CreateAsync(uri, login, password, audioEnabled)` to create settings. Key properties:

| Property | Type | Default | Description |
| --- | --- | :---: | --- |
| `Uri` | `Uri` | — | RTSP stream URL |
| `AllowedProtocols` | `RTSPSourceProtocol` | All | Transport protocols (TCP, UDP, UDP_Multicast, HTTP) |
| `Latency` | `int` | `0` | Buffering in milliseconds |
| `BufferMode` | `RTSPBufferMode` | `Synced` | Jitter-buffer mode. `Synced` keeps the camera's frame timing in a passthrough recording over UDP; `Auto` or `Slave` follow camera clock drift, but with a small `Latency` the frame intervals of a recording jitter. `Synced` does not follow drift between the camera's media clock and this machine's clock: for live sessions of many hours, or when mixing with audio from another device, use `Auto` with a `Latency` that covers the network's jitter (500 ms or more) |
| `Login` | `string` | — | Authentication username |
| `Password` | `string` | — | Authentication password |
| `AudioEnabled` | `bool` | `true` | Enable audio output pad |
| `WaitForKeyframe` | `bool` | `true` | Wait for IDR frame before forwarding video |
| `SyncAudioWithKeyframe` | `bool` | `true` | Synchronize audio delivery to first keyframe |
| `DoRTCP` | `bool` | — | Enable RTCP control protocol |
| `ForceCustomKeepAlive` | `bool` | `false` | Send GET_PARAMETER every 30 s instead of the default keep-alive |
| `UDPBufferSize` | `int` | — | UDP receive buffer size |

#### The sample pipeline

```mermaid
graph LR;
    RTSPRAWSourceBlock-->MP4SinkBlock;
```

#### Sample code

```csharp
var pipeline = new MediaBlocksPipeline();

var settings = await RTSPRAWSourceSettings.CreateAsync(
    new Uri("rtsp://192.168.1.64:554/stream"),
    login: "admin",
    password: "password",
    audioEnabled: true);

var rtspRawSource = new RTSPRAWSourceBlock(settings);

// VideoOutput carries encoded video (e.g. H.264)
// AudioOutput carries encoded audio (e.g. AAC)
var mp4Sink = new MP4SinkBlock(new MP4SinkSettings("output.mp4"));
pipeline.Connect(rtspRawSource.VideoOutput, mp4Sink.CreateNewInput(MediaBlockPadMediaType.Video));
pipeline.Connect(rtspRawSource.AudioOutput, mp4Sink.CreateNewInput(MediaBlockPadMediaType.Audio));

await pipeline.StartAsync();
```

#### Availability

`RTSPRAWSourceBlock.IsAvailable()` returns `true` if the required GStreamer RTSP elements are available.

#### Platforms

Windows, macOS, Linux.

### RTMP Source Block

The RTMP source block connects to RTMP streams published by media servers (Nginx-RTMP, Wowza, OBS, FFmpeg, etc.). It outputs compressed video and audio pads for use with decoder or recording blocks.

Supported video codecs: H.264, H.265, VP8.
Supported audio codecs: AAC, MP3.

#### Block info

Name: RTMPSourceBlock.

| Pin direction | Media type | Pins count |
| --- | :---: | :---: |
| Output video | Compressed video | 1 |
| Output audio | Compressed audio | 1 |

#### Settings

`RTMPSourceBlock` is configured using `RTMPSourceSettings`. Use the static factory method to initialize settings with stream information read from the server:

```csharp
var rtmpSettings = await RTMPSourceSettings.CreateAsync(
    new Uri("rtmp://example.com/live/stream"),
    audioEnabled: true);
```

Set `readInfo: false` (which enables `CompatibilityMode`) for streams where pre-read fails:

```csharp
var rtmpSettings = await RTMPSourceSettings.CreateAsync(
    new Uri("rtmp://example.com/live/stream"),
    audioEnabled: true,
    readInfo: false);
```

Key properties:

- `Uri`: RTMP stream URI.
- `AudioEnabled`: Whether to create an audio output pad (default `true`).
- `CompatibilityMode`: Skip stream-info reading; useful for problematic streams.
- `UseGPUDecoder`: Attempt hardware-accelerated decoding.
- `ExtraConnectArgs`: Additional RTMP connection query parameters.

#### The sample pipeline

```mermaid
graph LR;
    RTMPSourceBlock-->H264ParseBlock-->H264DecoderBlock-->VideoRendererBlock;
    RTMPSourceBlock-->UniversalDecoderBlock-->AudioRendererBlock;
```

#### Sample code

```csharp
var pipeline = new MediaBlocksPipeline();

var rtmpSettings = await RTMPSourceSettings.CreateAsync(
    new Uri("rtmp://example.com/live/stream"),
    audioEnabled: true);

var rtmpSource = new RTMPSourceBlock(rtmpSettings);

// Both RTMP outputs carry compressed streams, so each needs a parser/decoder before a renderer.
var h264Parser = new H264ParseBlock();
pipeline.Connect(rtmpSource.VideoOutput, h264Parser.Input);

var h264Decoder = new H264DecoderBlock();
pipeline.Connect(h264Parser.Output, h264Decoder.Input);

var videoRenderer = new VideoRendererBlock(pipeline, VideoView1);
pipeline.Connect(h264Decoder.Output, videoRenderer.Input);

var audioDecoder = new UniversalDecoderBlock(MediaBlockPadMediaType.Audio);
pipeline.Connect(rtmpSource.AudioOutput, audioDecoder.Input);

var audioRenderer = new AudioRendererBlock();
pipeline.Connect(audioDecoder.Output, audioRenderer.Input);

await pipeline.StartAsync();
```

#### Sample applications

- [RTMP Source Demo](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Blocks%20SDK/WPF/CSharp/RTMP%20Source%20Demo)

#### Platforms

Windows, macOS, Linux.

### HTTP Source Block

The HTTP source block allows data to be retrieved using HTTP/HTTPS protocols.
It can be used to read data from MJPEG IP cameras, MP4 network files, or other sources.

#### Block info

Name: HTTPSourceBlock.

| Pin direction |  Media type  | Pins count  |
|---------------|:------------:|:-----------:|
| Output        |     Data     |      1      |

#### Settings

`LocationTrusted`: when an HTTP redirect leads to a different scheme, host or port, the source normally removes the cookies (`Cookies`), the custom headers (`ExtraHeaders`) and the authentication credentials (`UserID`, `UserPassword`) before following it. Set `LocationTrusted` to `true` to keep them - for example when a media URL redirects to a CDN or to an authentication gateway you control. Enable it only for redirect targets you trust.

```csharp
var settings = new HTTPSourceSettings(new Uri("https://example.com/stream"))
{
    LocationTrusted = true,
    UserID = "username",
    UserPassword = "password"
};
```

The default is `false`. The option requires GStreamer 1.28.7 or newer; on an older runtime the default (stripped values) is used and a warning is logged.

#### The sample pipeline

The sample pipeline reads data from an MJPEG camera and displays it using VideoView.

```mermaid
graph LR;
    HTTPSourceBlock-->JPEGDecoderBlock;
    JPEGDecoderBlock-->VideoRendererBlock;
```

#### Sample code

```csharp
var pipeline = new MediaBlocksPipeline();

var settings = new HTTPSourceSettings(new Uri("http://mjpegcamera:8080"))
{
    UserID = "username",
    UserPassword = "password"
};

var source = new HTTPSourceBlock(settings);
var videoRenderer = new VideoRendererBlock(pipeline, VideoView1);
var jpegDecoder = new JPEGDecoderBlock();

pipeline.Connect(source.Output, jpegDecoder.Input);
pipeline.Connect(jpegDecoder.Output, videoRenderer.Input);

await pipeline.StartAsync();
```

#### Platforms

Windows, macOS, Linux.

### HTTP Source Block with Decoding

`HTTPSourceBlockWithDecoder` combines the HTTP source with automatic demuxing and decoding, so a complete media file or live stream (MP4, MKV, MPEG-TS, HLS and so on) plays without adding a demuxer and decoders yourself. For a bare MJPEG frame stream use `HTTPSourceBlock` with `JPEGDecoderBlock`. The HTTP options - custom headers, cookies, credentials, proxy, User-Agent and timeouts - are set through `HTTPSourceSettings`, exactly as for `HTTPSourceBlock`. Pass `renderSubtitle: true` to the constructor to also get a subtitle output.

#### Block info

Name: HTTPSourceBlockWithDecoder.

| Pin direction | Media type         | Pins count |
|---------------|:------------------:|:----------:|
| Output video  | Uncompressed video | 1          |
| Output audio  | Uncompressed audio | 1          |

#### The sample pipeline

```mermaid
graph LR;
    HTTPSourceBlockWithDecoder-->VideoRendererBlock;
    HTTPSourceBlockWithDecoder-->AudioRendererBlock;
```

#### Sample code

```csharp
var pipeline = new MediaBlocksPipeline();

var settings = new HTTPSourceSettings(new Uri("https://example.com/movie.mp4"), isLive: false)
{
    UserID = "username",
    UserPassword = "password"
};

var source = new HTTPSourceBlockWithDecoder(settings);
var videoRenderer = new VideoRendererBlock(pipeline, VideoView1);
var audioRenderer = new AudioRendererBlock();

pipeline.Connect(source.VideoOutput, videoRenderer.Input);
pipeline.Connect(source.AudioOutput, audioRenderer.Input);

await pipeline.StartAsync();
```

#### Platforms

Windows, macOS, Linux.

### HTTP MJPEG Source Block

The HTTP MJPEG Source Block is specifically designed to connect to and decode MJPEG (Motion JPEG) video streams over HTTP/HTTPS. This is common for many IP cameras.

#### Block info

Name: HTTPMJPEGSourceBlock.

| Pin direction | Media type         | Pins count |
|---------------|:--------------------:|:----------:|
| Output video  | Uncompressed video | 1          |

#### The sample pipeline

```mermaid
graph LR;
    HTTPMJPEGSourceBlock-->VideoRendererBlock;
```

#### Sample code

```csharp
var pipeline = new MediaBlocksPipeline();

// Create settings for the HTTP MJPEG source
var mjpegSettings = await HTTPMJPEGSourceSettings.CreateAsync(
    new Uri("http://your-mjpeg-camera-url/stream"), // Replace with your camera's MJPEG stream URL
    "username", // Optional: username for camera authentication
    "password"  // Optional: password for camera authentication
);

if (mjpegSettings == null)
{
    Console.WriteLine("Failed to initialize HTTP MJPEG settings.");
    return;
}

mjpegSettings.CustomVideoFrameRate = new VideoFrameRate(25); // Optional: Set if camera doesn't report frame rate
mjpegSettings.Latency = TimeSpan.FromMilliseconds(200); // Optional: Adjust latency

var httpMjpegSource = new HTTPMJPEGSourceBlock(mjpegSettings);

// Create video renderer
var videoRenderer = new VideoRendererBlock(pipeline, VideoView1); // Assuming VideoView1 is your display control

// Connect blocks
pipeline.Connect(httpMjpegSource.Output, videoRenderer.Input);

// Start pipeline
await pipeline.StartAsync();
```

#### Sample applications

- Similar to HTTP MJPEG Source Demo mentioned under the generic HTTP Source Block.

#### Platforms

Windows, macOS, Linux.

### NDI Source Block

The NDI source block supports connection to NDI software sources and devices supporting the NDI protocol.

#### Block info

Name: NDISourceBlock.

| Pin direction   |      Media type      | Pins count  |
|-----------------|:--------------------:|:-----------:|
| Output audio    |     Uncompressed     |      1, only when the sender has an audio stream      |
| Output video    |     Uncompressed     |      1, only when the sender has a video stream      |

#### The sample pipeline

```mermaid
graph LR;
    NDISourceBlock-->VideoRendererBlock;
    NDISourceBlock-->AudioRendererBlock;
```

#### Sample code

```csharp
var pipeline = new MediaBlocksPipeline();

// get NDI source info by enumerating sources
var ndiSources = await DeviceEnumerator.Shared.NDISourcesAsync();
var ndiSourceInfo = ndiSources[0];

// CreateAsync takes (ContextX context, NDISourceInfo info) and must be awaited.
var ndiSettings = await NDISourceSettings.CreateAsync(pipeline.GetContext(), ndiSourceInfo);

var ndiSource = new NDISourceBlock(ndiSettings);

// connect video only when the sender has a video stream
if (ndiSettings.GetInfo().VideoStreams.Count > 0)
{
    var videoRenderer = new VideoRendererBlock(pipeline, VideoView1);
    pipeline.Connect(ndiSource.VideoOutput, videoRenderer.Input);
}

// connect audio only when the sender has an audio stream
if (ndiSettings.GetInfo().AudioStreams.Count > 0)
{
    var audioRenderer = new AudioRendererBlock();
    pipeline.Connect(ndiSource.AudioOutput, audioRenderer.Input);
}

await pipeline.StartAsync();
```

A sender without audio (or without video) gets no pad for that output, so check `GetInfo()` before
connecting it. A stream that starts after the probe ends is not detected: to give it more time, set
`ReadInfoTimeoutMs` (Windows, Android) or `ProbeTimeoutMs` (macOS, Linux) on settings made with the
parameterless constructor before calling `ReadInfoAsync` - `CreateAsync` probes with the defaults.

On Windows and Android, when the sender's address is known and one stream arrives without the other,
the probe reconnects to the sender after two seconds, up to three times - a sender that accepts only a
few receivers sees these connections. When only the name is set, the SDK looks the address up by it.

#### Sample applications

- [NDI Source Demo](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Blocks%20SDK/WPF/CSharp/NDI%20Source%20Demo)

#### Platforms

Windows (x86, x64), macOS, Linux, Android. Not available in a native Windows ARM64 process (`IsAvailable()` returns `false`); an x64 build runs NDI on Windows on Arm under emulation.

### NDI Source X Block

The `NDISourceXBlock` receives video and audio from an NDI network source through the NDI SDK directly, rather than through the GStreamer `ndisrc` element that `NDISourceBlock` drives. It takes the same `NDISourceSettings`. Prefer `NDISourceBlock`, which is the cross-platform path; this block is Windows-only and exists for callers who want the NDI SDK's own receiver.

#### Block info

Name: NDISourceXBlock.

| Pin direction | Media type | Pins count |
| --- | :---: | :---: |
| Output video | Uncompressed video | 1 |
| Output audio | Uncompressed audio | 1, only when the sender has an audio stream |

#### Settings

The block accepts `NDISourceSettings`. Either the source name or the URL must be set; both is
best, because the address lets the receiver bind directly instead of running its own discovery pass.
Use the static async factory when the sender is reachable up front:

```csharp
var ndiSettings = await NDISourceSettings.CreateAsync(context, ndiSourceInfo);
```

The properties this block reads:

| Property | Type | Default | Description |
| --- | --- | :---: | --- |
| `SourceName` | `string` | `""` | Name of the NDI source |
| `URL` | `string` | `""` | Source address, `host:port` |
| `ReceiverName` | `string` | `"VF NDI Receiver"` | Receiver application name |
| `Bandwidth` | `int` | `100` | -10 metadata only, 10 audio only, 100 full quality |
| `ColorFormat` | `NDIRecvColorFormat` | `UyvyBgra` | Pixel format requested from the sender |
| `ProbeTimeoutMs` | `int` | `10000` | How long the build waits for the first video frame |
| `ReadInfoTimeoutMs` | `int` | `10000` | How long the sender probe waits for video and audio; set it before the settings are probed |

`Timeout`, `ConnectTimeout`, `TimestampMode`, `MaxQueueLength` and `DoTimestamp` belong to the
`ndisrc` element and are ignored here, as is `FallbackSwitch` - enabling it logs a warning and
playback proceeds without failover.

`CreateAsync` probes the sender with the default `ReadInfoTimeoutMs`, and a probe result is kept for
the life of the settings. For a sender whose video or audio starts late, set the timeout before the
probe:

```csharp
var ndiSettings = new NDISourceSettings
{
    SourceName = ndiSourceInfo.Name,
    URL = ndiSourceInfo.URL,
    ReadInfoTimeoutMs = 15000,
};

if (await ndiSettings.ReadInfoAsync(context) == null)
{
    // the sender is not reachable or has no streams
    return;
}
```

#### The sample pipeline

```mermaid
graph LR;
    NDISourceXBlock -- Video --> VideoRendererBlock;
    NDISourceXBlock -- Audio --> AudioRendererBlock;
```

#### Sample code

```csharp
var pipeline = new MediaBlocksPipeline();

var ndiSources = await DeviceEnumerator.Shared.NDISourcesAsync();
var ndiSourceInfo = ndiSources[0];

// CreateAsync takes (ContextX context, NDISourceInfo info).
var ndiSettings = await NDISourceSettings.CreateAsync(pipeline.GetContext(), ndiSourceInfo);

var ndiSource = new NDISourceXBlock(ndiSettings);

var videoRenderer = new VideoRendererBlock(pipeline, VideoView1);
pipeline.Connect(ndiSource.VideoOutput, videoRenderer.Input);

// Only when the sender carries audio. Leaving the audio output unconnected is fine.
if (ndiSettings.GetInfo().AudioStreams.Count > 0)
{
    var audioRenderer = new AudioRendererBlock();
    pipeline.Connect(ndiSource.AudioOutput, audioRenderer.Input);
}

await pipeline.StartAsync();
```

#### Platforms

Windows (x86, x64). Not available in a native Windows ARM64 process (`IsAvailable()` returns `false`); an x64 build runs NDI on Windows on Arm under emulation.

### GenICam Source Block

The GenICam source supports connection to GigE, and the USB3 Vision camera supports the GenICam protocol.

#### Block info

Name: GenICamSourceBlock.

| Pin direction | Media type | Pins count |
| --- | :---: | :---: |
| Output video | various | one or more |

#### The sample pipeline

```mermaid
graph LR;
    GenICamSourceBlock-->VideoRendererBlock;
```

#### Sample code

```csharp
var pipeline = new MediaBlocksPipeline();

var sourceSettings = new GenICamSourceSettings(cbCamera.Text, new VisioForge.Core.Types.Rect(0, 0, 512, 512), 15, GenICamPixelFormat.Mono8); 
var source = new GenICamSourceBlock(sourceSettings);

var videoRenderer = new VideoRendererBlock(pipeline, VideoView1);
pipeline.Connect(source.Output, videoRenderer.Input);

await pipeline.StartAsync();
```

#### Sample applications

- [GenICam Source Demo](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Blocks%20SDK/WPF/CSharp/GenICam%20Source%20Demo)

Read more about the [GenICam Source](../../videocapture/video-sources/usb3v-gige-genicam/index.md).

#### Platforms

Windows, macOS, Linux

### SRT Source Block (with decoding)

The `Secure Reliable Transport (SRT)` is an open-source video streaming protocol designed for secure and low-latency delivery over unpredictable networks, like the public internet. Developed by Haivision, SRT optimizes streaming performance by dynamically adapting to varying bandwidths and minimizing the effects of packet loss. It incorporates AES encryption for secure content transmission. Primarily used in broadcasting and online streaming, SRT is crucial for delivering high-quality video feeds in real-time applications, enhancing viewer experiences even in challenging network conditions. It supports point-to-point and multicast streaming, making it versatile for diverse setups.

The SRT source block provides decoded video and audio streams from an SRT source.

#### Block info

Name: SRTSourceBlock.

| Pin direction | Media type | Pins count |
| --- | :---: | :---: |
| Output video | Uncompressed | 0+ |
| Output audio | Uncompressed | 0+ |

#### Settings

The `SRTSourceBlock` is configured using `SRTSourceSettings`. This class provides comprehensive options for SRT connections:

- `Uri` (string): The SRT URI (e.g., "srt://127.0.0.1:8888" or "srt://example.com:9000?mode=listener"). Default is "srt://127.0.0.1:8888".
- `Mode` (`SRTConnectionMode` enum): Specifies the SRT connection mode. Default is `Caller`. See `SRTConnectionMode` enum details below.
- `Passphrase` (string): The password for encrypted transmission.
- `PbKeyLen` (`SRTKeyLength` enum): The crypto key length for AES encryption. Default is `NoKey`. See `SRTKeyLength` enum details below.
- `Latency` (`TimeSpan`): The maximum accepted transmission latency (receiver side for caller/listener, or for both in rendezvous). Default is 125 milliseconds.
- `StreamId` (string): The stream ID for SRT access control.
- `LocalAddress` (string): The local address to bind to when in `Listener` or `Rendezvous` mode. Default `null` (any).
- `LocalPort` (uint): The local port to bind to when in `Listener` or `Rendezvous` mode. Default 7001.
- `Authentication` (bool): Whether to authenticate the connection. Default `true`.
- `AutoReconnect` (bool): Whether the source should attempt to reconnect if the connection fails. Default `true`.
- `KeepListening` (bool): If `false` (default), the element will signal end-of-stream when the remote client disconnects (in listener mode). If `true`, it keeps waiting for reconnection.
- `PollTimeout` (`TimeSpan`): Polling timeout used when an SRT poll is started. Default 1000 milliseconds.
- `WaitForConnection` (bool): If `true` (default), blocks the stream until a client connects (in listener mode).

The `SRTSourceSettings` can be initialized using `await SRTSourceSettings.CreateAsync(Uri uri, bool ignoreMediaInfoReader = false)`. Setting `ignoreMediaInfoReader` to `true` can be useful if media info reading fails for a live stream. For an encrypted stream, use `SRTSourceSettings.CreateAsync(Uri uri, string passphrase, SRTKeyLength keyLength, bool ignoreMediaInfoReader = false)`: the media info is read with the passphrase, which can contain any characters.

##### `SRTConnectionMode` Enum

Defines the operational mode for an SRT connection:

- `None` (0): No connection mode specified (should not typically be used directly).
- `Caller` (1): The source initiates the connection to a listener.
- `Listener` (2): The source waits for an incoming connection from a caller.
- `Rendezvous` (3): Both ends initiate connection to each other simultaneously, useful for traversing firewalls.

##### `SRTKeyLength` Enum

Defines the key length for SRT's AES encryption:

- `NoKey` (0) / `Length0` (0): No encryption is used.
- `Length16` (16): 16-byte (128-bit) AES encryption key.
- `Length24` (24): 24-byte (192-bit) AES encryption key.
- `Length32` (32): 32-byte (256-bit) AES encryption key.

#### The sample pipeline

```mermaid
graph LR;
    SRTSourceBlock-->VideoRendererBlock;
    SRTSourceBlock-->AudioRendererBlock;
```

#### Sample code

```csharp
var pipeline = new MediaBlocksPipeline();

// SRTSourceSettings has only a private constructor; use the async factory.
var srtSettings = await SRTSourceSettings.CreateAsync(new Uri(edURL.Text));
var source = new SRTSourceBlock(srtSettings);
var videoRenderer = new VideoRendererBlock(pipeline, VideoView1);
var audioRenderer = new AudioRendererBlock();

pipeline.Connect(source.VideoOutput, videoRenderer.Input);
pipeline.Connect(source.AudioOutput, audioRenderer.Input);

await pipeline.StartAsync();
```

The block decodes with GStreamer's `decodebin3`. Set `SRTSourceSettings.UseLegacyDecodeBin = true` before starting the pipeline to use the legacy `decodebin` instead. `VideoCaptureCoreX` builds this block for SRT, so the setting applies there too, except with `FallbackSwitch` enabled, which takes a different source. The legacy element shows no video on a stream whose PMT lists a stream that never carries data.

#### Sample applications

- [SRT Source Demo](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Blocks%20SDK/WPF/CSharp/SRT%20Source%20Demo)

#### Platforms

Windows, macOS, Linux, iOS, Android.

### SRT RAW Source Block

`The Secure Reliable Transport (SRT)` is a streaming protocol that optimizes video data delivery over unpredictable networks, like the Internet. It is open-source and designed to handle high-performance video and audio streaming. SRT provides security through end-to-end encryption, reliability by recovering lost packets, and low latency, which is suitable for live broadcasts. It adapts to varying network conditions by dynamically managing bandwidth, ensuring high-quality streams even under suboptimal conditions. Widely used in broadcasting and streaming applications, SRT supports interoperability and is ideal for remote production and content distribution.

The SRT source supports connection to SRT sources and provides a data stream. You can connect this block to `DecodeBinBlock` to decode the stream.

#### Block info

Name: SRTRAWSourceBlock.

| Pin direction | Media type | Pins count |
| --- | :---: | :---: |
| Output data | Any | one |

#### Settings

The `SRTRAWSourceBlock` is configured using `SRTSourceSettings`. Refer to the detailed description of `SRTSourceSettings` and its related enums (`SRTConnectionMode`, `SRTKeyLength`) under the `SRT Source Block (with decoding)` section for all available properties and their explanations.

#### The sample pipeline

```mermaid
graph LR;
    SRTRAWSourceBlock-->DecodeBinBlock;
    DecodeBinBlock-->VideoRendererBlock;
    DecodeBinBlock-->AudioRendererBlock;
```

#### Sample code

```csharp
var pipeline = new MediaBlocksPipeline();

// SRTSourceSettings has only a private constructor; use the async factory.
var srtSettings = await SRTSourceSettings.CreateAsync(new Uri(edURL.Text));
var source = new SRTRAWSourceBlock(srtSettings);
var decodeBin = new DecodeBinBlock();
var videoRenderer = new VideoRendererBlock(pipeline, VideoView1);
var audioRenderer = new AudioRendererBlock();

pipeline.Connect(source.Output, decodeBin.Input);
pipeline.Connect(decodeBin.VideoOutput, videoRenderer.Input);
pipeline.Connect(decodeBin.AudioOutput, audioRenderer.Input);

await pipeline.StartAsync();
```

#### Platforms

Windows, macOS, Linux, iOS, Android.

### WHEP Source Block

The `WHEPSourceBlock` plays a stream that a WebRTC server publishes over WHEP (WebRTC-HTTP Egress Protocol) — MediaMTX, Janus, Cloudflare Stream and other WHEP endpoints. Use it when you need sub-second latency from a WebRTC server, for example to monitor a stream that a browser or the `WHIPSinkBlock` publishes. For RTSP, SRT or RTMP servers use their own source blocks.

The block outputs decoded video and audio. Their formats are the ones the server's streams decode to (frame size, pixel format, sample rate and channel count come from the stream, not from the block).

#### Block info

Name: WHEPSourceBlock.

| Pin direction | Media type | Pins count |
| --- | :---: | :---: |
| Output video | Uncompressed | 0 or 1 |
| Output audio | Uncompressed | 0 or 1 |

#### Settings

The `WHEPSourceBlock` is configured using `WHEPSourceSettings`:

- `Location` (string): The WHEP endpoint URL, for example `http://server:8889/stream/whep` on MediaMTX.
- `AuthToken` (string): A token sent as `Authorization: Bearer` with the WHEP request.
- `StunServer` (string): A STUN server, `stun://host:port`. When not set, no STUN server is used.
- `TurnServer` (string): A TURN server, `turn(s)://username:password@host:port`.
- `UseLinkHeaders` (bool): Use the ICE servers the WHEP server announces in its `Link` headers. Default `true`.
- `Timeout` (`TimeSpan`): The timeout of the WHEP HTTP requests, rounded up to whole seconds and capped at one hour; `TimeSpan.Zero`, a negative value or `Timeout.InfiniteTimeSpan` gives that one-hour maximum, so a stop never waits forever on a server that stopped answering. Default 15 seconds.
- `VideoEnabled` (bool): Create the `VideoOutput` pad. Default `true`.
- `AudioEnabled` (bool): Create the `AudioOutput` pad. Default `true`. At least one of the two must be on: the `WHEPSourceBlock` constructor throws `ArgumentException` otherwise.

A WebRTC session is described only when the server answers, so the outputs are declared by `VideoEnabled` and `AudioEnabled`. A stream the server sends without a matching output is dropped. Turn off the output whose stream the server does not send — `AudioEnabled = false` for a video-only stream, `VideoEnabled = false` for an audio-only one. A turned-off output is not requested from the server at all. One that is left on asks for a stream the server does not have: MediaMTX then refuses the session and `OnError` reports `codecs not supported by client`, and a server that accepts it leaves the output empty, so a downstream muxer would wait for it.

A connection failure, for example `404` for a path with nothing published on it, is reported through the pipeline's `OnError` event. A `TurnServer` whose host name does not resolve is the exception: the connection then waits without an error, so check the TURN address first when no frames and no error arrive.

#### The sample pipeline

```mermaid
graph LR;
    WHEPSourceBlock-->VideoRendererBlock;
    WHEPSourceBlock-->AudioRendererBlock;
```

#### Sample code

```csharp
var pipeline = new MediaBlocksPipeline();

var source = new WHEPSourceBlock(new WHEPSourceSettings
{
    Location = "http://192.168.1.10:8889/mystream/whep"
});

var videoRenderer = new VideoRendererBlock(pipeline, VideoView1);
var audioRenderer = new AudioRendererBlock();

pipeline.Connect(source.VideoOutput, videoRenderer.Input);
pipeline.Connect(source.AudioOutput, audioRenderer.Input);

await pipeline.StartAsync();
```

Check `WHEPSourceBlock.IsAvailable()` before you build the pipeline: it reports whether the GStreamer `rswebrtc` plugin (`whepclientsrc`, from gst-plugins-rs) is present. On Windows and macOS it ships in the `VisioForge.CrossPlatform.Core.Windows.Adds.x64` and `VisioForge.CrossPlatform.Core.macOS.Adds` packages. On Linux it ships in the `VisioForge.CrossPlatform.Core.Linux.Adds.x64` / `.arm64` package, and needs GStreamer 1.22 or later (Debian 12, Ubuntu 24.04+) with the distribution's `gstreamer1.0-plugins-bad` and `gstreamer1.0-nice` packages installed; without them `IsAvailable()` returns `false`. On iOS it ships in `VisioForge.CrossPlatform.Core.iOS` 2026.11.23 or later.

#### Low-latency playback

The WHEP Player Demo (WPF) in the [samples repository](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Blocks%20SDK/WPF/CSharp/WHEP%20Player%20Demo) is a minimal player built this way: enter a WHEP URL, and the stream plays in a `VideoView`. What keeps its latency low:

- `IsSync = false` on `VideoRendererBlock` and `AudioRendererBlock`. Each frame is shown as soon as it is decoded. With the default `true`, the renderer holds every frame for the pipeline latency, and the WebRTC jitter buffer alone adds 200 ms to it.
- No `StunServer` on a local network: the host addresses connect directly. Set `StunServer` or `TurnServer` when the server is behind NAT.
- `AudioEnabled = false` for a video-only stream, as described above.

Measured glass to glass on a local network — a millisecond clock on the screen, captured, published over WHIP to MediaMTX, read back over WHEP and shown next to the original, 20 readings per codec: H.264 median 71 ms (56–131 ms), VP8 median 93 ms (36–130 ms).

For a step-by-step guide that builds this player in WPF and measures its latency with a clock on screen, see [Play a WebRTC Stream over WHEP in C# WPF](../Guides/webrtc-whep-player.md).

#### Platforms

Windows, macOS, Linux, iOS.

### WebRTC Source Block

The `WebRTCSourceBlock` receives video and audio from a WebRTC producer on a GStreamer WebRTC signalling server — the server a `WebRTCSinkBlock` runs, or a standalone `gst-webrtc-signalling-server`. Together with `WebRTCSinkBlock` it makes a two-way call between a .NET application and a web browser, with no media server. For streams from a WebRTC media server (MediaMTX, Janus, Cloudflare) use the `WHEPSourceBlock`.

The block outputs decoded video and audio. Their formats are the ones the producer's streams decode to: frame size, frame rate, sample rate and channel count come from the negotiated session, not from the block.

#### Block info

Name: WebRTCSourceBlock.

| Pin direction | Media type | Pins count |
| --- | :---: | :---: |
| Output video | Uncompressed | 0 or 1 |
| Output audio | Uncompressed | 0 or 1 |

#### Settings

The `WebRTCSourceBlock` is configured using `WebRTCSourceSettings`:

- `SignallingServer` (string): The signalling server, `ws://host:port` or `wss://host:port`. Default `ws://127.0.0.1:8443`, the server of a `WebRTCSinkBlock` with default settings on the same computer. The source does not check a `wss://` server's certificate: your own `WebRTCSinkBlock` with a certificate for your site's host name is reached at `wss://127.0.0.1:port`, and a server on another computer is encrypted but not authenticated, so use one on a network you trust.
- `ProducerPeerId` (string): The peer ID of the producer to receive from.
- `ConnectToFirstProducer` (bool): Receive from the first producer the server lists, when `ProducerPeerId` is not set. Default `false`. Leave it off when your own `WebRTCSinkBlock` runs the server: it is a producer there too.
- `StunServer` (string): A STUN server, `stun://host:port`. When not set, `stun://stun.l.google.com:19302` is used.
- `TurnServers` (string[]): TURN servers, `turn(s)://username:password@host:port`.
- `VideoEnabled` (bool): Create the `VideoOutput` pad. Default `true`.
- `AudioEnabled` (bool): Create the `AudioOutput` pad. Default `true`. At least one of the two must be on: the constructor throws `ArgumentException` otherwise.

The producer is chosen in this order: `ProducerPeerId` when set, otherwise the first producer when `ConnectToFirstProducer` is on, otherwise the block **waits for a producer to call it**. That last mode is how a browser page joins a call: the page registers as a producer and starts a session with the waiting block. In that mode, when the producer leaves, the block takes the next call through the same outputs.

A `SignallingServer` that is not a `ws://` or `wss://` address, or an empty `TurnServers` entry, fails the build with an error through `OnError`.

#### The sample pipeline

```mermaid
graph LR;
    WebRTCSourceBlock-->VideoRendererBlock;
    WebRTCSourceBlock-->AudioRendererBlock;
```

#### Sample code

```csharp
var pipeline = new MediaBlocksPipeline();

// Receive from a known producer on a signalling server.
var source = new WebRTCSourceBlock(new WebRTCSourceSettings
{
    SignallingServer = "ws://192.168.1.10:8443",
    ProducerPeerId = producerPeerId,
});

var videoRenderer = new VideoRendererBlock(pipeline, VideoView1) { IsSync = false };
var audioRenderer = new AudioRendererBlock();

pipeline.Connect(source.VideoOutput, videoRenderer.Input);
pipeline.Connect(source.AudioOutput, audioRenderer.Input);

await pipeline.StartAsync();
```

When the server is your own `WebRTCSinkBlock`, add the source with `AddBlockLive` after `StartAsync`: the sink's server is listening only once the pipeline runs. The [video call guide](../Guides/webrtc-video-call.md) shows the whole call, with the browser page and echo cancellation.

Check `WebRTCSourceBlock.IsAvailable()` before you build the pipeline: it reports whether the GStreamer `rswebrtc` plugin (`webrtcsrc`, from gst-plugins-rs) and `webrtcbin` are present. On Windows they ship in the `VisioForge.CrossPlatform.Core.Windows.Adds.x64` package.

#### Platforms

Windows (tested). The plugin also ships for macOS, Linux and iOS, as for `WHEPSourceBlock`; check `IsAvailable()` there.

## Other Source Blocks

### Screen Source Block

Screen source supports recording video from the screen. You can select the display (if more than one), the part of the screen to be recorded, and optional mouse cursor recording.

#### Settings

The `ScreenSourceBlock` uses platform-specific settings classes. The choice of settings class determines the underlying screen capture technology. The `ScreenCaptureSourceType` enum indicates the available technologies:

##### Windows

- `ScreenCaptureDX9SourceSettings` - Use `DirectX 9` for screen recording. (`ScreenCaptureSourceType.DX9`)
- `ScreenCaptureD3D11SourceSettings` - Use `Direct3D 11` Desktop Duplication for screen recording. Allows specific window capture. (`ScreenCaptureSourceType.D3D11DesktopDuplication`)
- `ScreenCaptureGDISourceSettings` - Use `GDI` for screen recording. (`ScreenCaptureSourceType.GDI`)

`ScreenCaptureGDISourceSettings` and `ScreenCaptureDX9SourceSettings` are obsolete. Use `ScreenCaptureD3D11SourceSettings`. `UpdateLiveSettings` on a running GDI or DX9 capture only stores the new position and cursor; they apply the next time capture starts. The default, empty `Rectangle` captures the whole monitor that `Monitor` selects, and `UpdateLiveSettings` does not move it: set `Rectangle` to the area to move. `ScreenCaptureDX9SourceSettings.Monitor` is the Direct3D 9 adapter index, not a position in `Screen.AllScreens`: `ScreenSourceBlock.GetDX9MonitorIndex(Screen.AllScreens[i])` returns the adapter of a display, and `ScreenSourceBlock.GetMonitorSize(Screen.AllScreens[i])` its size in physical pixels. `ScreenCaptureGDISourceSettings.Monitor` is the monitor's position in the `EnumDisplayMonitors` order instead.

##### macOS

`ScreenCaptureMacOSSourceSettings` - Use `AVFoundation` for screen recording. (`ScreenCaptureSourceType.AVFoundation`) `Rectangle` is in the physical pixels of the display `Monitor` selects, so the frame has its size; on a Retina display a point is two pixels. A rectangle that does not fit the display fails the start, and `UpdateLiveSettings` moves it while the capture runs, at the size it started with.

##### Linux

`ScreenCaptureXDisplaySourceSettings` - Use `X11` (XDisplay) for screen recording. (`ScreenCaptureSourceType.XDisplay`)

##### iOS

`IOSScreenSourceSettings` - Use `AVFoundation` for current window/app recording. (`ScreenCaptureSourceType.IOSScreen`)

#### Block info

Name: ScreenSourceBlock.

| Pin direction | Media type | Pins count |
| --- | :---: | :---: |
| Output video | uncompressed video | 1 |

#### The sample pipeline

```mermaid
graph LR;
    ScreenSourceBlock-->H264EncoderBlock;
    H264EncoderBlock-->MP4SinkBlock;
```

#### Sample code

```csharp
// create pipeline
var pipeline = new MediaBlocksPipeline();

// create source settings
var screenSourceSettings = new ScreenCaptureDX9SourceSettings() { FrameRate = 15 };

// create source block
var screenSourceBlock = new ScreenSourceBlock(screenSourceSettings);

// create video encoder block and connect it to the source block
var h264EncoderBlock = new H264EncoderBlock(new OpenH264EncoderSettings());
pipeline.Connect(screenSourceBlock.Output, h264EncoderBlock.Input);

// create MP4 sink block and connect it to the encoder block
var mp4SinkBlock = new MP4SinkBlock(new MP4SinkSettings(@"output.mp4"));
pipeline.Connect(h264EncoderBlock.Output, mp4SinkBlock.CreateNewInput(MediaBlockPadMediaType.Video));

// run pipeline
await pipeline.StartAsync();
```

#### [Windows] Window capture

You can capture a specific window by using the `ScreenCaptureD3D11SourceSettings` class.

```csharp
// create Direct3D11 source
var source = new ScreenCaptureD3D11SourceSettings();

// set frame rate
source.FrameRate = new VideoFrameRate(30);

// get handle of the window
var wih = new System.Windows.Interop.WindowInteropHelper(this);
source.WindowHandle = wih.Handle;

// create source block using the D3D11 settings built above
var screenSourceBlock = new ScreenSourceBlock(source);

// other code is the same as above
```

#### Sample applications

- [Screen Capture Demo (WPF)](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Blocks%20SDK/WPF/CSharp/Screen%20Capture)
- [Screen Capture Demo (MAUI)](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Blocks%20SDK/MAUI/ScreenCaptureMB)
- [Screen Capture Demo (iOS)](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Blocks%20SDK/iOS/ScreenCapture)

#### Platforms

Windows, macOS, Linux, iOS.

### Fallback Switch Source Block

The `FallbackSwitchSourceBlock` wraps a primary video source and automatically switches to fallback content when the main source fails or becomes unavailable — ideal for reliable live streaming pipelines.

#### Block info

Name: FallbackSwitchSourceBlock.

| Pin direction | Media type | Pins count |
| --- | :---: | :---: |
| Output video | Uncompressed video | 1 |
| Output audio | Uncompressed audio | 1 |

#### Supported main source types

The first constructor argument is `IVideoSourceSettings`. Supported implementations:

- `RTSPSourceSettings` — RTSP stream
- `SRTSourceSettings` — SRT stream
- `NDISourceSettings` — NDI source
- `RTMPSourceSettings` — RTMP stream
- `HTTPSourceSettings` — HTTP stream

#### Settings

**`FallbackSwitchSettings`**

| Property | Type | Default | Description |
| --- | --- | :---: | --- |
| `Enabled` | `bool` | `false` | Enable fallback switching |
| `Fallback` | `FallbackSwitchSettingsBase` | `null` | Fallback content configuration |
| `EnableVideo` | `bool` | `true` | Apply fallback to video |
| `EnableAudio` | `bool` | `true` | Apply fallback to audio |
| `MinLatencyMs` | `int` | `0` | Minimum latency before switching |
| `FallbackVideoCaps` | `string` | `null` | Video caps override (e.g., `"video/x-raw,width=1920,height=1080"`) |
| `FallbackAudioCaps` | `string` | `null` | Audio caps override |

**`FallbackSwitchSettingsBase`** properties (shared by all fallback types):

| Property | Type | Default | Description |
| --- | --- | :---: | --- |
| `TimeoutMs` | `int` | `5000` | Milliseconds before switching to fallback |
| `RestartTimeoutMs` | `int` | `5000` | Milliseconds before retrying the main source |
| `RetryTimeoutMs` | `int` | `60000` | Milliseconds before stopping retries |
| `ImmediateFallback` | `bool` | `false` | Switch to fallback immediately on error |
| `RestartOnEos` | `bool` | `false` | Restart main source on end-of-stream |
| `ManualUnblock` | `bool` | `false` | Require manual `Unblock()` call to resume main source |

**Fallback content types** (set `Fallback` to one of):

- `StaticTextFallbackSettings` — text overlay with configurable font, color, and position
- `StaticImageFallbackSettings` — displays a static image (file path, scale, aspect ratio options)
- `MediaBlockFallbackSettings` — plays a fallback URI

**Diagnostic methods:**

- `GetStatus()` — returns the state as a string: `Stopped`, `Buffering`, `Retrying` or `Running` (`Not initialized` before the pipeline starts)
- `GetStatistics()` — returns a dictionary of retry and buffering statistics: `NumRetry` and `NumFallbackRetry` (`ulong`), `BufferingPercent` and `FallbackBufferingPercent` (`int`), `LastRetryReason` and `LastFallbackRetryReason` (`int`: 0 none, 1 error, 2 end of stream, 3 state change failure, 4 timeout)
- `Unblock()` — manually unblocks when `ManualUnblock` is enabled

#### The sample pipeline

```mermaid
graph LR;
    FallbackSwitchSourceBlock -- Video --> VideoRendererBlock;
    FallbackSwitchSourceBlock -- Audio --> AudioRendererBlock;
```

#### Sample code

```csharp
var pipeline = new MediaBlocksPipeline();

// RTSPSourceSettings has a private constructor — build it via the CreateAsync factory.
var mainSettings = await RTSPSourceSettings.CreateAsync(
    uri: new Uri("rtsp://camera.example.com/stream"),
    login: null,
    password: null,
    audioEnabled: true);

var fallbackSettings = new FallbackSwitchSettings
{
    Enabled = true,
    Fallback = new StaticTextFallbackSettings
    {
        Text = "Stream unavailable",
        BackgroundColor = SKColors.Black,
        TextColor = SKColors.White
    }
};

var source = new FallbackSwitchSourceBlock(mainSettings, fallbackSettings);

var videoRenderer = new VideoRendererBlock(pipeline, VideoView1);
pipeline.Connect(source.VideoOutput, videoRenderer.Input);

var audioRenderer = new AudioRendererBlock();
pipeline.Connect(source.AudioOutput, audioRenderer.Input);

await pipeline.StartAsync();
```

#### Platforms

Windows, macOS, Linux, iOS, Android.

### Virtual Video Source Block

VirtualVideoSourceBlock is used to produce test video data in a wide variety of video formats. The type of test data is controlled by the settings.

#### Settings

The `VirtualVideoSourceBlock` is configured using `VirtualVideoSourceSettings`. Key properties:

- `Pattern` (`VirtualVideoSourcePattern` enum): Specifies the type of test pattern to generate. See `VirtualVideoSourcePattern` enum below for available patterns. Default is `SMPTE`.
- `Width` (int): Width of the output video (default 1280).
- `Height` (int): Height of the output video (default 720).
- `FrameRate` (`VideoFrameRate`): Frame rate of the output video (default 30fps).
- `Format` (`VideoFormatX` enum): Pixel format of the video (default `RGB`).
- `ForegroundColor` (`SKColor`): For patterns that use a foreground color (e.g., `SolidColor`), this property defines it (default `SKColors.White`).

Constructors:

- `VirtualVideoSourceSettings()`: Default constructor.
- `VirtualVideoSourceSettings(int width, int height, VideoFrameRate frameRate)`: Initializes with specified dimensions and frame rate.

##### `VirtualVideoSourcePattern` Enum

Defines the test pattern generated by `VirtualVideoSourceBlock`:

- `SMPTE` (0): SMPTE 100% color bars.
- `Snow` (1): Random (television snow).
- `Black` (2): 100% Black.
- `White` (3): 100% White.
- `Red` (4), `Green` (5), `Blue` (6): Solid colors.
- `Checkers1` (7) to `Checkers8` (10): Checkerboard patterns with 1, 2, 4, or 8 pixel squares.
- `Circular` (11): Circular pattern.
- `Blink` (12): Blinking pattern.
- `SMPTE75` (13): SMPTE 75% color bars.
- `ZonePlate` (14): Zone plate.
- `Gamut` (15): Gamut checkers.
- `ChromaZonePlate` (16): Chroma zone plate.
- `SolidColor` (17): A solid color, defined by `ForegroundColor`.
- `Ball` (18): Moving ball.
- `SMPTE100` (19): Alias for SMPTE 100% color bars.
- `Bar` (20): Bar pattern.
- `Pinwheel` (21): Pinwheel pattern.
- `Spokes` (22): Spokes pattern.
- `Gradient` (23): Gradient pattern.
- `Colors` (24): Various colors pattern.
- `SMPTERP219` (25): SMPTE test pattern, RP 219 conformant.

#### Block info

Name: VirtualVideoSourceBlock.

| Pin direction | Media type | Pins count |
| --- | :---: | :---: |
| Output video | uncompressed video | 1 |

#### The sample pipeline

```mermaid
graph LR;
    VirtualVideoSourceBlock-->VideoRendererBlock;
```

#### Sample code

```csharp
var pipeline = new MediaBlocksPipeline();

var audioSourceBlock = new VirtualAudioSourceBlock(new VirtualAudioSourceSettings());
var videoSourceBlock = new VirtualVideoSourceBlock(new VirtualVideoSourceSettings());
                      
var videoRenderer = new VideoRendererBlock(pipeline, VideoView1);
pipeline.Connect(videoSourceBlock.Output, videoRenderer.Input);

var audioRenderer = new AudioRendererBlock();
pipeline.Connect(audioSourceBlock.Output, audioRenderer.Input);

await pipeline.StartAsync();
```

#### Platforms

Windows, macOS, Linux, iOS, Android.

### Virtual Audio Source Block

VirtualAudioSourceBlock is used to produce test audio data in a wide variety of audio formats. The type of test data is controlled by the settings.

#### Settings

The `VirtualAudioSourceBlock` is configured using `VirtualAudioSourceSettings`. Key properties:

- `Wave` (`VirtualAudioSourceSettingsWave` enum): Specifies the type of audio waveform to generate. See `VirtualAudioSourceSettingsWave` enum below. Default `Sine`.
- `Format` (`AudioFormatX` enum): Audio sample format (default `S16LE`).
- `SampleRate` (int): Sample rate in Hz (default 48000).
- `Channels` (int): Number of audio channels (default 2).
- `Volume` (double): Volume of the test signal (0.0 to 1.0, default 0.8).
- `Frequency` (double): Frequency of the test signal in Hz (e.g., for Sine wave, default 440).
- `IsLive` (bool): Indicates if the source is live (default `true`).
- `ApplyTickRamp` (bool): Apply ramp to tick samples (default `false`).
- `CanActivatePull` (bool): Can activate in pull mode (default `false`).
- `CanActivatePush` (bool): Can activate in push mode (default `true`).
- `MarkerTickPeriod` (uint): Make every Nth tick a marker tick (for `Ticks` wave, 0 = no marker, default 0).
- `MarkerTickVolume` (double): Volume of marker ticks (default 1.0).
- `SamplesPerBuffer` (int): Number of samples in each outgoing buffer (default 1024).
- `SinePeriodsPerTick` (uint): Number of sine wave periods in one tick (for `Ticks` wave, default 10).
- `TickInterval` (`TimeSpan`): Distance between start of current and start of next tick (default 1 second).
- `TimestampOffset` (`TimeSpan`): An offset added to timestamps (default `TimeSpan.Zero`).

Constructor:

- `VirtualAudioSourceSettings(VirtualAudioSourceSettingsWave wave = VirtualAudioSourceSettingsWave.Ticks, int sampleRate = 48000, int channels = 2, AudioFormatX format = AudioFormatX.S16LE)`

##### `VirtualAudioSourceSettingsWave` Enum

Defines the waveform for `VirtualAudioSourceBlock`:

- `Sine` (0): Sine wave.
- `Square` (1): Square wave.
- `Saw` (2): Sawtooth wave.
- `Triangle` (3): Triangle wave.
- `Silence` (4): Silence.
- `WhiteNoise` (5): White uniform noise.
- `PinkNoise` (6): Pink noise.
- `SineTable` (7): Sine table.
- `Ticks` (8): Periodic Ticks.
- `GaussianNoise` (9): White Gaussian noise.
- `RedNoise` (10): Red (Brownian) noise.
- `BlueNoise` (11): Blue noise.
- `VioletNoise` (12): Violet noise.

#### Block info

Name: VirtualAudioSourceBlock.

| Pin direction | Media type | Pins count |
| --- | :---: | :---: |
| Output audio | uncompressed audio | 1 |

#### The sample pipeline

```mermaid
graph LR;
    VirtualAudioSourceBlock-->AudioRendererBlock;
```

#### Sample code

```csharp
var pipeline = new MediaBlocksPipeline();

var audioSourceBlock = new VirtualAudioSourceBlock(new VirtualAudioSourceSettings());
var videoSourceBlock = new VirtualVideoSourceBlock(new VirtualVideoSourceSettings());
                      
var videoRenderer = new VideoRendererBlock(pipeline, VideoView1);
pipeline.Connect(videoSourceBlock.Output, videoRenderer.Input);

var audioRenderer = new AudioRendererBlock();
pipeline.Connect(audioSourceBlock.Output, audioRenderer.Input);

await pipeline.StartAsync();
```

#### Platforms

Windows, macOS, Linux, iOS, Android.

### Demuxer Source Block

The Demuxer Source Block is used to demultiplex local media files into their constituent elementary streams (video, audio, subtitles). It allows for selective rendering of these streams.

#### Block info

Name: DemuxerSourceBlock.

| Pin direction   | Media type         | Pins count  |
|-----------------|:--------------------:|:-----------:|
| Output video    | Depends on file    | 0 or 1      |
| Output audio    | Depends on file    | 0 or 1+     |
| Output subtitle | Depends on file    | 0 or 1+     |

#### The sample pipeline

```mermaid
graph LR;
    DemuxerSourceBlock -- Video Stream --> VideoRendererBlock;
    DemuxerSourceBlock -- Audio Stream --> AudioRendererBlock;
```

#### Sample code

```csharp
var pipeline = new MediaBlocksPipeline();

// Create settings, ensure to await CreateAsync
var demuxerSettings = await DemuxerSourceSettings.CreateAsync(
    "path/to/your/video.mp4", 
    renderVideo: true, 
    renderAudio: true, 
    renderSubtitle: false);

if (demuxerSettings == null)
{
    Console.WriteLine("Failed to initialize demuxer settings. Ensure the file exists and is readable.");
    return;
}

var demuxerSource = new DemuxerSourceBlock(demuxerSettings);

// Setup video rendering if video is available and rendered
if (demuxerSettings.RenderVideo && demuxerSource.VideoOutput != null)
{
    var videoRenderer = new VideoRendererBlock(pipeline, VideoView1); // Assuming VideoView1 is your display control
    pipeline.Connect(demuxerSource.VideoOutput, videoRenderer.Input);
}

// Setup audio rendering if audio is available and rendered
if (demuxerSettings.RenderAudio && demuxerSource.AudioOutput != null)
{
    var audioRenderer = new AudioRendererBlock();
    pipeline.Connect(demuxerSource.AudioOutput, audioRenderer.Input);
}

// Start pipeline
await pipeline.StartAsync();
```

#### Sample applications

- No specific sample application link, but can be used in player-like scenarios.

#### Platforms

Windows, macOS, Linux, iOS, Android.

### Image Video Source Block

The Image Video Source Block generates a video stream from a static image file (e.g., JPG, PNG). It repeatedly outputs the image as video frames according to the specified frame rate.

#### Block info

Name: ImageVideoSourceBlock.

| Pin direction | Media type         | Pins count |
|---------------|:--------------------:|:----------:|
| Output video  | Uncompressed video | 1          |

#### The sample pipeline

```mermaid
graph LR;
    ImageVideoSourceBlock-->VideoRendererBlock;
```

#### Sample code

```csharp
var pipeline = new MediaBlocksPipeline();

// Create image video source settings
var imageSourceSettings = new ImageVideoSourceSettings("path/to/your/image.jpg"); // Replace with your image path
imageSourceSettings.FrameRate = new VideoFrameRate(10); // Output 10 frames per second
imageSourceSettings.IsLive = true; // Treat as a live source (optional)
// imageSourceSettings.NumBuffers = 100; // Optional: output only 100 frames then stop

var imageSource = new ImageVideoSourceBlock(imageSourceSettings);

// Create video renderer
var videoRenderer = new VideoRendererBlock(pipeline, VideoView1); // Assuming VideoView1 is your display control

// Connect blocks
pipeline.Connect(imageSource.Output, videoRenderer.Input);

// Start pipeline
await pipeline.StartAsync();
```

#### Remarks

PNG and JPEG files are decoded by GStreamer. Every other format SkiaSharp decodes (BMP, GIF, ICO, WebP, WBMP and more) is converted to PNG with SkiaSharp when the block is built. An animated GIF plays its animation; any other image, an animated WebP included, shows its first frame. A format SkiaSharp has no codec for, such as HEIF or AVIF, makes the `ImageVideoSourceSettings` constructor throw an `InvalidOperationException`. The constructor does not decode the image, so a damaged file with a valid header is reported later, as a pipeline error when the pipeline starts.

#### Platforms

Windows, macOS, Linux, iOS, Android.

### Text Overlay Source Block

The `TextOverlaySourceBlock` generates a video stream displaying configurable text on a solid background. It uses GStreamer's `videotestsrc` and `textoverlay` elements internally. This block is useful as a placeholder or fallback source — for example, showing "No Signal" when a primary camera is unavailable.

#### Block info

Name: TextOverlaySourceBlock.

| Pin direction | Media type | Pins count |
| --- | :---: | :---: |
| Output video | Uncompressed video | 1 |

#### Settings

The block is configured via `StaticTextFallbackSettings`:

| Property | Type | Default | Description |
| --- | --- | :---: | --- |
| `Text` | `string` | `"Source Unavailable"` | Text to display |
| `FontFamily` | `string` | `"Arial"` | Font family name |
| `FontSize` | `float` | `24` | Font size in points, scaled with the frame width relative to 640 pixels. On Windows the points are converted to pixels at the DPI Windows reports to the application, so in a DPI-aware application the text is larger with display scaling above 100% |
| `FontStyle` | `FontStyle` | `Normal` | Font style (Normal, Italic, Oblique) |
| `TextColor` | `SKColor` | White | Text color |
| `BackgroundColor` | `SKColor` | Black | Background fill color |
| `Position` | `SKPoint` | `(0.5, 0.5)` | With `CenterAlign`, the point of the frame the text is centered on (proportions 0–1), kept inside the frame near an edge. Without it, where the text sits in the frame: `0` flush left/top, `0.5` centered, `1` flush right/bottom. Values outside 0–1 are clamped |
| `CenterAlign` | `bool` | `true` | Center the text on `Position`; otherwise `Position` aligns the text within the frame |

#### The sample pipeline

```mermaid
graph LR;
    TextOverlaySourceBlock-->VideoRendererBlock;
```

#### Sample code

```csharp
var pipeline = new MediaBlocksPipeline();

var settings = new StaticTextFallbackSettings
{
    Text = "No Signal",
    FontSize = 36,
    TextColor = SKColors.White,
    BackgroundColor = SKColors.Black
};

var textSource = new TextOverlaySourceBlock(settings);

var videoRenderer = new VideoRendererBlock(pipeline, VideoView1);
pipeline.Connect(textSource.Output, videoRenderer.Input);

await pipeline.StartAsync();
```

#### Platforms

Windows, macOS, Linux, iOS, Android.

### Video Mixer Source Block

The `VideoMixerSourceBlock` composites multiple video sources into a single output stream. Each input is placed at a configurable rectangle on the output canvas. During playback the block supports live repositioning, opacity fading, and chroma key removal per input.

The mixer backend is controlled by `VideoMixerType`: CPU (default), OpenGL, or Direct3D 11. OpenGL needs a GPU with shader support: on a virtual machine with a basic display adapter or a server without a GPU, the start of the pipeline, `VideoCaptureCoreX` or `MediaPlayerCoreX` returns `false` and `OnError` gives the reason; use `VideoMixerType.CPU` there.

#### Block info

Name: VideoMixerSourceBlock.

| Pin direction | Media type | Pins count |
| --- | :---: | :---: |
| Output video | Uncompressed video | 1 |

#### Settings (`VideoMixerSourceSettings`)

| Property | Type | Default | Description |
| --- | --- | :---: | --- |
| `Width` | `int` | `1920` | Output canvas width in pixels |
| `Height` | `int` | `1080` | Output canvas height in pixels |
| `FrameRate` | `VideoFrameRate` | `FPS_30` | Output frame rate |
| `MixerType` | `VideoMixerType` | `CPU` | Rendering backend (CPU, OpenGL, D3D11) |

Use `settings.Add(source, rect)` or `settings.Add(source, left, top, width, height)` to register each input source and its bounding rectangle on the canvas.

#### Runtime control

The block implements `IVideoMixerControl` for live updates:

- `Input_Move(id, rect, duration, startAlpha, endAlpha)` — animate position and opacity
- `Input_Update(stream)` — update stream properties
- `Input_UpdateChromaKeySettings(id, settings)` — change chroma key
- `StartFadeIn(id, duration)` / `StartFadeOut(id, duration)` — fade controls
- `Input_List()` — enumerate all input streams

#### The sample pipeline

```mermaid
graph LR;
    Source1-->VideoMixerSourceBlock;
    Source2-->VideoMixerSourceBlock;
    VideoMixerSourceBlock-->VideoRendererBlock;
```

#### Sample code

```csharp
var pipeline = new MediaBlocksPipeline();

var settings = new VideoMixerSourceSettings(1920, 1080, VideoFrameRate.FPS_30);

// Add a file source on the left half. Add takes source SETTINGS, not blocks - the mixer
// creates the source block for each entry itself.
// Rect is (left, top, right, bottom), so the right half ends at 1920, not at its width.
settings.Add(await UniversalSourceSettings.CreateAsync("source1.mp4"), new Rect(0, 0, 960, 1080));

// Add a webcam on the right half
settings.Add(videoSourceSettings, new Rect(960, 0, 1920, 1080));

var mixer = new VideoMixerSourceBlock(pipeline, settings);

var videoRenderer = new VideoRendererBlock(pipeline, VideoView1);
pipeline.Connect(mixer.Output, videoRenderer.Input);

await pipeline.StartAsync();
```

#### Availability

`VideoMixerSourceBlock.IsAvailable()` returns `true` if the required GStreamer compositor elements are available.

#### Platforms

Windows, macOS, Linux, iOS, Android.

### WebView2 Source Block

The `WebView2SourceBlock` renders a Microsoft Edge WebView2 browser surface as a live video source. It is useful for capturing web pages, HTML overlays, dashboards, or interactive content as a video stream. Windows-only — it requires the Microsoft Edge WebView2 runtime and the GStreamer `webview2` plugin.

#### Block info

Name: WebView2SourceBlock.

| Pin direction | Media type | Pins count |
| --- | :---: | :---: |
| Output video | Uncompressed video | 1 |

#### Settings (WebView2SourceSettings)

| Property | Type | Default | Description |
| --- | --- | :---: | --- |
| `Location` | `string` | `"about:blank"` | URL to display. |
| `JavaScript` | `string` | `null` | JavaScript to run when navigation completes. |
| `Adapter` | `int` | `-1` | DXGI adapter index (`-1` for any device). |
| `ProcessingDeadline` | `ulong` | `20000000` | Maximum processing time for a buffer, in nanoseconds. |
| `UserDataFolder` | `string` | `null` | Absolute path to the WebView2 user data folder. `null`: `<exe>.WebView2` next to the application's executable or, if that folder can't be written (an app under Program Files), a folder under `%LocalAppData%\VisioForge\WebView2`. A packaged (MSIX) app uses its package's `LocalState` folder. |

#### The sample pipeline

```mermaid
graph LR;
    WebView2SourceBlock-->VideoRendererBlock;
```

#### Sample code

```csharp
// create pipeline
var pipeline = new MediaBlocksPipeline();

// create source settings (pass the URL via the constructor)
var settings = new WebView2SourceSettings("https://www.visioforge.com/");

// create source block
var webViewSource = new WebView2SourceBlock(settings);

// create video renderer block and connect it to the source block
var videoRenderer = new VideoRendererBlock(pipeline, VideoView1);
pipeline.Connect(webViewSource.Output, videoRenderer.Input);

// run pipeline
await pipeline.StartAsync();
```

#### Availability

`WebView2SourceBlock.IsAvailable()` returns `true` if the GStreamer `webview2` plugin is installed.

#### Platforms

Windows.

## Push Source Blocks

Push Source blocks allow you to feed media data (video, audio, JPEG images, or generic data) directly into the Media Blocks pipeline from your application code. This is useful when your media originates from a custom source, such as a proprietary capture device, a network stream not supported by built-in blocks, or procedurally generated content.

The behavior of push sources is generally controlled by common settings available through the `IPushSourceSettings` interface, implemented by specific push source settings classes:

- `IsLive` (bool): Indicates if the source is live. Defaults vary by type (e.g., `true` for audio/video).
- `DoTimestamp` (bool): If `true`, the block will attempt to generate timestamps for the pushed data.
- `StreamType` (`PushSourceStreamType` enum: `Stream` or `SeekableStream`): Defines the stream characteristics.
- `PushFormat` (`PushSourceFormat` enum: `Bytes`, `Time`, `Default`, `Automatic`): Controls how data is pushed (e.g., based on byte count or time).
- `BlockPushData` (bool): If `true`, the push operation will block until the data is consumed by the pipeline.

The specific type of push source is determined by the `PushSourceType` enum: `Video`, `Audio`, `Data`, `JPEG`.

### Push Video Source Block

Allows pushing raw video frames into the pipeline.

#### Block info

Name: PushVideoSourceBlock.

| Pin direction | Media type         | Pins count |
|---------------|:--------------------:|:----------:|
| Output video  | Uncompressed video | 1          |

#### Settings

Configured using `PushVideoSourceSettings`:

- `Width` (int): Width of the video frames.
- `Height` (int): Height of the video frames.
- `FrameRate` (`VideoFrameRate`): Frame rate of the video.
- `Format` (`VideoFormatX` enum): Pixel format of the video frames (e.g., `RGB`, `NV12`, `I420`).
- Inherits common push settings like `IsLive` (defaults to `true`), `DoTimestamp`, `StreamType`, `PushFormat`, `BlockPushData`.

Constructor: `PushVideoSourceSettings(int width, int height, VideoFrameRate frameRate, VideoFormatX format = VideoFormatX.RGB)`

#### The sample pipeline

```mermaid
graph LR;
    PushVideoSourceBlock-->VideoEncoderBlock-->MP4SinkBlock;
    PushVideoSourceBlock-->VideoRendererBlock;
```

#### Sample code

```csharp
var pipeline = new MediaBlocksPipeline();

// Configure push video source
var videoPushSettings = new PushVideoSourceSettings(
    width: 640, 
    height: 480, 
    frameRate: new VideoFrameRate(30), 
    format: VideoFormatX.RGB);
// videoPushSettings.IsLive = true; // Default

var videoPushSource = new PushVideoSourceBlock(videoPushSettings);

var videoRenderer = new VideoRendererBlock(pipeline, VideoView1);
pipeline.Connect(videoPushSource.Output, videoRenderer.Input);

await pipeline.StartAsync();

// Push frames from your application:
// var frame = new VideoFrameX(pixels, width, height, stride, VideoFormatX.RGB);
// videoPushSource.PushFrame(frame);
// frame.Free(); // Release the memory this constructor allocated
// videoPushSource.ClearQueue(); // Clear buffered frames if needed
```

`PushFrame` keeps no reference to the frame, so you can reuse or free it as soon as the call returns. Free a frame whose memory was allocated for you (array constructor, `Alloc`, `Clone`), or it leaks memory; the frame is unusable afterwards. A frame that wraps a buffer owned by you or the SDK, such as one from an `IntPtr` constructor or an `OnVideoFrameBuffer` event, needs no `Free()`: it releases nothing there, and the buffer stays its owner's to free.

#### Platforms

Windows, macOS, Linux, iOS, Android.

### Push Audio Source Block

Allows pushing raw audio samples into the pipeline.

#### Block info

Name: PushAudioSourceBlock.

| Pin direction | Media type         | Pins count |
|---------------|:--------------------:|:----------:|
| Output audio  | Uncompressed audio | 1          |

#### Settings

Configured using `PushAudioSourceSettings`:

- `SampleRate` (int): Sample rate of the audio (e.g., 44100, 48000).
- `Channels` (int): Number of audio channels (e.g., 1 for mono, 2 for stereo).
- `Format` (`AudioFormatX` enum): Format of the audio samples (e.g., `S16LE` for 16-bit signed little-endian PCM).
- Inherits common push settings like `IsLive` (defaults to `true`), `DoTimestamp`, `StreamType`, `PushFormat`, `BlockPushData`.

Constructor: `PushAudioSourceSettings(bool isLive = true, int sampleRate = 48000, int channels = 2, AudioFormatX format = AudioFormatX.S16LE)`

#### The sample pipeline

```mermaid
graph LR;
    PushAudioSourceBlock-->AudioEncoderBlock-->MP4SinkBlock;
    PushAudioSourceBlock-->AudioRendererBlock;
```

#### Sample code

```csharp
var pipeline = new MediaBlocksPipeline();

// Configure push audio source
var audioPushSettings = new PushAudioSourceSettings(
    isLive: true, 
    sampleRate: 44100, 
    channels: 2, 
    format: AudioFormatX.S16LE);

var audioPushSource = new PushAudioSourceBlock(audioPushSettings);

var audioRenderer = new AudioRendererBlock();
pipeline.Connect(audioPushSource.Output, audioRenderer.Input);

await pipeline.StartAsync();

// Push audio data from your application:
// var frame = new AudioFrame(...);
// audioPushSource.PushData(frame);
// Or raw bytes: audioPushSource.PushData(audioData, audioData.Length);
```

#### Platforms

Windows, macOS, Linux, iOS, Android.

### Push Data Source Block

Allows pushing generic byte data into the pipeline. The interpretation of this data depends on the `Caps` (capabilities) specified.

#### Block info

Name: `PushSourceBlock` (configured for data).

| Pin direction | Media type | Pins count |
|---------------|:----------:|:----------:|
| Output data   | Custom     | 1          |

#### Settings

Configured using `PushDataSourceSettings`:

- `Caps` (`Gst.Caps`): GStreamer capabilities string describing the data format (e.g., "video/x-h264, stream-format=byte-stream"). This is crucial for downstream blocks to understand the data.
- `PadMediaType` (`MediaBlockPadMediaType` enum): Specifies the type of the output pad (e.g., `Video`, `Audio`, `Data`, `Auto`).
- Inherits common push settings like `IsLive`, `DoTimestamp`, `StreamType`, `PushFormat`, `BlockPushData`.

#### The sample pipeline

```mermaid
graph LR;
    PushDataSourceBlock-->ParserOrDecoder-->Renderer;
```

Example: Pushing H.264 Annex B byte stream

```mermaid
graph LR;
    PushDataSourceBlock-->H264ParseBlock-->H264DecoderBlock-->VideoRendererBlock;
```

#### Sample code

```csharp
var pipeline = new MediaBlocksPipeline();

// Configure push data source for H.264 byte stream
var dataPushSettings = new PushDataSourceSettings();
dataPushSettings.Caps = new Gst.Caps("video/x-h264, stream-format=(string)byte-stream");
dataPushSettings.PadMediaType = MediaBlockPadMediaType.Video;
// dataPushSettings.IsLive = true; // Set if live

var dataPushSource = new PushSourceBlock(dataPushSettings);

// Example: Decode and render H.264 stream
var h264Parser = new H264ParseBlock();
var h264Decoder = new H264DecoderBlock(); // H.264 decoder (auto-selects a concrete IH264DecoderSettings)
var videoRenderer = new VideoRendererBlock(pipeline, VideoView1);

pipeline.Connect(dataPushSource.Output, h264Parser.Input);
pipeline.Connect(h264Parser.Output, h264Decoder.Input);
pipeline.Connect(h264Decoder.Output, videoRenderer.Input);

// Start pipeline
await pipeline.StartAsync();

// In a separate thread or task, push H.264 NALUs:
// byte[] naluData = ... ; // Your H.264 NALU data
// dataPushSource.PushFrame(naluData);
```

#### Platforms

Windows, macOS, Linux, iOS, Android.

### Push JPEG Source Block

Allows pushing individual JPEG images, which are then output as a video stream.

#### Block info

Name: `PushSourceBlock` (configured for JPEG).

| Pin direction | Media type         | Pins count |
|---------------|:--------------------:|:----------:|
| Output video  | Uncompressed video | 1          |

#### Settings

Configured using `PushJPEGSourceSettings`:

- `Width` (int): Width of the decoded JPEG images.
- `Height` (int): Height of the decoded JPEG images.
- `FrameRate` (`VideoFrameRate`): The frame rate at which the JPEG images will be presented as a video stream.
- Inherits common push settings like `IsLive` (defaults to `true`), `DoTimestamp`, `StreamType`, `PushFormat`, `BlockPushData`.

Constructor: `PushJPEGSourceSettings(int width, int height, VideoFrameRate frameRate)`

#### The sample pipeline

```mermaid
graph LR;
    PushJPEGSourceBlock-->VideoRendererBlock;
    PushJPEGSourceBlock-->VideoEncoderBlock-->MP4SinkBlock;
```

#### Sample code

```csharp
var pipeline = new MediaBlocksPipeline();

// Configure push JPEG source
var jpegPushSettings = new PushJPEGSourceSettings(
    width: 1280, 
    height: 720, 
    frameRate: new VideoFrameRate(10)); // Present JPEGs as a 10 FPS video

var jpegPushSource = new PushSourceBlock(jpegPushSettings);

// Example: Render the video stream from JPEGs
var videoRenderer = new VideoRendererBlock(pipeline, VideoView1);
pipeline.Connect(jpegPushSource.Output, videoRenderer.Input);

// Start pipeline
await pipeline.StartAsync();

// In a separate thread or task, push JPEG image data:
// byte[] jpegImageData = File.ReadAllBytes("image.jpg");
// jpegPushSource.PushFrame(jpegImageData); 
// Call PushFrame for each new JPEG image.
```

#### Platforms

Windows, macOS, Linux, iOS, Android.

### H264 Push Source Block

The H264 Push Source Block allows pushing raw H.264 encoded data directly into a Media Blocks pipeline for decoding and rendering. It wraps a GStreamer `appsrc` element configured for H.264 byte-stream input.

This block is designed for scenarios where you receive raw H.264 encoded data from an external source (such as an RTSP callback, a custom network transport, or a file reader) and need to decode and display it. It automatically handles:

- **AVC-to-byte-stream conversion**: RTSP and many other sources deliver H.264 in AVC format (4-byte length-prefixed NAL units). The block automatically converts this to Annex B byte-stream format (start codes) expected by GStreamer's H.264 parser.
- **PTS rebasing**: Presentation timestamps from external sources (e.g., RTSP cameras) are on the source's time base, which may be far from zero. The block rebases all timestamps relative to the first frame so the pipeline clock starts near zero, preventing display delays.

#### Block info

Name: H264PushSourceBlock.

| Pin direction | Media type | Pins count |
| --- | :---: | :---: |
| Output video | H.264 encoded (byte-stream) | 1 |

#### Properties

- `DoTimestamp` (bool): When `true`, the appsrc auto-generates timestamps using the pipeline clock (lowest latency, but breaks A/V sync). When `false` (default), the PTS provided to `PushData()` is used after rebasing. Must be set before pipeline start.
- `InputFormat` (`H264InputFormat`): The format of the pushed data — `Auto` (default), `AVC` (4-byte length-prefixed NAL units, converted to byte-stream) or `ByteStream` (Annex B start codes, pushed as is). `Auto` detects the format from the first buffer that leaves no doubt and keeps it until the pipeline stops. A single NAL unit behind a 3-byte start code can also read as AVC, and AVC with bytes past its last NAL unit as byte-stream, so set the format explicitly when you know your source.

#### Methods

- `PushData(byte[] data, int length, TimeSpan timestamp)`: Push H.264 encoded data with a presentation timestamp. Handles AVC-to-byte-stream conversion and PTS rebasing automatically. Returns `FlowReturn` status.
- `PushData(byte[] data, int length)`: Push H.264 data without a timestamp (uses `TimeSpan.Zero`).
- `SendEOS()`: Signal end of stream to the pipeline.

#### The sample pipeline

The typical pipeline connects H264PushSourceBlock through a parser and decoder to a video renderer:

```mermaid
graph LR;
    H264PushSourceBlock-->H264ParseBlock;
    H264ParseBlock-->H264DecoderBlock;
    H264DecoderBlock-->VideoRendererBlock;
```

#### Two-pipeline architecture with RTSP callback

A common use case is the two-pipeline pattern: one pipeline captures raw H.264 from an RTSP camera, and a second pipeline decodes and displays it. This gives you access to the raw encoded bytes between capture and decode.

```mermaid
graph LR;
    subgraph "Pipeline 1 - Grabber"
        RTSPRAWSourceBlock-->BufferSinkBlock;
    end
    subgraph "Pipeline 2 - Player"
        H264PushSourceBlock-->H264ParseBlock;
        H264ParseBlock-->H264DecoderBlock;
        H264DecoderBlock-->VideoRendererBlock;
    end
    BufferSinkBlock-.PushData callback.->H264PushSourceBlock;
```

#### Sample code

```csharp
// === Pipeline 2: Player (decode and render) ===
var playerPipeline = new MediaBlocksPipeline();

// Create H264 push source - this is where raw H.264 data will be injected
var h264Source = new H264PushSourceBlock();

// Create parser, decoder, and renderer
var h264Parser = new H264ParseBlock();
var h264Decoder = new H264DecoderBlock(new FFMPEGH264DecoderSettings());
var videoRenderer = new VideoRendererBlock(playerPipeline, VideoView1);

// Connect: push source -> parser -> decoder -> renderer
playerPipeline.Connect(h264Source.Output, h264Parser.Input);
playerPipeline.Connect(h264Parser.Output, h264Decoder.Input);
playerPipeline.Connect(h264Decoder.Output, videoRenderer.Input);

// Preload the player pipeline (creates elements but stays in PAUSED state)
await playerPipeline.StartAsync(onlyPreload: true);

// === Pipeline 1: Grabber (RTSP capture) ===
var grabberPipeline = new MediaBlocksPipeline();

var rtspSettings = await RTSPRAWSourceSettings.CreateAsync(
    new Uri("rtsp://admin:password@192.168.1.64:554/stream"),
    "admin", "password");
rtspSettings.Latency = 50;

var rtspSource = new RTSPRAWSourceBlock(rtspSettings);
var bufferSink = new BufferSinkBlock();

// Wire up the callback to push raw H.264 data into the player pipeline
bufferSink.OnDataFrameBuffer += (sender, args) =>
{
    // Copy raw H.264 data from unmanaged memory
    var data = new byte[args.Size];
    System.Runtime.InteropServices.Marshal.Copy(args.Data, data, 0, args.Size);

    // Push into the player pipeline (AVC-to-byte-stream conversion is automatic)
    h264Source.PushData(data, args.Size, args.Timestamp);
};

grabberPipeline.Connect(rtspSource.Output, bufferSink.Input);

// Start grabber (begins RTSP connection and H.264 frame delivery)
await grabberPipeline.StartAsync();

// Wait for initial data to arrive, then resume the player
await Task.Delay(1000);
await playerPipeline.ResumeAsync();
```

#### Pipeline startup sequence

The startup order is critical for live streaming with two pipelines:

1. **Create and connect** the player pipeline blocks.
2. **Preload** the player pipeline (`StartAsync(onlyPreload: true)`) -- transitions to PAUSED, creates GStreamer elements and links pads.
3. **Create and start** the grabber pipeline -- RTSP connection is established, H.264 frames arrive via the callback.
4. **Push data** into the paused player pipeline -- `h264parse` accumulates SPS/PPS parameter sets.
5. **Resume** the player pipeline (`ResumeAsync()`) -- transitions to PLAYING, decoder starts producing frames.

#### AVC vs byte-stream format

RTSP sources typically deliver H.264 in AVC format where each NAL unit is prefixed with a 4-byte big-endian length:

```text
AVC:         [00 00 00 17][NAL data...][00 00 1C CC][NAL data...]
              length=23                 length=7372
```

GStreamer's `h264parse` expects Annex B byte-stream format with start codes:

```text
Byte-stream: [00 00 00 01][NAL data...][00 00 00 01][NAL data...]
              start code               start code
```

The `PushData()` method converts AVC to byte-stream automatically and in-place (both use 4-byte prefixes, so no buffer reallocation is needed). Data already in byte-stream format is detected and passed through unchanged.

#### Sample applications

- [RTSP RAW Camera H264 Callback Demo (WPF)](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Blocks%20SDK/WPF/CSharp/RTSP%20RAW%20Camera%20With%20H264%20Callback%20Sample)

#### Platforms

Windows, macOS, Linux.

## Apple Platform Source Blocks

### iOS Video Source Block

iOSVideoSourceBlock provides video capture from the device camera on iOS platforms. It is available only on iOS (not macOS Catalyst).

#### Block info

Name: IOSVideoSourceBlock.

| Pin direction | Media type         | Pins count |
|---------------|:------------------:|:----------:|
| Output video  | Uncompressed video | 1          |

#### Enumerate available devices

Use `DeviceEnumerator.Shared.VideoSourcesAsync()` to get a list of available video devices on iOS. Each device is represented by a `VideoCaptureDeviceInfo` object.

#### The sample pipeline

```mermaid
graph LR;
    IOSVideoSourceBlock-->VideoRendererBlock;
```

#### Sample code

```csharp
// create pipeline
var pipeline = new MediaBlocksPipeline();

// select the first available video device
var device = (await DeviceEnumerator.Shared.VideoSourcesAsync())[0];
VideoCaptureDeviceSourceSettings videoSourceSettings = null;
if (device != null)
{
    var formatItem = device.VideoFormats[0];
    if (formatItem != null)
    {
        videoSourceSettings = new VideoCaptureDeviceSourceSettings(device)
        {
            Format = formatItem.ToFormat()
        };
        if (formatItem.FrameRateList.Count > 0)
        {
            videoSourceSettings.Format.FrameRate = formatItem.FrameRateList[0];
        }
    }
}

// create iOS video source block
var videoSource = new IOSVideoSourceBlock(videoSourceSettings);

// create video renderer block
var videoRenderer = new VideoRendererBlock(pipeline, VideoView1);

// connect blocks
pipeline.Connect(videoSource.Output, videoRenderer.Input);

// start pipeline
await pipeline.StartAsync();
```

#### Platforms

iOS (not available on macOS Catalyst)

---

### macOS Audio Source Block

SystemAudioSourceBlock, configured with `OSXAudioSourceSettings`, provides audio capture from input devices on macOS platforms.

#### Block info

Name: SystemAudioSourceBlock.

| Pin direction | Media type         | Pins count |
|---------------|:------------------:|:----------:|
| Output audio  | Uncompressed audio | 1          |

#### Enumerate available devices

Use `DeviceEnumerator.Shared.AudioSourcesAsync()` to get a list of available audio devices on macOS. Each device is represented by an `AudioCaptureDeviceInfo` object.

#### The sample pipeline

```mermaid
graph LR;
    SystemAudioSourceBlock-->AudioRendererBlock;
```

#### Sample code

```csharp
// create pipeline
var pipeline = new MediaBlocksPipeline();

// select the first available audio device
var devices = await DeviceEnumerator.Shared.AudioSourcesAsync();
var device = devices.Length > 0 ? devices[0] : null;
OSXAudioSourceSettings audioSourceSettings = null;
if (device != null)
{
    // the device constructor records the stable CoreAudio unique-id and the enumerated format
    audioSourceSettings = new OSXAudioSourceSettings(device);
}

// create macOS audio source block
var audioSource = new SystemAudioSourceBlock(audioSourceSettings);

// create audio renderer block
var audioRenderer = new AudioRendererBlock();

// connect blocks
pipeline.Connect(audioSource.Output, audioRenderer.Input);

// start pipeline
await pipeline.StartAsync();
```

#### Platforms

macOS (not available on iOS)

---

### Blu-Ray Source Block

The `BluRaySourceBlock` reads video, audio, and optional subtitle streams from a Blu-Ray disc or Blu-Ray disc image folder by decoding the disc's `.m2ts` stream with GStreamer's `decodebin3`.

#### Block info

Name: BluRaySourceBlock.

| Pin direction | Media type | Pins count |
| --- | :---: | :---: |
| Output video | Uncompressed video | 0 or 1 |
| Output audio | Uncompressed audio | 0 or 1 |
| Output subtitle | Subtitle | 0 or 1 |

#### Settings

| Property | Type | Default | Description |
| --- | --- | :---: | --- |
| `Location` | `string` | required | Path to Blu-Ray device or disc image folder |
| `Title` | `int` | `-1` | Title to play (−1 = main/longest title) |
| `RenderVideo` | `bool` | `true` | Enable video output pad |
| `RenderAudio` | `bool` | `true` | Enable audio output pad |
| `RenderSubtitle` | `bool` | `false` | Enable subtitle output pad (receives no data: PGS subtitles are not delivered) |
| `AudioStream` | `int` | `-1` | Audio stream index (−1 = default) |
| `SubtitleStream` | `int` | `-1` | Subtitle stream index (−1 = default; no effect, PGS subtitles are not delivered) |

#### The sample pipeline

```mermaid
graph LR;
    BluRaySourceBlock -- Video --> VideoRendererBlock;
    BluRaySourceBlock -- Audio --> AudioRendererBlock;
```

#### Sample code

```csharp
var pipeline = new MediaBlocksPipeline();

var settings = new BluRaySourceSettings("/dev/sr0")
{
    Title = -1,
    RenderVideo = true,
    RenderAudio = true
};

var source = new BluRaySourceBlock(settings);

var videoRenderer = new VideoRendererBlock(pipeline, VideoView1);
pipeline.Connect(source.VideoOutput, videoRenderer.Input);

var audioRenderer = new AudioRendererBlock();
pipeline.Connect(source.AudioOutput, audioRenderer.Input);

await pipeline.StartAsync();
```

#### Availability

```csharp
bool available = BluRaySourceBlock.IsAvailable();
```

#### Platforms

Windows, macOS, Linux.

---

### DVB Source Block

The `DVBSourceBlock` captures a live digital television stream from a DVB adapter (DVB-T, DVB-C, DVB-S, DVB-S2, or ISDB-T). The block tunes to the specified channel and outputs a raw MPEG-TS stream.

#### Block info

Name: DVBSourceBlock.

| Pin direction | Media type | Pins count |
| --- | :---: | :---: |
| Output video | MPEG-TS stream | 1 |

#### Settings

`DVBSourceSettings` contains extensive tuning parameters. Core properties:

| Property | Type | Default | Description |
| --- | --- | :---: | --- |
| `AdapterID` | `int` | `0` | DVB adapter device index |
| `FrontendID` | `int` | `0` | Frontend device index |
| `DeliverySystem` | `DVBDeliverySystem` | Undefined | DVB-T / DVB-C / DVB-S / DVB-S2 / ISDB-T |
| `Frequency` | `uint` | `0` | Center frequency in Hz (or kHz for satellite) |
| `Pids` | `string` | `"8192"` | PID filter list (8192 = full transport stream) |
| `Modulation` | `DVBModulation` | QAM_16 | Modulation scheme |
| `SymbolRate` | `uint` | `0` | Symbol rate in kBd (satellite) |
| `BandwidthHZ` | `uint` | `0` | Channel bandwidth in Hz (DVB-T) |

Additional properties cover guard interval, transmission mode, hierarchy, code rates, LNB configuration, DiSEqC, ISDB-T layer parameters, and tuning timeouts.

Events fired during tuning: `TuningStart`, `TuningDone`, `TuningFail`.

#### The sample pipeline

```mermaid
graph LR;
    DVBSourceBlock-->DecodeBinBlock;
    DecodeBinBlock -- Video --> VideoRendererBlock;
    DecodeBinBlock -- Audio --> AudioRendererBlock;
```

#### Sample code

```csharp
var pipeline = new MediaBlocksPipeline();

var settings = new DVBSourceSettings
{
    AdapterID = 0,
    DeliverySystem = DVBDeliverySystem.DVB_T,
    Frequency = 506000000,
    BandwidthHZ = 8000000
};

var dvb = new DVBSourceBlock(settings);
dvb.TuningDone += (s, e) => Console.WriteLine("Tuning complete");

// Decode the MPEG-TS stream
var decoder = new DecodeBinBlock();
pipeline.Connect(dvb.Output, decoder.Input);

var videoRenderer = new VideoRendererBlock(pipeline, VideoView1);
pipeline.Connect(decoder.VideoOutput, videoRenderer.Input);

await pipeline.StartAsync();
```

#### Availability

```csharp
bool available = DVBSourceBlock.IsAvailable();
```

#### Platforms

Linux. On Windows, DVB tuners are supported through BDA by the classic `VideoCaptureCore` engine of Video Capture SDK .NET (the `BDA_Source` property).

---

### PulseAudio Source Block

The `PulseAudioSourceBlock` captures audio from a PulseAudio device on Linux. It implements `IAudioVolumeMute` for real-time volume and mute control.

#### Block info

Name: PulseAudioSourceBlock.

| Pin direction | Media type | Pins count |
| --- | :---: | :---: |
| Output audio | Uncompressed audio | 1 |

#### Settings

| Property | Type | Default | Description |
| --- | --- | :---: | --- |
| `Device` | `AudioCaptureDeviceInfo` | — | Capture device (from device enumerator) |
| `Format` | `AudioCaptureDeviceFormat` | — | Audio format (sample rate, channels, bit depth) |
| `DeviceName` | `string` | `null` | PulseAudio device name (null = system default) |
| `ClientName` | `string` | `"VisioForge"` | Name shown in audio control applications |
| `ProvideClock` | `bool` | `true` | Provide clock for the pipeline |

#### The sample pipeline

```mermaid
graph LR;
    PulseAudioSourceBlock-->AudioRendererBlock;
```

#### Sample code

```csharp
var pipeline = new MediaBlocksPipeline();

// Enumerate PulseAudio devices
var devices = await DeviceEnumerator.Shared.AudioSourcesAsync();
var device = devices[0];
var format = device.Formats[0];

var settings = new PulseAudioSourceSettings(device, format);
var audioSource = new PulseAudioSourceBlock(settings);

// Optional: control volume at runtime
audioSource.SetVolume(0.8);

var audioRenderer = new AudioRendererBlock();
pipeline.Connect(audioSource.Output, audioRenderer.Input);

await pipeline.StartAsync();
```

#### Availability

```csharp
bool available = PulseAudioSourceBlock.IsAvailable();
```

#### Platforms

Linux.

---

### Raspberry Pi Source Block

The `RaspberryPiSourceBlock` captures video from the Raspberry Pi Camera Module using the `rpicamsrc` GStreamer element. It outputs H.264-encoded video and supports camera controls including rotation, flip, and image adjustments.

#### Block info

Name: RaspberryPiSourceBlock.

| Pin direction | Media type | Pins count |
| --- | :---: | :---: |
| Output video | H.264 video | 1 |

#### Settings

| Property | Type | Default | Description |
| --- | --- | :---: | --- |
| `CameraNumber` | `int` | `0` | Camera index for multi-camera setups |
| `Width` | `uint` | `1920` | Capture width in pixels |
| `Height` | `uint` | `1080` | Capture height in pixels |
| `FrameRate` | `VideoFrameRate` | FPS_30 | Capture frame rate |
| `Bitrate` | `uint` | `17000000` | H.264 bitrate in bps |
| `Rotation` | `int` | `0` | Rotation in degrees: 0, 90, 180, 270 |
| `HorizontalFlip` | `bool` | `false` | Flip image horizontally |
| `VerticalFlip` | `bool` | `false` | Flip image vertically |
| `Brightness` | `int` | `50` | Brightness: 0–100 |
| `Contrast` | `int` | `0` | Contrast: −100 to 100 |
| `Saturation` | `int` | `0` | Saturation: −100 to 100 |
| `ISO` | `uint` | `0` | ISO sensitivity (0 = auto) |
| `ExposureMode` | `string` | `"auto"` | Exposure mode (auto, night, sports, etc.) |
| `AWBMode` | `string` | `"auto"` | Auto white balance mode |

#### The sample pipeline

```mermaid
graph LR;
    RaspberryPiSourceBlock-->H264DecoderBlock;
    H264DecoderBlock-->VideoRendererBlock;
```

#### Sample code

```csharp
var pipeline = new MediaBlocksPipeline();

var settings = new RaspberryPiSourceSettings
{
    Width = 1920,
    Height = 1080,
    FrameRate = VideoFrameRate.FPS_30,
    Rotation = 0,
    Bitrate = 17000000
};

var camera = new RaspberryPiSourceBlock(settings);

// Decode H.264 output before rendering
var decoder = new H264DecoderBlock();
pipeline.Connect(camera.Output, decoder.Input);

var videoRenderer = new VideoRendererBlock(pipeline, VideoView1);
pipeline.Connect(decoder.Output, videoRenderer.Input);

await pipeline.StartAsync();
```

#### Availability

```csharp
bool available = RaspberryPiSourceBlock.IsAvailable();
```

#### Platforms

Linux (Raspberry Pi).

---

### Basic File Source Block

The `BasicFileSourceBlock` reads raw binary data from a file and exposes it as a single output pad. An optional type-find stage can detect the stream format automatically so it can be connected to a demuxer or decoder.

#### Block info

Name: BasicFileSourceBlock.

| Pin direction | Media type | Pins count |
| --- | :---: | :---: |
| Output | Auto (raw data) | 1 |

#### Parameters

| Parameter | Type | Default | Description |
| --- | --- | :---: | --- |
| `filename` | `string` | — | Path to the source file |
| `addTypeFind` | `bool` | `false` | Add a type-find element for automatic format detection |

#### The sample pipeline

```mermaid
graph LR;
    BasicFileSourceBlock-->DecodeBinBlock;
    DecodeBinBlock -- Video --> VideoRendererBlock;
```

#### Sample code

```csharp
var pipeline = new MediaBlocksPipeline();

// Read file with automatic type detection
var fileSource = new BasicFileSourceBlock("video.ts", addTypeFind: true);

var decoder = new DecodeBinBlock();
pipeline.Connect(fileSource.Output, decoder.Input);

var videoRenderer = new VideoRendererBlock(pipeline, VideoView1);
pipeline.Connect(decoder.VideoOutput, videoRenderer.Input);

await pipeline.StartAsync();
```

#### Availability

```csharp
bool available = BasicFileSourceBlock.IsAvailable();
```

#### Platforms

Windows, macOS, Linux, Android, iOS.

---

### Custom Mixer Source Block

The `CustomMixerSourceBlock` is a push-based source that accepts externally provided video and audio frames via managed queues, exposing them as live output pads. It is designed for custom mixing and compositing pipelines where frames originate from application code.

#### Block info

Name: CustomMixerSourceBlock.

| Pin direction | Media type | Pins count |
| --- | :---: | :---: |
| Output video | Uncompressed video | 1 |
| Output audio | Uncompressed audio | 1 |

#### Settings

| Property | Type | Default | Description |
| --- | --- | :---: | --- |
| `Width` | `int` | `1920` | Video width in pixels |
| `Height` | `int` | `1080` | Video height in pixels |
| `VideoFormat` | `VideoFormatX` | BGRA | Video pixel format |
| `FrameRate` | `VideoFrameRate` | 30 fps | Output frame rate |
| `AudioFormat` | `AudioFormatX` | S16LE | Audio sample format |
| `AudioSampleRate` | `int` | `48000` | Audio sample rate in Hz |
| `AudioChannels` | `int` | `2` | Number of audio channels |
| `IsLive` | `bool` | `true` | Mark source as live |
| `DoTimestamp` | `bool` | `true` | Automatically timestamp pushed buffers |
| `EnableThreadedPush` | `bool` | `true` | Push frames from a dedicated thread |
| `ManagedQueueMaxBuffers` | `int` | `4` | Maximum queued frames before dropping |

#### Events

- `QueueDropped` — fired when the managed queue drops a buffer due to backpressure.

#### The sample pipeline

```mermaid
graph LR;
    CustomMixerSourceBlock -- Video --> VideoRendererBlock;
    CustomMixerSourceBlock -- Audio --> AudioRendererBlock;
```

#### Sample code

```csharp
var pipeline = new MediaBlocksPipeline();

var settings = new CustomMixerSourceSettings
{
    Width = 1280,
    Height = 720,
    FrameRate = VideoFrameRate.FPS_30,
    AudioSampleRate = 48000,
    AudioChannels = 2
};

var mixerSource = new CustomMixerSourceBlock(settings);
mixerSource.QueueDropped += (s, e) => Console.WriteLine("Buffer dropped");

var videoRenderer = new VideoRendererBlock(pipeline, VideoView1);
pipeline.Connect(mixerSource.VideoOutput, videoRenderer.Input);

await pipeline.StartAsync();
```

#### Availability

```csharp
bool available = CustomMixerSourceBlock.IsAvailable();
```

#### Platforms

Windows, macOS, Linux, Android, iOS.

---

### Image Video Source Cairo Block

The `ImageVideoSourceCairoBlock` renders a static or animated image (including animated GIFs) as a continuous video stream using the Cairo 2D graphics library. Unlike the standard image source, the output frame size is specified explicitly via a `Size` constructor parameter.

#### Block info

Name: ImageVideoSourceCairoBlock.

| Pin direction | Media type | Pins count |
| --- | :---: | :---: |
| Output video | Uncompressed video | 1 |

#### Constructor parameters

| Parameter | Type | Description |
| --- | --- | --- |
| `pipeline` | `MediaBlocksPipeline` | Owning pipeline |
| `settings` | `ImageVideoSourceSettings` | Image source settings |
| `videoSize` | `Size` | Output frame dimensions in pixels |

#### Settings (ImageVideoSourceSettings)

| Property | Type | Default | Description |
| --- | --- | :---: | --- |
| `Filename` | `string` | required | Path to the image file |
| `FrameRate` | `VideoFrameRate` | 10 fps | Output frame rate |
| `IsLive` | `bool` | `false` | Mark source as live |
| `NumBuffers` | `int` | `-1` | Frames to output (−1 = unlimited) |
| `AnimationInfiniteLoop` | `bool` | `true` | Loop animated images infinitely |

#### The sample pipeline

```mermaid
graph LR;
    ImageVideoSourceCairoBlock-->VideoRendererBlock;
```

#### Sample code

```csharp
var pipeline = new MediaBlocksPipeline();

var settings = new ImageVideoSourceSettings("image.png")
{
    FrameRate = VideoFrameRate.FPS_30,
    IsLive = true
};

var imageSource = new ImageVideoSourceCairoBlock(pipeline, settings, new Size(1920, 1080));

var videoRenderer = new VideoRendererBlock(pipeline, VideoView1);
pipeline.Connect(imageSource.Output, videoRenderer.Input);

await pipeline.StartAsync();
```

#### Platforms

Windows, macOS, Linux.

---

### Universal Source Block Mini

The `UniversalSourceBlockMini` is a lightweight variant of `UniversalSourceBlock` using the same `UniversalSourceSettings`. It uses a simplified internal pipeline suited for low-resource environments or scenarios where the full decoding engine overhead is undesirable.

#### Block info

Name: UniversalSourceBlockMini.

| Pin direction | Media type | Pins count |
| --- | :---: | :---: |
| Output video | Uncompressed video | 0 or 1 |
| Output audio | Uncompressed audio | 0 or 1 |
| Output subtitle | Subtitle | 0 or 1 |

#### Settings

Uses `UniversalSourceSettings` — the same class as `UniversalSourceBlock`.

| Property | Type | Default | Description |
| --- | --- | :---: | --- |
| `URI` | `Uri` | required | Media source URI |
| `RenderVideo` | `bool` | `true` | Enable video output |
| `RenderAudio` | `bool` | `true` | Enable audio output |
| `RenderSubtitle` | `bool` | `false` | Enable subtitle output |
| `StartPosition` | `TimeSpan?` | `null` | Playback start position |
| `StopPosition` | `TimeSpan?` | `null` | Playback stop position |

#### The sample pipeline

```mermaid
graph LR;
    UniversalSourceBlockMini -- Video --> VideoRendererBlock;
    UniversalSourceBlockMini -- Audio --> AudioRendererBlock;
```

#### Sample code

```csharp
var pipeline = new MediaBlocksPipeline();

var settings = await UniversalSourceSettings.CreateAsync(new Uri("file:///video.mp4"));
var source = new UniversalSourceBlockMini(settings);

var videoRenderer = new VideoRendererBlock(pipeline, VideoView1);
pipeline.Connect(source.VideoOutput, videoRenderer.Input);

var audioRenderer = new AudioRendererBlock();
pipeline.Connect(source.AudioOutput, audioRenderer.Input);

await pipeline.StartAsync();
```

#### Availability

```csharp
bool available = UniversalSourceBlockMini.IsAvailable();
```

#### Platforms

Windows, macOS, Linux, Android, iOS.

---

### Universal Source Block V2

`UniversalSourceBlockV2` and `UniversalSourceSettingsV2` are obsolete aliases of the [Universal Source Block](#universal-source-block) and `UniversalSourceSettings`, and will be removed in March 2027. Replace `UniversalSourceBlockV2` with `UniversalSourceBlock` and `UniversalSourceSettingsV2` with `UniversalSourceSettings`; pass `sslStrict: true` to `UniversalSourceSettings.CreateAsync` to keep the certificate check `UniversalSourceSettingsV2` makes by default: setting the `SSLStrict` property afterwards leaves the media information read without it.

## Android Platform Source Blocks

### USB (UVC) Camera Source Block { #usb-uvc-camera-source-block }

AndroidUVCSourceBlock captures video from a USB (UVC) camera attached to an Android device over OTG - a webcam, a capture dongle, or a borescope. [System Video Source](#system-video-source) cannot reach such a camera: Android exposes USB cameras through Camera2 only on devices whose vendor ships the External Camera HAL, and many popular phones do not. This block reads frames through a bundled native libusb/libuvc bridge instead, so it works regardless of the vendor's HAL.

`AndroidUVCSourceSettings` can also be assigned to `VideoCaptureCoreX.Video_Source`, which gives the camera the engine's outputs, effects and snapshots without building a pipeline by hand. `AndroidUVCDevices.GetModes()` lists the resolutions, frame rates and formats a camera advertises in a format this block can stream.

For a full walkthrough with permissions, mode selection, and disconnect handling, see [USB camera capture on Android](../../general/guides/android-usb-camera.md).

#### Block info

Name: AndroidUVCSourceBlock.

| Pin direction | Media type         | Pins count |
|---------------|:------------------:|:----------:|
| Output video  | Uncompressed video | 1          |

#### Settings

`AndroidUVCSourceSettings` selects the device and the requested format.

| Property    | Type        | Default | Description                                 |
|-------------|-------------|---------|---------------------------------------------|
| `Device`    | `UsbDevice` | -       | The USB camera to stream from. Required.    |
| `Width`     | `int`       | 1280    | Requested frame width, in pixels.           |
| `Height`    | `int`       | 720     | Requested frame height, in pixels.          |
| `FrameRate` | `VideoFrameRate` | 30 | Requested frame rate. Fractional rates such as 29.97 are matched exactly. |
| `Format` | `AndroidUVCFrameFormat` | `Unknown` | Preferred frame format. `Unknown` lets the SDK choose, which favours MJPEG. Set it to stream an uncompressed mode the default would pass over. |

#### Requirements

- **Android 9 (API level 28) or newer.** Check at run time with `AndroidUVCDevices.IsSupportedPlatform()`.
- **`android.permission.CAMERA`, declared and granted at run time** - Android refuses to hand a USB video device to an app without it, even though the Camera2 API is never used.
- **Permission for the USB device itself**, obtained through `AndroidUVCDevices.RequestPermissionAsync`.
- `android.hardware.usb.host` declared in `AndroidManifest.xml`.

#### Enumerate available devices

Use `AndroidUVCDevices.FindCameras()` to list the attached USB cameras. It returns the `UsbDevice` objects that expose a UVC video interface; `AndroidUVCSourceBlock.GetDevices()` is an equivalent shortcut. `AndroidUVCDevices.IsCamera(UsbDevice)` tests a single device, and `AndroidUVCDevices.HasPermission(UsbDevice)` reports whether access was already granted.

#### The sample pipeline

```mermaid
graph LR;
    AndroidUVCSourceBlock-->VideoRendererBlock;
```

#### Sample code

These types are compiled only for the Android target framework, so in a multi-targeted project this code belongs in an Android-only file or inside `#if ANDROID`.

```csharp
using VisioForge.Core.GStreamer.Android.UVC;
using VisioForge.Core.MediaBlocks;
using VisioForge.Core.MediaBlocks.Sources;
using VisioForge.Core.MediaBlocks.VideoRendering;
using VisioForge.Core.Types;
using VisioForge.Core.Types.X.Sources.AndroidUVC;

// list the attached USB cameras
var cameras = AndroidUVCDevices.FindCameras();
if (cameras.Count == 0)
{
    return;
}

var camera = cameras[0];

// ask the user for access to this device
if (!await AndroidUVCDevices.RequestPermissionAsync(camera))
{
    return;
}

// create pipeline
var pipeline = new MediaBlocksPipeline();

// the stream ends when the camera is unplugged
pipeline.OnStop += Pipeline_OnStop;

var settings = new AndroidUVCSourceSettings
{
    Device = camera,
    Width = 1280,
    Height = 720,
    FrameRate = new VideoFrameRate(30),
};

// create USB camera source block
var videoSource = new AndroidUVCSourceBlock(settings);

// create video renderer block
var videoRenderer = new VideoRendererBlock(pipeline, VideoView1) { IsSync = false };

// connect blocks
pipeline.Connect(videoSource.Output, videoRenderer.Input);

// start pipeline
await pipeline.StartAsync();
```

#### Remarks

`AndroidUVCSourceBlock.IsAvailable()` reports whether USB capture is possible at all on the current device - the Android release is new enough, the elements every mode needs are present, and the native bridge loads. It does not probe `jpegdec`, which only an MJPEG mode needs, and it does not check whether a camera is attached; use `GetDevices()` for that.

The requested resolution and frame rate are matched against the modes the camera advertises rather than imposed on it. The nearest resolution by pixel count wins, MJPEG is preferred over uncompressed formats, and the nearest frame rate is chosen last. A mismatch is a warning, not an error. The SDK logs the mode it settled on as `USB camera ready: WxH@fps FORMAT`, so check that line in logcat if the exact format matters.

Over the High Speed USB link most phones provide, MJPEG is the only practical choice. A camera advertising 1080p30 in MJPEG typically manages about 5 fps uncompressed at the same resolution, and 4K modes are usually absent from the descriptors entirely.

Unplugging the camera ends the stream: the pipeline raises `OnStop` instead of stalling silently. The renderer keeps displaying the last frame it received, and a camera pulled out mid-frame delivers a damaged one, so clear or hide your preview when the stream ends.

Only one process can stream from a UVC camera at a time. If another application holds the device, `StartAsync` fails.

#### Platforms

Android.
