---
title: Lire et écrire des sous-titres CEA-608/708 en C# .NET
description: Lisez en C# les sous-titres CEA-608/708 de vidéos H.264, H.265 et MPEG-TS et exportez-les en SRT ou VTT, ou écrivez dans la vidéo ceux d'un SCC ou SRT.
sidebar_label: Sous-titres codés
tags:
  - Media Blocks SDK
  - .NET
  - Windows
  - macOS
  - Linux
  - Android
  - iOS
primary_api_classes:
  - CCExtractorBlock
  - H264CCExtractorBlock
  - H265CCExtractorBlock
  - ClosedCaptionDecoderBlock
  - ClosedCaptionOverlayBlock
  - CCCombinerBlock
  - H264CCInserterBlock
  - H265CCInserterBlock
  - SCCSourceBlock
  - TextToCaptionBlock
  - CCConverterBlock

---

# Blocs de sous-titres codés

[Media Blocks SDK .NET](https://www.visioforge.com/media-blocks-sdk-net){ .md-button .md-button--primary target="_blank" }

CEA-608 et CEA-708 sont les sous-titres codés (closed captions) de la télévision nord-américaine. Ils voyagent dans le flux vidéo lui-même et non dans une piste de sous-titres : un lecteur ne les voit que s'il les cherche à cet endroit. Ces blocs lisent les sous-titres de la vidéo et en écrivent de nouveaux. La lecture donne le texte horodaté et peut dessiner les sous-titres sur les images. L'écriture prend les sous-titres d'un fichier SCC ou du texte d'un fichier SRT.

| Bloc | Rôle |
| --- | --- |
| `CCExtractorBlock` | Extrait les sous-titres de la vidéo décodée |
| `H264CCExtractorBlock` | Lit les sous-titres d'un flux H.264 encodé |
| `H265CCExtractorBlock` | Lit les sous-titres d'un flux H.265 encodé |
| `ClosedCaptionDecoderBlock` | Déclenche un événement avec le texte de chaque sous-titre et écrit des fichiers SRT et VTT |
| `ClosedCaptionOverlayBlock` | Dessine les sous-titres sur la vidéo décodée |
| `CCCombinerBlock` | Attache un flux de sous-titres à la vidéo, image par image |
| `H264CCInserterBlock` | Écrit les sous-titres attachés dans un flux H.264 encodé |
| `H265CCInserterBlock` | Écrit les sous-titres attachés dans un flux H.265 encodé |
| `SCCSourceBlock` | Lit les sous-titres d'un fichier Scenarist Closed Caption (.scc) |
| `TextToCaptionBlock` | Convertit du texte, comme les entrées d'un fichier SRT, en sous-titres CEA-608 |
| `CCConverterBlock` | Convertit un flux de sous-titres dans un autre format CEA-608/708 |

## Ce qui peut être lu

`ClosedCaptionDecoderBlock` lit le texte des canaux CEA-608 CC1 à CC4. Les diffusions avec sous-titres CEA-708 contiennent généralement aussi les CEA-608, et ce sont eux qui sont lus. Un flux qui ne contient que des sous-titres CEA-708 ne donne aucun texte. `ClosedCaptionOverlayBlock` dessine les deux types et peut donc afficher ces sous-titres sur la vidéo.

## Enregistrer les sous-titres d'un fichier en SRT

Si vous n'avez besoin que du texte, lisez le flux encodé. La vidéo n'est pas décodée et le fichier est traité plus vite qu'en temps réel.

```mermaid
graph LR;
    BasicFileSourceBlock-->QTDemuxBlock;
    QTDemuxBlock-->H264CCExtractorBlock;
    H264CCExtractorBlock-->ClosedCaptionDecoderBlock;
```

```csharp
var pipeline = new MediaBlocksPipeline();

var source = new BasicFileSourceBlock("input.mp4");
var demux = new QTDemuxBlock(renderVideo: true, renderAudio: false);
var extractor = new H264CCExtractorBlock();
var decoder = new ClosedCaptionDecoderBlock(new ClosedCaptionDecoderSettings
{
    Channel = ClosedCaptionChannel.CC1,
    OutputSrtPath = "captions.srt",
    OutputVttPath = "captions.vtt"
});

decoder.OnClosedCaptionDecoded += (sender, e) =>
    Console.WriteLine($"{e.StartTime} - {e.EndTime}: {e.Text}");

pipeline.Connect(source.Output, demux.Input);
pipeline.Connect(demux.VideoOutput, extractor.Input);
pipeline.Connect(extractor.Output, decoder.Input);

await pipeline.StartAsync();
```

Pour H.265, utilisez `H265CCExtractorBlock`. Pour un fichier MPEG-TS, utilisez `MPEGTSDemuxBlock` à la place de `QTDemuxBlock`.

Certains fichiers MOV placent les sous-titres dans une piste à part. Créez le démultiplexeur avec `renderSubtitle: true` et connectez sa sortie `SubtitleOutput` directement à `ClosedCaptionDecoderBlock`.

## Afficher les sous-titres pendant la lecture

`CCExtractorBlock` laisse passer la vidéo par `Output` et fournit les sous-titres sur `CaptionOutput`. Vous pouvez laisser `CaptionOutput` non connectée.

```mermaid
graph LR;
    UniversalSourceBlock-->CCExtractorBlock;
    CCExtractorBlock-- vidéo -->ClosedCaptionOverlayBlock;
    ClosedCaptionOverlayBlock-->VideoRendererBlock;
    CCExtractorBlock-- sous-titres -->ClosedCaptionDecoderBlock;
```

```csharp
var pipeline = new MediaBlocksPipeline();

var settings = await UniversalSourceSettings.CreateAsync("input.mp4", renderAudio: false);
var source = new UniversalSourceBlock(settings);
var extractor = new CCExtractorBlock();
var decoder = new ClosedCaptionDecoderBlock();
var overlay = new ClosedCaptionOverlayBlock();
var renderer = new VideoRendererBlock(pipeline, VideoView1);

pipeline.Connect(source.VideoOutput, extractor.Input);
pipeline.Connect(extractor.CaptionOutput, decoder.Input);
pipeline.Connect(extractor.Output, overlay.Input);
pipeline.Connect(overlay.Output, renderer.Input);

await pipeline.StartAsync();
```

`new CCExtractorBlock(removeCaptionMeta: true)` retire les sous-titres de la vidéo transmise. `ClosedCaptionOverlayBlock` n'a alors plus rien à dessiner.

## Événements de sous-titres

`OnClosedCaptionDecoded` arrive quand un sous-titre quitte l'écran, car son heure de fin n'est connue qu'à ce moment. Sur un flux en direct, le texte arrive donc avec un retard égal à la durée d'affichage du sous-titre. Pour afficher les sous-titres en même temps que la vidéo en direct, utilisez `ClosedCaptionOverlayBlock`.

Les sous-titres pop-on et paint-on arrivent entiers. Les sous-titres roll-up, courants à la télévision en direct, arrivent ligne par ligne : chaque ligne une seule fois, et elle se termine là où la suivante commence.

Un déplacement dans la lecture termine le sous-titre affiché. En lecture inversée, les sous-titres ne sont pas lus.

L'événement est déclenché sur un thread de streaming. Rendez la main rapidement et passez sur le thread de l'interface avant de modifier des contrôles.

| Propriété | Signification |
| --- | --- |
| `Text` | Le texte du sous-titre. Les lignes sont séparées par `\n`. |
| `StartTime`, `EndTime` | Période d'affichage du sous-titre, en temps du flux. Un sous-titre encore à l'écran à la fin du flux reçoit l'heure des dernières données de sous-titres. |
| `Channel` | Le canal d'origine |

Un flux sans sous-titres ne déclenche aucun événement. Son fichier SRT est vide et son fichier VTT ne contient que l'en-tête.

## Paramètres

### ClosedCaptionDecoderSettings

| Propriété | Valeur par défaut | Signification |
| --- | --- | --- |
| `Channel` | `CC1` | Le canal CEA-608 à lire. Un bloc lit un seul canal. |
| `OutputSrtPath` | `null` | Fichier SRT à écrire, ou `null` pour aucun. Un fichier existant est écrasé au démarrage. |
| `OutputVttPath` | `null` | Fichier WebVTT à écrire, ou `null` pour aucun. Un fichier existant est écrasé au démarrage. |

Les fichiers gardent les sous-titres dans l'ordre chronologique. Après un retour en arrière, une boucle ou une relecture, chaque sous-titre déclenche toujours son événement, mais seuls les sous-titres postérieurs au dernier écrit sont ajoutés aux fichiers. Si vous avancez puis revenez en arrière, la partie sautée n'est pas enregistrée.

Pour lire deux canaux à la fois, connectez les sous-titres à un `TeeBlock` créé avec `MediaBlockPadMediaType.Subtitle` et donnez à chaque canal son propre décodeur.

### ClosedCaptionOverlaySettings

| Propriété | Valeur par défaut | Signification |
| --- | --- | --- |
| `Channel` | `CC1` | Le canal CEA-608 à dessiner |
| `Service` | 0 | Le service CEA-708 à dessiner, de 1 à 31, à la place de `Channel`. Le 1 est le principal. Avec 0, c'est `Channel` qui est dessiné. |
| `Timeout` | `null` | Durée pendant laquelle un sous-titre reste affiché quand plus aucune donnée de sous-titres n'arrive, 16 secondes ou plus. Avec `null`, il reste jusqu'à ce que le flux l'efface. |

Les paramètres sont lus au démarrage du pipeline. Une valeur hors limites ou un fichier impossible à créer empêche le démarrage, et `OnError` en donne la raison.

## Écrire des sous-titres dans un fichier vidéo

`CCCombinerBlock` attache un flux de sous-titres à la vidéo, image par image. `H264CCInserterBlock` ou `H265CCInserterBlock` écrit ensuite les sous-titres dans le flux encodé, là où les lecteurs et les autres outils les cherchent. Placez le combineur après l'encodeur : cet ordre fonctionne avec tous les encodeurs et avec les images B.

```mermaid
graph LR;
    UniversalSourceBlock-->H264EncoderBlock;
    H264EncoderBlock-->CCCombinerBlock;
    SCCSourceBlock-- sous-titres -->CCCombinerBlock;
    CCCombinerBlock-->H264CCInserterBlock;
    H264CCInserterBlock-->MP4SinkBlock;
```

```csharp
var pipeline = new MediaBlocksPipeline();

var settings = await UniversalSourceSettings.CreateAsync("input.mp4", renderAudio: false);
var source = new UniversalSourceBlock(settings);
var encoder = new H264EncoderBlock(new OpenH264EncoderSettings());
var combiner = new CCCombinerBlock();
var captions = new SCCSourceBlock(new SCCSourceSettings("captions.scc"));
var inserter = new H264CCInserterBlock();
var sink = new MP4SinkBlock(new MP4SinkSettings("output.mp4"));

pipeline.Connect(source.VideoOutput, encoder.Input);
pipeline.Connect(encoder.Output, combiner.Input);
pipeline.Connect(captions.Output, combiner.CaptionInput);
pipeline.Connect(combiner.Output, inserter.Input);
pipeline.Connect(inserter.Output, sink.CreateNewInput(MediaBlockPadMediaType.Video));

await pipeline.StartAsync();
```

Pour H.265, utilisez `HEVCEncoderBlock` et `H265CCInserterBlock`. Pour MPEG-TS, utilisez `MPEGTSSinkBlock` au lieu de `MP4SinkBlock`.

Pour écrire le texte d'un fichier SRT, lisez-le avec `SubtitleSourceBlock` et convertissez-le en sous-titres CEA-608 avec `TextToCaptionBlock` :

```csharp
var subtitles = new SubtitleSourceBlock(new SubtitleSourceSettings("captions.srt"));
var text = new TextToCaptionBlock();

pipeline.Connect(subtitles.Output, text.Input);
pipeline.Connect(text.Output, combiner.CaptionInput);
```

### Ce qui est écrit

- Les sous-titres déjà présents dans la vidéo sont remplacés quand la vidéo est décodée puis encodée à nouveau, comme dans le pipeline ci-dessus. Le journal le signale une fois.
- Les encodeurs GPU comme NVENC, Quick Sync et Direct3D 12 écrivent eux-mêmes dans le flux les sous-titres trouvés par le décodeur : par défaut, les anciens sous-titres restent donc à côté des nouveaux. Pour les remplacer, donnez à `CCInsertMode` la valeur `ClosedCaptionInsertMode.Disabled` dans `NVENCH264EncoderSettings`, `NVENCHEVCEncoderSettings` ou `D3D12H264EncoderSettings` (`QSVH264EncSEIInsertMode.Disabled` ou `QSVHEVCEncSEIInsertMode.Disabled` dans les paramètres Quick Sync), ou encodez avec OpenH264, comme dans l'exemple.
- Une vidéo encodée prise directement à la sortie d'un démultiplexeur et écrite sans nouvel encodage garde les sous-titres de son bitstream. L'inserteur ajoute les nouveaux à côté. Tant que le flux de sous-titres est actif, chaque image porte les deux, et le SDK comme FFmpeg affichent les nouveaux ; quand il se termine avant la vidéo, les anciens réapparaissent. D'autres lecteurs peuvent afficher l'un ou l'autre. Pour les remplacer, décodez la vidéo et encodez-la à nouveau avant le combineur.
- Si `CaptionInput` n'est pas connecté, la vidéo passe sans changement, avec ses propres sous-titres.
- Le texte va sur le canal CC1 et chaque entrée s'affiche en entier (pop-on). Une ligne contient 32 caractères : une entrée plus longue est coupée entre deux mots sur plusieurs lignes.
- CEA-608 transporte deux caractères par image : un sous-titre apparaît une fois ses derniers caractères envoyés, environ 0,3 s après le début d'une entrée courte, environ 1 s pour 56 caractères. Il quitte l'écran avec le même retard.
- Les lettres absentes de CEA-608, dont les lettres cyrilliques, sont écrites comme des espaces.
- Les sous-titres SCC gardent le canal inscrit dans leurs codes. Seul le champ 1 est écrit.
- Les sous-titres en retard vont sur les images suivantes. Le combineur en garde 30, puis supprime les plus anciens.
- Pendant l'encodage d'un fichier, la vidéo attend des données de sous-titres ou la fin du flux de sous-titres. Une branche de sous-titres qui n'envoie rien et ne se termine jamais bloque la vidéo.
- Sous 24 images/s, il n'y a pas assez d'images pour les sous-titres, et plus le texte est long, plus ils arrivent tard. À 15 images/s, une entrée de 41 caractères apparaît avec environ 3 s de retard et ne reste visible qu'un instant ; à 10 images/s, une entrée peut être perdue. Utilisez 24 images/s ou plus avant l'encodeur, par exemple avec `VideoRateBlock`.

### Fichiers SCC qui commencent à une heure

Les fichiers SCC de diffusion commencent souvent à 01:00:00:00. Réglez `TimeOffset` sur moins une heure, et le premier sous-titre tombe au début de la vidéo :

```csharp
var captions = new SCCSourceBlock(new SCCSourceSettings("captions.scc")
{
    TimeOffset = TimeSpan.FromHours(-1)
});
```

Si le premier sous-titre d'un fichier est à une heure ou plus et que `TimeOffset` vaut zéro, un avertissement dans le journal nomme `TimeOffset`. Un second avertissement apparaît quand la vidéo se termine avant le premier sous-titre.

| Propriété | Valeur par défaut | Signification |
| --- | --- | --- |
| `Filename` | | Le fichier SCC. S'il n'existe pas, le démarrage échoue et `OnError` en donne la raison. |
| `TimeOffset` | `TimeSpan.Zero` | Ajouté à chaque timecode du fichier. Une valeur négative avance les sous-titres. |

### Combineur avant l'encodeur

Le combineur accepte aussi la vidéo brute, avant l'encodeur. Les sous-titres ne survivent alors que si l'encodeur les conserve. OpenH264 les conserve, et l'inserteur placé après lui les écrit. NVENC, Quick Sync et Direct3D 12 les écrivent eux-mêmes dans le flux : ne placez pas d'inserteur après eux, sinon chaque image porte les sous-titres deux fois. Si votre encodeur les supprime, utilisez l'ordre ci-dessus.

### Convertir entre formats de sous-titres

`CCConverterBlock` réemballe un flux de sous-titres dans un autre format : `Cea608Raw`, `Cea608S3341A`, `Cea708CcData` ou `Cea708Cdp`. Il ne convertit pas le texte CEA-608 en services CEA-708. `CCCombinerBlock` convertit lui-même son entrée : ce bloc ne sert donc que pour un flux de sous-titres envoyé ailleurs.

## Plateformes

Lecture :

| Plateforme | `CCExtractorBlock` | `H264CCExtractorBlock`, `H265CCExtractorBlock` | `ClosedCaptionDecoderBlock` | `ClosedCaptionOverlayBlock` |
| --- | :---: | :---: | :---: | :---: |
| Windows | Oui | Oui | Oui | Oui |
| macOS | Oui | Oui | Oui | Oui |
| iOS | Oui | Oui | Oui | Oui |
| Android | Oui | Oui | Oui | Non |
| Linux (Ubuntu 24.04) | Oui | Non | Oui | Non |

Écriture :

| Plateforme | `CCCombinerBlock`, `CCConverterBlock` | `H264CCInserterBlock`, `H265CCInserterBlock` | `SCCSourceBlock`, `TextToCaptionBlock` |
| --- | :---: | :---: | :---: |
| Windows | Oui | Oui | Oui |
| macOS | Oui | Oui | Oui |
| iOS | Oui | Oui | Oui |
| Android | Oui | Oui | Non |
| Linux (Ubuntu 24.04) | Oui | Non | Non |

Sous Linux, les blocs utilisent le GStreamer de la distribution : une version plus récente peut donc en proposer davantage. Pour le vérifier, appelez la méthode statique `IsAvailable()` du bloc. S'il manque quelque chose, `StartAsync` renvoie `false` et `OnError` nomme l'élément manquant.

## Démo

La démo Closed Captions Demo des exemples WPF de Media Blocks SDK lit un fichier, affiche la liste de ses sous-titres, les dessine sur la vidéo et enregistre un fichier SRT. Elle écrit aussi une copie de la vidéo avec les sous-titres d'un fichier SCC ou SRT.
