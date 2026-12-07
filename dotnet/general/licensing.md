---
title: Developer vs Release License — Debugger Validation Fails
description: Release licenses cannot be used while a debugger is attached, and Developer licenses require one. Use the right .vflicense file and fix the error.
sidebar_label: Licensing
tags:
  - Video Capture SDK
  - Media Player SDK
  - Video Edit SDK
  - Media Blocks SDK
  - .NET
  - Licensing
  - Troubleshooting
primary_api_classes:
  - LicenseManager
  - CertificateValidator

---

# Developer vs Release license: why validation fails under a debugger

A VisioForge license file is either a **Developer** or a **Release** license, and the SDK refuses a license whose type does not match how the process is running: a Release license is refused while a debugger is attached, and a Developer license is refused without one. It is the debugger that matters, not the Debug or Release build configuration of your project.

## The error messages

With a Release license and a debugger attached:

```text
Release licenses cannot be used while a debugger is attached. Use a Developer license while debugging, or run the application without a debugger. See https://www.visioforge.com/help/docs/dotnet/general/licensing/ for details.
```

With a Developer license and no debugger:

```text
Developer licenses require a debugger to be attached. Run the application under a debugger while developing, or use a Release license for production. See https://www.visioforge.com/help/docs/dotnet/general/licensing/ for details.
```

The engine logs the text as `License validation failed: …` and treats the license as invalid, so the SDK falls back to the 30-day trial — the trial watermark appears — and stops starting once the trial is over. When the trial has already expired, the Video Capture SDK .NET, Media Player SDK .NET and Video Edit SDK .NET engines with a video view attached also show the message in a message dialog before they refuse to start. Without a video view, as in Media Blocks SDK .NET, callback-based views and `PhotoCaptureView`, the message is logged only; `PhotoCaptureView` also draws no trial watermark.

## Developer vs Release license

| | Developer license | Release license |
|---|---|---|
| Use it for | development and debugging | the application you ship to your users |
| Debugger | a debugger must be attached, or the license is refused | no debugger, or the license is refused |
| Activation | online activation required, limited number of development machines | none, works fully offline |
| Certificate | `.vflicense` with `"type": "Developer"` | `.vflicense` with `"type": "Release"` |

Both files come in the same purchase e-mail, as separate `.vflicense` attachments. A free community license is issued the same way.

## What to do

- **Debugging your application:** load the Developer `.vflicense` before you start the engine, and run under the debugger as usual.
- **Running locally without a debugger:** load the Release `.vflicense`; use **Start Without Debugging** (Ctrl+F5 in Visual Studio) only with the Release certificate, because a Developer license needs an attached debugger.
- **Shipping the application:** load the Release `.vflicense`. A shipped application runs without a debugger, so a Developer license is refused there and the application falls back to the trial.

Each engine instance loads the certificate itself, before it starts:

```csharp
var licensePath = System.IO.Path.Combine(System.AppContext.BaseDirectory, "your.vflicense");
await capture.SetLicenseCertificateAsync(System.IO.File.ReadAllBytes(licensePath));
```

## Where the licenses come from

- Every paid license package includes both the Developer and the Release `.vflicense` files; the delivery e-mail explains which one to use where: [How to register a purchased product](https://www.visioforge.com/how-to-register-purchased-product).
- A free community license, with both files, is available at [Community license](https://www.visioforge.com/community-license); it keeps the trial watermark and the VisioForge logo on the video.
- The editions and what each one covers are on the [Licensing](https://www.visioforge.com/licensing) page.

## Related

- [Telemetry and privacy](telemetry.md) — what the SDK reports while a debugger is attached.
- [Troubleshooting](troubleshooting.md) — the other errors customers hit most often.
