---
title: Passthrough de AC-3, E-AC-3 y DTS en Android con C# .NET
description: Envíe audio Dolby Digital, Dolby Digital Plus y DTS sin decodificar por HDMI a un receptor AV o barra de sonido desde cajas Android TV con C# .NET.
sidebar_label: Passthrough de audio en Android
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

# Passthrough de AC-3, E-AC-3 y DTS en Android

En una caja o un stick Android TV conectado por HDMI a un receptor AV o a una barra de sonido, el SDK puede enviar una pista AC-3 (Dolby Digital), E-AC-3 (Dolby Digital Plus) o DTS al receptor sin decodificarla, de modo que el propio receptor decodifique la mezcla envolvente. El passthrough está desactivado por defecto; desactivado, el audio se decodifica a PCM como antes.

## Cómo funciona

- Solo se envían sin decodificar los formatos que el dispositivo declara. En Android 13 (API 33) y posteriores, el SDK pregunta al sistema si puede reproducir cada formato en modo bitstream a 32, 44,1 y 48 kHz; en Android 10 a 12 pregunta si puede reproducir cada formato directamente, y solo mientras hay una salida HDMI conectada; en Android 6 a 9 lee las codificaciones y frecuencias de muestreo de la salida HDMI, que dependen del EDID del receptor y del ajuste de sonido envolvente del sistema.
- Una pista en un formato, o a una frecuencia de muestreo, que el dispositivo no declara se decodifica a PCM y se reproduce como siempre. No se supone nada: un dispositivo que no declara ningún formato reproduce todo en PCM.
- La pista comprimida va a un `AudioTrack` de Android en esa codificación y empieza sincronizada con el vídeo.
- El volumen y el silencio no se aplican a una pista enviada sin decodificar: el receptor fija el nivel.
- Con una velocidad de reproducción distinta de 1.0, una pista enviada sin decodificar queda en silencio: un receptor reproduce un bitstream solo a velocidad normal.
- Al seleccionar otra pista de audio (`Audio_Stream_Select`), la salida cambia entre passthrough y PCM según el formato de la nueva pista.
- Formatos admitidos: AC-3, E-AC-3 y DTS; Dolby TrueHD se decodifica. Una pista E-AC-3 con Dolby Atmos (JOC) se envía como E-AC-3 y una pista DTS-HD como DTS: que el receptor reciba la extensión Atmos o HD, o solo el núcleo DTS, depende del dispositivo.
- Fuera de Android, estos ajustes se ignoran.

## Media Player SDK

Establezca `Audio_Passthrough` antes de `OpenAsync`:

```csharp
// player: un MediaPlayerCoreX vinculado al VideoView de la aplicación.
player.Audio_Passthrough = true;

await player.OpenAsync(await UniversalSourceSettings.CreateAsync(new Uri(filename)));
await player.PlayAsync();
```

El passthrough necesita la cadena de audio sin procesamiento. Si se establece cualquiera de los siguientes elementos, el reproductor decodifica el audio y registra una advertencia que indica el motivo:

- un efecto de audio, `OnAudioVUMeter` u `OnAudioFrameBuffer`;
- un bloque de procesamiento de audio o una salida de audio personalizada;
- `Audio_OutputBlock`;
- flujos de audio adicionales mezclados.

Se aplica a las fuentes abiertas con `UniversalSourceSettings`.

## Media Blocks SDK

Actívelo tanto en los ajustes de la fuente como en el renderizador de audio, y conecte la salida de audio de la fuente directamente al renderizador:

```csharp
var pipeline = new MediaBlocksPipeline();

var settings = await UniversalSourceSettings.CreateAsync(new Uri(filename));
settings.AudioPassthrough = true;
var source = new UniversalSourceBlock(settings);

var audioRenderer = new AudioRendererBlock { Passthrough = true };
pipeline.Connect(source.AudioOutput, audioRenderer.Input);

await pipeline.StartAsync();
```

`UniversalSourceBlock` tiene una salida de audio por pista; cuando el dispositivo informa de un formato de passthrough, cada una lleva su pista comprimida o decodificada, sin conversión: conecte cada salida de audio que use a un `AudioRendererBlock` con `Passthrough` activado.

Un bloque entre la fuente y el renderizador que procese audio sin comprimir (un conversor, un efecto, un mezclador) no puede recibir una pista comprimida, así que deje ahí solo bloques `QueueBlock`.

## Comprobar qué admite el dispositivo

`AudioRendererBlock.GetSupportedAudioPassthroughFormats()` devuelve los formatos que la salida actual acepta comprimidos, como indicadores `AudioPassthroughFormat` (`AC3`, `EAC3`, `DTS`), o `None`:

```csharp
var formats = AudioRendererBlock.GetSupportedAudioPassthroughFormats();
bool dolbyDigital = formats.HasFlag(AudioPassthroughFormat.AC3);
```

La respuesta puede cambiar cuando cambian el dispositivo HDMI o el ajuste de sonido envolvente del sistema; el SDK pregunta cada vez que se abre una fuente.

## Ajustes del dispositivo

Muchos dispositivos Android TV ofrecen un ajuste de **sonido envolvente** (Ajustes → Pantalla y sonido → Ajustes de sonido avanzados, o similar). Si está en **Nunca**, el dispositivo no declara ningún formato comprimido y todo se reproduce en PCM. **Automático** sigue lo que el receptor declara en su EDID.

## Limitaciones conocidas

- Desfase A/V: el SDK compensa su propio búfer, pero no el retardo de decodificación del receptor.
- Reproducción larga: el vídeo sigue el reloj de audio del receptor. Si el receptor salta dos veces en una misma reproducción (se resincroniza, por ejemplo tras un corte de HDMI), el vídeo deja de seguirlo y puede desfasarse lentamente, unas decenas de milisegundos en dos horas, hasta que se pausa, se busca otra posición o se reinicia la reproducción.
- Huecos en las marcas de tiempo del audio (habituales en archivos unidos o cortados sin recodificar): una pista AC-3 o E-AC-3 recibe silencio en cada hueco y se mantiene sincronizada. Un hueco que llega antes de que el SDK haya preparado ese silencio, como mucho 2 s después de empezar la reproducción, no se rellena, y el audio se adelanta entonces al vídeo en ese hueco. Una pista DTS sigue reproduciéndose durante el hueco, de modo que su audio se adelanta al vídeo en la suma de los huecos ya pasados, hasta unos 0,2 s.
