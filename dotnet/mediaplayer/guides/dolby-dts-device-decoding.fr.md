---
title: Audio Dolby et DTS par l'appareil uniquement en C# .NET
description: Décodez les pistes AC-3, E-AC-3, TrueHD et DTS uniquement avec le décodeur de l'appareil ou en passthrough, jamais avec ceux du SDK.
sidebar_label: Décodage Dolby/DTS par l'appareil
order: 9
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
  - C#
primary_api_classes:
  - VisioForgeX
  - MediaPlayerCoreX
  - UniversalSourceBlock
  - UniversalDecoderBlock

---

# Audio Dolby et DTS par l'appareil uniquement

Avec `VisioForgeX.DolbyDtsDeviceDecodeOnly` activé, les pistes Dolby/DTS sont décodées uniquement par l'appareil ou transmises sans décodage (passthrough). Les décodeurs logiciels du SDK pour AC-3, E-AC-3, TrueHD et DTS ne sont jamais utilisés. Le mode est désactivé par défaut ; désactivé, ces pistes sont décodées comme auparavant.

Le mode prime aussi sur tout rang que votre application donne à un décodeur logiciel Dolby/DTS : même mieux classé, il n'est pas utilisé.

## Activer le mode

Définissez la propriété une fois, avant ou après `InitSDK`. Elle s'applique à chaque pipeline créé ensuite :

```csharp
VisioForgeX.DolbyDtsDeviceDecodeOnly = true;
VisioForgeX.InitSDK();
```

## Ce que devient une piste Dolby ou DTS

- **Android :** une piste AC-3 ou E-AC-3 est décodée par le décodeur MediaCodec propre à l'appareil, si l'appareil en possède un. C'est le cas de nombreux boîtiers Android TV et de certains téléphones ; le SDK n'utilise que ce que l'appareil déclare. Sous Android, le SDK n'a pas de chemin MediaCodec pour DTS ni TrueHD.
- **Passthrough :** avec le [passthrough audio](android-audio-passthrough.md) activé, une piste acceptée par le récepteur lui est envoyée sans décodage, comme auparavant.
- **macOS, Mac Catalyst, iOS et tvOS :** une piste AC-3 ou E-AC-3 en mono, stéréo ou 5.1 est décodée par le décodeur AudioToolbox du système. Avec `UniversalSourceBlock` (et `MediaPlayerCoreX`), une piste avec une autre disposition de canaux, par exemple 5.0, n'est pas lue et elle est signalée comme décrit plus bas. Une piste E-AC-3 7.1 est lue par son cœur 5.1 dans les fichiers MP4 et MPEG-TS. Dans les fichiers MKV, elle est lue de la même façon sur tvOS et n'est pas lue sur macOS, Mac Catalyst et iOS. L'AC-3 lui-même n'existe pas en 7.1. Les pistes TrueHD et DTS n'y sont pas prises en charge.
- **Windows et Linux :** le SDK n'a pas encore de chemin vers un décodeur système pour ces formats, donc aucune piste Dolby ou DTS n'y est prise en charge.
- **Sinon, la piste n'est pas lue.** Les autres pistes du fichier, comme la vidéo ou une piste AAC, sont lues normalement.

## Comment une piste non prise en charge est signalée

Le message indique le format et la raison :

```text
AC-3 audio track is not played: VisioForgeX.DolbyDtsDeviceDecodeOnly is on and this device has no system decoder for it (caps: audio/x-ac3, ...)
```

- `UniversalSourceBlock` (par lequel lit `MediaPlayerCoreX`), `UniversalDemuxDecoderBlock` et `UniversalDecoderBlock` le transmettent par l'événement `OnError` du pipeline et laissent la piste de côté.
- Lorsque le fichier n'a aucun autre flux audio ou vidéo, ses informations média listent quand même la piste avec son format ; un fichier AC-3 ou DTS brut et un AVI n'en donnent ni les canaux ni la fréquence d'échantillonnage, et un flux en direct n'est pas couvert. `UniversalSourceBlock` transmet le message et la lecture se termine, car il ne reste rien à lire.
- `MediaPlayerCoreX` avec `StreamSourceSettings` ou `HTTPSourceSettings`, ainsi que `DecodeBinBlock`, lisent la première piste audio qui peut être décodée, et la vidéo est lue dans tous les cas. `OnError` nomme la piste refusée lorsqu'elle est la première du fichier ; si elle vient après celle qui est lue, elle n'est pas signalée.
- `UniversalSourceBlockMini` laisse la piste de côté, comme pour toute piste sans décodeur.

## Ce que le mode ne couvre pas

- Les moteurs DirectShow de Windows (`MediaPlayerCore`, `VideoCaptureCore`, `VideoEditCore`) avec leurs sources VLC et FFmpeg : celles-ci décodent dans leurs propres bibliothèques.
- Un élément décodeur que votre application crée par son nom, par exemple dans un pipeline personnalisé.
