---
title: "Habillage graphique et incrustations en direct en C# .NET"
description: "Ajoutez synthés, logo, défilant, horloge et GIF à un mixage vidéo en direct en C#, modifiez-les à l'antenne et animez fondu, zoom, panoramique et squeezeback."
sidebar_label: Habillage graphique en direct
tags:
  - Media Blocks SDK
  - .NET
  - Windows
  - Live Video Compositor
  - Overlay
  - Text Overlay
  - Lower Third
  - MP4
  - C#
primary_api_classes:
  - LiveVideoCompositor
  - OverlayManagerText
  - OverlayManagerRectangle
  - OverlayManagerScrollingText
  - OverlayManagerImage
  - OverlayManagerDateTime
  - OverlayManagerGIF
  - OverlayManagerZoom
  - OverlayManagerPan
  - OverlayManagerSqueezeback
  - OverlayManagerFade
---

# Habillage graphique et incrustations vidéo en direct en C# .NET

[Media Blocks SDK .NET](https://www.visioforge.com/media-blocks-sdk-net){ .md-button .md-button--primary target="_blank" }

Ce guide pose un habillage graphique sur un mixage en direct construit avec le [Live Video Compositor](../LiveVideoCompositor/index.md)
(LVC) : un synthé avec un nom et une fonction, un bandeau défilant d'actualités, un logo qui apparaît et disparaît en
fondu, une horloge et un badge GIF animé. Les graphismes changent pendant que vous êtes à l'antenne, et le zoom, le
panoramique, le squeezeback et le fondu au noir animent toute l'image. C'est ce qu'une régie ou OBS Studio ajoute
par-dessus une émission, réalisé en quelques lignes de votre propre code C#.

![Broadcast Graphics Demo : un synthé, un logo, une horloge, un badge LIVE animé et un bandeau défilant rouge sur une vidéo](live-video-overlays-csharp.webp)

```mermaid
graph LR;
    File[Fichier vidéo en boucle]-->Mixer[Mixeur LVC];
    Mixer-->Overlays[Gestionnaire d'incrustations];
    Overlays-->Preview[Aperçu];
    Overlays-->MP4;
    Mixer-->Speakers[Haut-parleurs];
```

Le compositeur dessine ses incrustations après le mixeur, sur le programme terminé. Chaque sortie vidéo (l'aperçu, un
fichier MP4, un flux YouTube ou RTMP) porte donc les mêmes graphismes, et vous ne les dessinez qu'une fois.

## Prérequis

- Windows 10 ou 11 et un projet WPF ; la démo cible `net10.0-windows`.
- Paquets NuGet : `VisioForge.DotNet.MediaBlocks`, `VisioForge.CrossPlatform.Core.Windows.x64` et
  `VisioForge.CrossPlatform.Libav.Windows.x64`.
- Un fichier vidéo qui sert de programme.

[Téléchargez la version d'essai gratuite](https://www.visioforge.com/media-blocks-sdk-net?from=live-video-overlays-guide#download)
pour exécuter la démo sans licence.

## Étape 1 : créer le programme

Un compositeur 1920x1080 avec un aperçu, les haut-parleurs et un fichier vidéo en boucle comme image entière. Le
guide [Studio de diffusion en direct](live-streaming-studio-csharp.md) ajoute des caméras, l'écran et des scènes au
même compositeur ; les graphismes ci-dessous fonctionnent de la même façon sur n'importe quel mixage.

```csharp
var settings = new LiveVideoCompositorSettings(1920, 1080, VideoFrameRate.FPS_25)
{
    MixerType = LVCMixerType.OpenGL,
    AudioEnabled = true
};

_compositor = new LiveVideoCompositor(settings);

await _compositor.Output_AddAsync(new LVCVideoViewOutput("Preview", _compositor, VideoView1, autostart: true));
await _compositor.Output_AddAsync(new LVCAudioOutput("Speakers", _compositor, new AudioRendererBlock(), autostart: true));

// Le programme : un fichier vidéo en boucle, plein cadre.
var source = await UniversalSourceSettings.CreateAsync(fileName);
var info = source.GetInfo();
var input = new LVCVideoAudioInput("File", _compositor, new UniversalSourceBlock(source), info.GetVideoInfo(), info.GetAudioInfo(),
    new Rect(0, 0, 1920, 1080), autostart: true, live: false);
input.Pipeline.Loop = true;
await _compositor.Input_AddAsync(input);

await _compositor.StartAsync();
```

Les incrustations s'ajoutent, se mettent à jour et se retirent avec `Video_Overlay_Add`, `Video_Overlay_Update`,
`Video_Overlay_Remove` et `Video_Overlay_Clear`, avant le démarrage ou à tout moment pendant que le programme tourne.
Les coordonnées sont des pixels de l'image du programme.

## Étape 2 : lire l'horloge du programme

Chaque incrustation a un `StartTime` et un `EndTime`, et les fondus et mouvements ont leurs propres instants de
départ. Ce sont des temps sur la ligne de temps du compositeur, que renvoie `DurationAsync` : le temps écoulé depuis
le démarrage du compositeur. Lisez-le chaque fois qu'un graphisme doit commencer « maintenant ».

```csharp
// La ligne de temps du compositeur. Les débuts et fins des incrustations, les fondus et les mouvements s'y fixent.
private Task<TimeSpan> NowAsync() => _compositor.DurationAsync();
```

Un `EndTime` nul signifie « sans fin ». Une incrustation est dessinée de `StartTime` à `EndTime`, et le gestionnaire
d'incrustations la masque de lui-même à `EndTime`.

## Étape 3 : synthé

Un synthé est une barre de fond et deux lignes de texte. `ZIndex` garde le texte au-dessus de la barre : les éléments
de `ZIndex` plus faible sont dessinés en premier.

```csharp
_lowerThirdBar = new OverlayManagerRectangle(new SKRect(80, 840, 980, 1000))
{
    Color = new SKColor(16, 40, 90, 220),
    ZIndex = 1
};

_lowerThirdName = new OverlayManagerText(edName.Text, 110, 852)
{
    Font = new FontSettings("Segoe UI", "Bold", 48),
    Color = SKColors.White,
    ZIndex = 2
};

_lowerThirdTitle = new OverlayManagerText(edTitle.Text, 110, 924)
{
    Font = new FontSettings("Segoe UI", "Regular", 32),
    Color = new SKColor(140, 198, 63),
    ZIndex = 2
};
```

Mettez-le à l'antenne pendant dix secondes. `Video_Overlay_Update` ajoute un élément la première fois puis applique
les propriétés modifiées, si bien que le même appel le réaffiche plus tard.

```csharp
var now = await NowAsync();
foreach (var element in new IOverlayManagerElement[] { _lowerThirdBar, _lowerThirdName, _lowerThirdTitle })
{
    element.StartTime = now;
    element.EndTime = now + TimeSpan.FromSeconds(10);

    // Ajoute l'élément la première fois, applique la nouvelle fenêtre ensuite.
    _compositor.Video_Overlay_Update(element);
}
```

Changez le texte à l'antenne, ou retirez le synthé avant la fin de ses dix secondes :

```csharp
// Nouveau texte à l'antenne ; la fenêtre de temps est conservée.
_lowerThirdName.Text = edName.Text;
_lowerThirdTitle.Text = edTitle.Text;
_compositor.Video_Overlay_Update(_lowerThirdName);
_compositor.Video_Overlay_Update(_lowerThirdTitle);
```

```csharp
var now = await NowAsync();
foreach (var element in new IOverlayManagerElement[] { _lowerThirdBar, _lowerThirdName, _lowerThirdTitle })
{
    element.EndTime = now;
    _compositor.Video_Overlay_Update(element);
}
```

## Étape 4 : bandeau défilant

`OverlayManagerScrollingText` dessine une bande et y fait défiler son texte ; avec `Infinite`, le texte repart quand
il est sorti de l'image.

```csharp
// Une bande rouge en bas de l'image ; le texte défile de droite à gauche et repart à la fin.
_ticker = new OverlayManagerScrollingText(edTicker.Text, 0, 1020, speed: 4)
{
    Font = new FontSettings("Segoe UI", "Bold", 32),
    Color = SKColors.White,
    BackgroundTransparent = false,
    BackgroundColor = new SKColor(204, 0, 0),
    Width = 1920,
    Height = 60,
    Infinite = true
};

_compositor.Video_Overlay_Add(_ticker);
```

Le défilant dessine son texte une fois et fait défiler cette image. Après une modification de `Text`, appelez la
méthode `Update` du défilant lui-même pour qu'il dessine le nouveau texte :

```csharp
_ticker.Text = edTicker.Text;
_ticker.Update();
```

Retirez le défilant avec `_compositor.Video_Overlay_Remove(_ticker)`.

## Étape 5 : logo en fondu entrant et sortant

Une incrustation d'image sait faire son propre fondu : `StartFadeIn` et `StartFadeOut` prennent un instant de départ
sur l'horloge du programme et une durée. Un PNG garde sa transparence.

```csharp
var now = await NowAsync();
if (cbLogo.IsChecked == true)
{
    if (_logo == null)
    {
        _logo = new OverlayManagerImage(Path.Combine(AssetsFolder, "logo.png"), 1540, 40);
        _compositor.Video_Overlay_Add(_logo);
    }

    // Fondu entrant en une seconde, puis le logo reste.
    _logo.EndTime = TimeSpan.Zero;
    _logo.StartFadeIn(now, TimeSpan.FromSeconds(1));
}
else
{
    // Fondu sortant en une seconde ; le logo n'est plus dessiné après EndTime.
    _logo.StartFadeOut(now, TimeSpan.FromSeconds(1));
    _logo.EndTime = now + TimeSpan.FromSeconds(1);
}

_compositor.Video_Overlay_Update(_logo);
```

Le même objet entre et sort en fondu aussi souvent que nécessaire. `StartAnimation` déplace et redimensionne une
incrustation d'image sur une durée de la même manière, pour un logo qui glisse à l'écran.

## Étape 6 : horloge

`OverlayManagerDateTime` est une incrustation de texte qui affiche l'heure courante, mise en forme par une chaîne de
format de date et d'heure .NET et redessinée à chaque image. Une plaque semi-transparente derrière elle la garde
lisible sur une image claire.

```csharp
_clock = new OverlayManagerDateTime(210, 48)
{
    Format = "HH:mm:ss",
    Font = new FontSettings("Segoe UI", "Bold", 36),
    Color = SKColors.White,
    Background = new OverlayManagerBackgroundRectangle { Color = new SKColor(0, 0, 0, 150), Margin = new Rect(10, 2, 10, 2) }
};

_compositor.Video_Overlay_Add(_clock);
```

## Étape 7 : GIF animé

Un GIF animé est joué en boucle à sa propre fréquence d'images. La démo s'en sert pour un badge LIVE qui pulse.

```csharp
_live = new OverlayManagerGIF(Path.Combine(AssetsFolder, "live.gif"), new SKPoint(40, 40));
_compositor.Video_Overlay_Add(_live);
```

`Video_Overlay_Remove` libère aussi une incrustation d'image, GIF ou SVG : créez-en une nouvelle pour l'afficher de
nouveau.

## Étape 8 : animer l'image

Le zoom, le panoramique et le squeezeback transforment l'image dessinée avant eux, et le gestionnaire d'incrustations
dessine dans l'ordre des `ZIndex`. Donnez-leur un `ZIndex` inférieur à celui de vos graphismes et seule la vidéo
bouge ; avec le même `ZIndex` que les graphismes ajoutés avant, les graphismes sont zoomés et déplacés avec elle.

```csharp
// Le zoom, le panoramique et le squeezeback transforment ce qui est dessiné avant eux : un ZIndex inférieur
// à celui des graphismes déplace l'image et laisse les graphismes en place.
private const int PictureZIndex = -1;
```

### Zoom

```csharp
_zoom = new OverlayManagerZoom(1.5, 1.5) { ZIndex = PictureZIndex };
_compositor.Video_Overlay_Add(_zoom);
```

Retirez l'élément de zoom pour revenir à l'image entière.

### Panoramique

Un panoramique passe d'un rectangle de l'image à un autre pendant sa fenêtre de temps, avec une courbe
d'accélération, et garde la dernière position ensuite.

```csharp
// De l'image entière à son quart central en cinq secondes ; la dernière position est gardée ensuite.
var now = await NowAsync();
_pan = new OverlayManagerPan(
    0, 0, 1920, 1080,
    480, 270, 960, 540,
    now, now + TimeSpan.FromSeconds(5))
{
    Easing = OverlayManagerPanEasing.EaseInOut,
    ZIndex = PictureZIndex
};

_compositor.Video_Overlay_Add(_pan);
```

### Squeezeback

Un squeezeback réduit l'image en direct dans un coin et affiche un fond plein cadre autour : l'aspect « à suivre » ou
générique d'une chaîne de télévision. `AnimateVideo` amène l'image de son premier rectangle au rectangle cible dans
le temps indiqué. Avec `VideoOnTop = true`, l'image est dessinée sur le fond ; sans lui, le fond est dessiné sur
l'image, ce qui convient à un PNG avec une fenêtre transparente.

![Squeezeback dans la Broadcast Graphics Demo : la vidéo réduite en haut à gauche sur un fond « à suivre », avec le badge, l'horloge et le défilant toujours par-dessus](live-video-overlays-squeezeback.webp)

```csharp
var now = await NowAsync();
_squeezeback = new OverlayManagerSqueezeback(Path.Combine(AssetsFolder, "squeezeback.png"), new Rect(0, 0, 1920, 1080))
{
    VideoOnTop = true,
    ZIndex = PictureZIndex
};

_squeezeback.AnimateVideo(new Rect(40, 40, 1320, 760), now, TimeSpan.FromSeconds(1), OverlayManagerPanEasing.EaseInOut);
_compositor.Video_Overlay_Add(_squeezeback);
```

`Rect` prend gauche, haut, droite et bas.

### Fondu au noir

`OverlayManagerFade` fond tout le programme, graphismes compris, quand son `ZIndex` est au-dessus d'eux. Après un
fondu sortant, l'image reste noire jusqu'à un fondu entrant.

```csharp
// Un fondu d'une seconde de tout le programme, graphismes compris ; après un fondu sortant l'image reste noire.
if (_fade != null)
{
    _compositor.Video_Overlay_Remove(_fade);
}

var now = await NowAsync();
_fade = new OverlayManagerFade(type, now, now + TimeSpan.FromSeconds(1)) { ZIndex = 10 };
_compositor.Video_Overlay_Add(_fade);
```

`type` vaut `OverlayManagerFadeType.FadeOut` pour le fondu au noir et `OverlayManagerFadeType.FadeIn` pour le retour.

## Étape 9 : enregistrer le programme avec ses graphismes

Les graphismes font partie du programme : un enregistrement lancé à tout moment les porte.

```csharp
var output = new LVCVideoAudioOutput("MP4", _compositor,
    new MP4OutputBlock(new MP4SinkSettings(file), new OpenH264EncoderSettings(), new AVENCAACEncoderSettings()),
    autostart: false);
await _compositor.Output_AddAsync(output, start: true);
```

Une sortie YouTube, Facebook ou RTMP ajoutée de la même façon les porte aussi ; le guide
[Studio de diffusion en direct](live-streaming-studio-csharp.md) montre ces sorties.

## Incrustations dans la Live Video Compositor Demo

La Live Video Compositor Demo principale a une rangée minimale d'incrustations sous Controls : ajouter un texte,
ajouter une image, tout retirer. C'est la même API sur un compositeur avec n'importe quelles sources et sorties.

![La Live Video Compositor Demo avec une incrustation de texte en bas à gauche et une incrustation d'image en haut à droite du programme](live-video-compositor-demo-overlays.webp)

## Démos

- **[Broadcast Graphics Demo](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Blocks%20SDK/WPF/CSharp/Broadcast%20Graphics%20Demo)** (WPF) : les graphismes de ce guide sur une vidéo en boucle, avec enregistrement MP4.
- **[Live Video Compositor Demo](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Blocks%20SDK/WPF/CSharp/Live%20Video%20Compositor%20Demo)** (WPF) : tous les types de sources et de sorties du LVC, avec des incrustations de texte et d'image.
- **[Live Streaming Studio Demo](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Blocks%20SDK/WPF/CSharp/Live%20Streaming%20Studio%20Demo)** (WPF) : sources, scènes, enregistrement et diffusion.

Vidéo des captures d'écran : [*Sintel*](https://durian.blender.org/) © Blender Foundation,
[CC BY 3.0](https://creativecommons.org/licenses/by/3.0/).

## FAQ

### Puis-je ajouter un habillage à la manière d'OBS à ma propre application .NET ?

Oui. Les synthés, défilants, logos, horloges et transitions qu'OBS Studio ajoute par ses sources et ses plugins sont
ici des objets .NET : vous les créez dans le code, les modifiez depuis votre propre interface ou vos données, et ils
atteignent chaque sortie de votre application sans fenêtre ni programme à part.

### Les incrustations apparaissent-elles dans l'enregistrement et le flux ?

Oui. Le gestionnaire d'incrustations dessine sur le programme mixé avant sa répartition vers les sorties : l'aperçu,
chaque enregistrement et chaque flux montrent les mêmes graphismes.

### Pourquoi mes graphismes disparaissent-ils quand je zoome ou fais un panoramique ?

Le zoom, le panoramique et le squeezeback transforment tout ce qui est dessiné avant eux. Donnez-leur un `ZIndex`
inférieur à celui des graphismes, comme à l'étape 8, et seule la vidéo bouge.

### J'ai changé le texte du défilant et rien ne s'est passé. Pourquoi ?

Le texte défilant est dessiné une fois dans une image. Appelez `Update()` sur le `OverlayManagerScrollingText` après
avoir changé `Text`, comme à l'étape 4.

### Puis-je utiliser un logo SVG ?

Oui. `OverlayManagerSVG` prend un fichier SVG et une position et s'ajoute comme toute autre incrustation ; il reste
net à toute résolution du programme.

## Voir aussi

- [Référence du Live Video Compositor](../LiveVideoCompositor/index.md)
- [Bloc Overlay Manager](../VideoProcessing/OverlayManagerBlock.md)
- [Studio de diffusion en direct en C#](live-streaming-studio-csharp.md)
- [Sortie MP4](../../general/output-formats/mp4.md)
