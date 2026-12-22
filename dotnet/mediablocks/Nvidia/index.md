---
title: NVIDIA CUDA GPU Video Processing Blocks in C# .NET
description: Accelerate video conversion, resizing, and data transfer with Nvidia CUDA GPU blocks in VisioForge Media Blocks SDK pipelines for .NET.
sidebar_label: Nvidia
tags:
  - Media Blocks SDK
  - .NET
  - Windows
  - macOS
  - Linux
  - Android
  - iOS
primary_api_classes:
  - NVDataUploadBlock
  - NVDataDownloadBlock
  - NVVideoResizeBlock
  - NVVideoConverterBlock
  - NVDSDewarpBlock

---

# Nvidia Blocks - VisioForge Media Blocks SDK .NET

[Media Blocks SDK .NET](https://www.visioforge.com/media-blocks-sdk-net){ .md-button .md-button--primary target="_blank" }

Nvidia blocks leverage Nvidia GPU capabilities for accelerated media processing tasks such as data transfer, video conversion, and resizing.

For AI upscaling, denoising and deblurring on RTX GPUs, see [NVIDIA Video Super Resolution](video-super-resolution.md). To double or quadruple the frame rate on RTX 40 series and newer GPUs, see [NVIDIA Video Frame Generation](video-frame-generation.md). To convert SDR video to HDR10, see [NVIDIA TrueHDR](truehdr.md).

For AI speech enhancement on RTX GPUs, see [NVIDIA Studio Voice](studio-voice.md). To turn the eyes toward the camera or measure where people look, see [NVIDIA Eye Contact](eye-contact.md). To track people and get the 77 joints of each body in 2D or 3D, see [NVIDIA Body Pose](body-pose.md). To light people with an HDRI panorama and replace the background, see [NVIDIA Relighting](relighting.md). To find who is speaking and which audio belongs to which face, see [NVIDIA Active Speaker Detection](active-speaker-detection.md).

## NVDataDownloadBlock

Nvidia data download block. Downloads data from Nvidia GPU to system memory.

#### Block info

Name: NVDataDownloadBlock.

| Pin direction | Media type | Pins count |
| --- | :---: | :---: |
| Input video | Video (GPU memory) | 1 |
| Output video | Video (system memory) | 1 |

#### The sample pipeline

```mermaid
graph LR;
    NVCUDAConverterBlock-->NVDataDownloadBlock-->VideoRendererBlock;
```

#### Sample code

```csharp
// create pipeline
var pipeline = new MediaBlocksPipeline();

// create a source that outputs to GPU memory (e.g., a decoder or another Nvidia block)
// For example, NVDataUploadBlock or an NV-accelerated decoder
var upstreamNvidiaBlock = new NVDataUploadBlock(); // Conceptual: assume this block is properly configured

// create Nvidia data download block
var nvDataDownload = new NVDataDownloadBlock();

// create video renderer block
var videoRenderer = new VideoRendererBlock(pipeline, VideoView1); // Assuming VideoView1 is your display control

// connect blocks
// pipeline.Connect(upstreamNvidiaBlock.Output, nvDataDownload.Input); // Connect GPU source to download block
// pipeline.Connect(nvDataDownload.Output, videoRenderer.Input); // Connect download block (system memory) to renderer

// start pipeline
// await pipeline.StartAsync();
```

#### Remarks

This block is used to transfer video data from the Nvidia GPU's memory to the main system memory. This is typically needed when a GPU-processed video stream needs to be accessed by a component that operates on system memory, like a CPU-based encoder or a standard video renderer.
Ensure that the correct Nvidia drivers and CUDA toolkit are installed for this block to function.
Use `NVDataDownloadBlock.IsAvailable()` to check if the block can be used.

#### Platforms

Windows, Linux (Requires Nvidia GPU and appropriate drivers/SDK).

## NVDataUploadBlock

Nvidia data upload block. Uploads data to Nvidia GPU from system memory.

#### Block info

Name: NVDataUploadBlock.

| Pin direction | Media type | Pins count |
| --- | :---: | :---: |
| Input video | Video (system memory) | 1 |
| Output video | Video (GPU memory) | 1 |

#### The sample pipeline

```mermaid
graph LR;
    SystemVideoSourceBlock-->NVDataUploadBlock-->H264EncoderBlock;
```

#### Sample code

```csharp
// create pipeline
var pipeline = new MediaBlocksPipeline();

// create a video source (e.g., SystemVideoSourceBlock or UniversalSourceBlock).
// UniversalSourceBlock requires UniversalSourceSettings via the async factory:
var sourceSettings = await UniversalSourceSettings.CreateAsync("input.mp4");
var videoSource = new UniversalSourceBlock(sourceSettings);

// create Nvidia data upload block
var nvDataUpload = new NVDataUploadBlock();

// create an Nvidia accelerated encoder (e.g., an H264EncoderBlock with NVENC settings)
// var nvEncoder = new H264EncoderBlock(new NVENCH264EncoderSettings()); // Conceptual

// connect blocks
// pipeline.Connect(videoSource.VideoOutput, nvDataUpload.Input); // Connect system memory source to upload block
// pipeline.Connect(nvDataUpload.Output, nvEncoder.Input); // Connect upload block (GPU memory) to NV encoder

// start pipeline
// await pipeline.StartAsync();
```

#### Remarks

This block is used to transfer video data from main system memory to the Nvidia GPU's memory. This is typically a prerequisite for using Nvidia-accelerated processing blocks like encoders, decoders, or filters that operate on GPU memory.
Ensure that the correct Nvidia drivers and CUDA toolkit are installed for this block to function.
Use `NVDataUploadBlock.IsAvailable()` to check if the block can be used.

#### Platforms

Windows, Linux (Requires Nvidia GPU and appropriate drivers/SDK).

## NVVideoConverterBlock

Nvidia video converter block. Performs color space conversions and other video format conversions using the Nvidia GPU.

#### Block info

Name: NVVideoConverterBlock.

| Pin direction | Media type | Pins count |
| --- | :---: | :---: |
| Input video | Video (GPU memory) | 1 |
| Output video | Video (GPU memory, possibly different format) | 1 |

#### The sample pipeline

```mermaid
graph LR;
    NVDataUploadBlock-->NVVideoConverterBlock-->NVDataDownloadBlock;
```

#### Sample code

```csharp
// create pipeline
var pipeline = new MediaBlocksPipeline();

// Assume video data is already in GPU memory via NVDataUploadBlock or an NV-decoder
// var nvUploadedSource = new NVDataUploadBlock(); // Conceptual
// pipeline.Connect(systemMemorySource.Output, nvUploadedSource.Input);


// create Nvidia video converter block
var nvVideoConverter = new NVVideoConverterBlock();
// Specific conversion settings might be applied here if the block has properties for them.

// Assume we want to download the converted video back to system memory
// var nvDataDownload = new NVDataDownloadBlock(); // Conceptual

// connect blocks
// pipeline.Connect(nvUploadedSource.Output, nvVideoConverter.Input);
// pipeline.Connect(nvVideoConverter.Output, nvDataDownload.Input);
// pipeline.Connect(nvDataDownload.Output, videoRenderer.Input); // Or to another system memory component

// start pipeline
// await pipeline.StartAsync();
```

#### Remarks

The `NVVideoConverterBlock` is used for efficient video format conversions (e.g., color space, pixel format) leveraging the Nvidia GPU. This is often faster than CPU-based conversions, especially for high-resolution video. It typically operates on video data already present in GPU memory.
Ensure that the correct Nvidia drivers and CUDA toolkit are installed.
Use `NVVideoConverterBlock.IsAvailable()` to check if the block can be used.

#### Platforms

Windows, Linux (Requires Nvidia GPU and appropriate drivers/SDK).

## NVVideoResizeBlock

Nvidia video resize block. Resizes video frames using the Nvidia GPU.

#### Block info

Name: NVVideoResizeBlock.

| Pin direction | Media type | Pins count |
| --- | :---: | :---: |
| Input video | Video (GPU memory) | 1 |
| Output video | Video (GPU memory, resized) | 1 |

#### Settings

The `NVVideoResizeBlock` is configured using a `VisioForge.Core.Types.Size` object passed to its constructor.

- `Resolution` (`VisioForge.Core.Types.Size`): Specifies the target output resolution (Width, Height) for the video.

#### The sample pipeline

```mermaid
graph LR;
    NVDataUploadBlock-->NVVideoResizeBlock-->H264EncoderBlock;
```

#### Sample code

```csharp
// create pipeline
var pipeline = new MediaBlocksPipeline();

// Target resolution for resizing
var targetResolution = new VisioForge.Core.Types.Size(1280, 720);

// Assume video data is already in GPU memory via NVDataUploadBlock or an NV-decoder
// var nvUploadedSource = new NVDataUploadBlock(); // Conceptual
// pipeline.Connect(systemMemorySource.Output, nvUploadedSource.Input);

// create Nvidia video resize block
var nvVideoResize = new NVVideoResizeBlock(targetResolution);

// Assume the resized video will be encoded by an NV-encoder
// var nvEncoder = new H264EncoderBlock(new NVENCH264EncoderSettings()); // Conceptual

// connect blocks
// pipeline.Connect(nvUploadedSource.Output, nvVideoResize.Input);
// pipeline.Connect(nvVideoResize.Output, nvEncoder.Input);

// start pipeline
// await pipeline.StartAsync();
```

#### Remarks

The `NVVideoResizeBlock` performs video scaling operations efficiently using the Nvidia GPU. This is useful for adapting video streams to different display resolutions or encoding requirements. It typically operates on video data already present in GPU memory.
Ensure that the correct Nvidia drivers and CUDA toolkit are installed.
Use `NVVideoResizeBlock.IsAvailable()` to check if the block can be used.

#### Platforms

Windows, Linux (Requires Nvidia GPU and appropriate drivers/SDK).

## NVDSDewarpBlock

Nvidia DeepStream dewarp block. Performs dewarping transformations for fisheye and wide-angle camera distortion correction using GPU acceleration.

#### Block info

Name: NVDSDewarpBlock.

| Pin direction | Media type | Pins count |
| --- | :---: | :---: |
| Input video | Video (GPU memory) | 1 |
| Output video | Video (GPU memory) | 1 |

#### The sample pipeline

```mermaid
graph LR;
    NVDataUploadBlock-->NVDSDewarpBlock-->NVDataDownloadBlock;
```

#### Sample code

```csharp
// create pipeline
var pipeline = new MediaBlocksPipeline();

// Upload video to GPU memory
var nvUpload = new NVDataUploadBlock();

// Configure dewarp settings for fisheye correction. Camera calibration and projection
// parameters live in the DeepStream-format ConfigFile; the .NET settings object only
// holds the top-level knobs (GPU id, memory type, source id, config-file path).
var dewarpSettings = new NVDSDewarpSettings
{
    Enabled = true,
    NumSourcePlanes = 1,
    ConfigFile = "config_dewarper.txt",
    GpuId = 0,
    SourceId = 0
};

// Create dewarp block
var nvDewarp = new NVDSDewarpBlock(dewarpSettings);

// Download from GPU if needed
var nvDownload = new NVDataDownloadBlock();

// Connect blocks
pipeline.Connect(nvUpload.Output, nvDewarp.Input);
pipeline.Connect(nvDewarp.Output, nvDownload.Input);

// Start pipeline
await pipeline.StartAsync();
```

#### Remarks

The `NVDSDewarpBlock` is part of Nvidia's DeepStream SDK and provides GPU-accelerated dewarping for correcting distortion from fisheye and wide-angle cameras. This is essential for surveillance, automotive, and 360-degree video applications.

Requires Nvidia DeepStream SDK and compatible GPU.
Use `NVDSDewarpBlock.IsAvailable()` to check availability.

#### Platforms

Linux (Requires Nvidia DeepStream SDK, Jetson or compatible GPU).
