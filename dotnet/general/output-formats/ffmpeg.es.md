---
title: Salida FFMPEG Encoder (FFMPEGOutput) en captura y edición
description: Escriba archivos MP4, MKV, WebM y OGG con FFMPEGOutput en VideoCaptureCore y VideoEditCore - códecs, archivos solo de audio y ajustes aplicados.
tags:
  - Video Capture SDK
  - Video Edit SDK
  - .NET
  - VideoCaptureCore
  - VideoEditCore
  - Windows
  - Capture
  - Encoding
  - Editing
  - MP4
  - MKV
  - WebM
  - OGG
  - VP8
  - Vorbis
  - Opus
  - FLAC
  - C#
  - NuGet
primary_api_classes:
  - VideoCaptureCore
  - VideoEditCore
  - FFMPEGOutput
  - FFMPEGOutputFormat
  - FFMPEGVideoCodec
  - FFMPEGAudioCodec

---

# Salida FFMPEG Encoder (`FFMPEGOutput`)

[Video Capture SDK .NET](https://www.visioforge.com/video-capture-sdk-net){ .md-button .md-button--primary target="_blank" } [Video Edit SDK .NET](https://www.visioforge.com/video-edit-sdk-net){ .md-button .md-button--primary target="_blank" }

[VideoCaptureCore](#){ .md-button } [VideoEditCore](#){ .md-button }

`FFMPEGOutput` escribe el archivo con VisioForge FFMPEG Encoder, un filtro DirectShow basado en la compilación LGPL de FFmpeg del propio SDK. El codificador se ejecuta dentro del grafo de captura o de edición, en su proceso, en x86 y x64. Para ejecutar `ffmpeg.exe` con su propia línea de comandos, use la [salida FFMPEG.exe](ffmpeg-exe.md).

!!! note "Edición"
    `FFMPEGOutput` requiere la edición Premium en `VideoCaptureCore` y la edición Professional en `VideoEditCore`.

## Contenedores y códecs

Elija el contenedor con `OutputFormat` (`FFMPEGOutputFormat`) y los códecs con `Video_Codec` (`FFMPEGVideoCodec`) y `Audio_Codec` (`FFMPEGAudioCodec`). Elija códecs que el contenedor acepte, por ejemplo:

| Contenedor | `OutputFormat` | Vídeo | Audio |
|---|---|---|---|
| WebM | `WebM` | `VP8`, `VP9` | `Vorbis`, `OPUS` |
| Ogg | `OGG` | ninguno | `Vorbis` |
| Matroska | `MKV` | `MPEG4`, `VP9` y otros | `FLAC`, `Vorbis`, `OPUS`, `AAC` |
| MP4 | `MP4` | `MPEG4` (el predeterminado) y otros | `AAC` (el predeterminado), `MP3` |

## Grabar vídeo y audio

```csharp
using VisioForge.Core.Types.Output;

videoCapture.Output_Format = new FFMPEGOutput
{
    OutputFormat = FFMPEGOutputFormat.WebM,
    Video_Codec = FFMPEGVideoCodec.VP8,
    Audio_Codec = FFMPEGAudioCodec.Vorbis,
    Video_Bitrate = 2000000, // bits por segundo
    Audio_Bitrate = 128000
};
videoCapture.Output_Filename = "output.webm";
```

`VideoEditCore` acepta el mismo objeto en `Output_Format` en `VideoEditMode.Convert`.

## Archivos solo de audio

Ambos motores escriben un archivo solo de audio con `FFMPEGOutput`:

- `VideoCaptureCore`: establezca `Mode = VideoCaptureMode.AudioCapture`.
- `VideoEditCore`: añada solo archivos de audio a la línea de tiempo.

```csharp
videoCapture.Mode = VideoCaptureMode.AudioCapture;
videoCapture.Audio_RecordAudio = true;
videoCapture.Output_Format = new FFMPEGOutput
{
    OutputFormat = FFMPEGOutputFormat.OGG,
    Audio_Codec = FFMPEGAudioCodec.Vorbis
};
videoCapture.Output_Filename = "voice.ogg";
await videoCapture.StartAsync();
```

```csharp
videoEdit.Mode = VideoEditMode.Convert;
await videoEdit.Input_AddAudioFileAsync(new AudioSource("input.wav"));
videoEdit.Output_Format = new FFMPEGOutput
{
    OutputFormat = FFMPEGOutputFormat.MKV,
    Audio_Codec = FFMPEGAudioCodec.FLAC
};
videoEdit.Output_Filename = "output.mka";
await videoEdit.StartAsync();
```

## Ajustes que aplica el codificador

FFMPEG Encoder aplica estos ajustes de `FFMPEGOutput`:

- `OutputFormat`, `Video_Codec`, `Audio_Codec`;
- `Video_Bitrate` en bits por segundo (0 da 3 Mbps);
- `Audio_Bitrate` en bits por segundo;
- `Audio_SampleRate`: la frecuencia más cercana que admite el códec de audio.

`VideoCaptureCore` y `VideoEditCore` no aplican los ajustes siguientes. El archivo conserva el valor de la fuente o el valor predeterminado del codificador:

- `Video_Width`, `Video_Height`: el vídeo conserva el tamaño de fotograma de la fuente;
- `Video_AspectRatio_W`, `Video_AspectRatio_H`;
- `Video_Interlace`, `Video_TVSystem`;
- `Video_BufferSize`, `Video_MinBitrate`, `Video_MaxBitrate`;
- `Video_Profile`, `Video_Level`;
- `Audio_Channels`: el audio conserva el número de canales de la fuente.

## Despliegue

Añada el paquete redist de FFMPEG de su plataforma: [VisioForge.DotNet.Core.Redist.FFMPEG.x64](https://www.nuget.org/packages/VisioForge.DotNet.Core.Redist.FFMPEG.x64/) o [VisioForge.DotNet.Core.Redist.FFMPEG.x86](https://www.nuget.org/packages/VisioForge.DotNet.Core.Redist.FFMPEG.x86/). Contiene `VisioForge_FFMPEG_Encoder_x64.ax` (x64) o `VisioForge_FFMPEG_Encoder.ax` (x86) y las DLL de FFmpeg que usa el codificador.
