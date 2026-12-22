---
title: NVIDIA Relighting et fonds avec panoramas HDRI en C# .NET
description: Rééclairez les personnes d'une vidéo avec un panorama HDRI et remplacez le fond sur GPU NVIDIA RTX avec NvidiaRelightingBlock dans Media Blocks SDK.
sidebar_label: Relighting
tags:
  - Media Blocks SDK
  - Media Player SDK
  - Video Capture SDK
  - .NET
  - Windows
  - Linux
primary_api_classes:
  - NvidiaRelightingBlock
  - NvidiaRelightingVideoEffect
  - NvidiaRelightingSettings
  - NvidiaRelightingBackgroundMode
  - NvidiaRelightingMatteSource

---

# NVIDIA Relighting

[Media Blocks SDK .NET](https://www.visioforge.com/media-blocks-sdk-net){ .md-button .md-button--primary target="_blank" }

NVIDIA Relighting exécute sur un GPU RTX des modèles d'IA qui éclairent la personne de la vidéo comme si elle se trouvait dans un panorama HDRI, par exemple un studio photo ou un champ ensoleillé. Un masque sépare d'abord la personne de l'arrière-plan. La personne rééclairée est ensuite placée sur l'arrière-plan d'origine, sur une image de votre choix, sur le panorama lui-même ou sur rien. Le SDK l'exécute avec `NvidiaRelightingBlock` dans les pipelines Media Blocks et avec `NvidiaRelightingVideoEffect` dans `MediaPlayerCoreX` et `VideoCaptureCoreX`.

La taille d'image, la fréquence d'images et les horodatages ne changent pas, et l'audio passe tel quel.

![Une même image de trois façons : l'original, la personne éclairée par le panorama d'un studio photo sur l'arrière-plan d'origine, et la personne sur le panorama projeté](relighting-before-after.webp)

## Configuration requise

| Élément | Exigence |
| --- | --- |
| Système | Windows x64, ou Linux x64 avec GStreamer 1.24 ou ultérieur (Ubuntu 24.04 et suivants) |
| GPU | NVIDIA RTX avec Tensor Cores : Turing (RTX 20) ou plus récent |
| Pilote | 570.65 ou ultérieur |
| Runtime NVIDIA | NVIDIA Video Effects (VFX) SDK 1.3 avec la fonctionnalité `nvvfxrelighting`, et `nvvfxgreenscreen` pour le masque par IA |
| Package du SDK | `VisioForge.CrossPlatform.Core.Windows.x64` ou `VisioForge.CrossPlatform.Core.Linux.x64` |
| Panorama | Un HDRI équirectangulaire, `.hdr` ou `.exr`, au format 2:1 |

Les packages du SDK n'incluent pas le runtime NVIDIA. Installez-le sur chaque machine qui exécute l'effet.

## Installer le runtime NVIDIA

1. Téléchargez le NVIDIA VFX SDK pour Windows depuis NVIDIA NGC et décompressez-le, par exemple dans `C:\NVIDIA\VideoFX`.
2. Créez une clé d'API NGC dans votre compte NGC.
3. Dans PowerShell, installez les fonctionnalités Relighting et AI Green Screen :

```powershell
$Env:NGC_CLI_API_KEY = "<your-ngc-api-key>"
Set-ExecutionPolicy Bypass -Scope Process
cd C:\NVIDIA\VideoFX\features
.\install_feature.ps1 -features nvvfxrelighting,nvvfxgreenscreen
```

4. Indiquez au SDK où se trouve le runtime, de l'une de ces trois façons :
    - renseignez `SdkPath` dans les paramètres avec le dossier du SDK ;
    - définissez la variable d'environnement `NV_VIDEO_EFFECTS_PATH` sur ce dossier ;
    - installez dans le dossier par défaut, `%ProgramFiles%\NVIDIA Corporation\NVIDIA Video Effects`.

Si vous utilisez uniquement votre propre masque (voir [Le masque](#le-masque)), `nvvfxgreenscreen` n'est pas nécessaire.

Sous Linux, installez le NVIDIA VFX SDK pour Linux comme le décrit le guide [Get Started on Linux](https://docs.nvidia.com/maxine/vfx/LinuxVFXSDK/GetStartedonLinux.html) de NVIDIA, puis les deux fonctionnalités avec `features/install_feature.sh`. Le dossier par défaut y est `/usr/local/VideoFX`. Le GStreamer de la distribution doit aussi fournir `libgstcuda-1.0` et les éléments CUDA (`gstreamer1.0-plugins-bad` sous Ubuntu).

Le runtime se charge une fois par processus, depuis le premier dossier utilisé. Pour changer de dossier, redémarrez l'application. Un même runtime sert à Relighting, TrueHDR, Video Super Resolution et Video Frame Generation : installez toutes les fonctionnalités utilisées dans le même dossier.

Le NVIDIA VFX SDK est soumis à sa propre licence NVIDIA. Lisez-la avant de déployer, surtout sur des serveurs ou des machines partagées par plusieurs personnes.

## Vérifier la disponibilité

`CheckAvailability` charge le runtime, vérifie le GPU et le pilote, puis exécute l'effet une fois sur une image de test. Il vérifie la fonctionnalité AI Green Screen seulement si `MatteSource` en a besoin. Son statut indique ce qui manque :

| Statut | Signification |
| --- | --- |
| `Available` | L'effet peut s'exécuter avec ces paramètres. |
| `PluginNotFound` | Le plugin du SDK est absent : vérifiez le package `VisioForge.CrossPlatform.Core.Windows.x64` ou `.Linux.x64`. |
| `RuntimeNotFound` | Aucun runtime NVIDIA VFX dans le dossier indiqué ni dans le dossier par défaut. |
| `FeatureNotInstalled` | Le runtime est présent, mais la fonctionnalité Relighting ou AI Green Screen manque. `Message` indique laquelle. |
| `GpuNotSupported` | Le GPU est antérieur à Turing. |
| `DriverNotSupported` | Le pilote NVIDIA est trop ancien. |
| `Error` | Autre échec ; `Message` contient les détails fournis par NVIDIA. |

```csharp
var availability = NvidiaRelightingBlock.CheckAvailability(new NvidiaRelightingSettings
{
    SdkPath = @"C:\NVIDIA\VideoFX"
});

if (!availability.IsAvailable)
{
    Console.WriteLine($"{availability.Status}: {availability.Message}");
    return;
}
```

La vérification charge les modèles, ce qui prend une ou deux secondes. Lancez-la une fois au démarrage, pas pour chaque fichier.

## Panoramas HDRI

La lumière provient d'un panorama HDRI équirectangulaire : une image de 360° sur 180° au format 2:1, enregistrée en Radiance HDR (`.hdr`) ou OpenEXR (`.exr`). Un panorama 2K (2048 x 1024) suffit. Les fichiers plus grands se chargent plus lentement.

[Poly Haven](https://polyhaven.com/hdris) publie des centaines de panoramas de ce type sous licence CC0, libres pour tout usage. Le NVIDIA Relighting Demo en fournit trois.

Un fichier absent, d'une autre extension, qui n'est pas au format 2:1 ou qui ne se décode pas est refusé avec son nom et la raison. Le SDK n'étire jamais un panorama et ne se rabat jamais sur un panorama par défaut.

`Pan` fait tourner le panorama autour de la personne, de sorte que la lumière vient d'un autre côté. `VerticalFieldOfView` définit la part du panorama visible derrière la personne dans le mode d'arrière-plan `Environment`.

## Arrière-plans

| `BackgroundMode` | Ce qui se trouve derrière la personne |
| --- | --- |
| `Original` | L'arrière-plan d'origine de l'image. Seule la personne est rééclairée. |
| `Image` | `BackgroundImageFile` (`.png`, `.jpg`, `.jpeg` ou `.bmp`), mise à l'échelle pour couvrir l'image et recadrée au centre. |
| `Environment` | Le panorama lui-même, vu depuis `Pan` avec `VerticalFieldOfView`. |
| `Transparent` | Rien : la personne sort avec le masque dans le canal alpha (droit, non prémultiplié). Media Blocks uniquement. |

## Le masque

Le masque indique à l'effet quels pixels appartiennent à la personne.

- `NvidiaRelightingMatteSource.AIGreenScreen` (par défaut) exécute NVIDIA AI Green Screen sur chaque image. `GreenScreenMode` choisit `Quality` ou `Performance` ; `Performance` est plus rapide.
- `NvidiaRelightingMatteSource.InputAlpha` prend le masque dans le canal alpha de la vidéo entrante : 255 correspond à la personne, 0 à l'arrière-plan. Utilisez-le quand le masque vient d'ailleurs : une incrustation chroma key, votre propre modèle de segmentation ou une vidéo avec alpha.

## Paramètres

| Propriété | Défaut | Plage | Remarques |
| --- | --- | --- | --- |
| `HdriFile` | null | | Le panorama, `.hdr` ou `.exr`, 2:1. Obligatoire. |
| `Pan` | 0 | -360 à 360 | Degrés de rotation du panorama autour de la personne. |
| `VerticalFieldOfView` | 60 | 10 à 170 | Degrés du panorama visibles derrière la personne en mode `Environment`. |
| `BackgroundMode` | `Original` | | Voir [Arrière-plans](#arriere-plans). |
| `BackgroundImageFile` | null | | Image d'arrière-plan pour le mode `Image`. |
| `MatteSource` | `AIGreenScreen` | | Voir [Le masque](#le-masque). |
| `GreenScreenMode` | `Quality` | | `Quality` ou `Performance`. |
| `SdkPath` | null | | Dossier du NVIDIA VFX SDK. Avec null, le SDK utilise `NV_VIDEO_EFFECTS_PATH`, puis le dossier d'installation par défaut. À définir avant le démarrage du pipeline. |

Tous les paramètres sauf `SdkPath` peuvent changer pendant la lecture. `Validate()` vérifie les valeurs et les fichiers ; le constructeur du bloc, `ApplySettings` et l'effet l'appellent et lèvent `ArgumentException` (`ArgumentOutOfRangeException` pour une valeur hors plage) en nommant la propriété fautive.

## Pipeline Media Blocks

```mermaid
graph LR;
    UniversalSourceBlock-->NvidiaRelightingBlock-->H264EncoderBlock-->MP4SinkBlock;
```

Éclairer un présentateur avec le panorama d'un studio et le placer sur une image d'arrière-plan :

```csharp
var pipeline = new MediaBlocksPipeline();

var source = new UniversalSourceBlock(await UniversalSourceSettings.CreateAsync(new Uri("presenter.mp4")));

var relighting = new NvidiaRelightingBlock(new NvidiaRelightingSettings
{
    HdriFile = "studio_small_05_2k.hdr",
    BackgroundMode = NvidiaRelightingBackgroundMode.Image,
    BackgroundImageFile = "office.jpg",
});

var encoder = new H264EncoderBlock(new NVENCH264EncoderSettings());
var aac = new AACEncoderBlock();
var sink = new MP4SinkBlock(new MP4SinkSettings("relit.mp4"));

pipeline.Connect(source.VideoOutput, relighting.Input);
pipeline.Connect(relighting.Output, encoder.Input);
pipeline.Connect(encoder.Output, sink.CreateNewInput(MediaBlockPadMediaType.Video));
pipeline.Connect(source.AudioOutput, aac.Input);
pipeline.Connect(aac.Output, sink.CreateNewInput(MediaBlockPadMediaType.Audio));

await pipeline.StartAsync();
```

Pour tourner la lumière ou changer d'arrière-plan pendant la lecture :

```csharp
relighting.Settings.Pan = 90;
relighting.Settings.BackgroundMode = NvidiaRelightingBackgroundMode.Environment;
relighting.ApplySettings();
```

Le changement s'applique à partir de l'image suivante. Un nouveau panorama ou une nouvelle image d'arrière-plan est lu et décodé dans `ApplySettings`, sur le thread appelant ; un panorama 2K prend une fraction de seconde. Si le fichier est inutilisable, l'événement `OnError` du pipeline indique son nom et la raison.

La sortie est en RGBA. En mode `Transparent`, gardez-la dans un format avec alpha, par exemple vers un compositeur ou un `VideoSampleGrabberBlock` avec `VideoFormatX.RGBA` ; un encodeur H.264 ou HEVC supprime l'alpha.

#### Informations sur le bloc

Nom : NvidiaRelightingBlock.

| Direction de la broche | Type de média | Nombre de broches |
| --- | :---: | :---: |
| Entrée vidéo | Vidéo non compressée | 1 |
| Sortie vidéo | Vidéo non compressée, RGBA | 1 |

## MediaPlayerCoreX et VideoCaptureCoreX

Le même effet fonctionne dans les moteurs X :

```csharp
var settings = new NvidiaRelightingSettings
{
    HdriFile = "brown_photostudio_02_2k.hdr",
    BackgroundMode = NvidiaRelightingBackgroundMode.Environment,
};

await capture.Video_Effects_AddOrUpdateAsync(new NvidiaRelightingVideoEffect(settings));
```

Pour modifier un paramètre pendant que le moteur tourne, changez `Settings` sur l'effet et appelez `OnUpdateCall()`. Les moteurs X ne transmettent pas l'alpha à leurs rendus ni à leurs encodeurs : `NvidiaRelightingVideoEffect` refuse donc `Transparent` avec une `ArgumentException` ; utilisez `NvidiaRelightingBlock` pour ce mode.

## Performances

Le coût dépend du GPU et presque pas de la taille d'image. Sur une RTX 4070 Ti, nous avons mesuré environ 15 ms par image pour AI Green Screen et Relighting ensemble, presque autant de 480 x 270 jusqu'à la 4K. Le chargement des deux modèles à l'arrivée de la première image a pris moins d'une seconde, et chaque effet en cours utilisait environ 1 Go de mémoire GPU. Mesurez sur votre matériel cible : faites passer un fichier par le bloc vers un encodeur et un sink de fichier sans rendu, puis divisez le nombre d'images par le temps écoulé.

Le NVIDIA Relighting Demo des exemples WPF de Media Blocks SDK prend une caméra ou un fichier et permet de choisir le panorama, de tourner la lumière, de changer d'arrière-plan et d'enregistrer en MP4.

## Dépannage

- **« The HDRI file ... is 1366x1024; an equirectangular panorama with a 2:1 aspect ratio is required. »** L'image n'est pas un panorama équirectangulaire. Utilisez un `.hdr` ou `.exr` au format 2:1.
- **« The background mode 'image' needs a background image file ».** Renseignez `BackgroundImageFile` ou choisissez un autre `BackgroundMode`.
- **`FeatureNotInstalled`.** Exécutez `install_feature.ps1 -features nvvfxrelighting,nvvfxgreenscreen` dans le dossier du SDK utilisé par l'effet.
- **Toute l'image est rééclairée, arrière-plan compris.** `MatteSource` vaut `InputAlpha` et la vidéo n'a pas d'alpha, donc chaque pixel compte comme la personne. Utilisez `AIGreenScreen`.

## Plateformes

Windows x64 et Linux x64 avec un GPU NVIDIA RTX.
