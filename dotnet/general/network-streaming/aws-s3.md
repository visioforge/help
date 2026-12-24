---
title: Streaming Video and Audio to Amazon S3 in .NET SDK
description: Implement AWS S3 video and audio streaming in .NET with configuration, encoding settings, error handling, and best practices for media output.
tags:
  - Video Capture SDK
  - Media Blocks SDK
  - .NET
  - MediaBlocksPipeline
  - VideoCaptureCoreX
  - Windows
  - macOS
  - Linux
  - Android
  - iOS
  - Capture
  - Streaming
  - Encoding
  - C#
primary_api_classes:
  - AWSS3Output
  - AWSS3SinkSettings
  - IVideoEncoder
  - IAudioEncoder
  - IMediaBlockSettings

---

# AWS S3 Output

[Video Capture SDK .NET](https://www.visioforge.com/video-capture-sdk-net){ .md-button .md-button--primary target="_blank" } [Media Blocks SDK .NET](https://www.visioforge.com/media-blocks-sdk-net){ .md-button .md-button--primary target="_blank" }

[VideoCaptureCoreX](#){ .md-button } [MediaBlocksPipeline](#){ .md-button }

The AWS S3 Output functionality in VisioForge SDKs enables direct video and audio output streaming to Amazon S3 storage. This guide will walk you through setting up and using AWS S3 output in your applications.

## Overview

The `AWSS3Output` class is a specialized output handler within the VisioForge SDKs that facilitates video and audio output streaming to Amazon Web Services (AWS) S3 storage. This class implements `IVideoCaptureXBaseOutput` for video capture scenarios, along with processing capabilities for both video and audio content. `VideoEditCoreX` renders to local files only and does not accept it.

## Class Implementation

```csharp
public class AWSS3Output : IVideoCaptureXBaseOutput, IOutputVideoProcessor, IOutputAudioProcessor
```

## Key Features

The `AWSS3Output` class provides a comprehensive solution for streaming media content to AWS S3 by managing:

- Video encoding configuration
- Audio encoding configuration
- Custom media processing
- AWS S3-specific settings

## Properties

### Video Encoder Settings

```csharp
public IVideoEncoder Video { get; set; }
```

Controls the video encoding process. The selected video encoder must be compatible with the configured sink settings. This property allows you to specify compression methods, quality settings, and other video-specific parameters.

### Audio Encoder Settings

```csharp
public IAudioEncoder Audio { get; set; }
```

Manages audio encoding configuration. Like the video encoder, the audio encoder must be compatible with the sink settings. This property enables control over audio quality, compression, and format settings.

### Sink Settings

```csharp
public IMediaBlockSettings Sink { get; set; }
```

Defines the output destination configuration. In this context, it contains AWS S3-specific settings for the media output stream.

### Custom Processing Blocks

```csharp
public MediaBlock CustomVideoProcessor { get; set; }
```

```csharp
public MediaBlock CustomAudioProcessor { get; set; }
```

Allow for additional processing of video and audio streams before they are encoded and uploaded to S3. These blocks can be used for implementing custom filters, transformations, or analysis of the media content.

### AWS S3 Configuration

```csharp
public AWSS3SinkSettings Settings { get; set; }
```

Contains all AWS S3-specific configuration options, including:

- Access credentials (Access Key, Secret Access Key)
- Bucket and object key information
- Region configuration
- Upload behavior settings
- Error handling preferences

## Constructor

```csharp
public AWSS3Output(AWSS3SinkSettings settings, 
                   IVideoEncoder videoEnc, 
                   IAudioEncoder audioEnc, 
                   IMediaBlockSettings sink)
```

Creates a new instance of the `AWSS3Output` class with the specified configuration:

- `settings`: AWS S3-specific configuration
- `videoEnc`: Video encoder settings
- `audioEnc`: Audio encoder settings
- `sink`: Media sink configuration

## Methods

### File Management

```csharp
public string GetFilename()
```

```csharp
public void SetFilename(string filename)
```

These methods manage the object written to S3:

- `GetFilename()`: Returns the current S3 URI, including the region, bucket and object key
- `SetFilename(string filename)`: Sets the object, as a full `s3://region/bucket/key` URI or as an object key: in the region and bucket of the current `Uri` when the sink accepts it as an `s3://region/bucket/key` URI with a key, otherwise in the bucket set in `AWSS3SinkSettings.Bucket`. A null or empty `filename` clears the URI, and the target is built from `Region`, `Bucket` and `Key`.

### One Object per Recording

A separate capture output (`autostart: false`) takes the object name from `StartCaptureAsync`, so every recording goes to its own object:

```csharp
videoCapture.Outputs_Add(s3Output, autostart: false);
await videoCapture.StartAsync();

await videoCapture.StartCaptureAsync(0, "camera1/2026-12-23-0900.mp4");
// record, then stop the output
await videoCapture.StopCaptureAsync(0);

await videoCapture.StartCaptureAsync(0, "camera1/2026-12-23-1000.mp4");
// record, then stop the output
await videoCapture.StopCaptureAsync(0);
```

The name can be given in two forms:

- a full `s3://region/bucket/key` URI, for example `s3://eu-west-1/recordings/camera1.mp4`. The region comes first, unlike the `s3://bucket/key` form shown in the AWS console.
- an object key: in the region and bucket of the current `Uri` when the sink accepts it as an `s3://region/bucket/key` URI with a key, otherwise in the bucket set in `AWSS3SinkSettings.Bucket`, for example `camera1/2026-12-23-0900.mp4`. A current `Uri` the sink accepts takes precedence over `Bucket`.

A plain object key is percent-encoded: spaces, `/` and special characters are encoded for you. In the URI form, a raw `?` or `#` is refused: write them as `%3F` and `%23`. The sink refuses a name that is neither form, or an object key when neither a bucket nor a usable `Uri` is set: `StartCaptureAsync` returns `false` and `OnError` names the expected forms.

A null or empty name passed to `StartCaptureAsync` keeps the current target: the last name used or, if none was used yet, the configured `Uri`, or `Region`, `Bucket` and `Key`. An existing object with the same name is overwritten.

A `Uri` set directly in the settings that the sink cannot parse, such as `s3://bucket/key` without a region, is ignored when `Bucket` and `Key` are both set: the object goes to `Region`, `Bucket` and `Key`, and the same `Key` overwrites the previous object. This fallback logs a warning only when `Debug_Mode` is enabled.

### Encoder Support

All encoders are supported. Be sure that encoder settings are compatible with the sink settings.

## Usage Example

```csharp
// Create AWS S3 sink settings
var s3Settings = new AWSS3SinkSettings
{
    AccessKey = "your-access-key",
    SecretAccessKey = "your-secret-key",
    Bucket = "your-bucket-name",
    Key = "output-file-key",
    Region = "us-west-1"
};

// Configure encoders
IVideoEncoder videoEncoder = /* your video encoder configuration */;
IAudioEncoder audioEncoder = /* your audio encoder configuration */;
IMediaBlockSettings sinkSettings = /* your sink settings */;

// Create the AWS S3 output
var s3Output = new AWSS3Output(s3Settings, videoEncoder, audioEncoder, sinkSettings);

// Optional: Configure custom processors
s3Output.CustomVideoProcessor = /* your custom video processor */;
s3Output.CustomAudioProcessor = /* your custom audio processor */;
```

## Best Practices

1. Always ensure your AWS credentials are properly secured and not hard-coded in the application.
2. Configure appropriate retry attempts and request timeouts based on your network conditions and file sizes.
3. Select compatible video and audio encoders for your target use case.
4. Consider implementing custom processors for specific requirements like watermarking or audio normalization.

## Error Handling

The class works in conjunction with the `S3SinkOnError` enumeration defined in `AWSS3SinkSettings`, which provides three error handling strategies:

- Abort: Stops the upload process on error
- Complete: Attempts to complete the upload despite errors
- DoNothing: Ignores errors during upload

## Related Components

- AWSS3SinkSettings: Contains detailed configuration for AWS S3 connectivity
- IVideoEncoder: Interface for video encoding configuration
- IAudioEncoder: Interface for audio encoding configuration
- IMediaBlockSettings: Interface for media output configuration
