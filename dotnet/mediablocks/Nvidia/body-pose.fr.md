---
title: Estimation de la pose du corps NVIDIA dans vos apps C# .NET
description: Suivez les personnes et obtenez 77 articulations du corps, des mains et des pieds en 2D ou 3D sur GPU NVIDIA RTX avec NvidiaBodyPoseBlock et VideoCaptureCoreX.
sidebar_label: Body Pose
tags:
  - Media Blocks SDK
  - Video Capture SDK
  - .NET
  - Windows
  - Linux
primary_api_classes:
  - NvidiaBodyPoseBlock
  - NvidiaBodyPoseVideoEffect
  - NvidiaBodyPoseSettings
  - NvidiaBodyPoseEventArgs
  - NvidiaBodyPosePerson
  - NvidiaBodyPoseJoint

---

# NVIDIA Body Pose

[Media Blocks SDK .NET](https://www.visioforge.com/media-blocks-sdk-net){ .md-button .md-button--primary target="_blank" }

NVIDIA Body Pose exécute deux modèles d'IA sur un GPU RTX. Le premier trouve les personnes dans chaque image et attribue à chacune un numéro de suivi qui la suit d'une image à l'autre. Le second estime 77 articulations par personne : la colonne, la tête, les bras, chaque articulation des doigts, les jambes et les pieds. En mode 2D, vous obtenez la position de chaque articulation en pixels et une confiance. En mode 3D, vous obtenez en plus sa position en mètres et sa rotation, ainsi que la pose de repos de la personne et la pose de la racine (le bassin). Le SDK l'exécute avec `NvidiaBodyPoseBlock` dans les pipelines Media Blocks et avec `NvidiaBodyPoseVideoEffect` dans `VideoCaptureCoreX`.

L'événement `PoseEstimated` rend compte de chaque image. Le bloc peut aussi dessiner sur la vidéo le cadre, les os et les articulations de chaque personne, avec une couleur par numéro de suivi. Sans la superposition, la vidéo passe sans changement.

## Configuration requise

| Élément | Exigence |
| --- | --- |
| OS | Windows x64, ou Linux x64 avec GStreamer 1.24 ou ultérieur (Ubuntu 24.04 et ultérieur) |
| GPU | NVIDIA RTX avec Tensor Cores : Turing (RTX 20) ou plus récent |
| Pilote | 570.65 ou ultérieur sous Windows, 570.26 ou ultérieur sous Linux |
| Runtime NVIDIA | NVIDIA AR SDK 1.2 avec les fonctions `nvar3dbodyposeestimation` et `nvarbodydetection` et leurs modèles |
| Paquet du SDK | `VisioForge.CrossPlatform.Core.Windows.x64` ou `VisioForge.CrossPlatform.Core.Linux.x64` |

Les paquets du SDK n'incluent pas le runtime NVIDIA. Installez-le sur chaque machine qui exécute le bloc.

## Installer le runtime NVIDIA

1. Téléchargez le NVIDIA AR SDK pour Windows depuis NVIDIA NGC et décompressez-le, par exemple dans `C:\NVIDIA\ARSDK`.
2. Créez une clé d'API NGC dans votre compte NGC.
3. Dans PowerShell, installez les deux fonctions. Le script détecte le GPU et télécharge les modèles correspondants :

```powershell
$Env:NGC_CLI_API_KEY = "<your-ngc-api-key>"
Set-ExecutionPolicy Bypass -Scope Process
cd C:\NVIDIA\ARSDK\features
.\install_feature.ps1 -features nvar3dbodyposeestimation,nvarbodydetection
```

4. Indiquez au SDK où se trouve le runtime, de l'une de ces trois façons :
    - donnez le dossier du SDK à `SdkPath` dans les paramètres ;
    - donnez-le à la variable d'environnement `NV_AR_SDK_PATH` ;
    - installez-le dans le dossier par défaut, `%ProgramFiles%\NVIDIA Corporation\NVIDIA AR SDK`.

Sous Linux, décompressez le NVIDIA AR SDK pour Linux et installez les fonctions avec `features/install_feature.sh`. Le dossier par défaut y est `/usr/local/ARSDK`. Le GStreamer de la distribution doit aussi fournir `libgstcuda-1.0` et les éléments CUDA (`gstreamer1.0-plugins-bad` sous Ubuntu).

Le runtime se charge une fois par processus, depuis le premier dossier utilisé. Pour utiliser un autre dossier, redémarrez l'application.

Le NVIDIA AR SDK a sa propre licence NVIDIA. Lisez-la avant le déploiement, en particulier sur des serveurs ou des machines utilisées par plusieurs personnes.

## Vérifier la disponibilité

`CheckAvailability` charge le runtime, vérifie le GPU et le pilote, et exécute les deux modèles une fois sur une image de test. Son statut indique ce qui manque :

| Statut | Signification |
| --- | --- |
| `Available` | Le bloc peut fonctionner avec ces paramètres. |
| `PluginNotFound` | Le plugin du SDK ou le plugin CUDA de GStreamer (nvcodec) manque : vérifiez le paquet `VisioForge.CrossPlatform.Core` de votre plateforme et, sous Linux, GStreamer 1.24 ou ultérieur avec `libgstcuda-1.0` et le paquet `gstreamer1.0-plugins-bad`. |
| `RuntimeNotFound` | Aucun NVIDIA AR SDK dans le dossier indiqué ni dans le dossier par défaut. |
| `FeatureNotInstalled` | Le runtime est présent, mais l'estimation de la pose du corps ou la détection des corps ne l'est pas. Exécutez `install_feature.ps1`. |
| `ModelNotFound` | Les fonctions sont présentes, mais leurs modèles manquent ou ont été faits pour un autre GPU. Exécutez de nouveau `install_feature.ps1` sur cette machine. |
| `GpuNotSupported` | Aucun GPU ni pilote NVIDIA trouvé, ou le GPU est antérieur à Turing. |
| `DriverNotSupported` | Le pilote NVIDIA est trop ancien. |
| `Error` | Autre échec ; `Message` donne les détails de NVIDIA. |

```csharp
var settings = new NvidiaBodyPoseSettings
{
    SdkPath = @"C:\NVIDIA\ARSDK"
};

var availability = NvidiaBodyPoseBlock.CheckAvailability(settings);
if (!availability.IsAvailable)
{
    Console.WriteLine($"{availability.Status}: {availability.Message}");
    return;
}
```

La vérification charge les deux modèles, ce qui prend quelques secondes, davantage en 3D. Exécutez-la une fois au démarrage, pas pour chaque pipeline. Les autres effets NVIDIA AR déjà en cours dans l'application se mettent en pause pendant ce chargement.

## Modes

| Mode | Résultats | Retard de la vidéo |
| --- | --- | --- |
| `Pose2D` (par défaut) | Positions des articulations en pixels avec la confiance | Aucun |
| `Pose3D` | Les résultats 2D plus les positions 3D, la pose de repos, les rotations des articulations et la pose de la racine | 119 images |

En 3D, le modèle NVIDIA répond à une image 119 images après l'avoir reçue : environ 4 secondes à 30 fps, 2,4 secondes à 50 fps. Le bloc retient la vidéo pendant ces 119 images, si bien que chaque image sort du bloc avec sa propre pose et que la superposition correspond à l'image. Il signale ce retard au pipeline comme latence, donc le son reste synchronisé avec la vidéo. À la fin du flux, il rend les images qu'il retient encore. Les images retenues restent dans la mémoire du GPU, environ 750 Mo en 1080p.

Un fichier avec du son demande un bloc de plus en 3D. L'audio atteint le multiplexeur environ 119 images avant sa vidéo, et le multiplexeur attend la vidéo. Les courtes files audio de la source se remplissent, la source cesse de lire et le pipeline se bloque. Placez sur la branche audio un `QueueBlock` sans limites, afin qu'il retienne le son pendant tout le retard quelle que soit la fréquence d'images (119 images durent 4 secondes à 30 fps et 12 secondes à 10 fps) :

```csharp
// Sans limites (0) : la file retient l'audio pendant que la vidéo attend dans le bloc Body Pose.
var audioQueue = new QueueBlock(new TeeQueueSettings { MaxSizeBuffers = 0, MaxSizeBytes = 0, MaxSizeTime = 0 });
pipeline.Connect(source.AudioOutput, audioQueue.Input);
pipeline.Connect(audioQueue.Output, audioEncoder.Input);
```

Le retard ne compte comme latence que si la vidéo a une fréquence d'images fixe. Pour une vidéo sans fréquence fixe, le bloc journalise un avertissement.

À cause de ce retard, le mode 3D convient mieux aux enregistrements et à l'analyse qu'à un aperçu en direct. Utilisez la 2D quand vous avez besoin du résultat tout de suite.

Le mode est lu au démarrage du pipeline. Après une recherche en 3D, le bloc abandonne les résultats qu'il doit encore pour les images d'avant la recherche, afin qu'aucune image ne reçoive la pose d'une autre.

## Paramètres

| Propriété | Défaut | Remarques |
| --- | --- | --- |
| `Mode` | `Pose2D` | `Pose2D` ou `Pose3D`. Lu au démarrage du pipeline. |
| `MaxPeople` | 0 | 0 estime toutes les personnes détectées, jusqu'à 50. De 1 à 50, ne garde que ce nombre de personnes, les plus grandes de chaque image. Change à l'image suivante. |
| `FocalLength` | 0 | La distance focale de la caméra en pixels, qui fixe l'échelle des résultats 3D. 0 utilise la diagonale de l'image, comme NVIDIA. Change à l'image suivante. |
| `DrawOverlay` | `false` | Dessine sur la vidéo le cadre, les os et les articulations de chaque personne. Change à l'image suivante. |
| `SdkPath` | null | Dossier du NVIDIA AR SDK. Null utilise `NV_AR_SDK_PATH`, puis le dossier d'installation par défaut. |

`Validate()` vérifie les valeurs. Le constructeur du bloc, `ApplySettings()` et l'effet l'appellent et lèvent `ArgumentOutOfRangeException` avec le nom de la propriété fautive.

### Temps GPU

Le modèle de pose s'exécute une fois par personne, donc le coût augmente avec le nombre de personnes. Sur une RTX 4070 Ti en 1080p :

| | 2D | 3D |
| --- | --- | --- |
| Détection, par image | environ 3 ms | environ 3 ms |
| Pose, par personne | environ 14 ms | environ 37 ms |
| 24 personnes dans l'image | environ 430 ms | environ 900 ms |

Une image 720p coûte à peu près autant qu'une image 1080p. Pour garder une source en direct à pleine cadence, limitez le nombre de personnes avec `MaxPeople`. Ne garder que les personnes les plus grandes ne casse pas les numéros de suivi.

## Événements de pose

`PoseEstimated` se déclenche une fois pour chaque image qui sort du bloc, y compris les images sans personne. `NvidiaBodyPoseEventArgs` contient :

- `Timestamp` : la position de l'image dans le flux. En 3D, l'événement arrive 119 images après l'entrée de l'image dans le bloc, mais l'horodatage reste celui de l'image.
- `Mode` : le mode dans lequel les résultats ont été estimés.
- `People` : un `NvidiaBodyPosePerson` par personne, les plus grandes d'abord quand `MaxPeople` les limite.

Chaque `NvidiaBodyPosePerson` comporte :

| Propriété | Signification |
| --- | --- |
| `TrackId` | Le numéro de suivi de NVIDIA. Il reste attaché à la même personne tant qu'elle reste visible. Des personnes qui se croisent de près, ou qui sortent puis reviennent, peuvent en recevoir un nouveau. |
| `Box` | Le rectangle de la personne en pixels de l'image. |
| `Keypoints` | 77 entrées `NvidiaBodyPoseKeypoint` ; l'index est la valeur de `NvidiaBodyPoseJoint`. `person[NvidiaBodyPoseJoint.LeftWrist]` donne une articulation. |
| `RootTranslation`, `RootRotation` | 3D seulement : où se trouve le bassin et comment le corps est tourné. Null en 2D. |

Chaque `NvidiaBodyPoseKeypoint` comporte :

| Propriété | Signification |
| --- | --- |
| `Joint` | De quelle articulation il s'agit. |
| `X`, `Y` | Position en pixels depuis le coin supérieur gauche de l'image. Une articulation cachée reçoit quand même une position : l'estimation du modèle. |
| `Confidence` | Environ de 0 à 1, parfois un peu plus de 1. Une articulation cachée ou devinée a une valeur basse. |
| `Position3D` | 3D seulement : position en mètres. |
| `RestPosition` | 3D seulement : la position de l'articulation dans la pose de repos de la personne, en mètres. |
| `Rotation` | 3D seulement : la rotation de l'articulation sous forme de quaternion unitaire (X, Y, Z, W). |

Les axes 3D sont ceux de la caméra : X vers la droite, Y vers le bas, Z en s'éloignant de la caméra. Les distances viennent de l'image et de `FocalLength`, pas d'un étalonnage, donc considérez-les comme des estimations. Indiquer la vraie distance focale de la caméra en pixels les rapproche de l'échelle réelle.

L'événement est levé sur un thread de streaming. Copiez ce dont vous avez besoin, passez-le au thread de l'interface et rendez la main ; ne bloquez pas dans le gestionnaire.

### Articulations

Les articulations suivent le schéma à 77 points de NVIDIA. La gauche et la droite sont celles de la personne : quelqu'un face à la caméra a le bras gauche du côté droit de l'image.

| Valeurs | Articulations |
| --- | --- |
| 0 à 10 | `Pelvis`, `Spine1`, `Spine2`, `Spine3`, `Neck1`, `Neck2`, `Head`, `HeadTop`, `HeadCenter`, `HeadLeft`, `HeadRight` |
| 11 à 14 | `LeftClavicle`, `LeftShoulder`, `LeftElbow`, `LeftWrist` |
| 15 à 38 | Main gauche : `LeftThumb1` à `LeftThumb4`, puis `LeftIndex1` à `LeftIndex5`, `LeftMiddle1` à 5, `LeftRing1` à 5, `LeftPinky1` à 5 |
| 39 à 42 | `RightClavicle`, `RightShoulder`, `RightElbow`, `RightWrist` |
| 43 à 66 | Main droite, dans le même ordre que la gauche |
| 67 à 71 | `LeftHip`, `LeftKnee`, `LeftAnkle`, `LeftFoot`, `LeftToe` |
| 72 à 76 | `RightHip`, `RightKnee`, `RightAnkle`, `RightFoot`, `RightToe` |

Les articulations des doigts sont numérotées du poignet vers l'extérieur, et la dernière est le bout du doigt. La colonne va de `Pelvis` à `Head`, et les quatre points de la tête partent de `Head`. Chaque bras va de `Spine3` par la clavicule, l'épaule et le coude jusqu'au poignet, et chaque doigt part de son poignet. Chaque jambe va de `Pelvis` par la hanche, le genou, la cheville et le pied jusqu'aux orteils.

## Superposition

Avec `DrawOverlay` activé, le bloc dessine sur le GPU avant que l'image ne sorte : le cadre de la personne, un trait par os et un point par articulation. L'épaisseur des traits et la taille des points suivent la hauteur de l'image.

Chaque personne reçoit l'une de dix couleurs, choisie d'après son numéro de suivi, et garde donc sa couleur tant qu'elle est suivie. Comme dans l'exemple de NVIDIA, une articulation n'est dessinée que si sa confiance est supérieure à 0 et qu'elle se trouve dans le cadre agrandi d'un quart de chaque côté. La superposition ne dessine pas de texte.

## Pipeline Media Blocks

```mermaid
graph LR;
    SystemVideoSourceBlock-->NvidiaBodyPoseBlock-->VideoRendererBlock;
```

```csharp
var pipeline = new MediaBlocksPipeline();

var camera = (await DeviceEnumerator.Shared.VideoSourcesAsync())[0];
var format = camera.GetHDVideoFormatAndFrameRate(out var frameRate);
var cameraSettings = new VideoCaptureDeviceSourceSettings(camera) { Format = format.ToFormat() };
cameraSettings.Format.FrameRate = frameRate;
var source = new SystemVideoSourceBlock(cameraSettings);

var bodyPose = new NvidiaBodyPoseBlock(new NvidiaBodyPoseSettings { MaxPeople = 4, DrawOverlay = true });
bodyPose.PoseEstimated += (s, e) =>
{
    foreach (var person in e.People)
    {
        var wrist = person[NvidiaBodyPoseJoint.RightWrist];
        var head = person[NvidiaBodyPoseJoint.Head];
        if (wrist.Confidence > 0.5 && wrist.Y < head.Y)
        {
            Debug.WriteLine($"{e.Timestamp} #{person.TrackId} raised the right hand");
        }
    }
};

var renderer = new VideoRendererBlock(pipeline, VideoView1);

pipeline.Connect(source.Output, bodyPose.Input);
pipeline.Connect(bodyPose.Output, renderer.Input);

await pipeline.StartAsync();
```

Pour enregistrer le résultat, reliez la sortie du bloc à un encodeur et à un sink, par exemple `H264EncoderBlock` avec `NVENCH264EncoderSettings` et `MP4SinkBlock`. L'audio ne passe pas par le bloc et reste synchronisé avec la vidéo dans les deux modes. En 3D, un fichier avec du son demande en plus la file audio décrite dans [Modes](#modes).

Pour modifier les paramètres pendant la lecture, changez-les dans `Settings` et appelez `ApplySettings()` :

```csharp
bodyPose.Settings.MaxPeople = 1;
bodyPose.Settings.DrawOverlay = false;
bodyPose.ApplySettings();
```

`MaxPeople`, `FocalLength` et `DrawOverlay` s'appliquent dès l'image suivante. `Mode` et `SdkPath` ne sont lus qu'au démarrage du pipeline.

#### Informations sur le bloc

Nom : NvidiaBodyPoseBlock.

| Direction de la broche | Type de média | Nombre de broches |
| --- | :---: | :---: |
| Entrée vidéo | Vidéo non compressée | 1 |
| Sortie vidéo | Vidéo non compressée | 1 |

## VideoCaptureCoreX

Le même effet fonctionne dans `VideoCaptureCoreX`. Ajoutez-le avant le début de la capture et abonnez-vous à son événement `PoseEstimated` :

```csharp
var effect = new NvidiaBodyPoseVideoEffect(new NvidiaBodyPoseSettings { DrawOverlay = true });
effect.PoseEstimated += (s, e) => Debug.WriteLine($"{e.Timestamp}: {e.People.Count} people");

await capture.Video_Effects_AddOrUpdateAsync(effect);
await capture.StartAsync();
```

Pour modifier un paramètre pendant la capture, changez-le dans `effect.Settings` et appelez `effect.OnUpdateCall()`.

## Exporter en JSON

Le SDK n'écrit pas lui-même de fichiers de poses ; l'événement contient tout ce qu'il faut pour écrire les vôtres. La démo NVIDIA Body Pose Demo écrit un objet JSON par image (JSON Lines) au format de l'exemple BodyPose3DApp de NVIDIA, avec l'horodatage de l'image et les noms des articulations en plus :

```json
{"frame_id": 0, "timestamp_ms": 0, "keypoint_names": ["Pelvis", "Spine1", "..."],
 "detections": [{"tracking_id": 1, "bbox": [742, 138, 296, 890],
   "keypoints_2d": [[889.4, 568.1], "..."], "keypoints_confidence": [0.98, "..."],
   "keypoints_3d": [[0.02, 0.11, 4.37], "..."], "rest_pose": [[0, 0, 0], "..."],
   "joint_rotations": [[0.01, -0.12, 0.02, 0.99], "..."],
   "root_pose": {"rotation": [0.01, -0.12, 0.02, 0.99], "translation": [0.02, 0.11, 4.37]}}]}
```

Les champs 3D n'apparaissent qu'en mode 3D. L'exemple est coupé sur plusieurs lignes pour la page ; dans le fichier, chaque image tient sur une ligne.

## Dépannage

- Exécutez d'abord `CheckAvailability`. Son message indique le dossier examiné et ce qui y manque.
- `FeatureNotInstalled` alors que la pose du corps est installée : la détection des corps est une fonction distincte. Installez les deux.
- La vidéo saccade avec beaucoup de personnes dans l'image : le GPU n'arrive pas à toutes les estimer à temps. Réduisez `MaxPeople` ou passez en 2D.
- En 3D, la première image arrive quelques secondes après le démarrage : c'est le retard de 119 images plus le chargement des modèles.
- Un enregistrement 3D d'un fichier avec du son s'arrête après quelques secondes : ajoutez le `QueueBlock` audio décrit dans [Modes](#modes).
- Avec un microphone en direct en 3D, GStreamer peut journaliser `Can't record audio fast enough` une fois pendant le démarrage du bloc. L'enregistrement conserve les deux pistes.
- Les distances 3D semblent trop grandes ou trop petites : donnez à `FocalLength` la distance focale de la caméra en pixels.

La démo NVIDIA Body Pose Demo, parmi les exemples WPF de Media Blocks SDK, prend une caméra ou un fichier, affiche les squelettes et un résumé par personne, enregistre en MP4 et exporte les poses en JSONL.

## Plateformes

Windows x64 et Linux x64 avec un GPU NVIDIA RTX.
