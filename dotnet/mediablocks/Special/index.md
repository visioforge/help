---
title: Special Media Blocks in C# .NET — Tee, Null, Custom
description: Use Tee splitters, Null renderers, and custom Super MediaBlock for advanced pipeline routing in VisioForge Media Blocks SDK for .NET.
sidebar_label: Special Blocks
tags:
  - Media Blocks SDK
  - .NET
  - Windows
  - macOS
  - Linux
  - Android
  - iOS
  - Streaming
primary_api_classes:
  - MediaBlocksPipeline
  - VideoRendererBlock
  - UniversalSourceBlock
  - UniversalSourceSettings
  - MediaBlockPadMediaType

---

# Special blocks

[Media Blocks SDK .NET](https://www.visioforge.com/media-blocks-sdk-net){ .md-button .md-button--primary target="_blank" }

## Introduction

Special blocks are blocks that do not fit into any other category.

## MPEG-TS Analyzer

The `TSAnalyzerBlock` is a broadcast-grade MPEG-TS monitor: it reports the program line-up (PAT/PMT/PSI), per-PID and total bitrate, PCR timing, scrambling, DVB service information, codec details, and full ETSI TR 101 290 Priority 1/2/3 compliance — from a file or a live UDP/SRT feed, either as a terminal sink or as an inline passthrough.

For the complete reference — modes, settings, the report model, and code samples — see the dedicated [MPEG-TS Stream Analyzer Block](TSAnalyzerBlock.md) page.

### Block info

Name: TSAnalyzerBlock.

| Pin direction | Media type | Pins count |
| --- | :---: | :---: |
| Input | MPEG-TS byte stream | 1 |
| Output | MPEG-TS byte stream (passthrough) | 1 in `InputOutput` mode, 0 in `Input` mode |

### Platforms

Windows, macOS, Linux, iOS, Android.

## Null Renderer

The null renderer block sends the data to null. This block may be required if your block has outputs you do not want to use.

### Block info

Name: NullRendererBlock.

Pin direction | Media type | Pins count
--- | :---: | :---:
Input | Any | 1

### The sample pipeline

The sample pipeline is shown below. It reads a file and sends the video data to the video samples grabber, where you can grab each video frame after decoding. The Null renderer block is used to end the pipeline.

```mermaid
graph LR;
    UniversalSourceBlock-->VideoSampleGrabberBlock;
    VideoSampleGrabberBlock-->NullRendererBlock;
```

### Sample code

```csharp
private void Start()
{
  // create the pipeline
  var pipeline = new MediaBlocksPipeline();

  // create universal source block
  var filename = "test.mp4";
  var fileSource = new UniversalSourceBlock(await UniversalSourceSettings.CreateAsync(filename));

  // create video sample grabber block and add the event handler
  var sampleGrabber = new VideoSampleGrabberBlock();
  sampleGrabber.OnVideoFrameBuffer += sampleGrabber_OnVideoFrameBuffer;

  // create null renderer block (pad media type is required — match the upstream output)
  var nullRenderer = new NullRendererBlock(MediaBlockPadMediaType.Video);

  // connect blocks
  pipeline.Connect(fileSource.VideoOutput, sampleGrabber.Input);        
  pipeline.Connect(sampleGrabber.Output, nullRenderer.Input);   

  // start the pipeline
  await pipeline.StartAsync();
}

private void sampleGrabber_OnVideoFrameBuffer(object sender, VideoFrameXBufferEventArgs e)
{
    // received new video frame
}
```

### Platforms

Windows, macOS, Linux, iOS, Android.

## Tee

The tee block splits the video or audio data stream into multiple streams that completely copy the original stream.

### Block info

Name: TeeBlock.

Pin direction | Media type | Pins count
--- | :---: | :---:
Input | Any | 1
Output | Same as input | 2 or more

### The sample pipeline

```mermaid
graph LR;
    UniversalSourceBlock-->TeeBlock;
    TeeBlock-->VideoRendererBlock;
    TeeBlock-->H264EncoderBlock;
    H264EncoderBlock-->MP4SinkBlock;
```

### Constructor

```csharp
TeeBlock(int numOfOutputs, MediaBlockPadMediaType mediaType, TeeQueueSettings queueSettings = null)
```

Parameters:

- `numOfOutputs` - The initial number of output pads to create (must be at least 1).
- `mediaType` - The type of media this tee will handle (Video, Audio, or Auto).
- `queueSettings` - Optional queue settings for controlling buffering behavior. If null, uses `TeeQueueSettings.Default()` (200 buffers, 2 seconds, no byte limit).

### Queue settings

The `TeeQueueSettings` class (namespace `VisioForge.Core.Types.X.Special`) controls the buffering behavior for each tee output. When no settings are passed, TeeBlock uses `TeeQueueSettings.Default()`: 200 buffers, 2 seconds and no byte limit per queue. The defaults in the table below are those of a new `TeeQueueSettings` instance, which match `TeeQueueSettings.LowLatency()` (1 buffer).

#### TeeQueueSettings properties

| Property | Type | Default | Description |
| --- | :---: | :---: | --- |
| MaxSizeBuffers | uint | 1 | Maximum number of buffers in the queue. Set to 0 to disable. GStreamer default is 200. |
| MaxSizeBytes | uint | 0 | Maximum bytes in queue. Set to 0 to disable. GStreamer default is 10485760 (10 MB). |
| MaxSizeTime | ulong | 0 | Maximum time in nanoseconds. Set to 0 to disable. GStreamer default is 1000000000 (1 second). |
| MinThresholdBuffers | uint | 0 | Minimum buffer count before allowing reading. |
| MinThresholdBytes | uint | 0 | Minimum bytes before allowing reading. |
| MinThresholdTime | ulong | 0 | Minimum time in nanoseconds before allowing reading. |
| Leaky | TeeQueueLeaky | No | Where the queue leaks when full (No, Upstream, or Downstream). |
| FlushOnEos | bool | false | Discard all data when EOS is received. |
| Silent | bool | true | Suppress queue signals for better performance. |

#### TeeQueueLeaky enum

| Value | Description |
| --- | --- |
| No | No leaking - queue will block when full. |
| Upstream | Leak on upstream side (drop incoming buffers when full). |
| Downstream | Leak on downstream side (drop old buffers when full). |

#### Factory methods

- `TeeQueueSettings.LowLatency()` - Creates settings optimized for minimal latency (1 buffer, no byte/time limits).
- `TeeQueueSettings.Default()` - The settings a `TeeBlock` uses when none are passed: 200 buffers, no byte limit, a 2-second time limit.

To match the GStreamer `queue` element's own defaults instead, construct them directly: `new TeeQueueSettings { MaxSizeBuffers = 200, MaxSizeBytes = 10485760, MaxSizeTime = 1000000000 }`.

### Sample code

```csharp
var pipeline = new MediaBlocksPipeline();

var filename = "test.mp4";
var fileSource = new UniversalSourceBlock(await UniversalSourceSettings.CreateAsync(filename));

var videoTee = new TeeBlock(2, MediaBlockPadMediaType.Video);
var h264Encoder = new H264EncoderBlock(new OpenH264EncoderSettings());
var mp4Muxer = new MP4SinkBlock(new MP4SinkSettings(@"output.mp4"));
var videoRenderer = new VideoRendererBlock(pipeline, VideoView1);

pipeline.Connect(fileSource.VideoOutput, videoTee.Input);
pipeline.Connect(videoTee.Outputs[0], videoRenderer.Input);
pipeline.Connect(videoTee.Outputs[1], h264Encoder.Input);
pipeline.Connect(h264Encoder.Output, mp4Muxer.CreateNewInput(MediaBlockPadMediaType.Video));

await pipeline.StartAsync();
```

### Using custom queue settings

```csharp
// Use the GStreamer queue element's defaults (higher latency, more buffering)
var gstreamerSettings = new TeeQueueSettings
{
    MaxSizeBuffers = 200,
    MaxSizeBytes = 10485760, // 10 MB
    MaxSizeTime = 1000000000 // 1 second
};
var videoTee = new TeeBlock(2, MediaBlockPadMediaType.Video, gstreamerSettings);

// Or create custom settings
var customSettings = new TeeQueueSettings
{
    MaxSizeBuffers = 50,
    MaxSizeBytes = 5242880, // 5 MB
    MaxSizeTime = 500000000, // 0.5 seconds
    Leaky = TeeQueueLeaky.Downstream // Drop old buffers when full
};
var audioTee = new TeeBlock(3, MediaBlockPadMediaType.Audio, customSettings);
```

#### Sample applications

- [Simple Capture Demo](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Blocks%20SDK/WPF/CSharp/Simple%20Capture%20Demo)

### Platforms

Windows, macOS, Linux, iOS, Android.

## Super MediaBlock

The Super MediaBlock allows you to combine multiple blocks into a single block.

### Block info

Name: SuperMediaBlock.

Pin direction | Media type | Pins count
--- | :---: | :---:
Input | Any | 1
Output | Any | 1

### The sample pipeline

```mermaid
graph LR;
    VirtualVideoSourceBlock-->SuperMediaBlock;
    SuperMediaBlock-->NullRendererBlock;
```

Inside the SuperMediaBlock:

```mermaid
graph LR;
    FishEyeBlock-->ColorEffectsBlock;
```

Final pipeline:

```mermaid
graph LR;
    VirtualVideoSourceBlock-->FishEyeBlock;
    subgraph SuperMediaBlock
    FishEyeBlock-->ColorEffectsBlock;
    end
    ColorEffectsBlock-->NullRendererBlock;
```

### Sample code

```csharp
var pipeline = new MediaBlocksPipeline();

var videoViewBlock = new VideoRendererBlock(pipeline, VideoView1);

var videoSource = new VirtualVideoSourceBlock(new VirtualVideoSourceSettings());

var colorEffectsBlock = new ColorEffectsBlock(VisioForge.Core.Types.X.VideoEffects.ColorEffectsPreset.Sepia);
var fishEyeBlock = new FishEyeBlock();

var superBlock = new SuperMediaBlock();
superBlock.Blocks.Add(fishEyeBlock);
superBlock.Blocks.Add(colorEffectsBlock);
superBlock.Configure(pipeline);

pipeline.Connect(videoSource.Output, superBlock.Input);
pipeline.Connect(superBlock.Output, videoViewBlock.Input);

await pipeline.StartAsync();
```

### Platforms

Windows, macOS, Linux, iOS, Android.

## Encryptor Block

The Encryptor block encrypts a media stream using AES encryption in real-time. It can be used to protect video, audio, or any other data stream before writing to storage or sending over the network. For a complete walkthrough that encrypts an MP4 with AES-256 and plays it on the fly in WPF, see [Encrypt MP4 Video with AES-256 and Play It in Your WPF App](../../general/guides/encrypt-mp4-video-aes-256-wpf.md).

### Block info

Name: EncryptorBlock.

| Pin direction | Media type | Pins count |
| --- | :---: | :---: |
| Input | Any | 1 |
| Output | Any | 1 |

### The sample pipeline

```mermaid
graph LR;
    BasicFileSourceBlock-->EncryptorBlock;
    EncryptorBlock-->FileSinkBlock;
```

### Constructor

```csharp
EncryptorBlock(EncryptorDecryptorSettings settings)
```

Parameters:

- `settings` - The AES encryption configuration, including key, initialization vector, and cipher type.

### Availability

Call `EncryptorBlock.IsAvailable()` to verify AES encryption support before creating an instance.

### Sample code

```csharp
var pipeline = new MediaBlocksPipeline();

var settings = new EncryptorDecryptorSettings(
    key: "1f9423681beb9a79215820f6bda73d0f",
    iv: "e9aa8e834d8d70b7e0d254ff670dd718");

var fileSource = new BasicFileSourceBlock("input.mp4");
var encryptor = new EncryptorBlock(settings);
var fileSink = new FileSinkBlock("encrypted.bin", false);

pipeline.Connect(fileSource.Output, encryptor.Input);
pipeline.Connect(encryptor.Output, fileSink.Input);

await pipeline.StartAsync();
```

### Platforms

Windows, macOS, Linux.

## Decryptor Block

The Decryptor block decrypts an AES-encrypted media stream in real-time, restoring the original data. The key and IV must match those used during encryption. For a complete encrypted file playback solution, consider using [Decryptor Player Block](#decryptor-player-block) instead.

### Block info

Name: DecryptorBlock.

| Pin direction | Media type | Pins count |
| --- | :---: | :---: |
| Input | Any | 1 |
| Output | Any | 1 |

### The sample pipeline

```mermaid
graph LR;
    BasicFileSourceBlock-->DecryptorBlock;
    DecryptorBlock-->QueueBlock;
    QueueBlock-->DecodeBinBlock;
    DecodeBinBlock-->VideoRendererBlock;
```

### Constructor

```csharp
DecryptorBlock(EncryptorDecryptorSettings settings)
```

Parameters:

- `settings` - The AES decryption configuration. Key and IV must match the encryption settings.

### Sample code

```csharp
var pipeline = new MediaBlocksPipeline();

var settings = new EncryptorDecryptorSettings(
    key: "1f9423681beb9a79215820f6bda73d0f",
    iv: "e9aa8e834d8d70b7e0d254ff670dd718");

var fileSource = new BasicFileSourceBlock("encrypted.bin");
var decryptor = new DecryptorBlock(settings);
var queue = new QueueBlock();
var decodeBin = new DecodeBinBlock();

pipeline.Connect(fileSource.Output, decryptor.Input);
pipeline.Connect(decryptor.Output, queue.Input);
pipeline.Connect(queue.Output, decodeBin.Input);

var videoRenderer = new VideoRendererBlock(pipeline, VideoView1);
pipeline.Connect(decodeBin.VideoOutput, videoRenderer.Input);

await pipeline.StartAsync();
```

### Platforms

Windows, macOS, Linux.

## Decryptor Player Block

The Decryptor Player block is a composite source block that combines file reading, AES decryption, queuing, and decoding into a single easy-to-use block. It has no external input pad — it reads and decrypts the file internally. Connect its output pads directly to renderers or further processing blocks.

Internal pipeline: `BasicFileSourceBlock → DecryptorBlock → QueueBlock → DecodeBinBlock`

### Block info

Name: DecryptorPlayerBlock.

| Pin direction | Media type | Pins count |
| --- | :---: | :---: |
| Output video | Uncompressed video | 1 |
| Output audio | Uncompressed audio | 1 |
| Output subtitle | Subtitle data | 1 (optional) |

### The sample pipeline

```mermaid
graph LR;
    DecryptorPlayerBlock-->VideoRendererBlock;
    DecryptorPlayerBlock-->AudioRendererBlock;
```

### Constructor

```csharp
DecryptorPlayerBlock(MediaBlocksPipeline pipeline, string filename, string key, string iv,
    bool renderVideo = true, bool renderAudio = true, bool renderSubtitle = false)

DecryptorPlayerBlock(MediaBlocksPipeline pipeline, string filename, string key, string iv,
    AESCipher cipher, bool renderVideo = true, bool renderAudio = true, bool renderSubtitle = false)
```

Parameters:

- `pipeline` - The parent pipeline instance.
- `filename` - Path to the AES-encrypted media file.
- `key` - Encryption key as a hexadecimal string (32 chars for AES-128, 64 for AES-256). An invalid key or IV fails the pipeline start with an error naming the expected length.
- `iv` - Initialization vector as a hexadecimal string (always 32 hex characters / 16 bytes).
- `cipher` - The AES cipher the file was encrypted with (second overload). Use `AESCipher.AES_256` for a 64-hex-character key; the first overload is AES-128.
- `renderVideo` - Whether to expose the video output pad. Default: `true`.
- `renderAudio` - Whether to expose the audio output pad. Default: `true`.
- `renderSubtitle` - Whether to expose the subtitle output pad. Default: `false`.

### Output pads

- `VideoOutput` - Decoded video frames (available when `renderVideo` is `true`).
- `AudioOutput` - Decoded audio samples (available when `renderAudio` is `true`).
- `SubtitleOutput` - Decoded subtitle data (available when `renderSubtitle` is `true`).

### Availability

Call `DecryptorPlayerBlock.IsAvailable()` to verify decryption support before creating an instance.

### Sample code

```csharp
var pipeline = new MediaBlocksPipeline();

var decryptorPlayer = new DecryptorPlayerBlock(
    pipeline,
    filename: "encrypted.bin",
    key: "1f9423681beb9a79215820f6bda73d0f",
    iv: "e9aa8e834d8d70b7e0d254ff670dd718");

var videoRenderer = new VideoRendererBlock(pipeline, VideoView1);
var audioRenderer = new AudioRendererBlock();

pipeline.Connect(decryptorPlayer.VideoOutput, videoRenderer.Input);
pipeline.Connect(decryptorPlayer.AudioOutput, audioRenderer.Input);

await pipeline.StartAsync();
```

The constructor without a cipher uses AES-128; to play an AES-256 file, pass `cipher: AESCipher.AES_256` to the overload:

```csharp
var decryptorPlayerAes256 = new DecryptorPlayerBlock(
    pipeline,
    filename: "encrypted.bin",
    key: "0123456789ABCDEF0123456789ABCDEF0123456789ABCDEF0123456789ABCDEF",
    iv: "e9aa8e834d8d70b7e0d254ff670dd718",
    cipher: AESCipher.AES_256);
```

The block decodes with GStreamer's `decodebin3`. Set `UseLegacyDecodeBin = true` before starting the pipeline to use the legacy `decodebin` instead.

### Platforms

Windows, macOS, Linux.

## SRTP Encryptor Block

The SRTP Encryptor block encrypts RTP media streams using SRTP (Secure Real-time Transport Protocol) as defined in RFC 3711. It provides confidentiality, message authentication, and replay protection for real-time media streams such as video conferencing or live broadcasts.

### Block info

Name: SRTPEncryptorBlock.

| Pin direction | Media type | Pins count |
| --- | :---: | :---: |
| Input | RTP | 1 |
| Output | SRTP | 1 |

### The sample pipeline

```mermaid
graph LR;
    RTPSourceBlock-->SRTPEncryptorBlock;
    SRTPEncryptorBlock-->RTPSinkBlock;
```

### Constructor

```csharp
SRTPEncryptorBlock(SRTPSettings settings)
```

Parameters:

- `settings` - SRTP encryption configuration including master key, cipher suite, and authentication method.

### Availability

Call `SRTPEncryptorBlock.IsAvailable()` to verify SRTP support before creating an instance.

### Sample code

```csharp
var settings = new SRTPSettings("000102030405060708090A0B0C0D0E0F101112131415161718191A1B1C1D")
{
    Cipher = SRTPCipher.AES_128_ICM,
    Auth = SRTPAuth.HMAC_SHA1_80
};

var encryptor = new SRTPEncryptorBlock(settings);
```

The encryptor cannot use `SRTPCipher.NULL` with an authentication method: `srtpenc` requires a master key sized by the cipher, and a NULL cipher has no key size. That combination is for the decryptor only, for authentication-only streams sent by other applications; the decryptor needs the sender's master key for such a stream.

### Platforms

Windows, macOS, Linux.

## SRTP Decryptor Block

The SRTP Decryptor block decrypts incoming SRTP-encrypted RTP streams back to plaintext RTP. The settings must match those used by the encryptor. It also verifies message authentication tags and provides replay attack protection.

### Block info

Name: SRTPDecryptorBlock.

| Pin direction | Media type | Pins count |
| --- | :---: | :---: |
| Input | SRTP | 1 |
| Output | RTP | 1 |

### The sample pipeline

```mermaid
graph LR;
    NetworkSourceBlock-->SRTPDecryptorBlock;
    SRTPDecryptorBlock-->RTPDecoderBlock;
```

### Constructor

```csharp
SRTPDecryptorBlock(SRTPSettings settings)
```

Parameters:

- `settings` - SRTP decryption configuration. Must match the encryption settings used on the sender side.

### Availability

Call `SRTPDecryptorBlock.IsAvailable()` to verify SRTP support before creating an instance.

### Sample code

```csharp
var settings = new SRTPSettings("000102030405060708090A0B0C0D0E0F101112131415161718191A1B1C1D");
var decryptor = new SRTPDecryptorBlock(settings);
```

### Platforms

Windows, macOS, Linux.

## SRTPSettings

The `SRTPSettings` class provides configuration for SRTP encryption and decryption operations. (Source: `VisioForge.Core/Types/X/Special/SRTPSettings.cs`)

### Properties

| Property | Type | Default | Description |
| --- | :---: | :---: | --- |
| Key | string | — | Master key as a hex string: the cipher key followed by the 14-byte salt. 30 bytes (60 hex chars) for AES-128-ICM; 46 bytes (92 hex chars) for AES-256-ICM. |
| Cipher | SRTPCipher | AES_128_ICM | Encryption algorithm. |
| Auth | SRTPAuth | HMAC_SHA1_80 | Authentication method. |
| SSRC | uint | 0 | RTP Synchronization Source identifier. Use 0 to match any SSRC. |

### Constructors

- `SRTPSettings()` - Creates settings with AES-128-ICM cipher and HMAC-SHA1-80 authentication.
- `SRTPSettings(string key)` - Creates settings with the specified master key and defaults.

### Platforms

Windows, macOS, Linux.

## SRTPCipher

The `SRTPCipher` enum defines the encryption algorithms available for SRTP. (Source: `VisioForge.Core/Types/X/Special/SRTPSettings.cs`)

### Enum Values

- `NULL` - No encryption. The decryptor accepts it with an authentication method (authentication-only streams from other senders); the encryptor cannot start with this pair, so use `AES_128_ICM` or `AES_256_ICM` to encrypt.
- `AES_128_ICM` - AES-128 in Integer Counter Mode. Most common choice; requires a 16-byte cipher key, so a 30-byte (60 hex chars) master key with the salt.
- `AES_256_ICM` - AES-256 in Integer Counter Mode. Maximum security; requires a 32-byte cipher key, so a 46-byte (92 hex chars) master key with the salt.

### Platforms

Windows, macOS, Linux.

## SRTPAuth

The `SRTPAuth` enum defines the message authentication methods available for SRTP. (Source: `VisioForge.Core/Types/X/Special/SRTPSettings.cs`)

### Enum Values

- `NULL` - No authentication. Not recommended for production use.
- `HMAC_SHA1_80` - HMAC-SHA1 with an 80-bit authentication tag. Recommended for most applications.
- `HMAC_SHA1_32` - HMAC-SHA1 with a 32-bit authentication tag. Lower bandwidth overhead for constrained networks.

### Platforms

Windows, macOS, Linux.

## AESCipher

The `AESCipher` enum defines the types of AES ciphers that can be used. (Source: `VisioForge.Core/Types/X/Special/AESCipher.cs`)

### Enum Values

- `AES_128`: AES 128-bit cipher key using CBC method.
- `AES_256`: AES 256-bit cipher key using CBC method.

### Platforms

Windows, macOS, Linux, iOS, Android.

## EncryptorDecryptorSettings

The `EncryptorDecryptorSettings` class holds settings for encryption and decryption operations. (Source: `VisioForge.Core/Types/X/Special/EncryptorDecryptorSettings.cs`)

### Properties

- `Cipher` (`AESCipher`): Gets or sets the AES cipher type. Defaults to `AES_128`.
- `Key` (`string`): Gets or sets the encryption key.
- `IV` (`string`): Gets or sets the initialization vector (16 bytes as hex).
- `SerializeIV` (`bool`): Gets or sets a value indicating whether to serialize the IV.

### Constructor

- `EncryptorDecryptorSettings(string key, string iv)`: Initializes a new instance with the given key and initialization vector.

### Platforms

Windows, macOS, Linux, iOS, Android.

## CustomMediaBlockPad

The `CustomMediaBlockPad` class defines information for a pad within a `CustomMediaBlock`. (Source: `VisioForge.Core/Types/X/Special/CustomMediaBlockPad.cs`)

### Properties

- `Direction` (`MediaBlockPadDirection`): Gets or sets the pad direction (input/output).
- `MediaType` (`MediaBlockPadMediaType`): Gets or sets the media type of the pad (e.g., Audio, Video).
- `CustomCaps` (`Gst.Caps`): Gets or sets custom GStreamer capabilities for an output pad.

### Constructor

- `CustomMediaBlockPad(MediaBlockPadDirection direction, MediaBlockPadMediaType mediaType)`: Initializes a new instance with the specified direction and media type.

### Platforms

Windows, macOS, Linux, iOS, Android.

## CustomMediaBlockSettings

The `CustomMediaBlockSettings` class provides settings for configuring a custom media block, potentially wrapping GStreamer elements. (Source: `VisioForge.Core/Types/X/Special/CustomMediaBlockSettings.cs`)

### Properties

- `ElementName` (`string`): Gets the name of the GStreamer element or Media Blocks SDK element. A full pipeline description is recognized by whitespace or `!` in the string and needs no brackets, e.g., `"videotestsrc ! videoconvert"`; the `[ ... ]` form still works and only its outer pair is removed.
- `UsePadAddedEvent` (`bool`): Gets or sets a value indicating whether to use the `pad-added` event for dynamically created GStreamer pads.
- `ElementParams` (`Dictionary<string, object>`): Gets the parameters for the element.
- `Pads` (`List<CustomMediaBlockPad>`): Gets the list of `CustomMediaBlockPad` definitions for the block.
- `ListProperties` (`bool`): Gets or sets a value indicating whether to list element properties to the Debug window after creation. Defaults to `false`.

### Constructor

- `CustomMediaBlockSettings(string elementName)`: Initializes a new instance with the specified element name.

### Platforms

Windows, macOS, Linux, iOS, Android.

## InputSelectorSyncMode

The `InputSelectorSyncMode` enum defines how an input-selector (used by `SourceSwitchSettings`) synchronizes buffers when in `sync-streams` mode. (Source: `VisioForge.Core/Types/X/Special/SourceSwitchSettings.cs`)

### Enum Values

- `ActiveSegment` (0): Sync using the current active segment.
- `Clock` (1): Sync using the clock.

### Platforms

Windows, macOS, Linux, iOS, Android.

## SourceSwitchSettings

The `SourceSwitchSettings` class configures a block that can switch between multiple input sources. (Source: `VisioForge.Core/Types/X/Special/SourceSwitchSettings.cs`)

The summary "Represents the currently active sink pad" from the code comment might be slightly misleading or incomplete for the class name `SourceSwitchSettings`. The properties suggest it's for configuring a source switcher.

### Properties

- `PadsCount` (`int`): Gets or sets the number of input pads. Defaults to `2`.
- `DefaultActivePad` (`int`): Gets or sets the initially active sink pad.
- `CacheBuffers` (`bool`): Gets or sets whether the active pad caches buffers to avoid missing frames when reactivated. Defaults to `false`.
- `DropBackwards` (`bool`): Gets or sets whether to drop buffers that go backwards relative to the last output buffer pre-switch. Defaults to `false`.
- `SyncMode` (`InputSelectorSyncMode`): Gets or sets how the input-selector syncs buffers in `sync-streams` mode. Defaults to `InputSelectorSyncMode.ActiveSegment`.
- `SyncStreams` (`bool`): Gets or sets if all inactive streams will be synced to the running time of the active stream or to the current clock. Defaults to `true`.
- `CustomName` (`string`): Gets or sets a custom name for logging purposes. Defaults to `"SourceSwitch"`.

### Constructor

- `SourceSwitchSettings(int padsCount = 2)`: Initializes a new instance, optionally specifying the number of pads.

### Platforms

Windows, macOS, Linux, iOS, Android.

## Queue Block

The Queue block provides buffering between pipeline elements to smooth out processing variations and enable asynchronous data flow.

### Block info

Name: QueueBlock.

| Pin direction | Media type | Pins count |
| --- | :---: | :---: |
| Input | any | 1 |
| Output | any | 1 |

### Sample code

```csharp
var pipeline = new MediaBlocksPipeline();

var fileSource = new UniversalSourceBlock(await UniversalSourceSettings.CreateAsync("test.mp4"));

var queue = new QueueBlock();
pipeline.Connect(fileSource.VideoOutput, queue.Input);

var videoRenderer = new VideoRendererBlock(pipeline, VideoView1);
pipeline.Connect(queue.Output, videoRenderer.Input);

await pipeline.StartAsync();
```

### Platforms

Windows, macOS, Linux, iOS, Android.

## MultiQueue Block

The MultiQueue block provides synchronized buffering for multiple streams, essential for maintaining A/V sync in complex pipelines.

### Block info

Name: MultiQueueBlock.

| Pin direction | Media type | Pins count |
| --- | :---: | :---: |
| Input | any | multiple |
| Output | any | multiple |

### Sample code

```csharp
var pipeline = new MediaBlocksPipeline();

var fileSource = new UniversalSourceBlock(await UniversalSourceSettings.CreateAsync("test.mp4"));

// MultiQueueBlock ctor pre-allocates paired input/output pads (default 2).
var multiqueue = new MultiQueueBlock(inputOutputCount: 2);

pipeline.Connect(fileSource.VideoOutput, multiqueue.Inputs[0]);
pipeline.Connect(fileSource.AudioOutput, multiqueue.Inputs[1]);

// Connect outputs to encoders/renderers
await pipeline.StartAsync();
```

### Platforms

Windows, macOS, Linux, iOS, Android.

## Source Switch

The SourceSwitch block allows dynamic switching between multiple input sources without interrupting the pipeline.

### Block info

Name: SourceSwitchBlock.

| Pin direction | Media type | Pins count |
| --- | :---: | :---: |
| Input | any | multiple |
| Output | any | 1 |

### Sample code

```csharp
var pipeline = new MediaBlocksPipeline();

var source1 = new UniversalSourceBlock(await UniversalSourceSettings.CreateAsync("video1.mp4"));
var source2 = new UniversalSourceBlock(await UniversalSourceSettings.CreateAsync("video2.mp4"));

// SourceSwitchSettings(padsCount) pre-allocates input pads.
var switchSettings = new SourceSwitchSettings(2) { DefaultActivePad = 0 };
var sourceSwitch = new SourceSwitchBlock(switchSettings);

// Wire sources to the pre-allocated input pads
pipeline.Connect(source1.VideoOutput, sourceSwitch.Inputs[0]);
pipeline.Connect(source2.VideoOutput, sourceSwitch.Inputs[1]);

var videoRenderer = new VideoRendererBlock(pipeline, VideoView1);
pipeline.Connect(sourceSwitch.Output, videoRenderer.Input);

await pipeline.StartAsync();

// Switch to second source
sourceSwitch.Switch(1);
```

### Platforms

Windows, macOS, Linux, iOS, Android.

## Universal Decoder

The UniversalDecoder block automatically detects and decodes various compressed audio and video formats.

### Block info

Name: UniversalDecoderBlock.

| Pin direction | Media type | Pins count |
| --- | :---: | :---: |
| Input | compressed media | 1 |
| Output | uncompressed media | multiple |

### Sample code

```csharp
var pipeline = new MediaBlocksPipeline();

var fileSource = new BasicFileSourceBlock("test.mp4");
var demux = new QTDemuxBlock(renderVideo: true, renderAudio: false);
pipeline.Connect(fileSource.Output, demux.Input);

var decoder = new UniversalDecoderBlock(MediaBlockPadMediaType.Video);
pipeline.Connect(demux.VideoOutput, decoder.Input);

var videoRenderer = new VideoRendererBlock(pipeline, VideoView1);
pipeline.Connect(decoder.VideoOutput, videoRenderer.Input);

await pipeline.StartAsync();
```

### Platforms

Windows, macOS, Linux, iOS, Android.

## Universal Demux Decoder

The UniversalDemuxDecoder block combines demuxing and decoding in a single block for simplified pipeline construction.

### Block info

Name: UniversalDemuxDecoderBlock.

| Pin direction | Media type | Pins count |
| --- | :---: | :---: |
| Input | container format | 1 |
| Output video | uncompressed video | 1 |
| Output audio | uncompressed audio | 1 |

### Sample code

```csharp
var pipeline = new MediaBlocksPipeline();

var demuxDecoder = new UniversalDemuxDecoderBlock(
    await UniversalSourceSettings.CreateAsync("test.mp4"));

var videoRenderer = new VideoRendererBlock(pipeline, VideoView1);
pipeline.Connect(demuxDecoder.VideoOutput, videoRenderer.Input);

var audioRenderer = new AudioRendererBlock();
pipeline.Connect(demuxDecoder.AudioOutput, audioRenderer.Input);

await pipeline.StartAsync();
```

### Platforms

Windows, macOS, Linux, iOS, Android.

## Barcode Detector

The BarcodeDetector block detects and decodes various barcode formats (QR codes, Code128, EAN-13, and more) in real-time video streams. Data Matrix is read by the [DataMatrix Decoder](#datamatrix-decoder) block below.

For a complete guide with cross-platform examples, see the [Barcode & QR Code Scanner Guide](../Guides/barcode-qr-reader-guide.md).

### Block info

Name: BarcodeDetectorBlock.

| Pin direction | Media type | Pins count |
| --- | :---: | :---: |
| Input | uncompressed video | 1 |
| Output | uncompressed video | 1 (InputOutput mode) or 0 (InputOnly mode) |

`OnBarcodeDetected` provides `BarcodeDetectorEventArgs` with the barcode type, the value and `Timestamp`, the frame's position in the media, on the same timeline as the pipeline position; `HasTimestamp` is `false` for a frame with no position in the media: one that had no timestamp, or lies outside the played segment.

### Sample code

```csharp
var pipeline = new MediaBlocksPipeline();

var videoSource = new SystemVideoSourceBlock(videoSettings);

var barcodeDetector = new BarcodeDetectorBlock(BarcodeDetectorMode.InputOutput);
barcodeDetector.OnBarcodeDetected += (sender, args) =>
{
    Console.WriteLine($"Barcode detected: {args.BarcodeType} - {args.Value}");
};
pipeline.Connect(videoSource.Output, barcodeDetector.Input);

var videoRenderer = new VideoRendererBlock(pipeline, VideoView1);
pipeline.Connect(barcodeDetector.Output, videoRenderer.Input);

await pipeline.StartAsync();
```

### Platforms

Windows, macOS, Linux, iOS, Android.

## DataMatrix Decoder

The DataMatrixDecoder block detects and decodes DataMatrix 2D barcodes in video streams.

### Block info

Name: DataMatrixDecoderBlock.

| Pin direction | Media type | Pins count |
| --- | :---: | :---: |
| Input | uncompressed video | 1 |
| Output | uncompressed video | 1 |

### Sample code

```csharp
var pipeline = new MediaBlocksPipeline();

var videoSource = new SystemVideoSourceBlock(videoSettings);

var dataMatrixDecoder = new DataMatrixDecoderBlock();
dataMatrixDecoder.OnDataMatrixDetected += (sender, args) =>
{
    Console.WriteLine($"DataMatrix detected: {args.Data}");
};
pipeline.Connect(videoSource.Output, dataMatrixDecoder.Input);

var videoRenderer = new VideoRendererBlock(pipeline, VideoView1);
pipeline.Connect(dataMatrixDecoder.Output, videoRenderer.Input);

await pipeline.StartAsync();
```

### Platforms

Windows, macOS, Linux, iOS, Android.

## Frame Doubler

The FrameDoubler block duplicates video frames to increase the effective frame rate.

### Block info

Name: FrameDoublerBlock.

| Pin direction | Media type | Pins count |
| --- | :---: | :---: |
| Input | uncompressed video | 1 |
| Output | uncompressed video | 1 |

### Sample code

```csharp
var pipeline = new MediaBlocksPipeline();

var fileSource = new UniversalSourceBlock(await UniversalSourceSettings.CreateAsync("test.mp4"));

var frameDoubler = new FrameDoublerBlock();
pipeline.Connect(fileSource.VideoOutput, frameDoubler.Input);

var videoRenderer = new VideoRendererBlock(pipeline, VideoView1);
pipeline.Connect(frameDoubler.Output, videoRenderer.Input);

await pipeline.StartAsync();
```

### Platforms

Windows, macOS, Linux, iOS, Android.

## Decode Bin

The DecodeBin block automatically selects and manages appropriate decoders for media streams.

### Block info

Name: DecodeBinBlock.

| Pin direction | Media type | Pins count |
| --- | :---: | :---: |
| Input | compressed media | 1 |
| Output | uncompressed media | dynamic |

### Sample code

```csharp
var pipeline = new MediaBlocksPipeline();

var fileSource = new UniversalSourceBlock(await UniversalSourceSettings.CreateAsync("test.mp4"));

var decodeBin = new DecodeBinBlock();
pipeline.Connect(fileSource.VideoOutput, decodeBin.Input);

// DecodeBin will create output pads dynamically as streams are discovered
await pipeline.StartAsync();
```

The block decodes with GStreamer's `decodebin3`. Set `UseLegacyDecodeBin = true` before starting the pipeline to use the legacy `decodebin` instead. The legacy element shows no video on a live MPEG-TS stream whose PMT lists a stream that never carries data.

### Platforms

Windows, macOS, Linux, iOS, Android.

## Parse Bin

The ParseBin block automatically parses media streams and exposes elementary streams.

### Block info

Name: ParseBinBlock.

| Pin direction | Media type | Pins count |
| --- | :---: | :---: |
| Input | compressed media | 1 |
| Output | parsed streams | dynamic |

### Sample code

```csharp
var pipeline = new MediaBlocksPipeline();

var fileSource = new UniversalSourceBlock(await UniversalSourceSettings.CreateAsync("test.mp4"));

var parseBin = new ParseBinBlock();
pipeline.Connect(fileSource.VideoOutput, parseBin.Input);

// ParseBin will create output pads for each discovered stream
await pipeline.StartAsync();
```

### Platforms

Windows, macOS, Linux, iOS, Android.

## Custom Transform

The CustomTransform block allows integration of custom transformation logic into the pipeline.

### Block info

Name: CustomTransformBlock.

| Pin direction | Media type | Pins count |
| --- | :---: | :---: |
| Input | any | 1 |
| Output | any | 1 |

### Sample code

Wrap any GStreamer element (or bin) in a Media Blocks pipeline via `CustomMediaBlock` + `CustomMediaBlockSettings`. `ElementName` is set through the constructor; element-specific parameters go in the `ElementParams` dictionary.

```csharp
var pipeline = new MediaBlocksPipeline();

var fileSource = new UniversalSourceBlock(await UniversalSourceSettings.CreateAsync("test.mp4"));

// Wrap the GStreamer "videoscale" element.
var customSettings = new CustomMediaBlockSettings("videoscale");
customSettings.ElementParams.Add("method", 0);
var customBlock = new CustomMediaBlock(customSettings);

pipeline.Connect(fileSource.VideoOutput, customBlock.Input);

var videoRenderer = new VideoRendererBlock(pipeline, VideoView1);
pipeline.Connect(customBlock.Output, videoRenderer.Input);

await pipeline.StartAsync();
```

> **Note:** `CustomTransformBlock` is a different, lower-level block designed for pushing samples programmatically from C# code (via `PushSample`/`PushBuffer`) — it does not wrap GStreamer elements by name.

### Platforms

Windows, macOS, Linux, iOS, Android.

## Data Sample Grabber

The DataSampleGrabber block intercepts and provides access to data buffers flowing through the pipeline.

### Block info

Name: DataSampleGrabberBlock.

| Pin direction | Media type | Pins count |
| --- | :---: | :---: |
| Input | any | 1 |
| Output | any | 1 |

### Sample code

```csharp
var pipeline = new MediaBlocksPipeline();

var fileSource = new UniversalSourceBlock(await UniversalSourceSettings.CreateAsync("test.mp4"));

var dataSG = new DataSampleGrabberBlock();
dataSG.OnDataFrame += (sender, args) =>
{
    // Real event type: EventHandler<DataFrameEventArgs> with a DataFrame on .Frame
    var dataFrame = args.Frame;
};
pipeline.Connect(fileSource.VideoOutput, dataSG.Input);

var videoRenderer = new VideoRendererBlock(pipeline, VideoView1);
pipeline.Connect(dataSG.Output, videoRenderer.Input);

await pipeline.StartAsync();
```

### Platforms

Windows, macOS, Linux, iOS, Android.

## Data Processor

The DataProcessor block provides custom data processing capabilities for non-standard data formats.

### Block info

Name: DataProcessorBlock.

| Pin direction | Media type | Pins count |
| --- | :---: | :---: |
| Input | any | 1 |
| Output | any | 1 |

### Sample code

```csharp
var pipeline = new MediaBlocksPipeline();

var dataSource = new CustomDataSource();

var dataProcessor = new DataProcessorBlock();
pipeline.Connect(dataSource.Output, dataProcessor.Input);

// Process and forward data
await pipeline.StartAsync();
```

### Platforms

Windows, macOS, Linux, iOS, Android.

## Custom Colorspace

The `CustomColorspaceXBlock` converts raw video from RGB to YV12 (YUV 4:2:0 planar) using a built-in C# GStreamer plugin. The conversion applies ITU-R BT.601 coefficients with 2×2 block averaging for chroma subsampling.

Optional `Width`, `Height`, and `FrameRate` properties constrain caps negotiation; leave them unset for auto-negotiation. Width and height values must be even numbers.

`CustomColorspaceXBlock.IsAvailable()` always returns `true` — the plugin is implemented in managed code and requires no external GStreamer dependency.

### Block info

Name: CustomColorspaceXBlock.

Pin direction | Media type | Pins count
--- | :---: | :---:
Input | video/x-raw (RGB) | 1
Output | video/x-raw (YV12) | 1

### Sample code

```csharp
var pipeline = new MediaBlocksPipeline();

var filename = "test.mp4";
var fileSource = new UniversalSourceBlock(await UniversalSourceSettings.CreateAsync(filename));

var colorspace = new CustomColorspaceXBlock(width: 1280, height: 720);
pipeline.Connect(fileSource.VideoOutput, colorspace.Input);

var videoRenderer = new VideoRendererBlock(pipeline, VideoView1);
pipeline.Connect(colorspace.Output, videoRenderer.Input);

await pipeline.StartAsync();
```

### Platforms

Windows, macOS, Linux, iOS, Android.

## Live Sync

The `LiveSyncBlock` wraps the GStreamer `livesync` element to keep a live pipeline in real time. It drops frames that arrive late and duplicates the last frame when the source stalls, maintaining smooth real-time output without pipeline stalls. Both audio and video streams are supported.

Use this block in live streaming or capture pipelines to absorb timing jitter from network or hardware sources.

### Block info

Name: LiveSyncBlock.

Pin direction | Media type | Pins count
--- | :---: | :---:
Input | Any | 1
Output | Any | 1

### Availability

`LiveSyncBlock.IsAvailable()` returns `true` if the GStreamer `livesync` element is present.

### Sample code

```csharp
var pipeline = new MediaBlocksPipeline();

var rtmpSettings = await RTMPSourceSettings.CreateAsync(new Uri("rtmp://example.com/live/stream"));
var rtmpSource = new RTMPSourceBlock(rtmpSettings);

var liveSync = new LiveSyncBlock();
pipeline.Connect(rtmpSource.VideoOutput, liveSync.Input);

var videoRenderer = new VideoRendererBlock(pipeline, VideoView1);
pipeline.Connect(liveSync.Output, videoRenderer.Input);

await pipeline.StartAsync();
```

### Platforms

Windows, macOS, Linux.

## Clock Sync

The `ClockSyncBlock` wraps the GStreamer `clocksync` element to pace a pipeline at a chosen multiple of real time. A file-to-file pipeline normally runs as fast as the machine allows; with this block every buffer waits for its time on the pipeline clock, scaled by `ClockSyncSettings.Rate`. No buffer is dropped or duplicated.

The rate paces the processing only. Timestamps and duration of the output are unchanged, so a file written at rate 2 still plays at normal speed — this block is not a playback-speed control. Use it to keep a transcode from saturating the CPU or disk, or to feed a downstream consumer at a steady speed.

### Block info

Name: ClockSyncBlock.

Pin direction | Media type | Pins count
--- | :---: | :---:
Input | Any | 1
Output | Any | 1

### Settings

`ClockSyncSettings` properties:

- `Rate` — processing speed as a multiple of real time (`1` = real time, `2` = twice real time, `0.5` = half). Must be greater than zero. Default: `1`.
- `SyncToFirst` — take the timestamp offset from the first buffer, so a stream whose timestamps do not start at the pipeline's running time is paced from its first buffer. Default: `false`.

The settings are applied when the pipeline starts and stay fixed while it runs; a change takes effect on the next start. To pace a file with both audio and video, put one block with the same rate on each stream and leave `SyncToFirst` off, so both streams are paced against the same running time.

No frame is dropped as long as the source waits for the pipeline, as a file does, and the sinks do not sync to the clock, such as a file sink or a `NullRendererBlock` with `IsSync = false`. A live source (camera, network stream) keeps producing in real time, so a rate below 1 backs it up and frames are dropped upstream of the block. A renderer downstream still plays at real time, because the block forwards the original timestamps: above rate 1 it holds the frames back, below rate 1 it drops them as late.

The rate scales one continuous stream. A source that chains segments (a loop, a playlist, a non-flushing seek) is not paced correctly after its first segment: at rate 2 it waits about half of what has played before going on. The pipeline also behaves as a live one: it does not preroll, so a paused pipeline shows no frame, and at rate 1 the block answers the latency query as live, so a mixer downstream aggregates in live mode.

The block offers the system clock to the pipeline. Unless an element further upstream provides its own clock, the system clock becomes the pipeline clock, and an audio renderer in the same pipeline is slaved to it.

`ClockSyncBlock.Resync()` asks the element to recalculate the timestamp offset from the next buffer. Use it with `SyncToFirst` after the flow was held up (for example, by a blocking pad probe) so pacing restarts from the buffers that follow. It returns `false` if the block is not built yet, or the element's sync-to-first or sync is off, where a resync has no effect.

### Availability

`ClockSyncBlock.IsAvailable()` returns `true` if the GStreamer `clocksync` element is present with rate support (GStreamer 1.28 or newer).

### Sample code

```csharp
var pipeline = new MediaBlocksPipeline();

var sourceSettings = await UniversalSourceSettings.CreateAsync("input.mp4");
sourceSettings.RenderAudio = false;
var source = new UniversalSourceBlock(sourceSettings);

// Process at twice real time: a 10-minute file takes about 5 minutes.
var clockSync = new ClockSyncBlock(new ClockSyncSettings { Rate = 2.0 });
pipeline.Connect(source.VideoOutput, clockSync.Input);

var encoder = new H264EncoderBlock(new OpenH264EncoderSettings());
pipeline.Connect(clockSync.Output, encoder.Input);

var sink = new MP4SinkBlock(new MP4SinkSettings("output.mp4"));
pipeline.Connect(encoder.Output, sink.CreateNewInput(MediaBlockPadMediaType.Video));

await pipeline.StartAsync();
```

### Platforms

Windows, macOS, Linux, iOS, Android (GStreamer 1.28 or newer).

## Custom Media Block

The `CustomMediaBlock` is a flexible bridge between the MediaBlocks abstraction layer and raw GStreamer elements. It can wrap any GStreamer element by factory name or wrap a bin pipeline description, making it useful for integrating third-party plugins, experimental elements, or functionality not yet covered by a dedicated MediaBlocks class.

The associated settings and pad types (`CustomMediaBlockSettings`, `CustomMediaBlockPad`) are documented in the [CustomMediaBlockSettings](#custommediablocksettings) and [CustomMediaBlockPad](#custommediablockpad) sections above.

### Block info

Name: CustomMediaBlock.

| Pin direction | Media type | Pins count |
| --- | :---: | :---: |
| Input | Defined by settings | 0…N |
| Output | Defined by settings | 0…N |

### Key features

- Wrap any GStreamer element by name (e.g., `"videoscale"`) or as a bin description (e.g., `"[ videoscale ! videoconvert ]"`).
- Set element properties via `ElementParams` dictionary before the pipeline starts.
- Receive the raw `Gst.Element` via the `OnElementAdded` event for additional configuration.
- Use `UsePadAddedEvent = true` for elements with dynamic pads (e.g., demuxers).
- Apply optional caps filters on output pads via `CustomMediaBlockPad.CustomCaps`.

### Events

- `OnElementAdded` — fired immediately after the GStreamer element is created and added to the pipeline, allowing direct property or signal configuration on the raw element.

### The sample pipeline

```mermaid
graph LR;
    UniversalSourceBlock-->CustomMediaBlock;
    CustomMediaBlock-->VideoRendererBlock;
```

### Sample code

```csharp
var pipeline = new MediaBlocksPipeline();

var fileSource = new UniversalSourceBlock(await UniversalSourceSettings.CreateAsync("test.mp4"));

// Wrap GStreamer videoscale element with a property
var settings = new CustomMediaBlockSettings("videoscale")
{
    ListProperties = false
};
settings.ElementParams["method"] = 0; // nearest-neighbour
settings.Pads.Add(new CustomMediaBlockPad(MediaBlockPadDirection.In, MediaBlockPadMediaType.Video));
settings.Pads.Add(new CustomMediaBlockPad(MediaBlockPadDirection.Out, MediaBlockPadMediaType.Video));

var customBlock = new CustomMediaBlock(settings);
customBlock.OnElementAdded += (sender, element) =>
{
    // Additional element configuration after creation
};

pipeline.Connect(fileSource.VideoOutput, customBlock.Input);

var videoRenderer = new VideoRendererBlock(pipeline, VideoView1);
pipeline.Connect(customBlock.Output, videoRenderer.Input);

await pipeline.StartAsync();
```

### Bin description example

```csharp
// Wrap a multi-element GStreamer pipeline as a single block
var settings = new CustomMediaBlockSettings("[ videoscale ! videoconvert ]");
settings.Pads.Add(new CustomMediaBlockPad(MediaBlockPadDirection.In, MediaBlockPadMediaType.Video));
settings.Pads.Add(new CustomMediaBlockPad(MediaBlockPadDirection.Out, MediaBlockPadMediaType.Video));

var customBlock = new CustomMediaBlock(settings);
```

### Platforms

Windows, macOS, Linux, iOS, Android.

---

## Universal Transform Block

The `UniversalTransformBlock` is an abstract base class for implementing custom video frame transformations in managed C# code. It supports 1:N frame transformations: a single input frame can produce zero, one, or multiple output frames, enabling use cases such as frame dropping, duplication, splitting, or format conversion.

Subclass `UniversalTransformBlock`, provide GStreamer caps strings for input and output, and override `OnTransformFrame` to implement the transformation logic.

### Block info

Name: (user-defined subclass).

| Pin direction | Media type | Pins count |
| --- | :---: | :---: |
| Input video | Uncompressed video | 1 |
| Output video | Uncompressed video | 1 |

### Constructor (protected)

```csharp
protected UniversalTransformBlock(string inputCaps, string outputCaps)
```

Parameters:

- `inputCaps` — GStreamer caps string describing the accepted input format (e.g., `"video/x-raw,format=RGB,width=1920,height=1080,framerate=30/1"`).
- `outputCaps` — GStreamer caps string describing the produced output format.

### Abstract method to override

```csharp
protected abstract List<Gst.Buffer> OnTransformFrame(
    Gst.Buffer inputBuffer,
    Gst.Caps inputCaps,
    Gst.Caps outputCaps);
```

Return value semantics:

- **Empty list** — drop the frame (no output produced).
- **One buffer** — standard 1:1 transform.
- **Multiple buffers** — 1:N transform (e.g., frame duplication or splitting).

### Helper methods

- `CreateBuffer(byte[] data, ulong pts, ulong dts, ulong duration)` — creates a `Gst.Buffer` from a managed byte array.
- `GetVideoInfo(Caps caps, out string format, out int width, out int height, out int frameRateNum, out int frameRateDen)` — parses video format, dimensions, and frame rate from a caps object.

### The sample pipeline

```mermaid
graph LR;
    UniversalSourceBlock-->CustomTransformBlock;
    CustomTransformBlock-->VideoRendererBlock;
```

### Sample code

```csharp
// Define a custom transform: invert every frame (RGB → RGB)
public class InvertTransformBlock : UniversalTransformBlock
{
    public InvertTransformBlock()
        : base(
            inputCaps:  "video/x-raw,format=RGB",
            outputCaps: "video/x-raw,format=RGB")
    {
    }

    protected override List<Gst.Buffer> OnTransformFrame(
        Gst.Buffer inputBuffer,
        Gst.Caps inputCaps,
        Gst.Caps outputCaps)
    {
        // Map input buffer, invert pixels, return new buffer
        using var map = inputBuffer.Map(Gst.MapFlags.Read);
        var data = map.Data.ToArray();
        for (int i = 0; i < data.Length; i++)
            data[i] = (byte)(255 - data[i]);

        var output = CreateBuffer(data, inputBuffer.Pts, inputBuffer.Dts, inputBuffer.Duration);
        return new List<Gst.Buffer> { output };
    }
}

// Use in a pipeline
var pipeline = new MediaBlocksPipeline();

var fileSource = new UniversalSourceBlock(await UniversalSourceSettings.CreateAsync("test.mp4"));
var transform = new InvertTransformBlock();

pipeline.Connect(fileSource.VideoOutput, transform.Input);

var videoRenderer = new VideoRendererBlock(pipeline, VideoView1);
pipeline.Connect(transform.Output, videoRenderer.Input);

await pipeline.StartAsync();
```

### Platforms

Windows, macOS, Linux, iOS, Android.
