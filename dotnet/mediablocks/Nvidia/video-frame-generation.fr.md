---
title: NVIDIA Video Frame Generation dans les pipelines C# .NET
description: Doublez ou quadruplez la fréquence d'images sur GPU NVIDIA RTX avec NvidiaVideoFrameGenerationBlock dans Media Blocks SDK et les moteurs X.
sidebar_label: Génération d'images
tags:
  - Media Blocks SDK
  - Media Player SDK
  - Video Capture SDK
  - .NET
  - Windows
  - Linux
primary_api_classes:
  - NvidiaVideoFrameGenerationBlock
  - NvidiaVideoFrameGenerationVideoEffect
  - NvidiaVideoFrameGenerationSettings
  - NvidiaVideoFrameGenerationMultiplier

---

# NVIDIA Video Frame Generation

[Media Blocks SDK .NET](https://www.visioforge.com/media-blocks-sdk-net){ .md-button .md-button--primary target="_blank" }

NVIDIA Video Frame Generation exécute sur un GPU RTX un modèle d'IA qui crée de nouvelles images entre deux images de la source. Une vidéo à 30 i/s est ainsi lue à 60 ou 120 i/s. Le SDK le propose via `NvidiaVideoFrameGenerationBlock` dans les pipelines Media Blocks et via `NvidiaVideoFrameGenerationVideoEffect` dans `MediaPlayerCoreX` et `VideoCaptureCoreX`.

Chaque image de la source sort sans modification, à son propre horodatage. Les images générées sont placées à intervalles réguliers entre deux images de la source : la vidéo dure aussi longtemps qu'avant et reste synchronisée avec l'audio. Avec une fréquence d'images variable, chaque image générée divise son propre intervalle. La taille et le format des images ne changent pas ; la vidéo 8 bits et 10 bits est prise en charge, et les images restent dans la mémoire du GPU de l'envoi jusqu'au téléchargement.

## Horodatage des images

Avec un multiplicateur M, chaque intervalle de la source entre l'image A et l'image B reçoit M-1 nouvelles images à A + (B-A)·k/M. L'image d'origine A sort en premier, avec une durée de (B-A)/M. La dernière image du flux conserve sa propre durée.

L'effet doit recevoir l'image B avant d'écrire les images entre A et B : la sortie a donc une image de la source de retard sur l'entrée. La latence du pipeline augmente de la durée d'une image de la source.

Aucune image n'est générée à travers :

- la fin du flux, une recherche, un vidage (flush) ou un nouveau segment ;
- un changement de caps ;
- un événement de trou (gap) ou un tampon marqué comme discontinuité ;
- un horodatage qui recule ;
- un intervalle de plus de quatre images de la source, ou de plus d'une seconde lorsque la source n'a pas de fréquence d'images.

Dans ces cas, l'image qui précède la coupure sort seule, avec sa propre durée, et la génération reprend à partir de la paire suivante.

## Configuration requise

| Élément | Exigence |
| --- | --- |
| Système d'exploitation | Windows x64, ou Linux x64 avec GStreamer 1.24 ou ultérieur (Ubuntu 24.04 et ultérieur) |
| GPU | NVIDIA RTX avec Tensor Cores : Ada (RTX 40) ou ultérieur |
| Pilote | 570.65 ou ultérieur |
| Runtime NVIDIA | NVIDIA Video Effects (VFX) SDK 1.3 avec la fonctionnalité `nvvfxvideoframegeneration` et ses modèles |
| Package du SDK | `VisioForge.CrossPlatform.Core.Windows.x64` ou `VisioForge.CrossPlatform.Core.Linux.x64` |

Les packages du SDK n'incluent pas le runtime NVIDIA. Installez-le sur chaque machine qui exécute l'effet. Sous Linux, le GStreamer de la distribution doit aussi fournir `libgstcuda-1.0` et les éléments CUDA (`gstreamer1.0-plugins-bad` sous Ubuntu).

## Installer le runtime NVIDIA

Sous Windows :

1. Téléchargez NVIDIA VFX SDK pour Windows depuis NVIDIA NGC et décompressez-le, par exemple dans `C:\NVIDIA\VideoFX`.
2. Créez une clé d'API NGC dans votre compte NGC.
3. Dans PowerShell, installez la fonctionnalité. Le script détecte le GPU et télécharge les modèles correspondants :

```powershell
$Env:NGC_CLI_API_KEY = "<your-ngc-api-key>"
Set-ExecutionPolicy Bypass -Scope Process
cd C:\NVIDIA\VideoFX\features
.\install_feature.ps1 -features nvvfxvideoframegeneration
```

Sous Linux, installez NVIDIA VFX SDK pour Linux comme le décrit le guide [Get Started on Linux](https://docs.nvidia.com/maxine/vfx/LinuxVFXSDK/GetStartedonLinux.html) de NVIDIA, puis installez la fonctionnalité `nvvfxvideoframegeneration` avec `features/install_feature.sh`.

Indiquez ensuite au SDK où se trouve le runtime, de l'une de ces trois façons :

- définissez `SdkPath` dans les paramètres sur le dossier du SDK ;
- définissez la variable d'environnement `NV_VIDEO_EFFECTS_PATH` sur ce dossier ;
- installez-le dans le dossier par défaut : `%ProgramFiles%\NVIDIA Corporation\NVIDIA Video Effects` sous Windows, `/usr/local/VideoFX` sous Linux.

Le runtime est chargé une seule fois par processus, depuis le premier dossier utilisé. Pour utiliser un autre dossier, redémarrez l'application.

NVIDIA VFX SDK est fourni avec sa propre licence NVIDIA. Lisez-la avant le déploiement, en particulier sur des serveurs ou des machines utilisées par plusieurs personnes.

## Vérifier la disponibilité

`CheckAvailability` charge le runtime, vérifie le GPU et le pilote, et génère une image de test. Son état indique ce qui manque :

| État | Signification |
| --- | --- |
| `Available` | L'effet peut s'exécuter avec ces paramètres. |
| `PluginNotFound` | Le plugin du SDK est absent : vérifiez le package `VisioForge.CrossPlatform.Core` de votre plateforme et, sous Linux, GStreamer 1.24 avec `libgstcuda-1.0`. |
| `RuntimeNotFound` | Aucun runtime NVIDIA VFX dans le dossier indiqué ni dans le dossier par défaut. |
| `FeatureNotInstalled` | Le runtime est présent, mais pas la fonctionnalité Video Frame Generation ou ses modèles. Installez la fonctionnalité. |
| `GpuNotSupported` | Le GPU est antérieur à Ada (RTX 40). |
| `DriverNotSupported` | Le pilote NVIDIA est trop ancien. |
| `Error` | Autre échec ; `Message` contient les détails fournis par NVIDIA. |

```csharp
var settings = new NvidiaVideoFrameGenerationSettings(NvidiaVideoFrameGenerationMultiplier.X2)
{
    SdkPath = @"C:\NVIDIA\VideoFX"
};

var availability = NvidiaVideoFrameGenerationBlock.CheckAvailability(settings);
if (!availability.IsAvailable)
{
    Console.WriteLine($"{availability.Status}: {availability.Message}");
    return;
}
```

La vérification charge le modèle, ce qui prend une ou deux secondes. Exécutez-la une fois au démarrage, pas pour chaque fichier.

## Paramètres

| Propriété | Valeur par défaut | Remarques |
| --- | --- | --- |
| `Multiplier` | `X2` | `X2` double la fréquence d'images, `X4` la multiplie par quatre. |
| `Quality` | `Medium` | `Low`, `Medium` ou `High`. Une qualité plus élevée demande plus de temps GPU. |
| `AutomaticShotChangeDetection` | `true` | NVIDIA détecte les changements de plan et répète l'image au lieu de mélanger deux scènes. |
| `SdkPath` | null | Dossier de NVIDIA VFX SDK. Avec null, `NV_VIDEO_EFFECTS_PATH` est utilisé, puis le dossier d'installation par défaut. |

`Validate()` vérifie les valeurs ; le constructeur du bloc et l'effet l'appellent et lèvent `ArgumentOutOfRangeException` avec le nom de la propriété incorrecte. Les paramètres s'appliquent au démarrage du pipeline. Pour les modifier, arrêtez le pipeline et redémarrez-le.

## Pipeline Media Blocks

```mermaid
graph LR;
    UniversalSourceBlock-->NvidiaVideoFrameGenerationBlock-->VideoRendererBlock;
```

```csharp
var pipeline = new MediaBlocksPipeline();

var source = new UniversalSourceBlock(await UniversalSourceSettings.CreateAsync(new Uri("input.mp4"), renderAudio: false));

// 30 i/s en entrée, 60 i/s en sortie
var vfg = new NvidiaVideoFrameGenerationBlock(new NvidiaVideoFrameGenerationSettings(NvidiaVideoFrameGenerationMultiplier.X2));

var renderer = new VideoRendererBlock(pipeline, VideoView1);

pipeline.Connect(source.VideoOutput, vfg.Input);
pipeline.Connect(vfg.Output, renderer.Input);

await pipeline.StartAsync();
```

Pour enregistrer le résultat, connectez la sortie du bloc à un encodeur et à un sink, par exemple `H264EncoderBlock` avec `NVENCH264EncoderSettings` et `MP4SinkBlock`. Le fichier reçoit la nouvelle fréquence d'images. Pour une vidéo 10 bits, utilisez `HEVCEncoderBlock` avec `NVENCHEVCEncoderSettings { Profile = NVENCHEVCProfile.Main10 }`.

#### Informations sur le bloc

Nom : NvidiaVideoFrameGenerationBlock.

| Direction de la broche | Type de média | Nombre de broches |
| --- | :---: | :---: |
| Entrée vidéo | Vidéo non compressée | 1 |
| Sortie vidéo | Vidéo non compressée | 1 |

## MediaPlayerCoreX et VideoCaptureCoreX

Le même effet fonctionne dans les moteurs X. Ajoutez-le avant le début de la lecture ou de la capture :

```csharp
var settings = new NvidiaVideoFrameGenerationSettings(NvidiaVideoFrameGenerationMultiplier.X2);
await player.Video_Effects_AddOrUpdateAsync(new NvidiaVideoFrameGenerationVideoEffect(settings));
await player.PlayAsync();
```

`VideoCaptureCoreX` accepte l'effet de la même façon via `Video_Effects_AddOrUpdateAsync`, et ses sorties enregistrent à la nouvelle fréquence d'images. Elles se synchronisent sur l'horloge même si `Video_Output_IsSync` ou `Audio_Output_IsSync` vaut false, car les images générées leur arrivent avec leur original. L'effet modifie la fréquence d'images : un moteur en cours d'exécution refuse donc `Video_Effects_AddOrUpdateAsync` pour lui et ne le retire pas. Arrêtez le moteur pour ajouter, modifier ou retirer l'effet. Live Video Compositor n'accepte pas l'effet sur sa sortie composée, car ses sorties fonctionnent à la fréquence d'images du compositeur.

## Mesurer les performances

Le coût dépend du GPU, de la taille des images, du multiplicateur et de la qualité. Mesurez sur le matériel cible :

- comptez les images après l'effet avec `VideoSampleGrabberBlock` et divisez par le temps écoulé ;
- ou faites passer un fichier par l'effet vers un encodeur et un sink de fichier : sans moteur de rendu, le pipeline tourne aussi vite que le GPU le permet.

Le chargement du modèle prend une seconde ou plus au démarrage de l'effet : laissez la première image hors du calcul de la fréquence d'images.

La démo NVIDIA Video Frame Generation Demo des exemples WPF de Media Blocks SDK affiche la fréquence d'images en sortie et le temps jusqu'à la première image.

## Plateformes

Windows x64 et Linux x64 avec un GPU NVIDIA RTX série 40 ou ultérieur.

## Voir aussi

- [NVIDIA Video Super Resolution](video-super-resolution.md) : agrandissement, débruitage et défloutage par IA sur le même runtime NVIDIA.
