---
title: Lecture vidéo HDR10 et HLG sous Android en C# .NET
description: Lisez la vidéo HDR10 et HLG en HDR sur Android avec Media Blocks SDK .NET et convertissez-la en SDR par mappage des tons là où le HDR n'est pas affiché.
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

Sous Android, un `VideoRendererBlock` sur un `VideoView` affiche un flux HDR10 ou HLG en HDR lorsque l'écran peut le montrer : le décodeur matériel de l'appareil dessine directement dans la vue, et l'écran compose l'image dans son mode HDR. Là où le HDR n'est pas affiché, le `VideoView` convertit le flux en SDR par mappage des tons.

## Fonctionnement

Le moteur de rendu décide au démarrage du pipeline. La sortie HDR est utilisée lorsque toutes ces conditions sont remplies :

- `VideoRendererSettingsX.HDRMode` vaut `Auto` (la valeur par défaut).
- La vue est le `VisioForge.Core.UI.Android.VideoView` natif, ou `VideoViewXSurface` dans une application .NET MAUI, sous Android 10 (API 29) ou ultérieur.
- Le flux est HDR10 (SMPTE ST 2084, PQ) ou HLG (ARIB STD-B67), d'après ses balises de couleur, et l'écran annonce ce format.
- Un décodeur matériel de l'appareil accepte le flux (par exemple HEVC Main 10 ou VP9 Profile 2), et l'application embarque le redist `VisioForge.CrossPlatform.Core.Android` de cette version ou ultérieure.
- L'entrée du moteur de rendu vient directement de la première sortie vidéo d'un `UniversalSourceBlock`, au plus à travers des blocs `QueueBlock`.
- Aucun programme MPEG-TS n'est choisi : avec `UniversalSourceSettings.MPEGTSProgramNumber` défini, le flux est lu en SDR, car les informations du média ne décrivent que le premier programme du fichier (`HDRInfo.StreamFormat` vaut alors `None`).
- Rien n'a besoin des images elles-mêmes : pas de rotation ni de retournement, pas de fréquence d'images personnalisée, pas de `KeepLastFrame`, et une licence payante (une licence d'essai ou communautaire dessine le filigrane d'essai par-dessus l'image). Les sous-titres ne comptent pas : ils conservent la sortie HDR.

Si l'une d'elles n'est pas remplie, le flux est lu en SDR (voir [Mappage des tons en SDR](#mappage-des-tons-en-sdr)), et le journal indique laquelle. Avec `Letterbox` activé (la valeur par défaut), l'image garde ses proportions et se replace lorsque la vue est redimensionnée ou pivotée ; sans lui, l'image remplit la vue.

Si le décodeur matériel ne peut pas démarrer au début de la lecture, par exemple parce qu'une autre application utilise toutes ses instances, le moteur de rendu passe à la sortie SDR avant la première image. Le flux est alors lu en SDR avec un décodeur logiciel, `HDRInfo.IsHDROutput` passe à `false` et le journal consigne un avertissement (`OnError` le transmet lorsque `Debug_Mode` est activé).

Sur la sortie HDR, aucune image ne traverse le pipeline : `Snapshot_Get` renvoie donc `null` ; réglez `HDRMode` sur `SDR` là où des captures sont nécessaires. `MediaPlayerCoreX` lit les flux HDR en SDR : sa chaîne vidéo contient toujours des blocs d'effets et de superpositions.

## Mappage des tons en SDR

Lorsqu'un flux HDR10 ou HLG est lu en SDR dans un `VideoView` (ou un `VideoViewXSurface` dans une application .NET MAUI), le moteur de rendu le convertit en SDR par mappage des tons sur le GPU : l'image garde son contraste et ses couleurs au lieu de paraître grise et délavée. Cela couvre `HDRMode` réglé sur `SDR`, un écran qui n'annonce pas le format du flux (un boîtier TV SDR, un ancien téléphone), un décodeur matériel qui ne peut pas démarrer et les autres raisons ci-dessus. `HDRInfo.IsHDROutput` vaut `false`, et le journal indique `The HDR10 stream is tone-mapped to SDR.`

- Le mappage des tons suit la norme ITU-R BT.2390, comme sur Apple et Windows : les hautes lumières sont compressées vers le blanc de référence SDR de 203 cd/m², et les couleurs BT.2020 sont converties en BT.709.
- La luminance de crête vient des métadonnées de l'écran de mastering du flux, puis de son niveau de lumière du contenu (MaxCLL) ; un flux sans l'un ni l'autre, et tout flux HLG, est pris à 1000 cd/m².
- La source doit pouvoir indiquer le format du flux : l'entrée du moteur de rendu vient d'un `UniversalSourceBlock` à travers des blocs à une seule entrée vidéo (files d'attente, effets, incrustations, un tee, comme ceux que construit `MediaPlayerCoreX`), et aucun programme MPEG-TS n'est choisi. Les autres chaînes affichent le flux en SDR sans mappage des tons.
- Seul `VideoView` applique le mappage des tons. `VideoViewGL`, `VideoViewTX` et le `VideoViewX` de MAUI affichent le flux HDR sans lui, et le journal le signale.
- L'image traverse le GPU en RGB 8 bits : un dégradé doux, comme un ciel, peut montrer de légères bandes.
- Les GPU OpenGL ES 2.0 d'entrée de gamme sans shaders de fragments haute précision, comme les Mali-400 et Mali-450 de nombreux boîtiers Android TV, affichent le flux HDR sans mappage des tons, et le journal le signale : la vidéo y tomberait à quelques images par seconde.
- Les boîtiers Android TV sous Android 9 à puce Amlogic, comme le Xiaomi Mi Box S, convertissent en revanche le flux en SDR dans leur propre matériel vidéo, à pleine fréquence d'images : avec `HDRMode` sur `Auto`, le décodeur matériel dessine directement dans la `VideoView`. L'image remplit la vue : ce chemin n'est donc pris que lorsque le rapport d'aspect de la vue est celui de l'image ou que `Letterbox` est désactivé, et un changement ultérieur de `Letterbox` ou de la taille de la vue s'applique au démarrage suivant ; les sous-titres conservent le chemin GPU. `Snapshot_Get` y renvoie `null`, `HDRInfo.IsHDROutput` reste à `false` et, pendant la lecture d'un flux HDR10, le boîtier lui-même assombrit le reste de l'écran de l'application.
- Les sous-titres et le filigrane de la version d'essai passent par le mappage des tons avec l'image : les styles de sous-titres gris ou colorés et les bords adoucis du texte ressortent plus clairs ; un texte blanc ou jaune à contour noir s'affiche correctement.
- `Snapshot_Get` renvoie l'image déjà convertie, sans les sous-titres ni le filigrane d'essai, que la vue dessine par-dessus. Une licence communautaire conserve le filigrane d'essai et le logo dans l'image, et une rotation, un retournement ou une transformation GL y conserve les sous-titres et le filigrane d'essai. Les flux SDR gardent leur chemin habituel.

## Sous-titres sur la vidéo HDR

Les sous-titres conservent la sortie HDR. Le moteur de rendu les dessine sur un calque à part au-dessus de l'image, en SDR : le texte garde une luminosité normale sur la vidéo HDR et suit l'image. Les pistes intégrées et les fichiers externes (`SubtitleExternalFile`) sont pris en charge dans ces formats : texte comme SRT, ASS/SSA avec son propre style, et images DVD, Blu-ray (PGS) et DVB. Une piste intégrée qui a besoin d'un analyseur que le calque n'a pas, comme WebVTT en MP4, se comporte autrement : avec une telle piste sélectionnée, la vidéo est lue en SDR, avec mappage des tons, pour que les sous-titres s'affichent, et le journal en indique la raison. Passer à une telle piste pendant la lecture la laisse invisible, avec un avertissement dans le journal. Le télétexte et les sous-titres codés (closed captions) ne s'affichent pas sur Android. `UpdateSubtitleOverlay` modifie le décalage, la police du texte brut et la visibilité pendant la lecture.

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
