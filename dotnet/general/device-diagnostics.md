---
title: Device Diagnostics Report Tool for .NET SDK Support
description: Collect a device diagnostics report for VisioForge .NET SDK support — capture devices, ONVIF, NDI, DeckLink, formats, a 5 s probe and logs. Nothing is uploaded.
sidebar_label: Device Diagnostics
tags:
  - Video Capture SDK
  - Media Blocks SDK
  - Media Player SDK
  - .NET
  - Diagnostics
primary_api_classes:
  - VideoCaptureCore
  - VideoCaptureCoreX
  - DeviceEnumerator

---

# Device Diagnostics Report Tool

The **Device Diagnostics** tool is a WPF demo that collects in one ZIP what VisioForge support needs to understand a device problem: the capture devices of both engines, the formats they report, whether each opens, the result of a 5-second probe of a source you select, and the SDK log of that session. Attach the ZIP to your support ticket.

## What the report collects

- **System**: Windows version and build, process architecture, .NET and SDK version, GPU names and driver versions, availability of hardware decoders and encoders (D3D11, NVENC, Quick Sync, AMF, Media Foundation), and whether the GStreamer runtime and the classic redistributables are present.
- **Devices**: local video and audio devices of the DirectShow (classic) and GStreamer (X) engines, DeckLink video and audio devices, NDI sources and ONVIF cameras discovered on the network. For each device: driver name, version, provider and date when the registry has them, the formats it reports, and whether a test start delivered data (`opens`).
- **Probes**: for the source you probe: the requested format, the negotiated width and height and, when the engine reports it, the pixel format, the time to the first frame, the number of frames or audio buffers, the delivered frame rate, the duration, any error the SDK reported, and the name of the snapshot file.
- **ZIP contents**: `report.txt` (the same data as text), `report.json` (schema version 1) and `logs/` with the SDK log files of the scan and the probes.

```text
VisioForgeDiagnostics_20261214_120000.zip
  report.txt
  report.json
  logs/<SDK log files>
VisioForgeDiagnostics_20261214_120000_snapshot.jpg
```

## What it never collects

- **Nothing is uploaded.** The tool writes the files to the folder you pick and sends nothing over the network. Telemetry is switched off before the SDK starts.
- **No video or audio is recorded.** A probe starts the source with no recording output, takes one snapshot at 2 seconds and stops after 5 seconds.
- **No credentials, IP addresses, device paths, serial numbers, host names or user names** reach the report. Before anything is written, the tool replaces URI user info (`rtsp://user:pass@host`) with `***`, the values of credential query parameters (`user`, `password`, `token`, `key` and similar) with `***`, the login and password you typed for a network source with `***`, and IPv4 and IPv6 addresses with `<ip>`. NDI sources are listed as `NDI source <n>` (a default NDI sender name carries its host name) and ONVIF cameras as `ONVIF camera <n>`, with the manufacturer and model added when the login succeeds.

## Where the tool is

The source code is the **Device Diagnostics** demo in the demo projects installed with the SDK, in `Demos\Video Capture SDK X\WPF\CSharp\Device Diagnostics`, and in the samples repository: [Device Diagnostics demo](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Video%20Capture%20SDK%20X/WPF/CSharp/Device%20Diagnostics).

It is a .NET 10 WPF project for Windows x64 (`Device Diagnostics net10.csproj` in the installed demos, `Device Diagnostics.csproj` in the repository). Open the `net10` solution of the Video Capture SDK X WPF demos or the project itself in Visual Studio, build it and run it. No installer component is required: the projects installed with the SDK already reference the NuGet packages, and inside the repository the project references the SDK source directly.

## Licence

The tool runs on the SDK trial or on your own licence. To use your licence, click **Load licence...**, pick your `.vflicense` file, and the certificate is kept in memory and applied to every engine before it starts. The `system.licence` field of the report says `certificate` or `trial`; the file content is never written to the report. When the trial has expired and no licence is loaded, the start is refused and the error text is recorded in the probe errors.

## Scan, probe and save

1. Click **Scan**. The tool lists the devices of both engines, DeckLink, NDI and ONVIF, then starts every local video and audio device for a moment (no output, 3-second timeout) to check whether it opens. Cancel stops a scan in progress.
2. Select a device, pick a format (or leave `(default)`), and for an ONVIF camera type the login and password. Click **Probe selected**: the source starts in the engine that lists it, the preview is shown in the window, and after 5 seconds it stops. The probe reports the first-frame time, the frame count, the delivered frame rate and the negotiated format.
3. Click **Save report** and choose a folder (the default is `Documents\VisioForge Diagnostics`). The tool writes `VisioForgeDiagnostics_<date>_<time>.zip` there, with the snapshot `VisioForgeDiagnostics_<date>_<time>_snapshot.jpg` beside it, never inside the ZIP.

Compare the delivered frame rate with the frame rate of the format you requested, and check the snapshot: a black or frozen image with a low frame rate points to a driver, cable or power problem at the device.

## Attach the ZIP to your ticket

Attach the ZIP to your support ticket and say in a few words what went wrong and which device was selected. The snapshot is a single video frame: attach it as well when the problem is visual. Log files are covered by the same scrubbing as the report; you can open `report.txt` first to see what you are sending. For manual log collection without the tool, see [Sending Logs](sendlogs.md).
