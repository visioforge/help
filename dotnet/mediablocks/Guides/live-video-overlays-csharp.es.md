---
title: "Gráficos de emisión y superposiciones en vivo en C# .NET"
description: "Añada rótulos, logotipo, ticker, reloj y GIF a una mezcla de vídeo en vivo en C#, cámbielos en antena y anímelos con fundido, zoom, paneo y squeezeback."
sidebar_label: Gráficos de emisión
tags:
  - Media Blocks SDK
  - .NET
  - Windows
  - Live Video Compositor
  - Overlay
  - Text Overlay
  - Lower Third
  - MP4
  - C#
primary_api_classes:
  - LiveVideoCompositor
  - OverlayManagerText
  - OverlayManagerRectangle
  - OverlayManagerScrollingText
  - OverlayManagerImage
  - OverlayManagerDateTime
  - OverlayManagerGIF
  - OverlayManagerZoom
  - OverlayManagerPan
  - OverlayManagerSqueezeback
  - OverlayManagerFade
---

# Gráficos de emisión y superposiciones de vídeo en vivo en C# .NET

[Media Blocks SDK .NET](https://www.visioforge.com/media-blocks-sdk-net){ .md-button .md-button--primary target="_blank" }

Esta guía coloca gráficos de emisión sobre una mezcla en vivo creada con el [Live Video Compositor](../LiveVideoCompositor/index.md)
(LVC): un rótulo inferior con nombre y cargo, un ticker de noticias que se desplaza, un logotipo que aparece y
desaparece con un fundido, un reloj y una insignia GIF animada. Los gráficos cambian mientras usted está en antena, y
el zoom, el paneo, el squeezeback y el fundido a negro animan toda la imagen. Es lo que un mezclador de vídeo u OBS
Studio añade sobre un programa, hecho con unas pocas líneas de su propio código C#.

![Broadcast Graphics Demo: un rótulo inferior, un logotipo, un reloj, una insignia LIVE animada y un ticker rojo de noticias sobre un vídeo](live-video-overlays-csharp.webp)

```mermaid
graph LR;
    File[Archivo de vídeo en bucle]-->Mixer[Mezclador LVC];
    Mixer-->Overlays[Gestor de superposiciones];
    Overlays-->Preview[Vista previa];
    Overlays-->MP4;
    Mixer-->Speakers[Altavoces];
```

El compositor dibuja sus superposiciones después del mezclador, sobre el programa terminado. Por eso cada salida de
vídeo (la vista previa, un archivo MP4, una emisión de YouTube o RTMP) lleva los mismos gráficos, y usted los dibuja
una sola vez.

## Requisitos

- Windows 10 u 11 y un proyecto WPF; la demo usa `net10.0-windows`.
- Paquetes NuGet: `VisioForge.DotNet.MediaBlocks`, `VisioForge.CrossPlatform.Core.Windows.x64` y
  `VisioForge.CrossPlatform.Libav.Windows.x64`.
- Un archivo de vídeo que sirva de programa.

[Descargue la versión de prueba gratuita](https://www.visioforge.com/media-blocks-sdk-net?from=live-video-overlays-guide#download)
para ejecutar la demo sin licencia.

## Paso 1: crear el programa

Un compositor de 1920x1080 con vista previa, altavoces y un archivo de vídeo en bucle como imagen completa. La guía
[Estudio de streaming en vivo](live-streaming-studio-csharp.md) añade cámaras, la pantalla y escenas al mismo
compositor; los gráficos de abajo funcionan igual sobre cualquier mezcla.

```csharp
var settings = new LiveVideoCompositorSettings(1920, 1080, VideoFrameRate.FPS_25)
{
    MixerType = LVCMixerType.OpenGL,
    AudioEnabled = true
};

_compositor = new LiveVideoCompositor(settings);

await _compositor.Output_AddAsync(new LVCVideoViewOutput("Preview", _compositor, VideoView1, autostart: true));
await _compositor.Output_AddAsync(new LVCAudioOutput("Speakers", _compositor, new AudioRendererBlock(), autostart: true));

// El programa: un archivo de vídeo en bucle, a pantalla completa.
var source = await UniversalSourceSettings.CreateAsync(fileName);
var info = source.GetInfo();
var input = new LVCVideoAudioInput("File", _compositor, new UniversalSourceBlock(source), info.GetVideoInfo(), info.GetAudioInfo(),
    new Rect(0, 0, 1920, 1080), autostart: true, live: false);
input.Pipeline.Loop = true;
await _compositor.Input_AddAsync(input);

await _compositor.StartAsync();
```

Las superposiciones se añaden, actualizan y quitan con `Video_Overlay_Add`, `Video_Overlay_Update`,
`Video_Overlay_Remove` y `Video_Overlay_Clear`, antes del inicio o en cualquier momento mientras el programa está en
marcha. Las coordenadas son píxeles del fotograma del programa.

## Paso 2: leer el reloj del programa

Cada superposición tiene `StartTime` y `EndTime`, y los fundidos y movimientos tienen sus propios instantes de inicio.
Son tiempos en la línea temporal del compositor, que devuelve `DurationAsync`: el tiempo desde que el compositor se
inició. Léalo siempre que un gráfico deba empezar «ahora».

```csharp
// La línea temporal del compositor. Los inicios y finales de las superposiciones, los fundidos y los movimientos se fijan en ella.
private Task<TimeSpan> NowAsync() => _compositor.DurationAsync();
```

Un `EndTime` igual a cero significa «sin final». Una superposición se dibuja desde `StartTime` hasta `EndTime`, y el
gestor de superposiciones la oculta en `EndTime` por sí mismo.

## Paso 3: rótulo inferior

Un rótulo inferior es una barra de fondo y dos líneas de texto. `ZIndex` mantiene el texto sobre la barra: los
elementos con un `ZIndex` más bajo se dibujan primero.

```csharp
_lowerThirdBar = new OverlayManagerRectangle(new SKRect(80, 840, 980, 1000))
{
    Color = new SKColor(16, 40, 90, 220),
    ZIndex = 1
};

_lowerThirdName = new OverlayManagerText(edName.Text, 110, 852)
{
    Font = new FontSettings("Segoe UI", "Bold", 48),
    Color = SKColors.White,
    ZIndex = 2
};

_lowerThirdTitle = new OverlayManagerText(edTitle.Text, 110, 924)
{
    Font = new FontSettings("Segoe UI", "Regular", 32),
    Color = new SKColor(140, 198, 63),
    ZIndex = 2
};
```

Póngalo en antena durante diez segundos. `Video_Overlay_Update` añade un elemento la primera vez y después aplica las
propiedades modificadas, así que la misma llamada lo vuelve a mostrar más tarde.

```csharp
var now = await NowAsync();
foreach (var element in new IOverlayManagerElement[] { _lowerThirdBar, _lowerThirdName, _lowerThirdTitle })
{
    element.StartTime = now;
    element.EndTime = now + TimeSpan.FromSeconds(10);

    // Añade el elemento la primera vez y aplica la nueva ventana después.
    _compositor.Video_Overlay_Update(element);
}
```

Cambie el texto en antena, o retire el rótulo antes de que pasen sus diez segundos:

```csharp
// Texto nuevo en antena; la ventana de tiempo se conserva.
_lowerThirdName.Text = edName.Text;
_lowerThirdTitle.Text = edTitle.Text;
_compositor.Video_Overlay_Update(_lowerThirdName);
_compositor.Video_Overlay_Update(_lowerThirdTitle);
```

```csharp
var now = await NowAsync();
foreach (var element in new IOverlayManagerElement[] { _lowerThirdBar, _lowerThirdName, _lowerThirdTitle })
{
    element.EndTime = now;
    _compositor.Video_Overlay_Update(element);
}
```

## Paso 4: ticker de noticias

`OverlayManagerScrollingText` dibuja una banda y desplaza su texto por ella; con `Infinite` el texto vuelve a empezar
cuando ha salido de la imagen.

```csharp
// Una banda roja en la parte inferior; el texto se desplaza de derecha a izquierda y vuelve a empezar al final.
_ticker = new OverlayManagerScrollingText(edTicker.Text, 0, 1020, speed: 4)
{
    Font = new FontSettings("Segoe UI", "Bold", 32),
    Color = SKColors.White,
    BackgroundTransparent = false,
    BackgroundColor = new SKColor(204, 0, 0),
    Width = 1920,
    Height = 60,
    Infinite = true
};

_compositor.Video_Overlay_Add(_ticker);
```

El ticker dibuja su texto una vez y desplaza esa imagen. Tras cambiar `Text`, llame al método `Update` del propio
ticker para que dibuje el texto nuevo:

```csharp
_ticker.Text = edTicker.Text;
_ticker.Update();
```

Retire el ticker con `_compositor.Video_Overlay_Remove(_ticker)`.

## Paso 5: logotipo con fundido de entrada y salida

Una superposición de imagen puede fundirse sola: `StartFadeIn` y `StartFadeOut` reciben un instante de inicio en el
reloj del programa y una duración. Un PNG conserva su transparencia.

```csharp
var now = await NowAsync();
if (cbLogo.IsChecked == true)
{
    if (_logo == null)
    {
        _logo = new OverlayManagerImage(Path.Combine(AssetsFolder, "logo.png"), 1540, 40);
        _compositor.Video_Overlay_Add(_logo);
    }

    // Fundido de entrada en un segundo, y se queda.
    _logo.EndTime = TimeSpan.Zero;
    _logo.StartFadeIn(now, TimeSpan.FromSeconds(1));
}
else
{
    // Fundido de salida en un segundo; el logotipo no se dibuja después de EndTime.
    _logo.StartFadeOut(now, TimeSpan.FromSeconds(1));
    _logo.EndTime = now + TimeSpan.FromSeconds(1);
}

_compositor.Video_Overlay_Update(_logo);
```

El mismo objeto entra y sale con fundido tantas veces como necesite. `StartAnimation` mueve y redimensiona una
superposición de imagen durante un intervalo de la misma manera, para un logotipo que entra deslizándose.

## Paso 6: reloj

`OverlayManagerDateTime` es una superposición de texto que muestra la hora actual, con el formato de una cadena de
formato de fecha y hora de .NET, y se redibuja en cada fotograma. Una placa semitransparente detrás la mantiene
legible sobre una imagen clara.

```csharp
_clock = new OverlayManagerDateTime(210, 48)
{
    Format = "HH:mm:ss",
    Font = new FontSettings("Segoe UI", "Bold", 36),
    Color = SKColors.White,
    Background = new OverlayManagerBackgroundRectangle { Color = new SKColor(0, 0, 0, 150), Margin = new Rect(10, 2, 10, 2) }
};

_compositor.Video_Overlay_Add(_clock);
```

## Paso 7: GIF animado

Un GIF animado se reproduce en bucle a su propia velocidad de fotogramas. La demo lo usa para una insignia LIVE que
late.

```csharp
_live = new OverlayManagerGIF(Path.Combine(AssetsFolder, "live.gif"), new SKPoint(40, 40));
_compositor.Video_Overlay_Add(_live);
```

`Video_Overlay_Remove` también libera una superposición de imagen, GIF o SVG: cree una nueva para volver a mostrarla.

## Paso 8: animar la imagen

El zoom, el paneo y el squeezeback transforman la imagen dibujada antes que ellos, y el gestor de superposiciones
dibuja por orden de `ZIndex`. Deles un `ZIndex` inferior al de sus gráficos y solo se moverá el vídeo; con el mismo
`ZIndex` que los gráficos añadidos antes, los gráficos se amplían y se mueven con él.

```csharp
// El zoom, el paneo y el squeezeback transforman lo dibujado antes que ellos, así que un ZIndex inferior
// al de los gráficos mueve la imagen y deja los gráficos donde están.
private const int PictureZIndex = -1;
```

### Zoom

```csharp
_zoom = new OverlayManagerZoom(1.5, 1.5) { ZIndex = PictureZIndex };
_compositor.Video_Overlay_Add(_zoom);
```

Quite el elemento de zoom para volver a la imagen completa.

### Paneo

Un paneo pasa de un rectángulo de la imagen a otro durante su ventana de tiempo, con una curva de suavizado, y
mantiene la última posición después.

```csharp
// Del fotograma completo a su cuarto central en cinco segundos; después se mantiene la última posición.
var now = await NowAsync();
_pan = new OverlayManagerPan(
    0, 0, 1920, 1080,
    480, 270, 960, 540,
    now, now + TimeSpan.FromSeconds(5))
{
    Easing = OverlayManagerPanEasing.EaseInOut,
    ZIndex = PictureZIndex
};

_compositor.Video_Overlay_Add(_pan);
```

### Squeezeback

Un squeezeback encoge la imagen en vivo hacia una esquina y muestra un fondo a pantalla completa a su alrededor: el
aspecto de «a continuación» o de créditos de un canal de televisión. `AnimateVideo` lleva la imagen de su primer
rectángulo al de destino en el tiempo indicado. Con `VideoOnTop = true` la imagen se dibuja sobre el fondo; sin él, el
fondo se dibuja sobre la imagen, lo que conviene a un PNG con una ventana transparente.

![Squeezeback en la Broadcast Graphics Demo: el vídeo encogido en la esquina superior izquierda sobre un fondo «a continuación», con la insignia, el reloj y el ticker todavía encima](live-video-overlays-squeezeback.webp)

```csharp
var now = await NowAsync();
_squeezeback = new OverlayManagerSqueezeback(Path.Combine(AssetsFolder, "squeezeback.png"), new Rect(0, 0, 1920, 1080))
{
    VideoOnTop = true,
    ZIndex = PictureZIndex
};

_squeezeback.AnimateVideo(new Rect(40, 40, 1320, 760), now, TimeSpan.FromSeconds(1), OverlayManagerPanEasing.EaseInOut);
_compositor.Video_Overlay_Add(_squeezeback);
```

`Rect` recibe izquierda, arriba, derecha y abajo.

### Fundido a negro

`OverlayManagerFade` funde todo el programa, gráficos incluidos, cuando su `ZIndex` está por encima de ellos. Tras un
fundido de salida, el fotograma queda en negro hasta un fundido de entrada.

```csharp
// Un fundido de un segundo de todo el programa, gráficos incluidos; tras un fundido de salida el fotograma queda en negro.
if (_fade != null)
{
    _compositor.Video_Overlay_Remove(_fade);
}

var now = await NowAsync();
_fade = new OverlayManagerFade(type, now, now + TimeSpan.FromSeconds(1)) { ZIndex = 10 };
_compositor.Video_Overlay_Add(_fade);
```

`type` es `OverlayManagerFadeType.FadeOut` para el fundido a negro y `OverlayManagerFadeType.FadeIn` para la vuelta.

## Paso 9: grabar el programa con sus gráficos

Los gráficos forman parte del programa, así que una grabación iniciada en cualquier momento los lleva:

```csharp
var output = new LVCVideoAudioOutput("MP4", _compositor,
    new MP4OutputBlock(new MP4SinkSettings(file), new OpenH264EncoderSettings(), new AVENCAACEncoderSettings()),
    autostart: false);
await _compositor.Output_AddAsync(output, start: true);
```

Una salida de YouTube, Facebook o RTMP añadida de la misma forma también los lleva; la guía
[Estudio de streaming en vivo](live-streaming-studio-csharp.md) muestra esas salidas.

## Superposiciones en la Live Video Compositor Demo

La Live Video Compositor Demo principal tiene una fila mínima de superposiciones bajo Controls: añadir un texto,
añadir una imagen y quitarlos. Es la misma API sobre un compositor con cualquier fuente y salida.

![La Live Video Compositor Demo con una superposición de texto abajo a la izquierda y una de imagen arriba a la derecha del programa](live-video-compositor-demo-overlays.webp)

## Demos

- **[Broadcast Graphics Demo](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Blocks%20SDK/WPF/CSharp/Broadcast%20Graphics%20Demo)** (WPF): los gráficos de esta guía sobre un vídeo en bucle, con grabación MP4.
- **[Live Video Compositor Demo](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Blocks%20SDK/WPF/CSharp/Live%20Video%20Compositor%20Demo)** (WPF): todos los tipos de fuente y salida del LVC, con superposiciones de texto e imagen.
- **[Live Streaming Studio Demo](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Blocks%20SDK/WPF/CSharp/Live%20Streaming%20Studio%20Demo)** (WPF): fuentes, escenas, grabación y emisión.

Vídeo de las capturas: [*Sintel*](https://durian.blender.org/) © Blender Foundation,
[CC BY 3.0](https://creativecommons.org/licenses/by/3.0/).

## Preguntas frecuentes

### ¿Puedo añadir gráficos al estilo de OBS a mi propia aplicación .NET?

Sí. Los rótulos, tickers, logotipos, relojes y transiciones que OBS Studio añade con sus fuentes y plugins son aquí
objetos .NET: usted los crea en código, los cambia desde su propia interfaz o sus datos, y llegan a cada salida de su
propia aplicación sin ventana ni programa aparte.

### ¿Aparecen las superposiciones en la grabación y en la emisión?

Sí. El gestor de superposiciones dibuja sobre el programa mezclado antes de que se reparta a las salidas, así que la
vista previa, cada grabación y cada emisión muestran los mismos gráficos.

### ¿Por qué desaparecen mis gráficos al hacer zoom o paneo?

El zoom, el paneo y el squeezeback transforman todo lo dibujado antes que ellos. Deles un `ZIndex` inferior al de los
gráficos, como en el paso 8, y solo se moverá el vídeo.

### Cambié el texto del ticker y no pasó nada. ¿Por qué?

El texto desplazable se dibuja una vez en una imagen. Llame a `Update()` en el `OverlayManagerScrollingText` después
de cambiar `Text`, como en el paso 4.

### ¿Puedo usar un logotipo SVG?

Sí. `OverlayManagerSVG` recibe un archivo SVG y una posición y se añade como cualquier otra superposición; se mantiene
nítido a cualquier resolución del programa.

## Véase también

- [Referencia del Live Video Compositor](../LiveVideoCompositor/index.md)
- [Bloque Overlay Manager](../VideoProcessing/OverlayManagerBlock.md)
- [Estudio de streaming en vivo en C#](live-streaming-studio-csharp.md)
- [Salida MP4](../../general/output-formats/mp4.md)
