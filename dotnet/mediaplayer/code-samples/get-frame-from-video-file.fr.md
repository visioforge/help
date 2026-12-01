---
title: Extraire des images vidéo en C# .NET — Bitmap, Byte[]
description: Obtenez des images vidéo sous forme de Bitmap, SKBitmap ou tableaux d'octets avec VisioForge Media Player SDK .NET. Positionnez à tout horodatage.
tags:
  - Media Player SDK
  - .NET
  - MediaPlayerCore
  - VideoEditCore
  - Windows
  - Playback
  - Editing
  - MP4
  - C#
primary_api_classes:
  - MediaInfoReaderX
  - VideoEditCore
  - MediaPlayerCore
  - ExtractFrameWithVideoEditCore
  - ExtractFrameWithMediaPlayerCore

video:
  id: 2GXm1FzzOxA
  upload_date: 2026-12-01T11:10:43Z
  duration: PT9M18S
---

# Extraction d'images vidéo depuis des fichiers vidéo en .NET

[Media Player SDK .NET](https://www.visioforge.com/media-player-sdk-net){ .md-button .md-button--primary target="_blank" }

L'extraction d'images vidéo est une exigence courante dans de nombreuses applications multimédias. Que vous construisiez un outil d'édition vidéo, créiez des miniatures ou effectuiez une analyse vidéo, extraire des images spécifiques de fichiers vidéo est une capacité essentielle. Ce guide explique les différentes approches pour capturer des images depuis des fichiers vidéo dans des applications .NET.

!!! tip "Agents de codage IA : utilisez le serveur MCP VisioForge"

    Vous développez ceci avec **Claude Code**, **Cursor** ou un autre agent de codage IA ?
    Connectez-vous au [serveur MCP public VisioForge](../../general/mcp-server-usage.md)
    à l'adresse `https://mcp.visioforge.com/mcp` pour des recherches API structurées,
    des exemples de code exécutables et des guides de déploiement — plus précis qu'un
    grep sur `llms.txt`. Aucune authentification requise.

    Claude Code : `claude mcp add --transport http visioforge-sdk https://mcp.visioforge.com/mcp`

## Pourquoi extraire des images vidéo ?

Il existe de nombreux cas d'usage pour l'extraction d'images vidéo :

- Création d'images miniatures pour les galeries vidéo
- Extraction d'images-clés pour l'analyse vidéo
- Génération d'images d'aperçu à des horodatages spécifiques
- Construction d'outils d'édition vidéo avec une précision image par image
- Création de séquences en accéléré à partir de séquences vidéo
- Capture d'images fixes depuis des enregistrements vidéo

## Comprendre l'extraction d'images vidéo

Les fichiers vidéo contiennent des séquences d'images affichées à des intervalles spécifiques pour créer l'illusion du mouvement. Lors de l'extraction d'une image, vous capturez essentiellement une seule image à un horodatage spécifique dans la vidéo. Ce processus implique :

1. Ouvrir le fichier vidéo
2. Se positionner à l'horodatage spécifique
3. Décoder les données de l'image
4. La convertir en format d'image

## Méthodes d'extraction d'images en .NET

Il existe plusieurs approches pour extraire des images de fichiers vidéo en .NET, selon vos exigences et votre environnement.

### Utilisation des composants SDK spécifiques à Windows

Pour les applications Windows uniquement, les composants SDK classiques offrent des méthodes simples pour l'extraction d'images :

```csharp
// Utilisation de VideoEditCore pour l'extraction d'image
using VisioForge.Core.VideoEdit;
using VisioForge.Core.Types.MediaPlayer;

public void ExtractFrameWithVideoEditCore()
{
    var videoEdit = new VideoEditCore();
    var bitmap = videoEdit.Helpful_GetFrameFromFile(
        "C:\\Videos\\sample.mp4",
        TimeSpan.FromSeconds(5),
        oldWay: false,
        MediaPlayerSourceMode.FFMPEG);
    bitmap.Save("C:\\Output\\frame.png");
}

// Utilisation de MediaPlayerCore pour l'extraction d'image
using VisioForge.Core.MediaPlayer;
using VisioForge.Core.Types.MediaPlayer;

public void ExtractFrameWithMediaPlayerCore()
{
    var mediaPlayer = new MediaPlayerCore();
    var bitmap = mediaPlayer.Helpful_GetFrameFromFile(
        "C:\\Videos\\sample.mp4",
        TimeSpan.FromSeconds(10),
        oldWay: false,
        MediaPlayerSourceMode.FFMPEG);
    bitmap.Save("C:\\Output\\frame.png");
}
```

La méthode `Helpful_GetFrameFromFile` simplifie le processus en gérant l'ouverture du fichier, le positionnement et le décodage de l'image en un seul appel. Les quatre arguments sont obligatoires : le chemin du fichier, l'horodatage de positionnement, un flag `oldWay` (passez `false` pour le chemin de décodeur moderne) et un sélecteur de moteur `MediaPlayerSourceMode` (`FFMPEG` ou `File_DS`).

### Solutions multiplateformes avec le moteur X

Les applications .NET modernes doivent souvent fonctionner sur plusieurs plateformes. Le moteur X fournit des capacités multiplateformes pour l'extraction d'images vidéo :

#### Extraction d'images sous forme de System.Drawing.Bitmap

L'approche la plus courante consiste à extraire les images sous forme d'objets `System.Drawing.Bitmap` :

```csharp
using VisioForge.Core.MediaInfoReaderX;

public void ExtractFrameAsBitmap()
{
    // Extraire l'image au début de la vidéo (TimeSpan.Zero)
    var bitmap = MediaInfoReaderX.GetFileSnapshotBitmap("C:\\Videos\\sample.mp4", TimeSpan.Zero);
    
    // Extraire une image à 30 secondes dans la vidéo
    var frame30sec = MediaInfoReaderX.GetFileSnapshotBitmap("C:\\Videos\\sample.mp4", TimeSpan.FromSeconds(30));
    
    // Enregistrer l'image extraite
    bitmap.Save("C:\\Output\\first-frame.png");
    frame30sec.Save("C:\\Output\\frame-30sec.png");
}
```

#### Extraction d'images sous forme de bitmaps SkiaSharp

Pour les applications utilisant SkiaSharp pour le traitement graphique, vous pouvez extraire les images directement sous forme d'objets `SKBitmap` :

```csharp
using VisioForge.Core.MediaInfoReaderX;
using SkiaSharp;

public void ExtractFrameAsSkiaBitmap()
{
    // Extraire l'image à 15 secondes dans la vidéo
    var skBitmap = MediaInfoReaderX.GetFileSnapshotSKBitmap("C:\\Videos\\sample.mp4", TimeSpan.FromSeconds(15));
    
    // Travailler avec le SKBitmap
    using (var image = SKImage.FromBitmap(skBitmap))
    using (var data = image.Encode(SKEncodedImageFormat.Png, 100))
    using (var stream = File.OpenWrite("C:\\Output\\frame-skia.png"))
    {
        data.SaveTo(stream);
    }
}
```

#### Enregistrer une image par minute en PNG

Une application console complète : elle enregistre neuf images en fichiers PNG, une par minute de 0:30 à 8:30. `GetFileSnapshotSKBitmap` renvoie `null` quand il n'y a pas d'image à une position, par exemple après la fin du fichier, et cette position est ignorée. `SKBitmap.Encode` écrit le PNG. Sur un film H.264 de 10 minutes en 1280x720, les neuf images ont pris environ trois secondes.

```csharp
using System;
using System.IO;
using SkiaSharp;
using VisioForge.Core;
using VisioForge.Core.MediaInfoReaderX;

await VisioForgeX.InitSDKAsync();
for (var sec = 30; sec < 540; sec += 60)
{
    using var frame = MediaInfoReaderX
        .GetFileSnapshotSKBitmap("movie.mp4",
            TimeSpan.FromSeconds(sec));
    if (frame == null) continue;
    using var png = frame.Encode(
        SKEncodedImageFormat.Png, 100);
    File.WriteAllBytes($"frame-{sec}.png",
        png.ToArray());
}
VisioForgeX.DestroySDK();
```

Le projet complet est [extract-frames-short-console](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Player%20SDK%20X/_VideoTutorials/extract-frames-short-console), une application console Windows x64 qui référence les paquets natifs du SDK pour cette plateforme, `VisioForge.CrossPlatform.Core.Windows.x64` et `VisioForge.CrossPlatform.Libav.Windows.x64`. Les noms de fichier sont relatifs au répertoire de travail : placez donc `movie.mp4` dans le dossier depuis lequel vous lancez l'application.

Le tutoriel vidéo construit une application WPF sur le même appel : il répartit les images sur le fichier, les affiche en miniatures et les enregistre en PNG.

<div class="video-wrapper">
  <iframe src="https://www.youtube.com/embed/2GXm1FzzOxA?controls=1" title="Extraire des images d'une vidéo en C# WPF - tutoriel YouTube" frameborder="0" allowfullscreen></iframe>
</div>

[Code source sur GitHub](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Player%20SDK%20X/_VideoTutorials/extract-frames-csharp-wpf)

??? note "Transcription de la vidéo"

    **Ce que nous construisons**

    Extrayons des images et des vignettes d'un fichier vidéo dans une application C# WPF, avec le VisioForge Media Player SDK. Voici ce que nous allons construire. Choisissez un fichier vidéo et le nombre d'images souhaité. L'application les répartit uniformément sur le fichier, extrait chacune d'elles et les affiche sous forme de vignettes avec leur temps. Cliquez sur une vignette pour la voir en taille réelle, et enregistrez une image ou toutes en fichiers PNG. Voici l'application terminée, avec huit images de Big Buck Bunny, de la Blender Foundation, sous une licence Creative Commons Attribution.

    **Prérequis**

    Il vous faut Windows 10 ou 11, et Visual Studio 2026 avec la charge de travail Développement desktop .NET. Le projet est une application WPF sur .NET 10. Et un fichier vidéo dont le conteneur indique sa durée, comme la plupart des fichiers. L'API des images est MediaInfoReaderX, et les mêmes appels fonctionnent sur macOS, Linux, Android et iOS.

    **Créer un projet WPF**

    Dans Visual Studio, créez un nouveau projet. Recherchez WPF et choisissez WPF Application pour C#. Nommez le projet ExtractFramesWpf. Choisissez .NET 10 et cliquez sur Create. Visual Studio ouvre MainWindow.xaml, avec le concepteur en haut et le XAML en bas.

    **Ajouter les paquets NuGet**

    Ajoutez maintenant trois paquets NuGet. Le Media Player SDK lui-même. CrossPlatform Core, le runtime GStreamer sur lequel le SDK est construit. Et CrossPlatform Libav, avec les codecs FFmpeg qui décodent la plupart des fichiers vidéo. Ou utilisez le NuGet Package Manager : cliquez droit sur le projet, Manage NuGet Packages, et installez VisioForge.DotNet.MediaPlayer depuis l'onglet Browse. Installez ensuite les paquets Core et Libav pour Windows x64. L'onglet Installed liste les trois. Ce sont des paquets x64, alors définissez PlatformTarget sur x64 dans le fichier projet.

    **Construire la fenêtre en XAML**

    La fenêtre est écrite en XAML : la barre d'outils en haut, les vignettes à gauche et l'aperçu à droite, et le concepteur la dessine immédiatement. La fenêtre nomme ses gestionnaires Loaded et Closing. La grille a trois lignes, la barre d'outils, les images et une ligne d'état, et deux colonnes : les vignettes, et l'aperçu sur le double de leur largeur. La barre d'outils contient une zone de texte pour le fichier avec un bouton de parcours, un curseur qui choisit de quatre à seize images avec sa valeur à côté, et les boutons Extract et Save all. Les deux boutons démarrent désactivés : Extract jusqu'au chargement du SDK, et Save all jusqu'à ce qu'il y ait des images. Les vignettes sont un ListBox. Son panneau d'éléments est un WrapPanel, elles remplissent donc des rangées. Chaque élément est une image de 160 pixels de large avec son temps en dessous, liée à un objet Frame que nous écrivons ensuite. L'aperçu est une seule Image à droite. Sous les images viennent la ligne d'état et le bouton Save frame.

    **Le code-behind**

    MainWindow.xaml.cs commence par ces usings : les espaces de noms WPF, Microsoft.Win32 pour les boîtes de dialogue, SkiaSharp pour le bitmap de l'image, et les espaces de noms VisioForge. Chaque image extraite est une petite classe : sa position dans le fichier, le temps à afficher, avec les millisecondes, l'image en octets PNG, et la vignette à laquelle la liste se lie. La fenêtre garde une collection observable d'images, qui est la source d'éléments de la liste, et une source de jetons d'annulation, pour une fermeture pendant une extraction.

    **Initialiser le SDK**

    Au chargement de la fenêtre, exécutez await VisioForgeX.InitSDKAsync une fois, puis activez Extract. Si la fenêtre a été fermée entre-temps, elle se ferme maintenant que le SDK est prêt.

    **Répartir les images sur le fichier**

    Le bouton de parcours affiche un OpenFileDialog filtré sur les fichiers vidéo. Extract désactive les boutons, efface les anciennes images et attend ExtractAsync avec le fichier, le nombre du curseur et le jeton. Ensuite les boutons reviennent. ExtractAsync a d'abord besoin de la durée du fichier, et MediaInfoReaderX la lit. OpenAsync renvoie false quand il ne peut pas lire le fichier, et le premier flux vidéo porte la durée. Un fichier sans flux vidéo s'arrête ici avec un message, et de même un fichier qui n'indique pas sa durée. Puis une boucle, une passe par image. Elle découpe la vidéo en parts égales et prend le milieu de chacune, ainsi aucune image ne tombe sur le tout premier ni le tout dernier instant du fichier. La ligne d'état compte au fil de la progression.

    **Extraire une image**

    C'est toute l'extraction : un seul appel. GetFileSnapshotSKBitmap ouvre le fichier, se positionne à l'endroit voulu, décode une image et la renvoie sous forme de bitmap SkiaSharp, ou null quand il n'y a pas d'image à cet endroit. Il bloque pendant le décodage, il s'exécute donc dans Task.Run, hors du thread d'interface. Le bitmap est encodé en octets PNG immédiatement, puis libéré. Chaque image revenue rejoint la liste, avec une vignette décodée à 320 pixels de large : le double des 160 à l'écran, pour qu'elle reste nette sur un écran à haute densité. Enfin, la ligne d'état indique combien d'images sont sorties. LoadImage transforme les octets PNG en image WPF. DecodePixelWidth la décode plus petite pour une vignette, et zéro garde l'image complète. Freeze la rend en lecture seule, ce qui la rend aussi moins coûteuse à dessiner.

    **Aperçu et enregistrement**

    Sélectionner une vignette décode son image complète dans l'aperçu et active Save frame. Un fichier enregistré porte le nom du temps de l'image, avec les millisecondes, ainsi deux images proches ne partagent jamais un nom. Save frame affiche un SaveFileDialog avec ce nom, et écrit les octets PNG tels quels, sans second encodage. Une erreur d'écriture va dans la ligne d'état. Save all demande un dossier avec OpenFolderDialog, nouveau dans .NET 8, et y écrit chaque image sous son propre nom.

    **Fermer la fenêtre**

    Extract est désactivé pendant le chargement du SDK et pendant l'extraction des images. Une fermeture à ce moment-là annule le jeton et attend : l'appel d'instantané revient sans image, la boucle s'arrête et la fenêtre se ferme d'elle-même. Sinon, DestroySDK libère le SDK.

    **Lancer l'application**

    Exécutez l'application depuis Visual Studio. Une fois le SDK chargé, Extract est activé. Cliquez sur le bouton de parcours et choisissez la vidéo. Cliquez sur Extract. Les images arrivent une à une, chacune avec son temps. Cliquez sur une vignette pour voir l'image en taille réelle. Save frame propose un nom de fichier fait du temps de l'image. Enregistrez-le. Faites glisser le curseur à seize et extrayez de nouveau : deux fois plus d'images, plus rapprochées. Save all demande un dossier et y écrit les seize images, et la ligne d'état indique où. Fermez ensuite la fenêtre.

    **Erreurs fréquentes**

    Quelques erreurs courantes. Appeler GetFileSnapshotSKBitmap sur le thread d'interface : il bloque pendant le décodage, et la fenêtre se fige. Ne pas vérifier null : au-delà de la fin du fichier il n'y a pas d'image. Un fichier dans lequel on ne peut pas se positionner : l'image vient alors du début, et le temps affiché est celui que vous avez demandé, pas celui que vous avez obtenu. Certains formats donnent l'image décodable la plus proche plutôt que l'exacte. Et oublier le paquet Libav : la plupart des fichiers vidéo ne se décodent alors pas.

    **Étapes suivantes**

    Il existe aussi des guides pour les mêmes images en Bitmap ou en octets RGB bruts, pour un lecteur vidéo complet avec une ligne de temps, pour trouver un moment d'une vidéo en le décrivant en texte, et pour déployer les redists avec votre application. Le code source complet est sur GitHub, et la documentation sur visioforge.com/help. Merci d'avoir regardé.

#### Travail avec des données RGB brutes

Pour des scénarios plus avancés ou lorsque vous avez besoin d'une manipulation directe des pixels, vous pouvez extraire les images sous forme de tableaux d'octets RGB :

```csharp
using VisioForge.Core.MediaInfoReaderX;

public void ExtractFrameAsRGBArray()
{
    // GetFileSnapshotRGB retourne Tuple<byte[], int, int> : pixels + largeur + hauteur.
    var snapshot = MediaInfoReaderX.GetFileSnapshotRGB("C:\\Videos\\sample.mp4", TimeSpan.FromSeconds(20));
    byte[] rgbData = snapshot.Item1;
    int width = snapshot.Item2;
    int height = snapshot.Item3;

    // Traiter les données RGB — le tampon contient les valeurs R, G, B pour chaque pixel ; largeur et
    // hauteur viennent directement du tuple, donc aucun appel séparé de métadonnées n'est nécessaire.
}
```

## Bonnes pratiques pour l'extraction d'images vidéo

Lors de l'implémentation de l'extraction d'images vidéo dans vos applications, considérez ces bonnes pratiques :

### Considérations de performance

- L'extraction d'images peut être gourmande en CPU, en particulier pour les vidéos haute résolution
- Envisagez d'implémenter des mécanismes de cache pour les images fréquemment consultées
- Pour l'extraction par lots, implémentez un traitement parallèle lorsque c'est approprié

```csharp
// Exemple d'extraction d'images en parallèle
public void ExtractMultipleFramesInParallel(string videoPath, TimeSpan[] timestamps)
{
    Parallel.ForEach(timestamps, timestamp => {
        var bitmap = MediaInfoReaderX.GetFileSnapshotBitmap(videoPath, timestamp);
        bitmap.Save($"C:\\Output\\frame-{timestamp.TotalSeconds}.png");
    });
}
```

### Gestion des erreurs

Implémentez toujours une gestion d'erreur appropriée lors du travail avec des fichiers vidéo :

```csharp
public Bitmap SafeExtractFrame(string videoPath, TimeSpan position)
{
    try
    {
        return MediaInfoReaderX.GetFileSnapshotBitmap(videoPath, position);
    }
    catch (FileNotFoundException)
    {
        Console.WriteLine("Video file not found");
    }
    catch (InvalidOperationException)
    {
        Console.WriteLine("Invalid position in video");
    }
    catch (Exception ex)
    {
        Console.WriteLine($"Error extracting frame: {ex.Message}");
    }
    
    return null;
}
```

### Gestion de la mémoire

Une gestion correcte de la mémoire est cruciale, en particulier lors du travail avec de grands fichiers vidéo :

```csharp
public void ExtractFrameWithProperDisposal()
{
    Bitmap bitmap = null;
    try
    {
        bitmap = MediaInfoReaderX.GetFileSnapshotBitmap("C:\\Videos\\sample.mp4", TimeSpan.FromSeconds(5));
        // Traiter le bitmap...
    }
    finally
    {
        bitmap?.Dispose();
    }
}
```

## Applications courantes

L'extraction d'images est utilisée dans diverses applications multimédias :

- **Lecteurs vidéo** : génération de miniatures d'aperçu
- **Bibliothèques multimédias** : création de miniatures vidéo pour les vues en galerie
- **Analyse vidéo** : extraction d'images pour le traitement de vision par ordinateur
- **Gestion de contenu** : création d'images d'aperçu pour les ressources vidéo
- **Édition vidéo** : fourniture d'une référence visuelle pour l'édition de timeline

## Conclusion

L'extraction d'images depuis des fichiers vidéo est une capacité puissante pour les développeurs .NET travaillant avec du contenu multimédia. Que vous construisiez des applications spécifiques à Windows ou des solutions multiplateformes, les méthodes décrites dans ce guide fournissent des moyens efficaces de capturer et de travailler avec des images vidéo.

En comprenant les différentes approches et en suivant les bonnes pratiques, vous pouvez implémenter une fonctionnalité robuste d'extraction d'images dans vos applications .NET.

## Voir aussi

Une fois que vous savez extraire une image à n'importe quel horodatage, vous pouvez indexer et rechercher tout le fichier par son contenu :

- [Recherche vidéo sémantique](../../general/ai/semantic-video-search.md) — retrouvez un moment en le décrivant en texte simple, puis positionnez-vous à cet horodatage pour extraire l'image.
- [Détection à vocabulaire ouvert](../../general/ai/open-vocabulary-detection.md) — détectez tout objet que vous pouvez nommer dans une invite textuelle, sans données d'entraînement.

---
Pour plus d'exemples de code, visitez notre [dépôt GitHub](https://github.com/visioforge/.Net-SDK-s-samples).
