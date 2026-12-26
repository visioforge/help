---
title: Audio Dolby y DTS solo a través del dispositivo en C# .NET
description: Decodifique pistas AC-3, E-AC-3, TrueHD y DTS solo con el decodificador del dispositivo o envíelas sin decodificar, nunca con los del SDK.
sidebar_label: Decodificación Dolby/DTS en el dispositivo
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

# Audio Dolby y DTS solo a través del dispositivo

Con `VisioForgeX.DolbyDtsDeviceDecodeOnly` activado, las pistas Dolby/DTS solo las decodifica el dispositivo o se envían sin decodificar (passthrough). Los decodificadores de software propios del SDK para AC-3, E-AC-3, TrueHD y DTS nunca se usan. El modo está desactivado de forma predeterminada; desactivado, estas pistas se decodifican como antes.

El modo también prevalece sobre cualquier rango que su aplicación dé a un decodificador de software Dolby/DTS: aunque tenga un rango superior, no se utiliza.

## Cómo activarlo

Establezca la propiedad una vez, antes o después de `InitSDK`. Se aplica a cada pipeline que se cree a partir de ese momento:

```csharp
VisioForgeX.DolbyDtsDeviceDecodeOnly = true;
VisioForgeX.InitSDK();
```

## Qué ocurre con una pista Dolby o DTS

- **Android:** una pista AC-3 o E-AC-3 la decodifica el decodificador MediaCodec propio del dispositivo, si el dispositivo tiene uno. Muchas cajas Android TV y algunos teléfonos lo tienen; el SDK usa solo lo que informa el dispositivo. En Android el SDK no tiene una ruta MediaCodec para DTS ni TrueHD.
- **Passthrough:** con el [passthrough de audio](android-audio-passthrough.md) activado, una pista que el receptor acepta se le envía sin decodificar, como antes.
- **macOS, Mac Catalyst, iOS y tvOS:** una pista AC-3 o E-AC-3 en mono, estéreo o 5.1 la decodifica el decodificador AudioToolbox del sistema. Con `UniversalSourceBlock` (y `MediaPlayerCoreX`), una pista con otra disposición de canales, como 5.0, no se reproduce y se notifica como se describe más abajo. Una pista E-AC-3 7.1 se reproduce con su núcleo 5.1 en archivos MP4 y MPEG-TS. En archivos MKV se reproduce igual en tvOS y no se reproduce en macOS, Mac Catalyst e iOS. El propio AC-3 no tiene 7.1. Las pistas TrueHD y DTS no son compatibles allí.
- **Windows y Linux:** el SDK aún no tiene una ruta de decodificador del sistema para estos formatos, así que allí ninguna pista Dolby o DTS es compatible.
- **En los demás casos la pista no se reproduce.** Las demás pistas del archivo, como el vídeo o una pista AAC, se reproducen con normalidad.

## Cómo se informa de una pista no compatible

El mensaje indica el formato y el motivo:

```text
AC-3 audio track is not played: VisioForgeX.DolbyDtsDeviceDecodeOnly is on and this device has no system decoder for it (caps: audio/x-ac3, ...)
```

- `UniversalSourceBlock` (con el que reproduce `MediaPlayerCoreX`), `UniversalDemuxDecoderBlock` y `UniversalDecoderBlock` lo emiten mediante el evento `OnError` del pipeline y omiten la pista.
- Cuando el archivo no tiene ninguna otra secuencia de audio o vídeo, su información multimedia sigue mostrando la pista con su formato; un archivo AC-3 o DTS sin contenedor y un AVI no indican sus canales ni su frecuencia de muestreo, y una transmisión en directo no está incluida. `UniversalSourceBlock` emite el mensaje y la reproducción termina, porque no queda nada que reproducir.
- `MediaPlayerCoreX` con `StreamSourceSettings` o `HTTPSourceSettings`, y `DecodeBinBlock`, reproducen la primera pista de audio que se puede decodificar, y el vídeo se reproduce en cualquier caso. `OnError` nombra la pista rechazada cuando es la primera del archivo; si va después de la que se reproduce, no se notifica.
- `UniversalSourceBlockMini` omite la pista, como hace con cualquier pista sin decodificador.

## Qué no cubre el modo

- Los motores DirectShow de Windows (`MediaPlayerCore`, `VideoCaptureCore`, `VideoEditCore`) con sus orígenes VLC y FFmpeg: estos decodifican dentro de sus propias bibliotecas.
- Un elemento decodificador que su aplicación crea por nombre, por ejemplo en un pipeline personalizado.
