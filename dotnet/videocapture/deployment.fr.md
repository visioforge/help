---
title: Déployer une app Video Capture en .NET — NuGet et redists
description: Déployez le VisioForge Video Capture SDK via NuGet, installateur silencieux ou DLL manuel. Guide x86/x64 et moteur X multiplateforme.
tags:
  - Video Capture SDK
  - .NET
  - DirectShow
  - VideoCaptureCoreX
  - Windows
  - macOS
  - Linux
  - Android
  - iOS
  - Capture
  - Streaming
  - Encoding
  - IP Camera
  - Screen Capture
  - MP4
  - WebM
  - OGG
  - FLAC
  - NuGet

---

# Guide complet de déploiement pour Video Capture SDK .NET

[Video Capture SDK .NET](https://www.visioforge.com/video-capture-sdk-net){ .md-button .md-button--primary target="_blank" }

Lors du déploiement du Video Capture SDK .NET vers des systèmes où le SDK n'est pas pré-installé, le déploiement correct des composants est essentiel au bon fonctionnement. Pour les applications AnyCPU, les redistribuables x86 et x64 doivent être déployés afin d'assurer la compatibilité avec différentes architectures système.

## Vue d'ensemble des options de moteur

### Moteur VideoCaptureCoreX (compatibilité multiplateforme)

Pour les scénarios de déploiement multiplateforme, consultez notre [guide de déploiement complet](../deployment-x/index.md) qui détaille les exigences spécifiques à chaque plateforme et les options de configuration.

### Moteur VideoCaptureCore (plateforme Windows)

Le moteur VideoCaptureCore est optimisé spécifiquement pour les environnements Windows et offre plusieurs approches de déploiement en fonction des besoins de votre application et des contraintes de l'environnement cible.

## Méthodes de déploiement

Déployez les filtres fournis avec votre version du SDK, depuis ses paquets ou installateurs redistribuables. Avec un filtre d'une autre version, le SDK affiche le filigrane d'essai ou un message d'essai, même avec une licence valide.

### Distribution par paquets NuGet (sans privilèges administrateur)

L'approche par paquets NuGet propose une méthode de déploiement simplifiée qui ne nécessite pas de privilèges administrateur, ce qui la rend idéale pour les environnements restreints ou pour le déploiement vers plusieurs systèmes sans accès élevé.

Ajoutez les paquets NuGet requis à votre projet d'application : après la compilation, les fichiers redistribuables nécessaires seront automatiquement inclus dans le dossier de votre application. Cette méthode simplifie la gestion des dépendances tout en garantissant la disponibilité de tous les composants requis.

#### Paquets NuGet essentiels

**Composants de base (obligatoires) :**

- Paquet de base du SDK : [x86](https://www.nuget.org/packages/VisioForge.DotNet.Core.Redist.Base.x86) | [x64](https://www.nuget.org/packages/VisioForge.DotNet.Core.Redist.Base.x64) | [ARM64](https://www.nuget.org/packages/VisioForge.DotNet.Core.Redist.Base.arm64) (.NET 5 ou ultérieur)
- Video Capture SDK : [x86](https://www.nuget.org/packages/VisioForge.DotNet.Core.Redist.VideoCapture.x86) | [x64](https://www.nuget.org/packages/VisioForge.DotNet.Core.Redist.VideoCapture.x64) | ARM64 : pas encore disponible

**Paquets spécifiques à certaines fonctionnalités :**

- Intégration FFMPEG (caméras IP avec le moteur par défaut `Auto_FFMPEG`, formats de caméra H.264, sortie fichier y compris `WebMOutput`, `FLACOutput`, `OGGVorbisOutput` et `SpeexOutput`, et streaming réseau) : [x86](https://www.nuget.org/packages/VisioForge.DotNet.Core.Redist.FFMPEG.x86) | [x64](https://www.nuget.org/packages/VisioForge.DotNet.Core.Redist.FFMPEG.x64)
- Prise en charge de la sortie MP4 : [x86](https://www.nuget.org/packages/VisioForge.DotNet.Core.Redist.MP4.x86) | [x64](https://www.nuget.org/packages/VisioForge.DotNet.Core.Redist.MP4.x64) | [ARM64](https://www.nuget.org/packages/VisioForge.DotNet.Core.Redist.MP4.arm64) (`MP4HWOutput` et les autres sorties Media Foundation avec les encodeurs Microsoft, ainsi que la source RTSP à faible latence)
- Intégration source VLC (pour les sources fichier / caméra IP) : [x86](https://www.nuget.org/packages/VisioForge.DotNet.Core.Redist.VLC.x86) | [x64](https://www.nuget.org/packages/VisioForge.DotNet.Core.Redist.VLC.x64) | [ARM64](https://www.nuget.org/packages/VisioForge.DotNet.Core.Redist.VLC.arm64)
- Sortie WebM, FLAC, Ogg Vorbis et Speex : le paquet FFMPEG ci-dessus, dans les applications x86 et x64. Les paquets WebM et XIPH ne sont pas nécessaires et ne sont plus mis à jour : supprimez-les du projet lors de la mise à jour du SDK ; ils imposent une version plus ancienne de `VisioForge.DotNet.Core.Redist.Base.x86`/`.x64` et NuGet signale un conflit de versions.
- Prise en charge de la caméra virtuelle : [x86](https://www.nuget.org/packages/VisioForge.DotNet.Core.Redist.VirtualCamera.x86) | [x64](https://www.nuget.org/packages/VisioForge.DotNet.Core.Redist.VirtualCamera.x64) | [ARM64](https://www.nuget.org/packages/VisioForge.DotNet.Core.Redist.VirtualCamera.arm64)

> **Windows ARM64 :** la plupart des filtres DirectShow des moteurs classiques n'ont pas encore de version ARM64. Une application exécutée en tant que processus ARM64 ne peut pas les charger. Les applications AnyCPU s'y exécutent généralement aussi en ARM64. Sous Windows ARM64, utilisez `VideoCaptureCoreX` ou Media Blocks SDK .NET, ou compilez l'application pour x64 (`PlatformTarget` défini sur `x64` ; elle s'exécute alors en émulation).

> **Note :** lorsque vous utilisez le paquet Virtual Camera, l'enregistrement supplémentaire des fichiers de caméra est requis tel que décrit dans la section Installation manuelle si vous souhaitez que la caméra virtuelle soit accessible depuis des applications externes. Sous Windows ARM64, les versions x64 et ARM64 partagent un même enregistrement : enregistrez la version qui correspond aux applications qui utiliseront la caméra, car la dernière enregistrée remplace l'autre.

### Déploiement par installateur silencieux (privilèges administrateur requis)

Pour les scénarios où l'accès administrateur est disponible, les installateurs silencieux offrent une approche de déploiement simplifiée qui gère automatiquement l'enregistrement des composants.

**Composants de base :**

- Paquet de base (obligatoire) : [x86](https://files.visioforge.com/redists_net/redist_dotnet_base_x86.exe) | [x64](https://files.visioforge.com/redists_net/redist_dotnet_base_x64.exe)
- Assemblies .NET : peuvent être installés dans le Global Assembly Cache (GAC) ou utilisés depuis un dossier local

**Installateurs spécifiques à certaines fonctionnalités :**

- Intégration FFMPEG : [x86](https://files.visioforge.com/redists_net/redist_dotnet_ffmpeg_x86.exe) | [x64](https://files.visioforge.com/redists_net/redist_dotnet_ffmpeg_x64.exe)
- Prise en charge de la sortie MP4 : [x86](https://files.visioforge.com/redists_net/redist_dotnet_mp4_x86.exe) | [x64](https://files.visioforge.com/redists_net/redist_dotnet_mp4_x64.exe)
- Intégration source VLC : [x86](https://files.visioforge.com/redists_net/redist_dotnet_vlc_x86.exe) | [x64](https://files.visioforge.com/redists_net/redist_dotnet_vlc_x64.exe)
    - Les programmes d'installation x86 et x64 s'installent côte à côte. Sur un ordinateur où un ancien programme d'installation x64 a été exécuté après le x86, les fichiers x64 ont été placés dans le dossier x86 : installez le nouveau programme d'installation x64, puis exécutez le programme d'installation x86, même s'il est déjà installé (il restaure les fichiers x86 sans afficher de fenêtre).
- La sortie WebM, FLAC, Ogg Vorbis et Speex n'a besoin que de l'installateur FFMPEG.

> **Note de désinstallation :** pour supprimer le paquet, exécutez l'exécutable d'installation avec les privilèges administrateur en utilisant le paramètre `/x //`.

### Processus d'installation manuelle

Pour un contrôle complet sur le processus de déploiement ou dans les environnements avec des exigences spécifiques, l'installation manuelle offre la plus grande flexibilité :

1. **Dépendances d'exécution :** installez ou copiez les DLL d'exécution VC++ 2022 (v143) (x86/x64) et OpenMP. Avec des droits administrateur, utilisez les redists exe ou les modules MSM ; sinon, copiez-les directement dans le dossier de l'application.

2. **Composants de base :** copiez les DLL `VisioForge_MFP`/`VisioForge_MFPX` (ou versions x64) du dossier `Redist\Filters` vers le répertoire de votre application.

3. **Assemblies .NET :** copiez les assemblies dans le dossier de votre application ou installez-les dans le GAC.

4. **Filtres DirectShow :** copiez les filtres DirectShow du SDK soit dans le dossier de votre application, soit dans un dossier redist dédié (configuré via la propriété `CustomRedist_Path`).

5. **Configuration :** appelez la méthode `CustomRedist_Enable(true)` dans l'événement Load de la fenêtre.

6. **Gestion de l'architecture :** pour les DLL FFmpeg du redist FFMPEG (qui utilisent des noms identiques pour les versions x64 et x86), utilisez des dossiers redist distincts pour chaque architecture.

7. **Configuration du chemin :** si votre exécutable d'application réside dans un emplacement différent, ajoutez le dossier des filtres à la variable d'environnement système `PATH`.

#### Composants de base

**Fonctionnalités de base :**

- Filtres de base : VisioForge_BaseFilters.ax / VisioForge_BaseFilters_x64.ax
- Effets vidéo : VisioForge_Video_Effects_Pro.ax / VisioForge_Video_Effects_Pro_x64.ax
- Traitement audio : VisioForge_MP3_Splitter.ax / VisioForge_MP3_Splitter_x64.ax, VisioForge_Audio_Mixer.ax / VisioForge_Audio_Mixer_x64.ax
- Pont audio et vidéo (sources de caméra IP VLC et FFmpeg avec `ForcedFramerate`, sortie MP4 avec `UseSpecialSyncMode`, capture séparée avec `SeparateCapture_GMFMode` désactivé) : VisioForge_Bridge_Audio.ax / VisioForge_Bridge_Audio_x64.ax, VisioForge_Bridge_Video.ax / VisioForge_Bridge_Video_x64.ax ; sous Windows ARM64, où les sources VLC et FFmpeg et la capture séparée les utilisent, VisioForge_Bridge_Audio_arm64.ax, VisioForge_Bridge_Video_arm64.ax dans le dossier `arm64` de l'application. Le pont vidéo a aussi besoin de la DLL `VisioForge_MFPX` de son architecture et, en x64, de `vcomp140.dll` du dossier `Redist\Filters`
- Pont GMF (capture séparée avec `SeparateCapture_GMFMode` activé, la valeur par défaut) : GMFBridge.ax / GMFBridge_x64.ax ; sous Windows ARM64, GMFBridge_arm64.ax dans le dossier `arm64` de l'application

**Effets audio hérités :**

- VisioForge_Audio_Effects_4.ax / VisioForge_Audio_Effects_4_x64.ax

#### Composants spécifiques à certains formats

**Sortie MP3 :**

- VisioForge_LAME.ax / VisioForge_LAME_x64.ax

**Sortie MP4/M4A :**

- Version héritée (capture H.264 directe depuis les périphériques Sensoray) : VisioForge_MP4_Muxer.ax, VisioForge_AAC_Encoder_v10.ax avec bibliothèques de support
- Version 10 : VisioForge_AAC_Encoder_v10.ax, VisioForge_H264_Encoder.ax, VisioForge_MP4_Muxer_v10.ax avec bibliothèques de support
- Version 11 / Encodage matériel : VisioForge_MFT.dll, VisioForge_MF_Mux.ax (avec variantes x64) ; sous Windows ARM64, VisioForge_MFT_ARM64.dll et VisioForge_MF_Mux_ARM64.ax dans le dossier `arm64` de l'application, sans les encodeurs Intel Quick Sync et NVIDIA

**Sortie WebM :**

- Les fichiers de FFMPEG Encoder indiqués sous Intégration FFMPEG plus bas
- Amélioration audio : VisioForge_Audio_Enhancer.ax / VisioForge_Audio_Enhancer_x64.ax

**Sortie FLAC, Ogg Vorbis et Speex :**

- Les fichiers de FFMPEG Encoder indiqués sous Intégration FFMPEG plus bas

#### Composants de streaming et de sources

**Streaming RTSP :**

- VisioForge_RTSP_Sink.ax / VisioForge_RTSP_Sink_x64.ax
- Filtres MP4 (à l'exception du multiplexeur)

**Intégration source VLC :**

- VisioForge_VLC_Source.ax / VisioForge_VLC_Source_x64.ax
- Nécessite de copier tous les fichiers du dossier Redist\VLC, l'enregistrement COM et la configuration appropriée des variables d'environnement

**Intégration FFMPEG :**

- VisioForge_FFMPEG_Source.ax / VisioForge_FFMPEG_Source_x64.ax ; sous Windows ARM64, VisioForge_FFMPEG_Source_ARM64.ax dans le dossier `arm64` de l'application
- VisioForge_FFMPEG_Encoder.ax / VisioForge_FFMPEG_Encoder_x64.ax pour la sortie fichier avec [`FFMPEGOutput`](../general/output-formats/ffmpeg.md), `WebMOutput`, `FLACOutput`, `OGGVorbisOutput` et `SpeexOutput`
- Nécessite tous les fichiers du dossier Redist\FFMPEG (Redist\FFMPEG\arm64 pour ARM64) et la mise à jour de la variable PATH
- Le setup du SDK installe les fichiers `.ax` x86 et x64 de FFMPEG Source une seule fois pour tous les produits VisioForge, dans `Program Files\Common Files\VisioForge\FFMPEG Source 2026.12\x64` et `Program Files (x86)\Common Files\VisioForge\FFMPEG Source 2026.12\x86` (`Program Files\Common Files\VisioForge\FFMPEG Source 2026.12\x86` sous Windows 32 bits), et non dans Redist\FFMPEG (celui d'ARM64 reste dans Redist\FFMPEG\arm64) : copiez-les depuis ces dossiers ou prenez-les dans le paquet NuGet `VisioForge.DotNet.Core.Redist.FFMPEG.<arch>`

**Prise en charge des sources RTSP/RTMP/HTTP :**

- VisioForge_RTSP_Source.ax, VisioForge_RTSP_Source_Live555.ax
- Nécessite FFMPEG ou VLC

#### Composants spécialisés

**Capture d'écran :**

- VisioForge_Screen_Capture_DD.ax / VisioForge_Screen_Capture_DD_x64.ax

**Capture audio :**

- VisioForge_WhatYouHear_Source.ax / VisioForge_WhatYouHear_Source_x64.ax
- VisioForge_ASIO_Source.ax / VisioForge_ASIO_Source_x64.ax (périphériques ASIO)

**Caméras MJPEG :**

- VisioForge_MJPEGDec.ax / VisioForge_MJPEGDec_x64.ax

**Caméra virtuelle :**

- VisioForge_Virtual_Camera.ax / VisioForge_Virtual_Camera_x64.ax
- VisioForge_Virtual_Audio_Card.ax / VisioForge_Virtual_Audio_Card_x64.ax
- Windows ARM64 : VisioForge_Virtual_Camera_arm64.ax et VisioForge_Virtual_Audio_Card_arm64.ax, dans le dossier `arm64` de l'application

**Traitement vidéo :**

- Push Source : VisioForge_Push_Video_Source.ax / VisioForge_Push_Video_Source_x64.ax
- Streaming réseau : VisioForge_Network_Streamer_Audio.ax, VisioForge_Network_Streamer_Video.ax
- Chiffrement vidéo : plusieurs composants incluant déchiffreurs, encodeurs et bibliothèques de support
- Image dans l'image : VisioForge_Video_Mixer.ax / VisioForge_Video_Mixer_x64.ax

#### Enregistrement des filtres

Pour l'enregistrement COM de tous les filtres DirectShow dans un dossier spécifique, vous pouvez déployer l'utilitaire `reg_special.exe` du SDK dans le répertoire des filtres et l'exécuter avec les privilèges administrateur pour automatiser le processus d'enregistrement.
