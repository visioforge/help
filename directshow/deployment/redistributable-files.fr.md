---
title: Fichiers redistribuables DirectShow pour déploiement
description: Liste complète des fichiers redistribuables pour les SDK DirectShow VisioForge avec dépendances, fichiers par architecture et exigences de déploiement.
tags:
  - DirectShow
  - C++
  - Windows
  - Streaming
  - Encoding
  - Decoding
  - Mixing
  - Screen Capture
  - WebM
  - H.264
  - MP3

---

# SDK DirectShow — Référence des fichiers redistribuables

## Vue d'ensemble

Ce document fournit la liste complète des fichiers requis pour redistribuer chaque SDK DirectShow avec votre application. Tous ces fichiers doivent être inclus dans votre installeur ou paquet de déploiement.

Si votre application utilise les filtres via un SDK VisioForge .NET, Delphi ou ActiveX, déployez les filtres fournis avec cette version du SDK. Un filtre d'une autre version y affiche le filigrane d'essai ou un message d'essai, même avec une licence valide. Si vous utilisez le Video Encryption SDK, déployez ses filtres de chiffrement et l'encodeur H.264 issus de la même version.

---
## FFMPEG Source DirectShow Filter { #ffmpeg-source-filter }
### Fichiers principaux
Le même fichier `.ax` contient aussi le filtre FFMPEG Video Decoder (CLSID `{934BBFAE-DE28-46C9-A2EC-85C84A1992BA}`) : enregistrer le fichier enregistre les deux filtres, et le décodeur n'a besoin d'aucun fichier en dehors de ceux listés ci-dessous.
#### x86 (32 bits)
**Filtre** :
- `VisioForge_FFMPEG_Source.ax` — filtre DirectShow principal
**Bibliothèques FFmpeg** (requises) :
- `avcodec-63.dll` — bibliothèque de codecs vidéo/audio
- `avformat-63.dll` — gestion des formats de conteneur
- `avutil-61.dll` — fonctions utilitaires
- `swresample-7.dll` — rééchantillonnage audio
- `swscale-10.dll` — mise à l'échelle vidéo et conversion colorimétrique
- `cacert.pem` — certificats racines ; requis pour les sources https://, rtmps:// et tls://
- `dav1d-license.txt` — avis de licence de dav1d, livré avec les bibliothèques FFmpeg
- `libxml2-license.txt` — avis de licence de libxml2, livré avec les bibliothèques FFmpeg
**Runtime Visual C++** (à côté du filtre, voir Dépendances) :
- `msvcp140.dll`
- `vcruntime140.dll`
**Taille totale** : ~33 Mo
#### x64 (64 bits)
**Filtre** :
- `VisioForge_FFMPEG_Source_x64.ax` — filtre DirectShow principal (64 bits)
**Bibliothèques FFmpeg** (requises) :
- `avcodec-63.dll` — version 64 bits
- `avformat-63.dll` — version 64 bits
- `avutil-61.dll` — version 64 bits
- `swresample-7.dll` — version 64 bits
- `swscale-10.dll` — version 64 bits
- `cacert.pem` — certificats racines ; requis pour les sources https://, rtmps:// et tls://
- `dav1d-license.txt` — avis de licence de dav1d, livré avec les bibliothèques FFmpeg
- `libxml2-license.txt` — avis de licence de libxml2, livré avec les bibliothèques FFmpeg
**Runtime Visual C++** (à côté du filtre, voir Dépendances) :
- `msvcp140.dll`
- `vcruntime140.dll`
- `vcruntime140_1.dll`
**Taille totale** : ~45 Mo
### Structure de répertoire d'installation { #installation-directory-structure }
```
YourApp\
├── x86\
│   ├── VisioForge_FFMPEG_Source.ax
│   ├── avcodec-63.dll
│   ├── avformat-63.dll
│   ├── avutil-61.dll
│   ├── swresample-7.dll
│   ├── swscale-10.dll
│   ├── cacert.pem
│   ├── dav1d-license.txt
│   ├── libxml2-license.txt
│   ├── msvcp140.dll
│   └── vcruntime140.dll
└── x64\
    ├── VisioForge_FFMPEG_Source_x64.ax
    ├── avcodec-63.dll
    ├── avformat-63.dll
    ├── avutil-61.dll
    ├── swresample-7.dll
    ├── swscale-10.dll
    ├── cacert.pem
    ├── dav1d-license.txt
    ├── libxml2-license.txt
    ├── msvcp140.dll
    ├── vcruntime140.dll
    └── vcruntime140_1.dll
```
Les DLL FFmpeg x86 et x64 portent les mêmes noms : chaque architecture a besoin de son propre dossier, à côté de son filtre.
### Fichiers de licence
- `license.rtf` — contrat de licence du SDK (à inclure dans l'installeur)
### Dépendances
- **Runtime Visual C++ 2015-2022** : livrez `msvcp140.dll` et `vcruntime140*.dll` à côté du filtre, comme le fait le setup FFMPEG Source, ou installez le redistribuable Visual C++ 2015-2022 de l'architecture du filtre
  - Téléchargement : https://aka.ms/vs/17/release/vc_redist.x64.exe (x64), https://aka.ms/vs/17/release/vc_redist.x86.exe (x86)
---

## VLC Source DirectShow Filter

### Fichiers principaux

#### x86, x64 et ARM64

**Filtre** (un par architecture) :
- `VisioForge_VLC_Source.ax` — filtre DirectShow principal (x86)
- `VisioForge_VLC_Source_x64.ax` — filtre DirectShow principal (x64)
- `VisioForge_VLC_Source_arm64.ax` — filtre DirectShow principal (ARM64, fourni par le paquet NuGet `VisioForge.DotNet.Core.Redist.VLC.arm64` ; le programme d'installation fournit x86, x64 et ARM64, et celui pour ARM64 est aussi proposé en [téléchargement autonome](https://files.visioforge.com/trials/visioforge_vlc_source_filter_setup_arm64.exe))

**Bibliothèques VLC** (requises) :
- `libvlc.dll` — bibliothèque cœur VLC
- `libvlccore.dll` — fonctionnalités cœur de VLC

**Répertoire de plugins VLC** (requis) :
- `plugins\` — dossier complet des plugins VLC (~100+ DLL de plugins)
  - `plugins\access\` — protocoles d'entrée
  - `plugins\audio_filter\` — traitement audio
  - `plugins\audio_mixer\` — mixage audio
  - `plugins\audio_output\` — sortie audio
  - `plugins\codec\` — codecs
  - `plugins\control\` — interfaces de contrôle
  - `plugins\demux\` — démultiplexeurs
  - `plugins\misc\` — divers
  - `plugins\packetizer\` — packetiseurs
  - `plugins\services_discovery\` — découverte de services
  - `plugins\stream_filter\` — filtres de flux
  - `plugins\stream_out\` — sortie de flux
  - `plugins\text_renderer\` — rendu de texte
  - `plugins\video_chroma\` — conversion colorimétrique
  - `plugins\video_filter\` — filtres vidéo
  - `plugins\video_output\` — sortie vidéo
  - `plugins\visualization\` — visualisations

**Répertoires de données VLC** :
- `locale\` — fichiers de localisation (optionnel, ~50+ dossiers de langues)
- `lua\` — scripts Lua pour les listes de lecture et extensions
- `hrtfs\` — fichiers audio HRTF
  - `dodeca_and_7channel_3DSL_HRTF.sofa`

**Taille totale** : ~150-200 Mo (avec tous les plugins et locales)

### Structure de répertoire d'installation

```
YourApp\
├── VisioForge_VLC_Source.ax          (x86 ; _x64.ax ou _arm64.ax pour x64 / ARM64)
├── libvlc.dll
├── libvlccore.dll
├── plugins\
│   ├── access\
│   ├── audio_filter\
│   ├── codec\
│   └── ... (tous les repertoires de plugins)
├── locale\           (optionnel)
├── lua\
└── hrtfs\
```

### Fichiers de licence

- `license.rtf` — contrat de licence du SDK

### Dépendances

- **Redistribuable Visual C++ 2015-2022** (même architecture que le filtre)

### Remarques importantes

- **Tous les plugins VLC doivent être inclus** — l'absence de plugins entraînera des échecs de lecture pour certains formats
- **Conservez la structure de répertoire** — VLC attend les plugins dans le sous-répertoire `plugins\`
- **Une architecture par dossier** — chaque build fournit ses propres `libvlc.dll`, `libvlccore.dll` et `plugins\` ; déployez l'ensemble correspondant au filtre et ne les mélangez jamais dans un même dossier. Une application AnyCPU place chaque ensemble dans son propre sous-dossier (par exemple `x86\` et `x64\`)

---
## Processing Filters Pack
### Filtres principaux
#### x86 (32 bits)
**Traitement vidéo** :
- `VisioForge_Video_Effects_Pro.ax` — filtre d'effets vidéo (35+ effets)
- `VisioForge_Video_Mixer.ax` — mélangeur vidéo multi-source
- `VisioForge_Screen_Capture_DD.ax` — capture d'écran DirectDraw
**Traitement audio** :
- `VisioForge_Audio_Enhancer.ax` — filtre d'amélioration audio
- `VisioForge_Audio_Effects_4.ax` — effets audio (optionnel)
- `VisioForge_Audio_Mixer.ax` — mélangeur audio
**Filtres de base** (requis) :
- `VisioForge_BaseFilters.ax` — bibliothèque de filtres de base
- `VisioForge_AsyncEx.ax` — lecteur de fichier asynchrone (optionnel)
**Bibliothèques utilitaires** :
- `VisioForge_MFP.dll` — utilitaire Media Foundation
- `VisioForge_MFPX.dll` — fonctions MF étendues
#### x64 (64 bits)
**Traitement vidéo** :
- `VisioForge_Video_Effects_Pro_x64.ax`
- `VisioForge_Video_Mixer_x64.ax`
- `VisioForge_Screen_Capture_DD_x64.ax`
**Traitement audio** :
- `VisioForge_Audio_Enhancer_x64.ax`
- `VisioForge_Audio_Mixer_x64.ax`
**Filtres de base** (requis) :
- `VisioForge_BaseFilters_x64.ax`
- `VisioForge_AsyncEx_x64.ax` (optionnel)
**Bibliothèques utilitaires** :
- `VisioForge_MFP64.dll`
- `VisioForge_MFPX64.dll`
#### ARM64
**Traitement vidéo** :
- `VisioForge_Video_Effects_Pro_ARM64.ax`
- `VisioForge_Video_Mixer_ARM64.ax`
- `VisioForge_Screen_Capture_DD_ARM64.ax`
**Traitement audio** :
- `VisioForge_Audio_Enhancer_ARM64.ax`
- `VisioForge_Audio_Mixer_ARM64.ax`
**Filtres de base** (requis) :
- `VisioForge_BaseFilters_ARM64.ax`
**Bibliothèques utilitaires** :
- `VisioForge_MFP_ARM64.dll`
- `VisioForge_MFPX_ARM64.dll`

Les versions ARM64 sont installées par le programme d'installation ARM64 autonome, `visioforge_processing_filters_pack_setup_arm64.exe` ; AsyncEx et Audio Effects 4 sont uniquement x86/x64.
### FFMPEG Source (remplace LAV Filters)
Depuis la version 2026.12.2, le Processing Filters Pack installe et enregistre le FFMPEG Source à la place de LAV Filters. Un seul fichier `.ax` contient trois filtres : FFMPEG Source (ouvre un fichier et fournit la vidéo et l'audio décodés), FFMPEG Video Decoder et FFMPEG Audio Decoder.

Sur Windows on Arm, les processus 64 bits n'utilisent que le module `arm64` : le programme d'installation FFMPEG Source Filter (ARM64) ou celui ARM64 du Processing Filters Pack (le même composant partagé) l'installe et l'enregistre, et la copie x64 n'y est pas installée. Le module x86 reste installé et enregistré pour les processus 32 bits (voir [Enregistrement des filtres](filter-registration.md)).
Le FFMPEG Source est sous licence distincte du Processing Filters Pack. Sans votre propre clé de licence FFMPEG Source, il fonctionne en mode d'essai : il dessine un filigrane sur la vidéo qu'il fournit et, en mode splitter, sa sortie compressée ne se connecte qu'aux décodeurs FFMPEG et à VisioForge Encryptor.
#### x86
**Filtre** :
- `VisioForge_FFMPEG_Source.ax` — FFMPEG Source, FFMPEG Video Decoder et FFMPEG Audio Decoder
**Bibliothèques FFmpeg** :
- `avcodec-63.dll`
- `avformat-63.dll`
- `avutil-61.dll`
- `swresample-7.dll`
- `swscale-10.dll`
**Fichiers supplémentaires** :
- `cacert.pem` — certificats racine pour les sources https://, rtmps:// et tls://
- `msvcp140.dll`, `vcruntime140.dll` — runtime Visual C++
**Licence** :
- `dav1d-license.txt` — avis de licence de dav1d
- `libxml2-license.txt` — avis de licence de libxml2
#### x64
Mêmes fichiers que x86 mais en versions 64 bits : `VisioForge_FFMPEG_Source_x64.ax` à la place de `VisioForge_FFMPEG_Source.ax`, et `vcruntime140_1.dll` en plus.
### Structure de répertoire d'installation
```
YourApp\
├── Filters\
│   ├── VisioForge_Video_Effects_Pro.ax
│   ├── VisioForge_Video_Effects_Pro_x64.ax
│   ├── VisioForge_Video_Mixer.ax
│   ├── VisioForge_Video_Mixer_x64.ax
│   ├── VisioForge_Audio_Enhancer.ax
│   ├── VisioForge_Audio_Enhancer_x64.ax
│   ├── VisioForge_BaseFilters.ax
│   ├── VisioForge_BaseFilters_x64.ax
│   ├── VisioForge_MFP.dll
│   ├── VisioForge_MFP64.dll
│   ├── VisioForge_MFPX.dll
│   └── VisioForge_MFPX64.dll
└── FFMPEG\
    ├── x86\
    │   ├── VisioForge_FFMPEG_Source.ax
    │   ├── avcodec-63.dll
    │   └── ... (autres fichiers du FFMPEG Source)
    └── x64\
        ├── VisioForge_FFMPEG_Source_x64.ax
        ├── avcodec-63.dll
        └── ... (autres fichiers du FFMPEG Source)
```
### Fichiers de licence
- `license.rtf` — licence du SDK VisioForge
- `VisioForge_AsyncEx_license.htm` — licence du filtre Async
- `VisioForge_Audio_Effects_4_note.txt` — notes sur les effets audio
- `dav1d-license.txt` — avis de licence de dav1d (dans le répertoire FFMPEG)
- `libxml2-license.txt` — avis de licence de libxml2 (dans le répertoire FFMPEG)
### Taille totale
- **Sans le FFMPEG Source** : ~20-30 Mo
- **Avec le FFMPEG Source** : ~100-110 Mo
---

## Encoding Filters Pack

### Filtres principaux

#### x86 (32 bits)

**Encodeurs vidéo** :
- `VisioForge_NVENC.ax` — encodeur matériel NVIDIA
- `VisioForge_H264_Encoder.ax` — encodeur logiciel H.264
- `VisioForge_H264_Encoder_v9.ax` — encodeur H.264 v9
- `VisioForge_H264_Decoder.ax` — décodeur H.264
- `VisioForge_WebM_VP8_Encoder.ax` — encodeur VP8
- `VisioForge_WebM_VP9_Encoder.ax` — encodeur VP9 (dans x64)
- `VisioForge_WebM_VP8_Decoder.ax` — décodeur VP8
- `VisioForge_WebM_VP9_Decoder.ax` — décodeur VP9

**Encodeurs audio** :
- `VisioForge_AAC_Encoder_v10.ax` — encodeur AAC v10
- `VisioForge_LAME.ax` — encodeur MP3 (LAME)
- `VisioForge_WebM_Vorbis_Encoder.ax` — encodeur Vorbis
- `VisioForge_WebM_Vorbis_Decoder.ax` — décodeur Vorbis

**Multiplexeurs/démultiplexeurs** :
- `VisioForge_MP4_Muxer.ax` — multiplexeur de conteneur MP4
- `VisioForge_MP4_Muxer_v10.ax` — multiplexeur MP4 v10
- `VisioForge_MF_Mux.ax` — multiplexeur Media Foundation
- `VisioForge_WebM_Mux.ax` — multiplexeur WebM
- `VisioForge_WebM_Split.ax` — séparateur WebM
- `VisioForge_WebM_Source.ax` — source WebM
- `VisioForge_WebM_Ogg_Source.ax` — source Ogg

**Réseau** :
- `VisioForge_RTSP_Sink.ax` — puits RTSP
- `VisioForge_RTSP_Source_Live555.ax` — source RTSP

**Filtres de base** (requis) :
- `VisioForge_BaseFilters.ax`

**Bibliothèques utilitaires** (requises) :
- `VisioForge_MFP.dll` — utilitaire Media Foundation
- `VisioForge_MFP64.dll` — utilitaire MF 64 bits
- `VisioForge_MFPX.dll` — fonctions MF étendues
- `VisioForge_MFPX64.dll` — MF étendu 64 bits
- `VisioForge_MFT.dll` — Media Foundation Transform

**Intel QuickSync** (optionnel) :
- `libmfxsw32.dll` — bibliothèque logicielle QuickSync

#### x64 (64 bits)

**Encodeurs vidéo** :
- `VisioForge_NVENC_x64.ax`
- `VisioForge_H264_Encoder_x64.ax`
- `VisioForge_H264_Encoder_v9_x64.ax`
- `VisioForge_H264_Decoder_x64.ax`
- `VisioForge_WebM_VP8_Encoder_x64.ax`
- `VisioForge_WebM_VP9_Encoder_x64.ax`
- `VisioForge_WebM_VP8_Decoder_x64.ax`
- `VisioForge_WebM_VP9_Decoder_x64.ax`

**Encodeurs audio** :
- `VisioForge_AAC_Encoder_v10_x64.ax`
- `VisioForge_LAME_x64.ax`
- `VisioForge_WebM_Vorbis_Encoder_x64.ax`
- `VisioForge_WebM_Vorbis_Decoder_x64.ax`

**Multiplexeurs/démultiplexeurs** :
- `VisioForge_MP4_Muxer_x64.ax`
- `VisioForge_MP4_Muxer_v10_x64.ax`
- `VisioForge_MF_Mux_x64.ax`
- `VisioForge_WebM_Mux_x64.ax`
- `VisioForge_WebM_Split_x64.ax`
- `VisioForge_WebM_Source_x64.ax`
- `VisioForge_WebM_Ogg_Source_x64.ax`

**Réseau** :
- `VisioForge_RTSP_Sink_x64.ax`
- `VisioForge_RTSP_Source_Live555_x64.ax`

**Filtres de base** (requis) :
- `VisioForge_BaseFilters_x64.ax`

**Bibliothèques utilitaires** (identiques à x86) :
- `VisioForge_MFP64.dll`
- `VisioForge_MFPX64.dll`
- `VisioForge_MFT64.dll`

**Intel QuickSync** (optionnel) :
- `libmfxsw64.dll`

#### ARM64

Le setup Encoding Filters Pack ARM64 (`visioforge_encoding_filters_pack_setup_arm64.exe`) installe un jeu plus réduit pour les applications ARM64 natives sous Windows on Arm :

- `VisioForge_AAC_Encoder_v10_ARM64.ax`
- `VisioForge_LAME_arm64.ax`
- `VisioForge_MF_Mux_ARM64.ax`
- `VisioForge_RTSP_Sink_ARM64.ax`
- `VisioForge_RTSP_Source_Live555_ARM64.ax`
- `VisioForge_BaseFilters_ARM64.ax`
- `VisioForge_MFP_ARM64.dll`, `VisioForge_MFPX_ARM64.dll`, `VisioForge_MFT_ARM64.dll`

Les filtres NVENC, H.264 (v9 et v10), le multiplexeur MP4, WebM et RTSP Sink X n'ont pas de version ARM64. Le setup ARM64 ne peut pas être installé à côté du pack x86/x64 : leurs filtres x64 et ARM64 enregistrent les mêmes CLSID. Désinstallez l'un avant d'installer l'autre. Le setup ARM64 n'a pas de filtres x86 : sous Windows on Arm, une application x86 a besoin du pack x86/x64.

### Encodeur FFMPEG

L'encodeur FFMPEG dispose de son propre jeu de bibliothèques FFmpeg :

#### x86

**Filtre** :
- `VisioForge_FFMPEG_Encoder.ax`

**Bibliothèques FFmpeg** :
- `avcodec-63.dll`
- `avdevice-63.dll`
- `avfilter-12.dll`
- `avformat-63.dll`
- `avutil-61.dll`
- `swresample-7.dll`
- `swscale-10.dll`
- `cacert.pem` — certificats racines ; requis pour publier vers des sorties rtmps:// et tls://
- `dav1d-license.txt` — avis de licence de dav1d, livré avec les bibliothèques FFmpeg
- `libxml2-license.txt` — avis de licence de libxml2, livré avec les bibliothèques FFmpeg

**Info** :
- `vfffmpeg_info.txt` — informations de build FFmpeg

**Runtime Visual C++** (à côté du filtre, voir [Dépendances communes](#dependances-communes)) :
- `msvcp140.dll`
- `vcruntime140.dll`

#### x64

Mêmes fichiers que x86 mais en versions 64 bits, avec `vcruntime140_1.dll` en plus des fichiers du runtime Visual C++.

#### ARM64

`VisioForge_FFMPEG_Encoder_ARM64.ax` avec les versions ARM64 des mêmes bibliothèques FFmpeg (`avdevice-63.dll` n'est pas nécessaire), `cacert.pem` et le runtime Visual C++ que chargent les bibliothèques FFmpeg, `msvcp140.dll` et `vcruntime140.dll` (ARM64). Gardez-les tous dans le dossier de l'encodeur. Ce FFmpeg n'a pas les encodeurs NVENC, QuickSync ni AMF.

### Structure de répertoire d'installation

```
YourApp\
├── Filters\
│   ├── VisioForge_NVENC.ax
│   ├── VisioForge_NVENC_x64.ax
│   ├── VisioForge_H264_Encoder.ax
│   ├── VisioForge_H264_Encoder_x64.ax
│   ├── VisioForge_AAC_Encoder_v10.ax
│   ├── VisioForge_AAC_Encoder_v10_x64.ax
│   ├── VisioForge_MP4_Muxer.ax
│   ├── VisioForge_MP4_Muxer_x64.ax
│   ├── VisioForge_BaseFilters.ax
│   ├── VisioForge_BaseFilters_x64.ax
│   ├── VisioForge_MFP.dll
│   ├── VisioForge_MFP64.dll
│   ├── VisioForge_MFPX.dll
│   ├── VisioForge_MFPX64.dll
│   ├── VisioForge_MFT.dll
│   ├── VisioForge_MFT64.dll
│   ├── libmfxsw32.dll        (QuickSync)
│   ├── libmfxsw64.dll        (QuickSync)
│   └── ... (autres filtres)
└── FFMPEG\
    ├── x86\
    │   ├── VisioForge_FFMPEG_Encoder.ax
    │   ├── avcodec-63.dll
    │   ├── avformat-63.dll
    │   └── ... (autres DLL FFmpeg)
    └── x64\
        ├── VisioForge_FFMPEG_Encoder_x64.ax
        └── ... (DLL FFmpeg)
```

### Fichiers de licence

- `license.rtf` — licence du SDK

### Taille totale

- **Filtres principaux uniquement** : ~40-60 Mo
- **Avec encodeur FFMPEG** : ~120-150 Mo
- **Pack complet** : ~150-180 Mo

### Exigences matérielles

- **NVENC** : nécessite un GPU NVIDIA (GeForce GTX 600+ ou Quadro K+) et ses pilotes
- **QuickSync** : nécessite un CPU Intel avec graphique intégré (4e génération ou ultérieur)

---
## Virtual Camera SDK { #virtual-camera-sdk }
### Fichiers principaux
#### x86 (32 bits)
**Filtres de caméra virtuelle** :
- `VisioForge_Virtual_Camera.ax` — filtre source DirectShow de la caméra virtuelle
- `VisioForge_Virtual_Audio_Card.ax` — filtre source DirectShow de la carte audio virtuelle
**Filtres source** :
- `VisioForge_Push_Video_Source.ax` — source push pour diffuser vers la caméra virtuelle
- `VisioForge_Screen_Capture_DD.ax` — capture d'écran DirectDraw
**Traitement** (inclus) :
- `VisioForge_Video_Effects_Pro.ax` — effets vidéo
**Filtres de base** (requis) :
- `VisioForge_BaseFilters.ax`
**Bibliothèques utilitaires** (requises) :
- `VisioForge_MFP.dll`
- `VisioForge_MFPX.dll`
#### x64 (64 bits)
**Filtres de caméra virtuelle** :
- `VisioForge_Virtual_Camera_x64.ax`
- `VisioForge_Virtual_Audio_Card_x64.ax`
**Filtres source** :
- `VisioForge_Push_Video_Source_x64.ax`
- `VisioForge_Screen_Capture_DD_x64.ax`
**Traitement** :
- `VisioForge_Video_Effects_Pro_x64.ax`
**Filtres de base** (requis) :
- `VisioForge_BaseFilters_x64.ax`
**Bibliothèques utilitaires** (requises) :
- `VisioForge_MFP64.dll`
- `VisioForge_MFPX64.dll`
**Runtime** (requis) :
- `vcomp140.dll` — runtime OpenMP Visual C++, chargé par `VisioForge_MFPX64.dll`
#### ARM64
**Filtres de caméra virtuelle** :
- `VisioForge_Virtual_Camera_arm64.ax`
- `VisioForge_Virtual_Audio_Card_arm64.ax`
**Bibliothèques utilitaires** (requises) :
- `VisioForge_MFP_ARM64.dll`
- `VisioForge_MFPX_ARM64.dll`
### Structure de répertoire d'installation
```
YourApp\
├── VisioForge_Virtual_Camera.ax
├── VisioForge_Virtual_Camera_x64.ax
├── VisioForge_Virtual_Audio_Card.ax
├── VisioForge_Virtual_Audio_Card_x64.ax
├── VisioForge_Push_Video_Source.ax
├── VisioForge_Push_Video_Source_x64.ax
├── VisioForge_Screen_Capture_DD.ax
├── VisioForge_Screen_Capture_DD_x64.ax
├── VisioForge_Video_Effects_Pro.ax
├── VisioForge_Video_Effects_Pro_x64.ax
├── VisioForge_BaseFilters.ax
├── VisioForge_BaseFilters_x64.ax
├── VisioForge_MFP.dll
├── VisioForge_MFP64.dll
├── VisioForge_MFPX.dll
├── VisioForge_MFPX64.dll
├── VisioForge_Virtual_Camera_arm64.ax
├── VisioForge_Virtual_Audio_Card_arm64.ax
├── VisioForge_MFP_ARM64.dll
├── VisioForge_MFPX_ARM64.dll
└── vcomp140.dll
```
### Fichiers de licence
- `license.rtf` — licence du SDK
### Taille totale
~15-20 Mo
### Remarques importantes
- Les périphériques de caméra virtuelle apparaissent comme webcams dans Zoom, OBS Studio, les navigateurs et d'autres applications vidéo
- Prend en charge jusqu'à 4 instances de caméra virtuelle
- Contrairement aux autres SDK, ne nécessite pas le Visual C++ Redistributable (la note [Dépendances communes](#dependances-communes) ne s'applique pas) : les filtres lient le runtime C de façon statique, et `vcomp140.dll` (x64 uniquement) figure dans la liste ci-dessus
- Les filtres sont enregistrés avec `regsvr32` (l'installeur s'en charge)
---

## Dépendances communes

### Redistribuables Visual C++

Tous les SDK sauf Virtual Camera SDK nécessitent le runtime Visual C++ 2015-2022, fourni par le redistribuable Visual C++ 2015-2022. FFMPEG Source peut à la place livrer les DLL du runtime à côté du filtre (voir sa section).

**Liens de téléchargement** :
- x86 : https://aka.ms/vs/17/release/vc_redist.x86.exe
- x64 : https://aka.ms/vs/17/release/vc_redist.x64.exe

**Vérification d'installation** (par programmation) :
```cpp
// Verifier si le redistribuable VC++ est installe
bool IsVCRedistInstalled()
{
    HKEY hKey;
    LONG result = RegOpenKeyEx(HKEY_LOCAL_MACHINE,
        L"SOFTWARE\\Microsoft\\VisualStudio\\14.0\\VC\\Runtimes\\x64",
        0, KEY_READ, &hKey);

    if (result == ERROR_SUCCESS)
    {
        RegCloseKey(hKey);
        return true;
    }
    return false;
}
```

### RGB24 vers YV12 pour toute taille d'image

`VisioForge_MFPX.dll`, `VisioForge_MFPX64.dll` et `VisioForge_MFPX_ARM64.dll`, en version de fichier 2026.12.22.0 ou ultérieure (livrées dans les versions du SDK postérieures à la 2026.12.22), exportent `MFPX_RGB24ToYV12Full`, qui convertit une image RGB24 stockée de bas en haut, quelles que soient sa largeur et sa hauteur, même impaires :

```cpp
int __stdcall MFPX_RGB24ToYV12Full(BYTE* pSource, BYTE* pDest, int width, int height, int srcStride);
```

- `srcStride` est la longueur d'une ligne source en octets, au moins `width * 3`.
- `pDest` reçoit le plan Y, puis V, puis U, sans remplissage : `width * height + 2 * ((width + 1) / 2) * ((height + 1) / 2)` octets. Les plans ont la taille de ceux du format `yuv420p` de FFmpeg, qui place U avant V.
- Une valeur de retour négative signale une erreur, par exemple un pointeur nul ou un `srcStride` trop court.

Le filtre RGB2YUV de `VisioForge_BaseFilters` écrit la même disposition : distribuez donc `VisioForge_BaseFilters` et `VisioForge_MFPX` issus de la même version. Pour une largeur impaire, ses images YV12 sont plus grandes que dans les versions précédentes : 463 043 octets au lieu de 462 561 en 641x481.

### Utilitaire d'enregistrement

Tous les SDK incluent :
- `reg_special.exe` — utilitaire d'enregistrement personnalisé

Cet outil peut être utilisé à la place de `regsvr32` pour l'enregistrement des filtres.

---
## Liste de vérification de déploiement
### Fichiers minimum requis
Pour chaque SDK, vous devez inclure :
1. ✅ **Fichiers de filtres** — tous les fichiers .ax pour votre architecture (x86/x64)
2. ✅ **Filtres de base** — VisioForge_BaseFilters.ax (si requis par le SDK)
3. ✅ **DLL utilitaires** — VisioForge_MFP*.dll, VisioForge_MFPX*.dll
4. ✅ **Dépendances** — DLL FFmpeg, bibliothèques VLC, etc.
5. ✅ **Fichier de licence** — license.rtf (afficher dans l'installeur)
6. ✅ **Redistribuable VC++** — inclure ou télécharger dans l'installeur
### Fichiers optionnels
- 📄 **FFMPEG Source** — ouvre la plupart des formats vidéo (Processing Filters Pack ; mode d'essai sans sa propre clé de licence)
- 📄 **DLL QuickSync** — encodage matériel Intel (Encoding Filters Pack)
- 📄 **Locales VLC** — prise en charge multilingue (VLC Source Filter)
- 📄 **Utilitaire d'enregistrement** — reg_special.exe (alternative à regsvr32)
### Considérations d'architecture
**Application 32 bits** :
- Inclure uniquement les fichiers x86 (.ax)
- Pas besoin des versions x64
**Application 64 bits** :
- Inclure uniquement les fichiers x64 (_x64.ax)
- Pas besoin des versions x86
**Application AnyCPU/.NET** :
- Inclure les versions x86 et x64
- Enregistrer les deux lors de l'installation
- L'application utilisera l'architecture appropriée à l'exécution
---

## Récapitulatif des tailles de fichiers

| SDK | Taille minimum | Avec toutes les options |
|-----|--------------|------------------|
| **FFMPEG Source** | ~33 Mo (x86) | ~78 Mo (les deux archi) |
| **VLC Source** | ~150 Mo | ~200 Mo (avec locales) |
| **Processing Filters** | ~20 Mo | ~110 Mo (avec FFMPEG Source) |
| **Encoding Filters** | ~40 Mo | ~300 Mo (complet) |
| **Virtual Camera** | ~15 Mo | ~35 Mo (les deux archi) |

---
## Tester le paquet de déploiement
Avant publication, vérifiez que tous les fichiers sont inclus. Placez le script dans le dossier du paquet et exécutez-le sur une machine de test propre : à la fin, il désenregistre le filtre.
```batch
@echo off
setlocal
echo Testing Filter Registration...

REM Verifier les privileges administrateur
net session >nul 2>&1
if %errorLevel% neq 0 (
    echo ERROR: This script must be run as Administrator!
    exit /b 1
)

REM Tester chaque filtre
regsvr32 /s "%~dp0VisioForge_FFMPEG_Source_x64.ax"
if %errorLevel% neq 0 (
    echo ERROR: FFMPEG Source failed to register
    echo Check that the .ax file and all FFmpeg DLLs are in the script folder
    exit /b 1
)
REM Tester la creation du filtre
"%~dp0YourTestApp.exe"
set TEST_RESULT=%errorLevel%
REM Retirer l'enregistrement de test
regsvr32 /s /u "%~dp0VisioForge_FFMPEG_Source_x64.ax"
if %TEST_RESULT% neq 0 (
    echo ERROR: YourTestApp.exe could not create the filter
    exit /b 1
)
echo FFMPEG Source test passed!
```
---

## Voir aussi

- [Enregistrement des filtres](filter-registration.md) — comment enregistrer les filtres
- [Intégration avec l'installeur](installer-integration.md) — création d'installeurs
- [Vue d'ensemble du déploiement](index.md) — guide principal de déploiement
