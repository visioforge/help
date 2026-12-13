---
title: Host VST 3 Audio Plug-ins in a .NET Pipeline with C# .NET
description: Load, control and chain VST 3 audio effect plug-ins — reverb, EQ, compressor, noise suppression — in a C# .NET pipeline with the Media Blocks SDK .NET.
sidebar_label: VST 3 Audio Plug-ins
tags:
  - Media Blocks SDK
  - .NET
  - VST 3
  - Audio
  - C#
primary_api_classes:
  - VST3AudioBlock
  - VST3ParameterInfo
---

# Host VST 3 Audio Plug-ins in a .NET Pipeline with C# .NET

[Media Blocks SDK .NET](https://www.visioforge.com/media-blocks-sdk-net){ .md-button .md-button--primary target="_blank" }

![VST Compatible logo](../AudioProcessing/vst-compatible-logo.webp){ width="120" }

## Overview

VST® 3 is the audio plug-in standard of the DAW world: thousands of effects — reverbs, equalizers, compressors, noise suppression, de-essers, mastering chains — ship as `.vst3` bundles. With the Media Blocks SDK .NET you can put any installed VST 3 effect into a capture, playback or editing pipeline: live microphone, audio file, or the audio track of a video.

The `VST3AudioBlock` hosts one effect. Mono and stereo audio is converted to the plug-in's 32-bit float format and back, the plug-in's latency is compensated so the output stays in sync with video, and the whole graph stays inside the native GStreamer pipeline — no per-sample .NET code.

!!! note "No plug-in is bundled"
    The SDK ships the host, not any effect. The application points the block at a `.vst3` bundle installed on the machine, exactly like a DAW does. Free effects to start with are listed [below](#free-plug-ins-to-try).

What this guide covers:

1. **Load** a plug-in from its bundle and pick an effect when the bundle holds several.
2. **Read and set parameters** — sliders in your own UI, normalized 0.0 to 1.0.
3. **Chain** several effects and **split** the processed audio to speakers and a file.
4. **Save and restore presets** in the standard `.vstpreset` format.
5. **Open the plug-in's editor window** on Windows.
6. **A complete console sample** that processes a file to MP3.

![The VST3 Audio Effects Demo: two effects in the chain, the selected effect's parameters as sliders](vst3-audio-plugins-csharp.webp)

## Prerequisites

- **Packages.** `VisioForge.DotNet.MediaBlocks` plus the platform runtime package — `VisioForge.CrossPlatform.Core.Windows.x64` (or `.arm64`), `VisioForge.CrossPlatform.Core.macOS` + `VisioForge.CrossPlatform.Core.macOS.Adds`, `VisioForge.CrossPlatform.Core.Linux.x64` + `VisioForge.CrossPlatform.Core.Linux.Adds.x64`. The **Adds** package carries the VST 3 host; without it `VST3AudioBlock.IsAvailable()` returns `false`.
- **A VST 3 effect installed on the machine.** Standard folders: `C:\Program Files\Common Files\VST3` on Windows, `/Library/Audio/Plug-Ins/VST3` on macOS, `~/.vst3` or `/usr/lib/vst3` on Linux. The bundle is a folder named `<Effect>.vst3` that holds the binary.
- **Matching architecture.** A native x64 process loads x64 plug-ins only, a native ARM64 process loads ARM64 (or ARM64X) plug-ins only; an x64 plug-in runs in an x64 application, emulated on Windows on Arm. A 32-bit plug-in cannot be loaded by any 64-bit application.
- **SDK initialized:** call `await VisioForgeX.InitSDKAsync()` once at startup.

Check availability before offering the feature in the UI:

```csharp
using VisioForge.Core.MediaBlocks.AudioProcessing;

if (!VST3AudioBlock.IsAvailable())
{
    Console.WriteLine("The VST 3 host is missing: add the VisioForge.CrossPlatform.Core.*.Adds package for this platform.");
}
```

## Load a plug-in

Pass the path of the `.vst3` bundle to the `VST3AudioBlock` constructor. When a bundle holds several effects, `GetClassNames()` lists them and the `classIndex` constructor argument selects one (default `0`).

```csharp
using VisioForge.Core.MediaBlocks.AudioProcessing;

var reverb = new VST3AudioBlock(@"C:\Program Files\Common Files\VST3\DragonflyRoomReverb.vst3");

// A bundle with several effects: list them, then choose one.
var bundle = @"C:\Program Files\Common Files\VST3\SomeCollection.vst3";
string[] effects = new VST3AudioBlock(bundle).GetClassNames();
var second = new VST3AudioBlock(bundle, classIndex: 1);
```

The plug-in itself loads lazily: on the first call that needs it (`GetParameters()`, `GetState()`, `GetClassNames()`), or when the pipeline starts. That way parameters and presets can be read and set **before** playback. A bundle that cannot be loaded — wrong path, a 32-bit plug-in, a missing dependency — makes the pipeline start fail with an error naming the bundle and the cause, and `GetParameters()` returns an empty array with the error logged.

`ClassName` reports the loaded effect's name, `Bypass` passes the audio through unchanged (the plug-in's own bypass parameter when it has one), and both can be used during playback.

## Read and set parameters

`GetParameters()` returns one `VST3ParameterInfo` per plug-in parameter with its current value. All values are **normalized: 0.0 to 1.0** — `Text` and `Units` give the value as the plug-in displays it.

| Field | Meaning |
|---|---|
| `ID` | The key for `GetParameter` and `SetParameter` |
| `Title`, `ShortTitle` | Names for your UI |
| `Units` | Display units, such as `dB` |
| `StepCount` | `0` for a continuous parameter, `1` for a switch, `n + 1` values for a list |
| `DefaultValue` | The plug-in's default, normalized |
| `Flags` | `IsReadOnly`, `IsHidden`, `IsList`, `CanAutomate`, `IsBypass`, … |
| `Value`, `Text` | The current normalized value and its display text |

```csharp
var size = reverb.GetParameters().First(p => p.Title == "Size");
Console.WriteLine($"{size.ID}: {size}");        // for example "3: Size: 12.000000 m"

// A larger room: 0.8 normalized is the plug-in's own range.
reverb.SetParameter(size.ID, 0.8);
double now = reverb.GetParameter(size.ID);      // 0.8
```

- `SetParameter` returns `false` and `GetParameter` returns `-1.0` for an ID the plug-in does not have, or when the plug-in does not load.
- Changes reach the plug-in with the next audio buffer; several changes of one parameter before it collapse into the latest.
- Skip `IsHidden` parameters and ones whose `Value` is `NaN` (a plug-in reports that for a parameter it does not use) when building a slider list — the [demo](#demos) does exactly that.
- While the plug-in's editor window is open, call `GetParameter` and `SetParameter` **on the UI thread**: the plug-in's controller expects a single caller.

Some plug-ins change their parameters by themselves — a preset loaded in their editor, renamed or renumbered parameters, a reload. Subscribe to `ParametersChanged` and read `GetParameters()` again. The event is raised on a thread-pool thread, so marshal to the UI thread before touching controls:

```csharp
reverb.ParametersChanged += (s, e) => Dispatcher.InvokeAsync(() =>
{
    // The parameter list may be different now: rebuild the sliders.
    UpdateParameterSliders();
});
```

## Chain effects and split the audio

Each block has one audio input and one audio output, so a chain is a series of connections: the output of one effect feeds the input of the next. The order is the processing order — noise suppression first, then EQ, then the compressor, then the reverb, for example.

To send the processed audio to several destinations, put a `TeeBlock` after the last effect: each of its outputs feeds one destination — the [demo](#demos) uses one for the speakers plus an MP3 recording. A pad carries a single connection, so connecting an output to one more input replaces the connection it had.

```mermaid
graph LR;
    Source[UniversalSourceBlock or SystemAudioSourceBlock]-->VST1[VST3AudioBlock];
    VST1-->VST2[VST3AudioBlock];
    VST2-->Tee[TeeBlock];
    Tee-->Renderer[AudioRendererBlock];
    Tee-->MP3[MP3OutputBlock];
```

```csharp
var pipeline = new MediaBlocksPipeline();

var denoise = new VST3AudioBlock(@"C:\Program Files\Common Files\VST3\rnnoise.vst3");
var reverb = new VST3AudioBlock(@"C:\Program Files\Common Files\VST3\DragonflyRoomReverb.vst3");

// The chain: input -> denoise -> reverb -> output.
var input = new SystemAudioSourceBlock(micSettings).Output;
pipeline.Connect(input, denoise.Input);
pipeline.Connect(denoise.Output, reverb.Input);

var tee = new TeeBlock(2, MediaBlockPadMediaType.Audio);
var speakers = new AudioRendererBlock(outputDevice);
var recording = new MP3OutputBlock("processed.mp3", new MP3EncoderSettings());
pipeline.Connect(reverb.Output, tee.Input);
pipeline.Connect(tee.Outputs[0], speakers.Input);
pipeline.Connect(tee.Outputs[1], recording.Input);

await pipeline.StartAsync();
```

Effects keep playing while you toggle `Bypass` or move parameters; adding and removing effects means rebuilding the connections, which is done while the pipeline is stopped.

## Save and restore presets

`GetState()` returns the plug-in's whole state as the bytes of a standard `.vstpreset` file — the same format DAWs and other VST 3 hosts read. `SetState(byte[])` restores it. Store the `byte[]` in your settings, a database or a file; the block does not know or care.

```csharp
// Save the current settings.
byte[] preset = reverb.GetState();
if (preset != null)
{
    File.WriteAllBytes("room.vstpreset", preset);
}

// Restore them — before or after the pipeline starts.
if (!reverb.SetState(File.ReadAllBytes("room.vstpreset")))
{
    Console.WriteLine("The plug-in did not accept the preset.");
}
```

`GetState()` returns `null` when the plug-in does not load. `SetState` returns `false` when the plug-in rejects the data, and many plug-ins raise `ParametersChanged` after a successful restore — reread the parameters to refresh your UI. `GetState()` also works before playback: the block loads the plug-in for it.

## Editor window (Windows)

Many effects have an elaborate editor — an EQ curve, a compressor transfer graph — that a plain slider list cannot reproduce. On Windows the plug-in's own editor window can be shown with `ShowEditor()`. What the user changes there reaches the audio exactly like `SetParameter` does, and `GetParameter` reads it back.

```csharp
// WPF: pass the window handle so the editor stays above the application window.
if (!reverb.ShowEditor(new WindowInteropHelper(this).Handle))
{
    // No editor, still loading, or not on the UI thread.
}
```

- Call it on the **UI thread** (WPF, WinForms, WinUI): the window belongs to that thread and needs its message loop. A thread outside a single-threaded apartment gets `false`; an STA thread that runs no message loop gets a window that does not respond.
- `ShowEditor` returns `false` when the plug-in has no editor, when it does not load, while the plug-in reloads itself (try again after `ParametersChanged`), and on **macOS and Linux**, where the editor window is not available — control the plug-in through its parameters there.
- `IsEditorOpen` says whether the window is open; the user can close it at any time. `CloseEditor()` closes it, and disposing the block closes it too.
- While the editor is open, call `GetParameter` and `SetParameter` on the UI thread. Closing or disposing from another thread waits until the UI thread has closed the window — never block the UI thread on that call.

## Latency and A/V sync

Effects that look ahead — limiters, noise suppression, linear-phase EQ — report a processing latency. The block compensates it, so the processed audio stays aligned with the video in the same pipeline: nothing to configure.

The `Latency` property exposes the value in samples (0 until the plug-in has processed audio), for a diagnostics line or a UI hint. Chained effects compensate each one, so a chain stays in sync as a whole.

## A working sample

A complete console program: an audio file goes through the Dragonfly Room Reverb plug-in and is written as MP3. Pass the input and output paths as command-line arguments, or edit the constants. The file is processed as fast as the machine allows: the MP3 output is a file sink, not synchronized to a playback clock.

<!-- vf-compile -->
```csharp
using System;
using VisioForge.Core;
using VisioForge.Core.MediaBlocks;
using VisioForge.Core.MediaBlocks.AudioProcessing;
using VisioForge.Core.MediaBlocks.Sinks;
using VisioForge.Core.MediaBlocks.Sources;
using VisioForge.Core.Types.X.AudioEncoders;
using VisioForge.Core.Types.X.Sources;

await VisioForgeX.InitSDKAsync();
await using var pipeline = new MediaBlocksPipeline();
pipeline.OnError += (_, e) => Console.WriteLine(e.Message);

var input = args.Length > 0 ? args[0] : "input.mp3";
var output = args.Length > 1 ? args[1] : "output.mp3";

// The file source: its audio pad feeds the effect chain.
var source = new UniversalSourceBlock(await UniversalSourceSettings.CreateAsync(input, renderVideo: false, renderAudio: true));

// Any installed .vst3 bundle. Dragonfly Room Reverb is a free reverb for Windows, macOS and Linux.
var reverb = new VST3AudioBlock(@"C:\Program Files\Common Files\VST3\DragonflyRoomReverb.vst3");
pipeline.Connect(source.AudioOutput, reverb.Input);

// The processed audio goes to the MP3 encoder.
var mp3 = new MP3OutputBlock(output, new MP3EncoderSettings());
pipeline.Connect(reverb.Output, mp3.Input);

// The plug-in loads here, before playback: read its name and set a parameter.
var parameters = reverb.GetParameters();
Console.WriteLine($"Effect: {reverb.ClassName}, {parameters.Length} parameters");
var size = Array.Find(parameters, p => p.Title == "Size");
if (size != null)
{
    reverb.SetParameter(size.ID, 0.8);
}

if (!await pipeline.StartAsync())
{
    return;
}

// The end of the file stops the pipeline and finalizes the MP3.
await pipeline.WaitForStopAsync();
Console.WriteLine($"Written {output}");
```

## Platform support and limits

| Platform | Supported | Notes |
|---|---|---|
| Windows x64 | Yes | `VisioForge.CrossPlatform.Core.Windows.Adds.x64` |
| Windows ARM64 | Yes | `VisioForge.CrossPlatform.Core.Windows.Adds.arm64` |
| macOS (Apple Silicon) | Yes | `VisioForge.CrossPlatform.Core.macOS.Adds` |
| Linux x64 | Yes | `VisioForge.CrossPlatform.Core.Linux.Adds.x64`; system GStreamer 1.22 or newer |
| Windows x86, Linux ARM64 | No | no VST 3 host build for these targets |
| iOS, Android | No | not supported |

- **Mono and stereo only.** The audio is converted to the plug-in's 32-bit float format and back. A plug-in that switches during playback to a channel layout the stream cannot carry stops the pipeline with an error naming the cause.
- **The sample rate and channel layout are negotiated** with the plug-in when the pipeline starts; there is nothing to configure.
- **The editor window is Windows-only** for now; on macOS and Linux control the plug-in through its parameters.
- **The plug-in architecture must match the process** — see [Prerequisites](#prerequisites).

## Free plug-ins to try

None of these are bundled with the SDK — they are separate downloads, each from its own author, with its own licence (several are GPL/AGPL). Take the 64-bit VST3 build:

- [RNNoise](https://github.com/werman/noise-suppression-for-voice/releases) — noise suppression for voice and microphones.
- [ZL Equalizer 2](https://github.com/ZL-Audio/ZLEqualizer/releases) — dynamic equalizer and de-esser.
- [ZL Compressor](https://github.com/ZL-Audio/ZLCompressor/releases) — compressor.
- [Dragonfly Reverb](https://github.com/michaelwillis/dragonfly-reverb/releases) — room, hall and plate reverbs.
- [Airwindows Consolidated](https://github.com/baconpaul/airwin2rack/releases/tag/DAWPlugin) — a large collection with limiters, de-essers and mastering tools.

Copy the unpacked `<Effect>.vst3` bundle to the VST 3 folder of your platform (`C:\Program Files\Common Files\VST3` on Windows).

## Demos

- **[VST3 Audio Effects Demo](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Blocks%20SDK/WPF/CSharp/VST3%20Audio%20Effects%20Demo)** (WPF, Windows) — plays a microphone or an audio file through a chain of up to four plug-ins with bypass, parameter sliders and the editor window for each, to the speakers and optionally to an MP3 file.
- **[vst3-short-console](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Blocks%20SDK/_VideoTutorials/vst3-short-console)** (console, Windows x64) — records a microphone through RNNoise to an MP3 file until Enter is pressed; the shortest complete program.

## Video tutorial

The video runs a live microphone through four effects in the VST3 Audio Effects Demo — RNNoise removes the room noise, Airwindows DeBess tames the sibilance, Dragonfly Room Reverb adds a small room, Airwindows ClipOnly3 keeps the peaks safe — each with a bypass switch, parameter sliders and its own editor window, and records the result to MP3.

<div class="video-wrapper">
  <iframe src="https://www.youtube.com/embed/x3Hsd4z-5Ts?controls=1" frameborder="0" allowfullscreen></iframe>
</div>

## Troubleshooting and FAQ

**`IsAvailable()` returns `false`.** The VST 3 host is not on the load path: add the Adds runtime package for this platform and architecture (`VisioForge.CrossPlatform.Core.Windows.Adds.x64`, `.arm64`, `macOS.Adds`, `Linux.Adds.x64`), and check that the process loads the same SDK build.

**`GetParameters()` returns an empty array and the pipeline fails at start.** The bundle did not load:
- check the path — it is the `.vst3` **folder**, for example `C:\Program Files\Common Files\VST3\DragonflyRoomReverb.vst3`;
- check the architecture — a 64-bit application needs a 64-bit plug-in, a native ARM64 process needs an ARM64 one;
- check that it is an **audio effect** (VST 3 effect, not an instrument) — instruments have no audio input and do not load here.

**`GetClassNames()` returns an empty list.** The bundle cannot be inspected: wrong path or a plug-in with a missing dependency. Some plug-ins need their vendor's redistributable runtime installed.

**No sound, or the effect does nothing.** Check `Bypass` (it may be on), then the parameter values — a read-only (`IsReadOnly`) parameter is reported by the plug-in and cannot be set. Both `GetParameter` and `GetClassNames` also return a "not found" value when the plug-in did not load.

**The editor does not open (`ShowEditor` returns `false`).** It is Windows-only; the plug-in may have no editor; the plug-in may be reloading itself — retry after the `ParametersChanged` event; and the call must be on the UI thread of a message loop.

**The parameter sliders do not move when the user loads a preset in the editor.** Subscribe to `ParametersChanged` and reread `GetParameters()`; the event is raised on a thread-pool thread, so marshal to the UI thread.

**The pipeline stops with a channel layout error during playback.** The plug-in switched to a layout the stream cannot carry (for example mono to surround). Keep the plug-in on a mono or stereo layout.

**A preset from a DAW does not restore.** The `.vstpreset` must come from the same plug-in (same vendor, ID and version); some plug-ins also validate the chunk version.

## See also

- [Audio Processing — VST® 3 Plug-in Host](../AudioProcessing/index.md#vst-3-plug-in-host) — the block reference: every member, events and the block's place in the pipeline.
- [Audio Processing blocks](../AudioProcessing/index.md) — the other audio effects, mixers and renderers.
- [Media Blocks SDK .NET — Getting Started](../GettingStarted/index.md) — packages, initialization and the first pipeline.

---

VST is a registered trademark of Steinberg Media Technologies GmbH.
