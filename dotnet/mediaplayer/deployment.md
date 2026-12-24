---
title: Deploy .NET Video Player - NuGet and Runtime Setup
description: Configure NuGet packages and runtime dependencies for VisioForge Media Player SDK .NET apps on Windows and cross-platform environments.
tags:
  - Media Player SDK
  - .NET
  - DirectShow
  - MediaPlayerCoreX
  - Windows
  - macOS
  - Linux
  - Android
  - iOS
  - Playback
  - Streaming
  - Decoding
  - IP Camera
  - MP4
  - WebM
  - OGG
  - FLAC
  - Vorbis
  - NuGet

---

# Media Player SDK .NET Deployment Guide

[Media Player SDK .NET](https://www.visioforge.com/media-player-sdk-net){ .md-button .md-button--primary target="_blank" }

This comprehensive guide covers all deployment scenarios for the Media Player SDK .NET, ensuring your applications work correctly across different environments. Whether you're developing cross-platform applications or Windows-specific solutions, this guide provides the necessary steps for successful deployment.

## Engine Types Overview

The Media Player SDK .NET offers two primary engine types, each designed for specific deployment scenarios:

### MediaPlayerCoreX Engine (Cross-Platform)

MediaPlayerCoreX is our cross-platform solution that works across multiple operating systems. For detailed deployment instructions specific to this engine, refer to the main [Cross-Platform Deployment Guide](../deployment-x/index.md).

### MediaPlayerCore Engine (Windows-Only)

The MediaPlayerCore engine is optimized specifically for Windows environments. When deploying applications that use this engine on computers without the SDK pre-installed, you must include the necessary SDK components with your application.

> **Important**: For AnyCPU applications, you should deploy both x86 and x64 redistributables to ensure compatibility across different system architectures.

## Deployment Options

Deploy the filters that ship with your SDK version, from its redist packages or installers. With a filter from another release, the SDK shows the trial mark or a trial message, even with a valid license.

There are three primary methods for deploying the Media Player SDK .NET components:

1. Using NuGet packages (recommended for most scenarios)
2. Using automatic silent installers (requires administrative privileges)
3. Manual installation (for complete control over the deployment process)

## NuGet Package Deployment

NuGet packages provide the simplest deployment method, automatically handling the inclusion of necessary files in your application folder during the build process.

### Required NuGet Packages

#### Core Packages (Always Required)

* **SDK Base Package**:
  * [x86 Version](https://www.nuget.org/packages/VisioForge.DotNet.Core.Redist.Base.x86/)
  * [x64 Version](https://www.nuget.org/packages/VisioForge.DotNet.Core.Redist.Base.x64/)
  * [ARM64 Version](https://www.nuget.org/packages/VisioForge.DotNet.Core.Redist.Base.arm64/) (.NET 5 or later)
* **Media Player SDK Package**:
  * [x86 Version](https://www.nuget.org/packages/VisioForge.DotNet.Core.Redist.MediaPlayer.x86/)
  * [x64 Version](https://www.nuget.org/packages/VisioForge.DotNet.Core.Redist.MediaPlayer.x64/)
  * ARM64: not available yet. An ARM64 app plays in `MediaPlayerSourceMode.FFMPEG` with the Base ARM64 package and [`VisioForge.DotNet.Core.Redist.FFMPEG.arm64`](https://www.nuget.org/packages/VisioForge.DotNet.Core.Redist.FFMPEG.arm64/) instead

#### Feature-Specific Packages (Add as Needed)

##### Media Format Support

* **FFMPEG Package** (the default `FFMPEG` source mode: files, network streams, memory streams, Blu-ray, thumbnails and frame grabs):
  * [x86 Version](https://www.nuget.org/packages/VisioForge.DotNet.Core.Redist.FFMPEG.x86/)
  * [x64 Version](https://www.nuget.org/packages/VisioForge.DotNet.Core.Redist.FFMPEG.x64/)
  * [ARM64 Version](https://www.nuget.org/packages/VisioForge.DotNet.Core.Redist.FFMPEG.arm64/)
* **MP4 Output Package**:
  * [x86 Version](https://www.nuget.org/packages/VisioForge.DotNet.Core.Redist.MP4.x86/)
  * [x64 Version](https://www.nuget.org/packages/VisioForge.DotNet.Core.Redist.MP4.x64/)
  * [ARM64 Version](https://www.nuget.org/packages/VisioForge.DotNet.Core.Redist.MP4.arm64/)
* **WebM**: no separate package - the FFMPEG package plays WebM. `VisioForge.DotNet.Core.Redist.WebM.x86` and `.x64` are no longer needed and are no longer updated: remove them from the project when you update the SDK - they pin an older `VisioForge.DotNet.Core.Redist.Base.x86`/`.x64` and NuGet reports a version conflict.

##### Source Support

* **VLC Source Package** (for file/IP camera sources):
  * [x86 Version](https://www.nuget.org/packages/VisioForge.DotNet.Core.Redist.VLC.x86/)
  * [x64 Version](https://www.nuget.org/packages/VisioForge.DotNet.Core.Redist.VLC.x64/)
  * [ARM64 Version](https://www.nuget.org/packages/VisioForge.DotNet.Core.Redist.VLC.arm64/)

##### Audio Format Support

* **Ogg Vorbis, FLAC and Speex**: no separate package - the FFMPEG package plays them. `VisioForge.DotNet.Core.Redist.XIPH.x86` and `.x64` are no longer needed and are no longer updated: remove them from the project when you update the SDK - they pin an older `VisioForge.DotNet.Core.Redist.Base.x86`/`.x64` and NuGet reports a version conflict.

> **LAV Filters:** `MediaPlayerCore` no longer uses LAV Filters and needs no LAV package. The `LAV` and `GPU` source modes were removed: use `FFMPEG`, and set `Source_FFMPEG_HWDecoder` to pick a hardware decoder. LAV Filters that you install yourself can still be named with `Custom_Splitter` and `Custom_Video_Decoder`. In `File_DS`, when no installed DirectShow splitter can take the file - stock Windows has no MP4 or MKV splitter - the SDK plays it through the FFMPEG Source, so the FFMPEG package is needed for such files too. Multiple video stream mappings (`Multiple_Video_Streams_Mappings_Add`) still need a system splitter.

## Automatic Silent Installers

For scenarios where you prefer installer-based deployment, the SDK offers automatic silent installers that require administrative privileges.

### Available Installers

#### Core Components

* **Base Package** (always required):
  * [x86 Installer](https://files.visioforge.com/redists_net/redist_dotnet_base_x86.exe)
  * [x64 Installer](https://files.visioforge.com/redists_net/redist_dotnet_base_x64.exe)

#### Media Format Support

* **FFMPEG Package** (for file/IP camera sources):
  * [x86 Installer](https://files.visioforge.com/redists_net/redist_dotnet_ffmpeg_x86.exe)
  * [x64 Installer](https://files.visioforge.com/redists_net/redist_dotnet_ffmpeg_x64.exe)

#### Source Support

* **VLC Source Package** (for file/IP camera sources):
  * [x86 Installer](https://files.visioforge.com/redists_net/redist_dotnet_vlc_x86.exe)
  * [x64 Installer](https://files.visioforge.com/redists_net/redist_dotnet_vlc_x64.exe)
  * The x86 and x64 installers install side by side. On a computer where an earlier x64 installer was run after the x86 one, the x64 files went into the x86 folder: install the new x64 installer, then run the x86 installer, even if it is already installed (it restores the x86 files silently).

#### Audio Format Support

* **Ogg Vorbis, FLAC and Speex**: no separate installer - the FFMPEG installer covers them. The XIPH installers are no longer needed.

## Manual Installation

For advanced deployment scenarios requiring precise control over component installation, follow these steps:

### Step 1: Runtime Dependencies

* **With Administrative Privileges**: Install the VC++ 2022 (v143) runtime (x86/x64) and OpenMP runtime DLLs using redistributable executables or MSM modules.
* **Without Administrative Privileges**: Copy the VC++ 2022 (v143) runtime (x86/x64) and OpenMP runtime DLLs directly to your application folder.

### Step 2: Core Components

* Copy the VisioForge_MFP/VisioForge_MFPX (or x64 versions) DLLs from the Redist\Filters directory to your application folder.

### Step 3: .NET Assemblies

* Either copy the .NET assemblies to your application folder or install them to the Global Assembly Cache (GAC).

### Step 4: DirectShow Filters

* Copy and COM-register SDK DirectShow filters using [regsvr32.exe](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/regsvr32) or another suitable method.

### Step 5: Environment Configuration

* Add the folder containing the filters to the system PATH environment variable if your application executable is located in a different directory.

## DirectShow Filter Configuration

The SDK uses various DirectShow filters for specific functionality. Below is a comprehensive list organized by feature category:

### Basic Feature Filters

* VisioForge_Video_Effects_Pro.ax
* VisioForge_MP3_Splitter.ax
* VisioForge_H264_Decoder.ax
* VisioForge_Audio_Mixer.ax

### Audio Effect Filters

* VisioForge_Audio_Effects_4.ax (legacy audio effects)

### Streaming Support Filters

#### RTSP Streaming

* VisioForge_RTSP_Sink.ax
* MP4 filters (legacy/modern, excluding muxer)

### Source Filters

#### VLC Source

* VisioForge_VLC_Source.ax
* Complete Redist\VLC folder with COM registration
* VLC_PLUGIN_PATH environment variable pointing to VLC\plugins folder

#### FFMPEG Source

* VisioForge_FFMPEG_Source.ax (x86), VisioForge_FFMPEG_Source_x64.ax (x64) or VisioForge_FFMPEG_Source_ARM64.ax (ARM64)
* Complete Redist\FFMPEG folder of that architecture (Redist\FFMPEG\arm64 for ARM64), added to the Windows PATH variable
* The SDK setup installs the x86 and x64 FFMPEG Source `.ax` files once for every VisioForge product, in `Program Files\Common Files\VisioForge\FFMPEG Source 2026.12\x64` and `Program Files (x86)\Common Files\VisioForge\FFMPEG Source 2026.12\x86` (`Program Files\Common Files\VisioForge\FFMPEG Source 2026.12\x86` on 32-bit Windows), not in Redist\FFMPEG (the ARM64 one stays in Redist\FFMPEG\arm64): copy them from there, or take them from the `VisioForge.DotNet.Core.Redist.FFMPEG.<arch>` NuGet package

#### Memory Source

* VisioForge_AsyncEx.ax

#### WebM Decoding

* No separate filters: WebM files play through the FFMPEG Source above.

#### Network Streaming Sources

* VisioForge_RTSP_Source.ax
* VisioForge_RTSP_Source_Live555.ax
* FFMPEG or VLC filters

#### Audio Format Sources

* No separate filters: Ogg Vorbis, FLAC and Speex files play through the FFMPEG Source above.

### Special Feature Filters

#### Video Encryption

* VisioForge_Encryptor_v8.ax
* VisioForge_Encryptor_v9.ax

#### GPU Acceleration

* VisioForge_DXP.dll / VisioForge_DXP64.dll (DirectX 11 GPU video effects)

### Filter Registration Tip

To simplify the COM registration process for all DirectShow filters in a directory, place the "reg_special.exe" file from the SDK redist into the filters folder and run it with administrative privileges.

---
For more code samples and examples, visit our [GitHub repository](https://github.com/visioforge/.Net-SDK-s-samples).