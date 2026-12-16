---
title: "Empreinte vidéo pour la détection de piratage en C# .NET"
description: "Ajoutez la détection de piratage vidéo en C# avec le Video Fingerprinting SDK : empreintez chaque titre, scannez les téléversements et lisez les positions."
tags:
  - Video Fingerprinting SDK
  - .NET
  - Windows
  - macOS
  - Linux
  - Fingerprinting
  - C#
  - MP4
primary_api_classes:
  - VFPAnalyzer
  - VFPFingerprintSource
  - VFPFingerPrint

---

# Détection de piratage vidéo avec l'empreinte vidéo en C\#

Pour intégrer la détection de piratage vidéo à votre propre plateforme, utilisez une bibliothèque plutôt que d'écrire vous-même la vision par ordinateur : le Video Fingerprinting SDK de VisioForge calcule les empreintes et recherche une empreinte à l'intérieur d'une autre depuis C#. Générez l'empreinte de chacun de vos titres une seule fois et stockez les empreintes dans un catalogue ; ensuite, générez l'empreinte de chaque fichier téléversé par l'utilisateur et recherchez-la dans le catalogue. Les positions des correspondances montrent où un téléversement réutilise un titre.

## Comment fonctionne la détection de piratage vidéo

1. **Générez l'empreinte de chacun de vos titres une seule fois.** Générez une empreinte de recherche pour chaque film et stockez-la sous son identifiant de titre. C'est une tâche par lots unique ; ajouter un téléversement au catalogue ne relit pas les fichiers du catalogue.
2. **Générez l'empreinte de chaque téléversement.** Lorsqu'un fichier arrive, générez une empreinte de recherche pour lui.
3. **Analysez chaque téléversement par rapport au catalogue.** Pour chaque titre du catalogue, appelez `VFPAnalyzer.SearchAsync`. L'empreinte qui a le moins d'échantillons est l'aiguille et l'autre est la botte de foin.
4. **Décidez et enregistrez.** Un résultat est la liste des positions de départ où l'aiguille correspond. Stockez l'identifiant du titre et les positions pour révision ; une correspondance n'est signalée que lorsque le score de différence est inférieur au `maxDifference` que vous fournissez.

Le reste de cette page présente chaque étape en code, puis un programme complet qui les assemble.

## Installation et initialisation

Ajoutez les paquets correspondant au système d'exploitation et à l'architecture pour lesquels vous compilez :

- **Toutes les plateformes :** `VisioForge.DotNet.Core` et `VisioForge.DotNet.Core.Redist.VideoFingerprinting` (le moteur d'empreinte).
- **Windows x64 :** `VisioForge.CrossPlatform.Core.Windows.x64` et `VisioForge.CrossPlatform.Libav.Windows.x64` ; sous Windows ARM64 ou x86, utilisez les paquets `arm64` ou `x86`.
- **macOS :** `VisioForge.CrossPlatform.Core.macOS`.
- **Linux :** `VisioForge.CrossPlatform.Core.Linux.x64` ou `VisioForge.CrossPlatform.Core.Linux.arm64`, ainsi que les paquets GStreamer système de la section Configuration de Linux de [Prise en main](getting-started.md).

Sous Windows, les paquets CrossPlatform et Libav fournissent les bibliothèques natives de décodage ; sous macOS, `VisioForge.CrossPlatform.Core.macOS` inclut GStreamer ; sous Linux, le décodage utilise les paquets GStreamer système installés. Sans ce runtime natif, la source ne peut pas s'ouvrir et chaque appel d'empreinte renvoie `null`. Sous Windows, le framework cible du projet doit avoir le suffixe `-windows` (`net10.0-windows`), sous macOS `-macos` ; une cible `net10.0` simple est la version Linux. Le paquet de stockage MongoDB optionnel est `VisioForge.DotNet.VideoFingerprinting.MongoDB`.

Initialisez le SDK une fois au démarrage du processus, définissez la clé de licence et détruisez-le à l'arrêt :

```csharp
using VisioForge.Core;
using VisioForge.Core.VideoFingerPrinting;

await VisioForgeX.InitSDKAsync();
VFPAnalyzer.SetLicenseKey("TRIAL"); // remplacez par votre clé de licence
// ... travail ...
VisioForgeX.DestroySDK();
```

## Générer l'empreinte de chacun de vos titres

Une empreinte de recherche est produite par `VFPAnalyzer.GetSearchFingerprintForVideoFileAsync` :

```csharp
using VisioForge.Core.VideoFingerPrinting;

var source = new VFPFingerprintSource(titlePath);

var titleFp = await VFPAnalyzer.GetSearchFingerprintForVideoFileAsync(
    source,
    error => Console.WriteLine(error),
    progress => Console.WriteLine($"Indexing {titlePath}: {progress}%"));

if (titleFp != null)
{
    titleFp.Tag = titleId;
    titleFp.Save(Path.Combine(catalogDir, titleId + ".vsigx"));
}
```

À savoir sur cet appel :

- `new VFPFingerprintSource(path)` lit la durée du conteneur et définit `StopTime` et `OriginalDuration` sur la durée complète. Le constructeur lève `FileNotFoundException` si le fichier n'existe pas. Définissez `StartTime` et `StopTime` pour analyser seulement une plage du fichier, par exemple pour ignorer une longue intro ou le générique.
- `GetSearchFingerprintForVideoFileAsync` renvoie `null` lorsque le fichier ne peut pas être analysé. La raison est transmise à la fonction de rappel d'erreur ; la fonction de rappel de progression indique de 0 à 100.
- `VFPFingerPrint.Save(path)` écrit un fichier `.vsigx` : un JSON avec les métadonnées et les données binaires de l'empreinte. `VFPFingerPrint.Load(path)` et `Load(byte[])` le relisent, et `Save()` renvoie la même charge utile sous forme de `byte[]` pour votre propre stockage. L'empreinte comporte `ID`, `OriginalFilename`, `Duration`, `OriginalDuration`, `Width`, `Height`, `FrameRate`, `Tag` et `IgnoredAreas`.
- Les empreintes sont en version 2 par défaut : `Version = 2` et `SupportsMirrorDetection = true`. Elles prennent en charge la détection de miroir, que vous pouvez interroger explicitement (voir ci-dessous).
- Taille : l'empreinte stocke un échantillon de 112 octets par 100 ms de vidéo, soit 1,12 Ko par seconde de vidéo, environ 4 Mo par heure. Un catalogue de cent films de 90 minutes occupe environ 600 Mo en mémoire si vous le chargez entièrement.
- Les deux méthodes d'empreinte décodent avec des décodeurs logiciels (`DisableHWDecoders = true`, `UseAdvancedEngine = false`), donc l'indexation est un travail CPU et a sa place dans un traitement par lots en arrière-plan, pas dans une requête de téléversement.

### Où stocker le catalogue

- **Fichiers `.vsigx` séparés** : un fichier par titre, comme dans l'extrait ci-dessus. Simples à inspecter et à enrichir avec de nouveaux titres.
- **`VFPFingerPrintDB`** : un catalogue en un seul fichier d'éléments `VFPFingerPrint`. `Items` est la liste ; `Save(file)` et `Load(file)` lisent et écrivent tout le catalogue ; `ContainsFile(source)` et `GetFingerprint(source)` comparent par `OriginalFilename` et par les zones ignorées. `Load` renvoie une base de données vide lorsque le fichier est endommagé.
- **MongoDB** : le paquet optionnel `VisioForge.DotNet.VideoFingerprinting.MongoDB` fournit `VideoFingerprintDB` (le constructeur prend un nom de base de données et, en option, une chaîne de connexion), qui stocke les empreintes dans GridFS. `Upload(fingerprint)` en enregistre une, `LoadFromDB()` les charge toutes dans `Items`, et `RemoveByID` / `RemoveByName` suppriment des entrées.

Ces classes stockent et récupèrent des empreintes. Aucune ne recherche dans un catalogue à votre place ; la boucle de recherche fait l'objet de la section suivante. Consultez [Intégration de base de données](database-integration.md) pour les schémas et le code.

## Analyser les téléversements des utilisateurs à la recherche de correspondances

Chargez le catalogue une fois, puis comparez chaque téléversement à chaque titre :

```csharp
// catalogue : titleId -> VFPFingerPrint, chargé une fois au démarrage
var upload = await VFPAnalyzer.GetSearchFingerprintForVideoFileAsync(
    new VFPFingerprintSource(uploadPath),
    error => Console.WriteLine(error));

if (upload == null)
{
    return; // la fonction de rappel d'erreur a imprimé la cause
}

const int maxDifference = 500;

foreach (var (titleId, title) in catalog)
{
    // Toute l'aiguille doit correspondre à un segment continu de la botte de foin, donc
    // l'empreinte avec le moins d'échantillons est l'aiguille.
    bool uploadIsShort = upload.Data.Length <= title.Data.Length;
    var needle = uploadIsShort ? upload : title;
    var haystack = uploadIsShort ? title : upload;

    var positions = await VFPAnalyzer.SearchAsync(
        needle, haystack, needle.Duration, maxDifference, allowMultipleFragments: true);

    if (positions.Count == 0)
    {
        continue;
    }

    string where = uploadIsShort ? $"title {titleId}" : "the upload";
    foreach (var at in positions)
    {
        Console.WriteLine($"Match for {titleId}: {at:hh\\:mm\\:ss} in {where}");
    }
}
```

Les rôles `needle` et `haystack` suivent l'empreinte qui compte le moins d'échantillons (`Data.Length`) :

- **Téléversement plus court que le titre** (un clip, un extrait). Le téléversement est l'aiguille et le titre est la botte de foin. Chaque `TimeSpan` renvoyé est le début d'une occurrence correspondante dans le titre. Toute l'aiguille doit correspondre à un segment continu de la botte de foin, donc une bande-annonce montée à partir de nombreuses scènes ne correspond pas comme une seule aiguille.
- **Téléversement de la même longueur ou plus long** (un re-téléversement complet, éventuellement avec une intro). Le titre est l'aiguille et le téléversement est la botte de foin. Chaque `TimeSpan` renvoyé est le début du titre dans le téléversement.

Si le téléversement est une compilation montée de plusieurs extraits, aucune recherche unique ne les trouve tous ; seul un segment qui correspond à l'aiguille d'un bout à l'autre est signalé.

Pour détecter les téléversements qui ne contiennent que de courts extraits d'un titre long, conservez l'empreinte du titre entier et indexez aussi des fenêtres plus courtes : générez une empreinte pour chaque fenêtre du titre en définissant `StartTime` et `StopTime` sur son propre `VFPFingerprintSource`. Une fenêtre ne correspond que lorsqu'elle se trouve entièrement dans un segment continu de la botte de foin, donc une fenêtre qui franchit une coupe dans un téléversement compilé ne trouve aucune correspondance. Choisissez la longueur de fenêtre et le pas entre débuts de fenêtre de sorte que la fenêtre plus le pas ne dépasse pas l'extrait le plus court que vous voulez détecter : une grille de 1 minute sans chevauchement ne détecte pas les extraits de moins de deux minutes qui sont à cheval sur une limite, tandis que des fenêtres de 1 minute qui se chevauchent de 30 secondes tiennent toujours dans un extrait de 90 secondes ou plus. Une bande-annonce montée à partir de nombreuses scènes courtes ne correspond que si un plan contient une fenêtre entière. Recherchez chaque fenêtre avec la même règle de longueur qu'au-dessus : comparez `Data.Length` et faites de l'empreinte la plus courte l'aiguille, de sorte qu'une fenêtre est l'aiguille dans un téléversement plus long, et qu'un téléversement plus court que la fenêtre est l'aiguille dans cette fenêtre.

## Seuil et ce que renvoie une correspondance

`VFPAnalyzer.SearchAsync(needle, haystack, duration, maxDifference, allowMultipleFragments)` renvoie `Task<List<TimeSpan>>` :

- **Le résultat** est la liste des positions de départ, par ordre chronologique, à une résolution de 100 ms (multiples de 100 ms). Elle est vide quand rien n'est sous le seuil ou quand l'une des deux empreintes n'a pas de données.
- **Les positions sont relatives au début de la plage analysée.** Si le `VFPFingerprintSource` de la botte de foin avait `StartTime` défini, ajoutez-le à nouveau pour obtenir la position dans le fichier.
- **`duration`** est la longueur du fragment utilisée pour espacer les occurrences. Une valeur plus courte que l'empreinte de l'aiguille est traitée comme la longueur propre de l'aiguille. Avec `allowMultipleFragments: true`, les occurrences ne se chevauchent pas ; avec `false`, le résultat ne contient que la meilleure correspondance.
- **Toute l'aiguille doit tenir dans la botte de foin.** Une empreinte de recherche abandonne la dernière seconde partielle de sa vidéo, donc jusqu'à 0,9 seconde de l'aiguille, et jamais plus d'un dixième de celle-ci, peut dépasser la fin de la botte de foin.
- **`maxDifference`** est le score de différence moyen maximal accepté comme correspondance ; des valeurs plus basses exigent des correspondances plus proches. Ce n'est pas un pourcentage. Les applications de démonstration utilisent 200 à 1000 dans MMT (500 par défaut, curseur dans `MMT/MainWindow.xaml`) et 200 à 2000 dans MMT Live (1100 par défaut). Commencez par 500 : baissez-le lorsque des téléversements sans rapport correspondent, augmentez-le lorsque de vrais re-téléversements sont manqués.
- **Aucun score n'est renvoyé avec les positions.** `SearchAsync` indique où se trouve une correspondance, pas à quel point elle est proche. Lorsque votre file de révision a besoin du score, appelez la méthode synchrone `VFPSearch.Search(needle, 0, haystack, 0, out double difference, maxDifference)` : elle renvoie la position en secondes de la meilleure correspondance (`int.MaxValue` lorsque rien n'est sous le seuil) et le score de différence dans `difference`.
- **Miroirs.** Les empreintes créées par le SDK actuel sont en version 2 et prennent en charge la détection de miroir. `VFPSearch.SearchMirror(needle, haystack)` renvoie un `VFPComparisonResult` avec `TimeOffset` (en secondes), `Difference` et `MirrorMode` (aucun, horizontal, vertical, ou les deux pour une rotation à 180 degrés), ce qui vous permet d'enregistrer quand une copie a été retournée. `Success` indique seulement que la recherche a porté sur deux empreintes utilisables ; ce n'est pas un verdict de correspondance. Une correspondance est un `Difference` sous le seuil que vous choisissez, de la même manière que `maxDifference` décide pour `SearchAsync`.

Un seul appel recherche une aiguille dans une botte de foin. Il n'y a pas de valeur de confiance par correspondance au-delà du score de différence, et le seuil est la seule règle d'acceptation ; calibrez-le sur votre propre matériel, avec des copies réencodées et redimensionnées de vos titres comme vrais positifs et des téléversements sans rapport comme négatifs.

## Superpositions, rognages et téléversements redimensionnés

Les re-téléversements sont généralement transcodés, redimensionnés et réencodés, et les plateformes y incrustent souvent un logo ou une bannière. Le SDK est conçu pour trouver des correspondances après de telles transformations ; trois options de `VFPFingerprintSource` gèrent les parties fixes :

- **`IgnoredAreas`** : des rectangles mis à zéro dans chaque image que traite l'analyseur avant le calcul de l'empreinte. Utilisez-les pour le logo de l'utilisateur qui téléverse, une bannière de plateforme ou un compteur incrusté. `new Rect(left, top, right, bottom)` utilise les coordonnées en pixels de l'image analysée finale : le rognage (`CustomCropSize`) et le redimensionnement (`CustomResolution`) interviennent avant le masque, donc si vous définissez l'un ou l'autre, mesurez le rectangle sur l'image rognée et redimensionnée. Sous macOS et Linux, le masque découpe le rectangle à l'image, donc un rectangle qui dépasse le bord de l'image ne masque que sa partie à l'intérieur de l'image ; sous Windows, chaque rectangle doit tenir dans l'image. Les téléversements arrivent avec des résolutions inconnues : définissez donc le même `CustomResolution` sur les titres et les téléversements et placez le rectangle dans cet espace fixe. La liste est stockée avec l'empreinte de recherche. Masquez la même région sur le titre uniquement si la superposition fait aussi partie de l'original.
- **`CustomCropSize`** : rogne les bords de l'image avant l'analyse, par exemple pour retirer un letterbox ou un filigrane sur le bord.
- **`CustomResolution`** : redimensionne les images à une taille fixe avant l'analyse (`new Size(640, 360)`), ce qui standardise les images et réduit le travail de conversion et d'empreinte par image ; le décodage s'exécute toujours à la résolution source.

```csharp
using VisioForge.Core.Types;          // Rect, Size

var source = new VFPFingerprintSource(videoPath);
// Redimensionner en 640x360, puis masquer un filigrane fixe de 100x33 dans
// le coin inférieur droit de cette image. À utiliser pour titres et téléversements.
source.CustomResolution = new Size(640, 360);
source.IgnoredAreas.Add(new Rect(540, 327, 640, 360));
```

Utilisez le même `CustomResolution` sur les titres et les téléversements pour que les deux soient analysés à la même taille d'image et que le même rectangle de masque s'applique aux deux. Ajoutez `CustomCropSize` uniquement lorsque la géométrie est présente dans les deux.

## Exécuter la détection de piratage vidéo comme service en arrière-plan

Le SDK est une bibliothèque in-process. Il n'a ni point de terminaison REST, ni index de catalogue, ni file d'attente : le service qui l'entoure est donc le vôtre — un hook de téléversement, un stockage temporaire des fichiers, le catalogue, la boucle de recherche, une table de résultats et une étape de révision. Les éléments que le SDK décide sont le format d'empreinte et la comparaison ; ceux qu'il ne fournit pas sont :

- **L'indexation et la recherche du catalogue sont une boucle dans votre code.** Il n'existe pas d'index natif ni de recherche approchée des plus proches voisins. Chaque entrée du catalogue est un appel `SearchAsync` contre le téléversement. L'[exemple MMT](samples/mmt.md) fait exactement cela : il conserve les empreintes dans un `VFPFingerPrintDB`, génère une seule fois l'empreinte de chaque fichier et appelle `SearchAsync(ad, broadcast, ad.Duration, sliderValue, true)` pour chaque fragment et chaque enregistrement.
- **`SearchAsync` exécute la recherche native sur un thread du pool de threads** (`Task.Run`), donc l'attendre avec `await` ne bloque pas votre thread de requête. Les exemples l'appellent une paire à la fois ; combien de téléversements ou de titres votre service recherche en parallèle est votre décision et doit être testé en charge sur votre matériel.
- **Le décodage domine le coût.** Les deux méthodes d'empreinte utilisent un décodage logiciel. Le [tutoriel de recherche de fragments](samples/how-to-search-one-video-fragment-in-another.md) a mesuré un clip de 10 secondes en 480p recherché sur 2 heures 18 minutes de vidéo 720p, en trouvant les cinq occurrences en neuf minutes environ sur la machine de test. Indexez les titres dans une tâche par lots, générez une seule fois l'empreinte de chaque téléversement dans un worker et gardez la recherche elle-même hors du chemin de requête traité de façon synchrone.
- **Le catalogue réside en mémoire pendant la recherche.** Les empreintes font environ 4 Mo par heure de vidéo ; chargez les titres une fois par processus et réutilisez-les d'un téléversement à l'autre. Stockez le catalogue sous forme de fichiers `.vsigx`, de `VFPFingerPrintDB` ou de MongoDB GridFS, selon ce qui convient le mieux à vos opérations.
- **Stockez les preuves.** Enregistrez l'identifiant du téléversement, l'identifiant du titre correspondant, les positions, le seuil et la date dans votre propre base de données, et envoyez le résultat à une étape de révision avant tout avis de retrait.

## Exemple complet

Ce programme console fait les deux tâches : il indexe une seule fois chaque fichier `.mp4` de `titles/` dans `catalog/*.vsigx`, puis génère l'empreinte de chaque `.mp4` de `uploads/` et le recherche dans chaque titre du catalogue. Les positions sont imprimées au format `hh:mm:ss`.

```csharp
using System;
using System.Collections.Generic;
using System.IO;
using VisioForge.Core;
using VisioForge.Core.VideoFingerPrinting;
using static VisioForge.Core.VideoFingerPrinting.VFPAnalyzer;

await VisioForgeX.InitSDKAsync();
try
{
    SetLicenseKey("TRIAL");

    string titlesDir = args.Length > 0 ? args[0] : "titles";
    string uploadsDir = args.Length > 1 ? args[1] : "uploads";
    string catalogDir = args.Length > 2 ? args[2] : "catalog";
    Directory.CreateDirectory(catalogDir);

    // 1. Indexer chaque titre une seule fois et conserver son empreinte dans un fichier .vsigx.
    var catalog = new Dictionary<string, VFPFingerPrint>();
    foreach (var titlePath in Directory.GetFiles(titlesDir, "*.mp4"))
    {
        string id = Path.GetFileNameWithoutExtension(titlePath);
        string fpPath = Path.Combine(catalogDir, id + ".vsigx");

        if (!File.Exists(fpPath))
        {
            var titleFp = await GetSearchFingerprintForVideoFileAsync(
                new VFPFingerprintSource(titlePath), Console.WriteLine);
            if (titleFp == null)
            {
                continue;
            }
            titleFp.Save(fpPath);
        }

        catalog[id] = VFPFingerPrint.Load(fpPath);
    }
    Console.WriteLine($"Catalog: {catalog.Count} title(s)");

    // 2. Générer l'empreinte de chaque téléversement une seule fois et la rechercher dans chaque titre.
    const int maxDifference = 500;
    foreach (var uploadPath in Directory.GetFiles(uploadsDir, "*.mp4"))
    {
        var upload = await GetSearchFingerprintForVideoFileAsync(
            new VFPFingerprintSource(uploadPath), Console.WriteLine);
        if (upload == null)
        {
            continue;
        }

        bool flagged = false;
        foreach (var (titleId, title) in catalog)
        {
            bool uploadIsShort = upload.Data.Length <= title.Data.Length;
            var needle = uploadIsShort ? upload : title;
            var haystack = uploadIsShort ? title : upload;

            var positions = await SearchAsync(
                needle, haystack, needle.Duration, maxDifference, true);
            if (positions.Count == 0)
            {
                continue;
            }

            flagged = true;
            string where = uploadIsShort ? $"title {titleId}" : "the upload";
            foreach (var at in positions)
            {
                Console.WriteLine(
                    $"{Path.GetFileName(uploadPath)} matches {titleId} at {at:hh\\:mm\\:ss} in {where}");
            }
        }

        if (!flagged)
        {
            Console.WriteLine($"{Path.GetFileName(uploadPath)}: no match");
        }
    }
}
finally
{
    VisioForgeX.DestroySDK();
}
```

Créez les dossiers à côté du programme, placez vos films dans `titles/` et les téléversements de test dans `uploads/`, puis exécutez `dotnet run`. Le fichier de projet a besoin des paquets listés sous [Installation et initialisation](#installation-et-initialisation) ; le projet de tutoriel [find-clip-short-console](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Video%20Fingerprinting%20SDK/_VideoTutorials/find-clip-short-console) est une référence complète pour Windows x64. Sans clé de licence, le SDK fonctionne en mode d'essai. Sous Windows, la version d'essai affiche une boîte de dialogue modale « Unregistered version of Video Fingerprinting SDK! » au premier appel d'empreinte, une fois par processus, et l'appel se bloque jusqu'à ce que vous cliquiez sur OK ; cliquez sur OK pour cette exécution console et définissez une clé de licence pour tout service ou worker sans interface.

## Applications d'exemple

Les applications prêtes à l'emploi du SDK couvrent les briques présentées ci-dessus :

- **[MMT — Media Monitoring Tool](samples/mmt.md)** ([GitHub](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Video%20Fingerprinting%20SDK/MMT)) : la démo qui exécute la boucle du catalogue ; elle génère et met en cache une empreinte par fichier dans `VFPFingerPrintDB`, puis recherche chaque fragment dans chaque enregistrement avec `SearchAsync` et liste les positions trouvées. Elle utilise la même séquence d'appels que la détection de re-téléversements, le catalogue contenant les aiguilles courtes (publicités) recherchées dans les enregistrements plus longs.
- **[DVS — Duplicate Video Scanner](samples/dvs.md)** ([GitHub](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Video%20Fingerprinting%20SDK/DVS)) : le cas vidéo entière ; il compare chaque paire avec `VFPAnalyzer.Compare` et regroupe les doublons. Utilisez-le lorsque vous devez trouver des copies déjà présentes dans une archive plutôt que rechercher un nouveau téléversement.
- **[MMT Live](samples/mmt-live.md)** ([GitHub](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Video%20Fingerprinting%20SDK/MMT%20Live)) : la version en temps réel de la boucle de surveillance, pour un flux en direct ou une diffusion au lieu de fichiers sur disque.
- **[find-clip-short-console](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Video%20Fingerprinting%20SDK/_VideoTutorials/find-clip-short-console)** : la recherche console minimale d'un clip dans une vidéo (le code du [tutoriel de recherche de fragments](samples/how-to-search-one-video-fragment-in-another.md)).
- **[VFP Gen](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Video%20Fingerprinting%20SDK/Console/vfp_gen)** et **[VFP Search](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Video%20Fingerprinting%20SDK/Console/vfp_search)** : des outils en ligne de commande qui écrivent une empreinte `.vsigx` et recherchent une empreinte enregistrée dans une autre.

Le SDK ne fournit ni service de re-téléversement prêt à l'emploi ni API REST hébergée ; le programme complet ci-dessus est la forme à adapter.

## Étapes suivantes

- [Détection de contenu vidéo piraté](https://www.visioforge.com/fr/detecting-pirated-video-content) : comment le SDK signale les téléversements piratés — flux de travail, faits clés et exemple en C#.
- [Comprendre l'empreinte vidéo](../understanding-video-fingerprinting.md) : comment fonctionnent les empreintes et la comparaison.
- [Cas d'usage de l'empreinte vidéo](../use-cases.md) : scénarios de protection des droits d'auteur, de détection publicitaire et de déduplication d'archives.
- [Comment comparer deux fichiers vidéo](samples/how-to-compare-two-video-files.md) : le guide de comparaison de vidéos entières.
- [Intégration de base de données](database-integration.md) : stocker les empreintes dans MongoDB, SQL Server et PostgreSQL.
- [Documentation du Video Fingerprinting SDK](../index.md) : vue d'ensemble du SDK, plateformes prises en charge et tous les guides.
- [Référence de l'API](api.md) : l'API .NET complète.
- [Page produit](https://www.visioforge.com/fr/video-fingerprinting-sdk)
