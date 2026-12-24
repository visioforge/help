---
title: DirectShow Encoding Filters — H.264, H.265, NVENC & More
description: DirectShow video/audio encoders with H.264, H.265, VP8, VP9, AAC, MP3, and GPU acceleration (NVENC, QuickSync, AMF) for Windows apps.
sidebar_label: DirectShow Encoding Filters Pack
order: 8
tags:
  - DirectShow
  - C++
  - Windows
  - Streaming

---

# DirectShow Encoding Filters Pack

## Introduction

The DirectShow Encoding Filters Pack provides a powerful set of media encoding components designed specifically for software developers building professional multimedia applications. This toolkit enables seamless integration of high-performance encoding capabilities for both audio and video streams across a wide variety of popular formats.

---

## Installation

Before using the code samples and integrating the filters into your application, you must first install the DirectShow Encoding Filters Pack from the [product page](https://www.visioforge.com/encoding-filters-pack).

**Installation Steps**:

1. Download the Encoding Filters Pack installer from the product page
2. Run the installer with administrative privileges
3. The installer will register all encoding and muxing filters
4. Sample applications and source code will be available in the installation directory

**Note**: All filters must be properly registered on the system before they can be used in your applications. The installer handles this automatically.

**Windows on Arm**: for native ARM64 applications, install the Encoding Filters Pack ARM64 setup instead. It has the FFMPEG Encoder, AAC encoder (v10), MP3 encoder (LAME), MF Mux, RTSP Sink, RTSP Source and base filters; the other filters have no ARM64 build. It has no x86 filters and cannot be installed beside the x86/x64 pack, so an x86 application on Windows on Arm needs the x86/x64 pack instead. See [Redistributable Files](../deployment/redistributable-files.md#encoding-filters-pack).

---

## Licensing

The installer registers the filters on the system; it does not activate them. A filter that accepts a license key takes it through `IVFRegister`: query the interface on the filter instance and call `SetLicenseKey` before you configure the filter or run the graph. The interface declaration for C++, C# and Delphi is in the [SDK Registration Guide](../how-to-register.md).

Without a key, the FFMPEG Encoder, the H.264 encoder (v10), MF Mux and RTSP Sink X put a trial mark in the top-left corner of the video.

The FFMPEG Encoder, the H.264 encoder (v10), the MP4 muxer (v10) and MF Mux also open a modal **Unregistered version** dialog once, at the first call that configures them (setting the output file name or the encoder parameters), and keep running. The RTSP Sink filters take the key and never show a dialog, so set the key on RTSP Sink X before you stream.

`SetLicenseKey` returns `S_OK` whether the key is valid or not. A wrong or expired key shows up at run time, as the mark or the dialog, not as a failed call.

If you have a Video Encryption SDK key, set it on the H.264 encoder (v10) too. The encoder accepts it as well as its own key.

### License keys by filter

| Filter | Binary | IVFRegister |
|---|---|---|
| H.264 encoder (v10) | `VisioForge_H264_Encoder.ax` | Yes |
| MP4 muxer (v10) | `VisioForge_MP4_Muxer_v10.ax` | Yes |
| MF Mux | `VisioForge_MF_Mux.ax` | Yes |
| FFMPEG Encoder | `VisioForge_FFMPEG_Encoder.ax` | Yes |
| RTSP Sink | `VisioForge_RTSP_Sink.ax` | Yes |
| RTSP Sink X | `VisioForge_RTSP_Sink_X_x64.ax` | Yes |
| NVENC | `VisioForge_NVENC.ax` | No |
| H.264 encoder v9 | `VisioForge_H264_Encoder_v9.ax` | No |
| H.264 decoder | `VisioForge_H264_Decoder.ax` | No |
| MP4 muxer v9 | `VisioForge_MP4_Muxer.ax` | No |
| AAC encoder (v10) | `VisioForge_AAC_Encoder_v10.ax` | No |
| MP3 encoder (LAME) | `VisioForge_LAME.ax` | No |
| WebM filters | `VisioForge_WebM_*.ax` | No |
| RTSP Source | `VisioForge_RTSP_Source_Live555.ax` | No |
| Base filters | `VisioForge_BaseFilters.ax` | No |

The filters marked No do not implement `IVFRegister`: `QueryInterface` returns `E_NOINTERFACE` and they need no key.

### C++

```cpp
// Right after the filter is created, before it is configured or the graph runs
IVFRegister* pRegister = nullptr;
if (SUCCEEDED(pFilter->QueryInterface(IID_IVFRegister, reinterpret_cast<void**>(&pRegister))))
{
    WCHAR licenseKey[] = L"YOUR-LICENSE-KEY";
    pRegister->SetLicenseKey(licenseKey);
    pRegister->Release();
}
```

### C\#

```cs
var registration = filter as IVFRegister;
registration?.SetLicenseKey(licenseKey);
```

---

## Key Features

### Multi-Format Encoding Support

The filters pack supports numerous industry-standard formats, including:

- **MP4 container** with H264, HEVC, and AAC codecs
- **MPEG-TS** streams
- **MKV** (Matroska) containers
- **WebM** format with VP8/VP9 video codecs
- Multiple audio formats including **Vorbis**, **MP3**, **FLAC**, and **Opus**

### Hardware Acceleration

Developers can leverage GPU acceleration for improved encoding performance:

- **Intel** QuickSync technology
- **AMD/ATI** hardware acceleration
- **Nvidia** NVENC encoding support

This hardware optimization dramatically improves encoding speeds while reducing CPU load in your applications.

### Flexible Implementation Options

The pack includes:

- Standalone H264/AAC encoders utilizing CPU resources
- Specialized muxer components with integrated video and audio encoders
- Options for both CPU and GPU-based encoding paths

## Technical Capabilities

The filter components integrate seamlessly into DirectShow application pipelines, providing developers with:

- High-quality video encoding at various bitrates and resolutions
- Efficient audio compression with configurable quality settings
- Advanced container format support with customizable parameters
- DirectShow filter graph compatibility for straightforward implementation

For detailed specifications and a comprehensive list of all supported video/audio encoders and output formats, please visit the [product page](https://www.visioforge.com/encoding-filters-pack).

## Version History

### 2026.12 Release

- Removed the SSF muxer filter (`VisioForge_SSF_Muxer.ax`, Microsoft IIS Smooth Streaming output); Microsoft no longer maintains IIS Media Services
- Removed the legacy AAC encoder v9 filter (`VisioForge_AAC_Encoder.ax`); the pack now ships the AAC encoder v10

### 11.4 Release

- Updated filter components to match current .NET SDK implementations
- Enhanced AMD AMF H264/H265 encoders with latest optimizations
- Improved Intel QuickSync H265 encoders for better performance
- Refreshed sample applications with new coding examples

### 11.0 Release

- Synchronized filters with current .NET SDK versions
- Upgraded Nvidia NVENC H264/H265 encoders for better quality
- Introduced new SSF muxer filter component

### 10.0 Release

- Updated all filters to align with .NET SDK implementations
- Enhanced Media Foundation encoders (H264, H265, AAC)
- Added dedicated NVENC video encoder filter as CUDA encoder replacement

### 9.0 Release

- Optimized MP4 container with H264/AAC output
- Expanded WebM format support with VP9 encoding capabilities
- Improved H265 encoder filter performance
- Enhanced Intel QuickSync H264 encoders

### 8.6 Release

- Implemented RTSP sink filter for streaming applications
- Added RTMP sink filter in BETA status
- Upgraded AAC encoder filter with quality improvements

### 8.5 Initial Release

- First public release including filters from .NET SDKs
- Core components: AAC encoder, H264 encoders (CPU/GPU)
- Additional encoders: H265 (CPU/GPU), VP8, Vorbis
- Container support: MP4 muxer, WebM muxer
- Streaming capabilities: RTSP source, RTMP source

---

## Resources

- [Product Page](https://www.visioforge.com/encoding-filters-pack) - Purchase, licensing, and product information
- [Code Examples](https://github.com/visioforge/directshow-samples/tree/main/Encoding%20Filters%20Pack) - Sample applications and implementation examples

---

## See Also

- [Codecs Reference](codecs-reference.md) - Complete video and audio codec documentation
- [Muxers Reference](muxers-reference.md) - Container format specifications
- [NVENC Interface](interfaces/nvenc.md) - NVIDIA hardware encoder API
- [Code Examples](examples.md) - Practical encoding examples
