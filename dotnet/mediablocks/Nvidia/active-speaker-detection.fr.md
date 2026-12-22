---
title: "NVIDIA Active Speaker Detection : qui parle, en C# .NET"
description: Repérez le visage qui parle et associez chaque piste audio à son visage sur GPU NVIDIA RTX avec NvidiaActiveSpeakerDetectionBlock dans Media Blocks SDK.
sidebar_label: Active Speaker Detection
tags:
  - Media Blocks SDK
  - Video Capture SDK
  - .NET
  - Windows
  - Linux
primary_api_classes:
  - NvidiaActiveSpeakerDetectionBlock
  - NvidiaActiveSpeakerDetectionSettings
  - NvidiaActiveSpeakerEventArgs
  - NvidiaActiveSpeakerFace
  - NvidiaActiveSpeakerStateEventArgs

---

# NVIDIA Active Speaker Detection

[Media Blocks SDK .NET](https://www.visioforge.com/media-blocks-sdk-net){ .md-button .md-button--primary target="_blank" }

NVIDIA Active Speaker Detection exécute un modèle d'IA sur un GPU RTX. Il trouve les visages dans la vidéo, détermine lequel parle et associe chaque piste audio au visage dont les lèvres bougent avec elle. Vous pouvez l'utiliser pour basculer une caméra ou une mise en page vers la personne qui parle, pour identifier les intervenants d'un enregistrement ou pour relier une transcription aux visages. Le SDK l'exécute via `NvidiaActiveSpeakerDetectionBlock` dans les pipelines Media Blocks et dans `VideoCaptureCoreX`.

Le bloc signale chaque image via l'événement `SpeakerDetected`. Il peut aussi dessiner les visages sur la vidéo : un cadre rouge tant qu'aucun audio n'est associé au visage, bleu dès qu'un audio l'est, et vert pendant que le visage parle.

## Fonctionnement

Le détecteur juge une image d'après le son qui l'entoure : il répond donc à chaque image environ trois secondes après l'avoir reçue. Par défaut, le bloc retient la vidéo et le son pendant ce temps, et chaque image sort avec son résultat. La lecture et les enregistrements démarrent environ trois secondes plus tard, avec l'audio et la vidéo synchronisés.

L'audio arrive de l'une de deux façons :

| Mode | Entrées audio | Qui parle et quand |
| --- | --- | --- |
| `Tracks` (par défaut) | Une par intervenant, de 1 à 5 : des microphones séparés ou des pistes séparées d'un enregistrement. | Le détecteur le déduit de chaque piste. |
| `Mixed` | Une seule, avec tous les intervenants. | Votre application l'indique au bloc, par exemple à partir d'une [diarisation des locuteurs](../../general/ai/speaker-diarization.md) du fichier. |

Chaque entrée a un ID audio. Lorsque le détecteur associe une entrée à un visage, le visage signale cet ID : vous savez ainsi quelle voix appartient à quel visage.

## Configuration requise

| Élément | Exigence |
| --- | --- |
| OS | Windows x64, ou Linux x64 avec GStreamer 1.24 ou ultérieur (Ubuntu 24.04 et ultérieur) |
| GPU | NVIDIA RTX avec Tensor Cores : Turing (RTX 20) ou plus récent |
| Pilote | 570.65 ou ultérieur sous Windows, 570.26 ou ultérieur sous Linux |
| Runtime NVIDIA | NVIDIA AR SDK 1.2 avec la fonctionnalité `nvaractivespeakerdetection` et ses modèles |
| Paquet du SDK | `VisioForge.CrossPlatform.Core.Windows.x64` ou `VisioForge.CrossPlatform.Core.Linux.x64` |
| Vidéo | Une fréquence d'images constante de 1 à 120 fps et une taille de 360x360 à 3840x2160. Si la source a une fréquence variable ou hors de cette plage, placez un `VideoRateBlock` avant le bloc. Redimensionnez une image plus petite ou plus grande avec un `VideoResizeBlock`. |

Les paquets du SDK n'incluent pas le runtime NVIDIA. Installez-le sur chaque machine qui exécute le bloc. Sous Linux, le plugin a aussi besoin de `libcairo2`, déjà présent sur les installations de bureau.

## Installer le runtime NVIDIA

1. Téléchargez NVIDIA AR SDK pour Windows depuis NVIDIA NGC et décompressez-le, par exemple dans `C:\NVIDIA\ARSDK`.
2. Créez une clé d'API NGC dans votre compte NGC.
3. Dans PowerShell, installez la fonctionnalité. Le script détecte le GPU et télécharge les modèles correspondants, ainsi que la fonctionnalité de détection de visages dont Active Speaker Detection a besoin :

```powershell
$Env:NGC_CLI_API_KEY = "<your-ngc-api-key>"
Set-ExecutionPolicy Bypass -Scope Process
cd C:\NVIDIA\ARSDK\features
.\install_feature.ps1 -features nvaractivespeakerdetection
```

4. Indiquez au SDK où se trouve le runtime, de l'une de ces trois façons :
    - définissez `SdkPath` dans les paramètres sur le dossier du SDK ;
    - définissez la variable d'environnement `NV_AR_SDK_PATH` sur ce dossier ;
    - installez-le dans le dossier par défaut, `%ProgramFiles%\NVIDIA Corporation\NVIDIA AR SDK`.

Sous Linux, décompressez NVIDIA AR SDK pour Linux et installez la fonctionnalité avec `features/install_feature.sh`. Le dossier par défaut y est `/usr/local/ARSDK`. Le GStreamer de la distribution doit aussi fournir `libgstcuda-1.0` et les éléments CUDA (`gstreamer1.0-plugins-bad` sous Ubuntu).

Le runtime est chargé une fois par processus, depuis le premier dossier utilisé. Pour utiliser un autre dossier, redémarrez l'application.

NVIDIA AR SDK est soumis à sa propre licence NVIDIA. Lisez-la avant de déployer, en particulier sur des serveurs ou des machines utilisées par plusieurs personnes.

## Vérifier la disponibilité

`CheckAvailability` charge le runtime, vérifie le GPU et le pilote, et charge le modèle une fois. Son statut indique ce qui manque :

| Statut | Signification |
| --- | --- |
| `Available` | Le bloc peut s'exécuter avec ces paramètres. |
| `PluginNotFound` | Le plugin du SDK ou le plugin CUDA de GStreamer (nvcodec) est absent : vérifiez le paquet `VisioForge.CrossPlatform.Core` de votre plateforme et, sous Linux, GStreamer 1.24 ou ultérieur avec `libgstcuda-1.0`, le paquet `gstreamer1.0-plugins-bad` et `libcairo2`. |
| `RuntimeNotFound` | Aucun NVIDIA AR SDK dans le dossier indiqué ou par défaut. |
| `FeatureNotInstalled` | Le runtime est présent, mais pas Active Speaker Detection ou la détection de visages dont il a besoin. Exécutez `install_feature.ps1`. |
| `ModelNotFound` | Les fonctionnalités sont présentes, mais leurs modèles manquent ou ont été créés pour un autre GPU. Exécutez de nouveau `install_feature.ps1` sur cette machine. |
| `GpuNotSupported` | Aucun GPU ou pilote NVIDIA n'a été trouvé, ou le GPU est antérieur à Turing. |
| `DriverNotSupported` | Le pilote NVIDIA est trop ancien. |
| `Error` | Autre échec ; `Message` contient les détails de NVIDIA. |

```csharp
var settings = new NvidiaActiveSpeakerDetectionSettings(new NvidiaActiveSpeakerAudioInput(0))
{
    SdkPath = @"C:\NVIDIA\ARSDK"
};

var availability = NvidiaActiveSpeakerDetectionBlock.CheckAvailability(settings);
if (!availability.IsAvailable)
{
    Console.WriteLine($"{availability.Status}: {availability.Message}");
    return;
}
```

La vérification prend quelques secondes, surtout pour charger le modèle. Exécutez-la une fois au démarrage, pas pour chaque pipeline.

## Paramètres

| Propriété | Valeur par défaut | Remarques |
| --- | --- | --- |
| `Mode` | `Tracks` | `Tracks` ou `Mixed`, voir ci-dessus. |
| `Inputs` | vide | Un `NvidiaActiveSpeakerAudioInput` (ID audio et nom facultatif) par entrée audio, dans l'ordre des pads. `Tracks` : de 1 à 5 entrées avec des ID différents de 0 à 32767. `Mixed` : exactement une. |
| `SpeakerAudioIds` | vide | `Mixed` uniquement : associe chaque ID d'intervenant de votre diarisation à l'ID audio que son visage signale. De 1 à 5 intervenants avec des ID audio différents. L'activité d'un intervenant absent de cette table est ignorée. |
| `VoiceActivityFilter` | `Vad` | `Tracks` uniquement. `Vad` : détection d'activité vocale sur chaque piste. `SilentTracks` : seules les pistes silencieuses sont écartées. `None` : tout son compte comme de la parole. `Mixed` exige `Vad`. |
| `Smoothing` | `Default` | Lissage de l'activité vocale dans le temps : `Off`, `Low`, `High`. `Default` est faible avec des pistes et fort avec un audio mixé, comme dans l'exemple de NVIDIA. |
| `ShotChange` | `Auto` | `Auto` détecte les coupes dans la vidéo et reprend le suivi des visages après chacune. `None` : la vidéo est un seul plan continu. |
| `SyncTolerance` | null | Le score minimal de synchronisation entre lèvres et audio, supérieur à 0 et inférieur à 1, pour qu'un visage compte comme parlant. Avec null, la valeur par défaut de NVIDIA est conservée. |
| `MaxSyncFaces` | null | Le nombre maximal de visages vérifiés par image pour la synchronisation entre lèvres et audio, de 1 à 255. Avec null, la valeur par défaut de NVIDIA est conservée. |
| `HoldVideo` | `true` | `true` : les images attendent leurs résultats, voir [Retenir la vidéo](#retenir-la-video). |
| `DrawOverlay` | `false` | Dessine les visages sur la vidéo avec leurs ID de piste et d'audio. Exige `HoldVideo`. |
| `SdkPath` | null | Dossier de NVIDIA AR SDK. Avec null, `NV_AR_SDK_PATH` est utilisé, puis le dossier d'installation par défaut. |

`Validate()` vérifie les valeurs. Le constructeur du bloc l'appelle et lève `ArgumentOutOfRangeException` ou `ArgumentException` avec le nom de la propriété incorrecte. Le bloc garde sa propre copie des paramètres : modifiez-les avant de créer le bloc.

## Événements

`StateChanged` indique quand le modèle se charge et quand le premier résultat sort. `NvidiaActiveSpeakerStateEventArgs` contient :

- `State` : `Initializing` pendant le chargement du modèle, `Ready` dès que le premier résultat sort.
- `Lookahead` et `LookaheadFrames` : le retard du résultat sur son image, environ trois secondes (89 images à 30 fps). Le bloc les mesure pendant qu'il retient la vidéo ; avec `HoldVideo = false`, les deux valent zéro.
- `Elapsed` : la durée du démarrage.

Après une recherche, le bloc revient à `Initializing`.

`SpeakerDetected` est déclenché une fois par image, y compris pour les images sans visage. `NvidiaActiveSpeakerEventArgs` contient :

- `Timestamp` : la position de l'image dans le flux.
- `Faces` : un `NvidiaActiveSpeakerFace` par visage.

Chaque `NvidiaActiveSpeakerFace` possède :

| Propriété | Signification |
| --- | --- |
| `TrackId` | Un numéro qui reste attaché au même visage d'une image à l'autre. La numérotation recommence après une recherche ou un redémarrage. |
| `AudioId` | L'ID audio associé au visage, ou null tant qu'aucun ne l'est. |
| `IsSpeaking` | `true` pendant que le visage parle dans cette image. |
| `Confidence` | La certitude du détecteur sur le visage, de 0 à 1. |
| `FaceBox` | Le rectangle du visage en pixels de l'image. |

Les événements sont déclenchés sur le thread du bus du pipeline, pas sur le thread de l'interface. Copiez ce dont vous avez besoin, transmettez-le au thread de l'interface et rendez la main ; ne bloquez pas dans le gestionnaire.

## Mode Tracks

Chaque intervenant a son propre microphone ou sa propre piste. Connectez chacun à l'entrée audio suivante du bloc. Chaque sortie audio transmet son entrée telle quelle, retenue aussi longtemps que la vidéo. Connectez toutes les sorties audio, à un multiplexeur, à un moteur de rendu ou à un `NullRendererBlock`.

```mermaid
graph LR;
    UniversalSourceBlock-->NvidiaActiveSpeakerDetectionBlock;
    Track0[UniversalSourceBlock audio 0]-->NvidiaActiveSpeakerDetectionBlock;
    Track1[UniversalSourceBlock audio 1]-->NvidiaActiveSpeakerDetectionBlock;
    NvidiaActiveSpeakerDetectionBlock-->VideoRendererBlock;
    NvidiaActiveSpeakerDetectionBlock-->AudioRendererBlock;
    NvidiaActiveSpeakerDetectionBlock-->NullRendererBlock;
```

```csharp
var pipeline = new MediaBlocksPipeline();

var video = new UniversalSourceBlock(await UniversalSourceSettings.CreateAsync(new Uri("meeting.mp4"), renderAudio: false));
var host = new UniversalSourceBlock(await UniversalSourceSettings.CreateAsync(new Uri("host.wav"), renderVideo: false));
var guest = new UniversalSourceBlock(await UniversalSourceSettings.CreateAsync(new Uri("guest.wav"), renderVideo: false));

var settings = new NvidiaActiveSpeakerDetectionSettings(
    new NvidiaActiveSpeakerAudioInput(0, "Host"),
    new NvidiaActiveSpeakerAudioInput(1, "Guest"))
{
    DrawOverlay = true
};

var detector = new NvidiaActiveSpeakerDetectionBlock(settings);
detector.SpeakerDetected += (s, e) =>
{
    foreach (var face in e.Faces.Where(f => f.IsSpeaking))
    {
        Debug.WriteLine($"{e.Timestamp}: face {face.TrackId} speaks, audio {face.AudioId}");
    }
};

pipeline.Connect(video.VideoOutput, detector.Input);
pipeline.Connect(host.AudioOutput, detector.AudioInputs[0]);
pipeline.Connect(guest.AudioOutput, detector.AudioInputs[1]);

pipeline.Connect(detector.Output, new VideoRendererBlock(pipeline, VideoView1).Input);
pipeline.Connect(detector.AudioOutputs[0], new AudioRendererBlock().Input);
pipeline.Connect(detector.AudioOutputs[1], new NullRendererBlock(MediaBlockPadMediaType.Audio).Input);

await pipeline.StartAsync();
```

Pour enregistrer le résultat, connectez la sortie vidéo à un encodeur et à un sink, par exemple `H264EncoderBlock` avec `NVENCH264EncoderSettings` et `MP4SinkBlock`, et les sorties audio au même sink.

## Mode Mixed

Une seule entrée audio porte tous les intervenants, et votre application indique au bloc qui parle et quand :

- `SetSpeakerTimeline` reçoit toute la chronologie d'un coup, par exemple une diarisation du fichier faite au préalable ;
- `AddSpeakerActivity(speakerId, start, end)` ajoute un intervalle, et `CompleteSpeakerActivity(upTo)` indique que toute l'activité jusqu'à cette position a été ajoutée. `TimeSpan.MaxValue` signifie toute l'activité.

Les temps sont des positions dans l'audio mixé. Une image attend que l'activité la couvre : un pipeline en direct doit donc continuer à appeler `CompleteSpeakerActivity`. Vous pouvez appeler ces méthodes avant le démarrage du pipeline et depuis n'importe quel thread. En mode Tracks, elles lèvent `InvalidOperationException`.

```csharp
var settings = new NvidiaActiveSpeakerDetectionSettings(new NvidiaActiveSpeakerAudioInput(0))
{
    Mode = NvidiaActiveSpeakerDetectionMode.Mixed
};

// Les intervenants 0 et 1 de la diarisation signalent les ID audio 0 et 1.
settings.SpeakerAudioIds[0] = 0;
settings.SpeakerAudioIds[1] = 1;

var detector = new NvidiaActiveSpeakerDetectionBlock(settings);
detector.SetSpeakerTimeline(segments);

pipeline.Connect(source.VideoOutput, detector.Input);
pipeline.Connect(source.AudioOutput, detector.AudioInput);
pipeline.Connect(detector.Output, videoRenderer.Input);
pipeline.Connect(detector.AudioOutput, audioRenderer.Input);
```

`segments` est une liste de `SpeakerSegment`, par exemple la chronologie que renvoie un `SpeakerDiarizationBlock` après une première passe sur le fichier.

## Retenir la vidéo

Avec `HoldVideo` (la valeur par défaut), les images attendent environ trois secondes leurs résultats. Les sorties audio sont retenues aussi longtemps : l'image et le son restent synchronisés et chaque événement `SpeakerDetected` arrive avec son image.

Avec `HoldVideo = false`, les images passent tout de suite et les résultats suivent environ trois secondes plus tard. `Timestamp` indique toujours l'image à laquelle chaque résultat appartient. Utilisez ce réglage quand seuls les événements vous intéressent et que le retard compte, par exemple pour changer de caméra dans une production en direct qui ajoute son propre retard. La superposition exige `HoldVideo`.

#### Informations sur le bloc

Nom : NvidiaActiveSpeakerDetectionBlock.

| Direction de la broche | Type de média | Nombre de broches |
| --- | :---: | :---: |
| Entrée vidéo | Vidéo non compressée | 1 |
| Sortie vidéo | Vidéo non compressée | 1 |
| Entrée audio | Audio non compressé | De 1 à 5, une par entrée de `Inputs` |
| Sortie audio | Audio non compressé, l'entrée transmise | Une par entrée audio |

## VideoCaptureCoreX

`VideoCaptureCoreX` accepte le bloc dans ses chaînes vidéo et audio. La source audio de la capture devient la première entrée audio : configurez donc une entrée en mode Tracks :

```csharp
var block = new NvidiaActiveSpeakerDetectionBlock(
    new NvidiaActiveSpeakerDetectionSettings(new NvidiaActiveSpeakerAudioInput(0)) { DrawOverlay = true });
block.SpeakerDetected += (s, e) => Debug.WriteLine($"{e.Timestamp}: {e.Faces.Count(f => f.IsSpeaking)} speaking");

capture.Video_Processing_AddBlock(block);
capture.Audio_Processing_AddBlock(block);

await capture.StartAsync();
```

Ajoutez le bloc aux deux chaînes. S'il n'est que dans une seule, s'il a plus d'une entrée audio ou si la capture n'a pas de source vidéo ou audio, `StartAsync` échoue avec une erreur qui précise laquelle. `MediaPlayerCoreX` n'accepte pas le bloc.

## Dépannage

- Exécutez d'abord `CheckAvailability`. Son message indique le dossier examiné et ce qui y manque.
- Le pipeline échoue au démarrage avec un message qui cite `VideoRateBlock` : la fréquence d'images de la source est variable, ou constante mais inférieure à 1 fps ou supérieure à 120 fps. Placez avant le bloc un `VideoRateBlock` avec une fréquence dans cette plage.
- Le pipeline échoue au démarrage avec un message qui donne la taille de la vidéo : le bloc accepte de 360x360 à 3840x2160. Placez un `VideoResizeBlock` avant lui.
- Le pipeline ne démarre pas ou se bloque : connectez toutes les sorties audio du bloc.
- Aucun visage ne reçoit d'ID audio : la bouche de l'intervenant doit être visible et l'audio synchronisé avec la vidéo. En mode Tracks, chaque piste devrait porter un seul intervenant. Pour des pistes avec du bruit de fond, essayez `VoiceActivityFilter.SilentTracks`.
- Le mode Mixed n'affiche rien : les images attendent l'activité des intervenants. Appelez `CompleteSpeakerActivity` ou fournissez toute la chronologie avec `SetSpeakerTimeline`.
- Les erreurs pendant l'exécution, comme la perte du GPU, arrivent à l'événement `OnError` du pipeline avec le texte d'erreur de NVIDIA.

La NVIDIA Active Speaker Detection Demo des exemples WPF de Media Blocks SDK montre qui parle. Elle accepte une caméra et un microphone, un fichier avec un fichier audio par intervenant, ou un fichier avec son audio mixé et une diarisation.

## Plateformes

Windows x64 et Linux x64 avec un GPU NVIDIA RTX.
