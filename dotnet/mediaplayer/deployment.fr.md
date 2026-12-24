---
title: Déployer le lecteur vidéo .NET — paquets NuGet et runtime
description: Configurez les paquets NuGet et les dépendances runtime pour les apps VisioForge Media Player SDK .NET sur Windows et environnements multiplateformes.
tags:
  - Media Player SDK
  - .NET
  - DirectShow
  - MediaPlayerCoreX
  - Windows
  - macOS
  - Linux
  - Android
  - iOS
  - Playback
  - Streaming
  - Decoding
  - IP Camera
  - MP4
  - WebM
  - OGG
  - FLAC
  - Vorbis
  - NuGet

---

# Guide de déploiement de Media Player SDK .NET

[Media Player SDK .NET](https://www.visioforge.com/media-player-sdk-net){ .md-button .md-button--primary target="_blank" }

Ce guide complet couvre tous les scénarios de déploiement pour le Media Player SDK .NET, garantissant que vos applications fonctionnent correctement dans différents environnements. Que vous développiez des applications multiplateformes ou des solutions spécifiques à Windows, ce guide fournit les étapes nécessaires à un déploiement réussi.

## Vue d'ensemble des types de moteur

Le Media Player SDK .NET offre deux types principaux de moteur, chacun conçu pour des scénarios de déploiement spécifiques :

### Moteur MediaPlayerCoreX (multiplateforme)

MediaPlayerCoreX est notre solution multiplateforme qui fonctionne sur plusieurs systèmes d'exploitation. Pour des instructions de déploiement détaillées propres à ce moteur, consultez le [Guide de déploiement multiplateforme](../deployment-x/index.md) principal.

### Moteur MediaPlayerCore (Windows uniquement)

Le moteur MediaPlayerCore est optimisé spécifiquement pour les environnements Windows. Lors du déploiement d'applications qui utilisent ce moteur sur des ordinateurs sans le SDK préinstallé, vous devez inclure les composants SDK nécessaires avec votre application.

> **Important** : pour les applications AnyCPU, vous devez déployer à la fois les redistribuables x86 et x64 pour garantir la compatibilité entre les différentes architectures système.

## Options de déploiement

Déployez les filtres fournis avec votre version du SDK, depuis ses paquets ou installateurs redistribuables. Avec un filtre d'une autre version, le SDK affiche le filigrane d'essai ou un message d'essai, même avec une licence valide.

Il existe trois méthodes principales pour déployer les composants Media Player SDK .NET :

1. Utilisation des paquets NuGet (recommandé pour la plupart des scénarios)
2. Utilisation des programmes d'installation silencieux automatiques (nécessite des privilèges administratifs)
3. Installation manuelle (pour un contrôle total du processus de déploiement)

## Déploiement par paquets NuGet

Les paquets NuGet fournissent la méthode de déploiement la plus simple, gérant automatiquement l'inclusion des fichiers nécessaires dans le dossier de votre application durant le processus de build.

### Paquets NuGet requis

#### Paquets principaux (toujours requis)

* **Paquet de base du SDK** :
  * [Version x86](https://www.nuget.org/packages/VisioForge.DotNet.Core.Redist.Base.x86/)
  * [Version x64](https://www.nuget.org/packages/VisioForge.DotNet.Core.Redist.Base.x64/)
  * [Version ARM64](https://www.nuget.org/packages/VisioForge.DotNet.Core.Redist.Base.arm64/) (.NET 5 ou ultérieur)
* **Paquet Media Player SDK** :
  * [Version x86](https://www.nuget.org/packages/VisioForge.DotNet.Core.Redist.MediaPlayer.x86/)
  * [Version x64](https://www.nuget.org/packages/VisioForge.DotNet.Core.Redist.MediaPlayer.x64/)
  * ARM64 : pas encore disponible. Une application ARM64 lit en `MediaPlayerSourceMode.FFMPEG` avec le paquet de base ARM64 et [`VisioForge.DotNet.Core.Redist.FFMPEG.arm64`](https://www.nuget.org/packages/VisioForge.DotNet.Core.Redist.FFMPEG.arm64/) à la place

#### Paquets propres aux fonctionnalités (ajouter selon les besoins)

##### Prise en charge des formats multimédias

* **Paquet FFMPEG** (le mode source par défaut `FFMPEG` : fichiers, flux réseau, flux en mémoire, Blu-ray, miniatures et capture d'images) :
  * [Version x86](https://www.nuget.org/packages/VisioForge.DotNet.Core.Redist.FFMPEG.x86/)
  * [Version x64](https://www.nuget.org/packages/VisioForge.DotNet.Core.Redist.FFMPEG.x64/)
  * [Version ARM64](https://www.nuget.org/packages/VisioForge.DotNet.Core.Redist.FFMPEG.arm64/)
* **Paquet de sortie MP4** :
  * [Version x86](https://www.nuget.org/packages/VisioForge.DotNet.Core.Redist.MP4.x86/)
  * [Version x64](https://www.nuget.org/packages/VisioForge.DotNet.Core.Redist.MP4.x64/)
  * [Version ARM64](https://www.nuget.org/packages/VisioForge.DotNet.Core.Redist.MP4.arm64/)
* **WebM** : pas de paquet séparé, le paquet FFMPEG lit le WebM. `VisioForge.DotNet.Core.Redist.WebM.x86` et `.x64` ne sont plus nécessaires et ne sont plus mis à jour : supprimez-les du projet lors de la mise à jour du SDK ; ils imposent une version plus ancienne de `VisioForge.DotNet.Core.Redist.Base.x86`/`.x64` et NuGet signale un conflit de versions.

##### Prise en charge des sources

* **Paquet source VLC** (pour les sources fichier / caméra IP) :
  * [Version x86](https://www.nuget.org/packages/VisioForge.DotNet.Core.Redist.VLC.x86/)
  * [Version x64](https://www.nuget.org/packages/VisioForge.DotNet.Core.Redist.VLC.x64/)
  * [Version ARM64](https://www.nuget.org/packages/VisioForge.DotNet.Core.Redist.VLC.arm64/)

##### Prise en charge des formats audio

* **Ogg Vorbis, FLAC et Speex** : pas de paquet séparé, le paquet FFMPEG les lit. `VisioForge.DotNet.Core.Redist.XIPH.x86` et `.x64` ne sont plus nécessaires et ne sont plus mis à jour : supprimez-les du projet lors de la mise à jour du SDK ; ils imposent une version plus ancienne de `VisioForge.DotNet.Core.Redist.Base.x86`/`.x64` et NuGet signale un conflit de versions.

> **Filtres LAV :** `MediaPlayerCore` n'utilise plus les filtres LAV et ne nécessite aucun paquet LAV. Les modes source `LAV` et `GPU` ont été supprimés : utilisez `FFMPEG` et définissez `Source_FFMPEG_HWDecoder` pour choisir un décodeur matériel. Les filtres LAV que vous installez vous-même peuvent toujours être désignés avec `Custom_Splitter` et `Custom_Video_Decoder`. En mode `File_DS`, lorsqu'aucun séparateur (splitter) DirectShow installé ne peut prendre le fichier — Windows d'origine n'a pas de séparateur MP4 ni MKV —, le SDK le lit via la source FFMPEG ; le paquet FFMPEG est donc aussi nécessaire pour ces fichiers. Les mappages de plusieurs flux vidéo (`Multiple_Video_Streams_Mappings_Add`) nécessitent toujours un séparateur du système.

## Programmes d'installation silencieux automatiques

Pour les scénarios où vous préférez un déploiement basé sur un installeur, le SDK propose des installeurs silencieux automatiques qui nécessitent des privilèges administratifs.

### Installeurs disponibles

#### Composants principaux

* **Paquet de base** (toujours requis) :
  * [Installeur x86](https://files.visioforge.com/redists_net/redist_dotnet_base_x86.exe)
  * [Installeur x64](https://files.visioforge.com/redists_net/redist_dotnet_base_x64.exe)

#### Prise en charge des formats multimédias

* **Paquet FFMPEG** (pour les sources fichier / caméra IP) :
  * [Installeur x86](https://files.visioforge.com/redists_net/redist_dotnet_ffmpeg_x86.exe)
  * [Installeur x64](https://files.visioforge.com/redists_net/redist_dotnet_ffmpeg_x64.exe)

#### Prise en charge des sources

* **Paquet source VLC** (pour les sources fichier / caméra IP) :
  * [Installeur x86](https://files.visioforge.com/redists_net/redist_dotnet_vlc_x86.exe)
  * [Installeur x64](https://files.visioforge.com/redists_net/redist_dotnet_vlc_x64.exe)
  * Les programmes d'installation x86 et x64 s'installent côte à côte. Sur un ordinateur où un ancien programme d'installation x64 a été exécuté après le x86, les fichiers x64 ont été placés dans le dossier x86 : installez le nouveau programme d'installation x64, puis exécutez le programme d'installation x86, même s'il est déjà installé (il restaure les fichiers x86 sans afficher de fenêtre).

#### Prise en charge des formats audio

* **Ogg Vorbis, FLAC et Speex** : pas d'installeur séparé, l'installeur FFMPEG les couvre. Les installeurs XIPH ne sont plus nécessaires.

## Installation manuelle

Pour les scénarios de déploiement avancés nécessitant un contrôle précis de l'installation des composants, suivez ces étapes :

### Étape 1 : Dépendances runtime

* **Avec privilèges administratifs** : installez le runtime VC++ 2022 (v143) (x86/x64) et les DLL runtime OpenMP à l'aide d'exécutables redistribuables ou de modules MSM.
* **Sans privilèges administratifs** : copiez le runtime VC++ 2022 (v143) (x86/x64) et les DLL runtime OpenMP directement dans le dossier de votre application.

### Étape 2 : Composants principaux

* Copiez les DLL VisioForge_MFP/VisioForge_MFPX (ou versions x64) depuis le répertoire Redist\Filters dans le dossier de votre application.

### Étape 3 : Assemblies .NET

* Copiez les assemblies .NET dans le dossier de votre application ou installez-les dans le Global Assembly Cache (GAC).

### Étape 4 : Filtres DirectShow

* Copiez et enregistrez via COM les filtres DirectShow du SDK en utilisant [regsvr32.exe](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/regsvr32) ou une autre méthode appropriée.

### Étape 5 : Configuration de l'environnement

* Ajoutez le dossier contenant les filtres à la variable d'environnement système PATH si votre exécutable d'application se trouve dans un répertoire différent.

## Configuration des filtres DirectShow

Le SDK utilise divers filtres DirectShow pour des fonctionnalités spécifiques. Voici une liste complète organisée par catégorie de fonctionnalité :

### Filtres de fonctionnalités de base

* VisioForge_Video_Effects_Pro.ax
* VisioForge_MP3_Splitter.ax
* VisioForge_H264_Decoder.ax
* VisioForge_Audio_Mixer.ax

### Filtres d'effets audio

* VisioForge_Audio_Effects_4.ax (effets audio hérités)

### Filtres de prise en charge du streaming

#### Streaming RTSP

* VisioForge_RTSP_Sink.ax
* Filtres MP4 (hérités/modernes, hors multiplexeur)

### Filtres source

#### Source VLC

* VisioForge_VLC_Source.ax
* Dossier complet Redist\VLC avec enregistrement COM
* Variable d'environnement VLC_PLUGIN_PATH pointant vers le dossier VLC\plugins

#### Source FFMPEG

* VisioForge_FFMPEG_Source.ax (x86), VisioForge_FFMPEG_Source_x64.ax (x64) ou VisioForge_FFMPEG_Source_ARM64.ax (ARM64)
* Dossier complet Redist\FFMPEG de cette architecture (Redist\FFMPEG\arm64 pour ARM64), ajouté à la variable PATH de Windows
* Le setup du SDK installe les fichiers `.ax` x86 et x64 de FFMPEG Source une seule fois pour tous les produits VisioForge, dans `Program Files\Common Files\VisioForge\FFMPEG Source 2026.12\x64` et `Program Files (x86)\Common Files\VisioForge\FFMPEG Source 2026.12\x86` (`Program Files\Common Files\VisioForge\FFMPEG Source 2026.12\x86` sous Windows 32 bits), et non dans Redist\FFMPEG (celui d'ARM64 reste dans Redist\FFMPEG\arm64) : copiez-les depuis ces dossiers ou prenez-les dans le paquet NuGet `VisioForge.DotNet.Core.Redist.FFMPEG.<arch>`

#### Source mémoire

* VisioForge_AsyncEx.ax

#### Décodage WebM

* Pas de filtres séparés : les fichiers WebM sont lus par le FFMPEG Source ci-dessus.

#### Sources de streaming réseau

* VisioForge_RTSP_Source.ax
* VisioForge_RTSP_Source_Live555.ax
* Filtres FFMPEG ou VLC

#### Sources de format audio

* Pas de filtres séparés : les fichiers Ogg Vorbis, FLAC et Speex sont lus par le FFMPEG Source ci-dessus.

### Filtres de fonctionnalités spéciales

#### Chiffrement vidéo

* VisioForge_Encryptor_v8.ax
* VisioForge_Encryptor_v9.ax

#### Accélération GPU

* VisioForge_DXP.dll / VisioForge_DXP64.dll (effets vidéo GPU DirectX 11)

### Astuce pour l'enregistrement des filtres

Pour simplifier le processus d'enregistrement COM de tous les filtres DirectShow d'un répertoire, placez le fichier « reg_special.exe » du redist du SDK dans le dossier des filtres et exécutez-le avec des privilèges administratifs.

---
Pour plus d'exemples de code, visitez notre [dépôt GitHub](https://github.com/visioforge/.Net-SDK-s-samples).
