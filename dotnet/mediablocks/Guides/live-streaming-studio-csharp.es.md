---
title: "Estudio de streaming en vivo en C# .NET: mezclar y emitir"
description: "Cree un estudio de streaming en C#: mezcle cámara, pantalla, vídeo y logotipo, cambie de escena en vivo, grabe MP4 y emita a YouTube y Facebook."
sidebar_label: Estudio de streaming en vivo
tags:
  - Media Blocks SDK
  - .NET
  - Windows
  - Streaming
  - Live Video Compositor
  - YouTube
  - Facebook Live
  - MP4
  - C#
primary_api_classes:
  - LiveVideoCompositor
  - LiveVideoCompositorSettings
  - LVCVideoInput
  - LVCVideoAudioInput
  - LVCAudioInput
  - VideoMixerStream
  - LVCVideoAudioOutput
  - MP4OutputBlock
  - YouTubeOutputBlock
  - FacebookLiveOutputBlock
---

# Estudio de streaming en vivo en C# .NET: mezclar, grabar y emitir

[Media Blocks SDK .NET](https://www.visioforge.com/media-blocks-sdk-net){ .md-button .md-button--primary target="_blank" }

Esta guía construye un pequeño estudio de streaming en vivo sobre el [Live Video Compositor](../LiveVideoCompositor/index.md)
(LVC). Una cámara, la pantalla, un archivo de vídeo en bucle, un logotipo y un micrófono se mezclan en un único programa
de 1920x1080. Las escenas (imagen en imagen, pantalla completa, lado a lado y cuadrícula) cambian mientras está en vivo.
El programa se previsualiza, se graba en MP4 y se emite a YouTube Live y Facebook Live al mismo tiempo, y cada salida
se inicia y se detiene por separado. Si conoce OBS Studio, es la misma idea en unos cientos de líneas de su propio código C#.

![Live Streaming Studio Demo: un editor de código capturado de la pantalla, con un vídeo en la esquina inferior derecha y un logotipo encima, grabando en MP4 y emitiendo a YouTube Live y Facebook Live](live-streaming-studio-csharp.webp)

```mermaid
graph LR;
    Camera[Cámara]-->LiveVideoCompositor;
    Screen[Pantalla]-->LiveVideoCompositor;
    File[Archivo de vídeo en bucle]-->LiveVideoCompositor;
    Logo[Logotipo]-->LiveVideoCompositor;
    Microphone[Micrófono]-->LiveVideoCompositor;
    LiveVideoCompositor-->Preview[Vista previa];
    LiveVideoCompositor-->Speakers[Altavoces];
    LiveVideoCompositor-->MP4;
    LiveVideoCompositor-->YouTube[YouTube Live];
    LiveVideoCompositor-->Facebook[Facebook Live];
```

Cada entrada y cada salida del compositor funciona en su propio pipeline. Eso es lo que hace posible un estudio:
usted añade una fuente, inicia una grabación o sale en vivo sin detener nada de lo que ya está en marcha.

## Requisitos

- Windows 10 u 11 y un proyecto WPF; la demo usa `net10.0-windows`.
- Paquetes NuGet: `VisioForge.DotNet.MediaBlocks`, `VisioForge.CrossPlatform.Core.Windows.x64` y
  `VisioForge.CrossPlatform.Libav.Windows.x64`.
- Una clave de transmisión de YouTube o Facebook para salir en vivo. Sin ella, cualquier servidor RTMP sirve para
  las pruebas (consulte las preguntas frecuentes).

[Descargue la versión de prueba gratuita](https://www.visioforge.com/media-blocks-sdk-net?from=live-streaming-studio-guide#download)
para ejecutar la demo sin licencia.

## Paso 1: crear el compositor

El compositor se configura una vez: el tamaño y la velocidad de fotogramas del programa, el tipo de mezclador y si
mezcla audio. La vista previa y los altavoces son salidas como cualquier otra y se inician con él.

```csharp
var settings = new LiveVideoCompositorSettings(1920, 1080, VideoFrameRate.FPS_25)
{
    MixerType = LVCMixerType.OpenGL,
    AudioEnabled = true
};

_compositor = new LiveVideoCompositor(settings);
_compositor.OnError += Compositor_OnError;
_compositor.OnAudioVUMeter += Compositor_OnAudioVUMeter;
_compositor.OnRenderStatistics += Compositor_OnRenderStatistics;

// La vista previa y los altavoces son salidas como cualquier otra; se inician con el compositor.
await _compositor.Output_AddAsync(new LVCVideoViewOutput("Preview", _compositor, VideoView1, autostart: true));
await _compositor.Output_AddAsync(new LVCAudioOutput("Speakers", _compositor, new AudioRendererBlock(), autostart: true));

await _compositor.StartAsync();
```

`VideoView1` es el control `VisioForge.Core.UI.WPF.VideoView` de la ventana.

| `LVCMixerType` | Úselo cuando |
| --- | --- |
| `OpenGL` | El valor predeterminado: mezcla en GPU en Windows, macOS y Linux. |
| `D3D11` | Mezcla en GPU mediante Direct3D 11, solo en Windows. |
| `CPU` | No hay aceleración por GPU, por ejemplo en una máquina virtual. |

## Paso 2: añadir las fuentes

Las fuentes se pueden añadir antes del inicio o con el estudio en vivo. Cada una recibe un rectángulo en el fotograma
del programa; las escenas del paso 3 las mueven después.

### Cámara

La primera cámara, en Full HD a 25 fps o más si lo admite; si no, en HD; si no, en cualquier formato desde 640x480.

```csharp
var device = (await DeviceEnumerator.Shared.VideoSourcesAsync()).FirstOrDefault();
var format = device.GetHDOrAnyVideoFormatAndFrameRate(out var frameRate);

var settings = new VideoCaptureDeviceSourceSettings(device) { Format = format.ToFormat() };
settings.Format.FrameRate = frameRate;

var info = new VideoFrameInfoX(settings.Format.Width, settings.Format.Height, frameRate);
var camera = new LVCVideoInput($"Camera [{device.DisplayName}]", _compositor,
    new SystemVideoSourceBlock(settings), info, new Rect(0, 0, 1920, 1080), autostart: true);
await _compositor.Input_AddAsync(camera);
```

Un PC suele listar también tarjetas de captura y cámaras virtuales: elija el dispositivo por su `DisplayName` cuando
el primero no sea la cámara que desea.

### Pantalla

Una zona de la pantalla en píxeles físicos, capturada mediante Direct3D 11. El tamaño de la zona es el tamaño de
fotograma de la entrada.

```csharp
var settings = new ScreenCaptureD3D11SourceSettings
{
    Rectangle = new Rect(0, 0, 1920, 1080), // izquierda, arriba, derecha, abajo
    FrameRate = VideoFrameRate.FPS_25,
    CaptureCursor = false
};

var info = new VideoFrameInfoX(settings.Rectangle.Width, settings.Rectangle.Height, settings.FrameRate);
var screen = new LVCVideoInput("Screen", _compositor, new ScreenSourceBlock(settings), info,
    new Rect(0, 0, 1920, 1080), autostart: true);
await _compositor.Input_AddAsync(screen);
```

### Archivo de vídeo en bucle

Un archivo aporta su vídeo y su audio. `live: false` deja que el archivo se decodifique a su ritmo, sincronizado con
el reloj del compositor, y `Loop` en el pipeline de la entrada lo reinicia al llegar al final: un clip de fondo o un
bucle de «empezamos en breve».

```csharp
var settings = await UniversalSourceSettings.CreateAsync(fileName);
var mediaInfo = settings.GetInfo();

var file = new LVCVideoAudioInput($"File [{Path.GetFileName(fileName)}]", _compositor,
    new UniversalSourceBlock(settings), mediaInfo.GetVideoInfo(), mediaInfo.GetAudioInfo(),
    new Rect(0, 0, 1920, 1080), autostart: true, live: false);

// Volver al principio al llegar al final del archivo.
file.Pipeline.Loop = true;

await _compositor.Input_AddAsync(file);
```

### Logotipo

Una imagen es una entrada de vídeo como cualquier otra. Un `ZOrder` alto la mantiene por encima de todas las escenas.

```csharp
var settings = new ImageVideoSourceSettings(logoFile);
var info = new VideoFrameInfoX(settings.Width, settings.Height, settings.FrameRate);

// Esquina superior derecha, como máximo 240 píxeles de ancho.
var width = Math.Min(240, settings.Width);
var height = settings.Height * width / settings.Width;
var rect = new Rect(1920 - 40 - width, 40, 1920 - 40, 40 + height);

var logo = new LVCVideoInput("Logo", _compositor, new ImageVideoSourceBlock(settings), info, rect, autostart: true)
{
    ZOrder = 100
};
await _compositor.Input_AddAsync(logo);
```

### Micrófono

WASAPI2 también lista cada dispositivo de salida como fuente loopback; `IsLoopback` los distingue de las entradas reales.

```csharp
var device = (await DeviceEnumerator.Shared.AudioSourcesAsync(AudioCaptureDeviceAPI.WASAPI2))
    .FirstOrDefault(d => !d.IsLoopback);
var format = device.Formats.First().ToFormat();

var info = new AudioInfoX(format.Format, format.SampleRate, format.Channels);
var microphone = new LVCAudioInput($"Microphone [{device.DisplayName}]", _compositor,
    new SystemAudioSourceBlock(device.CreateSourceSettings(format)), info, autostart: true);
await _compositor.Input_AddAsync(microphone);
```

`Input_AddAsync` devuelve `false` cuando no se puede añadir una entrada; libere esa entrada con `Dispose`.

## Paso 3: cambiar de escena en vivo

Una escena no es más que nuevas posiciones, orden de apilamiento y opacidad para las entradas que ya están en marcha.
Lea la disposición de una entrada con `Input_VideoStream_Get`, cambie `Rectangle`, `ZOrder` o `Alpha` y aplíquela de
nuevo con `Input_VideoStream_Update`. Nada se reinicia, y la grabación y las emisiones en vivo continúan.

```csharp
private enum Scene { PictureInPicture, FullScreen, SideBySide, Grid }

// Entradas de vídeo en el orden en que se añadieron; una escena las coloca según este orden.
private readonly List<LVCInput> _videoInputs = new List<LVCInput>();

private void ApplyScene(Scene scene)
{
    for (var i = 0; i < _videoInputs.Count; i++)
    {
        var stream = _compositor.Input_VideoStream_Get(_videoInputs[i]);
        if (stream == null)
        {
            continue;
        }

        var (rect, visible) = Layout(scene, i);
        stream.Rectangle = rect;
        stream.ZOrder = (uint)i;
        stream.Alpha = visible ? 1.0 : 0.0;
        _compositor.Input_VideoStream_Update(stream);
    }
}

private static (Rect Rect, bool Visible) Layout(Scene scene, int index)
{
    const int W = 1920;
    const int H = 1080;

    switch (scene)
    {
        case Scene.FullScreen:
            return (new Rect(0, 0, W, H), index == 0);

        case Scene.PictureInPicture:
            // La primera fuente llena el fotograma; la segunda va en la esquina inferior derecha, a un tercio del tamaño.
            return index == 0
                ? (new Rect(0, 0, W, H), true)
                : (new Rect(W * 2 / 3 - 40, H * 2 / 3 - 40, W - 40, H - 40), index == 1);

        case Scene.SideBySide:
            return (new Rect(index * W / 2, H / 4, (index + 1) * W / 2, H * 3 / 4), index < 2);

        default:
            // Cuadrícula de 2x2.
            var column = index % 2;
            var row = index / 2 % 2;
            return (new Rect(column * W / 2, row * H / 2, (column + 1) * W / 2, (row + 1) * H / 2), index < 4);
    }
}
```

El logotipo no está en `_videoInputs`, así que permanece en su sitio en todas las escenas. Una entrada que una escena
oculta sigue en marcha con `Alpha` 0, de modo que volver a ella es instantáneo.

![La escena de cuadrícula: la pantalla, Big Buck Bunny y Sintel en tres cuartos del programa, con el logotipo encima, mientras la grabación MP4 y las dos emisiones en vivo continúan](live-streaming-studio-grid.webp)

Un `Alpha` entre 0 y 1 funde una entrada sobre las que tiene debajo. La [Live Video Compositor Demo](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Blocks%20SDK/WPF/CSharp/Live%20Video%20Compositor%20Demo)
permite fijar a mano el rectángulo, el orden Z y el alpha de cualquier fuente:

![Live Video Compositor Demo: una fuente de pantalla con un vídeo en la esquina inferior derecha con orden Z 1 y alpha 0.8, fijados en el panel Sources y aplicados con Update source](live-video-compositor-demo-pip.webp)

## Paso 4: grabar en MP4 y salir en vivo

Una salida añadida a un compositor en marcha se inicia en su propio pipeline; las demás salidas no se tocan. Al
quitarla, se detiene, se finaliza su archivo o su emisión y se libera. Así cada salida tiene su propio botón de inicio
y de parada.

### Grabar la sesión en MP4

```csharp
var file = Path.Combine(Environment.GetFolderPath(Environment.SpecialFolder.MyVideos), "studio.mp4");
var mp4 = new LVCVideoAudioOutput("MP4", _compositor,
    new MP4OutputBlock(new MP4SinkSettings(file), new OpenH264EncoderSettings(), new AVENCAACEncoderSettings()),
    autostart: false);

if (!await _compositor.Output_AddAsync(mp4, start: true))
{
    mp4.Dispose();
}

// Más tarde, para detener la grabación y finalizar el archivo:
await _compositor.Output_RemoveAsync(mp4.ID);
```

### Emitir a YouTube Live

La clave de transmisión se obtiene en YouTube Studio. Manténgala fuera de su código fuente y de las capturas de pantalla.

```csharp
var youTube = new LVCVideoAudioOutput("YouTube Live", _compositor,
    new YouTubeOutputBlock(new YouTubeSinkSettings(streamKey), new OpenH264EncoderSettings(), new AVENCAACEncoderSettings()),
    autostart: false);

if (!await _compositor.Output_AddAsync(youTube, start: true))
{
    youTube.Dispose();
}
```

### Emitir a Facebook Live

El mismo patrón con el bloque de salida de Facebook:

```csharp
var facebook = new LVCVideoAudioOutput("Facebook Live", _compositor,
    new FacebookLiveOutputBlock(new FacebookLiveSinkSettings(streamKey), new OpenH264EncoderSettings(), new AVENCAACEncoderSettings()),
    autostart: false);
await _compositor.Output_AddAsync(facebook, start: true);
```

Las dos salidas y la grabación MP4 funcionan a la vez; detenga cualquiera de ellas con `Output_RemoveAsync` y las demás
continúan. Para otras plataformas, use la [salida RTMP](../../general/network-streaming/rtmp.md) genérica.

## Paso 5: mostrar el nivel de audio y la velocidad de fotogramas

`OnAudioVUMeter` informa del nivel del audio mezclado del programa, y `OnRenderStatistics`, de la velocidad de
fotogramas que el compositor renderiza realmente junto a la configurada. Actualice la interfaz a través del
dispatcher, como se muestra a continuación.

```csharp
private void Compositor_OnAudioVUMeter(object sender, VUMeterXEventArgs e)
{
    Dispatcher.BeginInvoke((Action)(() =>
    {
        if (e.MeterData == null || e.MeterData.ChannelsCount == 0)
        {
            return;
        }

        volumeMeterL.Amplitude = (float)e.MeterData.Peak[0];
        volumeMeterL.Update();

        if (e.MeterData.ChannelsCount > 1)
        {
            volumeMeterR.Amplitude = (float)e.MeterData.Peak[1];
            volumeMeterR.Update();
        }
    }));
}

private void Compositor_OnRenderStatistics(object sender, RenderStatisticsEventArgs e)
{
    Dispatcher.BeginInvoke((Action)(() => lbFps.Text = $"{e.ActualFps:F1} / {e.ConfiguredFps:F1}"));
}
```

Una velocidad real muy por debajo de la configurada significa que el equipo no da abasto: use un mezclador por GPU,
menos fuentes o una resolución de programa menor.

## Detener el estudio

`StopAsync` detiene todas las entradas y salidas y finaliza el archivo MP4; `DisposeAsync` libera el compositor.

```csharp
await _compositor.StopAsync();
await _compositor.DisposeAsync();
```

## Demos

- **[Live Streaming Studio Demo](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Blocks%20SDK/WPF/CSharp/Live%20Streaming%20Studio%20Demo)** (WPF): el estudio de esta guía, con cinco fuentes, cuatro escenas, vista previa, MP4, YouTube Live y Facebook Live.
- **[Live Video Compositor Demo](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Blocks%20SDK/WPF/CSharp/Live%20Video%20Compositor%20Demo)** (WPF): todos los tipos de fuente y salida del LVC, con la disposición de cada fuente fijada a mano.

Vídeo de las capturas: [*Big Buck Bunny*](https://peach.blender.org/) y [*Sintel*](https://durian.blender.org/)
© Blender Foundation, [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/).

## Preguntas frecuentes

### ¿Es una alternativa a OBS Studio que puedo integrar en mi propia aplicación?

Sí. El compositor le ofrece las piezas de las que está hecho OBS (fuentes, escenas, un mezclador, salidas de grabación y
de streaming) como una API de .NET, de modo que el estudio vive dentro de su propia aplicación, con su propia interfaz y
su propia lógica.

### ¿Cómo pruebo el streaming sin salir en vivo en YouTube?

Pase una URL `rtmp://` completa en lugar de la clave de transmisión, por ejemplo `rtmp://192.168.1.10:1935/test`, y
ejecute un servidor RTMP local como [MediaMTX](https://github.com/bluenviron/mediamtx). `YouTubeSinkSettings` y
`FacebookLiveSinkSettings` aceptan ambos una URL `rtmp://` o `rtmps://` completa en lugar de la clave.

### ¿Cambiar de escena interrumpe la grabación o la emisión?

No. Una escena solo cambia la disposición de las entradas en marcha mediante `Input_VideoStream_Update`; las salidas
nunca se detienen.

## Véase también

- [Referencia del Live Video Compositor](../LiveVideoCompositor/index.md)
- [Streaming a YouTube Live](../../general/network-streaming/youtube.md)
- [Streaming a Facebook Live](../../general/network-streaming/facebook.md)
- [Salida MP4](../../general/output-formats/mp4.md)
