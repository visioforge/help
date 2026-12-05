---
title: Capture et sortie SDI/HDMI Blackmagic DeckLink en C#
description: Capturez et restituez la vidéo SDI/HDMI avec les cartes Blackmagic DeckLink via VisioForge Media Blocks. Multi-périphériques, formats, keying.
sidebar_label: Blackmagic DeckLink
tags:
  - Media Blocks SDK
  - .NET
  - Windows
  - macOS
  - Linux
  - Capture
primary_api_classes:
  - DecklinkVideoAudioSourceBlock
  - DecklinkAudioSinkSettings
  - DecklinkAudioSourceSettings
  - DecklinkVideoSinkSettings
  - DecklinkVideoSourceSettings

video:
  id: fJ0wVQK4muw
  upload_date: 2026-11-29T11:05:00Z
  duration: PT8M19S
---

# Intégration Blackmagic DeckLink avec le Media Blocks SDK

[Media Blocks SDK .NET](https://www.visioforge.com/media-blocks-sdk-net){ .md-button .md-button--primary target="_blank" }

## Introduction à l'intégration DeckLink

Le VisioForge Media Blocks SDK pour .NET offre une prise en charge robuste des périphériques Blackmagic DeckLink, permettant aux développeurs d'intégrer des fonctionnalités audio et vidéo de niveau professionnel dans leurs applications. Cette intégration assure des opérations de capture et de rendu fluides à l'aide du matériel haute qualité DeckLink.

Notre SDK comprend des blocs spécialisés conçus spécifiquement pour les périphériques DeckLink, vous donnant un accès complet à leurs capacités, notamment les entrées/sorties SDI, HDMI et autres. Ces blocs sont optimisés en performance et offrent une API simple pour implémenter des flux multimédias complexes.

### Capacités clés

- **Capture et rendu audio** : capturez et émettez de l'audio via les périphériques DeckLink
- **Capture et rendu vidéo** : capturez et émettez de la vidéo dans divers formats et résolutions
- **Prise en charge multi-périphériques** : utilisez plusieurs périphériques DeckLink simultanément
- **Options d'E/S professionnelles** : exploitez les interfaces SDI, HDMI et autres interfaces professionnelles
- **Traitement haute qualité** : maintenez la qualité vidéo/audio professionnelle tout au long du pipeline
- **Blocs audio/vidéo combinés** : gestion simplifiée de flux audio et vidéo synchronisés grâce à des blocs source et puits dédiés.

## Exigences système

Avant d'utiliser les blocs DeckLink, vérifiez que votre système répond à ces exigences :

- **Matériel** : périphérique Blackmagic DeckLink compatible
- **Logiciel** : SDK Blackmagic DeckLink ou pilotes installés

## Enregistrer une entrée DeckLink en MP4

L'application console ci-dessous enregistre la première entrée DeckLink dans un fichier MP4. Aucun `Mode` n'est fixé : la carte détecte le format du signal, et `DropNoSignalFrames` abandonne toutes les images marquées comme sans signal, avant que la carte ne se verrouille sur le signal et après une perte de signal. Sans aucune entrée, le programme l'indique et s'arrête. Appuyez sur Entrée pour arrêter : `StopAsync` finalise le fichier.

```csharp
using VisioForge.Core;
using VisioForge.Core.MediaBlocks;
using VisioForge.Core.MediaBlocks.Decklink;
using VisioForge.Core.MediaBlocks.Sinks;
using VisioForge.Core.Types.X.Decklink;

await VisioForgeX.InitSDKAsync();
await using var p = new MediaBlocksPipeline();
p.OnError += (_, e) =>
    Console.WriteLine(e.Message);
var inputs = await DecklinkVideoSourceBlock
    .GetDevicesAsync();
if (inputs.Length == 0)
{
    Console.WriteLine("No DeckLink input");
    return;
}
var sdi = new DecklinkVideoSourceBlock(
    new DecklinkVideoSourceSettings(inputs[0])
    {
        DropNoSignalFrames = true
    });
var mp4 = new MP4OutputBlock("decklink.mp4");
p.Connect(sdi.Output, mp4.CreateNewInput(
    MediaBlockPadMediaType.Video));
if (!await p.StartAsync()) return;
Console.ReadLine();
await p.StopAsync();
```

La même capture avec un aperçu en direct, la liste des entrées et l'audio intégré, dans une fenêtre WPF, utilise `DecklinkVideoAudioSourceBlock`, un `TeeBlock`, un `VideoRendererBlock` et `MP4OutputBlock` :

- **[DeckLink Capture WPF](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Blocks%20SDK/_VideoTutorials/decklink-capture-wpf)** : la liste des entrées, un aperçu en direct et un enregistrement MP4 avec l'audio intégré.
- **[DeckLink Capture console](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Blocks%20SDK/_VideoTutorials/decklink-capture-short-console)** : le programme ci-dessus.

## Tutoriel vidéo

La vidéo crée l'exemple WPF dans Visual Studio : la liste des entrées, un aperçu en direct d'une entrée DeckLink Duo 2 en 1080p60 et un enregistrement MP4 avec l'audio intégré.

<div class="video-wrapper">
  <iframe src="https://www.youtube.com/embed/fJ0wVQK4muw?controls=1" frameborder="0" allowfullscreen></iframe>
</div>

## Types de blocs DeckLink

Le SDK fournit plusieurs types de blocs pour travailler avec les périphériques DeckLink :

1. **Bloc puits audio** : sortie audio vers les périphériques DeckLink.
2. **Bloc source audio** : capture audio depuis les périphériques DeckLink.
3. **Bloc puits vidéo** : sortie vidéo vers les périphériques DeckLink.
4. **Bloc source vidéo** : capture vidéo depuis les périphériques DeckLink.
5. **Bloc puits vidéo + audio** : sortie vidéo et audio synchronisée vers les périphériques DeckLink à l'aide d'un seul bloc.
6. **Bloc source vidéo + audio** : capture vidéo et audio synchronisée depuis les périphériques DeckLink à l'aide d'un seul bloc.

Chaque type de bloc est conçu pour gérer des opérations multimédias spécifiques tout en maintenant la synchronisation et la qualité.

## Utilisation du bloc DeckLink Audio Sink

Le bloc DeckLink Audio Sink permet la sortie audio vers les périphériques Blackmagic DeckLink. Ce bloc gère les complexités du timing audio et de l'interfaçage matériel.

### Énumération des périphériques

Avant de créer un bloc puits audio, vous devez énumérer les périphériques disponibles :

```csharp
var devices = await DecklinkAudioSinkBlock.GetDevicesAsync();
foreach (var item in devices)
{
    Console.WriteLine($"Périphérique trouvé : {item.Name}, Numéro de périphérique : {item.DeviceNumber}");
}
```

Ce code récupère tous les périphériques DeckLink disponibles qui prennent en charge la sortie audio.

### Création et configuration du bloc

Une fois le périphérique cible identifié, vous pouvez créer et configurer le bloc puits audio :

```csharp
// Obtenir le premier périphérique disponible
var deviceInfo = (await DecklinkAudioSinkBlock.GetDevicesAsync()).FirstOrDefault();

// Créer les paramètres pour le périphérique sélectionné
DecklinkAudioSinkSettings audioSinkSettings = null;
if (deviceInfo != null)
{
    audioSinkSettings = new DecklinkAudioSinkSettings(deviceInfo);
    // Exemple : audioSinkSettings.DeviceNumber = deviceInfo.DeviceNumber; (déjà défini par le constructeur)
    // Configuration supplémentaire :
    // audioSinkSettings.BufferTime = TimeSpan.FromMilliseconds(100);
    // audioSinkSettings.IsSync = true;
}

// Créer le bloc avec les paramètres configurés
var decklinkAudioSink = new DecklinkAudioSinkBlock(audioSinkSettings);
```

### Paramètres clés du puits audio

La classe `DecklinkAudioSinkSettings` inclut des propriétés telles que :

- `DeviceNumber` : instance du périphérique de sortie à utiliser.
- `PersistentID` : identifiant persistant du périphérique, repris des informations du périphérique. Lorsqu'il est défini, le bloc ouvre ce périphérique physique quel que soit l'ordre dans lequel le pilote énumère les cartes ; laissez-le à -1 pour sélectionner par `DeviceNumber`.
- `BufferTime` : latence minimale signalée par le puits (par défaut : 50 ms).
- `AlignmentThreshold` : seuil d'alignement des horodatages (par défaut : 40 ms).
- `DiscontWait` : temps d'attente avant de créer une discontinuité (par défaut : 1 s).
- `IsSync` : active la synchronisation (par défaut : true).

### Connexion au pipeline

Le bloc puits audio inclut un pad `Input` qui accepte les données audio d'autres blocs de votre pipeline :

```csharp
// Exemple : connecter une source audio/encodeur au puits audio Decklink
audioEncoder.Output.Connect(decklinkAudioSink.Input);
```

## Utilisation du bloc DeckLink Audio Source

Le bloc DeckLink Audio Source permet de capturer l'audio depuis les périphériques Blackmagic DeckLink. Il prend en charge divers formats et configurations audio.

### Énumération des périphériques

Énumérer les périphériques sources audio disponibles :

```csharp
var devices = await DecklinkAudioSourceBlock.GetDevicesAsync();
foreach (var item in devices)
{
    Console.WriteLine($"Source audio disponible : {item.Name}, Numéro de périphérique : {item.DeviceNumber}");
}
```

### Création et configuration du bloc

Créer et configurer le bloc source audio :

```csharp
// Obtenir le premier périphérique disponible
var deviceInfo = (await DecklinkAudioSourceBlock.GetDevicesAsync()).FirstOrDefault();

// Créer les paramètres pour le périphérique sélectionné
DecklinkAudioSourceSettings audioSourceSettings = null;
if (deviceInfo != null)
{
    // créer l'objet de paramètres
    audioSourceSettings = new DecklinkAudioSourceSettings(deviceInfo);
    // Configuration supplémentaire :
    // audioSourceSettings.Channels = DecklinkAudioChannels.Ch2;
    // audioSourceSettings.Connection = DecklinkAudioConnection.Embedded;
    // audioSourceSettings.Format = DecklinkAudioFormat.S16LE; // SampleRate est fixé à 48000
}

// Créer le bloc avec les paramètres configurés
var audioSource = new DecklinkAudioSourceBlock(audioSourceSettings);
```

### Paramètres clés de la source audio

La classe `DecklinkAudioSourceSettings` inclut des propriétés telles que :

- `DeviceNumber` : instance du périphérique d'entrée à utiliser.
- `PersistentID` : identifiant persistant du périphérique, repris des informations du périphérique. Lorsqu'il est défini, le bloc ouvre ce périphérique physique quel que soit l'ordre dans lequel le pilote énumère les cartes ; laissez-le à -1 pour sélectionner par `DeviceNumber`.
- `Channels` : canaux audio à capturer (par ex. `DecklinkAudioChannels.Ch2`, `Ch8`, `Ch16`). Par défaut `Ch2`.
- `Format` : format d'échantillon audio (par ex. `DecklinkAudioFormat.S16LE`). Par défaut `S16LE`. La fréquence d'échantillonnage est fixée à 48000 Hz.
- `Connection` : type de connexion audio (par ex. `DecklinkAudioConnection.Embedded`, `AES`, `Analog`). Par défaut `Auto`.
- `BufferSize` : taille du tampon interne en images (par défaut : 5).
- `DisableAudioConversion` : définir à `true` pour désactiver la conversion audio interne. Par défaut `false`.

### Connexion au pipeline

Le bloc source audio fournit un pad `Output` qui peut se connecter à d'autres blocs :

```csharp
// Exemple : connecter la source audio à un encodeur ou un processeur audio
audioSource.Output.Connect(audioProcessor.Input);
```

## Utilisation du bloc DeckLink Video Sink

Le bloc DeckLink Video Sink permet la sortie vidéo vers les périphériques Blackmagic DeckLink, prenant en charge divers formats vidéo et résolutions.

### Énumération des périphériques

Rechercher les périphériques puits vidéo disponibles :

```csharp
var devices = await DecklinkVideoSinkBlock.GetDevicesAsync();
foreach (var item in devices)
{
    Console.WriteLine($"Périphérique de sortie vidéo disponible : {item.Name}, Numéro de périphérique : {item.DeviceNumber}");
}
```

### Création et configuration du bloc

Créer et configurer le bloc puits vidéo :

```csharp
// Obtenir le premier périphérique disponible
var deviceInfo = (await DecklinkVideoSinkBlock.GetDevicesAsync()).FirstOrDefault();

// Créer les paramètres pour le périphérique sélectionné
// Remarque : Mode est requis et doit être spécifié dans le constructeur
DecklinkVideoSinkSettings videoSinkSettings = null;
if (deviceInfo != null)
{
    // Mode est requis — spécifier la résolution vidéo de sortie et la fréquence d'images
    videoSinkSettings = new DecklinkVideoSinkSettings(deviceInfo, DecklinkMode.HD1080i60)
    {
        VideoFormat = DecklinkVideoFormat.YUV_10bit,
        // Facultatif : configuration supplémentaire
        // KeyerMode = DecklinkKeyerMode.Internal,
        // KeyerLevel = 128,
        // Profile = DecklinkProfileID.Default,
        // TimecodeFormat = DecklinkTimecodeFormat.RP188Any
    };
}

// Créer le bloc avec les paramètres configurés
var decklinkVideoSink = new DecklinkVideoSinkBlock(videoSinkSettings);
```

### Paramètres clés du puits vidéo

La classe `DecklinkVideoSinkSettings` inclut des propriétés telles que :

- `DeviceNumber` : instance du périphérique de sortie à utiliser (lecture seule, défini via le constructeur).
- `PersistentID` : identifiant persistant du périphérique, repris des informations du périphérique. Lorsqu'il est défini, le bloc ouvre ce périphérique physique quel que soit l'ordre dans lequel le pilote énumère les cartes ; laissez-le à -1 pour sélectionner par `DeviceNumber`.
- `Mode` : spécifie la résolution vidéo et la fréquence d'images (par ex. `DecklinkMode.HD1080i60`, `HD720p60`). **Requis** — doit être spécifié dans le constructeur. Un mode entrelacé tel que `HD1080i60` accepte une source progressive ; le puits l'entrelace à la fréquence d'images du mode. Une source à la fréquence de trames (50p pour `HD1080i50`, comme une entrée DeckLink désentrelacée) est entrelacée deux images en une ; les autres fréquences progressives passent à la fréquence d'images du mode ou à la fréquence de trames, la plus proche des deux (en `HD1080i50`, 24p devient 25p, une image par image entrelacée, et 60p devient 50p). Dans les modes NTSC 23,98, chaque image reste entière à 23,98, et le 47,95p (une source 23,98 désentrelacée) est réentrelacé deux images en une. Une fréquence d'images inconnue ou variable prend la fréquence d'images du mode. Dans un mode entrelacé, la sortie est lue une image source plus tard que dans un mode progressif (20 ms pour du 50p, 40 ms pour du 25p ou du 25i). Une source déjà entrelacée n'est pas modifiée.
- `VideoFormat` : définit le format de pixel à l'aide de l'énumération `DecklinkVideoFormat` (par ex. `DecklinkVideoFormat.YUV_8bit`, `YUV_10bit`). Par défaut `YUV_8bit`.
- `KeyerMode` : contrôle les options de keying/composition via `DecklinkKeyerMode`. Par défaut `Off`. Le keying exige une carte et un profil qui le prennent en charge : sur les cartes à plusieurs connecteurs comme la DeckLink Duo 2, c'est un profil full duplex (`Profile = DecklinkProfileID.OneSubDeviceFull`). Un profil s'applique à tout le groupe de connecteurs et reste actif dans le pilote après la fermeture de l'application : en `OneSubDeviceFull`, les autres sous-périphériques du groupe deviennent inactifs (sur la DeckLink Duo 2, l'autre connecteur de la paire). Sous Windows, un démarrage en `Internal` ou `External` sur un périphérique qui ne peut pas faire de keying dans le profil choisi échoue, et `OnError` indique le périphérique, le mode et le profil.
- `KeyerLevel` : définit le niveau du keyer (0-255). Par défaut `255`.
- `Profile` : spécifie le profil DeckLink à utiliser via `DecklinkProfileID`.
- `TimecodeFormat` : spécifie le format de timecode pour la lecture via `DecklinkTimecodeFormat`. Par défaut `RP188Any`.
- `CustomVideoSize` : effet de redimensionnement facultatif à appliquer avant la sortie.
- `CustomFrameRate` : conversion de fréquence d'images facultative avant la sortie.
- `IsSync` : active la synchronisation (par défaut : true).

**Important** : le paramètre `Mode` est requis et détermine la fréquence d'images et la résolution de sortie. Si vous ne le spécifiez pas correctement, le matériel DeckLink peut émettre à une fréquence d'images inattendue.

## Utilisation du bloc DeckLink Video Source

Le bloc DeckLink Video Source permet de capturer la vidéo depuis les périphériques Blackmagic DeckLink, prenant en charge divers formats d'entrée et résolutions.

### Énumération des périphériques

Énumérer les périphériques de capture vidéo :

```csharp
var devices = await DecklinkVideoSourceBlock.GetDevicesAsync();
foreach (var item in devices)
{
    Console.WriteLine($"Périphérique de capture vidéo disponible : {item.Name}, Numéro de périphérique : {item.DeviceNumber}");
}
```

### Création et configuration du bloc

Créer et configurer le bloc source vidéo :

```csharp
// Obtenir le premier périphérique disponible
var deviceInfo = (await DecklinkVideoSourceBlock.GetDevicesAsync()).FirstOrDefault();

// Créer les paramètres pour le périphérique sélectionné
DecklinkVideoSourceSettings videoSourceSettings = null;
if (deviceInfo != null)
{
    videoSourceSettings = new DecklinkVideoSourceSettings(deviceInfo);
    
    // Configurer le format et le mode d'entrée vidéo
    videoSourceSettings.Mode = DecklinkMode.HD1080i60;
    videoSourceSettings.Connection = DecklinkConnection.SDI; 
    // videoSourceSettings.VideoFormat = DecklinkVideoFormat.Auto; // Souvent utilisé avec Mode=Unknown (détection du format)
}

// Créer le bloc avec les paramètres configurés
var videoSourceBlock = new DecklinkVideoSourceBlock(videoSourceSettings);
```

### Paramètres clés de la source vidéo

La classe `DecklinkVideoSourceSettings` inclut des propriétés telles que :

- `DeviceNumber` : instance du périphérique d'entrée à utiliser.
- `PersistentID` : identifiant persistant du périphérique, repris des informations du périphérique. Lorsqu'il est défini, le bloc ouvre ce périphérique physique quel que soit l'ordre dans lequel le pilote énumère les cartes ; laissez-le à -1 pour sélectionner par `DeviceNumber`.
- `Mode` : spécifie la résolution et la fréquence d'images attendues en entrée (par ex. `DecklinkMode.HD1080i60`). Par défaut `Unknown`.
- `Connection` : définit l'entrée physique à utiliser via l'énumération `DecklinkConnection` (par ex. `DecklinkConnection.HDMI`, `DecklinkConnection.SDI`). Par défaut `Auto`.
- `VideoFormat` : spécifie le type de format vidéo en entrée via l'énumération `DecklinkVideoFormat`. Par défaut `Auto`. Avec la détection du format (`Mode` `Unknown`), la carte capture dans le format détecté et les images sont converties vers un `VideoFormat` explicite juste après la source, comme un `Mode` fixe les capturerait.
- `Profile` : spécifie le profil DeckLink via `DecklinkProfileID`. Par défaut `Default`.
- `DropNoSignalFrames` : si `true`, abandonne les images marquées comme étant sans signal d'entrée. Par défaut `false`. Avec `Mode = DecklinkMode.Unknown`, les images antérieures au premier verrouillage de la carte sur le signal sont abandonnées dans tous les cas, si bien qu'un enregistrement commence dans le format détecté ; activez-le pour abandonner aussi les images d'une perte de signal ultérieure.
- `OutputAFDBar` : si `true`, extrait et émet les données AFD/Bar en tant que Meta. Par défaut `false`.
- `OutputCC` : si `true`, extrait et émet les sous-titres codés en tant que Meta. Par défaut `false`.
- `TimecodeFormat` : spécifie le format de timecode via `DecklinkTimecodeFormat`. Par défaut `RP188Any`.
- `DisableVideoConversion` : définir à `true` pour désactiver la conversion vidéo interne. La conversion vers un `VideoFormat` explicite avec détection du format a toujours lieu. Par défaut `false`.
- `EnableAutoDeinterlacing` : désentrelace l'entrée dans un `Mode` entrelacé (`HD1080i50`, `NTSC`, `PAL`, …) et en `Unknown`, où le signal détecté décide : un signal entrelacé est désentrelacé, un signal progressif passe sans modification. La sortie est à la fréquence de trames, donc 1080i50 devient 1080p50 et NTSC 59,94p. Un signal entrelacé 10 bits (v210) sort en I422_10LE, même avec `DisableVideoConversion`. Définir à `false` pour garder les images entrelacées à la fréquence d'images. Par défaut `true`.

## Utilisation du bloc DeckLink Video + Audio Source

Le `DecklinkVideoAudioSourceBlock` simplifie la capture synchronisée de flux vidéo et audio depuis un seul périphérique DeckLink.

### Énumération et configuration des périphériques

La sélection des périphériques se fait via `DecklinkVideoSourceSettings` et `DecklinkAudioSourceSettings`. Vous énumérerez généralement les périphériques vidéo via `DecklinkVideoSourceBlock.GetDevicesAsync()` et les périphériques audio via `DecklinkAudioSourceBlock.GetDevicesAsync()`, puis configurerez les objets de paramètres correspondants pour le périphérique choisi. Le `DecklinkVideoAudioSourceBlock` lui-même fournit également `GetDevicesAsync()` qui énumère les sources vidéo.

```csharp
// Énumérer les périphériques vidéo (pour la partie vidéo de la source combinée)
var videoDeviceInfo = (await DecklinkVideoAudioSourceBlock.GetDevicesAsync()).FirstOrDefault(); // ou DecklinkVideoSourceBlock.GetDevicesAsync()
var audioDeviceInfo = (await DecklinkAudioSourceBlock.GetDevicesAsync()).FirstOrDefault(d => d.DeviceNumber == videoDeviceInfo.DeviceNumber); // Exemple : appariement par numéro de périphérique

DecklinkVideoSourceSettings videoSettings = null;
if (videoDeviceInfo != null)
{
    videoSettings = new DecklinkVideoSourceSettings(videoDeviceInfo);
    videoSettings.Mode = DecklinkMode.HD1080i60;
    videoSettings.Connection = DecklinkConnection.SDI;
}

DecklinkAudioSourceSettings audioSettings = null;
if (audioDeviceInfo != null)
{
    audioSettings = new DecklinkAudioSourceSettings(audioDeviceInfo);
    audioSettings.Channels = DecklinkAudioChannels.Ch2;
}

// Créer le bloc avec les paramètres configurés
if (videoSettings != null && audioSettings != null)
{
    var decklinkVideoAudioSource = new DecklinkVideoAudioSourceBlock(videoSettings, audioSettings);

    // Connecter les sorties
    // decklinkVideoAudioSource.VideoOutput.Connect(videoProcessor.Input);
    // decklinkVideoAudioSource.AudioOutput.Connect(audioProcessor.Input);
}
```

### Création et configuration du bloc

Vous instanciez `DecklinkVideoAudioSourceBlock` en fournissant des objets `DecklinkVideoSourceSettings` et `DecklinkAudioSourceSettings` préconfigurés.

```csharp
// En supposant que videoSourceSettings et audioSourceSettings sont configurés comme ci-dessus
var videoAudioSource = new DecklinkVideoAudioSourceBlock(videoSourceSettings, audioSourceSettings);
```

### Connexion au pipeline

Le bloc fournit des pads `VideoOutput` et `AudioOutput` distincts :

```csharp
// Exemple : connecter aux processeurs/encodeurs vidéo et audio
videoAudioSource.VideoOutput.Connect(videoEncoder.Input);
videoAudioSource.AudioOutput.Connect(audioEncoder.Input);
```

## Utilisation du bloc DeckLink Video + Audio Sink

Le `DecklinkVideoAudioSinkBlock` simplifie l'envoi de flux vidéo et audio synchronisés vers un seul périphérique DeckLink.

### Énumération et configuration des périphériques

À l'instar de la source combinée, la sélection des périphériques se fait via `DecklinkVideoSinkSettings` et `DecklinkAudioSinkSettings`. Énumérez les périphériques via `DecklinkVideoSinkBlock.GetDevicesAsync()` et `DecklinkAudioSinkBlock.GetDevicesAsync()`.

```csharp
var videoSinkDeviceInfo = (await DecklinkVideoSinkBlock.GetDevicesAsync()).FirstOrDefault();
var audioSinkDeviceInfo = (await DecklinkAudioSinkBlock.GetDevicesAsync()).FirstOrDefault(d => d.DeviceNumber == videoSinkDeviceInfo.DeviceNumber); // Exemple d'appariement

DecklinkVideoSinkSettings videoSinkSettings = null;
if (videoSinkDeviceInfo != null)
{
    // Mode est requis — spécifier la résolution vidéo de sortie et la fréquence d'images
    videoSinkSettings = new DecklinkVideoSinkSettings(videoSinkDeviceInfo, DecklinkMode.HD1080i60)
    {
        VideoFormat = DecklinkVideoFormat.YUV_8bit
    };
}

DecklinkAudioSinkSettings audioSinkSettings = null;
if (audioSinkDeviceInfo != null)
{
    audioSinkSettings = new DecklinkAudioSinkSettings(audioSinkDeviceInfo);
}

// Créer le bloc
if (videoSinkSettings != null && audioSinkSettings != null)
{
    var decklinkVideoAudioSink = new DecklinkVideoAudioSinkBlock(videoSinkSettings, audioSinkSettings);
    
    // Connecter les entrées
    // videoEncoder.Output.Connect(decklinkVideoAudioSink.VideoInput);
    // audioEncoder.Output.Connect(decklinkVideoAudioSink.AudioInput);
}
```

### Création et configuration du bloc

Instanciez `DecklinkVideoAudioSinkBlock` avec des `DecklinkVideoSinkSettings` et `DecklinkAudioSinkSettings` configurés.

```csharp
// En supposant que videoSinkSettings et audioSinkSettings sont configurés
var videoAudioSink = new DecklinkVideoAudioSinkBlock(videoSinkSettings, audioSinkSettings);
```

### Connexion au pipeline

Le bloc fournit des pads `VideoInput` et `AudioInput` distincts :

```csharp
// Exemple : connecter depuis les encodeurs vidéo et audio
videoEncoder.Output.Connect(videoAudioSink.VideoInput);
audioEncoder.Output.Connect(videoAudioSink.AudioInput);
```

## Exemples d'utilisation avancée

### Capture audio/vidéo synchronisée

**Avec des blocs source séparés :**

```csharp
// On suppose que videoSourceSettings et audioSourceSettings sont configurés pour le même périphérique/timing
var videoSource = new DecklinkVideoSourceBlock(videoSourceSettings);
var audioSource = new DecklinkAudioSourceBlock(audioSourceSettings);

// Créer un encodeur MP4
var mp4Settings = new MP4SinkSettings("output.mp4");
var sink = new MP4SinkBlock(mp4Settings);

// Créer l'encodeur vidéo
var videoEncoder = new H264EncoderBlock();

// Créer l'encodeur audio
var audioEncoder = new AACEncoderBlock();

// Connecter les sources vidéo et audio
pipeline.Connect(videoSource.Output, videoEncoder.Input);
pipeline.Connect(audioSource.Output, audioEncoder.Input);

// Connecter l'encodeur vidéo au puits
pipeline.Connect(videoEncoder.Output, sink.CreateNewInput(MediaBlockPadMediaType.Video));

// Connecter l'encodeur audio au puits
pipeline.Connect(audioEncoder.Output, sink.CreateNewInput(MediaBlockPadMediaType.Audio));

// Démarrer le pipeline
await pipeline.StartAsync();
```

**Avec `DecklinkVideoAudioSourceBlock` pour une capture synchronisée simplifiée :**
Si vous utilisez `DecklinkVideoAudioSourceBlock` (tel que configuré dans sa section dédiée), la configuration de la source devient :

```csharp
// On suppose que videoSourceSettings et audioSourceSettings sont configurés pour le même périphérique
var videoAudioSource = new DecklinkVideoAudioSourceBlock(videoSourceSettings, audioSourceSettings);

// ... (configuration des encodeurs et du puits comme ci-dessus) ...

// Connecter vidéo et audio depuis la source combinée
pipeline.Connect(videoAudioSource.VideoOutput, videoEncoder.Input);
pipeline.Connect(videoAudioSource.AudioOutput, audioEncoder.Input);

// ... (connecter les encodeurs au puits et démarrer le pipeline comme ci-dessus) ...
```

Cela garantit que l'audio et la vidéo sont issus du périphérique DeckLink de manière synchronisée par le SDK.

## Conseils de dépannage

- **Aucun périphérique trouvé** : assurez-vous que les pilotes/SDK Blackmagic sont installés et à jour. Vérifiez que le périphérique est reconnu par Blackmagic Desktop Video Setup.
- **Incompatibilité de format** : vérifiez que le périphérique prend en charge le mode vidéo/audio, le format et le type de connexion sélectionnés. Pour les sources avec `Mode = DecklinkMode.Unknown` (détection automatique), assurez-vous qu'un signal stable est présent.
- **Problèmes de performance** : vérifiez les ressources système (CPU, RAM, E/S disque). Envisagez de réduire la résolution/fréquence d'images si les problèmes persistent.
- **Détection du signal** : pour les périphériques d'entrée, vérifiez les connexions des câbles et assurez-vous que le périphérique source émet un signal valide.
- **Erreurs « Unable to build ...Block »** : vérifiez que tous les paramètres sont valides pour le périphérique et le mode sélectionnés. Assurez-vous que le bon `DeviceNumber` est utilisé si plusieurs cartes DeckLink sont présentes.

## Exemples d'applications

Pour des exemples complets et fonctionnels, consultez ces applications :

- [DeckLink Capture WPF](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Blocks%20SDK/_VideoTutorials/decklink-capture-wpf) : la liste des entrées, un aperçu en direct et un enregistrement MP4.
- [Démo DeckLink](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Blocks%20SDK/WPF/CSharp/Decklink%20Demo)

## Conclusion

Les blocs Blackmagic DeckLink du VisioForge Media Blocks SDK offrent un moyen puissant et flexible d'intégrer du matériel vidéo et audio professionnel à vos applications .NET. En exploitant les blocs source et puits spécifiques, y compris les blocs audio/vidéo combinés, vous pouvez implémenter efficacement des flux de capture et de lecture complexes. Référez-vous toujours aux classes de paramètres spécifiques pour les options de configuration détaillées.

## Transcription de la vidéo

### Ce que nous construisons

Capturons la vidéo d'une carte Blackmagic Design DeckLink dans une application C# WPF, affichons-la en aperçu et enregistrons-la en MP4 avec le VisioForge Media Blocks SDK. Voici ce que nous allons construire. Une application WPF qui liste les entrées des cartes DeckLink de l'ordinateur. Choisissez-en une et cliquez sur Start : la carte détecte le format du signal toute seule, l'image s'affiche dans un aperçu en direct, et la vidéo avec son audio intégré est enregistrée dans un fichier MP4. Voici l'application terminée. Une DeckLink Duo 2 reçoit un signal 1080p60 sur sa première entrée, et l'application l'affiche pendant l'enregistrement.

### Prérequis

Il vous faut Windows 10 ou 11, et Visual Studio 2022 ou 2026 avec la charge de travail Développement desktop .NET. Le projet cible .NET 8 ou une version ultérieure. Ensuite le matériel : une carte Blackmagic Design DeckLink, avec le pilote Desktop Video installé, et une source vidéo reliée à l'une de ses entrées SDI ou HDMI.

### Créer un projet WPF

Dans Visual Studio, créez un nouveau projet. Recherchez WPF et choisissez WPF Application pour C#. Nommez le projet DecklinkCaptureWpf, choisissez .NET 10 et cliquez sur Create.

### Ajouter les paquets NuGet

Ajoutez maintenant deux packages NuGet. Le Media Blocks SDK lui-même, et CrossPlatform Core, le runtime sur lequel s'exécutent les blocs. Il contient les éléments de capture DeckLink et les encodeurs H.264 et AAC dont le fichier MP4 a besoin. Ou passez par le gestionnaire de packages NuGet : cliquez avec le bouton droit sur le projet, Manage NuGet Packages, et installez VisioForge.DotNet.MediaBlocks depuis l'onglet Browse. Installez ensuite le package Core pour Windows x64. L'onglet Installed liste les deux. Ces packages sont en x64, donc définissez PlatformTarget sur x64 dans le fichier projet.

### Construire la fenêtre en XAML

La fenêtre s'écrit en XAML. D'abord la fenêtre elle-même, avec deux colonnes et une vue vidéo, et le designer la dessine tout de suite. Associez l'espace de noms VisioForge.Core.UI.WPF à un préfixe, ici vf. La grille a une colonne pour les contrôles et une pour VideoView1, l'aperçu. La fenêtre démarre désactivée, jusqu'au chargement du SDK. Ensuite, les contrôles. Un StackPanel dans la colonne de gauche : une liste déroulante pour les entrées DeckLink, une zone de texte pour le nom du fichier, et Start et Stop. Stop démarre désactivé, jusqu'à ce qu'un enregistrement soit en cours. Chaque gestionnaire nommé dans le XAML va dans MainWindow.xaml.cs, et les chapitres suivants les écrivent.

### Lister les entrées DeckLink

MainWindow.xaml.cs commence par ces usings : le cœur du SDK, le pipeline, les blocs DeckLink et leurs réglages, le sink MP4, le tee et le renderer vidéo. Deux champs : le pipeline, et le tableau des entrées dans lequel Start prend celle qui est sélectionnée. Au chargement de la fenêtre, faites un await unique de VisioForgeX.InitSDKAsync. Ensuite, DecklinkVideoSourceBlock.GetDevicesAsync liste les entrées. Une carte à plusieurs connecteurs, comme la DeckLink Duo 2, liste chacun d'eux.

### Capturer et enregistrer

Start ne fait rien quand la liste est vide, et désactive la fenêtre jusqu'à ce que le pipeline ait démarré. Il crée le pipeline et envoie ses erreurs dans la barre de titre. Les réglages de la source sont créés à partir de l'entrée sélectionnée. Aucun mode vidéo n'est défini, la carte détecte donc le format du signal. Les réglages audio prennent le PersistentID de l'entrée, pour que l'audio vienne de la même carte que la vidéo. DecklinkVideoAudioSourceBlock lit la vidéo et l'audio intégrés dans le même signal. Pourquoi DropNoSignalFrames ? Sans mode défini, la carte détecte le format du signal et, jusqu'à ce qu'elle s'y verrouille, elle envoie de petites images marquées comme sans signal. Un fichier MP4 ne peut pas changer la taille d'image après la première, donc ces images ne doivent pas l'atteindre. DropNoSignalFrames écarte chaque image marquée comme sans signal, avant que la carte se verrouille et après une perte de signal, et l'enregistrement commence au format réel. Un mode fixe fonctionne aussi, mais il doit correspondre exactement au signal : 59.94 images par seconde, ce n'est pas 60. Un TeeBlock divise la vidéo en deux : une copie va vers un VideoRendererBlock sur VideoView1, l'aperçu, l'autre vers un MP4OutputBlock. Il encode la vidéo en H.264 et l'audio en AAC avec les réglages par défaut. L'audio va directement vers une seconde entrée de la même sortie MP4. StartAsync renvoie si le pipeline a démarré ; sinon, le pipeline est arrêté et libéré. StopAsync attend le StopAsync du pipeline, qui finalise le fichier MP4, puis DisposeAsync. Stop désactive la fenêtre, attend StopAsync et remet les boutons en place. Si la fenêtre se ferme pendant l'enregistrement, annulez la fermeture, arrêtez le pipeline pour que le fichier soit complet, puis fermez à nouveau. À ce second passage, le SDK est libéré.

### Lancer l'application

Lancez l'application. Une fois le SDK chargé, la liste affiche les quatre entrées de la DeckLink Duo 2. La première entrée a un signal 1080p60. Cliquez sur Start : la carte détecte le format, l'aperçu tourne et l'enregistrement a commencé. Cliquez sur Stop, et decklink.mp4 est finalisé. Voici le fichier : 1920 par 1080 à 60 images par seconde, vidéo H.264 avec audio AAC, dès la première image.

### Erreurs fréquentes

Quelques erreurs courantes. Si la liste est vide, le pilote Desktop Video manque. Une entrée ne peut être ouverte que dans une seule application à la fois, alors fermez d'abord Media Express ou toute autre application de capture. Une image noire vient d'un mode fixe qui n'est pas celui du signal, alors laissez le mode non défini. Et sans signal sur l'entrée choisie, rien n'est enregistré. Quoi qu'il arrive, le pipeline le signale dans l'événement OnError.

### Étapes suivantes

Il existe aussi des guides pour lire de la vidéo vers une sortie DeckLink, pour diffuser une entrée en SRT, RTMP ou NDI, et pour la capture DeckLink avec le Video Capture SDK. Le code source complet est sur GitHub, et la documentation sur visioforge.com/help. Merci d'avoir regardé.
