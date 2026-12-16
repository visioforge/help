---
title: Picture in Picture sous iOS, tvOS et Mac Catalyst en C#
description: Lisez une vidéo dans une fenêtre Picture in Picture sur iPhone, iPad, Apple TV et Mac Catalyst avec VideoViewSampleBuffer et Media Blocks SDK .NET.
sidebar_label: Picture in Picture sur Apple
order: 9
tags:
  - Media Blocks SDK
  - Media Player SDK
  - .NET
  - MediaBlocksPipeline
  - iOS
  - tvOS
  - Mac Catalyst
  - Playback
  - Picture in Picture
  - HDR
  - C#
primary_api_classes:
  - VideoViewSampleBuffer
  - VideoRendererBlock
  - MediaBlocksPipeline
  - AVPictureInPictureController

---

# Picture in Picture sous iOS, tvOS et Mac Catalyst

`VideoViewSampleBuffer` est une vue vidéo pour les applications iPhone, iPad, Apple TV et Mac Catalyst qui affiche la vidéo via `AVSampleBufferDisplayLayer`, la couche dont la fenêtre Picture in Picture du système tire son image. Avec elle, la vidéo lue par un `MediaBlocksPipeline` continue dans une fenêtre flottante quand l'utilisateur quitte l'application, et les boutons lecture, pause et saut de cette fenêtre pilotent le pipeline.

## Quand l'utiliser à la place de VideoView

| | `VideoView` (Metal) | `VideoViewSampleBuffer` |
|---|---|---|
| Picture in Picture | Non | Oui |
| Système minimal | Celui du SDK | iOS 18, iPadOS 18, tvOS 17, Mac Catalyst 15 |
| HDR10 et HLG sur un écran SDR | Selon `HDRMode` | Mappage de tons par la couche |
| Sous-titres | Dans la vue | Dans l'application seulement, pas dans la fenêtre Picture in Picture |

Utilisez `VideoViewSampleBuffer` dans une application de lecture qui doit proposer Picture in Picture. Dans les autres cas, gardez `VideoView`.

## Lire un fichier avec Picture in Picture

1. Activez le mode d'arrière-plan **Audio, AirPlay, and Picture in Picture** : ajoutez `audio` à `UIBackgroundModes` dans `Info.plist`.
2. Réglez la catégorie de la session audio sur `Playback` au démarrage de l'application.
3. Placez une `VideoViewSampleBuffer` dans la hiérarchie des vues et passez-la à un `VideoRendererBlock`.
4. Demandez à la vue un `AVPictureInPictureController` pour le pipeline. Elle renvoie `null` si l'appareil ne prend pas en charge Picture in Picture.

```csharp
using AVFoundation;
using AVKit;
using VisioForge.Core.MediaBlocks;
using VisioForge.Core.MediaBlocks.AudioRendering;
using VisioForge.Core.MediaBlocks.Sources;
using VisioForge.Core.MediaBlocks.VideoRendering;
using VisioForge.Core.Types.X.Sources;
using VisioForge.Core.UI.Apple;

// Une fois, au démarrage : Picture in Picture continue la lecture hors de l'application seulement avec cette catégorie.
AVAudioSession.SharedInstance().SetCategory(AVAudioSessionCategory.Playback);

// La vue, dans votre contrôleur de vue.
var videoView = new VideoViewSampleBuffer(View.Bounds)
{
    AutoresizingMask = UIViewAutoresizing.FlexibleWidth | UIViewAutoresizing.FlexibleHeight
};
View.AddSubview(videoView);

// Le pipeline.
var pipeline = new MediaBlocksPipeline();
var source = new UniversalSourceBlock(await UniversalSourceSettings.CreateAsync(url));
var videoRenderer = new VideoRendererBlock(pipeline, videoView);
var audioRenderer = new AudioRendererBlock();
pipeline.Connect(source.VideoOutput, videoRenderer.Input);
pipeline.Connect(source.AudioOutput, audioRenderer.Input);

// Le contrôleur Picture in Picture ; null si l'appareil ne le prend pas en charge.
var pip = videoView.CreatePictureInPictureController(pipeline);

await pipeline.StartAsync();

// Depuis un bouton : ouvrir ou fermer la fenêtre flottante.
if (pip != null)
{
    if (pip.PictureInPictureActive)
    {
        pip.StopPictureInPicture();
    }
    else
    {
        pip.StartPictureInPicture();
    }
}
```

Sur iPhone et iPad, `pip.CanStartPictureInPictureAutomaticallyFromInline = true` ouvre la fenêtre d'elle-même quand l'utilisateur revient à l'écran d'accueil pendant la lecture.

Avant d'arrêter et de libérer le pipeline, fermez la fenêtre avec `StopPictureInPicture()` : la fenêtre lit à travers ce pipeline. Pour le pipeline suivant dans la même vue, appelez de nouveau `CreatePictureInPictureController` : il renvoie le même contrôleur, qui pilote désormais ce pipeline. La vue possède le contrôleur et le libère quand elle est libérée ; ne le libérez donc pas vous-même.

## Ce que fait la fenêtre Picture in Picture

- **Lecture et pause** appellent `ResumeAsync` et `PauseAsync` du pipeline.
- **Les sauts avant et arrière** déplacent le pipeline de l'intervalle du système, dans les limites de la durée du fichier.
- **La barre de progression** suit la position du pipeline. Un flux en direct, qui n'a pas de durée, s'affiche comme en direct.
- **Le retour à l'application** ramène la vidéo dans la vue, toujours en lecture.

## HDR

Les flux HDR10 et HLG arrivent à la couche en images 10 bits avec leur description des couleurs, et la couche les affiche en HDR sur un écran HDR, dans l'application comme dans la fenêtre flottante. Sur un écran SDR, la couche applique elle-même le mappage de tons. C'est pourquoi `VideoRendererSettingsX.HDRMode` réglé sur `SDR` est sans effet sur cette vue ; le journal le signale une fois.

La plage de couleurs, la matrice, la fonction de transfert et les primaires viennent des caps négociés du flux. Des caps sans description des couleurs sont lus comme GStreamer les lit : plage limitée, BT.709 au-delà de 576 lignes et BT.601 jusqu'à 576. Les mêmes valeurs complètent tout champ que la description laisse inconnu, comme la plage d'un flux H.264 qui n'indique que sa matrice. Un flux dont la description des couleurs est illisible ou sans équivalent Core Video n'est pas affiché, et le journal indique ses caps.

## Limites

- **Les incrustations et les sous-titres restent dans l'application.** Les images de sous-titres sont dessinées dans une couche au-dessus de la vidéo : elles s'affichent dans l'application mais pas dans la fenêtre Picture in Picture, qui ne prend que la couche vidéo.
- **La vue affiche les images telles qu'elles sont décodées.** Les effets, la rotation et le retournement se placent dans le pipeline, avant le moteur de rendu, sous forme de blocs de traitement vidéo.
- **Les applications macOS** (`net10.0-macos`) n'ont pas cette vue ; elle est destinée aux applications UIKit, Mac Catalyst compris.

## Exemple

- **[MediaPlayer (iOS, tvOS, Mac Catalyst)](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Blocks%20SDK/iOS/MediaPlayer)** — lit un fichier avec un bouton Picture in Picture.

---

Consultez notre page [GitHub](https://github.com/visioforge/.Net-SDK-s-samples) pour plus d'exemples de code.
