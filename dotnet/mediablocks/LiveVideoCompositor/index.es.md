---
title: Compositor de Video en Vivo en Tiempo Real en C# .NET
description: Mezcle múltiples fuentes de video y audio en vivo en tiempo real con VisioForge Media Blocks SDK. Cambio dinámico de fuentes para streaming y grabación.
tags:
  - Media Blocks SDK
  - .NET
  - Windows
  - macOS
  - Linux
  - Android
  - iOS
  - Capture
  - Streaming
primary_api_classes:
  - LiveVideoCompositor
  - LVCVideoInput
  - MediaBlock
  - LVCAudioInput
  - LVCAudioOutput

sidebar_label: Live Video Compositor
---

# Compositor de Video en Vivo

[Media Blocks SDK .NET](https://www.visioforge.com/media-blocks-sdk-net){ .md-button .md-button--primary target="_blank" }

El Compositor de Video en Vivo es parte del [VisioForge Media Blocks SDK .NET](https://www.visioforge.com/media-blocks-sdk-net) que le permite agregar y eliminar fuentes y salidas en tiempo real a un pipeline.

Esto le permite crear aplicaciones que manejan simultáneamente múltiples fuentes de video y audio.

Por ejemplo, el LVC le permite comenzar a transmitir a YouTube en el momento justo mientras graba video simultáneamente en disco.
Usando el LVC, puede crear una aplicación similar a OBS Studio.
La guía [Estudio de streaming en vivo en C#](../Guides/live-streaming-studio-csharp.md) construye una paso a paso: fuentes, escenas en vivo, grabación MP4 y streaming a YouTube y Facebook.
La guía [Gráficos de emisión y superposiciones de vídeo en vivo en C#](../Guides/live-video-overlays-csharp.md) añade rótulos, un ticker, un logotipo, un reloj y transiciones animadas sobre la mezcla.
La guía [Clave de croma y un plató virtual en C#](../Guides/chroma-key-virtual-set-csharp.md) recorta un clip de pantalla verde sobre la pantalla o un vídeo y ajusta la clave mientras la mezcla se ejecuta.
La guía [Conmutador multicámara en C#](../Guides/multi-camera-switcher-csharp.md) conmuta cámaras NDI, RTSP y DeckLink en directo, con el audio siguiendo al corte, hacia SDI y un archivo MP4 a la vez.
La guía [Live Video Compositor en .NET MAUI](../Guides/live-video-compositor-maui-csharp.md) mezcla la cámara de un teléfono, un clip en imagen en imagen y un logotipo, y graba y transmite el resultado por RTMP a la vez en Android e iOS.

Cada fuente y salida tiene su identificador único que puede usarse para agregar y eliminar fuentes y salidas en tiempo real.

Cada fuente y salida tiene su propio pipeline independiente que puede iniciarse y detenerse.

## Características

- Soporta múltiples fuentes de video y audio
- Soporta múltiples salidas de video y audio
- Configuración de posición y tamaño de fuentes de video
- Configuración de transparencia de fuentes de video
- Configuración del volumen de fuentes de audio

## Clase LiveVideoCompositor

El `LiveVideoCompositor` es la clase principal que permite agregar y eliminar fuentes y salidas en vivo al pipeline. Al crearlo, es necesario especificar la resolución y tasa de frames a usar. Todas las fuentes con diferente tasa de frames serán automáticamente convertidas a la tasa de frames especificada al crear el LVC.

`LiveVideoCompositorSettings` le permite configurar los parámetros de video y audio. Las propiedades clave incluyen:

- `MixerType`: Especifica el tipo de mezclador de video (ej., `LVCMixerType.OpenGL`, `LVCMixerType.D3D11` (solo Windows), `LVCMixerType.Metal` (Apple: iOS, iPadOS, macOS, Mac Catalyst), o `LVCMixerType.CPU`). El valor predeterminado es `LVCMixerType.Metal` en iOS, iPadOS, macOS y Mac Catalyst, y `LVCMixerType.OpenGL` en el resto, tvOS incluido. En iOS OpenGL funciona sobre una capa de compatibilidad encima de Metal y lee cada fotograma mezclado de vuelta desde la GPU, así que a 720x1280 grabando y transmitiendo cae a 8-20 fps, mientras que el mezclador Metal mantiene 30 fps. El mezclador OpenGL necesita una GPU con soporte de shaders: en una máquina virtual con un adaptador de pantalla básico o en un servidor sin GPU, `StartAsync` devuelve `false` y `OnError` indica el motivo; use `LVCMixerType.CPU` en ese caso. Donde el runtime no incluye el plugin de Metal, como en el simulador de iOS, `LVCMixerType.Metal` mezcla con el mezclador de CPU y registra una advertencia.
- `AudioEnabled`: Un booleano que indica si el flujo de audio está habilitado.
- `VideoWidth`, `VideoHeight`, `VideoFrameRate`: Definen la resolución de video de salida y tasa de frames.
- `AudioFormat`, `AudioSampleRate`, `AudioChannels`: Definen los parámetros de audio de salida.
- `AudioMixerLatency`: Cuánto espera el mezclador de audio una entrada retrasada antes de mezclar sin ella. Por defecto 100 ms; `TimeSpan.Zero` espera solo la latencia que informan las entradas. Se lee una vez, al construir el compositor.
- `VideoView`: Un `IVideoView` opcional para renderizar la salida de video directamente.
- `AudioOutput`: Un `AudioRendererBlock` opcional para renderizar la salida de audio directamente.

También es necesario establecer el número máximo de fuentes y salidas al diseñar su aplicación, aunque esto no es un parámetro directo de `LiveVideoCompositorSettings`.

### Código de ejemplo

1. Cree una nueva instancia de la clase `LiveVideoCompositor`.

```csharp
var settings = new LiveVideoCompositorSettings(1920, 1080, VideoFrameRate.FPS_25);
// Opcionalmente, configure otros ajustes como MixerType, AudioEnabled, etc.
// settings.MixerType = LVCMixerType.OpenGL;
// settings.AudioEnabled = true;
var compositor = new LiveVideoCompositor(settings);
```

2. Agregue fuentes y salidas de video y audio (ver abajo)
3. Inicie el pipeline.

```csharp
await compositor.StartAsync();
```

## Entrada de Video LVC

La clase `LVCVideoInput` se usa para agregar fuentes de video al pipeline LVC. La clase le permite configurar los parámetros de video y el rectángulo de la fuente de video.

Puede usar cualquier bloque que tenga un pad de salida de video. Por ejemplo, puede usar `VirtualVideoSourceBlock` para crear una fuente de video virtual o `SystemVideoSourceBlock` para capturar video desde la webcam.

Las propiedades clave para `LVCVideoInput` incluyen:

- `Rectangle`: Define la posición y tamaño de la fuente de video dentro de la salida del compositor.
- `ZOrder`: Determina el orden de apilamiento de fuentes de video superpuestas.
- `ResizePolicy`: Especifica cómo debe redimensionarse la fuente de video si su relación de aspecto difiere del rectángulo objetivo (`LVCResizePolicy.Stretch`, `LVCResizePolicy.Letterbox`, `LVCResizePolicy.LetterboxToFill`).
- `VideoView`: Un `IVideoView` opcional para previsualizar esta fuente de entrada específica.

### Uso

Al crear un objeto `LVCVideoInput`, debe especificar el `MediaBlock` a usar como fuente de datos de video, junto con `VideoFrameInfoX` describiendo el video, un `Rect` para su ubicación, y si debe `autostart`. Con `autostart: false`, la entrada espera oculta y en silencio hasta que llame a su `StartAsync()`, y vuelve a esperar después de detener y reiniciar el compositor.

### Código de ejemplo

#### Fuente de video virtual

El código de ejemplo a continuación muestra cómo crear un objeto `LVCVideoInput` con un `VirtualVideoSourceBlock` como fuente de video.

```csharp
var rect = new Rect(0, 0, 640, 480);

var name = "Fuente de video [Virtual]";
var settings = new VirtualVideoSourceSettings();
var info = new VideoFrameInfoX(settings.Width, settings.Height, settings.FrameRate);
var src = new LVCVideoInput(name, _compositor, new VirtualVideoSourceBlock(settings), info, rect, true);
// Opcionalmente, configure ZOrder o ResizePolicy
// src.ZOrder = 1;
// src.ResizePolicy = LVCResizePolicy.Letterbox;
if (await _compositor.Input_AddAsync(src))
{
    // agregado exitosamente
}
else
{
    src.Dispose();
}
```

#### Fuente de pantalla

Para plataformas de escritorio, podemos capturar la pantalla. El código de ejemplo a continuación muestra cómo crear un objeto `LVCVideoInput` con un `ScreenSourceBlock` como fuente de video.

```csharp
var settings = new ScreenCaptureDX9SourceSettings();
settings.CaptureCursor = true;
settings.Monitor = 0;
settings.FrameRate = new VideoFrameRate(30);
settings.Rectangle = new Rect(0, 0, 1920, 1080); // (left, top, right, bottom) — pantalla completa 1920x1080

var rect = new Rect(0, 0, 640, 480);
var name = $"Fuente de pantalla";
var info = new VideoFrameInfoX(settings.Rectangle.Width, settings.Rectangle.Height, settings.FrameRate);
var src = new LVCVideoInput(name, _compositor, new ScreenSourceBlock(settings), info, rect, true);
// Opcionalmente, configure ZOrder o ResizePolicy
// src.ZOrder = 0;
// src.ResizePolicy = LVCResizePolicy.Stretch;
if (await _compositor.Input_AddAsync(src))
{
    // agregado exitosamente
}
else
{ 
    src.Dispose(); 
}
```

#### Fuente de video del sistema (webcam)

El código de ejemplo a continuación muestra cómo crear un objeto `LVCVideoInput` con un `SystemVideoSourceBlock` como fuente de video.

Usamos la clase `DeviceEnumerator` para obtener los dispositivos de fuente de video. El primer dispositivo de video se usará como fuente de video. El primer formato de video del dispositivo se usará como formato de video.

```csharp
VideoCaptureDeviceSourceSettings settings = null;

var device = (await DeviceEnumerator.Shared.VideoSourcesAsync())[0];
if (device != null)
{
    var formatItem = device.VideoFormats[0];
    if (formatItem != null)
    {
        settings = new VideoCaptureDeviceSourceSettings(device)
        {
            Format = formatItem.ToFormat()
        };

        settings.Format.FrameRate = dlg.FrameRate;
    }
}

if (settings == null)
{
    MessageBox.Show(this, "No se puede configurar el dispositivo de captura de video.");
    return;
}

var name = $"Fuente de cámara [{device.Name}]";
var rect = new Rect(0, 0, 1280, 720);
var videoInfo = new VideoFrameInfoX(settings.Format.Width, settings.Format.Height, settings.Format.FrameRate);
var src = new LVCVideoInput(name, _compositor, new SystemVideoSourceBlock(settings), videoInfo, rect, true);
// Opcionalmente, configure ZOrder o ResizePolicy
// src.ZOrder = 2;
// src.ResizePolicy = LVCResizePolicy.LetterboxToFill;

if (await _compositor.Input_AddAsync(src))
{
    // agregado exitosamente
}
else
{
    src.Dispose();
}
```

### Mover, redimensionar y atenuar una entrada en directo

`Rectangle`, `ZOrder` y `ResizePolicy` de `LVCVideoInput` fijan la disposición de la entrada solo para su primera construcción; asignarlos después no la mueve. A partir de ahí la disposición es un `VideoMixerStream`: léalo con `Input_VideoStream_Get`, cambie `Rectangle`, `ZOrder` o `Alpha` y aplíquelo con `Input_VideoStream_Update`. El cambio se aplica de inmediato a la mezcla en curso; con el compositor detenido, lo usa el siguiente inicio.

```csharp
// Imagen en imagen: la pantalla ocupa el cuadro, la cámara queda en la esquina inferior derecha.
var stream = _compositor.Input_VideoStream_Get(cameraInput);
if (stream != null)
{
    stream.Rectangle = new Rect(1280, 720, 1900, 1060); // izquierda, arriba, derecha, abajo
    stream.ZOrder = 2;                                  // por encima de la fuente de pantalla
    stream.Alpha = 0.8;                                 // 0 = transparente, 1 = opaco
    _compositor.Input_VideoStream_Update(stream);
}
```

`Input_VideoStream_Get` devuelve `null` para una entrada sin vídeo y antes de la primera construcción de la entrada; hasta entonces, fije la disposición en el propio `LVCVideoInput`.

### Clave de croma (pantalla verde) en una entrada

Asigne `ChromaKey` en un `LVCVideoInput` o `LVCVideoAudioInput` antes de `Input_AddAsync`: el color de la clave (verde, azul o uno personalizado) se vuelve transparente y las entradas con un `ZOrder` menor se ven a través de él. Funciona con todos los `LVCMixerType`, para una entrada añadida antes de `StartAsync` y para una añadida con el compositor en marcha. Para ajustar la clave en directo, convierta el flujo de la entrada en `VideoMixerStreamChromaKey`, cambie su configuración o `ChromaKeyEnabled` y aplíquelo con `Input_VideoStream_Update`; el flujo conserva esos valores tras detener e iniciar.

```csharp
var keyedInput = new LVCVideoInput("Green screen", _compositor, greenScreenSource, greenScreenInfo, new Rect(0, 0, 1920, 1080), autostart: true)
{
    ZOrder = 2, // encima de la entrada de fondo
    ChromaKey = new ChromaKeySettingsX(new Size(greenScreenInfo.Width, greenScreenInfo.Height), ChromaKeyColor.Green, sensitivity: 30, noiseLevel: 3),
};
await _compositor.Input_AddAsync(keyedInput);

// Más tarde, en directo: amplíe la clave o desactívela con false.
if (_compositor.Input_VideoStream_Get(keyedInput) is VideoMixerStreamChromaKey keyed)
{
    keyed.ChromaKeySettings.Sensitivity = 40; // tolerancia de color, 0-90 grados
    keyed.ChromaKeyEnabled = true;            // false muestra la entrada sin clave
    _compositor.Input_VideoStream_Update(keyed);
}
```

## Entrada de Audio LVC

La clase `LVCAudioInput` se usa para agregar fuentes de audio al pipeline LVC. La clase le permite configurar los parámetros de audio y el volumen de la fuente de audio.

Puede usar cualquier bloque que tenga un pad de salida de audio. Por ejemplo, puede usar `VirtualAudioSourceBlock` para crear una fuente de audio virtual o `SystemAudioSourceBlock` para capturar audio desde el micrófono.

### Uso

Al crear un objeto `LVCAudioInput`, debe especificar el `MediaBlock` a usar como fuente de datos de audio, junto con `AudioInfoX` (que requiere formato, canales y tasa de muestreo) y si debe `autostart`.

### Código de ejemplo

#### Fuente de audio virtual

El código de ejemplo a continuación muestra cómo crear un objeto `LVCAudioInput` con un `VirtualAudioSourceBlock` como fuente de audio.

```csharp
var name = "Fuente de audio [Virtual]";
var settings = new VirtualAudioSourceSettings();
var info = new AudioInfoX(settings.Format, settings.SampleRate, settings.Channels);
var src = new LVCAudioInput(name, _compositor, new VirtualAudioSourceBlock(settings), info, true);            
if (await _compositor.Input_AddAsync(src))
{
    // agregado exitosamente
}
else
{
    src.Dispose();
}
```

#### Fuente de audio del sistema (DirectSound en Windows)

El código de ejemplo a continuación muestra cómo crear un objeto `LVCAudioInput` con un `SystemAudioSourceBlock` como fuente de audio.

Usamos la clase `DeviceEnumerator` para obtener los dispositivos de audio. El primer dispositivo de audio se usa como fuente de audio. El primer formato de audio del dispositivo se usa como formato de audio.

```csharp
DSAudioCaptureDeviceSourceSettings settings = null;
AudioCaptureDeviceFormat deviceFormat = null;

var device = (await DeviceEnumerator.Shared.AudioSourcesAsync(AudioCaptureDeviceAPI.DirectSound))[0];
if (device != null)
{
    var formatItem = device.Formats[0];
    if (formatItem != null)
    {
        deviceFormat = formatItem.ToFormat();
        settings = new DSAudioCaptureDeviceSourceSettings(device, deviceFormat);
    }
}    

if (settings == null)
{
    MessageBox.Show(this, "No se puede configurar el dispositivo de captura de audio.");
    return;
}

var name = $"Fuente de audio [{device.Name}]";
var info = new AudioInfoX(deviceFormat.Format, deviceFormat.SampleRate, deviceFormat.Channels);
var src = new LVCAudioInput(name, _compositor, new SystemAudioSourceBlock(settings), info, true);
if (await _compositor.Input_AddAsync(src))
{
    // agregado exitosamente
}
else
{
    src.Dispose();
}
```

### Volumen y silencio por entrada

`Input_AudioVolume_Set(input, volume)` fija el nivel de una entrada en la mezcla de audio (0.0 es silencio, 1.0 el valor predeterminado, hasta 10.0), e `Input_AudioMute_Set(input, mute)` la silencia o le devuelve el sonido; una entrada silenciada conserva su volumen para cuando se reactive. Ambos aceptan cualquier entrada con audio - `LVCAudioInput` o `LVCVideoAudioInput` - antes de `StartAsync` o con el compositor en marcha, y conservan el valor tras detener e iniciar de nuevo; devuelven `false` para una entrada sin audio en este compositor. El valor se descarta al quitar la entrada.

```csharp
// El audio sigue al vídeo: solo se oye la cámara en programa.
foreach (var camera in cameras)
{
    _compositor.Input_AudioMute_Set(camera, camera != programCamera);
}

// O mantener el micrófono del presentador en la mezcla a la mitad de nivel.
_compositor.Input_AudioVolume_Set(microphoneInput, 0.5);
```

## Salida de Video LVC

La clase `LVCVideoOutput` se usa para agregar salidas de video al pipeline LVC. Puede iniciar y detener el pipeline de salida independientemente del pipeline principal.

### Uso

Al crear un objeto `LVCVideoOutput`, debe especificar el `MediaBlock` a usar como salida de datos de video, su `name`, una referencia al `LiveVideoCompositor`, y si debe `autostart` con el pipeline principal. También se puede proporcionar un `MediaBlock` de procesamiento opcional. Usualmente, este elemento se usa para guardar el video como archivo o transmitirlo (sin audio).

Para salidas de video+audio, use la clase `LVCVideoAudioOutput`.

Puede usar SuperMediaBlock para hacer un pipeline de bloques personalizado para la salida de video. Por ejemplo, puede agregar un codificador de video, un muxer y un escritor de archivos para guardar el video en un archivo.

## Salida de Audio LVC

La clase `LVCAudioOutput` se usa para agregar salidas de audio al pipeline LVC. Puede iniciar y detener el pipeline de salida independientemente del pipeline principal.

### Uso

Al crear un objeto `LVCAudioOutput`, debe especificar el `MediaBlock` a usar como salida de datos de audio, su `name`, una referencia al `LiveVideoCompositor`, y si debe `autostart`.

### Código de ejemplo

#### Agregar un renderizador de audio

Agregue un renderizador de audio al pipeline LVC. Necesita crear un objeto `AudioRendererBlock` y luego crear un objeto `LVCAudioOutput`. Finalmente, agregue la salida al compositor.

El primer dispositivo se usa como salida de audio.

```csharp
var audioRenderer = new AudioRendererBlock((await DeviceEnumerator.Shared.AudioOutputsAsync())[0]); 
var audioRendererOutput = new LVCAudioOutput("Renderizador de audio", _compositor, audioRenderer, true);
await _compositor.Output_AddAsync(audioRendererOutput, true);
```

#### Agregar una salida MP3

Agregue una salida MP3 al pipeline LVC. Necesita crear un objeto `MP3OutputBlock` y luego crear un objeto `LVCAudioOutput`. Finalmente, agregue la salida al compositor.

```csharp
var mp3Output = new MP3OutputBlock(outputFile, new MP3EncoderSettings());
var output = new LVCAudioOutput(outputFile, _compositor, mp3Output, false);

if (await _compositor.Output_AddAsync(output))
{
    // agregado exitosamente
}
else
{
    output.Dispose();
}
```

## Salida de Video/Audio LVC

La clase `LVCVideoAudioOutput` se usa para agregar salidas de video+audio al pipeline LVC. Puede iniciar y detener el pipeline de salida independientemente del pipeline principal.

### Uso

Al crear un objeto `LVCVideoAudioOutput`, debe especificar el `MediaBlock` a usar como salida de datos de video+audio, su `name`, una referencia al `LiveVideoCompositor`, y si debe `autostart`. También se pueden proporcionar `MediaBlock`s de procesamiento opcionales para video y audio.

### Código de ejemplo

#### Agregar una salida MP4

```csharp
var mp4Output = new MP4OutputBlock(new MP4SinkSettings("output.mp4"), new OpenH264EncoderSettings(), new MFAACEncoderSettings());

var output = new LVCVideoAudioOutput(outputFile, _compositor, mp4Output, false); 

if (await _compositor.Output_AddAsync(output))
{
    // agregado exitosamente
}
else
{
    output.Dispose();
}
```

#### Agregar una salida WebM

```csharp
var webmOutput = new WebMOutputBlock(new WebMSinkSettings("output.webm"), new VP8EncoderSettings(), new VorbisEncoderSettings());
var output = new LVCVideoAudioOutput(outputFile, _compositor, webmOutput, false);

if (await _compositor.Output_AddAsync(output))
{
   // agregado exitosamente
}
else
{
    output.Dispose();
}
```

#### Transmitir a YouTube Live mientras se graba en MP4

Cada salida se inicia y se detiene por separado, así que un mismo compositor puede grabar toda la sesión en disco y emitir en YouTube solo la parte que usted elija. `YouTubeOutputBlock` recibe la clave de transmisión de YouTube Studio y envía H.264 y AAC al servidor RTMP de YouTube.

```csharp
using VisioForge.Core.LiveVideoCompositorV2;
using VisioForge.Core.MediaBlocks.Sinks;
using VisioForge.Core.Types.X.AudioEncoders;
using VisioForge.Core.Types.X.Sinks;
using VisioForge.Core.Types.X.VideoEncoders;

// Grabación: se inicia con el compositor y dura toda la sesión.
var mp4Output = new MP4OutputBlock(
    new MP4SinkSettings("show.mp4"), new OpenH264EncoderSettings(), new AVENCAACEncoderSettings());
var recording = new LVCVideoAudioOutput("Recording", compositor, mp4Output, autostart: true);
await compositor.Output_AddAsync(recording);

// YouTube Live: se agrega ahora y se inicia cuando el programa sale al aire.
var youTubeOutput = new YouTubeOutputBlock(
    new YouTubeSinkSettings(streamKey), new OpenH264EncoderSettings(), new AVENCAACEncoderSettings());
var live = new LVCVideoAudioOutput("YouTube Live", compositor, youTubeOutput, autostart: false);
await compositor.Output_AddAsync(live);

await compositor.StartAsync();

// Salir en directo.
await live.StartAsync();

// Terminar la emisión; la grabación MP4 sigue en curso.
await live.StopAsync();
```

No guarde la clave de transmisión en el código fuente: permite a cualquiera emitir en su canal. Facebook Live funciona igual con `FacebookLiveOutputBlock` y `FacebookLiveSinkSettings`. Más sobre la salida de YouTube y su configuración: [Transmisión a YouTube](../../general/network-streaming/youtube.md).

## Salida de Vista de Video LVC

La clase `LVCVideoViewOutput` se usa para agregar vista de video al pipeline LVC. Puede usarla para mostrar el video en pantalla.

### Uso

Al crear un objeto `LVCVideoViewOutput`, debe especificar el control `IVideoView` a usar, su `name`, una referencia al `LiveVideoCompositor`, y si debe `autostart`. También se puede proporcionar un `MediaBlock` de procesamiento opcional.

### Código de ejemplo

```csharp
var name = "[VideoView] Vista previa";
var videoRendererOutput = new LVCVideoViewOutput(name, _compositor, VideoView1, true);
await _compositor.Output_AddAsync(videoRendererOutput);
```

VideoView1 es un objeto `VideoView` que se usa para mostrar el video. Cada plataforma / framework de UI tiene su propia implementación de `VideoView`.

Puede agregar varios objetos `LVCVideoViewOutput` al pipeline LVC para mostrar el video en diferentes pantallas.

## Monitorear la velocidad real de renderizado

Cuando se componen muchas entradas a la vez, el compositor puede quedarse por debajo de `VideoFrameRate` si la CPU o la GPU se quedan sin capacidad. Suscríbase a `OnRenderStatistics` para leer la velocidad real de salida y detectar caídas de cuadros a tiempo:

```csharp
compositor.OnRenderStatistics += (sender, e) =>
{
    // Se dispara aproximadamente dos veces por segundo desde un hilo del threadpool.
    Debug.WriteLine($"FPS: {e.ActualFps:F1} / configurado {e.ConfiguredFps:F1}, cuadros totales: {e.FramesDelivered}");
};
```

`RenderStatisticsEventArgs` expone:

- `ActualFps` – velocidad de salida medida durante la última ventana de muestreo.
- `ConfiguredFps` – velocidad de cuadros solicitada en `LiveVideoCompositorSettings.VideoFrameRate`.
- `FramesDelivered` – conteo monotónico de cuadros producidos desde el inicio del compositor.
- `LastFrameTimestamp` – PTS del cuadro más reciente (`TimeSpan.Zero` si aún no hay ninguno).

Si `ActualFps` se mantiene por debajo de `ConfiguredFps` durante varios ticks consecutivos, el pipeline no alcanza la velocidad configurada — causas típicas son demasiadas entradas, resoluciones de origen excesivas, un mixer por software sobrecargado o un codificador lento aguas abajo. Cambiar `LVCMixerType` a `OpenGL`, `D3D11` o, en plataformas Apple, `Metal`, reducir entradas o bajar la resolución de origen normalmente restaura la velocidad configurada.

Serialice al hilo de UI antes de actualizar controles: el evento se dispara en un hilo del threadpool.

## V1 vs V2

El SDK incluye dos implementaciones bajo namespaces diferentes:

- `VisioForge.Core.LiveVideoCompositorV2` – actual, recomendado.
- `VisioForge.Core.LiveVideoCompositor` – implementación original, **en desuso** y marcada para eliminación en una versión futura.

Ambos namespaces exponen una clase `LiveVideoCompositor` con nombre idéntico y los mismos ayudantes `LVC*`. Migrar un archivo suele consistir en cambiar una única línea `using`:

```csharp
// Antes
using VisioForge.Core.LiveVideoCompositor;

// Después
using VisioForge.Core.LiveVideoCompositorV2;
```

Tras cambiar el `using`, `new LiveVideoCompositor(...)` resuelve a la clase V2 y desaparecen las advertencias de obsolescencia. El evento `OnRenderStatistics` solo está disponible en V2.

### Los efectos de vídeo no migran uno a uno

Dos diferencias sobreviven al cambio de `using`, y ambas afectan a `Video_Effects_*`:

- **Alcance.** V1 mantiene un bloque de efectos por canal, dimensionado por `LiveVideoCompositorSettings.VideoChannelCount`, y el argumento `channel` selecciona entre ellos. V2 no tiene `VideoChannelCount` y usa un único bloque de efectos sobre la salida compuesta, después del mezclador, por lo que su argumento `channel` nunca tuvo nada que seleccionar. Las sobrecargas que lo aceptan están obsoletas y delegan en los métodos sin canal: use `Video_Effects_AddOrUpdateAsync(effect)`, `Video_Effects_Get(name)`, `Video_Effects_RemoveAsync(...)` y `Video_Effects_Clear()`.
- **Tipo de efecto.** V1 acepta `IBaseVideoEffect`; V2 acepta `BaseVideoEffect`. Esta diferencia es un error de compilación, no un cambio silencioso.

Para procesar una única entrada en lugar de toda la composición — lo que hacían los efectos por canal de V1 — añada un `VideoEffectsBlock` a la lista `ProcessingVideoBlocks` de esa entrada. Esos bloques se ejecutan entre la fuente y el mezclador:

```csharp
var input = new LVCVideoInput("camera", compositor, sourceBlock, videoInfo, rect, autostart: true);

var effects = new VideoEffectsBlock();
await effects.AddOrUpdateAsync(new GrayscaleVideoEffect("gray"));
input.ProcessingVideoBlocks.Add(effects);

await compositor.Input_AddAsync(input);
```

---

[Aplicación de ejemplo en GitHub](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Blocks%20SDK/WPF/CSharp/Live%20Video%20Compositor%20Demo)
