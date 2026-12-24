---
title: Journal des modifications du Video Capture SDK Delphi
description: Historique complet des versions du Video Capture SDK Delphi (TVFVideoCapture) — accélération GPU, streaming, nouveaux formats et correctifs de la 4.1 à 11.0.
tags:
  - All-in-One Media Framework
  - Delphi
  - ActiveX
  - Windows
  - VCL
  - Capture
  - Streaming
primary_api_classes:
  - TVFVideoCapture
  - TVFMediaPlayer

---

# Historique des versions de TVFVideoCapture

## Version 2026.12.24 — Filtres de la même version

- **Filtres de la même version** : les filtres FFMPEG Source, FFMPEG Encoder, VLC Source, H264 Encoder v10, MP4 Muxer v10, MF Mux, RTSP Sink et Video Encryptor doivent provenir de cette version. Avec une copie plus ancienne, le composant affiche le filigrane d'essai ou un message d'essai, même avec une licence. Mettez à jour les installateurs redistribuables en même temps que la bibliothèque.

## Version 2026.12.2 — FFMPEG Source et l'encodeur FFMPEG remplacent LAV Filters

- **Un filtre de sortie qui ne peut pas être créé arrête désormais le démarrage** : lorsqu'un filtre dont le format sélectionné a besoin — comme le multiplexeur MP4 ou l'encodeur H.264, l'Encryptor, le multiplexeur AVI, DV ou WebM, ou le File Writer — ne peut pas être créé, `Start` signale l'erreur propre à ce filtre via `OnError` et s'arrête immédiatement, en laissant le composant libre comme pour ses autres erreurs de démarrage. Auparavant, le démarrage continuait et échouait plus tard avec « Unable to connect … », ou ne produisait aucun fichier. Un encodeur audio qui ne peut pas être créé est optionnel pour les sorties AVI et MKV, MP4, DV et personnalisées : son erreur passe par `OnError` et l'enregistrement continue sans audio, comme auparavant.
- **LAV Filters supprimé** : les installateurs n'installent et n'enregistrent plus LAV Filters, et `IP_Auto_LAV` est supprimé. Utilisez `IP_Auto_FFMPEG`, qui lit le flux via VisioForge FFMPEG Source. Un formulaire enregistré avec `IP_Camera_Type = IP_Auto_LAV` ne se charge plus (« Invalid property value ») : sélectionnez `IP_Auto_FFMPEG` dans l'Object Inspector (ou dans le .dfm) et enregistrez-le de nouveau. Le contrôle ActiveX lit l'ancienne valeur via FFMPEG Source.
- **Caméras IP FFMPEG en 32 et 64 bits** : les types de caméra IP FFMPEG lisent le flux via la version actuelle de VisioForge FFMPEG Source ; l'ancien moteur FFMPEG est supprimé. Dans les démos, l'option de caméra IP est désormais « Auto (FFMPEG Source) ».
- **Sortie FFMPEG sur l'encodeur actuel** : `Format_FFMPEGX` (32 bits et 64 bits) enregistre avec l'encodeur FFMPEG actuel, qui n'inclut pas x264 : `FFMPEGX_SINK_VIDEO_CODEC_X264` encode avec OpenH264. `FFMPEGX_VideoRateControl` et `FFMPEGX_AudioRateControl` sont appliqués comme options propres du codec choisi ; le mode deux passes, et un mode pour lequel le codec n'a pas d'option (CRF sur OpenH264, sans niveau de qualité), sont signalés via `OnError` et ignorés. Avec AAC, `FFMPEGX_AudioQualityFactor` règle la qualité VBR en dixièmes (1-20 pour 0,1-2).
- **Redistribuable FFMPEG pour les deux architectures** : `redist_video_capture_ffmpeg` installe FFMPEG Source avec ses décodeurs vidéo et audio et l'encodeur FFMPEG pour les applications 32 et 64 bits ; il ne couvrait auparavant que les applications 32 bits.
- **`Format_FFMPEG` sur l'encodeur FFMPEG, 32 bits et 64 bits** : `Format_FFMPEG` n'utilise plus l'ancien FFMPEG Wrapper (FFmpeg 2.x, 32 bits uniquement) ; chaque `FFMPEG_OutputFormat` écrit via l'encodeur FFMPEG actuel. `FFMPEGOutputFormat_FLV` contient désormais du H.264 et de l'AAC ; les formats MPEG-1, VCD, MPEG-2, MPEG-2 TS, SVCD et DVD écrivent de la vidéo MPEG-1 ou MPEG-2 avec de l'audio MP2, et VCD, SVCD et DVD prennent leur taille, leurs débits, leur tampon vidéo et leur GOP standard pour les valeurs `FFMPEG_*` laissées à 0 ; les autres formats encodent à 2 Mbit/s lorsque `FFMPEG_VideoBitrate` vaut 0. `FFMPEG_AspectRatioW` et `FFMPEG_AspectRatioH` s'appliquent quelle que soit la taille de sortie. Avec l'audio MP2, un `FFMPEG_AudioBitrate` hors de la table audio MPEG est signalé via `OnError` et le démarrage est refusé. `FFMPEG_TVSystem` choisit 576 (PAL) ou 480 (NTSC, Film) lignes ; la fréquence d'images reste celle de la source, et MPEG-1 et VCD exigent une fréquence standard (de 23,976 à 60 i/s). `FFMPEG_VideoMinBitrate`, `FFMPEG_VideoMaxBitrate` et `FFMPEG_VideoBufferSize` sont en bits (par seconde). Le Wrapper, `VFFFMPEG.dll` et les DLL FFmpeg 2.x ne sont plus installés ; `Redist\FFMPEG` ne conserve que le texte de la licence.
- **`Format_FFMPEG` et `Format_FFMPEGX` en capture audio seule** : en `Mode_Audio_Capture`, ces formats provoquaient une violation d'accès au `Start`, car la partie audio utilisait un encodeur que seule la partie vidéo créait. Le démarrage crée désormais l'encodeur lui-même avec les mêmes réglages et enregistre un fichier audio seul : MPEG-1, MPEG-2 ou FLV pour `Format_FFMPEG`, et le conteneur `FFMPEGX_*` pour `Format_FFMPEGX`. Un flux qui ne peut pas être connecté à l'encodeur — vidéo ou audio — est signalé via `OnError` avec le code d'erreur, et le démarrage est refusé.
- **Audio lu pendant l'enregistrement d'une sortie FFMPEG** : avec `Format_FFMPEG` ou `Format_FFMPEGX` et `Audio_PlayAudio` activé (valeur par défaut), l'audio était enregistré mais pas lu. Les sorties FFMPEG connectent désormais aussi l'audio au périphérique de lecture, comme les sorties AVI, MKV, MP4, DV et WebM. `Format_WMV`, `Format_Custom`, `Format_WMA` et `Format_PCM_ACM` présentaient la même lacune et sont corrigés aussi.
- **`Format_WMV`, `Format_Custom`, `Format_AVI`, `Format_MKV`, `Format_DV`, `Format_WebM` et `Format_MP4` en capture audio seule** : en `Mode_Audio_Capture`, ces formats provoquaient une violation d'accès au `Start`, car la partie audio utilisait un encodeur que seule la partie vidéo créait. Ces sorties ont besoin de l'encodeur et du profil de la partie vidéo : le démarrage signale désormais via `OnError` que le format nécessite la partie vidéo et n'est pas disponible dans les modes audio seul, puis s'arrête. `Format_Encrypted` partage la sortie MP4 et se comporte de la même façon.
- **Une connexion audio qui échoue refuse le démarrage** : avec les sorties WMV, personnalisée, WMA, PCM, LAME, AVI, MKV, DV, WebM, MP4 et chiffrée, un flux audio qui ne pouvait pas être connecté à l'encodeur n'arrêtait pas le démarrage — `Format_WMV` le signalait via `OnError` et l'enregistrement continuait, les autres pas même cela. L'échec est désormais signalé via `OnError` avec le code d'erreur, et le démarrage est refusé.
- **Taille et audio de `Format_FFMPEGX`** : `FFMPEGX_VideoWidth`, `FFMPEGX_VideoHeight`, `FFMPEGX_AudioSampleRate` et `FFMPEGX_AudioChannels` (1, 2 ou 6) étaient ignorés ; ils s'appliquent désormais lorsqu'ils sont supérieurs à 0, et 0 conserve ceux de la source. Avec l'audio MP2, une fréquence d'échantillonnage ou un nombre de canaux que MP2 n'accepte pas est signalé via `OnError` et l'encodeur en choisit un ; un débit hors de la table audio MPEG fait refuser le démarrage. `FFMPEGX_VideoGOPSize` à 0, la valeur par défaut, faisait de chaque image une image clé (MPEG, NVENC, VP8/VP9) ou ne donnait qu'une seule image clé en OpenH264 ; il conserve désormais le GOP de l'encodeur, de 24 images, et 1 fait de chaque image une image clé.
- **L'encodeur H.264 XP n'est plus installé** : les installateurs du SDK n'installent plus `VisioForge_H264_Encoder_XP.ax`, `VisioForge_H264_Encoder_XP_x64.ax` ni le runtime XP d'Intel Media SDK `libmfxxp32.dll` / `libmfxxp64.dll`.
- **Débit AAC du MP4 appliqué** : `MP4_Audio_AAC_Bitrate` n'avait plus d'effet depuis Windows 8 et l'encodeur AAC utilisait sa valeur par défaut ; la valeur définie atteint désormais l'encodeur (0 conserve la valeur par défaut), vérifiez-la si votre code en définit une. L'encodeur accepte 12, 16, 20, 24, 32, 40, 48, 56, 64, 72, 80, 88, 96, 104, 112, 120, 128, 140, 160, 192 ou 224 kbps ; une autre valeur est signalée par `OnError` et 224 kbps sont utilisés. Aux fréquences d'échantillonnage basses, l'encodeur plafonne le débit à 6 bits par échantillon et par canal (par exemple 192 kbps pour 16 kHz stéréo), sans `OnError`.
- **Sortie MP4 avant Windows 8** : sur ces versions, `Format_MP4` utilisait d'anciens filtres MP4 qu'aucun installateur n'installe, et le démarrage échouait ; il utilise désormais toujours les encodeurs H.264 et AAC et le multiplexeur MP4 actuels.
- **Stabilité** : correction d'un plantage par corruption du tas pendant la construction du graphe.
- **`OnStop` après un démarrage avec thread qui échoue s'exécute sur le thread principal** : avec `RunInIndependentThread` (la valeur par défaut), un `Start` qui échouait dans le thread de capture arrêtait la capture depuis ce thread, si bien que `OnStop` et le nettoyage de la fenêtre vidéo s'exécutaient hors du thread principal, et un gestionnaire `OnStop` qui met à jour des contrôles VCL pouvait échouer ou se figer. L'arrêt passe désormais par le thread principal une fois que la fenêtre du composant existe, ce qui est le cas normal pour un formulaire affiché ; un démarrage exécuté avant la création de la fenêtre conserve le comportement précédent. Une exception qui s'échappe du thread de capture est signalée via `OnError` au lieu d'être perdue. Un `Stop` appelé depuis le thread principal ou depuis votre propre thread conserve son comportement ; un arrêt lancé depuis le thread de capture de ce composant lui-même, par exemple depuis un gestionnaire `OnStart` ou `OnError`, s'exécute désormais lui aussi sur le thread principal.
- **`Stop` et la fermeture du formulaire pendant un démarrage avec thread** : avec `RunInIndependentThread` (la valeur par défaut), `Start` construit le graphe dans un second thread, et un `Stop`, la fermeture du formulaire ou un second `Start` pendant ce temps détruisaient le graphe sous le thread en cours — l'application pouvait planter. La destruction attend désormais la fin de ce thread : un `Stop` juste après `Start` attend donc la construction du graphe déjà en cours ; un `Stop` ou un `Start` lancé depuis un gestionnaire `OnStart` ou `OnError` atteint par le démarrage s'exécute lorsque la construction du graphe est terminée. `OnStart` et `OnError` pendant la construction du graphe s'exécutent maintenant sur le thread principal une fois que la fenêtre du composant existe, si bien qu'un gestionnaire qui met à jour des contrôles VCL est sûr.

- **Une reprise ou un changement de nom de fichier à la volée qui échouent arrêtent la capture** : lorsque `Run` échouait dans `Resume` ou dans `OutputFilename_ChangeOnTheFly`, l'échec était seulement signalé via `OnError` : le composant restait en état de travail avec le graphe arrêté, `OnStop` n'était jamais déclenché, et un changement de nom de fichier qui n'était pas appliqué — chemin invalide, ou format de sortie qui ne prend pas en charge le changement à la volée — renvoyait quand même `True`. Cet échec arrête désormais la capture comme un `Start` échoué : l'état devient libre, `OnStop` est déclenché et `OutputFilename_ChangeOnTheFly` renvoie `False`.

- **Balayage des chaînes avec un tuner TV dans les applications 64 bits** : `OnTVTunerTuneChannels` était appelé depuis un enregistrement `TVFTVChannel` dont l'adresse était tronquée à 32 bits, si bien que le gestionnaire recevait des valeurs erronées ou que l'application plantait pendant le balayage. L'adresse complète de l'enregistrement est désormais passée, et le balayage FM ainsi que la notification de fin de balayage passent par le même message de fenêtre que le balayage TV, de sorte que `OnTVTunerTuneChannels` et `OnError` s'exécutent sur le thread principal pendant tout le balayage.

- **Corruption du tas dans une application qui ne crée aucun thread propre** : le worker de capture, le thread d'événements de l'appareil DV et les rappels des filtres allouent sur le même gestionnaire de mémoire que le thread principal, mais une application qui ne crée aucun `TThread` propre laissait ce gestionnaire sans protection : elle pouvait planter avec des violations d'accès aléatoires ou se retrouver avec un graphe cassé pendant la capture. La capture et les rappels des filtres sont désormais sûrs dans ces applications, et une capture DV ne fuit plus un handle de thread à chaque `Start`. Un `Stop` émis depuis un gestionnaire d'événement de filtre est exécuté une fois le gestionnaire terminé.

## Version 11.00 — Encodage GPU amélioré et prise en charge des Delphi modernes

- **Compatibilité framework étendue** : ajout de la prise en charge des environnements de développement Delphi 10.4 et 11.0
- **Accélération GPU AMD avancée** : implémentation de l'encodage vidéo MP4 (H264/AAC) utilisant les unités de traitement graphique AMD
- **Encodage matériel GPU Intel** : ajout de l'encodage vidéo MP4 (H264/AAC) via les GPU intégrés et discrets Intel
- **Accélération NVIDIA CUDA** : introduction de l'encodage vidéo MP4 (H264/AAC) propulsé par le matériel graphique NVIDIA
- **Améliorations du format conteneur** : sortie MKV améliorée avec des performances et une fiabilité optimisées
- **Nouveau format de sortie** : ajout de la prise en charge du conteneur MOV pour la compatibilité avec l'écosystème Apple

## Version 10.0 — Optimisations de performances et prise en charge multiplateforme

- **Amélioration MP4** : capacités de sortie MP4 entièrement mises à jour et améliorées
- **Améliorations du streaming** : mise à jour du VLC Source Filter avec une prise en charge améliorée de RTMP et HTTPS
- **Gestion de la mémoire** : correction d'une fuite mémoire critique dans l'encodeur CUDA pour un encodage stable de longue durée
- **Optimisation des ressources** : résolution d'une fuite mémoire dans la source FFMPEG pour une stabilité applicative améliorée
- **Capture audio** : filtre What You Hear amélioré pour un enregistrement audio système supérieur
- **Architecture 64 bits** : ajout d'un VLC Source x64 pour TVFMediaPlayer et TVFVideoCapture (Delphi et ActiveX)
- **Prise en charge de formats étendue** : filtre YUV2RGB amélioré avec prise en charge du format HDYC
- **Encodage audio** : encodeur LAME mis à jour avec correctif pour les problèmes audio mono à faible débit
- **Environnement de développement** : ajout de la prise en charge de Delphi 10 et 10.1 pour les flux de travail modernes

## Version 8.7 — Mises à jour du moteur principal

- **Intégration VLC** : moteur VLC mis à jour vers libVLC 2.2.1.0 pour des capacités de streaming améliorées
- **Amélioration du décodeur** : moteur FFMPEG mis à jour pour une meilleure compatibilité et de meilleures performances de formats

## Version 8.6 — Améliorations de fiabilité et prise en charge de formats

- **Gestion des ressources** : correction d'une fuite mémoire critique pour une stabilité applicative améliorée
- **Gestion des fichiers** : résolution des problèmes de fichiers d'entrée et de sortie mal fermés
- **Nouvelle prise en charge de format** : ajout de filtres WebM personnalisés basés sur les spécifications du projet WebM

## Version 8.4 — Extension de l'architecture

- **Delphi moderne** : ajout de la prise en charge de Delphi XE8 pour les environnements de développement les plus récents
- **Architecture 64 bits** : introduction des versions x64 Delphi et ActiveX pour des performances sur les systèmes modernes

## Version 8.31 — Mise à jour de l'environnement de développement

- **Compatibilité framework** : ajout de la prise en charge de Delphi XE7 pour des options de développement étendues

## Version 8.3 — Améliorations d'API et de performances

- **Amélioration de l'interface** : API ActiveX mise à jour pour une meilleure expérience développeur
- **Optimisation du décodeur** : décodeur FFMPEG amélioré pour de meilleures performances et une meilleure prise en charge des formats
- **Stabilité** : plusieurs correctifs critiques et améliorations de performances implémentés

## Version 8.0 — Capacités de streaming

- **Diffusion réseau** : introduction du moteur VLC pour les capacités de capture vidéo IP
- **Fiabilité** : correction de plusieurs bogues pour une stabilité améliorée sur l'ensemble des composants

## Version 7.15 — Options de sortie avancées et sécurité

- **Capture réseau** : moteur de capture IP amélioré pour une meilleure stabilité de connexion et de meilleures performances
- **Prise en charge de format moderne** : ajout de la sortie MP4 avec H264/AAC pour la compatibilité standard de l'industrie
- **Fonctionnalité de sécurité** : implémentation du chiffrement vidéo pour les flux de contenu protégé
- **Intégration système** : ajout d'une sortie caméra virtuelle pour les scénarios d'intégration logicielle
- **Stabilité** : de multiples petits correctifs pour une fiabilité améliorée

## Version 7.0 — Améliorations du moteur de capture

- **Performances réseau** : moteur de capture IP amélioré avec un meilleur débit et une meilleure fiabilité
- **Capture de bureau** : moteur de capture d'écran mis à jour pour de meilleures performances et une meilleure qualité
- **Options de sortie** : sortie FFMPEG améliorée pour une prise en charge étendue de formats
- **Effets visuels** : ajout de l'effet vidéo Pan/Zoom pour une manipulation vidéo avancée
- **Fiabilité** : implémentation de plusieurs petits correctifs pour une stabilité améliorée

## Version 6.0 — Multi-source et compatibilité Windows 8

- **Composition avancée** : Picture-In-Picture amélioré avec prise en charge de toute source vidéo, y compris la capture d'écran et les caméras IP
- **Protocole de streaming** : prise en charge des sources RTSP améliorée pour une meilleure intégration vidéo réseau
- **Mode de capture spécial** : ajout de la prise en charge de la capture d'écran de fenêtres en couches pour l'enregistrement d'interfaces complexes
- **Prise en charge matérielle** : implémentation de la prise en charge des caméras iCube pour les applications d'imagerie spécialisées
- **Compatibilité OS** : ajout de la prise en charge de Windows 8 Developer Preview pour la compatibilité future
- **Traitement visuel** : effets vidéo améliorés avec de nouvelles options et de meilleures performances
- **Gestion audio** : introduction de la prise en charge de plusieurs flux audio pour les sorties AVI et WMV

## Version 5.5 — Améliorations de stabilité et de fonctionnalités

- **Traitement visuel** : effets vidéo améliorés avec une meilleure qualité et de meilleures performances
- **Vidéo réseau** : prise en charge des caméras IP améliorée pour une meilleure connectivité et compatibilité
- **Fiabilité** : correction de plusieurs bogues pour une stabilité globale améliorée

## Version 5.4 — Prise en charge des Delphi modernes

- **Environnement de développement** : ajout de la prise en charge de Delphi XE2 pour le développement d'applications modernes
- **Stabilité** : plusieurs correctifs implémentés pour une fiabilité améliorée

## Version 5.3 — Améliorations du traitement vidéo

- **Effets visuels** : effets vidéo améliorés avec options supplémentaires et de meilleures performances
- **Vidéo réseau** : prise en charge des caméras IP améliorée pour une compatibilité plus large
- **Fiabilité** : correction de multiples bogues pour un fonctionnement plus stable

## Version 5.2 — Améliorations du traitement d'images

- **Effets visuels** : amélioration des effets vidéo et de la fonctionnalité de capteur d'images vidéo
- **Stabilité** : plusieurs correctifs pour une fiabilité accrue

## Version 5.1 — Améliorations vidéo réseau et effets

- **Intégration caméra IP** : prise en charge des caméras IP améliorée pour une meilleure connectivité
- **Traitement visuel** : qualité et performances des effets vidéo améliorées
- **Fiabilité** : correction de divers problèmes pour une meilleure stabilité

## Version 5.0 — Extension majeure de la prise en charge des formats

- **Vidéo réseau** : ajout de la prise en charge des caméras IP RTSP/HTTP (MJPEG/MPEG-4/H264 avec ou sans audio)
- **Format moderne** : implémentation de la sortie WebM pour la compatibilité avec les standards web ouverts
- **Flexibilité de format** : ajout des sorties MPEG-1/2/4 et FLV via l'intégration FFMPEG

## Version 4.22 — Améliorations de la capture d'écran

- **Enregistrement de bureau** : correction de bogues dans le filtre de capture d'écran pour une meilleure qualité d'enregistrement

## Version 4.21 — Améliorations de la capture d'écran

- **Enregistrement de bureau** : implémentation de multiples correctifs et améliorations dans le filtre de capture d'écran

## Version 4.2 — Amélioration du traitement audio

- **Effets sonores** : filtre d'effets audio amélioré avec une meilleure qualité et de meilleures performances

## Version 4.1 — Intégration Delphi moderne

- **Environnement de développement** : ajout de la prise en charge de Delphi 2010 pour l'édition Delphi
- **Stabilité** : plusieurs correctifs pour une fiabilité améliorée
