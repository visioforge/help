---
title: NVIDIA TrueHDR, conversion SDR vers HDR10 en C# .NET
description: Convertissez une vidéo SDR en HDR10 sur GPU NVIDIA RTX avec NvidiaTrueHdrBlock dans Media Blocks SDK et les moteurs X pour .NET.
sidebar_label: TrueHDR
tags:
  - Media Blocks SDK
  - Media Player SDK
  - Video Capture SDK
  - .NET
  - Windows
  - Linux
primary_api_classes:
  - NvidiaTrueHdrBlock
  - NvidiaTrueHdrVideoEffect
  - NvidiaTrueHdrSettings
  - NvidiaTrueHdrMasteringDisplay

---

# NVIDIA TrueHDR

[Media Blocks SDK .NET](https://www.visioforge.com/media-blocks-sdk-net){ .md-button .md-button--primary target="_blank" }

NVIDIA TrueHDR exécute sur un GPU RTX un modèle d'IA qui transforme une vidéo SDR en HDR10. Le SDK le propose avec `NvidiaTrueHdrBlock` dans les pipelines Media Blocks et avec `NvidiaTrueHdrVideoEffect` dans `MediaPlayerCoreX` et `VideoCaptureCoreX`.

La sortie garde la taille et la fréquence d'images de l'entrée. C'est une vidéo 10 bits avec les primaires BT.2020 et la courbe de transfert PQ (SMPTE ST 2084), le format couleur du HDR10. Pour la conserver en HDR10 dans un fichier, encodez-la avec NVENC HEVC Main10. Pour la voir en HDR, lisez-la sur un écran dont le HDR est activé dans Windows.

## Configuration requise

| Élément | Exigence |
| --- | --- |
| Système d'exploitation | Windows x64, ou Linux x64 avec GStreamer 1.24 ou ultérieur (Ubuntu 24.04 et ultérieurs) |
| GPU | NVIDIA RTX avec Tensor Cores : Turing (RTX 20) ou ultérieur |
| Pilote | 570.65 ou ultérieur |
| Runtime NVIDIA | NVIDIA Video Effects (VFX) SDK 1.3 avec la fonctionnalité `nvvfxtruehdr` |
| Paquet du SDK | `VisioForge.CrossPlatform.Core.Windows.x64` ou `VisioForge.CrossPlatform.Core.Linux.x64` |
| Fichier HDR10 | Un GPU NVIDIA avec l'encodage NVENC HEVC 10 bits |
| Image HDR | Un écran dont le HDR est activé dans les paramètres d'affichage de Windows |

Les paquets du SDK n'incluent pas le runtime NVIDIA. Installez-le sur chaque machine qui exécute l'effet.

## Installer le runtime NVIDIA

1. Téléchargez NVIDIA VFX SDK pour Windows depuis NVIDIA NGC et décompressez-le, par exemple dans `C:\NVIDIA\VideoFX`.
2. Créez une clé d'API NGC dans votre compte NGC.
3. Dans PowerShell, installez la fonctionnalité TrueHDR :

```powershell
$Env:NGC_CLI_API_KEY = "<your-ngc-api-key>"
Set-ExecutionPolicy Bypass -Scope Process
cd C:\NVIDIA\VideoFX\features
.\install_feature.ps1 -features nvvfxtruehdr
```

4. Indiquez au SDK où se trouve le runtime, de l'une de ces trois façons :
    - définissez `SdkPath` dans les paramètres sur le dossier du SDK ;
    - définissez la variable d'environnement `NV_VIDEO_EFFECTS_PATH` sur ce dossier ;
    - installez-le dans le dossier par défaut, `%ProgramFiles%\NVIDIA Corporation\NVIDIA Video Effects`.

Sous Linux, installez NVIDIA VFX SDK pour Linux comme le décrit le guide [Get Started on Linux](https://docs.nvidia.com/maxine/vfx/LinuxVFXSDK/GetStartedonLinux.html) de NVIDIA, puis la fonctionnalité `nvvfxtruehdr` avec `features/install_feature.sh`. Le dossier par défaut y est `/usr/local/VideoFX`. Le GStreamer de la distribution doit aussi fournir `libgstcuda-1.0` et les éléments CUDA (`gstreamer1.0-plugins-bad` sous Ubuntu).

Le runtime se charge une fois par processus, depuis le premier dossier utilisé. Pour utiliser un autre dossier, redémarrez l'application. Un même runtime sert TrueHDR, Video Super Resolution et Video Frame Generation : installez toutes les fonctionnalités que vous utilisez dans le même dossier.

NVIDIA VFX SDK est fourni avec sa propre licence NVIDIA. Lisez-la avant de déployer, surtout sur des serveurs ou des machines utilisées par plusieurs personnes.

## Vérifier la disponibilité

`CheckAvailability` charge le runtime, vérifie le GPU et le pilote, puis exécute l'effet une fois sur une image de test. Son statut indique ce qui manque :

| Statut | Signification |
| --- | --- |
| `Available` | L'effet peut s'exécuter avec ces paramètres. |
| `PluginNotFound` | Le plugin du SDK manque : vérifiez le paquet `VisioForge.CrossPlatform.Core.Windows.x64` ou `.Linux.x64`. |
| `RuntimeNotFound` | Aucun runtime NVIDIA VFX dans le dossier indiqué ou par défaut. |
| `FeatureNotInstalled` | Le runtime est présent, mais pas la fonctionnalité TrueHDR. Exécutez `install_feature.ps1 -features nvvfxtruehdr`. |
| `GpuNotSupported` | Le GPU est antérieur à Turing. |
| `DriverNotSupported` | Le pilote NVIDIA est trop ancien. |
| `Error` | Autre échec ; `Message` contient les détails de NVIDIA. |

```csharp
var settings = new NvidiaTrueHdrSettings
{
    SdkPath = @"C:\NVIDIA\VideoFX"
};

var availability = NvidiaTrueHdrBlock.CheckAvailability(settings);
if (!availability.IsAvailable)
{
    Console.WriteLine($"{availability.Status}: {availability.Message}");
    return;
}
```

La vérification charge le modèle, ce qui prend une ou deux secondes. Exécutez-la une fois au démarrage, pas pour chaque fichier.

## Paramètres

| Propriété | Défaut | Plage | Remarques |
| --- | --- | --- | --- |
| `Contrast` | 100 | 0 à 200 | Contraste de l'image HDR. Modifiable pendant la lecture. |
| `Saturation` | 100 | 0 à 200 | Saturation des couleurs. Modifiable pendant la lecture. |
| `MiddleGray` | 50 | 10 à 100 | Luminosité des tons moyens. Modifiable pendant la lecture. |
| `PeakLuminance` | 650 | 400 à 2000 | Hautes lumières maximales en nits. Réglez-la sur la luminosité maximale de l'écran cible. Modifiable pendant la lecture. |
| `Debanding` | true | | Atténue l'effet de bandes dans les dégradés. Modifiable pendant la lecture. |
| `MasteringDisplay` | null | | Description de l'écran de mastering écrite dans le fichier. Voir [Métadonnées HDR10](#metadonnees-hdr10). |
| `MaxContentLightLevel` | 0 | 0 à 65535 | MaxCLL en nits écrit dans le fichier ; 0 n'écrit rien. |
| `MaxFrameAverageLightLevel` | 0 | 0 à 65535 | MaxFALL en nits ; pas plus que `MaxContentLightLevel`. |
| `SdkPath` | null | | Dossier de NVIDIA VFX SDK. Avec null, le SDK utilise `NV_VIDEO_EFFECTS_PATH`, puis le dossier d'installation par défaut. |

`Validate()` vérifie les valeurs ; le constructeur du bloc et l'effet l'appellent et lèvent `ArgumentOutOfRangeException` avec le nom de la propriété fautive.

## Métadonnées HDR10

Chaque image produite par l'effet porte les marqueurs de signal HDR10 : primaires BT.2020, courbe de transfert PQ et matrice BT.2020 à luminance non constante. L'encodeur les écrit dans le fichier, et les lecteurs s'en servent pour reconnaître le HDR10.

L'écran de mastering (`MasteringDisplay`) et les niveaux de lumière (`MaxContentLightLevel`, `MaxFrameAverageLightLevel`) sont les métadonnées statiques du HDR10. Ils décrivent l'écran sur lequel la vidéo a été étalonnée, ainsi que son pixel et son image les plus lumineux. Le SDK ne les écrit que si vous les définissez, car il ne peut pas les mesurer à votre place : avec de mauvaises valeurs, un téléviseur adapte les tons moins bien que sans aucune valeur.

```csharp
var settings = new NvidiaTrueHdrSettings
{
    PeakLuminance = 1000,
    MasteringDisplay = NvidiaTrueHdrMasteringDisplay.DisplayP3D65(maxLuminance: 1000, minLuminance: 0.005),
    MaxContentLightLevel = 1000,
    MaxFrameAverageLightLevel = 400,
};
```

`NvidiaTrueHdrMasteringDisplay.DisplayP3D65` renseigne les primaires Display P3 avec le point blanc D65, la description habituelle d'un moniteur de mastering HDR10. Pour un autre moniteur, définissez vous-même `RedX` ... `WhiteY` (CIE 1931 xy) et `MaxLuminance`, `MinLuminance` (nits).

## Pipeline Media Blocks

```mermaid
graph LR;
    UniversalSourceBlock-->NvidiaTrueHdrBlock-->HEVCEncoderBlock-->MP4SinkBlock;
```

Convertir un fichier SDR en fichier MP4 HDR10 :

```csharp
var pipeline = new MediaBlocksPipeline();

var source = new UniversalSourceBlock(await UniversalSourceSettings.CreateAsync(new Uri("input.mp4")));

var trueHdr = new NvidiaTrueHdrBlock(new NvidiaTrueHdrSettings { PeakLuminance = 1000 });

// Le HDR10 exige un encodeur HEVC 10 bits
var encoder = new HEVCEncoderBlock(new NVENCHEVCEncoderSettings { Profile = NVENCHEVCProfile.Main10 });
var aac = new AACEncoderBlock();
var sink = new MP4SinkBlock(new MP4SinkSettings("output-hdr10.mp4"));

pipeline.Connect(source.VideoOutput, trueHdr.Input);
pipeline.Connect(trueHdr.Output, encoder.Input);
pipeline.Connect(encoder.Output, sink.CreateNewInput(MediaBlockPadMediaType.Video));
pipeline.Connect(source.AudioOutput, aac.Input);
pipeline.Connect(aac.Output, sink.CreateNewInput(MediaBlockPadMediaType.Audio));

await pipeline.StartAsync();
```

Un encodeur 8 bits après le bloc, comme H.264, ramène l'image à 8 bits et n'écrit pas la signalisation HDR10 : le fichier paraît alors délavé. Utilisez `HEVCEncoderBlock` avec `NVENCHEVCEncoderSettings { Profile = NVENCHEVCProfile.Main10 }`.

Pour l'aperçu, connectez le bloc à `VideoRendererBlock`. Sous Windows avec le HDR activé, le moteur de rendu affiche l'image HDR10. Sur un écran SDR, ou avec `Settings.HDRMode` réglé sur `VideoHDRMode.SDR`, il ramène l'image en SDR pour l'aperçu ; un enregistrement fait en même temps reste en HDR10.

Pour modifier un réglage créatif pendant la lecture :

```csharp
trueHdr.Settings.PeakLuminance = 1500;
trueHdr.Settings.Contrast = 120;
trueHdr.ApplySettings();
```

L'écran de mastering, les niveaux de lumière et le dossier du SDK se définissent avant le démarrage du pipeline.

Le bloc peut suivre `NvidiaVideoSuperResolutionBlock` : d'abord l'agrandissement, puis la conversion en HDR10.

#### Informations sur le bloc

Nom : NvidiaTrueHdrBlock.

| Direction de la broche | Type de média | Nombre de broches |
| --- | :---: | :---: |
| Entrée vidéo | Vidéo non compressée | 1 |
| Sortie vidéo | Vidéo non compressée, HDR10 10 bits (P010) | 1 |

## Vidéo d'entrée

L'effet traite la vidéo SDR. Son entrée est du RGBA 8 bits sur le GPU : une vidéo SDR 10 bits est convertie en 8 bits avant l'effet, et le SDK le journalise une fois. Une vidéo déjà HDR (courbe PQ ou HLG) est refusée avec une erreur, pour ne pas convertir deux fois une vidéo HDR.

## MediaPlayerCoreX et VideoCaptureCoreX

Le même effet fonctionne dans les moteurs X. Ajoutez-le avant le démarrage de la lecture ou de la capture :

```csharp
var settings = new NvidiaTrueHdrSettings { PeakLuminance = 1000 };
await player.Video_Effects_AddOrUpdateAsync(new NvidiaTrueHdrVideoEffect(settings));
await player.PlayAsync();
```

`VideoCaptureCoreX` accepte l'effet de la même manière via `Video_Effects_AddOrUpdateAsync`. Pour modifier un réglage créatif pendant que le moteur tourne, changez `Settings` sur l'effet et appelez `OnUpdateCall()`. L'effet change le format de la vidéo : un `VideoCaptureCoreX` en cours d'exécution refuse donc `Video_Effects_AddOrUpdateAsync` pour lui, et aucun des deux moteurs ne le retire pendant l'exécution.

Avec l'effet activé, chaque sortie de `VideoCaptureCoreX` qui reçoit la vidéo doit l'encoder avec NVENC HEVC Main10. Sinon, `StartAsync` renvoie false et `OnError` indique quoi définir :

```csharp
capture.Outputs_Add(new MP4Output("capture-hdr10.mp4")
{
    Video = new NVENCHEVCEncoderSettings { Profile = NVENCHEVCProfile.Main10 }
}, autostart: true);
```

Live Video Compositor n'accepte pas l'effet sur sa sortie composée. Utilisez plutôt `NvidiaTrueHdrBlock` dans un pipeline Media Blocks.

## Dépannage

- **Le fichier paraît délavé ou gris.** Le lecteur ou l'écran affiche le HDR10 comme du SDR. Vérifiez que le fichier est en HEVC Main 10 avec la courbe PQ, et lisez-le avec le HDR activé.
- **`StartAsync` renvoie false dans `VideoCaptureCoreX`.** Une sortie encode la vidéo avec autre chose que NVENC HEVC Main10 ; `OnError` nomme la sortie.
- **« This input is already HDR ».** La source est déjà en HDR10 ou HLG. Lisez-la sans l'effet.
- **`FeatureNotInstalled`.** Le dossier du runtime n'a pas la fonctionnalité TrueHDR : exécutez `install_feature.ps1 -features nvvfxtruehdr` dans ce dossier.

## Mesurer les performances

Le coût dépend du GPU et de la taille d'image. Mesurez sur votre matériel cible : faites passer un fichier par l'effet vers un encodeur et un sink de fichier sans moteur de rendu, pour que le pipeline tourne aussi vite que le GPU le permet, puis divisez le nombre d'images par le temps écoulé. Le chargement du modèle prend une seconde ou plus au démarrage de l'effet : laissez-le hors du calcul de la fréquence d'images.

La démo NVIDIA TrueHDR Demo des exemples WPF de Media Blocks SDK convertit un fichier, l'affiche et enregistre un fichier MP4 HDR10.

## Plateformes

Windows x64 et Linux x64 avec un GPU NVIDIA RTX.
