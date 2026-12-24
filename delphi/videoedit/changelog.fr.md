---
title: Journal des modifications TVFVideoEdit — SDK Delphi
description: Historique des versions TVFVideoEdit de 2.1 à 10.0 avec fonctionnalités, corrections, intégration FFMPEG, prise en charge Windows 8 et effets vidéo.
tags:
  - All-in-One Media Framework
  - Delphi
  - ActiveX
  - Windows
  - VCL
  - Streaming
  - Editing
primary_api_classes:
  - TVFVideoEdit

---

# Bibliothèque TVFVideoEdit : historique complet des versions

## Version 2026.12.24 — Filtres de la même version

- **Filtres de la même version** : les filtres FFMPEG Source, FFMPEG Encoder, VLC Source, H264 Encoder v10, MP4 Muxer v10, MF Mux, RTSP Sink et Video Encryptor doivent provenir de cette version. Avec une copie plus ancienne, le composant affiche le filigrane d'essai ou un message d'essai, même avec une licence. Mettez à jour les installateurs redistribuables en même temps que la bibliothèque.

## Version 2026.12.2 — FFMPEG Source remplace LAV Filters

- **Un filtre de sortie qui ne peut pas être créé arrête désormais la conversion** : lorsqu'un filtre dont le format sélectionné a besoin — comme le multiplexeur MP4 ou l'encodeur H.264, l'Encryptor, le multiplexeur AVI, DV ou WebM, ou le File Writer — ne peut pas être créé, `Start` signale l'erreur propre à ce filtre via `OnError` et s'arrête immédiatement, en déclenchant `OnStop` comme pour ses autres erreurs de démarrage. Auparavant, la conversion continuait et échouait plus tard avec « Unable to connect … », ou ne produisait aucun fichier. Un encodeur audio qui ne peut pas être créé est optionnel pour les sorties AVI et MKV, MP4, DV et personnalisées : son erreur passe par `OnError` et la conversion continue sans audio, comme auparavant.
- **LAV Filters supprimé** : les installateurs n'installent et n'enregistrent plus LAV Filters, et `IP_Auto_LAV` est supprimé : le code qui l'utilise ne compile plus. Utilisez `IP_Auto_FFMPEG`, qui lit le flux via VisioForge FFMPEG Source.
- **Caméras IP FFMPEG en 32 et 64 bits** : les types de caméra IP FFMPEG lisent le flux via la version actuelle de VisioForge FFMPEG Source ; l'ancien moteur FFMPEG est supprimé.
- **Redistribuable FFMPEG pour les deux architectures** : `redist_video_edit_ffmpeg` installe FFMPEG Source avec ses décodeurs vidéo et audio et l'encodeur FFMPEG pour les applications 32 et 64 bits ; il ne couvrait auparavant que les applications 32 bits.
- **`Format_FFMPEG` sur l'encodeur FFMPEG, 32 bits et 64 bits** : `Format_FFMPEG` n'utilise plus l'ancien FFMPEG Wrapper (FFmpeg 2.x, 32 bits uniquement) ; chaque `FFMPEG_OutputFormat` écrit via l'encodeur FFMPEG actuel. `FFMPEGOutputFormat_FLV` contient désormais du H.264 et de l'AAC ; les formats MPEG-1, VCD, MPEG-2, MPEG-2 TS, SVCD et DVD écrivent de la vidéo MPEG-1 ou MPEG-2 avec de l'audio MP2, et VCD, SVCD et DVD prennent leur taille, leurs débits, leur tampon vidéo et leur GOP standard pour les valeurs `FFMPEG_*` laissées à 0 ; les autres formats encodent à 2 Mbit/s lorsque `FFMPEG_VideoBitrate` vaut 0. `FFMPEG_AspectRatioW` et `FFMPEG_AspectRatioH` s'appliquent quelle que soit la taille de sortie. Avec l'audio MP2, un `FFMPEG_AudioBitrate` hors de la table audio MPEG est signalé via `OnError` et le démarrage est refusé. `FFMPEG_TVSystem` choisit 576 (PAL) ou 480 (NTSC, Film) lignes ; la fréquence d'images reste celle de la source, et MPEG-1 et VCD exigent une fréquence standard (de 23,976 à 60 i/s). `FFMPEG_VideoMinBitrate`, `FFMPEG_VideoMaxBitrate` et `FFMPEG_VideoBufferSize` sont en bits (par seconde). Le Wrapper, `VFFFMPEG.dll` et les DLL FFmpeg 2.x ne sont plus installés ; `Redist\FFMPEG` ne conserve que le texte de la licence. Avec l'audio MP2, une fréquence d'échantillonnage ou un nombre de canaux que MP2 n'accepte pas est signalé via `OnError` et l'encodeur en choisit un.
- **L'encodeur H.264 XP n'est plus installé** : les installateurs du SDK n'installent plus `VisioForge_H264_Encoder_XP.ax`, `VisioForge_H264_Encoder_XP_x64.ax` ni le runtime XP d'Intel Media SDK `libmfxxp32.dll` / `libmfxxp64.dll`.
- **MP4 avec plusieurs pistes audio** : chaque piste audio de 2 à 8 est désormais écrite ; auparavant l'emplacement de la deuxième piste restait vide ou le démarrage échouait, et la dernière piste était perdue.
- **Débit AAC du MP4 appliqué** : `MP4_Audio_AAC_Bitrate` n'avait plus d'effet depuis Windows 8 et l'encodeur AAC utilisait sa valeur par défaut ; la valeur définie atteint désormais l'encodeur (0 conserve la valeur par défaut), vérifiez-la si votre code en définit une. L'encodeur accepte 12, 16, 20, 24, 32, 40, 48, 56, 64, 72, 80, 88, 96, 104, 112, 120, 128, 140, 160, 192 ou 224 kbps ; une autre valeur est signalée par `OnError` et 224 kbps sont utilisés. Aux fréquences d'échantillonnage basses, l'encodeur plafonne le débit à 6 bits par échantillon et par canal (par exemple 192 kbps pour 16 kHz stéréo), sans `OnError`.
- **Sortie MP4 avant Windows 8** : sur ces versions, `Format_MP4` utilisait d'anciens filtres MP4 qu'aucun installateur n'installe, et le démarrage échouait ; il utilise désormais toujours les encodeurs H.264 et AAC et le multiplexeur MP4 actuels.
- **Les erreurs de démarrage terminent la conversion** : une erreur détectée avant que la conversion ne s'exécute (aucun fichier d'entrée, un fichier de sortie impossible à créer, un débit MP2 refusé, la vérification de licence) déclenche désormais `OnStop` et laisse le composant libre, si bien que le `Start` suivant démarre aussitôt ; auparavant le composant restait occupé et `OnStop` n'arrivait jamais. Quand l'erreur est détectée dans `Start`, `OnStop` se déclenche avant le retour de `Start` : un gestionnaire `OnStop` ne doit pas appeler `Start` directement.
- **Stabilité** : correction d'un plantage par corruption du tas pendant la construction du graphe.

- **Une reprise échouée arrête la conversion** : lorsque `Run` échouait dans `Position_Set` ou dans `Resume`, l'échec était seulement signalé via `OnError`, si bien que la conversion continuait avec le graphe en pause et `OnStop` n'était jamais déclenché. Cet échec arrête désormais la conversion comme `Stop` : la conversion se termine, `OnStop` est déclenché et le `Start` suivant démarre immédiatement.

- **Corruption du tas dans une application qui ne crée aucun thread propre** : le worker de conversion et les rappels des filtres allouent sur le même gestionnaire de mémoire que le thread principal, mais une application qui ne crée aucun `TThread` propre laissait ce gestionnaire sans protection : elle pouvait planter avec des violations d'accès aléatoires ou se retrouver avec un graphe cassé pendant une conversion. La conversion et les rappels des filtres sont désormais sûrs dans ces applications, et une conversion ne fuit plus un handle de thread à chaque `Start`.
- **`Stop` et la fermeture du formulaire pendant une conversion** : avec une conversion en cours, un `Stop` ou la fermeture du formulaire pouvait libérer le graphe sous le thread de conversion et faire planter l'application. Le démontage attend désormais la fin de ce thread, si bien qu'un `Stop` émis juste après `Start` attend la conversion déjà en cours ; un `Stop` ou un `Start` émis depuis un gestionnaire `OnStart`, `OnStop`, `OnProgress`, `OnMotion` ou d'images vidéo est exécuté une fois la conversion débloquée de ce gestionnaire.

## Version 10.0

### Améliorations principales

- **Compatibilité multimédia améliorée :** ajout d'un composant splitter MP3 dédié pour résoudre les problèmes de lecture des fichiers MP3 problématiques qui échouent avec le splitter par défaut
- **Améliorations du traitement audio :** extraction d'informations et lecture des métadonnées des fichiers audio Speex nettement améliorées
- **Optimisation des performances :** correction d'une fuite de mémoire critique dans l'implémentation de la source FFMPEG, pour une meilleure gestion des ressources
- **Prise en charge étendue des formats :** le filtre YUV2RGB prend désormais entièrement en charge le format HDYC pour les flux de travail vidéo professionnels

## Version 8.7 — Mises à jour des moteurs

### Améliorations techniques

- **Intégration VLC :** mise à jour du moteur VLC vers la dernière version stable (libVLC 2.2.1.0) pour une meilleure prise en charge des codecs
- **Capacités de décodage :** implémentation de la dernière version du moteur FFMPEG avec une compatibilité de formats étendue

## Version 8.6 — Améliorations de stabilité

### Corrections de bogues et ajouts

- **Gestion de la mémoire :** résolution d'une fuite de mémoire critique affectant les applications en exécution prolongée
- **Gestion des fichiers :** correction des problèmes liés à la fermeture incorrecte des fichiers d'entrée et de sortie qui provoquaient un verrouillage des ressources
- **Prise en charge WebM :** ajout de nouveaux filtres WebM hautes performances basés sur les spécifications officielles du projet WebM

## Version 8.4 — Extension de plateforme

### Prise en charge des environnements de développement

- **Delphi moderne :** intégration et compatibilité complètes ajoutées pour Delphi XE8
- **Extension d'architecture :** introduction des implémentations 64 bits (x64) pour Delphi et ActiveX

## Version 8.3.1 — Mise à jour de compatibilité

### Outils de développement

- **Prise en charge de l'IDE :** compatibilité et intégration complètes ajoutées pour Delphi XE7

## Version 8.3 — Version de performance

### Améliorations principales

- **Mise à jour du décodeur :** implémentation du décodeur FFMPEG sensiblement améliorée
- **Stabilité :** correction de plusieurs bogues affectant la fiabilité et les performances

## Version 8.0 — Mise à niveau majeure du moteur

### Fonctionnalités clés

- **Architecture de lecture :** intégration du moteur VLC pour des capacités de lecture vidéo/audio enrichies
- **Fiabilité :** résolution de plusieurs bogues critiques affectant les performances

## Version 7.15 — Fonctionnalités de sécurité

### Protection des médias

- **Sécurité du contenu :** ajout de la fonctionnalité de lecture de fichiers vidéo chiffrés
- **Stabilité :** mise en œuvre de corrections mineures pour une meilleure fiabilité

## Version 7.2 — Effets et performances

### Améliorations visuelles

- **Implémentation FFMPEG :** mise à jour du décodeur FFMPEG pour une meilleure prise en charge des formats
- **Effets vidéo :** ajout de capacités professionnelles d'effet pan/zoom vidéo
- **Fiabilité :** correction de bogues mineurs pour une meilleure stabilité

## Version 7.0 — Windows 8 et FFMPEG

### Prise en charge de la plateforme

- **Système d'exploitation :** ajout de la prise en charge complète de Windows 8 RTM
- **Gestion des médias :** intégration de capacités complètes de décodage FFMPEG
- **Effets visuels :** amélioration sensible de la qualité du traitement des effets vidéo

## Version 6.0 — Aperçu Windows 8

### Extension de plateforme

- **Adoption précoce :** compatibilité ajoutée avec Windows 8 Developer Preview
- **Traitement visuel :** qualité et performances des effets vidéo améliorées

## Version 3.4 — Version de maintenance

### Améliorations de stabilité

- **Corrections de bogues :** résolution de plusieurs problèmes affectant la fiabilité

## Version 3.3 — Prise en charge de Delphi XE2

### Outils de développement

- **Compatibilité de l'IDE :** prise en charge et intégration complètes ajoutées pour Delphi XE2
- **Stabilité :** mise en œuvre de diverses corrections de bogues pour une meilleure fiabilité

## Version 3.2 — Effets et démos

### Capacités améliorées

- **Effets visuels :** traitement des effets vidéo nettement amélioré
- **Ressources pour développeurs :** ajout d'applications de démonstration supplémentaires pour une implémentation plus aisée

## Version 3.1 — Mise à niveau des effets

### Traitement visuel

- **Moteur d'effets :** capacités de traitement des effets vidéo enrichies
- **Stabilité :** correction de plusieurs bogues pour une meilleure fiabilité

## Version 3.0 — Extension des fonctionnalités

### Améliorations majeures

- **Système d'effets :** fonctionnalité du filtre d'effets sensiblement améliorée
- **Streaming :** ajout de la prise en charge de la lecture de flux MMS / WMV
- **Analyse vidéo :** mise en œuvre de capacités de détection de mouvement
- **Composition :** ajout de la fonctionnalité professionnelle d'incrustation par chrominance
- **Performances du noyau :** moteur sous-jacent significativement amélioré

## Version 2.2 — Mise à jour des effets

### Traitement visuel

- **Qualité des effets :** implémentation du filtre d'effets améliorée pour de meilleurs résultats visuels

## Version 2.1 — Effets initiaux

### Premières implémentations

- **Traitement visuel :** introduction des capacités initiales du filtre d'effets
