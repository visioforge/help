---
title: FFmpeg Source DirectShow Filter Interface API Reference
description: IFFmpegSourceSettings interface with hardware acceleration, buffering modes, custom FFmpeg options, and callbacks for DirectShow.
tags:
  - DirectShow
  - C++
  - Windows
  - Streaming
  - Decoding
  - RTSP
  - C#
primary_api_classes:
  - IFFmpegSourceSettings
  - IFileSourceFilter
  - IFFMPEGSourceSettings

---

# IFFMPEGSourceSettings Interface Reference

## Overview

The `IFFMPEGSourceSettings` interface provides advanced configuration options for the FFMPEG Source DirectShow filter. This interface enables developers to control hardware acceleration, buffering behavior, custom FFmpeg options, and various callbacks for media playback.

> The .NET / C++ / Delphi headers spell this interface `IFFMPEGSourceSettings` (all uppercase `FFMPEG`). The legacy header file paths `IFFmpegSourceSettings.h` / `.cs` keep the historical mixed-case filename — but the symbol exposed by all three languages is the all-caps form. The two are equivalent identifiers in C#; this page uses the all-caps form consistently with examples.md / index.md.

## Interface Definition

- **Interface Name**: `IFFMPEGSourceSettings`
- **Filter CLSID it queries through**: `{C5255DE3-50A7-4714-B763-D99E96E4CD52}` (the FFMPEG Source filter — the interface IID is `{1974D893-83E4-4F89-9908-795C524CC17E}`).
- **Inherits From**: `IUnknown`

### Interface Definition Files

Complete interface definitions are available on GitHub:

- **C# (.NET)**: [IFFmpegSourceSettings.cs](https://github.com/visioforge/directshow-samples/blob/main/Interfaces/dotnet/IFFmpegSourceSettings.cs)
- **C++ Header**: [IFFmpegSourceSettings.h](https://github.com/visioforge/directshow-samples/blob/main/Interfaces/cpp/FFMPEG%20Source/IFFmpegSourceSettings.h)
- **Delphi**: [VCFiltersAPI.pas](https://github.com/visioforge/directshow-samples/blob/main/Interfaces/delphi/VCFiltersAPI.pas) (search for `IFFMPEGSourceSettings`)

All interface definitions include:

- Complete method signatures with proper marshalling attributes
- Callback delegate definitions
- Enumeration types (buffering modes, media types)
- Usage documentation and examples

## Methods Reference

### Hardware Acceleration

#### GetHWAccelerationEnabled

Retrieves the current hardware acceleration state.

**Syntax (C++)**:

```cpp
BOOL GetHWAccelerationEnabled();
```

**Syntax (C#)**:

```csharp
[PreserveSig]
bool GetHWAccelerationEnabled();
```

**Returns**: `TRUE` if hardware acceleration is enabled, `FALSE` otherwise.

**Default**: `TRUE`

---
#### SetHWAccelerationEnabled
Enables or disables hardware video decoding acceleration.
**Syntax (C++)**:
```cpp
HRESULT SetHWAccelerationEnabled(BOOL enabled);
```
**Syntax (C#)**:
```csharp
[PreserveSig]
int SetHWAccelerationEnabled([MarshalAs(UnmanagedType.Bool)] bool enabled);
```
**Parameters**:
- `enabled`: Set to `TRUE` to enable hardware acceleration, `FALSE` to disable.
**Returns**: `S_OK` (0) on success, error code otherwise.
**Usage Notes**:
- Must be called **before** connecting downstream video filters
- When enabled, the filter attempts to use hardware decoding (DXVA, NVDEC, QuickSync, etc.)
- Falls back to software decoding if hardware acceleration is unavailable
- An unlicensed (trial) filter always decodes in software: activate the license before connecting the filter
- Hardware acceleration significantly improves performance for H.264, H.265, VP9, and AV1 codecs
**Example (C++)**:
```cpp
IFFmpegSourceSettings* pSettings = nullptr;
pFilter->QueryInterface(IID_IFFmpegSourceSettings, (void**)&pSettings);
// Enable hardware acceleration
pSettings->SetHWAccelerationEnabled(TRUE);
pSettings->Release();
```
**Example (C#)**:
```csharp
var settings = filter as IFFmpegSourceSettings;
if (settings != null)
{
    // Enable hardware acceleration
    settings.SetHWAccelerationEnabled(true);
}
```
---

### Load Timeout Configuration

#### GetLoadTimeOut

Retrieves the current source loading timeout value.

**Syntax (C++)**:

```cpp
DWORD GetLoadTimeOut();
```

**Syntax (C#)**:

```csharp
[PreserveSig]
uint GetLoadTimeOut();
```

**Returns**: Timeout value in milliseconds.

**Default**: `15000` (15 seconds)

---
#### SetLoadTimeOut
Sets the timeout duration for source loading operations.
**Syntax (C++)**:
```cpp
HRESULT SetLoadTimeOut(DWORD milliseconds);
```
**Syntax (C#)**:
```csharp
[PreserveSig]
int SetLoadTimeOut(uint milliseconds);
```
**Parameters**:
- `milliseconds`: Timeout duration in milliseconds.
**Returns**: `S_OK` (0) on success.
**Usage Notes**:
- Must be called **before** loading the source file/URL
- Particularly important for network streams that may have slow connection times
- Set higher values for slow network connections or large files
- Set lower values to fail fast on unreachable sources
- For `rtsp://` URLs it also bounds the stream: the connection and each network read wait at most half of it, so a camera that stops sending ends the stream after about this long. `SetCustomOption("timeout", ...)` overrides the per-read wait (microseconds); `"0"` waits forever
**Example (C++)**:
```cpp
// Set 30-second timeout for network streams
pSettings->SetLoadTimeOut(30000);
// Load RTSP stream
IFileSourceFilter* pFileSource = nullptr;
pFilter->QueryInterface(IID_IFileSourceFilter, (void**)&pFileSource);
pFileSource->Load(L"rtsp://example.com/stream", nullptr);
```
---

### Buffering Configuration

#### GetBufferingMode

Retrieves the current buffering mode.

**Syntax (C++)**:

```cpp
FFMPEG_SOURCE_BUFFERING_MODE GetBufferingMode();
```

**Syntax (C#)**:

```csharp
[PreserveSig]
FFMPEG_SOURCE_BUFFERING_MODE GetBufferingMode();
```

**Returns**: Current buffering mode (see enumeration below).

**Default**: `FFMPEG_SOURCE_BUFFERING_MODE_AUTO`

---
#### SetBufferingMode
Sets the buffering mode for live sources.
**Syntax (C++)**:
```cpp
HRESULT SetBufferingMode(FFMPEG_SOURCE_BUFFERING_MODE mode);
```
**Syntax (C#)**:
```csharp
[PreserveSig]
int SetBufferingMode(FFMPEG_SOURCE_BUFFERING_MODE mode);
```
**Parameters**:
- `mode`: Buffering mode to use.
**Returns**: `S_OK` (0) on success.
**Usage Notes**:
- Must be called **before** loading the source
- Affects latency and stability for live streams
**Buffering Modes**:
| Mode | Value | Description | Use Case |
|------|-------|-------------|----------|
| `FFMPEG_SOURCE_BUFFERING_MODE_AUTO` | 0 | Automatically detect if buffering is needed | Default - recommended for most scenarios |
| `FFMPEG_SOURCE_BUFFERING_MODE_ON` | 1 | Force buffering enabled | Use for unstable network streams |
| `FFMPEG_SOURCE_BUFFERING_MODE_OFF` | 2 | Force buffering disabled | Use for low-latency live streams |
**Example (C++)**:
```cpp
// Disable buffering for low-latency RTSP stream
pSettings->SetBufferingMode(FFMPEG_SOURCE_BUFFERING_MODE_OFF);
pSettings->SetLoadTimeOut(5000); // 5-second timeout
```
**Example (C#)**:
```csharp
// Enable buffering for unstable network
settings.SetBufferingMode(FFMPEG_SOURCE_BUFFERING_MODE.ON);
```
---

### Custom FFmpeg Options

#### SetCustomOption

Sets a custom FFmpeg option for the demuxer or decoder.

**Syntax (C++)**:

```cpp
HRESULT SetCustomOption(LPSTR name, LPSTR value);
```

**Syntax (C#)**:

```csharp
[PreserveSig]
int SetCustomOption([MarshalAs(UnmanagedType.LPStr)] string name,
                     [MarshalAs(UnmanagedType.LPStr)] string value);
```

**Parameters**:

- `name`: Option name (ASCII string).
- `value`: Option value (ASCII string).

**Returns**: `S_OK` (0) on success.

**Usage Notes**:

- Must be called **before** loading the source
- Takes FFmpeg format, demuxer and protocol options (AVFormatContext, the demuxer's and the protocol's own), by their exact, case-sensitive names; decoder (AVCodecContext) options such as `threads` or `flags` are not among them
- Options are passed directly to FFmpeg libraries
- **An option the opened input does not take fails `Load`** with `0x80040A07` (`FFMPEG_SOURCE_E_OPTION`); the COM error info (`GetErrorInfo`) names each such option. An option for another protocol counts too: `rtsp_transport` fails an `http://` source. Until the December 2026 release such options were ignored silently
- A name that differs only in case from another option set, or from one the filter sets itself (`timeout` on an `rtsp://` source), fails `Load` the same way, before anything is opened; the error info names both spellings

**Common Options**:

| Option | Value | Description |
|--------|-------|-------------|
| `rtsp_transport` | `tcp` or `udp` | Force RTSP transport protocol |
| `timeout` | Microseconds | Network timeout for protocols |
| `buffer_size` | Bytes | Socket buffer size (RTSP, UDP) |
| `analyzeduration` | Microseconds | Duration to analyze stream |
| `probesize` | Bytes | Size of data to probe |
| `fflags` | `nobuffer` | Disable buffering |

**Example (C++)**:

```cpp
// Configure RTSP to use TCP transport
pSettings->SetCustomOption("rtsp_transport", "tcp");

// Set network timeout to 5 seconds
pSettings->SetCustomOption("timeout", "5000000"); // 5 seconds in microseconds

// Increase probe size for better format detection
pSettings->SetCustomOption("probesize", "10000000"); // 10MB
```

**Example (C#)**:

```csharp
// Low-latency configuration
settings.SetCustomOption("fflags", "nobuffer");
settings.SetCustomOption("probesize", "32");
```

---
#### ClearCustomOptions
Clears all previously set custom options.
**Syntax (C++)**:
```cpp
HRESULT ClearCustomOptions();
```
**Syntax (C#)**:
```csharp
[PreserveSig]
int ClearCustomOptions();
```
**Returns**: `S_OK` (0) on success.
**Usage Notes**:
- Must be called **before** loading the source
- Resets all custom options to FFmpeg defaults
**Example (C++)**:
```cpp
pSettings->ClearCustomOptions();
```
---

### Callback Configuration

#### SetDataCallback

Sets a callback function to receive decoded video/audio data.

**Syntax (C++)**:

```cpp
HRESULT SetDataCallback(FFMPEGDataCallbackDelegate callback);
```

**Syntax (C#)**:

```csharp
[PreserveSig]
int SetDataCallback([MarshalAs(UnmanagedType.FunctionPtr)] FFMPEGDataCallbackDelegate callback);
```

**Parameters**:

- `callback`: Pointer to callback function.

**Returns**: `S_OK` (0) on success.

**Callback Signature (C++)**:

```cpp
typedef HRESULT(_stdcall* FFMPEGDataCallbackDelegate) (
    BYTE* buffer,        // Pointer to data buffer
    int bufferLen,       // Buffer length in bytes
    int dataType,        // 0 = video, 1 = audio
    LONGLONG startTime,  // Start timestamp (100-nanosecond units)
    LONGLONG stopTime    // Stop timestamp (100-nanosecond units)
);
```

**Usage Notes**:

- Callback is invoked for each decoded frame/audio sample
- Called from filter's streaming thread - keep processing minimal
- Buffer data is valid only during callback execution
- Return `S_OK` from callback to continue processing

**Example (C++)**:

```cpp
HRESULT __stdcall DataCallback(BYTE* buffer, int bufferLen, int dataType,
                                LONGLONG startTime, LONGLONG stopTime)
{
    if (dataType == 0) // Video
    {
        // Process video frame
        ProcessVideoFrame(buffer, bufferLen, startTime);
    }
    else // Audio
    {
        // Process audio data
        ProcessAudioData(buffer, bufferLen);
    }
    return S_OK;
}

// Set callback
pSettings->SetDataCallback(&DataCallback);
```

---
#### SetTimestampCallback
Sets a callback function to receive timestamp information.
**Syntax (C++)**:
```cpp
HRESULT SetTimestampCallback(FFMPEGTimestampCallbackDelegate callback);
```
**Syntax (C#)**:
```csharp
[PreserveSig]
int SetTimestampCallback([MarshalAs(UnmanagedType.FunctionPtr)] FFMPEGTimestampCallbackDelegate callback);
```
**Parameters**:
- `callback`: Pointer to callback function.
**Returns**: `S_OK` (0) on success.
**Callback Signature (C++)**:
```cpp
typedef HRESULT(_stdcall* FFMPEGTimestampCallbackDelegate) (
    int mediaType,              // 0 = video, 1 = audio
    __int64 demuxerStartTime,   // Demuxer start time
    __int64 streamStartTime,    // Stream start time
    __int64 timestamp           // Current timestamp
);
```
**Usage Notes**:
- Useful for timestamp analysis and synchronization debugging
- Called for each decoded frame/sample
---

### Audio Control

#### SetAudioEnabled

Enables or disables audio stream processing.

**Syntax (C++)**:

```cpp
HRESULT SetAudioEnabled(BOOL enabled);
```

**Syntax (C#)**:

```csharp
[PreserveSig]
int SetAudioEnabled([MarshalAs(UnmanagedType.Bool)] bool enabled);
```

**Parameters**:

- `enabled`: Set to `TRUE` to enable audio, `FALSE` to disable.

**Returns**: `S_OK` (0) on success.

**Usage Notes**:

- Must be called **before** loading the source
- When disabled, audio streams are not decoded (saves CPU/memory)
- Useful for video-only applications

**Example (C++)**:

```cpp
// Disable audio for video-only processing
pSettings->SetAudioEnabled(FALSE);
```

## IFFmpegSourceSettings3: Splitter Mode

`IFFmpegSourceSettings3` (IID `{7AF7B95C-681A-46B1-82CB-39D2FFA240F9}`) turns the filter into a splitter: its video and audio pins carry the compressed streams instead of decoded frames, for the VisioForge FFMPEG Video Decoder and FFMPEG Audio Decoder. A file then plays without a third-party splitter, also in Windows ARM64 applications.

```cpp
MIDL_INTERFACE("7AF7B95C-681A-46B1-82CB-39D2FFA240F9")
IFFmpegSourceSettings3 : IUnknown
{
    STDMETHOD(SetSplitterMode)(BOOL enabled) = 0;
    STDMETHOD_(BOOL, GetSplitterMode)() = 0;
};

// In one .cpp, #include <initguid.h> first: elsewhere DEFINE_GUID only declares the GUID.
// {934BBFAE-DE28-46C9-A2EC-85C84A1992BA}
DEFINE_GUID(CLSID_FFmpegVideoDecoderFilter,
    0x934bbfae, 0xde28, 0x46c9, 0xa2, 0xec, 0x85, 0xc8, 0x4a, 0x19, 0x92, 0xba);

// {628842F2-F2E5-4D3F-8FA8-88C8B7C3CBAE}
DEFINE_GUID(CLSID_FFmpegAudioDecoderFilter,
    0x628842f2, 0xf2e5, 0x4d3f, 0x8f, 0xa8, 0x88, 0xc8, 0xb7, 0xc3, 0xcb, 0xae);

// A pin for every audio stream: a COM class for CoCreateInstance, not a registered filter.
// {5DC3E475-0B71-42AF-A49E-CFDE05F1278A}
DEFINE_GUID(CLSID_FFmpegSourceAllAudio,
    0x5dc3e475, 0x0b71, 0x42af, 0xa4, 0x9e, 0xcf, 0xde, 0x05, 0xf1, 0x27, 0x8a);

// 0x80040A06
#define FFMPEG_SOURCE_E_SPLITTER_TRIAL MAKE_HRESULT(SEVERITY_ERROR, FACILITY_ITF, 0x0A06)
```

The definition files linked above do not contain these declarations yet; copy them from this page.

- `SetSplitterMode(TRUE)` takes effect at the next `Load`. The filter must be stopped, otherwise it returns `VFW_E_NOT_STOPPED`. The default is `FALSE`: the filter decodes.
- `GetSplitterMode` returns the setting for the next `Load`, not the mode of the pins already created.
- A stream that cannot be described as a DirectShow media type (its codec has none, its picture size, frame rate, sample rate or channels are unknown, or a property such as its LPCM bit depth is not supported) gets no pin. When no video or audio stream gets a pin, `Load` returns `VFW_E_UNSUPPORTED_STREAM`. With `CLSID_FFmpegSourceAllAudio`, an audio stream without a media type fails `Load`.
- A file or URL with no duration (a live source) is refused: `Load` returns `VFW_E_UNSUPPORTED_STREAM`.
- The packet pins carry the file's default video and audio streams (with `CLSID_FFmpegSourceAllAudio`, every audio stream). A file with subtitles also gets the usual decoded `Subtitle` pin. Switching streams is not available: `IAMStreamSelect::Enable` returns `E_NOTIMPL` in splitter mode.
- H.264 from containers that store `avcC` (MP4, MOV, Matroska, FLV) is `AVC1` in an `MPEG2VIDEOINFO`, as LAV Splitter types it: length-prefixed NAL units, the NAL length size in `dwFlags` and the parameter sets in the sequence header. HEVC from containers that store `hvcC` keeps its length-prefixed NAL units and that extradata in a `VIDEOINFOHEADER2`, which other decoders may not accept. Use the VisioForge FFMPEG decoders.
- The VisioForge FFMPEG decoders are registered with `MERIT_DO_NOT_USE`: `IGraphBuilder::Render` and `Connect` do not add them to the graph. Create them with `CoCreateInstance` and add them with `AddFilter`; then `IGraphBuilder::Connect`, `ConnectDirect` or `IPin::Connect` connect the pins to them.
- Without a license, the pins connect only to the VisioForge FFMPEG decoders and the VisioForge Encryptor v8 and v9. `IPin::Connect` or `IFilterGraph::ConnectDirect` to another filter that accepts the media type fails with `FFMPEG_SOURCE_E_SPLITTER_TRIAL`; `IGraphBuilder::Connect` and `Render` report their own error.

**Example (C++)**:

```cpp
CComQIPtr<IFFmpegSourceSettings3> pSplitter(pFilter);
if (!pSplitter)
    return; // an older FFMPEG Source without splitter mode
if (FAILED(pSplitter->SetSplitterMode(TRUE)))
    return; // VFW_E_NOT_STOPPED: stop the graph first
if (FAILED(pFileSource->Load(L"C:\\Videos\\movie.mp4", nullptr)))
    return; // for example VFW_E_UNSUPPORTED_STREAM: a live source, or no stream with a media type
// Create the decoders with CoCreateInstance(CLSID_FFmpegVideoDecoderFilter, ...) and
// CoCreateInstance(CLSID_FFmpegAudioDecoderFilter, ...), add them to the graph and
// connect the "Video" and "Audio" pins to them.
```

## Related Interfaces

- **IFileSourceFilter** - Standard DirectShow interface for loading files/URLs
- **IAMStreamSelect** - Select between multiple audio/video streams
- **IMediaSeeking** - Seek to specific positions in the media
- **IAMStreamConfig** - Configure video/audio format

## See Also

### Documentation

- [FFMPEG Source Filter Overview](index.md) - Product overview and features
- [Code Examples](examples.md) - Complete working code samples

### Interface Definitions

- [C# Interface (.NET)](https://github.com/visioforge/directshow-samples/blob/main/Interfaces/dotnet/IFFmpegSourceSettings.cs) - Complete .NET interface definition
- [C++ Interface Header](https://github.com/visioforge/directshow-samples/blob/main/Interfaces/cpp/FFMPEG%20Source/IFFmpegSourceSettings.h) - C++ header file
- [Delphi Interface](https://github.com/visioforge/directshow-samples/blob/main/Interfaces/delphi/VCFiltersAPI.pas) - Delphi interface definition

### Working Samples

- [GitHub Samples Repository](https://github.com/visioforge/directshow-samples) - Complete working examples for all platforms

### External Resources

- [FFmpeg Documentation](https://ffmpeg.org/documentation.html) - FFmpeg library documentation
- [DirectShow SDK](https://learn.microsoft.com/en-us/windows/win32/DirectShow/directshow) - Microsoft DirectShow documentation
