---
title: "Guide d'incrustation chroma et plateau virtuel en C# et .NET"
description: Incrustez un clip vert ou bleu dans un mixage en direct en C#, réglez la tolérance et le bruit et créez un plateau virtuel avec le Live Video Compositor.
sidebar_label: Incrustation chroma (plateau virtuel)
tags:
  - Media Blocks SDK
  - .NET
  - Windows
  - Live Video Compositor
  - Chroma Key
  - Green Screen
  - C#
primary_api_classes:
  - LiveVideoCompositor
  - LVCVideoInput
  - ChromaKeySettingsX
  - VideoMixerStreamChromaKey
---

# Incrustation chroma et plateau virtuel en C# .NET

[Media Blocks SDK .NET](https://www.visioforge.com/media-blocks-sdk-net){ .md-button .md-button--primary target="_blank" }

Ce guide construit un plateau virtuel avec le [Live Video Compositor](../LiveVideoCompositor/index.md) (LVC) : un
fond - l'écran ou une vidéo en boucle - et, au-dessus, un clip sur fond vert incrusté pour que le fond apparaisse à
travers le vert. La couleur de la clé, sa tolérance et le niveau de bruit changent pendant le mixage, et la clé peut
être désactivée puis réactivée. C'est ce que fait le filtre Chroma Key d'OBS Studio, sous la forme d'une propriété
d'une entrée dans votre propre application C#.

![La Chroma Key Demo : un téléphone posé sur un bureau dont l'écran vert est incrusté, si bien que la vidéo placée derrière le clip passe dans le téléphone](chroma-key-virtual-set-csharp.webp)

```mermaid
graph LR;
    Background[Écran ou fichier vidéo]-->Mixer[Mélangeur LVC];
    Clip[Clip sur fond vert]-->Key[Incrustation chroma];
    Key-->Mixer;
    Mixer-->Preview[Aperçu];
```

La clé s'applique à une entrée avant le mélangeur : le programme mixé - l'aperçu, un enregistrement, un flux - porte
l'image incrustée, et les autres entrées restent telles quelles.

## Prérequis

- Windows 10 ou 11 et un projet WPF ; la démo cible `net10.0-windows`.
- Paquets NuGet : `VisioForge.DotNet.MediaBlocks`, `VisioForge.CrossPlatform.Core.Windows.x64` et
  `VisioForge.CrossPlatform.Libav.Windows.x64`.
- Un clip sur fond vert (ou bleu), et un fichier vidéo si le fond n'est pas l'écran.

[Téléchargez la version d'essai gratuite](https://www.visioforge.com/media-blocks-sdk-net?from=chroma-key-guide#download)
pour lancer la démo sans licence.

## Étape 1 : créer le compositeur et le fond

Un compositeur 1920x1080 avec un aperçu et l'écran comme fond plein cadre, tout en bas (`ZOrder = 0`). Le guide
[Studio de diffusion en direct](live-streaming-studio-csharp.md) ajoute des caméras, l'enregistrement et la
diffusion au même compositeur ; la clé ci-dessous fonctionne sur n'importe laquelle de ses entrées.

```csharp
var settings = new LiveVideoCompositorSettings(1920, 1080, VideoFrameRate.FPS_25)
{
    MixerType = LVCMixerType.OpenGL,
    AudioEnabled = false
};

_compositor = new LiveVideoCompositor(settings);

await _compositor.Output_AddAsync(new LVCVideoViewOutput("Preview", _compositor, VideoView1, autostart: true));

// The background: the screen, full frame, at the bottom.
var screen = new ScreenCaptureD3D11SourceSettings
{
    Rectangle = new Rect(0, 0, 1920, 1080),
    FrameRate = VideoFrameRate.FPS_25,
    CaptureCursor = false
};

var background = new LVCVideoInput("Screen", _compositor, new ScreenSourceBlock(screen),
    new VideoFrameInfoX(1920, 1080, screen.FrameRate), new Rect(0, 0, 1920, 1080), autostart: true)
{
    ZOrder = 0
};

await _compositor.Input_AddAsync(background);
await _compositor.StartAsync();
```

Une vidéo en boucle sert de fond de la même façon que le clip de l'étape 2, sans la clé.

## Étape 2 : ajouter le clip incrusté

Renseignez `ChromaKey` sur l'entrée avant `Input_AddAsync`. La valeur `null` (par défaut) laisse l'entrée sans
incrustation ; un `ChromaKeySettingsX` l'incruste dès sa première image. L'entrée peut être ajoutée avant
`StartAsync` ou, comme ici, pendant que le compositeur tourne.

```csharp
var source = await UniversalSourceSettings.CreateAsync(clipFile, renderAudio: false);
var info = source.GetInfo().GetVideoInfo();

var clip = new LVCVideoInput("Green screen", _compositor, new UniversalSourceBlock(source), info,
    new Rect(0, 0, 1920, 1080), autostart: true)
{
    // On top of the background.
    ZOrder = 1,
    ChromaKey = new ChromaKeySettingsX(new Size(info.Width, info.Height), ChromaKeyColor.Green,
        sensitivity: 20, noiseLevel: 2)
};

// Restart from the beginning at the end of the file.
clip.Pipeline.Loop = true;

await _compositor.Input_AddAsync(clip);
```

`ChromaKey` fonctionne avec tous les types de mélangeur - `CPU`, `OpenGL` et `D3D11`. Les deux nombres sont les
réglages principaux de la clé :

| Réglage | Plage | Effet |
|---------|-------|-------|
| `Sensitivity` | 0 - 90 | La tolérance, en degrés autour de la couleur de la clé : plus elle est haute, plus de nuances de vert sont incrustées. |
| `NoiseLevel` | 0 - 64 | Retire les points qui restent dans la zone incrustée. |

Partez des valeurs par défaut (20 et 2), montez `Sensitivity` jusqu'à ce que tout le fond vert disparaisse, et
arrêtez-vous avant que les bords du sujet ne commencent à disparaître.

## Étape 3 : régler la clé pendant le mixage

`ChromaKey` initialise l'entrée lors de son ajout. Pour changer la clé d'une entrée en cours, récupérez son flux du
mélangeur, modifiez-le et renvoyez-le :

```csharp
if (_compositor.Input_VideoStream_Get(clip) is VideoMixerStreamChromaKey stream)
{
    stream.UpdateChromaKeySettings(new ChromaKeySettingsX(new Size(info.Width, info.Height), ChromaKeyColor.Green,
        sensitivity: 35, noiseLevel: 4));
    _compositor.Input_VideoStream_Update(stream);
}
```

La démo l'appelle à chaque mouvement de ses curseurs de tolérance et de bruit : la clé suit le curseur sans
redémarrage.

## Étape 4 : désactiver et réactiver la clé

`ChromaKeyEnabled` sur le même flux désactive la clé - le clip s'affiche tel qu'il a été filmé, vert compris - puis
la réactive avec les mêmes réglages :

```csharp
if (_compositor.Input_VideoStream_Get(clip) is VideoMixerStreamChromaKey stream)
{
    stream.ChromaKeyEnabled = false;
    _compositor.Input_VideoStream_Update(stream);
}
```

`Input_RemoveAsync(clip.ID)` retire le clip incrusté du mixage ; le fond reste.

## Étape 5 : un fond bleu ou une couleur personnalisée

`ChromaKeyColor.Blue` incruste un fond bleu. Pour toute autre couleur de fond, choisissez `ChromaKeyColor.Custom` et
renseignez `CustomColor` :

```csharp
using SkiaSharp;

var key = new ChromaKeySettingsX(new Size(info.Width, info.Height), ChromaKeyColor.Custom)
{
    CustomColor = SKColor.Parse("#00B140")
};
```

La démo propose une liste de couleurs (Green, Blue, Custom) et une zone de texte pour la couleur personnalisée en
notation HTML.

## Incrustation chroma dans la Live Video Compositor Demo

La Live Video Compositor Demo principale a une case **Chroma key (green)** à côté de ses boutons Add et Remove de
sources. Cochez-la avant d'ajouter une source, et cette source est incrustée avec les réglages verts par défaut : un
moyen rapide d'essayer un clip sur fond vert au-dessus de n'importe quel mixage.

## Démos

- **[Chroma Key Demo](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Blocks%20SDK/WPF/CSharp/Chroma%20Key%20Demo)** (WPF) - le plateau virtuel de ce guide : l'écran ou une vidéo comme fond, un clip incrusté, tolérance, bruit et couleur en direct.
- **[Live Video Compositor Demo](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Blocks%20SDK/WPF/CSharp/Live%20Video%20Compositor%20Demo)** (WPF) - tous les types de sources et de sorties du LVC, avec l'option d'incrustation chroma.
- **[Live Streaming Studio Demo](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Blocks%20SDK/WPF/CSharp/Live%20Streaming%20Studio%20Demo)** (WPF) - sources, scènes, enregistrement et diffusion.

Vidéo de la capture d'écran : le clip sur fond vert
[*Mobile phone featuring a green screen surrounded by several books*](https://mixkit.co/free-stock-video/mobile-phone-featuring-a-green-screen-surrounded-by-several-books-100079/)
de Mixkit, [Mixkit Stock Video Free License](https://mixkit.co/license/#videoFree) ; le fond
[*Big Buck Bunny*](https://peach.blender.org/) © Blender Foundation, [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/).

## FAQ

### Puis-je incruster un fond vert dans ma propre application .NET, comme le fait OBS ?

Oui. L'incrustation chroma qu'OBS Studio ajoute comme filtre sur une source est ici la propriété `ChromaKey` d'une
entrée : vous la renseignez dans le code, la réglez depuis votre propre interface, et l'image incrustée atteint
toutes les sorties de votre application.

### Puis-je incruster une caméra ?

Oui. `ChromaKey` est une propriété de `LVCVideoInput` et de `LVCVideoAudioInput`, quel que soit le bloc qui les
alimente : une caméra, une carte d'acquisition, une source NDI ou RTSP ou un fichier. Éclairez le fond vert de façon
uniforme et la clé demandera moins de tolérance.

### Les bords du sujet sont verts. Que dois-je changer ?

Montez `Sensitivity` de quelques degrés à la fois ; si le sujet commence à disparaître, revenez en arrière et montez
plutôt `NoiseLevel`. Un fond mal éclairé s'incruste moins bien qu'aucun réglage ne peut corriger.

### J'ai changé `ChromaKey` sur une entrée en cours et rien ne s'est passé. Pourquoi ?

`ChromaKey` initialise l'entrée lors de son ajout. Une entrée en cours se règle par son flux, comme à l'étape 3.

## Voir aussi

- [Référence du Live Video Compositor](../LiveVideoCompositor/index.md)
- [Studio de diffusion en direct en C#](live-streaming-studio-csharp.md)
- [Habillage graphique et incrustations en direct en C#](live-video-overlays-csharp.md)
