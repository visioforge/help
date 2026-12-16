---
title: Picture in Picture en iOS, tvOS y Mac Catalyst con C#
description: Reproduzca vídeo en una ventana Picture in Picture en iPhone, iPad, Apple TV y Mac Catalyst con VideoViewSampleBuffer y Media Blocks SDK .NET.
sidebar_label: Picture in Picture en Apple
order: 9
tags:
  - Media Blocks SDK
  - Media Player SDK
  - .NET
  - MediaBlocksPipeline
  - iOS
  - tvOS
  - Mac Catalyst
  - Playback
  - Picture in Picture
  - HDR
  - C#
primary_api_classes:
  - VideoViewSampleBuffer
  - VideoRendererBlock
  - MediaBlocksPipeline
  - AVPictureInPictureController

---

# Picture in Picture en iOS, tvOS y Mac Catalyst

`VideoViewSampleBuffer` es una vista de vídeo para aplicaciones de iPhone, iPad, Apple TV y Mac Catalyst que muestra el vídeo a través de `AVSampleBufferDisplayLayer`, la capa de la que la ventana Picture in Picture del sistema toma su imagen. Con ella, el vídeo que reproduce un `MediaBlocksPipeline` sigue reproduciéndose en una ventana flotante cuando el usuario sale de la aplicación, y los botones de reproducir, pausar y saltar de esa ventana controlan el pipeline.

## Cuándo usarla en lugar de VideoView

| | `VideoView` (Metal) | `VideoViewSampleBuffer` |
|---|---|---|
| Picture in Picture | No | Sí |
| Sistema mínimo | El del SDK | iOS 18, iPadOS 18, tvOS 17, Mac Catalyst 15 |
| HDR10 y HLG en una pantalla SDR | Según `HDRMode` | Con mapeo de tonos de la capa |
| Subtítulos | En la vista | Solo en la aplicación, no en la ventana Picture in Picture |

Use `VideoViewSampleBuffer` en una aplicación de reproducción que deba ofrecer Picture in Picture. En los demás casos, mantenga `VideoView`.

## Reproducir un archivo con Picture in Picture

1. Active el modo en segundo plano **Audio, AirPlay, and Picture in Picture**: añada `audio` a `UIBackgroundModes` en `Info.plist`.
2. Establezca la categoría de la sesión de audio en `Playback` al iniciar la aplicación.
3. Coloque un `VideoViewSampleBuffer` en la jerarquía de vistas y páselo a un `VideoRendererBlock`.
4. Pida a la vista un `AVPictureInPictureController` para el pipeline. Devuelve `null` si el dispositivo no admite Picture in Picture.

```csharp
using AVFoundation;
using AVKit;
using VisioForge.Core.MediaBlocks;
using VisioForge.Core.MediaBlocks.AudioRendering;
using VisioForge.Core.MediaBlocks.Sources;
using VisioForge.Core.MediaBlocks.VideoRendering;
using VisioForge.Core.Types.X.Sources;
using VisioForge.Core.UI.Apple;

// Una vez, al inicio: Picture in Picture sigue reproduciendo fuera de la aplicación solo con esta categoría.
AVAudioSession.SharedInstance().SetCategory(AVAudioSessionCategory.Playback);

// La vista, en su controlador de vista.
var videoView = new VideoViewSampleBuffer(View.Bounds)
{
    AutoresizingMask = UIViewAutoresizing.FlexibleWidth | UIViewAutoresizing.FlexibleHeight
};
View.AddSubview(videoView);

// El pipeline.
var pipeline = new MediaBlocksPipeline();
var source = new UniversalSourceBlock(await UniversalSourceSettings.CreateAsync(url));
var videoRenderer = new VideoRendererBlock(pipeline, videoView);
var audioRenderer = new AudioRendererBlock();
pipeline.Connect(source.VideoOutput, videoRenderer.Input);
pipeline.Connect(source.AudioOutput, audioRenderer.Input);

// El controlador Picture in Picture; null si el dispositivo no lo admite.
var pip = videoView.CreatePictureInPictureController(pipeline);

await pipeline.StartAsync();

// Desde un botón: abrir o cerrar la ventana flotante.
if (pip != null)
{
    if (pip.PictureInPictureActive)
    {
        pip.StopPictureInPicture();
    }
    else
    {
        pip.StartPictureInPicture();
    }
}
```

En iPhone y iPad, `pip.CanStartPictureInPictureAutomaticallyFromInline = true` abre la ventana por sí sola cuando el usuario vuelve a la pantalla de inicio mientras el vídeo se reproduce.

Antes de detener y liberar el pipeline, cierre la ventana con `StopPictureInPicture()`: la ventana reproduce a través de ese pipeline. Para el siguiente pipeline en la misma vista, vuelva a llamar a `CreatePictureInPictureController`: devuelve el mismo controlador, que ahora controla ese pipeline. La vista es dueña del controlador y lo libera cuando se libera la vista, así que no lo libere usted.

## Qué hace la ventana Picture in Picture

- **Reproducir y pausar** llaman a `ResumeAsync` y `PauseAsync` del pipeline.
- **Saltar adelante y atrás** desplazan el pipeline según el intervalo del sistema, dentro de la duración del archivo.
- **La barra de progreso** sigue la posición del pipeline. Una transmisión en directo, que no tiene duración, se muestra como en directo.
- **Volver a la aplicación** devuelve el vídeo a la vista, sin detener la reproducción.

## HDR

Las transmisiones HDR10 y HLG llegan a la capa como fotogramas de 10 bits con su descripción de color, y la capa las muestra como HDR en una pantalla HDR, tanto en la aplicación como en la ventana flotante. En una pantalla SDR la propia capa aplica el mapeo de tonos. Por eso `VideoRendererSettingsX.HDRMode` con el valor `SDR` no tiene efecto en esta vista; el registro lo indica una vez.

El rango de color, la matriz, la función de transferencia y los primarios proceden de los caps negociados de la transmisión. Unos caps sin descripción de color se interpretan como lo hace GStreamer: rango limitado, BT.709 por encima de 576 líneas y BT.601 hasta 576. Los mismos valores completan cualquier campo que la descripción deje sin especificar, como el rango de una transmisión H.264 que solo indica su matriz. Una transmisión cuya descripción de color no se puede leer o no tiene equivalente en Core Video no se muestra, y el registro indica sus caps.

## Limitaciones

- **Las superposiciones y los subtítulos se quedan en la aplicación.** Las imágenes de subtítulos se dibujan en una capa sobre el vídeo, por lo que se ven en la aplicación pero no en la ventana Picture in Picture, que solo toma la capa de vídeo.
- **La vista muestra los fotogramas tal como se decodifican.** Los efectos, la rotación y el volteo van en el pipeline, antes del renderizador, como bloques de procesamiento de vídeo.
- **Las aplicaciones de macOS** (`net10.0-macos`) no tienen esta vista; es para aplicaciones UIKit, incluido Mac Catalyst.

## Ejemplo

- **[MediaPlayer (iOS, tvOS, Mac Catalyst)](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Blocks%20SDK/iOS/MediaPlayer)** — reproduce un archivo con un botón Picture in Picture.

---

Visite nuestra página de [GitHub](https://github.com/visioforge/.Net-SDK-s-samples) para obtener más ejemplos de código.
