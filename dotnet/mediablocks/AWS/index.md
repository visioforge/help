---
title: AWS S3 Cloud Media Storage - Source and Sink in C# .NET
description: Read and write media files to Amazon S3 in your pipeline using VisioForge Media Blocks SDK. Stream, transcode, and store video directly to cloud storage.
sidebar_label: Amazon Web Services
tags:
  - Media Blocks SDK
  - .NET
  - Windows
  - macOS
  - Linux
  - Android
  - iOS
primary_api_classes:
  - AWSS3SinkBlock
  - AWSS3SinkSettings
  - MP4SinkBlock
  - SystemVideoSourceBlock
  - VideoEncoderBlock

---

# AWS S3 Blocks - VisioForge Media Blocks SDK .NET

[Media Blocks SDK .NET](https://www.visioforge.com/media-blocks-sdk-net){ .md-button .md-button--primary target="_blank" }

AWS S3 blocks enable interaction with Amazon Simple Storage Service (S3) to read media files as sources or write media files as sinks within your pipelines.

## AWSS3SinkBlock

The `AWSS3SinkBlock` allows you to write media data from your pipeline to a file in an AWS S3 bucket. This is useful for storing recorded media, transcoded files, or other outputs directly to cloud storage.

#### Block info

Name: `AWSS3SinkBlock`.

| Pin direction | Media type | Pins count |
| --- | :---: | :---: |
| Input | Auto (depends on connected block) | 1 |

#### Settings

The `AWSS3SinkBlock` is configured using `AWSS3SinkSettings`. Key properties:

- `Uri` (string): The S3 object URI, in the form `s3://region/bucket/key` (e.g., "s3://us-east-1/your-bucket-name/path/to/output/file.mp4"). The region comes first, unlike the `s3://bucket/key` form in the AWS console. Alternatively, set `Bucket` and `Key` separately.
- `Bucket` (string): The target S3 bucket name.
- `Key` (string): The object key (path within the bucket).
- `AccessKey` (string): Your AWS Access Key.
- `SecretAccessKey` (string): Your AWS Secret Access Key.
- `Region` (string): The AWS region where the bucket is located (default `"us-west-1"`).
- `SessionToken` (string, optional): AWS temporary session token from STS, if using temporary credentials.
- `EndpointUri` (string, optional): Custom S3-compatible endpoint URI.
- `ContentType` (string, optional): The MIME type of the content being uploaded (e.g., "video/mp4").
- `ContentDisposition` (string, optional): Content-Disposition header to set for the uploaded object.
- `Metadata` (Dictionary&lt;string, string&gt;, optional): A map of user metadata to store with the object.
- `ForcePathStyle` (bool, optional): Force client to use path-style addressing for buckets.
- `PartSize` (ulong, optional, default 5 MB): Size in bytes of an individual part used for multipart upload.
- `OnError` (S3SinkOnError, optional): How to handle errors during upload.
- `RequestTimeout` (TimeSpan, optional, default 15s): Timeout for S3 requests (set to `TimeSpan.Zero` for infinity).
- `RetryAttempts` (uint, optional, default 5): Number of retry attempts before abandoning a request.

#### The sample pipeline

```mermaid
graph LR;
    SystemVideoSourceBlock-->VideoEncoderBlock;
    VideoEncoderBlock-->MP4SinkBlock;
    SystemAudioSourceBlock-->AudioEncoderBlock;
    AudioEncoderBlock-->MP4SinkBlock;
    MP4SinkBlock-->AWSS3SinkBlock;
```

#### Sample code

```csharp
var pipeline = new MediaBlocksPipeline();

// Create video source (e.g., webcam)
var videoDevice = (await DeviceEnumerator.Shared.VideoSourcesAsync())[0];
var videoSourceSettings = new VideoCaptureDeviceSourceSettings(videoDevice);
var videoSource = new SystemVideoSourceBlock(videoSourceSettings);

// Create audio source (e.g., microphone)
var audioDevice = (await DeviceEnumerator.Shared.AudioSourcesAsync())[0];
var audioSourceSettings = audioDevice.CreateSourceSettings(audioDevice.Formats[0].ToFormat());
var audioSource = new SystemAudioSourceBlock(audioSourceSettings);

// Create video encoder
var h264Settings = new OpenH264EncoderSettings(); // Example encoder settings
var videoEncoder = new H264EncoderBlock(h264Settings);

// Create audio encoder
var opusSettings = new OPUSEncoderSettings(); // Example encoder settings
var audioEncoder = new OPUSEncoderBlock(opusSettings);

// Create an MP4 muxer in mux-only mode — produces a muxed output pad instead of writing a file.
var mp4MuxSettings = new MP4SinkSettings(string.Empty) { MuxOnly = true };
var mp4Muxer = new MP4SinkBlock(mp4MuxSettings);

// Configure AWSS3SinkSettings
var s3SinkSettings = new AWSS3SinkSettings
{
    Uri = "s3://us-east-1/your-bucket-name/output/recorded-video.mp4",
    AccessKey = "YOUR_AWS_ACCESS_KEY",
    SecretAccessKey = "YOUR_AWS_SECRET_ACCESS_KEY",
    Region = "your-aws-region", // e.g., "us-east-1"
    ContentType = "video/mp4"
};

var s3Sink = new AWSS3SinkBlock(s3SinkSettings);

// Connect video path
pipeline.Connect(videoSource.Output, videoEncoder.Input);
pipeline.Connect(videoEncoder.Output, mp4Muxer.CreateNewInput(MediaBlockPadMediaType.Video));

// Connect audio path
pipeline.Connect(audioSource.Output, audioEncoder.Input);
pipeline.Connect(audioEncoder.Output, mp4Muxer.CreateNewInput(MediaBlockPadMediaType.Audio));

// Connect muxer to S3 sink
pipeline.Connect(mp4Muxer.Output, s3Sink.Input);

// Check if AWSS3Sink is available
if (!AWSS3SinkBlock.IsAvailable())
{
    Console.WriteLine("AWS S3 Sink Block is not available. Check SDK redistributables.");
    return;
}

// Start pipeline
await pipeline.StartAsync();

// ... wait for recording to finish ...

// Stop pipeline
await pipeline.StopAsync();
```

#### Remarks

You can check if the `AWSS3SinkBlock` is available at runtime using the static method `AWSS3SinkBlock.IsAvailable()`. This ensures that the necessary underlying GStreamer plugins and AWS SDK components are present.

#### Platforms

Windows, macOS, Linux. (Availability depends on GStreamer AWS plugin and AWS SDK support on these platforms).
