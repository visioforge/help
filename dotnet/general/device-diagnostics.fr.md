---
title: Rapport de diagnostic des appareils pour le support .NET
description: Créez un rapport de diagnostic pour le support VisioForge .NET SDK — appareils, ONVIF, NDI, DeckLink, formats, test de 5 s et journaux. Rien n'est envoyé.
sidebar_label: Diagnostic des appareils
tags:
  - Video Capture SDK
  - Media Blocks SDK
  - Media Player SDK
  - .NET
  - Diagnostics
primary_api_classes:
  - VideoCaptureCore
  - VideoCaptureCoreX
  - DeviceEnumerator

---

# Outil de rapport de diagnostic des appareils

L'outil **Device Diagnostics** est une démonstration WPF qui rassemble dans un seul ZIP ce dont le support VisioForge a besoin pour comprendre un problème d'appareils : les appareils de capture des deux moteurs, les formats qu'ils annoncent, si chacun s'ouvre, le résultat d'un test de 5 secondes d'une source que vous sélectionnez et le journal du SDK de cette session. Joignez le ZIP à votre ticket de support.

## Ce que le rapport collecte

- **Système** : version et build de Windows, architecture du processus, version de .NET et du SDK, noms des GPU et version de leurs pilotes, disponibilité des décodeurs et encodeurs matériels (D3D11, NVENC, Quick Sync, AMF, Media Foundation), et présence du runtime GStreamer et des redistribuables classiques.
- **Appareils** : appareils vidéo et audio locaux des moteurs DirectShow (classique) et GStreamer (X), appareils DeckLink vidéo et audio, sources NDI et caméras ONVIF découvertes sur le réseau. Pour chaque appareil : nom du pilote, version, fournisseur et date lorsque le registre les contient, les formats qu'il annonce et si un démarrage de test a livré des données (`opens`).
- **Tests** : pour la source que vous testez : le format demandé, la largeur et la hauteur négociées et, lorsque le moteur l'indique, le format de pixel, le temps jusqu'à la première image, le nombre d'images ou de tampons audio, le débit d'images livré, la durée, toute erreur signalée par le SDK et le nom du fichier d'instantané.
- **Contenu du ZIP** : `report.txt` (les mêmes données en texte), `report.json` (version 1 du schéma) et `logs/` avec les fichiers journaux du SDK de l'analyse et des tests.

```text
VisioForgeDiagnostics_20261214_120000.zip
  report.txt
  report.json
  logs/<SDK log files>
VisioForgeDiagnostics_20261214_120000_snapshot.jpg
```

## Ce qu'il ne collecte jamais

- **Rien n'est envoyé.** L'outil écrit les fichiers dans le dossier que vous choisissez et n'envoie rien sur le réseau. La télémétrie est désactivée avant le démarrage du SDK.
- **Aucune vidéo ni aucun audio n'est enregistré.** Un test démarre la source sans sortie d'enregistrement, prend un instantané à 2 secondes et s'arrête au bout de 5 secondes.
- **Aucun identifiant, aucune adresse IP, aucun chemin d'appareil, numéro de série, nom d'hôte ou nom d'utilisateur** n'atteint le rapport. Avant toute écriture, l'outil remplace les informations d'utilisateur des URI (`rtsp://user:pass@host`) par `***`, les valeurs des paramètres d'identification (`user`, `password`, `token`, `key` et similaires) par `***`, l'identifiant et le mot de passe saisis pour une source réseau par `***`, et les adresses IPv4 et IPv6 par `<ip>`. Les sources NDI sont listées comme `NDI source <n>` (le nom par défaut d'un émetteur NDI contient le nom de son hôte) et les caméras ONVIF comme `ONVIF camera <n>`, avec le fabricant et le modèle ajoutés lorsque la connexion réussit.

## Où se trouve l'outil

Le code source est la démonstration **Device Diagnostics** des projets de démonstration installés avec le SDK, dans `Demos\Video Capture SDK X\WPF\CSharp\Device Diagnostics`, et dans le dépôt d'exemples : [démonstration Device Diagnostics](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Video%20Capture%20SDK%20X/WPF/CSharp/Device%20Diagnostics).

C'est un projet WPF .NET 10 pour Windows x64 (`Device Diagnostics net10.csproj` dans les démonstrations installées, `Device Diagnostics.csproj` dans le dépôt). Ouvrez la solution `net10` des démonstrations WPF de Video Capture SDK X ou le projet lui-même dans Visual Studio, compilez-le et exécutez-le. Aucun composant de l'installateur n'est requis : les projets installés avec le SDK référencent déjà les packages NuGet et, dans le dépôt, le projet référence directement le code source du SDK.

## Licence

L'outil fonctionne avec la version d'essai du SDK ou avec votre propre licence. Pour utiliser votre licence, cliquez sur **Load licence...**, choisissez votre fichier `.vflicense` ; le certificat est conservé en mémoire et appliqué à chaque moteur avant son démarrage. Le champ `system.licence` du rapport indique `certificate` ou `trial` ; le contenu du fichier n'est jamais écrit dans le rapport. Lorsque l'essai a expiré et qu'aucune licence n'est chargée, le démarrage est refusé et le texte de l'erreur est enregistré dans les erreurs du test.

## Analyser, tester et enregistrer

1. Cliquez sur **Scan**. L'outil liste les appareils des deux moteurs, DeckLink, NDI et ONVIF, puis démarre brièvement chaque appareil vidéo et audio local (sans sortie, délai de 3 secondes) pour vérifier s'il s'ouvre. Cancel arrête une analyse en cours.
2. Sélectionnez un appareil, choisissez un format (ou laissez `(default)`) et, pour une caméra ONVIF, saisissez l'identifiant et le mot de passe. Cliquez sur **Probe selected** : la source démarre dans le moteur qui la liste, l'aperçu s'affiche dans la fenêtre et s'arrête au bout de 5 secondes. Le test indique le temps jusqu'à la première image, le nombre d'images, le débit d'images livré et le format négocié.
3. Cliquez sur **Save report** et choisissez un dossier (par défaut `Documents\VisioForge Diagnostics`). L'outil y écrit `VisioForgeDiagnostics_<date>_<heure>.zip`, avec l'instantané `VisioForgeDiagnostics_<date>_<heure>_snapshot.jpg` à côté, jamais dans le ZIP.

Comparez le débit d'images livré à celui du format demandé et examinez l'instantané : une image noire ou figée avec un débit faible indique un problème de pilote, de câble ou d'alimentation sur l'appareil.

## Joignez le ZIP à votre ticket

Joignez le ZIP à votre ticket de support et indiquez en quelques mots ce qui a échoué et quel appareil était sélectionné. L'instantané est une seule image vidéo : joignez-la aussi lorsque le problème est visuel. Les fichiers journaux subissent le même nettoyage que le rapport ; vous pouvez ouvrir d'abord `report.txt` pour voir ce que vous envoyez. Pour la collecte manuelle des journaux sans l'outil, consultez [Envoi des journaux](sendlogs.md).
