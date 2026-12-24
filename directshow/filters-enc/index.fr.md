---
title: Filtres d'encodage DirectShow — H.264, H.265, NVENC et plus
description: Encodeurs DirectShow vidéo/audio avec H.264, H.265, VP8, VP9, AAC, MP3 et accélération GPU (NVENC, QuickSync, AMF) pour applications Windows.
sidebar_label: DirectShow Encoding Filters Pack
order: 8
tags:
  - DirectShow
  - C++
  - Windows
  - Streaming

---

# DirectShow Encoding Filters Pack

## Introduction

Le DirectShow Encoding Filters Pack fournit un ensemble puissant de composants d'encodage multimédia conçus spécifiquement pour les développeurs de logiciels qui créent des applications multimédias professionnelles. Cette boîte à outils permet l'intégration transparente de capacités d'encodage hautes performances pour les flux audio et vidéo dans une large variété de formats populaires.

---

## Installation

Avant d'utiliser les exemples de code et d'intégrer les filtres dans votre application, vous devez d'abord installer le DirectShow Encoding Filters Pack depuis la [page produit](https://www.visioforge.com/encoding-filters-pack).

**Étapes d'installation** :

1. Téléchargez l'installeur du Encoding Filters Pack depuis la page produit
2. Exécutez l'installeur avec des privilèges administrateur
3. L'installeur enregistrera tous les filtres d'encodage et de multiplexage
4. Les applications d'exemple et le code source seront disponibles dans le répertoire d'installation

**Remarque** : tous les filtres doivent être correctement enregistrés sur le système avant de pouvoir être utilisés dans vos applications. L'installeur s'en charge automatiquement.

**Windows on Arm** : pour les applications ARM64 natives, installez plutôt le setup Encoding Filters Pack ARM64. Il contient le FFMPEG Encoder, l'encodeur AAC (v10), l'encodeur MP3 (LAME), MF Mux, RTSP Sink, RTSP Source et les filtres de base ; les autres filtres n'ont pas de version ARM64. Il n'a pas de filtres x86 et ne peut pas être installé à côté du pack x86/x64 : une application x86 sous Windows on Arm a besoin du pack x86/x64. Consultez [Fichiers redistribuables](../deployment/redistributable-files.md#encoding-filters-pack).

---

## Licences

L'installeur enregistre les filtres sur le système ; il ne les active pas. Un filtre qui accepte une clé de licence la reçoit via `IVFRegister` : récupérez l'interface du filtre et appelez `SetLicenseKey` avant de le configurer ou d'exécuter le graphe. La déclaration de l'interface pour C++, C# et Delphi se trouve dans le [guide d'enregistrement du SDK](../how-to-register.md).

Sans clé, l'encodeur FFMPEG, l'encodeur H.264 (v10), MF Mux et RTSP Sink X placent une marque d'essai dans le coin supérieur gauche de la vidéo.

L'encodeur FFMPEG, l'encodeur H.264 (v10), le multiplexeur MP4 (v10) et MF Mux affichent aussi une fois une boîte de dialogue modale **Unregistered version**, au premier appel qui les configure (le nom du fichier de sortie ou les paramètres de l'encodeur), puis continuent de fonctionner. Les filtres RTSP Sink acceptent la clé et n'affichent jamais de boîte de dialogue : définissez donc la clé sur RTSP Sink X avant de diffuser.

`SetLicenseKey` renvoie `S_OK` que la clé soit valide ou non. Une clé incorrecte ou expirée se voit à l'exécution, par la marque ou la boîte de dialogue, et non par un appel en échec.

Si vous avez une clé du Video Encryption SDK, définissez-la aussi sur l'encodeur H.264 (v10). L'encodeur l'accepte au même titre que la sienne.

### Clés de licence par filtre

| Filtre | Binaire | IVFRegister |
|---|---|---|
| Encodeur H.264 (v10) | `VisioForge_H264_Encoder.ax` | Oui |
| Multiplexeur MP4 (v10) | `VisioForge_MP4_Muxer_v10.ax` | Oui |
| MF Mux | `VisioForge_MF_Mux.ax` | Oui |
| Encodeur FFMPEG | `VisioForge_FFMPEG_Encoder.ax` | Oui |
| RTSP Sink | `VisioForge_RTSP_Sink.ax` | Oui |
| RTSP Sink X | `VisioForge_RTSP_Sink_X_x64.ax` | Oui |
| NVENC | `VisioForge_NVENC.ax` | Non |
| Encodeur H.264 v9 | `VisioForge_H264_Encoder_v9.ax` | Non |
| Décodeur H.264 | `VisioForge_H264_Decoder.ax` | Non |
| Multiplexeur MP4 v9 | `VisioForge_MP4_Muxer.ax` | Non |
| Encodeur AAC (v10) | `VisioForge_AAC_Encoder_v10.ax` | Non |
| Encodeur MP3 (LAME) | `VisioForge_LAME.ax` | Non |
| Filtres WebM | `VisioForge_WebM_*.ax` | Non |
| RTSP Source | `VisioForge_RTSP_Source_Live555.ax` | Non |
| Filtres de base | `VisioForge_BaseFilters.ax` | Non |

Les filtres marqués Non n'implémentent pas `IVFRegister` : `QueryInterface` renvoie `E_NOINTERFACE` et aucune clé n'est nécessaire.

### C++

```cpp
// Juste après la création du filtre, avant sa configuration ou l'exécution du graphe
IVFRegister* pRegister = nullptr;
if (SUCCEEDED(pFilter->QueryInterface(IID_IVFRegister, reinterpret_cast<void**>(&pRegister))))
{
    WCHAR licenseKey[] = L"YOUR-LICENSE-KEY";
    pRegister->SetLicenseKey(licenseKey);
    pRegister->Release();
}
```

### C\#

```cs
var registration = filter as IVFRegister;
registration?.SetLicenseKey(licenseKey);
```

---

## Fonctionnalités clés

### Prise en charge d'encodage multiformat

Le Encoding Filters Pack prend en charge de nombreux formats standard de l'industrie, notamment :

- **Conteneur MP4** avec codecs H264, HEVC et AAC
- Flux **MPEG-TS**
- Conteneurs **MKV** (Matroska)
- Format **WebM** avec codecs vidéo VP8/VP9
- Plusieurs formats audio, dont **Vorbis**, **MP3**, **FLAC** et **Opus**

### Accélération matérielle

Les développeurs peuvent tirer parti de l'accélération GPU pour de meilleures performances d'encodage :

- Technologie **Intel** QuickSync
- Accélération matérielle **AMD/ATI**
- Prise en charge de l'encodage **Nvidia** NVENC

Cette optimisation matérielle améliore considérablement les vitesses d'encodage tout en réduisant la charge CPU dans vos applications.

### Options d'implémentation flexibles

Le pack inclut :

- Encodeurs H264/AAC autonomes exploitant les ressources CPU
- Composants multiplexeurs spécialisés avec encodeurs vidéo et audio intégrés
- Options pour les chemins d'encodage basés sur CPU et GPU

## Capacités techniques

Les composants de filtres s'intègrent parfaitement dans les pipelines d'applications DirectShow, fournissant aux développeurs :

- Encodage vidéo de haute qualité à différents débits et résolutions
- Compression audio efficace avec paramètres de qualité configurables
- Prise en charge de formats de conteneurs avancés avec paramètres personnalisables
- Compatibilité avec le graphe de filtres DirectShow pour une implémentation simple

Pour les spécifications détaillées et une liste complète de tous les encodeurs vidéo/audio et formats de sortie pris en charge, consultez la [page produit](https://www.visioforge.com/encoding-filters-pack).

## Historique des versions

### Version 2026.12

- Suppression du filtre multiplexeur SSF (`VisioForge_SSF_Muxer.ax`, sortie Microsoft IIS Smooth Streaming) ; Microsoft ne maintient plus IIS Media Services
- Suppression du filtre encodeur AAC legacy v9 (`VisioForge_AAC_Encoder.ax`) ; le pack fournit désormais l'encodeur AAC v10

### Version 11.4

- Composants de filtres mis à jour pour correspondre aux implémentations actuelles des SDK .NET
- Encodeurs AMD AMF H264/H265 améliorés avec les dernières optimisations
- Encodeurs Intel QuickSync H265 améliorés pour de meilleures performances
- Applications d'exemple rafraîchies avec de nouveaux exemples de code

### Version 11.0

- Filtres synchronisés avec les versions actuelles des SDK .NET
- Encodeurs Nvidia NVENC H264/H265 mis à niveau pour une meilleure qualité
- Introduction d'un nouveau composant de filtre multiplexeur SSF

### Version 10.0

- Tous les filtres mis à jour pour s'aligner sur les implémentations des SDK .NET
- Encodeurs Media Foundation améliorés (H264, H265, AAC)
- Ajout d'un filtre d'encodeur vidéo NVENC dédié en remplacement de l'encodeur CUDA

### Version 9.0

- Conteneur MP4 optimisé avec sortie H264/AAC
- Prise en charge étendue du format WebM avec capacités d'encodage VP9
- Performances du filtre encodeur H265 améliorées
- Encodeurs Intel QuickSync H264 améliorés

### Version 8.6

- Filtre puits RTSP implémenté pour les applications de streaming
- Filtre puits RTMP ajouté en statut BETA
- Filtre encodeur AAC mis à niveau avec des améliorations de qualité

### Version 8.5 — version initiale

- Première publication incluant les filtres des SDK .NET
- Composants principaux : encodeur AAC, encodeurs H264 (CPU/GPU)
- Encodeurs supplémentaires : H265 (CPU/GPU), VP8, Vorbis
- Prise en charge de conteneurs : multiplexeur MP4, multiplexeur WebM
- Capacités de streaming : source RTSP, source RTMP

---

## Ressources

- [Page produit](https://www.visioforge.com/encoding-filters-pack) — achat, licences et informations produit
- [Exemples de code](https://github.com/visioforge/directshow-samples/tree/main/Encoding%20Filters%20Pack) — applications d'exemple et exemples d'implémentation

---

## Voir aussi

- [Référence des codecs](codecs-reference.md) — documentation complète des codecs vidéo et audio
- [Référence des multiplexeurs](muxers-reference.md) — spécifications des formats de conteneurs
- [Interface NVENC](interfaces/nvenc.md) — API de l'encodeur matériel NVIDIA
- [Exemples de code](examples.md) — exemples pratiques d'encodage
