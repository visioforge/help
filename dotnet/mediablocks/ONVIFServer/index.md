---
title: ONVIF Camera Server in C# .NET — Media Blocks SDK Guide
description: Turn a webcam, file or any video source into an ONVIF Profile S camera that NVR and VMS software discover, add and record, with ONVIFServerBlock.
sidebar_label: ONVIF Server
tags:
  - Media Blocks SDK
  - .NET
  - Windows
  - macOS
  - Linux
  - Streaming
  - ONVIF
primary_api_classes:
  - ONVIFServerBlock
  - ONVIFServerSettings
  - RTSPServerSettings

---

# ONVIF Server Block - VisioForge Media Blocks SDK .NET

[Media Blocks SDK .NET](https://www.visioforge.com/media-blocks-sdk-net){ .md-button .md-button--primary target="_blank" }

`ONVIFServerBlock` makes your application look like an IP camera. Connect any video source to it (a webcam, a file, a screen capture, a processed stream) and NVR or VMS software finds it on the network, adds it as an ONVIF camera and records it.

The block runs an [RTSP server](../RTSPServer/index.md) for the video and audio and, next to it, the ONVIF services a recorder uses to find and configure a camera:

- **WS-Discovery** on UDP port 3702, so the camera appears when the recorder scans the network.
- **Device, Media and Event services** over HTTP (port 8000 by default), as ONVIF Profile S defines them.
- **Two media profiles**: the main stream in H.264 with AAC audio, and a sub stream in MJPEG with G.711 audio that recorders use for previews and multi-camera grids.

It runs on Windows, macOS and Linux.

## Requirements

- **Credentials are required.** ONVIF clients always log in, so the block refuses to start without `RTSP.Username` and `RTSP.Password`. The same user name and password protect the ONVIF services (WS-UsernameToken or HTTP Digest) and the RTSP streams (Digest).
- **The video encoder must be H.264** and the audio encoder, if any, AAC. Profile S has no H.265 or Opus, so the block refuses other encoders with a message that names the problem.
- The MJPEG sub stream needs the `jpegenc`, `rtpjpegpay`, `mulawenc` and `rtppcmupay` GStreamer elements. They ship in the SDK redist; set `MJPEGEnabled = false` to go without the sub stream.

## Basic Usage

```csharp
using System;
using System.Threading.Tasks;
using VisioForge.Core;
using VisioForge.Core.MediaBlocks;
using VisioForge.Core.MediaBlocks.Sinks;
using VisioForge.Core.MediaBlocks.Sources;
using VisioForge.Core.MediaBlocks.VideoEncoders;
using VisioForge.Core.Types;
using VisioForge.Core.Types.X.Output;
using VisioForge.Core.Types.X.Sources;

class Program
{
    static async Task Main()
    {
        await VisioForgeX.InitSDKAsync();

        var pipeline = new MediaBlocksPipeline();

        // Any video source works; a test pattern keeps the sample short.
        var source = new VirtualVideoSourceBlock(new VirtualVideoSourceSettings
        {
            Width = 1280,
            Height = 720,
            FrameRate = new VideoFrameRate(25, 1),
        });

        // H.264 video on RTSP port 8554; the ONVIF services listen on port 8000.
        var rtsp = new RTSPServerSettings(H264EncoderBlock.GetDefaultSettings(), null)
        {
            Port = 8554,
            Username = "admin",
            Password = "change-me",
        };

        var onvif = new ONVIFServerBlock(new ONVIFServerSettings(rtsp)
        {
            Name = "Lobby Camera",
            Location = "Building A",
        });

        pipeline.Connect(source.Output, onvif.VideoInput);

        await pipeline.StartAsync();
        Console.WriteLine($"ONVIF device service: {onvif.Settings.DeviceServiceURL}");
        Console.ReadKey();

        await pipeline.StopAsync();
        await pipeline.DisposeAsync();
        VisioForgeX.DestroySDK();
    }
}
```

To add audio, give `RTSPServerSettings` an AAC encoder (`AACEncoderBlock.GetDefaultSettings()`) and connect the audio source to `onvif.AudioInput`.

## Settings

`ONVIFServerSettings` wraps the `RTSPServerSettings` of the stream and adds the ONVIF side:

| Property | Default | Meaning |
|---|---|---|
| `RTSP` | (constructor) | The RTSP server settings: encoders, RTSP port, mount point, user name and password. |
| `Port` | `8000` | HTTP port of the ONVIF services. |
| `ListenAddress` | `"0.0.0.0"` | Local address the ONVIF services listen on; `0.0.0.0` means every interface. |
| `DeviceId` | derived from the computer name and port | The `urn:uuid:` address of the device in WS-Discovery. It stays the same across restarts, so a recorder keeps recognizing the camera. |
| `Manufacturer`, `Model`, `FirmwareVersion`, `SerialNumber`, `HardwareId` | `VisioForge`, `ONVIF Camera Server`, the SDK version, derived from `DeviceId`, empty | What `GetDeviceInformation` returns. |
| `Name`, `Location` | the computer name, empty | Published as the `onvif://www.onvif.org/name/…` and `…/location/…` scopes. Recorders show the name in their device list. |
| `DiscoveryEnabled` | `true` | Answer WS-Discovery probes and announce the camera with Hello and Bye. Set `false` to be reachable only by address. |
| `MJPEGEnabled` | `true` | Serve the MJPEG + G.711 sub stream as a second profile. |
| `MJPEGWidth` | `640` | Sub stream width; the height follows the source's aspect ratio. |
| `MJPEGMaxFrameRate` | `10` | Sub stream frame rate limit. |
| `MJPEGQuality` | `75` | JPEG quality of the sub stream, 1 to 100. |
| `DeviceServiceURL` | read-only | `http://<RTSP.Address>:<Port>/onvif/device_service`. `RTSP.Address` is `127.0.0.1` by default; set it to the computer's network address to get the URL to type into a recorder that cannot discover the camera. |

## What a Recorder Sees

| Profile token | Video | Audio | Stream URI |
|---|---|---|---|
| `profile_main` | H.264 at the source resolution and frame rate | AAC at the source sample rate | `rtsp://<host>:<RTSP port><Point>` |
| `profile_sub` | MJPEG, `MJPEGWidth` wide, up to `MJPEGMaxFrameRate` fps | G.711 μ-law, 8 kHz mono | `rtsp://<host>:<RTSP port><Point>/sub` |

The resolution, frame rate, H.264 profile and GOP length that the Media service reports are read from the running pipeline and the encoder settings. Until the source has delivered its first frames, Media requests wait up to five seconds and then fail with a SOAP fault, so a recorder never receives a made-up format.

Both profiles are fixed: a client can read every configuration and set it to its current value, but a change (another resolution, another bitrate) is refused with `ter:ConfigModify`. Change the stream in your code through the encoder settings instead. Clients can create and delete their own profiles from the existing configurations.

## Supported ONVIF Operations

- **Device service**: capabilities, services, device information, date and time, scopes (add, remove and set the configurable ones), discovery mode, host name, DNS, network interfaces, protocols, default gateway and users, all read-only. Operations that would change the host computer (reboot, factory reset, network, users, clock) return `ActionNotSupported`.
- **Media service**: profiles, stream URIs, video and audio sources, source and encoder configurations with their options, metadata configurations (none), synchronization point.
- **Event service**: pull-point and base subscriptions with renew and unsubscribe. The device publishes no event topics, so `PullMessages` returns an empty list after its timeout.

PTZ, imaging, analytics, recording and multicast are not offered.

## Tested Recorders

- **Agent DVR 8.4** (Windows 11): finds the camera by WS-Discovery, logs in, shows live video from the sub stream and records the main stream.
- **Milestone XProtect**: not tested. Milestone discontinued XProtect Essential+, its free edition, so there is no edition to test without a paid license.

## Network and Firewall

Open these ports for inbound traffic on the computer that runs the block:

| Port | Protocol | Purpose |
|---|---|---|
| 3702 | UDP (multicast 239.255.255.250) | WS-Discovery |
| `Port` (8000) | TCP | ONVIF services |
| `RTSP.Port` (8554) | TCP, plus UDP for RTP if the recorder streams over UDP | RTSP, also tunneled over HTTP |

WS-Discovery is multicast and does not cross routers. A recorder on another subnet can still add the camera by `DeviceServiceURL`. The addresses the block returns (service URLs, stream URIs) use the local address the client connected to, so they stay correct on a computer with several network adapters.

## Demo

The **ONVIF Camera Server** console sample in the Media Blocks SDK samples serves a webcam (or a test pattern) and, optionally, a microphone as an ONVIF camera.

## See Also

- [RTSP Server block](../RTSPServer/index.md)
- [ONVIF IP camera capture](../../videocapture/video-sources/ip-cameras/onvif.md)
- [ONVIF capture with post-processing](../Guides/onvif-capture-with-postprocessing.md)
