---
title: AC-3, E-AC-3 and DTS Passthrough on Android in C# .NET
description: Send Dolby Digital, Dolby Digital Plus and DTS audio undecoded over HDMI to an AV receiver or soundbar from Android TV boxes with C# .NET.
sidebar_label: Android Audio Passthrough
order: 8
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
  - HDMI
  - C#
primary_api_classes:
  - MediaPlayerCoreX
  - AudioRendererBlock
  - UniversalSourceSettings
  - AudioPassthroughFormat

---

# AC-3, E-AC-3 and DTS Passthrough on Android

On an Android TV box or stick connected to an AV receiver or soundbar over HDMI, the SDK can send an AC-3 (Dolby Digital), E-AC-3 (Dolby Digital Plus) or DTS track to the receiver undecoded, so the receiver decodes the surround mix itself. Passthrough is off by default; with it off, audio is decoded to PCM as before.

## How it works

- Only formats the device reports are passed through. On Android 13 (API 33) and later the SDK asks the system whether it can play each format in bitstream mode at 32, 44.1 and 48 kHz; on Android 10 to 12 it asks whether it can play each format directly, and only while an HDMI output is connected; on Android 6 to 9 it reads the encodings and sample rates of the HDMI output, which follow the receiver's EDID and the system's surround sound setting.
- A track in a format, or at a sample rate, the device does not report is decoded to PCM and played as usual. Nothing is assumed: a device that reports no format plays everything as PCM.
- The compressed track goes to an Android `AudioTrack` in that encoding and starts in sync with the video.
- Volume and mute do not apply to a track passed through: the receiver sets the level.
- At a playback rate other than 1.0 a track passed through is silent: a receiver plays a bitstream at normal speed only.
- Selecting another audio track (`Audio_Stream_Select`) switches between passthrough and PCM as the new track's format requires.
- Supported formats: AC-3, E-AC-3 and DTS; Dolby TrueHD is decoded. An E-AC-3 track with Dolby Atmos (JOC) is sent as E-AC-3 and a DTS-HD track as DTS: whether the receiver gets the Atmos or HD extension, or only the DTS core, depends on the device.
- Off Android the settings are ignored.

## Media Player SDK

Set `Audio_Passthrough` before `OpenAsync`:

```csharp
// player: a MediaPlayerCoreX bound to the app's VideoView.
player.Audio_Passthrough = true;

await player.OpenAsync(await UniversalSourceSettings.CreateAsync(new Uri(filename)));
await player.PlayAsync();
```

Passthrough needs the plain audio chain. When any of these is set, the player decodes the audio and logs a warning that names the reason:

- an audio effect, `OnAudioVUMeter` or `OnAudioFrameBuffer`;
- an audio processing block or a custom audio output;
- `Audio_OutputBlock`;
- additional audio streams mixed in.

It applies to sources opened through `UniversalSourceSettings`.

## Media Blocks SDK

Turn it on in both the source settings and the audio renderer, and connect the source's audio output straight to the renderer:

```csharp
var pipeline = new MediaBlocksPipeline();

var settings = await UniversalSourceSettings.CreateAsync(new Uri(filename));
settings.AudioPassthrough = true;
var source = new UniversalSourceBlock(settings);

var audioRenderer = new AudioRendererBlock { Passthrough = true };
pipeline.Connect(source.AudioOutput, audioRenderer.Input);

await pipeline.StartAsync();
```

`UniversalSourceBlock` has an audio output per track; when the device reports a passthrough format, each carries its track compressed or as decoded, with no conversion: connect every audio output you use to an `AudioRendererBlock` with `Passthrough` set.

A block between the source and the renderer that processes raw audio (a converter, an effect, a mixer) cannot take a compressed track, so keep only `QueueBlock`s there.

## Checking what the device supports

`AudioRendererBlock.GetSupportedAudioPassthroughFormats()` returns the formats the current output accepts compressed, as `AudioPassthroughFormat` flags (`AC3`, `EAC3`, `DTS`), or `None`:

```csharp
var formats = AudioRendererBlock.GetSupportedAudioPassthroughFormats();
bool dolbyDigital = formats.HasFlag(AudioPassthroughFormat.AC3);
```

The answer can change when the HDMI device or the system's surround sound setting changes; the SDK asks each time a source is opened.

## Device settings

Many Android TV devices expose a **Surround sound** setting (Settings → Display & Sound → Advanced sound settings, or similar). When it is set to **Never**, the device reports no compressed format and everything plays as PCM. **Auto** follows what the receiver declares in its EDID.

## Known limits

- A/V offset: the SDK compensates its own buffering, but not the receiver's decoding delay.
- Long playback: the video follows the receiver's audio clock. If the receiver jumps twice in one playback (it resyncs, for example after an HDMI hiccup), the video stops following it and can drift slowly, by tens of milliseconds over two hours, until playback is paused, seeked or restarted.
- Gaps in the audio timestamps (common in files joined or cut without re-encoding): an AC-3 or E-AC-3 track gets silence for each gap and stays in sync. A gap that comes before the SDK has prepared that silence, at most 2 s into playback, is not filled, and the audio then runs ahead of the video by that gap. A DTS track plays on through the gap, so its audio runs ahead of the video by the gaps passed so far, up to about 0.2 s.
