---
title: SpeechToTextBlock — Référence de transcription pour .NET
description: Référence SpeechToTextBlock — transcrivez l'audio sur l'appareil avec Whisper en C# ; paramètres, Silero VAD, modèles, SRT/VTT et dépannage.
sidebar_label: Reconnaissance vocale
tags:
  - .NET
  - AI
  - Whisper
  - Speech-to-Text
  - Speech Recognition
  - Transcription
  - VideoCaptureCoreX
  - MediaPlayerCoreX
primary_api_classes:
  - SpeechToTextBlock
  - SpeechToTextSettings
  - SileroVadSettings
  - SpeechSegment
  - SubtitleWriter
  - SubtitleRenderer
  - SubtitleStyle
video:
  id: jENZtl9fkQM
  upload_date: 2026-12-06T10:01:50Z
  duration: PT4M12S
---

# Référence de reconnaissance vocale — SpeechToTextBlock

`SpeechToTextBlock` est un bloc média audio uniquement issu de `VisioForge.DotNet.Core.AI.Whisper`. Il
capte le flux audio, segmente la parole avec Silero VAD, la transcrit avec Whisper (Whisper.net /
GGML), et déclenche `OnSpeechRecognized`. L'audio traverse le bloc sans modification. Le bloc
implémente `IAudioProcessingBlock`, il peut donc être inséré dans un pipeline manuel ou enregistré
directement sur `VideoCaptureCoreX`/`MediaPlayerCoreX`.

```csharp
using VisioForge.Core.MediaBlocks.AI;
using VisioForge.Core.Types.X.AI;
```

Pour un tutoriel pas à pas — transcrire un fichier, sous-titrer une source en direct et afficher les sous-titres sur la vidéo — consultez
[Sous-titres en direct et reconnaissance vocale (Whisper)](../../mediablocks/Guides/live-subtitles-whisper-csharp.md).

## Tutoriel vidéo

La vidéo exécute la [Live Subtitles Demo](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Blocks%20SDK/WPF/CSharp/Live%20Subtitles%20Demo) WPF sur un extrait parlé, avec la source Video/audio file et l'option SRT sélectionnées dans ses onglets : les sous-titres de Whisper apparaissent sur la vidéo et dans la transcription pendant la lecture, et la démo écrit un fichier SRT. Elle parcourt ensuite le code : le bloc source, les modèles, `SpeechToTextSettings`, le tee pour la lecture en temps réel, `SubtitleRenderer` et `OnSpeechRecognized`. L'enregistrement utilise le modèle Tiny sur un portable ARM ; Base, le modèle par défaut de la démo, est plus précis et suit le rythme sur un processeur plus rapide. Le code du tee et des files d'attente se trouve dans la [section sur la lecture en temps réel](../../mediablocks/Guides/live-subtitles-whisper-csharp.md#lecture-en-temps-reel-avec-sous-titres-en-direct) du guide.

Le film de la vidéo est [Big Buck Bunny](https://peach.blender.org/) (c) Blender Foundation, sous licence [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/).

<div class="video-wrapper">
  <iframe src="https://www.youtube.com/embed/jENZtl9fkQM?controls=1" frameborder="0" allowfullscreen></iframe>
</div>

## Configuration de base du bloc

```csharp
var settings = new SpeechToTextSettings(whisperModelPath)
{
    Language = "auto",
    Task = SpeechToTextTask.Transcribe,
    EnableVad = true,
    EmitInterim = false,
};

settings.Vad.ModelPath = sileroVadModelPath;

var stt = new SpeechToTextBlock(settings);
stt.OnSpeechRecognized += (sender, e) =>
{
    foreach (var segment in e.Segments)
    {
        Console.WriteLine($"{segment.StartTime:c} - {segment.EndTime:c}: {segment.Text}");
    }
};
```

`SpeechToTextTask.Transcribe` conserve la langue source. `SpeechToTextTask.Translate` traduit la
parole source prise en charge vers un texte en anglais.

## Paramètres clés

`SpeechToTextSettings(whisperModelPath)`. Contrairement aux paramètres IA de vision, ce type ne
dérive **pas** de `OnnxInferenceSettings` — Whisper s'exécute via Whisper.net (whisper.cpp / GGML), pas
via ONNX Runtime, donc les réglages ONNX de taille d'entrée/normalisation ne s'appliquent pas.

| Propriété | Par défaut | Description |
| --- | --- | --- |
| `WhisperModelPath` | — | Chemin absolu vers le fichier de modèle GGML de Whisper (`ggml-*.bin`). Obligatoire. |
| `ModelSize` | `WhisperModelSize.Base` | Étiquette informative pour la variante de modèle située à `WhisperModelPath` (voir ci-dessous). |
| `Language` | `"auto"` | Code ISO 639-1 (`"en"`, `"es"`, `"fr"`, ...), ou `"auto"` pour laisser Whisper le détecter. |
| `Task` | `Transcribe` | `Transcribe` (langue source) ou `Translate` (vers l'anglais). |
| `Provider` | `Auto` | Seuls `CPU` et `CUDA` sont pertinents pour le backend GGML (pas de DirectML) ; `Auto` choisit CUDA s'il est présent, sinon CPU. Le runtime CUDA ne fait pas partie du package : pour l'utiliser, ajoutez `Whisper.net.Runtime.Cuda12.Windows` (ou `Whisper.net.Runtime.Cuda12.Linux`) à l'application, dans la même version que `Whisper.net`. |
| `DeviceId` | `0` | Identifiant du périphérique matériel lorsqu'un fournisseur GPU est sélectionné. |
| `Threads` | `0` | Threads CPU utilisés par Whisper. `0` laisse Whisper.net choisir en fonction du nombre de processeurs disponibles. |
| `EnableVad` | `true` | Segmente la parole avec Silero VAD avant la transcription. Lorsque `false`, l'audio est transcrit par fenêtres fixes, ce qui a tendance à générer du texte halluciné pendant les silences. |
| `Vad` | nouveau `SileroVadSettings` | Paramètres VAD utilisés lorsque `EnableVad` vaut `true`. |
| `FixedWindowSeconds` | `5` | Durée de la fenêtre de transcription fixe lorsque `EnableVad` vaut `false`. Bornée entre 1 et 30 s. |
| `EmitInterim` | `false` | Réservé pour une future capacité d'hypothèses intermédiaires ; n'a actuellement aucun effet — seuls les segments finaux sont émis. |
| `OutputSrtPath` | `null` | Chemin annexe `.srt` optionnel que le bloc écrit à mesure que les segments finaux sont reconnus. |
| `OutputVttPath` | `null` | Chemin annexe `.vtt` (WebVTT) optionnel que le bloc écrit à mesure que les segments finaux sont reconnus. |

## Paramètres VAD

Lorsque `EnableVad` vaut `true`, `SpeechToTextSettings.Vad` contrôle la segmentation de la parole par
Silero. Silero VAD est un modèle ONNX minuscule (~2 Mo, MIT) qui classe de courtes fenêtres audio
comme parole ou non-parole, utilisé comme préfiltre temps réel afin que le modèle Whisper (bien plus
lourd) ne s'exécute que sur la parole réelle.

```csharp
settings.Vad = new SileroVadSettings
{
    ModelPath = sileroVadModelPath,
    SpeechThreshold = 0.5f,
    MinSilenceMs = 100,
    MinSpeechMs = 250,
    SpeechPadMs = 30,
    MaxSpeechMs = 15000,
    Provider = OnnxExecutionProvider.CPU,
};
```

| Propriété | Par défaut | Description |
| --- | --- | --- |
| `ModelPath` | — | Chemin absolu vers `silero_vad.onnx`. |
| `SpeechThreshold` | `0.5` | Seuil de probabilité de parole (0..1). Augmentez-le dans les environnements bruyants pour réduire les faux déclenchements. |
| `MinSilenceMs` | `100` | Silence final minimal, en ms, qui termine un segment de parole. |
| `MinSpeechMs` | `250` | Durée minimale d'une séquence de parole, en ms, pour être émise (élimine les blips parasites). |
| `SpeechPadMs` | `30` | Marge d'attaque, en ms, ajoutée au début de chaque segment détecté. |
| `MaxSpeechMs` | `15000` | Longueur maximale de segment, en ms, avant que le segmenteur ne coupe de force une séquence en cours. |
| `Provider` | `CPU` | Fournisseur d'exécution pour la session VAD — le modèle est minuscule (~1 ms/fenêtre sur CPU), donc le GPU ajoute de la latence sans bénéfice. |
| `DeviceId` | `0` | Identifiant du périphérique matériel lorsqu'un fournisseur GPU est sélectionné. |

Les poids GGML de Whisper et le modèle Silero VAD sont téléchargés à l'exécution ; aucun des deux
n'est fourni dans les paquets NuGet du SDK.

### Tailles de modèle Whisper

`WhisperModelSize` est informatif — il nomme des fichiers de poids GGML de Whisper bien connus afin
qu'une application puisse en choisir un à télécharger. Le fichier réellement chargé est toujours
`SpeechToTextSettings.WhisperModelPath`.

| Valeur | Taille approx. | Remarques |
| --- | --- | --- |
| `Tiny` | ~75 Mo | Le plus rapide, précision la plus faible. Adapté à la transcription CPU en temps réel. |
| `Base` (par défaut) | ~142 Mo | Un bon choix par défaut pour le temps réel sur CPU. |
| `Small` | ~466 Mo | Nettement plus précis ; temps réel avec un GPU ou un CPU rapide. |
| `Medium` | ~1,5 Go | Haute précision ; nécessite généralement un GPU pour le temps réel. |
| `LargeV3` | ~3 Go | Précision maximale ; GPU fortement recommandé. |
| `LargeV3Turbo` | ~1,6 Go | Précision proche des modèles volumineux pour une fraction du coût. |
| `TinyQuantized` | ~31 Mo | `Tiny`, quantifié Q5_1. |
| `BaseQuantized` | ~57 Mo | `Base`, quantifié Q5_1. |
| `SmallQuantized` | ~181 Mo | `Small`, quantifié Q5_1. |
| `MediumQuantized` | ~514 Mo | `Medium`, quantifié Q5_0. |
| `LargeV3TurboQuantized` | ~547 Mo | `LargeV3Turbo`, quantifié Q5_0. Compromis précision/vitesse quantifié recommandé. |

Les variantes anglais uniquement (`*.en`) ne sont pas énumérées ; fournissez leur chemin directement.
Les poids sont sous licence MIT.

## Segments reconnus

Chaque `SpeechSegment` dans `SpeechRecognizedEventArgs.Segments` :

| Propriété | Description |
| --- | --- |
| `Text` | Le texte reconnu pour le segment. |
| `StartTime` / `EndTime` | `TimeSpan`, relatif au début du flux — prêt à l'emploi pour SRT/VTT ou une planification à l'écran. |
| `IsFinal` | Réservé pour distinguer les hypothèses intermédiaires des hypothèses finales une fois les résultats intermédiaires disponibles ; les segments sont actuellement toujours finaux (`true`). |
| `Language` | Code ISO 639-1 détecté/utilisé, ou `null` si inconnu. |
| `Confidence` | Confiance moyenne des tokens (0..1), ou `0` lorsque le modèle ne rapporte pas de probabilités de tokens. |

## Assistants de sous-titrage

### SubtitleWriter — fichiers SRT/VTT

`SubtitleWriter` écrit les segments de parole reconnus dans un fichier annexe SubRip (`.srt`) ou
WebVTT (`.vtt`), en ajoutant un repère (cue) par segment final. Il est thread-safe ; les segments
intermédiaires (non finaux) sont ignorés.

```csharp
using VisioForge.Core.AI.Whisper.Subtitles;

using var writer = new SubtitleWriter("captions.srt", SubtitleFormat.Srt);
stt.OnSpeechRecognized += (sender, e) =>
{
    foreach (var segment in e.Segments)
    {
        writer.Add(segment);
    }
};
```

Si vous n'avez besoin que de fichiers, il est plus simple de définir `OutputSrtPath` et/ou
`OutputVttPath` sur `SpeechToTextSettings` — le bloc crée et pilote en interne sa/ses propre(s)
instance(s) de `SubtitleWriter` à mesure que les segments finaux sont reconnus, et les libère pour
vous.

### SubtitleRenderer — sous-titres à l'écran

`SubtitleRenderer` pilote une seule superposition de texte sur un `OverlayManagerBlock`. Chaque
sous-titre apparaît quand l'image atteint le moment où les mots ont été prononcés, et non quand le
transcripteur les a terminés : le renderer met les segments reconnus dans un `CaptionTimeline` et la
superposition choisit le sous-titre de chaque image d'après l'horodatage de cette image.

```csharp
using SkiaSharp;
using VisioForge.Core.AI.Whisper.Subtitles;

var style = new SubtitleStyle
{
    FontName = "Arial",
    FontSize = 32,
    Color = SKColors.White,
    X = 50,
    Y = 50,
    MinDisplay = TimeSpan.FromSeconds(1.5),
    MaxDisplay = TimeSpan.FromSeconds(6),
};

var subtitleRenderer = new SubtitleRenderer(overlayManagerBlock, style);
stt.OnSpeechRecognized += subtitleRenderer.OnSpeechRecognized;

// ... plus tard, lors de la mise hors service :
subtitleRenderer.Clear();   // au démarrage d'un nouveau fichier, ou après un saut
subtitleRenderer.Dispose(); // supprime la superposition
```

Connectez `SubtitleRenderer.OnSpeechRecognized` directement comme gestionnaire d'événements du bloc : il
ne fait qu'y mettre en mémoire tampon, aucun passage par le dispatcher n'est donc nécessaire pour la
superposition. Le temps d'affichage est la durée propre du segment bornée à `[MinDisplay, MaxDisplay]`.
Appelez `Clear()` au démarrage d'un nouveau fichier ou après un saut : les positions sont lues comme des
points sur la chronologie du flux courant. Valeurs par défaut de `SubtitleStyle` :
`FontName = "Arial"`, `FontSize = 32`, `Color = White`, `X = 50`, `Y = 50`, `MinDisplay = 1.5 s`,
`MaxDisplay = 6 s`.

Pour piloter votre propre étiquette de sous-titres au lieu d'une superposition, utilisez directement la
même chronologie : alimentez-la avec `captions.Add(e)` depuis `OnSpeechRecognized` et lisez
`captions.TextAt(position)` depuis un minuteur d'interface qui interroge la position de lecture. C'est
ce que font les démos Live Subtitles.

!!! tip "Où le voir fonctionner"
    La démo *Live Subtitles* WPF du Media Blocks SDK rend via `SubtitleRenderer` ; les démos Media
    Player X et MAUI du Media Blocks SDK pilotent une étiquette d'interface depuis un `CaptionTimeline`.
    Les démos Video Capture X affectent leur étiquette directement depuis `OnSpeechRecognized` : une
    caméra et un micro en direct cadencent déjà le pipeline, il n'y a donc pas de position de lecture à
    interroger et un sous-titre n'y peut qu'être en retard, jamais en avance. Utilisez `SubtitleWriter` ou
    `OutputSrtPath`/`OutputVttPath` si vous avez seulement besoin d'un fichier de sous-titres.

## Pipeline Media Blocks manuel

Placez `SpeechToTextBlock` dans la chaîne audio avant le moteur de rendu ou la sortie audio :

```csharp
var stt = new SpeechToTextBlock(settings);
stt.OnSpeechRecognized += SpeechToText_OnSpeechRecognized;

pipeline.Connect(audioSource.Output, stt.Input);
pipeline.Connect(stt.Output, audioRenderer.Input);
```

## Transcription en direct du microphone avec VideoCaptureCoreX

Pour la capture, une source audio est requise. Si vous souhaitez une analyse sans écoute ni
enregistrement audio, terminez la chaîne audio par un moteur de rendu nul non synchronisé :

```csharp
core.Audio_Source = microphoneSettings;
core.Audio_OutputBlock = new NullRendererBlock(MediaBlockPadMediaType.Audio)
{
    IsSync = false,
};

var stt = new SpeechToTextBlock(settings);
stt.OnSpeechRecognized += SpeechToText_OnSpeechRecognized;

core.Audio_Processing_AddBlock(stt); // avant StartAsync
await core.StartAsync();
```

`Audio_OutputBlock` construit et termine la chaîne audio sans activer la lecture haut-parleur ni
l'enregistrement de fichier. Le moteur possède le bloc de sortie assigné après le démarrage.

## Transcription de fichier avec MediaPlayerCoreX

Pour la lecture, `Audio_Play` doit valoir `true` pour que la chaîne audio soit construite. Un moteur
de rendu nul non synchronisé permet à la source de s'exécuter sans sortie haut-parleur en temps réel :

```csharp
player.Audio_Play = true;
player.Audio_OutputBlock = new NullRendererBlock(MediaBlockPadMediaType.Audio)
{
    IsSync = false,
};

var stt = new SpeechToTextBlock(settings);
stt.OnSpeechRecognized += SpeechToText_OnSpeechRecognized;

player.Audio_Processing_AddBlock(stt); // avant OpenAsync / PlayAsync
await player.OpenAsync(source);
await player.PlayAsync();
```

Consultez [Utiliser les blocs IA avec VideoCaptureCoreX et MediaPlayerCoreX](x-engines.md) pour l'API
complète `Audio_Processing_*`/`Audio_OutputBlock` et les règles de cycle de vie.

## Threading, cadencement et durée de vie

VAD et Whisper s'exécutent **de manière synchrone sur le thread de streaming GStreamer** : l'audio est
segmenté et transcrit sur place, et le segment final est vidé en fin de flux. Rien n'est perdu — la
totalité de l'entrée est transcrite sans perte, et la position du pipeline suit le front de
transcription (utile pour une barre de progression ; un moteur de rendu synchronisé après le bloc, comme dans la [configuration avec tee en temps réel](../../mediablocks/Guides/live-subtitles-whisper-csharp.md#lecture-en-temps-reel-avec-sous-titres-en-direct) du guide, la garde plutôt sur l'horloge de lecture). Comme la transcription s'exécute en ligne, la
source est cadencée sur Whisper : si Whisper est plus lent que le temps réel, l'amont (y compris un
périphérique de capture en direct) est ralenti plutôt que de perdre de l'audio. Sur un processeur de bureau typique, Whisper
Base s'exécute bien au-delà du temps réel, il n'est donc pas le goulot d'étranglement ; sur un processeur
plus lent ou ARM, il peut ne pas suivre, et Tiny est alors le modèle à utiliser.

`OnSpeechRecognized` est déclenché sur ce même thread de streaming — ne touchez jamais directement à
l'interface utilisateur depuis le gestionnaire ; orchestrez l'appel vers le dispatcher d'interface
utilisateur ou le thread principal.

Après le démarrage d'une session de capture ou de lecture, le moteur possède les instances connectées
de `SpeechToTextBlock` et les libère à l'arrêt de la session. Créez un nouveau bloc pour la session
suivante.

## Cas d'usage

- **Sous-titrage en direct** — sous-titres en temps réel pour un flux en direct, un webinaire ou une
  superposition d'accessibilité.
- **Transcription de réunions et d'appels** — transcrire un flux microphone en parallèle d'une capture
  `VideoCaptureCoreX`.
- **Indexation et recherche de médias** — transcrire par lots des fichiers vidéo/audio enregistrés pour
  rendre leur contenu consultable.
- **Création de sous-titres** — générer des fichiers annexes `.srt`/`.vtt` à partir d'une vidéo source
  sans service de transcription tiers.
- **Sous-titres de traduction** — définir `Task = SpeechToTextTask.Translate` pour sous-titrer en
  anglais une parole non anglaise.

## Dépannage

| Symptôme | Cause probable | Solution |
| --- | --- | --- |
| Aucun segment n'est jamais reconnu | `WhisperModelPath` invalide, ou chaîne audio non construite | Vérifiez que le fichier de modèle GGML existe à ce chemin ; pour la capture/lecture, vérifiez que la chaîne audio est active (voir `Audio_OutputBlock` ci-dessous). |
| Whisper « hallucine » du texte pendant les silences | `EnableVad` vaut `false` | Activez VAD (`EnableVad = true`, la valeur par défaut) afin que Whisper ne s'exécute que sur la parole détectée, et non sur des fenêtres fixes potentiellement silencieuses. |
| La transcription accuse un retard sur l'audio en direct | Whisper est plus lent que le temps réel sur le matériel/la taille de modèle actuels | Choisissez un `WhisperModelSize`/fichier de modèle plus petit, ou utilisez `Provider = CUDA` sur une machine avec un GPU NVIDIA, avec le paquet du runtime CUDA référencé (voir `Provider` ci-dessus). |
| Les segments sont coupés en plein milieu d'une phrase | `SileroVadSettings.MaxSpeechMs` coupe de force un énoncé continu de longue durée | Il s'agit d'une borne délibérée (15 s par défaut) afin qu'une transcription en cours ne puisse pas croître sans limite ; augmentez `MaxSpeechMs` si votre scénario nécessite des segments ininterrompus plus longs et peut tolérer une borne plus élevée. |
| Aucun audio n'atteint le bloc sur `VideoCaptureCoreX`/`MediaPlayerCoreX` | Chaîne audio non construite (`Audio_Source`/`Audio_Play` manquant) | Consultez [Transcription en direct du microphone avec VideoCaptureCoreX](#transcription-en-direct-du-microphone-avec-videocapturecorex) et [Transcription de fichier avec MediaPlayerCoreX](#transcription-de-fichier-avec-mediaplayercorex) ci-dessus. |
| Le fichier `.srt`/`.vtt` est vide | Segments jamais finalisés, ou chemin incorrect | Vérifiez que `OutputSrtPath`/`OutputVttPath` pointent vers un chemin accessible en écriture et que de la parole a bien été détectée ; seuls les segments finaux sont écrits. |

## Foire aux questions

### SpeechToTextBlock nécessite-t-il une connexion Internet ?

Non — la transcription s'exécute entièrement sur l'appareil via Whisper.net/GGML ; les fichiers de
modèle sont téléchargés une seule fois par votre application (ou fournis avec elle), et non appelés
par requête sur le réseau.

### Quelles langues sont prises en charge ?

Whisper est multilingue — définissez `Language` avec un code ISO 639-1, ou laissez `"auto"` pour que
Whisper détecte automatiquement la langue parlée.

### Puis-je traduire la parole en sous-titres anglais au lieu de transcrire la langue source ?

Oui — définissez `SpeechToTextSettings.Task = SpeechToTextTask.Translate`.

### Comment obtenir des sous-titres en direct à l'écran plutôt qu'un simple événement ?

Connectez `SubtitleRenderer.OnSpeechRecognized` comme gestionnaire d'événements du bloc, avec un
`OverlayManagerBlock` — voir [SubtitleRenderer — sous-titres à l'écran](#subtitlerenderer-sous-titres-a-lecran).
Si vous avez seulement besoin de fichiers SRT/VTT, définissez plutôt
`OutputSrtPath`/`OutputVttPath`.
Pour un exemple complet, consultez le [tutoriel sur les sous-titres en direct](../../mediablocks/Guides/live-subtitles-whisper-csharp.md).

### Quelle taille de modèle Whisper dois-je utiliser ?

Commencez avec `Base` (la valeur par défaut) pour la transcription CPU en temps réel. Passez à
`Small`/`Medium`/`LargeV3` (ou leurs variantes quantifiées) pour une précision supérieure si vous
disposez d'un GPU ou pouvez tolérer un traitement plus lent que le temps réel ; voir le tableau des
[Tailles de modèle Whisper](#tailles-de-modele-whisper) pour le compromis complet.

## Transcription de la vidéo

### Comment ça marche

Cette application C# écrit des sous-titres en direct avec Whisper. La parole est reconnue sur cet ordinateur, sans service cloud. Voici le pipeline. Un bloc source lit le fichier. Un tee envoie l'audio aux haut-parleurs et au bloc de reconnaissance vocale. Ce bloc exécute Whisper avec le détecteur de voix Silero. Un SubtitleRenderer dessine chaque sous-titre sur la vidéo, et le bloc de reconnaissance vocale peut aussi écrire un fichier SRT. Le projet est la démo Live Subtitles de nos exemples, avec les packages NuGet Media Blocks et Core AI Whisper, plus les packages d'exécution Windows.

### Source et modèles

La source est un UniversalSourceBlock. Il ouvre le fichier et fournit une sortie vidéo et une sortie audio, donc un seul bloc alimente les deux branches. Whisper a besoin de son fichier de modèle. La démo télécharge le modèle que vous choisissez avec le téléchargeur de Whisper.net et le garde sur le disque, donc les exécutions suivantes démarrent aussitôt. Base est plus précis ; sur un processeur plus lent, comme ce portable ARM, Tiny tient le temps réel, donc cette exécution utilise Tiny. Le détecteur de voix Silero est un petit fichier de plus que la démo télécharge.

### Reconnaissance vocale

Passons aux réglages de reconnaissance vocale. Le chemin du modèle, la langue, ou auto pour la détecter, transcrire ou traduire vers l'anglais, et la détection de voix activée. `OutputSrtPath` active l'écriture des sous-titres, qui enregistre chaque sous-titre dans un fichier. Ensuite nous créons le bloc et nous nous abonnons à `OnSpeechRecognized`. Pour la lecture en temps réel, un tee divise l'audio, avec une file de dix secondes sur chaque sortie, qui absorbe un passage de Whisper, donc le son continue de jouer pendant que Whisper rattrape son retard. La sortie zéro va aux haut-parleurs, la sortie un entre dans Whisper, puis un NullRendererBlock. Ce moteur de rendu reste synchronisé sur l'horloge, donc la position du pipeline suit ce que vous entendez, et chaque sous-titre est calé sur le son, pas sur Whisper.

### Sous-titres sur la vidéo

La vidéo passe par un OverlayManagerBlock jusqu'au moteur de rendu. Le SubtitleRenderer place un élément texte sur cette superposition, avec sa position et sa taille de police en pixels vidéo. Connectez les deux branches et démarrez le pipeline. Chaque segment reconnu arrive dans `OnSpeechRecognized`. Passez-le au SubtitleRenderer : il est thread-safe et affiche chaque sous-titre à son heure, ou dès son arrivée quand Whisper est en retard. La liste de transcription a besoin du thread d'interface, donc cette partie passe par le dispatcher, et un appel tardif après Stop est ignoré.

### Lancez-le

Lancez-le. L'onglet Source contient le fichier, l'onglet Models le modèle Tiny et le détecteur de voix, et l'onglet Options la lecture en temps réel et le fichier SRT. Cliquez sur Start : chaque sous-titre apparaît peu après la fin de sa phrase, et la transcription se remplit avec chaque phrase et son heure de début.

### Le fichier SRT

L'écriture des sous-titres a enregistré ce fichier pendant la lecture de la démo : chaque sous-titre avec son numéro, son heure de début et de fin, et son texte, prêt pour un lecteur multimédia ou un éditeur vidéo.

### Étapes suivantes

Le code source complet de la démo est sur GitHub, et la référence de reconnaissance vocale sur visioforge.com/help. Merci d'avoir regardé.

## Démos

- **[Live Subtitles Demo](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Blocks%20SDK/WPF/CSharp/Live%20Subtitles%20Demo)** — démo WPF de pipeline Media Blocks.
- **[Live Subtitles MB](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Blocks%20SDK/MAUI/Live%20Subtitles%20MB)** — la même démo Media Blocks pour MAUI.
- **[Live Subtitles](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Blocks%20SDK/Console/Live%20Subtitles)** — démo console sans interface (télécharge les modèles au premier lancement).

Des démos dédiées de sous-titrage en direct `VideoCaptureCoreX`/`MediaPlayerCoreX` (`Capture Live
Subtitles X`, `Capture Live Subtitles X WPF`, `Player Live Subtitles X`, `Player Live Subtitles X
WPF`) figurent dans l'ensemble de démos du SDK et seront liées ici une fois publiées dans le dépôt
d'échantillons public.
