---
title: NVIDIA Video Super Resolution dans les pipelines C# .NET
description: Agrandissez, débruitez et défloutez la vidéo sur GPU NVIDIA RTX avec NvidiaVideoSuperResolutionBlock dans Media Blocks SDK et les moteurs X.
sidebar_label: Super-résolution vidéo
tags:
  - Media Blocks SDK
  - Media Player SDK
  - Video Capture SDK
  - .NET
  - Windows
  - Linux
primary_api_classes:
  - NvidiaVideoSuperResolutionBlock
  - NvidiaVideoSuperResolutionVideoEffect
  - NvidiaVideoSuperResolutionSettings
  - NvidiaVideoSuperResolutionMode

---

# NVIDIA Video Super Resolution

[Media Blocks SDK .NET](https://www.visioforge.com/media-blocks-sdk-net){ .md-button .md-button--primary target="_blank" }

NVIDIA Video Super Resolution (VSR) exécute un modèle d'IA sur un GPU RTX. Il agrandit la vidéo, ou supprime le bruit ou le flou en conservant la taille d'origine. Le SDK le propose via `NvidiaVideoSuperResolutionBlock` dans les pipelines Media Blocks et via `NvidiaVideoSuperResolutionVideoEffect` dans `MediaPlayerCoreX` et `VideoCaptureCoreX`.

Les images restent dans la mémoire du GPU de l'envoi jusqu'au téléchargement. L'effet accepte la vidéo 8 bits et 10 bits. Dans un pipeline Media Blocks, une vidéo 10 bits reste en 10 bits à travers l'effet : un encodeur 10 bits placé après reçoit donc des images 10 bits.

## Configuration requise

| Élément | Exigence |
| --- | --- |
| Système | Windows x64, ou Linux x64 avec GStreamer 1.24 ou ultérieur (Ubuntu 24.04 et ultérieur) |
| GPU | NVIDIA RTX avec Tensor Cores : Turing (RTX 20) ou plus récent. Les modes Streaming exigent Ampere (RTX 30) ou plus récent. |
| Pilote | 570.65 ou ultérieur. Les périphériques Tesla Compute Cluster (TCC) exigent R595 ou ultérieur. |
| Runtime NVIDIA | NVIDIA Video Effects (VFX) SDK 1.3 avec la fonctionnalité `nvvfxvideosuperres` et ses modèles |
| Package du SDK | `VisioForge.CrossPlatform.Core.Windows.x64` ou `VisioForge.CrossPlatform.Core.Linux.x64` |

Les packages du SDK n'incluent pas le runtime NVIDIA. Installez-le sur chaque machine qui exécute l'effet.

## Installer le runtime NVIDIA

1. Téléchargez NVIDIA VFX SDK pour Windows depuis NVIDIA NGC et décompressez-le, par exemple dans `C:\NVIDIA\VideoFX`.
2. Créez une clé d'API NGC dans votre compte NGC.
3. Dans PowerShell, installez la fonctionnalité VSR. Le script détecte le GPU et télécharge les modèles correspondants :

```powershell
$Env:NGC_CLI_API_KEY = "<your-ngc-api-key>"
Set-ExecutionPolicy Bypass -Scope Process
cd C:\NVIDIA\VideoFX\features
.\install_feature.ps1 -features nvvfxvideosuperres
```

4. Indiquez au SDK où se trouve le runtime, de l'une de ces trois façons :
    - définissez `SdkPath` dans les paramètres sur le dossier du SDK ;
    - définissez la variable d'environnement `NV_VIDEO_EFFECTS_PATH` sur ce dossier ;
    - installez dans le dossier par défaut, `%ProgramFiles%\NVIDIA Corporation\NVIDIA Video Effects`.

Sous Linux, installez NVIDIA VFX SDK pour Linux comme le décrit le guide [Get Started on Linux](https://docs.nvidia.com/maxine/vfx/LinuxVFXSDK/GetStartedonLinux.html) de NVIDIA, puis la fonctionnalité `nvvfxvideosuperres` avec `features/install_feature.sh`. Le dossier par défaut y est `/usr/local/VideoFX`. Le GStreamer de la distribution doit aussi fournir `libgstcuda-1.0` et les éléments CUDA (`gstreamer1.0-plugins-bad` sous Ubuntu).

Le runtime se charge une seule fois par processus, depuis le premier dossier utilisé. Pour utiliser un autre dossier, redémarrez l'application.

NVIDIA VFX SDK est fourni avec sa propre licence NVIDIA. Lisez-la avant le déploiement, en particulier sur des serveurs ou des machines utilisées par plusieurs personnes.

## Vérifier la disponibilité

`CheckAvailability` charge le runtime, vérifie le GPU et le pilote, puis exécute l'effet une fois sur une image de test. Son statut indique ce qui manque :

| Statut | Signification |
| --- | --- |
| `Available` | L'effet peut s'exécuter avec ces paramètres. |
| `PluginNotFound` | Le plugin du SDK est absent : vérifiez le package `VisioForge.CrossPlatform.Core.Windows.x64`. |
| `RuntimeNotFound` | Aucun runtime NVIDIA VFX dans le dossier indiqué ou par défaut. |
| `FeatureNotInstalled` | Le runtime est présent, mais pas la fonctionnalité VSR ou ses modèles. Exécutez `install_feature.ps1`. |
| `GpuNotSupported` | Le GPU est antérieur à Turing. |
| `DriverNotSupported` | Le pilote NVIDIA est trop ancien. |
| `ModeNotSupported` | Le mode exige un GPU plus récent, par exemple un mode Streaming sur Turing. |
| `Error` | Autre échec ; `Message` contient les détails fournis par NVIDIA. |

```csharp
var settings = new NvidiaVideoSuperResolutionSettings(1920, 1080)
{
    SdkPath = @"C:\NVIDIA\VideoFX"
};

var availability = NvidiaVideoSuperResolutionBlock.CheckAvailability(settings);
if (!availability.IsAvailable)
{
    Console.WriteLine($"{availability.Status}: {availability.Message}");
    return;
}
```

La vérification charge le modèle, ce qui prend une ou deux secondes. Exécutez-la une fois au démarrage, pas pour chaque fichier.

## Modes

| Mode | Effet | Taille de sortie |
| --- | --- | --- |
| `Low`, `Medium`, `High`, `Ultra` | Agrandissement avec reconstruction des détails | `Width` x `Height` |
| `DenoiseLow` ... `DenoiseUltra` | Suppression du bruit | Taille d'entrée |
| `DeblurLow` ... `DeblurUltra` | Suppression du flou | Taille d'entrée |
| `HighBitrateLow` ... `HighBitrateUltra` | Agrandissement de vidéo propre à haut débit | `Width` x `Height`, ou taille d'entrée si 0 |
| `StreamingMedium`, `StreamingUltra` | Agrandissement de vidéo de streaming compressée (Ampere ou plus récent) | `Width` x `Height` |

Les niveaux supérieurs donnent une meilleure qualité et demandent plus de temps GPU.

## Paramètres

| Propriété | Valeur par défaut | Remarques |
| --- | --- | --- |
| `Mode` | `High` | Une valeur de `NvidiaVideoSuperResolutionMode`. |
| `Width`, `Height` | 0 | Taille de sortie des modes d'agrandissement. Définissez les deux, ou laissez les deux à 0 pour conserver la taille d'entrée. La sortie ne peut pas être plus petite que l'entrée. Les modes de débruitage et de défloutage exigent 0. |
| `Strength` | 0.4 | Intensité de l'amélioration, de 0 (agrandissement seul) à 1. Modifiable pendant la lecture. |
| `SdkPath` | null | Dossier de NVIDIA VFX SDK. Avec null, le SDK utilise `NV_VIDEO_EFFECTS_PATH`, puis le dossier d'installation par défaut. |

`Validate()` vérifie les valeurs ; le constructeur du bloc et l'effet l'appellent et lèvent `ArgumentOutOfRangeException` ou `ArgumentException` avec le nom de la propriété incorrecte.

Pour une qualité optimale, conservez le rapport d'aspect de l'entrée. NVIDIA recommande une entrée d'au moins 360p.

## Pipeline Media Blocks

```mermaid
graph LR;
    UniversalSourceBlock-->NvidiaVideoSuperResolutionBlock-->VideoRendererBlock;
```

```csharp
var pipeline = new MediaBlocksPipeline();

var source = new UniversalSourceBlock(await UniversalSourceSettings.CreateAsync(new Uri("input.mp4"), renderAudio: false));

// Agrandir de 720p à 1080p
var vsr = new NvidiaVideoSuperResolutionBlock(new NvidiaVideoSuperResolutionSettings(1920, 1080, NvidiaVideoSuperResolutionMode.High));

var renderer = new VideoRendererBlock(pipeline, VideoView1);

pipeline.Connect(source.VideoOutput, vsr.Input);
pipeline.Connect(vsr.Output, renderer.Input);

await pipeline.StartAsync();
```

Pour enregistrer le résultat, connectez la sortie du bloc à un encodeur et à un sink, par exemple `H264EncoderBlock` avec `NVENCH264EncoderSettings` et `MP4SinkBlock`. Pour une vidéo 10 bits, utilisez `HEVCEncoderBlock` avec `NVENCHEVCEncoderSettings { Profile = NVENCHEVCProfile.Main10 }`.

Pour modifier l'intensité pendant la lecture :

```csharp
vsr.Settings.Strength = 0.8;
vsr.ApplySettings();
```

Le mode et la taille de sortie se définissent avant le démarrage du pipeline.

#### Informations sur le bloc

Nom : NvidiaVideoSuperResolutionBlock.

| Direction de la broche | Type de média | Nombre de broches |
| --- | :---: | :---: |
| Entrée vidéo | Vidéo non compressée | 1 |
| Sortie vidéo | Vidéo non compressée | 1 |

## MediaPlayerCoreX et VideoCaptureCoreX

Le même effet fonctionne dans les moteurs X. Ajoutez-le avant le démarrage de la lecture ou de la capture :

```csharp
var settings = new NvidiaVideoSuperResolutionSettings(1920, 1080);
await player.Video_Effects_AddOrUpdateAsync(new NvidiaVideoSuperResolutionVideoEffect(settings));
await player.PlayAsync();
```

`VideoCaptureCoreX` reçoit l'effet de la même façon, via `Video_Effects_AddOrUpdateAsync`. Pour modifier l'intensité pendant que le moteur tourne, définissez `Settings.Strength` sur l'effet et appelez `OnUpdateCall()`. L'effet change la taille de l'image : un `VideoCaptureCoreX` en cours d'exécution refuse donc `Video_Effects_AddOrUpdateAsync` pour cet effet, et aucun des deux moteurs ne le retire pendant qu'il tourne. Arrêtez le moteur pour changer le mode ou la taille.

## Mesurer les performances

Le débit dépend du GPU, du mode et des tailles d'entrée et de sortie. Mesurez-le sur votre matériel cible :

- comptez les images après l'effet avec `VideoSampleGrabberBlock` et divisez par le temps écoulé ;
- ou faites passer un fichier par l'effet vers un encodeur et un sink de fichier : sans moteur de rendu, le pipeline tourne aussi vite que le GPU le permet.

Le chargement du modèle prend une seconde ou plus au démarrage de l'effet ; excluez donc la première image du calcul de la fréquence d'images.

La démo NVIDIA Video Super Resolution Demo, parmi les exemples WPF de Media Blocks SDK, affiche la fréquence d'images et le délai jusqu'à la première image.

## Plateformes

Windows x64 et Linux x64 avec un GPU NVIDIA RTX.
