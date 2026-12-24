---
title: TVFVideoEdit Changelog - Delphi Video Editing SDK Updates
description: TVFVideoEdit version history from 2.1 to 10.0 with features, bug fixes, FFMPEG integration, Windows 8 support, and video effects updates.
tags:
  - All-in-One Media Framework
  - Delphi
  - ActiveX
  - Windows
  - VCL
  - Streaming
  - Editing
primary_api_classes:
  - TVFVideoEdit

---

# TVFVideoEdit Library: Complete Version History

## Release 2026.12.24 - Filters from the same release

- **Filters from the same release**: the FFMPEG Source, FFMPEG Encoder, VLC Source, H264 Encoder v10, MP4 Muxer v10, MF Mux, RTSP Sink and Video Encryptor filters must come from this release. With an older copy, the component shows the trial mark or a trial message even with a license. Update the redist installers together with the library.

## Release 2026.12.2 - FFMPEG Source Replaces LAV Filters

- **An output filter that cannot be created stops the conversion**: when a filter the selected format needs — such as the MP4 muxer or H.264 encoder, the Encryptor, the AVI, DV or WebM muxer, or the File Writer — cannot be created, `Start` reports that filter's own error through `OnError` and stops at once, firing `OnStop` as with its other start errors. Before, the conversion continued and failed later with «Unable to connect …», or produced no file. An audio encoder that cannot be created is optional in the AVI and MKV, MP4, DV and custom outputs: its error goes through `OnError` and the conversion continues without audio, as before.
- **LAV Filters removed**: the setups no longer install or register LAV Filters, and `IP_Auto_LAV` is removed: code that sets it no longer compiles. Use `IP_Auto_FFMPEG`, which plays through the VisioForge FFMPEG Source.
- **FFMPEG IP cameras in 32-bit and 64-bit applications**: the FFMPEG IP camera types play through the current VisioForge FFMPEG Source; the old FFMPEG engine is removed.
- **FFMPEG redist for both architectures**: `redist_video_edit_ffmpeg` installs the FFMPEG Source with its video and audio decoders and the FFMPEG encoder for 32-bit and 64-bit applications; it covered 32-bit applications only before.
- **`Format_FFMPEG` on the FFMPEG encoder, 32-bit and 64-bit**: `Format_FFMPEG` no longer uses the old FFMPEG Wrapper (FFmpeg 2.x, 32-bit only); every `FFMPEG_OutputFormat` writes through the current FFMPEG encoder. `FFMPEGOutputFormat_FLV` now carries H.264 and AAC; the MPEG-1, VCD, MPEG-2, MPEG-2 TS, SVCD and DVD formats write MPEG-1 or MPEG-2 video with MP2 audio, and VCD, SVCD and DVD take their standard size, bit rates, video buffer and GOP for the `FFMPEG_*` values left at 0; the other formats encode at 2 Mbps when `FFMPEG_VideoBitrate` is 0. `FFMPEG_AspectRatioW` and `FFMPEG_AspectRatioH` apply at any output size. With MP2 audio, an `FFMPEG_AudioBitrate` outside the MPEG audio table is reported through `OnError` and the start is refused. `FFMPEG_TVSystem` picks 576 (PAL) or 480 (NTSC, Film) lines; the frame rate stays the source's, and MPEG-1 and VCD need a standard one (23.976 to 60 fps). `FFMPEG_VideoMinBitrate`, `FFMPEG_VideoMaxBitrate` and `FFMPEG_VideoBufferSize` are in bits (per second). The Wrapper, `VFFFMPEG.dll` and the FFmpeg 2.x DLLs are no longer installed; `Redist\FFMPEG` keeps only the license text. With MP2 audio, a sample rate or channel count MP2 cannot take is reported through `OnError` and the encoder picks one.
- **XP H.264 encoder no longer installed**: the SDK setups no longer install `VisioForge_H264_Encoder_XP.ax`, `VisioForge_H264_Encoder_XP_x64.ax` or the Intel Media SDK XP runtime `libmfxxp32.dll` / `libmfxxp64.dll`.
- **MP4 with several audio tracks**: every audio track from 2 to 8 is now written; before, the second track's slot stayed empty or the start failed, and the last track was dropped.
- **MP4 AAC bit rate applied**: `MP4_Audio_AAC_Bitrate` had no effect since Windows 8 and the AAC encoder used its default; the value set now reaches the encoder (0 keeps the default), so check it if your code sets one. The encoder takes 12, 16, 20, 24, 32, 40, 48, 56, 64, 72, 80, 88, 96, 104, 112, 120, 128, 140, 160, 192 or 224 kbps; another value is reported through `OnError` and 224 kbps is used. At low sample rates the encoder caps the rate at 6 bits per sample per channel (for example 192 kbps for 16 kHz stereo), with no `OnError`.
- **MP4 output below Windows 8**: `Format_MP4` used legacy MP4 filters there that no setup installs, so the start failed; it now always uses the current H.264 and AAC encoders and MP4 muxer.
- **Start errors end the conversion**: an error found before the conversion runs (no input files, an output file that cannot be created, a refused MP2 bit rate, the license check) now fires `OnStop` and leaves the component free, so the next `Start` begins at once; before, the component stayed busy and `OnStop` never came. When the error is found inside `Start`, `OnStop` fires before `Start` returns: an `OnStop` handler must not call `Start` directly.
- **Stability**: fixed a crash with heap corruption while the graph was built.

- **A failed resume ends the conversion**: when `Run` failed in `Position_Set` or in `Resume`, the failure was only reported through `OnError`, so the conversion went on with the graph paused and `OnStop` never came. Such a failure now stops the conversion the same way as `Stop` does: the conversion ends, `OnStop` fires and the next `Start` begins at once.

- **Heap corruption in an application that creates no threads of its own**: the conversion worker and the filter callbacks allocate on the same memory manager as the main thread, but an application that creates no `TThread` of its own left that memory manager unprotected — it could crash with random access violations or end up with a broken graph during a conversion. The conversion and the filter callbacks are now safe in such an application, and a conversion no longer leaks a thread handle per `Start`.
- **`Stop` and a form close during a conversion**: with a conversion running, a `Stop` or a form close could free the graph under the conversion thread — the application could crash. The teardown now waits until that thread finishes, so a `Stop` issued right after `Start` waits for the conversion that is already running; a `Stop` or a `Start` issued from an `OnStart`, `OnStop`, `OnProgress`, `OnMotion` or video frame event handler is carried out once the conversion is not blocked in that handler.

## Version 10.0

### Core Improvements

- **Enhanced Media Compatibility**: Added dedicated MP3 splitter component to resolve playback issues with problematic MP3 files that fail with the default splitter
- **Audio Processing Enhancements**: Significantly improved information extraction and metadata reading for Speex audio files
- **Performance Optimization**: Fixed critical memory leak in FFMPEG source implementation for better resource management
- **Expanded Format Support**: YUV2RGB filter now fully supports HDYC format for professional video workflows

## Version 8.7 - Engine Updates

### Technical Enhancements

- **VLC Integration**: Updated VLC engine to latest stable release (libVLC 2.2.1.0) for improved codec support
- **Decoding Capabilities**: Implemented latest FFMPEG engine version with expanded format compatibility

## Version 8.6 - Stability Improvements

### Bug Fixes & Additions

- **Memory Management**: Resolved critical memory leak affecting long-running applications
- **File Handling**: Fixed issues with incorrectly closed input and output files that caused resource locking
- **WebM Support**: Added new high-performance WebM filters based on the official WebM project specifications

## Version 8.4 - Platform Expansion

### Development Environment Support

- **Modern Delphi**: Added full Delphi XE8 integration and compatibility
- **Architecture Expansion**: Introduced both Delphi and ActiveX 64-bit (x64) implementations

## Version 8.3.1 - Compatibility Update

### Development Tools

- **IDE Support**: Added complete Delphi XE7 compatibility and integration

## Version 8.3 - Performance Release

### Core Improvements

- **Decoder Update**: Substantially improved FFMPEG decoder implementation
- **Stability**: Fixed multiple bugs affecting reliability and performance

## Version 8.0 - Major Engine Upgrade

### Key Features

- **Playback Architecture**: Implemented VLC engine for enhanced video/audio file playback capabilities
- **Reliability**: Resolved several critical bugs affecting performance

## Version 7.15 - Security Features

### Media Protection

- **Content Security**: Added encrypted video file playback functionality
- **Stability**: Implemented minor bug fixes for improved reliability

## Version 7.2 - Effects & Performance

### Visual Enhancements

- **FFMPEG Implementation**: Updated FFMPEG decoder for better format support
- **Video Effects**: Added professional pan/zoom video effect capabilities
- **Reliability**: Fixed minor bugs for improved stability

## Version 7.0 - Windows 8 & FFMPEG

### Platform Support

- **Operating System**: Added full Windows 8 RTM support
- **Media Handling**: Integrated comprehensive FFMPEG decoding capabilities
- **Visual Effects**: Substantially improved video effects processing quality

## Version 6.0 - Windows 8 Preview

### Platform Expansion

- **Early Adoption**: Added Windows 8 Developer Preview compatibility
- **Visual Processing**: Enhanced quality and performance of video effects

## Version 3.4 - Maintenance Release

### Stability Improvements

- **Bug Fixes**: Resolved multiple issues affecting reliability

## Version 3.3 - Delphi XE2 Support

### Developer Tools

- **IDE Compatibility**: Added full Delphi XE2 support and integration
- **Stability**: Implemented various bug fixes for improved reliability

## Version 3.2 - Effects & Demos

### Enhanced Capabilities

- **Visual Effects**: Significantly improved video effects processing
- **Developer Resources**: Added additional demo applications for easier implementation

## Version 3.1 - Effects Upgrade

### Visual Processing

- **Effects Engine**: Enhanced video effects processing capabilities
- **Stability**: Fixed multiple bugs for improved reliability

## Version 3.0 - Feature Expansion

### Major Enhancements

- **Effects System**: Substantially improved effects filter functionality
- **Streaming**: Added MMS / WMV stream playback support
- **Video Analysis**: Implemented motion detection capabilities
- **Compositing**: Added professional chroma-key functionality
- **Core Performance**: Significantly improved underlying engine

## Version 2.2 - Effects Update

### Visual Processing

- **Effects Quality**: Enhanced effects filter implementation for better visual results

## Version 2.1 - Initial Effects

### First Implementations

- **Visual Processing**: Introduced initial effects filter capabilities
