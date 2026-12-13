---
title: Héberger des plug-ins VST 3 dans un pipeline .NET en C# .NET
description: Chargez et contrôlez des plug-ins VST 3 — réverbération, EQ, compresseur, réduction de bruit — dans un pipeline C# .NET avec Media Blocks SDK .NET.
sidebar_label: Plug-ins audio VST 3
tags:
  - Media Blocks SDK
  - .NET
  - VST 3
  - Audio
  - C#
primary_api_classes:
  - VST3AudioBlock
  - VST3ParameterInfo
---

# Héberger des plug-ins VST 3 dans un pipeline .NET en C# .NET

[Media Blocks SDK .NET](https://www.visioforge.com/media-blocks-sdk-net){ .md-button .md-button--primary target="_blank" }

![Logo VST Compatible](../AudioProcessing/vst-compatible-logo.webp){ width="120" }

## Vue d'ensemble

VST® 3 est le standard des plug-ins audio du monde des DAW : des milliers d'effets — réverbérations, égaliseurs, compresseurs, réduction de bruit, de-essers, chaînes de mastering — sont distribués sous forme de bundles `.vst3`. Avec Media Blocks SDK .NET, vous pouvez placer n'importe quel effet VST 3 installé dans un pipeline de capture, de lecture ou de montage : microphone en direct, fichier audio ou piste audio d'une vidéo.

Le `VST3AudioBlock` héberge un effet. L'audio mono et stéréo est converti au format 32 bits à virgule flottante du plug-in, puis reconverti ; la latence du plug-in est compensée pour que la sortie reste synchronisée avec la vidéo, et tout le graphe reste à l'intérieur du pipeline GStreamer natif — aucun code .NET par échantillon.

!!! note "Aucun plug-in n'est fourni"
    Le SDK fournit l'hôte, pas un effet. L'application indique au bloc un bundle `.vst3` installé sur la machine, exactement comme le fait une DAW. Les effets gratuits pour commencer sont listés [plus bas](#plug-ins-gratuits-a-essayer).

Ce guide couvre :

1. **Le chargement** d'un plug-in depuis son bundle et le choix d'un effet quand le bundle en contient plusieurs.
2. **La lecture et la définition des paramètres** — des curseurs dans votre propre interface, normalisés de 0.0 à 1.0.
3. **Le chaînage** de plusieurs effets et la **répartition** de l'audio traité vers les haut-parleurs et un fichier.
4. **L'enregistrement et la restauration de presets** au format standard `.vstpreset`.
5. **L'ouverture de la fenêtre d'édition du plug-in** sous Windows.
6. **Un exemple console complet** qui traite un fichier vers MP3.

![La démo VST3 Audio Effects : deux effets dans la chaîne et les paramètres de l'effet sélectionné sous forme de curseurs](vst3-audio-plugins-csharp.webp)

## Prérequis

- **Paquets.** `VisioForge.DotNet.MediaBlocks` plus le paquet d'exécution de la plateforme : `VisioForge.CrossPlatform.Core.Windows.x64` (ou `.arm64`), `VisioForge.CrossPlatform.Core.macOS` + `VisioForge.CrossPlatform.Core.macOS.Adds`, `VisioForge.CrossPlatform.Core.Linux.x64` + `VisioForge.CrossPlatform.Core.Linux.Adds.x64`. Le paquet **Adds** contient l'hôte VST 3 ; sans lui, `VST3AudioBlock.IsAvailable()` renvoie `false`.
- **Un effet VST 3 installé sur la machine.** Dossiers habituels : `C:\Program Files\Common Files\VST3` sous Windows, `/Library/Audio/Plug-Ins/VST3` sous macOS, `~/.vst3` ou `/usr/lib/vst3` sous Linux. Le bundle est un dossier nommé `<Effet>.vst3` qui contient le binaire.
- **Une architecture compatible.** Un processus natif x64 ne charge que des plug-ins x64, un processus natif ARM64 ne charge que des plug-ins ARM64 (ou ARM64X) ; un plug-in x64 s'exécute dans une application x64, émulée sous Windows on Arm. Un plug-in 32 bits ne peut être chargé par aucune application 64 bits.
- **SDK initialisé :** appelez `await VisioForgeX.InitSDKAsync()` une fois au démarrage.

Vérifiez la disponibilité avant de proposer la fonction dans l'interface :

```csharp
using VisioForge.Core.MediaBlocks.AudioProcessing;

if (!VST3AudioBlock.IsAvailable())
{
    Console.WriteLine("The VST 3 host is missing: add the VisioForge.CrossPlatform.Core.*.Adds package for this platform.");
}
```

## Charger un plug-in

Passez le chemin du bundle `.vst3` au constructeur de `VST3AudioBlock`. Quand un bundle contient plusieurs effets, `GetClassNames()` les liste et l'argument `classIndex` du constructeur en sélectionne un (par défaut `0`).

```csharp
using VisioForge.Core.MediaBlocks.AudioProcessing;

var reverb = new VST3AudioBlock(@"C:\Program Files\Common Files\VST3\DragonflyRoomReverb.vst3");

// Un bundle avec plusieurs effets : listez-les, puis choisissez-en un.
var bundle = @"C:\Program Files\Common Files\VST3\SomeCollection.vst3";
string[] effects = new VST3AudioBlock(bundle).GetClassNames();
var second = new VST3AudioBlock(bundle, classIndex: 1);
```

Le plug-in se charge de façon différée : au premier appel qui en a besoin (`GetParameters()`, `GetState()`, `GetClassNames()`), ou au démarrage du pipeline. Ses paramètres et ses presets peuvent donc être lus et définis **avant** la lecture. Un bundle qui ne peut pas être chargé — mauvais chemin, plug-in 32 bits, dépendance manquante — fait échouer le démarrage du pipeline avec une erreur qui nomme le bundle et la cause, et `GetParameters()` renvoie un tableau vide avec l'erreur journalisée.

`ClassName` indique le nom de l'effet chargé, `Bypass` laisse passer l'audio sans modification (avec le paramètre de bypass propre au plug-in quand il en a un), et les deux s'utilisent pendant la lecture.

## Lire et définir les paramètres

`GetParameters()` renvoie un `VST3ParameterInfo` par paramètre du plug-in avec sa valeur actuelle. Toutes les valeurs sont **normalisées : de 0.0 à 1.0** ; `Text` et `Units` donnent la valeur telle que le plug-in l'affiche.

| Champ | Signification |
|---|---|
| `ID` | La clé pour `GetParameter` et `SetParameter` |
| `Title`, `ShortTitle` | Noms pour votre interface |
| `Units` | Unités affichées, comme `dB` |
| `StepCount` | `0` pour un paramètre continu, `1` pour un interrupteur, `n + 1` valeurs pour une liste |
| `DefaultValue` | La valeur par défaut du plug-in, normalisée |
| `Flags` | `IsReadOnly`, `IsHidden`, `IsList`, `CanAutomate`, `IsBypass`, … |
| `Value`, `Text` | La valeur normalisée actuelle et son texte affiché |

```csharp
var size = reverb.GetParameters().First(p => p.Title == "Size");
Console.WriteLine($"{size.ID}: {size}");        // par exemple "3: Size: 12.000000 m"

// Une salle plus grande : 0.8 normalisé correspond à la plage propre du plug-in.
reverb.SetParameter(size.ID, 0.8);
double now = reverb.GetParameter(size.ID);      // 0.8
```

- `SetParameter` renvoie `false` et `GetParameter` renvoie `-1.0` pour un ID que le plug-in n'a pas, ou quand le plug-in ne se charge pas.
- Les changements atteignent le plug-in au tampon audio suivant ; plusieurs changements d'un même paramètre avant lui se réduisent au dernier.
- Ignorez les paramètres `IsHidden` et ceux dont `Value` vaut `NaN` (un plug-in l'indique pour un paramètre qu'il n'utilise pas) lors de la construction d'une liste de curseurs — la [démo](#demos) fait exactement cela.
- Tant que la fenêtre d'édition du plug-in est ouverte, appelez `GetParameter` et `SetParameter` **sur le thread d'interface** : le contrôleur du plug-in attend un seul appelant.

Certains plug-ins modifient eux-mêmes leurs paramètres : un preset chargé dans leur éditeur, des paramètres renommés ou renumérotés, un rechargement. Abonnez-vous à `ParametersChanged` et relisez `GetParameters()`. L'événement est déclenché sur un thread du pool de threads, donc passez au thread d'interface avant de toucher aux contrôles :

```csharp
reverb.ParametersChanged += (s, e) => Dispatcher.InvokeAsync(() =>
{
    // La liste des paramètres peut avoir changé : reconstruisez les curseurs.
    UpdateParameterSliders();
});
```

## Chaîner les effets et répartir l'audio

Chaque bloc a une entrée et une sortie audio, donc une chaîne est une suite de connexions : la sortie d'un effet alimente l'entrée du suivant. L'ordre est l'ordre de traitement — réduction de bruit d'abord, puis l'égaliseur, puis le compresseur, puis la réverbération, par exemple.

Pour envoyer l'audio traité vers plusieurs destinations, placez un `TeeBlock` après le dernier effet : chacune de ses sorties alimente une destination — la [démo](#demos) en utilise un pour les haut-parleurs plus un enregistrement MP3. Un pad ne porte qu'une connexion : connecter une sortie à une entrée de plus remplace la connexion qu'elle avait.

```mermaid
graph LR;
    Source[UniversalSourceBlock ou SystemAudioSourceBlock]-->VST1[VST3AudioBlock];
    VST1-->VST2[VST3AudioBlock];
    VST2-->Tee[TeeBlock];
    Tee-->Renderer[AudioRendererBlock];
    Tee-->MP3[MP3OutputBlock];
```

```csharp
var pipeline = new MediaBlocksPipeline();

var denoise = new VST3AudioBlock(@"C:\Program Files\Common Files\VST3\rnnoise.vst3");
var reverb = new VST3AudioBlock(@"C:\Program Files\Common Files\VST3\DragonflyRoomReverb.vst3");

// La chaîne : entrée -> réduction de bruit -> réverbération -> sortie.
var input = new SystemAudioSourceBlock(micSettings).Output;
pipeline.Connect(input, denoise.Input);
pipeline.Connect(denoise.Output, reverb.Input);

var tee = new TeeBlock(2, MediaBlockPadMediaType.Audio);
var speakers = new AudioRendererBlock(outputDevice);
var recording = new MP3OutputBlock("processed.mp3", new MP3EncoderSettings());
pipeline.Connect(reverb.Output, tee.Input);
pipeline.Connect(tee.Outputs[0], speakers.Input);
pipeline.Connect(tee.Outputs[1], recording.Input);

await pipeline.StartAsync();
```

Les effets continuent de sonner pendant que vous activez ou désactivez `Bypass` ou déplacez des paramètres ; ajouter et retirer des effets implique de reconstruire les connexions, ce qui se fait avec le pipeline arrêté.

## Enregistrer et restaurer les presets

`GetState()` renvoie tout l'état du plug-in sous forme des octets d'un fichier `.vstpreset` standard — le même format que lisent les DAW et les autres hôtes VST 3. `SetState(byte[])` le restaure. Stockez le `byte[]` dans vos paramètres, une base de données ou un fichier ; le bloc s'en désintéresse.

```csharp
// Enregistrer la configuration actuelle.
byte[] preset = reverb.GetState();
if (preset != null)
{
    File.WriteAllBytes("room.vstpreset", preset);
}

// La restaurer, avant ou après le démarrage du pipeline.
if (!reverb.SetState(File.ReadAllBytes("room.vstpreset")))
{
    Console.WriteLine("The plug-in did not accept the preset.");
}
```

`GetState()` renvoie `null` quand le plug-in ne se charge pas. `SetState` renvoie `false` quand le plug-in rejette les données, et beaucoup de plug-ins déclenchent `ParametersChanged` après une restauration réussie — relisez les paramètres pour rafraîchir votre interface. `GetState()` fonctionne aussi avant la lecture : le bloc charge le plug-in pour cela.

## Fenêtre d'édition (Windows)

Beaucoup d'effets ont un éditeur élaboré — une courbe d'égalisation, un graphe de transfert de compresseur — qu'une liste de curseurs ne peut pas reproduire. Sous Windows, la fenêtre d'édition propre au plug-in peut être affichée avec `ShowEditor()`. Ce que l'utilisateur y modifie atteint l'audio exactement comme `SetParameter`, et `GetParameter` le relit.

```csharp
// WPF : passez le handle de la fenêtre pour que l'éditeur reste au-dessus de la fenêtre de l'application.
if (!reverb.ShowEditor(new WindowInteropHelper(this).Handle))
{
    // Pas d'éditeur, chargement en cours, ou pas sur le thread d'interface.
}
```

- Appelez-la sur le **thread d'interface** (WPF, WinForms, WinUI) : la fenêtre appartient à ce thread et a besoin de sa boucle de messages. Un thread hors d'un appartement mono-thread reçoit `false` ; un thread STA qui n'exécute aucune boucle de messages reçoit une fenêtre qui ne répond pas.
- `ShowEditor` renvoie `false` quand le plug-in n'a pas d'éditeur, quand il ne se charge pas, pendant que le plug-in se recharge lui-même (réessayez après `ParametersChanged`) et sous **macOS et Linux**, où la fenêtre d'édition n'est pas disponible — contrôlez-y le plug-in par ses paramètres.
- `IsEditorOpen` indique si la fenêtre est ouverte ; l'utilisateur peut la fermer à tout moment. `CloseEditor()` la ferme, et libérer le bloc la ferme aussi.
- Tant que l'éditeur est ouvert, appelez `GetParameter` et `SetParameter` sur le thread d'interface. Fermer ou libérer depuis un autre thread attend que le thread d'interface ait fermé la fenêtre — ne bloquez jamais le thread d'interface sur cet appel.

## Latence et synchronisation A/V

Les effets qui regardent devant — limiteurs, réduction de bruit, égaliseurs à phase linéaire — annoncent une latence de traitement. Le bloc la compense, de sorte que l'audio traité reste aligné avec la vidéo dans le même pipeline : rien à configurer.

La propriété `Latency` expose la valeur en échantillons (0 tant que le plug-in n'a pas traité d'audio), pour une ligne de diagnostic ou une indication dans l'interface. Les effets chaînés compensent chacun la leur, donc une chaîne entière reste synchronisée.

## Un exemple complet

Un programme console complet : un fichier audio passe par le plug-in Dragonfly Room Reverb et est écrit en MP3. Passez les chemins d'entrée et de sortie en arguments de la ligne de commande, ou modifiez les constantes. Le fichier est traité aussi vite que la machine le permet : la sortie MP3 est un sink de fichier, non synchronisé à une horloge de lecture.

<!-- vf-compile -->
```csharp
using System;
using VisioForge.Core;
using VisioForge.Core.MediaBlocks;
using VisioForge.Core.MediaBlocks.AudioProcessing;
using VisioForge.Core.MediaBlocks.Sinks;
using VisioForge.Core.MediaBlocks.Sources;
using VisioForge.Core.Types.X.AudioEncoders;
using VisioForge.Core.Types.X.Sources;

await VisioForgeX.InitSDKAsync();
await using var pipeline = new MediaBlocksPipeline();
pipeline.OnError += (_, e) => Console.WriteLine(e.Message);

var input = args.Length > 0 ? args[0] : "input.mp3";
var output = args.Length > 1 ? args[1] : "output.mp3";

// La source fichier : son pad audio alimente la chaîne d'effets.
var source = new UniversalSourceBlock(await UniversalSourceSettings.CreateAsync(input, renderVideo: false, renderAudio: true));

// N'importe quel bundle .vst3 installé. Dragonfly Room Reverb est une réverbération gratuite pour Windows, macOS et Linux.
var reverb = new VST3AudioBlock(@"C:\Program Files\Common Files\VST3\DragonflyRoomReverb.vst3");
pipeline.Connect(source.AudioOutput, reverb.Input);

// L'audio traité va à l'encodeur MP3.
var mp3 = new MP3OutputBlock(output, new MP3EncoderSettings());
pipeline.Connect(reverb.Output, mp3.Input);

// Le plug-in se charge ici, avant la lecture : lisez son nom et réglez un paramètre.
var parameters = reverb.GetParameters();
Console.WriteLine($"Effect: {reverb.ClassName}, {parameters.Length} parameters");
var size = Array.Find(parameters, p => p.Title == "Size");
if (size != null)
{
    reverb.SetParameter(size.ID, 0.8);
}

if (!await pipeline.StartAsync())
{
    return;
}

// La fin du fichier arrête le pipeline et finalise le MP3.
await pipeline.WaitForStopAsync();
Console.WriteLine($"Written {output}");
```

## Plateformes et limites

| Plateforme | Prise en charge | Remarques |
|---|---|---|
| Windows x64 | Oui | `VisioForge.CrossPlatform.Core.Windows.Adds.x64` |
| Windows ARM64 | Oui | `VisioForge.CrossPlatform.Core.Windows.Adds.arm64` |
| macOS (Apple Silicon) | Oui | `VisioForge.CrossPlatform.Core.macOS.Adds` |
| Linux x64 | Oui | `VisioForge.CrossPlatform.Core.Linux.Adds.x64` ; GStreamer système 1.22 ou plus récent |
| Windows x86, Linux ARM64 | Non | pas de build de l'hôte VST 3 pour ces cibles |
| iOS, Android | Non | non pris en charge |

- **Mono et stéréo uniquement.** L'audio est converti au format 32 bits à virgule flottante du plug-in, puis reconverti. Un plug-in qui passe pendant la lecture à une disposition de canaux que le flux ne peut pas transporter arrête le pipeline avec une erreur qui nomme la cause.
- **La fréquence d'échantillonnage et la disposition des canaux sont négociées** avec le plug-in au démarrage du pipeline ; rien à configurer.
- **La fenêtre d'édition est réservée à Windows** pour l'instant ; sous macOS et Linux, contrôlez le plug-in par ses paramètres.
- **L'architecture du plug-in doit correspondre à celle du processus** — voir [Prérequis](#prerequis).

## Plug-ins gratuits à essayer

Aucun n'est fourni avec le SDK — ce sont des téléchargements séparés, chacun de son auteur, avec sa propre licence (plusieurs sont GPL/AGPL). Prenez la version VST3 64 bits :

- [RNNoise](https://github.com/werman/noise-suppression-for-voice/releases) — réduction de bruit pour la voix et les microphones.
- [ZL Equalizer 2](https://github.com/ZL-Audio/ZLEqualizer/releases) — égaliseur dynamique et de-esser.
- [ZL Compressor](https://github.com/ZL-Audio/ZLCompressor/releases) — compresseur.
- [Dragonfly Reverb](https://github.com/michaelwillis/dragonfly-reverb/releases) — réverbérations room, hall et plate.
- [Airwindows Consolidated](https://github.com/baconpaul/airwin2rack/releases/tag/DAWPlugin) — une grande collection avec limiteurs, de-essers et outils de mastering.

Copiez le bundle `<Effet>.vst3` décompressé dans le dossier VST 3 de votre plateforme (`C:\Program Files\Common Files\VST3` sous Windows).

## Démos

- **[VST3 Audio Effects Demo](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Blocks%20SDK/WPF/CSharp/VST3%20Audio%20Effects%20Demo)** (WPF, Windows) — fait passer un microphone ou un fichier audio par une chaîne de jusqu'à quatre plug-ins, avec bypass, curseurs de paramètres et la fenêtre d'édition de chacun, vers les haut-parleurs et, en option, vers un fichier MP3.
- **[vst3-short-console](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Blocks%20SDK/_VideoTutorials/vst3-short-console)** (console, Windows x64) — enregistre un microphone à travers RNNoise dans un fichier MP3 jusqu'à ce que vous appuyiez sur Entrée ; le programme complet le plus court.

## Tutoriel vidéo

La vidéo fait passer un microphone en direct par quatre effets dans la démo VST3 Audio Effects Demo : RNNoise supprime le bruit de la pièce, Airwindows DeBess atténue les sifflantes, Dragonfly Room Reverb ajoute une petite pièce et Airwindows ClipOnly3 protège les crêtes — chacun avec un interrupteur de bypass, des curseurs de paramètres et sa propre fenêtre d'édition — et enregistre le résultat en MP3.

<div class="video-wrapper">
  <iframe src="https://www.youtube.com/embed/x3Hsd4z-5Ts?controls=1" frameborder="0" allowfullscreen></iframe>
</div>

## Dépannage et FAQ

**`IsAvailable()` renvoie `false`.** L'hôte VST 3 n'est pas sur le chemin de chargement : ajoutez le paquet Adds pour cette plateforme et cette architecture (`VisioForge.CrossPlatform.Core.Windows.Adds.x64`, `.arm64`, `macOS.Adds`, `Linux.Adds.x64`) et vérifiez que le processus charge la même build du SDK.

**`GetParameters()` renvoie un tableau vide et le pipeline échoue au démarrage.** Le bundle ne s'est pas chargé :
- vérifiez le chemin — c'est le **dossier** `.vst3`, par exemple `C:\Program Files\Common Files\VST3\DragonflyRoomReverb.vst3` ;
- vérifiez l'architecture — une application 64 bits a besoin d'un plug-in 64 bits, un processus natif ARM64 d'un plug-in ARM64 ;
- vérifiez qu'il s'agit d'un **effet audio** (effet VST 3, pas un instrument) — les instruments n'ont pas d'entrée audio et ne se chargent pas ici.

**`GetClassNames()` renvoie une liste vide.** Le bundle ne peut pas être inspecté : mauvais chemin ou plug-in avec une dépendance manquante. Certains plug-ins nécessitent l'installation du runtime redistribuable de leur éditeur.

**Pas de son, ou l'effet ne fait rien.** Vérifiez `Bypass` (il peut être activé), puis les valeurs des paramètres — un paramètre en lecture seule (`IsReadOnly`) est rapporté par le plug-in et ne peut pas être défini. `GetParameter` comme `GetClassNames` renvoient une valeur « introuvable » quand le plug-in n'est pas chargé.

**L'éditeur ne s'ouvre pas (`ShowEditor` renvoie `false`).** Il est réservé à Windows ; le plug-in peut ne pas avoir d'éditeur ; le plug-in peut être en train de se recharger — réessayez après l'événement `ParametersChanged` ; et l'appel doit être sur le thread d'interface d'une boucle de messages.

**Les curseurs de paramètres ne bougent pas quand l'utilisateur charge un preset dans l'éditeur.** Abonnez-vous à `ParametersChanged` et relisez `GetParameters()` ; l'événement est déclenché sur un thread du pool de threads, donc passez au thread d'interface.

**Le pipeline s'arrête avec une erreur de disposition de canaux pendant la lecture.** Le plug-in est passé à une disposition que le flux ne peut pas transporter (par exemple de mono à surround). Gardez le plug-in sur une disposition mono ou stéréo.

**Un preset d'une DAW ne se restaure pas.** Le `.vstpreset` doit provenir du même plug-in (même éditeur, ID et version) ; certains plug-ins valident aussi la version du chunk.

## Voir aussi

- [Traitement audio — hôte de plug-ins VST® 3](../AudioProcessing/index.md#hote-de-plug-ins-vst-3) — la référence du bloc : chaque membre, les événements et la place du bloc dans le pipeline.
- [Blocs de traitement audio](../AudioProcessing/index.md) — les autres effets audio, mélangeurs et rendus.
- [Media Blocks SDK .NET — prise en main](../GettingStarted/index.md) — paquets, initialisation et premier pipeline.

---

VST est une marque déposée de Steinberg Media Technologies GmbH.
