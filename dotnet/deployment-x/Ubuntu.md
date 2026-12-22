---
title: Deploy .NET Apps on Ubuntu with GStreamer and VisioForge SDK
description: Deploy .NET multimedia apps on Ubuntu Linux with GStreamer setup, hardware configuration, and cross-platform performance optimization.
tags:
  - Video Capture SDK
  - Media Player SDK
  - Media Blocks SDK
  - Video Edit SDK
  - .NET
  - Linux
  - GStreamer
  - NuGet

---

# Ubuntu Deployment Guide for VisioForge SDK Applications

[Video Capture SDK .NET](https://www.visioforge.com/video-capture-sdk-net){ .md-button .md-button--primary target="_blank" } [Video Edit SDK .NET](https://www.visioforge.com/video-edit-sdk-net){ .md-button .md-button--primary target="_blank" } [Media Player SDK .NET](https://www.visioforge.com/media-player-sdk-net){ .md-button .md-button--primary target="_blank" } [Media Blocks SDK .NET](https://www.visioforge.com/media-blocks-sdk-net){ .md-button .md-button--primary target="_blank" }

## Introduction

Deploying .NET applications with VisioForge SDKs on Ubuntu Linux offers multiple benefits, including cross-platform compatibility, access to Linux-specific hardware, and the ability to run your multimedia applications on environments ranging from server infrastructure to edge devices. This comprehensive guide will walk you through the complete process of configuring your Ubuntu environment, installing the necessary dependencies, and deploying your VisioForge-powered .NET application.

The VisioForge SDK family works on Ubuntu and other Linux distributions that support `GStreamer` libraries. Additional supported platforms include `Nvidia Jetson` devices and `Raspberry Pi`, making it perfect for a wide range of applications from desktop multimedia software to IoT solutions.

## System Requirements

Before deploying your application, ensure your Ubuntu environment meets these minimum requirements:

- Ubuntu 22.04 LTS or later (GStreamer 1.20); some features, such as the OpenCV blocks and the ONVIF audio backchannel, need GStreamer 1.22 or later, such as Ubuntu 24.04 or Debian 12
- .NET 8.0 or later runtime
- At least 4GB RAM (8GB recommended for video processing)
- x86_64 or ARM64 architecture
- Internet connection for package installation

## Installation and Setup

### Installing .NET

Download the latest [.NET installer](https://dotnet.microsoft.com/en-us/download/dotnet) package from the Microsoft website and follow the installation instructions.

## GStreamer Installation

GStreamer forms the multimedia backbone for VisioForge SDKs on Linux platforms. It provides essential functionality for audio and video capture, processing, and playback.

### Required GStreamer Packages

Install the following GStreamer packages using apt-get. We require v1.20.0 or later (v1.22.0 or later for some features, such as the OpenCV blocks and the ONVIF audio backchannel), though v1.24.0+ is highly recommended for access to the latest features and optimizations:

- `gstreamer1.0-plugins-base`: Essential baseline plugins
- `gstreamer1.0-plugins-good`: High-quality, well-tested plugins
- `gstreamer1.0-plugins-bad`: Newer plugins of varying quality
- `gstreamer1.0-plugins-ugly`: ASF/WMV demuxer and other format plugins with licensing restrictions
- `gstreamer1.0-alsa`: ALSA audio support
- `gstreamer1.0-gl`: OpenGL rendering support
- `gstreamer1.0-pulseaudio`: PulseAudio integration
- `libges-1.0-0`: GStreamer Editing Services
- `libgstrtspserver-1.0-0`: GStreamer RTSP server library, required by `RTSPServerBlock` and `ONVIFServerBlock`
- `gstreamer1.0-libav`: FFMPEG integration, required by the default AAC audio encoder of the recording and streaming outputs (MP4, MOV, MKV, M4A, MPEG-TS, FLV, HLS, DASH, RTMP, SRT, RIST, pre-event recording) and for broader format support

### Complete Installation Script

The following commands will update your package repositories and install all required GStreamer components:

```bash
sudo apt update
```

```bash
sudo apt install gstreamer1.0-plugins-base gstreamer1.0-plugins-good gstreamer1.0-plugins-bad gstreamer1.0-plugins-ugly gstreamer1.0-alsa gstreamer1.0-gl gstreamer1.0-pulseaudio gstreamer1.0-libav libges-1.0-0 libgstrtspserver-1.0-0
```

### Raspberry Pi Additional Requirements

For Raspberry Pi, additionally, you need to install the following packages:

```bash
sudo apt install gstreamer1.0-libcamera
```

### Verifying GStreamer Installation

After installation, verify your GStreamer setup by running:

```bash
gst-inspect-1.0 --version
```

This should display the installed GStreamer version. Ensure it meets the minimum requirement (1.20.0+, or 1.22.0+ for some features) or ideally shows 1.24.0 or later.

## Required NuGet Packages

When deploying your .NET application to Ubuntu, you'll need to include additional platform-specific NuGet packages that provide the necessary native libraries and bindings.

### Additional Core Linux Package

Add the [VisioForge.CrossPlatform.Core.Linux.x64](https://www.nuget.org/packages/VisioForge.CrossPlatform.Core.Linux.x64) package, or [VisioForge.CrossPlatform.Core.Linux.arm64](https://www.nuget.org/packages/VisioForge.CrossPlatform.Core.Linux.arm64) on ARM64, to every Linux application. It carries the SDK's own native libraries - the color conversion behind snapshots, frame-to-bitmap conversion and overlays, the 3D LUT effect, Data Matrix - and no GStreamer, which comes from the system packages installed above. Reference only the one for your target architecture.

### Computer Vision with OpenCV

For the OpenCV blocks (`VisioForge.Core.MediaBlocks.OpenCV`, `VideoStabilizationBlock` among them), also add the package for your architecture:

- [VisioForge.CrossPlatform.OpenCV.Linux.x64](https://www.nuget.org/packages/VisioForge.CrossPlatform.OpenCV.Linux.x64)
- [VisioForge.CrossPlatform.OpenCV.Linux.arm64](https://www.nuget.org/packages/VisioForge.CrossPlatform.OpenCV.Linux.arm64)

The package copies one GStreamer plugin with OpenCV linked inside, plus the Haar cascade files that `CVFaceDetectBlock`, `CVFaceBlurBlock` and `CVHandDetectBlock` load by default, next to your application; the SDK loads the plugin at startup. It runs on the distribution's GStreamer 1.22 or later - Debian 12, Ubuntu 24.04 and later releases. Ubuntu 22.04 ships GStreamer 1.20 and is not supported for these blocks. Do not use the distribution's `gstreamer1.0-opencv` in its place: it has no `vfdeshake`, so `VideoStabilizationBlock` stays unavailable, and its other elements lack the SDK's fixes. If it is installed anyway, the SDK uses this package's elements in its place only while nothing loads that plugin before the SDK initializes: both plugins define the same element types, and the one loaded first wins. Do not load it yourself (for example with `Gst.Plugin.LoadByName("opencv")`); removing it (`sudo apt remove gstreamer1.0-opencv`) rules the conflict out.

### Development Environment

You can use Rider to develop your project in Linux. Please check the [Rider](../install/rider.md) installation page for more information.

## Application Deployment

Follow these steps to deploy your application on Ubuntu:

### Publishing Your Application

To create a self-contained deployment that includes all .NET runtime dependencies:

```bash
dotnet publish -c Release -r linux-x64 --self-contained true
```

For smaller deployments where the target machine already has .NET installed:

```bash
dotnet publish -c Release -r linux-x64 --self-contained false
```

On ARM64, use `-r linux-arm64` in both commands; the two core packages ship the same file names, so a project references exactly one, and this fragment picks it from the runtime identifier, including one set in a publish profile, or from the build machine's architecture when none is given:

```xml
<ItemGroup>
  <PackageReference Include="VisioForge.CrossPlatform.Core.Linux.arm64" Version="[2026.10.26]" Condition="$(RuntimeIdentifier.EndsWith('-arm64')) or ('$(RuntimeIdentifier)' == '' and $(NETCoreSdkRuntimeIdentifier.EndsWith('-arm64')))"/>
  <PackageReference Include="VisioForge.CrossPlatform.Core.Linux.x64" Version="[2026.12.22]" Condition="!($(RuntimeIdentifier.EndsWith('-arm64')) or ('$(RuntimeIdentifier)' == '' and $(NETCoreSdkRuntimeIdentifier.EndsWith('-arm64'))))"/>
</ItemGroup>
```

The fragment is for a project that targets only Linux and keeps package versions in the project file. A project that also builds for Windows or macOS, or uses central package management, takes the variant in [Avalonia installation](../install/avalonia.md).

### Deployment Structure

Your deployment folder should contain:

- Your application executable
- Application DLLs
- VisioForge SDK assemblies
- Native Linux libraries from the VisioForge NuGet packages

### Setting Execution Permissions

Ensure your application executable has the proper permissions:

```bash
chmod +x ./YourApplicationName
```

## Hardware Considerations

### Camera Support

Ubuntu supports various camera types:

- **USB Webcams**: Most USB webcams work out of the box
- **IP Cameras**: Supported via RTSP, HTTP streams
- **Professional Cameras**: Many professional cameras with Linux drivers are supported
- **Virtual Devices**: v4l2loopback can be used for virtual camera creation

To list available camera devices:

```bash
v4l2-ctl --list-devices
```

### Audio Devices

Audio capture and playback is supported through:

- ALSA (Advanced Linux Sound Architecture)
- PulseAudio

To list available audio devices:

```bash
arecord -L  # For recording devices
aplay -L    # For playback devices
```

## Running under WSL (WSLg)

WSLg is convenient for development, and everything except the video preview works in it the same way as on a native installation. The video preview is the one exception: when the `VideoView` control creates its native child window (HWND on Windows, X11/XEmbed on Linux), the WSLg windowing stack fails to initialize it, and the application exits as soon as the first frame arrives — typically with Mesa errors such as `ZINK: failed to choose pdev` or `failed to create dri2 screen` in the console. This is a WSLg limitation, not an application or SDK defect.

For development inside WSL, switch the `VideoView` to software rendering before starting the pipeline — the video is then drawn inside the Avalonia visual tree, no native child window is created, and previews work under WSLg:

```cs
videoView.SetNativeRendering(false);
```

Software mode costs a CPU copy per frame and is intended for development and overlay scenarios; on a native Ubuntu installation the default native embedding remains the recommended path. See [Overlaying Avalonia Controls on Video](../general/code-samples/avalonia-controls-over-video.md) for details.

## Troubleshooting

### Permission Issues

Camera or audio device access issues can often be resolved by adding your user to the appropriate groups:

```bash
sudo usermod -a -G video,audio $USER
```

Remember to log out and back in for group changes to take effect.

### Playback Start That Never Completes (GStreamer 1.24.11 and Later)

GStreamer 1.24.11 and later, as shipped with Debian 13 (1.26) and Ubuntu 26.04 LTS (1.28), carries an upstream bug ([gstreamer#4472](https://gitlab.freedesktop.org/gstreamer/gstreamer/-/issues/4472)): very rarely, starting playback of a file never completes, and stopping or disposing the player afterwards hangs as well. Ubuntu 22.04, Ubuntu 24.04 and Debian 12 ship earlier GStreamer versions and are not affected. A fix has been proposed upstream ([!13249](https://gitlab.freedesktop.org/gstreamer/gstreamer/-/merge_requests/13249)). If your application cannot tolerate this, deploy it on Ubuntu 24.04 LTS or Debian 12.

### Performance Optimization

For optimal performance on Ubuntu:

- Use the latest GStreamer version (1.24.0+)
- Enable hardware acceleration where available
- For NVIDIA GPUs, install the appropriate CUDA and nvcodec packages
- Adjust process priority using `nice` for resource-intensive applications

## Conclusion

Deploying VisioForge SDK applications on Ubuntu provides a powerful, flexible environment for multimedia applications. By following this guide, you can ensure that your .NET application leverages the full capabilities of the VisioForge SDK ecosystem on Linux platforms.

For specific deployment scenarios or troubleshooting assistance, refer to the comprehensive documentation available on the VisioForge website or contact our technical support team.

---
Visit our [GitHub](https://github.com/visioforge/.Net-SDK-s-samples) page to get more code samples.