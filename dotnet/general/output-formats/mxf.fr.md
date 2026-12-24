---
title: Intégration MXF professionnelle pour les applications .NET
description: Générez des fichiers MXF de diffusion en .NET avec accélération matérielle, optimisation de codecs et workflows professionnels pour la production broadcast.
tags:
  - Video Capture SDK
  - Media Blocks SDK
  - Video Edit SDK
  - .NET
  - MediaBlocksPipeline
  - VideoCaptureCoreX
  - VideoEditCoreX
  - Windows
  - macOS
  - Linux
  - Android
  - iOS
  - Capture
  - Encoding
  - Editing
  - MXF
  - H.264
  - MP3
  - C#
primary_api_classes:
  - QSVH264EncoderSettings
  - MXFOutput
  - NVENCH264EncoderSettings
  - AMFH264EncoderSettings

---

# Sortie MXF dans les SDK VisioForge .NET

[Video Capture SDK .NET](https://www.visioforge.com/video-capture-sdk-net){ .md-button .md-button--primary target="_blank" } [Video Edit SDK .NET](https://www.visioforge.com/video-edit-sdk-net){ .md-button .md-button--primary target="_blank" } [Media Blocks SDK .NET](https://www.visioforge.com/media-blocks-sdk-net){ .md-button .md-button--primary target="_blank" }

[VideoCaptureCoreX](#){ .md-button } [VideoEditCoreX](#){ .md-button } [MediaBlocksPipeline](#){ .md-button }

Material Exchange Format (MXF) est un format de conteneur normalisé conçu pour les applications vidéo professionnelles. Il est largement adopté dans les environnements de diffusion, les workflows de post-production et les systèmes d'archivage. Les SDK VisioForge offrent de robustes capacités de sortie MXF multiplateforme qui permettent aux développeurs d'intégrer ce format professionnel dans leurs applications.

## Comprendre le format MXF

MXF sert d'enveloppe pouvant contenir divers types de données vidéo et audio ainsi que des métadonnées. Le format a été conçu pour résoudre les problèmes d'interopérabilité dans les workflows vidéo professionnels :

- **Standard industriel** : adopté par les grands diffuseurs du monde entier
- **Métadonnées professionnelles** : prend en charge des métadonnées techniques et descriptives étendues
- **Conteneur polyvalent** : compatible avec de nombreux codecs audio et vidéo
- **Multiplateforme** : pris en charge sur Windows, macOS et Linux

## Prise en main de la sortie MXF

Deux chemins de code couvrent 99 % des cas d'utilisation :

- **`MXFOutput`** (classe dans `VisioForge.Core.Types.X.Output`) est un objet de paramètres consommé par `VideoCaptureCoreX.Outputs_Add(...)` ou défini comme `VideoEditCoreX.Output_Format`.
- **`MXFSinkBlock`** + **`MXFSinkSettings`** constituent le chemin Media Blocks lorsque vous pilotez le pipeline manuellement.

### Implémentation de base

Voici le code fondamental pour créer une sortie MXF :

```csharp
var mxfOutput = new MXFOutput(
    filename: "output.mxf",
    videoStreamType: MXFVideoStreamType.H264,
    audioStreamType: MXFAudioStreamType.Uncompressed);
```

Cela crée une sortie MXF valide avec les paramètres d'encodage par défaut. L'audio par défaut est du PCM non compressé, que GStreamer peut ouvrir à côté du H.264. Pour les applications professionnelles, vous voudrez généralement personnaliser les paramètres d'encodage.

## Options d'encodage vidéo pour MXF

La qualité et la compatibilité de votre sortie MXF dépendent largement du choix de votre encodeur vidéo. Pour le H.264, `MXFOutput` prend des encodeurs matériels et logiciels, pour équilibrer performance, qualité et compatibilité. Pour des options de configuration détaillées, consultez la [documentation de l'encodeur H.264](../video-encoders/h264.md).

> Les propriétés `Bitrate` des encodeurs vidéo dans l'espace de noms X sont en **Kbps** (donc 8000 = 8 Mbps). Ne passez pas une valeur en bits par seconde bruts.

### Encodeur par défaut selon le type de flux

Si vous n'indiquez pas d'encodeur vidéo, `VideoCaptureCoreX` enregistre avec l'encodeur par défaut du `videoStreamType` que vous avez passé :

| `MXFVideoStreamType` | Encodeur vidéo par défaut |
|---|---|
| `H264` | Encodeur H.264 du GPU s'il y en a un, sinon OpenH264 |
| `MPEG2` | `MPEG2VideoEncoderSettings` |
| `MPEG4` | `MPEG4VideoEncoderSettings` |
| `MPEG1` | aucun ; utilisez `CustomVideoEncoderSettings("avenc_mpeg1video")` |
| `JPEG2000` | aucun ; utilisez `CustomVideoEncoderSettings("openjpegenc")` |
| `DV`, `RGB_YUV_Uncompressed`, `DNxHD` | aucun ; le SDK n'a pas d'encodeur pour ce type en MXF |

Pour un type sans encodeur par défaut, `StartAsync` renvoie `false` et `OnError` indique quoi configurer. `CustomVideoEncoderSettings` se trouve dans l'espace de noms `VisioForge.Core.Types.X.VideoEncoder` :

```csharp
var mxfOutput = new MXFOutput(
    filename: "output.mxf",
    videoStreamType: MXFVideoStreamType.MPEG1,
    videoEnc: new CustomVideoEncoderSettings("avenc_mpeg1video"));
```

Le MPEG-1 n'accepte que des fréquences d'images standard, comme 24, 25, 29,97, 30, 50 et 60 fps. Si votre source en utilise une autre, par exemple 20 fps, convertissez-la d'abord :

```csharp
mxfOutput.CustomVideoProcessor = new VideoRateBlock(new VideoFrameRate(25));
```

`VideoCaptureCoreX` libère ce bloc et vide la propriété à l'arrêt de l'enregistrement : affectez un nouveau `VideoRateBlock` avant chaque `StartAsync`.

Les encodeurs MPEG-1, MPEG-2 et MPEG-4 viennent de FFmpeg. Sous Windows, ajoutez le package `VisioForge.CrossPlatform.Libav.Windows.x64` (ou `.x86`, `.arm64`). Sans lui, une sortie `MPEG2` ou `MPEG4` avec l'encodeur par défaut ne démarre pas : `StartAsync` renvoie `false` et `OnError` indique le package. L'encodeur JPEG 2000 tourne sur le CPU : vérifiez qu'il suit la taille et la fréquence d'images dont vous avez besoin.

`VideoEditCoreX` n'écrit que de la vidéo H.264 en MXF.

### Encodeurs accélérés matériellement

Pour des performances optimales dans les applications temps réel, les encodeurs accélérés matériellement sont recommandés :

#### Encodeurs NVIDIA NVENC

```csharp
// Vérifier d'abord la disponibilité
if (NVENCH264EncoderSettings.IsAvailable())
{
    var nvencSettings = new NVENCH264EncoderSettings
    {
        Bitrate = 8000, // 8 Mbps (Kbps)
    };

    mxfOutput.Video = nvencSettings;
}
```

#### Encodeurs Intel Quick Sync Video (QSV)

```csharp
if (QSVH264EncoderSettings.IsAvailable())
{
    var qsvSettings = new QSVH264EncoderSettings
    {
        Bitrate = 8000,
    };

    mxfOutput.Video = qsvSettings;
}
```

#### Encodeurs AMD Advanced Media Framework (AMF)

```csharp
if (AMFH264EncoderSettings.IsAvailable())
{
    var amfSettings = new AMFH264EncoderSettings
    {
        Bitrate = 8000,
    };

    mxfOutput.Video = amfSettings;
}
```

### Encodeurs logiciels

Lorsque l'accélération matérielle n'est pas disponible, les encodeurs logiciels constituent des alternatives fiables :

#### Encodeur OpenH264

```csharp
var openH264Settings = new OpenH264EncoderSettings
{
    Bitrate = 8000,
};

mxfOutput.Video = openH264Settings;
```

### HEVC/H.265

Le multiplexeur MXF n'a pas d'entrée HEVC. Utilisez [MP4](mp4.md) ou [MKV](mkv.md) si vous avez besoin de HEVC.

## Encodage audio pour les fichiers MXF

Bien que la vidéo attire souvent le plus d'attention, un encodage audio approprié est crucial pour les sorties MXF professionnelles. Le multiplexeur MXF accepte l'audio MPEG-1/2 (MP2/MP3) ou le PCM non compressé (Broadcast Wave). Il n'accepte pas l'AAC.

Passez `MXFAudioStreamType.Uncompressed` et laissez `Audio` non défini : `MXFOutput` utilise alors du PCM non compressé (`UncompressedAudioEncoderSettings`). C'est le défaut sur toutes les plateformes.

Un fichier MXF qui associe H.264 et MP3 est bien écrit, mais le mxfdemux de GStreamer ne peut pas l'ouvrir : les pistes vidéo et audio n'ont pas le même edit rate. D'autres outils (par exemple ffprobe) peuvent encore le lire. L'AAC n'est pas accepté par le multiplexeur.

Pour la configuration MP3, consultez la [documentation de l'encodeur MP3](../audio-encoders/mp3.md).

> Le `Bitrate` des encodeurs audio dans l'espace de noms X est également en **Kbps** (donc 192 = 192 kbps). `MP3EncoderSettings` n'a pas de setter de fréquence d'échantillonnage et suit le format audio de la source en amont ; la disposition des canaux suit l'audio en amont à moins d'être reformée en amont (par ex. via `AudioResamplerBlock`). Le PCM non compressé n'a pas de débit : le convertisseur négocie le format, la fréquence et les canaux avec le pad BWF MXF.

### PCM non compressé

C'est le défaut sur toutes les plateformes, et le couple que GStreamer peut ouvrir à côté du H.264 :

```csharp
var mxfOutput = new MXFOutput(
    filename: "output.mxf",
    videoStreamType: MXFVideoStreamType.H264,
    audioStreamType: MXFAudioStreamType.Uncompressed);
```

Laissez `Audio` non défini, ou définissez `mxfOutput.Audio = new UncompressedAudioEncoderSettings();`. Ne forcez pas une fréquence d'échantillonnage ni un nombre de canaux : le convertisseur suit le pad du multiplexeur.

### Encodeur MP3

Passez `MXFAudioStreamType.MPEG` et `MP3EncoderSettings` explicitement. Avec du H.264, GStreamer ne peut pas ouvrir le fichier obtenu (voir la limite ci-dessus) :

```csharp
var mp3Settings = new MP3EncoderSettings
{
    Bitrate = 320,         // Kbps — doit être l'une des valeurs : 8, 16, 24, 32, 40, 48, 56, 64, 80, 96, 112, 128, 160, 192, 224, 256, 320
    ForceMono = false      // Par défaut ; définir à true pour fusionner en mono
};

mxfOutput.Sink.AudioStreamType = MXFAudioStreamType.MPEG;
mxfOutput.Audio = mp3Settings;
```

## Configuration MXF avancée

### Pipelines de traitement personnalisés

L'une des puissantes fonctionnalités des SDK VisioForge est la possibilité d'ajouter du traitement personnalisé à votre chaîne de sortie MXF :

```csharp
// Ajouter un traitement vidéo personnalisé
mxfOutput.CustomVideoProcessor = yourVideoProcessingBlock;

// Ajouter un traitement audio personnalisé
mxfOutput.CustomAudioProcessor = yourAudioProcessingBlock;
```

### Configuration du puits

Affinez votre sortie MXF avec les paramètres du puits :

```csharp
// Accéder aux paramètres du puits (MXFSinkSettings)
mxfOutput.Sink.Filename = "new_output.mxf";
```

## Considérations multiplateformes

Construire des applications qui fonctionnent sur différentes plateformes nécessite une planification soignée :

```csharp
// Sélection d'encodeur vidéo spécifique à la plateforme. L'audio par défaut est du PCM non compressé.
var mxfOutput = new MXFOutput(
    filename: "output.mxf",
    videoStreamType: MXFVideoStreamType.H264,
    audioStreamType: MXFAudioStreamType.Uncompressed);

#if NET_WINDOWS
    if (QSVH264EncoderSettings.IsAvailable())
    {
        mxfOutput.Video = new QSVH264EncoderSettings { Bitrate = 8000 };
    }
#else
    mxfOutput.Video = new OpenH264EncoderSettings { Bitrate = 8000 };
#endif
```

## Gestion des erreurs et validation

Les implémentations MXF robustes nécessitent une gestion appropriée des erreurs :

```csharp
try
{
    // Créer la sortie MXF
    var mxfOutput = new MXFOutput(
        filename: Path.Combine(outputDirectory, "output.mxf"),
        videoStreamType: MXFVideoStreamType.H264,
        audioStreamType: MXFAudioStreamType.Uncompressed
    );

    // Valider la disponibilité de l'encodeur
    if (!OpenH264EncoderSettings.IsAvailable())
    {
        throw new ApplicationException("Aucun encodeur H.264 compatible trouvé");
    }

    // Valider le répertoire de sortie
    var directoryInfo = new DirectoryInfo(Path.GetDirectoryName(mxfOutput.Sink.Filename));
    if (!directoryInfo.Exists)
    {
        Directory.CreateDirectory(directoryInfo.FullName);
    }

    // Attacher MXFOutput comme sortie VideoCaptureCoreX
    videoCapture.Outputs_Add(mxfOutput, autostart: true);
    await videoCapture.StartAsync();
}
catch (Exception ex)
{
    logger.LogError($"Erreur de sortie MXF : {ex.Message}");
    // Implémenter une stratégie de repli
}
```

## Optimisation des performances

Pour une performance optimale de la sortie MXF :

1. **Privilégier l'accélération matérielle** : recherchez toujours et utilisez en premier les encodeurs matériels
2. **Gestion des tampons** : ajustez la taille des tampons en fonction des capacités du système
3. **Traitement parallèle** : utilisez le multithreading lorsque c'est approprié
4. **Sélection de preset** : choisissez les presets d'encodeur en fonction des exigences qualité/vitesse

## Exemple d'implémentation complet — VideoCaptureCoreX

Voici un exemple complet démontrant l'implémentation MXF avec options de repli :

```csharp
// Créer la sortie MXF avec des types de flux spécifiques
var mxfOutput = new MXFOutput(
    filename: "output.mxf",
    videoStreamType: MXFVideoStreamType.H264,
    audioStreamType: MXFAudioStreamType.Uncompressed
);

// Configurer l'encodeur vidéo avec une chaîne de repli priorisée (débit en Kbps)
if (NVENCH264EncoderSettings.IsAvailable())
{
    mxfOutput.Video = new NVENCH264EncoderSettings { Bitrate = 8000 };
}
else if (QSVH264EncoderSettings.IsAvailable())
{
    mxfOutput.Video = new QSVH264EncoderSettings { Bitrate = 8000 };
}
else if (AMFH264EncoderSettings.IsAvailable())
{
    mxfOutput.Video = new AMFH264EncoderSettings { Bitrate = 8000 };
}
else
{
    mxfOutput.Video = new OpenH264EncoderSettings { Bitrate = 8000 };
}

// L'audio par défaut est du PCM non compressé. H.264 + MP3 est écrit si vous définissez MP3EncoderSettings
// avec MXFAudioStreamType.MPEG, mais le mxfdemux de GStreamer ne peut pas ouvrir ce fichier.

// Attacher à VideoCaptureCoreX (ou à VideoEditCoreX : videoEdit.Output_Format = mxfOutput;)
videoCapture.Outputs_Add(mxfOutput, autostart: true);

await videoCapture.StartAsync();
```

## Exemple d'implémentation complet — MediaBlocksPipeline

Lorsque vous pilotez le pipeline manuellement, utilisez `MXFSinkBlock` + `MXFSinkSettings` à la place de `MXFOutput` :

```csharp
var pipeline = new MediaBlocksPipeline();

var mxfSettings = new MXFSinkSettings("output.mxf",
    videoStreamType: MXFVideoStreamType.H264,
    audioStreamType: MXFAudioStreamType.Uncompressed);

var mxfSink = new MXFSinkBlock(mxfSettings);

// videoEncoder est une instance existante de H264EncoderBlock. Pour le PCM non compressé, audioEncoder est un AudioConverterBlock vers le pad BWF. Pour l'audio MPEG, audioEncoder est new MP3EncoderBlock(new MP3EncoderSettings(), addParser: true) — mxfmux exige du MP3 analysé. H.264 + MP3 est écrit, mais le mxfdemux de GStreamer ne peut pas ouvrir ce fichier.
pipeline.Connect(videoEncoder.Output, mxfSink.CreateNewInput(MediaBlockPadMediaType.Video));
pipeline.Connect(audioEncoder.Output, mxfSink.CreateNewInput(MediaBlockPadMediaType.Audio));

await pipeline.StartAsync();
```

En suivant ce guide, vous pouvez implémenter une sortie MXF de qualité professionnelle dans vos applications à l'aide des SDK .NET VisioForge, en assurant la compatibilité avec les workflows de diffusion et les systèmes de post-production.
