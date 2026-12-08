---
title: Lecture vidéo HDR10 et HLG sous Android en C# .NET
description: Lisez la vidéo HDR10 et HLG en HDR, sous-titres compris, sur téléphones, téléviseurs et boîtiers Android avec Media Blocks SDK .NET et le décodeur matériel.
sidebar_label: Lecture HDR sous Android
order: 7
tags:
  - Media Blocks SDK
  - Media Player SDK
  - .NET
  - MediaBlocksPipeline
  - Android
  - GStreamer
  - Playback
  - HDR
  - HEVC
  - VP9
  - C#
primary_api_classes:
  - VideoRendererBlock
  - VideoRendererSettingsX
  - UniversalSourceBlock
  - VideoView
  - VideoViewXSurface

---

# Lecture HDR10 et HLG sous Android

Sous Android, un `VideoRendererBlock` sur un `VideoView` affiche un flux HDR10 ou HLG en HDR lorsque l'écran peut le montrer : le décodeur matériel de l'appareil dessine directement dans la vue, et l'écran compose l'image dans son mode HDR. Tout le reste est lu en SDR, comme auparavant.

## Fonctionnement

Le moteur de rendu décide au démarrage du pipeline. La sortie HDR est utilisée lorsque toutes ces conditions sont remplies :

- `VideoRendererSettingsX.HDRMode` vaut `Auto` (la valeur par défaut).
- La vue est le `VisioForge.Core.UI.Android.VideoView` natif, ou `VideoViewXSurface` dans une application .NET MAUI, sous Android 10 (API 29) ou ultérieur.
- Le flux est HDR10 (SMPTE ST 2084, PQ) ou HLG (ARIB STD-B67), d'après ses balises de couleur, et l'écran annonce ce format.
- Un décodeur matériel de l'appareil accepte le flux (par exemple HEVC Main 10 ou VP9 Profile 2), et l'application embarque le redist `VisioForge.CrossPlatform.Core.Android` de cette version ou ultérieure.
- L'entrée du moteur de rendu vient directement d'un `UniversalSourceBlock`, au plus à travers des blocs `QueueBlock`.
- Aucun programme MPEG-TS n'est choisi : avec `UniversalSourceSettings.MPEGTSProgramNumber` défini, le flux est lu en SDR, car les informations du média ne décrivent que le premier programme du fichier (`HDRInfo.StreamFormat` vaut alors `None`).
- Rien n'a besoin des images elles-mêmes : pas de rotation ni de retournement, pas de fréquence d'images personnalisée, pas de `KeepLastFrame`, et un SDK sous licence (la mention d'essai est dessinée dans les images). Les sous-titres ne comptent pas : ils conservent la sortie HDR.

Si l'une d'elles n'est pas remplie, le flux est lu en SDR, et le journal indique laquelle. Avec `Letterbox` activé (la valeur par défaut), l'image garde ses proportions et se replace lorsque la vue est redimensionnée ou pivotée ; sans lui, l'image remplit la vue.

Si le décodeur matériel ne peut pas démarrer au début de la lecture, par exemple parce qu'une autre application utilise toutes ses instances, le moteur de rendu passe à la sortie SDR avant la première image. Le flux est alors lu en SDR avec un décodeur logiciel, `HDRInfo.IsHDROutput` passe à `false` et le journal consigne un avertissement (`OnError` le transmet lorsque `Debug_Mode` est activé).

Sur la sortie HDR, aucune image ne traverse le pipeline : `Snapshot_Get` renvoie donc `null` ; réglez `HDRMode` sur `SDR` là où des captures sont nécessaires. `MediaPlayerCoreX` lit les flux HDR en SDR : sa chaîne vidéo contient toujours des blocs d'effets et de superpositions.

## Sous-titres sur la vidéo HDR

Les sous-titres conservent la sortie HDR. Le moteur de rendu les dessine sur un calque à part au-dessus de l'image, en SDR : le texte garde une luminosité normale sur la vidéo HDR et suit l'image. Les pistes intégrées et les fichiers externes (`SubtitleExternalFile`) sont pris en charge dans ces formats : texte comme SRT, ASS/SSA avec son propre style, et images DVD, Blu-ray (PGS) et DVB. Les pistes intégrées dans d'autres formats, comme WebVTT en MP4, SAMI, le télétexte et les sous-titres codés (closed captions), ne s'affichent pas sur la vidéo HDR. `UpdateSubtitleOverlay` modifie le décalage, la police du texte brut et la visibilité pendant la lecture.

```csharp
var settings = await UniversalSourceSettings.CreateAsync(filename, renderAudio: false, renderSubtitle: true);
var source = new UniversalSourceBlock(settings);

var renderer = new VideoRendererBlock(pipeline, videoView) { SubtitleEnabled = true };
pipeline.Connect(source.VideoOutput, renderer.Input);
pipeline.Connect(source.SubtitleOutput, renderer.SubtitleInput);
```

## Exemple de code

```csharp
// videoView : un VisioForge.Core.UI.Android.VideoView de la mise en page.
var pipeline = new MediaBlocksPipeline();

var settings = await UniversalSourceSettings.CreateAsync(filename, renderAudio: false);
var source = new UniversalSourceBlock(settings);

var renderer = new VideoRendererBlock(pipeline, videoView);
pipeline.Connect(source.VideoOutput, renderer.Input);

await pipeline.StartAsync();

// Ce que le moteur de rendu a trouvé, et s'il a choisi la sortie HDR.
var hdr = renderer.HDRInfo;
Console.WriteLine($"Stream: {hdr.StreamFormat}, display: {hdr.DisplayFormats}, HDR output: {hdr.IsHDROutput}");
```

Pour garder la voie SDR pour tous les flux, définissez le mode avant le démarrage du pipeline :

```csharp
renderer.Settings = new VideoRendererSettingsX { HDRMode = VideoHDRMode.SDR };
```

Le format HDR d'un fichier figure aussi dans ses informations média : `VideoStreamInfo.HDRFormat` vaut `HDR10`, `HLG` ou `None`.

## .NET MAUI

Sous Android, le `VideoViewX` de MAUI dessine dans une TextureView, et Android convertit en SDR le HDR d'une TextureView. Pour le HDR, placez plutôt un `VideoViewXSurface` dans la page : sous Android, il dessine dans une SurfaceView, le `VideoView` natif ; sous iOS, Windows et Mac Catalyst, c'est un `VideoViewX`. `AddVisioForgeHandlers()` l'enregistre.

```xml
<ContentPage xmlns:my="clr-namespace:VisioForge.Core.UI.MAUI;assembly=VisioForge.Core.UI.MAUI" ...>
    <my:VideoViewXSurface x:Name="videoView" />
</ContentPage>
```

```csharp
// La vue créée par le gestionnaire de la page ; les mêmes conditions que ci-dessus s'appliquent.
var renderer = new VideoRendererBlock(pipeline, videoView.GetVideoView());
```

Une SurfaceView est composée par l'écran, pas dessinée par l'application : sous Android, la vidéo d'un `VideoViewXSurface` ne suit donc pas les animations d'opacité, d'échelle, de rotation ou de translation de la vue, et n'est pas découpée par un parent aux coins arrondis. Les contrôles placés par-dessus dans la mise en page restent au premier plan. Utilisez `VideoViewX` lorsque la vidéo doit être animée ou fondue. Un `Background` ou un `BackgroundColor` défini sur un `VideoViewXSurface` n'est pas appliqué, car il couvrirait la vidéo. Android détruit la surface de la vue lorsque la vue est masquée, que sa page est remplacée ou quittée, ou que l'application passe en arrière-plan, et le pipeline qui y dessine passe alors à l'état READY : arrêtez la lecture avant, et relancez-la au retour de la vue. La vue peut se trouver dans n'importe quelle disposition, y compris un `VerticalStackLayout` ou un `ScrollView` : sur un axe que la disposition laisse libre, elle prend la taille de l'image. Démarrez alors la lecture avec `StartAsync` : elle laisse jusqu'à 2 secondes à une vue encore sans surface pour en obtenir une, et la méthode synchrone `Start` n'attend pas. Une vue qui n'en obtient pas dans ce délai, une vue masquée, lit le flux HDR en SDR, et le journal en indique la raison. Les flux SDR sont lus dans un `VideoViewXSurface` également.

## Exigences de l'appareil

Un téléphone, une tablette, un boîtier Android TV ou un appareil relié à un moniteur HDR externe ne lit en HDR que s'il annonce ces deux éléments :

1. **Les types HDR de l'écran.** Android les liste dans `Display.getHdrCapabilities()` (et, depuis Android 14, dans `Display.Mode.getSupportedHdrTypes()`) ; le format du flux (HDR10 ou HLG) doit en faire partie. Sur un boîtier TV ou un moniteur HDMI, cela vient de l'EDID de l'écran : le téléviseur doit annoncer des métadonnées HDR statiques pour ST 2084 ou HLG, et la sortie HDR du boîtier doit être activée. Vérifiez-le avec `adb shell dumpsys display` et cherchez `HdrCapabilities` avec `mSupportedHdrTypes` : 2 correspond à HDR10, 3 à HLG.
2. **Un décodeur matériel pour le flux.** `MediaCodecList` d'Android liste les décodeurs : un décodeur HEVC Main 10 ou VP9 Profile 2 du fabricant de la puce (pas `c2.android.*` ni `OMX.google.*`).

`VideoRendererBlock.HDRInfo` indique ce que le SDK a lu de l'écran (`DisplayFormats`), de sorte que la même vérification peut se faire depuis l'application.

## Ressources associées

- [Guide du lecteur vidéo Android](android-player.md) - Lecture sous Android avec Media Player SDK .NET
- [Guide de déploiement Android](../../deployment-x/Android.md) - Paquets et configuration pour Android
- [Journal des modifications](../../changelog.md) - Dernières mises à jour et versions
