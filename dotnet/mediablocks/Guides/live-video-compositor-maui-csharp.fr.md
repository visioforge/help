---
title: "Live Video Compositor dans .NET MAUI : studio mobile"
description: "Créez un studio mobile en direct en C# avec .NET MAUI : caméra, clip en image dans l'image, logo, enregistrement MP4 et diffusion RTMP ou YouTube."
sidebar_label: Studio en direct mobile (MAUI)
tags:
  - Media Blocks SDK
  - .NET
  - MAUI
  - Android
  - iOS
  - macOS
  - Live Video Compositor
  - RTMP
  - YouTube
  - C#
primary_api_classes:
  - LiveVideoCompositor
  - LiveVideoCompositorSettings
  - SystemVideoSourceBlock
  - LVCVideoAudioInput
  - OverlayManagerImage
  - MP4OutputBlock
  - YouTubeOutputBlock
---

# Live Video Compositor dans .NET MAUI

[Media Blocks SDK .NET](https://www.visioforge.com/media-blocks-sdk-net){ .md-button .md-button--primary target="_blank" }

Ce guide construit un petit studio en direct pour téléphone avec le [Live Video Compositor](../LiveVideoCompositor/index.md)
(LVC) et .NET MAUI : la caméra du téléphone remplit l'image, un clip vidéo est lu en image dans l'image dans un coin,
un logo est posé par-dessus, et le résultat est enregistré dans un fichier MP4 et diffusé vers un serveur RTMP ou
YouTube en même temps. Le même code C# fonctionne sur Android, iOS, macOS et Windows.

![LVC Mobile Studio sur un iPhone : Big Buck Bunny remplace la caméra et remplit l'image en portrait, un clip de Sintel est lu en image dans l'image dans le coin inférieur droit, le logo VisioForge est dans le coin supérieur gauche et le sélecteur de mélangeur sur CPU et les boutons Stop, Add clip, Record et Go live sont sous l'aperçu](live-video-compositor-maui-csharp.webp)

```mermaid
graph LR;
    Camera[Caméra du téléphone]-->Mixer[Mélangeur LVC];
    Clip[Clip vidéo]-->Mixer;
    Mic[Microphone]-->Mixer;
    Logo[Logo en superposition]-->Mixer;
    Mixer-->Preview[Aperçu VideoView];
    Mixer-->MP4[Enregistrement MP4];
    Mixer-->RTMP[RTMP / YouTube];
```

Le compositeur mélange toutes les entrées en une seule image de programme. L'aperçu, l'enregistrement et la diffusion
sont des sorties de cette image : chacune démarre et s'arrête indépendamment, et aucune ne redémarre la caméra.

## Prérequis

- Un projet .NET MAUI avec les cibles `net10.0-android`, `net10.0-ios` et `net10.0-maccatalyst`, plus
  `net10.0-windows10.0.19041.0` sous Windows. Android 9 (API 28) ou ultérieur ; iOS 18 et Mac Catalyst 18.2 ou
  ultérieurs.
- Paquets NuGet : `VisioForge.DotNet.MediaBlocks`, `VisioForge.DotNet.Core.UI.MAUI` pour le contrôle `VideoView`, et
  le redist de chaque plateforme : `VisioForge.CrossPlatform.Core.Android`, `VisioForge.CrossPlatform.Core.iOS`,
  `VisioForge.CrossPlatform.Core.macOS`, et `VisioForge.CrossPlatform.Core.Windows.x64` avec
  `VisioForge.CrossPlatform.Libav.Windows.x64`. Le [guide d'installation MAUI](../../install/maui.md) montre le
  fichier de projet et la configuration de `MauiProgram`.
- Un serveur RTMP pour la diffusion : YouTube Live, ou tout serveur qui accepte le RTMP, comme MediaMTX sur votre
  réseau.

[Téléchargez la version d'essai gratuite](https://www.visioforge.com/media-blocks-sdk-net?from=lvc-maui-guide#download)
pour exécuter la démo sans licence.

## Étape 1 : demander la caméra et le microphone

Android n'accorde rien de lui-même. Déclarez les deux autorisations dans `Platforms/Android/AndroidManifest.xml` :

```xml
<uses-permission android:name="android.permission.CAMERA" />
<uses-permission android:name="android.permission.RECORD_AUDIO" />
```

puis demandez-les à l'exécution, avant le premier démarrage :

```csharp
await Permissions.RequestAsync<Permissions.Camera>();
await Permissions.RequestAsync<Permissions.Microphone>();
```

iOS et macOS interrogent l'utilisateur à la première capture, avec le texte de `NSCameraUsageDescription` et de
`NSMicrophoneUsageDescription` dans `Info.plist`. Diffuser vers un serveur du réseau local demande aussi
`NSLocalNetworkUsageDescription` sur iOS et macOS. Le système demande l'accès à la première connexion, et cette
première tentative échoue avec `No route to host` ; une fois l'accès autorisé, relancez la diffusion.

## Étape 2 : créer le compositeur à la forme de la caméra

La caméra d'un téléphone livre ses images tournées selon l'écran : en portrait, l'image est plus haute que large.
L'image de programme reprend la taille redressée de la caméra : un téléphone tenu droit enregistre et diffuse une
vidéo en portrait.

```csharp
// La caméra arrière d'un téléphone, la première caméra partout ailleurs.
var cameras = await DeviceEnumerator.Shared.VideoSourcesAsync();
var camera = cameras.FirstOrDefault(d => d.Facing == VideoCaptureDeviceFacing.Back) ?? cameras.FirstOrDefault();

var format = camera.GetHDVideoFormatAndFrameRate(out var frameRate);
var cameraSettings = new VideoCaptureDeviceSourceSettings(camera) { Format = format.ToFormat() };
cameraSettings.Format.FrameRate = frameRate;

// La caméra d'un téléphone livre les images tournées selon l'écran : en portrait, largeur et hauteur s'échangent.
var rotation = camera.CalculateVideoRotation();
var portrait = rotation == 90 || rotation == 270;
#if IOS && !MACCATALYST
portrait = cameraSettings.Orientation == IOSVideoSourceOrientation.Portrait
    || cameraSettings.Orientation == IOSVideoSourceOrientation.PortratUpsideDown;
#endif
_width = portrait ? cameraSettings.Format.Height : cameraSettings.Format.Width;
_height = portrait ? cameraSettings.Format.Width : cameraSettings.Format.Height;

var settings = new LiveVideoCompositorSettings(_width, _height, VideoFrameRate.FPS_30)
{
#if IOS || MACCATALYST
    // Sur Apple, Metal est le mélangeur par défaut et le plus rapide (voir la FAQ).
    MixerType = LVCMixerType.Metal,
#else
    MixerType = LVCMixerType.OpenGL,
#endif
    AudioEnabled = true,

    // Le VideoView MAUI de la page affiche le programme.
    VideoView = videoView.GetVideoView()
};

_compositor = new LiveVideoCompositor(settings);
```

`GetHDVideoFormatAndFrameRate` choisit le format 720p de la caméra, ou le plus proche en dessous. `MixerType` est le
moteur du compositeur : `OpenGL` compose sur le GPU et est le mélangeur par défaut sous Android ; `Metal` compose sur le GPU
via Metal et est le mélangeur par défaut et le plus rapide sous iOS, iPadOS, macOS et Mac Catalyst (voir la FAQ) ;
`CPU` fonctionne sur toutes les plateformes ; `D3D11` est une option de plus sous Windows.

## Étape 3 : ajouter la caméra et le microphone

La caméra est une entrée plein cadre ; le microphone, une entrée audio dans son propre format par défaut.

```csharp
var cameraInfo = new VideoFrameInfoX(_width, _height, frameRate);
_camera = new SystemVideoSourceBlock(cameraSettings);
var cameraInput = new LVCVideoInput("Camera", _compositor, _camera, cameraInfo,
    new Rect(0, 0, _width, _height), autostart: true);
await _compositor.Input_AddAsync(cameraInput);

var microphone = (await DeviceEnumerator.Shared.AudioSourcesAsync()).FirstOrDefault(d => !d.IsLoopback);
if (microphone != null)
{
    var audioFormat = microphone.GetDefaultFormat();
    var microphoneInput = new LVCAudioInput("Microphone", _compositor,
        new SystemAudioSourceBlock(microphone.CreateSourceSettings(audioFormat)),
        new AudioInfoX(audioFormat.Format, audioFormat.SampleRate, audioFormat.Channels), autostart: true);
    await _compositor.Input_AddAsync(microphoneInput);
}
```

Conservez `_camera` : l'étape 7 la met en pause et la reprend sur Android.

## Étape 4 : poser un logo par-dessus

Un `OverlayManagerImage` dessine une image bitmap sur l'image de programme, au-dessus de toutes les entrées. La démo
embarque `logo.png` comme ressource brute MAUI (`Resources/Raw`) :

```csharp
using (var stream = await FileSystem.OpenAppPackageFileAsync("logo.png"))
{
    _logoBitmap = SKBitmap.Decode(stream);
    _logo = new OverlayManagerImage(_logoBitmap, 24, 24);
}

_compositor.Video_Overlay_Add(_logo);

await _compositor.StartAsync();
```

La superposition peut être ajoutée avant ou après `StartAsync`, et retirée avec `Video_Overlay_Remove(_logo)`. Le
bitmap reste le vôtre : libérez-le après le compositeur. Le
[guide des habillages graphiques](live-video-overlays-csharp.md) montre du texte, des horloges et des superpositions
animées avec le même gestionnaire.

## Étape 5 : lire un clip en image dans l'image

Un fichier vidéo choisi par l'utilisateur devient une deuxième entrée vidéo, large d'un tiers de l'image, dans le coin
inférieur droit.

```csharp
var file = await FilePicker.PickAsync(new PickOptions { FileTypes = FilePickerFileType.Videos });

#if IOS && !MACCATALYST
var clipSettings = await UniversalSourceSettings.CreateAsync(Foundation.NSUrl.FromFilename(file.FullPath));
#else
var clipSettings = await UniversalSourceSettings.CreateAsync(file.FullPath);
#endif
var info = clipSettings.GetInfo();
var videoInfo = info.GetVideoInfo();

var width = _width / 3;
var height = width * videoInfo.Height / videoInfo.Width;
var rect = new Rect(_width - 24 - width, _height - 24 - height, _width - 24, _height - 24);

// live: false laisse le fichier se décoder à son rythme, synchronisé sur l'horloge du compositeur.
var clip = new LVCVideoAudioInput("Clip", _compositor, new UniversalSourceBlock(clipSettings),
    videoInfo, info.GetAudioInfo(), rect, autostart: true, live: false)
{
    ZOrder = 1
};

// Relance le clip à sa fin.
clip.Pipeline.Loop = true;

await _compositor.Input_AddAsync(clip);
```

`ZOrder = 1` garde le clip au-dessus de la caméra. Le son du clip est mélangé au microphone.

## Étape 6 : enregistrer et passer en direct à la fois

L'enregistrement et la diffusion sont deux sorties de plus. Chacune s'ajoute pendant que le compositeur tourne et se
retire séparément ; retirer la sortie MP4 finalise le fichier pendant que la diffusion continue.

```csharp
// Les encodeurs H.264 et AAC de la plateforme : MediaCodec sur Android, VideoToolbox sur iOS et macOS.
var file = Path.Combine(folder, $"lvc_{DateTime.Now:yyyyMMdd_HHmmss}.mp4");
var recording = new LVCVideoAudioOutput("MP4", _compositor,
    new MP4OutputBlock(new MP4SinkSettings(file), H264EncoderBlock.GetDefaultSettings(), AACEncoderBlock.GetDefaultSettings()),
    autostart: false);
await _compositor.Output_AddAsync(recording, start: true);

// Une clé de diffusion YouTube, ou l'URL complète rtmp:// ou rtmps:// de n'importe quel serveur.
var live = new LVCVideoAudioOutput("Live", _compositor,
    new YouTubeOutputBlock(new YouTubeSinkSettings("rtmp://192.168.1.45:1935/live/phone"),
        H264EncoderBlock.GetDefaultSettings(), AACEncoderBlock.GetDefaultSettings()),
    autostart: false);
await _compositor.Output_AddAsync(live, start: true);
```

```csharp
// Arrêter l'enregistrement : le fichier MP4 est finalisé, la diffusion continue.
await _compositor.Output_RemoveAsync(recording.ID);
```

`YouTubeSinkSettings` accepte une simple clé de diffusion pour YouTube, ou l'URL complète de n'importe quel serveur
RTMP. Sur Android, la démo enregistre dans le dossier Movies de l'application
(`GetExternalFilesDir(Environment.DirectoryMovies)`), visible par USB ; sur iOS, dans Documents, que l'application
Fichiers affiche une fois `UIFileSharingEnabled` et `LSSupportsOpeningDocumentsInPlace` définis dans `Info.plist`.

## Étape 7 : garder la caméra pendant une pause sur Android

Android retire la caméra à une application qui passe en arrière-plan, et le sélecteur de fichiers de l'étape 5 l'y
envoie. Libérez la caméra à la pause et rouvrez-la à la reprise ; pendant ce temps, le compositeur, l'enregistrement
et la diffusion continuent de tourner.

```csharp
#if ANDROID
Window.Deactivated += (s, e) => _camera?.OnPause();
Window.Activated += (s, e) => _camera?.OnResume();
#endif
```

`OnResume` appelé sur le thread de l'interface ouvre la caméra sur un thread d'arrière-plan et rend la main aussitôt ;
une caméra qui ne s'ouvre pas est signalée par l'événement `OnError` du compositeur.

## Étape 8 : arrêter

`StopAsync` arrête toutes les entrées et sorties et finalise un enregistrement encore en cours. Libérez le bitmap du
logo après le compositeur.

```csharp
await _compositor.StopAsync();
await _compositor.DisposeAsync();
_compositor = null;

_logo.Dispose();
_logoBitmap.Dispose();
```

## Démos

- **[LVC Mobile Studio](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Blocks%20SDK/MAUI/LVC%20Mobile%20Studio)** (MAUI) : l'application de ce guide : caméra, clip en image dans l'image, logo, enregistrement et diffusion RTMP ou YouTube sur Android, iOS, macOS et Windows.
- **[Live Video Compositor](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Blocks%20SDK/MAUI/Live%20Video%20Compositor)** (MAUI) : une caméra, un fichier et une capture d'écran mélangés dans un aperçu.
- **[Live Video Compositor Demo](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Blocks%20SDK/WPF/CSharp/Live%20Video%20Compositor%20Demo)** (WPF) : tous les types de source et de sortie du LVC sur le bureau.

Vidéo de la capture d'écran : [*Big Buck Bunny*](https://peach.blender.org/), (c) Blender Foundation,
[CC BY 3.0](https://creativecommons.org/licenses/by/3.0/).

## FAQ

### Quel mélangeur utiliser sur un téléphone ?

Sous Android, l'un ou l'autre ; `OpenGL` est le mélangeur par défaut. Sur un Samsung Galaxy M55 (Android 14) avec
une image portrait de 720x1280, les mélangeurs OpenGL et CPU ont tenu 30 i/s avec la caméra, un clip en image dans
l'image, le logo, un enregistrement MP4 et une diffusion RTMP en cours.

Sous iOS, `Metal`, le mélangeur par défaut. Sur un iPhone 12 Pro Max avec la même image de 720x1280, le mélangeur
Metal a tenu 30 i/s avec la caméra, le clip, le logo, un enregistrement MP4 et une diffusion RTMP en cours ; le
mélangeur OpenGL a donné 8 à 20 i/s. Sur un iPhone 16 Pro, les mélangeurs Metal et CPU ont tenu 30 i/s avec tout en
marche.

Sous macOS, n'importe lequel ; `Metal` est le mélangeur par défaut. Sur un MacBook Pro M4 Pro (macOS 27) avec une
image de 1280x720, les mélangeurs Metal, CPU et OpenGL ont tenu 30 i/s avec la caméra, le logo, le clip, un
enregistrement MP4 et une diffusion RTMP en même temps.

### En quoi est-ce différent d'une diffusion avec OBS Studio ?

OBS Studio est une application de bureau et n'a pas de version mobile. Ici, le mélange, l'enregistrement et la
diffusion sont des appels d'API dans votre propre application MAUI : vos boutons et votre mise en page, et le même code
sur un téléphone, une tablette et un ordinateur de bureau.

### Puis-je diffuser sur YouTube et enregistrer en même temps ?

Oui : l'étape 6 ajoute les deux comme sorties d'un même compositeur. La vidéo est encodée une fois par sortie, donc un
enregistrement et une diffusion utilisent deux sessions de l'encodeur matériel ; le Galaxy M55 de la question
précédente a fait tourner les deux à 30 i/s.

### Comment tester la diffusion sans compte YouTube ?

Lancez [MediaMTX](https://github.com/bluenviron/mediamtx) sur un ordinateur du même réseau et diffusez vers
`rtmp://<IP de l'ordinateur>:1935/live/phone`. Ouvrez `rtmp://<IP de l'ordinateur>:1935/live/phone` dans VLC ou
vérifiez-le avec `ffprobe` pour voir le flux.

### La diffusion peut-elle être en paysage ?

Tenez le téléphone à l'horizontale avant **Start** : l'image de programme reprend la taille redressée de la caméra à
la création du compositeur, donc un téléphone en paysage diffuse en 1280x720.

## Voir aussi

- [Référence du Live Video Compositor](../LiveVideoCompositor/index.md)
- [Studio de diffusion en direct en C#](live-streaming-studio-csharp.md)
- [Habillages graphiques et superpositions vidéo en direct en C#](live-video-overlays-csharp.md)
- [Contrôles de caméra mobile en C#](mobile-camera-controls-csharp.md)
