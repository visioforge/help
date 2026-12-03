---
title: TVFVideoEdit — Video Edit SDK pour Delphi et ActiveX
description: Créez des logiciels d'édition vidéo en Delphi avec TVFVideoEdit — formats multiples, effets, transitions, montage par chronologie et chiffrement.
sidebar_label: TVFVideoEdit
tags:
  - All-in-One Media Framework
  - Delphi
  - ActiveX
  - Windows
  - VCL
  - Editing
primary_api_classes:
  - TVFVideoEdit

---

# TVFVideoEdit pour le développement Delphi / ActiveX

## Introduction à TVFVideoEdit

La bibliothèque TVFVideoEdit donne aux développeurs Delphi les moyens d'intégrer des fonctionnalités d'édition vidéo sophistiquées dans leurs applications. Ce SDK robuste fournit un framework complet pour gérer diverses opérations multimédias tout en maintenant d'excellentes performances et une grande stabilité, dans des projets de complexité variable.

## Capacités principales

### Prise en charge des formats

TVFVideoEdit prend en charge une vaste gamme de formats vidéo et audio, permettant de travailler sans difficulté avec la plupart des types de médias standard du secteur. Cette large compatibilité garantit que votre application peut traiter pratiquement n'importe quel fichier importé par les utilisateurs.

### Traitement vidéo

La bibliothèque excelle dans les tâches fondamentales de manipulation vidéo, offrant un contrôle précis sur :

- L'ajustement de la résolution
- La conversion de la fréquence d'images
- La modification du rapport d'aspect
- Les outils de correction colorimétrique
- Les algorithmes d'amélioration de la qualité

### Effets et transitions

Enrichissez votre application avec :

- Des effets visuels professionnels
- Des transitions fluides entre les clips
- Des capacités d'animation personnalisées
- Une fonctionnalité d'aperçu en temps réel
- Une superposition de texte avec contrôle des polices
- La composition d'images
- Des capacités de filigranage
- L'insertion de graphismes personnalisés

#### Traitement audio

Créez des solutions multimédias complètes grâce à :

- La normalisation du volume
- Les outils d'égalisation
- L'application d'effets audio
- Les options d'amélioration de la voix

## Avantages techniques

### Flexibilité des sorties

Exportez les projets finalisés dans plusieurs formats, avec des paramètres de qualité personnalisables, pour répondre à des exigences spécifiques de distribution.

### Précision de la chronologie

Le framework de montage basé sur la chronologie offre aux développeurs un contrôle granulaire sur le positionnement des médias, les transitions et la synchronisation des effets.

### Compatibilité multiplateforme

Déployez vos solutions d'édition vidéo dans différents environnements Windows avec des performances et une fiabilité constantes.

### Droits de distribution

TVFVideoEdit prend en charge la distribution sans redevance, ce qui en fait une solution rentable pour le développement de logiciels commerciaux.

## Erreurs de démarrage et OnStop

Une erreur détectée avant que la conversion ne s'exécute (aucun fichier d'entrée, un fichier de sortie impossible à créer ou un débit MP2 hors de la table audio MPEG) déclenche `OnError` puis `OnStop`, et le composant est libre pour le `Start` suivant. Une vérification de licence échouée affiche son message et déclenche `OnStop` sans `OnError`. Quand l'erreur est détectée dans `Start`, les deux événements se déclenchent avant le retour de `Start` : un gestionnaire `OnStop` ne doit donc pas appeler `Start` directement ; mettez la conversion suivante en file d'attente et lancez-la une fois le gestionnaire terminé (par exemple depuis un minuteur ou un message posté).

## Ressources pour les développeurs

Accélérez votre développement avec ces ressources précieuses :

- [Informations produit](https://www.visioforge.com/all-in-one-media-framework)
- [Documentation de l'API](https://api.visioforge.org/delphi/video_edit_sdk/index.html)
- [Journal des modifications](changelog.md)
- [Guide d'installation](install/index.md)
- [Instructions de déploiement](deployment.md)
- [Contrat de licence](../../eula.md)
