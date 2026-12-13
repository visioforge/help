---
title: "Guide to a Live Multi-Camera Switcher in C# and .NET"
description: "Build a live multi-camera switcher in C#: NDI, RTSP and DeckLink cameras in a multiview, a cut with audio following video, SDI output and MP4 recording."
sidebar_label: Multi-Camera Switcher
tags:
  - Media Blocks SDK
  - .NET
  - Windows
  - Live Video Compositor
  - NDI
  - RTSP
  - DeckLink
  - C#
primary_api_classes:
  - LiveVideoCompositor
  - LVCVideoAudioInput
  - VideoMixerStream
  - DecklinkVideoAudioSinkBlock
  - MP4OutputBlock
---

# Multi-Camera Switcher in C# .NET

[Media Blocks SDK .NET](https://www.visioforge.com/media-blocks-sdk-net){ .md-button .md-button--primary target="_blank" }

This guide builds a live switcher on the [Live Video Compositor](../LiveVideoCompositor/index.md) (LVC): up to four
cameras - NDI senders, RTSP cameras and a DeckLink input - each in its own multiview tile, and one of them on program.
A click on a tile cuts to that camera, and its audio follows the cut. The program goes to a DeckLink SDI output, the
speakers and an MP4 file at the same time, and a camera that drops off the network holds its last frame instead of
flashing black. It is the multiview and program of a hardware switcher, or of OBS Studio's studio mode, inside your
own C# application.

![The Multi-Camera Switcher Demo: four RTSP camera tiles on the left - an aerial view of a carpark and freeway, the main concourse of Grand Central, traffic on a rainy night and a busy street junction - and camera 2 on program on the right with a red tally border; the SDI program out is set to DeckLink Duo (2)](multi-camera-switcher-csharp.webp)

```mermaid
graph LR;
    NDI[NDI cameras]-->Mixer[LVC mixer];
    RTSP[RTSP camera]-->Mixer;
    SDIIn[DeckLink input]-->Mixer;
    NDI-->Tiles[Multiview tiles];
    RTSP-->Tiles;
    SDIIn-->Tiles;
    Mixer-->Program[Program view];
    Mixer-->SDIOut[DeckLink SDI out];
    Mixer-->MP4[MP4 recording];
    Mixer-->Speakers;
```

Every camera is a full-frame input of one compositor. The cut does not rebuild anything: it makes the chosen camera
opaque and the others transparent, so it is instant, and every output - SDI, recording, preview - switches together.

## Requirements

- Windows 10 or 11 and a WPF project; the demo targets `net10.0-windows`.
- NuGet packages: `VisioForge.DotNet.MediaBlocks`, `VisioForge.CrossPlatform.Core.Windows.x64` and
  `VisioForge.CrossPlatform.Libav.Windows.x64`.
- Cameras: any mix of NDI senders on the network, RTSP cameras and Blackmagic DeckLink inputs. For SDI output, a
  DeckLink card with an output (the Desktop Video driver installed).

[Download the free trial](https://www.visioforge.com/media-blocks-sdk-net?from=multi-camera-switcher-guide#download)
to run the demo without a license.

## Step 1: Create the compositor

A 1920x1080, 25 fps compositor with audio, the program audio on the default speakers, and a program monitor. The
frame rate matches the SDI mode of step 4.

```csharp
var settings = new LiveVideoCompositorSettings(1920, 1080, VideoFrameRate.FPS_25)
{
    AudioEnabled = true,

    // The program audio on the default speakers.
    AudioOutput = new AudioRendererBlock(),

    // A camera that stops sending keeps its last frame for 30 seconds, then turns black.
    InputFrameHoldTimeout = TimeSpan.FromSeconds(30)
};

_compositor = new LiveVideoCompositor(settings);

// The program monitor: the composed output.
await _compositor.Output_AddAsync(new LVCVideoViewOutput("Program", _compositor, ProgramView, autostart: true));
```

`InputFrameHoldTimeout` is explained in step 6.

## Step 2: Add the cameras and the multiview

Each camera is a full-frame input. Its `VideoView` property shows the camera's own picture in a multiview tile, before
the mixer, so every tile stays live whatever is on program.

An NDI sender and an RTSP camera report their format themselves: `NDISourceSettings.CreateAsync` and
`RTSPSourceSettings.CreateAsync` read it from the stream. A camera that sends audio becomes an `LVCVideoAudioInput`,
one without audio an `LVCVideoInput`.

```csharp
// An NDI sender found on the network.
var ndiSources = await DeviceEnumerator.Shared.NDISourcesAsync();
var ndi = await NDISourceSettings.CreateAsync(new ContextX(), ndiSources[0]);
var camera1 = CreateInput("Camera 1", new NDISourceBlock(ndi), ndi.GetInfo(), View1);

// An RTSP camera.
var rtsp = await RTSPSourceSettings.CreateAsync(new Uri("rtsp://192.168.1.45:8554/camera"), null, null, audioEnabled: true);
var camera2 = CreateInput("Camera 2", new RTSPSourceBlock(rtsp), rtsp.GetInfo(), View2);
```

```csharp
// A network camera's format is read from the stream itself. One with audio becomes a video+audio input.
private LVCInput CreateInput(string name, MediaBlock source, MediaFileInfo info, VideoView preview)
{
    if (info == null || info.VideoStreams.Count == 0)
    {
        Log($"{name}: the source sends no video.");
        source.Dispose();
        return null;
    }

    if (info.AudioStreams.Count > 0)
    {
        return new LVCVideoAudioInput(name, _compositor, source, info.GetVideoInfo(), info.GetAudioInfo(), FullFrame, autostart: true)
        {
            VideoView = preview
        };
    }

    return new LVCVideoInput(name, _compositor, source, info.GetVideoInfo(), FullFrame, autostart: true)
    {
        VideoView = preview
    };
}
```

A DeckLink input runs in a mode you choose. Its embedded audio is the audio half of the same sub-device: match the
two by `PersistentID`, because the device numbers of the video and audio lists do not always agree.

```csharp
var mode = DecklinkMode.HD1080p25;
var video = new DecklinkVideoSourceSettings(device) { Mode = mode };

var audioDevice = (await DeviceEnumerator.Shared.DecklinkAudioSourcesAsync()).FirstOrDefault(x => x.PersistentID == device.PersistentID);
var audio = audioDevice != null ? new DecklinkAudioSourceSettings(audioDevice) : new DecklinkAudioSourceSettings(device.DeviceNumber);

mode.GetVideoInfoFromMode(out var width, out var height, out var frameRate);
var audioInfo = new AudioInfoX(audio.Format.ToFormat(), audio.SampleRate, (int)audio.Channels);

var camera3 = new LVCVideoAudioInput("Camera 3", _compositor, new DecklinkVideoAudioSourceBlock(video, audio),
    new VideoFrameInfoX(width, height, frameRate), audioInfo, FullFrame, autostart: true)
{
    VideoView = View3
};
```

`device` is one of `await DeviceEnumerator.Shared.DecklinkVideoSourcesAsync()`. Add every camera with
`Input_AddAsync` before `StartAsync`, then start the compositor. `Input_AddAsync` takes the input's own type, and
`CreateInput` returns the common base `LVCInput`, so a small helper casts it back:

```csharp
// Input_AddAsync has one overload per input type, so a camera typed as LVCInput is cast to its own type.
private Task<bool> AddInputAsync(LVCInput input)
{
    return input is LVCVideoAudioInput videoAudio
        ? _compositor.Input_AddAsync(videoAudio)
        : _compositor.Input_AddAsync((LVCVideoInput)input);
}
```

```csharp
// _cameras, a LVCInput[4] field, keeps the cameras that made it in; Cut in step 3 switches between them.
var cameras = new[] { camera1, camera2, camera3 };
for (var i = 0; i < cameras.Length; i++)
{
    // null: the source sent no video (CreateInput logged it).
    if (cameras[i] == null)
    {
        continue;
    }

    if (await AddInputAsync(cameras[i]))
    {
        _cameras[i] = cameras[i];
    }
    else
    {
        // The compositor refused the camera: free its source.
        cameras[i].Dispose();
    }
}

await _compositor.StartAsync();
```

`FullFrame` is `new Rect(0, 0, 1920, 1080)`: every camera covers the whole program frame, scaled to fit.

## Step 3: Cut to a camera, with the audio following

The cut sets each camera's mixer stream: `Alpha = 1` for the chosen camera, `0` for the others. The audio follows
with `Input_AudioMute_Set`, which mutes or unmutes one input's audio in the mix. The demo calls this on a click on a
tile and on the keys 1-4.

```csharp
// The cut: the chosen camera goes fully opaque and the others transparent, and its audio is the only
// one heard (audio follows video).
private void Cut(int index)
{
    if (_compositor == null || index < 0 || _cameras[index] == null)
    {
        return;
    }

    for (var i = 0; i < _cameras.Length; i++)
    {
        var camera = _cameras[i];
        if (camera == null)
        {
            continue;
        }

        var stream = _compositor.Input_VideoStream_Get(camera);
        if (stream != null)
        {
            stream.Alpha = i == index ? 1.0 : 0.0;
            _compositor.Input_VideoStream_Update(stream);
        }

        // false for a camera without audio: nothing to mute.
        _compositor.Input_AudioMute_Set(camera, i != index);

        _tiles[i].BorderBrush = i == index ? Brushes.Red : new SolidColorBrush(Color.FromRgb(0x33, 0x33, 0x33));
    }

    lbProgram.Text = $"Program: camera {index + 1}";
}
```

`Input_VideoStream_Get` returns the stream once the compositor has started, so make the first cut after
`StartAsync`. To keep every camera's sound in the mix instead - a presenter's microphone on one input, say - leave
that input unmuted, or set a level with `Input_AudioVolume_Set(input, 0.5)`. Both values are kept across a stop and a
start of the compositor.

## Step 4: Send the program to SDI

A `DecklinkVideoAudioSinkBlock` on a DeckLink output sends the program out over SDI with its audio. The mode must
match the compositor: 1920x1080 at 25 fps is `HD1080p25`. As for the input, the audio half of the output is matched
by `PersistentID`.

```csharp
private async Task AddSdiOutputAsync(DecklinkVideoSinkInfo device)
{
    // The audio half of the same sub-device: matched by persistent ID, not by number.
    var audioDevice = (await DeviceEnumerator.Shared.DecklinkAudioSinksAsync()).FirstOrDefault(x => x.PersistentID == device.PersistentID);
    var audio = audioDevice != null ? new DecklinkAudioSinkSettings(audioDevice) : new DecklinkAudioSinkSettings(device.DeviceNumber);

    var sink = new DecklinkVideoAudioSinkBlock(new DecklinkVideoSinkSettings(device, SdiMode), audio);
    var output = new LVCVideoAudioOutput($"SDI {device.Name}", _compositor, sink, autostart: true);
    if (!await _compositor.Output_AddAsync(output))
    {
        Log($"The SDI output {device.Name} was not added.");
        output.Dispose();
    }
}
```

`device` is one of `await DeviceEnumerator.Shared.DecklinkVideoSinksAsync()`. The demo adds the SDI output before
`StartAsync`; the same call adds it to a running switcher too.

## Step 5: Record the program to MP4

The recording is one more output of the same compositor, added while the switcher runs and removed when it stops.
Removing it finalizes the file.

```csharp
var file = Path.Combine(Environment.GetFolderPath(Environment.SpecialFolder.MyVideos), $"switcher_{DateTime.Now:yyyyMMdd_HHmmss}.mp4");
var mp4 = new MP4OutputBlock(new MP4SinkSettings(file), H264EncoderBlock.GetDefaultSettings(), AACEncoderBlock.GetDefaultSettings());
var output = new LVCVideoAudioOutput("Recording", _compositor, mp4, autostart: true);
if (await _compositor.Output_AddAsync(output, start: true))
{
    _recording = output;
}
```

```csharp
// Stop recording.
await _compositor.Output_RemoveAsync(_recording.ID);
_recording = null;
```

SDI, the speakers and the recording all carry the same program; a cut changes all of them on the same frame.

## Step 6: A dropped camera holds its last frame

When a camera stops sending - a network drop, a sender that closes - the compositor repeats its last frame for
`InputFrameHoldTimeout` and only then shows black for it. A short drop on program is not seen as a black flash. The
default is 24 hours, so a camera that is gone for good stays frozen; the demo sets 30 seconds, so a dead camera turns
black and the operator sees which one went:

```csharp
InputFrameHoldTimeout = TimeSpan.FromSeconds(30)
```

Set it before `StartAsync`; the value is read as the inputs are built. A camera that drops before its first frame
reaches the compositor has nothing to hold and shows black at once.

## A switcher in the Live Video Compositor Demo

The main Live Video Compositor Demo adds the same sources from its **Add source** menu - **NDI source**, **RTSP
source** and **Decklink source** - and a **Decklink device** output. Each source gets its own position in the frame
there, so the same compositor shows all the cameras at once: a quick way to check a camera before it goes into a
switcher.

## Demos

- **[Multi-Camera Switcher Demo](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Blocks%20SDK/WPF/CSharp/Multi-Camera%20Switcher%20Demo)** (WPF) - the switcher from this guide: four camera slots (NDI, RTSP, DeckLink), multiview, cut with audio following, SDI out and MP4 recording.
- **[Live Video Compositor Demo](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Blocks%20SDK/WPF/CSharp/Live%20Video%20Compositor%20Demo)** (WPF) - every LVC source and output type.
- **[Live Streaming Studio Demo](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Blocks%20SDK/WPF/CSharp/Live%20Streaming%20Studio%20Demo)** (WPF) - sources, scenes, recording and streaming.

Video in the screenshots: [*Carpark and freeway traffic*](https://mixkit.co/free-stock-video/carpark-and-freeway-traffic-2037/),
[*Commuters at New York's Grand Central station*](https://mixkit.co/free-stock-video/commuters-at-new-yorks-grand-central-station-4180/),
[*Traffic on a rainy night*](https://mixkit.co/free-stock-video/traffic-on-a-rainy-night-4331/) and
[*Crowds of people cross a street junction*](https://mixkit.co/free-stock-video/crowds-of-people-cross-a-street-junction-4401/),
all from Mixkit, [Mixkit Stock Video Free License](https://mixkit.co/license/#videoFree).

## FAQ

### What does an SDK switcher give me that OBS Studio does not?

OBS Studio is an application: its studio mode has a preview and a program, but it runs in its own window, under its own
UI. Here the multiview, the cut and every output are API calls in your application - a cut from your own buttons, a
tally light, an automation script or a remote control, SDI output and recording started and stopped one by one, and no
window at all if the switcher runs as a service.

### How many cameras can I switch?

The compositor has no fixed limit; the demo has four slots. Each camera is decoded all the time, so the limit is the
CPU or GPU decoding the streams. Four 1080p cameras run on an ordinary desktop.

### Can I fade between cameras instead of a hard cut?

Yes. Step `Alpha` of the two streams over a few hundred milliseconds - one up, the other down - with
`Input_VideoStream_Update` on each step. The [Live Streaming Studio](live-streaming-studio-csharp.md) guide switches
its scenes with the same `Alpha`.

### My SDI output is black. What should I check?

The mode must be one the card supports and must match the compositor's frame rate: `HD1080p25` for a 25 fps
compositor. Check also that no other application, such as Blackmagic Media Express, holds the same output.

### A camera froze on program. Is it broken?

It stopped sending and the compositor is holding its last frame (step 6). Cut to another camera; when the camera
comes back, its picture moves again.

## See also

- [Live Video Compositor reference](../LiveVideoCompositor/index.md)
- [Live Streaming Studio in C#](live-streaming-studio-csharp.md)
- [Broadcast Graphics and Live Video Overlays in C#](live-video-overlays-csharp.md)
- [Chroma Key and a Virtual Set in C#](chroma-key-virtual-set-csharp.md)
