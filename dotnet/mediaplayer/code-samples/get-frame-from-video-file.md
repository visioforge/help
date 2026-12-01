---
title: Extract Video Frames in C# .NET — Bitmap, SKBitmap, Byte[]
description: Get video frames as Bitmap, SKBitmap, or byte arrays using VisioForge Media Player SDK .NET. Seek to any timestamp and batch-generate thumbnails.
tags:
  - Media Player SDK
  - .NET
  - MediaPlayerCore
  - VideoEditCore
  - Windows
  - Playback
  - Editing
  - MP4
  - C#
primary_api_classes:
  - MediaInfoReaderX
  - VideoEditCore
  - MediaPlayerCore
  - ExtractFrameWithVideoEditCore
  - ExtractFrameWithMediaPlayerCore

video:
  id: 2GXm1FzzOxA
  upload_date: 2026-12-01T11:10:43Z
  duration: PT9M18S
---

# Extracting Video Frames from Video Files in .NET

[Media Player SDK .NET](https://www.visioforge.com/media-player-sdk-net){ .md-button .md-button--primary target="_blank" }

Video frame extraction is a common requirement in many multimedia applications. Whether you're building a video editing tool, creating thumbnails, or performing video analysis, extracting specific frames from video files is an essential capability. This guide explains different approaches to capturing frames from video files in .NET applications.

!!! tip "AI coding agents: use the VisioForge MCP server"

    Building this with **Claude Code**, **Cursor**, or another AI coding agent?
    Connect to the public [VisioForge MCP server](../../general/mcp-server-usage.md)
    at `https://mcp.visioforge.com/mcp` for structured API lookups, runnable
    code samples, and deployment guides — more accurate than grepping
    `llms.txt`. No authentication required.

    Claude Code: `claude mcp add --transport http visioforge-sdk https://mcp.visioforge.com/mcp`

## Why Extract Video Frames?

There are numerous use cases for video frame extraction:

- Creating thumbnail images for video galleries
- Extracting key frames for video analysis
- Generating preview images at specific timestamps
- Building video editing tools with frame-by-frame precision
- Creating timelapse sequences from video footage
- Capturing still images from video recordings

## Understanding Video Frame Extraction

Video files contain sequences of frames displayed at specific intervals to create the illusion of motion. When extracting a frame, you're essentially capturing a single image at a specific timestamp within the video. This process involves:

1. Opening the video file
2. Seeking to the specific timestamp
3. Decoding the frame data
4. Converting it to an image format

## Frame Extraction Methods in .NET

There are several approaches to extract frames from video files in .NET, depending on your requirements and environment.

### Using Windows-Specific SDK Components

For Windows-only applications, the classic SDK components offer straightforward methods for frame extraction:

```csharp
// Using VideoEditCore for frame extraction
using VisioForge.Core.VideoEdit;
using VisioForge.Core.Types.MediaPlayer;

public void ExtractFrameWithVideoEditCore()
{
    var videoEdit = new VideoEditCore();
    var bitmap = videoEdit.Helpful_GetFrameFromFile(
        "C:\\Videos\\sample.mp4",
        TimeSpan.FromSeconds(5),
        oldWay: false,
        MediaPlayerSourceMode.FFMPEG);
    bitmap.Save("C:\\Output\\frame.png");
}

// Using MediaPlayerCore for frame extraction
using VisioForge.Core.MediaPlayer;
using VisioForge.Core.Types.MediaPlayer;

public void ExtractFrameWithMediaPlayerCore()
{
    var mediaPlayer = new MediaPlayerCore();
    var bitmap = mediaPlayer.Helpful_GetFrameFromFile(
        "C:\\Videos\\sample.mp4",
        TimeSpan.FromSeconds(10),
        oldWay: false,
        MediaPlayerSourceMode.FFMPEG);
    bitmap.Save("C:\\Output\\frame.png");
}
```

The `Helpful_GetFrameFromFile` method simplifies the process by handling the file opening, seeking, and frame decoding operations in a single call. All four arguments are required: the file path, the seek timestamp, an `oldWay` flag (pass `false` for the modern decoder path), and a `MediaPlayerSourceMode` engine selector (`FFMPEG` or `File_DS`).

### Cross-Platform Solutions with X-Engine

Modern .NET applications often need to run on multiple platforms. The X-engine provides cross-platform capabilities for video frame extraction:

#### Extracting Frames as System.Drawing.Bitmap

The most common approach is to extract frames as `System.Drawing.Bitmap` objects:

```csharp
using VisioForge.Core.MediaInfoReaderX;

public void ExtractFrameAsBitmap()
{
    // Extract the frame at the beginning of the video (TimeSpan.Zero)
    var bitmap = MediaInfoReaderX.GetFileSnapshotBitmap("C:\\Videos\\sample.mp4", TimeSpan.Zero);
    
    // Extract a frame at 30 seconds into the video
    var frame30sec = MediaInfoReaderX.GetFileSnapshotBitmap("C:\\Videos\\sample.mp4", TimeSpan.FromSeconds(30));
    
    // Save the extracted frame
    bitmap.Save("C:\\Output\\first-frame.png");
    frame30sec.Save("C:\\Output\\frame-30sec.png");
}
```

#### Extracting Frames as SkiaSharp Bitmaps

For applications using SkiaSharp for graphics processing, you can extract frames directly as `SKBitmap` objects:

```csharp
using VisioForge.Core.MediaInfoReaderX;
using SkiaSharp;

public void ExtractFrameAsSkiaBitmap()
{
    // Extract the frame at 15 seconds into the video
    var skBitmap = MediaInfoReaderX.GetFileSnapshotSKBitmap("C:\\Videos\\sample.mp4", TimeSpan.FromSeconds(15));
    
    // Work with the SKBitmap
    using (var image = SKImage.FromBitmap(skBitmap))
    using (var data = image.Encode(SKEncodedImageFormat.Png, 100))
    using (var stream = File.OpenWrite("C:\\Output\\frame-skia.png"))
    {
        data.SaveTo(stream);
    }
}
```

#### Saving One Frame a Minute as PNG

A complete console app: it saves nine frames as PNG files, one a minute from 0:30 to 8:30. `GetFileSnapshotSKBitmap` returns `null` when there is no frame at a position, for example past the end of the file, so that position is skipped. `SKBitmap.Encode` writes the PNG. On a 10-minute, 1280x720 H.264 movie the nine frames took about three seconds.

<!-- vf-compile -->
```csharp
using System;
using System.IO;
using SkiaSharp;
using VisioForge.Core;
using VisioForge.Core.MediaInfoReaderX;

await VisioForgeX.InitSDKAsync();
for (var sec = 30; sec < 540; sec += 60)
{
    using var frame = MediaInfoReaderX
        .GetFileSnapshotSKBitmap("movie.mp4",
            TimeSpan.FromSeconds(sec));
    if (frame == null) continue;
    using var png = frame.Encode(
        SKEncodedImageFormat.Png, 100);
    File.WriteAllBytes($"frame-{sec}.png",
        png.ToArray());
}
VisioForgeX.DestroySDK();
```

The full project is [extract-frames-short-console](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Player%20SDK%20X/_VideoTutorials/extract-frames-short-console), a Windows x64 console app that references the SDK's native packages for that platform, `VisioForge.CrossPlatform.Core.Windows.x64` and `VisioForge.CrossPlatform.Libav.Windows.x64`. File names are relative to the working directory, so put `movie.mp4` in the folder you start the app from.

The video tutorial builds a WPF app on the same call: it spreads frames over the file, shows them as thumbnails and saves them as PNG.

<div class="video-wrapper">
  <iframe src="https://www.youtube.com/embed/2GXm1FzzOxA?controls=1" title="Extract Frames From a Video in C# WPF - YouTube tutorial" frameborder="0" allowfullscreen></iframe>
</div>

[Source code on GitHub](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Player%20SDK%20X/_VideoTutorials/extract-frames-csharp-wpf)

??? note "Video transcript"

    **What we build**

    Let's extract frames and thumbnails from a video file in a C# WPF app, with the VisioForge Media Player SDK. Here's what we build. Pick a video file and how many frames you want. The app spreads them evenly over the file, extracts each one, and shows them as thumbnails with their time. Click one to see it full size, and save one frame or all of them as PNG files. This is the finished app, with eight frames from Big Buck Bunny, by the Blender Foundation, under a Creative Commons Attribution license.

    **Prerequisites**

    You need Windows 10 or 11, and Visual Studio 2026 with the .NET desktop development workload. The project is a WPF app on .NET 10. And a video file whose container states its length, as most files do. The frame API is MediaInfoReaderX, and the same calls run on macOS, Linux, Android and iOS.

    **Create a WPF project**

    In Visual Studio, create a new project. Search for WPF, and pick WPF Application for C#. Name the project ExtractFramesWpf. Choose .NET 10 and click Create. Visual Studio opens MainWindow.xaml, with the designer above and the XAML below.

    **Add the NuGet packages**

    Now add three NuGet packages. The Media Player SDK itself. CrossPlatform Core, the GStreamer runtime the SDK is built on. And CrossPlatform Libav, with the FFmpeg codecs that decode most video files. Or use the NuGet Package Manager: right-click the project, Manage NuGet Packages, and install VisioForge.DotNet.MediaPlayer from the Browse tab. Then install the Core and Libav packages for Windows x64. The Installed tab lists all three. These are the x64 packages, so set PlatformTarget to x64 in the project file.

    **Build the window in XAML**

    The window is written in XAML: the toolbar on top, the thumbnails on the left and the preview on the right, and the designer draws it right away. The window names its Loaded and Closing handlers. The grid has three rows, the toolbar, the frames and a status line, and two columns: the thumbnails, and the preview at twice their width. The toolbar holds a text box for the file with a browse button, a slider that picks from four to sixteen frames with its value next to it, and the Extract and Save all buttons. Both buttons start disabled: Extract until the SDK has loaded, and Save all until there are frames. The thumbnails are a ListBox. Its items panel is a WrapPanel, so they fill rows. Each item is an image 160 pixels wide with its time under it, bound to a Frame object we write next. The preview is one Image on the right. Under the frames go the status line and the Save frame button.

    **The code-behind**

    MainWindow.xaml.cs starts with these usings: the WPF namespaces, Microsoft.Win32 for the dialogs, SkiaSharp for the frame bitmap, and the VisioForge namespaces. Each extracted frame is a small class: its position in the file, the time to show, with milliseconds, the frame as PNG bytes, and the thumbnail the list binds to. The window keeps an observable collection of frames, which is the list's items source, and one cancellation token source, for a close during an extraction.

    **Initialize the SDK**

    When the window loads, await VisioForgeX.InitSDKAsync once, then enable Extract. If the window was closed in the meantime, it closes now that the SDK is up.

    **Spread the frames over the file**

    The browse button shows an OpenFileDialog filtered to video files. Extract disables the buttons, clears the old frames, and awaits ExtractAsync with the file, the number from the slider and the token. Then the buttons come back. ExtractAsync first needs the length of the file, and MediaInfoReaderX reads it. OpenAsync returns false when it cannot read the file, and the first video stream carries the duration. A file with no video stream stops here with a message, and so does one that does not state its length. Then a loop, one pass per frame. It splits the video into equal parts and takes the middle of each, so no frame falls on the very first or the very last moment of the file. The status line counts along.

    **Extract a frame**

    This is the whole extraction: one call. GetFileSnapshotSKBitmap opens the file, seeks to the position, decodes one frame and returns it as a SkiaSharp bitmap, or null when there is no frame there. It blocks while it decodes, so it runs in Task.Run, off the UI thread. The bitmap is encoded to PNG bytes at once, and disposed. Each frame that came back joins the list, with a thumbnail decoded 320 pixels wide: twice the 160 on screen, so it stays sharp on a high-DPI display. Last, the status line says how many frames came out. LoadImage turns the PNG bytes into a WPF image. DecodePixelWidth decodes it smaller for a thumbnail, and zero keeps the full frame. Freeze makes it read-only, which also makes it cheaper to draw.

    **Preview and save**

    Selecting a thumbnail decodes its full frame into the preview and enables Save frame. A saved file is named after the frame's time, with milliseconds, so two frames close together never share a name. Save frame shows a SaveFileDialog with that name, and writes the PNG bytes as they are, with no second encode. A write error goes to the status line. Save all asks for a folder with OpenFolderDialog, new in .NET 8, and writes every frame there under its own name.

    **Close the window**

    Extract is disabled while the SDK loads and while frames are extracted. A close at that moment cancels the token and waits: the snapshot call returns without a frame, the loop stops, and the window closes by itself. Otherwise, DestroySDK releases the SDK.

    **Run it**

    Run the app from Visual Studio. Once the SDK has loaded, Extract is enabled. Click the browse button and pick the video. Click Extract. The frames come in one by one, each with its time. Click a thumbnail to see the frame at full size. Save frame suggests a file name made of the frame's time. Save it. Drag the slider to sixteen and extract again: twice as many frames, closer together. Save all asks for a folder and writes all sixteen frames there, and the status line says where. Then close the window.

    **Common mistakes**

    A few common mistakes. Calling GetFileSnapshotSKBitmap on the UI thread: it blocks while it decodes, and the window freezes. Not checking for null: past the end of the file there is no frame. A file that cannot seek: the frame then comes from the start, and the time on it is the one you asked for, not the one you got. Some formats give the nearest decodable frame rather than the exact one. And leaving out the Libav package: most video files then do not decode.

    **Next steps**

    There are also guides for the same frames as a Bitmap or as raw RGB bytes, for a full video player with a timeline, for finding a moment in a video by describing it in text, and for deploying the redists with your app. The full source is on GitHub, and the docs are at visioforge.com/help. Thanks for watching.

#### Working with Raw RGB Data

For more advanced scenarios or when you need direct pixel manipulation, you can extract frames as RGB byte arrays:

```csharp
using VisioForge.Core.MediaInfoReaderX;

public void ExtractFrameAsRGBArray()
{
    // GetFileSnapshotRGB returns Tuple<byte[], int, int>: pixels + width + height.
    var snapshot = MediaInfoReaderX.GetFileSnapshotRGB("C:\\Videos\\sample.mp4", TimeSpan.FromSeconds(20));
    byte[] rgbData = snapshot.Item1;
    int width = snapshot.Item2;
    int height = snapshot.Item3;

    // Process the RGB data — the buffer holds R, G, B values for each pixel; width and
    // height come directly from the tuple, so no separate metadata call is needed.
}
```

## Best Practices for Video Frame Extraction

When implementing video frame extraction in your applications, consider these best practices:

### Performance Considerations

- Extracting frames can be CPU-intensive, especially for high-resolution videos
- Consider implementing caching mechanisms for frequently accessed frames
- For batch extraction, implement parallel processing where appropriate

```csharp
// Example of parallel frame extraction
public void ExtractMultipleFramesInParallel(string videoPath, TimeSpan[] timestamps)
{
    Parallel.ForEach(timestamps, timestamp => {
        var bitmap = MediaInfoReaderX.GetFileSnapshotBitmap(videoPath, timestamp);
        bitmap.Save($"C:\\Output\\frame-{timestamp.TotalSeconds}.png");
    });
}
```

### Error Handling

Always implement proper error handling when working with video files:

```csharp
public Bitmap SafeExtractFrame(string videoPath, TimeSpan position)
{
    try
    {
        return MediaInfoReaderX.GetFileSnapshotBitmap(videoPath, position);
    }
    catch (FileNotFoundException)
    {
        Console.WriteLine("Video file not found");
    }
    catch (InvalidOperationException)
    {
        Console.WriteLine("Invalid position in video");
    }
    catch (Exception ex)
    {
        Console.WriteLine($"Error extracting frame: {ex.Message}");
    }
    
    return null;
}
```

### Memory Management

Proper memory management is crucial, especially when working with large video files:

```csharp
public void ExtractFrameWithProperDisposal()
{
    Bitmap bitmap = null;
    try
    {
        bitmap = MediaInfoReaderX.GetFileSnapshotBitmap("C:\\Videos\\sample.mp4", TimeSpan.FromSeconds(5));
        // Process the bitmap...
    }
    finally
    {
        bitmap?.Dispose();
    }
}
```

## Common Applications

Frame extraction is used in various multimedia applications:

- **Video Players**: Generating preview thumbnails
- **Media Libraries**: Creating video thumbnails for gallery views
- **Video Analysis**: Extracting frames for computer vision processing
- **Content Management**: Creating preview images for video assets
- **Video Editing**: Providing visual reference for timeline editing

## Conclusion

Extracting frames from video files is a powerful capability for .NET developers working with multimedia content. Whether you're building Windows-specific applications or cross-platform solutions, the methods described in this guide provide efficient ways to capture and work with video frames.

By understanding the different approaches and following best practices, you can implement robust frame extraction functionality in your .NET applications.

## See also

Once you can pull a frame at any timestamp, you can index and search the whole file by content:

- [Semantic video search](../../general/ai/semantic-video-search.md) — find a moment by describing it in plain text, then seek to that timestamp to extract the frame.
- [Open-vocabulary detection](../../general/ai/open-vocabulary-detection.md) — detect any object you can name in a text prompt, with no training data.

---
For more code samples and examples, visit our [GitHub repository](https://github.com/visioforge/.Net-SDK-s-samples).