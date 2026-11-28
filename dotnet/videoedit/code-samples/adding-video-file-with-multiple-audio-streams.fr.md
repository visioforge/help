---
title: Plusieurs flux audio dans des fichiers vidéo en C# .NET
description: Traitez des fichiers vidéo à plusieurs flux audio avec VisioForge Video Edit SDK .NET. Sélectionnez, mélangez et gérez les pistes multilingues en C#.
tags:
  - Video Edit SDK
  - .NET
  - DirectShow
  - VideoEditCore
  - Windows
  - Editing
  - AVI
  - NuGet

---

# Travailler avec plusieurs flux audio dans des fichiers vidéo

[Video Edit SDK .NET](https://www.visioforge.com/video-edit-sdk-net){ .md-button .md-button--primary target="_blank" } [VideoEditCore](#){ .md-button }

## Introduction aux flux audio multiples

Les fichiers vidéo contiennent couramment plusieurs flux audio pour prendre en charge différentes langues, pistes de commentaires ou qualités audio. Pour les développeurs créant des applications d'édition ou de traitement vidéo, gérer correctement ces flux multiples est essentiel pour produire des logiciels de niveau professionnel. Ce guide explore les défis techniques et les solutions pour travailler avec des fichiers vidéo à plusieurs flux audio dans des applications .NET.

Les flux audio multiples remplissent plusieurs fonctions importantes dans les applications vidéo :

- **Prise en charge multilingue** : fournir des pistes audio en différentes langues
- **Pistes de commentaires** : inclure le commentaire du réalisateur ou une narration alternative
- **Variations de qualité audio** : proposer différents débits ou formats (stéréo/surround)
- **Canaux audio spéciaux** : prise en charge de l'audiodescription pour l'accessibilité

## Contexte technique sur la gestion des flux audio

### Comment VideoEditCore ouvre un clip

VideoEditCore construit sa timeline avec DirectShow Editing Services (DES). DES prend un flux audio d'un clip par le numéro de la broche de sortie audio du filtre source, et `AudioSource.StreamNumber` (l'argument `streamNumber` du constructeur d'`AudioSource`) est ce numéro.

VideoEditCore ouvre les fichiers WMV, ASF, WMA, WAV et MP3 avec les filtres de Windows, et tout autre clip (MP4, MKV, MOV, AVI, MPEG-TS, WebM et les autres) avec VisioForge FFMPEG Source du paquet `VisioForge.DotNet.Core.Redist.FFMPEG`. Les filtres LAV ne sont pas utilisés, même installés, et `DirectShow_Filters_Blacklist_Add` ne change pas le filtre qui ouvre un clip.

## Sélectionner un flux audio

FFMPEG Source donne à DES une seule broche audio : le premier flux audio du fichier.

- `StreamNumber = 0`, la valeur par défaut, prend le premier flux audio.
- `StreamNumber = 1` ou plus sur un clip ouvert avec FFMPEG Source échoue : `OnError` signale `Invalid stream number for a source` (`HRESULT=0x80040265`) et `StartAsync` renvoie `false`. Mesuré sur des fichiers MP4, MKV et AVI à deux flux audio.

## Approche recommandée

### Méthode du fichier audio externe

Pour utiliser un autre flux que le premier, enregistrez-le dans son propre fichier WAV ou MP3 et ajoutez ce fichier comme entrée audio, à côté de la vidéo du fichier d'origine :

```csharp
// La vidéo du fichier d'origine, l'audio de son deuxième flux enregistré en WAV
var duration = TimeSpan.FromSeconds(60);
await videoEdit.Input_AddVideoFileAsync(new VideoSource("movie.mkv", TimeSpan.Zero, duration));
await videoEdit.Input_AddAudioFileAsync(new AudioSource("movie-audio2.wav", TimeSpan.Zero, duration));
```

Tout outil qui extrait un flux audio convient ; avec la ligne de commande FFmpeg, `ffmpeg -i movie.mkv -map 0:a:1 movie-audio2.wav` enregistre le deuxième flux audio. Utilisez WAV ou MP3 pour ce fichier : VideoEditCore refuse un fichier uniquement audio dans un autre conteneur, comme M4A ou MKA, avec `No audio streams found in input file`.

Pour des exemples d'implémentation plus détaillés, consultez le tutoriel [Fusionner vidéo et audio sans réencodage](output-file-from-multiple-sources.md).

## Considérations de performance

Travailler avec plusieurs flux audio peut avoir un impact sur les performances, en particulier avec une vidéo haute résolution ou des exigences de traitement complexes. Tenez compte de ces stratégies d'optimisation :

- Pré-extraire les flux audio pour des projets d'édition complexes
- Utiliser l'accélération matérielle lorsqu'elle est disponible
- Mettre en œuvre des mécanismes de mise en tampon pour une lecture plus fluide
- Envisager un sous-échantillonnage temporaire pendant les opérations d'aperçu

## Composants et dépendances requis

Pour mettre en œuvre les techniques décrites dans ce guide, vous devrez inclure les dépendances suivantes :

- Redist Video Edit SDK [x86](https://www.nuget.org/packages/VisioForge.DotNet.Core.Redist.VideoEdit.x86/) [x64](https://www.nuget.org/packages/VisioForge.DotNet.Core.Redist.VideoEdit.x64/)
- Redist FFMPEG, qui ouvre MP4, MKV, MOV, AVI et les autres clips [x86](https://www.nuget.org/packages/VisioForge.DotNet.Core.Redist.FFMPEG.x86/) [x64](https://www.nuget.org/packages/VisioForge.DotNet.Core.Redist.FFMPEG.x64/)

Pour des informations sur le déploiement de ces dépendances sur les systèmes des utilisateurs finaux, consultez la [documentation de déploiement](../deployment.md).

## Conclusion

VideoEditCore prend le premier flux audio d'un clip. Pour en utiliser un autre, enregistrez-le dans un fichier WAV ou MP3 séparé et ajoutez ce fichier comme entrée audio, comme indiqué ci-dessus.

Pour des scénarios d'implémentation avancés et des exemples de code supplémentaires, consultez notre [dépôt GitHub](https://github.com/visioforge/.Net-SDK-s-samples).

---
Visitez notre page [GitHub](https://github.com/visioforge/.Net-SDK-s-samples) pour obtenir plus d'exemples de code.