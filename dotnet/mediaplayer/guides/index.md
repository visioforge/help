---
title: Advanced Video Playback Guides and Tutorials in C# .NET
description: Master loop playback, position range, and platform-specific features with VisioForge Media Player SDK .NET guides, code samples, and tutorials.
sidebar_label: Additional Guides
order: 1
tags:
  - Media Player SDK
  - .NET
  - DirectShow
  - Windows
  - macOS
  - Linux
  - Android
  - iOS
  - Playback
  - Editing
primary_api_classes:
  - MediaPlayerCoreX
  - VideoView

---

# Advanced Media Player SDK .NET Guides & Tutorials

[Media Player SDK .NET](https://www.visioforge.com/media-player-sdk-net){ .md-button .md-button--primary target="_blank" }

## Overview

Explore advanced implementation techniques, specialized usage guides, and tutorials for the Media Player SDK .NET. These resources address specific development scenarios that require custom approaches, including loop playback, position range control, platform-specific implementations, and more.

## Available Guides

This curated collection of guides addresses specific advanced functionalities within the Media Player SDK .NET. Each guide provides practical instructions and insights to help you implement complex features effectively.

### Getting Started Guides

* [**Build a Video Player in C# (WinForms / WPF)**](video-player-csharp.md) - Step-by-step guide to building a Windows desktop video player in C# with file playback, timeline seeking, pause/resume, volume control, and playback speed adjustment using MediaPlayerCoreX.

* [**Avalonia Cross-Platform Player**](avalonia-player.md) - Full MVVM video player for Windows, macOS, and Linux from one Avalonia codebase.

* [**.NET MAUI Video Player**](maui-player.md) - Ship one C# codebase to iOS, Android, macOS, and Windows using the MAUI `VideoView` control and `MediaPlayerCoreX`.

* [**Build a Video Player in VB.NET**](video-player-vb-net.md) - Complete VB.NET guide for building a video player application with playback controls, timeline seeking, volume adjustment, and speed control with full Visual Basic code examples.

### Playback Control & Features

Explore specialized guides on controlling media playback with advanced features.

* [**Loop Mode and Position Range Playback**](loop-and-position-range.md) - Master loop playback and custom start-stop position (segment playback) features for both MediaPlayerCore (DirectShow) and MediaPlayerCoreX (GStreamer) engines. This comprehensive guide covers automatic restart when media reaches the end, playing specific segments between start and stop positions, and combining both for continuous segment loops. Learn how to implement video loops for kiosks or displays, create preview playback windows, test specific portions of media files, and build seamless background video loops. The guide includes detailed property references, events, code examples, best practices, troubleshooting tips, and a comparison table between both engines to help you choose the right approach for your application.

### Platform-Specific Implementation

Learn how to implement Media Player SDK .NET across different platforms and UI frameworks.

* [**Avalonia Player Implementation**](avalonia-player.md) - Comprehensive guide for implementing media playback in cross-platform Avalonia applications. Covers setup, integration, and platform-specific considerations for Windows, Linux, and macOS. Includes complete code examples and best practices for building professional media player applications with Avalonia UI framework.

* [**Android Player Implementation**](android-player.md) - Step-by-step guide for integrating media playback in Android applications using MediaPlayerCoreX. Learn how to set up video rendering, handle Android lifecycle events, manage permissions, and implement player controls in Android native and MAUI applications.

* [**Picture in Picture on iOS, tvOS and Mac Catalyst**](apple-picture-in-picture.md) - Keep a `MediaBlocksPipeline` playing in the system's floating window with `VideoViewSampleBuffer`, its play, pause and skip buttons driving the pipeline; HDR10 and HLG included.

## Additional Resources

Beyond the specific guides listed above, we offer a wealth of supplementary materials to support your development journey with the Media Player SDK .NET.

### Code Samples

Our extensive [GitHub repository](https://github.com/visioforge/.Net-SDK-s-samples) contains practical implementation examples. These samples demonstrate various SDK capabilities across different .NET frameworks including WPF, WinForms, WinUI, Avalonia, MAUI, Android, and iOS.

### Technical Support

If you encounter challenges during implementation, our technical documentation provides detailed solutions for common development questions.
