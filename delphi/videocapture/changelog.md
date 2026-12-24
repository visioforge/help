---
title: Delphi Video Capture SDK Version Changelog and Notes
description: TVFVideoCapture version history - GPU acceleration, streaming capabilities, format updates from version 4.1 to 11.0 with detailed release notes.
tags:
  - All-in-One Media Framework
  - Delphi
  - ActiveX
  - Windows
  - VCL
  - Capture
  - Streaming
primary_api_classes:
  - TVFVideoCapture
  - TVFMediaPlayer

---

# TVFVideoCapture Version History

## Release 2026.12.24 - Filters from the same release

- **Filters from the same release**: the FFMPEG Source, FFMPEG Encoder, VLC Source, H264 Encoder v10, MP4 Muxer v10, MF Mux, RTSP Sink and Video Encryptor filters must come from this release. With an older copy, the component shows the trial mark or a trial message even with a license. Update the redist installers together with the library.

## Release 2026.12.2 - FFMPEG Source and Encoder Replace LAV Filters

- **An output filter that cannot be created stops the start**: when a filter the selected format needs — such as the MP4 muxer or H.264 encoder, the Encryptor, the AVI, DV or WebM muxer, or the File Writer — cannot be created, `Start` reports that filter's own error through `OnError` and stops at once, leaving the component free as with its other start errors. Before, the start continued and failed later with «Unable to connect …», or produced no file. An audio encoder that cannot be created is optional in the AVI and MKV, MP4, DV and custom outputs: its error goes through `OnError` and the recording continues without audio, as before.
- **LAV Filters removed**: the setups no longer install or register LAV Filters, and `IP_Auto_LAV` is removed. Use `IP_Auto_FFMPEG`, which plays through the VisioForge FFMPEG Source. A form saved with `IP_Camera_Type = IP_Auto_LAV` no longer loads ("Invalid property value"): select `IP_Auto_FFMPEG` in the Object Inspector (or in the .dfm) and save it again. The ActiveX control plays the old value through the FFMPEG Source.
- **FFMPEG IP cameras in 32-bit and 64-bit applications**: the FFMPEG IP camera types play through the current VisioForge FFMPEG Source; the old FFMPEG engine is removed. In the demos the IP camera option is now "Auto (FFMPEG Source)".
- **FFMPEG output on the current encoder**: `Format_FFMPEGX` (32-bit and 64-bit) records with the current FFMPEG encoder, which has no x264: `FFMPEGX_SINK_VIDEO_CODEC_X264` encodes with OpenH264. `FFMPEGX_VideoRateControl` and `FFMPEGX_AudioRateControl` are applied as the selected codec's own options; two-pass, and a mode the codec has no option for (CRF on OpenH264, which has no quality level), are reported through `OnError` and ignored. With AAC, `FFMPEGX_AudioQualityFactor` sets the VBR quality in tenths (1-20 for 0.1-2).
- **FFMPEG redist for both architectures**: `redist_video_capture_ffmpeg` installs the FFMPEG Source with its video and audio decoders and the FFMPEG encoder for 32-bit and 64-bit applications; it covered 32-bit applications only before.
- **`Format_FFMPEG` on the FFMPEG encoder, 32-bit and 64-bit**: `Format_FFMPEG` no longer uses the old FFMPEG Wrapper (FFmpeg 2.x, 32-bit only); every `FFMPEG_OutputFormat` writes through the current FFMPEG encoder. `FFMPEGOutputFormat_FLV` now carries H.264 and AAC; the MPEG-1, VCD, MPEG-2, MPEG-2 TS, SVCD and DVD formats write MPEG-1 or MPEG-2 video with MP2 audio, and VCD, SVCD and DVD take their standard size, bit rates, video buffer and GOP for the `FFMPEG_*` values left at 0; the other formats encode at 2 Mbps when `FFMPEG_VideoBitrate` is 0. `FFMPEG_AspectRatioW` and `FFMPEG_AspectRatioH` apply at any output size. With MP2 audio, an `FFMPEG_AudioBitrate` outside the MPEG audio table is reported through `OnError` and the start is refused. `FFMPEG_TVSystem` picks 576 (PAL) or 480 (NTSC, Film) lines; the frame rate stays the source's, and MPEG-1 and VCD need a standard one (23.976 to 60 fps). `FFMPEG_VideoMinBitrate`, `FFMPEG_VideoMaxBitrate` and `FFMPEG_VideoBufferSize` are in bits (per second). The Wrapper, `VFFFMPEG.dll` and the FFmpeg 2.x DLLs are no longer installed; `Redist\FFMPEG` keeps only the license text.
- **`Format_FFMPEG` and `Format_FFMPEGX` in audio-only capture**: in `Mode_Audio_Capture` these formats raised an access violation on `Start`, because the audio part used an encoder that only the video part created. The start now creates the encoder itself with the same settings and records an audio-only file: MPEG-1, MPEG-2 or FLV for `Format_FFMPEG`, and the `FFMPEGX_*` container for `Format_FFMPEGX`. A stream that cannot be connected to the encoder — the video or the audio one — is reported through `OnError` with the error code, and the start is refused.
- **Audio played while an FFMPEG output records**: with `Format_FFMPEG` or `Format_FFMPEGX` and `Audio_PlayAudio` enabled (the default), the audio was recorded but not played back. The FFMPEG outputs now also connect the audio to the playback device, as the AVI, MKV, MP4, DV and WebM outputs do. `Format_WMV`, `Format_Custom`, `Format_WMA` and `Format_PCM_ACM` had the same gap and are fixed as well.
- **`Format_WMV`, `Format_Custom`, `Format_AVI`, `Format_MKV`, `Format_DV`, `Format_WebM` and `Format_MP4` in audio-only capture**: in `Mode_Audio_Capture` these formats raised an access violation on `Start`, because the audio part used an encoder that only the video part created. These outputs need the video part's encoder and profile settings, so the start now reports through `OnError` that the format needs the video part and is not available in audio-only modes, and stops. `Format_Encrypted` shares the MP4 output and behaves the same.
- **A failed audio connection refuses the start**: with the WMV, custom, WMA, PCM, LAME, AVI, MKV, DV, WebM, MP4 and encrypted outputs, an audio stream that could not be connected to the encoder did not stop the start — `Format_WMV` reported it through `OnError` and recording went on, the others not even that. The failure is now reported through `OnError` with the error code, and the start is refused.
- **`Format_FFMPEGX` size and audio settings**: `FFMPEGX_VideoWidth`, `FFMPEGX_VideoHeight`, `FFMPEGX_AudioSampleRate` and `FFMPEGX_AudioChannels` (1, 2 or 6) were ignored; they now apply when greater than 0, and 0 keeps the source's. With MP2 audio, a sample rate or channel count MP2 cannot take is reported through `OnError` and the encoder picks one; a bit rate outside the MPEG audio table refuses the start. `FFMPEGX_VideoGOPSize` 0, the default, made every frame a key frame (MPEG, NVENC, VP8/VP9) or gave OpenH264 a single one; it now keeps the encoder's GOP of 24 frames, and 1 makes every frame a key frame.
- **XP H.264 encoder no longer installed**: the SDK setups no longer install `VisioForge_H264_Encoder_XP.ax`, `VisioForge_H264_Encoder_XP_x64.ax` or the Intel Media SDK XP runtime `libmfxxp32.dll` / `libmfxxp64.dll`.
- **MP4 AAC bit rate applied**: `MP4_Audio_AAC_Bitrate` had no effect since Windows 8 and the AAC encoder used its default; the value set now reaches the encoder (0 keeps the default), so check it if your code sets one. The encoder takes 12, 16, 20, 24, 32, 40, 48, 56, 64, 72, 80, 88, 96, 104, 112, 120, 128, 140, 160, 192 or 224 kbps; another value is reported through `OnError` and 224 kbps is used. At low sample rates the encoder caps the rate at 6 bits per sample per channel (for example 192 kbps for 16 kHz stereo), with no `OnError`.
- **MP4 output below Windows 8**: `Format_MP4` used legacy MP4 filters there that no setup installs, so the start failed; it now always uses the current H.264 and AAC encoders and MP4 muxer.
- **Stability**: fixed a crash with heap corruption while the graph was built.
- **`OnStop` after a failed threaded start runs on the main thread**: with `RunInIndependentThread` (the default), a `Start` that failed inside the capture thread stopped the capture from that thread, so `OnStop` and the video window cleanup ran off the main thread and an `OnStop` handler that updates VCL controls could fail or freeze. The stop now goes through the main thread once the component's window exists, which is the normal case for a shown form; a start that runs before the window is created keeps the previous behaviour. An exception that escapes the capture thread is reported through `OnError` instead of being lost. `Stop` called from the main thread or from your own thread keeps its behaviour; a stop issued on that component's capture thread itself, such as from an `OnStart` or `OnError` handler, now runs on the main thread too.
- **`Stop` and a form close during a threaded start**: with `RunInIndependentThread` (the default), `Start` builds the graph on a second thread, and a `Stop`, a form close or a second `Start` during that time tore the graph down under the running thread — the application could crash. The teardown now waits until that thread finishes, so a `Stop` issued right after `Start` waits for the graph build that was already running; a `Stop` or `Start` issued from an `OnStart` or `OnError` handler the start reaches is carried out when the graph build is over. `OnStart` and `OnError` raised while the graph is built now run on the main thread once the component's window exists, so a handler that updates VCL controls is safe.

- **A failed resume or file name change on the fly ends the capture**: when `Run` failed in `Resume` or in `OutputFilename_ChangeOnTheFly`, the failure was only reported through `OnError`: the component stayed in the working state with a stopped graph, `OnStop` never fired, and a file name change that was not applied — an invalid path, or an output format that does not support a change on the fly — still returned `True`. Such a failure now ends the capture the same way as a failed `Start`: the status becomes free, `OnStop` fires and `OutputFilename_ChangeOnTheFly` returns `False`.

- **Channel scanning with a TV tuner in 64-bit applications**: `OnTVTunerTuneChannels` was called from a `TVFTVChannel` record whose address was truncated to 32 bits, so the handler received garbage values or the application crashed when it scanned channels. The full record address is passed now, and the FM scan and the scan-completion call go through the same window message as the TV scan, so `OnTVTunerTuneChannels` and `OnError` run on the main thread for the whole scan.

- **Heap corruption in an application that creates no threads of its own**: the capture worker, the DV device-event thread and the filter callbacks allocate on the same memory manager as the main thread, but an application that creates no `TThread` of its own left that memory manager unprotected — it could crash with random access violations or end up with a broken graph while capturing. Capturing and the filter callbacks are now safe in such an application, and a DV capture no longer leaks a thread handle per `Start`. A `Stop` issued from a filter event handler is carried out once that handler returns.

## Release 11.00 - Enhanced GPU Encoding & Modern Delphi Support

- **Expanded Framework Compatibility**: Added support for Delphi 10.4 and 11.0 development environments
- **Advanced AMD GPU Acceleration**: Implemented MP4 (H264/AAC) video encoding utilizing AMD graphics processing units
- **Intel GPU Hardware Encoding**: Added MP4 (H264/AAC) video encoding through Intel integrated and discrete GPUs
- **NVIDIA CUDA Acceleration**: Introduced MP4 (H264/AAC) video encoding powered by NVIDIA graphics hardware
- **Container Format Improvements**: Enhanced MKV output with optimized performance and reliability
- **New Output Format**: Added MOV container format support for Apple ecosystem compatibility

## Release 10.0 - Performance Optimizations & Multi-Platform Support

- **MP4 Enhancement**: Thoroughly updated and improved MP4 output capabilities
- **Streaming Improvements**: Updated VLC source filter with enhanced RTMP and HTTPS support
- **Memory Management**: Fixed critical CUDA encoder memory leak for stable long-duration encoding
- **Resource Optimization**: Resolved FFMPEG source memory leak for improved application stability
- **Audio Capture**: Enhanced What You Hear filter for superior system audio recording
- **64-bit Architecture**: Added x64 VLC source for TVFMediaPlayer and TVFVideoCapture (both Delphi and ActiveX)
- **Extended Format Support**: Enhanced YUV2RGB filter with HDYC format support
- **Audio Encoding**: Updated LAME encoder with fix for low bitrate mono audio issues
- **Development Environment**: Added Delphi 10, 10.1 support for modern development workflows

## Release 8.7 - Core Engine Updates

- **VLC Integration**: Updated VLC engine to libVLC 2.2.1.0 for improved streaming capabilities
- **Decoder Enhancement**: Updated FFMPEG engine for better format compatibility and performance

## Release 8.6 - Reliability Improvements & Format Support

- **Resource Management**: Fixed critical memory leak for improved application stability
- **File Handling**: Resolved issues with improperly closed input and output files
- **New Format Support**: Added custom WebM filters based on the WebM project specifications

## Release 8.4 - Architecture Expansion

- **Modern Delphi**: Added Delphi XE8 support for latest development environments
- **64-bit Architecture**: Introduced Delphi and ActiveX x64 versions for performance on modern systems

## Release 8.31 - Development Environment Update

- **Framework Compatibility**: Added Delphi XE7 support for expanded development options

## Release 8.3 - API and Performance Improvements

- **Interface Enhancement**: Updated ActiveX API for improved developer experience
- **Decoder Optimization**: Enhanced FFMPEG decoder for better performance and format support
- **Stability**: Implemented several critical bug fixes and performance improvements

## Release 8.0 - Streaming Capabilities

- **Network Streaming**: Introduced VLC engine for IP video capture capabilities
- **Reliability**: Fixed several bugs for improved stability across all components

## Release 7.15 - Advanced Output Options & Security

- **Network Capture**: Improved IP capture engine for better connection stability and performance
- **Modern Format Support**: Added MP4 with H264/AAC output for industry-standard compatibility
- **Security Feature**: Implemented video encryption for protected content workflows
- **System Integration**: Added Virtual Camera output for software integration scenarios
- **Stability**: Multiple small bug fixes for improved reliability

## Release 7.0 - Capture Engine Improvements

- **Network Performance**: Enhanced IP capture engine with improved throughput and reliability
- **Desktop Capture**: Updated screen capture engine for better performance and quality
- **Output Options**: Enhanced FFMPEG output for expanded format support
- **Visual Effects**: Added Pan/zoom video effect for advanced video manipulation
- **Reliability**: Implemented multiple small bug fixes for improved stability

## Release 6.0 - Multi-Source & Windows 8 Compatibility

- **Advanced Compositing**: Improved Picture-In-Picture with support for any video source including screen capture and IP cameras
- **Streaming Protocol**: Enhanced RTSP sources support for better network video integration
- **Special Capture Mode**: Added layered windows screen capture support for complex UI recording
- **Hardware Support**: Implemented iCube cameras support for specialized imaging applications
- **OS Compatibility**: Added Windows 8 Developer Preview support for forward compatibility
- **Visual Processing**: Enhanced video effects with new options and improved performance
- **Audio Management**: Introduced multiple audio stream support for AVI and WMV outputs

## Release 5.5 - Stability & Feature Enhancements

- **Visual Processing**: Enhanced video effects with improved quality and performance
- **Network Video**: Improved IP cameras support for better connectivity and compatibility
- **Reliability**: Fixed several bugs for improved overall stability

## Release 5.4 - Modern Delphi Support

- **Development Environment**: Added Delphi XE2 support for modern application development
- **Stability**: Implemented several bug fixes for improved reliability

## Release 5.3 - Video Processing Improvements

- **Visual Effects**: Enhanced video effects with additional options and better performance
- **Network Video**: Improved IP cameras support for wider device compatibility
- **Reliability**: Fixed multiple bugs for more stable operation

## Release 5.2 - Frame Processing Enhancements

- **Visual Effects**: Improved video effects and video frame grabber functionality
- **Stability**: Fixed several bugs for enhanced reliability

## Release 5.1 - Network Video & Effects Improvements

- **IP Camera Integration**: Enhanced IP camera support for improved connectivity
- **Visual Processing**: Improved video effect quality and performance
- **Reliability**: Fixed various issues for better stability

## Release 5.0 - Major Format Support Expansion

- **Network Video**: Added RTSP/HTTP IP camera support (MJPEG/MPEG-4/H264 with or without audio)
- **Modern Format**: Implemented WebM output for open web standards compatibility
- **Format Flexibility**: Added MPEG-1/2/4 and FLV output using FFMPEG integration

## Release 4.22 - Screen Capture Improvements

- **Desktop Recording**: Fixed bugs in screen capture filter for improved recording quality

## Release 4.21 - Screen Capture Enhancements

- **Desktop Recording**: Implemented multiple bug fixes and improvements in screen capture filter

## Release 4.2 - Audio Processing Improvement

- **Sound Effects**: Enhanced audio effects filter with improved quality and performance

## Release 4.1 - Modern Delphi Integration

- **Development Environment**: Added Delphi 2010 support for the Delphi edition
- **Stability**: Fixed several bugs for improved reliability
