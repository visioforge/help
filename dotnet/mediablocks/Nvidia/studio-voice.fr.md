---
title: Amélioration de la voix NVIDIA Studio Voice en C# .NET
description: Supprimez le bruit et l'écho de la voix pour obtenir le son d'un micro de studio sur GPU NVIDIA RTX avec NvidiaStudioVoiceBlock et VideoCaptureCoreX.
sidebar_label: Studio Voice
tags:
  - Media Blocks SDK
  - Video Capture SDK
  - .NET
  - Windows
  - Linux
primary_api_classes:
  - NvidiaStudioVoiceBlock
  - NvidiaStudioVoiceAudioEffect
  - NvidiaStudioVoiceSettings
  - NvidiaStudioVoiceMode
  - NvidiaStudioVoiceMicProfile

---

# NVIDIA Studio Voice

[Media Blocks SDK .NET](https://www.visioforge.com/media-blocks-sdk-net){ .md-button .md-button--primary target="_blank" }

NVIDIA Studio Voice est un modèle d'IA qui nettoie la voix sur un GPU RTX. Il supprime le bruit de fond et l'écho de la pièce, et rapproche le son d'un micro de portable ou de webcam de celui d'un micro de studio. Le SDK l'exécute avec `NvidiaStudioVoiceBlock` dans les pipelines Media Blocks et avec `NvidiaStudioVoiceAudioEffect` dans `VideoCaptureCoreX`.

Le bloc accepte un audio de n'importe quelle fréquence d'échantillonnage et de n'importe quel nombre de canaux. Il le mixe en mono et le rééchantillonne à la fréquence du modèle : la sortie est donc toujours mono. Le retard du modèle est supprimé : la sortie a autant d'échantillons que l'entrée et la voix reste synchronisée avec la vidéo.

## Configuration requise

| Élément | Exigence |
| --- | --- |
| Système | Windows x64, Linux x64 |
| GPU | NVIDIA RTX avec Tensor Cores : Turing (RTX 20) ou plus récent |
| Pilote | Windows 572.61 ou ultérieur, Linux 570.26 ou ultérieur |
| Runtime NVIDIA | NVIDIA Audio Effects (AFX) SDK 3.0 avec les fonctionnalités Studio Voice et les modèles pour votre GPU |
| Paquet du SDK | `VisioForge.CrossPlatform.Core.Windows.x64` ou `VisioForge.CrossPlatform.Core.Linux.x64` |

Les paquets du SDK n'incluent ni le runtime NVIDIA ni ses modèles. Installez-les sur chaque machine qui exécute l'effet.

## Installer le runtime NVIDIA

### Windows

1. Téléchargez le NVIDIA Audio Effects SDK pour Windows depuis NVIDIA NGC et décompressez-le, par exemple dans `C:\NVIDIA\AudioFX`.
2. Créez une clé d'API NGC dans votre compte NGC.
3. Dans PowerShell, téléchargez les fonctionnalités et les modèles Studio Voice. Sans `--gpu_architecture`, le script détecte le GPU :

```powershell
$Env:NGC_CLI_API_KEY = "<your-ngc-api-key>"
cd C:\NVIDIA\AudioFX\features
powershell -ExecutionPolicy Bypass -File ./download_features.ps1 `
  --effects "studio_voice_high_quality-16k,studio_voice_high_quality-48k,studio_voice_low_latency-48k"
```

Ne téléchargez que les modes que vous utilisez. Le mode haute qualité a besoin de ses deux modèles, 16 kHz et 48 kHz. Le script télécharge aussi le modèle de profils de micro dont les profils ont besoin.

### Linux

1. Téléchargez le NVIDIA Audio Effects SDK pour Linux depuis NVIDIA NGC et décompressez-le, par exemple dans `/opt/nvidia/AudioFX`.
2. Téléchargez les modèles Studio Voice pour votre GPU :

```bash
export NGC_API_KEY=<your-ngc-api-key>
cd /opt/nvidia/AudioFX/features
./download_features.sh --effects "studio_voice-16k studio_voice-48k"
```

Les bibliothèques CUDA fournies avec le SDK sont trouvées dans son dossier ; inutile de les ajouter à `LD_LIBRARY_PATH`.

### Indiquer au SDK où se trouve le runtime

Renseignez `SdkPath` dans les paramètres avec le dossier de l'AFX SDK, ou définissez la variable d'environnement `AFX_SDK_ROOT` sur ce dossier.

Le runtime est chargé une seule fois par processus, depuis le premier dossier utilisé. Pour en utiliser un autre, redémarrez l'application.

Le NVIDIA Audio Effects SDK et ses modèles ont leurs propres licences NVIDIA. La licence des modèles n'autorise l'usage gratuit en production que sur un PC ou une station de travail RTX mono-utilisateur ; les serveurs et les machines qui servent plusieurs utilisateurs nécessitent une licence NVIDIA AI Enterprise. Lisez les deux licences avant de déployer.

## Vérifier la disponibilité

`CheckAvailability` cherche le runtime, la fonctionnalité et le modèle pour ce GPU, charge le modèle et l'exécute une fois sur un court bloc de silence. Son statut indique ce qui manque :

| Statut | Signification |
| --- | --- |
| `Available` | L'effet peut s'exécuter avec ces paramètres. |
| `PluginNotFound` | Le plugin du SDK est absent : vérifiez le paquet `VisioForge.CrossPlatform.Core` de votre plateforme. |
| `RuntimeNotFound` | Aucun runtime AFX dans `SdkPath` ni dans `AFX_SDK_ROOT`. |
| `FeatureNotInstalled` | Le runtime est présent, mais pas la fonctionnalité Studio Voice pour ce mode. |
| `ModelNotFound` | La fonctionnalité est présente, mais pas le modèle pour ce GPU, cette fréquence ou ce profil de micro. Relancez le script de téléchargement. |
| `GpuNotSupported` | Le GPU est antérieur à Turing. |
| `DriverNotSupported` | Pas de pilote NVIDIA, ou pilote trop ancien. |
| `Error` | Autre échec ; `Message` donne les détails. |

```csharp
var settings = new NvidiaStudioVoiceSettings(NvidiaStudioVoiceMode.LowLatency)
{
    SdkPath = @"C:\NVIDIA\AudioFX"
};

var availability = NvidiaStudioVoiceBlock.CheckAvailability(settings);
if (!availability.IsAvailable)
{
    Console.WriteLine($"{availability.Status}: {availability.Message}");
    return;
}
```

La vérification charge le modèle, ce qui prend une à quatre secondes. Lancez-la une fois au démarrage, pas pour chaque fichier.

## Modes

| Mode | Usage | Retard | Fréquence de sortie |
| --- | --- | --- | --- |
| `LowLatency` | Micros en direct, appels, streaming | environ 80 ms, 110 ms avec un profil de micro | 48 kHz |
| `HighQuality` | Fichiers et enregistrements | environ 6 s avant la première sortie | 16 kHz pour une source à 16 kHz, 48 kHz sinon |

Le mode haute qualité traite l'audio par blocs de 6 secondes : il est donc fait pour les fichiers. Le mode faible latence traite 10 ms à la fois et convient à l'audio en direct. Dans les deux modes, le SDK supprime le retard propre au modèle : la voix améliorée reste alignée sur la chronologie d'origine. Un pipeline en direct signale la latence supplémentaire à GStreamer, et le sink en tient compte.

Un fichier plus court qu'un bloc garde sa durée exacte : en fin de flux, la fin est complétée par du silence.

## Profils de micro

En mode `LowLatency`, un profil de micro donne à la voix le timbre d'un type de micro donné :

`Passthrough` (aucun profil), `Bright`, `Vibrant`, `Flat`, `Full`, `Thin`, `Warm`.

Les profils nécessitent le modèle de profils de micro à côté du modèle faible latence. `HighQuality` n'a pas de profils : `Validate()` refuse cette combinaison.

## Paramètres

| Propriété | Valeur par défaut | Remarques |
| --- | --- | --- |
| `Mode` | `LowLatency` | Une valeur de `NvidiaStudioVoiceMode`. |
| `MicProfile` | `Passthrough` | Mode faible latence uniquement. |
| `Bypass` | false | Laisse passer l'audio d'origine, avec le même minutage. Modifiable pendant la lecture, pratique pour une comparaison A/B. |
| `SdkPath` | null | Dossier de l'AFX SDK. Avec null, `AFX_SDK_ROOT` est utilisé. |

`Validate()` vérifie les valeurs ; le constructeur du bloc et l'effet l'appellent et lèvent `ArgumentOutOfRangeException` ou `ArgumentException` avec le nom de la propriété incorrecte.

## Pipeline Media Blocks

```mermaid
graph LR;
    SystemAudioSourceBlock-->NvidiaStudioVoiceBlock-->AudioRendererBlock;
```

```csharp
var pipeline = new MediaBlocksPipeline();

var device = (await DeviceEnumerator.Shared.AudioSourcesAsync())[0];
var microphone = new SystemAudioSourceBlock(device.CreateSourceSettings(device.GetDefaultFormat()));

var studioVoice = new NvidiaStudioVoiceBlock(new NvidiaStudioVoiceSettings(NvidiaStudioVoiceMode.LowLatency));

var speakers = new AudioRendererBlock();

pipeline.Connect(microphone.Output, studioVoice.Input);
pipeline.Connect(studioVoice.Output, speakers.Input);

await pipeline.StartAsync();
```

Pour un fichier, utilisez `UniversalSourceBlock` et le mode `HighQuality`. Pour enregistrer le résultat, reliez la sortie du bloc à un encodeur et à un sink, par exemple `AACEncoderBlock` et `MP4SinkBlock` avec la vidéo, ou `WAVSinkBlock`.

Pour écouter l'audio d'origine pendant que le pipeline tourne :

```csharp
studioVoice.Settings.Bypass = true;
studioVoice.ApplySettings();
```

Le mode, le profil de micro et le dossier du SDK se règlent avant le démarrage du pipeline.

#### Informations sur le bloc

Nom : NvidiaStudioVoiceBlock.

| Direction de la broche | Type de média | Nombre de broches |
| --- | :---: | :---: |
| Entrée audio | Audio non compressé | 1 |
| Sortie audio | Audio non compressé, mono | 1 |

## VideoCaptureCoreX

`VideoCaptureCoreX` accepte Studio Voice comme effet audio sur le micro. Seul le mode `LowLatency` est pris en charge ; l'effet lève `ArgumentException` pour `HighQuality`, qui retarderait l'audio en direct de 6 secondes.

```csharp
var studioVoice = new NvidiaStudioVoiceAudioEffect(new NvidiaStudioVoiceSettings
{
    MicProfile = NvidiaStudioVoiceMicProfile.Warm
});

capture.Audio_Effects_AddOrUpdate(studioVoice);
await capture.StartAsync();

// Plus tard, pour comparer avec l'original :
studioVoice.Settings.Bypass = true;
studioVoice.OnUpdateCall();
```

Ajoutez l'effet avant `StartAsync` et utilisez `Bypass` pour l'activer ou le désactiver pendant l'enregistrement. Si vous l'ajoutez pendant un enregistrement, il reconvertit sa sortie au format de l'enregistrement, et l'audio présente un trou d'une à quatre secondes pendant le chargement du modèle. Le retirer pendant un enregistrement est refusé s'il a changé le format, ce qui arrive avec un micro stéréo ou un micro qui ne fonctionne pas à 48 kHz. Retirez-le une fois la capture arrêtée.

## Mesurer les performances

Le chargement du modèle prend une à quatre secondes au démarrage de l'effet. Ensuite, mesurez sur votre matériel cible :

- comptez l'audio après le bloc avec `AudioSampleGrabberBlock` et comparez-le au temps écoulé ;
- ou faites passer un fichier par le bloc vers un sink de fichier : sans moteur de rendu, le pipeline va aussi vite que le GPU le permet.

Chaque instance en cours d'exécution garde son propre modèle en mémoire GPU.

La NVIDIA Studio Voice Demo des exemples WPF de Media Blocks SDK affiche le temps de chargement du modèle et la vitesse de traitement de l'audio.

## Plateformes

Windows x64 et Linux x64 avec un GPU NVIDIA RTX.
