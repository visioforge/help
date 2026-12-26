---
title: Sources Media Blocks SDK — webcam, fichier, RTSP, écran
description: "Connectez toute entrée à un pipeline Media Blocks : webcams, fichiers vidéo, RTSP, RTMP, SRT, NDI, Decklink, écran, virtuelle. API d'énumération C# / .NET."
sidebar_label: Sources
tags:
  - Media Blocks SDK
  - .NET
  - Windows
  - macOS
  - Linux
  - Android
  - iOS
  - Capture
  - Streaming
  - USB
  - UVC
primary_api_classes:
  - VideoRendererBlock
  - MediaBlocksPipeline
  - AudioRendererBlock
  - UniversalSourceBlock
  - PlaylistSourceBlock
  - DeviceEnumerator
  - AndroidUVCSourceBlock

---

# Blocs de sources — VisioForge Media Blocks SDK .NET

[Media Blocks SDK .NET](https://www.visioforge.com/media-blocks-sdk-net){ .md-button .md-button--primary target="_blank" }

Les blocs de sources fournissent des données au pipeline et sont généralement les premiers blocs de toute chaîne de traitement multimédia. VisioForge Media Blocks SDK .NET fournit une collection complète de blocs de sources pour diverses entrées, notamment les périphériques matériels, les fichiers, les réseaux et les sources virtuelles.

!!! tip "Agents IA de programmation : utilisez le serveur MCP VisioForge"

    Vous construisez avec **Claude Code**, **Cursor** ou un autre agent IA de programmation ?
    Connectez-vous au [serveur MCP public VisioForge](../../general/mcp-server-usage.md)
    à `https://mcp.visioforge.com/mcp` pour des recherches d'API structurées, des
    exemples de code exécutables et des guides de déploiement — plus précis qu'un grep
    sur `llms.txt`. Aucune authentification requise.

    Claude Code : `claude mcp add --transport http visioforge-sdk https://mcp.visioforge.com/mcp`

## Blocs de sources matérielles

### Source vidéo système { #system-video-source }

`SystemVideoSourceBlock` permet d'accéder aux webcams et autres périphériques de capture vidéo.

#### Informations sur le bloc

Nom : SystemVideoSourceBlock.

| Direction du pin | Type de média | Nombre de pins |
| --- | :---: | :---: |
| Vidéo en sortie | vidéo non compressée | 1 |

#### Énumération des périphériques disponibles

Utilisez la méthode `DeviceEnumerator.Shared.VideoSourcesAsync()` pour obtenir la liste des périphériques disponibles et leurs spécifications : résolutions disponibles, fréquences d'images et formats vidéo.
Cette méthode renvoie une liste d'objets `VideoCaptureDeviceInfo`. Chaque objet `VideoCaptureDeviceInfo` fournit des informations détaillées sur un périphérique de capture.

#### Exemple de pipeline

```mermaid
graph LR;
    SystemVideoSourceBlock-->VideoRendererBlock;
```

#### Exemple de code

```csharp
// créer le pipeline
var pipeline = new MediaBlocksPipeline();

// créer la source vidéo
VideoCaptureDeviceSourceSettings videoSourceSettings = null;

// sélectionner le premier périphérique
var device = (await DeviceEnumerator.Shared.VideoSourcesAsync())[0];
if (device != null)
{
    // sélectionner le premier format (peut-être pas le meilleur, juste pour l'exemple)
    var formatItem = device.VideoFormats[0];
    if (formatItem != null)
    {
        videoSourceSettings = new VideoCaptureDeviceSourceSettings(device)
        {
            Format = formatItem.ToFormat()
        };

        // sélectionner la première fréquence d'images
        if (formatItem.FrameRateList.Count > 0)
        {
            videoSourceSettings.Format.FrameRate = formatItem.FrameRateList[0];
        }
    }
}

// créer le bloc source vidéo avec le périphérique et le format sélectionnés
var videoSource = new SystemVideoSourceBlock(videoSourceSettings);

// créer le bloc de rendu vidéo
var videoRenderer = new VideoRendererBlock(pipeline, VideoView1);

// connecter les blocs
pipeline.Connect(videoSource.Output, videoRenderer.Input);

// démarrer le pipeline
await pipeline.StartAsync();
```

#### Exemples d'applications

- [Démo de capture vidéo simple (WPF)](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Blocks%20SDK/WPF/CSharp/Simple%20Capture%20Demo)

#### Remarques

Vous pouvez spécifier une API à utiliser lors de l'énumération des périphériques (consultez la description de l'enum `VideoCaptureDeviceAPI` sous `SystemVideoSourceBlock` pour les valeurs typiques). Les plateformes Android et iOS n'ont qu'une seule API, tandis que Windows et Linux en proposent plusieurs.

Sur Android, ce bloc énumère les caméras via Camera2, qui ne voit une caméra USB branchée en OTG que sur les appareils dont le fabricant fournit l'External Camera HAL — et de nombreux téléphones n'en disposent pas. Pour capturer depuis une caméra USB sur Android, utilisez plutôt le [bloc source de caméra USB (UVC)](#usb-uvc-camera-source-block).

Sur Android 9 et versions ultérieures, de nombreux téléphones cachent leurs objectifs ultra grand-angle et téléobjectif derrière une caméra logique qui change d'objectif selon le zoom. La liste des périphériques contient alors aussi chacun de ces objectifs comme une caméra à part entière, après les caméras que le téléphone liste lui-même : `LensType` les distingue (`MultiCamera` pour la caméra logique, `Wide`, `UltraWide` ou `Telephoto` pour un objectif, d'après sa focale comparée à l'objectif principal du même côté, `Unknown` lorsque la caméra ne fournit pas ce qui permet d'en juger ou est une caméra USB externe ; Android et iOS uniquement), et `PhysicalCameraId` identifie l'objectif. Sélectionnez cette caméra comme n'importe quelle autre pour capturer à travers ce seul objectif, avec ses propres tailles vidéo. Le zoom recadre cet objectif lorsque le téléphone accepte un recadrage par objectif ; sinon, `Camera2Capabilities.MaxDigitalZoom` vaut 1 :

```csharp
var cameras = await DeviceEnumerator.Shared.VideoSourcesAsync();
var ultraWide = cameras.FirstOrDefault(c => c.LensType == VideoCaptureLensType.UltraWide);
```

Sur Android 10 et versions ultérieures, un téléphone qui ne diffuse pas un objectif seul fait échouer le démarrage avec une erreur qui l'indique.

Sur iOS, la liste des périphériques contient aussi les caméras arrière ultra grand-angle, téléobjectif et multi-caméras, après les caméras grand-angle arrière et avant. `LensType` reprend le type de la caméra : `Wide`, `UltraWide`, `Telephoto`, `MultiCamera` pour une caméra double ou triple, `Unknown` pour une caméra externe sur un iPad. Le même code choisit l'objectif ultra grand-angle sur les deux plateformes.

#### Plateformes

Windows, macOS, Linux, iOS, Android.

### Source audio système { #system-audio-source }

`SystemAudioSourceBlock` permet d'accéder aux microphones et autres périphériques de capture audio.

#### Informations sur le bloc

Nom : SystemAudioSourceBlock.

| Direction du pin | Type de média | Nombre de pins |
| --- | :---: | :---: |
| Audio en sortie | audio non compressé | 1 |

#### Énumération des périphériques disponibles

Utilisez l'appel de méthode `DeviceEnumerator.Shared.AudioSourcesAsync()` pour obtenir la liste des périphériques disponibles et leurs spécifications.

Lors de l'énumération des périphériques, vous pouvez obtenir la liste des périphériques disponibles et leurs spécifications. Vous pouvez sélectionner le périphérique et son format pour créer les paramètres de la source.

#### Exemple de pipeline

```mermaid
graph LR;
    SystemAudioSourceBlock-->AudioRendererBlock;
```

#### Exemple de code

```csharp
// créer le pipeline
var pipeline = new MediaBlocksPipeline();

// créer le bloc source audio
IAudioCaptureDeviceSourceSettings audioSourceSettings = null;

// sélectionner le premier périphérique
var device = (await DeviceEnumerator.Shared.AudioSourcesAsync())[0];
if (device != null)
{
    // sélectionner le premier format
    var formatItem = device.Formats[0];
    if (formatItem != null)
    {
        audioSourceSettings = device.CreateSourceSettings(formatItem.ToFormat());
    }    
}

// créer le bloc source audio avec le périphérique et le format sélectionnés
var audioSource = new SystemAudioSourceBlock(audioSourceSettings);

// créer le bloc de rendu audio
var audioRenderer = new AudioRendererBlock();

// connecter les blocs
pipeline.Connect(audioSource.Output, audioRenderer.Input);

// démarrer le pipeline
await pipeline.StartAsync();
```

#### Capture audio depuis les haut-parleurs (loopback)

`LoopbackAudioCaptureDeviceSourceSettings` n'est disponible que sous Windows ; sous Linux, enregistrez plutôt la source moniteur d'une sortie (voir la fin de cette section). Sous Windows, utilisez la classe `LoopbackAudioCaptureDeviceSourceSettings` pour créer les paramètres de source dédiés à la capture audio loopback.

WASAPI2 est utilisée comme API par défaut pour la capture audio loopback. Vous pouvez spécifier l'API à utiliser lors de l'énumération des périphériques.

```csharp
// créer le pipeline
var pipeline = new MediaBlocksPipeline();

// créer le bloc source audio
var deviceItem = (await DeviceEnumerator.Shared.AudioOutputsAsync(AudioOutputDeviceAPI.WASAPI2)).FirstOrDefault();
if (deviceItem == null)
{
    return;
}

var audioSourceSettings = new LoopbackAudioCaptureDeviceSourceSettings(deviceItem);
var audioSource = new SystemAudioSourceBlock(audioSourceSettings);

// créer le bloc de rendu audio
var audioRenderer = new AudioRendererBlock();

// connecter les blocs
pipeline.Connect(audioSource.Output, audioRenderer.Input);

// démarrer le pipeline
await pipeline.StartAsync();
```

WASAPI2 liste aussi chaque périphérique de sortie parmi les sources audio, avec `AudioCaptureDeviceInfo.IsLoopback` activé. Une telle entrée de `DeviceEnumerator.Shared.AudioSourcesAsync(AudioCaptureDeviceAPI.WASAPI2)`, transformée en paramètres avec `CreateSourceSettings()` et passée à `SystemAudioSourceBlock`, enregistre ce que joue cette sortie, comme `LoopbackAudioCaptureDeviceSourceSettings`. Sous Linux, `IsLoopback` est aussi activé sur les sources moniteur des sorties PulseAudio (et de PipeWire via son serveur PulseAudio), qui enregistrent ce que joue le système : prenez-en une dans `DeviceEnumerator.Shared.AudioSourcesAsync(AudioCaptureDeviceAPI.Pulse)` avec `d => d.IsLoopback` et passez le résultat de son `CreateSourceSettings()` à `SystemAudioSourceBlock`. `IsLoopback`, et l'enregistrement depuis ces entrées WASAPI2, sont arrivés dans la première version après 2026.11.21 ; avec une version antérieure, utilisez `LoopbackAudioCaptureDeviceSourceSettings` sous Windows et choisissez le moniteur Linux par son nom, que le serveur de son traduit dans la langue du système.

#### Exemples d'applications

- [Démo de capture audio](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Blocks%20SDK/WPF/CSharp/Audio%20Capture%20Demo)
- [Démo de capture simple](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Blocks%20SDK/WPF/CSharp/Simple%20Capture%20Demo)

#### Remarques

Vous pouvez spécifier une API à utiliser lors de l'énumération des périphériques. Les plateformes Android et iOS n'ont qu'une seule API, tandis que Windows et Linux en proposent plusieurs.

#### Plateformes

Windows, macOS, Linux, iOS, Android.

### Bloc source ASIO { #asio-source-block }

`ASIOSourceBlock` capture l'audio d'un périphérique Steinberg ASIO avec un ensemble choisi de canaux d'entrée et une taille de tampon.

Utilisez-le avec les interfaces audio professionnelles et multi-entrées : ASIO accède directement au pilote, avec une taille de tampon choisie pour une faible latence, et permet de prendre des entrées individuelles (par exemple seulement le micro de l'entrée 3) au lieu de la paire stéréo exposée par Windows. Pour une carte son ordinaire ou un casque USB, `SystemAudioSourceBlock` avec WASAPI est plus simple et ne demande aucun pilote supplémentaire.

#### Informations sur le bloc

Nom : ASIOSourceBlock.

| Direction du pin | Type de média | Nombre de pins |
| --- | :---: | :---: |
| Sortie audio | audio non compressé | 1 |

#### Énumération des périphériques disponibles

`ASIOSourceBlock.GetDevicesAsync()` renvoie les entrées ASIO, la même liste que `DeviceEnumerator.Shared.AudioSourcesAsync(AudioCaptureDeviceAPI.ASIO)`. `ASIOSourceBlock.IsAvailable()` indique si le plugin ASIO est présent.

#### Exemple de code

```csharp
var pipeline = new MediaBlocksPipeline();

// ASIO inputs come from the regular device enumerator, filtered by API
var device = (await ASIOSourceBlock.GetDevicesAsync())[0];

var source = new ASIOSourceBlock(new ASIOSourceSettings(device)
{
    Channels = new[] { 0, 1 }, // zero-based; null or empty opens every channel
    BufferSize = 0,             // 0 = the driver's preferred buffer size
});

var renderer = new AudioRendererBlock();
pipeline.Connect(source.Output, renderer.Input);

await pipeline.StartAsync();
```

#### Remarques

- `Channels` prend des indices de canaux d'entrée à partir de zéro, dans l'ordre croissant. Un indice que le périphérique n'a pas arrête le démarrage avec une erreur au lieu d'ouvrir silencieusement tous les canaux.
- `BufferSize` est exprimé en échantillons ; 0 utilise la taille préférée du pilote. Une taille hors de la plage ou de la granularité du pilote arrête le démarrage avec une erreur.
- Un périphérique ASIO peut aussi être passé à `SystemAudioSourceBlock` via `device.CreateSourceSettings(format)`, et à Video Capture SDK .NET (`VideoCaptureCoreX`) :

```csharp
var device = (await DeviceEnumerator.Shared.AudioSourcesAsync(AudioCaptureDeviceAPI.ASIO))[0];
videoCapture.Audio_Source = device.CreateSourceSettingsVC();
```

- Le périphérique s'ouvre à la fréquence et au format d'échantillon de son pilote ; le SDK les convertit pour le bloc suivant.

#### Plateformes

Windows. Nécessite le paquet `VisioForge.CrossPlatform.Core.Windows.Adds.x64` et un pilote ASIO installé.

### Bloc source Basler

Le bloc source Basler prend en charge les caméras Basler USB3 Vision et GigE.
Le SDK Pylon ou le Runtime doit être installé pour utiliser la source caméra.

#### Informations sur le bloc

Nom : BaslerSourceBlock.

| Direction du pin | Type de média | Nombre de pins |
|-----------------|:--------------------:|:-----------:|
| Vidéo en sortie |     Non compressée    |      1      |

#### Exemple de pipeline

```mermaid
graph LR;
    BaslerSourceBlock-->VideoRendererBlock;
```

#### Exemple de code

```csharp
var pipeline = new MediaBlocksPipeline();

// obtenir les infos de source Basler en énumérant les sources
var sources = await DeviceEnumerator.Shared.BaslerSourcesAsync();
var sourceInfo = sources[0];

// créer la source Basler
var source = new BaslerSourceBlock(new BaslerSourceSettings(sourceInfo));

// créer le moteur de rendu vidéo pour VideoView
var videoRenderer = new VideoRendererBlock(pipeline, VideoView1);

// connecter
pipeline.Connect(source.Output, videoRenderer.Input);

// démarrer
await pipeline.StartAsync();
```

#### Exemples d'applications

- [Démo source Basler (WPF)](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Blocks%20SDK/WPF/CSharp/Basler%20Source%20Demo)

#### Plateformes

Windows (x64). Windows on Arm et les applications 32 bits (x86) ne sont pas pris en charge : sous Windows, Basler pylon SDK ne prend en charge que x64. Sous Linux et macOS, utilisez le [Bloc source GenICam](#bloc-source-genicam).

### Bloc source Spinnaker/FLIR

La source Spinnaker/FLIR prend en charge la connexion aux caméras FLIR via le SDK Spinnaker.

Pour utiliser le `SpinnakerSourceBlock`, vous devez d'abord énumérer les caméras Spinnaker disponibles, puis configurer la source à l'aide de `SpinnakerSourceSettings`.

#### Énumérer les périphériques et `SpinnakerCameraInfo`

Utilisez `DeviceEnumerator.Shared.SpinnakerSourcesAsync()` pour obtenir une liste d'objets `SpinnakerCameraInfo`. Chaque `SpinnakerCameraInfo` fournit des détails sur une caméra détectée :

- `Name` (string) : identifiant ou nom unique de la caméra. Souvent un numéro de série ou une combinaison modèle-série.
- `NetworkInterfaceName` (string) : nom de l'interface réseau s'il s'agit d'une caméra GigE.
- `Vendor` (string) : nom du fabricant de la caméra.
- `Model` (string) : nom du modèle de la caméra.
- `SerialNumber` (string) : numéro de série de la caméra.
- `FirmwareVersion` (string) : version du micrologiciel de la caméra.
- `SensorSize` (`Size`) : indique les dimensions du capteur (largeur, hauteur). Vous devrez peut-être appeler une méthode de `SpinnakerCameraInfo` telle que `ReadInfo()` (si disponible, ou impliquée par l'énumération) pour renseigner ce champ.
- `WidthMax` (int) : largeur maximale du capteur.
- `HeightMax` (int) : hauteur maximale du capteur.

Vous sélectionnez un objet `SpinnakerCameraInfo` dans la liste pour initialiser `SpinnakerSourceSettings`.

#### Paramètres

Le `SpinnakerSourceBlock` se configure via `SpinnakerSourceSettings`. Propriétés clés :

- `Name` (string) : nom de la caméra (issu de `SpinnakerCameraInfo.Name`) à utiliser.
- `Region` (`Rect`) : taille d'image à capturer depuis le capteur de la caméra — passez `new Rect(0, 0, width, height)`. Le décalage X et Y n'est pas encore appliqué : la caméra conserve le décalage qu'elle a déjà, et un X ou Y non nul est signalé par un avertissement.
- `FrameRate` (`VideoFrameRate`) : fréquence d'images souhaitée, en nombre entier d'images par seconde (une fréquence fractionnaire comme 29,97 est refusée). Vide : la fréquence propre de la caméra.
- `PixelFormat` (enum `SpinnakerPixelFormat`) : format de pixel souhaité (`RGB` ou `GRAY8`). Par défaut `RGB`.
- `OffsetX` (int) : décalage X pour la ROI sur le capteur (par défaut 0). Pas encore appliqué ; une valeur non nulle est signalée par un avertissement.
- `OffsetY` (int) : décalage Y pour la ROI sur le capteur (par défaut 0). Pas encore appliqué ; une valeur non nulle est signalée par un avertissement.
- `ExposureMinimum` (int) : temps d'exposition minimum pour l'algorithme d'exposition automatique (microsecondes, par ex. 10-29999999). Par défaut 0 (auto/valeur par défaut de la caméra).
- `ExposureMaximum` (int) : temps d'exposition maximum pour l'algorithme d'exposition automatique (microsecondes). Par défaut 0 (auto/valeur par défaut de la caméra).
- `ShutterType` (`SpinnakerSourceShutterType?`) : type d'obturateur (par ex. `Rolling`, `Global`). Par défaut `null` (le mode d'obturateur propre de la caméra).

Constructeur :
`SpinnakerSourceSettings(string name, Rect region, VideoFrameRate frameRate, SpinnakerPixelFormat pixelFormat = SpinnakerPixelFormat.RGB)`

#### Informations sur le bloc

Nom : SpinnakerSourceBlock.

| Direction du pin | Type de média | Nombre de pins |
| --- | :---: | :---: |
| Vidéo en sortie | divers | un ou plusieurs |

#### Exemple de pipeline

`SpinnakerSourceBlock:Output` &#8594;  `VideoRendererBlock`

#### Exemple de code

```csharp
var pipeline = new MediaBlocksPipeline();

var sources = await DeviceEnumerator.Shared.SpinnakerSourcesAsync();
var sourceSettings = new SpinnakerSourceSettings(sources[0].Name, new VisioForge.Core.Types.Rect(0, 0, 1280, 720), new VideoFrameRate(10)); 

var source = new SpinnakerSourceBlock(sourceSettings);

var videoRenderer = new VideoRendererBlock(pipeline, VideoView1);
pipeline.Connect(source.Output, videoRenderer.Input);

await pipeline.StartAsync();
```

#### Prérequis

- Le SDK Spinnaker doit être installé.

#### Plateformes

Windows (x64). Windows on Arm et les applications 32 bits (x86) ne sont pas pris en charge : sous Windows, Teledyne Spinnaker SDK ne prend en charge que x64.

### Bloc source Allied Vision

Le bloc source Allied Vision permet l'intégration des caméras Allied Vision via le SDK Vimba. Il autorise la capture de flux vidéo depuis ces caméras industrielles.

#### Informations sur le bloc

Nom : AlliedVisionSourceBlock.

| Direction du pin | Type de média | Nombre de pins |
|---------------|:--------------------:|:----------:|
| Vidéo en sortie | Vidéo non compressée | 1          |

#### Exemple de pipeline

```mermaid
graph LR;
    AlliedVisionSourceBlock-->VideoRendererBlock;
```

#### Exemple de code

```csharp
var pipeline = new MediaBlocksPipeline();

// Énumérer les caméras Allied Vision
var alliedVisionCameras = await DeviceEnumerator.Shared.AlliedVisionSourcesAsync();
if (alliedVisionCameras.Count == 0)
{
    Console.WriteLine("Aucune caméra Allied Vision trouvée.");
    return;
}

var cameraInfo = alliedVisionCameras[0]; // Sélectionner la première caméra

// Créer les paramètres de la source Allied Vision
// Width, height, x, y sont facultatifs et dépendent de la définition éventuelle d'une ROI spécifique
// Si null, la résolution par défaut/complète du capteur peut être utilisée. Camera.ReadInfo() doit être appelée.
cameraInfo.ReadInfo(); // S'assurer que les infos de la caméra (Width/Height) sont lues

var alliedVisionSettings = new AlliedVisionSourceSettings(
    cameraInfo,
    width: cameraInfo.Width, // Ou une largeur de ROI spécifique
    height: cameraInfo.Height // Ou une hauteur de ROI spécifique
);

// Configurer éventuellement d'autres paramètres
alliedVisionSettings.ExposureAuto = VmbSrcExposureAutoModes.Continuous;
alliedVisionSettings.Gain = 10; // Exemple de valeur de gain

var alliedVisionSource = new AlliedVisionSourceBlock(alliedVisionSettings);

// Créer le moteur de rendu vidéo
var videoRenderer = new VideoRendererBlock(pipeline, VideoView1); // En supposant que VideoView1 est votre contrôle d'affichage

// Connecter les blocs
pipeline.Connect(alliedVisionSource.Output, videoRenderer.Input);

// Démarrer le pipeline
await pipeline.StartAsync();
```

#### Prérequis

- Le SDK Allied Vision Vimba doit être installé.

#### Exemples d'applications

- Référez-vous aux exemples illustrant l'intégration de caméras industrielles s'il en existe.

#### Plateformes

Windows (x64). Windows on Arm et les applications 32 bits (x86) ne sont pas pris en charge : sous Windows, Allied Vision Vimba X SDK ne prend en charge que x64. Sous Linux et macOS, le SDK peut charger un Vimba X installé, mais ce cas n'est pas testé et aucun plugin `vmbsrc` n'y est fourni ; utilisez le [Bloc source GenICam](#bloc-source-genicam).

### Bloc source Intel RealSense

Le bloc source Intel RealSense capture les flux couleur, profondeur et infrarouge d'une caméra de profondeur Intel RealSense (série D400, comme la D435) via librealsense. Chaque flux activé dispose de son propre pin de sortie. La profondeur est fournie sous forme d'image RGB colorisée, prête à être affichée ou encodée, ou sous forme de valeurs brutes sur 16 bits (`GRAY16_LE`) ; `AlignDepthToColor` projette la profondeur sur l'image couleur, de sorte que le même pixel montre le même point dans les deux. `GetDistance(x, y)` renvoie la distance en mètres d'un pixel de la dernière image de profondeur.

#### Informations sur le bloc

Nom : RealSenseSourceBlock.

| Direction du pin | Type de média | Nombre de pins |
|---------------|:-------------:|:----------:|
| Vidéo en sortie (couleur) | Vidéo non compressée, RGB | 0 ou 1 |
| Vidéo en sortie (profondeur) | Vidéo non compressée, RGB ou GRAY16_LE | 0 ou 1 |
| Vidéo en sortie (infrarouge) | Vidéo non compressée, GRAY8 | 0 ou 1 |

#### Exemple de pipeline

```mermaid
graph LR;
    RealSenseSourceBlock-- couleur -->VideoRendererBlock1;
    RealSenseSourceBlock-- profondeur -->VideoRendererBlock2;
```

#### Exemple de code

```csharp
var pipeline = new MediaBlocksPipeline();

// Trouver les caméras connectées et les modes qu'elles annoncent.
var cameras = await RealSenseSourceBlock.EnumerateDevicesAsync();
var camera = cameras[0];

// Ouvrir la couleur, la profondeur et le capteur infrarouge gauche en 640x480, 30 i/s.
var settings = new RealSenseSourceSettings(camera.SerialNumber)
{
    Color = camera.FindProfile(RealSenseStreamType.Color, 640, 480, 30),
    Depth = camera.FindProfile(RealSenseStreamType.Depth, 640, 480, 30),
    Infrared = camera.FindProfile(RealSenseStreamType.Infrared, 640, 480, 30, 1),
    AlignDepthToColor = true,
    DepthMode = RealSenseDepthMode.Colorized,
};

var realSense = new RealSenseSourceBlock(settings);

// Afficher la couleur et la profondeur colorisée.
pipeline.Connect(realSense.ColorOutput, new VideoRendererBlock(pipeline, VideoView1) { IsSync = false }.Input);
pipeline.Connect(realSense.DepthOutput, new VideoRendererBlock(pipeline, VideoView2) { IsSync = false }.Input);

await pipeline.StartAsync();

// Plus tard, pendant que les images arrivent (un minuteur, un événement) : la distance en mètres au centre de l'image de profondeur alignée.
// Elle vaut 0 tant que la première image de profondeur n'est pas arrivée.
float meters = realSense.GetDistance(320, 240);
```

Les modes des flux viennent de la caméra : `RealSenseDeviceInfo.Profiles` liste tous les modes couleur, profondeur et infrarouge qu'elle annonce, et `FindProfile` renvoie null pour un mode qu'elle ne prend pas en charge. Avec `DepthMode = RealSenseDepthMode.Raw`, multipliez une valeur de profondeur par `DepthScale` pour obtenir des mètres. Une sortie non connectée est ignorée.

#### Prérequis

- Windows : le package NuGet `VisioForge.CrossPlatform.RealSense.Windows.x64` pour une application x64, ou `VisioForge.CrossPlatform.RealSense.Windows.arm64` pour une application ARM64 native (librealsense 2.59.2). Aucun pilote RealSense n'est nécessaire : Windows 10 et 11 ouvrent la caméra avec le pilote vidéo USB intégré.
- Linux : librealsense 2.58 ou une version 2.x ultérieure, installé depuis le dépôt apt de RealSense. Le bloc charge `librealsense2.so`, fourni par le paquet `librealsense2-dev` ; les paquets installent aussi les règles udev qui donnent à un utilisateur l'accès à la caméra. Les correctifs du noyau `librealsense2-dkms` ne sont pas nécessaires.

```bash
sudo mkdir -p /etc/apt/keyrings
curl -sSf https://librealsense.realsenseai.com/Debian/librealsenseai.asc | gpg --dearmor | sudo tee /etc/apt/keyrings/librealsenseai.gpg > /dev/null
echo "deb [signed-by=/etc/apt/keyrings/librealsenseai.gpg] https://librealsense.realsenseai.com/Debian/apt-repo $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/librealsense.list
sudo apt-get update
sudo apt-get install librealsense2-dev
```

#### Plateformes

Windows (x64), Linux (x64).

Guide pas à pas : [Caméra de profondeur Intel RealSense en C# .NET](../Guides/realsense-depth-camera-csharp.md) — lister les caméras, aperçu couleur et profondeur, distance d'un pixel, enregistrement de la profondeur en MP4.

### Bloc source Blackmagic Decklink

Pour plus d'informations sur les sources Decklink, consultez [Decklink](../Decklink/index.md).

## Blocs de sources de fichiers

### Bloc source universel

Une source universelle qui lit un fichier multimédia ou un flux réseau, le démultiplexe et décode chaque piste qu'elle rend sur une sortie propre, et fournit des données non compressées aux blocs connectés.

Le bloc prend en charge MP4, WebM, AVI, TS, MKV, MP3, AAC, M4A et bien d'autres formats, depuis des fichiers locaux et des sources HTTP(S), HLS, DASH, RTSP, RTMP, SRT, UDP, NDI et WebDAV. Si le redistribuable FFMPEG est disponible, tous les décodeurs de FFMPEG sont également pris en charge.

#### Paramètres

Le `UniversalSourceBlock` se configure via `UniversalSourceSettings`. Créez les paramètres avec la méthode de fabrique statique `await UniversalSourceSettings.CreateAsync(...)`, qui lit aussi les informations du média, puis créez le bloc : `new UniversalSourceBlock(settings)`.

- **URI/Nom de fichier** :
  - `UniversalSourceSettings.CreateAsync(string filename, bool renderVideo = true, bool renderAudio = true, bool renderSubtitle = false)` : crée les paramètres à partir d'un chemin de fichier local ou d'une URI (`scheme://` ou `data:`). Une URL donnée sous forme de chaîne ignore les informations du média ; une adresse que `System.Uri` ne peut pas analyser (`srt://:8888` écoute sur le port 8888) et un chemin WebDAV (`\\server@SSL\...`) fonctionnent aussi.
  - `UniversalSourceSettings.CreateAsync(System.Uri uri, bool renderVideo = true, bool renderAudio = true, bool renderSubtitle = false)` : crée les paramètres à partir d'un `System.Uri` (une URI de fichier ou une URI réseau). Pour iOS, un `Foundation.NSUrl` est utilisé.
  - Les booléens `renderVideo`, `renderAudio`, `renderSubtitle` contrôlent les flux traités. La méthode `CreateAsync` peut les actualiser en fonction des flux réellement présents dans le fichier/flux si `ignoreMediaInfoReader` est `false` (par défaut) ; avec `ignoreMediaInfoReader: true`, le bloc lit les premiers flux vidéo, audio et sous-titres que demandent les indicateurs.
- `StartPosition` (`TimeSpan?`) : définit la position de départ de la lecture.
- `StopPosition` (`TimeSpan?`) : définit la position d'arrêt de la lecture.
- `VideoCustomFrameRate` (`VideoFrameRate?`) : si défini, les images vidéo seront supprimées ou dupliquées pour correspondre à cette fréquence d'images personnalisée.
- `DisableHWDecoders` (bool, par défaut `false` ; `CreateAsync` le règle sur `true` sur Android) : décoder la vidéo uniquement par logiciel. Sinon, un décodeur matériel (Direct3D 11/12, NVIDIA, Intel Quick Sync, VideoToolbox, VA-API, Android MediaCodec) est utilisé en premier lorsque le conteneur indique un profil qu'il prend en charge, ou que les informations multimédias lues pour la source l'indiquent pour le VP9 en MKV et WebM (sans informations multimédias, le VP9 y reste décodé par logiciel) : H.264 Baseline/Main/High et HEVC Main/Main 10 en MP4, MOV, MKV et flux RTSP, AV1 Main, VP9 profils 0 et 2 ; le VP8 n'a pas de profil et passe lui aussi d'abord par le matériel ; l'AV1 sans profil indiqué (IVF, MPEG-TS) passe aussi d'abord par le matériel. Sur Android, définissez `false` pour utiliser MediaCodec.
- Vidéo transparente : les fichiers WebM VP8 et VP9 dotés d'un canal alpha le conservent, ce qui permet de mélanger un clip transparent par-dessus une autre vidéo avec `VideoMixerBlock`. Ces fichiers sont toujours décodés par logiciel. Sur Android et tvOS, le canal alpha est ignoré et le clip s'affiche opaque ; sous Linux, il faut le plugin `codecalpha` de gst-plugins-bad fourni par le système.
- `MPEGTSProgramNumber` (int) : pour les flux MPEG-TS, spécifie le numéro de programme à sélectionner (par défaut -1, ce qui signifie sélection automatique ou premier programme).
- `EnableSCTE35` (bool) : fait déclencher au bloc `OnSpliceEvent` pour chaque section de raccord SCTE-35 d'un flux MPEG-TS.
- `AudioPassthrough` (bool) : sur Android, transmet les pistes AC-3, E-AC-3 et DTS au récepteur HDMI sans les décoder lorsque l'appareil annonce le format.
- `PreferredAudioStreamIndex` (`int?`), `PreferredAudioLanguage` (string) : la piste audio qu'un flux HLS ou DASH à plusieurs pistes lit, comme décrit dans [Choisir la piste audio d'un flux HLS ou DASH](#choisir-la-piste-audio-dun-flux-hls-ou-dash).
- `SSLStrict` (bool, par défaut `false`) : avec `true`, une source de fichier `https` doit présenter un certificat auquel le système fait confiance pour son nom d'hôte (les flux HLS et DASH le vérifient toujours). Par défaut, tout certificat est accepté : une source `https` est donc lue sans vérification du certificat, sauf si vous le réglez sur `true` ou définissez `TrustedCertificateSHA256`. `ReadInfoAsync()` et `CreateAsync(System.Uri ...)` lisent les informations du média avec la même vérification : passez `sslStrict: true` à la surcharge de `CreateAsync` qui l'accepte.
- `TrustedCertificateSHA256` (string, par défaut `null`) : l'empreinte SHA-256 (64 chiffres hexadécimaux ; la casse, `:` et les espaces sont ignorés) du seul certificat qu'une source de fichier `https` accepte en plus de ceux auxquels le système fait confiance, comme le certificat auto-signé d'un NAS auquel l'utilisateur a choisi de faire confiance. Si elle est définie, le certificat est toujours vérifié (`SSLStrict` est ignoré), et un serveur présentant tout autre certificat échoue avant l'envoi d'une requête : un mot de passe dans l'adresse ne lui parvient jamais. `CreateAsync` lit les informations du média avec la même empreinte : passez `trustedCertificateSHA256` à sa surcharge. Nécessite GStreamer 1.24+ avec libsoup 3 ; avec une version antérieure, seuls les certificats approuvés par le système sont acceptés.
- `UseAdvancedEngine` (bool) : lu uniquement par `UniversalSourceBlockMini` ; `UniversalSourceBlock` l'ignore.
- `ReadInfoAsync()` : lit de façon asynchrone les informations du fichier multimédia (`MediaFileInfo`). Cette méthode est appelée en interne par `CreateAsync` sauf si `ignoreMediaInfoReader` vaut true.
- `GetInfo()` : obtient le `MediaFileInfo` mis en cache.

```csharp
var settings = await UniversalSourceSettings.CreateAsync("srt://:8888");
var source = new UniversalSourceBlock(settings);
```

Un émetteur NDI se lit depuis un URI `ndi://` : `ndi://<host>:<port>/` se connecte à l'adresse de l'émetteur (le port est obligatoire), et `ndi:///<MACHINE (Source)>` trouve l'émetteur par son nom NDI complet, encodé en URL. Si l'URI contient les deux, le nom est utilisé.

```csharp
var settings = await UniversalSourceSettings.CreateAsync(new Uri("ndi://192.168.1.45:5961/"));
var source = new UniversalSourceBlock(settings);
```

#### Choisir la piste audio d'un flux HLS ou DASH

Un flux HLS ou DASH avec plusieurs pistes audio (langues) lit sa piste par défaut sur `AudioOutputs[0]`, et seule cette piste est téléchargée. Pour en lire une autre, définissez `PreferredAudioStreamIndex` (son index dans `GetInfo().AudioStreams`) ou `PreferredAudioLanguage` (un code ISO 639-1 ou 639-2) avant de créer le bloc ; si les deux sont définies, l'index l'emporte. La piste choisie est lue sur `AudioOutputs[0]` et les autres sorties audio se terminent sans données. Une piste que le flux n'a pas lit la piste par défaut et journalise un avertissement. Une langue avec une région (`pt-BR`) préfère la piste étiquetée ainsi, puis toute piste dans cette langue. L'index compte les pistes de `GetInfo().AudioStreams` ; lorsque le démultiplexeur du flux énumère un autre nombre de pistes audio, l'index n'est pas utilisé et la piste par défaut est lue. Le choix nécessite les démultiplexeurs adaptivedemux2 de GStreamer (hlsdemux2, dashdemux2, GStreamer 1.22 ou ultérieur) ; avec les anciens, la piste par défaut est lue. Les fichiers ignorent ces deux propriétés : chaque piste audio d'un fichier a sa propre sortie, `AudioOutputs[n]` lisant `AudioStreams[n]`.

```csharp
var settings = await UniversalSourceSettings.CreateAsync(new Uri("https://example.com/movie/master.m3u8"));

// Lister les pistes audio
var audio = settings.GetInfo().AudioStreams;
for (var i = 0; i < audio.Count; i++)
{
    Console.WriteLine($"{i}: {audio[i].Codec}, {audio[i].Channels} channels");
}

settings.PreferredAudioStreamIndex = 1;         // la deuxième piste
// settings.PreferredAudioLanguage = "fr";      // ou par langue

var source = new UniversalSourceBlock(settings);
pipeline.Connect(source.AudioOutputs[0], new AudioRendererBlock().Input);
```

#### Informations sur le bloc

Nom : UniversalSourceBlock.

| Direction du pin | Type de média | Nombre de pins |
| --- | :---: | :---: |
| Vidéo en sortie | Vidéo non compressée | 0…N |
| Audio en sortie | Audio non compressé | 0…N |
| Sous-titres en sortie | Sous-titres | 0…N |
| Métadonnées en sortie | Métadonnées | 0…N |

`VideoOutput`, `AudioOutput` et `SubtitleOutput` sont la première sortie de chaque type ; `VideoOutputs`, `AudioOutputs` et `SubtitleOutputs` énumèrent une sortie par piste.

#### Changements dans cette version

`UniversalSourceBlock` est désormais le bloc qui était `UniversalSourceBlockV2`, avec les `UniversalSourceSettings` qu'il a toujours acceptés. Ce qui change pour le code écrit pour l'ancien `UniversalSourceBlock` :

- `GetElement()` renvoie l'élément source (par exemple `filesrc` ou `souphttpsrc`), pas un decodebin.
- `Output` d'une source uniquement audio est la sortie audio.
- Chaque piste a sa propre sortie (`VideoOutputs`, `AudioOutputs`, `SubtitleOutputs`) ; `VideoOutput` et `AudioOutput` sont les premières.
- Des paramètres `null` lèvent `ArgumentNullException`.
- `UseAdvancedEngine` est ignoré, et le moteur classique que les paramètres choisissaient pour les sources MPEG-TS et sur Android n'est plus utilisé.

`UniversalSourceBlockV2`, `UniversalSourceSettingsV2` et `MediaBlockType.UniversalSourceBlockV2` restent des alias obsolètes et seront supprimés en mars 2027. `UniversalSourceSettingsV2` conserve ses propres valeurs par défaut : `SSLStrict` vaut `true` et, sur Android, `DisableHWDecoders` vaut `true`.

#### Exemple de pipeline

```mermaid
graph LR;
    UniversalSourceBlock-->VideoRendererBlock;
    UniversalSourceBlock-->AudioRendererBlock;
```

#### Exemple de code

```csharp
var pipeline = new MediaBlocksPipeline();

var sourceSettings = await UniversalSourceSettings.CreateAsync("test.mp4");
var fileSource = new UniversalSourceBlock(sourceSettings);

var videoRenderer = new VideoRendererBlock(pipeline, VideoView1);
pipeline.Connect(fileSource.VideoOutput, videoRenderer.Input);

var audioRenderer = new AudioRendererBlock();
pipeline.Connect(fileSource.AudioOutput, audioRenderer.Input);            

await pipeline.StartAsync();
```

#### Exemples d'applications

- [Démo de lecteur simple (WPF)](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Blocks%20SDK/WPF/CSharp/Simple%20Player%20Demo%20WPF)

#### Plateformes

Windows, macOS, Linux, iOS, Android.


### Bloc source de liste de lecture

`PlaylistSourceBlock` lit une liste de fichiers comme un seul flux vidéo et audio continu. La première image d'un fichier suit la dernière du précédent, sans image noire ni répétée entre les deux et sans coupure dans l'audio. La sortie peut être affichée, enregistrée ou diffusée comme celle d'un seul fichier.

#### Informations sur le bloc

Nom : PlaylistSourceBlock.

| Direction du pin | Type de média | Nombre de pins |
| --- | :---: | :---: |
| Sortie vidéo | Vidéo non compressée | 1 |
| Sortie audio | Audio non compressé | 1 |

#### Paramètres

`PlaylistSourceSettings` :

- `Items` : la liste des objets `PlaylistItem`, dans l'ordre de lecture. Après le démarrage, modifiez la liste par le bloc.
- `Loop` (bool, `false` par défaut) : recommence après le dernier élément. Pour répéter la liste, utilisez cette propriété et non `Loop` du pipeline.
- `VideoStream`, `AudioStream` (bool, `true` par défaut) : avec `false`, le bloc n'a pas cette sortie.
- `VideoInfo`, `AudioInfo` (`null` par défaut) : le format de sortie. S'il n'est pas défini, c'est celui du premier élément qui possède ce flux. Dans une longue liste où aucun élément n'a d'audio, tous les fichiers sont examinés avant le démarrage : définissez `AudioInfo`, ou `AudioStream` à `false`, pour démarrer plus vite.
- `PrerollTime` (5 secondes par défaut) : combien de temps avant la fin d'un élément le suivant est ouvert. Augmentez-le pour des fichiers sur un serveur lent.

`PlaylistItem` possède `FileNameOrUrl`, ou `Source` avec un `UniversalSourceSettings` complet, et les positions facultatives `Start` et `Stop`, exactes à l'image près. `Id` et `Name` sont destinés à votre application.

#### Exemple de pipeline

```mermaid
graph LR;
    PlaylistSourceBlock-->VideoRendererBlock;
    PlaylistSourceBlock-->AudioRendererBlock;
```

#### Exemple de code

```csharp
var pipeline = new MediaBlocksPipeline();

// Le premier élément définit le format de sortie.
var settings = new PlaylistSourceSettings
{
    Items =
    {
        new PlaylistItem("intro.mp4"),
        new PlaylistItem("interview.mov", start: TimeSpan.FromSeconds(10), stop: TimeSpan.FromSeconds(70)),
        new PlaylistItem("https://example.com/outro.mp4"),
    },
    Loop = false,
};

var playlist = new PlaylistSourceBlock(settings);
playlist.OnItemStarted += (s, e) => Console.WriteLine($"Playing {e.Index}: {e.Item.FileNameOrUrl}");
playlist.OnItemError += (s, e) => Console.WriteLine($"Skipped {e.Item.FileNameOrUrl}: {e.Message}");

var videoRenderer = new VideoRendererBlock(pipeline, VideoView1);
pipeline.Connect(playlist.VideoOutput, videoRenderer.Input);

var audioRenderer = new AudioRendererBlock();
pipeline.Connect(playlist.AudioOutput, audioRenderer.Input);

await pipeline.StartAsync();
```

Pilotez-le pendant la lecture :

```csharp
await playlist.NextAsync();
await playlist.GoToAsync(0);
await playlist.SeekAsync(TimeSpan.FromSeconds(30)); // position dans le fichier de l'élément en cours

playlist.Insert(1, new PlaylistItem("breaking-news.mp4"));
playlist.RemoveAt(2);
playlist.Loop = true;
```

`NextAsync`, `PreviousAsync`, `GoToAsync` et `SeekAsync` renvoient `true` une fois le nouvel élément ou la nouvelle position prêts. L'élément en cours continue jusque-là, de même que ce que le moteur de rendu a déjà en mémoire tampon : le changement se voit donc jusqu'à une seconde environ plus tard. `CurrentItem`, `CurrentIndex`, `ItemPosition` et `ItemDuration` indiquent ce qui est lu.

#### Fichiers de formats différents

Tous les éléments sont convertis à une même taille, une même fréquence d'images et un même format audio. Une image d'une autre proportion reçoit des bandes noires. Un élément sans vidéo est lu en noir, un élément sans audio en silence. Si l'audio et la vidéo d'un élément diffèrent de plus de 100 ms, l'élément dure jusqu'à la fin du plus long.

Pour choisir vous-même le format, définissez-le avant le démarrage :

```csharp
settings.VideoInfo = new VideoFrameInfoX(1920, 1080, VideoFormatX.NV12, new VideoFrameRate(30));
settings.AudioInfo = new AudioInfoX(AudioFormatX.S16LE, 48000, 2);
```

Définissez les deux pour un `Start()` synchrone, qui ne peut pas ouvrir un fichier pour en connaître le format. `StartAsync()` n'en a pas besoin.

!!! warning "Listes sans audio"

    Si aucun élément n'a d'audio et que `AudioInfo` n'est pas défini, la sortie audio se termine aussitôt et le pipeline journalise un avertissement. La lecture fonctionne, mais un fichier MP4 enregistré avec cette sortie connectée contient une piste audio vide et de nombreux outils ne peuvent pas l'ouvrir. Définissez `AudioInfo` pour enregistrer une piste silencieuse, ou `AudioStream` à `false`. Il en va de même pour `VideoInfo` et `VideoStream`.

#### Fichiers illisibles

Un élément qui ne peut pas être ouvert, ou qui s'interrompt, déclenche `OnItemError` et est ignoré. Si aucun ne peut être ouvert, `StartAsync()` renvoie `false` et le pipeline déclenche `OnError`. `OnPlaylistCompleted` est déclenché à la fin de la liste.

#### Limites

- Les sources en direct ne sont pas prises en charge.
- `PauseOnStop` du pipeline n'est pas pris en charge : le démarrage échoue avec une erreur. Pour relire la liste, redémarrez le pipeline.
- `Start`, `Stop` et `SeekAsync` exigent une source qui permet le positionnement. Un lien vers un serveur sans plages d'octets, ou vers un fichier MKV ou WebM sans index (un enregistrement en direct ou du navigateur, par exemple), peut n'être lu qu'en entier ; avec une plage inaccessible, il est signalé et ignoré.
- Près d'une coupe, deux éléments sont ouverts : l'appareil doit décoder deux fichiers à la fois. Sur un téléphone doté d'un seul décodeur matériel, le fichier suivant peut être décodé par logiciel ou ignoré.
- Le HDR n'est pas converti en SDR : ne mélangez pas les deux dans une liste.
- Les images passent par la mémoire système. Un fichier 4K à 60 images par seconde demande plus de CPU qu'avec `UniversalSourceBlock`.
- Si le fichier suivant n'est pas prêt à temps, la sortie marque une pause. Un enregistrement n'a pas de trou.
- Sous Windows, macOS et tvOS, les fichiers MP3 dotés d'une balise LAME s'enchaînent sans silence. Un MP3 sans cette balise, comme ceux qu'écrit ffmpeg, s'enchaîne avec environ 40 ms de silence ; utilisez FLAC ou WAV pour un enchaînement sans silence.

#### Exemples d'applications

- Playlist Demo (WPF), dans le dossier `Media Blocks SDK/WPF/CSharp/Playlist Demo` des exemples

#### Plateformes

Windows, macOS, Linux, iOS, Android.


### Bloc source de sous-titres

Le bloc source de sous-titres charge les sous-titres depuis un fichier et les renvoie sous forme de flux de sous-titres, qui peut ensuite être superposé à la vidéo ou rendu séparément.

#### Informations sur le bloc

Nom : `SubtitleSourceBlock`.

| Direction du pin | Type de média | Nombre de pins |
|-----------------|:--------------------:|:-----------:|
| Sous-titres en sortie | Données de sous-titres | 1           |

#### Paramètres

Le `SubtitleSourceBlock` se configure via `SubtitleSourceSettings`. Propriétés clés :

- `Filename` (string) : chemin du fichier de sous-titres (.srt, .vtt ou .sub).

#### Exemple de pipeline

```mermaid
graph LR;
    UniversalSourceBlock --> SubtitleOverlayBlock;
    SubtitleSourceBlock --> SubtitleOverlayBlock;
    SubtitleOverlayBlock --> VideoRendererBlock;
    UniversalSourceBlock --> AudioRendererBlock;
```

#### Exemple de code

```csharp
var pipeline = new MediaBlocksPipeline();

// Créer les paramètres de la source de sous-titres
var subtitleSettings = new SubtitleSourceSettings("path/to/your/subtitles.srt");
var subtitleSource = new SubtitleSourceBlock(subtitleSettings);

// Exemple : superposer des sous-titres sur une vidéo issue d'un UniversalSourceBlock
var fileSource = await UniversalSourceSettings.CreateAsync("path/to/your/video.mp4");
var universalSource = new UniversalSourceBlock(fileSource);

var videoRenderer = new VideoRendererBlock(pipeline, VideoView1);
var audioRenderer = new AudioRendererBlock();

// Il s'agit d'une superposition conceptuelle. L'implémentation réelle peut nécessiter un bloc de superposition de sous-titres spécifique.
// Par simplicité, supposons qu'un bloc en aval puisse consommer un flux de sous-titres,
// ou que vous le connectiez à un bloc qui restitue les sous-titres sur la vidéo.
// Exemple avec un SubtitleOverlayBlock hypothétique :
// var subtitleOverlay = new SubtitleOverlayBlock(); // En supposant qu'un tel bloc existe
// pipeline.Connect(universalSource.VideoOutput, subtitleOverlay.VideoInput);
// pipeline.Connect(subtitleSource.Output, subtitleOverlay.SubtitleInput);
// pipeline.Connect(subtitleOverlay.Output, videoRenderer.Input);
// pipeline.Connect(universalSource.AudioOutput, audioRenderer.Input);

// Pour un lecteur simple sans superposition explicite montrée ici :
pipeline.Connect(universalSource.VideoOutput, videoRenderer.Input);
pipeline.Connect(universalSource.AudioOutput, audioRenderer.Input);
// L'utilisation des sous-titres issus de subtitleSource.Output dépend du reste de la conception du pipeline.
// Ce bloc fournit principalement le flux de sous-titres.

Console.WriteLine("Source de sous-titres créée. Connectez sa sortie à un bloc compatible tel qu'une superposition ou un moteur de rendu de sous-titres.");

await pipeline.StartAsync();
```

#### Plateformes

Windows, macOS, Linux, iOS, Android (selon les capacités d'analyse des sous-titres).

### Bloc source de flux (Stream)

Le bloc source de flux permet de lire des données multimédias depuis un `System.IO.Stream`. C'est utile pour lire des médias depuis la mémoire, des ressources embarquées ou des fournisseurs de flux personnalisés sans avoir besoin d'un fichier temporaire. Le format des données du flux doit être analysable par le framework multimédia sous-jacent (GStreamer).

#### Informations sur le bloc

Nom : `StreamSourceBlock`.
(Les informations sur les pins sont dynamiques, à la manière de `UniversalSourceBlock`, et dépendent du contenu du flux. Typiquement, il dispose d'une sortie qui se connecte à un démultiplexeur/décodeur tel que `DecodeBinBlock`, ou fournit des pins audio/vidéo décodés s'il inclut des capacités de démultiplexage/décodage.)

| Direction du pin | Type de média | Nombre de pins |
|---------------|:------------------:|:----------:|
| Données en sortie | variable (flux brut) | 1          |
| Vidéo en sortie | dépend du flux | 0 ou 1     |
| Audio en sortie | dépend du flux | 0 ou 1+    |

#### Paramètres

Le `StreamSourceBlock` est typiquement instancié directement avec un `System.IO.Stream`. La classe `StreamSourceSettings` sert d'enveloppe pour fournir ce flux.

- `Stream` (`System.IO.Stream`) : flux d'entrée contenant les données multimédias. Le flux doit être lisible et, si le pipeline requiert la possibilité de se positionner, accessible en seek.
- `MediaStartOffset` (`long`, `0` par défaut) : octet du flux où commence le média, pour un média intégré après un en-tête. Passez-le à `new StreamSourceBlock(stream, offset)` ou `new StreamSourceBlockWithDecoder(stream, offset)`, ou définissez `StreamSourceSettings.MediaStartOffset`. Avec `0`, le média est lu à partir du premier octet du flux, quelle que soit sa position actuelle.

#### Exemple de pipeline

Si `StreamSourceBlock` produit des données brutes qui nécessitent un décodage :

```mermaid
graph LR;
    StreamSourceBlock -- Données du flux --> DecodeBinBlock;
    DecodeBinBlock -- Sortie vidéo --> VideoRendererBlock;
    DecodeBinBlock -- Sortie audio --> AudioRendererBlock;
```

Si `StreamSourceBlock` gère le décodage en interne (cas moins courant pour une source de flux générique) :

```mermaid
graph LR;
    StreamSourceBlock -- Sortie vidéo --> VideoRendererBlock;
    StreamSourceBlock -- Sortie audio --> AudioRendererBlock;
```

#### Exemple de code

```csharp
var pipeline = new MediaBlocksPipeline();

// Exemple : charger un fichier vidéo dans un MemoryStream
byte[] fileBytes = File.ReadAllBytes("path/to/your/video.mp4");
var memoryStream = new MemoryStream(fileBytes);

// StreamSourceSettings est un conteneur pour le flux.
var streamSettings = new StreamSourceSettings(memoryStream);
// La méthode CreateBlock de StreamSourceSettings renvoie typiquement new StreamSourceBlock(streamSettings.Stream)
var streamSource = streamSettings.CreateBlock() as StreamSourceBlock; 
// Ou, plus directement : var streamSource = new StreamSourceBlock(memoryStream);

// Créer les moteurs de rendu vidéo et audio
var videoRenderer = new VideoRendererBlock(pipeline, VideoView1); // En supposant VideoView1
var audioRenderer = new AudioRendererBlock();

// Connecter les sorties. Couramment, un StreamSourceBlock fournit des données brutes à un DecodeBinBlock.
var decodeBin = new DecodeBinBlock();
pipeline.Connect(streamSource.Output, decodeBin.Input); // En supposant un unique pin 'Output' sur StreamSourceBlock
pipeline.Connect(decodeBin.VideoOutput, videoRenderer.Input);
pipeline.Connect(decodeBin.AudioOutput, audioRenderer.Input);

await pipeline.StartAsync();

// Important : assurez-vous que le flux reste ouvert et valide pendant toute la durée de la lecture.
// Libérez le flux lorsque le pipeline est arrêté ou libéré.
// Tenez-en compte par rapport à pipeline.DisposeAsync() ou à un nettoyage similaire.
// memoryStream.Dispose(); // Typiquement après pipeline.StopAsync() et pipeline.DisposeAsync()
```

#### Remarques

Le `StreamSourceBlock` tente de lire depuis le flux fourni. La réussite de la lecture dépend du format des données du flux et de la disponibilité des démultiplexeurs et décodeurs appropriés dans les parties suivantes du pipeline (souvent gérées via `DecodeBinBlock`).

#### Plateformes

Windows, macOS, Linux, iOS, Android.

### Bloc source de flux avec décodeur

Le `StreamSourceBlockWithDecoder` combine la lecture de flux et le décodage automatique en un seul bloc. Il accepte un `System.IO.Stream` ou un chemin de fichier et démultiplexe et décode automatiquement le contenu — aucun `DecodeBinBlock` supplémentaire n'est nécessaire.

#### Informations sur le bloc

Nom : StreamSourceBlockWithDecoder.

| Direction du pin | Type de média | Nombre de pins |
| --- | :---: | :---: |
| Vidéo en sortie | Vidéo non compressée | 0 ou 1 |
| Audio en sortie | Audio non compressé | 0 ou 1 |

#### Constructeurs

```csharp
// Depuis un flux .NET
StreamSourceBlockWithDecoder(Stream stream)

// Depuis un chemin de fichier
StreamSourceBlockWithDecoder(string filename)
```

Le bloc connecte en interne un `StreamSourceBlock` à un `DecodeBinBlock`. Les pads `VideoOutput` et `AudioOutput` valent `null` si la source ne contient pas le type de média correspondant.

#### Exemple de pipeline

```mermaid
graph LR;
    StreamSourceBlockWithDecoder -- Vidéo --> VideoRendererBlock;
    StreamSourceBlockWithDecoder -- Audio --> AudioRendererBlock;
```

#### Exemple de code

```csharp
var pipeline = new MediaBlocksPipeline();

// Depuis un chemin de fichier
var source = new StreamSourceBlockWithDecoder("C:/media/video.mp4");

// Ou depuis un flux :
// var stream = File.OpenRead("C:/media/video.mp4");
// var source = new StreamSourceBlockWithDecoder(stream);

var videoRenderer = new VideoRendererBlock(pipeline, VideoView1);
pipeline.Connect(source.VideoOutput, videoRenderer.Input);

var audioRenderer = new AudioRendererBlock();
pipeline.Connect(source.AudioOutput, audioRenderer.Input);

await pipeline.StartAsync();
```

Le bloc décode avec l'élément GStreamer `decodebin3`. Définissez `UseLegacyDecodeBin = true` avant de démarrer le pipeline pour utiliser l'ancien `decodebin`. `MediaPlayerCoreX` accepte le même réglage via `StreamSourceSettings.UseLegacyDecodeBin`. Avec `decodebin3`, le lecteur peut changer de piste audio et vidéo pendant la lecture (`Audio_Stream_Select`, `Video_Stream_Select`). Avec l'ancien `decodebin`, ces méthodes renvoient `false`.

#### Plateformes

Windows, macOS, Linux, iOS, Android.

### Bloc source de séquence d'images

Le `ImageSequenceSourceBlock` génère un flux vidéo à partir d'une séquence d'images fixes stockées dans un dossier. La fréquence d'images est configurable et le bloc prend en charge le mode en direct.

#### Informations sur le bloc

Nom : ImageSequenceSourceBlock.

| Direction du pin | Type de média | Nombre de pins |
| --- | :---: | :---: |
| Vidéo en sortie | Vidéo non compressée | 1 |

#### Paramètres

Le bloc prend une instance de `ImageSequenceSourceSettings` :

Constructeur : `ImageSequenceSourceSettings(string folderPath, string filePattern = null)`

| Propriété | Type | Par défaut | Description |
| --- | --- | :---: | --- |
| `FolderPath` | `string` | requis | Dossier contenant les fichiers d'images |
| `FilePattern` | `string` | détection automatique | Motif de nom de fichier (par ex. `image_%05d.jpg`) ; détecté automatiquement si `null` |
| `StartIndex` | `int` | détection automatique | Index de départ de la séquence d'images ; détecté automatiquement à partir des fichiers désignés par un `FilePattern` à un seul espace réservé numérique dans le nom de fichier, sinon à partir du nom du premier fichier du dossier |
| `FrameRate` | `VideoFrameRate` | `FPS_25` | Fréquence d'images en sortie |
| `IsLive` | `bool` | `false` | Traiter la source comme un flux en direct. Une image décodée trop tard peut être abandonnée, ce qui est probable avec de grandes images à une fréquence élevée |
| `NumBuffers` | `int` | `-1` | Nombre maximal d'images à produire (−1 = illimité) |

Formats d'image pris en charge : `.jpg`, `.jpeg`, `.png`, `.bmp`, `.gif`, `.tiff`, `.tif`.

Le format est détecté à partir du contenu de la première image, ou de son extension lorsque le contenu n'est pas reconnu. Toute la séquence est décodée avec ce format : toutes les images doivent donc le partager. L'événement `OnError` du pipeline se déclenche lorsqu'aucun format pris en charge ne peut être déterminé, lorsqu'aucune image de la séquence ne peut être décodée, lorsque moins d'images sont décodées que de fichiers lus parce qu'une image est tronquée, dans un autre format ou d'un type que le décodeur ne prend pas en charge, ou lorsque `FolderPath`, modifié après la construction, vaut `null` ou, sans `FilePattern`, ne contient aucune image. L'événement signalant les images perdues se déclenche à la fin de la séquence et ne les récupère pas. Un PNG tronqué, un JPEG coupé avant ses données d'image, un JPEG CMJN ou un fichier d'un autre format est ignoré : les images qui le suivent sont toujours lues, chacune une image plus tôt, si bien que la séquence se termine une image plus tôt pour chaque image ignorée. Un PNG endommagé à l'intérieur de données complètes, ou un JPEG endommagé dans son en-tête d'image ou avec un échantillonnage que le décodeur n'accepte pas, peut encore arrêter la séquence à cette image, avec une erreur « Internal data stream error ». Un fichier vide est ignoré sans erreur, et un JPEG ou un GIF coupé dans ses données d'image peut tout de même donner une image, ce qui ne déclenche pas non plus d'erreur.

Une séquence se termine au premier numéro sans fichier. Un `FilePattern` peut désigner des fichiers de n'importe quelle extension ; sans espace réservé `%`, il désigne un seul fichier, lu une seule fois. Transmettez le modèle au constructeur si le dossier ne contient aucune image avec une extension prise en charge. Lorsque `StartIndex` n'est pas défini, un `FilePattern` comportant un seul espace réservé `%d`, `%i` ou `%u` dans le nom de fichier commence au plus petit numéro qui possède un fichier, ou à 0 s'il ne désigne aucun fichier ; avec tout autre modèle, le numéro provient de la première image du dossier. Dans un `FilePattern`, écrivez un signe de pourcentage littéral sous la forme `%%`. La détection à partir du contenu comprend les espaces réservés `%d`, `%i` et `%u`, avec une largeur et un remplissage par des zéros facultatifs ; avec tout autre espace réservé, le format provient de l'extension.

#### Exemple de pipeline

```mermaid
graph LR;
    ImageSequenceSourceBlock-->VideoRendererBlock;
```

#### Exemple de code

```csharp
var pipeline = new MediaBlocksPipeline();

var settings = new ImageSequenceSourceSettings("C:/images/sequence/")
{
    FrameRate = VideoFrameRate.FPS_25
};

var imageSource = new ImageSequenceSourceBlock(settings);

var videoRenderer = new VideoRendererBlock(pipeline, VideoView1);
pipeline.Connect(imageSource.Output, videoRenderer.Input);

await pipeline.StartAsync();
```

#### Boucle et recherche

`MediaBlocksPipeline.Loop` rejoue la séquence. `Position_Set`, `StartPosition` et `StopPosition` passent à l'image de cette position, comptée depuis la première image de la séquence à la fréquence d'images configurée. `NumBuffers` compte les images depuis l'endroit où la lecture commence : le début, chaque passage de Loop et chaque recherche. Une recherche au-delà de la dernière image, ou vers une plage vide, ne lit aucune image et ne lève aucune erreur : sans `Loop` elle termine la lecture, avec `Loop` le passage suivant commence.

Avec `Loop` activé, gardez `StartPosition` (ou le début de `Position_SetRange`) dans la séquence et sur une image lisible : un passage qui commence au-delà de la dernière image, ou sur une image illisible, ne lit rien. Le pipeline termine alors la lecture avec `OnStop` après un `OnLoop` et journalise un avertissement.

#### Disponibilité

`ImageSequenceSourceBlock.IsAvailable(settings)` renvoie `true` si l'élément GStreamer de séquence d'images est disponible.

#### Plateformes

Windows, macOS, Linux, iOS, Android.

### Bloc source GIF animé

Le `AnimatedGIFSourceBlock` génère un flux vidéo à partir d'un fichier GIF animé. Il lit le GIF selon ses propres délais d'image, en flux en direct, et prend en charge le bouclage.

#### Informations sur le bloc

Nom : AnimatedGIFSourceBlock.

| Direction du pin | Type de média | Nombre de pins |
| --- | :---: | :---: |
| Vidéo en sortie | Vidéo non compressée | 1 |

#### Paramètres

Le bloc prend une instance de `ImageVideoSourceSettings` :

| Propriété | Type | Par défaut | Description |
| --- | --- | :---: | --- |
| `Filename` | `string` | requis | Chemin du fichier GIF animé |
| `IsLive` | `bool` | `false` | Non utilisé : la source GIF est toujours en direct |
| `NumBuffers` | `int` | `-1` | Non utilisé par ce bloc |
| `AnimationInfiniteLoop` | `bool` | `true` | Boucler indéfiniment l'animation |
| `FrameRate` | `VideoFrameRate` | `FPS_10` | Non utilisé : le GIF est lu selon ses propres délais d'image |

#### Exemple de pipeline

```mermaid
graph LR;
    AnimatedGIFSourceBlock-->VideoRendererBlock;
```

#### Exemple de code

```csharp
var pipeline = new MediaBlocksPipeline();

var settings = new ImageVideoSourceSettings("C:/media/animation.gif")
{
    AnimationInfiniteLoop = true
};

var gifSource = new AnimatedGIFSourceBlock(settings);

var videoRenderer = new VideoRendererBlock(pipeline, VideoView1);
pipeline.Connect(gifSource.Output, videoRenderer.Input);

await pipeline.StartAsync();
```

#### Disponibilité

`AnimatedGIFSourceBlock.IsAvailable()` renvoie `true` si l'élément GStreamer de GIF animé est disponible.

#### Plateformes

Windows, macOS, Linux, iOS, Android.

### Bloc source CDG

Le bloc source CDG est conçu pour lire les fichiers CD+G (Compact Disc + Graphics), couramment utilisés pour le karaoké. Il décode à la fois la piste audio et le flux graphique basse résolution.

#### Informations sur le bloc

Nom : CDGSourceBlock.

| Direction du pin | Type de média | Nombre de pins |
|---------------|:--------------------:|:----------:|
| Audio en sortie  | Audio non compressé | 1          |
| Vidéo en sortie  | Vidéo non compressée | 1          |

#### Exemple de pipeline

```mermaid
graph LR;
    CDGSourceBlock -- Audio --> AudioRendererBlock;
    CDGSourceBlock -- Vidéo --> VideoRendererBlock;
```

#### Exemple de code

```csharp
var pipeline = new MediaBlocksPipeline();

// Créer les paramètres de la source CDG
var cdgSettings = new CDGSourceSettings(
    "path/to/your/file.cdg",  // Chemin du fichier graphique CDG
    "path/to/your/file.mp3"   // Chemin du fichier audio correspondant (MP3, WAV, etc.)
);
// Si audioFilename est null ou vide, l'audio sera ignoré.

var cdgSource = new CDGSourceBlock(cdgSettings);

// Créer le moteur de rendu vidéo
var videoRenderer = new VideoRendererBlock(pipeline, VideoView1); // En supposant que VideoView1 est votre contrôle d'affichage
pipeline.Connect(cdgSource.VideoOutput, videoRenderer.Input);

// Créer le moteur de rendu audio (si l'audio doit être lu)
if (!string.IsNullOrEmpty(cdgSettings.AudioFilename) && cdgSource.AudioOutput != null)
{
    var audioRenderer = new AudioRendererBlock();
    pipeline.Connect(cdgSource.AudioOutput, audioRenderer.Input);
}

// Démarrer le pipeline
await pipeline.StartAsync();
```

#### Remarques

Nécessite à la fois un fichier `.cdg` pour les graphiques et un fichier audio séparé (par ex. MP3, WAV) pour la musique.

#### Plateformes

Windows, macOS, Linux, iOS, Android.

## Blocs de sources réseau

### Bloc source VNC

Le bloc source VNC permet de capturer la vidéo depuis un serveur VNC (Virtual Network Computing) ou RFB (Remote Framebuffer). C'est utile pour diffuser le bureau d'une machine distante.

#### Informations sur le bloc

Nom : `VNCSourceBlock`.

| Direction du pin | Type de média | Nombre de pins |
|---------------|:--------------------:|:----------:|
| Vidéo en sortie  | Vidéo non compressée | 1          |

#### Paramètres

Le `VNCSourceBlock` se configure via `VNCSourceSettings`. Propriétés clés :

- `Host` (string) : nom d'hôte ou adresse IP du serveur VNC.
- `Port` (int) : numéro de port du serveur VNC.
- `Password` (string) : mot de passe pour l'authentification au serveur VNC, si requis.
- `Uri` (string) : alternativement, une URI RFB complète (par ex. "rfb://host:port").
- `Width` (int) : largeur de sortie souhaitée. Le bloc peut se connecter à un serveur VNC qui fournit des dimensions spécifiques.
- `Height` (int) : hauteur de sortie souhaitée.
- `Shared` (bool) : indique si le bureau doit être partagé avec d'autres clients (par défaut `true`).
- `ViewOnly` (bool) : si `true`, aucune entrée (souris/clavier) n'est envoyée au serveur VNC (par défaut `false`).
- `Incremental` (bool) : indique si les mises à jour incrémentielles doivent être utilisées (par défaut `true`).
- `UseCopyrect` (bool) : indique si l'encodage copyrect doit être utilisé (par défaut `false`).
- `RFBVersion` (string) : version du protocole RFB (par défaut "3.3").
- `OffsetX` (int) : décalage X pour la capture d'écran.
- `OffsetY` (int) : décalage Y pour la capture d'écran.

#### Exemple de pipeline

```mermaid
graph LR;
    VNCSourceBlock-->VideoRendererBlock;
```

#### Exemple de code

```csharp
var pipeline = new MediaBlocksPipeline();

// Configurer les paramètres de la source VNC
var vncSettings = new VNCSourceSettings
{
    Host = "your-vnc-server-ip", // ou utilisez Uri
    Port = 5900, // Port VNC standard
    Password = "your-password", // si nécessaire
    // Width = 1920, // Facultatif : largeur souhaitée
    // Height = 1080, // Facultatif : hauteur souhaitée
};

var vncSource = new VNCSourceBlock(vncSettings);

// Créer le moteur de rendu vidéo
var videoRenderer = new VideoRendererBlock(pipeline, VideoView1); // En supposant que VideoView1 est votre contrôle d'affichage

// Connecter les blocs
pipeline.Connect(vncSource.Output, videoRenderer.Input);

// Démarrer le pipeline
await pipeline.StartAsync();
```

#### Plateformes

Windows, macOS, Linux (dépend de la disponibilité du plugin VNC GStreamer sous-jacent).

### Bloc source RTSP

La source RTSP prend en charge la connexion à des caméras IP et autres périphériques compatibles avec le protocole RTSP.

Codecs vidéo pris en charge : H264, HEVC, MJPEG.
Codecs audio pris en charge : AAC, MP3, PCM, G726, G711, et quelques autres si le redistribuable FFMPEG est installé.

#### Informations sur le bloc

Nom : RTSPSourceBlock.

| Direction du pin | Type de média | Nombre de pins |
| --- | :---: | :---: |
| Audio en sortie | dépend du décodeur | un ou plusieurs |
| Vidéo en sortie | dépend du décodeur | un ou plusieurs |
| Sous-titres en sortie | dépend du décodeur | un ou plusieurs |

#### Paramètres

Le `RTSPSourceBlock` se configure via `RTSPSourceSettings`. Propriétés clés :

- `Uri` : URL RTSP du flux.
- `Login` : nom d'utilisateur pour l'authentification RTSP, si requis.
- `Password` : mot de passe pour l'authentification RTSP, si requis.
- `AudioEnabled` : booléen indiquant s'il faut tenter de traiter le flux audio.
- `Latency` : spécifie la durée de mise en tampon du flux entrant (par défaut 500 ms). `LowLatencyMode` utilise 150 ms, ou la valeur explicite de `Latency` si vous la définissez à 150 ms ou moins.
- `AllowedProtocols` : définit les protocoles de transport utilisés pour recevoir le flux. C'est un enum de flags `RTSPSourceProtocol` avec les valeurs :
  - `UDP` : transport des données sur UDP.
  - `UDP_Multicast` : transport des données sur UDP multicast.
  - `TCP` (recommandé) : transport des données sur TCP.
  - `HTTP` : transport des données via un tunnel HTTP.
  - `EnableTLS` : chiffrement TCP et HTTP avec TLS (utilisez `rtsps://` ou `httpsps://` dans l'URI).
- `DoRTCP` : active RTCP (RTP Control Protocol) pour les statistiques et le contrôle du flux. La valeur par défaut est `true`. De nombreuses caméras utilisent les rapports de réception RTCP pour savoir qu'un client est toujours connecté et ferment la session sans eux : ne le désactivez que pour un ancien serveur incapable de gérer RTCP.
- `ForceCustomKeepAlive` : si `true`, désactive le keep-alive RTSP intégré et envoie GET_PARAMETER toutes les 30 secondes. La valeur par défaut est `false`. À utiliser si la caméra ferme la session avec le keep-alive par défaut.
- `RTPBlockSize` : spécifie la taille des blocs RTP.
- `UDPBufferSize` : taille du tampon pour le transport UDP.
- `CustomVideoDecoder` : permet de spécifier un nom d'élément décodeur vidéo GStreamer personnalisé si le décodeur par défaut ne convient pas.
- `UseGPUDecoder` : si défini à `true`, le SDK tentera d'utiliser un décodeur GPU accéléré matériellement si disponible.
- `CompatibilityMode` : si `true`, le SDK n'essaie pas de lire les informations de la caméra avant de tenter la lecture, ce qui peut être utile pour les flux problématiques.
- `EnableRAWVideoAudioEvents` : si `true`, active les événements pour les données brutes (non décodées) d'échantillons vidéo et audio.

Il est recommandé d'initialiser `RTSPSourceSettings` à l'aide de la méthode de fabrique statique `RTSPSourceSettings.CreateAsync(Uri uri, string login, string password, bool audioEnabled, bool readInfo = true)`. Cette méthode peut également gérer la découverte ONVIF si l'URI pointe vers un service de périphérique ONVIF. Définir `readInfo` à `false` active `CompatibilityMode`.

#### Exemple de pipeline

```mermaid
graph LR;
    RTSPSourceBlock-->VideoRendererBlock;
    RTSPSourceBlock-->AudioRendererBlock;
```

#### Exemple de code

```csharp
var pipeline = new MediaBlocksPipeline();

// Il est recommandé d'utiliser CreateAsync pour initialiser les paramètres
var rtspSettings = await RTSPSourceSettings.CreateAsync(
    new Uri("rtsp://login:pwd@192.168.1.64:554/Streaming/Channels/101?transportmode=unicast&profile=Profile_1"),
    "login", 
    "pwd",
    audioEnabled: true);

// Configurer éventuellement des paramètres supplémentaires
// rtspSettings.Latency = TimeSpan.FromMilliseconds(500);
// rtspSettings.AllowedProtocols = RTSPSourceProtocol.TCP; // Préférer TCP

var rtspSource = new RTSPSourceBlock(rtspSettings);

var videoRenderer = new VideoRendererBlock(pipeline, VideoView1);
pipeline.Connect(rtspSource.VideoOutput, videoRenderer.Input);

var audioRenderer = new AudioRendererBlock();
// AudioOutput vaut null si la source a été créée avec audioEnabled: false ou si les informations de la caméra n'indiquent pas d'audio ; en mode de compatibilité avec l'audio activé, il existe même si la caméra n'envoie pas d'audio.
if (rtspSource.AudioOutput != null)
{
    pipeline.Connect(rtspSource.AudioOutput, audioRenderer.Input);
}

await pipeline.StartAsync();
```

#### Exemples d'applications

- [Démo d'aperçu RTSP](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Blocks%20SDK/WPF/CSharp/RTSP%20Preview%20Demo)
- [Démo RTSP MultiViewSync](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Blocks%20SDK/WPF/CSharp/RTSP%20MultiViewSync%20Demo)

#### Plateformes

Windows, macOS, Linux, iOS, Android.

### Bloc source RTSP brut

Le `RTSPRAWSourceBlock` se connecte à un flux RTSP et fournit directement les données vidéo et audio **encodées** (non décodées). Contrairement à `RTSPSourceBlock`, aucun pipeline de décodage n'est créé, ce qui réduit la charge CPU. Utilisez ce bloc lorsque vous devez enregistrer, retransmettre ou traiter le flux binaire compressé brut.

#### Informations sur le bloc

Nom : RTSPRAWSourceBlock.

| Direction du pin | Type de média | Nombre de pins |
| --- | :---: | :---: |
| Vidéo en sortie | Vidéo encodée (par ex. H.264) | 1 |
| Audio en sortie | Audio encodé (par ex. AAC) | 1 |

#### Paramètres

Utilisez la méthode de fabrique `RTSPRAWSourceSettings.CreateAsync(uri, login, password, audioEnabled)` pour créer les paramètres. Propriétés clés :

| Propriété | Type | Par défaut | Description |
| --- | --- | :---: | --- |
| `Uri` | `Uri` | — | URL du flux RTSP |
| `AllowedProtocols` | `RTSPSourceProtocol` | Tous | Protocoles de transport (TCP, UDP, UDP_Multicast, HTTP) |
| `Latency` | `int` | `0` | Mise en tampon en millisecondes |
| `BufferMode` | `RTSPBufferMode` | `Synced` | Mode du tampon de gigue. `Synced` conserve la cadence d'images de la caméra dans un enregistrement sans réencodage en UDP ; `Auto` ou `Slave` suivent la dérive de l'horloge de la caméra, mais avec une petite `Latency` les intervalles entre images de l'enregistrement varient. `Synced` ne suit pas la dérive entre l'horloge média de la caméra et celle de cette machine : pour des sessions en direct de plusieurs heures, ou pour un mixage avec l'audio d'un autre appareil, utilisez `Auto` avec une `Latency` qui couvre la gigue du réseau (500 ms ou plus) |
| `Login` | `string` | — | Nom d'utilisateur pour l'authentification |
| `Password` | `string` | — | Mot de passe pour l'authentification |
| `AudioEnabled` | `bool` | `true` | Activer le pad de sortie audio |
| `WaitForKeyframe` | `bool` | `true` | Attendre une image IDR avant de transmettre la vidéo |
| `SyncAudioWithKeyframe` | `bool` | `true` | Synchroniser la livraison audio sur la première image clé |
| `DoRTCP` | `bool` | — | Activer le protocole de contrôle RTCP |
| `ForceCustomKeepAlive` | `bool` | `false` | Envoyer GET_PARAMETER toutes les 30 s à la place du keep-alive par défaut |
| `UDPBufferSize` | `int` | — | Taille du tampon de réception UDP |

#### Exemple de pipeline

```mermaid
graph LR;
    RTSPRAWSourceBlock-->MP4SinkBlock;
```

#### Exemple de code

```csharp
var pipeline = new MediaBlocksPipeline();

var settings = await RTSPRAWSourceSettings.CreateAsync(
    new Uri("rtsp://192.168.1.64:554/stream"),
    login: "admin",
    password: "password",
    audioEnabled: true);

var rtspRawSource = new RTSPRAWSourceBlock(settings);

// VideoOutput transporte la vidéo encodée (par ex. H.264)
// AudioOutput transporte l'audio encodé (par ex. AAC)
var mp4Sink = new MP4SinkBlock(new MP4SinkSettings("output.mp4"));
pipeline.Connect(rtspRawSource.VideoOutput, mp4Sink.CreateNewInput(MediaBlockPadMediaType.Video));
pipeline.Connect(rtspRawSource.AudioOutput, mp4Sink.CreateNewInput(MediaBlockPadMediaType.Audio));

await pipeline.StartAsync();
```

#### Disponibilité

`RTSPRAWSourceBlock.IsAvailable()` renvoie `true` si les éléments GStreamer RTSP requis sont disponibles.

#### Plateformes

Windows, macOS, Linux.

### Bloc source RTMP

Le bloc source RTMP se connecte à des flux RTMP publiés par des serveurs multimédias (Nginx-RTMP, Wowza, OBS, FFmpeg, etc.). Il fournit des pads vidéo et audio compressés à utiliser avec des blocs de décodage ou d'enregistrement.

Codecs vidéo pris en charge : H.264, H.265, VP8.
Codecs audio pris en charge : AAC, MP3.

#### Informations sur le bloc

Nom : RTMPSourceBlock.

| Direction du pin | Type de média | Nombre de pins |
| --- | :---: | :---: |
| Vidéo en sortie | Vidéo compressée | 1 |
| Audio en sortie | Audio compressé | 1 |

#### Paramètres

Le `RTMPSourceBlock` se configure via `RTMPSourceSettings`. Utilisez la méthode de fabrique statique pour initialiser les paramètres avec les informations de flux lues depuis le serveur :

```csharp
var rtmpSettings = await RTMPSourceSettings.CreateAsync(
    new Uri("rtmp://example.com/live/stream"),
    audioEnabled: true);
```

Définissez `readInfo: false` (qui active `CompatibilityMode`) pour les flux dont la pré-lecture échoue :

```csharp
var rtmpSettings = await RTMPSourceSettings.CreateAsync(
    new Uri("rtmp://example.com/live/stream"),
    audioEnabled: true,
    readInfo: false);
```

Propriétés clés :

- `Uri` : URI du flux RTMP.
- `AudioEnabled` : indique s'il faut créer un pad de sortie audio (par défaut `true`).
- `CompatibilityMode` : ignore la lecture des informations de flux ; utile pour les flux problématiques.
- `UseGPUDecoder` : tente le décodage accéléré matériellement.
- `ExtraConnectArgs` : paramètres de requête supplémentaires pour la connexion RTMP.

#### Exemple de pipeline

```mermaid
graph LR;
    RTMPSourceBlock-->H264ParseBlock-->H264DecoderBlock-->VideoRendererBlock;
    RTMPSourceBlock-->UniversalDecoderBlock-->AudioRendererBlock;
```

#### Exemple de code

```csharp
var pipeline = new MediaBlocksPipeline();

var rtmpSettings = await RTMPSourceSettings.CreateAsync(
    new Uri("rtmp://example.com/live/stream"),
    audioEnabled: true);

var rtmpSource = new RTMPSourceBlock(rtmpSettings);

// Les deux sorties RTMP transportent des flux compressés : chacune a donc besoin d'un analyseur/décodeur avant un moteur de rendu.
var h264Parser = new H264ParseBlock();
pipeline.Connect(rtmpSource.VideoOutput, h264Parser.Input);

var h264Decoder = new H264DecoderBlock();
pipeline.Connect(h264Parser.Output, h264Decoder.Input);

var videoRenderer = new VideoRendererBlock(pipeline, VideoView1);
pipeline.Connect(h264Decoder.Output, videoRenderer.Input);

var audioDecoder = new UniversalDecoderBlock(MediaBlockPadMediaType.Audio);
pipeline.Connect(rtmpSource.AudioOutput, audioDecoder.Input);

var audioRenderer = new AudioRendererBlock();
pipeline.Connect(audioDecoder.Output, audioRenderer.Input);

await pipeline.StartAsync();
```

#### Exemples d'applications

- [RTMP Source Demo](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Blocks%20SDK/WPF/CSharp/RTMP%20Source%20Demo)

#### Plateformes

Windows, macOS, Linux.

### Bloc source HTTP

Le bloc source HTTP permet de récupérer des données via les protocoles HTTP/HTTPS.
Il peut être utilisé pour lire des données depuis des caméras IP MJPEG, des fichiers MP4 réseau ou d'autres sources.

#### Informations sur le bloc

Nom : HTTPSourceBlock.

| Direction du pin |  Type de média  | Nombre de pins  |
|---------------|:------------:|:-----------:|
| Sortie        |     Données     |      1      |

#### Paramètres

`LocationTrusted` : lorsqu'une redirection HTTP mène vers un autre schéma, hôte ou port, la source supprime normalement les cookies (`Cookies`), les en-têtes personnalisés (`ExtraHeaders`) et les identifiants d'authentification (`UserID`, `UserPassword`) avant de la suivre. Définissez `LocationTrusted` sur `true` pour les conserver, par exemple lorsqu'une URL de média redirige vers un CDN ou une passerelle d'authentification que vous contrôlez. N'activez cette option que pour des destinations de redirection de confiance.

```csharp
var settings = new HTTPSourceSettings(new Uri("https://example.com/stream"))
{
    LocationTrusted = true,
    UserID = "username",
    UserPassword = "password"
};
```

La valeur par défaut est `false`. L'option nécessite GStreamer 1.28.7 ou une version ultérieure ; sur un environnement d'exécution plus ancien, la valeur par défaut (valeurs supprimées) est utilisée et un avertissement est enregistré.

#### Exemple de pipeline

Le pipeline d'exemple lit les données depuis une caméra MJPEG et les affiche via VideoView.

```mermaid
graph LR;
    HTTPSourceBlock-->JPEGDecoderBlock;
    JPEGDecoderBlock-->VideoRendererBlock;
```

#### Exemple de code

```csharp
var pipeline = new MediaBlocksPipeline();

var settings = new HTTPSourceSettings(new Uri("http://mjpegcamera:8080"))
{
    UserID = "username",
    UserPassword = "password"
};

var source = new HTTPSourceBlock(settings);
var videoRenderer = new VideoRendererBlock(pipeline, VideoView1);
var jpegDecoder = new JPEGDecoderBlock();

pipeline.Connect(source.Output, jpegDecoder.Input);
pipeline.Connect(jpegDecoder.Output, videoRenderer.Input);

await pipeline.StartAsync();
```

#### Plateformes

Windows, macOS, Linux.

### Bloc source HTTP avec décodage

`HTTPSourceBlockWithDecoder` combine la source HTTP avec le démultiplexage et le décodage automatiques : un fichier multimédia complet ou un flux en direct (MP4, MKV, MPEG-TS, HLS, etc.) est lu sans que vous ajoutiez vous-même le démultiplexeur et les décodeurs. Pour un flux de trames MJPEG brut, utilisez `HTTPSourceBlock` avec `JPEGDecoderBlock`. Les options HTTP — en-têtes personnalisés, cookies, identifiants, proxy, user agent et délais d'attente — se configurent avec `HTTPSourceSettings`, exactement comme pour `HTTPSourceBlock`. Passez `renderSubtitle: true` au constructeur pour obtenir aussi une sortie de sous-titres.

#### Informations sur le bloc

Nom : HTTPSourceBlockWithDecoder.

| Direction du pin | Type de média      | Nombre de pins |
|---------------|:------------------:|:----------:|
| Sortie vidéo  | Vidéo non compressée | 1          |
| Sortie audio  | Audio non compressé | 1          |

#### Exemple de pipeline

```mermaid
graph LR;
    HTTPSourceBlockWithDecoder-->VideoRendererBlock;
    HTTPSourceBlockWithDecoder-->AudioRendererBlock;
```

#### Exemple de code

```csharp
var pipeline = new MediaBlocksPipeline();

var settings = new HTTPSourceSettings(new Uri("https://example.com/movie.mp4"), isLive: false)
{
    UserID = "username",
    UserPassword = "password"
};

var source = new HTTPSourceBlockWithDecoder(settings);
var videoRenderer = new VideoRendererBlock(pipeline, VideoView1);
var audioRenderer = new AudioRendererBlock();

pipeline.Connect(source.VideoOutput, videoRenderer.Input);
pipeline.Connect(source.AudioOutput, audioRenderer.Input);

await pipeline.StartAsync();
```

#### Plateformes

Windows, macOS, Linux.

### Bloc source HTTP MJPEG

Le bloc source HTTP MJPEG est conçu spécifiquement pour se connecter aux flux vidéo MJPEG (Motion JPEG) sur HTTP/HTTPS et les décoder. C'est un cas courant pour de nombreuses caméras IP.

#### Informations sur le bloc

Nom : HTTPMJPEGSourceBlock.

| Direction du pin | Type de média | Nombre de pins |
|---------------|:--------------------:|:----------:|
| Vidéo en sortie  | Vidéo non compressée | 1          |

#### Exemple de pipeline

```mermaid
graph LR;
    HTTPMJPEGSourceBlock-->VideoRendererBlock;
```

#### Exemple de code

```csharp
var pipeline = new MediaBlocksPipeline();

// Créer les paramètres pour la source HTTP MJPEG
var mjpegSettings = await HTTPMJPEGSourceSettings.CreateAsync(
    new Uri("http://your-mjpeg-camera-url/stream"), // Remplacez par l'URL du flux MJPEG de votre caméra
    "username", // Facultatif : nom d'utilisateur pour l'authentification de la caméra
    "password"  // Facultatif : mot de passe pour l'authentification de la caméra
);

if (mjpegSettings == null)
{
    Console.WriteLine("Échec de l'initialisation des paramètres HTTP MJPEG.");
    return;
}

mjpegSettings.CustomVideoFrameRate = new VideoFrameRate(25); // Facultatif : à définir si la caméra ne renvoie pas la fréquence d'images
mjpegSettings.Latency = TimeSpan.FromMilliseconds(200); // Facultatif : ajuster la latence

var httpMjpegSource = new HTTPMJPEGSourceBlock(mjpegSettings);

// Créer le moteur de rendu vidéo
var videoRenderer = new VideoRendererBlock(pipeline, VideoView1); // En supposant que VideoView1 est votre contrôle d'affichage

// Connecter les blocs
pipeline.Connect(httpMjpegSource.Output, videoRenderer.Input);

// Démarrer le pipeline
await pipeline.StartAsync();
```

#### Exemples d'applications

- Similaire à la démo source HTTP MJPEG mentionnée sous le bloc source HTTP générique.

#### Plateformes

Windows, macOS, Linux.

### Bloc source NDI

Le bloc source NDI prend en charge la connexion aux sources logicielles NDI et aux périphériques compatibles avec le protocole NDI.

#### Informations sur le bloc

Nom : NDISourceBlock.

| Direction du pin | Type de média | Nombre de pins |
|-----------------|:--------------------:|:-----------:|
| Audio en sortie |     Non compressé     |      1, uniquement lorsque l'émetteur possède une piste audio      |
| Vidéo en sortie |     Non compressée    |      1, uniquement lorsque l'émetteur possède une piste vidéo      |

#### Exemple de pipeline

```mermaid
graph LR;
    NDISourceBlock-->VideoRendererBlock;
    NDISourceBlock-->AudioRendererBlock;
```

#### Exemple de code

```csharp
var pipeline = new MediaBlocksPipeline();

// obtenir les infos de la source NDI en énumérant les sources
var ndiSources = await DeviceEnumerator.Shared.NDISourcesAsync();
var ndiSourceInfo = ndiSources[0];

// CreateAsync prend (ContextX context, NDISourceInfo info) et doit être awaitée.
var ndiSettings = await NDISourceSettings.CreateAsync(pipeline.GetContext(), ndiSourceInfo);

var ndiSource = new NDISourceBlock(ndiSettings);

// connecter la vidéo seulement si l'émetteur a un flux vidéo
if (ndiSettings.GetInfo().VideoStreams.Count > 0)
{
    var videoRenderer = new VideoRendererBlock(pipeline, VideoView1);
    pipeline.Connect(ndiSource.VideoOutput, videoRenderer.Input);
}

// connecter l'audio seulement si l'émetteur a un flux audio
if (ndiSettings.GetInfo().AudioStreams.Count > 0)
{
    var audioRenderer = new AudioRendererBlock();
    pipeline.Connect(ndiSource.AudioOutput, audioRenderer.Input);
}

await pipeline.StartAsync();
```

Un émetteur sans audio (ou sans vidéo) n'obtient pas de pad pour cette sortie : vérifiez donc
`GetInfo()` avant de la connecter. Un flux qui démarre après la fin de l'analyse n'est pas détecté : pour
lui laisser plus de temps, définissez `ReadInfoTimeoutMs` (Windows, Android) ou `ProbeTimeoutMs` (macOS,
Linux) sur des paramètres créés avec le constructeur sans paramètre avant d'appeler `ReadInfoAsync` -
`CreateAsync` analyse avec les valeurs par défaut.

Sous Windows et Android, lorsque l'adresse de l'émetteur est connue et qu'un flux arrive sans l'autre,
l'analyse se reconnecte à l'émetteur au bout de deux secondes, jusqu'à trois fois ; un émetteur qui
n'accepte que quelques récepteurs voit ces connexions. Lorsque seul le nom est renseigné, le SDK recherche
l'adresse par ce nom.

#### Exemples d'applications

- [Démo source NDI](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Blocks%20SDK/WPF/CSharp/NDI%20Source%20Demo)

#### Plateformes

Windows (x86, x64), macOS, Linux, Android. Non disponible dans un processus Windows ARM64 natif (`IsAvailable()` renvoie `false`) ; une build x64 exécute NDI sous Windows on Arm en émulation.

### Bloc source NDI X

Le `NDISourceXBlock` reçoit la vidéo et l'audio d'une source réseau NDI directement via le SDK NDI, et non via l'élément GStreamer `ndisrc` qu'utilise `NDISourceBlock`. Il accepte les mêmes `NDISourceSettings`. Préférez `NDISourceBlock`, qui est la voie multiplateforme ; ce bloc est réservé à Windows et existe pour ceux qui veulent le récepteur propre au SDK NDI.

#### Informations sur le bloc

Nom : NDISourceXBlock.

| Direction du pin | Type de média | Nombre de pins |
| --- | :---: | :---: |
| Vidéo en sortie | Vidéo non compressée | 1 |
| Audio en sortie | Audio non compressé | 1, uniquement lorsque l'émetteur possède une piste audio |

#### Paramètres

Le bloc accepte `NDISourceSettings`. Utilisez la fabrique asynchrone statique pour le créer :

```csharp
var ndiSettings = await NDISourceSettings.CreateAsync(context, ndiSourceInfo);
```

Propriétés clés de `NDISourceSettings` :

| Propriété | Type | Par défaut | Description |
| --- | --- | :---: | --- |
| `SourceName` | `string` | `""` | Nom de la source NDI |
| `URL` | `string` | `""` | URL de la source |
| `ReceiverName` | `string` | `"VF NDI Receiver"` | Nom de l'application réceptrice |
| `Bandwidth` | `int` | `100` | −10 métadonnées uniquement, 10 audio uniquement, 100 qualité maximale |
| `ColorFormat` | `NDIRecvColorFormat` | `UyvyBgra` | Format de pixel pour la vidéo reçue |
| `ProbeTimeoutMs` | `int` | `10000` | Durée d'attente de la première trame vidéo lors de la construction |
| `ReadInfoTimeoutMs` | `int` | `10000` | Durée d'attente de la vidéo et de l'audio lors de l'analyse de l'émetteur ; à définir avant l'analyse des paramètres |

`Timeout`, `ConnectTimeout`, `TimestampMode`, `MaxQueueLength` et `DoTimestamp` appartiennent à
l'élément `ndisrc` et sont ignorés ici, tout comme `FallbackSwitch` : l'activer inscrit un
avertissement et la lecture continue sans bascule.

`CreateAsync` analyse l'émetteur avec la valeur par défaut de `ReadInfoTimeoutMs`, et le résultat de
l'analyse est conservé pendant toute la durée de vie des paramètres. Pour un émetteur dont la vidéo ou
l'audio démarre tardivement, définissez le délai avant l'analyse :

```csharp
var ndiSettings = new NDISourceSettings
{
    SourceName = ndiSourceInfo.Name,
    URL = ndiSourceInfo.URL,
    ReadInfoTimeoutMs = 15000,
};

if (await ndiSettings.ReadInfoAsync(context) == null)
{
    // l'émetteur est injoignable ou n'a aucun flux
    return;
}
```

#### Exemple de pipeline

```mermaid
graph LR;
    NDISourceXBlock -- Vidéo --> VideoRendererBlock;
    NDISourceXBlock -- Audio --> AudioRendererBlock;
```

#### Exemple de code

```csharp
var pipeline = new MediaBlocksPipeline();

var ndiSources = await DeviceEnumerator.Shared.NDISourcesAsync();
var ndiSourceInfo = ndiSources[0];

// CreateAsync prend (ContextX context, NDISourceInfo info).
var ndiSettings = await NDISourceSettings.CreateAsync(pipeline.GetContext(), ndiSourceInfo);

var ndiSource = new NDISourceXBlock(ndiSettings);

var videoRenderer = new VideoRendererBlock(pipeline, VideoView1);
pipeline.Connect(ndiSource.VideoOutput, videoRenderer.Input);

// seulement si l'émetteur a un flux audio
if (ndiSettings.GetInfo().AudioStreams.Count > 0)
{
    var audioRenderer = new AudioRendererBlock();
    pipeline.Connect(ndiSource.AudioOutput, audioRenderer.Input);
}

await pipeline.StartAsync();
```

#### Plateformes

Windows (x86, x64). Non disponible dans un processus Windows ARM64 natif (`IsAvailable()` renvoie `false`) ; une build x64 exécute NDI sous Windows on Arm en émulation.

### Bloc source GenICam

La source GenICam prend en charge la connexion aux caméras GigE et USB3 Vision compatibles avec le protocole GenICam.

#### Informations sur le bloc

Nom : GenICamSourceBlock.

| Direction du pin | Type de média | Nombre de pins |
| --- | :---: | :---: |
| Vidéo en sortie | divers | un ou plusieurs |

#### Exemple de pipeline

```mermaid
graph LR;
    GenICamSourceBlock-->VideoRendererBlock;
```

#### Exemple de code

```csharp
var pipeline = new MediaBlocksPipeline();

var sourceSettings = new GenICamSourceSettings(cbCamera.Text, new VisioForge.Core.Types.Rect(0, 0, 512, 512), 15, GenICamPixelFormat.Mono8); 
var source = new GenICamSourceBlock(sourceSettings);

var videoRenderer = new VideoRendererBlock(pipeline, VideoView1);
pipeline.Connect(source.Output, videoRenderer.Input);

await pipeline.StartAsync();
```

#### Exemples d'applications

- [Démo source GenICam](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Blocks%20SDK/WPF/CSharp/GenICam%20Source%20Demo)

En savoir plus sur la [source GenICam](../../videocapture/video-sources/usb3v-gige-genicam/index.md).

#### Plateformes

Windows, macOS, Linux

### Bloc source SRT (avec décodage)

Le protocole `Secure Reliable Transport (SRT)` est un protocole de streaming vidéo open source conçu pour une livraison sécurisée et à faible latence sur des réseaux imprévisibles, comme l'Internet public. Développé par Haivision, SRT optimise les performances de streaming en s'adaptant dynamiquement aux variations de bande passante et en minimisant les effets de la perte de paquets. Il intègre le chiffrement AES pour une transmission sécurisée du contenu. Principalement utilisé en radiodiffusion et en streaming en ligne, SRT est essentiel pour livrer des flux vidéo de haute qualité dans des applications temps réel, améliorant l'expérience des spectateurs même dans des conditions réseau difficiles. Il prend en charge le streaming point à point et multicast, ce qui le rend polyvalent pour des configurations variées.

Le bloc source SRT fournit des flux vidéo et audio décodés depuis une source SRT.

#### Informations sur le bloc

Nom : SRTSourceBlock.

| Direction du pin | Type de média | Nombre de pins |
| --- | :---: | :---: |
| Vidéo en sortie | Non compressée | 0+ |
| Audio en sortie | Non compressé | 0+ |

#### Paramètres

Le `SRTSourceBlock` se configure via `SRTSourceSettings`. Cette classe offre des options complètes pour les connexions SRT :

- `Uri` (string) : URI SRT (par ex. "srt://127.0.0.1:8888" ou "srt://example.com:9000?mode=listener"). Par défaut "srt://127.0.0.1:8888".
- `Mode` (enum `SRTConnectionMode`) : spécifie le mode de connexion SRT. Par défaut `Caller`. Voir les détails de l'enum `SRTConnectionMode` ci-dessous.
- `Passphrase` (string) : mot de passe pour une transmission chiffrée.
- `PbKeyLen` (enum `SRTKeyLength`) : longueur de la clé cryptographique pour le chiffrement AES. Par défaut `NoKey`. Voir les détails de l'enum `SRTKeyLength` ci-dessous.
- `Latency` (`TimeSpan`) : latence de transmission maximale acceptée (côté récepteur pour caller/listener, ou pour les deux en mode rendezvous). Par défaut 125 millisecondes.
- `StreamId` (string) : identifiant de flux pour le contrôle d'accès SRT.
- `LocalAddress` (string) : adresse locale à laquelle se lier en mode `Listener` ou `Rendezvous`. Par défaut `null` (toutes).
- `LocalPort` (uint) : port local auquel se lier en mode `Listener` ou `Rendezvous`. Par défaut 7001.
- `Authentication` (bool) : indique si la connexion doit être authentifiée. Par défaut `true`.
- `AutoReconnect` (bool) : indique si la source doit tenter une reconnexion en cas d'échec. Par défaut `true`.
- `KeepListening` (bool) : si `false` (par défaut), l'élément signale la fin de flux lorsque le client distant se déconnecte (en mode listener). Si `true`, il continue d'attendre une reconnexion.
- `PollTimeout` (`TimeSpan`) : délai de scrutation utilisé lorsqu'un polling SRT est démarré. Par défaut 1000 millisecondes.
- `WaitForConnection` (bool) : si `true` (par défaut), bloque le flux jusqu'à ce qu'un client se connecte (en mode listener).

Les `SRTSourceSettings` peuvent être initialisés via `await SRTSourceSettings.CreateAsync(Uri uri, bool ignoreMediaInfoReader = false)`. Définir `ignoreMediaInfoReader` à `true` peut s'avérer utile si la lecture des informations média échoue pour un flux en direct. Pour un flux chiffré, utilisez `SRTSourceSettings.CreateAsync(Uri uri, string passphrase, SRTKeyLength keyLength, bool ignoreMediaInfoReader = false)` : les informations média sont lues avec la phrase secrète, qui peut contenir n'importe quel caractère.

##### Enum `SRTConnectionMode`

Définit le mode opérationnel d'une connexion SRT :

- `None` (0) : aucun mode de connexion spécifié (à ne pas utiliser directement en général).
- `Caller` (1) : la source initie la connexion vers un listener.
- `Listener` (2) : la source attend une connexion entrante depuis un caller.
- `Rendezvous` (3) : les deux extrémités initient simultanément la connexion l'une vers l'autre, utile pour traverser des pare-feu.

##### Enum `SRTKeyLength`

Définit la longueur de clé pour le chiffrement AES de SRT :

- `NoKey` (0) / `Length0` (0) : aucun chiffrement utilisé.
- `Length16` (16) : clé de chiffrement AES 16 octets (128 bits).
- `Length24` (24) : clé de chiffrement AES 24 octets (192 bits).
- `Length32` (32) : clé de chiffrement AES 32 octets (256 bits).

#### Exemple de pipeline

```mermaid
graph LR;
    SRTSourceBlock-->VideoRendererBlock;
    SRTSourceBlock-->AudioRendererBlock;
```

#### Exemple de code

```csharp
var pipeline = new MediaBlocksPipeline();

// SRTSourceSettings n'a qu'un constructeur privé ; utilisez la fabrique asynchrone.
var srtSettings = await SRTSourceSettings.CreateAsync(new Uri(edURL.Text));
var source = new SRTSourceBlock(srtSettings);
var videoRenderer = new VideoRendererBlock(pipeline, VideoView1);
var audioRenderer = new AudioRendererBlock();

pipeline.Connect(source.VideoOutput, videoRenderer.Input);
pipeline.Connect(source.AudioOutput, audioRenderer.Input);

await pipeline.StartAsync();
```

Le bloc décode avec l'élément GStreamer `decodebin3`. Définissez `SRTSourceSettings.UseLegacyDecodeBin = true` avant de démarrer le pipeline pour utiliser l'ancien `decodebin`. `VideoCaptureCoreX` construit ce bloc pour SRT, le réglage s'y applique donc aussi, sauf lorsque `FallbackSwitch` est activé, car une autre source est alors utilisée. L'ancien élément n'affiche aucune vidéo sur un flux dont la PMT déclare un flux qui ne transporte jamais de données.

#### Exemples d'applications

- [Démo source SRT](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Blocks%20SDK/WPF/CSharp/SRT%20Source%20Demo)

#### Plateformes

Windows, macOS, Linux, iOS, Android.

### Bloc source SRT brut

Le protocole `Secure Reliable Transport (SRT)` est un protocole de streaming qui optimise la livraison des données vidéo sur des réseaux imprévisibles, comme Internet. Open source et conçu pour gérer le streaming vidéo et audio haute performance, SRT offre la sécurité par le chiffrement de bout en bout, la fiabilité par la récupération des paquets perdus, et une faible latence adaptée aux diffusions en direct. Il s'adapte aux conditions réseau variables en gérant dynamiquement la bande passante, garantissant des flux de haute qualité même dans des conditions sous-optimales. Largement utilisé dans les applications de diffusion et de streaming, SRT prend en charge l'interopérabilité et est idéal pour la production distante et la distribution de contenu.

La source SRT prend en charge la connexion aux sources SRT et fournit un flux de données. Vous pouvez connecter ce bloc à `DecodeBinBlock` pour décoder le flux.

#### Informations sur le bloc

Nom : SRTRAWSourceBlock.

| Direction du pin | Type de média | Nombre de pins |
| --- | :---: | :---: |
| Données en sortie | Quelconque | un |

#### Paramètres

Le `SRTRAWSourceBlock` se configure via `SRTSourceSettings`. Consultez la description détaillée de `SRTSourceSettings` et de ses enums associés (`SRTConnectionMode`, `SRTKeyLength`) dans la section « Bloc source SRT (avec décodage) » pour toutes les propriétés disponibles et leurs explications.

#### Exemple de pipeline

```mermaid
graph LR;
    SRTRAWSourceBlock-->DecodeBinBlock;
    DecodeBinBlock-->VideoRendererBlock;
    DecodeBinBlock-->AudioRendererBlock;
```

#### Exemple de code

```csharp
var pipeline = new MediaBlocksPipeline();

// SRTSourceSettings n'a qu'un constructeur privé ; utilisez la fabrique asynchrone.
var srtSettings = await SRTSourceSettings.CreateAsync(new Uri(edURL.Text));
var source = new SRTRAWSourceBlock(srtSettings);
var decodeBin = new DecodeBinBlock();
var videoRenderer = new VideoRendererBlock(pipeline, VideoView1);
var audioRenderer = new AudioRendererBlock();

pipeline.Connect(source.Output, decodeBin.Input);
pipeline.Connect(decodeBin.VideoOutput, videoRenderer.Input);
pipeline.Connect(decodeBin.AudioOutput, audioRenderer.Input);

await pipeline.StartAsync();
```

#### Plateformes

Windows, macOS, Linux, iOS, Android.

### Bloc source WHEP

Le `WHEPSourceBlock` lit un flux qu'un serveur WebRTC publie via WHEP (WebRTC-HTTP Egress Protocol) — MediaMTX, Janus, Cloudflare Stream et d'autres points de terminaison WHEP. Utilisez-le lorsque vous avez besoin d'une latence inférieure à la seconde depuis un serveur WebRTC, par exemple pour surveiller un flux publié par un navigateur ou par le `WHIPSinkBlock`. Pour les serveurs RTSP, SRT ou RTMP, utilisez leurs propres blocs de sources.

Le bloc fournit la vidéo et l'audio décodés. Leurs formats sont ceux obtenus en décodant les flux du serveur (la taille d'image, le format de pixel, la fréquence d'échantillonnage et le nombre de canaux viennent du flux, pas du bloc).

#### Informations sur le bloc

Nom : WHEPSourceBlock.

| Direction du pin | Type de média | Nombre de pins |
| --- | :---: | :---: |
| Vidéo en sortie | Non compressé | 0 ou 1 |
| Audio en sortie | Non compressé | 0 ou 1 |

#### Paramètres

Le `WHEPSourceBlock` se configure via `WHEPSourceSettings` :

- `Location` (string) : l'URL du point de terminaison WHEP, par exemple `http://server:8889/stream/whep` sur MediaMTX.
- `AuthToken` (string) : un jeton envoyé comme `Authorization: Bearer` avec la requête WHEP.
- `StunServer` (string) : un serveur STUN, `stun://host:port`. S'il n'est pas défini, aucun serveur STUN n'est utilisé.
- `TurnServer` (string) : un serveur TURN, `turn(s)://username:password@host:port`.
- `UseLinkHeaders` (bool) : utiliser les serveurs ICE que le serveur WHEP annonce dans ses en-têtes `Link`. Par défaut `true`.
- `Timeout` (`TimeSpan`) : le délai d'attente des requêtes HTTP WHEP, arrondi à la seconde supérieure et plafonné à une heure ; `TimeSpan.Zero`, une valeur négative ou `Timeout.InfiniteTimeSpan` donnent ce maximum d'une heure, si bien qu'un arrêt n'attend jamais indéfiniment un serveur qui ne répond plus. Par défaut 15 secondes.
- `VideoEnabled` (bool) : créer le pin `VideoOutput`. Par défaut `true`.
- `AudioEnabled` (bool) : créer le pin `AudioOutput`. Par défaut `true`. Au moins l'une des deux doit être activée : sinon, le constructeur de `WHEPSourceBlock` lève `ArgumentException`.

Une session WebRTC n'est décrite qu'au moment où le serveur répond ; les sorties sont donc déclarées par `VideoEnabled` et `AudioEnabled`. Un flux envoyé par le serveur sans sortie correspondante est ignoré. Désactivez la sortie dont le serveur n'envoie pas le flux : `AudioEnabled = false` pour un flux uniquement vidéo, `VideoEnabled = false` pour un flux uniquement audio. Une sortie désactivée n'est pas demandée au serveur. Une sortie laissée active demande un flux que le serveur n'a pas : MediaMTX refuse alors la session et `OnError` signale `codecs not supported by client`, et un serveur qui l'accepte laisse la sortie vide, si bien qu'un multiplexeur en aval l'attendrait.

Un échec de connexion, par exemple `404` pour un chemin sur lequel rien n'est publié, est signalé par l'événement `OnError` du pipeline. Exception : un `TurnServer` dont le nom d'hôte ne se résout pas fait attendre la connexion sans erreur ; vérifiez donc d'abord l'adresse TURN si aucune image ni aucune erreur n'arrive.

#### Exemple de pipeline

```mermaid
graph LR;
    WHEPSourceBlock-->VideoRendererBlock;
    WHEPSourceBlock-->AudioRendererBlock;
```

#### Exemple de code

```csharp
var pipeline = new MediaBlocksPipeline();

var source = new WHEPSourceBlock(new WHEPSourceSettings
{
    Location = "http://192.168.1.10:8889/mystream/whep"
});

var videoRenderer = new VideoRendererBlock(pipeline, VideoView1);
var audioRenderer = new AudioRendererBlock();

pipeline.Connect(source.VideoOutput, videoRenderer.Input);
pipeline.Connect(source.AudioOutput, audioRenderer.Input);

await pipeline.StartAsync();
```

Appelez `WHEPSourceBlock.IsAvailable()` avant de construire le pipeline : la méthode indique si le plugin GStreamer `rswebrtc` (`whepclientsrc`, issu de gst-plugins-rs) est présent. Sous Windows et macOS, il est fourni par les packages `VisioForge.CrossPlatform.Core.Windows.Adds.x64` et `VisioForge.CrossPlatform.Core.macOS.Adds`. Sous Linux, il est fourni par le package `VisioForge.CrossPlatform.Core.Linux.Adds.x64` / `.arm64`, et nécessite GStreamer 1.22 ou ultérieur (Debian 12, Ubuntu 24.04+) avec les paquets `gstreamer1.0-plugins-bad` et `gstreamer1.0-nice` de la distribution installés ; sans eux, `IsAvailable()` renvoie `false`. Sous iOS, il est fourni par `VisioForge.CrossPlatform.Core.iOS` 2026.11.23 ou ultérieure.

#### Lecture à faible latence

Le WHEP Player Demo (WPF) du [dépôt d'exemples](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Blocks%20SDK/WPF/CSharp/WHEP%20Player%20Demo) est un lecteur minimal construit ainsi : saisissez une URL WHEP, et le flux est lu dans un `VideoView`. Ce qui maintient sa latence basse :

- `IsSync = false` sur `VideoRendererBlock` et `AudioRendererBlock`. Chaque image est affichée dès qu'elle est décodée. Avec la valeur par défaut `true`, le moteur de rendu retient chaque image pendant la latence du pipeline, à laquelle le tampon de gigue WebRTC ajoute à lui seul 200 ms.
- Pas de `StunServer` sur un réseau local : les adresses des machines se connectent directement. Définissez `StunServer` ou `TurnServer` lorsque le serveur est derrière un NAT.
- `AudioEnabled = false` pour un flux uniquement vidéo, comme décrit plus haut.

Mesure de bout en bout (glass to glass) sur un réseau local — une horloge à la milliseconde à l'écran, capturée, publiée via WHIP vers MediaMTX, relue via WHEP et affichée à côté de l'original, 20 relevés par codec : H.264 médiane 71 ms (56–131 ms), VP8 médiane 93 ms (36–130 ms).

Pour un guide pas à pas qui construit ce lecteur en WPF et mesure sa latence avec une horloge à l'écran, voir [Lire un flux WebRTC en WHEP en C# WPF](../Guides/webrtc-whep-player.md).

#### Plateformes

Windows, macOS, Linux, iOS.

### Bloc source WebRTC

Le `WebRTCSourceBlock` reçoit la vidéo et l'audio d'un producteur WebRTC sur un serveur de signalisation WebRTC de GStreamer : le serveur qu'exécute un `WebRTCSinkBlock`, ou un `gst-webrtc-signalling-server` autonome. Avec le `WebRTCSinkBlock`, il permet un appel bidirectionnel entre une application .NET et un navigateur web, sans serveur multimédia. Pour les flux d'un serveur multimédia WebRTC (MediaMTX, Janus, Cloudflare), utilisez le `WHEPSourceBlock`.

Le bloc fournit la vidéo et l'audio décodés. Leurs formats sont ceux obtenus en décodant les flux du producteur : la taille d'image, la fréquence d'images, la fréquence d'échantillonnage et le nombre de canaux viennent de la session négociée, pas du bloc.

#### Informations sur le bloc

Nom : WebRTCSourceBlock.

| Direction du pin | Type de média | Nombre de pins |
| --- | :---: | :---: |
| Sortie vidéo | Non compressé | 0 ou 1 |
| Sortie audio | Non compressé | 0 ou 1 |

#### Paramètres

Le `WebRTCSourceBlock` se configure avec `WebRTCSourceSettings` :

- `SignallingServer` (string) : le serveur de signalisation, `ws://hôte:port` ou `wss://hôte:port`. Valeur par défaut `ws://127.0.0.1:8443`, le serveur d'un `WebRTCSinkBlock` aux paramètres par défaut sur le même ordinateur. La source ne vérifie pas le certificat d'un serveur `wss://` : votre propre `WebRTCSinkBlock` doté d'un certificat pour le nom d'hôte de votre site se joint en `wss://127.0.0.1:port`, et la connexion à un serveur sur un autre ordinateur est chiffrée mais non authentifiée ; utilisez-en un sur un réseau de confiance.
- `ProducerPeerId` (string) : l'ID de pair du producteur dont on reçoit.
- `ConnectToFirstProducer` (bool) : recevoir du premier producteur listé par le serveur, quand `ProducerPeerId` n'est pas défini. Valeur par défaut `false`. Laissez-le désactivé quand votre propre `WebRTCSinkBlock` exécute le serveur : il y est aussi un producteur.
- `StunServer` (string) : un serveur STUN, `stun://hôte:port`. S'il n'est pas défini, `stun://stun.l.google.com:19302` est utilisé.
- `TurnServers` (string[]) : des serveurs TURN, `turn(s)://utilisateur:motdepasse@hôte:port`.
- `VideoEnabled` (bool) : créer le pin `VideoOutput`. Valeur par défaut `true`.
- `AudioEnabled` (bool) : créer le pin `AudioOutput`. Valeur par défaut `true`. Au moins l'un des deux doit être activé : sinon, le constructeur lève `ArgumentException`.

Le producteur est choisi dans cet ordre : `ProducerPeerId` s'il est défini ; sinon le premier producteur quand `ConnectToFirstProducer` est activé ; sinon le bloc **attend qu'un producteur l'appelle**. Ce dernier mode est celui par lequel une page de navigateur rejoint un appel : la page s'enregistre comme producteur et ouvre une session avec le bloc en attente. Dans ce mode, quand le producteur s'en va, le bloc prend l'appel suivant par les mêmes sorties.

Un `SignallingServer` qui n'est pas une adresse `ws://` ou `wss://`, ou une entrée vide dans `TurnServers`, fait échouer la construction avec une erreur via `OnError`.

#### Le pipeline d'exemple

```mermaid
graph LR;
    WebRTCSourceBlock-->VideoRendererBlock;
    WebRTCSourceBlock-->AudioRendererBlock;
```

#### Code d'exemple

```csharp
var pipeline = new MediaBlocksPipeline();

// Recevoir d'un producteur connu sur un serveur de signalisation.
var source = new WebRTCSourceBlock(new WebRTCSourceSettings
{
    SignallingServer = "ws://192.168.1.10:8443",
    ProducerPeerId = producerPeerId,
});

var videoRenderer = new VideoRendererBlock(pipeline, VideoView1) { IsSync = false };
var audioRenderer = new AudioRendererBlock();

pipeline.Connect(source.VideoOutput, videoRenderer.Input);
pipeline.Connect(source.AudioOutput, audioRenderer.Input);

await pipeline.StartAsync();
```

Quand le serveur est votre propre `WebRTCSinkBlock`, ajoutez la source avec `AddBlockLive` après `StartAsync` : le serveur du sink n'écoute qu'une fois le pipeline lancé. Le [guide d'appel vidéo](../Guides/webrtc-video-call.md) montre l'appel complet, avec la page du navigateur et l'annulation d'écho.

Vérifiez `WebRTCSourceBlock.IsAvailable()` avant de construire le pipeline : il indique si le plugin GStreamer `rswebrtc` (`webrtcsrc`, de gst-plugins-rs) et `webrtcbin` sont présents. Sous Windows, ils sont fournis dans le paquet `VisioForge.CrossPlatform.Core.Windows.Adds.x64`.

#### Plateformes

Windows (testé). Le plugin est aussi fourni pour macOS, Linux et iOS, comme pour `WHEPSourceBlock` ; vérifiez `IsAvailable()` sur ces plateformes.

## Autres blocs de sources

### Bloc source écran

La source écran permet d'enregistrer la vidéo depuis l'écran. Vous pouvez sélectionner l'affichage (s'il y en a plusieurs), la partie de l'écran à enregistrer et, en option, l'enregistrement du curseur de la souris.

#### Paramètres

Le `ScreenSourceBlock` utilise des classes de paramètres spécifiques à la plateforme. Le choix de la classe de paramètres détermine la technologie de capture d'écran sous-jacente. L'enum `ScreenCaptureSourceType` indique les technologies disponibles :

##### Windows

- `ScreenCaptureDX9SourceSettings` — utilise `DirectX 9` pour l'enregistrement d'écran. (`ScreenCaptureSourceType.DX9`)
- `ScreenCaptureD3D11SourceSettings` — utilise `Direct3D 11` Desktop Duplication pour l'enregistrement d'écran. Permet la capture d'une fenêtre spécifique. (`ScreenCaptureSourceType.D3D11DesktopDuplication`)
- `ScreenCaptureGDISourceSettings` — utilise `GDI` pour l'enregistrement d'écran. (`ScreenCaptureSourceType.GDI`)

`ScreenCaptureGDISourceSettings` et `ScreenCaptureDX9SourceSettings` sont obsolètes. Utilisez `ScreenCaptureD3D11SourceSettings`. Sur une capture GDI ou DX9 déjà en cours, `UpdateLiveSettings` mémorise seulement la nouvelle position et le curseur ; ils s'appliquent au prochain démarrage. Le `Rectangle` vide par défaut capture tout le moniteur sélectionné par `Monitor`, et `UpdateLiveSettings` ne le déplace pas : affectez à `Rectangle` la zone à déplacer. `ScreenCaptureDX9SourceSettings.Monitor` est l'index de l'adaptateur Direct3D 9, et non une position dans `Screen.AllScreens` : `ScreenSourceBlock.GetDX9MonitorIndex(Screen.AllScreens[i])` renvoie l'adaptateur d'un écran et `ScreenSourceBlock.GetMonitorSize(Screen.AllScreens[i])` sa taille en pixels physiques. `ScreenCaptureGDISourceSettings.Monitor` est en revanche la position du moniteur dans l'ordre de `EnumDisplayMonitors`.

##### macOS

`ScreenCaptureMacOSSourceSettings` — utilise `AVFoundation` pour l'enregistrement d'écran. (`ScreenCaptureSourceType.AVFoundation`) `Rectangle` s'exprime en pixels physiques de l'écran que sélectionne `Monitor`, si bien que l'image a sa taille ; sur un écran Retina, un point vaut deux pixels. Un rectangle qui ne tient pas dans l'écran fait échouer le démarrage, et `UpdateLiveSettings` le déplace pendant la capture, à la taille avec laquelle elle a démarré.

##### Linux

`ScreenCaptureXDisplaySourceSettings` — utilise `X11` (XDisplay) pour l'enregistrement d'écran. (`ScreenCaptureSourceType.XDisplay`)

##### iOS

`IOSScreenSourceSettings` — utilise `AVFoundation` pour l'enregistrement de la fenêtre/application courante. (`ScreenCaptureSourceType.IOSScreen`)

#### Informations sur le bloc

Nom : ScreenSourceBlock.

| Direction du pin | Type de média | Nombre de pins |
| --- | :---: | :---: |
| Vidéo en sortie | vidéo non compressée | 1 |

#### Exemple de pipeline

```mermaid
graph LR;
    ScreenSourceBlock-->H264EncoderBlock;
    H264EncoderBlock-->MP4SinkBlock;
```

#### Exemple de code

```csharp
// créer le pipeline
var pipeline = new MediaBlocksPipeline();

// créer les paramètres de la source
var screenSourceSettings = new ScreenCaptureDX9SourceSettings() { FrameRate = 15 };

// créer le bloc source
var screenSourceBlock = new ScreenSourceBlock(screenSourceSettings);

// créer le bloc encodeur vidéo et le connecter au bloc source
var h264EncoderBlock = new H264EncoderBlock(new OpenH264EncoderSettings());
pipeline.Connect(screenSourceBlock.Output, h264EncoderBlock.Input);

// créer le bloc puits MP4 et le connecter au bloc encodeur
var mp4SinkBlock = new MP4SinkBlock(new MP4SinkSettings(@"output.mp4"));
pipeline.Connect(h264EncoderBlock.Output, mp4SinkBlock.CreateNewInput(MediaBlockPadMediaType.Video));

// exécuter le pipeline
await pipeline.StartAsync();
```

#### [Windows] Capture de fenêtre

Vous pouvez capturer une fenêtre spécifique en utilisant la classe `ScreenCaptureD3D11SourceSettings`.

```csharp
// créer la source Direct3D11
var source = new ScreenCaptureD3D11SourceSettings();

// définir la fréquence d'images
source.FrameRate = new VideoFrameRate(30);

// obtenir le handle de la fenêtre
var wih = new System.Windows.Interop.WindowInteropHelper(this);
source.WindowHandle = wih.Handle;

// créer le bloc source en utilisant les paramètres D3D11 construits ci-dessus
var screenSourceBlock = new ScreenSourceBlock(source);

// le reste du code est identique à ci-dessus
```

#### Exemples d'applications

- [Démo de capture d'écran (WPF)](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Blocks%20SDK/WPF/CSharp/Screen%20Capture)
- [Démo de capture d'écran (MAUI)](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Blocks%20SDK/MAUI/ScreenCaptureMB)
- [Démo de capture d'écran (iOS)](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Blocks%20SDK/iOS/ScreenCapture)

#### Plateformes

Windows, macOS, Linux, iOS.

### Bloc source de bascule avec repli

Le `FallbackSwitchSourceBlock` enveloppe une source vidéo primaire et bascule automatiquement vers un contenu de repli lorsque la source principale échoue ou devient indisponible — idéal pour les pipelines de streaming en direct fiables.

#### Informations sur le bloc

Nom : FallbackSwitchSourceBlock.

| Direction du pin | Type de média | Nombre de pins |
| --- | :---: | :---: |
| Vidéo en sortie | Vidéo non compressée | 1 |
| Audio en sortie | Audio non compressé | 1 |

#### Types de source principale pris en charge

Le premier argument du constructeur est `IVideoSourceSettings`. Implémentations prises en charge :

- `RTSPSourceSettings` — flux RTSP
- `SRTSourceSettings` — flux SRT
- `NDISourceSettings` — source NDI
- `RTMPSourceSettings` — flux RTMP
- `HTTPSourceSettings` — flux HTTP

#### Paramètres

**`FallbackSwitchSettings`**

| Propriété | Type | Par défaut | Description |
| --- | --- | :---: | --- |
| `Enabled` | `bool` | `false` | Active la bascule vers le repli |
| `Fallback` | `FallbackSwitchSettingsBase` | `null` | Configuration du contenu de repli |
| `EnableVideo` | `bool` | `true` | Applique le repli à la vidéo |
| `EnableAudio` | `bool` | `true` | Applique le repli à l'audio |
| `MinLatencyMs` | `int` | `0` | Latence minimale avant bascule |
| `FallbackVideoCaps` | `string` | `null` | Remplacement des caps vidéo (par ex. `"video/x-raw,width=1920,height=1080"`) |
| `FallbackAudioCaps` | `string` | `null` | Remplacement des caps audio |

Propriétés **`FallbackSwitchSettingsBase`** (partagées par tous les types de repli) :

| Propriété | Type | Par défaut | Description |
| --- | --- | :---: | --- |
| `TimeoutMs` | `int` | `5000` | Millisecondes avant bascule vers le repli |
| `RestartTimeoutMs` | `int` | `5000` | Millisecondes avant nouvelle tentative sur la source principale |
| `RetryTimeoutMs` | `int` | `60000` | Millisecondes avant arrêt des tentatives |
| `ImmediateFallback` | `bool` | `false` | Bascule immédiatement vers le repli en cas d'erreur |
| `RestartOnEos` | `bool` | `false` | Redémarre la source principale en fin de flux |
| `ManualUnblock` | `bool` | `false` | Exige un appel manuel à `Unblock()` pour reprendre la source principale |

**Types de contenu de repli** (définissez `Fallback` à l'un de) :

- `StaticTextFallbackSettings` — superposition de texte avec police, couleur et position configurables
- `StaticImageFallbackSettings` — affiche une image statique (options : chemin de fichier, échelle, ratio d'aspect)
- `MediaBlockFallbackSettings` — lit une URI de repli

**Méthodes de diagnostic :**

- `GetStatus()` — renvoie l'état sous forme de chaîne : `Stopped`, `Buffering`, `Retrying` ou `Running` (`Not initialized` avant le démarrage du pipeline)
- `GetStatistics()` — renvoie un dictionnaire de statistiques de tentatives et de mise en tampon : `NumRetry` et `NumFallbackRetry` (`ulong`), `BufferingPercent` et `FallbackBufferingPercent` (`int`), `LastRetryReason` et `LastFallbackRetryReason` (`int` : 0 aucune, 1 erreur, 2 fin de flux, 3 échec de changement d'état, 4 délai dépassé)
- `Unblock()` — débloque manuellement lorsque `ManualUnblock` est activé

#### Exemple de pipeline

```mermaid
graph LR;
    FallbackSwitchSourceBlock -- Vidéo --> VideoRendererBlock;
    FallbackSwitchSourceBlock -- Audio --> AudioRendererBlock;
```

#### Exemple de code

```csharp
var pipeline = new MediaBlocksPipeline();

// RTSPSourceSettings a un constructeur privé — construisez-le via la fabrique CreateAsync.
var mainSettings = await RTSPSourceSettings.CreateAsync(
    uri: new Uri("rtsp://camera.example.com/stream"),
    login: null,
    password: null,
    audioEnabled: true);

var fallbackSettings = new FallbackSwitchSettings
{
    Enabled = true,
    Fallback = new StaticTextFallbackSettings
    {
        Text = "Flux indisponible",
        BackgroundColor = SKColors.Black,
        TextColor = SKColors.White
    }
};

var source = new FallbackSwitchSourceBlock(mainSettings, fallbackSettings);

var videoRenderer = new VideoRendererBlock(pipeline, VideoView1);
pipeline.Connect(source.VideoOutput, videoRenderer.Input);

var audioRenderer = new AudioRendererBlock();
pipeline.Connect(source.AudioOutput, audioRenderer.Input);

await pipeline.StartAsync();
```

#### Plateformes

Windows, macOS, Linux, iOS, Android.

### Bloc source vidéo virtuelle

Le `VirtualVideoSourceBlock` produit des données vidéo de test dans une grande variété de formats vidéo. Le type de données de test est contrôlé par les paramètres.

#### Paramètres

Le `VirtualVideoSourceBlock` se configure via `VirtualVideoSourceSettings`. Propriétés clés :

- `Pattern` (enum `VirtualVideoSourcePattern`) : spécifie le type de mire de test à générer. Voir l'enum `VirtualVideoSourcePattern` ci-dessous pour les motifs disponibles. Par défaut `SMPTE`.
- `Width` (int) : largeur de la vidéo de sortie (par défaut 1280).
- `Height` (int) : hauteur de la vidéo de sortie (par défaut 720).
- `FrameRate` (`VideoFrameRate`) : fréquence d'images de la vidéo de sortie (par défaut 30 fps).
- `Format` (enum `VideoFormatX`) : format de pixel de la vidéo (par défaut `RGB`).
- `ForegroundColor` (`SKColor`) : pour les motifs utilisant une couleur de premier plan (par ex. `SolidColor`), cette propriété la définit (par défaut `SKColors.White`).

Constructeurs :

- `VirtualVideoSourceSettings()` : constructeur par défaut.
- `VirtualVideoSourceSettings(int width, int height, VideoFrameRate frameRate)` : initialise avec les dimensions et la fréquence d'images spécifiées.

##### Enum `VirtualVideoSourcePattern`

Définit la mire de test générée par `VirtualVideoSourceBlock` :

- `SMPTE` (0) : barres de couleur SMPTE 100 %.
- `Snow` (1) : aléatoire (« neige » télévisuelle).
- `Black` (2) : noir 100 %.
- `White` (3) : blanc 100 %.
- `Red` (4), `Green` (5), `Blue` (6) : couleurs unies.
- `Checkers1` (7) à `Checkers8` (10) : motifs en damier avec des carrés de 1, 2, 4 ou 8 pixels.
- `Circular` (11) : motif circulaire.
- `Blink` (12) : motif clignotant.
- `SMPTE75` (13) : barres de couleur SMPTE 75 %.
- `ZonePlate` (14) : zone plate.
- `Gamut` (15) : damier de gamut.
- `ChromaZonePlate` (16) : zone plate chroma.
- `SolidColor` (17) : couleur unie, définie par `ForegroundColor`.
- `Ball` (18) : balle mobile.
- `SMPTE100` (19) : alias pour les barres de couleur SMPTE 100 %.
- `Bar` (20) : motif de barres.
- `Pinwheel` (21) : motif en moulinet.
- `Spokes` (22) : motif en rayons.
- `Gradient` (23) : motif de dégradé.
- `Colors` (24) : motif de couleurs variées.
- `SMPTERP219` (25) : mire de test SMPTE conforme RP 219.

#### Informations sur le bloc

Nom : VirtualVideoSourceBlock.

| Direction du pin | Type de média | Nombre de pins |
| --- | :---: | :---: |
| Vidéo en sortie | vidéo non compressée | 1 |

#### Exemple de pipeline

```mermaid
graph LR;
    VirtualVideoSourceBlock-->VideoRendererBlock;
```

#### Exemple de code

```csharp
var pipeline = new MediaBlocksPipeline();

var audioSourceBlock = new VirtualAudioSourceBlock(new VirtualAudioSourceSettings());
var videoSourceBlock = new VirtualVideoSourceBlock(new VirtualVideoSourceSettings());
                      
var videoRenderer = new VideoRendererBlock(pipeline, VideoView1);
pipeline.Connect(videoSourceBlock.Output, videoRenderer.Input);

var audioRenderer = new AudioRendererBlock();
pipeline.Connect(audioSourceBlock.Output, audioRenderer.Input);

await pipeline.StartAsync();
```

#### Plateformes

Windows, macOS, Linux, iOS, Android.

### Bloc source audio virtuelle

Le `VirtualAudioSourceBlock` produit des données audio de test dans une grande variété de formats audio. Le type de données de test est contrôlé par les paramètres.

#### Paramètres

Le `VirtualAudioSourceBlock` se configure via `VirtualAudioSourceSettings`. Propriétés clés :

- `Wave` (enum `VirtualAudioSourceSettingsWave`) : spécifie le type de forme d'onde audio à générer. Voir l'enum `VirtualAudioSourceSettingsWave` ci-dessous. Par défaut `Sine`.
- `Format` (enum `AudioFormatX`) : format d'échantillon audio (par défaut `S16LE`).
- `SampleRate` (int) : fréquence d'échantillonnage en Hz (par défaut 48000).
- `Channels` (int) : nombre de canaux audio (par défaut 2).
- `Volume` (double) : volume du signal de test (de 0,0 à 1,0, par défaut 0,8).
- `Frequency` (double) : fréquence du signal de test en Hz (par ex. pour une onde sinusoïdale, par défaut 440).
- `IsLive` (bool) : indique si la source est en direct (par défaut `true`).
- `ApplyTickRamp` (bool) : applique une rampe aux échantillons de tick (par défaut `false`).
- `CanActivatePull` (bool) : peut s'activer en mode pull (par défaut `false`).
- `CanActivatePush` (bool) : peut s'activer en mode push (par défaut `true`).
- `MarkerTickPeriod` (uint) : fait du Nième tick un tick marqueur (pour l'onde `Ticks`, 0 = aucun marqueur, par défaut 0).
- `MarkerTickVolume` (double) : volume des ticks marqueurs (par défaut 1,0).
- `SamplesPerBuffer` (int) : nombre d'échantillons dans chaque tampon sortant (par défaut 1024).
- `SinePeriodsPerTick` (uint) : nombre de périodes de l'onde sinusoïdale dans un tick (pour l'onde `Ticks`, par défaut 10).
- `TickInterval` (`TimeSpan`) : distance entre le début du tick courant et le début du suivant (par défaut 1 seconde).
- `TimestampOffset` (`TimeSpan`) : décalage ajouté aux horodatages (par défaut `TimeSpan.Zero`).

Constructeur :

- `VirtualAudioSourceSettings(VirtualAudioSourceSettingsWave wave = VirtualAudioSourceSettingsWave.Ticks, int sampleRate = 48000, int channels = 2, AudioFormatX format = AudioFormatX.S16LE)`

##### Enum `VirtualAudioSourceSettingsWave`

Définit la forme d'onde pour `VirtualAudioSourceBlock` :

- `Sine` (0) : onde sinusoïdale.
- `Square` (1) : onde carrée.
- `Saw` (2) : onde en dents de scie.
- `Triangle` (3) : onde triangulaire.
- `Silence` (4) : silence.
- `WhiteNoise` (5) : bruit blanc uniforme.
- `PinkNoise` (6) : bruit rose.
- `SineTable` (7) : table sinus.
- `Ticks` (8) : ticks périodiques.
- `GaussianNoise` (9) : bruit blanc gaussien.
- `RedNoise` (10) : bruit rouge (brownien).
- `BlueNoise` (11) : bruit bleu.
- `VioletNoise` (12) : bruit violet.

#### Informations sur le bloc

Nom : VirtualAudioSourceBlock.

| Direction du pin | Type de média | Nombre de pins |
| --- | :---: | :---: |
| Audio en sortie | audio non compressé | 1 |

#### Exemple de pipeline

```mermaid
graph LR;
    VirtualAudioSourceBlock-->AudioRendererBlock;
```

#### Exemple de code

```csharp
var pipeline = new MediaBlocksPipeline();

var audioSourceBlock = new VirtualAudioSourceBlock(new VirtualAudioSourceSettings());
var videoSourceBlock = new VirtualVideoSourceBlock(new VirtualVideoSourceSettings());
                      
var videoRenderer = new VideoRendererBlock(pipeline, VideoView1);
pipeline.Connect(videoSourceBlock.Output, videoRenderer.Input);

var audioRenderer = new AudioRendererBlock();
pipeline.Connect(audioSourceBlock.Output, audioRenderer.Input);

await pipeline.StartAsync();
```

#### Plateformes

Windows, macOS, Linux, iOS, Android.

### Bloc source démultiplexeur

Le bloc source démultiplexeur sert à démultiplexer les fichiers multimédias locaux en leurs flux élémentaires constitutifs (vidéo, audio, sous-titres). Il permet le rendu sélectif de ces flux.

#### Informations sur le bloc

Nom : DemuxerSourceBlock.

| Direction du pin | Type de média | Nombre de pins |
|-----------------|:--------------------:|:-----------:|
| Vidéo en sortie | Dépend du fichier | 0 ou 1      |
| Audio en sortie | Dépend du fichier | 0 ou 1+     |
| Sous-titres en sortie | Dépend du fichier | 0 ou 1+     |

#### Exemple de pipeline

```mermaid
graph LR;
    DemuxerSourceBlock -- Flux vidéo --> VideoRendererBlock;
    DemuxerSourceBlock -- Flux audio --> AudioRendererBlock;
```

#### Exemple de code

```csharp
var pipeline = new MediaBlocksPipeline();

// Créer les paramètres ; veillez à awaiter CreateAsync
var demuxerSettings = await DemuxerSourceSettings.CreateAsync(
    "path/to/your/video.mp4", 
    renderVideo: true, 
    renderAudio: true, 
    renderSubtitle: false);

if (demuxerSettings == null)
{
    Console.WriteLine("Échec de l'initialisation des paramètres du démultiplexeur. Vérifiez que le fichier existe et est lisible.");
    return;
}

var demuxerSource = new DemuxerSourceBlock(demuxerSettings);

// Configurer le rendu vidéo si la vidéo est disponible et rendue
if (demuxerSettings.RenderVideo && demuxerSource.VideoOutput != null)
{
    var videoRenderer = new VideoRendererBlock(pipeline, VideoView1); // En supposant que VideoView1 est votre contrôle d'affichage
    pipeline.Connect(demuxerSource.VideoOutput, videoRenderer.Input);
}

// Configurer le rendu audio si l'audio est disponible et rendu
if (demuxerSettings.RenderAudio && demuxerSource.AudioOutput != null)
{
    var audioRenderer = new AudioRendererBlock();
    pipeline.Connect(demuxerSource.AudioOutput, audioRenderer.Input);
}

// Démarrer le pipeline
await pipeline.StartAsync();
```

#### Exemples d'applications

- Aucun lien d'application d'exemple spécifique, mais utilisable dans des scénarios de type lecteur.

#### Plateformes

Windows, macOS, Linux, iOS, Android.

### Bloc source d'image vidéo

Le bloc source d'image vidéo génère un flux vidéo à partir d'un fichier d'image statique (par ex. JPG, PNG). Il restitue l'image à plusieurs reprises sous forme d'images vidéo selon la fréquence d'images spécifiée.

#### Informations sur le bloc

Nom : ImageVideoSourceBlock.

| Direction du pin | Type de média | Nombre de pins |
|---------------|:--------------------:|:----------:|
| Vidéo en sortie  | Vidéo non compressée | 1          |

#### Exemple de pipeline

```mermaid
graph LR;
    ImageVideoSourceBlock-->VideoRendererBlock;
```

#### Exemple de code

```csharp
var pipeline = new MediaBlocksPipeline();

// Créer les paramètres de la source d'image vidéo
var imageSourceSettings = new ImageVideoSourceSettings("path/to/your/image.jpg"); // Remplacez par le chemin de votre image
imageSourceSettings.FrameRate = new VideoFrameRate(10); // Produire 10 images par seconde
imageSourceSettings.IsLive = true; // Traiter comme une source en direct (facultatif)
// imageSourceSettings.NumBuffers = 100; // Facultatif : produire seulement 100 images puis s'arrêter

var imageSource = new ImageVideoSourceBlock(imageSourceSettings);

// Créer le moteur de rendu vidéo
var videoRenderer = new VideoRendererBlock(pipeline, VideoView1); // En supposant que VideoView1 est votre contrôle d'affichage

// Connecter les blocs
pipeline.Connect(imageSource.Output, videoRenderer.Input);

// Démarrer le pipeline
await pipeline.StartAsync();
```

#### Remarques

Les fichiers PNG et JPEG sont décodés par GStreamer. Tout autre format que SkiaSharp décode (BMP, GIF, ICO, WebP, WBMP, etc.) est converti en PNG avec SkiaSharp lors de la construction du bloc. Un GIF animé joue son animation ; toute autre image, y compris un WebP animé, affiche sa première image. Un format pour lequel SkiaSharp n'a pas de codec, comme HEIF ou AVIF, fait lever une `InvalidOperationException` au constructeur de `ImageVideoSourceSettings`. Le constructeur ne décode pas l'image : un fichier endommagé dont l'en-tête est valide est donc signalé plus tard, comme une erreur du pipeline à son démarrage.

#### Plateformes

Windows, macOS, Linux, iOS, Android.

### Bloc source de superposition de texte

Le `TextOverlaySourceBlock` génère un flux vidéo affichant un texte configurable sur un fond uni. Il utilise en interne les éléments GStreamer `videotestsrc` et `textoverlay`. Ce bloc est utile comme source de remplacement ou de repli — par exemple pour afficher « Aucun signal » lorsqu'une caméra principale est indisponible.

#### Informations sur le bloc

Nom : TextOverlaySourceBlock.

| Direction du pin | Type de média | Nombre de pins |
| --- | :---: | :---: |
| Vidéo en sortie | Vidéo non compressée | 1 |

#### Paramètres

Le bloc se configure via `StaticTextFallbackSettings` :

| Propriété | Type | Par défaut | Description |
| --- | --- | :---: | --- |
| `Text` | `string` | `"Source Unavailable"` | Texte à afficher |
| `FontFamily` | `string` | `"Arial"` | Nom de la famille de polices |
| `FontSize` | `float` | `24` | Taille de la police en points, mise à l'échelle selon la largeur de l'image par rapport à 640 pixels. Sous Windows, les points sont convertis en pixels selon les PPP que Windows communique à l'application : dans une application compatible PPP, le texte est plus grand avec une mise à l'échelle de l'affichage supérieure à 100 % |
| `FontStyle` | `FontStyle` | `Normal` | Style de la police (Normal, Italic, Oblique) |
| `TextColor` | `SKColor` | Blanc | Couleur du texte |
| `BackgroundColor` | `SKColor` | Noir | Couleur de remplissage du fond |
| `Position` | `SKPoint` | `(0.5, 0.5)` | Avec `CenterAlign`, le point de l'image sur lequel le texte est centré (proportions 0–1) ; près d'un bord, le texte reste dans l'image. Sans lui, la place du texte dans l'image : `0` collé à gauche/en haut, `0.5` centré, `1` collé à droite/en bas. Les valeurs hors de 0–1 sont ramenées dans cet intervalle |
| `CenterAlign` | `bool` | `true` | Centre le texte sur `Position` ; sinon, `Position` aligne le texte dans l'image |

#### Exemple de pipeline

```mermaid
graph LR;
    TextOverlaySourceBlock-->VideoRendererBlock;
```

#### Exemple de code

```csharp
var pipeline = new MediaBlocksPipeline();

var settings = new StaticTextFallbackSettings
{
    Text = "Aucun signal",
    FontSize = 36,
    TextColor = SKColors.White,
    BackgroundColor = SKColors.Black
};

var textSource = new TextOverlaySourceBlock(settings);

var videoRenderer = new VideoRendererBlock(pipeline, VideoView1);
pipeline.Connect(textSource.Output, videoRenderer.Input);

await pipeline.StartAsync();
```

#### Plateformes

Windows, macOS, Linux, iOS, Android.

### Bloc source mélangeur vidéo

Le `VideoMixerSourceBlock` compose plusieurs sources vidéo en un seul flux de sortie. Chaque entrée est placée dans un rectangle configurable sur le canevas de sortie. Pendant la lecture, le bloc prend en charge le repositionnement en direct, le fondu d'opacité et la suppression par incrustation par chrominance par entrée.

Le backend du mélangeur est contrôlé par `VideoMixerType` : CPU (par défaut), OpenGL ou Direct3D 11. OpenGL exige un GPU prenant en charge les shaders : sur une machine virtuelle dotée d'un adaptateur d'affichage de base ou sur un serveur sans GPU, le démarrage du pipeline, de `VideoCaptureCoreX` ou de `MediaPlayerCoreX` renvoie `false` et `OnError` en donne la raison ; utilisez alors `VideoMixerType.CPU`.

#### Informations sur le bloc

Nom : VideoMixerSourceBlock.

| Direction du pin | Type de média | Nombre de pins |
| --- | :---: | :---: |
| Vidéo en sortie | Vidéo non compressée | 1 |

#### Paramètres (`VideoMixerSourceSettings`)

| Propriété | Type | Par défaut | Description |
| --- | --- | :---: | --- |
| `Width` | `int` | `1920` | Largeur du canevas de sortie en pixels |
| `Height` | `int` | `1080` | Hauteur du canevas de sortie en pixels |
| `FrameRate` | `VideoFrameRate` | `FPS_30` | Fréquence d'images en sortie |
| `MixerType` | `VideoMixerType` | `CPU` | Backend de rendu (CPU, OpenGL, D3D11) |

Utilisez `settings.Add(source, rect)` ou `settings.Add(source, left, top, width, height)` pour enregistrer chaque source d'entrée et son rectangle englobant sur le canevas.

#### Contrôle à l'exécution

Le bloc implémente `IVideoMixerControl` pour les mises à jour en direct :

- `Input_Move(id, rect, duration, startAlpha, endAlpha)` — anime la position et l'opacité
- `Input_Update(stream)` — met à jour les propriétés du flux
- `Input_UpdateChromaKeySettings(id, settings)` — modifie l'incrustation par chrominance
- `StartFadeIn(id, duration)` / `StartFadeOut(id, duration)` — contrôles de fondu
- `Input_List()` — énumère tous les flux d'entrée

#### Exemple de pipeline

```mermaid
graph LR;
    Source1-->VideoMixerSourceBlock;
    Source2-->VideoMixerSourceBlock;
    VideoMixerSourceBlock-->VideoRendererBlock;
```

#### Exemple de code

```csharp
var pipeline = new MediaBlocksPipeline();

var settings = new VideoMixerSourceSettings(1920, 1080, VideoFrameRate.FPS_30);

// Ajouter une source fichier sur la moitié gauche. Add prend les PARAMÈTRES de la source,
// pas des blocs : le mélangeur crée lui-même le bloc de chaque entrée.
// Rect est (left, top, right, bottom), donc la moitié droite se termine à 1920, pas à sa largeur.
settings.Add(await UniversalSourceSettings.CreateAsync("source1.mp4"), new Rect(0, 0, 960, 1080));

// Ajouter une webcam sur la moitié droite
settings.Add(videoSourceSettings, new Rect(960, 0, 1920, 1080));

var mixer = new VideoMixerSourceBlock(pipeline, settings);

var videoRenderer = new VideoRendererBlock(pipeline, VideoView1);
pipeline.Connect(mixer.Output, videoRenderer.Input);

await pipeline.StartAsync();
```

#### Disponibilité

`VideoMixerSourceBlock.IsAvailable()` renvoie `true` si les éléments compositeurs GStreamer requis sont disponibles.

#### Plateformes

Windows, macOS, Linux, iOS, Android.

### Bloc source WebView2

Le `WebView2SourceBlock` restitue une surface de navigateur Microsoft Edge WebView2 sous forme de source vidéo en direct. Il est utile pour capturer des pages web, des superpositions HTML, des tableaux de bord ou du contenu interactif sous forme de flux vidéo. Windows uniquement — il nécessite le runtime Microsoft Edge WebView2 et le plugin GStreamer `webview2`.

#### Informations sur le bloc

Nom : WebView2SourceBlock.

| Direction du pin | Type de média | Nombre de pins |
| --- | :---: | :---: |
| Sortie vidéo | Vidéo non compressée | 1 |

#### Paramètres (WebView2SourceSettings)

| Propriété | Type | Par défaut | Description |
| --- | --- | :---: | --- |
| `Location` | `string` | `"about:blank"` | URL à afficher. |
| `JavaScript` | `string` | `null` | JavaScript à exécuter lorsque la navigation est terminée. |
| `Adapter` | `int` | `-1` | Index de l'adaptateur DXGI (`-1` pour n'importe quel périphérique). |
| `ProcessingDeadline` | `ulong` | `20000000` | Temps de traitement maximal pour un tampon, en nanosecondes. |
| `UserDataFolder` | `string` | `null` | Chemin absolu vers le dossier de données utilisateur WebView2. `null` : `<exe>.WebView2` à côté de l'exécutable de l'application ou, si ce dossier n'est pas accessible en écriture (application installée dans Program Files), un dossier sous `%LocalAppData%\VisioForge\WebView2`. Une application empaquetée (MSIX) utilise le dossier `LocalState` de son paquet. |

#### Exemple de pipeline

```mermaid
graph LR;
    WebView2SourceBlock-->VideoRendererBlock;
```

#### Exemple de code

```csharp
// créer le pipeline
var pipeline = new MediaBlocksPipeline();

// créer les paramètres de la source (passer l'URL via le constructeur)
var settings = new WebView2SourceSettings("https://www.visioforge.com/");

// créer le bloc source
var webViewSource = new WebView2SourceBlock(settings);

// créer le bloc de rendu vidéo et le connecter au bloc source
var videoRenderer = new VideoRendererBlock(pipeline, VideoView1);
pipeline.Connect(webViewSource.Output, videoRenderer.Input);

// exécuter le pipeline
await pipeline.StartAsync();
```

#### Disponibilité

`WebView2SourceBlock.IsAvailable()` renvoie `true` si le plugin GStreamer `webview2` est installé.

#### Plateformes

Windows.

## Blocs de sources push

Les blocs de sources push vous permettent d'alimenter directement le pipeline Media Blocks avec des données multimédias (vidéo, audio, images JPEG ou données génériques) depuis le code de votre application. C'est utile lorsque vos médias proviennent d'une source personnalisée, telle qu'un périphérique de capture propriétaire, un flux réseau non pris en charge par les blocs intégrés ou un contenu généré procéduralement.

Le comportement des sources push est généralement contrôlé par des paramètres communs accessibles via l'interface `IPushSourceSettings`, implémentée par des classes de paramètres push spécifiques :

- `IsLive` (bool) : indique si la source est en direct. Les valeurs par défaut varient selon le type (par ex. `true` pour audio/vidéo).
- `DoTimestamp` (bool) : si `true`, le bloc tente de générer des horodatages pour les données poussées.
- `StreamType` (enum `PushSourceStreamType` : `Stream` ou `SeekableStream`) : définit les caractéristiques du flux.
- `PushFormat` (enum `PushSourceFormat` : `Bytes`, `Time`, `Default`, `Automatic`) : contrôle la manière dont les données sont poussées (par ex. en fonction du nombre d'octets ou du temps).
- `BlockPushData` (bool) : si `true`, l'opération de push se bloque jusqu'à ce que les données soient consommées par le pipeline.

Le type spécifique de source push est déterminé par l'enum `PushSourceType` : `Video`, `Audio`, `Data`, `JPEG`.

### Bloc source push vidéo

Permet de pousser des images vidéo brutes dans le pipeline.

#### Informations sur le bloc

Nom : PushVideoSourceBlock.

| Direction du pin | Type de média | Nombre de pins |
|---------------|:--------------------:|:----------:|
| Vidéo en sortie  | Vidéo non compressée | 1          |

#### Paramètres

Configuré via `PushVideoSourceSettings` :

- `Width` (int) : largeur des images vidéo.
- `Height` (int) : hauteur des images vidéo.
- `FrameRate` (`VideoFrameRate`) : fréquence d'images de la vidéo.
- `Format` (enum `VideoFormatX`) : format de pixel des images vidéo (par ex. `RGB`, `NV12`, `I420`).
- Hérite des paramètres push communs tels que `IsLive` (par défaut `true`), `DoTimestamp`, `StreamType`, `PushFormat`, `BlockPushData`.

Constructeur : `PushVideoSourceSettings(int width, int height, VideoFrameRate frameRate, VideoFormatX format = VideoFormatX.RGB)`

#### Exemple de pipeline

```mermaid
graph LR;
    PushVideoSourceBlock-->VideoEncoderBlock-->MP4SinkBlock;
    PushVideoSourceBlock-->VideoRendererBlock;
```

#### Exemple de code

```csharp
var pipeline = new MediaBlocksPipeline();

// Configurer la source push vidéo
var videoPushSettings = new PushVideoSourceSettings(
    width: 640, 
    height: 480, 
    frameRate: new VideoFrameRate(30), 
    format: VideoFormatX.RGB);
// videoPushSettings.IsLive = true; // Par défaut

var videoPushSource = new PushVideoSourceBlock(videoPushSettings);

var videoRenderer = new VideoRendererBlock(pipeline, VideoView1);
pipeline.Connect(videoPushSource.Output, videoRenderer.Input);

await pipeline.StartAsync();

// Pousser des images depuis votre application :
// var frame = new VideoFrameX(pixels, width, height, stride, VideoFormatX.RGB);
// videoPushSource.PushFrame(frame);
// frame.Free(); // Libérer la mémoire allouée par ce constructeur
// videoPushSource.ClearQueue(); // Vider les images mises en tampon si nécessaire
```

`PushFrame` ne conserve aucune référence à l'image : vous pouvez la réutiliser ou la libérer dès le retour de l'appel. Libérez une image dont la mémoire est allouée pour vous (constructeur avec tableau, `Alloc`, `Clone`), sinon elle provoque une fuite de mémoire ; l'image n'est plus utilisable ensuite. Une image qui encapsule un tampon qui vous appartient ou qui appartient au SDK, par exemple issue d'un constructeur `IntPtr` ou d'un événement `OnVideoFrameBuffer`, n'a pas besoin de `Free()` : elle n'y libère rien, et c'est au propriétaire du tampon de le libérer.

#### Plateformes

Windows, macOS, Linux, iOS, Android.

### Bloc source push audio

Permet de pousser des échantillons audio bruts dans le pipeline.

#### Informations sur le bloc

Nom : PushAudioSourceBlock.

| Direction du pin | Type de média | Nombre de pins |
|---------------|:--------------------:|:----------:|
| Audio en sortie  | Audio non compressé | 1          |

#### Paramètres

Configuré via `PushAudioSourceSettings` :

- `SampleRate` (int) : fréquence d'échantillonnage de l'audio (par ex. 44100, 48000).
- `Channels` (int) : nombre de canaux audio (par ex. 1 pour mono, 2 pour stéréo).
- `Format` (enum `AudioFormatX`) : format des échantillons audio (par ex. `S16LE` pour du PCM 16 bits signé little-endian).
- Hérite des paramètres push communs tels que `IsLive` (par défaut `true`), `DoTimestamp`, `StreamType`, `PushFormat`, `BlockPushData`.

Constructeur : `PushAudioSourceSettings(bool isLive = true, int sampleRate = 48000, int channels = 2, AudioFormatX format = AudioFormatX.S16LE)`

#### Exemple de pipeline

```mermaid
graph LR;
    PushAudioSourceBlock-->AudioEncoderBlock-->MP4SinkBlock;
    PushAudioSourceBlock-->AudioRendererBlock;
```

#### Exemple de code

```csharp
var pipeline = new MediaBlocksPipeline();

// Configurer la source push audio
var audioPushSettings = new PushAudioSourceSettings(
    isLive: true, 
    sampleRate: 44100, 
    channels: 2, 
    format: AudioFormatX.S16LE);

var audioPushSource = new PushAudioSourceBlock(audioPushSettings);

var audioRenderer = new AudioRendererBlock();
pipeline.Connect(audioPushSource.Output, audioRenderer.Input);

await pipeline.StartAsync();

// Pousser des données audio depuis votre application :
// var frame = new AudioFrame(...);
// audioPushSource.PushData(frame);
// Ou des octets bruts : audioPushSource.PushData(audioData, audioData.Length);
```

#### Plateformes

Windows, macOS, Linux, iOS, Android.

### Bloc source push de données

Permet de pousser des données binaires génériques dans le pipeline. L'interprétation de ces données dépend des `Caps` (capacités) spécifiées.

#### Informations sur le bloc

Nom : `PushSourceBlock` (configuré pour les données).

| Direction du pin | Type de média | Nombre de pins |
|---------------|:----------:|:----------:|
| Données en sortie   | Personnalisé     | 1          |

#### Paramètres

Configuré via `PushDataSourceSettings` :

- `Caps` (`Gst.Caps`) : chaîne de capacités GStreamer décrivant le format des données (par ex. "video/x-h264, stream-format=byte-stream"). Ceci est essentiel pour que les blocs en aval comprennent les données.
- `PadMediaType` (enum `MediaBlockPadMediaType`) : spécifie le type du pad de sortie (par ex. `Video`, `Audio`, `Data`, `Auto`).
- Hérite des paramètres push communs tels que `IsLive`, `DoTimestamp`, `StreamType`, `PushFormat`, `BlockPushData`.

#### Exemple de pipeline

```mermaid
graph LR;
    PushDataSourceBlock-->ParserOrDecoder-->Renderer;
```

Exemple : pousser un flux binaire H.264 Annex B

```mermaid
graph LR;
    PushDataSourceBlock-->H264ParseBlock-->H264DecoderBlock-->VideoRendererBlock;
```

#### Exemple de code

```csharp
var pipeline = new MediaBlocksPipeline();

// Configurer la source push de données pour un flux binaire H.264
var dataPushSettings = new PushDataSourceSettings();
dataPushSettings.Caps = new Gst.Caps("video/x-h264, stream-format=(string)byte-stream");
dataPushSettings.PadMediaType = MediaBlockPadMediaType.Video;
// dataPushSettings.IsLive = true; // À définir si en direct

var dataPushSource = new PushSourceBlock(dataPushSettings);

// Exemple : décoder et restituer un flux H.264
var h264Parser = new H264ParseBlock();
var h264Decoder = new H264DecoderBlock(); // Décodeur H.264 (sélectionne automatiquement un IH264DecoderSettings concret)
var videoRenderer = new VideoRendererBlock(pipeline, VideoView1);

pipeline.Connect(dataPushSource.Output, h264Parser.Input);
pipeline.Connect(h264Parser.Output, h264Decoder.Input);
pipeline.Connect(h264Decoder.Output, videoRenderer.Input);

// Démarrer le pipeline
await pipeline.StartAsync();

// Dans un thread ou une tâche séparée, pousser des NALU H.264 :
// byte[] naluData = ... ; // Vos données de NALU H.264
// dataPushSource.PushFrame(naluData);
```

#### Plateformes

Windows, macOS, Linux, iOS, Android.

### Bloc source push JPEG

Permet de pousser des images JPEG individuelles, qui sont ensuite produites sous forme de flux vidéo.

#### Informations sur le bloc

Nom : `PushSourceBlock` (configuré pour le JPEG).

| Direction du pin | Type de média | Nombre de pins |
|---------------|:--------------------:|:----------:|
| Vidéo en sortie  | Vidéo non compressée | 1          |

#### Paramètres

Configuré via `PushJPEGSourceSettings` :

- `Width` (int) : largeur des images JPEG décodées.
- `Height` (int) : hauteur des images JPEG décodées.
- `FrameRate` (`VideoFrameRate`) : fréquence d'images à laquelle les images JPEG sont présentées sous forme de flux vidéo.
- Hérite des paramètres push communs tels que `IsLive` (par défaut `true`), `DoTimestamp`, `StreamType`, `PushFormat`, `BlockPushData`.

Constructeur : `PushJPEGSourceSettings(int width, int height, VideoFrameRate frameRate)`

#### Exemple de pipeline

```mermaid
graph LR;
    PushJPEGSourceBlock-->VideoRendererBlock;
    PushJPEGSourceBlock-->VideoEncoderBlock-->MP4SinkBlock;
```

#### Exemple de code

```csharp
var pipeline = new MediaBlocksPipeline();

// Configurer la source push JPEG
var jpegPushSettings = new PushJPEGSourceSettings(
    width: 1280, 
    height: 720, 
    frameRate: new VideoFrameRate(10)); // Présenter les JPEG sous forme de vidéo à 10 FPS

var jpegPushSource = new PushSourceBlock(jpegPushSettings);

// Exemple : restituer le flux vidéo issu des JPEG
var videoRenderer = new VideoRendererBlock(pipeline, VideoView1);
pipeline.Connect(jpegPushSource.Output, videoRenderer.Input);

// Démarrer le pipeline
await pipeline.StartAsync();

// Dans un thread ou une tâche séparée, pousser les données d'image JPEG :
// byte[] jpegImageData = File.ReadAllBytes("image.jpg");
// jpegPushSource.PushFrame(jpegImageData); 
// Appelez PushFrame pour chaque nouvelle image JPEG.
```

#### Plateformes

Windows, macOS, Linux, iOS, Android.

### Bloc source push H264

Le bloc source push H264 permet de pousser des données encodées H.264 brutes directement dans un pipeline Media Blocks pour décodage et rendu. Il enveloppe un élément GStreamer `appsrc` configuré pour une entrée en byte-stream H.264.

Ce bloc est conçu pour les scénarios où vous recevez des données H.264 encodées brutes depuis une source externe (par exemple un callback RTSP, un transport réseau personnalisé ou un lecteur de fichier) et devez les décoder et les afficher. Il gère automatiquement :

- **Conversion AVC vers byte-stream** : RTSP et de nombreuses autres sources livrent l'H.264 au format AVC (unités NAL préfixées par une longueur de 4 octets). Le bloc convertit automatiquement ce format vers le format Annex B byte-stream (codes de démarrage) attendu par l'analyseur H.264 de GStreamer.
- **Rebasement des PTS** : les horodatages de présentation issus de sources externes (par ex. caméras RTSP) sont sur la base de temps de la source, qui peut être loin de zéro. Le bloc rebase tous les horodatages par rapport à la première image, afin que l'horloge du pipeline démarre près de zéro, évitant ainsi les délais d'affichage.

#### Informations sur le bloc

Nom : H264PushSourceBlock.

| Direction du pin | Type de média | Nombre de pins |
| --- | :---: | :---: |
| Vidéo en sortie | H.264 encodé (byte-stream) | 1 |

#### Propriétés

- `DoTimestamp` (bool) : si `true`, l'appsrc génère automatiquement les horodatages en utilisant l'horloge du pipeline (latence minimale, mais casse la synchronisation A/V). Si `false` (par défaut), le PTS fourni à `PushData()` est utilisé après rebasement. Doit être défini avant le démarrage du pipeline.
- `InputFormat` (`H264InputFormat`) : format des données poussées — `Auto` (par défaut), `AVC` (unités NAL préfixées par une longueur de 4 octets, converties en byte-stream) ou `ByteStream` (codes de début Annex B, poussés tels quels). `Auto` détecte le format à partir du premier tampon qui ne laisse aucun doute et le conserve jusqu'à l'arrêt du pipeline. Une seule unité NAL derrière un code de début de 3 octets peut aussi se lire comme de l'AVC, et de l'AVC suivi d'octets après sa dernière unité NAL comme du byte-stream : définissez donc le format explicitement lorsque vous connaissez votre source.

#### Méthodes

- `PushData(byte[] data, int length, TimeSpan timestamp)` : pousse des données H.264 encodées avec un horodatage de présentation. Gère automatiquement la conversion AVC vers byte-stream et le rebasement des PTS. Renvoie un statut `FlowReturn`.
- `PushData(byte[] data, int length)` : pousse des données H.264 sans horodatage (utilise `TimeSpan.Zero`).
- `SendEOS()` : signale la fin de flux au pipeline.

#### Exemple de pipeline

Le pipeline typique connecte H264PushSourceBlock via un analyseur et un décodeur jusqu'à un moteur de rendu vidéo :

```mermaid
graph LR;
    H264PushSourceBlock-->H264ParseBlock;
    H264ParseBlock-->H264DecoderBlock;
    H264DecoderBlock-->VideoRendererBlock;
```

#### Architecture à deux pipelines avec callback RTSP

Un cas d'usage courant est le motif à deux pipelines : un pipeline capture le H.264 brut depuis une caméra RTSP, et un second pipeline le décode et l'affiche. Cela vous donne accès aux octets encodés bruts entre la capture et le décodage.

```mermaid
graph LR;
    subgraph "Pipeline 1 — Grabber"
        RTSPRAWSourceBlock-->BufferSinkBlock;
    end
    subgraph "Pipeline 2 — Lecteur"
        H264PushSourceBlock-->H264ParseBlock;
        H264ParseBlock-->H264DecoderBlock;
        H264DecoderBlock-->VideoRendererBlock;
    end
    BufferSinkBlock-.Callback PushData.->H264PushSourceBlock;
```

#### Exemple de code

```csharp
// === Pipeline 2 : Lecteur (décodage et rendu) ===
var playerPipeline = new MediaBlocksPipeline();

// Créer la source push H264 — c'est là que les données H.264 brutes seront injectées
var h264Source = new H264PushSourceBlock();

// Créer l'analyseur, le décodeur et le moteur de rendu
var h264Parser = new H264ParseBlock();
var h264Decoder = new H264DecoderBlock(new FFMPEGH264DecoderSettings());
var videoRenderer = new VideoRendererBlock(playerPipeline, VideoView1);

// Connecter : source push -> analyseur -> décodeur -> moteur de rendu
playerPipeline.Connect(h264Source.Output, h264Parser.Input);
playerPipeline.Connect(h264Parser.Output, h264Decoder.Input);
playerPipeline.Connect(h264Decoder.Output, videoRenderer.Input);

// Précharger le pipeline lecteur (crée les éléments mais reste en état PAUSED)
await playerPipeline.StartAsync(onlyPreload: true);

// === Pipeline 1 : Grabber (capture RTSP) ===
var grabberPipeline = new MediaBlocksPipeline();

var rtspSettings = await RTSPRAWSourceSettings.CreateAsync(
    new Uri("rtsp://admin:password@192.168.1.64:554/stream"),
    "admin", "password");
rtspSettings.Latency = 50;

var rtspSource = new RTSPRAWSourceBlock(rtspSettings);
var bufferSink = new BufferSinkBlock();

// Câbler le callback pour pousser les données H.264 brutes dans le pipeline lecteur
bufferSink.OnDataFrameBuffer += (sender, args) =>
{
    // Copier les données H.264 brutes depuis la mémoire non managée
    var data = new byte[args.Size];
    System.Runtime.InteropServices.Marshal.Copy(args.Data, data, 0, args.Size);

    // Pousser dans le pipeline lecteur (la conversion AVC vers byte-stream est automatique)
    h264Source.PushData(data, args.Size, args.Timestamp);
};

grabberPipeline.Connect(rtspSource.Output, bufferSink.Input);

// Démarrer le grabber (établit la connexion RTSP et la livraison des images H.264)
await grabberPipeline.StartAsync();

// Attendre l'arrivée des données initiales, puis reprendre le lecteur
await Task.Delay(1000);
await playerPipeline.ResumeAsync();
```

#### Séquence de démarrage du pipeline

L'ordre de démarrage est crucial pour le streaming en direct avec deux pipelines :

1. **Créer et connecter** les blocs du pipeline lecteur.
2. **Précharger** le pipeline lecteur (`StartAsync(onlyPreload: true)`) — transition vers PAUSED, création des éléments GStreamer et liaison des pads.
3. **Créer et démarrer** le pipeline grabber — la connexion RTSP est établie, les images H.264 arrivent via le callback.
4. **Pousser les données** dans le pipeline lecteur en pause — `h264parse` accumule les jeux de paramètres SPS/PPS.
5. **Reprendre** le pipeline lecteur (`ResumeAsync()`) — transition vers PLAYING, le décodeur commence à produire des images.

#### Format AVC vs byte-stream

Les sources RTSP livrent typiquement le H.264 au format AVC où chaque unité NAL est préfixée d'une longueur de 4 octets en big-endian :

```text
AVC:         [00 00 00 17][NAL data...][00 00 1C CC][NAL data...]
              length=23                 length=7372
```

L'élément `h264parse` de GStreamer attend le format Annex B byte-stream avec des codes de démarrage :

```text
Byte-stream: [00 00 00 01][NAL data...][00 00 00 01][NAL data...]
              start code               start code
```

La méthode `PushData()` convertit automatiquement AVC vers byte-stream sur place (les deux utilisent des préfixes de 4 octets, donc aucune réallocation de tampon n'est nécessaire). Les données déjà au format byte-stream sont détectées et transmises sans modification.

#### Exemples d'applications

- [Démo callback caméra H264 RTSP brut (WPF)](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Blocks%20SDK/WPF/CSharp/RTSP%20RAW%20Camera%20With%20H264%20Callback%20Sample)

#### Plateformes

Windows, macOS, Linux.

## Blocs de sources des plateformes Apple

### Bloc source vidéo iOS

`iOSVideoSourceBlock` fournit la capture vidéo depuis la caméra du périphérique sur les plateformes iOS. Disponible uniquement sur iOS (non sur macOS Catalyst).

#### Informations sur le bloc

Nom : IOSVideoSourceBlock.

| Direction du pin | Type de média | Nombre de pins |
|---------------|:------------------:|:----------:|
| Vidéo en sortie  | Vidéo non compressée | 1          |

#### Énumération des périphériques disponibles

Utilisez `DeviceEnumerator.Shared.VideoSourcesAsync()` pour obtenir la liste des périphériques vidéo disponibles sur iOS. Chaque périphérique est représenté par un objet `VideoCaptureDeviceInfo`.

#### Exemple de pipeline

```mermaid
graph LR;
    IOSVideoSourceBlock-->VideoRendererBlock;
```

#### Exemple de code

```csharp
// créer le pipeline
var pipeline = new MediaBlocksPipeline();

// sélectionner le premier périphérique vidéo disponible
var device = (await DeviceEnumerator.Shared.VideoSourcesAsync())[0];
VideoCaptureDeviceSourceSettings videoSourceSettings = null;
if (device != null)
{
    var formatItem = device.VideoFormats[0];
    if (formatItem != null)
    {
        videoSourceSettings = new VideoCaptureDeviceSourceSettings(device)
        {
            Format = formatItem.ToFormat()
        };
        if (formatItem.FrameRateList.Count > 0)
        {
            videoSourceSettings.Format.FrameRate = formatItem.FrameRateList[0];
        }
    }
}

// créer le bloc source vidéo iOS
var videoSource = new IOSVideoSourceBlock(videoSourceSettings);

// créer le bloc de rendu vidéo
var videoRenderer = new VideoRendererBlock(pipeline, VideoView1);

// connecter les blocs
pipeline.Connect(videoSource.Output, videoRenderer.Input);

// démarrer le pipeline
await pipeline.StartAsync();
```

#### Plateformes

iOS (non disponible sur macOS Catalyst)

---

### Bloc source audio macOS

`SystemAudioSourceBlock`, configuré avec `OSXAudioSourceSettings`, fournit la capture audio depuis les périphériques d'entrée sur les plateformes macOS.

#### Informations sur le bloc

Nom : SystemAudioSourceBlock.

| Direction du pin | Type de média | Nombre de pins |
|---------------|:------------------:|:----------:|
| Audio en sortie  | Audio non compressé | 1          |

#### Énumération des périphériques disponibles

Utilisez `DeviceEnumerator.Shared.AudioSourcesAsync()` pour obtenir la liste des périphériques audio disponibles sur macOS. Chaque périphérique est représenté par un objet `AudioCaptureDeviceInfo`.

#### Exemple de pipeline

```mermaid
graph LR;
    SystemAudioSourceBlock-->AudioRendererBlock;
```

#### Exemple de code

```csharp
// créer le pipeline
var pipeline = new MediaBlocksPipeline();

// sélectionner le premier périphérique audio disponible
var devices = await DeviceEnumerator.Shared.AudioSourcesAsync();
var device = devices.Length > 0 ? devices[0] : null;
OSXAudioSourceSettings audioSourceSettings = null;
if (device != null)
{
    // le constructeur de périphérique enregistre l'unique-id CoreAudio stable et le format énuméré
    audioSourceSettings = new OSXAudioSourceSettings(device);
}

// créer le bloc source audio macOS
var audioSource = new SystemAudioSourceBlock(audioSourceSettings);

// créer le bloc de rendu audio
var audioRenderer = new AudioRendererBlock();

// connecter les blocs
pipeline.Connect(audioSource.Output, audioRenderer.Input);

// démarrer le pipeline
await pipeline.StartAsync();
```

#### Plateformes

macOS (non disponible sur iOS)

---

### Bloc source Blu-Ray

Le `BluRaySourceBlock` lit des flux vidéo, audio et sous-titres optionnels depuis un disque Blu-Ray ou un dossier d'image disque Blu-Ray en décodant le flux `.m2ts` du disque avec l'élément `decodebin3` de GStreamer.

#### Informations sur le bloc

Nom : BluRaySourceBlock.

| Direction du pin | Type de média | Nombre de pins |
| --- | :---: | :---: |
| Vidéo en sortie | Vidéo non compressée | 0 ou 1 |
| Audio en sortie | Audio non compressé | 0 ou 1 |
| Sous-titres en sortie | Sous-titres | 0 ou 1 |

#### Paramètres

| Propriété | Type | Par défaut | Description |
| --- | --- | :---: | --- |
| `Location` | `string` | requis | Chemin du périphérique Blu-Ray ou du dossier d'image disque |
| `Title` | `int` | `-1` | Titre à lire (−1 = titre principal/le plus long) |
| `RenderVideo` | `bool` | `true` | Active le pad de sortie vidéo |
| `RenderAudio` | `bool` | `true` | Active le pad de sortie audio |
| `RenderSubtitle` | `bool` | `false` | Active le pad de sortie sous-titres (ne reçoit aucune donnée : les sous-titres PGS ne sont pas transmis) |
| `AudioStream` | `int` | `-1` | Index du flux audio (−1 = par défaut) |
| `SubtitleStream` | `int` | `-1` | Index du flux de sous-titres (−1 = par défaut ; sans effet, les sous-titres PGS ne sont pas transmis) |

#### Exemple de pipeline

```mermaid
graph LR;
    BluRaySourceBlock -- Vidéo --> VideoRendererBlock;
    BluRaySourceBlock -- Audio --> AudioRendererBlock;
```

#### Exemple de code

```csharp
var pipeline = new MediaBlocksPipeline();

var settings = new BluRaySourceSettings("/dev/sr0")
{
    Title = -1,
    RenderVideo = true,
    RenderAudio = true
};

var source = new BluRaySourceBlock(settings);

var videoRenderer = new VideoRendererBlock(pipeline, VideoView1);
pipeline.Connect(source.VideoOutput, videoRenderer.Input);

var audioRenderer = new AudioRendererBlock();
pipeline.Connect(source.AudioOutput, audioRenderer.Input);

await pipeline.StartAsync();
```

#### Disponibilité

```csharp
bool available = BluRaySourceBlock.IsAvailable();
```

#### Plateformes

Windows, macOS, Linux.

---

### Bloc source DVB

Le `DVBSourceBlock` capture un flux de télévision numérique en direct depuis un adaptateur DVB (DVB-T, DVB-C, DVB-S, DVB-S2 ou ISDB-T). Le bloc accorde le canal spécifié et produit un flux MPEG-TS brut.

#### Informations sur le bloc

Nom : DVBSourceBlock.

| Direction du pin | Type de média | Nombre de pins |
| --- | :---: | :---: |
| Vidéo en sortie | Flux MPEG-TS | 1 |

#### Paramètres

`DVBSourceSettings` contient de nombreux paramètres de syntonisation. Propriétés principales :

| Propriété | Type | Par défaut | Description |
| --- | --- | :---: | --- |
| `AdapterID` | `int` | `0` | Index du périphérique adaptateur DVB |
| `FrontendID` | `int` | `0` | Index du périphérique frontal |
| `DeliverySystem` | `DVBDeliverySystem` | Undefined | DVB-T / DVB-C / DVB-S / DVB-S2 / ISDB-T |
| `Frequency` | `uint` | `0` | Fréquence centrale en Hz (ou kHz pour le satellite) |
| `Pids` | `string` | `"8192"` | Liste de filtres PID (8192 = transport stream complet) |
| `Modulation` | `DVBModulation` | QAM_16 | Schéma de modulation |
| `SymbolRate` | `uint` | `0` | Débit de symboles en kBd (satellite) |
| `BandwidthHZ` | `uint` | `0` | Largeur de bande du canal en Hz (DVB-T) |

D'autres propriétés couvrent l'intervalle de garde, le mode de transmission, la hiérarchie, les taux de code, la configuration LNB, DiSEqC, les paramètres de couches ISDB-T et les délais de syntonisation.

Événements déclenchés pendant la syntonisation : `TuningStart`, `TuningDone`, `TuningFail`.

#### Exemple de pipeline

```mermaid
graph LR;
    DVBSourceBlock-->DecodeBinBlock;
    DecodeBinBlock -- Vidéo --> VideoRendererBlock;
    DecodeBinBlock -- Audio --> AudioRendererBlock;
```

#### Exemple de code

```csharp
var pipeline = new MediaBlocksPipeline();

var settings = new DVBSourceSettings
{
    AdapterID = 0,
    DeliverySystem = DVBDeliverySystem.DVB_T,
    Frequency = 506000000,
    BandwidthHZ = 8000000
};

var dvb = new DVBSourceBlock(settings);
dvb.TuningDone += (s, e) => Console.WriteLine("Syntonisation terminée");

// Décoder le flux MPEG-TS
var decoder = new DecodeBinBlock();
pipeline.Connect(dvb.Output, decoder.Input);

var videoRenderer = new VideoRendererBlock(pipeline, VideoView1);
pipeline.Connect(decoder.VideoOutput, videoRenderer.Input);

await pipeline.StartAsync();
```

#### Disponibilité

```csharp
bool available = DVBSourceBlock.IsAvailable();
```

#### Plateformes

Linux. Sous Windows, les tuners DVB sont pris en charge via BDA par le moteur classique `VideoCaptureCore` de Video Capture SDK .NET (propriété `BDA_Source`).

---

### Bloc source PulseAudio

Le `PulseAudioSourceBlock` capture l'audio depuis un périphérique PulseAudio sous Linux. Il implémente `IAudioVolumeMute` pour le contrôle du volume et de la sourdine en temps réel.

#### Informations sur le bloc

Nom : PulseAudioSourceBlock.

| Direction du pin | Type de média | Nombre de pins |
| --- | :---: | :---: |
| Audio en sortie | Audio non compressé | 1 |

#### Paramètres

| Propriété | Type | Par défaut | Description |
| --- | --- | :---: | --- |
| `Device` | `AudioCaptureDeviceInfo` | — | Périphérique de capture (issu de l'énumérateur de périphériques) |
| `Format` | `AudioCaptureDeviceFormat` | — | Format audio (fréquence d'échantillonnage, canaux, profondeur de bit) |
| `DeviceName` | `string` | `null` | Nom du périphérique PulseAudio (null = défaut système) |
| `ClientName` | `string` | `"VisioForge"` | Nom affiché dans les applications de contrôle audio |
| `ProvideClock` | `bool` | `true` | Fournit une horloge pour le pipeline |

#### Exemple de pipeline

```mermaid
graph LR;
    PulseAudioSourceBlock-->AudioRendererBlock;
```

#### Exemple de code

```csharp
var pipeline = new MediaBlocksPipeline();

// Énumérer les périphériques PulseAudio
var devices = await DeviceEnumerator.Shared.AudioSourcesAsync();
var device = devices[0];
var format = device.Formats[0];

var settings = new PulseAudioSourceSettings(device, format);
var audioSource = new PulseAudioSourceBlock(settings);

// Facultatif : contrôler le volume à l'exécution
audioSource.SetVolume(0.8);

var audioRenderer = new AudioRendererBlock();
pipeline.Connect(audioSource.Output, audioRenderer.Input);

await pipeline.StartAsync();
```

#### Disponibilité

```csharp
bool available = PulseAudioSourceBlock.IsAvailable();
```

#### Plateformes

Linux.

---

### Bloc source Raspberry Pi

Le `RaspberryPiSourceBlock` capture la vidéo depuis le module caméra du Raspberry Pi en utilisant l'élément GStreamer `rpicamsrc`. Il produit de la vidéo encodée H.264 et prend en charge les contrôles de caméra dont la rotation, le retournement et les ajustements d'image.

#### Informations sur le bloc

Nom : RaspberryPiSourceBlock.

| Direction du pin | Type de média | Nombre de pins |
| --- | :---: | :---: |
| Vidéo en sortie | Vidéo H.264 | 1 |

#### Paramètres

| Propriété | Type | Par défaut | Description |
| --- | --- | :---: | --- |
| `CameraNumber` | `int` | `0` | Index de caméra pour les configurations multi-caméras |
| `Width` | `uint` | `1920` | Largeur de capture en pixels |
| `Height` | `uint` | `1080` | Hauteur de capture en pixels |
| `FrameRate` | `VideoFrameRate` | FPS_30 | Fréquence d'images de capture |
| `Bitrate` | `uint` | `17000000` | Débit binaire H.264 en bps |
| `Rotation` | `int` | `0` | Rotation en degrés : 0, 90, 180, 270 |
| `HorizontalFlip` | `bool` | `false` | Retourner l'image horizontalement |
| `VerticalFlip` | `bool` | `false` | Retourner l'image verticalement |
| `Brightness` | `int` | `50` | Luminosité : 0–100 |
| `Contrast` | `int` | `0` | Contraste : −100 à 100 |
| `Saturation` | `int` | `0` | Saturation : −100 à 100 |
| `ISO` | `uint` | `0` | Sensibilité ISO (0 = auto) |
| `ExposureMode` | `string` | `"auto"` | Mode d'exposition (auto, night, sports, etc.) |
| `AWBMode` | `string` | `"auto"` | Mode de balance des blancs automatique |

#### Exemple de pipeline

```mermaid
graph LR;
    RaspberryPiSourceBlock-->H264DecoderBlock;
    H264DecoderBlock-->VideoRendererBlock;
```

#### Exemple de code

```csharp
var pipeline = new MediaBlocksPipeline();

var settings = new RaspberryPiSourceSettings
{
    Width = 1920,
    Height = 1080,
    FrameRate = VideoFrameRate.FPS_30,
    Rotation = 0,
    Bitrate = 17000000
};

var camera = new RaspberryPiSourceBlock(settings);

// Décoder la sortie H.264 avant le rendu
var decoder = new H264DecoderBlock();
pipeline.Connect(camera.Output, decoder.Input);

var videoRenderer = new VideoRendererBlock(pipeline, VideoView1);
pipeline.Connect(decoder.Output, videoRenderer.Input);

await pipeline.StartAsync();
```

#### Disponibilité

```csharp
bool available = RaspberryPiSourceBlock.IsAvailable();
```

#### Plateformes

Linux (Raspberry Pi).

---

### Bloc source fichier basique

Le `BasicFileSourceBlock` lit des données binaires brutes depuis un fichier et les expose sous forme d'un unique pad de sortie. Une étape facultative de détection de type (« type-find ») peut détecter automatiquement le format du flux afin qu'il puisse être connecté à un démultiplexeur ou à un décodeur.

#### Informations sur le bloc

Nom : BasicFileSourceBlock.

| Direction du pin | Type de média | Nombre de pins |
| --- | :---: | :---: |
| Sortie | Auto (données brutes) | 1 |

#### Paramètres

| Paramètre | Type | Par défaut | Description |
| --- | --- | :---: | --- |
| `filename` | `string` | — | Chemin du fichier source |
| `addTypeFind` | `bool` | `false` | Ajoute un élément type-find pour la détection automatique du format |

#### Exemple de pipeline

```mermaid
graph LR;
    BasicFileSourceBlock-->DecodeBinBlock;
    DecodeBinBlock -- Vidéo --> VideoRendererBlock;
```

#### Exemple de code

```csharp
var pipeline = new MediaBlocksPipeline();

// Lire le fichier avec détection automatique du type
var fileSource = new BasicFileSourceBlock("video.ts", addTypeFind: true);

var decoder = new DecodeBinBlock();
pipeline.Connect(fileSource.Output, decoder.Input);

var videoRenderer = new VideoRendererBlock(pipeline, VideoView1);
pipeline.Connect(decoder.VideoOutput, videoRenderer.Input);

await pipeline.StartAsync();
```

#### Disponibilité

```csharp
bool available = BasicFileSourceBlock.IsAvailable();
```

#### Plateformes

Windows, macOS, Linux, Android, iOS.

---

### Bloc source mélangeur personnalisé

Le `CustomMixerSourceBlock` est une source basée sur le push qui accepte des images vidéo et audio fournies en externe via des files d'attente managées, les exposant sous forme de pads de sortie en direct. Il est conçu pour les pipelines de mixage et de composition personnalisés où les images proviennent du code de l'application.

#### Informations sur le bloc

Nom : CustomMixerSourceBlock.

| Direction du pin | Type de média | Nombre de pins |
| --- | :---: | :---: |
| Vidéo en sortie | Vidéo non compressée | 1 |
| Audio en sortie | Audio non compressé | 1 |

#### Paramètres

| Propriété | Type | Par défaut | Description |
| --- | --- | :---: | --- |
| `Width` | `int` | `1920` | Largeur vidéo en pixels |
| `Height` | `int` | `1080` | Hauteur vidéo en pixels |
| `VideoFormat` | `VideoFormatX` | BGRA | Format de pixel vidéo |
| `FrameRate` | `VideoFrameRate` | 30 fps | Fréquence d'images en sortie |
| `AudioFormat` | `AudioFormatX` | S16LE | Format d'échantillon audio |
| `AudioSampleRate` | `int` | `48000` | Fréquence d'échantillonnage audio en Hz |
| `AudioChannels` | `int` | `2` | Nombre de canaux audio |
| `IsLive` | `bool` | `true` | Marquer la source comme live |
| `DoTimestamp` | `bool` | `true` | Horodater automatiquement les tampons poussés |
| `EnableThreadedPush` | `bool` | `true` | Pousser les images depuis un thread dédié |
| `ManagedQueueMaxBuffers` | `int` | `4` | Nombre maximal d'images en file d'attente avant abandon |

#### Événements

- `QueueDropped` — déclenché lorsque la file d'attente managée abandonne un tampon en raison de la backpressure.

#### Exemple de pipeline

```mermaid
graph LR;
    CustomMixerSourceBlock -- Vidéo --> VideoRendererBlock;
    CustomMixerSourceBlock -- Audio --> AudioRendererBlock;
```

#### Exemple de code

```csharp
var pipeline = new MediaBlocksPipeline();

var settings = new CustomMixerSourceSettings
{
    Width = 1280,
    Height = 720,
    FrameRate = VideoFrameRate.FPS_30,
    AudioSampleRate = 48000,
    AudioChannels = 2
};

var mixerSource = new CustomMixerSourceBlock(settings);
mixerSource.QueueDropped += (s, e) => Console.WriteLine("Tampon abandonné");

var videoRenderer = new VideoRendererBlock(pipeline, VideoView1);
pipeline.Connect(mixerSource.VideoOutput, videoRenderer.Input);

await pipeline.StartAsync();
```

#### Disponibilité

```csharp
bool available = CustomMixerSourceBlock.IsAvailable();
```

#### Plateformes

Windows, macOS, Linux, Android, iOS.

---

### Bloc source image vidéo Cairo

Le `ImageVideoSourceCairoBlock` restitue une image statique ou animée (y compris des GIF animés) sous forme de flux vidéo continu via la bibliothèque graphique 2D Cairo. Contrairement à la source d'image standard, la taille de l'image de sortie est spécifiée explicitement via un paramètre de constructeur `Size`.

#### Informations sur le bloc

Nom : ImageVideoSourceCairoBlock.

| Direction du pin | Type de média | Nombre de pins |
| --- | :---: | :---: |
| Vidéo en sortie | Vidéo non compressée | 1 |

#### Paramètres du constructeur

| Paramètre | Type | Description |
| --- | --- | --- |
| `pipeline` | `MediaBlocksPipeline` | Pipeline propriétaire |
| `settings` | `ImageVideoSourceSettings` | Paramètres de la source d'image |
| `videoSize` | `Size` | Dimensions de l'image de sortie en pixels |

#### Paramètres (ImageVideoSourceSettings)

| Propriété | Type | Par défaut | Description |
| --- | --- | :---: | --- |
| `Filename` | `string` | requis | Chemin du fichier image |
| `FrameRate` | `VideoFrameRate` | 10 fps | Fréquence d'images en sortie |
| `IsLive` | `bool` | `false` | Marque la source comme live |
| `NumBuffers` | `int` | `-1` | Nombre d'images à produire (−1 = illimité) |
| `AnimationInfiniteLoop` | `bool` | `true` | Boucler indéfiniment les images animées |

#### Exemple de pipeline

```mermaid
graph LR;
    ImageVideoSourceCairoBlock-->VideoRendererBlock;
```

#### Exemple de code

```csharp
var pipeline = new MediaBlocksPipeline();

var settings = new ImageVideoSourceSettings("image.png")
{
    FrameRate = VideoFrameRate.FPS_30,
    IsLive = true
};

var imageSource = new ImageVideoSourceCairoBlock(pipeline, settings, new Size(1920, 1080));

var videoRenderer = new VideoRendererBlock(pipeline, VideoView1);
pipeline.Connect(imageSource.Output, videoRenderer.Input);

await pipeline.StartAsync();
```

#### Plateformes

Windows, macOS, Linux.

---

### Bloc source universel Mini

Le `UniversalSourceBlockMini` est une variante légère de `UniversalSourceBlock` utilisant les mêmes `UniversalSourceSettings`. Il s'appuie sur un pipeline interne simplifié, adapté aux environnements à faibles ressources ou aux scénarios où la surcharge du moteur de décodage complet n'est pas souhaitable.

#### Informations sur le bloc

Nom : UniversalSourceBlockMini.

| Direction du pin | Type de média | Nombre de pins |
| --- | :---: | :---: |
| Vidéo en sortie | Vidéo non compressée | 0 ou 1 |
| Audio en sortie | Audio non compressé | 0 ou 1 |
| Sous-titres en sortie | Sous-titres | 0 ou 1 |

#### Paramètres

Utilise `UniversalSourceSettings` — la même classe que `UniversalSourceBlock`.

| Propriété | Type | Par défaut | Description |
| --- | --- | :---: | --- |
| `URI` | `Uri` | requis | URI de la source multimédia |
| `RenderVideo` | `bool` | `true` | Active la sortie vidéo |
| `RenderAudio` | `bool` | `true` | Active la sortie audio |
| `RenderSubtitle` | `bool` | `false` | Active la sortie sous-titres |
| `StartPosition` | `TimeSpan?` | `null` | Position de début de lecture |
| `StopPosition` | `TimeSpan?` | `null` | Position d'arrêt de lecture |

#### Exemple de pipeline

```mermaid
graph LR;
    UniversalSourceBlockMini -- Vidéo --> VideoRendererBlock;
    UniversalSourceBlockMini -- Audio --> AudioRendererBlock;
```

#### Exemple de code

```csharp
var pipeline = new MediaBlocksPipeline();

var settings = await UniversalSourceSettings.CreateAsync(new Uri("file:///video.mp4"));
var source = new UniversalSourceBlockMini(settings);

var videoRenderer = new VideoRendererBlock(pipeline, VideoView1);
pipeline.Connect(source.VideoOutput, videoRenderer.Input);

var audioRenderer = new AudioRendererBlock();
pipeline.Connect(source.AudioOutput, audioRenderer.Input);

await pipeline.StartAsync();
```

#### Disponibilité

```csharp
bool available = UniversalSourceBlockMini.IsAvailable();
```

#### Plateformes

Windows, macOS, Linux, Android, iOS.

---

### Bloc source universel V2

`UniversalSourceBlockV2` et `UniversalSourceSettingsV2` sont des alias obsolètes du [Bloc source universel](#bloc-source-universel) et de `UniversalSourceSettings`, et seront supprimés en mars 2027. Remplacez `UniversalSourceBlockV2` par `UniversalSourceBlock` et `UniversalSourceSettingsV2` par `UniversalSourceSettings` ; passez `sslStrict: true` à `UniversalSourceSettings.CreateAsync` pour conserver la vérification du certificat que `UniversalSourceSettingsV2` effectue par défaut : régler la propriété `SSLStrict` après coup laisse la lecture des informations du média sans elle.

## Blocs de sources spécifiques à Android

### Bloc source de caméra USB (UVC) { #usb-uvc-camera-source-block }

AndroidUVCSourceBlock capture la vidéo d'une caméra USB (UVC) branchée en OTG sur un appareil Android — une webcam, un dongle de capture ou un endoscope. La [source vidéo système](#system-video-source) ne peut pas atteindre une telle caméra : Android n'expose les caméras USB via Camera2 que sur les appareils dont le fabricant fournit l'External Camera HAL, et de nombreux téléphones populaires n'en disposent pas. Ce bloc lit les images via un pont natif libusb/libuvc intégré, il fonctionne donc indépendamment du HAL du fabricant.

`AndroidUVCSourceSettings` peut aussi être affecté à `VideoCaptureCoreX.Video_Source`, ce qui donne à la caméra les sorties, les effets et les captures d'image du moteur sans assembler de pipeline à la main. `AndroidUVCDevices.GetModes()` énumère les résolutions, fréquences d'images et formats qu'une caméra annonce dans un format que ce bloc sait diffuser.

Pour une procédure complète couvrant les autorisations, la sélection du mode et la gestion des déconnexions, consultez [Capture depuis une caméra USB sur Android](../../general/guides/android-usb-camera.md).

#### Informations sur le bloc

Nom : AndroidUVCSourceBlock.

| Direction du pin | Type de média        | Nombre de pins |
|------------------|:--------------------:|:--------------:|
| Sortie vidéo     | Vidéo non compressée | 1              |

#### Paramètres

`AndroidUVCSourceSettings` sélectionne l'appareil et le format demandé.

| Propriété   | Type        | Défaut  | Description                                         |
|-------------|-------------|---------|-----------------------------------------------------|
| `Device`    | `UsbDevice` | -       | La caméra USB à utiliser. Obligatoire.              |
| `Width`     | `int`       | 1280    | Largeur d'image demandée, en pixels.                |
| `Height`    | `int`       | 720     | Hauteur d'image demandée, en pixels.                |
| `FrameRate` | `VideoFrameRate` | 30 | Fréquence d'images demandée. Les fréquences fractionnaires comme 29,97 sont appariées exactement. |
| `Format` | `AndroidUVCFrameFormat` | `Unknown` | Format d'image préféré. `Unknown` laisse le SDK choisir, ce qui privilégie le MJPEG. Renseignez-le pour diffuser un mode non compressé que le choix par défaut écarterait. |

#### Prérequis

- **Android 9 (niveau d'API 28) ou une version ultérieure.** Vérifiez à l'exécution avec `AndroidUVCDevices.IsSupportedPlatform()`.
- **`android.permission.CAMERA`, déclarée et accordée à l'exécution** — Android refuse de confier un périphérique vidéo USB à une application qui ne la détient pas, même si l'API Camera2 n'est jamais utilisée.
- **L'autorisation pour le périphérique USB lui-même**, obtenue via `AndroidUVCDevices.RequestPermissionAsync`.
- `android.hardware.usb.host` déclaré dans `AndroidManifest.xml`.

#### Énumérer les appareils disponibles

Utilisez `AndroidUVCDevices.FindCameras()` pour lister les caméras USB branchées. La méthode renvoie les objets `UsbDevice` qui exposent une interface vidéo UVC ; `AndroidUVCSourceBlock.GetDevices()` est un raccourci équivalent. `AndroidUVCDevices.IsCamera(UsbDevice)` teste un appareil unique, et `AndroidUVCDevices.HasPermission(UsbDevice)` indique si l'accès a déjà été accordé.

#### Exemple de pipeline

```mermaid
graph LR;
    AndroidUVCSourceBlock-->VideoRendererBlock;
```

#### Exemple de code

Ces types ne sont compilés que pour le framework cible Android : dans un projet multicible, ce code doit figurer dans un fichier propre à Android ou dans un bloc `#if ANDROID`.

```csharp
using VisioForge.Core.GStreamer.Android.UVC;
using VisioForge.Core.MediaBlocks;
using VisioForge.Core.MediaBlocks.Sources;
using VisioForge.Core.MediaBlocks.VideoRendering;
using VisioForge.Core.Types;
using VisioForge.Core.Types.X.Sources.AndroidUVC;

// lister les caméras USB branchées
var cameras = AndroidUVCDevices.FindCameras();
if (cameras.Count == 0)
{
    return;
}

var camera = cameras[0];

// demander à l'utilisateur l'accès à cet appareil
if (!await AndroidUVCDevices.RequestPermissionAsync(camera))
{
    return;
}

// créer le pipeline
var pipeline = new MediaBlocksPipeline();

// le flux se termine lorsque la caméra est débranchée
pipeline.OnStop += Pipeline_OnStop;

var settings = new AndroidUVCSourceSettings
{
    Device = camera,
    Width = 1280,
    Height = 720,
    FrameRate = new VideoFrameRate(30),
};

// créer le bloc source de caméra USB
var videoSource = new AndroidUVCSourceBlock(settings);

// créer le bloc de rendu vidéo
var videoRenderer = new VideoRendererBlock(pipeline, VideoView1) { IsSync = false };

// connecter les blocs
pipeline.Connect(videoSource.Output, videoRenderer.Input);

// démarrer le pipeline
await pipeline.StartAsync();
```

#### Remarques

`AndroidUVCSourceBlock.IsAvailable()` indique si la capture USB est possible du tout sur l'appareil courant — la version d'Android est suffisamment récente, les éléments dont tout mode a besoin sont présents et le pont natif se charge. La méthode ne teste pas `jpegdec`, dont seul un mode MJPEG a besoin, et ne vérifie pas si une caméra est branchée ; utilisez `GetDevices()` pour cela.

La résolution et la fréquence d'images demandées sont mises en correspondance avec les modes annoncés par la caméra plutôt qu'imposées à celle-ci. La résolution la plus proche en nombre de pixels l'emporte, le MJPEG est préféré aux formats non compressés, et la fréquence d'images la plus proche est choisie en dernier. Un écart produit un avertissement, pas une erreur. Le SDK journalise le mode retenu sous la forme `USB camera ready: WxH@fps FORMAT` : consultez cette ligne dans logcat si le format exact importe.

Sur le lien USB High Speed que fournissent la plupart des téléphones, le MJPEG est le seul choix réaliste. Une caméra qui annonce du 1080p30 en MJPEG atteint généralement environ 5 images par seconde en non compressé à la même résolution, et les modes 4K sont le plus souvent totalement absents des descripteurs.

Débrancher la caméra met fin au flux : le pipeline déclenche `OnStop` au lieu de se figer silencieusement. Le moteur de rendu continue d'afficher la dernière image reçue, et une caméra retirée en pleine image en livre une endommagée : effacez ou masquez donc votre aperçu à la fin du flux.

Un seul processus peut diffuser depuis une caméra UVC à la fois. Si une autre application détient l'appareil, `StartAsync` échoue.

#### Plateformes

Android.
