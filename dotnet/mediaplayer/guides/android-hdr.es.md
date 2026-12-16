---
title: Reproducción de vídeo HDR10 y HLG en Android con C# .NET
description: Reproduzca vídeo HDR10 y HLG como HDR en dispositivos Android con Media Blocks SDK .NET y conviértalo a SDR por mapeo de tonos donde no se muestra HDR.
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
  - VideoViewXSurface

---

# Reproducción HDR10 y HLG en Android

En Android, un `VideoRendererBlock` sobre un `VideoView` muestra una secuencia HDR10 o HLG como HDR cuando la pantalla puede mostrarla: el decodificador de hardware del dispositivo dibuja directamente en la vista y la pantalla compone la imagen en su modo HDR. Donde no se muestra HDR, el `VideoView` convierte la secuencia a SDR por mapeo de tonos.

## Cómo funciona

El renderizador decide al iniciarse la canalización. La salida HDR se usa cuando se cumplen todas estas condiciones:

- `VideoRendererSettingsX.HDRMode` es `Auto` (el valor predeterminado).
- La vista es el `VisioForge.Core.UI.Android.VideoView` nativo, o `VideoViewXSurface` en una aplicación .NET MAUI, en Android 10 (API 29) o posterior.
- La secuencia es HDR10 (SMPTE ST 2084, PQ) o HLG (ARIB STD-B67), según sus etiquetas de color, y la pantalla informa de ese formato.
- Un decodificador de hardware del dispositivo acepta la secuencia (por ejemplo HEVC Main 10 o VP9 Profile 2), y la aplicación incluye el redist `VisioForge.CrossPlatform.Core.Android` de esta versión o posterior.
- La entrada del renderizador procede directamente de la primera salida de vídeo de un `UniversalSourceBlock`, como mucho a través de bloques `QueueBlock`.
- No se ha elegido un programa MPEG-TS: con `UniversalSourceSettings.MPEGTSProgramNumber` establecido, la secuencia se reproduce como SDR, porque la información del medio describe solo el primer programa del archivo (`HDRInfo.StreamFormat` es entonces `None`).
- Nada necesita los propios fotogramas: sin rotación ni volteo, sin velocidad de fotogramas personalizada, sin `KeepLastFrame`, y una licencia de pago (una licencia de prueba o comunitaria dibuja la marca de agua de prueba sobre la imagen). Los subtítulos no cuentan: mantienen la salida HDR.

Si alguna no se cumple, la secuencia se reproduce como SDR (consulte [Mapeo de tonos a SDR](#mapeo-de-tonos-a-sdr)) y el registro indica cuál. Con `Letterbox` activado (el valor predeterminado), la imagen conserva su relación de aspecto y se recoloca cuando la vista cambia de tamaño o gira; sin él, la imagen llena la vista.

Si el decodificador por hardware no puede iniciarse al comenzar la reproducción, por ejemplo porque otra aplicación usa todas sus instancias, el renderizador pasa a la salida SDR antes del primer fotograma. La secuencia se reproduce entonces como SDR con un decodificador por software, `HDRInfo.IsHDROutput` pasa a `false` y el registro anota una advertencia (`OnError` la entrega cuando `Debug_Mode` está activado).

En la salida HDR ningún fotograma pasa por la canalización, por lo que `Snapshot_Get` devuelve `null`; establezca `HDRMode` en `SDR` donde necesite capturas. `MediaPlayerCoreX` reproduce las secuencias HDR como SDR: su cadena de vídeo siempre contiene bloques de efectos y superposiciones.

## Mapeo de tonos a SDR

Cuando una secuencia HDR10 o HLG se reproduce como SDR en un `VideoView` (o en un `VideoViewXSurface` de una aplicación .NET MAUI), el renderizador la convierte a SDR por mapeo de tonos en la GPU, de modo que la imagen conserva su contraste y sus colores en lugar de verse gris y desvaída. Esto abarca `HDRMode` en `SDR`, una pantalla que no indica el formato de la secuencia (una caja de TV SDR, un teléfono antiguo), un decodificador de hardware que no se puede iniciar y los demás motivos anteriores. `HDRInfo.IsHDROutput` es `false` y el registro dice `The HDR10 stream is tone-mapped to SDR.`

- El mapeo de tonos sigue la norma ITU-R BT.2390, como en Apple y Windows: las altas luces se comprimen hacia el blanco de referencia SDR de 203 cd/m² y los colores BT.2020 se convierten a BT.709.
- El brillo máximo se toma de los metadatos de la pantalla de masterización de la secuencia y, si no los hay, de su nivel de luz del contenido (MaxCLL); una secuencia sin ninguno de los dos, y toda secuencia HLG, se toma como 1000 cd/m².
- La fuente debe poder indicar el formato de la secuencia: la entrada del renderizador procede de un `UniversalSourceBlock` a través de bloques de una sola entrada de vídeo (colas, efectos, superposiciones, un tee, como los que construye `MediaPlayerCoreX`), y no se elige ningún programa MPEG-TS. Otras cadenas muestran la secuencia como SDR sin mapeo de tonos.
- Solo `VideoView` aplica el mapeo de tonos. `VideoViewGL`, `VideoViewTX` y el `VideoViewX` de MAUI muestran la secuencia HDR sin él, y el registro lo indica.
- La imagen atraviesa la GPU como RGB de 8 bits, por lo que un degradado suave, como un cielo, puede mostrar bandas leves.
- Las GPU OpenGL ES 2.0 de gama baja sin sombreadores de fragmentos de alta precisión, como las Mali-400 y Mali-450 de muchas cajas Android TV, muestran la secuencia HDR sin mapeo de tonos, y el registro lo indica: en ellas el vídeo bajaría a unos pocos fotogramas por segundo.
- Las cajas Android TV con Android 9 y chip Amlogic, como la Xiaomi Mi Box S, convierten en cambio la secuencia a SDR en su propio hardware de vídeo, a la velocidad de fotogramas completa: con `HDRMode` en `Auto`, el decodificador por hardware dibuja directamente en el `VideoView`. La imagen ocupa toda la vista, así que este camino solo se usa cuando la relación de aspecto de la vista coincide con la de la imagen o `Letterbox` está desactivado, y un cambio posterior de `Letterbox` o del tamaño de la vista se aplica desde el siguiente inicio; los subtítulos mantienen el camino de la GPU. Ahí `Snapshot_Get` devuelve `null`, `HDRInfo.IsHDROutput` sigue en `false` y, mientras se reproduce una secuencia HDR10, la propia caja atenúa el resto de la pantalla de la aplicación.
- Los subtítulos y la marca de agua de la versión de prueba pasan por el mapeo de tonos junto con la imagen, por lo que los estilos de subtítulos grises o de color y los bordes suaves del texto se ven más claros; el texto blanco o amarillo con contorno negro se ve correctamente.
- `Snapshot_Get` devuelve el fotograma ya convertido, sin los subtítulos ni la marca de agua de prueba, que la vista dibuja encima. Una licencia comunitaria mantiene la marca de agua de prueba y el logotipo en el fotograma, y una rotación, un volteo o una transformación GL mantiene en él los subtítulos y la marca de agua de prueba. Las secuencias SDR siguen su camino habitual.

## Subtítulos sobre HDR

Los subtítulos mantienen la salida HDR. El renderizador los dibuja en una capa propia sobre la imagen, en SDR, de modo que el texto conserva un brillo normal sobre el vídeo HDR y se mueve con la imagen. Funcionan las pistas incrustadas y los archivos externos (`SubtitleExternalFile`) en estos formatos: texto como SRT, ASS/SSA con su propio estilo y mapas de bits de DVD, Blu-ray (PGS) y DVB. Una pista incrustada que necesita un analizador que la capa no tiene, como WebVTT en MP4, funciona de otra manera: con esa pista seleccionada, el vídeo se reproduce en SDR, con mapeo de tonos, para que se vean los subtítulos, y el registro indica el motivo. Si se cambia a una pista así durante la reproducción, no se muestra y se escribe una advertencia en el registro. El teletexto y los subtítulos opcionales (closed captions) no se muestran en Android. `UpdateSubtitleOverlay` cambia el desfase, la fuente del texto sin formato y la visibilidad durante la reproducción.

```csharp
var settings = await UniversalSourceSettings.CreateAsync(filename, renderAudio: false, renderSubtitle: true);
var source = new UniversalSourceBlock(settings);

var renderer = new VideoRendererBlock(pipeline, videoView) { SubtitleEnabled = true };
pipeline.Connect(source.VideoOutput, renderer.Input);
pipeline.Connect(source.SubtitleOutput, renderer.SubtitleInput);
```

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

## .NET MAUI

En Android, el `VideoViewX` de MAUI dibuja en una TextureView, y Android convierte a SDR el HDR de una TextureView. Para HDR, coloque en la página un `VideoViewXSurface`: en Android dibuja en una SurfaceView, el `VideoView` nativo; en iOS, Windows y Mac Catalyst es un `VideoViewX`. `AddVisioForgeHandlers()` lo registra.

```xml
<ContentPage xmlns:my="clr-namespace:VisioForge.Core.UI.MAUI;assembly=VisioForge.Core.UI.MAUI" ...>
    <my:VideoViewXSurface x:Name="videoView" />
</ContentPage>
```

```csharp
// La vista que creó el controlador de la página; se aplican las mismas condiciones que arriba.
var renderer = new VideoRendererBlock(pipeline, videoView.GetVideoView());
```

La pantalla compone una SurfaceView, la aplicación no la dibuja: en Android, el vídeo de un `VideoViewXSurface` no sigue las animaciones de opacidad, escala, rotación o traslación de la vista y no se recorta a un contenedor con esquinas redondeadas. Los controles colocados encima en el diseño quedan delante. Use `VideoViewX` cuando el vídeo deba animarse o fundirse. Un `Background` o `BackgroundColor` establecido en un `VideoViewXSurface` no se aplica, ya que cubriría el vídeo. Android destruye la superficie de la vista cuando la vista se oculta, su página se reemplaza o se abandona, o la aplicación pasa a segundo plano, y la canalización que dibuja en ella pasa entonces al estado READY: detenga la reproducción antes y vuelva a iniciarla cuando la vista regrese. La vista puede estar en cualquier diseño, incluidos un `VerticalStackLayout` o un `ScrollView`: en un eje que el diseño deja libre toma el tamaño de la imagen. Inicie entonces la reproducción con `StartAsync`: concede hasta 2 segundos a una vista que aún no tiene superficie para obtenerla, y el método síncrono `Start` no espera. Una vista que no la obtiene en ese tiempo, una oculta, reproduce la secuencia HDR como SDR, y el registro indica el motivo. Las secuencias SDR también se reproducen en un `VideoViewXSurface`.

## Requisitos del dispositivo

Un teléfono, una tableta, una caja Android TV o un dispositivo conectado a un monitor HDR externo solo reproduce HDR cuando informa de estas dos cosas:

1. **Los tipos HDR de la pantalla.** Android los enumera en `Display.getHdrCapabilities()` (y, desde Android 14, en `Display.Mode.getSupportedHdrTypes()`); el formato de la secuencia (HDR10 o HLG) debe estar entre ellos. En una caja de TV o un monitor HDMI esto procede del EDID de la pantalla: el televisor debe anunciar metadatos HDR estáticos para ST 2084 o HLG y la caja debe tener activada la salida HDR. Compruébelo con `adb shell dumpsys display` y busque `HdrCapabilities` con `mSupportedHdrTypes`: 2 es HDR10, 3 es HLG.
2. **Un decodificador de hardware para la secuencia.** `MediaCodecList` de Android enumera los decodificadores: un decodificador HEVC Main 10 o VP9 Profile 2 del fabricante del chip (no `c2.android.*` ni `OMX.google.*`).

`VideoRendererBlock.HDRInfo` indica lo que el SDK leyó de la pantalla (`DisplayFormats`), de modo que la misma comprobación puede hacerse desde la aplicación.

## Recursos relacionados

- [Guía del reproductor de vídeo para Android](android-player.md) - Reproducción en Android con Media Player SDK .NET
- [Guía de implementación en Android](../../deployment-x/Android.md) - Paquetes y configuración para Android
- [Registro de cambios](../../changelog.md) - Últimas actualizaciones y versiones
