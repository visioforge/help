---
title: Sortie FFMPEG Encoder (FFMPEGOutput) en capture et édition
description: Écrivez des fichiers MP4, MKV, WebM et OGG avec FFMPEGOutput dans VideoCaptureCore et VideoEditCore - codecs, audio seul et réglages appliqués.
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

# Sortie FFMPEG Encoder (`FFMPEGOutput`)

[Video Capture SDK .NET](https://www.visioforge.com/video-capture-sdk-net){ .md-button .md-button--primary target="_blank" } [Video Edit SDK .NET](https://www.visioforge.com/video-edit-sdk-net){ .md-button .md-button--primary target="_blank" }

[VideoCaptureCore](#){ .md-button } [VideoEditCore](#){ .md-button }

`FFMPEGOutput` écrit le fichier avec VisioForge FFMPEG Encoder, un filtre DirectShow construit sur la compilation FFmpeg LGPL du SDK lui-même. L'encodeur s'exécute dans le graphe de capture ou d'édition, dans votre processus, en x86 et en x64. Pour lancer `ffmpeg.exe` avec votre propre ligne de commande, utilisez la [sortie FFMPEG.exe](ffmpeg-exe.md).

!!! note "Édition"
    `FFMPEGOutput` nécessite l'édition Premium dans `VideoCaptureCore` et l'édition Professional dans `VideoEditCore`.

## Conteneurs et codecs

Choisissez le conteneur avec `OutputFormat` (`FFMPEGOutputFormat`) et les codecs avec `Video_Codec` (`FFMPEGVideoCodec`) et `Audio_Codec` (`FFMPEGAudioCodec`). Choisissez des codecs que le conteneur accepte, par exemple :

| Conteneur | `OutputFormat` | Vidéo | Audio |
|---|---|---|---|
| WebM | `WebM` | `VP8`, `VP9` | `Vorbis`, `OPUS` |
| Ogg | `OGG` | aucune | `Vorbis` |
| Matroska | `MKV` | `MPEG4`, `VP9` et d'autres | `FLAC`, `Vorbis`, `OPUS`, `AAC` |
| MP4 | `MP4` | `MPEG4` (par défaut) et d'autres | `AAC` (par défaut), `MP3` |

## Enregistrer la vidéo et l'audio

```csharp
using VisioForge.Core.Types.Output;

videoCapture.Output_Format = new FFMPEGOutput
{
    OutputFormat = FFMPEGOutputFormat.WebM,
    Video_Codec = FFMPEGVideoCodec.VP8,
    Audio_Codec = FFMPEGAudioCodec.Vorbis,
    Video_Bitrate = 2000000, // bits par seconde
    Audio_Bitrate = 128000
};
videoCapture.Output_Filename = "output.webm";
```

`VideoEditCore` accepte le même objet dans `Output_Format` en `VideoEditMode.Convert`.

## Fichiers audio seul

Les deux moteurs écrivent un fichier audio seul avec `FFMPEGOutput` :

- `VideoCaptureCore` : réglez `Mode = VideoCaptureMode.AudioCapture`.
- `VideoEditCore` : ajoutez uniquement des fichiers audio à la timeline.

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

## Réglages appliqués par l'encodeur

FFMPEG Encoder applique ces réglages de `FFMPEGOutput` :

- `OutputFormat`, `Video_Codec`, `Audio_Codec` ;
- `Video_Bitrate` en bits par seconde (0 donne 3 Mbit/s) ;
- `Audio_Bitrate` en bits par seconde ;
- `Audio_SampleRate` : la fréquence la plus proche que le codec audio prend en charge.

`VideoCaptureCore` et `VideoEditCore` n'appliquent pas les réglages ci-dessous. Le fichier garde la valeur de la source ou la valeur par défaut de l'encodeur :

- `Video_Width`, `Video_Height` : la vidéo garde la taille d'image de la source ;
- `Video_AspectRatio_W`, `Video_AspectRatio_H` ;
- `Video_Interlace`, `Video_TVSystem` ;
- `Video_BufferSize`, `Video_MinBitrate`, `Video_MaxBitrate` ;
- `Video_Profile`, `Video_Level` ;
- `Audio_Channels` : l'audio garde le nombre de canaux de la source.

## Déploiement

Ajoutez le paquet redist FFMPEG de votre plateforme : [VisioForge.DotNet.Core.Redist.FFMPEG.x64](https://www.nuget.org/packages/VisioForge.DotNet.Core.Redist.FFMPEG.x64/) ou [VisioForge.DotNet.Core.Redist.FFMPEG.x86](https://www.nuget.org/packages/VisioForge.DotNet.Core.Redist.FFMPEG.x86/). Il contient `VisioForge_FFMPEG_Encoder_x64.ax` (x64) ou `VisioForge_FFMPEG_Encoder.ax` (x86) et les DLL FFmpeg que l'encodeur utilise.
