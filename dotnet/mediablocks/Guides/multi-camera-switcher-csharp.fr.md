---
title: "Guide d'un mélangeur multicaméra en direct en C# et .NET"
description: "Créez un mélangeur multicaméra en direct en C# : caméras NDI, RTSP et DeckLink en multiview, coupe avec l'audio qui suit, sortie SDI et MP4."
sidebar_label: Mélangeur multicaméra
tags:
  - Media Blocks SDK
  - .NET
  - Windows
  - Live Video Compositor
  - NDI
  - RTSP
  - DeckLink
  - C#
primary_api_classes:
  - LiveVideoCompositor
  - LVCVideoAudioInput
  - VideoMixerStream
  - DecklinkVideoAudioSinkBlock
  - MP4OutputBlock
---

# Mélangeur multicaméra en C# .NET

[Media Blocks SDK .NET](https://www.visioforge.com/media-blocks-sdk-net){ .md-button .md-button--primary target="_blank" }

Ce guide construit un mélangeur en direct sur le [Live Video Compositor](../LiveVideoCompositor/index.md) (LVC) :
jusqu'à quatre caméras - des émetteurs NDI, des caméras RTSP et une entrée DeckLink -, chacune dans sa propre vignette
du multiview, et l'une d'elles à l'antenne. Un clic sur une vignette coupe vers cette caméra, et son audio suit la
coupe. Le programme part en même temps vers une sortie SDI DeckLink, les haut-parleurs et un fichier MP4, et une caméra
qui disparaît du réseau garde sa dernière image au lieu de clignoter en noir. C'est le multiview et le programme d'un
mélangeur matériel, ou du mode studio d'OBS Studio, dans votre propre application C#.

![La Multi-Camera Switcher Demo : quatre vignettes de caméras RTSP à gauche - une vue aérienne d'un parking et d'une autoroute, le hall principal de Grand Central, la circulation par une nuit de pluie et une intersection animée - et la caméra 2 à l'antenne à droite, avec un cadre rouge de tally ; la sortie programme SDI est réglée sur DeckLink Duo (2)](multi-camera-switcher-csharp.webp)

```mermaid
graph LR;
    NDI[Caméras NDI]-->Mixer[Mixeur LVC];
    RTSP[Caméra RTSP]-->Mixer;
    SDIIn[Entrée DeckLink]-->Mixer;
    NDI-->Tiles[Vignettes du multiview];
    RTSP-->Tiles;
    SDIIn-->Tiles;
    Mixer-->Program[Vue programme];
    Mixer-->SDIOut[Sortie SDI DeckLink];
    Mixer-->MP4[Enregistrement MP4];
    Mixer-->Speakers[Haut-parleurs];
```

Chaque caméra est une entrée plein cadre d'un seul compositeur. La coupe ne reconstruit rien : elle rend la caméra
choisie opaque et les autres transparentes, elle est donc instantanée, et toutes les sorties - SDI, enregistrement,
aperçu - basculent ensemble.

## Prérequis

- Windows 10 ou 11 et un projet WPF ; la démo cible `net10.0-windows`.
- Paquets NuGet : `VisioForge.DotNet.MediaBlocks`, `VisioForge.CrossPlatform.Core.Windows.x64` et
  `VisioForge.CrossPlatform.Libav.Windows.x64`.
- Caméras : toute combinaison d'émetteurs NDI sur le réseau, de caméras RTSP et d'entrées Blackmagic DeckLink. Pour la
  sortie SDI, une carte DeckLink dotée d'une sortie (avec le pilote Desktop Video installé).

[Téléchargez la version d'essai gratuite](https://www.visioforge.com/media-blocks-sdk-net?from=multi-camera-switcher-guide#download)
pour lancer la démo sans licence.

## Étape 1 : créer le compositeur

Un compositeur 1920x1080 à 25 i/s avec audio, l'audio du programme sur les haut-parleurs par défaut et un moniteur
programme. La fréquence d'images correspond au mode SDI de l'étape 4.

```csharp
var settings = new LiveVideoCompositorSettings(1920, 1080, VideoFrameRate.FPS_25)
{
    AudioEnabled = true,

    // L'audio du programme sur les haut-parleurs par défaut.
    AudioOutput = new AudioRendererBlock(),

    // Une caméra qui cesse d'envoyer garde sa dernière image 30 secondes, puis passe au noir.
    InputFrameHoldTimeout = TimeSpan.FromSeconds(30)
};

_compositor = new LiveVideoCompositor(settings);

// Le moniteur programme : la sortie composée.
await _compositor.Output_AddAsync(new LVCVideoViewOutput("Program", _compositor, ProgramView, autostart: true));
```

`InputFrameHoldTimeout` est expliqué à l'étape 6.

## Étape 2 : ajouter les caméras et le multiview

Chaque caméra est une entrée plein cadre. Sa propriété `VideoView` affiche l'image propre de la caméra dans une
vignette du multiview, avant le mixeur, si bien que chaque vignette reste en direct quelle que soit la caméra à
l'antenne.

Un émetteur NDI et une caméra RTSP indiquent eux-mêmes leur format : `NDISourceSettings.CreateAsync` et
`RTSPSourceSettings.CreateAsync` le lisent dans le flux. Une caméra qui envoie de l'audio devient une
`LVCVideoAudioInput`, une caméra sans audio une `LVCVideoInput`.

```csharp
// Un émetteur NDI trouvé sur le réseau.
var ndiSources = await DeviceEnumerator.Shared.NDISourcesAsync();
var ndi = await NDISourceSettings.CreateAsync(new ContextX(), ndiSources[0]);
var camera1 = CreateInput("Camera 1", new NDISourceBlock(ndi), ndi.GetInfo(), View1);

// Une caméra RTSP.
var rtsp = await RTSPSourceSettings.CreateAsync(new Uri("rtsp://192.168.1.45:8554/camera"), null, null, audioEnabled: true);
var camera2 = CreateInput("Camera 2", new RTSPSourceBlock(rtsp), rtsp.GetInfo(), View2);
```

```csharp
// Le format d'une caméra réseau est lu dans le flux lui-même. Une caméra avec audio devient une entrée vidéo et audio.
private LVCInput CreateInput(string name, MediaBlock source, MediaFileInfo info, VideoView preview)
{
    if (info == null || info.VideoStreams.Count == 0)
    {
        Log($"{name}: the source sends no video.");
        source.Dispose();
        return null;
    }

    if (info.AudioStreams.Count > 0)
    {
        return new LVCVideoAudioInput(name, _compositor, source, info.GetVideoInfo(), info.GetAudioInfo(), FullFrame, autostart: true)
        {
            VideoView = preview
        };
    }

    return new LVCVideoInput(name, _compositor, source, info.GetVideoInfo(), FullFrame, autostart: true)
    {
        VideoView = preview
    };
}
```

Une entrée DeckLink fonctionne dans le mode que vous choisissez. Son audio embarqué est la moitié audio du même
sous-périphérique : associez les deux par `PersistentID`, car les numéros de périphérique des listes vidéo et audio ne
concordent pas toujours.

```csharp
var mode = DecklinkMode.HD1080p25;
var video = new DecklinkVideoSourceSettings(device) { Mode = mode };

var audioDevice = (await DeviceEnumerator.Shared.DecklinkAudioSourcesAsync()).FirstOrDefault(x => x.PersistentID == device.PersistentID);
var audio = audioDevice != null ? new DecklinkAudioSourceSettings(audioDevice) : new DecklinkAudioSourceSettings(device.DeviceNumber);

mode.GetVideoInfoFromMode(out var width, out var height, out var frameRate);
var audioInfo = new AudioInfoX(audio.Format.ToFormat(), audio.SampleRate, (int)audio.Channels);

var camera3 = new LVCVideoAudioInput("Camera 3", _compositor, new DecklinkVideoAudioSourceBlock(video, audio),
    new VideoFrameInfoX(width, height, frameRate), audioInfo, FullFrame, autostart: true)
{
    VideoView = View3
};
```

`device` est l'un des éléments de `await DeviceEnumerator.Shared.DecklinkVideoSourcesAsync()`. Ajoutez chaque caméra
avec `Input_AddAsync` avant `StartAsync`, puis démarrez le compositeur. `Input_AddAsync` attend le type propre de
l'entrée et `CreateInput` renvoie la classe de base commune `LVCInput` : une petite méthode d'aide la reconvertit :

```csharp
// Input_AddAsync a une surcharge par type d'entrée : une caméra typée LVCInput est reconvertie dans son propre type.
private Task<bool> AddInputAsync(LVCInput input)
{
    return input is LVCVideoAudioInput videoAudio
        ? _compositor.Input_AddAsync(videoAudio)
        : _compositor.Input_AddAsync((LVCVideoInput)input);
}
```

```csharp
// _cameras, un champ LVCInput[4], garde les caméras acceptées ; Cut, à l'étape 3, bascule entre elles.
var cameras = new[] { camera1, camera2, camera3 };
for (var i = 0; i < cameras.Length; i++)
{
    // null : la source n'a envoyé aucune vidéo (CreateInput l'a journalisé).
    if (cameras[i] == null)
    {
        continue;
    }

    if (await AddInputAsync(cameras[i]))
    {
        _cameras[i] = cameras[i];
    }
    else
    {
        // Le compositeur a refusé la caméra : libérez sa source.
        cameras[i].Dispose();
    }
}

await _compositor.StartAsync();
```

`FullFrame` vaut `new Rect(0, 0, 1920, 1080)` : chaque caméra couvre toute l'image du programme, mise à l'échelle.

## Étape 3 : couper vers une caméra, l'audio suivant

La coupe règle le flux de mixage de chaque caméra : `Alpha = 1` pour la caméra choisie, `0` pour les autres. L'audio
suit avec `Input_AudioMute_Set`, qui coupe ou rétablit le son d'une entrée dans le mixage. La démo l'appelle sur un
clic dans une vignette et sur les touches 1 à 4.

```csharp
// La coupe : la caméra choisie devient entièrement opaque et les autres transparentes, et son audio est le seul
// entendu (l'audio suit la vidéo).
private void Cut(int index)
{
    if (_compositor == null || index < 0 || _cameras[index] == null)
    {
        return;
    }

    for (var i = 0; i < _cameras.Length; i++)
    {
        var camera = _cameras[i];
        if (camera == null)
        {
            continue;
        }

        var stream = _compositor.Input_VideoStream_Get(camera);
        if (stream != null)
        {
            stream.Alpha = i == index ? 1.0 : 0.0;
            _compositor.Input_VideoStream_Update(stream);
        }

        // false pour une caméra sans audio : rien à couper.
        _compositor.Input_AudioMute_Set(camera, i != index);

        _tiles[i].BorderBrush = i == index ? Brushes.Red : new SolidColorBrush(Color.FromRgb(0x33, 0x33, 0x33));
    }

    lbProgram.Text = $"Program: camera {index + 1}";
}
```

`Input_VideoStream_Get` renvoie le flux une fois le compositeur démarré : faites donc la première coupe après
`StartAsync`. Pour garder dans le mixage le son de toutes les caméras - le micro d'un présentateur sur une entrée, par
exemple -, laissez cette entrée active ou réglez un niveau avec `Input_AudioVolume_Set(input, 0.5)`. Les deux valeurs
sont conservées après un arrêt et un redémarrage du compositeur.

## Étape 4 : envoyer le programme en SDI

Un `DecklinkVideoAudioSinkBlock` sur une sortie DeckLink envoie le programme en SDI avec son audio. Le mode doit
correspondre au compositeur : 1920x1080 à 25 i/s, c'est `HD1080p25`. Comme pour l'entrée, la moitié audio de la sortie
est associée par `PersistentID`.

```csharp
private async Task AddSdiOutputAsync(DecklinkVideoSinkInfo device)
{
    // La moitié audio du même sous-périphérique : associée par persistent ID, pas par numéro.
    var audioDevice = (await DeviceEnumerator.Shared.DecklinkAudioSinksAsync()).FirstOrDefault(x => x.PersistentID == device.PersistentID);
    var audio = audioDevice != null ? new DecklinkAudioSinkSettings(audioDevice) : new DecklinkAudioSinkSettings(device.DeviceNumber);

    var sink = new DecklinkVideoAudioSinkBlock(new DecklinkVideoSinkSettings(device, SdiMode), audio);
    var output = new LVCVideoAudioOutput($"SDI {device.Name}", _compositor, sink, autostart: true);
    if (!await _compositor.Output_AddAsync(output))
    {
        Log($"The SDI output {device.Name} was not added.");
        output.Dispose();
    }
}
```

`device` est l'un des éléments de `await DeviceEnumerator.Shared.DecklinkVideoSinksAsync()`. La démo ajoute la sortie
SDI avant `StartAsync` ; le même appel l'ajoute aussi à un mélangeur en cours.

## Étape 5 : enregistrer le programme en MP4

L'enregistrement est une sortie de plus du même compositeur, ajoutée pendant que le mélangeur tourne et retirée à
l'arrêt. Le retrait finalise le fichier.

```csharp
var file = Path.Combine(Environment.GetFolderPath(Environment.SpecialFolder.MyVideos), $"switcher_{DateTime.Now:yyyyMMdd_HHmmss}.mp4");
var mp4 = new MP4OutputBlock(new MP4SinkSettings(file), H264EncoderBlock.GetDefaultSettings(), AACEncoderBlock.GetDefaultSettings());
var output = new LVCVideoAudioOutput("Recording", _compositor, mp4, autostart: true);
if (await _compositor.Output_AddAsync(output, start: true))
{
    _recording = output;
}
```

```csharp
// Arrêter l'enregistrement.
await _compositor.Output_RemoveAsync(_recording.ID);
_recording = null;
```

Le SDI, les haut-parleurs et l'enregistrement portent le même programme ; une coupe les change tous sur la même image.

## Étape 6 : une caméra perdue garde sa dernière image

Quand une caméra cesse d'envoyer - une coupure réseau, un émetteur qui se ferme -, le compositeur répète sa dernière
image pendant `InputFrameHoldTimeout` et ne passe qu'ensuite au noir pour elle. Une courte coupure à l'antenne ne se
voit pas comme un éclair noir. La valeur par défaut est de 24 heures, si bien qu'une caméra perdue pour de bon reste
figée ; la démo règle 30 secondes, de sorte qu'une caméra morte passe au noir et que l'opérateur voit laquelle est
tombée :

```csharp
InputFrameHoldTimeout = TimeSpan.FromSeconds(30)
```

Réglez-la avant `StartAsync` ; la valeur est lue à la construction des entrées. Une caméra qui tombe avant que sa
première image n'atteigne le compositeur n'a rien à garder et s'affiche en noir aussitôt.

## Un mélangeur dans la Live Video Compositor Demo

La Live Video Compositor Demo principale ajoute les mêmes sources depuis son menu **Add source** - **NDI source**,
**RTSP source** et **Decklink source** - et une sortie **Decklink device**. Chaque source y a sa propre position dans
l'image, si bien que le même compositeur montre toutes les caméras à la fois : un moyen rapide de vérifier une caméra
avant de l'utiliser dans un mélangeur.

## Démos

- **[Multi-Camera Switcher Demo](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Blocks%20SDK/WPF/CSharp/Multi-Camera%20Switcher%20Demo)** (WPF) - le mélangeur de ce guide : quatre emplacements de caméra (NDI, RTSP, DeckLink), multiview, coupe avec l'audio qui suit, sortie SDI et enregistrement MP4.
- **[Live Video Compositor Demo](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Blocks%20SDK/WPF/CSharp/Live%20Video%20Compositor%20Demo)** (WPF) - tous les types de sources et de sorties du LVC.
- **[Live Streaming Studio Demo](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Blocks%20SDK/WPF/CSharp/Live%20Streaming%20Studio%20Demo)** (WPF) - sources, scènes, enregistrement et diffusion.

Vidéo des captures d'écran : [*Carpark and freeway traffic*](https://mixkit.co/free-stock-video/carpark-and-freeway-traffic-2037/),
[*Commuters at New York's Grand Central station*](https://mixkit.co/free-stock-video/commuters-at-new-yorks-grand-central-station-4180/),
[*Traffic on a rainy night*](https://mixkit.co/free-stock-video/traffic-on-a-rainy-night-4331/) et
[*Crowds of people cross a street junction*](https://mixkit.co/free-stock-video/crowds-of-people-cross-a-street-junction-4401/),
tous de Mixkit, [Mixkit Stock Video Free License](https://mixkit.co/license/#videoFree).

## FAQ

### Qu'apporte un mélangeur à base de SDK qu'OBS Studio n'apporte pas ?

OBS Studio est une application : son mode studio a un aperçu et un programme, mais il tourne dans sa propre fenêtre,
avec sa propre interface. Ici le multiview, la coupe et chaque sortie sont des appels d'API dans votre application :
une coupe depuis vos propres boutons, un voyant de tally, un script d'automatisation ou une télécommande, la sortie SDI
et l'enregistrement démarrés et arrêtés séparément, et aucune fenêtre si le mélangeur tourne comme un service.

### Combien de caméras puis-je commuter ?

Le compositeur n'a pas de limite fixe ; la démo a quatre emplacements. Chaque caméra est décodée en permanence, la
limite est donc le CPU ou le GPU qui décode les flux. Quatre caméras 1080p tournent sur un PC de bureau ordinaire.

### Puis-je faire un fondu entre caméras au lieu d'une coupe franche ?

Oui. Faites varier `Alpha` des deux flux sur quelques centaines de millisecondes - l'un monte, l'autre descend - avec
`Input_VideoStream_Update` à chaque pas. Le guide [Studio de diffusion en direct](live-streaming-studio-csharp.md)
change ses scènes avec le même `Alpha`.

### Ma sortie SDI est noire. Que dois-je vérifier ?

Le mode doit être pris en charge par la carte et correspondre à la fréquence d'images du compositeur : `HD1080p25`
pour un compositeur à 25 i/s. Vérifiez aussi qu'aucune autre application, comme Blackmagic Media Express, n'occupe la
même sortie.

### Une caméra s'est figée à l'antenne. Est-elle en panne ?

Elle a cessé d'envoyer et le compositeur garde sa dernière image (étape 6). Coupez vers une autre caméra ; quand la
caméra revient, son image bouge de nouveau.

## Voir aussi

- [Référence du Live Video Compositor](../LiveVideoCompositor/index.md)
- [Studio de diffusion en direct en C#](live-streaming-studio-csharp.md)
- [Habillage graphique et incrustations en direct en C#](live-video-overlays-csharp.md)
- [Incrustation chroma et plateau virtuel en C#](chroma-key-virtual-set-csharp.md)
