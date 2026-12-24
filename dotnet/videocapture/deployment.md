---
title: Deploy Video Capture App in .NET — NuGet and Redists
description: Deploy VisioForge Video Capture SDK via NuGet, silent installer, or manual DLL registration. x86/x64 redistributables and cross-platform X-engine setup guide.
tags:
  - Video Capture SDK
  - .NET
  - DirectShow
  - VideoCaptureCoreX
  - Windows
  - macOS
  - Linux
  - Android
  - iOS
  - Capture
  - Streaming
  - Encoding
  - IP Camera
  - Screen Capture
  - MP4
  - WebM
  - OGG
  - FLAC
  - NuGet

---

# Comprehensive Deployment Guide for Video Capture SDK .NET

[Video Capture SDK .NET](https://www.visioforge.com/video-capture-sdk-net){ .md-button .md-button--primary target="_blank" }

When deploying the Video Capture SDK .NET to systems without the SDK pre-installed, proper component deployment is essential for functionality. For AnyCPU applications, both x86 and x64 redistributables must be deployed to ensure compatibility across different system architectures.

## Engine Options Overview

### VideoCaptureCoreX Engine (Cross-Platform Compatibility)

For cross-platform deployment scenarios, refer to our comprehensive [deployment guide](../deployment-x/index.md) which details platform-specific requirements and configuration options.

### VideoCaptureCore Engine (Windows Platform)

The VideoCaptureCore engine is optimized specifically for Windows environments and offers multiple deployment approaches based on your application requirements and target environment constraints.

## Deployment Methods

Deploy the filters that ship with your SDK version, from its redist packages or installers. With a filter from another release, the SDK shows the trial mark or a trial message, even with a valid license.

### NuGet Package Distribution (No Administrator Privileges Required)

The NuGet package approach provides a streamlined deployment method that doesn't require administrator privileges, making it ideal for restricted environments or when deploying to multiple systems without elevated access.

Add the required NuGet packages to your application project, and after building, the necessary redistributable files will be automatically included in your application folder. This method simplifies dependency management while ensuring all required components are available.

#### Essential NuGet Packages

**Core Components (Required):**

- SDK Base Package: [x86](https://www.nuget.org/packages/VisioForge.DotNet.Core.Redist.Base.x86) | [x64](https://www.nuget.org/packages/VisioForge.DotNet.Core.Redist.Base.x64) | [ARM64](https://www.nuget.org/packages/VisioForge.DotNet.Core.Redist.Base.arm64) (.NET 5 or later)
- Video Capture SDK: [x86](https://www.nuget.org/packages/VisioForge.DotNet.Core.Redist.VideoCapture.x86) | [x64](https://www.nuget.org/packages/VisioForge.DotNet.Core.Redist.VideoCapture.x64) | ARM64: not available yet

**Feature-Specific Packages:**

- FFMPEG Integration (IP cameras with the default `Auto_FFMPEG` engine, H.264 camera formats, file output including `WebMOutput`, `FLACOutput`, `OGGVorbisOutput` and `SpeexOutput`, and network streaming): [x86](https://www.nuget.org/packages/VisioForge.DotNet.Core.Redist.FFMPEG.x86) | [x64](https://www.nuget.org/packages/VisioForge.DotNet.Core.Redist.FFMPEG.x64)
- MP4 Output Support: [x86](https://www.nuget.org/packages/VisioForge.DotNet.Core.Redist.MP4.x86) | [x64](https://www.nuget.org/packages/VisioForge.DotNet.Core.Redist.MP4.x64) | [ARM64](https://www.nuget.org/packages/VisioForge.DotNet.Core.Redist.MP4.arm64) (`MP4HWOutput` and the other Media Foundation outputs with Microsoft encoders, and the low-latency RTSP source)
- VLC Source Integration (for file/IP camera sources): [x86](https://www.nuget.org/packages/VisioForge.DotNet.Core.Redist.VLC.x86) | [x64](https://www.nuget.org/packages/VisioForge.DotNet.Core.Redist.VLC.x64) | [ARM64](https://www.nuget.org/packages/VisioForge.DotNet.Core.Redist.VLC.arm64)
- WebM, FLAC, Ogg Vorbis and Speex output: the FFMPEG package above, in x86 and x64 apps. The WebM and XIPH packages are not needed and are no longer updated: remove them from the project when you update the SDK - they pin an older `VisioForge.DotNet.Core.Redist.Base.x86`/`.x64` and NuGet reports a version conflict.
- Virtual Camera Support: [x86](https://www.nuget.org/packages/VisioForge.DotNet.Core.Redist.VirtualCamera.x86) | [x64](https://www.nuget.org/packages/VisioForge.DotNet.Core.Redist.VirtualCamera.x64) | [ARM64](https://www.nuget.org/packages/VisioForge.DotNet.Core.Redist.VirtualCamera.arm64)

> **Windows ARM64:** Most DirectShow filters of the classic engines have no ARM64 build yet. An app running as an ARM64 process cannot load them. AnyCPU apps usually run as ARM64 there too. On Windows ARM64, use `VideoCaptureCoreX` or Media Blocks SDK .NET, or build the app for x64 (`PlatformTarget` set to `x64`; it runs under emulation).

> **Note:** When using the Virtual Camera package, additional registration of camera files is required as outlined in the Manual Installation section if you want the virtual camera to be accessible from external applications. On Windows ARM64 the x64 and ARM64 builds share one registration: register the build that matches the applications that will use the camera, because the one registered last replaces the other.

### Silent Installer Deployment (Administrator Privileges Required)

For scenarios where administrator access is available, silent installers provide a streamlined deployment approach that handles component registration automatically.

**Core Components:**

- Base Package (required): [x86](https://files.visioforge.com/redists_net/redist_dotnet_base_x86.exe) | [x64](https://files.visioforge.com/redists_net/redist_dotnet_base_x64.exe)
- .NET Assemblies: Can be installed in the Global Assembly Cache (GAC) or used from a local folder

**Feature-Specific Installers:**

- FFMPEG Integration: [x86](https://files.visioforge.com/redists_net/redist_dotnet_ffmpeg_x86.exe) | [x64](https://files.visioforge.com/redists_net/redist_dotnet_ffmpeg_x64.exe)
- MP4 Output Support: [x86](https://files.visioforge.com/redists_net/redist_dotnet_mp4_x86.exe) | [x64](https://files.visioforge.com/redists_net/redist_dotnet_mp4_x64.exe)
- VLC Source Integration: [x86](https://files.visioforge.com/redists_net/redist_dotnet_vlc_x86.exe) | [x64](https://files.visioforge.com/redists_net/redist_dotnet_vlc_x64.exe)
    - The x86 and x64 installers install side by side. On a computer where an earlier x64 installer was run after the x86 one, the x64 files went into the x86 folder: install the new x64 installer, then run the x86 installer, even if it is already installed (it restores the x86 files silently).
- WebM, FLAC, Ogg Vorbis and Speex output need only the FFMPEG installer.

> **Uninstallation Note:** To remove the package, run the installer executable with administrator privileges using the `/x //` parameter.

### Manual Installation Process

For complete control over the deployment process or in environments with specific requirements, manual installation provides the most flexibility:

1. **Runtime Dependencies:** Install or copy the VC++ 2022 (v143) runtime (x86/x64) and OpenMP runtime DLLs. With admin rights, use exe redist or MSM modules; otherwise, copy directly to the application folder.

2. **Core Components:** Copy the `VisioForge_MFP`/`VisioForge_MFPX` DLLs (or x64 versions) from the `Redist\Filters` folder to your application directory.

3. **.NET Assemblies:** Either copy the assemblies to your application folder or install them to the GAC.

4. **DirectShow Filters:** Copy the SDK DirectShow filters to either your application folder or a designated redist folder (configured via the `CustomRedist_Path` property).

5. **Configuration:** Call the `CustomRedist_Enable(true)` method in the Window Load event.

6. **Architecture Handling:** For the FFmpeg DLLs of the FFMPEG redist (which use identical names for both x64 and x86 versions), use separate redist folders for each architecture.

7. **Path Configuration:** If your application executable resides in a different location, add the filter folder to the system `PATH` environment variable.

#### Core Components

**Basic Features:**

- Base Filters: VisioForge_BaseFilters.ax / VisioForge_BaseFilters_x64.ax
- Video Effects: VisioForge_Video_Effects_Pro.ax / VisioForge_Video_Effects_Pro_x64.ax
- Audio Processing: VisioForge_MP3_Splitter.ax / VisioForge_MP3_Splitter_x64.ax, VisioForge_Audio_Mixer.ax / VisioForge_Audio_Mixer_x64.ax
- Audio and Video Bridge (VLC and FFmpeg IP camera sources with `ForcedFramerate`, MP4 output with `UseSpecialSyncMode`, separate capture with `SeparateCapture_GMFMode` off): VisioForge_Bridge_Audio.ax / VisioForge_Bridge_Audio_x64.ax, VisioForge_Bridge_Video.ax / VisioForge_Bridge_Video_x64.ax; on Windows ARM64, where the VLC and FFmpeg sources and separate capture use them, VisioForge_Bridge_Audio_arm64.ax, VisioForge_Bridge_Video_arm64.ax in the `arm64` folder of the application. The video bridge also needs the `VisioForge_MFPX` DLL of its architecture and, on x64, `vcomp140.dll` from the `Redist\Filters` folder
- GMF bridge (separate capture with `SeparateCapture_GMFMode` on, the default): GMFBridge.ax / GMFBridge_x64.ax; on Windows ARM64, GMFBridge_arm64.ax in the `arm64` folder of the application

**Legacy Audio Effects:**

- VisioForge_Audio_Effects_4.ax / VisioForge_Audio_Effects_4_x64.ax

#### Format-Specific Components

**MP3 Output:**

- VisioForge_LAME.ax / VisioForge_LAME_x64.ax

**MP4/M4A Output:**

- Legacy Version (direct H.264 capture from Sensoray devices): VisioForge_MP4_Muxer.ax, VisioForge_AAC_Encoder_v10.ax with supporting libraries
- Version 10: VisioForge_AAC_Encoder_v10.ax, VisioForge_H264_Encoder.ax, VisioForge_MP4_Muxer_v10.ax with supporting libraries
- Version 11/HW Encoding: VisioForge_MFT.dll, VisioForge_MF_Mux.ax (with x64 variants); on Windows ARM64, VisioForge_MFT_ARM64.dll and VisioForge_MF_Mux_ARM64.ax in the `arm64` folder of the application, without the Intel Quick Sync and NVIDIA encoders

**WebM Output:**

- The FFMPEG Encoder files listed under FFMPEG Integration below
- Audio Enhancement: VisioForge_Audio_Enhancer.ax / VisioForge_Audio_Enhancer_x64.ax

**FLAC, Ogg Vorbis and Speex Output:**

- The FFMPEG Encoder files listed under FFMPEG Integration below

#### Streaming and Source Components

**RTSP Streaming:**

- VisioForge_RTSP_Sink.ax / VisioForge_RTSP_Sink_x64.ax
- MP4 filters (excluding Muxer)

**VLC Source Integration:**

- VisioForge_VLC_Source.ax / VisioForge_VLC_Source_x64.ax
- Requires copying all files from Redist\VLC folder, COM registration, and proper environment variable configuration

**FFMPEG Integration:**

- VisioForge_FFMPEG_Source.ax / VisioForge_FFMPEG_Source_x64.ax; on Windows ARM64, VisioForge_FFMPEG_Source_ARM64.ax in the app's `arm64` folder
- VisioForge_FFMPEG_Encoder.ax / VisioForge_FFMPEG_Encoder_x64.ax for file output through [`FFMPEGOutput`](../general/output-formats/ffmpeg.md), `WebMOutput`, `FLACOutput`, `OGGVorbisOutput` and `SpeexOutput`
- Requires all files from Redist\FFMPEG folder (Redist\FFMPEG\arm64 for ARM64) and PATH variable updates
- The SDK setup installs the x86 and x64 FFMPEG Source `.ax` files once for every VisioForge product, in `Program Files\Common Files\VisioForge\FFMPEG Source 2026.12\x64` and `Program Files (x86)\Common Files\VisioForge\FFMPEG Source 2026.12\x86` (`Program Files\Common Files\VisioForge\FFMPEG Source 2026.12\x86` on 32-bit Windows), not in Redist\FFMPEG (the ARM64 one stays in Redist\FFMPEG\arm64): copy them from there, or take them from the `VisioForge.DotNet.Core.Redist.FFMPEG.<arch>` NuGet package

**RTSP/RTMP/HTTP Source Support:**

- VisioForge_RTSP_Source.ax, VisioForge_RTSP_Source_Live555.ax
- Requires FFMPEG or VLC filters

#### Specialized Components

**Screen Capture:**

- VisioForge_Screen_Capture_DD.ax / VisioForge_Screen_Capture_DD_x64.ax

**Audio Capture:**

- VisioForge_WhatYouHear_Source.ax / VisioForge_WhatYouHear_Source_x64.ax
- VisioForge_ASIO_Source.ax / VisioForge_ASIO_Source_x64.ax (ASIO devices)

**MJPEG Cameras:**

- VisioForge_MJPEGDec.ax / VisioForge_MJPEGDec_x64.ax

**Virtual Camera:**

- VisioForge_Virtual_Camera.ax / VisioForge_Virtual_Camera_x64.ax
- VisioForge_Virtual_Audio_Card.ax / VisioForge_Virtual_Audio_Card_x64.ax
- Windows ARM64: VisioForge_Virtual_Camera_arm64.ax and VisioForge_Virtual_Audio_Card_arm64.ax, in the `arm64` folder of the application

**Video Processing:**

- Push Source: VisioForge_Push_Video_Source.ax / VisioForge_Push_Video_Source_x64.ax
- Network Streaming: VisioForge_Network_Streamer_Audio.ax, VisioForge_Network_Streamer_Video.ax
- Video Encryption: Multiple components including Decryptors, Encoders, and supporting libraries
- Picture-In-Picture: VisioForge_Video_Mixer.ax / VisioForge_Video_Mixer_x64.ax

#### Filter Registration

For COM registration of all DirectShow filters in a specific folder, you can deploy the `reg_special.exe` utility from the SDK to the filters directory and run it with administrator privileges to automate the registration process.
