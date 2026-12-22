---
title: NVIDIA Eye Contact et estimation du regard en C# .NET
description: Redirigez le regard vers la caméra ou mesurez où regardent les gens sur GPU NVIDIA RTX avec NvidiaEyeContactBlock dans Media Blocks SDK et VideoCaptureCoreX.
sidebar_label: Eye Contact
tags:
  - Media Blocks SDK
  - Video Capture SDK
  - .NET
  - Windows
  - Linux
primary_api_classes:
  - NvidiaEyeContactBlock
  - NvidiaEyeContactVideoEffect
  - NvidiaEyeContactSettings
  - NvidiaEyeContactGazeEventArgs
  - NvidiaEyeContactFace

---

# NVIDIA Eye Contact

[Media Blocks SDK .NET](https://www.visioforge.com/media-blocks-sdk-net){ .md-button .md-button--primary target="_blank" }

NVIDIA Eye Contact exécute un modèle d'IA sur un GPU RTX. En mode redirection, il oriente les yeux vers la caméra : un présentateur qui lit ses notes ou regarde une autre fenêtre semble regarder le spectateur. En mode estimation, l'image reste telle quelle et vous obtenez la direction du regard et la pose de la tête de chaque visage. Le SDK l'exécute avec `NvidiaEyeContactBlock` dans les pipelines Media Blocks et avec `NvidiaEyeContactVideoEffect` dans `VideoCaptureCoreX`.

Les deux modes signalent chaque image par l'événement `GazeEstimated`. La redirection ne modifie que les yeux ; le reste de l'image passe sans changement, tout comme la taille, la fréquence d'images et les horodatages.

![La même image avant et après NVIDIA Eye Contact : à gauche l'homme regarde sur le côté, à droite ses yeux sont tournés vers la caméra](eye-contact-before-after.webp)

## Configuration requise

| Élément | Exigence |
| --- | --- |
| OS | Windows x64, ou Linux x64 avec GStreamer 1.24 ou ultérieur (Ubuntu 24.04 et ultérieur) |
| GPU | NVIDIA RTX avec Tensor Cores : Turing (RTX 20) ou plus récent |
| Pilote | 570.65 ou ultérieur sous Windows, 570.26 ou ultérieur sous Linux |
| Runtime NVIDIA | NVIDIA AR SDK 1.2 avec la fonctionnalité `nvargazeredirection` et ses modèles |
| Paquet du SDK | `VisioForge.CrossPlatform.Core.Windows.x64` ou `VisioForge.CrossPlatform.Core.Linux.x64` |

Les paquets du SDK n'incluent pas le runtime NVIDIA. Installez-le sur chaque machine qui exécute l'effet.

## Installer le runtime NVIDIA

1. Téléchargez NVIDIA AR SDK pour Windows depuis NVIDIA NGC et décompressez-le, par exemple dans `C:\NVIDIA\ARSDK`.
2. Créez une clé d'API NGC dans votre compte NGC.
3. Dans PowerShell, installez la fonctionnalité de redirection du regard. Le script détecte le GPU et télécharge les modèles correspondants, ainsi que les fonctionnalités de détection de visage et de points faciaux dont la redirection a besoin :

```powershell
$Env:NGC_CLI_API_KEY = "<your-ngc-api-key>"
Set-ExecutionPolicy Bypass -Scope Process
cd C:\NVIDIA\ARSDK\features
.\install_feature.ps1 -features nvargazeredirection
```

4. Indiquez au SDK où se trouve le runtime, de l'une de ces trois façons :
    - renseignez `SdkPath` dans les paramètres avec le dossier du SDK ;
    - définissez la variable d'environnement `NV_AR_SDK_PATH` sur ce dossier ;
    - installez-le dans le dossier par défaut, `%ProgramFiles%\NVIDIA Corporation\NVIDIA AR SDK`.

Sous Linux, décompressez NVIDIA AR SDK pour Linux et installez la fonctionnalité avec `features/install_feature.sh`. Le dossier par défaut y est `/usr/local/ARSDK`. Le GStreamer de la distribution doit aussi fournir `libgstcuda-1.0` et les éléments CUDA (`gstreamer1.0-plugins-bad` sous Ubuntu).

Le runtime est chargé une fois par processus, depuis le premier dossier utilisé. Pour utiliser un autre dossier, redémarrez l'application.

NVIDIA AR SDK est fourni avec sa propre licence NVIDIA. Lisez-la avant le déploiement, en particulier sur des serveurs ou des machines utilisées par plusieurs personnes.

## Vérifier la disponibilité

`CheckAvailability` charge le runtime, vérifie le GPU et le pilote, puis exécute l'effet une fois sur une image de test. Son statut indique ce qui manque :

| Statut | Signification |
| --- | --- |
| `Available` | L'effet peut s'exécuter avec ces paramètres. |
| `PluginNotFound` | Le plugin du SDK ou le plugin CUDA de GStreamer (nvcodec) est absent : vérifiez le paquet `VisioForge.CrossPlatform.Core` de votre plateforme et, sous Linux, GStreamer 1.24 ou ultérieur avec `libgstcuda-1.0`, le paquet `gstreamer1.0-plugins-bad` et `libcairo2`. |
| `RuntimeNotFound` | Aucun NVIDIA AR SDK dans le dossier indiqué ou par défaut. |
| `FeatureNotInstalled` | Le runtime est présent, mais pas la redirection du regard ou l'une des fonctionnalités dont elle a besoin. Exécutez `install_feature.ps1`. |
| `ModelNotFound` | Les fonctionnalités sont présentes, mais leurs modèles manquent ou ont été créés pour un autre GPU. Exécutez de nouveau `install_feature.ps1` sur cette machine. |
| `GpuNotSupported` | Aucun GPU ou pilote NVIDIA n'a été trouvé, ou le GPU est antérieur à Turing. |
| `DriverNotSupported` | Le pilote NVIDIA est trop ancien. |
| `Error` | Autre échec ; `Message` contient les détails de NVIDIA. |

```csharp
var settings = new NvidiaEyeContactSettings
{
    SdkPath = @"C:\NVIDIA\ARSDK"
};

var availability = NvidiaEyeContactBlock.CheckAvailability(settings);
if (!availability.IsAvailable)
{
    Console.WriteLine($"{availability.Status}: {availability.Message}");
    return;
}
```

La vérification charge le modèle, ce qui prend environ une seconde. Exécutez-la une fois au démarrage, pas pour chaque pipeline. Les pipelines qui exécutent déjà l'effet attendent que la vérification ait chargé le modèle.

## Modes

| Mode | Image | Événements |
| --- | --- | --- |
| `Redirection` (par défaut) | Yeux tournés vers la caméra | Chaque image |
| `Estimation` | Inchangée | Chaque image |

Vous pouvez changer de mode pendant la lecture. Le nouveau mode s'applique dès l'image suivante, sans recharger le modèle.

## Paramètres

| Propriété | Valeur par défaut | Remarques |
| --- | --- | --- |
| `Mode` | `Redirection` | `Redirection` ou `Estimation`. |
| `MultiPerson` | `false` | `false` : seul le plus grand visage est suivi et redirigé. `true` : jusqu'à 8 visages, tous redirigés et signalés. |
| `EyeSizeSensitivity` | 3 | De 2 à 5. Adapte la redirection à la taille des yeux. |
| `EnableLookAway` | `false` | Fait détourner les yeux de la caméra de temps en temps, pour qu'un long regard paraisse moins figé. |
| `LookAwayOffsetMax` | 5 | Angle maximal de ce détournement, de 0 à 10 degrés. |
| `LookAwayIntervalMin` | 100 | Nombre minimal d'images entre deux détournements, de 1 à 600. |
| `LookAwayIntervalRange` | 250 | Plage aléatoire ajoutée à cet intervalle, de 1 à 600 images. |
| `HeadYawThresholdLow`, `HeadYawThresholdHigh` | 25, 30 | Rotation de la tête à gauche ou à droite, en degrés. |
| `HeadPitchThresholdLow`, `HeadPitchThresholdHigh` | 15, 25 | Inclinaison de la tête vers le haut ou le bas, en degrés. |
| `GazePitchThresholdLow`, `GazePitchThresholdHigh` | 20, 30 | Regard vers le haut ou le bas, en degrés. |
| `GazeYawThresholdLow`, `GazeYawThresholdHigh` | 20, 30 | Regard à gauche ou à droite, en degrés. |
| `SdkPath` | null | Dossier de NVIDIA AR SDK. Avec null, `NV_AR_SDK_PATH` est utilisé, puis le dossier d'installation par défaut. |

Les seuils définissent où la redirection agit. Jusqu'à la valeur basse, les yeux sont entièrement redirigés ; entre la valeur basse et la valeur haute, la redirection s'atténue ; au-delà de la valeur haute, les yeux restent tels quels. Une personne qui se détourne de la caméra garde ainsi son propre regard au lieu de la fixer. Chaque seuil va de 10 à 35 degrés, et la valeur basse doit être inférieure à la valeur haute.

`Validate()` vérifie les valeurs. Le constructeur du bloc, `ApplySettings()` et l'effet l'appellent et lèvent `ArgumentOutOfRangeException` ou `ArgumentException` avec le nom de la propriété fautive.

## Événements de regard

`GazeEstimated` est déclenché une fois par image, y compris pour les images sans visage. `NvidiaEyeContactGazeEventArgs` contient :

- `Timestamp` : la position de l'image dans le flux.
- `FaceDetected` : `true` lorsqu'au moins un visage a été trouvé.
- `Faces` : un `NvidiaEyeContactFace` par visage. Sans `MultiPerson`, la liste contient au plus un visage.

Chaque `NvidiaEyeContactFace` comporte :

| Propriété | Signification |
| --- | --- |
| `TrackId` | Un numéro qui reste attaché à la même personne d'une image à l'autre. |
| `FaceBox` | Le rectangle du visage en pixels de l'image. |
| `Confidence` | La certitude du modèle sur les points faciaux, de 0 à 1. |
| `GazePitch`, `GazeYaw` | Les angles du regard en degrés : pitch vers le haut ou le bas, yaw à gauche ou à droite. Si les deux sont proches de 0, la personne regarde la caméra. |
| `HeadPoseX`, `HeadPoseY`, `HeadPoseZ`, `HeadPoseW` | La rotation de la tête sous forme de quaternion unitaire, dans les axes caméra d'OpenGL : X vers la droite, Y vers le haut, Z vers le spectateur. |

`GazePitch` et `GazeYaw` valent null lorsque le modèle trouve le visage mais pas son regard : les yeux sont fermés ou masqués, ou la tête est trop tournée. Ils sont soit tous deux null, soit tous deux renseignés.

Le runtime NVIDIA ne numérote pas les visages ; le SDK s'en charge. Chaque visage reprend le `TrackId` du visage de l'image précédente dont le rectangle le recouvre le plus ; un visage qui n'en recouvre aucun reçoit un nouveau numéro. Quand deux personnes se croisent de près, leurs numéros peuvent s'échanger. La numérotation repart de 1 après un déplacement dans le flux ou un redémarrage.

L'événement est déclenché sur un thread de streaming. Copiez ce dont vous avez besoin, transmettez-le au thread de l'interface et rendez la main ; ne bloquez pas le gestionnaire.

## Pipeline Media Blocks

```mermaid
graph LR;
    SystemVideoSourceBlock-->NvidiaEyeContactBlock-->VideoRendererBlock;
```

```csharp
var pipeline = new MediaBlocksPipeline();

var camera = (await DeviceEnumerator.Shared.VideoSourcesAsync())[0];
var format = camera.GetHDVideoFormatAndFrameRate(out var frameRate);
var cameraSettings = new VideoCaptureDeviceSourceSettings(camera) { Format = format.ToFormat() };
cameraSettings.Format.FrameRate = frameRate;
var source = new SystemVideoSourceBlock(cameraSettings);

var eyeContact = new NvidiaEyeContactBlock(new NvidiaEyeContactSettings());
eyeContact.GazeEstimated += (s, e) =>
{
    foreach (var face in e.Faces)
    {
        if (face.GazePitch.HasValue)
        {
            Debug.WriteLine($"{e.Timestamp} #{face.TrackId}: pitch {face.GazePitch:F1}, yaw {face.GazeYaw:F1}");
        }
    }
};

var renderer = new VideoRendererBlock(pipeline, VideoView1);

pipeline.Connect(source.Output, eyeContact.Input);
pipeline.Connect(eyeContact.Output, renderer.Input);

await pipeline.StartAsync();
```

Pour enregistrer le résultat, reliez la sortie du bloc à un encodeur et à un sink, par exemple `H264EncoderBlock` avec `NVENCH264EncoderSettings` et `MP4SinkBlock`. L'audio ne passe pas par le bloc et reste synchronisé avec la vidéo.

Pour modifier les paramètres pendant la lecture, changez-les dans `Settings` et appelez `ApplySettings()` :

```csharp
eyeContact.Settings.Mode = NvidiaEyeContactMode.Estimation;
eyeContact.ApplySettings();
```

Un changement de mode s'applique dès l'image suivante. Tout autre changement recharge le modèle, et la vidéo attend environ une demi-seconde. Les autres pipelines de la même application qui utilisent l'effet attendent aussi pendant ce chargement, car le runtime NVIDIA ne traite qu'un effet à la fois. `SdkPath` n'est lu qu'au démarrage du pipeline.

#### Informations sur le bloc

Nom : NvidiaEyeContactBlock.

| Direction de la broche | Type de média | Nombre de broches |
| --- | :---: | :---: |
| Entrée vidéo | Vidéo non compressée | 1 |
| Sortie vidéo | Vidéo non compressée | 1 |

## VideoCaptureCoreX

Le même effet fonctionne dans `VideoCaptureCoreX`. Ajoutez-le avant le début de la capture et abonnez-vous à son événement `GazeEstimated` :

```csharp
var effect = new NvidiaEyeContactVideoEffect(new NvidiaEyeContactSettings());
effect.GazeEstimated += (s, e) => Debug.WriteLine($"{e.Timestamp}: {e.Faces.Count} face(s)");

await capture.Video_Effects_AddOrUpdateAsync(effect);
await capture.StartAsync();
```

Pour modifier un paramètre pendant la capture, changez-le dans `effect.Settings` et appelez `effect.OnUpdateCall()`.

## Dépannage

- Exécutez d'abord `CheckAvailability`. Son message indique le dossier examiné et ce qui y manque.
- Aucun visage dans les événements : le visage doit être vu de face ou légèrement de côté. Une vidéo très sombre ou floue réduit `Confidence`, et les visages sous la limite de confiance du modèle ne sont pas signalés.
- Le visage est signalé mais les yeux ne sont pas redirigés : la tête ou le regard dépasse les seuils hauts. Augmentez-les si la caméra est loin de l'écran que regarde la personne.
- La première image arrive tard : le modèle se charge à l'arrivée de la première image. Exécutez `CheckAvailability` au démarrage pour repérer les problèmes avant de lancer le pipeline.

La démo NVIDIA Eye Contact Demo des exemples WPF de Media Blocks SDK .NET utilise une caméra ou un fichier, change de mode en cours d'exécution et affiche le regard de chaque visage.

## Plateformes

Windows x64 et Linux x64 avec un GPU NVIDIA RTX.
