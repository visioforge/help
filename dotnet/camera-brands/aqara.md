---
title: Connect Aqara Camera in C# .NET — RTSP URL by Model
description: "Aqara RTSP in C# / .NET: G5 Pro, G350, G400, G410 and G100 use RTSP LAN Preview with an app-generated URL; G3, G2H Pro, E1 and G4 are HomeKit-only."
tags:
  - Video Capture SDK
  - Media Blocks SDK
  - .NET
  - Windows
  - macOS
  - Linux
  - Android
  - iOS
  - Capture
  - Streaming
  - IP Camera
  - RTSP
  - ONVIF
  - H.264
  - C#
primary_api_classes:
  - RTSPSourceSettings

---

# How to Connect to Aqara Camera in C# .NET

[Video Capture SDK .NET](https://www.visioforge.com/video-capture-sdk-net){ .md-button .md-button--primary target="_blank" } [Media Blocks SDK .NET](https://www.visioforge.com/media-blocks-sdk-net){ .md-button .md-button--primary target="_blank" }

!!! example "Record your Aqara camera to MP4 in C# — ready code"
    Paste into a .NET 8+ console app, put the URL, username and password from Aqara Home → RTSP LAN Preview in, run. Only the models with RTSP LAN Preview can use this path: G5 Pro, G350, G400, G410 and G100. G2H, G3, E1 and G4 have no RTSP.

    <!-- vf-compile -->
    ```csharp
    // NuGet: VisioForge.DotNet.MediaBlocks + VisioForge.CrossPlatform.Core.Windows.x64 + VisioForge.CrossPlatform.Libav.Windows.x64
    using VisioForge.Core.MediaBlocks;
    using VisioForge.Core.MediaBlocks.Sinks;
    using VisioForge.Core.MediaBlocks.Sources;
    using VisioForge.Core.Types.X.Sources;

    await using var pipeline = new MediaBlocksPipeline();
    pipeline.OnError += (s, e) => Console.WriteLine(e.Message);
    var settings = await RTSPSourceSettings.CreateAsync(
        new Uri("rtsp://192.168.1.90:8554/ch1"), "YOUR_USERNAME", "YOUR_PASSWORD", audioEnabled: true);
    var camera = new RTSPSourceBlock(settings);
    var mp4 = new MP4OutputBlock("aqara.mp4");
    pipeline.Connect(camera.VideoOutput, mp4.CreateNewInput(MediaBlockPadMediaType.Video));
    if (camera.AudioOutput != null)
        pipeline.Connect(camera.AudioOutput, mp4.CreateNewInput(MediaBlockPadMediaType.Audio));
    if (!await pipeline.StartAsync())
        return;
    Console.ReadLine();   // recording until Enter
    await pipeline.StopAsync();
    ```

    Copy the exact URL from the app: the stream path (`/ch1` on G100 and G410) differs by model and firmware.

    [Download the free trial](https://www.visioforge.com/media-blocks-sdk-net?from=camera-aqara#download){ .md-button .md-button--primary target="_blank" rel="noopener" onclick="if(window.gtag)gtag('event','try_it_click',{event_category:'engagement',event_label:'camera-aqara:trial'});" } [Media Blocks SDK .NET](https://www.visioforge.com/media-blocks-sdk-net?from=camera-aqara){ .md-button target="_blank" rel="noopener" onclick="if(window.gtag)gtag('event','try_it_click',{event_category:'engagement',event_label:'camera-aqara:product'});" } [Full demo on GitHub](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Blocks%20SDK/Console/RTSP%20Capture%20Original){ .md-button target="_blank" rel="noopener" onclick="if(window.gtag)gtag('event','try_it_click',{event_category:'engagement',event_label:'camera-aqara:demo'});" }

## Brand Overview

**Aqara** is a Chinese smart home brand (by Lumi United Technology) that produces Zigbee/Thread-based smart home devices and cameras. Aqara cameras are unique in the market because several models double as smart home hubs (Zigbee gateway) while also functioning as security cameras. Aqara primarily integrates with Apple HomeKit; the newer camera line also offers local RTSP streaming.

**Key facts:**

- **Product lines:** Camera Hub G5 Pro, Camera Hub G350, Doorbell Camera G400 (Wired), Doorbell Camera Hub G410 and Camera G100 (RTSP); Camera Hub G2H/G2H Pro, Camera Hub G3, Camera E1 and Video Doorbell G4 (HomeKit only)
- **Protocol support:** RTSP (RTSP LAN Preview), Apple HomeKit Secure Video, Zigbee/Thread (hub models)
- **RTSP port:** 8554 (the app shows the exact URL)
- **Default credentials:** None — Aqara Home shows the username and password together with the stream URL in RTSP LAN Preview
- **ONVIF support:** Camera Hub G5 Pro and Doorbell Camera G400 (Wired) — the other models do not document it
- **Video codecs:** H.264
- **Unique feature:** Cameras serve as Zigbee smart home hubs

!!! info "RTSP Is Called RTSP LAN Preview in Aqara Home"
    RTSP is available only on the newer cameras and must be enabled in the **Aqara Home** app under **RTSP LAN Preview**. The app shows the full stream URL, the username and the password; the stream works inside the local network only. RTSP access works independently of HomeKit Secure Video.

## Enabling RTSP on Aqara Cameras

1. Open the **Aqara Home** app on your phone
2. Select your camera device
3. Go to **Camera Settings** (gear icon)
4. Open **More Settings**
5. Open **RTSP LAN Preview** and enable it
6. Note the stream URL, username and password the app displays
7. Use these values in your application

## RTSP URL Patterns

### Standard URL Format

Aqara does not publish a fixed RTSP URL pattern. With RTSP LAN Preview enabled, Aqara Home displays the complete URL for each stream together with the username and password. The observed shape is:

```
rtsp://USERNAME:PASSWORD@IP:8554/chN
```

On the G100 and G410, `/ch1` is the main stream, `/ch2` is 720p and `/ch3` is 360p; the G400 uses the same `/chN` paths. The G5 Pro has been reported with `/1520p` and `/ch4`, so copy the URL from the app instead of building it.

### Camera Models

| Model | Type | RTSP | Resolution | Notes |
|-------|------|------|------------|-------|
| Camera Hub G5 Pro | Hub + camera | Yes | 2688x1520 | RTSP LAN Preview, Wi-Fi, PoE, ONVIF |
| Camera Hub G350 | Hub + camera | Yes | 3840x2160 (4K) | RTSP LAN Preview |
| Doorbell Camera G400 (Wired) | Doorbell | Yes | 1536x2048 (2K) | RTSP LAN Preview, ONVIF |
| Doorbell Camera Hub G410 | Hub + doorbell | Yes | 2K (4:3) | RTSP LAN Preview, only with wired power |
| Camera G100 | Camera only | Yes | 2304x1296 (2K) | RTSP LAN Preview, `/ch1`–`/ch3` |
| Camera Hub G2H / G2H Pro | Hub + camera | No | 1920x1080 | HomeKit only |
| Camera Hub G3 | Hub + camera | No | 2304x1296 (2K) | HomeKit only |
| Camera E1 | Camera only | No | 2304x1296 (2K) | HomeKit only |
| Video Doorbell G4 | Doorbell | No | 1920x1080 | HomeKit only |

### Stream Paths

| URL Pattern | Description |
|-------------|-------------|
| `rtsp://USER:PASSWORD@IP:8554/ch1` | Main stream (G100, G410) |
| `rtsp://USER:PASSWORD@IP:8554/ch2` | 720p stream (G100, G410) |
| `rtsp://USER:PASSWORD@IP:8554/ch3` | 360p stream (G100, G410) |
| URL from Aqara Home | G5 Pro, G350 and G400 — copy the path shown in the app |

## Connecting with VisioForge SDK

Use your Aqara camera's RTSP URL with any of the three SDK approaches shown in the [Quick Start Guide](index.md#quick-start-code):

```csharp
// Aqara G100, main stream (URL, username and password from Aqara Home → RTSP LAN Preview)
var uri = new Uri("rtsp://192.168.1.90:8554/ch1");
var username = "YOUR_USERNAME";
var password = "YOUR_PASSWORD";
```

!!! tip "Credentials Come from Aqara Home"
    Aqara does not use default or token-based RTSP credentials. The username and password are generated for each camera and displayed next to the URL in **RTSP LAN Preview**. Pass them to `RTSPSourceSettings.CreateAsync()` as usual.

## Troubleshooting

### RTSP URL not working

1. Verify **RTSP LAN Preview** is enabled in the Aqara Home app
2. Copy the URL, username and password exactly as the app shows them — the path differs by model
3. Ensure the camera and your application are on the same local network; RTSP LAN Preview does not work over the internet
4. On the G410 doorbell, RTSP works only while the doorbell is wired to power
5. Check that your model supports RTSP at all (see the table above)

### The model has no RTSP

The Camera Hub G2H and G2H Pro, Camera Hub G3, Camera E1 and Video Doorbell G4 stream over Apple HomeKit only. They do not expose an RTSP URL, and there is no setting to enable one.

### URL or credentials change

The stream URL and credentials are generated for each camera. The app states that only a factory reset generates new ones; toggling RTSP LAN Preview off and on keeps the current values. If your stream stops working, open RTSP LAN Preview and copy the values it shows.

### ONVIF discovery

The Camera Hub G5 Pro and the Doorbell Camera G400 (Wired) support ONVIF and work with ONVIF-compatible NVRs and apps. The other models (G350, G410, G100) do not document ONVIF; use the RTSP LAN Preview URL for them.

### H.264 video

Aqara cameras stream H.264 over RTSP, which the SDK decodes on every supported platform without extra codec packs.

## FAQ

**What is the default RTSP URL for Aqara cameras?**

There is no fixed default. On RTSP LAN Preview models, Aqara Home displays the complete URL (typically `rtsp://USER:PASSWORD@IP:8554/ch1`) together with the username and password.

**Does the Aqara G3 support RTSP?**

No. The Camera Hub G3, like the G2H, G2H Pro and E1, streams over HomeKit only. RTSP appears on the newer line: G5 Pro, G350, G400, G410 and G100.

**Does the Aqara G4 doorbell support RTSP?**

No. The Video Doorbell G4 has no RTSP; the Doorbell G410 adds RTSP LAN Preview, and only with wired power.

**Can I use an Aqara camera with HomeKit and RTSP simultaneously?**

Yes, on models with RTSP LAN Preview. HomeKit Secure Video and RTSP can run at the same time. However, running both streams may slightly reduce camera performance.

**Do Aqara cameras work as Zigbee hubs while streaming RTSP?**

Yes on the camera hubs: the G5 Pro, G350 and G410 are Zigbee/Thread hubs and RTSP cameras at the same time. The G100 and G400 do not include a Zigbee hub.

**Do Aqara cameras support ONVIF?**

The Camera Hub G5 Pro and the Doorbell Camera G400 (Wired) support ONVIF and work with ONVIF-compatible NVRs and apps. The other RTSP models do not document ONVIF; for them, use the RTSP LAN Preview URL.

## Related Resources

- [All Camera Brands — RTSP URL Directory](index.md)
- [EZVIZ Connection Guide](ezviz.md) — Another smart home camera brand
- [TP-Link Connection Guide](tp-link.md) — Consumer cameras with RTSP
- [IP Camera Preview Tutorial](../videocapture/video-tutorials/ip-camera-preview.md)
- [SDK Installation & Samples](index.md#get-started)
