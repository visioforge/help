---
title: Virtual Camera in C# on Windows for Teams, Zoom and Browsers
description: Build a virtual camera on Windows in C# and push frames your app renders so Teams, Zoom, OBS and browsers see a webcam. DirectShow code, formats, limits.
sidebar_label: Virtual Camera in C#
tags:
  - Virtual Camera SDK
  - .NET
  - C#
  - Windows
  - Virtual Camera
  - Webcam
  - Teams
  - Zoom
  - OBS
  - DirectShow
primary_api_classes:
  - VirtualVideoWriter
  - VirtualAudioWriter
---

# Send Frames from Your C# App to Teams, Zoom and Browsers as a Virtual Webcam

[Virtual Camera SDK](https://www.visioforge.com/virtual-camera-sdk){ .md-button .md-button--primary target="_blank" }

Your application draws a frame every 33 ms, and Microsoft Teams, Zoom or a browser has to show that picture as a webcam. The Virtual Camera SDK library handles the device part for you: you add the `VisioForge.DotNet.VirtualCamera` NuGet package, pass each rendered frame to `VirtualVideoWriter`, and those applications list **VisioForge Virtual Camera** as an ordinary webcam. A user-mode DirectShow source filter, `VisioForge_Virtual_Camera_x64.ax` from the redist package, is that device: you write no DirectShow graph, no kernel driver and no Media Foundation media source.

The console program below compiles against the published package: it pushes 1280x720 frames at 30 fps and exits after 30 seconds. The rest of the page covers the formats and input limits, the virtual microphone, which applications see the camera, and licensing.

## How the push API works

```mermaid
graph LR
    app["C# app: rendered frame"] --> writer["VirtualVideoWriter"]
    writer -->|"shared memory: VideoStream1"| filter["VisioForge Virtual Camera: DirectShow source filter"]
    filter --> apps["Teams, Zoom, browsers, OBS, DirectShow apps"]
```

`VirtualVideoWriter` copies each frame into a ring of three slots in shared memory. The VisioForge Virtual Camera source filter, a user-mode COM component that runs inside the application reading the camera, takes the newest frame from that buffer and serves it as a webcam device. The pushing process needs no window and no message pump, so a console application works. The filter is registered once on the machine and handles the device part: you never build a DirectShow graph, and there is no driver or INF file to install.

The camera advertises YUY2 video, sizes from 320x180 to 4096x2160 and frame rates from 1 to 60 fps.

## What you need

- **Windows 10 (version 1809 or newer) or Windows 11**, x64 or ARM64.
- **`VisioForge.DotNet.VirtualCamera`** — the push API (`VirtualVideoWriter`, `VirtualAudioWriter`) in the namespace `VisioForge.VirtualCamera`. It targets .NET Framework 4.7.2, .NET 8 on Windows and .NET 10 on Windows, and has no dependency on the rest of the VisioForge SDK.
- **Native filters from a redist package** — the consumer application loads the filter build that matches its own architecture. On x64 Windows that is `VisioForge.DotNet.Core.Redist.VirtualCamera.x64`: it carries `VisioForge_Virtual_Camera_x64.ax`, `VisioForge_Virtual_Audio_Card_x64.ax` and the DLLs they load, and pulls `VisioForge.DotNet.Core.Redist.Shared.x64` with `VisioForge_MFPX64.dll`, the native conversion used by the BGRA and BGR24 pushes. On ARM64 Windows, native ARM64 Edge, Chrome, Teams, Zoom and OBS load the arm64 build, so also reference `VisioForge.DotNet.Core.Redist.VirtualCamera.arm64` and register its `VisioForge_Virtual_Camera_arm64.ax` and `VisioForge_Virtual_Audio_Card_arm64.ax` next to the x64 filters that x64 applications under emulation load. A 32-bit pushing application uses `Redist.VirtualCamera.x86` and reaches 32-bit consumers only; an ARM64-native pushing application writes the 64-bit stream and, calling `PushFrameBgra` or `PushFrameBgr24`, also references `VisioForge.DotNet.Core.Redist.Shared.arm64` for the color conversion.
- **A Virtual Camera SDK license key** to remove the TRIAL strip; see [Licensing](#licensing).

```xml
<PackageReference Include="VisioForge.DotNet.VirtualCamera" Version="[2026.12.15]" />
<PackageReference Include="VisioForge.DotNet.Core.Redist.VirtualCamera.x64" Version="[2026.12.15]" />
```

Build the pushing application as **x64** (or native ARM64). On x64 Windows, Zoom, OBS and browsers load the 64-bit x64 filter, and an application only sees frames pushed by a process of its own bitness: a 32-bit process pushes to a stream that only 32-bit applications read. On ARM64 Windows, native ARM64 applications load the arm64 filter (`Redist.VirtualCamera.arm64`) and x64 applications running under emulation load the x64 filter (`Redist.VirtualCamera.x64`); reference and register both.

## Register the camera filter once

The source filters are COM components. Register them once on every machine where the camera should appear, from an elevated process — your installer does it at install time, or you run `regsvr32` once on a development machine. The redist package copies the `.ax` files next to your executable:

<!-- vf-compile -->
```csharp
using System;
using System.Diagnostics;
using System.IO;

// The redist package copies the filters into the application folder.
var dir = AppContext.BaseDirectory;
var regsvrArgs = $"/s \"{Path.Combine(dir, "VisioForge_Virtual_Camera_x64.ax")}\" " +
                 $"\"{Path.Combine(dir, "VisioForge_Virtual_Audio_Card_x64.ax")}\"";

// One UAC prompt for both filters; /s keeps regsvr32 from showing its own dialog.
var info = new ProcessStartInfo(Path.Combine(Environment.SystemDirectory, "regsvr32.exe"), regsvrArgs)
{
    UseShellExecute = true,
    Verb = "runas",
};

using var process = Process.Start(info);
if (process is null)
{
    throw new InvalidOperationException("regsvr32 did not start.");
}

process.WaitForExit();
if (process.ExitCode != 0)
{
    throw new InvalidOperationException($"regsvr32 failed with exit code {process.ExitCode}.");
}
```

The consumer application loads the filter build that matches its own architecture and sees the frames of an x64 or ARM64 pushing application: the x64 filters above serve x64 Zoom, OBS and browsers, including x64 applications running under emulation on ARM64 Windows. For 32-bit consumers, also register `VisioForge_Virtual_Camera.ax` and `VisioForge_Virtual_Audio_Card.ax` from the `.x86` redist; on ARM64 Windows, for native ARM64 consumers, `VisioForge_Virtual_Camera_arm64.ax` and `VisioForge_Virtual_Audio_Card_arm64.ax` from the `arm64` subfolder that the `.arm64` redist creates in the application folder. An installer can register the same files silently; see [Filter Registration](../../../directshow/deployment/filter-registration.md).

## Push frames from your C# app

### Complete console sample

The program below renders a moving green bar into a 1280x720 BGRA buffer and pushes 30 frames per second for 30 seconds. Add the two package references from above, build it for x64, run it, and pick **VisioForge Virtual Camera** in a call in Teams or Zoom, in Google Meet in a browser, or in OBS Studio.

<!-- vf-compile -->
```csharp
using System;
using System.Diagnostics;
using System.Runtime.InteropServices;
using System.Threading.Tasks;
using VisioForge.VirtualCamera;

const int width = 1280;
const int height = 720;
const int fps = 30;

// One BGRA frame: 0xAARRGGBB in a uint is B, G, R, A in memory on little-endian Windows.
var pixels = new uint[width * height];

// Pass the key you received with Virtual Camera SDK; null leaves the TRIAL strip on the picture.
using var video = new VirtualVideoWriter(width, height, fps, "VideoStream1", null, "YOUR-LICENSE-KEY");
video.Start();

var clock = Stopwatch.StartNew();
for (long frame = 0; frame < fps * 30; frame++)
{
    RenderFrame(pixels, width, height, frame);

    // Alpha is ignored; the stride is the number of bytes from one row to the next.
    video.PushFrameBgra(MemoryMarshal.AsBytes(pixels.AsSpan()), width * 4);

    // Push at real time: one frame every 1/30 s.
    var wait = TimeSpan.FromSeconds((frame + 1) / (double)fps) - clock.Elapsed;
    if (wait > TimeSpan.Zero)
    {
        await Task.Delay(wait);
    }
}

video.Stop();

// Replace this with your own renderer: fill the buffer top row first, one 0xAARRGGBB color per pixel.
static void RenderFrame(uint[] pixels, int width, int height, long frame)
{
    Array.Fill(pixels, 0xFF101010u);

    int barWidth = width / 8;
    int left = (int)(frame * 24 % (width + barWidth)) - barWidth;
    int from = Math.Max(0, left);
    int to = Math.Min(width, left + barWidth);
    for (int y = 0; y < height && to > from; y++)
    {
        Array.Fill(pixels, 0xFF8CC63Fu, y * width + from, to - from);
    }
}
```

The constructor takes the frame size, the frame rate and the stream name. `VideoStream1` is the name the virtual camera filter reads; pass it as shown. The constructor throws `ArgumentException` when the width is odd or not positive, the height is not positive, or the frame rate is not positive. Frames are pushed with three methods:

| Method | Input layout | Typical source | Native DLL needed |
|---|---|---|---|
| `PushFrameBgra(data, stride)` | 4 bytes per pixel: B, G, R, A; rows top to bottom, alpha ignored. `stride` is at least `width * 4`, the data at least `stride * (height - 1) + width * 4` bytes. | WPF `Bgra32`, `Pbgra32` with opaque pixels, GDI+ `Format32bppArgb`, Direct3D `B8G8R8A8` | `VisioForge_MFPX64.dll` |
| `PushFrameBgr24(data, stride)` | 3 bytes per pixel: B, G, R; rows top to bottom. `stride` is at least `width * 3`, the data at least `stride * (height - 1) + width * 3` bytes. | WPF `Bgr24`, GDI+ `Format24bppRgb`, OpenCV `CV_8UC3` | `VisioForge_MFPX64.dll` |
| `PushFrame(yuy2Data)` | YUY2, exactly `width * height * 2` bytes. Any other length throws `ArgumentException`. | A hardware converter or an encoder that already produces YUY2 | none |

The first two convert the frame to YUY2 natively in the IPP-based `VisioForge_MFPX` library of the process architecture (`VisioForge_MFPX.dll` on x86, `VisioForge_MFPX_ARM64.dll` on ARM64) and flip it so top-down rows arrive upright. Use `PushFrame` when your renderer or capture path already produces YUY2: it skips the conversion and needs no native DLL. Call `Start` before the first push; a push before `Start` throws `InvalidOperationException`.

If your picture comes from WPF, copy the pixels of a `WriteableBitmap` or `RenderTargetBitmap` with `CopyPixels` into a byte array and pass `width * 4` as the stride. The [Virtual Camera Push Demo](#demo) does exactly this with a `RenderTargetBitmap` in `Pbgra32`.

How the writers behave:

- **Pushing faster than anyone reads is fine.** Each call overwrites the oldest unread frame when the consumer falls behind; when no application has the camera open, the calls still succeed and the ring simply holds the newest frames.
- **A push does not block indefinitely.** It takes two mutexes with a 100 ms timeout each, so a stuck consumer can delay a push by about 200 ms at worst; then `PushFrameBgra`, `PushFrameBgr24` or `PushFrame` returns `false`, the frame is dropped, and the next call starts from a clean state.
- **Push in real time.** Each frame is timestamped from the frame rate you gave the constructor: frame N covers `N / fps` to `(N + 1) / fps`. The camera offers 1 to 60 fps; 1280x720 at 30 fps is a good default for conferencing.
- **Match the size you push to the size applications open.** The filter lists its own modes from 320x180 to 4096x2160. An application picks one of them and the filter scales your frame when the sizes differ.
- **Dispose the writer before starting another one with a different frame size on the same stream name.** A writer keeps the shared stream, and its frame size, until it is disposed (`Stop` alone does not release it). While an earlier writer or an application reading the camera holds the stream, `Start` throws `InvalidOperationException` if the size differs. A different frame rate is accepted, but an application that already opened the camera keeps reporting the rate it opened it with.

### Add a virtual microphone

`VirtualAudioWriter` sends 16-bit PCM to the Virtual Audio Card, with the sample rate and channel count you choose. Push audio in real time as well:

```csharp
using VisioForge.VirtualCamera;

// 48 kHz stereo 16-bit PCM for the "VisioForge Virtual Audio Card" microphone.
using (var audio = new VirtualAudioWriter(48000, 2, 16, "AudioStream1", null))
{
    audio.Start();

    // A whole number of sample frames; one frame is channels * 2 bytes, 4 bytes here.
    audio.PushSamples(pcmBytes);

    audio.Stop();
}
```

Only 16 bits per sample is supported; any other value throws `ArgumentOutOfRangeException`. The card holds six buffers of up to one second each. While an application reads the microphone, a chunk is added to the newest unread buffer if it fits, so small chunks share a buffer; otherwise it takes a buffer of its own, one per started second of the chunk. When no buffer is free, the next call replaces the oldest unread buffer. Audio pushed ahead of real time waits in those buffers and arrives that much later, so push a live source in real time. When `PushSamples` returns `false`, look at how much `BytesWritten` grew during the call: that part was accepted, and the rest can be pushed from that offset.

**The Virtual Audio Card is a DirectShow audio capture device.** It registers in the DirectShow audio input category, not as a Core Audio or Media Foundation endpoint, so DirectShow applications see it as a microphone. Teams, Zoom, Google Meet and browsers do not list it: they enumerate microphones through Core Audio or Media Foundation, where the card never appears. The microphone path is optional: skip `VirtualAudioWriter` when you need video only.

## Which applications see the virtual camera

The camera is a DirectShow video capture device. Applications that enumerate DirectShow cameras list it; applications that enumerate cameras only through Media Foundation do not. We measured the table below in December 2026 on Windows 11 24H2 (build 26100), x64. A "yes" means the application listed **VisioForge Virtual Camera** and opened it: Chrome, Edge, Firefox, OBS and ffmpeg received frames from the camera, and for Zoom, Google Meet and Teams the camera's picture reached a second participant. No writer was pushing during the conferencing runs, so the picture they carried was the camera's TRIAL card; the test shows that the camera's video arrives at the far side.

| Application | Sees the camera | Notes |
|---|---|---|
| Zoom Workplace desktop | Yes | Picked from the camera list; the other participant received the camera's picture. |
| Microsoft Teams desktop (new client 26304) | Yes | Same as Zoom. |
| Google Meet in Chrome | Yes | Same as Zoom. |
| Chrome, Edge, Firefox | Yes | WebRTC camera capture received frames from the camera. |
| OBS Studio 33 | Yes | Added as a DirectShow video capture device. |
| ffmpeg (`-f dshow -i video="VisioForge Virtual Camera"`) | Yes | DirectShow capture, version 9.0.2. |
| Windows Camera app | No | Lists Media Foundation cameras only. |
| Settings > Cameras | No | Lists Media Foundation cameras only. |
| Packaged (UWP/Store) apps using `MediaCapture` | No | Media Foundation camera enumeration only. |

!!! note "The Virtual Audio Card is not in these applications"
    The table covers video. **VisioForge Virtual Audio Card** is a DirectShow audio capture device: Teams, Zoom, Google Meet and browsers do not list it as a microphone, only DirectShow audio applications do. See [Add a virtual microphone](#add-a-virtual-microphone).

!!! note "An extra '(Windows Virtual Camera)' entry on Windows 11 24H2"

    After Chrome or Edge opens the DirectShow camera on 24H2, Windows can add a second device
    named **VisioForge Virtual Camera (Windows Virtual Camera)** that fails to open (`NotReadableError`
    in the browser, "Camera unavailable" in Meet). The operating system creates that wrapper around the
    DirectShow device; it was not observed on 25H2. Choose the plain **VisioForge Virtual Camera** entry.

The table was measured on x64 Windows, where these applications load the 64-bit x64 filter, which reads the stream an x64 or ARM64 pushing application writes. Build your app for x64 (or native ARM64) and reference `Redist.VirtualCamera.x64` (an ARM64-native application also `Redist.Shared.arm64` for the BGRA and BGR24 conversion), or none of them will see its frames. On ARM64 Windows, the native ARM64 builds of Edge, Chrome, Teams, Zoom and OBS load `VisioForge_Virtual_Camera_arm64.ax` instead: reference `Redist.VirtualCamera.arm64` and register the arm64 filters, since the x64 filters serve only x64 applications running under emulation. A 32-bit application feeds only 32-bit consumers that load the `.x86` filter; see [Register the Camera Filter](#register-the-camera-filter-once).

## Licensing

The virtual camera is a commercial product and needs a **Virtual Camera SDK** license key. Without a valid key the camera draws a TRIAL strip across the picture; the picture itself still streams.

Pass the key you received with your purchase to the `VirtualVideoWriter` constructor, as the sample does in place of `"YOUR-LICENSE-KEY"`. A `null` key or a wrong key leaves the TRIAL strip on. Alternatively, store the key in the registry in the 64-bit view; the filter reads it whenever it is loaded:

```reg
Windows Registry Editor Version 5.00

[HKEY_LOCAL_MACHINE\SOFTWARE\VisioForge\Virtual Camera SDK]
"License"="YOUR-LICENSE-KEY"
```

A key written by a 32-bit tool into `WOW6432Node` is not read. The `VirtualAudioWriter` constructor takes no license key. For the full product terms see the [Virtual Camera SDK product page](https://www.visioforge.com/virtual-camera-sdk).

## Demo

**[Virtual Camera Push Demo](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Virtual%20Camera%20SDK/WPF/CSharp/Virtual%20Camera%20Push%20Demo)** is a WPF application that draws a moving picture with WPF, pushes it at 1280x720 and 30 fps through `PushFrameBgra`, sends a 440 Hz tone to the Virtual Audio Card with `VirtualAudioWriter`, and registers the filters from a button with one UAC prompt. Its code is the WPF counterpart of the console sample above.

## Troubleshooting

| What you see | What it means |
|---|---|
| **VisioForge Virtual Camera** is not in the application's camera list | The filters are not registered, or they were registered from a folder that moved. Run `regsvr32` again from the current application folder. Check the architecture too: the consumer loads the filter build that matches its own architecture — x64 filters for x64 Zoom, OBS and browsers, arm64 filters from `Redist.VirtualCamera.arm64` for their native ARM64 builds on ARM64 Windows — fed by an x64 or ARM64 pushing process; a 32-bit application needs the `.x86` filters and a 32-bit pushing process. |
| The camera is listed, the picture is black | No writer is pushing: `Start` was not called, or the writer was stopped and disposed. Without a writer the camera shows a black frame, or the image set in `BackgroundImage`; `StartupEXE` can start your application when an application opens the camera. Both are REG_SZ values under the same `HKLM\SOFTWARE\VisioForge\Virtual Camera SDK` key. |
| A TRIAL strip crosses the picture | No valid license key: pass it to `VirtualVideoWriter`, or set the registry `License` value in the 64-bit view. |
| `Start` throws `InvalidOperationException` | Another writer on the same stream name still holds the stream, or an application reading the camera keeps it with another frame size. Dispose the old writer, close the camera in the reading application, then call `Start` again a moment later. For the Virtual Audio Writer the same happens on a different sample rate, channel count or sample size: close the microphone in the reading application first. |
| `PushFrameBgra` or `PushFrameBgr24` throws `DllNotFoundException` | `VisioForge_MFPX64.dll` (or its x86/ARM64 build) is missing from the output folder. Reference `VisioForge.DotNet.Core.Redist.VirtualCamera.x64`; it brings `VisioForge.DotNet.Core.Redist.Shared.x64`, which carries the DLL. A non-x64 application needs `VisioForge.DotNet.Core.Redist.Shared.x86` or `.arm64` as well. |
| A push returns `false` | Every ring slot was busy, for example because the consumer is stuck; the frame was dropped. On the next tick push the new frame again. |
| The picture in the application is a different size than pushed | The camera offers its own modes; the application opened one of them and the filter scaled the frame. Choose 1280x720 at 30 fps in the application, matching the writer. |
| Audio is late, or the same sound repeats | Audio is queued in up to six one-second buffers. Push live audio in real time; when `PushSamples` returns `false`, resend only the part after the previous offset using `BytesWritten`. |

## Related documentation

- [.NET Push API](../../../directshow/virtual-camera-sdk/push-api.md) — the reference for every method, limit and error.
- [Virtual Camera SDK](../../../directshow/virtual-camera-sdk/index.md) — the product overview, registration and no-signal settings.
- [Virtual Camera Sink](../../mediablocks/Sinks/index.md) — when a Media Blocks SDK .NET pipeline, not your own renderer, produces the frames.
- [Virtual Camera SDK product page](https://www.visioforge.com/virtual-camera-sdk)
