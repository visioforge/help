---
title: Reproducción de vídeo HDR10 y HLG en Android con C# .NET
description: Reproduzca vídeo HDR10 y HLG como HDR en teléfonos, televisores y cajas Android con Media Blocks SDK .NET, mediante el decodificador de hardware.
sidebar_label: Reproducción HDR en Android
order: 7
tags:
  - Media Blocks SDK
  - Media Player SDK
  - .NET
  - MediaBlocksPipeline
  - Android
  - GStreamer
  - Playback
  - HDR
  - HEVC
  - VP9
  - C#
primary_api_classes:
  - VideoRendererBlock
  - VideoRendererSettingsX
  - UniversalSourceBlock
  - VideoView

---

# Reproducción HDR10 y HLG en Android

En Android, un `VideoRendererBlock` sobre un `VideoView` muestra una secuencia HDR10 o HLG como HDR cuando la pantalla puede mostrarla: el decodificador de hardware del dispositivo dibuja directamente en la vista y la pantalla compone la imagen en su modo HDR. Todo lo demás se reproduce como SDR, igual que antes.

## Cómo funciona

El renderizador decide al iniciarse la canalización. La salida HDR se usa cuando se cumplen todas estas condiciones:

- `VideoRendererSettingsX.HDRMode` es `Auto` (el valor predeterminado).
- La vista es el `VisioForge.Core.UI.Android.VideoView` nativo, en Android 10 (API 29) o posterior.
- La secuencia es HDR10 (SMPTE ST 2084, PQ) o HLG (ARIB STD-B67), según sus etiquetas de color, y la pantalla informa de ese formato.
- Un decodificador de hardware del dispositivo acepta la secuencia (por ejemplo HEVC Main 10 o VP9 Profile 2), y la aplicación incluye el redist `VisioForge.CrossPlatform.Core.Android` de esta versión o posterior.
- La entrada del renderizador procede directamente de un `UniversalSourceBlock`, como mucho a través de bloques `QueueBlock`.
- Nada necesita los propios fotogramas: sin subtítulos, sin rotación ni volteo, sin velocidad de fotogramas personalizada, sin `KeepLastFrame`, y con el SDK licenciado (la marca de prueba se dibuja en los fotogramas).

Si alguna no se cumple, la secuencia se reproduce como SDR y el registro indica cuál. Con `Letterbox` activado (el valor predeterminado), la imagen conserva su relación de aspecto y se recoloca cuando la vista cambia de tamaño o gira; sin él, la imagen llena la vista.

Si el decodificador por hardware no puede iniciarse al comenzar la reproducción, por ejemplo porque otra aplicación usa todas sus instancias, el renderizador pasa a la salida SDR antes del primer fotograma. La secuencia se reproduce entonces como SDR con un decodificador por software, `HDRInfo.IsHDROutput` pasa a `false` y el registro anota una advertencia (`OnError` la entrega cuando `Debug_Mode` está activado).

En la salida HDR ningún fotograma pasa por la canalización, por lo que `Snapshot_Get` devuelve `null`; establezca `HDRMode` en `SDR` donde necesite capturas. `MediaPlayerCoreX` reproduce las secuencias HDR como SDR: su cadena de vídeo siempre contiene bloques de efectos y superposiciones.

## Ejemplo de código

```csharp
// videoView: un VisioForge.Core.UI.Android.VideoView del diseño.
var pipeline = new MediaBlocksPipeline();

var settings = await UniversalSourceSettings.CreateAsync(filename, renderAudio: false);
var source = new UniversalSourceBlock(settings);

var renderer = new VideoRendererBlock(pipeline, videoView);
pipeline.Connect(source.VideoOutput, renderer.Input);

await pipeline.StartAsync();

// Lo que encontró el renderizador y si eligió la salida HDR.
var hdr = renderer.HDRInfo;
Console.WriteLine($"Stream: {hdr.StreamFormat}, display: {hdr.DisplayFormats}, HDR output: {hdr.IsHDROutput}");
```

Para mantener la ruta SDR con cualquier secuencia, establezca el modo antes de iniciar la canalización:

```csharp
renderer.Settings = new VideoRendererSettingsX { HDRMode = VideoHDRMode.SDR };
```

El formato HDR de un archivo también figura en su información multimedia: `VideoStreamInfo.HDRFormat` es `HDR10`, `HLG` o `None`.

## Requisitos del dispositivo

Un teléfono, una tableta, una caja Android TV o un dispositivo conectado a un monitor HDR externo solo reproduce HDR cuando informa de estas dos cosas:

1. **Los tipos HDR de la pantalla.** Android los enumera en `Display.getHdrCapabilities()` (y, desde Android 14, en `Display.Mode.getSupportedHdrTypes()`); el formato de la secuencia (HDR10 o HLG) debe estar entre ellos. En una caja de TV o un monitor HDMI esto procede del EDID de la pantalla: el televisor debe anunciar metadatos HDR estáticos para ST 2084 o HLG y la caja debe tener activada la salida HDR. Compruébelo con `adb shell dumpsys display` y busque `HdrCapabilities` con `mSupportedHdrTypes`: 2 es HDR10, 3 es HLG.
2. **Un decodificador de hardware para la secuencia.** `MediaCodecList` de Android enumera los decodificadores: un decodificador HEVC Main 10 o VP9 Profile 2 del fabricante del chip (no `c2.android.*` ni `OMX.google.*`).

`VideoRendererBlock.HDRInfo` indica lo que el SDK leyó de la pantalla (`DisplayFormats`), de modo que la misma comprobación puede hacerse desde la aplicación.

## Recursos relacionados

- [Guía del reproductor de vídeo para Android](android-player.md) - Reproducción en Android con Media Player SDK .NET
- [Guía de implementación en Android](../../deployment-x/Android.md) - Paquetes y configuración para Android
- [Registro de cambios](../../changelog.md) - Últimas actualizaciones y versiones
