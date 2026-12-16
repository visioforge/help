---
title: Guides et tutoriels de lecture vidéo avancée en C# .NET
description: Maîtrisez la lecture en boucle, la plage de position et les fonctionnalités spécifiques aux plateformes avec les guides VisioForge Media Player SDK .NET.
sidebar_label: Guides additionnels
order: 1
tags:
  - Media Player SDK
  - .NET
  - DirectShow
  - Windows
  - macOS
  - Linux
  - Android
  - iOS
  - Playback
  - Editing
primary_api_classes:
  - MediaPlayerCoreX
  - VideoView

---

# Guides et tutoriels avancés Media Player SDK .NET

[Media Player SDK .NET](https://www.visioforge.com/media-player-sdk-net){ .md-button .md-button--primary target="_blank" }

## Vue d'ensemble

Explorez des techniques d'implémentation avancées, des guides d'utilisation spécialisés et des tutoriels pour le Media Player SDK .NET. Ces ressources abordent des scénarios de développement spécifiques qui nécessitent des approches personnalisées, notamment la lecture en boucle, le contrôle par plage de position, les implémentations spécifiques aux plateformes, et plus encore.

## Guides disponibles

Cette collection sélectionnée de guides aborde des fonctionnalités avancées spécifiques au Media Player SDK .NET. Chaque guide fournit des instructions pratiques et des éclairages pour vous aider à implémenter efficacement des fonctionnalités complexes.

### Guides de prise en main

* [**Construire un lecteur vidéo en C# (WinForms / WPF)**](video-player-csharp.md) — Guide étape par étape pour créer un lecteur vidéo de bureau Windows en C# avec lecture de fichiers, positionnement dans la timeline, pause/reprise, contrôle du volume et ajustement de la vitesse de lecture en utilisant MediaPlayerCoreX.

* [**Lecteur multiplateforme Avalonia**](avalonia-player.md) — Lecteur vidéo MVVM complet pour Windows, macOS et Linux à partir d'une seule base de code Avalonia.

* [**Lecteur vidéo .NET MAUI**](maui-player.md) — Livrez une seule base de code C# pour iOS, Android, macOS et Windows en utilisant le contrôle `VideoView` MAUI et `MediaPlayerCoreX`.

* [**Construire un lecteur vidéo en VB.NET**](video-player-vb-net.md) — Guide VB.NET complet pour créer une application de lecteur vidéo avec contrôles de lecture, positionnement dans la timeline, réglage du volume et contrôle de vitesse, avec des exemples de code Visual Basic complets.

### Contrôle et fonctionnalités de lecture

Explorez des guides spécialisés sur le contrôle de la lecture multimédia avec des fonctionnalités avancées.

* [**Mode boucle et lecture par plage de position**](loop-and-position-range.md) — Maîtrisez les fonctionnalités de lecture en boucle et de position de début et fin personnalisée (lecture par segment) à la fois pour les moteurs MediaPlayerCore (DirectShow) et MediaPlayerCoreX (GStreamer). Ce guide complet couvre le redémarrage automatique lorsque le média atteint la fin, la lecture de segments spécifiques entre les positions de début et de fin, et la combinaison des deux pour des boucles de segments continues. Apprenez à implémenter des boucles vidéo pour des kiosques ou des écrans, à créer des fenêtres de lecture d'aperçu, à tester des portions spécifiques de fichiers multimédias et à construire des boucles vidéo d'arrière-plan fluides. Le guide inclut des références détaillées des propriétés, événements, exemples de code, bonnes pratiques, astuces de dépannage et un tableau comparatif entre les deux moteurs pour vous aider à choisir la bonne approche pour votre application.

### Implémentation spécifique aux plateformes

Apprenez à implémenter Media Player SDK .NET sur différentes plateformes et frameworks UI.

* [**Implémentation du lecteur Avalonia**](avalonia-player.md) — Guide complet pour implémenter la lecture multimédia dans des applications Avalonia multiplateformes. Couvre la configuration, l'intégration et les considérations spécifiques aux plateformes pour Windows, Linux et macOS. Inclut des exemples de code complets et des bonnes pratiques pour construire des applications de lecteur multimédia professionnelles avec le framework UI Avalonia.

* [**Implémentation du lecteur Android**](android-player.md) — Guide étape par étape pour intégrer la lecture multimédia dans des applications Android avec MediaPlayerCoreX. Apprenez à configurer le rendu vidéo, à gérer les événements de cycle de vie Android, à gérer les permissions et à implémenter les contrôles du lecteur dans des applications Android natives et MAUI.

* [**Picture in Picture sous iOS, tvOS et Mac Catalyst**](apple-picture-in-picture.md) — Gardez un `MediaBlocksPipeline` en lecture dans la fenêtre flottante du système avec `VideoViewSampleBuffer`, dont les boutons lecture, pause et saut pilotent le pipeline ; HDR10 et HLG compris.

## Ressources supplémentaires

Au-delà des guides spécifiques énumérés ci-dessus, nous offrons une multitude de matériels complémentaires pour soutenir votre parcours de développement avec le Media Player SDK .NET.

### Exemples de code

Notre vaste [dépôt GitHub](https://github.com/visioforge/.Net-SDK-s-samples) contient des exemples d'implémentation pratiques. Ces exemples démontrent diverses capacités du SDK à travers différents frameworks .NET, notamment WPF, WinForms, WinUI, Avalonia, MAUI, Android et iOS.

### Support technique

Si vous rencontrez des difficultés lors de l'implémentation, notre documentation technique fournit des solutions détaillées aux questions courantes de développement.
