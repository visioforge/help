---
title: Passthrough AC-3, E-AC-3 et DTS sous Android en C# .NET
description: Envoyez l'audio Dolby Digital, Dolby Digital Plus et DTS non décodé en HDMI vers un ampli AV ou une barre de son depuis Android TV en C# .NET.
sidebar_label: Passthrough audio sous Android
order: 8
tags:
  - Media Player SDK
  - Media Blocks SDK
  - .NET
  - MediaPlayerCoreX
  - MediaBlocksPipeline
  - Android
  - GStreamer
  - Playback
  - Audio
  - AC-3
  - E-AC-3
  - DTS
  - HDMI
  - C#
primary_api_classes:
  - MediaPlayerCoreX
  - AudioRendererBlock
  - UniversalSourceSettings
  - AudioPassthroughFormat

---

# Passthrough AC-3, E-AC-3 et DTS sous Android

Sur un boîtier ou une clé Android TV relié en HDMI à un ampli AV ou à une barre de son, le SDK peut envoyer une piste AC-3 (Dolby Digital), E-AC-3 (Dolby Digital Plus) ou DTS à l'ampli sans la décoder, afin que l'ampli décode lui-même le mixage surround. Le passthrough est désactivé par défaut ; désactivé, l'audio est décodé en PCM comme auparavant.

## Fonctionnement

- Seuls les formats que l'appareil déclare sont transmis sans décodage. Sous Android 13 (API 33) et versions ultérieures, le SDK demande au système s'il peut lire chaque format en mode bitstream à 32, 44,1 et 48 kHz ; sous Android 10 à 12, il demande s'il peut lire chaque format directement, et seulement lorsqu'une sortie HDMI est connectée ; sous Android 6 à 9, il lit les encodages et les fréquences d'échantillonnage de la sortie HDMI, qui suivent l'EDID de l'ampli et le réglage de son surround du système.
- Une piste dans un format, ou à une fréquence d'échantillonnage, que l'appareil ne déclare pas est décodée en PCM et lue comme d'habitude. Rien n'est supposé : un appareil qui ne déclare aucun format lit tout en PCM.
- La piste compressée part vers un `AudioTrack` Android dans cet encodage et démarre en synchronisation avec la vidéo.
- Le volume et la coupure du son ne s'appliquent pas à une piste transmise sans décodage : c'est l'ampli qui règle le niveau.
- À une vitesse de lecture autre que 1.0, une piste transmise sans décodage reste muette : un ampli ne lit un bitstream qu'à vitesse normale.
- Choisir une autre piste audio (`Audio_Stream_Select`) bascule entre passthrough et PCM selon le format de la nouvelle piste.
- Formats pris en charge : AC-3, E-AC-3 et DTS ; Dolby TrueHD est décodé. Une piste E-AC-3 avec Dolby Atmos (JOC) est envoyée en E-AC-3 et une piste DTS-HD en DTS : que l'ampli reçoive l'extension Atmos ou HD, ou seulement le cœur DTS, dépend de l'appareil.
- Hors Android, ces réglages sont ignorés.

## Media Player SDK

Définissez `Audio_Passthrough` avant `OpenAsync` :

```csharp
// player : un MediaPlayerCoreX lié au VideoView de l'application.
player.Audio_Passthrough = true;

await player.OpenAsync(await UniversalSourceSettings.CreateAsync(new Uri(filename)));
await player.PlayAsync();
```

Le passthrough exige une chaîne audio sans traitement. Si l'un des éléments suivants est défini, le lecteur décode l'audio et consigne un avertissement qui en donne la raison :

- un effet audio, `OnAudioVUMeter` ou `OnAudioFrameBuffer` ;
- un bloc de traitement audio ou une sortie audio personnalisée ;
- `Audio_OutputBlock` ;
- des flux audio supplémentaires mixés.

Il s'applique aux sources ouvertes avec `UniversalSourceSettings`.

## Media Blocks SDK

Activez-le à la fois dans les réglages de la source et dans le moteur de rendu audio, et reliez directement la sortie audio de la source au moteur de rendu :

```csharp
var pipeline = new MediaBlocksPipeline();

var settings = await UniversalSourceSettings.CreateAsync(new Uri(filename));
settings.AudioPassthrough = true;
var source = new UniversalSourceBlock(settings);

var audioRenderer = new AudioRendererBlock { Passthrough = true };
pipeline.Connect(source.AudioOutput, audioRenderer.Input);

await pipeline.StartAsync();
```

`UniversalSourceBlock` a une sortie audio par piste ; quand l'appareil signale un format de passthrough, chacune porte sa piste compressée ou décodée, sans conversion : connectez chaque sortie audio utilisée à un `AudioRendererBlock` avec `Passthrough` activé.

Un bloc placé entre la source et le moteur de rendu qui traite de l'audio non compressé (un convertisseur, un effet, un mélangeur) ne peut pas recevoir une piste compressée : n'y laissez que des `QueueBlock`.

## Vérifier ce que l'appareil prend en charge

`AudioRendererBlock.GetSupportedAudioPassthroughFormats()` renvoie les formats que la sortie actuelle accepte compressés, sous forme d'indicateurs `AudioPassthroughFormat` (`AC3`, `EAC3`, `DTS`), ou `None` :

```csharp
var formats = AudioRendererBlock.GetSupportedAudioPassthroughFormats();
bool dolbyDigital = formats.HasFlag(AudioPassthroughFormat.AC3);
```

La réponse peut changer quand l'appareil HDMI ou le réglage de son surround du système change ; le SDK pose la question à chaque ouverture d'une source.

## Réglages de l'appareil

De nombreux appareils Android TV proposent un réglage **Son surround** (Paramètres → Affichage et son → Paramètres audio avancés, ou équivalent). Réglé sur **Jamais**, l'appareil ne déclare aucun format compressé et tout est lu en PCM. **Automatique** suit ce que l'ampli déclare dans son EDID.

## Limites connues

- Décalage A/V : le SDK compense sa propre mise en mémoire tampon, mais pas le délai de décodage de l'ampli.
- Lecture longue : la vidéo suit l'horloge audio de l'ampli. Si l'ampli saute deux fois au cours d'une même lecture (il se resynchronise, par exemple après une coupure HDMI), la vidéo cesse de la suivre et peut dériver lentement, de quelques dizaines de millisecondes sur deux heures, jusqu'à une pause, un déplacement dans la lecture ou un redémarrage.
- Trous dans les horodatages audio (fréquents dans les fichiers assemblés ou coupés sans réencodage) : une piste AC-3 ou E-AC-3 reçoit du silence pour chaque trou et reste synchronisée. Un trou qui arrive avant que le SDK ait préparé ce silence, au plus 2 s après le début de la lecture, n'est pas comblé, et l'audio prend alors sur la vidéo une avance égale à ce trou. Une piste DTS continue de jouer pendant le trou, si bien que son audio prend sur la vidéo une avance égale à la somme des trous déjà passés, jusqu'à 0,2 s environ.
