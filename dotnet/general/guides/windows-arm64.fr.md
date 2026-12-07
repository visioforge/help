---
title: Exécuter le SDK .NET nativement sous Windows ARM64
description: Compilez une application native Windows on Arm avec Media Blocks SDK .NET — les paquets d'exécution ARM64 et les pièges d'empaquetage de Smart App Control.
sidebar_label: Windows sur ARM64
tags:
  - Media Blocks SDK
  - .NET
  - Windows
  - ARM64
  - WinForms
  - GStreamer
  - NuGet
  - Deployment
primary_api_classes:
  - MediaBlocksPipeline
  - UniversalSourceBlock
  - VideoRendererBlock
---

# Exécuter le SDK .NET nativement sous Windows ARM64

[Media Blocks SDK .NET](https://www.visioforge.com/media-blocks-sdk){ .md-button .md-button--primary target="_blank" }

Sur une machine Windows on Arm, une compilation x64 de votre application s'exécute en émulation. Media
Blocks SDK .NET peut aussi s'exécuter comme processus ARM64 natif : c'est plus rapide et cela utilise les
bibliothèques ARM64 de la machine. Cette page indique ce qu'il faut régler dans le fichier de projet,
quels paquets référencer, et où se trouvent les deux problèmes connus.

## Ce qui s'exécute nativement

| Moteur | Dans un processus ARM64 natif |
|---|---|
| Media Blocks SDK .NET (`MediaBlocksPipeline`) | Oui. GStreamer, les plugins de codecs, le moteur de rendu vidéo et les décodeurs de fichiers sont ARM64. |
| `VideoCaptureCoreX`, `VideoEditCoreX`, `MediaPlayerCoreX` | Oui. |
| `VideoCaptureCore`, `VideoEditCore`, `MediaPlayerCore` (DirectShow) | En partie. `VisioForge.DotNet.Core.Redist.Base.arm64` contient les filtres de base, les effets vidéo, l'améliorateur audio, les mélangeurs vidéo et audio, le moteur de rendu audio WASAPI, la source audio ASIO, la capture d'écran Desktop Duplication et le pont GMF de la capture séparée ; `Redist.MP4.arm64` les sorties MP4, MPEG-TS, MKV et HLS avec les encodeurs H.264/H.265 de Media Foundation ; `Redist.FFMPEG.arm64` le filtre FFMPEG Source, les décodeurs vidéo et audio FFMPEG et l'exécutable FFmpeg de `FFMPEGEXEOutput`, si bien que `MediaPlayerCore` lit les fichiers en natif avec `MediaPlayerSourceMode.FFMPEG`. Les composants de la liste ci-dessous n'ont pas de version ARM64. |

NDI et les SDK de caméras Basler, Allied Vision et Spinnaker n'ont pas de version ARM64, et leurs
blocs signalent une erreur dans un processus ARM64. Les caméras GenICam et RealSense et les blocs
ElevenLabs fonctionnent nativement avec `VisioForge.CrossPlatform.GenICam.Windows.arm64`,
`VisioForge.CrossPlatform.RealSense.Windows.arm64` et `VisioForge.CrossPlatform.ElevenLabs.Windows.arm64`.
L'effet audio Csound (`CsoundAudioEffect`, `CsoundFilterBlock`) fonctionne lui aussi nativement : son plugin
et le runtime Csound 7 sont fournis dans `VisioForge.CrossPlatform.Core.Windows.Adds.arm64`.

## Composants des moteurs classiques sans version ARM64

Un processus ARM64 natif ne peut pas charger un filtre DirectShow x64. Ces composants des moteurs
classiques n'ont pas de version ARM64 :

| Composant | Fonction et moteur |
|---|---|
| Decklink Source | Capture Decklink dans `VideoCaptureCore`. |
| What You Hear Source | Capture de l'audio du système dans `VideoCaptureCore`. |
| MJPEG Decoder | Le repli pour les caméras MJPEG quand les décodeurs FFMPEG sont absents, dans `VideoCaptureCore` ; avec `Redist.FFMPEG.arm64`, les caméras MJPEG fonctionnent en natif. |
| Matroska Muxer | La sortie MKV héritée, `MKVv1Output`, dans `VideoCaptureCore`. |
| VSFilter | Sous-titres externes dans `MediaPlayerCore`. |
| Memory Source | Lecture d'un flux en mémoire via un splitter personnalisé dans `MediaPlayerCore` ; sans splitter personnalisé, la source FFMPEG le lit en natif. |
| Audio Tempo | Le réglage du tempo audio, de 0,5× à 4×, dans `MediaPlayerCore`. |
| Network Streamer et RTSP Sink | Le streaming `NetworkStreamingFormat.External` dans `VideoCaptureCore` et `VideoEditCore`. Dans `VideoCaptureCore`, un `FFMPEGEXEOutput` avec `UsePipe = false`, pour l'enregistrement ou pour le streaming réseau `*_FFMPEG_EXE` ; FFmpeg.exe en mode pipe (`UsePipe = true`, la valeur par défaut) fonctionne en natif avec le FFmpeg.exe ARM64 de `Redist.FFMPEG.arm64`. Le `UsePipe` qui compte pour le streaming est celui de `Output_Format` quand c'est un `FFMPEGEXEOutput` en mode `VideoCapture`, `IPCapture`, `PushSourceCapture`, `CustomCapture` ou `DecklinkSourceCapture` (un seul FFmpeg.exe enregistre et diffuse) ; sinon, celui de `Network_Streaming_Output`. Dans `VideoEditCore`, le streaming réseau `UDP_FFMPEG_EXE`, `RTMP_FFMPEG_EXE` et `RTSP_FFMPEG_EXE` en aperçu, qui n'utilise jamais de pipe ; son enregistrement par FFmpeg.exe utilise toujours un pipe et fonctionne en natif. La sortie RTSP (`NetworkStreamingFormat.RTSP_H264_AAC_SW`) a aussi besoin des encodeurs H.264 et AAC de la sortie MP4 héritée et n'est pas disponible sous ARM64 ; `RTSPServerOutput` dans `VideoCaptureCoreX` et `RTSPServerBlock` dans Media Blocks SDK .NET diffusent le RTSP en natif. |
| Encryptor et Decryptor v8 et v9 | Lecture de fichiers chiffrés dans `MediaPlayerCore` ; enregistrement chiffré dans `VideoCaptureCore` et `VideoEditCore`. |
| FFMPEG Encoder | Sortie FFmpeg, `FFMPEGOutput`, et les sorties WebM, FLAC, Ogg Vorbis et Speex, dans `VideoCaptureCore` et `VideoEditCore`. |
| LAV Filters | Décodage via les filtres LAV que vous désignez vous-même avec `Custom_Splitter` ou `Custom_Video_Decoder` dans `MediaPlayerCore`. |
| Encodeurs et muxers DirectShow hérités | La sortie MP4 héritée, `MP4Output`, avec ses encodeurs H.264, AAC et NVENC, dans `VideoCaptureCore` et `VideoEditCore`. |

Le pont GMF a une version ARM64 dans `Redist.Base.arm64`, que charge la capture séparée. La capture de tuner TV (BDA) dans `VideoCaptureCore`, et la capture séparée sans le redist activé (`CustomRedist`), créent le pont par son enregistrement COM : elles ne sont donc pas prises en charge dans un processus ARM64.

Le mode source `FFMPEG` de `MediaPlayerCore` et `IPSourceEngine.Auto_FFMPEG`, qui remplacent les
modes LAV et GPU et `Auto_LAV` supprimés, lisent via la source FFMPEG : ils fonctionnent donc en ARM64. Une application qui a besoin
d'une autre fonction de la liste se compile en x64 et s'exécute en émulation sous Windows on Arm.

Une application ARM64 native prend les bibliothèques natives du SDK dans les paquets NuGet ; il
n'existe pas d'installateur redistribuable ARM64. Sur un PC où le SDK est installé par son programme d'installation, celui-ci
ajoute son dossier FFmpeg ARM64 au PATH : `FFMPEGEXEOutput` dans une application ARM64 native sans
`Redist.FFMPEG.arm64` ni `Redist.FFMPEG.x64` exécute donc le `vfffmpeg_arm64.exe` installé (redémarrez Visual Studio ou le
terminal après l'installation pour que l'application reçoive le nouveau PATH) ; une application qui livre
`Redist.FFMPEG.x64` continue d'exécuter sa propre version x64 sous émulation. Les PC sur lesquels vous déployez l'application n'ont pas ce programme d'installation : livrez
`Redist.FFMPEG.arm64` avec l'application.

## Applications .NET Framework

Les moteurs classiques ne s'exécutent nativement en ARM64 que dans une application compilée pour .NET 8
ou ultérieur. La version .NET Framework du SDK ne peut pas charger les bibliothèques ARM64 VisioForge_MFP,
VisioForge_MFPX, VisioForge_DXP, VisioForge_MFT et MediaInfo : une application .NET Framework avec
`VideoCaptureCore`, `MediaPlayerCore` ou `VideoEditCore` s'exécute donc comme processus x64 sous Windows on Arm.

- Compilez l'application en x64, ou en AnyCPU avec **Préférer 32 bits** désactivé. Windows 11 on Arm
  exécute une telle application en émulation x64, même si elle cible .NET Framework 4.8.1 : elle charge
  donc les bibliothèques natives x64. Les projets exécutables AnyCPU classiques ont **Préférer 32 bits**
  activé par défaut : désactivez-le.
- Référencez les paquets redistribuables `.x64`, comme sur une machine x64.
- Ne réglez pas `PlatformTarget` sur `ARM64` ni `PreferNativeArm64` sur `true` dans un projet .NET Framework,
  et ne listez pas `arm64` dans `supportedArchitectures` d'un manifeste d'application que vous écrivez vous-même
  (`PreferNativeArm64` écrit cette entrée). L'application démarre alors
  comme processus ARM64 natif et le moteur journalise à son démarrage une erreur qui renvoie à cette section.
  Un simple aperçu de la caméra et la lecture FFMPEG peuvent quand même démarrer, mais toute fonction qui
  utilise l'une de ces bibliothèques échoue : par exemple, `VideoEditCore` ne trouve aucun flux vidéo dans ses
  fichiers d'entrée, et les appels à ces bibliothèques lèvent `DllNotFoundException` (`BadImageFormatException`
  lorsqu'une copie x64 de l'une d'elles se trouve dans le dossier de l'application).

## Réglages du projet

```xml
<PropertyGroup>
  <TargetFramework>net10.0-windows</TargetFramework>
  <PlatformTarget>ARM64</PlatformTarget>
  <RuntimeIdentifier>win-arm64</RuntimeIdentifier>
</PropertyGroup>

<ItemGroup>
  <PackageReference Include="VisioForge.DotNet.MediaBlocks" Version="2026.*" />
  <PackageReference Include="VisioForge.CrossPlatform.Core.Windows.arm64" Version="2026.*" />
  <PackageReference Include="VisioForge.CrossPlatform.Libav.Windows.arm64" Version="2026.*" />
</ItemGroup>
```

`PlatformTarget` et les paquets doivent concorder. Avec `PlatformTarget` à `x64` et les paquets ARM64
référencés, l'application est quand même compilée comme processus x64, s'exécute en émulation et tente
de charger les bibliothèques natives x64.

`VisioForge.DotNet.MediaBlocks` est le même paquet managé pour toutes les architectures ; seuls les
paquets d'exécution natifs changent. `Core.Windows.arm64` contient l'exécution GStreamer. `Libav.Windows.arm64` contient les plugins FFmpeg
(`gstlibav`) qui décodent H.264, HEVC et les autres formats courants via la source fichier ; le paquet
Core ne les inclut pas. N'ajoutez `VisioForge.CrossPlatform.Core.Windows.Adds.arm64` que pour les
plugins optionnels qu'il contient, comme vous le feriez en x64.

Compilez et publiez sur n'importe quelle machine, y compris une x64 :

```powershell
dotnet build -c Release -r win-arm64
dotnet publish -c Release -r win-arm64
```

Le dossier de sortie contient le même sous-dossier `arm64` avec l'exécution native que la compilation
x64 place dans `x64` ; aucune étape de copie supplémentaire n'est nécessaire.

Ce dossier contient aussi le runtime Microsoft Visual C++ dont les binaires ARM64 ont besoin
(`vcruntime140.dll`, `msvcp140.dll`, `concrt140.dll`), comme les paquets x64, la machine cible n'a donc
pas besoin du Visual C++ ARM64 Redistributable. Les anciens paquets ARM64 ne le contenaient pas, et sur une
machine sans ce redistribuable GStreamer pouvait ne pas se charger. Mettez les paquets ARM64 à jour vers la
version actuelle, ou installez le Microsoft Visual C++ Redistributable pour ARM64 le plus récent.

## Problèmes connus

**Sortie de publication en double (`NETSDK1152`).** Les anciens paquets ARM64 livraient les DLL FFmpeg à
la fois dans `Core.Windows.arm64` et dans `Libav.Windows.arm64`. `dotnet build` passait, et
`dotnet publish -r win-arm64` échouait avec *Found multiple publish output files with the same relative
path*. C'est corrigé dans les paquets actuels : gardez les deux références sur une version 2026 à jour
et la publication fonctionne.

**Smart App Control.** Sur une installation propre de Windows 11 Arm, Smart App Control refuse de charger
tout binaire non signé avec Authenticode. Les fichiers des paquets VisioForge publiés sont signés ; l'EXE de
votre application ne l'est pas, sauf si vous le signez, et Smart App Control le bloque, donc l'application
ne démarre pas. Si vous compilez le SDK depuis les sources, ses assemblys ne sont pas signés non plus et le
SDK signale un « module introuvable » silencieux. Signez l'EXE et les DLL que vous distribuez, ou
développez sur une machine où Smart App Control est désactivé ou en mode évaluation.

## Exemple complet

**[ARM64 Player Demo](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Blocks%20SDK/WinForms/CSharp/ARM64%20Player%20Demo)**
est une application WinForms qui lit un fichier dans un aperçu en direct et affiche l'architecture du
processus, pour que l'on voie qu'elle s'exécute bien en `Arm64`. Son fichier de projet, ce sont les
réglages ci-dessus plus les paquets d'exécution ARM64, et son readme détaille les différences ARM64.
