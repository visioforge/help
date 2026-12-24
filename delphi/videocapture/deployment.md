---
title: Deploying TVFVideoCapture Library in Delphi Projects
description: Deploy TVFVideoCapture in Delphi - install components, register DirectShow filters, configure environment for successful application deployment.
tags:
  - All-in-One Media Framework
  - Delphi
  - ActiveX
  - DirectShow
  - Windows
  - VCL
  - Capture
  - Encoding
  - IP Camera
  - MP4
  - MP3
primary_api_classes:
  - TVFVideoCapture

---

# Complete TVFVideoCapture Library Deployment Guide

When distributing applications built with the TVFVideoCapture library, you'll need to deploy several framework components to ensure proper functionality on end-user systems. This guide covers all deployment scenarios to help you create reliable installations.

## Deployment Options Overview

You have two primary approaches for deploying the necessary components: automatic installers for simpler deployment or manual installation for more customized setups.

Deploy the filters that ship with your library version, from its redist installers. With a filter from another release, the component shows the trial mark or a trial message, even with a valid license.

## Automatic Silent Installers (Requires Admin Rights)

These pre-configured installers handle dependencies automatically and can be integrated into your application's installation process:

### Essential Components

- **Base Package** (mandatory for all deployments) 
  - [Delphi Version](https://files.visioforge.com/redists_delphi/redist_video_capture_base_delphi.exe)
  - [ActiveX Version](https://files.visioforge.com/redists_delphi/redist_video_capture_base_ax.exe)

### Optional Feature Components

- **FFMPEG Package** (required for file or IP camera sources)
  - [x86 Architecture](https://files.visioforge.com/redists_delphi/redist_video_capture_ffmpeg.exe)
  - Registers the FFMPEG Source for both 32-bit and 64-bit applications; the `IP_Auto_FFMPEG` camera type uses it too. LAV Filters are no longer installed.

- **MP4 Output Support**
  - [x86 Architecture](https://files.visioforge.com/redists_delphi/redist_video_capture_mp4.exe)

- **VLC Source Package** (alternative option for file or IP camera sources)
  - [x86 Architecture](https://files.visioforge.com/redists_delphi/redist_video_capture_vlc.exe)

## Manual Installation Process (Requires Admin Rights)

For more control over the deployment process, follow these detailed steps:

### Step 1: Install Required Dependencies

1. Deploy Visual C++ 2010 SP1 redistributables:
   - [x86 Architecture](https://files.visioforge.com/shared/vcredist_2010_x86.exe)
   - [x64 Architecture](https://files.visioforge.com/shared/vcredist_2010_x64.exe)

### Step 2: Deploy Core Components

1. Copy all Media Foundation Platform (MFP) DLLs from the `Redist\Filters` directory to your application folder
2. For ActiveX implementations: copy and register the OCX file using [regsvr32.exe](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/regsvr32)

### Step 3: Register DirectShow Filters

Using [regsvr32.exe](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/regsvr32), register these essential DirectShow filters:

- `VisioForge_Audio_Effects_4.ax`
- `VisioForge_Dump.ax`
- `VisioForge_RGB2YUV.ax`
- `VisioForge_Screen_Capture.ax`
- `VisioForge_Video_Effects_Pro.ax`
- `VisioForge_Video_Mixer.ax`
- `VisioForge_Video_Resize.ax`
- `VisioForge_WavDest.ax`
- `VisioForge_YUV2RGB.ax`
- `VisioForge_FFMPEG_Source.ax`

> **Important:** Add the filter directory to the system PATH environment variable if your application executable resides in a different folder.

## Advanced Component Installation

### FFMPEG Integration

1. Copy `Redist\FFMPEGv7\x86` for a 32-bit application, or `Redist\FFMPEGv7\x64` for a 64-bit one, to your deployment
2. Register its .ax files with `regsvr32.exe` as administrator: the FFMPEG Source plays `IP_Auto_FFMPEG` cameras, the FFMPEG Encoder writes `Format_FFMPEG` and `Format_FFMPEGX`
3. Ship `Redist\FFMPEG\LICENSE.TXT` (the LGPL license of FFmpeg) with them; the folder holds nothing else since the old FFMPEG Wrapper was removed

### VLC Integration

1. Copy all files from the `Redist\VLC` folder
2. Register the included .ax file using regsvr32.exe
3. Create an environment variable named `VLC_PLUGIN_PATH` pointing to the `VLC\plugins` directory

### Audio Output Support (LAME)

1. Copy `lame.ax` from the `Redist\Formats` folder
2. Register the `lame.ax` file using regsvr32.exe

### Container Format Support

- **WebM Support:** Install free codecs from [xiph.org](https://www.xiph.org)
- **Matroska Support:** Deploy `Haali Matroska Splitter`

### MP4 Output Configuration

1. Copy appropriate library files:
   - `libmfxsw32.dll` (for 32-bit deployments)
   - `libmfxsw64.dll` (for 64-bit deployments)
2. Register required components:
   - `VisioForge_H264_Encoder.ax`
   - `VisioForge_MP4_Muxer.ax`
   - `VisioForge_AAC_Encoder_v10.ax`
   - `VisioForge_Video_Resize.ax`

## Bulk Registration Utility

To simplify DirectShow filter registration, you can use the `reg_special.exe` utility from the framework setup. Place this executable in your filter directory and run it with administrator privileges to register all filters at once.

---
For additional code samples and implementation examples, visit our [GitHub repository](https://github.com/visioforge/). If you encounter any difficulties with deployment, please contact [technical support](https://helpdesk.visioforge.com/helpdesk/my-tickets/new) for personalized assistance.