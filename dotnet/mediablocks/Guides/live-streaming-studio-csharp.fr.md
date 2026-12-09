---
title: "Studio de diffusion en direct en C# .NET : mixer et diffuser"
description: "Créez un studio de streaming en C# : mixez caméra, écran, vidéo et logo, changez de scène en direct, enregistrez en MP4 et diffusez sur YouTube et Facebook."
sidebar_label: Studio de diffusion en direct
tags:
  - Media Blocks SDK
  - .NET
  - Windows
  - Streaming
  - Live Video Compositor
  - YouTube
  - Facebook Live
  - MP4
  - C#
primary_api_classes:
  - LiveVideoCompositor
  - LiveVideoCompositorSettings
  - LVCVideoInput
  - LVCVideoAudioInput
  - LVCAudioInput
  - VideoMixerStream
  - LVCVideoAudioOutput
  - MP4OutputBlock
  - YouTubeOutputBlock
  - FacebookLiveOutputBlock
---

# Studio de diffusion en direct en C# .NET : mixer, enregistrer et diffuser

[Media Blocks SDK .NET](https://www.visioforge.com/media-blocks-sdk-net){ .md-button .md-button--primary target="_blank" }

Ce guide construit un petit studio de diffusion en direct sur le [Live Video Compositor](../LiveVideoCompositor/index.md)
(LVC). Une caméra, l'écran, un fichier vidéo en boucle, un logo et un microphone sont mixés en un seul programme
1920x1080. Les scènes (incrustation, plein écran, côte à côte et grille) changent pendant que vous êtes en direct. Le
programme est prévisualisé, enregistré en MP4 et diffusé sur YouTube Live et Facebook Live en même temps, et chaque
sortie démarre et s'arrête séparément. Si vous connaissez OBS Studio, c'est la même idée en quelques centaines de lignes
de votre propre code C#.

![Live Streaming Studio Demo : un éditeur de code capturé à l'écran, avec une vidéo dans le coin inférieur droit et un logo par-dessus, en enregistrement MP4 et en diffusion sur YouTube Live et Facebook Live](live-streaming-studio-csharp.webp)

```mermaid
graph LR;
    Camera[Caméra]-->LiveVideoCompositor;
    Screen[Écran]-->LiveVideoCompositor;
    File[Fichier vidéo en boucle]-->LiveVideoCompositor;
    Logo-->LiveVideoCompositor;
    Microphone-->LiveVideoCompositor;
    LiveVideoCompositor-->Preview[Aperçu];
    LiveVideoCompositor-->Speakers[Haut-parleurs];
    LiveVideoCompositor-->MP4;
    LiveVideoCompositor-->YouTube[YouTube Live];
    LiveVideoCompositor-->Facebook[Facebook Live];
```

Chaque entrée et chaque sortie du compositeur s'exécute dans son propre pipeline. C'est ce qui rend un studio possible :
vous ajoutez une source, lancez un enregistrement ou passez en direct sans arrêter ce qui tourne déjà.

## Prérequis

- Windows 10 ou 11 et un projet WPF ; la démo cible `net10.0-windows`.
- Paquets NuGet : `VisioForge.DotNet.MediaBlocks`, `VisioForge.CrossPlatform.Core.Windows.x64` et
  `VisioForge.CrossPlatform.Libav.Windows.x64`.
- Une clé de diffusion YouTube ou Facebook pour passer en direct. Sans elle, n'importe quel serveur RTMP convient pour
  les tests (voir la FAQ).

[Téléchargez la version d'essai gratuite](https://www.visioforge.com/media-blocks-sdk-net?from=live-streaming-studio-guide#download)
pour exécuter la démo sans licence.

## Étape 1 : créer le compositeur

Le compositeur se configure une seule fois : la taille et la fréquence d'images du programme, le type de mixeur et le
mixage audio. L'aperçu et les haut-parleurs sont des sorties comme les autres et démarrent avec lui.

```csharp
var settings = new LiveVideoCompositorSettings(1920, 1080, VideoFrameRate.FPS_25)
{
    MixerType = LVCMixerType.OpenGL,
    AudioEnabled = true
};

_compositor = new LiveVideoCompositor(settings);
_compositor.OnError += Compositor_OnError;
_compositor.OnAudioVUMeter += Compositor_OnAudioVUMeter;
_compositor.OnRenderStatistics += Compositor_OnRenderStatistics;

// L'aperçu et les haut-parleurs sont des sorties comme les autres ; ils démarrent avec le compositeur.
await _compositor.Output_AddAsync(new LVCVideoViewOutput("Preview", _compositor, VideoView1, autostart: true));
await _compositor.Output_AddAsync(new LVCAudioOutput("Speakers", _compositor, new AudioRendererBlock(), autostart: true));

await _compositor.StartAsync();
```

`VideoView1` est le contrôle `VisioForge.Core.UI.WPF.VideoView` de la fenêtre.

| `LVCMixerType` | À utiliser quand |
| --- | --- |
| `OpenGL` | La valeur par défaut : mixage sur GPU sous Windows, macOS et Linux. |
| `D3D11` | Mixage sur GPU via Direct3D 11, Windows uniquement. |
| `CPU` | Aucune accélération GPU n'est disponible, par exemple dans une machine virtuelle. |

## Étape 2 : ajouter les sources

Les sources peuvent être ajoutées avant le démarrage ou en direct. Chacune reçoit un rectangle dans l'image du
programme ; les scènes de l'étape 3 les déplacent ensuite.

### Caméra

La première caméra, en Full HD à 25 images/s ou plus si elle le permet, sinon en HD, sinon dans n'importe quel format
à partir de 640x480.

```csharp
var device = (await DeviceEnumerator.Shared.VideoSourcesAsync()).FirstOrDefault();
var format = device.GetHDOrAnyVideoFormatAndFrameRate(out var frameRate);

var settings = new VideoCaptureDeviceSourceSettings(device) { Format = format.ToFormat() };
settings.Format.FrameRate = frameRate;

var info = new VideoFrameInfoX(settings.Format.Width, settings.Format.Height, frameRate);
var camera = new LVCVideoInput($"Camera [{device.DisplayName}]", _compositor,
    new SystemVideoSourceBlock(settings), info, new Rect(0, 0, 1920, 1080), autostart: true);
await _compositor.Input_AddAsync(camera);
```

Un PC liste souvent aussi des cartes d'acquisition et des caméras virtuelles : choisissez le périphérique par son
`DisplayName` lorsque le premier n'est pas la caméra voulue.

### Écran

Une zone de l'écran en pixels physiques, capturée via Direct3D 11. La taille de la zone est la taille d'image de
l'entrée.

```csharp
var settings = new ScreenCaptureD3D11SourceSettings
{
    Rectangle = new Rect(0, 0, 1920, 1080), // gauche, haut, droite, bas
    FrameRate = VideoFrameRate.FPS_25,
    CaptureCursor = false
};

var info = new VideoFrameInfoX(settings.Rectangle.Width, settings.Rectangle.Height, settings.FrameRate);
var screen = new LVCVideoInput("Screen", _compositor, new ScreenSourceBlock(settings), info,
    new Rect(0, 0, 1920, 1080), autostart: true);
await _compositor.Input_AddAsync(screen);
```

### Fichier vidéo en boucle

Un fichier apporte sa vidéo et son audio. `live: false` laisse le fichier se décoder à son rythme, synchronisé sur
l'horloge du compositeur, et `Loop` sur le pipeline de l'entrée le relance à la fin : un clip d'arrière-plan ou une
boucle « on commence bientôt ».

```csharp
var settings = await UniversalSourceSettings.CreateAsync(fileName);
var mediaInfo = settings.GetInfo();

var file = new LVCVideoAudioInput($"File [{Path.GetFileName(fileName)}]", _compositor,
    new UniversalSourceBlock(settings), mediaInfo.GetVideoInfo(), mediaInfo.GetAudioInfo(),
    new Rect(0, 0, 1920, 1080), autostart: true, live: false);

// Reprendre depuis le début à la fin du fichier.
file.Pipeline.Loop = true;

await _compositor.Input_AddAsync(file);
```

### Logo

Une image est une entrée vidéo comme les autres. Un `ZOrder` élevé la garde au-dessus de toutes les scènes.

```csharp
var settings = new ImageVideoSourceSettings(logoFile);
var info = new VideoFrameInfoX(settings.Width, settings.Height, settings.FrameRate);

// Coin supérieur droit, 240 pixels de large au plus.
var width = Math.Min(240, settings.Width);
var height = settings.Height * width / settings.Width;
var rect = new Rect(1920 - 40 - width, 40, 1920 - 40, 40 + height);

var logo = new LVCVideoInput("Logo", _compositor, new ImageVideoSourceBlock(settings), info, rect, autostart: true)
{
    ZOrder = 100
};
await _compositor.Input_AddAsync(logo);
```

### Microphone

WASAPI2 liste aussi chaque périphérique de sortie comme source loopback ; `IsLoopback` les distingue des vraies entrées.

```csharp
var device = (await DeviceEnumerator.Shared.AudioSourcesAsync(AudioCaptureDeviceAPI.WASAPI2))
    .FirstOrDefault(d => !d.IsLoopback);
var format = device.Formats.First().ToFormat();

var info = new AudioInfoX(format.Format, format.SampleRate, format.Channels);
var microphone = new LVCAudioInput($"Microphone [{device.DisplayName}]", _compositor,
    new SystemAudioSourceBlock(device.CreateSourceSettings(format)), info, autostart: true);
await _compositor.Input_AddAsync(microphone);
```

`Input_AddAsync` renvoie `false` lorsqu'une entrée ne peut pas être ajoutée ; libérez alors cette entrée avec `Dispose`.

## Étape 3 : changer de scène en direct

Une scène n'est rien d'autre que de nouvelles positions, un nouvel empilement et une nouvelle opacité pour les entrées
qui tournent déjà. Lisez la disposition d'une entrée avec `Input_VideoStream_Get`, modifiez `Rectangle`, `ZOrder` ou
`Alpha`, puis renvoyez-la avec `Input_VideoStream_Update`. Rien ne redémarre, et l'enregistrement comme les diffusions
en direct continuent.

```csharp
private enum Scene { PictureInPicture, FullScreen, SideBySide, Grid }

// Entrées vidéo dans l'ordre de leur ajout ; une scène les place selon cet ordre.
private readonly List<LVCInput> _videoInputs = new List<LVCInput>();

private void ApplyScene(Scene scene)
{
    for (var i = 0; i < _videoInputs.Count; i++)
    {
        var stream = _compositor.Input_VideoStream_Get(_videoInputs[i]);
        if (stream == null)
        {
            continue;
        }

        var (rect, visible) = Layout(scene, i);
        stream.Rectangle = rect;
        stream.ZOrder = (uint)i;
        stream.Alpha = visible ? 1.0 : 0.0;
        _compositor.Input_VideoStream_Update(stream);
    }
}

private static (Rect Rect, bool Visible) Layout(Scene scene, int index)
{
    const int W = 1920;
    const int H = 1080;

    switch (scene)
    {
        case Scene.FullScreen:
            return (new Rect(0, 0, W, H), index == 0);

        case Scene.PictureInPicture:
            // La première source remplit l'image ; la deuxième se place dans le coin inférieur droit, au tiers de la taille.
            return index == 0
                ? (new Rect(0, 0, W, H), true)
                : (new Rect(W * 2 / 3 - 40, H * 2 / 3 - 40, W - 40, H - 40), index == 1);

        case Scene.SideBySide:
            return (new Rect(index * W / 2, H / 4, (index + 1) * W / 2, H * 3 / 4), index < 2);

        default:
            // Grille 2x2.
            var column = index % 2;
            var row = index / 2 % 2;
            return (new Rect(column * W / 2, row * H / 2, (column + 1) * W / 2, (row + 1) * H / 2), index < 4);
    }
}
```

Le logo ne fait pas partie de `_videoInputs` : il reste à sa place dans toutes les scènes. Une entrée masquée par une
scène continue de tourner avec `Alpha` à 0, si bien que le retour vers elle est instantané.

![La scène en grille : l'écran, Big Buck Bunny et Sintel sur trois quarts du programme, le logo par-dessus, pendant que l'enregistrement MP4 et les deux diffusions en direct continuent](live-streaming-studio-grid.webp)

Un `Alpha` entre 0 et 1 fond une entrée sur celles qui se trouvent en dessous. La [Live Video Compositor Demo](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Blocks%20SDK/WPF/CSharp/Live%20Video%20Compositor%20Demo)
permet de régler à la main le rectangle, l'ordre Z et l'alpha de n'importe quelle source :

![Live Video Compositor Demo : une source écran avec une vidéo dans le coin inférieur droit, ordre Z 1 et alpha 0.8, réglés dans le panneau Sources et appliqués avec Update source](live-video-compositor-demo-pip.webp)

## Étape 4 : enregistrer en MP4 et passer en direct

Une sortie ajoutée à un compositeur en marche démarre dans son propre pipeline ; les autres sorties ne sont pas
touchées. La retirer l'arrête, finalise son fichier ou sa diffusion et la libère. Chaque sortie a ainsi son propre
bouton de démarrage et d'arrêt.

### Enregistrer la session en MP4

```csharp
var file = Path.Combine(Environment.GetFolderPath(Environment.SpecialFolder.MyVideos), "studio.mp4");
var mp4 = new LVCVideoAudioOutput("MP4", _compositor,
    new MP4OutputBlock(new MP4SinkSettings(file), new OpenH264EncoderSettings(), new AVENCAACEncoderSettings()),
    autostart: false);

if (!await _compositor.Output_AddAsync(mp4, start: true))
{
    mp4.Dispose();
}

// Plus tard, pour arrêter l'enregistrement et finaliser le fichier :
await _compositor.Output_RemoveAsync(mp4.ID);
```

### Diffuser sur YouTube Live

La clé de diffusion se trouve dans YouTube Studio. Gardez-la hors de votre code source et de vos captures d'écran.

```csharp
var youTube = new LVCVideoAudioOutput("YouTube Live", _compositor,
    new YouTubeOutputBlock(new YouTubeSinkSettings(streamKey), new OpenH264EncoderSettings(), new AVENCAACEncoderSettings()),
    autostart: false);

if (!await _compositor.Output_AddAsync(youTube, start: true))
{
    youTube.Dispose();
}
```

### Diffuser sur Facebook Live

Le même schéma avec le bloc de sortie Facebook :

```csharp
var facebook = new LVCVideoAudioOutput("Facebook Live", _compositor,
    new FacebookLiveOutputBlock(new FacebookLiveSinkSettings(streamKey), new OpenH264EncoderSettings(), new AVENCAACEncoderSettings()),
    autostart: false);
await _compositor.Output_AddAsync(facebook, start: true);
```

Les deux sorties et l'enregistrement MP4 tournent côte à côte ; arrêtez l'une d'elles avec `Output_RemoveAsync` et les
autres continuent. Pour les autres plateformes, utilisez la [sortie RTMP](../../general/network-streaming/rtmp.md)
générique.

## Étape 5 : afficher le niveau audio et la fréquence d'images

`OnAudioVUMeter` indique le niveau de l'audio mixé du programme, et `OnRenderStatistics` la fréquence d'images que le
compositeur rend réellement à côté de celle configurée. Mettez à jour l'interface via le dispatcher, comme ci-dessous.

```csharp
private void Compositor_OnAudioVUMeter(object sender, VUMeterXEventArgs e)
{
    Dispatcher.BeginInvoke((Action)(() =>
    {
        if (e.MeterData == null || e.MeterData.ChannelsCount == 0)
        {
            return;
        }

        volumeMeterL.Amplitude = (float)e.MeterData.Peak[0];
        volumeMeterL.Update();

        if (e.MeterData.ChannelsCount > 1)
        {
            volumeMeterR.Amplitude = (float)e.MeterData.Peak[1];
            volumeMeterR.Update();
        }
    }));
}

private void Compositor_OnRenderStatistics(object sender, RenderStatisticsEventArgs e)
{
    Dispatcher.BeginInvoke((Action)(() => lbFps.Text = $"{e.ActualFps:F1} / {e.ConfiguredFps:F1}"));
}
```

Une fréquence réelle bien inférieure à celle configurée signifie que la machine ne suit pas : utilisez un mixeur GPU,
moins de sources ou une résolution de programme plus basse.

## Arrêter le studio

`StopAsync` arrête toutes les entrées et sorties et finalise le fichier MP4 ; `DisposeAsync` libère le compositeur.

```csharp
await _compositor.StopAsync();
await _compositor.DisposeAsync();
```

## Démos

- **[Live Streaming Studio Demo](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Blocks%20SDK/WPF/CSharp/Live%20Streaming%20Studio%20Demo)** (WPF) : le studio de ce guide, avec cinq sources, quatre scènes, aperçu, MP4, YouTube Live et Facebook Live.
- **[Live Video Compositor Demo](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Blocks%20SDK/WPF/CSharp/Live%20Video%20Compositor%20Demo)** (WPF) : tous les types de sources et de sorties du LVC, avec la disposition de chaque source réglée à la main.

Vidéo des captures : [*Big Buck Bunny*](https://peach.blender.org/) et [*Sintel*](https://durian.blender.org/)
© Blender Foundation, [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/).

## FAQ

### Est-ce une alternative à OBS Studio que je peux intégrer à ma propre application ?

Oui. Le compositeur vous donne les briques dont OBS est fait (sources, scènes, un mixeur, des sorties d'enregistrement
et de diffusion) sous forme d'API .NET : le studio vit dans votre propre application, avec votre propre interface et
votre propre logique.

### Comment tester la diffusion sans passer en direct sur YouTube ?

Passez une URL `rtmp://` complète à la place de la clé de diffusion, par exemple `rtmp://192.168.1.10:1935/test`, et
lancez un serveur RTMP local comme [MediaMTX](https://github.com/bluenviron/mediamtx). `YouTubeSinkSettings` et
`FacebookLiveSinkSettings` acceptent tous deux une URL `rtmp://` ou `rtmps://` complète à la place de la clé.

### Changer de scène interrompt-il l'enregistrement ou la diffusion ?

Non. Une scène ne modifie que la disposition des entrées en cours via `Input_VideoStream_Update` ; les sorties ne
s'arrêtent jamais.

## Voir aussi

- [Référence du Live Video Compositor](../LiveVideoCompositor/index.md)
- [Diffusion sur YouTube Live](../../general/network-streaming/youtube.md)
- [Diffusion sur Facebook Live](../../general/network-streaming/facebook.md)
- [Sortie MP4](../../general/output-formats/mp4.md)
