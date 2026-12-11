---
title: "Guía de clave de croma y plató virtual en C# y .NET"
description: Recorte un clip verde o azul sobre su mezcla en vivo en C#, ajuste la tolerancia y el ruido en marcha y cree un plató virtual con el Live Video Compositor.
sidebar_label: Croma (plató virtual)
tags:
  - Media Blocks SDK
  - .NET
  - Windows
  - Live Video Compositor
  - Chroma Key
  - Green Screen
  - C#
primary_api_classes:
  - LiveVideoCompositor
  - LVCVideoInput
  - ChromaKeySettingsX
  - VideoMixerStreamChromaKey
---

# Clave de croma y un plató virtual en C# .NET

[Media Blocks SDK .NET](https://www.visioforge.com/media-blocks-sdk-net){ .md-button .md-button--primary target="_blank" }

Esta guía crea un plató virtual con el [Live Video Compositor](../LiveVideoCompositor/index.md) (LVC): un fondo
- la pantalla o un vídeo en bucle - y encima un clip de pantalla verde, recortado para que el fondo se vea a través
del verde. El color de la clave, su tolerancia y el nivel de ruido cambian mientras la mezcla se ejecuta, y la clave
se puede desactivar y volver a activar. Es lo que hace el filtro Chroma Key de OBS Studio, como una propiedad de una
entrada en su propia aplicación C#.

![La Chroma Key Demo: un teléfono sobre un escritorio cuya pantalla verde está recortada, de modo que el vídeo de detrás del clip se reproduce dentro del teléfono](chroma-key-virtual-set-csharp.webp)

```mermaid
graph LR;
    Background[Pantalla o archivo de vídeo]-->Mixer[Mezclador LVC];
    Clip[Clip de pantalla verde]-->Key[Clave de croma];
    Key-->Mixer;
    Mixer-->Preview[Vista previa];
```

La clave se aplica a una entrada antes del mezclador, así que el programa mezclado - la vista previa, una grabación,
una emisión - lleva la imagen recortada y las demás entradas quedan como están.

## Requisitos

- Windows 10 u 11 y un proyecto WPF; la demo usa `net10.0-windows`.
- Paquetes NuGet: `VisioForge.DotNet.MediaBlocks`, `VisioForge.CrossPlatform.Core.Windows.x64` y
  `VisioForge.CrossPlatform.Libav.Windows.x64`.
- Un clip de pantalla verde (o azul) y un archivo de vídeo si el fondo no es la pantalla.

[Descargue la prueba gratuita](https://www.visioforge.com/media-blocks-sdk-net?from=chroma-key-guide#download)
para ejecutar la demo sin licencia.

## Paso 1: Crear el compositor y el fondo

Un compositor de 1920x1080 con una vista previa y la pantalla como fondo a pantalla completa, abajo del todo
(`ZOrder = 0`). La guía [Estudio de streaming en vivo](live-streaming-studio-csharp.md) añade cámaras, grabación y
emisión al mismo compositor; la clave de abajo funciona en cualquiera de sus entradas.

```csharp
var settings = new LiveVideoCompositorSettings(1920, 1080, VideoFrameRate.FPS_25)
{
    MixerType = LVCMixerType.OpenGL,
    AudioEnabled = false
};

_compositor = new LiveVideoCompositor(settings);

await _compositor.Output_AddAsync(new LVCVideoViewOutput("Preview", _compositor, VideoView1, autostart: true));

// The background: the screen, full frame, at the bottom.
var screen = new ScreenCaptureD3D11SourceSettings
{
    Rectangle = new Rect(0, 0, 1920, 1080),
    FrameRate = VideoFrameRate.FPS_25,
    CaptureCursor = false
};

var background = new LVCVideoInput("Screen", _compositor, new ScreenSourceBlock(screen),
    new VideoFrameInfoX(1920, 1080, screen.FrameRate), new Rect(0, 0, 1920, 1080), autostart: true)
{
    ZOrder = 0
};

await _compositor.Input_AddAsync(background);
await _compositor.StartAsync();
```

Un archivo de vídeo en bucle sirve de fondo del mismo modo que el clip del paso 2, sin la clave.

## Paso 2: Añadir el clip recortado

Asigne `ChromaKey` a la entrada antes de `Input_AddAsync`. Un valor `null` (el predeterminado) deja la entrada sin
recortar; un `ChromaKeySettingsX` la recorta desde su primer fotograma. La entrada se puede añadir antes de
`StartAsync` o, como aquí, mientras el compositor se ejecuta.

```csharp
var source = await UniversalSourceSettings.CreateAsync(clipFile, renderAudio: false);
var info = source.GetInfo().GetVideoInfo();

var clip = new LVCVideoInput("Green screen", _compositor, new UniversalSourceBlock(source), info,
    new Rect(0, 0, 1920, 1080), autostart: true)
{
    // On top of the background.
    ZOrder = 1,
    ChromaKey = new ChromaKeySettingsX(new Size(info.Width, info.Height), ChromaKeyColor.Green,
        sensitivity: 20, noiseLevel: 2)
};

// Restart from the beginning at the end of the file.
clip.Pipeline.Loop = true;

await _compositor.Input_AddAsync(clip);
```

`ChromaKey` funciona con todos los tipos de mezclador - `CPU`, `OpenGL` y `D3D11`. Los dos números son los controles
principales de la clave:

| Ajuste | Rango | Qué hace |
|--------|-------|----------|
| `Sensitivity` | 0 - 90 | La tolerancia, en grados alrededor del color de la clave: cuanto más alta, más tonos de verde se recortan. |
| `NoiseLevel` | 0 - 64 | Elimina los puntos que quedan en la zona recortada. |

Empiece por los valores predeterminados (20 y 2), suba `Sensitivity` hasta que desaparezca toda la pantalla verde y
pare antes de que empiecen a desaparecer los bordes del sujeto.

## Paso 3: Ajustar la clave mientras la mezcla se ejecuta

`ChromaKey` inicializa la entrada cuando se añade. Para cambiar la clave de una entrada en marcha, obtenga su flujo
del mezclador, cámbielo y vuelva a enviarlo:

```csharp
if (_compositor.Input_VideoStream_Get(clip) is VideoMixerStreamChromaKey stream)
{
    stream.UpdateChromaKeySettings(new ChromaKeySettingsX(new Size(info.Width, info.Height), ChromaKeyColor.Green,
        sensitivity: 35, noiseLevel: 4));
    _compositor.Input_VideoStream_Update(stream);
}
```

La demo lo llama en cada movimiento de sus controles de tolerancia y ruido, así que la clave sigue al control sin
reiniciar nada.

## Paso 4: Desactivar y activar la clave

`ChromaKeyEnabled` en el mismo flujo desactiva la clave - el clip se muestra tal como se grabó, con el verde - y la
vuelve a activar con los mismos ajustes:

```csharp
if (_compositor.Input_VideoStream_Get(clip) is VideoMixerStreamChromaKey stream)
{
    stream.ChromaKeyEnabled = false;
    _compositor.Input_VideoStream_Update(stream);
}
```

`Input_RemoveAsync(clip.ID)` saca el clip recortado de la mezcla; el fondo se queda.

## Paso 5: Una pantalla azul o un color personalizado

`ChromaKeyColor.Blue` recorta una pantalla azul. Para cualquier otro color de fondo elija `ChromaKeyColor.Custom` y
asigne `CustomColor`:

```csharp
using SkiaSharp;

var key = new ChromaKeySettingsX(new Size(info.Width, info.Height), ChromaKeyColor.Custom)
{
    CustomColor = SKColor.Parse("#00B140")
};
```

La demo tiene una lista de colores (Green, Blue, Custom) y un cuadro de texto para el color personalizado en notación
HTML.

## Clave de croma en la Live Video Compositor Demo

La Live Video Compositor Demo principal tiene una casilla **Chroma key (green)** junto a sus botones Add y Remove de
fuentes. Márquela antes de añadir una fuente y esa fuente se recorta con los ajustes verdes predeterminados: una forma
rápida de probar un clip de pantalla verde sobre cualquier mezcla.

## Demos

- **[Chroma Key Demo](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Blocks%20SDK/WPF/CSharp/Chroma%20Key%20Demo)** (WPF) - el plató virtual de esta guía: la pantalla o un vídeo como fondo, un clip recortado, tolerancia, ruido y color en vivo.
- **[Live Video Compositor Demo](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Blocks%20SDK/WPF/CSharp/Live%20Video%20Compositor%20Demo)** (WPF) - todos los tipos de fuente y salida del LVC, con la opción de clave de croma.
- **[Live Streaming Studio Demo](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Blocks%20SDK/WPF/CSharp/Live%20Streaming%20Studio%20Demo)** (WPF) - fuentes, escenas, grabación y emisión.

Vídeo de la captura: el clip de pantalla verde
[*Mobile phone featuring a green screen surrounded by several books*](https://mixkit.co/free-stock-video/mobile-phone-featuring-a-green-screen-surrounded-by-several-books-100079/)
de Mixkit, [Mixkit Stock Video Free License](https://mixkit.co/license/#videoFree); el fondo
[*Big Buck Bunny*](https://peach.blender.org/) © Blender Foundation, [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/).

## Preguntas frecuentes

### ¿Puedo recortar una pantalla verde en mi propia aplicación .NET, como hace OBS?

Sí. La clave de croma que OBS Studio añade como filtro de una fuente es aquí la propiedad `ChromaKey` de una entrada:
la asigna en código, la ajusta desde su propia interfaz y la imagen recortada llega a todas las salidas de su
aplicación.

### ¿Puedo recortar una cámara?

Sí. `ChromaKey` es una propiedad de `LVCVideoInput` y `LVCVideoAudioInput`, sea cual sea el bloque que las alimenta:
una cámara, una capturadora, una fuente NDI o RTSP o un archivo. Ilumine la pantalla verde de forma uniforme y la clave
necesitará menos tolerancia.

### Los bordes del sujeto se ven verdes. ¿Qué cambio?

Suba `Sensitivity` unos grados cada vez; si el sujeto empieza a desaparecer, vuelva atrás y suba `NoiseLevel`. Una
pantalla mal iluminada se recorta peor de lo que ningún ajuste puede arreglar.

### Cambié `ChromaKey` en una entrada en marcha y no pasó nada. ¿Por qué?

`ChromaKey` inicializa la entrada cuando se añade. Una entrada en marcha se ajusta a través de su flujo, como en el
paso 3.

## Véase también

- [Referencia del Live Video Compositor](../LiveVideoCompositor/index.md)
- [Estudio de streaming en vivo en C#](live-streaming-studio-csharp.md)
- [Gráficos de emisión y superposiciones en vivo en C#](live-video-overlays-csharp.md)
