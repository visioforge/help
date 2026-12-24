---
title: DirectShow SDK Redistributable Files for Deployment
description: Complete list of redistributable files for VisioForge DirectShow SDKs with dependencies, architecture files, and deployment requirements.
tags:
  - DirectShow
  - C++
  - Windows
  - Streaming
  - Encoding
  - Decoding
  - Mixing
  - Screen Capture
  - WebM
  - H.264
  - MP3

---

# DirectShow SDKs - Redistributable Files Reference

## Overview

This document provides a complete list of files required to redistribute each DirectShow SDK with your application. All files must be included in your installer or deployment package.

If your application uses the filters through a VisioForge .NET, Delphi or ActiveX SDK, deploy the filters that ship with that SDK version. A filter from another release shows the trial mark or a trial message there, even with a valid license. If you use the Video Encryption SDK, deploy its encryption filters and the H.264 encoder from the same release.

---
## FFMPEG Source Filter
### Core Files
The same `.ax` file also contains the FFMPEG Video Decoder filter (CLSID `{934BBFAE-DE28-46C9-A2EC-85C84A1992BA}`): registering the file registers both filters, and the decoder needs no files beyond the ones listed below.
#### x86 (32-bit)
**Filter**:
- `VisioForge_FFMPEG_Source.ax` - Main DirectShow filter
**FFmpeg Libraries** (required):
- `avcodec-63.dll` - Video/audio codec library
- `avformat-63.dll` - Container format handling
- `avutil-61.dll` - Utility functions
- `swresample-7.dll` - Audio resampling
- `swscale-10.dll` - Video scaling and color conversion
- `cacert.pem` - Root certificates; required for https://, rtmps:// and tls:// sources
- `dav1d-license.txt` - dav1d license notice, shipped with the FFmpeg libraries
- `libxml2-license.txt` - libxml2 license notice, shipped with the FFmpeg libraries
**Visual C++ runtime** (next to the filter, see Dependencies):
- `msvcp140.dll`
- `vcruntime140.dll`
**Total Size**: ~33 MB
#### x64 (64-bit)
**Filter**:
- `VisioForge_FFMPEG_Source_x64.ax` - Main DirectShow filter (64-bit)
**FFmpeg Libraries** (required):
- `avcodec-63.dll` - 64-bit version
- `avformat-63.dll` - 64-bit version
- `avutil-61.dll` - 64-bit version
- `swresample-7.dll` - 64-bit version
- `swscale-10.dll` - 64-bit version
- `cacert.pem` - Root certificates; required for https://, rtmps:// and tls:// sources
- `dav1d-license.txt` - dav1d license notice, shipped with the FFmpeg libraries
- `libxml2-license.txt` - libxml2 license notice, shipped with the FFmpeg libraries
**Visual C++ runtime** (next to the filter, see Dependencies):
- `msvcp140.dll`
- `vcruntime140.dll`
- `vcruntime140_1.dll`
**Total Size**: ~45 MB
### Installation Directory Structure
```
YourApp\
├── x86\
│   ├── VisioForge_FFMPEG_Source.ax
│   ├── avcodec-63.dll
│   ├── avformat-63.dll
│   ├── avutil-61.dll
│   ├── swresample-7.dll
│   ├── swscale-10.dll
│   ├── cacert.pem
│   ├── dav1d-license.txt
│   ├── libxml2-license.txt
│   ├── msvcp140.dll
│   └── vcruntime140.dll
└── x64\
    ├── VisioForge_FFMPEG_Source_x64.ax
    ├── avcodec-63.dll
    ├── avformat-63.dll
    ├── avutil-61.dll
    ├── swresample-7.dll
    ├── swscale-10.dll
    ├── cacert.pem
    ├── dav1d-license.txt
    ├── libxml2-license.txt
    ├── msvcp140.dll
    ├── vcruntime140.dll
    └── vcruntime140_1.dll
```
The x86 and x64 FFmpeg DLLs have the same names, so each architecture needs its own folder next to its own filter.
### License Files
- `license.rtf` - SDK license agreement (include in installer)
### Dependencies
- **Visual C++ 2015-2022 runtime**: ship `msvcp140.dll` and `vcruntime140*.dll` next to the filter, as the FFMPEG Source setup does, or install the Visual C++ Redistributable 2015-2022 of the filter's architecture
  - Download: https://aka.ms/vs/17/release/vc_redist.x64.exe (x64), https://aka.ms/vs/17/release/vc_redist.x86.exe (x86)
---

## VLC Source Filter

### Core Files

#### x86, x64 and ARM64

**Filter** (one per architecture):
- `VisioForge_VLC_Source.ax` - Main DirectShow filter (x86)
- `VisioForge_VLC_Source_x64.ax` - Main DirectShow filter (x64)
- `VisioForge_VLC_Source_arm64.ax` - Main DirectShow filter (ARM64, from the `VisioForge.DotNet.Core.Redist.VLC.arm64` NuGet package; the setup ships x86, x64 and ARM64, and the ARM64 setup is also a [standalone download](https://files.visioforge.com/trials/visioforge_vlc_source_filter_setup_arm64.exe))

**VLC Libraries** (required):
- `libvlc.dll` - VLC core library
- `libvlccore.dll` - VLC core functionality

**VLC Plugins Directory** (required):
- `plugins\` - Complete VLC plugins folder (~100+ plugin DLLs)
  - `plugins\access\` - Input protocols
  - `plugins\audio_filter\` - Audio processing
  - `plugins\audio_mixer\` - Audio mixing
  - `plugins\audio_output\` - Audio output
  - `plugins\codec\` - Codecs
  - `plugins\control\` - Control interfaces
  - `plugins\demux\` - Demultiplexers
  - `plugins\misc\` - Miscellaneous
  - `plugins\packetizer\` - Packetizers
  - `plugins\services_discovery\` - Service discovery
  - `plugins\stream_filter\` - Stream filters
  - `plugins\stream_out\` - Stream output
  - `plugins\text_renderer\` - Text rendering
  - `plugins\video_chroma\` - Color conversion
  - `plugins\video_filter\` - Video filters
  - `plugins\video_output\` - Video output
  - `plugins\visualization\` - Visualizations

**VLC Data Directories**:
- `locale\` - Localization files (optional, ~50+ language folders)
- `lua\` - Lua scripts for playlists and extensions
- `hrtfs\` - HRTF audio files
  - `dodeca_and_7channel_3DSL_HRTF.sofa`

**Total Size**: ~150-200 MB (with all plugins and locales)

### Installation Directory Structure

```
YourApp\
├── VisioForge_VLC_Source.ax          (x86; _x64.ax or _arm64.ax for x64 / ARM64)
├── libvlc.dll
├── libvlccore.dll
├── plugins\
│   ├── access\
│   ├── audio_filter\
│   ├── codec\
│   └── ... (all plugin directories)
├── locale\           (optional)
├── lua\
└── hrtfs\
```

### License Files

- `license.rtf` - SDK license agreement

### Dependencies

- **Visual C++ Redistributable 2015-2022** (same architecture as the filter)

### Important Notes

- **All VLC plugins must be included** - Missing plugins will cause playback failures for certain formats
- **Maintain directory structure** - VLC expects plugins in `plugins\` subdirectory
- **One architecture per folder** - Each build ships its own `libvlc.dll`, `libvlccore.dll` and `plugins\`; deploy the set that matches the filter and never mix them in one folder. An AnyCPU app keeps each set in its own subfolder (for example `x86\` and `x64\`)

---
## Processing Filters Pack
### Core Filters
#### x86 (32-bit)
**Video Processing**:
- `VisioForge_Video_Effects_Pro.ax` - Video effects filter (35+ effects)
- `VisioForge_Video_Mixer.ax` - Multi-source video mixer
- `VisioForge_Screen_Capture_DD.ax` - DirectDraw screen capture
**Audio Processing**:
- `VisioForge_Audio_Enhancer.ax` - Audio enhancement filter
- `VisioForge_Audio_Effects_4.ax` - Audio effects (optional)
- `VisioForge_Audio_Mixer.ax` - Audio mixer
**Base Filters** (required):
- `VisioForge_BaseFilters.ax` - Core base filter library
- `VisioForge_AsyncEx.ax` - Async file reader (optional)
**Helper Libraries**:
- `VisioForge_MFP.dll` - Media Foundation helper
- `VisioForge_MFPX.dll` - Extended MF functions
#### x64 (64-bit)
**Video Processing**:
- `VisioForge_Video_Effects_Pro_x64.ax`
- `VisioForge_Video_Mixer_x64.ax`
- `VisioForge_Screen_Capture_DD_x64.ax`
**Audio Processing**:
- `VisioForge_Audio_Enhancer_x64.ax`
- `VisioForge_Audio_Mixer_x64.ax`
**Base Filters** (required):
- `VisioForge_BaseFilters_x64.ax`
- `VisioForge_AsyncEx_x64.ax` (optional)
**Helper Libraries**:
- `VisioForge_MFP64.dll`
- `VisioForge_MFPX64.dll`
#### ARM64
**Video Processing**:
- `VisioForge_Video_Effects_Pro_ARM64.ax`
- `VisioForge_Video_Mixer_ARM64.ax`
- `VisioForge_Screen_Capture_DD_ARM64.ax`
**Audio Processing**:
- `VisioForge_Audio_Enhancer_ARM64.ax`
- `VisioForge_Audio_Mixer_ARM64.ax`
**Base Filters** (required):
- `VisioForge_BaseFilters_ARM64.ax`
**Helper Libraries**:
- `VisioForge_MFP_ARM64.dll`
- `VisioForge_MFPX_ARM64.dll`

The ARM64 builds are installed by the standalone ARM64 setup, `visioforge_processing_filters_pack_setup_arm64.exe`; AsyncEx and Audio Effects 4 are x86/x64 only.
### FFMPEG Source (replaces LAV Filters)
Since version 2026.12.2 the Processing Filters Pack installs and registers the FFMPEG Source in place of LAV Filters. One `.ax` file holds three filters: FFMPEG Source (opens a file and outputs decoded video and audio), FFMPEG Video Decoder and FFMPEG Audio Decoder.

On Windows on Arm, 64-bit processes use only the `arm64` module: it is installed and registered by the FFMPEG Source Filter (ARM64) setup or by the Processing Filters Pack ARM64 setup (the same shared component), and the x64 copy is not installed there. The x86 module still installs and registers for 32-bit processes (see [Filter registration](filter-registration.md)).
The FFMPEG Source is licensed separately from the Processing Filters Pack. Without your own FFMPEG Source license key it runs in trial mode: it draws a watermark on the video it outputs, and in splitter mode its compressed output connects only to the FFMPEG decoders and the VisioForge Encryptor.
#### x86
**Filter**:
- `VisioForge_FFMPEG_Source.ax` - FFMPEG Source, FFMPEG Video Decoder and FFMPEG Audio Decoder
**FFmpeg Libraries**:
- `avcodec-63.dll`
- `avformat-63.dll`
- `avutil-61.dll`
- `swresample-7.dll`
- `swscale-10.dll`
**Additional Files**:
- `cacert.pem` - Root certificates for https://, rtmps:// and tls:// sources
- `msvcp140.dll`, `vcruntime140.dll` - Visual C++ runtime
**License**:
- `dav1d-license.txt` - dav1d license notice
- `libxml2-license.txt` - libxml2 license notice
#### x64
Same files as x86 but 64-bit versions: `VisioForge_FFMPEG_Source_x64.ax` in place of `VisioForge_FFMPEG_Source.ax`, and `vcruntime140_1.dll` in addition.
### Installation Directory Structure
```
YourApp\
├── Filters\
│   ├── VisioForge_Video_Effects_Pro.ax
│   ├── VisioForge_Video_Effects_Pro_x64.ax
│   ├── VisioForge_Video_Mixer.ax
│   ├── VisioForge_Video_Mixer_x64.ax
│   ├── VisioForge_Audio_Enhancer.ax
│   ├── VisioForge_Audio_Enhancer_x64.ax
│   ├── VisioForge_BaseFilters.ax
│   ├── VisioForge_BaseFilters_x64.ax
│   ├── VisioForge_MFP.dll
│   ├── VisioForge_MFP64.dll
│   ├── VisioForge_MFPX.dll
│   └── VisioForge_MFPX64.dll
└── FFMPEG\
    ├── x86\
    │   ├── VisioForge_FFMPEG_Source.ax
    │   ├── avcodec-63.dll
    │   └── ... (other FFMPEG Source files)
    └── x64\
        ├── VisioForge_FFMPEG_Source_x64.ax
        ├── avcodec-63.dll
        └── ... (other FFMPEG Source files)
```
### License Files
- `license.rtf` - VisioForge SDK license
- `VisioForge_AsyncEx_license.htm` - Async filter license
- `VisioForge_Audio_Effects_4_note.txt` - Audio effects notes
- `dav1d-license.txt` - dav1d license notice (in the FFMPEG directory)
- `libxml2-license.txt` - libxml2 license notice (in the FFMPEG directory)
### Total Size
- **Without the FFMPEG Source**: ~20-30 MB
- **With the FFMPEG Source**: ~100-110 MB
---

## Encoding Filters Pack

### Core Filters

#### x86 (32-bit)

**Video Encoders**:
- `VisioForge_NVENC.ax` - NVIDIA hardware encoder
- `VisioForge_H264_Encoder.ax` - H.264 software encoder
- `VisioForge_H264_Encoder_v9.ax` - H.264 encoder v9
- `VisioForge_H264_Decoder.ax` - H.264 decoder
- `VisioForge_WebM_VP8_Encoder.ax` - VP8 encoder
- `VisioForge_WebM_VP9_Encoder.ax` - VP9 encoder (in x64)
- `VisioForge_WebM_VP8_Decoder.ax` - VP8 decoder
- `VisioForge_WebM_VP9_Decoder.ax` - VP9 decoder

**Audio Encoders**:
- `VisioForge_AAC_Encoder_v10.ax` - AAC encoder v10
- `VisioForge_LAME.ax` - MP3 encoder (LAME)
- `VisioForge_WebM_Vorbis_Encoder.ax` - Vorbis encoder
- `VisioForge_WebM_Vorbis_Decoder.ax` - Vorbis decoder

**Muxers/Demuxers**:
- `VisioForge_MP4_Muxer.ax` - MP4 container muxer
- `VisioForge_MP4_Muxer_v10.ax` - MP4 muxer v10
- `VisioForge_MF_Mux.ax` - Media Foundation muxer
- `VisioForge_WebM_Mux.ax` - WebM muxer
- `VisioForge_WebM_Split.ax` - WebM splitter
- `VisioForge_WebM_Source.ax` - WebM source
- `VisioForge_WebM_Ogg_Source.ax` - Ogg source

**Network**:
- `VisioForge_RTSP_Sink.ax` - RTSP sink
- `VisioForge_RTSP_Source_Live555.ax` - RTSP source

**Base Filters** (required):
- `VisioForge_BaseFilters.ax`

**Helper Libraries** (required):
- `VisioForge_MFP.dll` - Media Foundation helper
- `VisioForge_MFP64.dll` - 64-bit MF helper
- `VisioForge_MFPX.dll` - Extended MF functions
- `VisioForge_MFPX64.dll` - 64-bit extended MF
- `VisioForge_MFT.dll` - Media Foundation Transform

**Intel QuickSync** (optional):
- `libmfxsw32.dll` - QuickSync software library

#### x64 (64-bit)

**Video Encoders**:
- `VisioForge_NVENC_x64.ax`
- `VisioForge_H264_Encoder_x64.ax`
- `VisioForge_H264_Encoder_v9_x64.ax`
- `VisioForge_H264_Decoder_x64.ax`
- `VisioForge_WebM_VP8_Encoder_x64.ax`
- `VisioForge_WebM_VP9_Encoder_x64.ax`
- `VisioForge_WebM_VP8_Decoder_x64.ax`
- `VisioForge_WebM_VP9_Decoder_x64.ax`

**Audio Encoders**:
- `VisioForge_AAC_Encoder_v10_x64.ax`
- `VisioForge_LAME_x64.ax`
- `VisioForge_WebM_Vorbis_Encoder_x64.ax`
- `VisioForge_WebM_Vorbis_Decoder_x64.ax`

**Muxers/Demuxers**:
- `VisioForge_MP4_Muxer_x64.ax`
- `VisioForge_MP4_Muxer_v10_x64.ax`
- `VisioForge_MF_Mux_x64.ax`
- `VisioForge_WebM_Mux_x64.ax`
- `VisioForge_WebM_Split_x64.ax`
- `VisioForge_WebM_Source_x64.ax`
- `VisioForge_WebM_Ogg_Source_x64.ax`

**Network**:
- `VisioForge_RTSP_Sink_x64.ax`
- `VisioForge_RTSP_Source_Live555_x64.ax`

**Base Filters** (required):
- `VisioForge_BaseFilters_x64.ax`

**Helper Libraries** (same as x86):
- `VisioForge_MFP64.dll`
- `VisioForge_MFPX64.dll`
- `VisioForge_MFT64.dll`

**Intel QuickSync** (optional):
- `libmfxsw64.dll`

#### ARM64

The Encoding Filters Pack ARM64 setup (`visioforge_encoding_filters_pack_setup_arm64.exe`) installs a smaller set for native ARM64 applications on Windows on Arm:

- `VisioForge_AAC_Encoder_v10_ARM64.ax`
- `VisioForge_LAME_arm64.ax`
- `VisioForge_MF_Mux_ARM64.ax`
- `VisioForge_RTSP_Sink_ARM64.ax`
- `VisioForge_RTSP_Source_Live555_ARM64.ax`
- `VisioForge_BaseFilters_ARM64.ax`
- `VisioForge_MFP_ARM64.dll`, `VisioForge_MFPX_ARM64.dll`, `VisioForge_MFT_ARM64.dll`

The NVENC, H.264 (v9 and v10), MP4 muxer, WebM and RTSP Sink X filters have no ARM64 build. The ARM64 setup cannot be installed beside the x86/x64 pack: their x64 and ARM64 filters register the same CLSIDs. Uninstall one before installing the other. The ARM64 setup has no x86 filters, so on Windows on Arm an x86 application needs the x86/x64 pack instead.

### FFMPEG Encoder

The FFMPEG Encoder has its own set of FFmpeg libraries:

#### x86

**Filter**:
- `VisioForge_FFMPEG_Encoder.ax`

**FFmpeg Libraries**:
- `avcodec-63.dll`
- `avdevice-63.dll`
- `avfilter-12.dll`
- `avformat-63.dll`
- `avutil-61.dll`
- `swresample-7.dll`
- `swscale-10.dll`
- `cacert.pem` - Root certificates; required to publish to rtmps:// and tls:// outputs
- `dav1d-license.txt` - dav1d license notice, shipped with the FFmpeg libraries
- `libxml2-license.txt` - libxml2 license notice, shipped with the FFmpeg libraries

**Info**:
- `vfffmpeg_info.txt` - FFmpeg build information

**Visual C++ runtime** (next to the filter, see [Common Dependencies](#common-dependencies)):
- `msvcp140.dll`
- `vcruntime140.dll`

#### x64

Same files as x86 but 64-bit versions, with `vcruntime140_1.dll` in addition to the Visual C++ runtime files.

#### ARM64

`VisioForge_FFMPEG_Encoder_ARM64.ax` with the ARM64 builds of the same FFmpeg libraries (`avdevice-63.dll` is not needed), `cacert.pem`, and the Visual C++ runtime the FFmpeg libraries load, `msvcp140.dll` and `vcruntime140.dll` (ARM64). Keep all of them in the Encoder's folder. This FFmpeg has no NVENC, QuickSync or AMF encoders.

### Installation Directory Structure

```
YourApp\
├── Filters\
│   ├── VisioForge_NVENC.ax
│   ├── VisioForge_NVENC_x64.ax
│   ├── VisioForge_H264_Encoder.ax
│   ├── VisioForge_H264_Encoder_x64.ax
│   ├── VisioForge_AAC_Encoder_v10.ax
│   ├── VisioForge_AAC_Encoder_v10_x64.ax
│   ├── VisioForge_MP4_Muxer.ax
│   ├── VisioForge_MP4_Muxer_x64.ax
│   ├── VisioForge_BaseFilters.ax
│   ├── VisioForge_BaseFilters_x64.ax
│   ├── VisioForge_MFP.dll
│   ├── VisioForge_MFP64.dll
│   ├── VisioForge_MFPX.dll
│   ├── VisioForge_MFPX64.dll
│   ├── VisioForge_MFT.dll
│   ├── VisioForge_MFT64.dll
│   ├── libmfxsw32.dll        (QuickSync)
│   ├── libmfxsw64.dll        (QuickSync)
│   └── ... (other filters)
└── FFMPEG\
    ├── x86\
    │   ├── VisioForge_FFMPEG_Encoder.ax
    │   ├── avcodec-63.dll
    │   ├── avformat-63.dll
    │   └── ... (other FFmpeg DLLs)
    └── x64\
        ├── VisioForge_FFMPEG_Encoder_x64.ax
        └── ... (FFmpeg DLLs)
```

### License Files

- `license.rtf` - SDK license

### Total Size

- **Core Filters Only**: ~40-60 MB
- **With FFMPEG Encoder**: ~120-150 MB
- **Complete Pack**: ~150-180 MB

### Hardware Requirements

- **NVENC**: Requires NVIDIA GPU (GeForce GTX 600+ or Quadro K+) and drivers
- **QuickSync**: Requires Intel CPU with integrated graphics (4th gen+)

---
## Virtual Camera SDK
### Core Files
#### x86 (32-bit)
**Virtual Camera Filters**:
- `VisioForge_Virtual_Camera.ax` - Virtual camera DirectShow source filter
- `VisioForge_Virtual_Audio_Card.ax` - Virtual audio card DirectShow source filter
**Source Filters**:
- `VisioForge_Push_Video_Source.ax` - Push source for streaming to virtual camera
- `VisioForge_Screen_Capture_DD.ax` - DirectDraw screen capture
**Processing** (included):
- `VisioForge_Video_Effects_Pro.ax` - Video effects
**Base Filters** (required):
- `VisioForge_BaseFilters.ax`
**Helper Libraries** (required):
- `VisioForge_MFP.dll`
- `VisioForge_MFPX.dll`
#### x64 (64-bit)
**Virtual Camera Filters**:
- `VisioForge_Virtual_Camera_x64.ax`
- `VisioForge_Virtual_Audio_Card_x64.ax`
**Source Filters**:
- `VisioForge_Push_Video_Source_x64.ax`
- `VisioForge_Screen_Capture_DD_x64.ax`
**Processing**:
- `VisioForge_Video_Effects_Pro_x64.ax`
**Base Filters** (required):
- `VisioForge_BaseFilters_x64.ax`
**Helper Libraries** (required):
- `VisioForge_MFP64.dll`
- `VisioForge_MFPX64.dll`
**Runtime** (required):
- `vcomp140.dll` - Visual C++ OpenMP runtime, loaded by `VisioForge_MFPX64.dll`
#### ARM64
**Virtual Camera Filters**:
- `VisioForge_Virtual_Camera_arm64.ax`
- `VisioForge_Virtual_Audio_Card_arm64.ax`
**Helper Libraries** (required):
- `VisioForge_MFP_ARM64.dll`
- `VisioForge_MFPX_ARM64.dll`
### Installation Directory Structure
```
YourApp\
├── VisioForge_Virtual_Camera.ax
├── VisioForge_Virtual_Camera_x64.ax
├── VisioForge_Virtual_Audio_Card.ax
├── VisioForge_Virtual_Audio_Card_x64.ax
├── VisioForge_Push_Video_Source.ax
├── VisioForge_Push_Video_Source_x64.ax
├── VisioForge_Screen_Capture_DD.ax
├── VisioForge_Screen_Capture_DD_x64.ax
├── VisioForge_Video_Effects_Pro.ax
├── VisioForge_Video_Effects_Pro_x64.ax
├── VisioForge_BaseFilters.ax
├── VisioForge_BaseFilters_x64.ax
├── VisioForge_MFP.dll
├── VisioForge_MFP64.dll
├── VisioForge_MFPX.dll
├── VisioForge_MFPX64.dll
├── VisioForge_Virtual_Camera_arm64.ax
├── VisioForge_Virtual_Audio_Card_arm64.ax
├── VisioForge_MFP_ARM64.dll
├── VisioForge_MFPX_ARM64.dll
└── vcomp140.dll
```
### License Files
- `license.rtf` - SDK license
### Total Size
~15-20 MB
### Important Notes
- Virtual camera devices appear as webcams in Zoom, OBS Studio, browsers and other video applications
- Supports up to 4 virtual camera instances
- Unlike the other SDKs, needs no Visual C++ Redistributable (the [Common Dependencies](#common-dependencies) note does not apply): the filters link the C runtime statically, and `vcomp140.dll` (x64 only) is in the list above
- The filters are registered with `regsvr32` (the installer does it)
---

## Common Dependencies

### Visual C++ Redistributables

All SDKs except Virtual Camera SDK require the Visual C++ 2015-2022 runtime, from the Visual C++ Redistributable 2015-2022. FFMPEG Source can ship the runtime DLLs next to the filter instead (see its section).

**Download Links**:
- x86: https://aka.ms/vs/17/release/vc_redist.x86.exe
- x64: https://aka.ms/vs/17/release/vc_redist.x64.exe

**Installation Check** (programmatic):
```cpp
// Check if VC++ Redistributable is installed
bool IsVCRedistInstalled()
{
    HKEY hKey;
    LONG result = RegOpenKeyEx(HKEY_LOCAL_MACHINE,
        L"SOFTWARE\\Microsoft\\VisualStudio\\14.0\\VC\\Runtimes\\x64",
        0, KEY_READ, &hKey);

    if (result == ERROR_SUCCESS)
    {
        RegCloseKey(hKey);
        return true;
    }
    return false;
}
```

### RGB24 to YV12 at any frame size

`VisioForge_MFPX.dll`, `VisioForge_MFPX64.dll` and `VisioForge_MFPX_ARM64.dll` with file version 2026.12.22.0 or later, shipped in releases after 2026.12.22, export `MFPX_RGB24ToYV12Full`, which converts a bottom-up RGB24 frame of any width and height, odd ones included:

```cpp
int __stdcall MFPX_RGB24ToYV12Full(BYTE* pSource, BYTE* pDest, int width, int height, int srcStride);
```

- `srcStride` is the length of a source row in bytes, at least `width * 3`.
- `pDest` receives the Y plane, then V, then U, with no padding: `width * height + 2 * ((width + 1) / 2) * ((height + 1) / 2)` bytes. The plane sizes are those of FFmpeg's `yuv420p`, which stores U before V.
- A negative return value is an error, such as a null pointer or a stride that is too short.

The RGB2YUV filter in `VisioForge_BaseFilters` writes the same layout, so ship `VisioForge_BaseFilters` and `VisioForge_MFPX` from the same release. At an odd width its YV12 frames are larger than in earlier versions: 463,043 bytes instead of 462,561 for 641x481.

### Registration Utility

All SDKs include:
- `reg_special.exe` - Custom registration utility

This tool can be used instead of `regsvr32` for filter registration.

---
## Deployment Checklist
### Minimum Required Files
For each SDK, you must include:
1. ✅ **Filter Files** - All .ax files for your architecture (x86/x64)
2. ✅ **Base Filters** - VisioForge_BaseFilters.ax (if required by SDK)
3. ✅ **Helper DLLs** - VisioForge_MFP*.dll, VisioForge_MFPX*.dll
4. ✅ **Dependencies** - FFmpeg DLLs, VLC libraries, etc.
5. ✅ **License File** - license.rtf (display in installer)
6. ✅ **VC++ Redistributable** - Bundle or download in installer
### Optional Files
- 📄 **FFMPEG Source** - Opens most video formats (Processing Filters Pack; trial mode without its own license key)
- 📄 **QuickSync DLLs** - Intel hardware encoding (Encoding Filters Pack)
- 📄 **VLC Locale** - Multi-language support (VLC Source)
- 📄 **Registration Utility** - reg_special.exe (alternative to regsvr32)
### Architecture Considerations
**32-bit Application**:
- Include only x86 (.ax) files
- No need for x64 versions
**64-bit Application**:
- Include only x64 (_x64.ax) files
- No need for x86 versions
**AnyCPU/.NET Application**:
- Include both x86 and x64 versions
- Register both during installation
- Application will use appropriate architecture at runtime
---

## File Size Summary

| SDK | Minimum Size | With All Options |
|-----|--------------|------------------|
| **FFMPEG Source** | ~33 MB (x86) | ~78 MB (both arch) |
| **VLC Source** | ~150 MB | ~200 MB (with locales) |
| **Processing Filters** | ~20 MB | ~110 MB (with FFMPEG Source) |
| **Encoding Filters** | ~40 MB | ~300 MB (complete) |
| **Virtual Camera** | ~15 MB | ~35 MB (both arch) |

---
## Testing Deployment Package
Before releasing, verify all files are included. Put the script in the package folder and run it on a clean test machine: it unregisters the filter when it finishes.
```batch
@echo off
setlocal
echo Testing Filter Registration...

REM Check for Administrator privileges
net session >nul 2>&1
if %errorLevel% neq 0 (
    echo ERROR: This script must be run as Administrator!
    exit /b 1
)

REM Test each filter
regsvr32 /s "%~dp0VisioForge_FFMPEG_Source_x64.ax"
if %errorLevel% neq 0 (
    echo ERROR: FFMPEG Source failed to register
    echo Check that the .ax file and all FFmpeg DLLs are in the script folder
    exit /b 1
)
REM Test filter creation
"%~dp0YourTestApp.exe"
set TEST_RESULT=%errorLevel%
REM Remove the test registration
regsvr32 /s /u "%~dp0VisioForge_FFMPEG_Source_x64.ax"
if %TEST_RESULT% neq 0 (
    echo ERROR: YourTestApp.exe could not create the filter
    exit /b 1
)
echo FFMPEG Source test passed!
```
---

## See Also

- [Filter Registration](filter-registration.md) - How to register filters
- [Installer Integration](installer-integration.md) - Creating installers
- [Deployment Overview](index.md) - Main deployment guide
