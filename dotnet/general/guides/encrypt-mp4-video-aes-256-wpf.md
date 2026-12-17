---
title: "Encrypted Video Playback in C#: AES-256 Video Encryption"
description: "Encrypt MP4 files with AES-256 video encryption in C# and play encrypted video on the fly in your WPF app with Media Blocks SDK .NET, plus key storage advice."
sidebar_label: Encrypt MP4 with AES-256
tags:
  - Media Blocks SDK
  - Media Player SDK
  - Video Edit SDK
  - .NET
  - C#
  - WPF
  - Encryption
  - AES-256
  - MP4
  - Security
  - Windows
primary_api_classes:
  - MediaBlocksPipeline
  - EncryptorBlock
  - DecryptorBlock
  - DecodeBinBlock
  - EncryptorDecryptorSettings
  - AESCipher
  - VideoEditCore
  - MediaPlayerCore
---

# Encrypt MP4 Video with AES-256 in C# and Play It in Your WPF App

[Media Blocks SDK .NET](https://www.visioforge.com/media-blocks-sdk){ .md-button .md-button--primary target="_blank" }

VisioForge Media Blocks SDK .NET encrypts pre-recorded MP4 video files with AES-256 through `EncryptorBlock` and plays them in your own WPF desktop application by decrypting on the fly with `DecryptorBlock`. The SDK is the library for both ends, so you do not need to glue LibVLCSharp to `AesGcm` or add a separate crypto package. A copied file is AES-256-CBC ciphertext with no MP4 structure left in it, unreadable without the key your app holds, and playback never writes a decrypted copy to disk.

The rest of this guide shows both ends in C#: a small program that encrypts an MP4 with a 256-bit key, and a WPF window that plays the encrypted file with the same key. If your project is Windows-only and already uses the DirectShow engines, the [classic engines section](#encrypt-with-the-classic-windows-engines) shows the equivalent `VideoEditCore`, `VideoCaptureCore` and `MediaPlayerCore` calls.

## Decrypt on the fly or use a library: what the .NET SDK offers

| Path | Cipher | Where it runs | When to use |
|---|---|---|---|
| Media Blocks (`EncryptorBlock`, `DecryptorBlock`) | AES-128-CBC by default; set `Cipher = AESCipher.AES_256` for AES-256 | Media Blocks SDK .NET, cross-platform; a WPF app needs the Windows x64 packages | New WPF apps and anything that will later run on macOS or Linux. No separate Video Encryption SDK license key is involved. |
| Classic engines (`VideoEditCore`, `VideoCaptureCore`, `MediaPlayerCore`) | AES-128 (v8) or AES-256 (v9) | Windows x86/x64 only, DirectShow; there is no ARM64 build of the encryptor and decryptor filters | Existing DirectShow code, encryption while recording, or the lossless `FastEncrypt_Start` pass. |

There is no AES-GCM mode in the SDK. Media Blocks uses AES-CBC with a 256-bit key, a 16-byte initialization vector (IV), and PKCS7 padding on the final block; the classic v9 filters use AES-256-CBC too.

## How encrypted video playback works

AES works on bytes, not on MP4 boxes. Both Media Blocks blocks sit around the whole container byte stream: the encrypted `.enc` file is the original MP4 bytes passed through AES-CBC, so the pipeline that plays it must decrypt first and only then hand the bytes to the demuxer and decoder.

Encrypting a file:

```mermaid
graph LR;
    src["BasicFileSourceBlock (plain MP4)"] --> enc["EncryptorBlock (AES-256-CBC)"] --> sink["FileSinkBlock (.enc)"];
```

Playing it inside your WPF app:

```mermaid
graph LR;
    file["BasicFileSourceBlock (.enc)"] --> dec["DecryptorBlock (AES-256-CBC)"] --> queue["QueueBlock"] --> decode["DecodeBinBlock"];
    decode --> vr["VideoRendererBlock"] --> view["WPF VideoView"];
    decode --> ar["AudioRendererBlock"];
```

The decrypted bytes exist only in the pipeline's memory: `DecryptorBlock` writes them into `QueueBlock` and `DecodeBinBlock` parses and decodes them for `VideoRendererBlock` and `AudioRendererBlock`. Nothing in this chain writes a plaintext file, so the video is decrypted on the fly.

## Project setup

Create a WPF app targeting `net10.0-windows` and add the Media Blocks packages. On Windows the GStreamer engine is in `VisioForge.CrossPlatform.Core.Windows.x64`, which also ships the built-in H.264 decoders and the Media Foundation AAC decoder used for typical MP4 playback; `VisioForge.CrossPlatform.Libav.Windows.x64` adds Libav decoders for other codecs and containers. The GStreamer AES plugin (`gstaes.dll`) is in `VisioForge.CrossPlatform.Core.Windows.Adds.x64`, not in `Core.Windows.x64`, so the Adds package is required for encryption and decryption:

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <OutputType>WinExe</OutputType>
    <TargetFramework>net10.0-windows</TargetFramework>
    <UseWPF>true</UseWPF>
    <PlatformTarget>x64</PlatformTarget>
  </PropertyGroup>
  <ItemGroup>
    <PackageReference Include="VisioForge.DotNet.MediaBlocks" Version="2026.*" />
    <PackageReference Include="VisioForge.CrossPlatform.Core.Windows.x64" Version="2026.*" />
    <PackageReference Include="VisioForge.CrossPlatform.Core.Windows.Adds.x64" Version="2026.*" />
    <PackageReference Include="VisioForge.CrossPlatform.Libav.Windows.x64" Version="2026.*" />
  </ItemGroup>
</Project>
```

Call `VisioForgeX.InitSDKAsync()` once before creating the pipeline, as the WPF window code below does, or in `App.OnStartup`. See [Installation](../../install/index.md) for the package list and the other redistributables.

## Step 1: Create a 256-bit key and IV

`EncryptorDecryptorSettings` takes the key and the IV as hexadecimal strings. For AES-256 the key must be 32 bytes (64 hex characters); the IV is always 16 bytes (32 hex characters). Use `RandomNumberGenerator` and keep the hex in lowercase:

<!-- vf-compile -->
```csharp
using System;
using System.Security.Cryptography;

// AES-256 key: 32 bytes = 64 hex characters.
string keyHex = Convert.ToHexString(RandomNumberGenerator.GetBytes(32)).ToLowerInvariant();

// CBC initialization vector: 16 bytes = 32 hex characters.
string ivHex = Convert.ToHexString(RandomNumberGenerator.GetBytes(16)).ToLowerInvariant();

Console.WriteLine("Key: " + keyHex);
Console.WriteLine("IV:  " + ivHex);
```

The SDK rejects a key or IV that is missing, not hexadecimal, or the wrong length. `StartAsync` returns `false` and the error names the expected length: 32 hex characters for an AES-128 key, 64 for AES-256, and 32 for the IV. `DecryptorBlock` skips the IV check when `SerializeIV` is `true`, because it reads the IV from the file.

Generate a new random IV for every file you encrypt and keep it next to the file (in a database row, a sidecar file, or your own header). By default `EncryptorBlock` does not write the IV into the output. If you set `SerializeIV = true` on `EncryptorDecryptorSettings`, the encrypted file starts with the 16-byte IV and is 16 bytes longer; `DecryptorBlock` with the same setting reads the IV from there and ignores `IV`. `DecryptorPlayerBlock` has no such setting and cannot play such a file; it still needs the IV, and so do SDK builds from before this change. In those older builds `SerializeIV = true` had no effect, so a file encrypted with it stores no IV: decrypt that file with `SerializeIV = false` and the original IV, because `SerializeIV = true` takes the first 16 bytes of the ciphertext for the IV and corrupts the start of the output (for an MP4, its `ftyp` header block); every later block still decrypts correctly. The IV is not secret and only needs to be unique per file and the same at decryption time. The key is what protects the file and must not travel with the encrypted file.

### Key storage advice

- Do not hardcode the key in source code or commit it to the repository, and do not ship it in the same folder as the `.enc` files.
- On Windows, store it protected for the current user with DPAPI (`ProtectedData`, from the `System.Security.Cryptography.ProtectedData` package) or in Windows Credential Manager, and load it at run time.
- If the key comes from a user password, derive the 32 bytes with PBKDF2 (`Rfc2898DeriveBytes.Pbkdf2` with SHA-256 and a random salt) and store the salt; do not use an unsalted MD5 or SHA-256 hash.
- If playback must be limited to signed-in or paying users, issue a per-user key (or a key encrypted to that user's public key) from your server after the entitlement check, instead of embedding one key in every copy of the app. Rotate the key when a user's access ends.
- A desktop app that can decrypt without a server must contain or obtain the key on the user's machine; a determined user can extract it from the process and decrypt the file. File encryption is not DRM.

## Step 2: Encrypt pre-recorded MP4 video files with AES-256

This console program encrypts the input file to an `.enc` file. It sets `Cipher = AESCipher.AES_256` explicitly because the default in `EncryptorDecryptorSettings` is `AESCipher.AES_128`. It also checks `EncryptorBlock.IsAvailable()`, which returns `false` when the `aesenc` GStreamer element (`gstaes.dll`) is missing, and hooks `OnError` so GStreamer errors are printed and fatal errors stop the run.

<!-- vf-compile -->
```csharp
using System;
using System.IO;
using System.Security.Cryptography;
using System.Threading.Tasks;
using VisioForge.Core;
using VisioForge.Core.MediaBlocks;
using VisioForge.Core.MediaBlocks.Sinks;
using VisioForge.Core.MediaBlocks.Sources;
using VisioForge.Core.MediaBlocks.Special;
using VisioForge.Core.Types.X.Special;

internal static class Program
{
    public static async Task<int> Main(string[] args)
    {
        if (args.Length < 3)
        {
            Console.WriteLine("Usage: EncryptMp4 <input.mp4> <output.enc> <64-hex-char AES-256 key>");
            return 1;
        }

        var inputFile = args[0];
        var outputFile = args[1];
        var keyHex = args[2];

        if (keyHex.Length != 64 || !IsHex(keyHex))
        {
            Console.WriteLine("The key must be 64 hexadecimal characters for AES-256.");
            return 1;
        }

        if (string.Equals(Path.GetFullPath(inputFile), Path.GetFullPath(outputFile), StringComparison.OrdinalIgnoreCase))
        {
            Console.WriteLine("The input and output files must be different.");
            return 1;
        }

        // The encrypted file does not carry the IV: store it beside the file.
        var ivHex = Convert.ToHexString(RandomNumberGenerator.GetBytes(16)).ToLowerInvariant();

        await VisioForgeX.InitSDKAsync();

        try
        {
            if (!EncryptorBlock.IsAvailable())
            {
                Console.WriteLine("The GStreamer AES plugin (gstaes) is missing. Add VisioForge.CrossPlatform.Core.Windows.Adds.x64.");
                return 1;
            }

            var settings = new EncryptorDecryptorSettings(keyHex, ivHex)
            {
                Cipher = AESCipher.AES_256
            };

            await using var pipeline = new MediaBlocksPipeline();
            var completed = new TaskCompletionSource<bool>(TaskCreationOptions.RunContinuationsAsynchronously);
            pipeline.OnError += (_, e) =>
            {
                Console.WriteLine("Error: " + e.Message);
                if (e.IsFatal)
                {
                    completed.TrySetResult(false);
                }
            };
            pipeline.OnStop += (_, _) => completed.TrySetResult(true);

            var source = new BasicFileSourceBlock(inputFile);
            var encryptor = new EncryptorBlock(settings);
            var sink = new FileSinkBlock(outputFile, false);

            pipeline.Connect(source.Output, encryptor.Input);
            pipeline.Connect(encryptor.Output, sink.Input);

            if (!await pipeline.StartAsync())
            {
                Console.WriteLine("The encryption pipeline did not start.");
                return 1;
            }

            if (!await completed.Task)
            {
                await pipeline.StopAsync(true);
                return 1;
            }

            await pipeline.StopAsync(true);

            Console.WriteLine("Encrypted: " + outputFile);
            Console.WriteLine("IV (hex): " + ivHex);
            return 0;
        }
        finally
        {
            VisioForgeX.DestroySDK();
        }
    }

    private static bool IsHex(string value)
    {
        foreach (char c in value)
        {
            if (!char.IsAsciiHexDigit(c))
            {
                return false;
            }
        }

        return true;
    }
}
```

Run it from the project folder:

```powershell
dotnet run -- "C:\media\lecture.mp4" "C:\media\lecture.enc" "<64-hex-key-from-step-1>"
```

`BasicFileSourceBlock` reads the file as raw bytes and `EncryptorBlock` encrypts that byte stream, so no decoding or re-encoding happens and the input can be any format. Record the IV printed at the end and keep it beside the file: the key decrypts the ciphertext, and the IV is needed to restore the first 16-byte MP4 header block correctly. To protect a new recording, record it normally and run this pass over the finished file, or use the recording-time encryption of the classic engines in the next section.

## Step 3: Play encrypted video in your WPF app by decrypting on the fly

Put a `VideoView` control in the WPF window. It lives in the `VisioForge.Core.UI.WPF` namespace in the `VisioForge.Core` assembly; WPF needs no extra UI package:

```xml
<Window x:Class="MyEncryptedPlayer.MainWindow"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        xmlns:wpf="clr-namespace:VisioForge.Core.UI.WPF;assembly=VisioForge.Core"
        Title="Encrypted Player" Width="960" Height="540"
        Loaded="Window_Loaded" Closing="Window_Closing">
    <Grid>
        <wpf:VideoView x:Name="VideoView1" />
    </Grid>
</Window>
```

This helper class builds the playback pipeline: source file, AES-256 decryptor with the same key and IV, queue, decoder, and the video and audio renderers. `DecodeBinBlock` is what parses the decrypted MP4 bytes and decodes H.264 and AAC; the H.264 and AAC decoders come with `Core.Windows.x64` and `Libav.Windows.x64` adds codecs beyond them, while the AES plugin still needs `Adds.x64`.

<!-- vf-compile -->
```csharp
using System;
using System.Threading.Tasks;
using VisioForge.Core.MediaBlocks;
using VisioForge.Core.MediaBlocks.AudioRendering;
using VisioForge.Core.MediaBlocks.Sources;
using VisioForge.Core.MediaBlocks.Special;
using VisioForge.Core.MediaBlocks.VideoRendering;
using VisioForge.Core.Types;
using VisioForge.Core.Types.X.Special;

public static class EncryptedPlayback
{
    public static bool IsAvailable => DecryptorBlock.IsAvailable() && DecodeBinBlock.IsAvailable();

    public static bool IsValidKeyHex(string value) => IsHex(value, 64);

    public static bool IsValidIvHex(string value) => IsHex(value, 32);

    public static MediaBlocksPipeline Create(IVideoView videoView, string encryptedFile, string keyHex, string ivHex)
    {
        if (!IsValidKeyHex(keyHex))
        {
            throw new ArgumentException("The AES-256 key must be 64 hexadecimal characters.", nameof(keyHex));
        }

        if (!IsValidIvHex(ivHex))
        {
            throw new ArgumentException("The IV must be 32 hexadecimal characters.", nameof(ivHex));
        }

        var pipeline = new MediaBlocksPipeline();
        var settings = new EncryptorDecryptorSettings(keyHex, ivHex)
        {
            Cipher = AESCipher.AES_256
        };

        var source = new BasicFileSourceBlock(encryptedFile);
        var decryptor = new DecryptorBlock(settings);
        var queue = new QueueBlock();
        var decodeBin = new DecodeBinBlock();
        var videoRenderer = new VideoRendererBlock(pipeline, videoView);
        var audioRenderer = new AudioRendererBlock();

        pipeline.Connect(source.Output, decryptor.Input);
        pipeline.Connect(decryptor.Output, queue.Input);
        pipeline.Connect(queue.Output, decodeBin.Input);
        pipeline.Connect(decodeBin.VideoOutput, videoRenderer.Input);
        pipeline.Connect(decodeBin.AudioOutput, audioRenderer.Input);

        return pipeline;
    }

    private static bool IsHex(string value, int length)
    {
        if (value == null || value.Length != length)
        {
            return false;
        }

        foreach (char c in value)
        {
            if (!char.IsAsciiHexDigit(c))
            {
                return false;
            }
        }

        return true;
    }
}
```

`DecryptorPlayerBlock` combines the same four blocks (file source, decryptor, queue, decoder) into one block, but its constructor creates its `DecryptorBlock` with `new EncryptorDecryptorSettings(key: key, iv: iv)`, whose cipher is the default `AESCipher.AES_128`. For an AES-256 file, keep the composite out of the chain and connect `DecryptorBlock` with `Cipher = AESCipher.AES_256` yourself as above.

The window code starts the pipeline and handles errors. `PlayEncryptedAsync` stops and disposes any previous pipeline first; `StopPlaybackAsync` is what a Stop button calls:

```csharp
using System;
using System.Threading.Tasks;
using System.Windows;
using VisioForge.Core;
using VisioForge.Core.MediaBlocks;

namespace MyEncryptedPlayer
{
    public partial class MainWindow : Window
    {
        private MediaBlocksPipeline _pipeline;
        private bool _loading;
        private bool _closeAfterInit;

        private async void Window_Loaded(object sender, RoutedEventArgs e)
        {
            _loading = true;
            try
            {
                await VisioForgeX.InitSDKAsync();
            }
            finally
            {
                _loading = false;
            }

            if (_closeAfterInit)
            {
                Close();
            }
        }

        private async Task PlayEncryptedAsync(string encryptedFile, string keyHex, string ivHex)
        {
            if (!EncryptedPlayback.IsValidKeyHex(keyHex) || !EncryptedPlayback.IsValidIvHex(ivHex))
            {
                MessageBox.Show("The AES-256 key must be 64 hex characters and the IV 32 hex characters.");
                return;
            }

            if (!EncryptedPlayback.IsAvailable)
            {
                MessageBox.Show("The GStreamer AES plugin or decodebin3 is missing. The AES plugin is in VisioForge.CrossPlatform.Core.Windows.Adds.x64; decodebin3 is in VisioForge.CrossPlatform.Core.Windows.x64.");
                return;
            }

            if (_pipeline != null)
            {
                await _pipeline.StopAsync(true);
                await _pipeline.DisposeAsync();
            }

            _pipeline = EncryptedPlayback.Create(VideoView1, encryptedFile, keyHex, ivHex);
            _pipeline.OnError += (_, e) =>
            {
                if (e.IsFatal)
                {
                    Dispatcher.BeginInvoke(new Action(() => MessageBox.Show(e.Message)));
                }
            };

            if (!await _pipeline.StartAsync())
            {
                MessageBox.Show("Playback could not start. Check that the key and IV match the file.");
            }
        }

        private async Task StopPlaybackAsync()
        {
            if (_pipeline != null)
            {
                await _pipeline.StopAsync(true);
                await _pipeline.DisposeAsync();
                _pipeline = null;
            }
        }

        private void Window_Closing(object sender, System.ComponentModel.CancelEventArgs e)
        {
            if (_loading)
            {
                e.Cancel = true;
                _closeAfterInit = true;
                return;
            }

            if (_pipeline != null)
            {
                _pipeline.Stop(true);
                _pipeline.Dispose();
                _pipeline = null;
            }

            VisioForgeX.DestroySDK();
        }
    }
}
```

Call `PlayEncryptedAsync(fileName, keyHex, ivHex)` with the key your app has loaded; for example, from a button that reads the encrypted file path and the IV stored next to it. `EncryptedPlayback.Create` checks that the key is 64 hex characters and the IV is 32 hex characters before creating any block, so a wrong value throws an `ArgumentException` before the pipeline is built. The decryptor must have the same cipher, key and IV as the encryptor. A wrong key produces garbage that `DecodeBinBlock` rejects, while a wrong IV corrupts the first 16-byte block (the MP4 header), so `StartAsync` fails or playback stops with an error.

Play encrypted files from the start and do not expose a seek bar in this pipeline. In a test with a 10-second H.264/AAC MP4 encrypted by `EncryptorBlock`, both a faststart and a moov-at-end `.enc` played from the beginning, but calling `Position_SetAsync(TimeSpan.FromSeconds(6))` during playback delivered no frames after the seek, left the reported position at 0, and raised `Cipher finalization failed` from `aesdec`.

## What a copied or stolen `.enc` file looks like

The encrypted file is the entire MP4 byte stream encrypted with AES-256-CBC, with nothing else in front of it. Its first bytes are ciphertext, not the `ftyp` box a player expects, so Windows Media Player, VLC, browsers and video editors reject it as an unknown file; opening it in a hex editor shows random-looking bytes, not `ftyp` or `moov`. Its size is close to the original MP4, and the file alone carries neither key nor IV.

| What happens | Result |
|---|---|
| Someone copies `lecture.enc` to another PC and opens it in VLC, Media Player, or a browser | Fails: the file has no MP4 header, only ciphertext |
| Someone gets the `.enc` and tries a different key | Garbage output; decryption and decoding fail |
| Someone gets the `.enc` and tries a different IV | Only the first 16 bytes (the MP4 header block) are wrong, so the file does not open; the rest still decrypts with the right key |
| Someone opens your WPF app and plays the file | Works, because your app holds the key and the IV stored beside the file |
| Someone records the screen while your app plays | Not prevented; the video is visible on screen and in memory at that point |
| Someone reverse-engineers your app | Can recover a key stored in the binary or sent to it; use per-user keys from your server if this matters |

## Encrypt with the classic Windows engines

If your app already uses the classic DirectShow engines (`VideoEditCore`, `VideoCaptureCore`, `MediaPlayerCore`), you can also encrypt with AES-256 there. This path is Windows x86/x64 only (the encryptor and decryptor filters have no ARM64 build), and the v9 filters are the licensed Video Encryption SDK components: pass the Video Encryption SDK license key in `Encryption_LicenseKey` (or the `licenseKey` argument of `FastEncrypt_Start`); without it the filters run in trial mode. On Windows, the filters ship in `VisioForge.DotNet.Core.Redist.Base.x64` for x64 apps (`VisioForge.DotNet.Core.Redist.Base.x86` for x86); `MP4Output` and the `VideoCaptureCore` MP4 output also need the H.264/AAC encoders and MP4 muxer from `VisioForge.DotNet.Core.Redist.MP4.x64` (`.x86` for 32-bit apps); `FastEncrypt_Start` reads MP4 input through the FFMPEG Source from `VisioForge.DotNet.Core.Redist.FFMPEG.x64` (`.x86` for 32-bit apps), and the input must contain H.264 video and/or AAC or PCM audio. `ErrorsEventArgs.IsFatal` is set only for Media Blocks pipeline errors; classic engine errors report `false`, so the samples below stop on any Error-level `OnError`.

### Encrypt a file without re-encoding

`FastEncrypt_Start` encrypts an existing H.264/AAC file by stream copy. Set `v9: true` for AES-256 (`false` selects the AES-128 v8 filters); completion arrives through `OnStop` (the `OnProgress` event is not raised on this path, so poll `FastEncrypt_GetProgress()` for a progress bar), and `FastEncrypt_Stop` stops the job. Keep the editor alive until `OnStop` fires:

<!-- vf-compile -->
```csharp
using System;
using System.Threading.Tasks;
using VisioForge.Core.Types;
using VisioForge.Core.Types.Output;
using VisioForge.Core.VideoEdit;

string licenseKey = Environment.GetEnvironmentVariable("VF_ENCRYPTION_LICENSE") ?? string.Empty;
string inputFile = @"C:\media\lecture.mp4";
string outputFile = @"C:\media\lecture.enc";
string key = "your-password-or-key-file";

using var editor = new VideoEditCore();
var completed = new TaskCompletionSource<bool>();
editor.OnStop += (_, _) => completed.TrySetResult(true);
editor.OnError += (_, e) =>
{
    Console.WriteLine("Error: " + e.Message);
    if (e.Level == DebugLevel.Error)
    {
        completed.TrySetResult(false);
    }
};

if (editor.FastEncrypt_Start(inputFile, outputFile, EncryptionKeyType.String, key, v9: true, licenseKey: licenseKey))
{
    await completed.Task;
}
```

`EncryptionKeyType.String` passes a password string directly; `EncryptionKeyType.File` reads a file and hashes its bytes with SHA-256, and `EncryptionKeyType.Binary` hashes a `byte[]` with SHA-256. Use the same type and value when playing the file.

### Encrypt while converting or recording

For the re-encoding path, set the properties on `MP4Output` and choose `EncryptionMode.V9_AES256`. `VideoEditCore` converts to it; the sample adds the audio stream only when the input has one (as the File Encryptor demo does), and `StartAsync` returns once the graph has started, so wait for `OnStop` before disposing the editor:

<!-- vf-compile -->
```csharp
using System;
using System.Threading.Tasks;
using VisioForge.Core.MediaInfo;
using VisioForge.Core.Types;
using VisioForge.Core.Types.Output;
using VisioForge.Core.Types.VideoEdit;
using VisioForge.Core.VideoEdit;

string licenseKey = Environment.GetEnvironmentVariable("VF_ENCRYPTION_LICENSE") ?? string.Empty;
string inputFile = @"C:\media\lecture.mp4";
string outputFile = @"C:\media\lecture.enc";
string key = "your-password-or-key-file";

var mediaInfo = new MediaInfoReader();
mediaInfo.Filename = inputFile;
mediaInfo.ReadFileInfo(true);

var mp4 = new MP4Output
{
    Encryption = true,
    Encryption_Mode = EncryptionMode.V9_AES256,
    Encryption_Format = EncryptionFormat.MP4_H264_SW_AAC,
    Encryption_KeyType = EncryptionKeyType.String,
    Encryption_Key = key,
    Encryption_LicenseKey = licenseKey
};

using var editor = new VideoEditCore();
var completed = new TaskCompletionSource<bool>();
bool started = false;
editor.OnStop += (_, _) => completed.TrySetResult(true);
editor.OnError += (_, e) =>
{
    Console.WriteLine("Error: " + e.Message);
    if (started && e.Level == DebugLevel.Error)
    {
        completed.TrySetResult(false);
    }
};

editor.Input_Clear_List();
editor.Input_AddVideoFile(inputFile);
if (mediaInfo.AudioStreams.Count > 0)
{
    editor.Input_AddAudioFile(inputFile, inputFile);
}
editor.Output_Filename = outputFile;
editor.Output_Format = mp4;
editor.Mode = VideoEditMode.Convert;
if (await editor.StartAsync())
{
    started = true;
    await completed.Task;
}
```

`VideoEditCore` with `MP4Output` encrypts through the H.264 and AAC encoders, so the output is a fresh encrypted MP4 stream independent of the input codecs. In `VideoCaptureCore`, assign the same `MP4Output` to `Output_Format` and set `Output_Filename` to encrypt while recording. This encryption is not available with Media Foundation outputs; use the `MP4Output` path shown here.

### Play an encrypted file in the classic player

`MediaPlayerCore` plays `.enc` files with `MediaPlayerSourceMode.Encrypted_File_DS`. Set the key on the player before you add the file; the player picks the matching v8 (AES-128) or v9 (AES-256) decryptor itself, and playback fails when the key is wrong:

<!-- vf-compile -->
```csharp
using System.Threading.Tasks;
using VisioForge.Core.MediaPlayer;
using VisioForge.Core.Types;
using VisioForge.Core.Types.MediaPlayer;
using VisioForge.Core.Types.Output;

public static class ClassicEncryptedPlayback
{
    public static MediaPlayerCore Create(IVideoView videoView, string key)
    {
        var player = new MediaPlayerCore(videoView);
        player.Source_Mode = MediaPlayerSourceMode.Encrypted_File_DS;
        player.Encryption_KeyType = EncryptionKeyType.String;
        player.Encryption_Key = key;
        return player;
    }

    public static async Task PlayAsync(MediaPlayerCore player, string encryptedFile)
    {
        player.Playlist_Add(encryptedFile);
        await player.PlayAsync();
    }
}
```

Keep the `MediaPlayerCore` instance alive for the duration of playback and dispose it when the window closes; `PlayAsync` returns once the file has opened and playback has started. For a `byte[]` or key file instead of a string, set `Encryption_KeyType` to `Binary` or `File` and assign the matching `Encryption_Key` value.

## Demos

- **[File Encryptor](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Video%20Edit%20SDK/WPF/CSharp/File%20Encryptor)** — WPF app that encrypts a file with `VideoEditCore.FastEncrypt_Start` (`v9: true`, AES-256) or re-encodes into `MP4Output` with `VideoEditCore`.
- **[Media Player SDK .NET Main Demo](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Player%20SDK/WPF/CSharp/Main%20Demo)** — WPF player with the `Encrypted_File_DS` source mode, key types and encrypted playback.
- **[Simple Player Demo WPF](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Blocks%20SDK/WPF/CSharp/Simple%20Player%20Demo%20WPF)** — plain Media Blocks WPF player that shows the same `VideoRendererBlock` and `VideoView` wiring; add `DecryptorBlock` from Step 3 to play encrypted files with Media Blocks.

## See also

- [Special Media Blocks](../../mediablocks/Special/index.md) — reference for `EncryptorBlock`, `DecryptorBlock` and `DecryptorPlayerBlock`.
- [Video Encryption SDK (DirectShow)](../../../directshow/video-encryption-sdk/index.md) — the native encryptor and decryptor filters and examples; [interface reference](../../../directshow/video-encryption-sdk/interface-reference.md) for `IVFCryptoConfig`.
- [Installation](../../install/index.md) — NuGet packages and native redistributables.
- [Windows on ARM64](windows-arm64.md) — which classic filters have no ARM64 build.
