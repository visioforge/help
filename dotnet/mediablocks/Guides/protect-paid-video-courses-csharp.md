---
title: "Protect Paid H.264 Video Courses in C# .NET: Encryption, DRM"
description: "Deter downloads and screen recording of paid H.264 courses: password-encrypt lessons, play them only in your own C# app, watermark each buyer; web DRM service."
tags:
  - Media Blocks SDK
  - .NET
  - MediaBlocksPipeline
  - Windows
  - macOS
  - Linux
  - Android
  - iOS
  - Encryption
  - DRM
  - Watermark
  - Overlay
  - H.264
  - MP4
  - C#
  - NuGet
primary_api_classes:
  - VideoEncryptor
  - VideoDecryptorStream
  - StreamSourceBlock
  - DecodeBinBlock
  - OverlayManagerBlock
  - OverlayManagerText
  - VideoRendererBlock
  - SimpleVideoMarkBlock
  - SimpleVideoMarkDetectBlock
---

# How to Protect Paid H.264 Video Courses from Downloading and Screen Recording in C# .NET

[Media Blocks SDK .NET](https://www.visioforge.com/media-blocks-sdk-net){ .md-button .md-button--primary target="_blank" }

To deter downloading and screen recording of paid H.264 video courses, pick the protection by where the player runs. In a **web browser** the working approach is commercial DRM (Widevine, PlayReady or FairPlay from a DRM service); in a **desktop player you build yourself** in .NET, VisioForge Media Blocks SDK encrypts each H.264 lesson, plays it only inside your application with on-the-fly decryption, and draws a per-buyer watermark into every video frame.

A browser has to receive a key to play anything, so plain HTML5 video or HLS hands the media to the viewer, and VisioForge is not a browser DRM SDK. The same setup fits a school or course business looking for video encryption for teachers and course creators.

## Secure video player SDK and DRM approaches that work

| Job | VisioForge SDK .NET | How |
| --- | --- | --- |
| Encrypt H.264 lessons with a password | Yes, cross-platform | `VideoEncryptor` and `VideoDecryptorStream`: AES-128-CBC, key derived from a password and a 16-byte salt with PBKDF2 |
| Play encrypted video only in your own app, no plaintext file on disk | Yes, cross-platform | `VideoDecryptorStream` → `StreamSourceBlock` → `DecodeBinBlock` → `VideoRendererBlock` |
| Per-buyer watermark at playback | Yes, cross-platform | `OverlayManagerBlock` with `OverlayManagerText` (or `OverlayManagerImage`) |
| Visible machine-readable batch ID in the encoded frames | Yes, cross-platform | `SimpleVideoMarkBlock` and `SimpleVideoMarkDetectBlock`; 5 bits (0–31), one encode per value |
| AES-256 | Yes | Media Blocks `EncryptorBlock` and `DecryptorBlock` (stream-only, no seek) with `AESCipher.AES_256` and a hex key and IV; on Windows also the native DirectShow engines (`FastEncrypt_Start` with `v9: true`, `Encrypted_File_DS`), see [AES-256 encryption](#aes-256-encryption) |
| Browser DRM (Widevine, PlayReady, FairPlay) | No | Use a DRM service for the web player |
| Blocking screen recording or a camera | No | Not in the SDK |
| Invisible forensic watermark | No | The watermarks VisioForge provides are visible |

## How the desktop player works

A lesson is encrypted once, when you publish it. The player opens the encrypted file, decrypts it into a seekable .NET stream, feeds the stream to GStreamer for decoding, draws the current buyer's watermark on the decoded video and renders it. GStreamer reads every byte from the decrypting stream in memory, so no unencrypted copy of the lesson is written to disk.

```mermaid
graph LR
    lesson["lesson-01.mp4"] -->|"VideoEncryptor + salt"| enc["lesson-01.vfenc + .salt"]
    enc -->|"FileStream"| dec["VideoDecryptorStream"]
    dec -->|"Stream"| src["StreamSourceBlock"]
    src --> decode["DecodeBinBlock"]
    decode -->|"video"| overlay["OverlayManagerBlock<br/>buyer watermark"]
    overlay --> renderer["VideoRendererBlock"]
    decode -->|"audio"| audio["AudioRendererBlock"]
```

## Prerequisites

- .NET 10. The examples are console apps; the same blocks work in WPF and WinForms on Windows, and in MAUI and Avalonia on Windows, macOS and Linux. The encrypting tool and the player must both target .NET 6 or later, or both target .NET Framework 4.7.2 — see [Step 1](#step-1-encrypt-each-lesson-with-a-password).
- NuGet package [`VisioForge.DotNet.MediaBlocks`](https://www.nuget.org/packages/VisioForge.DotNet.MediaBlocks):

```xml
<PackageReference Include="VisioForge.DotNet.MediaBlocks" Version="[2026.12.24]" />
```

On Windows also the native runtime packages:

```xml
<PackageReference Include="VisioForge.CrossPlatform.Core.Windows.x64" Version="[2026.12.22]" />
<PackageReference Include="VisioForge.CrossPlatform.Libav.Windows.x64" Version="[2026.12.22]" />
```

For other platforms see the [deployment guide](../../deployment-x/index.md). [Download the free trial](https://www.visioforge.com/media-blocks-sdk-net?from=protect-paid-video-courses-guide#download) to run the demos without a license.

## Step 1: Encrypt each lesson with a password

`VideoEncryptor.EncryptAsync` takes the plain file, the output path, a password and a 16-byte salt. The key and IV are derived from the password and salt with PBKDF2 (10,000 iterations), using SHA-256 on .NET 6 and later and SHA-1 on .NET Framework 4.7.2. The data is encrypted with AES-128-CBC, and a 16-byte header records the original length, so decryption returns the file byte for byte. Any file can be encrypted, not only MP4.

The hash change makes the two runtimes incompatible: a lesson encrypted by a .NET 10 tool does not decrypt in a .NET Framework 4.7.2 WPF or WinForms player, and the reverse. Encrypt and play on the same side of .NET 6.

Use a different random salt for each lesson, and keep the salt beside the encrypted file. The salt is not a secret; the password is. The encrypted video file is no longer an MP4 and no ordinary player opens it.

<!-- vf-compile -->
```csharp
using System.IO;
using System.Security.Cryptography;
using VisioForge.Core.VideoEncryption;

// dotnet run -- "course password" lesson-01.mp4 lesson-01.vfenc
var salt = RandomNumberGenerator.GetBytes(16);
await VideoEncryptor.EncryptAsync(args[1], args[2], args[0], salt);
await File.WriteAllBytesAsync(args[2] + ".salt", salt);
```

## Step 2: Play the lesson only inside your app

The player below does the whole desktop chain:

- `File.OpenRead` opens the encrypted `.vfenc` file.
- `VideoDecryptorStream.DecryptToStream` returns a seekable `Stream` that decrypts on the fly with the password and salt from the `.salt` file.
- `StreamSourceBlock` reads that stream into the pipeline and `DecodeBinBlock` demuxes and decodes H.264 video and AAC audio.
- `OverlayManagerBlock` draws the buyer's name over the video.
- `VideoRendererBlock` and `AudioRendererBlock` play it. A console app on Windows or Linux passes `IntPtr.Zero` so the renderer opens its own window; a WPF, WinForms, MAUI or Avalonia app passes an `IVideoView` instead: `new VideoRendererBlock(pipeline, videoView)`.

On macOS the console program above does not play: the window renderer needs the AppKit run loop on the main thread, and a console app keeps that thread blocked while it waits for input. Use a UI app that passes its `IVideoView`, or a `net10.0-macos` app that services the run loop; see [Console apps on macOS](../../deployment-x/macOS.md).

<!-- vf-compile -->
```csharp
using System;
using System.IO;
using System.Threading.Tasks;
using SkiaSharp;
using VisioForge.Core;
using VisioForge.Core.MediaBlocks;
using VisioForge.Core.MediaBlocks.AudioRendering;
using VisioForge.Core.MediaBlocks.Sources;
using VisioForge.Core.MediaBlocks.Special;
using VisioForge.Core.MediaBlocks.VideoProcessing;
using VisioForge.Core.MediaBlocks.VideoRendering;
using VisioForge.Core.Types.X.VideoEffects;
using VisioForge.Core.VideoEncryption;

// dotnet run -- lesson-01.vfenc "course password" buyer@example.com
var encryptedPath = args[0];
var password = args[1];
var buyer = args[2];

await VisioForgeX.InitSDKAsync();

try
{
    using var encryptedStream = File.OpenRead(encryptedPath);
    using var decryptor = new VideoDecryptorStream();
    var decryptedStream = decryptor.DecryptToStream(
        encryptedStream, password, File.ReadAllBytes(encryptedPath + ".salt"));

    await using var pipeline = new MediaBlocksPipeline();
    pipeline.OnError += (_, e) => Console.WriteLine(e.Message);

    var source = new StreamSourceBlock(decryptedStream);
    var decode = new DecodeBinBlock(renderVideo: true, renderAudio: true);

    var overlay = new OverlayManagerBlock();
    var watermark = new OverlayManagerText(buyer, 40, 40)
    {
        Color = SKColors.White,
        Opacity = 0.5
    };
    watermark.Font.Size = 28;
    overlay.Video_Overlay_Add(watermark);

    var videoRenderer = new VideoRendererBlock(pipeline, IntPtr.Zero);
    var audioRenderer = new AudioRendererBlock();

    pipeline.Connect(source.Output, decode.Input);
    pipeline.Connect(decode.VideoOutput, overlay.Input);
    pipeline.Connect(overlay.Output, videoRenderer.Input);
    pipeline.Connect(decode.AudioOutput, audioRenderer.Input);

    if (!await pipeline.StartAsync())
    {
        return;
    }

    Console.WriteLine("Playing. Press Enter to stop.");
    Console.ReadLine();
    await pipeline.StopAsync();
}
finally
{
    VisioForgeX.DestroySDK();
}
```

`StreamSourceBlock` requires a seekable stream, and the stream returned by `VideoDecryptorStream` supports seeking, so the player can seek within the lesson.

## Step 3: Per-buyer watermark

The watermark is an ordinary overlay drawn after decoding, before rendering. Build its text from the logged-in buyer (e-mail, order number or both) so a screenshot or screen recording carries the buyer's identity:

```csharp
var overlay = new OverlayManagerBlock();

var watermark = new OverlayManagerText($"Licensed to {buyerEmail} · order {orderId}", 40, 40)
{
    Color = SKColors.White,
    Opacity = 0.5
};
watermark.Font.Size = 28;
overlay.Video_Overlay_Add(watermark);

pipeline.Connect(decode.VideoOutput, overlay.Input);
pipeline.Connect(overlay.Output, videoRenderer.Input);
```

- Keep the text on screen for the whole lesson. `StartTime` and `EndTime` control when an overlay is visible; the defaults show it for the whole video.
- `OverlayManagerImage` places a PNG logo or badge instead of text; both can be added to the same `OverlayManagerBlock`.
- `OverlayManagerText.TextProvider` returns a new string for every frame and receives the frame timestamp. Use it to add the elapsed time or a clock to the watermark. It runs on the GStreamer streaming thread once per frame, so read a field that is already set rather than blocking on the UI thread.

### A visible batch ID baked into the encoded file

The overlay above is drawn by your player while it renders and is not in the encrypted file, so a copy decrypted outside your player has no watermark; a screen recording of the player's own output does carry it. `SimpleVideoMarkBlock` instead draws a row of black and white marker bars into the frames before encoding; the pattern encodes a numeric value, and `SimpleVideoMarkDetectBlock` reads it back from a video file and raises `VideoMarkDetected` with `DetectedPattern` and `Timestamp`. The mark is visible by design. With the default five data markers it encodes the low five bits, so a value is from 0 to 31: one encode per value, which makes it a batch or edition ID rather than a per-buyer one. Use the overlay above to tag each buyer.

## AES-256 encryption

The Step 1 helper is AES-128-CBC. For AES-256, Media Blocks has `EncryptorBlock` and `DecryptorBlock`: set `EncryptorDecryptorSettings.Cipher = AESCipher.AES_256` with a 64-character hex key and a 32-character hex IV, and call `EncryptorBlock.IsAvailable()` first.

These two blocks are stream-only. They wrap GStreamer's `aesenc` and `aesdec`, which encrypt and decrypt the file bytes in order and cannot seek, so the player must start at the beginning of the file. Use a faststart MP4 (index at the front) for this path; a non-faststart MP4 or seeking within the lesson fails. The key and IV stay in your app: the encrypted file carries no IV header. For a seekable encrypted lesson protected by a password and salt, use the Step 1 `VideoEncryptor` and `VideoDecryptorStream` path instead.

On Windows, the native DirectShow engines also encrypt and play AES-256 files, on x86 and x64 Windows only (there is no ARM64 encryptor). The encryptor and decryptor filters ship in `VisioForge.DotNet.Core.Redist.Base.x64` for x64 or `VisioForge.DotNet.Core.Redist.Base.x86` for x86. `FastEncrypt_Start` reads MP4 input through the FFMPEG Source from the matching `VisioForge.DotNet.Core.Redist.FFMPEG.x64` or `VisioForge.DotNet.Core.Redist.FFMPEG.x86` package; the source must contain H.264 video and/or AAC or PCM audio.

- **Video Edit SDK .NET** — `VideoEditCore.FastEncrypt_Start(sourceFile, outputFile, EncryptionKeyType.String, key, v9: true, licenseKey: licenseKey)` writes an AES-256 file without re-encoding; `licenseKey` is the optional Encryption SDK license key. See the [File Encryptor demo](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Video%20Edit%20SDK/WPF/CSharp/File%20Encryptor).
- **Media Player SDK .NET** — `Source_Mode = MediaPlayerSourceMode.Encrypted_File_DS` with the same `Encryption_Key` and `Encryption_KeyType` plays it back.

The filters, interfaces and code samples are on the [Video Encryption SDK page](../../../directshow/video-encryption-sdk/index.md).

## Web players: use a DRM service

H.264 is the right codec for browser delivery, but the browser player needs a different protection layer. In an HTML5 `<video>` element the video is decoded on the viewer's computer, and an HLS playlist with AES-128 encryption carries the key to the browser; the stream can be downloaded and decrypted.

Real browser protection means a commercial DRM system (Google Widevine, Microsoft PlayReady or Apple FairPlay) with a license server, served through Encrypted Media Extensions. DRM services such as VdoCipher, EZDRM, Axinom and PallyCon run that infrastructure for you and usually add per-session dynamic watermarking and screen-recording deterrence in the browser. **VisioForge has no browser DRM; use a DRM service for the web player.** The SDK covers the desktop and mobile app side of the same course.

## Demos

- **[DynamicTextOverlay](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Blocks%20SDK/Console/DynamicTextOverlay)** — console demo of `OverlayManagerBlock` and `OverlayManagerText`, including per-frame text through `TextProvider`.
- **[Stream Player Demo](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Blocks%20SDK/WinForms/CSharp/Stream%20Player%20Demo)** — Media Blocks WinForms player that feeds a .NET `Stream` through `StreamSourceBlock` and `DecodeBinBlock` to a `VideoView`.
- **[Encrypted Memory Playback Demo](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Player%20SDK/WinForms/CSharp/Encrypted%20Memory%20Playback%20Demo)** — the classic Media Player SDK demo that encrypts and decrypts with `VideoEncryptor` and `VideoDecryptorStream` and plays the decrypted stream from memory.
- **[Overlay Manager Demo](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Blocks%20SDK/WPF/CSharp/Overlay%20Manager%20Demo)** — WPF demo of the overlay manager with text, image and animated layers.
- **[File Encryptor demo](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Video%20Edit%20SDK/WPF/CSharp/File%20Encryptor)** — WPF demo of the Windows native AES-256 path built on `FastEncrypt_Start`.

## Related

- [Video Encryption SDK](../../../directshow/video-encryption-sdk/index.md) — AES-256 DirectShow filters, interfaces and C#/C++/Delphi samples.
- [Overlay Manager Block](../VideoProcessing/OverlayManagerBlock.md) — overlay layers, positioning, animation and timing.
- [Platform support matrix](../../platform-matrix.md) — codecs and hardware acceleration per platform.
