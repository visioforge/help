---
title: Stream to OBS, FFmpeg, and Zoom via Virtual Camera in C#
description: Stream video to OBS and FFMPEG from VisioForge Video Capture SDK. DirectShow virtual camera setup for WinForms, WPF, and Console apps with code examples.
sidebar_label: 3rd-Party Software Usage
order: 4
tags:
  - Video Capture SDK
  - .NET
  - DirectShow
  - Streaming

---

# Integrating Third-Party Software with Video Capture SDK

[Video Capture SDK .NET](https://www.visioforge.com/video-capture-sdk-net){ .md-button .md-button--primary target="_blank" }

## Overview

The Video Capture SDK .NET provides robust capabilities for integrating with various third-party software applications. This integration expands the functionality of your applications and allows for greater flexibility in video processing workflows.

## How Integration Works

The SDK uses Virtual Camera SDK as a bridge between our Video Capture SDK and third-party applications. This bridge creates a virtual camera device that can be detected and used by any DirectShow-compatible application in your development environment.

The Virtual Camera SDK is licensed separately: without its license key, set in `Virtual_Camera_Output_LicenseKey`, the virtual camera shows a TRIAL strip, and a Video Capture SDK .NET license does not remove it.

### Video Bridge

The virtual camera technology allows captured video streams to be seamlessly passed to external applications without quality loss or significant performance impact.

### Audio Bridge

In addition to video, an audio bridge is also provided, enabling complete audio-visual integration with external software.

## Compatible Applications

The virtual camera works with numerous DirectShow-compatible applications, including:

- OBS (Open Broadcaster Software)
- FFMPEG
- VLC Media Player
- Zoom and other conferencing software that supports DirectShow cameras
- Custom DirectShow applications

## Detailed Tutorials

Our step-by-step tutorials guide you through the integration process with popular applications:

- [FFMPEG Streaming Integration](ffmpeg-streaming.md) - Learn how to use FFMPEG with the SDK for powerful streaming capabilities
- [OBS Streaming Setup](obs-streaming.md) - Detailed guide for integrating with Open Broadcaster Software
- [Send Frames from Your C# App to Teams, Zoom and Browsers as a Virtual Webcam](../../general/guides/virtual-webcam-csharp.md) - Push frames your own code renders with the .NET Push API, without the Video Capture SDK
  
## Development Resources

We provide extensive documentation and examples to help you implement these integrations in your software projects. The integration works across all supported platforms:

- WinForms applications
- WPF (Windows Presentation Foundation) applications
- Console applications

---

For additional implementation examples and code samples, visit our [GitHub repository](https://github.com/visioforge/.Net-SDK-s-samples).
