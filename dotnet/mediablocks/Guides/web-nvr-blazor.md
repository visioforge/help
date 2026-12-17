---
title: Web NVR in Blazor - Motion and Pre-Event Recording in C#
description: Build a browser NVR in C# with Blazor Server - live IP cameras over WebRTC, motion detection per camera, pre-event MP4 clips played in the page.
sidebar_label: Web NVR in Blazor
tags:
  - Media Blocks SDK
  - .NET
  - MediaBlocksPipeline
  - Windows
  - IP Camera
  - RTSP
  - WebRTC
  - Motion Detection
  - Recording
  - MP4
  - H.264
  - AAC
  - Blazor
  - C#
primary_api_classes:
  - RTSPRAWSourceBlock
  - WHEPServerSinkBlock
  - PreEventRecordingBlock
  - MotionDetectionBlock
  - TeeBlock
  - MediaBlocksPipeline

---

# Web NVR in Blazor: Live Cameras, Motion Detection and Pre-Event Recording

[Media Blocks SDK .NET](https://www.visioforge.com/media-blocks-sdk-net){ .md-button .md-button--primary target="_blank" }

!!! info "Demo Sample"
    The code in this guide comes from the [Web NVR Blazor Server](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Blocks%20SDK/Blazor/Web%20NVR%20Blazor%20Server) demo (Windows x64, .NET 10). It reads the cameras from `appsettings.json`, shows them live in a grid, records motion clips and plays them back in the page, all behind one login.

## What You Will Build

![The Web NVR Blazor Server demo from the Media Blocks SDK .NET: two live IP cameras in the grid, one of them recording, and the Events list of motion clips with the selected clip playing above it](web-nvr-blazor.webp)

A small network video recorder that runs in a web browser:

- a grid with every camera live over WebRTC, with less than a second of delay;
- a motion indicator on each tile;
- an MP4 clip with the camera's sound for every motion event, starting several seconds **before** the motion began;
- an event list where a click plays the clip in the page;
- HTTPS and one login and password from `appsettings.json`.

The camera's H.264 is never re-encoded. The live view, the recorder and the motion detector all take the stream the camera sent, and only the motion detector decodes it.

## The Pipeline for One Camera

Each camera gets its own `MediaBlocksPipeline`, so a camera that goes offline does not stop the others.

```mermaid
graph LR;
    cam["IP camera"] -- "RTSP" --> RTSPRAWSourceBlock;
    RTSPRAWSourceBlock -- "H.264" --> TeeBlock;
    TeeBlock --> WHEPServerSinkBlock;
    TeeBlock --> PreEventRecordingBlock;
    TeeBlock --> H264DecoderBlock;
    H264DecoderBlock --> MotionDetectionBlock;
    MotionDetectionBlock --> NullRendererBlock;
    RTSPRAWSourceBlock -- "AAC" --> PreEventRecordingBlock;
    RTSPRAWSourceBlock -- "AAC" --> DecodeBinBlock;
    DecodeBinBlock -- "PCM" --> WHEPServerSinkBlock;
    MotionDetectionBlock -. "OnMotionDetected → TriggerRecording" .-> PreEventRecordingBlock;
    WHEPServerSinkBlock -- "WebRTC" --> browser["Browser"];
```

- `RTSPRAWSourceBlock` gives the camera's H.264 and audio without decoding them.
- `TeeBlock` copies the video to three branches.
- `WHEPServerSinkBlock` sends the H.264 to every browser that opens the page. It takes decoded audio and encodes it to Opus, the codec browsers accept over WebRTC.
- `PreEventRecordingBlock` keeps the last seconds of video and audio in memory. When triggered, it writes them to an MP4 file and goes on recording live until the post-event time runs out.
- `H264DecoderBlock` and `MotionDetectionBlock` measure motion in each frame; `NullRendererBlock` ends that branch.

```csharp
// Encoded video straight from the camera, and its audio if it has any (CreateAsync turns audio off otherwise).
var rtspSettings = await RTSPRAWSourceSettings.CreateAsync(new Uri(camera.Url), camera.Login, camera.Password, audioEnabled: true);

var pipeline = new MediaBlocksPipeline();

var rtsp = new RTSPRAWSourceBlock(rtspSettings);
var videoTee = new TeeBlock(3, MediaBlockPadMediaType.Video);
var whep = new WHEPServerSinkBlock(new WHEPServerSinkSettings { ServerAddress = $"http://127.0.0.1:{FirstWhepPort + index}" });
var recorder = new PreEventRecordingBlock(new PreEventRecordingSettings
{
    PreEventDuration = TimeSpan.FromSeconds(_settings.PreEventSeconds),
    PostEventDuration = TimeSpan.FromSeconds(_settings.PostEventSeconds),
})
{
    AudioEnabled = rtspSettings.AudioEnabled,
};
var decoder = new H264DecoderBlock();
var motion = new MotionDetectionBlock(new MotionDetectionBlockSettings { MotionThreshold = _settings.MotionThreshold });
var motionSink = new NullRendererBlock(MediaBlockPadMediaType.Video);

pipeline.Connect(rtsp.VideoOutput, videoTee.Input);
pipeline.Connect(videoTee.Outputs[0], whep.VideoInput);
pipeline.Connect(videoTee.Outputs[1], recorder.VideoInput);
pipeline.Connect(videoTee.Outputs[2], decoder.Input);
pipeline.Connect(decoder.Output, motion.Input);
pipeline.Connect(motion.Output, motionSink.Input);
```

## Recording the Camera's Sound

The live view and the clip need the audio in different forms: WebRTC carries Opus, and an MP4 that a browser plays carries AAC. A camera's AAC goes into the clip unchanged. A camera that sends G.711 gets its audio decoded once and encoded to AAC for the clip.

```csharp
if (rtspSettings.AudioEnabled)
{
    // WHEP takes decoded audio (it encodes Opus for the browser), the MP4 clip takes AAC.
    var audioDecoder = new DecodeBinBlock(renderVideo: false, renderAudio: true, renderSubtitle: false);
    var audioTee = new TeeBlock(2, MediaBlockPadMediaType.Audio);
    var cameraSendsAac = rtspSettings.GetInfo().RTPStreams.FirstOrDefault(s => s.Type == CapsType.Audio)?.EncodingName == "MPEG4-GENERIC";
    if (cameraSendsAac)
    {
        // The camera's AAC goes into the clip as it is.
        pipeline.Connect(rtsp.AudioOutput, audioTee.Input);
        pipeline.Connect(audioTee.Outputs[0], recorder.AudioInput);
        pipeline.Connect(audioTee.Outputs[1], audioDecoder.Input);
        pipeline.Connect(audioDecoder.AudioOutput, whep.AudioInput);
    }
    else
    {
        // G.711 and other codecs a browser cannot play from MP4: decode once, encode AAC for the clip.
        var aacEncoder = new AACEncoderBlock();
        pipeline.Connect(rtsp.AudioOutput, audioDecoder.Input);
        pipeline.Connect(audioDecoder.AudioOutput, audioTee.Input);
        pipeline.Connect(audioTee.Outputs[0], whep.AudioInput);
        pipeline.Connect(audioTee.Outputs[1], aacEncoder.Input);
        pipeline.Connect(aacEncoder.Output, recorder.AudioInput);
    }
}
```

With `AudioEnabled` on, the recorder accepts a trigger only after the first audio sample has arrived. A camera that lists audio in its RTSP description but never sends any records nothing, and its live tile stays black too: the WHEP server starts only after every input has sent its format. Turn the audio off in the camera's settings.

## Motion Starts the Recording

`OnMotionDetected` fires on every frame whose motion level reaches `MotionThreshold`. The first call starts a clip. While a clip is being recorded, `TriggerRecording` only restarts the post-event timer, so the clip lasts as long as the motion does.

```csharp
// Raised on every frame above the threshold: the first starts a clip, the next ones extend it.
motion.OnMotionDetected += (s, e) =>
{
    state.LastMotion = DateTime.Now;
    recorder.TriggerRecording(Path.Combine(RecordingsFolder, $"cam{index}_{DateTime.Now:yyyyMMdd_HHmmss}.mp4"));
};

var started = DateTime.Now;
recorder.OnRecordingStarted += (s, e) =>
{
    started = DateTime.Now;
    state.Recording = true;
};
recorder.OnRecordingStopped += (s, e) =>
{
    state.Recording = false;
    lock (_events) _events.Insert(0, new NvrEvent(state.Name, started, Path.GetFileName(e.Filename)));
};
```

The pre-event part of a clip begins at a keyframe. With a keyframe every 4 seconds and `PreEventSeconds` = 10, a clip holds between 6 and 10 seconds before the motion. Set the camera's I-frame interval to 1-2 seconds for a steady pre-event length.

## The Web Part

The Blazor page reads the camera state twice a second and plays each tile with a small WHEP player in JavaScript (`wwwroot/whep.js`). Three parts of `Program.cs` put the page and the video behind HTTPS and a login.

**Cookie login.** One login and password from `appsettings.json`. Every Razor page except `/login` requires it, and so does the Blazor hub.

```csharp
builder.Services.AddAuthentication(CookieAuthenticationDefaults.AuthenticationScheme)
    .AddCookie(options => options.LoginPath = "/login");
builder.Services.AddAuthorization();

builder.Services.AddRazorPages(options =>
{
    options.Conventions.AuthorizeFolder("/");
    options.Conventions.AllowAnonymousToPage("/Login");
});
```

**WHEP proxy.** Each `WHEPServerSinkBlock` listens on plain HTTP on `127.0.0.1` and sends no CORS headers. The page reaches camera N's server through `/cam/N/whep/` on its own HTTPS origin, which avoids mixed content and puts the live video behind the same login.

```csharp
var whepClient = new HttpClient();
app.Map("/cam/{camera:int}/whep/{**rest}", async (HttpContext context, int camera, string rest, NvrService nvr) =>
{
    if (camera < 0 || camera >= nvr.Cameras.Count)
    {
        context.Response.StatusCode = StatusCodes.Status404NotFound;
        return;
    }

    using var forward = new HttpRequestMessage(new HttpMethod(context.Request.Method), $"http://127.0.0.1:{NvrService.FirstWhepPort + camera}/whep/{rest}");
    if (context.Request.ContentLength > 0)
    {
        forward.Content = new StreamContent(context.Request.Body);
        forward.Content.Headers.TryAddWithoutValidation("Content-Type", context.Request.ContentType);
    }

    using var reply = await whepClient.SendAsync(forward);
    if (reply.Headers.Location != null)
    {
        // The session URL the player deletes when it leaves, under the same /cam/N prefix.
        context.Response.Headers.Location = $"/cam/{camera}{reply.Headers.Location.OriginalString}";
    }

    context.Response.StatusCode = (int)reply.StatusCode;
    context.Response.ContentType = reply.Content.Headers.ContentType?.ToString();
    await reply.Content.CopyToAsync(context.Response.Body);
}).RequireAuthorization();
```

**Clip playback.** A finished clip is an ordinary MP4 with H.264 and AAC, which every major browser plays in a `<video>` element. Range requests let the browser seek.

```csharp
app.MapGet("/recordings/{file}", (string file, NvrService nvr) =>
{
    var path = Path.Combine(nvr.RecordingsFolder, Path.GetFileName(file));
    return File.Exists(path) ? Results.File(path, "video/mp4", enableRangeProcessing: true) : Results.NotFound();
}).RequireAuthorization();
```

## Configuration

```json
"Nvr": {
  "Login": "admin",
  "Password": "change-me",
  "RecordingsFolder": "Recordings",
  "PreEventSeconds": 10,
  "PostEventSeconds": 10,
  "MotionThreshold": 5,
  "Cameras": [
    { "Name": "Front door", "Url": "rtsp://192.168.1.10:554/stream1", "Login": "admin", "Password": "" }
  ]
}
```

`MotionThreshold` is a level from 0 to 100. Start at 5 and raise it if leaves, rain or camera noise start recordings.

## Before You Deploy It

- **CPU.** Motion detection decodes every camera's video. With many cameras, point the NVR at each camera's substream (lower resolution).
- **Memory.** The pre-event buffer holds `PreEventSeconds` of encoded video and audio per camera, a few megabytes at typical bitrates. `PreEventRecordingSettings.MaxBufferBytes` caps it.
- **Certificate.** For development, `dotnet dev-certs https --trust` gives `localhost` a trusted certificate. On a server, configure Kestrel with your own certificate.
- **Remote viewers.** WebRTC media goes directly between the server and the browser. Across NAT, set `WHEPServerSinkSettings.StunServer` or `TurnServer`.
- **H.265 cameras.** Most browsers cannot play H.265 over WebRTC or from MP4. Use the camera's H.264 stream.

## See Also

- [Pre-Event Recording](pre-event-recording.md) — the recorder's buffer, events and settings in detail
- [RTSP IP Cameras in a Web Browser with WHEP](rtsp-cameras-in-browser-whep.md) — the live view on its own, with several cameras
- [Sink blocks → WHEP server](../Sinks/index.md#whep-server)
