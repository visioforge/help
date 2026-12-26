---
title: Dolby and DTS Audio Only Through the Device in C# .NET
description: Decode AC-3, E-AC-3, TrueHD and DTS tracks only with the device's own decoder or pass them through, never with the SDK's software decoders.
sidebar_label: Dolby/DTS Device Decoding
order: 9
tags:
  - Media Player SDK
  - Media Blocks SDK
  - .NET
  - MediaPlayerCoreX
  - MediaBlocksPipeline
  - Android
  - GStreamer
  - Playback
  - Audio
  - AC-3
  - E-AC-3
  - DTS
  - C#
primary_api_classes:
  - VisioForgeX
  - MediaPlayerCoreX
  - UniversalSourceBlock
  - UniversalDecoderBlock

---

# Dolby and DTS Audio Only Through the Device

With `VisioForgeX.DolbyDtsDeviceDecodeOnly` on, Dolby/DTS tracks are decoded only by the device or passed through. The SDK's own software decoders for AC-3, E-AC-3, TrueHD and DTS are never used. The mode is off by default; with it off, these tracks are decoded as before.

The mode also overrides any rank your application gives a software Dolby/DTS decoder: even when one is ranked higher, it is not used.

## Turning it on

Set the property once, before or after `InitSDK`. It applies to every pipeline built from then on:

```csharp
VisioForgeX.DolbyDtsDeviceDecodeOnly = true;
VisioForgeX.InitSDK();
```

## What happens to a Dolby or DTS track

- **Android:** an AC-3 or E-AC-3 track is decoded by the device's own MediaCodec decoder when the device has one. Many Android TV boxes and some phones do; the SDK uses only what the device reports. Android has no MediaCodec path in the SDK for DTS or TrueHD.
- **Passthrough:** with [audio passthrough](android-audio-passthrough.md) on, a track the receiver accepts is sent to it undecoded, as before.
- **macOS, Mac Catalyst, iOS and tvOS:** an AC-3 or E-AC-3 track in mono, stereo or 5.1 is decoded by the system's AudioToolbox decoder. With `UniversalSourceBlock` (and `MediaPlayerCoreX`), a track with another channel layout, such as 5.0, is not played and is reported as described below. A 7.1 E-AC-3 track plays its 5.1 core in MP4 and MPEG-TS files. In MKV files it plays the same way on tvOS and is not played on macOS, Mac Catalyst and iOS. AC-3 itself has no 7.1. TrueHD and DTS tracks are unsupported there.
- **Windows and Linux:** the SDK has no system decoder path for these formats yet, so every Dolby and DTS track is unsupported there.
- **Otherwise the track is not played.** Other tracks of the file, such as video or an AAC track, play as usual.

## How an unsupported track is reported

The message names the format and the reason:

```text
AC-3 audio track is not played: VisioForgeX.DolbyDtsDeviceDecodeOnly is on and this device has no system decoder for it (caps: audio/x-ac3, ...)
```

- `UniversalSourceBlock` (which `MediaPlayerCoreX` plays through), `UniversalDemuxDecoderBlock` and `UniversalDecoderBlock` raise it through the pipeline's `OnError` event and leave the track out.
- When the file has no other audio or video stream, its media information still lists the track with its format; a raw AC-3 or DTS file and an AVI give no channels or sample rate for it, and a live stream is not covered. `UniversalSourceBlock` reports the message and the playback ends, because there is nothing left to play.
- `MediaPlayerCoreX` with `StreamSourceSettings` or `HTTPSourceSettings`, and `DecodeBinBlock`, play the first audio track that can be decoded, and the video plays either way. `OnError` names the refused track when it comes first in the file; a refused track after the one that plays is not reported.
- `UniversalSourceBlockMini` leaves the track out, as it does for any track without a decoder.

## What the mode does not cover

- The Windows DirectShow engines (`MediaPlayerCore`, `VideoCaptureCore`, `VideoEditCore`) with their VLC and FFmpeg sources: those decode inside their own libraries.
- A decoder element your application creates by name, for example in a custom pipeline.
