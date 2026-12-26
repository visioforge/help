---
title: Fuentes Media Blocks SDK — Webcam, Archivo, RTSP, Pantalla
description: Conecta cualquier entrada a un pipeline Media Blocks — webcams, archivos, RTSP, RTMP, SRT, NDI, Decklink, pantalla, virtual. API enumeración C# / .NET.
sidebar_label: Fuentes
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
  - USB
  - UVC
primary_api_classes:
  - VideoRendererBlock
  - MediaBlocksPipeline
  - AudioRendererBlock
  - UniversalSourceBlock
  - PlaylistSourceBlock
  - DeviceEnumerator
  - AndroidUVCSourceBlock

---

# Bloques Fuente - Media Blocks SDK .NET

[Media Blocks SDK .NET](https://www.visioforge.com/media-blocks-sdk-net){ .md-button .md-button--primary target="_blank" }

Los bloques fuente proporcionan datos al pipeline y son típicamente los primeros bloques en cualquier cadena de procesamiento de medios. El Media Blocks SDK .NET proporciona una colección completa de bloques fuente para diversas entradas incluyendo dispositivos hardware, archivos, redes y fuentes virtuales.

!!! tip "Agentes de IA: usa el servidor MCP de VisioForge"

    ¿Lo construyes con **Claude Code**, **Cursor** u otro agente de IA?
    Conecta al servidor MCP público de VisioForge
    ([documentación](../../general/mcp-server-usage.md))
    en `https://mcp.visioforge.com/mcp` para consultas estructuradas de la API,
    ejemplos de código ejecutables y guías de despliegue — más preciso que
    buscar en `llms.txt`. Sin autenticación requerida.

    Claude Code: `claude mcp add --transport http visioforge-sdk https://mcp.visioforge.com/mcp`

## Bloques Fuente de Hardware

<a id="system-video-source"></a>
### Fuente de Video del Sistema

SystemVideoSourceBlock se usa para acceder a webcams y otros dispositivos de captura de video.

#### Información del bloque

Nombre: SystemVideoSourceBlock.

| Dirección del pin | Tipo de medio | Conteo de pines |
| --- | :---: | :---: |
| Salida de video | video sin comprimir | 1 |

#### Enumerar dispositivos disponibles

Use el método `DeviceEnumerator.Shared.VideoSourcesAsync()` para obtener una lista de dispositivos disponibles y sus especificaciones: resoluciones disponibles, tasas de frames y formatos de video.
Este método devuelve una lista de objetos `VideoCaptureDeviceInfo`. Cada objeto `VideoCaptureDeviceInfo` proporciona información detallada sobre un dispositivo de captura.

#### El pipeline de muestra

```mermaid
graph LR;
    SystemVideoSourceBlock-->VideoRendererBlock;
```

#### Código de muestra

```csharp
// crear pipeline
var pipeline = new MediaBlocksPipeline();

// crear fuente de video
VideoCaptureDeviceSourceSettings videoSourceSettings = null;

// seleccionar el primer dispositivo
var device = (await DeviceEnumerator.Shared.VideoSourcesAsync())[0];
if (device != null)
{
    // seleccionar el primer formato (puede no ser el mejor, pero es solo una muestra)
    var formatItem = device.VideoFormats[0];
    if (formatItem != null)
    {
        videoSourceSettings = new VideoCaptureDeviceSourceSettings(device)
        {
            Format = formatItem.ToFormat()
        };

        // seleccionar la primera tasa de frames
        if (formatItem.FrameRateList.Count > 0)
        {
            videoSourceSettings.Format.FrameRate = formatItem.FrameRateList[0];
        }
    }
}

// crear bloque fuente de video usando el dispositivo y formato seleccionado
var videoSource = new SystemVideoSourceBlock(videoSourceSettings);

// crear bloque renderizador de video
var videoRenderer = new VideoRendererBlock(pipeline, VideoView1);

// conectar bloques
pipeline.Connect(videoSource.Output, videoRenderer.Input);

// iniciar pipeline
await pipeline.StartAsync();
```

#### Aplicaciones de muestra

- [Demo de Captura de Video Simple (WPF)](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Blocks%20SDK/WPF/CSharp/Simple%20Capture%20Demo)

#### Comentarios

Puede especificar una API para usar durante la enumeración de dispositivos (consulte la descripción del enum `VideoCaptureDeviceAPI` bajo `SystemVideoSourceBlock` para valores típicos). Las plataformas Android e iOS tienen solo una API, mientras que Windows y Linux tienen múltiples APIs.

En Android este bloque enumera las cámaras a través de Camera2, que solo ve una cámara USB conectada por OTG en los dispositivos cuyo fabricante incluye el External Camera HAL, y muchos teléfonos no lo hacen. Para capturar desde una cámara USB en Android, use en su lugar el [Bloque fuente de cámara USB (UVC)](#usb-uvc-camera-source-block).

En Android 9 y posteriores, muchos teléfonos ocultan sus lentes ultra gran angular y teleobjetivo detrás de una cámara lógica que cambia de lente según el zoom. La lista de dispositivos contiene entonces también cada una de esas lentes como una cámara propia, después de las cámaras que el teléfono lista por sí mismo: `LensType` las distingue (`MultiCamera` para la cámara lógica, `Wide`, `UltraWide` o `Telephoto` para una lente, según su distancia focal frente a la lente principal de su lado, `Unknown` cuando la cámara no informa de lo que lo determina o es una cámara USB externa; solo Android e iOS), y `PhysicalCameraId` identifica la lente. Seleccione esa cámara como cualquier otra para capturar a través de esa única lente, con sus propios tamaños de video. El zoom recorta esa lente cuando el teléfono admite un recorte por lente; si no, `Camera2Capabilities.MaxDigitalZoom` es 1:

```csharp
var cameras = await DeviceEnumerator.Shared.VideoSourcesAsync();
var ultraWide = cameras.FirstOrDefault(c => c.LensType == VideoCaptureLensType.UltraWide);
```

En Android 10 y posteriores, si el teléfono no transmite una lente por separado, el inicio falla con un error que lo indica.

En iOS la lista de dispositivos contiene también las cámaras traseras ultra gran angular, teleobjetivo y multicámara, después de las cámaras gran angular trasera y delantera. `LensType` es el tipo de la propia cámara: `Wide`, `UltraWide`, `Telephoto`, `MultiCamera` para una cámara doble o triple, `Unknown` para una cámara externa en un iPad. El mismo código elige la lente ultra gran angular en ambas plataformas.

#### Plataformas

Windows, macOS, Linux, iOS, Android.

<a id="system-audio-source"></a>
### Fuente de Audio del Sistema

SystemAudioSourceBlock se usa para acceder a mics y otros dispositivos de captura de audio.

#### Información del bloque

Nombre: SystemAudioSourceBlock.

| Dirección del pin | Tipo de medio | Conteo de pines |
| --- | :---: | :---: |
| Salida de audio | audio sin comprimir | 1 |

#### Enumerar dispositivos disponibles

Use la llamada al método `DeviceEnumerator.Shared.AudioSourcesAsync()` para obtener una lista de dispositivos disponibles y sus especificaciones.

Durante la enumeración de dispositivos, puede obtener la lista de dispositivos disponibles y sus especificaciones. Puede seleccionar el dispositivo y su formato para crear los ajustes de fuente.

#### El pipeline de muestra

```mermaid
graph LR;
    SystemAudioSourceBlock-->AudioRendererBlock;
```

#### Código de muestra

```csharp
// crear pipeline
var pipeline = new MediaBlocksPipeline();

// crear bloque fuente de audio
IAudioCaptureDeviceSourceSettings audioSourceSettings = null;

// seleccionar primer dispositivo
var device = (await DeviceEnumerator.Shared.AudioSourcesAsync())[0];
if (device != null)
{
    // seleccionar primer formato
    var formatItem = device.Formats[0];
    if (formatItem != null)
    {
        audioSourceSettings = device.CreateSourceSettings(formatItem.ToFormat());
    }    
}

// crear bloque fuente de audio usando dispositivo y formato seleccionado
var audioSource = new SystemAudioSourceBlock(audioSourceSettings);

// crear bloque renderizador de audio  
var audioRenderer = new AudioRendererBlock();

// conectar bloques
pipeline.Connect(audioSource.Output, audioRenderer.Input);

// iniciar pipeline
await pipeline.StartAsync();
```

#### Capturar audio desde altavoces (loopback)

`LoopbackAudioCaptureDeviceSourceSettings` solo está disponible en Windows; en Linux, grabe en su lugar la fuente monitor de una salida (vea el final de esta sección). En Windows, use la clase `LoopbackAudioCaptureDeviceSourceSettings` para crear ajustes de fuente para captura de audio loopback.

WASAPI2 se usa como la API predeterminada para captura de audio loopback. Puede especificar la API para usar durante la enumeración de dispositivos.

```csharp
// crear pipeline
var pipeline = new MediaBlocksPipeline();

// crear bloque fuente de audio
var deviceItem = (await DeviceEnumerator.Shared.AudioOutputsAsync(AudioOutputDeviceAPI.WASAPI2)).FirstOrDefault();
if (deviceItem == null)
{
    return;
}

var audioSourceSettings = new LoopbackAudioCaptureDeviceSourceSettings(deviceItem);
var audioSource = new SystemAudioSourceBlock(audioSourceSettings);

// crear bloque renderizador de audio  
var audioRenderer = new AudioRendererBlock();

// conectar bloques
pipeline.Connect(audioSource.Output, audioRenderer.Input);

// iniciar pipeline
await pipeline.StartAsync();
```

WASAPI2 también incluye cada dispositivo de salida entre las fuentes de audio, con `AudioCaptureDeviceInfo.IsLoopback` activado. Una entrada así de `DeviceEnumerator.Shared.AudioSourcesAsync(AudioCaptureDeviceAPI.WASAPI2)`, convertida en configuración con `CreateSourceSettings()` y pasada a `SystemAudioSourceBlock`, graba lo que reproduce esa salida, igual que `LoopbackAudioCaptureDeviceSourceSettings`. En Linux, `IsLoopback` también está activado en las fuentes monitor de las salidas de PulseAudio (y de PipeWire a través de su servidor PulseAudio), que graban lo que reproduce el sistema: tome una de `DeviceEnumerator.Shared.AudioSourcesAsync(AudioCaptureDeviceAPI.Pulse)` con `d => d.IsLoopback` y pase el resultado de su `CreateSourceSettings()` a `SystemAudioSourceBlock`. `IsLoopback`, y la grabación desde estas entradas de WASAPI2, llegaron en la primera versión posterior a la 2026.11.21; con versiones anteriores, use `LoopbackAudioCaptureDeviceSourceSettings` en Windows y elija el monitor de Linux por su nombre, que el servidor de sonido traduce al idioma del sistema.

#### Aplicaciones de muestra

- [Demo de Captura de Audio](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Blocks%20SDK/WPF/CSharp/Audio%20Capture%20Demo)
- [Demo de Captura Simple](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Blocks%20SDK/WPF/CSharp/Simple%20Capture%20Demo)

#### Comentarios

Puede especificar una API para usar durante la enumeración de dispositivos. Las plataformas Android e iOS tienen solo una API, mientras que Windows y Linux tienen múltiples APIs.

#### Plataformas

Windows, macOS, Linux, iOS, Android.

### Bloque Fuente ASIO

`ASIOSourceBlock` captura audio de un dispositivo Steinberg ASIO con un conjunto elegido de canales de entrada y tamaño de búfer.

Úselo con interfaces de audio profesionales y de múltiples entradas: ASIO accede directamente al driver, con un tamaño de búfer elegido por usted para una latencia baja, y permite tomar entradas individuales (por ejemplo, solo el micrófono de la entrada 3) en lugar del par estéreo que expone Windows. Para una tarjeta de sonido común o unos auriculares USB, `SystemAudioSourceBlock` con WASAPI es más sencillo y no necesita un driver adicional.

#### Información del bloque

Nombre: ASIOSourceBlock.

| Dirección del pin | Tipo de medio | Conteo de pines |
| --- | :---: | :---: |
| Salida de audio | audio sin comprimir | 1 |

#### Enumerar dispositivos disponibles

`ASIOSourceBlock.GetDevicesAsync()` devuelve las entradas ASIO, la misma lista que `DeviceEnumerator.Shared.AudioSourcesAsync(AudioCaptureDeviceAPI.ASIO)`. `ASIOSourceBlock.IsAvailable()` indica si el plugin ASIO está presente.

#### Código de ejemplo

```csharp
var pipeline = new MediaBlocksPipeline();

// ASIO inputs come from the regular device enumerator, filtered by API
var device = (await ASIOSourceBlock.GetDevicesAsync())[0];

var source = new ASIOSourceBlock(new ASIOSourceSettings(device)
{
    Channels = new[] { 0, 1 }, // zero-based; null or empty opens every channel
    BufferSize = 0,             // 0 = the driver's preferred buffer size
});

var renderer = new AudioRendererBlock();
pipeline.Connect(source.Output, renderer.Input);

await pipeline.StartAsync();
```

#### Observaciones

- `Channels` recibe índices de canales de entrada basados en cero y en orden ascendente. Un índice que el dispositivo no tiene detiene el inicio con un error en lugar de abrir todos los canales en silencio.
- `BufferSize` se expresa en muestras; 0 usa el tamaño preferido del driver. Un tamaño fuera del rango o de la granularidad del driver detiene el inicio con un error.
- Un dispositivo ASIO también puede pasarse a `SystemAudioSourceBlock` mediante `device.CreateSourceSettings(format)`, y a Video Capture SDK .NET (`VideoCaptureCoreX`):

```csharp
var device = (await DeviceEnumerator.Shared.AudioSourcesAsync(AudioCaptureDeviceAPI.ASIO))[0];
videoCapture.Audio_Source = device.CreateSourceSettingsVC();
```

- El dispositivo se abre con la frecuencia y el formato de muestra con los que trabaja su driver; el SDK los convierte para el siguiente bloque.

#### Plataformas

Windows. Requiere el paquete `VisioForge.CrossPlatform.Core.Windows.Adds.x64` y un driver ASIO instalado.

### Bloque Fuente Basler

El bloque fuente Basler soporta cámaras USB3 Vision y GigE de Basler.
El SDK o Runtime de Pylon debería estar instalado para usar la fuente de cámara.

#### Información del bloque

Nombre: BaslerSourceBlock.

| Dirección del pin   |      Tipo de medio      | Conteo de pines  |
|---------------------|:-----------------------:|:----------------:|
| Salida de video     |     Sin comprimir       |        1         |

#### El pipeline de muestra

```mermaid
graph LR;
    BaslerSourceBlock-->VideoRendererBlock;
```

#### Código de muestra

```csharp
var pipeline = new MediaBlocksPipeline();

// obtener información de fuente Basler enumerando fuentes
var sources = await DeviceEnumerator.Shared.BaslerSourcesAsync();
var sourceInfo = sources[0];

// crear fuente Basler    
var source = new BaslerSourceBlock(new BaslerSourceSettings(sourceInfo));

// crear renderizador de video para VideoView
var videoRenderer = new VideoRendererBlock(pipeline, VideoView1);

// conectar
pipeline.Connect(source.Output, videoRenderer.Input);

// iniciar
await pipeline.StartAsync();
```

#### Aplicaciones de muestra

- [Demo de Fuente Basler (WPF)](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Blocks%20SDK/WPF/CSharp/Basler%20Source%20Demo)

#### Plataformas

Windows (x64). Windows on Arm y las aplicaciones de 32 bits (x86) no son compatibles: en Windows, Basler pylon SDK solo es compatible con x64. En Linux y macOS, use el [Bloque Fuente GenICam](#bloque-fuente-genicam).

### Bloque Fuente Spinnaker/FLIR

La fuente Spinnaker/FLIR soporta conexión a cámaras FLIR usando el SDK Spinnaker.

Para usar el `SpinnakerSourceBlock`, primero debe enumerar las cámaras Spinnaker disponibles y a continuación configurar la fuente mediante `SpinnakerSourceSettings`.

#### Enumerar dispositivos y `SpinnakerCameraInfo`

Use `DeviceEnumerator.Shared.SpinnakerSourcesAsync()` para obtener una lista de objetos `SpinnakerCameraInfo`. Cada `SpinnakerCameraInfo` proporciona detalles sobre una cámara detectada:

- `Name` (string): identificador único o nombre de la cámara. A menudo es un número de serie o una combinación modelo-serie.
- `NetworkInterfaceName` (string): nombre de la interfaz de red si es una cámara GigE.
- `Vendor` (string): nombre del fabricante.
- `Model` (string): modelo de cámara.
- `SerialNumber` (string): número de serie de la cámara.
- `FirmwareVersion` (string): versión de firmware de la cámara.
- `SensorSize` (`Size`): dimensiones del sensor (Width, Height). Es posible que deba llamar a un método como `ReadInfo()` sobre `SpinnakerCameraInfo` (si está disponible o lo implica la enumeración) para rellenar este valor.
- `WidthMax` (int): ancho máximo del sensor.
- `HeightMax` (int): alto máximo del sensor.

Seleccione un `SpinnakerCameraInfo` de la lista para inicializar `SpinnakerSourceSettings`.

#### Configuración

`SpinnakerSourceBlock` se configura mediante `SpinnakerSourceSettings`. Propiedades clave:

- `Name` (string): nombre de la cámara (de `SpinnakerCameraInfo.Name`) que se usará.
- `Region` (`Rect`): tamaño de fotograma a capturar del sensor — pase `new Rect(0, 0, width, height)`. El desplazamiento X e Y aún no se aplica: la cámara conserva el desplazamiento que ya tiene, y un X o Y distinto de cero se informa como advertencia.
- `FrameRate` (`VideoFrameRate`): tasa de fotogramas deseada, un número entero de fotogramas por segundo (una tasa fraccionaria como 29,97 se rechaza). Vacía: la tasa propia de la cámara.
- `PixelFormat` (`SpinnakerPixelFormat` enum): formato de píxel deseado (`RGB` o `GRAY8`). Predeterminado `RGB`.
- `OffsetX` (int): desplazamiento X del ROI en el sensor (predeterminado 0). Aún no se aplica; un valor distinto de cero se informa como advertencia.
- `OffsetY` (int): desplazamiento Y del ROI en el sensor (predeterminado 0). Aún no se aplica; un valor distinto de cero se informa como advertencia.
- `ExposureMinimum` (int): tiempo mínimo de exposición para el algoritmo de exposición automática (microsegundos, p. ej., 10-29999999). Predeterminado 0 (auto/valor por defecto de la cámara).
- `ExposureMaximum` (int): tiempo máximo de exposición para el algoritmo de exposición automática (microsegundos). Predeterminado 0 (auto/valor por defecto de la cámara).
- `ShutterType` (`SpinnakerSourceShutterType?`): tipo de obturador (p. ej., `Rolling`, `Global`). Predeterminado `null` (el modo de obturador propio de la cámara).

Constructor:
`SpinnakerSourceSettings(string name, Rect region, VideoFrameRate frameRate, SpinnakerPixelFormat pixelFormat = SpinnakerPixelFormat.RGB)`

#### Información del bloque

Nombre: SpinnakerSourceBlock.

| Dirección del pin | Tipo de medio | Conteo de pines |
| --- | :---: | :---: |
| Salida de video | varios | uno o más |

#### El pipeline de muestra

`SpinnakerSourceBlock:Output` &#8594;  `VideoRendererBlock`

#### Código de muestra

```csharp
var pipeline = new MediaBlocksPipeline();

var sources = await DeviceEnumerator.Shared.SpinnakerSourcesAsync();
var sourceSettings = new SpinnakerSourceSettings(sources[0].Name, new VisioForge.Core.Types.Rect(0, 0, 1280, 720), new VideoFrameRate(10)); 

var source = new SpinnakerSourceBlock(sourceSettings);

var videoRenderer = new VideoRendererBlock(pipeline, VideoView1);
pipeline.Connect(source.Output, videoRenderer.Input);

await pipeline.StartAsync();
```

#### Requisitos

- SDK Spinnaker instalado.

#### Plataformas

Windows (x64). Windows on Arm y las aplicaciones de 32 bits (x86) no son compatibles: en Windows, Teledyne Spinnaker SDK solo es compatible con x64.

### Bloque Fuente Allied Vision

El Bloque Fuente Allied Vision permite integración con cámaras Allied Vision usando el SDK Vimba. Permite capturar streams de video desde estas cámaras industriales.

#### Información del bloque

Nombre: AlliedVisionSourceBlock.

| Dirección del pin | Tipo de medio         | Conteo de pines |
|-------------------|:----------------------:|:---------------:|
| Salida de video   | Video sin comprimir   | 1               |

#### El pipeline de muestra

```mermaid
graph LR;
    AlliedVisionSourceBlock-->VideoRendererBlock;
```

#### Código de muestra

```csharp
var pipeline = new MediaBlocksPipeline();

// Enumerar cámaras Allied Vision
var alliedVisionCameras = await DeviceEnumerator.Shared.AlliedVisionSourcesAsync();
if (alliedVisionCameras.Count == 0)
{
    Console.WriteLine("No se encontraron cámaras Allied Vision.");
    return;
}

var cameraInfo = alliedVisionCameras[0]; // Seleccionar primera cámara

// Crear ajustes de fuente Allied Vision
// Ancho, alto, x, y son opcionales y dependen de si quiere establecer una ROI específica
// Si null, podría usar resolución predeterminada/completa del sensor. Camera.ReadInfo() debería llamarse.
cameraInfo.ReadInfo(); // Asegurar que información de cámara como Width/Height esté leída

var alliedVisionSettings = new AlliedVisionSourceSettings(
    cameraInfo,
    width: cameraInfo.Width, // O un ancho ROI específico
    height: cameraInfo.Height // O una altura ROI específica
);

// Configurar ajustes adicionales opcionalmente
alliedVisionSettings.ExposureAuto = VmbSrcExposureAutoModes.Continuous;
alliedVisionSettings.Gain = 10; // Valor de ganancia de ejemplo

var alliedVisionSource = new AlliedVisionSourceBlock(alliedVisionSettings);

// Crear renderizador de video
var videoRenderer = new VideoRendererBlock(pipeline, VideoView1); // Asumiendo VideoView1 es su control de visualización

// Conectar bloques
pipeline.Connect(alliedVisionSource.Output, videoRenderer.Input);

// Iniciar pipeline
await pipeline.StartAsync();
```

#### Requisitos

- El SDK Vimba de Allied Vision debe estar instalado.

#### Aplicaciones de muestra

- Consulte las muestras que demuestran integración con cámaras industriales si están disponibles.

#### Plataformas

Windows (x64). Windows on Arm y las aplicaciones de 32 bits (x86) no son compatibles: en Windows, Allied Vision Vimba X SDK solo es compatible con x64. En Linux y macOS el SDK puede cargar un Vimba X instalado, pero esto no está probado y no se distribuye ningún plugin `vmbsrc` allí; use el [Bloque Fuente GenICam](#bloque-fuente-genicam).

### Bloque Fuente Intel RealSense

El Bloque Fuente Intel RealSense captura los flujos de color, profundidad e infrarrojo de una cámara de profundidad Intel RealSense (serie D400, como la D435) a través de librealsense. Cada flujo habilitado tiene su propio pin de salida. La profundidad se entrega como una imagen RGB coloreada, lista para mostrar o codificar, o como valores de 16 bits sin procesar (`GRAY16_LE`); `AlignDepthToColor` proyecta la profundidad sobre la imagen en color, de modo que el mismo píxel muestra el mismo punto en ambas. `GetDistance(x, y)` devuelve la distancia en metros en un píxel del último fotograma de profundidad.

#### Información del bloque

Nombre: RealSenseSourceBlock.

| Dirección del pin | Tipo de medio | Conteo de pines |
|-------------------|:-------------:|:---------------:|
| Salida de video (color) | Video sin comprimir, RGB | 0 o 1 |
| Salida de video (profundidad) | Video sin comprimir, RGB o GRAY16_LE | 0 o 1 |
| Salida de video (infrarrojo) | Video sin comprimir, GRAY8 | 0 o 1 |

#### El pipeline de muestra

```mermaid
graph LR;
    RealSenseSourceBlock-- color -->VideoRendererBlock1;
    RealSenseSourceBlock-- profundidad -->VideoRendererBlock2;
```

#### Código de muestra

```csharp
var pipeline = new MediaBlocksPipeline();

// Buscar las cámaras conectadas y los modos que informan.
var cameras = await RealSenseSourceBlock.EnumerateDevicesAsync();
var camera = cameras[0];

// Abrir color, profundidad y el sensor infrarrojo izquierdo a 640x480, 30 fps.
var settings = new RealSenseSourceSettings(camera.SerialNumber)
{
    Color = camera.FindProfile(RealSenseStreamType.Color, 640, 480, 30),
    Depth = camera.FindProfile(RealSenseStreamType.Depth, 640, 480, 30),
    Infrared = camera.FindProfile(RealSenseStreamType.Infrared, 640, 480, 30, 1),
    AlignDepthToColor = true,
    DepthMode = RealSenseDepthMode.Colorized,
};

var realSense = new RealSenseSourceBlock(settings);

// Mostrar el color y la profundidad coloreada.
pipeline.Connect(realSense.ColorOutput, new VideoRendererBlock(pipeline, VideoView1) { IsSync = false }.Input);
pipeline.Connect(realSense.DepthOutput, new VideoRendererBlock(pipeline, VideoView2) { IsSync = false }.Input);

await pipeline.StartAsync();

// Más tarde, mientras llegan fotogramas (un temporizador, un evento): la distancia en metros en el centro del fotograma de profundidad alineado.
// Devuelve 0 hasta que llega el primer fotograma de profundidad.
float meters = realSense.GetDistance(320, 240);
```

Los modos de los flujos provienen de la cámara: `RealSenseDeviceInfo.Profiles` enumera todos los modos de color, profundidad e infrarrojo que informa, y `FindProfile` devuelve null para un modo que no admite. Con `DepthMode = RealSenseDepthMode.Raw`, multiplique un valor de profundidad por `DepthScale` para obtener metros. Una salida que no está conectada se descarta.

#### Requisitos

- Windows: el paquete NuGet `VisioForge.CrossPlatform.RealSense.Windows.x64` para una aplicación x64, o `VisioForge.CrossPlatform.RealSense.Windows.arm64` para una ARM64 nativa (librealsense 2.59.2). No se necesita ningún controlador de RealSense: Windows 10 y 11 abren la cámara con el controlador de video USB integrado.
- Linux: librealsense 2.58 o una versión 2.x posterior, instalado desde el repositorio apt de RealSense. El bloque carga `librealsense2.so`, que proporciona el paquete `librealsense2-dev`; los paquetes también instalan las reglas udev que dan a un usuario acceso a la cámara. Los parches del kernel `librealsense2-dkms` no son necesarios.

```bash
sudo mkdir -p /etc/apt/keyrings
curl -sSf https://librealsense.realsenseai.com/Debian/librealsenseai.asc | gpg --dearmor | sudo tee /etc/apt/keyrings/librealsenseai.gpg > /dev/null
echo "deb [signed-by=/etc/apt/keyrings/librealsenseai.gpg] https://librealsense.realsenseai.com/Debian/apt-repo $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/librealsense.list
sudo apt-get update
sudo apt-get install librealsense2-dev
```

#### Plataformas

Windows (x64), Linux (x64).

Guía paso a paso: [Cámara de profundidad Intel RealSense en C# .NET](../Guides/realsense-depth-camera-csharp.md) — listar cámaras, vista previa de color y profundidad, distancia en un píxel, grabación de la profundidad en MP4.

### Bloque Fuente Blackmagic Decklink

Para información sobre fuentes Decklink, vea [Decklink](../Decklink/index.md).

## Bloques Fuente de Archivo

### Bloque Fuente Universal

Una fuente universal que lee un archivo de medios o un stream de red, lo demultiplexa y decodifica cada pista que renderiza en una salida propia, proporcionando datos sin comprimir a los bloques conectados.

El bloque soporta MP4, WebM, AVI, TS, MKV, MP3, AAC, M4A y muchos otros formatos, desde archivos locales y desde fuentes HTTP(S), HLS, DASH, RTSP, RTMP, SRT, UDP, NDI y WebDAV. Si el redist FFMPEG está disponible, todos los decodificadores de FFMPEG también serán soportados.

#### Ajustes

El `UniversalSourceBlock` está configurado a través de `UniversalSourceSettings`. Cree los ajustes con el método factory estático `await UniversalSourceSettings.CreateAsync(...)`, que también lee la información del medio, y luego cree el bloque: `new UniversalSourceBlock(settings)`.

- **URI/Nombre de archivo**:
  - `UniversalSourceSettings.CreateAsync(string filename, bool renderVideo = true, bool renderAudio = true, bool renderSubtitle = false)`: Crea ajustes desde una ruta de archivo local o una URI (`scheme://` o `data:`). Una URL dada como cadena omite la información del medio; una dirección que `System.Uri` no puede analizar (`srt://:8888` escucha en el puerto 8888) y una ruta WebDAV (`\\server@SSL\...`) también funcionan.
  - `UniversalSourceSettings.CreateAsync(System.Uri uri, bool renderVideo = true, bool renderAudio = true, bool renderSubtitle = false)`: Crea ajustes desde un `System.Uri` (un URI de archivo o un URI de red). Para iOS, se usa un `Foundation.NSUrl`.
  - Los booleanos `renderVideo`, `renderAudio`, `renderSubtitle` controlan qué streams se procesan. El método `CreateAsync` puede actualizarlos según los streams reales del archivo/stream si `ignoreMediaInfoReader` es `false` (predeterminado); con `ignoreMediaInfoReader: true` el bloque reproduce los primeros streams de video, audio y subtítulos que piden los indicadores.
- `StartPosition` (`TimeSpan?`): Establece la posición inicial para reproducción.
- `StopPosition` (`TimeSpan?`): Establece la posición de parada para reproducción.
- `VideoCustomFrameRate` (`VideoFrameRate?`): Si se establece, los frames de video serán descartados o duplicados para coincidir con esta tasa de frames personalizada.
- `DisableHWDecoders` (bool, predeterminado `false`; `CreateAsync` establece `true` en Android): Decodificar el vídeo solo por software. En caso contrario, se usa primero un decodificador por hardware (Direct3D 11/12, NVIDIA, Intel Quick Sync, VideoToolbox, VA-API, Android MediaCodec) cuando el contenedor indica un perfil que admite, o la información de medios leída para el origen lo indica para VP9 en MKV y WebM (sin información de medios, el VP9 allí sigue por software): H.264 Baseline/Main/High y HEVC Main/Main 10 en MP4, MOV, MKV y flujos RTSP, AV1 Main, VP9 perfiles 0 y 2; VP8 no tiene perfil y también va primero al hardware; el AV1 sin perfil indicado (IVF, MPEG-TS) también va primero al hardware. En Android, establezca `false` para usar MediaCodec.
- Vídeo transparente: los archivos WebM VP8 y VP9 con canal alfa lo conservan, de modo que un clip transparente se puede mezclar sobre otro vídeo con `VideoMixerBlock`. Estos archivos se decodifican siempre por software. En Android y tvOS el canal alfa se descarta y el clip se ve opaco; en Linux se necesita el complemento `codecalpha` de gst-plugins-bad del sistema.
- `MPEGTSProgramNumber` (int): Para streams MPEG-TS, especifica el número de programa a seleccionar (predeterminado -1, significando automático o primer programa).
- `EnableSCTE35` (bool): hace que el bloque genere `OnSpliceEvent` por cada sección de empalme SCTE-35 de un stream MPEG-TS.
- `AudioPassthrough` (bool): en Android, envía las pistas AC-3, E-AC-3 y DTS al receptor HDMI sin decodificar cuando el dispositivo informa del formato.
- `PreferredAudioStreamIndex` (`int?`), `PreferredAudioLanguage` (string): la pista de audio que reproduce un stream HLS o DASH con varias pistas, como se describe en [Elegir la pista de audio de un flujo HLS o DASH](#elegir-la-pista-de-audio-de-un-flujo-hls-o-dash).
- `SSLStrict` (bool, predeterminado `false`): con `true`, una fuente de archivo `https` debe presentar un certificado en el que el sistema confíe para su nombre de host (los flujos HLS y DASH siempre lo comprueban). Por defecto se acepta cualquier certificado, así que una fuente `https` se reproduce sin comprobar el certificado salvo que lo establezca en `true` o defina `TrustedCertificateSHA256`. `ReadInfoAsync()` y `CreateAsync(System.Uri ...)` leen la información del medio con la misma comprobación: pase `sslStrict: true` a la sobrecarga de `CreateAsync` que lo acepta.
- `TrustedCertificateSHA256` (string, predeterminado `null`): la huella SHA-256 (64 dígitos hexadecimales; se ignoran mayúsculas, `:` y espacios) del único certificado que una fuente de archivo `https` acepta además de aquellos en los que confía el sistema, como el certificado autofirmado de un NAS en el que el usuario decidió confiar. Si se establece, el certificado siempre se comprueba (`SSLStrict` se ignora), y un servidor que presente cualquier otro certificado falla antes de enviar una solicitud, de modo que una contraseña en la dirección nunca le llega. `CreateAsync` lee la información del medio con la misma huella: pase `trustedCertificateSHA256` a su sobrecarga. Requiere GStreamer 1.24+ con libsoup 3; con uno anterior solo se aceptan los certificados en los que confía el sistema.
- `UseAdvancedEngine` (bool): solo lo lee `UniversalSourceBlockMini`; `UniversalSourceBlock` lo ignora.
- `ReadInfoAsync()`: Lee asincrónicamente información de archivo de medios (`MediaFileInfo`). Esto se llama internamente por `CreateAsync` a menos que `ignoreMediaInfoReader` sea true.
- `GetInfo()`: Obtiene la `MediaFileInfo` en caché.

```csharp
var settings = await UniversalSourceSettings.CreateAsync("srt://:8888");
var source = new UniversalSourceBlock(settings);
```

Un emisor NDI se reproduce desde un URI `ndi://`: `ndi://<host>:<port>/` se conecta a la dirección del emisor (el puerto es obligatorio) y `ndi:///<MACHINE (Source)>` busca el emisor por su nombre NDI completo, codificado como URL. Si el URI incluye ambos, se usa el nombre.

```csharp
var settings = await UniversalSourceSettings.CreateAsync(new Uri("ndi://192.168.1.45:5961/"));
var source = new UniversalSourceBlock(settings);
```

#### Elegir la pista de audio de un flujo HLS o DASH

Un flujo HLS o DASH con varias pistas de audio (idiomas) reproduce su pista predeterminada en `AudioOutputs[0]`, y solo se descarga esa pista. Para reproducir otra, establezca `PreferredAudioStreamIndex` (su índice en `GetInfo().AudioStreams`) o `PreferredAudioLanguage` (un código ISO 639-1 o 639-2) antes de crear el bloque; si se establecen ambas, gana el índice. La pista elegida se reproduce en `AudioOutputs[0]` y las demás salidas de audio terminan sin datos. Una pista que el flujo no tiene reproduce la pista predeterminada y registra una advertencia. Un idioma con región (`pt-BR`) prefiere la pista etiquetada así y, si no la hay, cualquier pista en ese idioma. El índice cuenta las pistas de `GetInfo().AudioStreams`; cuando el demultiplexor del flujo enumera otro número de pistas de audio, el índice no se usa y se reproduce la pista predeterminada. La elección requiere los demultiplexores adaptivedemux2 de GStreamer (hlsdemux2, dashdemux2, GStreamer 1.22 o posterior); con los anteriores se reproduce la pista predeterminada. Los archivos ignoran ambas propiedades: cada pista de audio de un archivo tiene su propia salida, y `AudioOutputs[n]` reproduce `AudioStreams[n]`.

```csharp
var settings = await UniversalSourceSettings.CreateAsync(new Uri("https://example.com/movie/master.m3u8"));

// Listar las pistas de audio
var audio = settings.GetInfo().AudioStreams;
for (var i = 0; i < audio.Count; i++)
{
    Console.WriteLine($"{i}: {audio[i].Codec}, {audio[i].Channels} channels");
}

settings.PreferredAudioStreamIndex = 1;         // la segunda pista
// settings.PreferredAudioLanguage = "fr";      // o por idioma

var source = new UniversalSourceBlock(settings);
pipeline.Connect(source.AudioOutputs[0], new AudioRendererBlock().Input);
```

#### Información del bloque

Nombre: UniversalSourceBlock.

| Dirección del pin | Tipo de medio | Conteo de pines |
| --- | :---: | :---: |
| Salida video | Video sin comprimir | 0…N |
| Salida audio | Audio sin comprimir | 0…N |
| Salida subtítulo | Subtítulo | 0…N |
| Salida metadatos | Metadatos | 0…N |

`VideoOutput`, `AudioOutput` y `SubtitleOutput` son la primera salida de cada tipo; `VideoOutputs`, `AudioOutputs` y `SubtitleOutputs` enumeran una salida por pista.

#### Cambios en esta versión

`UniversalSourceBlock` es ahora el bloque que era `UniversalSourceBlockV2`, con los `UniversalSourceSettings` que siempre aceptó. Lo que cambia para el código escrito para el anterior `UniversalSourceBlock`:

- `GetElement()` devuelve el elemento de origen (por ejemplo `filesrc` o `souphttpsrc`), no un decodebin.
- `Output` de una fuente solo de audio es la salida de audio.
- Cada pista tiene su propia salida (`VideoOutputs`, `AudioOutputs`, `SubtitleOutputs`); `VideoOutput` y `AudioOutput` son las primeras.
- Unos ajustes `null` lanzan `ArgumentNullException`.
- `UseAdvancedEngine` se ignora, y ya no se usa el motor clásico que los ajustes elegían para las fuentes MPEG-TS y en Android.

`UniversalSourceBlockV2`, `UniversalSourceSettingsV2` y `MediaBlockType.UniversalSourceBlockV2` se mantienen como alias obsoletos y se eliminarán en marzo de 2027. `UniversalSourceSettingsV2` conserva sus propios valores predeterminados: `SSLStrict` es `true` y, en Android, `DisableHWDecoders` es `true`.

#### El pipeline de muestra

```mermaid
graph LR;
    UniversalSourceBlock-->VideoRendererBlock;
    UniversalSourceBlock-->AudioRendererBlock;
```

#### Código de muestra

```csharp
var pipeline = new MediaBlocksPipeline();

var sourceSettings = await UniversalSourceSettings.CreateAsync("test.mp4");
var fileSource = new UniversalSourceBlock(sourceSettings);

var videoRenderer = new VideoRendererBlock(pipeline, VideoView1);
pipeline.Connect(fileSource.VideoOutput, videoRenderer.Input);

var audioRenderer = new AudioRendererBlock();
pipeline.Connect(fileSource.AudioOutput, audioRenderer.Input);            

await pipeline.StartAsync();
```

#### Aplicaciones de muestra

- [Demo de Reproductor Simple (WPF)](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Blocks%20SDK/WPF/CSharp/Simple%20Player%20Demo%20WPF)

#### Plataformas

Windows, macOS, Linux, iOS, Android.


### Bloque Fuente de Lista de Reproducción

`PlaylistSourceBlock` reproduce una lista de archivos como un único flujo continuo de video y audio. El primer fotograma de un archivo sigue al último del anterior, sin fotogramas negros ni repetidos entre ellos y sin cortes en el audio. La salida se puede mostrar, grabar o transmitir como la de un solo archivo.

#### Información del bloque

Nombre: PlaylistSourceBlock.

| Dirección del pin | Tipo de medio | Conteo de pines |
| --- | :---: | :---: |
| Salida de video | Video sin comprimir | 1 |
| Salida de audio | Audio sin comprimir | 1 |

#### Configuración

`PlaylistSourceSettings`:

- `Items`: la lista de objetos `PlaylistItem`, en orden de reproducción. Después del inicio, modifique la lista a través del bloque.
- `Loop` (bool, `false` por defecto): empieza de nuevo tras el último elemento. Para repetir la lista, use esta propiedad y no `Loop` del pipeline.
- `VideoStream`, `AudioStream` (bool, `true` por defecto): con `false`, el bloque no tiene esa salida.
- `VideoInfo`, `AudioInfo` (`null` por defecto): el formato de salida. Si no se indica, es el del primer elemento que tiene ese flujo. En una lista larga en la que ningún elemento tiene audio, se examinan todos los archivos antes del inicio: defina `AudioInfo`, o ponga `AudioStream` en `false`, para empezar antes.
- `PrerollTime` (5 segundos por defecto): cuánto antes del final de un elemento se abre el siguiente. Auméntelo para archivos en un servidor lento.

`PlaylistItem` tiene `FileNameOrUrl`, o `Source` con un `UniversalSourceSettings` completo, y las posiciones opcionales `Start` y `Stop`, exactas al fotograma. `Id` y `Name` son para su aplicación.

#### El pipeline de muestra

```mermaid
graph LR;
    PlaylistSourceBlock-->VideoRendererBlock;
    PlaylistSourceBlock-->AudioRendererBlock;
```

#### Código de muestra

```csharp
var pipeline = new MediaBlocksPipeline();

// El primer elemento define el formato de salida.
var settings = new PlaylistSourceSettings
{
    Items =
    {
        new PlaylistItem("intro.mp4"),
        new PlaylistItem("interview.mov", start: TimeSpan.FromSeconds(10), stop: TimeSpan.FromSeconds(70)),
        new PlaylistItem("https://example.com/outro.mp4"),
    },
    Loop = false,
};

var playlist = new PlaylistSourceBlock(settings);
playlist.OnItemStarted += (s, e) => Console.WriteLine($"Playing {e.Index}: {e.Item.FileNameOrUrl}");
playlist.OnItemError += (s, e) => Console.WriteLine($"Skipped {e.Item.FileNameOrUrl}: {e.Message}");

var videoRenderer = new VideoRendererBlock(pipeline, VideoView1);
pipeline.Connect(playlist.VideoOutput, videoRenderer.Input);

var audioRenderer = new AudioRendererBlock();
pipeline.Connect(playlist.AudioOutput, audioRenderer.Input);

await pipeline.StartAsync();
```

Contrólelo durante la reproducción:

```csharp
await playlist.NextAsync();
await playlist.GoToAsync(0);
await playlist.SeekAsync(TimeSpan.FromSeconds(30)); // posición en el archivo del elemento actual

playlist.Insert(1, new PlaylistItem("breaking-news.mp4"));
playlist.RemoveAt(2);
playlist.Loop = true;
```

`NextAsync`, `PreviousAsync`, `GoToAsync` y `SeekAsync` devuelven `true` cuando el nuevo elemento o la nueva posición están listos. Hasta entonces sigue el elemento actual, y también lo que el renderizador ya tiene en su búfer, así que el cambio se ve hasta alrededor de un segundo después. `CurrentItem`, `CurrentIndex`, `ItemPosition` e `ItemDuration` indican qué se está reproduciendo.

#### Archivos de formatos distintos

Todos los elementos se convierten a un mismo tamaño, velocidad de fotogramas y formato de audio. Una imagen de otra proporción recibe barras negras. Un elemento sin video se reproduce en negro y uno sin audio, en silencio. Si el audio y el video de un elemento difieren en más de 100 ms, el elemento dura hasta el final del más largo.

Para elegir usted el formato, indíquelo antes del inicio:

```csharp
settings.VideoInfo = new VideoFrameInfoX(1920, 1080, VideoFormatX.NV12, new VideoFrameRate(30));
settings.AudioInfo = new AudioInfoX(AudioFormatX.S16LE, 48000, 2);
```

Indique ambos para un `Start()` síncrono, que no puede abrir un archivo para conocer el formato. `StartAsync()` no los necesita.

!!! warning "Listas sin audio"

    Si ningún elemento tiene audio y `AudioInfo` no está definido, la salida de audio termina de inmediato y el pipeline registra una advertencia. La reproducción funciona, pero un archivo MP4 grabado con esa salida conectada tiene una pista de audio vacía y muchas herramientas no pueden abrirlo. Defina `AudioInfo` para grabar una pista en silencio, o ponga `AudioStream` en `false`. Lo mismo se aplica a `VideoInfo` y `VideoStream`.

#### Archivos que no se pueden reproducir

Un elemento que no se puede abrir, o que se interrumpe, genera `OnItemError` y se omite. Si no se puede abrir ninguno, `StartAsync()` devuelve `false` y el pipeline genera `OnError`. `OnPlaylistCompleted` se genera al final de la lista.

#### Límites

- No se admiten fuentes en vivo.
- No se admite `PauseOnStop` del pipeline: el inicio falla con un error. Para reproducir la lista otra vez, inicie de nuevo el pipeline.
- `Start`, `Stop` y `SeekAsync` necesitan una fuente que permita la búsqueda. Un enlace a un servidor sin rangos de bytes, o a un archivo MKV o WebM sin índice (por ejemplo, una grabación en directo o del navegador), puede reproducirse solo como archivo completo; con un rango al que no se puede saltar, se notifica y se omite.
- Cerca de un corte hay dos elementos abiertos, por lo que el dispositivo debe decodificar dos archivos a la vez. En un teléfono con un solo decodificador por hardware, el siguiente archivo puede decodificarse por software u omitirse.
- HDR no se convierte a SDR: no mezcle ambos en una lista.
- Los fotogramas pasan por la memoria del sistema. Un archivo 4K a 60 fps consume más CPU que con `UniversalSourceBlock`.
- Si el siguiente archivo no está listo a tiempo, la salida hace una pausa. En una grabación no queda ningún hueco.
- En Windows, macOS y tvOS, los archivos MP3 con etiqueta LAME se unen sin silencio. Un MP3 sin esa etiqueta, como los que escribe ffmpeg, se une con unos 40 ms de silencio; use FLAC o WAV para una unión sin silencio.

#### Aplicaciones de muestra

- Playlist Demo (WPF), en la carpeta `Media Blocks SDK/WPF/CSharp/Playlist Demo` de los ejemplos

#### Plataformas

Windows, macOS, Linux, iOS, Android.


### Bloque Fuente de Subtítulo

El Bloque Fuente de Subtítulo carga subtítulos desde un archivo y los emite como un stream de subtítulos, que luego puede sobreponerse en video o renderizarse por separado.

#### Información del bloque

Nombre: `SubtitleSourceBlock`.

| Dirección del pin   | Tipo de medio         | Conteo de pines  |
|---------------------|:----------------------:|:----------------:|
| Salida de subtítulo | Datos de subtítulo    | 1                |

#### Ajustes

El `SubtitleSourceBlock` está configurado usando `SubtitleSourceSettings`. Propiedades clave incluyen:

- `Filename` (string): La ruta al archivo de subtítulos (.srt, .vtt o .sub).

#### El pipeline de muestra

```mermaid
graph LR;
    UniversalSourceBlock --> SubtitleOverlayBlock;
    SubtitleSourceBlock --> SubtitleOverlayBlock;
    SubtitleOverlayBlock --> VideoRendererBlock;
    UniversalSourceBlock --> AudioRendererBlock;
```

#### Código de muestra

```csharp
var pipeline = new MediaBlocksPipeline();

// Crear ajustes de fuente de subtítulo
var subtitleSettings = new SubtitleSourceSettings("path/to/your/subtitles.srt");
var subtitleSource = new SubtitleSourceBlock(subtitleSettings);

// Ejemplo: Sobreponiendo subtítulos en un video desde UniversalSourceBlock
var fileSource = await UniversalSourceSettings.CreateAsync("path/to/your/video.mp4");
var universalSource = new UniversalSourceBlock(fileSource);

var videoRenderer = new VideoRendererBlock(pipeline, VideoView1);
var audioRenderer = new AudioRendererBlock();

// Esto es conceptual sobreposición. La implementación real podría necesitar un bloque de sobreposición de subtítulo específico.
// Para simplicidad, asumamos un bloque downstream puede consumir un stream de subtítulo,
// o conecte a un bloque que renderiza subtítulos en el video.
// Ejemplo con un hipotético SubtitleOverlayBlock:
// var subtitleOverlay = new SubtitleOverlayBlock(); // Asumiendo tal bloque existe
// pipeline.Connect(universalSource.VideoOutput, subtitleOverlay.VideoInput);
// pipeline.Connect(subtitleSource.Output, subtitleOverlay.SubtitleInput);
// pipeline.Connect(subtitleOverlay.Output, videoRenderer.Input);
// pipeline.Connect(universalSource.AudioOutput, audioRenderer.Input);

// Para un reproductor simple sin sobreposición explícita mostrada aquí:
pipeline.Connect(universalSource.VideoOutput, videoRenderer.Input);
pipeline.Connect(universalSource.AudioOutput, audioRenderer.Input);
// Cómo se usan los subtítulos desde subtitleSource.Output dependería del diseño del resto del pipeline.
// Este bloque principalmente proporciona el stream de subtítulos.

Console.WriteLine("Fuente de subtítulos creada. Conecte su salida a un bloque compatible como sobreposición de subtítulos o renderizador.");

await pipeline.StartAsync();
```

#### Plataformas

Windows, macOS, Linux, iOS, Android.

### Bloque Fuente de Stream

El Bloque Fuente de Stream permite leer datos de medios desde un `System.IO.Stream`. Esto es útil para reproducir medios desde memoria, recursos embebidos o proveedores de stream personalizados sin necesidad de un archivo temporal. El formato de los datos dentro del stream debe ser parsable por el framework de medios subyacente (GStreamer).

#### Información del bloque

Nombre: `StreamSourceBlock`.
(La información de pin es dinámica, similar a `UniversalSourceBlock`, basada en contenido del stream. Típicamente tendría una salida que conecta a un demuxer/decodificador como `DecodeBinBlock`, o proporcionar pines de audio/video decodificados si incluye demuxing/decoding.)

| Dirección del pin | Tipo de medio | Conteo de pines |
| --- | :---: | :---: |
| Salida de datos | Varios (stream raw) | 1 |
| Salida de video | Depende del stream | 0 o 1 |
| Salida de audio | Depende del stream | 0 o 1+ |

#### Ajustes

El `StreamSourceBlock` se instancia típicamente directamente con un `System.IO.Stream`. La clase `StreamSourceSettings` sirve como contenedor para proporcionar este stream.

- `Stream` (`System.IO.Stream`): El stream de entrada conteniendo los datos de medios. El stream debe ser legible y, si se requiere búsqueda por el pipeline, buscable.
- `MediaStartOffset` (`long`, por defecto `0`): el byte del stream en el que empiezan los medios, para medios incrustados después de una cabecera. Páselo a `new StreamSourceBlock(stream, offset)` o `new StreamSourceBlockWithDecoder(stream, offset)`, o asigne `StreamSourceSettings.MediaStartOffset`. Con `0` los medios se leen desde el primer byte del stream, sea cual sea su posición actual.

#### El pipeline de muestra

Si `StreamSourceBlock` emite datos raw que necesitan decodificación:

```mermaid
graph LR;
    StreamSourceBlock -- Datos de Stream --> DecodeBinBlock;
    DecodeBinBlock -- Salida de Video --> VideoRendererBlock;
    DecodeBinBlock -- Salida de Audio --> AudioRendererBlock;
```

Si `StreamSourceBlock` maneja decodificación internamente (menos común para una fuente de stream genérica):

```mermaid
graph LR;
    StreamSourceBlock -- Salida de Video --> VideoRendererBlock;
    StreamSourceBlock -- Salida de Audio --> AudioRendererBlock;
```

#### Código de muestra

```csharp
var pipeline = new MediaBlocksPipeline();

// Ejemplo: Cargar un archivo de video en un MemoryStream
byte[] fileBytes = File.ReadAllBytes("path/to/your/video.mp4");
var memoryStream = new MemoryStream(fileBytes);

// StreamSourceSettings es un contenedor para el stream.
var streamSettings = new StreamSourceSettings(memoryStream);
// El método CreateBlock de StreamSourceSettings devolvería típicamente new StreamSourceBlock(streamSettings.Stream)
var streamSource = streamSettings.CreateBlock() as StreamSourceBlock; 
// O, más directamente: var streamSource = new StreamSourceBlock(memoryStream);

// Crear renderizadores de video y audio
var videoRenderer = new VideoRendererBlock(pipeline, VideoView1); // Asumiendo VideoView1
var audioRenderer = new AudioRendererBlock();

// Conectar salidas. Comúnmente, un StreamSourceBlock proporciona datos raw a un DecodeBinBlock.
var decodeBin = new DecodeBinBlock();
pipeline.Connect(streamSource.Output, decodeBin.Input); // Asumiendo un pin 'Output' único en StreamSourceBlock
pipeline.Connect(decodeBin.VideoOutput, videoRenderer.Input);
pipeline.Connect(decodeBin.AudioOutput, audioRenderer.Input);

await pipeline.StartAsync();

// Importante: Asegurar que el stream permanezca abierto y válido por la duración de la reproducción.
// Desechar el stream cuando el pipeline esté detenido o desechado.
// Considerar esto en relación con pipeline.DisposeAsync() o limpieza similar.
// memoryStream.Dispose(); // Típicamente después de pipeline.StopAsync() y pipeline.DisposeAsync()
```

#### Comentarios

El `StreamSourceBlock` mismo intentará leer desde el stream proporcionado. El éxito de la reproducción depende del formato de los datos en el stream y la disponibilidad de demuxers y decodificadores apropiados en las partes subsiguientes del pipeline (a menudo manejados vía `DecodeBinBlock`).

#### Plataformas

Windows, macOS, Linux, iOS, Android.

### Stream Source Block With Decoder

El `StreamSourceBlockWithDecoder` combina la lectura de stream y la decodificación automática en un único bloque. Acepta un `System.IO.Stream` o una ruta de archivo, y demultiplexa y decodifica el contenido automáticamente — sin necesidad de un `DecodeBinBlock` adicional.

#### Información del bloque

Nombre: StreamSourceBlockWithDecoder.

| Dirección del pin | Tipo de medio | Conteo de pines |
| --- | :---: | :---: |
| Salida de video | Video sin comprimir | 0 o 1 |
| Salida de audio | Audio sin comprimir | 0 o 1 |

#### Constructores

```csharp
// Desde un stream de .NET
StreamSourceBlockWithDecoder(Stream stream)

// Desde una ruta de archivo
StreamSourceBlockWithDecoder(string filename)
```

El bloque conecta internamente un `StreamSourceBlock` a un `DecodeBinBlock`. Los pines `VideoOutput` y `AudioOutput` son `null` si la fuente no contiene el tipo de medio correspondiente.

#### El pipeline de muestra

```mermaid
graph LR;
    StreamSourceBlockWithDecoder -- Video --> VideoRendererBlock;
    StreamSourceBlockWithDecoder -- Audio --> AudioRendererBlock;
```

#### Código de muestra

```csharp
var pipeline = new MediaBlocksPipeline();

// Desde una ruta de archivo
var source = new StreamSourceBlockWithDecoder("C:/media/video.mp4");

// O desde un stream:
// var stream = File.OpenRead("C:/media/video.mp4");
// var source = new StreamSourceBlockWithDecoder(stream);

var videoRenderer = new VideoRendererBlock(pipeline, VideoView1);
pipeline.Connect(source.VideoOutput, videoRenderer.Input);

var audioRenderer = new AudioRendererBlock();
pipeline.Connect(source.AudioOutput, audioRenderer.Input);

await pipeline.StartAsync();
```

El bloque decodifica con el elemento `decodebin3` de GStreamer. Establezca `UseLegacyDecodeBin = true` antes de iniciar el pipeline para usar el `decodebin` heredado. `MediaPlayerCoreX` acepta el mismo ajuste mediante `StreamSourceSettings.UseLegacyDecodeBin`. Con `decodebin3`, el reproductor puede cambiar de pista de audio y de video durante la reproducción (`Audio_Stream_Select`, `Video_Stream_Select`). Con el `decodebin` heredado, estos métodos devuelven `false`.

#### Plataformas

Windows, macOS, Linux, iOS, Android.

### Image Sequence Source Block

El `ImageSequenceSourceBlock` genera un flujo de video a partir de una secuencia de imágenes estáticas almacenadas en una carpeta. Admite tasa de fotogramas configurable y modo en vivo.

#### Información del bloque

Nombre: ImageSequenceSourceBlock.

| Dirección del pin | Tipo de medio | Conteo de pines |
| --- | :---: | :---: |
| Salida de video | Video sin comprimir | 1 |

#### Configuración

El bloque acepta una instancia de `ImageSequenceSourceSettings`:

Constructor: `ImageSequenceSourceSettings(string folderPath, string filePattern = null)`

| Propiedad | Tipo | Predeterminado | Descripción |
| --- | --- | :---: | --- |
| `FolderPath` | `string` | requerido | Carpeta que contiene los archivos de imagen |
| `FilePattern` | `string` | auto-detectado | Patrón de nombre de archivo (p. ej., `image_%05d.jpg`); auto-detectado si es `null` |
| `StartIndex` | `int` | auto-detectado | Índice inicial de la secuencia de imágenes; auto-detectado de los archivos que indica un `FilePattern` con un solo marcador numérico en el nombre de archivo; en otro caso, del nombre del primer archivo de la carpeta |
| `FrameRate` | `VideoFrameRate` | `FPS_25` | Tasa de fotogramas de salida |
| `IsLive` | `bool` | `false` | Tratar la fuente como en vivo. Un fotograma decodificado demasiado tarde puede descartarse, algo probable con imágenes grandes a una frecuencia alta |
| `NumBuffers` | `int` | `-1` | Máximo de fotogramas a emitir (−1 = ilimitado) |

Formatos de imagen admitidos: `.jpg`, `.jpeg`, `.png`, `.bmp`, `.gif`, `.tiff`, `.tif`.

El formato se detecta a partir del contenido de la primera imagen, o de su extensión cuando el contenido no se reconoce. Toda la secuencia se decodifica con ese formato, por lo que todas las imágenes deben compartirlo. El evento `OnError` del pipeline se dispara cuando no se puede determinar ningún formato admitido, cuando no se puede decodificar ninguna imagen de la secuencia, cuando se decodifican menos fotogramas que imágenes leídas porque una imagen está truncada, tiene otro formato o es de un tipo que el decodificador no admite, o cuando `FolderPath`, cambiado después de la construcción, es `null` o, sin `FilePattern`, no contiene ninguna imagen. El evento por fotogramas perdidos se dispara al final de la secuencia y no los recupera. Un PNG truncado, un JPEG cortado antes de sus datos de imagen, un JPEG CMYK o un archivo de otro formato se omite: las imágenes que le siguen se siguen reproduciendo, cada una un fotograma antes, por lo que la secuencia termina un fotograma antes por cada imagen omitida. Un PNG dañado dentro de datos completos, o un JPEG dañado en su encabezado de fotograma o con un muestreo que el decodificador no acepta, todavía puede detener la secuencia en esa imagen, con un "Internal data stream error". Un archivo vacío se omite sin error, y un JPEG o GIF cortado dentro de sus datos de imagen aún puede dar un fotograma, lo que tampoco genera ningún error.

Una secuencia termina en el primer número sin archivo. Un `FilePattern` puede indicar archivos con cualquier extensión; sin marcador `%`, indica un solo archivo, que se reproduce una vez. Pase el patrón al constructor si la carpeta no contiene ninguna imagen con una extensión compatible. Cuando `StartIndex` no está establecido, un `FilePattern` con un solo marcador `%d`, `%i` o `%u` en el nombre de archivo comienza en el número más bajo que tiene un archivo, o en 0 si no indica ningún archivo; con cualquier otro patrón, el número se toma de la primera imagen de la carpeta. En un `FilePattern`, escriba un signo de porcentaje literal como `%%`. La detección a partir del contenido admite los marcadores `%d`, `%i` y `%u`, con ancho y relleno de ceros opcionales; con cualquier otro marcador, el formato se toma de la extensión.

#### El pipeline de muestra

```mermaid
graph LR;
    ImageSequenceSourceBlock-->VideoRendererBlock;
```

#### Código de muestra

```csharp
var pipeline = new MediaBlocksPipeline();

var settings = new ImageSequenceSourceSettings("C:/images/sequence/")
{
    FrameRate = VideoFrameRate.FPS_25
};

var imageSource = new ImageSequenceSourceBlock(settings);

var videoRenderer = new VideoRendererBlock(pipeline, VideoView1);
pipeline.Connect(imageSource.Output, videoRenderer.Input);

await pipeline.StartAsync();
```

#### Bucle y búsqueda

`MediaBlocksPipeline.Loop` reproduce la secuencia de nuevo. `Position_Set`, `StartPosition` y `StopPosition` saltan a la imagen de esa posición, contada desde la primera imagen de la secuencia a la tasa de fotogramas configurada. `NumBuffers` cuenta las imágenes desde donde empieza la reproducción: el inicio, cada pasada de Loop y cada búsqueda. Una búsqueda más allá de la última imagen, o a un rango vacío, no lee ninguna imagen y no genera error: sin `Loop` termina la reproducción, con `Loop` empieza la siguiente pasada.

Con `Loop` activado, mantenga `StartPosition` (o el inicio de `Position_SetRange`) dentro de la secuencia y en una imagen legible: una pasada que empieza más allá de la última imagen, o en una imagen que no se puede leer, no lee nada. El pipeline entonces termina la reproducción con `OnStop` después de un `OnLoop` y registra una advertencia.

#### Disponibilidad

`ImageSequenceSourceBlock.IsAvailable(settings)` devuelve `true` si el elemento GStreamer de secuencia de imágenes está disponible.

#### Plataformas

Windows, macOS, Linux, iOS, Android.

### Animated GIF Source Block

El `AnimatedGIFSourceBlock` genera un flujo de video a partir de un archivo GIF animado. Reproduce el GIF con sus propios retardos de fotograma, como flujo en vivo, y admite bucle.

#### Información del bloque

Nombre: AnimatedGIFSourceBlock.

| Dirección del pin | Tipo de medio | Conteo de pines |
| --- | :---: | :---: |
| Salida de video | Video sin comprimir | 1 |

#### Configuración

El bloque acepta una instancia de `ImageVideoSourceSettings`:

| Propiedad | Tipo | Predeterminado | Descripción |
| --- | --- | :---: | --- |
| `Filename` | `string` | requerido | Ruta al archivo GIF animado |
| `IsLive` | `bool` | `false` | No se usa: la fuente GIF es siempre en vivo |
| `NumBuffers` | `int` | `-1` | No lo usa este bloque |
| `AnimationInfiniteLoop` | `bool` | `true` | Reproducir la animación en bucle indefinidamente |
| `FrameRate` | `VideoFrameRate` | `FPS_10` | No se usa: el GIF se reproduce con sus propios retardos de fotograma |

#### El pipeline de muestra

```mermaid
graph LR;
    AnimatedGIFSourceBlock-->VideoRendererBlock;
```

#### Código de muestra

```csharp
var pipeline = new MediaBlocksPipeline();

var settings = new ImageVideoSourceSettings("C:/media/animation.gif")
{
    AnimationInfiniteLoop = true
};

var gifSource = new AnimatedGIFSourceBlock(settings);

var videoRenderer = new VideoRendererBlock(pipeline, VideoView1);
pipeline.Connect(gifSource.Output, videoRenderer.Input);

await pipeline.StartAsync();
```

#### Disponibilidad

`AnimatedGIFSourceBlock.IsAvailable()` devuelve `true` si el elemento GStreamer de GIF animado está disponible.

#### Plataformas

Windows, macOS, Linux, iOS, Android.

### Bloque Fuente CDG

El Bloque Fuente CDG está diseñado para reproducir archivos CD+G (Compact Disc + Graphics), comúnmente usados para karaoke. Decodifica tanto el track de audio como el stream de gráficos de baja resolución.

#### Información del bloque

Nombre: CDGSourceBlock.

| Dirección del pin | Tipo de medio         | Conteo de pines |
|-------------------|:----------------------:|:---------------:|
| Salida de audio   | Audio sin comprimir   | 1               |
| Salida de video   | Video sin comprimir   | 1               |

#### El pipeline de muestra

```mermaid
graph LR;
    CDGSourceBlock -- Audio --> AudioRendererBlock;
    CDGSourceBlock -- Video --> VideoRendererBlock;
```

#### Código de muestra

```csharp
var pipeline = new MediaBlocksPipeline();

// Crear ajustes de fuente CDG
var cdgSettings = new CDGSourceSettings(
    "path/to/your/file.cdg",  // Ruta al archivo de gráficos CDG
    "path/to/your/file.mp3"   // Ruta al archivo de audio correspondiente (MP3, WAV, etc.)
);
// Si audioFilename es null o vacío, audio será ignorado.

var cdgSource = new CDGSourceBlock(cdgSettings);

// Crear renderizador de video
var videoRenderer = new VideoRendererBlock(pipeline, VideoView1); // Asumiendo VideoView1 es su control de visualización
pipeline.Connect(cdgSource.VideoOutput, videoRenderer.Input);

// Crear renderizador de audio (si audio va a ser reproducido)
if (!string.IsNullOrEmpty(cdgSettings.AudioFilename) && cdgSource.AudioOutput != null)
{
    var audioRenderer = new AudioRendererBlock();
    pipeline.Connect(cdgSource.AudioOutput, audioRenderer.Input);
}

// Iniciar pipeline
await pipeline.StartAsync();
```

#### Comentarios

Requiere tanto un archivo `.cdg` para gráficos como un archivo de audio separado (ej. MP3, WAV) para la música.

#### Plataformas

Windows, macOS, Linux, iOS, Android.

## Bloques Fuente de Red

### Bloque Fuente VNC

El Bloque Fuente VNC permite capturar video desde un servidor VNC (Virtual Network Computing) o RFB (Remote Framebuffer). Esto es útil para streaming del escritorio de una máquina remota.

#### Información del bloque

Nombre: `VNCSourceBlock`.

| Dirección del pin | Tipo de medio         | Conteo de pines |
|-------------------|:----------------------:|:---------------:|
| Salida de video   | Video sin comprimir   | 1               |

#### Ajustes

El `VNCSourceBlock` está configurado usando `VNCSourceSettings`. Propiedades clave incluyen:

- `Host` (string): El hostname o dirección IP del servidor VNC.
- `Port` (int): El número de puerto del servidor VNC.
- `Password` (string): La contraseña para autenticación de servidor VNC, si requerida.
- `Uri` (string): Alternativamente, un URI RFB completo (ej. "rfb://host:port").
- `Width` (int): Ancho de salida deseado. El bloque puede conectarse a un servidor VNC que proporciona dimensiones específicas.
- `Height` (int): Altura de salida deseada.
- `Shared` (bool): Si compartir el escritorio con otros clientes (predeterminado `true`).
- `ViewOnly` (bool): Si `true`, no se enviará entrada (mouse/teclado) al servidor VNC (predeterminado `false`).
- `Incremental` (bool): Si usar actualizaciones incrementales (predeterminado `true`).
- `UseCopyrect` (bool): Si usar codificación copyrect (predeterminado `false`).

#### El pipeline de muestra

```mermaid
graph LR;
    VNCSourceBlock-->VideoRendererBlock;
```

#### Código de muestra

```csharp
var pipeline = new MediaBlocksPipeline();

// Configurar ajustes de fuente VNC
var vncSettings = new VNCSourceSettings
{
    Host = "your-vnc-server-ip", // o usar Uri
    Port = 5900, // Puerto VNC estándar
    Password = "your-password", // si hay alguna
    // Width = 1920, // Opcional: ancho deseado
    // Height = 1080, // Opcional: altura deseada
};

var vncSource = new VNCSourceBlock(vncSettings);

// Crear renderizador de video
var videoRenderer = new VideoRendererBlock(pipeline, VideoView1); // Asumiendo VideoView1 es su control de visualización

// Conectar bloques
pipeline.Connect(vncSource.Output, videoRenderer.Input);

// Iniciar pipeline
await pipeline.StartAsync();
```

#### Plataformas

Windows, macOS, Linux (Depende de disponibilidad del plugin VNC de GStreamer subyacente).

### Bloque Fuente RTSP

La fuente RTSP soporta conexión a cámaras IP y otros dispositivos que soportan el protocolo RTSP.

Códecs de video soportados: H264, HEVC, MJPEG.
Códecs de audio soportados: AAC, MP3, PCM, G726, G711 y algunos otros si el redist FFMPEG está instalado.

#### Información del bloque

Nombre: RTSPSourceBlock.

| Dirección del pin | Tipo de medio | Conteo de pines |
| --- | :---: | :---: |
| Salida de audio | depende del decodificador | uno o más |
| Salida de video | depende del decodificador | uno o más |
| Salida de subtítulo | depende del decodificador | uno o más |

#### Ajustes

El `RTSPSourceBlock` está configurado usando `RTSPSourceSettings`. Propiedades clave incluyen:

- `Uri`: La URL RTSP del stream.
- `Login`: Nombre de usuario para autenticación RTSP, si requerida.
- `Password`: Contraseña para autenticación RTSP, si requerida.
- `AudioEnabled`: Un booleano indicando si intentar procesar el stream de audio.
- `Latency`: Especifica la duración de buffering para el stream entrante (predeterminado 500ms). `LowLatencyMode` usa 150ms, o el `Latency` explícito si lo establece en 150ms o menos.
- `AllowedProtocols`: Define los protocolos de transporte a usar para recibir el stream. Es un enum de flags `RTSPSourceProtocol` con valores:
  - `UDP`: Stream de datos sobre UDP.
  - `UDP_Multicast`: Stream de datos sobre UDP multicast.
  - `TCP` (Recomendado): Stream de datos sobre TCP.
  - `HTTP`: Stream de datos tunneled sobre HTTP.
  - `EnableTLS`: Encriptar TCP y HTTP con TLS (usar `rtsps://` o `httpsps://` en URI).
- `DoRTCP`: Habilita RTCP (RTP Control Protocol) para estadísticas de stream y control. El valor predeterminado es `true`. Muchas cámaras usan los informes de recepción RTCP para saber que un cliente sigue conectado y cierran la sesión sin ellos, así que desactívelo solo para un servidor antiguo que no admita RTCP.
- `ForceCustomKeepAlive`: Si es `true`, desactiva el keep-alive RTSP integrado y envía GET_PARAMETER cada 30 segundos. El valor predeterminado es `false`. Úselo si la cámara cierra la sesión con el keep-alive predeterminado.
- `RTPBlockSize`: Especifica el tamaño de bloques RTP.
- `UDPBufferSize`: Tamaño de buffer para transporte UDP.
- `CustomVideoDecoder`: Permite especificar un nombre de elemento decodificador de video GStreamer personalizado si el predeterminado no es adecuado.
- `UseGPUDecoder`: Si se establece en `true`, el SDK intentará usar un decodificador GPU acelerado por hardware si disponible.
- `CompatibilityMode`: Si `true`, el SDK no intentará leer información de cámara antes de intentar reproducir, lo cual puede ser útil para streams problemáticos.
- `EnableRAWVideoAudioEvents`: Si `true`, habilita eventos para datos de muestra de video y audio raw (sin decodificar).

Es recomendado inicializar `RTSPSourceSettings` usando el método factory estático `RTSPSourceSettings.CreateAsync(Uri uri, string login, string password, bool audioEnabled, bool readInfo = true)`. Esto también puede manejar descubrimiento ONVIF si el URI apunta a un servicio de dispositivo ONVIF. Establecer `readInfo` en `false` habilita `CompatibilityMode`.

#### El pipeline de muestra

```mermaid
graph LR;
    RTSPSourceBlock-->VideoRendererBlock;
    RTSPSourceBlock-->AudioRendererBlock;
```

#### Código de muestra

```csharp
var pipeline = new MediaBlocksPipeline();

// Es recomendado usar CreateAsync para inicializar ajustes
var rtspSettings = await RTSPSourceSettings.CreateAsync(
    new Uri("rtsp://login:pwd@192.168.1.64:554/Streaming/Channels/101?transportmode=unicast&profile=Profile_1"),
    "login", 
    "pwd",
    audioEnabled: true);

// Opcionalmente configurar más ajustes
// rtspSettings.Latency = TimeSpan.FromMilliseconds(500);
// rtspSettings.AllowedProtocols = RTSPSourceProtocol.TCP; // Preferir TCP

var rtspSource = new RTSPSourceBlock(rtspSettings);

var videoRenderer = new VideoRendererBlock(pipeline, VideoView1);
pipeline.Connect(rtspSource.VideoOutput, videoRenderer.Input);

var audioRenderer = new AudioRendererBlock();
// AudioOutput es null si la fuente se creó con audioEnabled: false o la información de la cámara no muestra audio; en modo de compatibilidad con audio activado existe aunque la cámara no envíe audio.
if (rtspSource.AudioOutput != null)
{
    pipeline.Connect(rtspSource.AudioOutput, audioRenderer.Input);
}

await pipeline.StartAsync();
```

#### Aplicaciones de muestra

- [Demo de Vista Previa RTSP](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Blocks%20SDK/WPF/CSharp/RTSP%20Preview%20Demo)
- [Demo RTSP MultiViewSync](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Blocks%20SDK/WPF/CSharp/RTSP%20MultiViewSync%20Demo)

#### Plataformas

Windows, macOS, Linux, iOS, Android.

### Bloque Fuente RTSP RAW

El `RTSPRAWSourceBlock` se conecta a un stream RTSP y entrega los datos de video y audio **codificados** (sin decodificar) directamente. A diferencia de `RTSPSourceBlock`, no se crea ningún pipeline de decodificación, lo que resulta en menor uso de CPU. Use este bloque cuando necesite grabar, retransmitir o procesar el bitstream comprimido sin procesar.

#### Información del bloque

Nombre: RTSPRAWSourceBlock.

| Dirección del pin | Tipo de medio | Conteo de pines |
| --- | :---: | :---: |
| Salida de video | Video codificado (p. ej. H.264) | 1 |
| Salida de audio | Audio codificado (p. ej. AAC) | 1 |

#### Configuración

Use el método de fábrica `RTSPRAWSourceSettings.CreateAsync(uri, login, password, audioEnabled)` para crear la configuración. Propiedades principales:

| Propiedad | Tipo | Predeterminado | Descripción |
| --- | --- | :---: | --- |
| `Uri` | `Uri` | — | URL del stream RTSP |
| `AllowedProtocols` | `RTSPSourceProtocol` | Todos | Protocolos de transporte (TCP, UDP, UDP_Multicast, HTTP) |
| `Latency` | `int` | `0` | Almacenamiento en búfer en milisegundos |
| `BufferMode` | `RTSPBufferMode` | `Synced` | Modo del búfer de jitter. `Synced` conserva la cadencia de fotogramas de la cámara en una grabación sin recodificar por UDP; `Auto` o `Slave` siguen la deriva del reloj de la cámara, pero con una `Latency` pequeña los intervalos entre fotogramas de la grabación fluctúan. `Synced` no sigue la deriva entre el reloj de medios de la cámara y el de esta máquina: para sesiones en directo de muchas horas, o al mezclar con audio de otro dispositivo, use `Auto` con una `Latency` que cubra la fluctuación de la red (500 ms o más) |
| `Login` | `string` | — | Nombre de usuario de autenticación |
| `Password` | `string` | — | Contraseña de autenticación |
| `AudioEnabled` | `bool` | `true` | Habilitar pad de salida de audio |
| `WaitForKeyframe` | `bool` | `true` | Esperar fotograma IDR antes de reenviar video |
| `SyncAudioWithKeyframe` | `bool` | `true` | Sincronizar entrega de audio al primer fotograma clave |
| `DoRTCP` | `bool` | — | Habilitar protocolo de control RTCP |
| `ForceCustomKeepAlive` | `bool` | `false` | Enviar GET_PARAMETER cada 30 s en lugar del keep-alive predeterminado |
| `UDPBufferSize` | `int` | — | Tamaño del búfer de recepción UDP |

#### El pipeline de muestra

```mermaid
graph LR;
    RTSPRAWSourceBlock-->MP4SinkBlock;
```

#### Código de muestra

```csharp
var pipeline = new MediaBlocksPipeline();

var settings = await RTSPRAWSourceSettings.CreateAsync(
    new Uri("rtsp://192.168.1.64:554/stream"),
    login: "admin",
    password: "password",
    audioEnabled: true);

var rtspRawSource = new RTSPRAWSourceBlock(settings);

// VideoOutput lleva video codificado (p. ej. H.264)
// AudioOutput lleva audio codificado (p. ej. AAC)
var mp4Sink = new MP4SinkBlock(new MP4SinkSettings("output.mp4"));
pipeline.Connect(rtspRawSource.VideoOutput, mp4Sink.CreateNewInput(MediaBlockPadMediaType.Video));
pipeline.Connect(rtspRawSource.AudioOutput, mp4Sink.CreateNewInput(MediaBlockPadMediaType.Audio));

await pipeline.StartAsync();
```

#### Disponibilidad

`RTSPRAWSourceBlock.IsAvailable()` devuelve `true` si los elementos GStreamer RTSP necesarios están disponibles.

#### Plataformas

Windows, macOS, Linux.

### Bloque Fuente RTMP

El bloque fuente RTMP se conecta a streams RTMP publicados por servidores multimedia (Nginx-RTMP, Wowza, OBS, FFmpeg, etc.). Emite pads de video y audio comprimidos para uso con bloques de decodificación o grabación.

Códecs de video admitidos: H.264, H.265, VP8.
Códecs de audio admitidos: AAC, MP3.

#### Información del bloque

Nombre: RTMPSourceBlock.

| Dirección del pin | Tipo de medio | Cantidad de pines |
| --- | :---: | :---: |
| Salida de video | Video comprimido | 1 |
| Salida de audio | Audio comprimido | 1 |

#### Configuración

`RTMPSourceBlock` se configura con `RTMPSourceSettings`. Use el método de fábrica estático para inicializar la configuración con información del stream leída desde el servidor:

```csharp
var rtmpSettings = await RTMPSourceSettings.CreateAsync(
    new Uri("rtmp://example.com/live/stream"),
    audioEnabled: true);
```

Establezca `readInfo: false` (que activa `CompatibilityMode`) para streams donde la lectura previa falla:

```csharp
var rtmpSettings = await RTMPSourceSettings.CreateAsync(
    new Uri("rtmp://example.com/live/stream"),
    audioEnabled: true,
    readInfo: false);
```

Propiedades principales:

- `Uri`: URI del stream RTMP.
- `AudioEnabled`: Si se debe crear un pad de salida de audio (predeterminado `true`).
- `CompatibilityMode`: Omite la lectura de información del stream; útil para streams problemáticos.
- `UseGPUDecoder`: Intenta usar decodificación acelerada por hardware.
- `ExtraConnectArgs`: Parámetros de conexión RTMP adicionales.

#### El pipeline de muestra

```mermaid
graph LR;
    RTMPSourceBlock-->H264ParseBlock-->H264DecoderBlock-->VideoRendererBlock;
    RTMPSourceBlock-->UniversalDecoderBlock-->AudioRendererBlock;
```

#### Código de muestra

```csharp
var pipeline = new MediaBlocksPipeline();

var rtmpSettings = await RTMPSourceSettings.CreateAsync(
    new Uri("rtmp://example.com/live/stream"),
    audioEnabled: true);

var rtmpSource = new RTMPSourceBlock(rtmpSettings);

// Ambas salidas RTMP transportan flujos comprimidos, así que cada una necesita un analizador/decodificador antes de un renderizador.
var h264Parser = new H264ParseBlock();
pipeline.Connect(rtmpSource.VideoOutput, h264Parser.Input);

var h264Decoder = new H264DecoderBlock();
pipeline.Connect(h264Parser.Output, h264Decoder.Input);

var videoRenderer = new VideoRendererBlock(pipeline, VideoView1);
pipeline.Connect(h264Decoder.Output, videoRenderer.Input);

var audioDecoder = new UniversalDecoderBlock(MediaBlockPadMediaType.Audio);
pipeline.Connect(rtmpSource.AudioOutput, audioDecoder.Input);

var audioRenderer = new AudioRendererBlock();
pipeline.Connect(audioDecoder.Output, audioRenderer.Input);

await pipeline.StartAsync();
```

#### Aplicaciones de muestra

- [RTMP Source Demo](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Blocks%20SDK/WPF/CSharp/RTMP%20Source%20Demo)

#### Plataformas

Windows, macOS, Linux.

### Bloque Fuente HTTP

El bloque fuente HTTP permite recuperar datos usando protocolos HTTP/HTTPS.
Puede usarse para leer datos desde cámaras MJPEG IP, archivos MP4 de red, u otras fuentes.

#### Información del bloque

Nombre: HTTPSourceBlock.

| Dirección del pin |  Tipo de medio  | Conteo de pines  |
|-------------------|:---------------:|:----------------:|
| Salida            |     Datos       |        1         |

#### Configuración

`LocationTrusted`: cuando una redirección HTTP conduce a otro esquema, host o puerto, la fuente elimina normalmente las cookies (`Cookies`), los encabezados personalizados (`ExtraHeaders`) y las credenciales de autenticación (`UserID`, `UserPassword`) antes de seguirla. Establezca `LocationTrusted` en `true` para conservarlos, por ejemplo cuando una URL de medios redirige a una CDN o a una pasarela de autenticación que usted controla. Actívelo solo para destinos de redirección de confianza.

```csharp
var settings = new HTTPSourceSettings(new Uri("https://example.com/stream"))
{
    LocationTrusted = true,
    UserID = "username",
    UserPassword = "password"
};
```

El valor predeterminado es `false`. La opción requiere GStreamer 1.28.7 o posterior; en un entorno de ejecución anterior se usa el valor predeterminado (valores eliminados) y se registra una advertencia.

#### El pipeline de muestra

El pipeline de muestra lee datos desde una cámara MJPEG y los muestra usando VideoView.

```mermaid
graph LR;
    HTTPSourceBlock-->JPEGDecoderBlock;
    JPEGDecoderBlock-->VideoRendererBlock;
```

#### Código de muestra

```csharp
var pipeline = new MediaBlocksPipeline();

var settings = new HTTPSourceSettings(new Uri("http://mjpegcamera:8080"))
{
    UserID = "username",
    UserPassword = "password"
};

var source = new HTTPSourceBlock(settings);
var videoRenderer = new VideoRendererBlock(pipeline, VideoView1);
var jpegDecoder = new JPEGDecoderBlock();

pipeline.Connect(source.Output, jpegDecoder.Input);
pipeline.Connect(jpegDecoder.Output, videoRenderer.Input);

await pipeline.StartAsync();
```

#### Plataformas

Windows, macOS, Linux.

### Bloque Fuente HTTP con decodificación

`HTTPSourceBlockWithDecoder` combina la fuente HTTP con el demuxing y la decodificación automáticos, de modo que un archivo de medios completo o un stream en vivo (MP4, MKV, MPEG-TS, HLS, etc.) se reproduce sin que usted añada el demuxer y los decodificadores. Para un stream de fotogramas MJPEG puro, use `HTTPSourceBlock` con `JPEGDecoderBlock`. Las opciones HTTP — cabeceras personalizadas, cookies, credenciales, proxy, user agent y tiempos de espera — se configuran con `HTTPSourceSettings`, igual que en `HTTPSourceBlock`. Pase `renderSubtitle: true` al constructor para obtener también una salida de subtítulos.

#### Información del bloque

Nombre: HTTPSourceBlockWithDecoder.

| Dirección del pin | Tipo de media      | Número de pines |
|---------------|:------------------:|:----------:|
| Salida de video | Video sin comprimir | 1          |
| Salida de audio | Audio sin comprimir | 1          |

#### El pipeline de muestra

```mermaid
graph LR;
    HTTPSourceBlockWithDecoder-->VideoRendererBlock;
    HTTPSourceBlockWithDecoder-->AudioRendererBlock;
```

#### Código de muestra

```csharp
var pipeline = new MediaBlocksPipeline();

var settings = new HTTPSourceSettings(new Uri("https://example.com/movie.mp4"), isLive: false)
{
    UserID = "username",
    UserPassword = "password"
};

var source = new HTTPSourceBlockWithDecoder(settings);
var videoRenderer = new VideoRendererBlock(pipeline, VideoView1);
var audioRenderer = new AudioRendererBlock();

pipeline.Connect(source.VideoOutput, videoRenderer.Input);
pipeline.Connect(source.AudioOutput, audioRenderer.Input);

await pipeline.StartAsync();
```

#### Plataformas

Windows, macOS, Linux.

### Bloque Fuente HTTP MJPEG

El Bloque Fuente HTTP MJPEG está específicamente diseñado para conectar y decodificar streams de video MJPEG (Motion JPEG) sobre HTTP/HTTPS. Esto es común para muchas cámaras IP.

#### Información del bloque

Nombre: HTTPMJPEGSourceBlock.

| Dirección del pin | Tipo de medio         | Conteo de pines |
|-------------------|:----------------------:|:---------------:|
| Salida de video   | Video sin comprimir   | 1               |

#### El pipeline de muestra

```mermaid
graph LR;
    HTTPMJPEGSourceBlock-->VideoRendererBlock;
```

#### Código de muestra

```csharp
var pipeline = new MediaBlocksPipeline();

// Crear ajustes para la fuente HTTP MJPEG
var mjpegSettings = await HTTPMJPEGSourceSettings.CreateAsync(
    new Uri("http://your-mjpeg-camera-url/stream"), // Reemplazar con URL de stream MJPEG de su cámara
    "username", // Opcional: nombre de usuario para autenticación de cámara
    "password"  // Opcional: contraseña para autenticación de cámara
);

if (mjpegSettings == null)
{
    Console.WriteLine("Falló al inicializar ajustes HTTP MJPEG.");
    return;
}

mjpegSettings.CustomVideoFrameRate = new VideoFrameRate(25); // Opcional: Establecer si cámara no reporta tasa de frames
mjpegSettings.Latency = TimeSpan.FromMilliseconds(200); // Opcional: Ajustar latencia

var httpMjpegSource = new HTTPMJPEGSourceBlock(mjpegSettings);

// Crear renderizador de video
var videoRenderer = new VideoRendererBlock(pipeline, VideoView1); // Asumiendo VideoView1 es su control de visualización

// Conectar bloques
pipeline.Connect(httpMjpegSource.Output, videoRenderer.Input);

// Iniciar pipeline
await pipeline.StartAsync();
```

#### Aplicaciones de muestra

- Similar a Demo de Fuente HTTP MJPEG mencionada bajo el bloque fuente HTTP genérico.

#### Plataformas

Windows, macOS, Linux.

### Bloque Fuente NDI

El bloque fuente NDI soporta conexión a fuentes de software NDI y dispositivos que soportan el protocolo NDI.

#### Información del bloque

Nombre: NDISourceBlock.

| Dirección del pin   |      Tipo de medio      | Conteo de pines  |
|---------------------|:-----------------------:|:----------------:|
| Salida de audio     |     Sin comprimir       |        1, solo cuando el emisor tiene una pista de audio         |
| Salida de video     |     Sin comprimir       |        1, solo cuando el emisor tiene una pista de video         |

#### El pipeline de muestra

```mermaid
graph LR;
    NDISourceBlock-->VideoRendererBlock;
    NDISourceBlock-->AudioRendererBlock;
```

#### Código de muestra

```csharp
var pipeline = new MediaBlocksPipeline();

// obtener información de fuente NDI enumerando fuentes
var ndiSources = await DeviceEnumerator.Shared.NDISourcesAsync();
var ndiSourceInfo = ndiSources[0];

// CreateAsync toma (ContextX context, NDISourceInfo info) y debe ser awaited.
var ndiSettings = await NDISourceSettings.CreateAsync(pipeline.GetContext(), ndiSourceInfo);

var ndiSource = new NDISourceBlock(ndiSettings);

// conectar el video solo si el emisor tiene un flujo de video
if (ndiSettings.GetInfo().VideoStreams.Count > 0)
{
    var videoRenderer = new VideoRendererBlock(pipeline, VideoView1);
    pipeline.Connect(ndiSource.VideoOutput, videoRenderer.Input);
}

// conectar el audio solo si el emisor tiene un flujo de audio
if (ndiSettings.GetInfo().AudioStreams.Count > 0)
{
    var audioRenderer = new AudioRendererBlock();
    pipeline.Connect(ndiSource.AudioOutput, audioRenderer.Input);
}

await pipeline.StartAsync();
```

Un emisor sin audio (o sin video) no obtiene pad para esa salida, así que compruebe `GetInfo()` antes
de conectarla. Un flujo que comienza después de terminar el análisis no se detecta: para darle más tiempo,
establezca `ReadInfoTimeoutMs` (Windows, Android) o `ProbeTimeoutMs` (macOS, Linux) en una configuración
creada con el constructor sin parámetros antes de llamar a `ReadInfoAsync`; `CreateAsync` analiza con los
valores predeterminados.

En Windows y Android, cuando se conoce la dirección del emisor y un flujo llega sin el otro, el
análisis se vuelve a conectar al emisor al cabo de dos segundos, hasta tres veces; un emisor que solo
admite unos pocos receptores ve estas conexiones. Cuando solo se establece el nombre, el SDK busca la
dirección por ese nombre.

#### Aplicaciones de muestra

- [Demo de Fuente NDI](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Blocks%20SDK/WPF/CSharp/NDI%20Source%20Demo)

#### Plataformas

Windows (x86, x64), macOS, Linux, Android. No disponible en un proceso nativo de Windows ARM64 (`IsAvailable()` devuelve `false`); una compilación x64 ejecuta NDI en Windows on Arm mediante emulación.

### NDI Source X Block

El `NDISourceXBlock` recibe video y audio de una fuente de red NDI directamente a traves del SDK de NDI, en lugar del elemento GStreamer `ndisrc` que usa `NDISourceBlock`. Acepta la misma clase `NDISourceSettings`. Prefiera `NDISourceBlock`, que es la ruta multiplataforma; este bloque es solo para Windows y existe para quienes quieren el receptor propio del SDK de NDI.

#### Información del bloque

Nombre: NDISourceXBlock.

| Dirección del pin | Tipo de medio | Conteo de pines |
| --- | :---: | :---: |
| Salida de video | Video sin comprimir | 1 |
| Salida de audio | Audio sin comprimir | 1, solo cuando el emisor tiene una pista de audio |

#### Configuración

El bloque acepta `NDISourceSettings`. Use el método estático asíncrono para crearlo:

```csharp
var ndiSettings = await NDISourceSettings.CreateAsync(context, ndiSourceInfo);
```

Propiedades clave de `NDISourceSettings`:

| Propiedad | Tipo | Predeterminado | Descripción |
| --- | --- | :---: | --- |
| `SourceName` | `string` | `""` | Nombre de la fuente NDI |
| `URL` | `string` | `""` | URL de la fuente |
| `ReceiverName` | `string` | `"VF NDI Receiver"` | Nombre de la aplicación receptora |
| `Bandwidth` | `int` | `100` | −10 solo metadatos, 10 solo audio, 100 calidad completa |
| `ColorFormat` | `NDIRecvColorFormat` | `UyvyBgra` | Formato de píxel para el video recibido |
| `ProbeTimeoutMs` | `int` | `10000` | Cuánto espera la construcción el primer cuadro de video |
| `ReadInfoTimeoutMs` | `int` | `10000` | Cuánto espera el análisis del emisor el video y el audio; establézcalo antes de analizar la configuración |

`Timeout`, `ConnectTimeout`, `TimestampMode`, `MaxQueueLength` y `DoTimestamp` pertenecen al elemento
`ndisrc` y este bloque los ignora, igual que `FallbackSwitch`: activarlo registra una advertencia y la
reproduccion continua sin conmutacion por error.

`CreateAsync` analiza el emisor con el valor predeterminado de `ReadInfoTimeoutMs`, y el resultado del
análisis se conserva durante toda la vida de la configuración. Para un emisor cuyo video o audio
comienza tarde, establezca el tiempo de espera antes del análisis:

```csharp
var ndiSettings = new NDISourceSettings
{
    SourceName = ndiSourceInfo.Name,
    URL = ndiSourceInfo.URL,
    ReadInfoTimeoutMs = 15000,
};

if (await ndiSettings.ReadInfoAsync(context) == null)
{
    // el emisor no es accesible o no tiene flujos
    return;
}
```

#### El pipeline de muestra

```mermaid
graph LR;
    NDISourceXBlock -- Video --> VideoRendererBlock;
    NDISourceXBlock -- Audio --> AudioRendererBlock;
```

#### Código de muestra

```csharp
var pipeline = new MediaBlocksPipeline();

var ndiSources = await DeviceEnumerator.Shared.NDISourcesAsync();
var ndiSourceInfo = ndiSources[0];

// CreateAsync toma (ContextX context, NDISourceInfo info).
var ndiSettings = await NDISourceSettings.CreateAsync(pipeline.GetContext(), ndiSourceInfo);

var ndiSource = new NDISourceXBlock(ndiSettings);

var videoRenderer = new VideoRendererBlock(pipeline, VideoView1);
pipeline.Connect(ndiSource.VideoOutput, videoRenderer.Input);

// solo si el emisor tiene un flujo de audio
if (ndiSettings.GetInfo().AudioStreams.Count > 0)
{
    var audioRenderer = new AudioRendererBlock();
    pipeline.Connect(ndiSource.AudioOutput, audioRenderer.Input);
}

await pipeline.StartAsync();
```

#### Plataformas

Windows (x86, x64). No disponible en un proceso nativo de Windows ARM64 (`IsAvailable()` devuelve `false`); una compilación x64 ejecuta NDI en Windows on Arm mediante emulación.

### Bloque Fuente GenICam

La fuente GenICam soporta conexión a cámaras GigE y USB3 Vision que soportan el protocolo GenICam.

#### Información del bloque

Nombre: GenICamSourceBlock.

| Dirección del pin | Tipo de medio | Conteo de pines |
| --- | :---: | :---: |
| Salida de video | varios | uno o más |

#### El pipeline de muestra

```mermaid
graph LR;
    GenICamSourceBlock-->VideoRendererBlock;
```

#### Código de muestra

```csharp
var pipeline = new MediaBlocksPipeline();

var sourceSettings = new GenICamSourceSettings(cbCamera.Text, new VisioForge.Core.Types.Rect(0, 0, 512, 512), 15, GenICamPixelFormat.Mono8); 
var source = new GenICamSourceBlock(sourceSettings);

var videoRenderer = new VideoRendererBlock(pipeline, VideoView1);
pipeline.Connect(source.Output, videoRenderer.Input);

await pipeline.StartAsync();
```

#### Aplicaciones de muestra

- [Demo de Fuente GenICam](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Blocks%20SDK/WPF/CSharp/GenICam%20Source%20Demo)

Lea más sobre la [Integración de Cámara USB3 Vision, GigE y GenICam](../../videocapture/video-sources/usb3v-gige-genicam/index.md).

#### Plataformas

Windows, macOS, Linux

### Bloque Fuente SRT (con decodificación)

El `Secure Reliable Transport (SRT)` es un protocolo de streaming de video de código abierto diseñado para entrega segura y baja latencia sobre redes impredecibles, como la internet pública. Desarrollado por Haivision, SRT optimiza el rendimiento de streaming adaptándose dinámicamente a variaciones de ancho de banda y minimizando los efectos de pérdida de paquetes. Incorpora encriptación AES para transmisión segura de contenido. Principalmente usado en broadcasting y streaming en línea, SRT es crucial para entregar feeds de video de alta calidad en aplicaciones en tiempo real, mejorando experiencias de visualización incluso en condiciones de red subóptimas. Soporta streaming punto a punto y multicast, haciéndolo versátil para diversas configuraciones.

El bloque fuente SRT proporciona streams de video y audio decodificados desde una fuente SRT.

#### Información del bloque

Nombre: SRTSourceBlock.

| Dirección del pin | Tipo de medio | Conteo de pines |
| --- | :---: | :---: |
| Salida de video | Sin comprimir | 0+ |
| Salida de audio | Sin comprimir | 0+ |

#### Ajustes

El `SRTSourceBlock` está configurado usando `SRTSourceSettings`. Proporciona opciones completas para conexiones SRT:

- `Uri` (string): La URI SRT (ej. "srt://127.0.0.1:8888" o "srt://example.com:9000?mode=listener"). Predeterminado "srt://127.0.0.1:8888".
- `Mode` (`SRTConnectionMode` enum): Especifica el modo de conexión SRT. Predeterminado `Caller`. Ver detalles del enum `SRTConnectionMode` abajo.
- `Passphrase` (string): La contraseña para transmisión encriptada.
- `PbKeyLen` (`SRTKeyLength` enum): La longitud de clave de cifrado AES. Predeterminado `NoKey`. Ver detalles del enum `SRTKeyLength` abajo.
- `Latency` (`TimeSpan`): La latencia máxima aceptada de transmisión (lado receptor para caller/listener, o para ambos en rendezvous). Predeterminado 125 milisegundos.
- `StreamId` (string): El ID de stream para control de acceso SRT.
- `LocalAddress` (string): La dirección local a la que enlazar cuando en modo `Listener` o `Rendezvous`. Predeterminado `null` (cualquiera).
- `LocalPort` (uint): El puerto local al que enlazar cuando en modo `Listener` o `Rendezvous`. Predeterminado 7001.
- `Authentication` (bool): Si autenticar la conexión. Predeterminado `true`.
- `AutoReconnect` (bool): Si la fuente debe intentar reconectar si la conexión falla. Predeterminado `true`.
- `KeepListening` (bool): Si `false` (predeterminado), el elemento señalará fin-de-stream cuando el cliente remoto se desconecte (en modo listener). Si `true`, mantiene esperando reconexión.
- `PollTimeout` (`TimeSpan`): Tiempo de espera de polling usado cuando se inicia un poll SRT. Predeterminado 1000 milisegundos.
- `WaitForConnection` (bool): Si `true` (predeterminado), bloquea el stream hasta que un cliente se conecte (en modo listener).

El `SRTSourceSettings` puede inicializarse usando `await SRTSourceSettings.CreateAsync(Uri uri, bool ignoreMediaInfoReader = false)`. Establecer `ignoreMediaInfoReader` en `true` puede ser útil si la lectura de información de medios falla para un stream en vivo. Para un stream cifrado, use `SRTSourceSettings.CreateAsync(Uri uri, string passphrase, SRTKeyLength keyLength, bool ignoreMediaInfoReader = false)`: la información de medios se lee con la contraseña, que puede contener cualquier carácter.

##### Enum `SRTConnectionMode`

Define el modo operativo para una conexión SRT:

- `None` (0): No se especifica modo de conexión (no debería usarse típicamente directamente).
- `Caller` (1): La fuente inicia la conexión a un listener.
- `Listener` (2): La fuente espera una conexión entrante desde un caller.
- `Rendezvous` (3): Ambos extremos inician conexión entre sí simultáneamente, útil para atravesar firewalls.

##### Enum `SRTKeyLength`

Define la longitud de clave para cifrado AES de SRT:

- `NoKey` (0) / `Length0` (0): No se usa cifrado.
- `Length16` (16): Clave de cifrado AES de 16 bytes (128-bit).
- `Length24` (24): Clave de cifrado AES de 24 bytes (192-bit).
- `Length32` (32): Clave de cifrado AES de 32 bytes (256-bit).

#### El pipeline de muestra

```mermaid
graph LR;
    SRTSourceBlock-->VideoRendererBlock;
    SRTSourceBlock-->AudioRendererBlock;
```

#### Código de muestra

```csharp
var pipeline = new MediaBlocksPipeline();

// SRTSourceSettings tiene solo un constructor privado; use la fábrica async.
var srtSettings = await SRTSourceSettings.CreateAsync(new Uri(edURL.Text));
var source = new SRTSourceBlock(srtSettings);
var videoRenderer = new VideoRendererBlock(pipeline, VideoView1);
var audioRenderer = new AudioRendererBlock();

pipeline.Connect(source.VideoOutput, videoRenderer.Input);
pipeline.Connect(source.AudioOutput, audioRenderer.Input);

await pipeline.StartAsync();
```

El bloque decodifica con el elemento `decodebin3` de GStreamer. Establezca `SRTSourceSettings.UseLegacyDecodeBin = true` antes de iniciar el pipeline para usar el `decodebin` heredado. `VideoCaptureCoreX` construye este bloque para SRT, por lo que el ajuste también se aplica allí, salvo con `FallbackSwitch` activado, que utiliza otra fuente. El elemento heredado no muestra video en un stream cuya PMT declara un stream que nunca transporta datos.

#### Aplicaciones de muestra

- [Demo de Fuente SRT](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Blocks%20SDK/WPF/CSharp/SRT%20Source%20Demo)

#### Plataformas

Windows, macOS, Linux, iOS, Android.

### Bloque Fuente SRT RAW

El `Secure Reliable Transport (SRT)` es un protocolo de streaming que optimiza la entrega de datos de video sobre redes impredecibles, como Internet. Es de código abierto y diseñado para alto rendimiento y audio streaming. SRT proporciona seguridad a través de encriptación de extremo a extremo, confiabilidad recuperando paquetes perdidos, y baja latencia, adecuada para broadcasts en vivo. Se adapta a condiciones de red variables gestionando dinámicamente el ancho de banda, asegurando streams de alta calidad incluso bajo condiciones subóptimas. Usado ampliamente en broadcasting y streaming de aplicaciones, SRT soporta interoperabilidad y es ideal para producción remota y distribución de contenido.

La fuente SRT soporta conexión a fuentes SRT y proporciona un stream de datos. Puede conectar este bloque a `DecodeBinBlock` para decodificar el stream.

#### Información del bloque

Nombre: SRTRAWSourceBlock.

| Dirección del pin | Tipo de medio | Conteo de pines |
| --- | :---: | :---: |
| Salida de datos | Cualquiera | uno |

#### Ajustes

El `SRTRAWSourceBlock` está configurado usando `SRTSourceSettings`. Refiérase a la descripción detallada de `SRTSourceSettings` y sus enums relacionados (`SRTConnectionMode`, `SRTKeyLength`) bajo el `Bloque Fuente SRT (con decodificación)` para todas las propiedades disponibles y sus explicaciones.

#### El pipeline de muestra

```mermaid
graph LR;
    SRTRAWSourceBlock-->DecodeBinBlock;
    DecodeBinBlock-->VideoRendererBlock;
    DecodeBinBlock-->AudioRendererBlock;
```

#### Código de muestra

```csharp
var pipeline = new MediaBlocksPipeline();

// SRTSourceSettings tiene solo un constructor privado; use la fábrica async.
var srtSettings = await SRTSourceSettings.CreateAsync(new Uri(edURL.Text));
var source = new SRTRAWSourceBlock(srtSettings);
var decodeBin = new DecodeBinBlock();
var videoRenderer = new VideoRendererBlock(pipeline, VideoView1);
var audioRenderer = new AudioRendererBlock();

pipeline.Connect(source.Output, decodeBin.Input);
pipeline.Connect(decodeBin.VideoOutput, videoRenderer.Input);
pipeline.Connect(decodeBin.AudioOutput, audioRenderer.Input);

await pipeline.StartAsync();
```

#### Plataformas

Windows, macOS, Linux, iOS, Android.

### Bloque Fuente WHEP

El `WHEPSourceBlock` reproduce un flujo que un servidor WebRTC publica mediante WHEP (WebRTC-HTTP Egress Protocol): MediaMTX, Janus, Cloudflare Stream y otros puntos de conexión WHEP. Úselo cuando necesite una latencia inferior a un segundo desde un servidor WebRTC, por ejemplo para supervisar un flujo que publica un navegador o el `WHIPSinkBlock`. Para servidores RTSP, SRT o RTMP, utilice sus propios bloques fuente.

El bloque entrega video y audio decodificados. Sus formatos son los que resultan de decodificar los flujos del servidor (el tamaño de imagen, el formato de píxel, la frecuencia de muestreo y el número de canales provienen del flujo, no del bloque).

#### Información del bloque

Nombre: WHEPSourceBlock.

| Dirección del pin | Tipo de medio | Conteo de pines |
| --- | :---: | :---: |
| Salida de video | Sin comprimir | 0 o 1 |
| Salida de audio | Sin comprimir | 0 o 1 |

#### Ajustes

El `WHEPSourceBlock` se configura mediante `WHEPSourceSettings`:

- `Location` (string): la URL del punto de conexión WHEP, por ejemplo `http://server:8889/stream/whep` en MediaMTX.
- `AuthToken` (string): un token que se envía como `Authorization: Bearer` con la solicitud WHEP.
- `StunServer` (string): un servidor STUN, `stun://host:port`. Si no se establece, no se utiliza ningún servidor STUN.
- `TurnServer` (string): un servidor TURN, `turn(s)://username:password@host:port`.
- `UseLinkHeaders` (bool): utilizar los servidores ICE que el servidor WHEP anuncia en sus encabezados `Link`. Valor predeterminado `true`.
- `Timeout` (`TimeSpan`): el tiempo de espera de las solicitudes HTTP WHEP, redondeado hacia arriba a segundos enteros y limitado a una hora; `TimeSpan.Zero`, un valor negativo o `Timeout.InfiniteTimeSpan` dan ese máximo de una hora, de modo que una detención nunca espera indefinidamente a un servidor que dejó de responder. Valor predeterminado 15 segundos.
- `VideoEnabled` (bool): crear el pin `VideoOutput`. Valor predeterminado `true`.
- `AudioEnabled` (bool): crear el pin `AudioOutput`. Valor predeterminado `true`. Al menos una de las dos debe estar activada: en caso contrario, el constructor de `WHEPSourceBlock` lanza `ArgumentException`.

Una sesión WebRTC solo queda descrita cuando el servidor responde, por lo que las salidas se declaran con `VideoEnabled` y `AudioEnabled`. Un flujo que el servidor envía sin una salida correspondiente se descarta. Desactive la salida cuyo flujo el servidor no envía: `AudioEnabled = false` para un flujo solo de video, `VideoEnabled = false` para uno solo de audio. Una salida desactivada no se solicita al servidor. Una que queda activada pide un flujo que el servidor no tiene: MediaMTX rechaza entonces la sesión y `OnError` notifica `codecs not supported by client`, y un servidor que la acepta deja la salida vacía, de modo que un multiplexor posterior la esperaría.

Un fallo de conexión, por ejemplo `404` para una ruta en la que no se publica nada, se notifica mediante el evento `OnError` del pipeline. La excepción es un `TurnServer` cuyo nombre de host no se resuelve: la conexión queda entonces esperando sin error, por lo que compruebe primero la dirección TURN si no llegan imágenes ni errores.

#### El pipeline de muestra

```mermaid
graph LR;
    WHEPSourceBlock-->VideoRendererBlock;
    WHEPSourceBlock-->AudioRendererBlock;
```

#### Código de muestra

```csharp
var pipeline = new MediaBlocksPipeline();

var source = new WHEPSourceBlock(new WHEPSourceSettings
{
    Location = "http://192.168.1.10:8889/mystream/whep"
});

var videoRenderer = new VideoRendererBlock(pipeline, VideoView1);
var audioRenderer = new AudioRendererBlock();

pipeline.Connect(source.VideoOutput, videoRenderer.Input);
pipeline.Connect(source.AudioOutput, audioRenderer.Input);

await pipeline.StartAsync();
```

Llame a `WHEPSourceBlock.IsAvailable()` antes de construir el pipeline: indica si el plugin `rswebrtc` de GStreamer (`whepclientsrc`, de gst-plugins-rs) está presente. En Windows y macOS se incluye en los paquetes `VisioForge.CrossPlatform.Core.Windows.Adds.x64` y `VisioForge.CrossPlatform.Core.macOS.Adds`. En Linux se incluye en el paquete `VisioForge.CrossPlatform.Core.Linux.Adds.x64` / `.arm64`, y necesita GStreamer 1.22 o posterior (Debian 12, Ubuntu 24.04+) con los paquetes `gstreamer1.0-plugins-bad` y `gstreamer1.0-nice` de la distribución instalados; sin ellos, `IsAvailable()` devuelve `false`. En iOS viene en `VisioForge.CrossPlatform.Core.iOS` 2026.11.23 o posterior.

#### Reproducción de baja latencia

El WHEP Player Demo (WPF) del [repositorio de ejemplos](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Blocks%20SDK/WPF/CSharp/WHEP%20Player%20Demo) es un reproductor mínimo construido así: introduzca una URL WHEP y el flujo se reproduce en un `VideoView`. Lo que mantiene baja su latencia:

- `IsSync = false` en `VideoRendererBlock` y `AudioRendererBlock`. Cada fotograma se muestra en cuanto se decodifica. Con el valor predeterminado `true`, el renderizador retiene cada fotograma durante la latencia del pipeline, y el búfer de fluctuación de WebRTC le añade por sí solo 200 ms.
- Sin `StunServer` en una red local: las direcciones de los equipos se conectan directamente. Configure `StunServer` o `TurnServer` cuando el servidor esté detrás de NAT.
- `AudioEnabled = false` para un flujo solo de video, como se describe más arriba.

Medición de extremo a extremo (glass to glass) en una red local — un reloj de milisegundos en la pantalla, capturado, publicado por WHIP en MediaMTX, leído de vuelta por WHEP y mostrado junto al original, 20 lecturas por códec: H.264 mediana 71 ms (56–131 ms), VP8 mediana 93 ms (36–130 ms).

Para una guía paso a paso que construye este reproductor en WPF y mide su latencia con un reloj en pantalla, consulte [Reproducir un stream WebRTC por WHEP en C# WPF](../Guides/webrtc-whep-player.md).

#### Plataformas

Windows, macOS, Linux, iOS.

### Bloque Fuente WebRTC

El `WebRTCSourceBlock` recibe video y audio de un productor WebRTC en un servidor de señalización WebRTC de GStreamer: el servidor que ejecuta un `WebRTCSinkBlock` o un `gst-webrtc-signalling-server` independiente. Junto con el `WebRTCSinkBlock` permite una llamada bidireccional entre una aplicación .NET y un navegador web, sin servidor de medios. Para flujos de un servidor de medios WebRTC (MediaMTX, Janus, Cloudflare), utilice el `WHEPSourceBlock`.

El bloque entrega video y audio decodificados. Sus formatos son los que resultan de decodificar los flujos del productor: el tamaño de imagen, la velocidad de fotogramas, la frecuencia de muestreo y el número de canales provienen de la sesión negociada, no del bloque.

#### Información del bloque

Nombre: WebRTCSourceBlock.

| Dirección del pin | Tipo de medio | Cantidad de pines |
| --- | :---: | :---: |
| Salida de video | Sin comprimir | 0 o 1 |
| Salida de audio | Sin comprimir | 0 o 1 |

#### Ajustes

El `WebRTCSourceBlock` se configura mediante `WebRTCSourceSettings`:

- `SignallingServer` (string): El servidor de señalización, `ws://host:puerto` o `wss://host:puerto`. Valor predeterminado `ws://127.0.0.1:8443`, el servidor de un `WebRTCSinkBlock` con los ajustes predeterminados en el mismo equipo. La fuente no comprueba el certificado de un servidor `wss://`: a su propio `WebRTCSinkBlock` con un certificado para el nombre de host de su sitio se llega en `wss://127.0.0.1:puerto`, y la conexión con un servidor de otro equipo va cifrada pero sin autenticar, así que use uno en una red de confianza.
- `ProducerPeerId` (string): El ID de par del productor del que se recibe.
- `ConnectToFirstProducer` (bool): Recibir del primer productor que lista el servidor, cuando `ProducerPeerId` no está definido. Valor predeterminado `false`. Déjelo desactivado cuando su propio `WebRTCSinkBlock` ejecuta el servidor: allí también es un productor.
- `StunServer` (string): Un servidor STUN, `stun://host:puerto`. Si no se define, se usa `stun://stun.l.google.com:19302`.
- `TurnServers` (string[]): Servidores TURN, `turn(s)://usuario:contraseña@host:puerto`.
- `VideoEnabled` (bool): Crear el pin `VideoOutput`. Valor predeterminado `true`.
- `AudioEnabled` (bool): Crear el pin `AudioOutput`. Valor predeterminado `true`. Al menos uno de los dos debe estar activado: de lo contrario, el constructor lanza `ArgumentException`.

El productor se elige en este orden: `ProducerPeerId` si está definido; si no, el primer productor cuando `ConnectToFirstProducer` está activado; si no, el bloque **espera a que un productor lo llame**. Este último modo es el que usa una página del navegador para unirse a una llamada: la página se registra como productor e inicia una sesión con el bloque que espera. En ese modo, cuando el productor se va, el bloque acepta la siguiente llamada por las mismas salidas.

Un `SignallingServer` que no es una dirección `ws://` o `wss://`, o una entrada vacía en `TurnServers`, hace fallar la construcción con un error a través de `OnError`.

#### El pipeline de ejemplo

```mermaid
graph LR;
    WebRTCSourceBlock-->VideoRendererBlock;
    WebRTCSourceBlock-->AudioRendererBlock;
```

#### Código de ejemplo

```csharp
var pipeline = new MediaBlocksPipeline();

// Recibir de un productor conocido en un servidor de señalización.
var source = new WebRTCSourceBlock(new WebRTCSourceSettings
{
    SignallingServer = "ws://192.168.1.10:8443",
    ProducerPeerId = producerPeerId,
});

var videoRenderer = new VideoRendererBlock(pipeline, VideoView1) { IsSync = false };
var audioRenderer = new AudioRendererBlock();

pipeline.Connect(source.VideoOutput, videoRenderer.Input);
pipeline.Connect(source.AudioOutput, audioRenderer.Input);

await pipeline.StartAsync();
```

Cuando el servidor es su propio `WebRTCSinkBlock`, añada la fuente con `AddBlockLive` después de `StartAsync`: el servidor del sink solo escucha cuando el pipeline está en marcha. La [guía de videollamada](../Guides/webrtc-video-call.md) muestra la llamada completa, con la página del navegador y la cancelación de eco.

Compruebe `WebRTCSourceBlock.IsAvailable()` antes de construir el pipeline: indica si están presentes el plugin `rswebrtc` de GStreamer (`webrtcsrc`, de gst-plugins-rs) y `webrtcbin`. En Windows se incluyen en el paquete `VisioForge.CrossPlatform.Core.Windows.Adds.x64`.

#### Plataformas

Windows (probado). El plugin también se distribuye para macOS, Linux e iOS, como para `WHEPSourceBlock`; compruebe `IsAvailable()` allí.

## Otros Bloques Fuente

### Bloque Fuente de Pantalla

La fuente de pantalla soporta grabación de video desde la pantalla. Puede seleccionar la pantalla (si hay más de una), la parte de la pantalla a grabar, y grabación opcional del cursor del mouse.

#### Ajustes

El `ScreenSourceBlock` usa clases de ajustes específicas de plataforma. La elección de clase de ajustes determina la tecnología de captura de pantalla subyacente. El `ScreenCaptureSourceType` enum indica las tecnologías disponibles:

##### Windows

- `ScreenCaptureDX9SourceSettings` - Usar `DirectX 9` para grabación de pantalla. (`ScreenCaptureSourceType.DX9`)
- `ScreenCaptureD3D11SourceSettings` - Usar `Direct3D 11` Desktop Duplication para grabación de pantalla. Permite captura de ventana específica. (`ScreenCaptureSourceType.D3D11DesktopDuplication`)
- `ScreenCaptureGDISourceSettings` - Usar `GDI` para grabación de pantalla. (`ScreenCaptureSourceType.GDI`)

`ScreenCaptureGDISourceSettings` y `ScreenCaptureDX9SourceSettings` están obsoletos. Use `ScreenCaptureD3D11SourceSettings`. En una captura GDI o DX9 ya en curso, `UpdateLiveSettings` solo guarda la nueva posición y el cursor; se aplican en el siguiente inicio. El `Rectangle` vacío predeterminado captura todo el monitor que selecciona `Monitor`, y `UpdateLiveSettings` no lo mueve: asigne a `Rectangle` el área que desea mover. `ScreenCaptureDX9SourceSettings.Monitor` es el índice del adaptador de Direct3D 9, no una posición en `Screen.AllScreens`: `ScreenSourceBlock.GetDX9MonitorIndex(Screen.AllScreens[i])` devuelve el adaptador de una pantalla y `ScreenSourceBlock.GetMonitorSize(Screen.AllScreens[i])` su tamaño en píxeles físicos. En cambio, `ScreenCaptureGDISourceSettings.Monitor` es la posición del monitor en el orden de `EnumDisplayMonitors`.

##### macOS

`ScreenCaptureMacOSSourceSettings` - Usar `AVFoundation` para grabación de pantalla. (`ScreenCaptureSourceType.AVFoundation`) `Rectangle` se expresa en píxeles físicos de la pantalla que selecciona `Monitor`, de modo que el fotograma tiene su tamaño; en una pantalla Retina un punto equivale a dos píxeles. Un rectángulo que no cabe en la pantalla hace fallar el inicio, y `UpdateLiveSettings` lo mueve durante la captura, con el tamaño con el que empezó.

##### Linux

`ScreenCaptureXDisplaySourceSettings` - Usar `X11` (XDisplay) para grabación de pantalla. (`ScreenCaptureSourceType.XDisplay`)

##### iOS

`IOSScreenSourceSettings` - Usar `AVFoundation` para grabación de ventana/app actual. (`ScreenCaptureSourceType.IOSScreen`)

#### Información del bloque

Nombre: ScreenSourceBlock.

| Dirección del pin | Tipo de medio | Conteo de pines |
| --- | :---: | :---: |
| Salida de video | video sin comprimir | 1 |

#### El pipeline de muestra

```mermaid
graph LR;
    ScreenSourceBlock-->H264EncoderBlock;
    H264EncoderBlock-->MP4SinkBlock;
```

#### Código de muestra

```csharp
// crear pipeline
var pipeline = new MediaBlocksPipeline();

// crear ajustes de fuente
var screenSourceSettings = new ScreenCaptureDX9SourceSettings() { FrameRate = 15 };

// crear bloque fuente
var screenSourceBlock = new ScreenSourceBlock(screenSourceSettings);

// crear bloque codificador de video y conectarlo al bloque fuente
var h264EncoderBlock = new H264EncoderBlock(new OpenH264EncoderSettings());
pipeline.Connect(screenSourceBlock.Output, h264EncoderBlock.Input);

// crear bloque sink MP4 y conectarlo al bloque codificador
var mp4SinkBlock = new MP4SinkBlock(new MP4SinkSettings(@"output.mp4"));
pipeline.Connect(h264EncoderBlock.Output, mp4SinkBlock.CreateNewInput(MediaBlockPadMediaType.Video));

// ejecutar pipeline
await pipeline.StartAsync();
```

#### [Windows] Captura de ventana

Puede capturar una ventana específica usando la clase `ScreenCaptureD3D11SourceSettings`.

```csharp
// crear fuente Direct3D11
var source = new ScreenCaptureD3D11SourceSettings();

// establecer tasa de frames
source.FrameRate = new VideoFrameRate(30);

// obtener handle de la ventana
var wih = new System.Windows.Interop.WindowInteropHelper(this);
source.WindowHandle = wih.Handle;

// crear bloque fuente usando los settings D3D11 construidos arriba
var screenSourceBlock = new ScreenSourceBlock(source);

// otro código es el mismo que arriba
```

#### Aplicaciones de muestra

- [Demo de Captura de Pantalla (WPF)](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Blocks%20SDK/WPF/CSharp/Screen%20Capture)
- [Demo de Captura de Pantalla (MAUI)](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Blocks%20SDK/MAUI/ScreenCaptureMB)
- [Demo de Captura de Pantalla (iOS)](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Blocks%20SDK/iOS/ScreenCapture)

#### Plataformas

Windows, macOS, Linux, iOS.

### Fallback Switch Source Block

El `FallbackSwitchSourceBlock` envuelve una fuente de video principal y cambia automáticamente a contenido de respaldo cuando la fuente principal falla o deja de estar disponible, ideal para pipelines de transmisión en vivo confiables.

#### Información del bloque

Nombre: FallbackSwitchSourceBlock.

| Dirección del pin | Tipo de medio | Conteo de pines |
| --- | :---: | :---: |
| Salida de video | Video sin comprimir | 1 |
| Salida de audio | Audio sin comprimir | 1 |

#### Tipos de fuente principal admitidos

El primer argumento del constructor es `IVideoSourceSettings`. Implementaciones admitidas:

- `RTSPSourceSettings` — flujo RTSP
- `SRTSourceSettings` — flujo SRT
- `NDISourceSettings` — fuente NDI
- `RTMPSourceSettings` — flujo RTMP
- `HTTPSourceSettings` — flujo HTTP

#### Configuración

**`FallbackSwitchSettings`**

| Propiedad | Tipo | Predeterminado | Descripción |
| --- | --- | :---: | --- |
| `Enabled` | `bool` | `false` | Habilitar la conmutación con respaldo |
| `Fallback` | `FallbackSwitchSettingsBase` | `null` | Configuración del contenido de respaldo |
| `EnableVideo` | `bool` | `true` | Aplicar respaldo al video |
| `EnableAudio` | `bool` | `true` | Aplicar respaldo al audio |
| `MinLatencyMs` | `int` | `0` | Latencia mínima antes de conmutar |
| `FallbackVideoCaps` | `string` | `null` | Anulación de caps de video (p. ej., `"video/x-raw,width=1920,height=1080"`) |
| `FallbackAudioCaps` | `string` | `null` | Anulación de caps de audio |

**Propiedades comunes de `FallbackSwitchSettingsBase`** (compartidas por todos los tipos de respaldo):

| Propiedad | Tipo | Predeterminado | Descripción |
| --- | --- | :---: | --- |
| `TimeoutMs` | `int` | `5000` | Milisegundos antes de cambiar al respaldo |
| `RestartTimeoutMs` | `int` | `5000` | Milisegundos antes de reintentar la fuente principal |
| `RetryTimeoutMs` | `int` | `60000` | Milisegundos antes de detener los reintentos |
| `ImmediateFallback` | `bool` | `false` | Cambiar al respaldo inmediatamente ante un error |
| `RestartOnEos` | `bool` | `false` | Reiniciar la fuente principal al fin del flujo |
| `ManualUnblock` | `bool` | `false` | Requerir llamada manual a `Unblock()` para reanudar |

**Tipos de contenido de respaldo** (asigne `Fallback` a uno de):

- `StaticTextFallbackSettings` — superposición de texto con fuente, color y posición configurables
- `StaticImageFallbackSettings` — muestra una imagen estática (ruta, escala, opciones de relación de aspecto)
- `MediaBlockFallbackSettings` — reproduce un URI de respaldo

**Métodos de diagnóstico:**

- `GetStatus()` — devuelve el estado como cadena: `Stopped`, `Buffering`, `Retrying` o `Running` (`Not initialized` antes de iniciar la canalización)
- `GetStatistics()` — devuelve un diccionario con estadísticas de reintentos y almacenamiento en búfer: `NumRetry` y `NumFallbackRetry` (`ulong`), `BufferingPercent` y `FallbackBufferingPercent` (`int`), `LastRetryReason` y `LastFallbackRetryReason` (`int`: 0 ninguno, 1 error, 2 fin de flujo, 3 fallo de cambio de estado, 4 tiempo de espera agotado)
- `Unblock()` — desbloquea manualmente cuando `ManualUnblock` está habilitado

#### El pipeline de muestra

```mermaid
graph LR;
    FallbackSwitchSourceBlock -- Video --> VideoRendererBlock;
    FallbackSwitchSourceBlock -- Audio --> AudioRendererBlock;
```

#### Código de muestra

```csharp
var pipeline = new MediaBlocksPipeline();

// RTSPSourceSettings tiene constructor privado — constrúyelo vía el factory CreateAsync.
var mainSettings = await RTSPSourceSettings.CreateAsync(
    uri: new Uri("rtsp://camera.example.com/stream"),
    login: null,
    password: null,
    audioEnabled: true);

var fallbackSettings = new FallbackSwitchSettings
{
    Enabled = true,
    Fallback = new StaticTextFallbackSettings
    {
        Text = "Stream unavailable",
        BackgroundColor = SKColors.Black,
        TextColor = SKColors.White
    }
};

var source = new FallbackSwitchSourceBlock(mainSettings, fallbackSettings);

var videoRenderer = new VideoRendererBlock(pipeline, VideoView1);
pipeline.Connect(source.VideoOutput, videoRenderer.Input);

var audioRenderer = new AudioRendererBlock();
pipeline.Connect(source.AudioOutput, audioRenderer.Input);

await pipeline.StartAsync();
```

#### Plataformas

Windows, macOS, Linux, iOS, Android.

### Bloque Fuente de Video Virtual

VirtualVideoSourceBlock se usa para producir datos de video de prueba en una amplia variedad de formatos de video. El tipo de datos de prueba está controlado por los ajustes.

#### Ajustes

El `VirtualVideoSourceBlock` está configurado usando `VirtualVideoSourceSettings`. Propiedades clave:

- `Pattern` (`VirtualVideoSourcePattern` enum): Especifica el tipo de patrón de prueba a generar. Ver enum `VirtualVideoSourcePattern` abajo para patrones disponibles. Predeterminado `SMPTE`.
- `Width` (int): Ancho del video de salida (predeterminado 1280).
- `Height` (int): Altura del video de salida (predeterminado 720).
- `FrameRate` (`VideoFrameRate`): Tasa de frames del video de salida (predeterminado 30 fps).
- `Format` (`VideoFormatX` enum): Formato de píxel del video (predeterminado `RGB`).
- `ForegroundColor` (`SKColor`): Para patrones que usan un color de primer plano (ej. `SolidColor`), esta propiedad define eso (predeterminado `SKColors.White`).

Constructores:

- `VirtualVideoSourceSettings()`: Constructor predeterminado.
- `VirtualVideoSourceSettings(int width, int height, VideoFrameRate frameRate)`: Inicializa con dimensiones y tasa de frames especificadas.

##### Enum `VirtualVideoSourcePattern`

Define el patrón de prueba generado por `VirtualVideoSourceBlock`:

- `SMPTE` (0): Barras de color SMPTE 100%.
- `Snow` (1): Aleatorio (nieve de televisión).
- `Black` (2): 100% Negro.
- `White` (3): 100% Blanco.
- `Red` (4), `Green` (5), `Blue` (6): Colores sólidos.
- `Checkers1` (7) a `Checkers8` (10): Patrones de ajedrez con cuadrados de 1, 2, 4 u 8 píxeles.
- `Circular` (11): Patrón circular.
- `Blink` (12): Patrón parpadeante.
- `SMPTE75` (13): Barras de color SMPTE 75%.
- `ZonePlate` (14): Placa de zona.
- `Gamut` (15): Ajedreces de gamut.
- `ChromaZonePlate` (16): Placa de zona chroma.
- `SolidColor` (17): Un color sólido, definido por `ForegroundColor`.
- `Ball` (18): Bola moviéndose.
- `SMPTE100` (19): Alias para barras de color SMPTE 100%.
- `Bar` (20): Patrón de barra.
- `Pinwheel` (21): Patrón de molinete.
- `Spokes` (22): Patrón de radios.
- `Gradient` (23): Patrón de gradiente.
- `Colors` (24): Patrón de colores varios.
- `SMPTERP219` (25): Patrón de prueba SMPTE, conforme a RP 219.

#### Información del bloque

Nombre: VirtualVideoSourceBlock.

| Dirección del pin | Tipo de medio | Conteo de pines |
| --- | :---: | :---: |
| Salida de video | video sin comprimir | 1 |

#### El pipeline de muestra

```mermaid
graph LR;
    VirtualVideoSourceBlock-->VideoRendererBlock;
```

#### Código de muestra

```csharp
var pipeline = new MediaBlocksPipeline();

var audioSourceBlock = new VirtualAudioSourceBlock(new VirtualAudioSourceSettings());
var videoSourceBlock = new VirtualVideoSourceBlock(new VirtualVideoSourceSettings());
                      
var videoRenderer = new VideoRendererBlock(pipeline, VideoView1);
pipeline.Connect(videoSourceBlock.Output, videoRenderer.Input);

var audioRenderer = new AudioRendererBlock();
pipeline.Connect(audioSourceBlock.Output, audioRenderer.Input);

await pipeline.StartAsync();
```

#### Plataformas

Windows, macOS, Linux, iOS, Android.

### Bloque Fuente de Audio Virtual

VirtualAudioSourceBlock se usa para producir datos de audio de prueba en una amplia variedad de formatos de audio. El tipo de datos de prueba está controlado por los ajustes.

#### Ajustes

El `VirtualAudioSourceBlock` está configurado usando `VirtualAudioSourceSettings`. Propiedades clave:

- `Wave` (`VirtualAudioSourceSettingsWave` enum): Especifica el tipo de forma de onda de audio a generar. Ver enum `VirtualAudioSourceSettingsWave` abajo. Predeterminado `Sine`.
- `Format` (`AudioFormatX` enum): Formato de muestra de audio (predeterminado `S16LE`).
- `SampleRate` (int): Tasa de muestreo en Hz (predeterminado 48000).
- `Channels` (int): Número de canales de audio (predeterminado 2).
- `Volume` (double): Volumen de la señal de prueba (0.0 a 1.0, predeterminado 0.8).
- `Frequency` (double): Frecuencia de la señal de prueba en Hz (ej. para Sine wave, predeterminado 440).
- `IsLive` (bool): Indica si la fuente es en vivo (predeterminado `true`).
- `ApplyTickRamp` (bool): Aplicar rampa a muestras de tick (predeterminado `false`).
- `CanActivatePull` (bool): Puede activar en modo pull (predeterminado `false`).
- `CanActivatePush` (bool): Puede activar en modo push (predeterminado `true`).
- `MarkerTickPeriod` (uint): Hacer cada tick Nth un tick marcador (para wave `Ticks`, 0 = no marcador, predeterminado 0).
- `MarkerTickVolume` (double): Volumen de ticks marcador (predeterminado 1.0).
- `SamplesPerBuffer` (int): Número de muestras en cada buffer saliente (predeterminado 1024).
- `SinePeriodsPerTick` (uint): Número de períodos de onda sinusoidal en un tick (para wave `Ticks`, predeterminado 10).
- `TickInterval` (`TimeSpan`): Distancia entre inicio de tick actual y inicio del siguiente (predeterminado 1 segundo).
- `TimestampOffset` (`TimeSpan`): Un offset agregado a timestamps (predeterminado `TimeSpan.Zero`).

Constructor:

- `VirtualAudioSourceSettings(VirtualAudioSourceSettingsWave wave = VirtualAudioSourceSettingsWave.Ticks, int sampleRate = 48000, int channels = 2, AudioFormatX format = AudioFormatX.S16LE)`

##### Enum `VirtualAudioSourceSettingsWave`

Define la forma de onda para `VirtualAudioSourceBlock`:

- `Sine` (0): Onda sinusoidal.
- `Square` (1): Onda cuadrada.
- `Saw` (2): Onda diente de sierra.
- `Triangle` (3): Onda triangular.
- `Silence` (4): Silencio.
- `WhiteNoise` (5): Ruido blanco uniforme.
- `PinkNoise` (6): Ruido rosa.
- `SineTable` (7): Tabla sinusoidal.
- `Ticks` (8): Ticks periódicos.
- `GaussianNoise` (9): Ruido blanco gaussiano.
- `RedNoise` (10): Ruido rojo (Browniano).
- `BlueNoise` (11): Ruido azul.
- `VioletNoise` (12): Ruido violeta.

#### Información del bloque

Nombre: VirtualAudioSourceBlock.

| Dirección del pin | Tipo de medio | Conteo de pines |
| --- | :---: | :---: |
| Salida de audio | audio sin comprimir | 1 |

#### El pipeline de muestra

```mermaid
graph LR;
    VirtualAudioSourceBlock-->AudioRendererBlock;
```

#### Código de muestra

```csharp
var pipeline = new MediaBlocksPipeline();

var audioSourceBlock = new VirtualAudioSourceBlock(new VirtualAudioSourceSettings());
var videoSourceBlock = new VirtualVideoSourceBlock(new VirtualVideoSourceSettings());
                      
var videoRenderer = new VideoRendererBlock(pipeline, VideoView1);
pipeline.Connect(videoSourceBlock.Output, videoRenderer.Input);

var audioRenderer = new AudioRendererBlock();
pipeline.Connect(audioSourceBlock.Output, audioRenderer.Input);

await pipeline.StartAsync();
```

#### Plataformas

Windows, macOS, Linux, iOS, Android.

### Bloque Fuente Demuxer

El Bloque Fuente Demuxer se usa para demultiplexar archivos de medios locales en sus streams elementales (video, audio, subtítulos). Permite renderizado selectivo de estos streams.

#### Información del bloque

Nombre: DemuxerSourceBlock.

| Dirección del pin   | Tipo de medio         | Conteo de pines  |
|---------------------|:----------------------:|:----------------:|
| Salida de video     | Sin comprimir         | 0 o 1            |
| Salida de audio     | Sin comprimir         | 0 o 1+           |
| Salida de subtítulo | Sin comprimir         | 0 o 1+           |

#### El pipeline de muestra

```mermaid
graph LR;
    DemuxerSourceBlock -- Stream de Video --> VideoRendererBlock;
    DemuxerSourceBlock -- Stream de Audio --> AudioRendererBlock;
```

#### Código de muestra

```csharp
var pipeline = new MediaBlocksPipeline();

// Crear ajustes, asegurar de await CreateAsync
var demuxerSettings = await DemuxerSourceSettings.CreateAsync(
    "path/to/your/video.mp4", 
    renderVideo: true, 
    renderAudio: true, 
    renderSubtitle: false);

if (demuxerSettings == null)
{
    Console.WriteLine("Falló al inicializar ajustes de demuxer. Asegurar que el archivo existe y es legible.");
    return;
}

var demuxerSource = new DemuxerSourceBlock(demuxerSettings);

// Configurar renderizado de video si video está disponible y renderizado
if (demuxerSettings.RenderVideo && demuxerSource.VideoOutput != null)
{
    var videoRenderer = new VideoRendererBlock(pipeline, VideoView1); // Asumiendo VideoView1 es su control de visualización
    pipeline.Connect(demuxerSource.VideoOutput, videoRenderer.Input);
}

// Configurar renderizado de audio si audio está disponible y renderizado
if (demuxerSettings.RenderAudio && demuxerSource.AudioOutput != null)
{
    var audioRenderer = new AudioRendererBlock();
    pipeline.Connect(demuxerSource.AudioOutput, audioRenderer.Input);
}

// Iniciar pipeline
await pipeline.StartAsync();
```

#### Aplicaciones de muestra

- No hay enlace de aplicación de muestra específico, pero puede usarse en escenarios tipo reproductor.

#### Plataformas

Windows, macOS, Linux, iOS, Android.

### Bloque Fuente de Imagen Video

El Bloque Fuente de Imagen Video genera un stream de video desde un archivo de imagen estático (ej. JPG, PNG). Repite la salida de la imagen como frames de video según la tasa de frames especificada.

#### Información del bloque

Nombre: ImageVideoSourceBlock.

| Dirección del pin | Tipo de medio         | Conteo de pines |
|-------------------|:----------------------:|:---------------:|
| Salida de video   | Video sin comprimir   | 1               |

#### El pipeline de muestra

```mermaid
graph LR;
    ImageVideoSourceBlock-->VideoRendererBlock;
```

#### Código de muestra

```csharp
var pipeline = new MediaBlocksPipeline();

// Crear ajustes de fuente de imagen video
var imageSourceSettings = new ImageVideoSourceSettings("path/to/your/image.jpg"); // Reemplazar con su ruta de imagen
imageSourceSettings.FrameRate = new VideoFrameRate(10); // Presentar 10 frames por segundo
imageSourceSettings.IsLive = true; // Tratar como fuente en vivo (opcional)
// imageSourceSettings.NumBuffers = 100; // Opcional: salida solo 100 frames luego detener

var imageSource = new ImageVideoSourceBlock(imageSourceSettings);

// Crear renderizador de video
var videoRenderer = new VideoRendererBlock(pipeline, VideoView1); // Asumiendo VideoView1 es su control de visualización

// Conectar bloques
pipeline.Connect(imageSource.Output, videoRenderer.Input);

// Iniciar pipeline
await pipeline.StartAsync();
```

#### Comentarios

GStreamer decodifica los archivos PNG y JPEG. Cualquier otro formato que SkiaSharp decodifica (BMP, GIF, ICO, WebP, WBMP y otros) se convierte a PNG con SkiaSharp al construir el bloque. Un GIF animado reproduce su animación; cualquier otra imagen, incluido un WebP animado, muestra su primer fotograma. Un formato para el que SkiaSharp no tiene códec, como HEIF o AVIF, hace que el constructor de `ImageVideoSourceSettings` lance una `InvalidOperationException`. El constructor no decodifica la imagen, así que un archivo dañado con un encabezado válido se notifica más tarde, como un error del pipeline al iniciarlo.

#### Plataformas

Windows, macOS, Linux, iOS, Android.

### Bloque Fuente de Superposición de Texto

El `TextOverlaySourceBlock` genera un stream de video que muestra texto configurable sobre un fondo sólido. Utiliza los elementos GStreamer `videotestsrc` y `textoverlay` internamente. Este bloque es útil como fuente de marcador de posición o de respaldo — por ejemplo, mostrando "Sin Señal" cuando una cámara principal no está disponible.

#### Información del bloque

Nombre: TextOverlaySourceBlock.

| Dirección del pin | Tipo de medio | Conteo de pines |
| --- | :---: | :---: |
| Salida de video | Video sin comprimir | 1 |

#### Configuración

El bloque se configura mediante `StaticTextFallbackSettings`:

| Propiedad | Tipo | Predeterminado | Descripción |
| --- | --- | :---: | --- |
| `Text` | `string` | `"Source Unavailable"` | Texto a mostrar |
| `FontFamily` | `string` | `"Arial"` | Nombre de la familia de fuentes |
| `FontSize` | `float` | `24` | Tamaño de fuente en puntos, escalado con el ancho del fotograma respecto a 640 píxeles. En Windows los puntos se convierten a píxeles con los DPI que Windows comunica a la aplicación, por lo que en una aplicación compatible con DPI el texto es más grande con un escalado de pantalla superior al 100 % |
| `FontStyle` | `FontStyle` | `Normal` | Estilo de fuente (Normal, Italic, Oblique) |
| `TextColor` | `SKColor` | Blanco | Color del texto |
| `BackgroundColor` | `SKColor` | Negro | Color de relleno del fondo |
| `Position` | `SKPoint` | `(0.5, 0.5)` | Con `CenterAlign`, el punto del fotograma en el que se centra el texto (proporciones 0–1); cerca de un borde, el texto se mantiene dentro del fotograma. Sin él, la ubicación del texto en el fotograma: `0` pegado a la izquierda/arriba, `0.5` centrado, `1` pegado a la derecha/abajo. Los valores fuera de 0–1 se limitan a ese rango |
| `CenterAlign` | `bool` | `true` | Centra el texto en `Position`; si no, `Position` alinea el texto dentro del fotograma |

#### El pipeline de muestra

```mermaid
graph LR;
    TextOverlaySourceBlock-->VideoRendererBlock;
```

#### Código de muestra

```csharp
var pipeline = new MediaBlocksPipeline();

var settings = new StaticTextFallbackSettings
{
    Text = "Sin Señal",
    FontSize = 36,
    TextColor = SKColors.White,
    BackgroundColor = SKColors.Black
};

var textSource = new TextOverlaySourceBlock(settings);

var videoRenderer = new VideoRendererBlock(pipeline, VideoView1);
pipeline.Connect(textSource.Output, videoRenderer.Input);

await pipeline.StartAsync();
```

#### Plataformas

Windows, macOS, Linux, iOS, Android.

### Bloque Fuente Mezclador de Video

El `VideoMixerSourceBlock` compone múltiples fuentes de video en un único stream de salida. Cada entrada se coloca en un rectángulo configurable sobre el lienzo de salida. Durante la reproducción, el bloque admite reposicionamiento en vivo, fundidos de opacidad y eliminación de clave de color por entrada.

El backend del mezclador se controla mediante `VideoMixerType`: CPU (predeterminado), OpenGL o Direct3D 11. OpenGL requiere una GPU con soporte de shaders: en una máquina virtual con un adaptador de pantalla básico o en un servidor sin GPU, el inicio del pipeline, de `VideoCaptureCoreX` o de `MediaPlayerCoreX` devuelve `false` y `OnError` indica el motivo; utilice allí `VideoMixerType.CPU`.

#### Información del bloque

Nombre: VideoMixerSourceBlock.

| Dirección del pin | Tipo de medio | Conteo de pines |
| --- | :---: | :---: |
| Salida de video | Video sin comprimir | 1 |

#### Configuración (`VideoMixerSourceSettings`)

| Propiedad | Tipo | Predeterminado | Descripción |
| --- | --- | :---: | --- |
| `Width` | `int` | `1920` | Ancho del lienzo de salida en píxeles |
| `Height` | `int` | `1080` | Alto del lienzo de salida en píxeles |
| `FrameRate` | `VideoFrameRate` | `FPS_30` | Velocidad de fotogramas de salida |
| `MixerType` | `VideoMixerType` | `CPU` | Backend de renderizado (CPU, OpenGL, D3D11) |

Use `settings.Add(source, rect)` o `settings.Add(source, left, top, width, height)` para registrar cada fuente de entrada y su rectángulo delimitador en el lienzo.

#### Control en tiempo real

El bloque implementa `IVideoMixerControl` para actualizaciones en vivo:

- `Input_Move(id, rect, duration, startAlpha, endAlpha)` — animar posición y opacidad
- `Input_Update(stream)` — actualizar propiedades del stream
- `Input_UpdateChromaKeySettings(id, settings)` — cambiar clave de color
- `StartFadeIn(id, duration)` / `StartFadeOut(id, duration)` — controles de fundido
- `Input_List()` — enumerar todos los streams de entrada

#### El pipeline de muestra

```mermaid
graph LR;
    Source1-->VideoMixerSourceBlock;
    Source2-->VideoMixerSourceBlock;
    VideoMixerSourceBlock-->VideoRendererBlock;
```

#### Código de muestra

```csharp
var pipeline = new MediaBlocksPipeline();

var settings = new VideoMixerSourceSettings(1920, 1080, VideoFrameRate.FPS_30);

// Agregar una fuente de archivo en la mitad izquierda. Add recibe la CONFIGURACIÓN de la
// fuente, no bloques: el mezclador crea por sí mismo el bloque de cada entrada.
// Rect es (left, top, right, bottom), así que la mitad derecha termina en 1920, no en su ancho.
settings.Add(await UniversalSourceSettings.CreateAsync("source1.mp4"), new Rect(0, 0, 960, 1080));

// Agregar una cámara web en la mitad derecha
settings.Add(videoSourceSettings, new Rect(960, 0, 1920, 1080));

var mixer = new VideoMixerSourceBlock(pipeline, settings);

var videoRenderer = new VideoRendererBlock(pipeline, VideoView1);
pipeline.Connect(mixer.Output, videoRenderer.Input);

await pipeline.StartAsync();
```

#### Disponibilidad

`VideoMixerSourceBlock.IsAvailable()` devuelve `true` si los elementos GStreamer de compositor necesarios están disponibles.

#### Plataformas

Windows, macOS, Linux, iOS, Android.

### Bloque Fuente WebView2

El `WebView2SourceBlock` renderiza una superficie del navegador Microsoft Edge WebView2 como una fuente de video en vivo. Es útil para capturar páginas web, superposiciones HTML, paneles de control o contenido interactivo como un stream de video. Solo para Windows — requiere el runtime de Microsoft Edge WebView2 y el plugin `webview2` de GStreamer.

#### Información del bloque

Nombre: WebView2SourceBlock.

| Dirección del pin | Tipo de medio | Conteo de pines |
| --- | :---: | :---: |
| Salida de video | Video sin comprimir | 1 |

#### Configuración (WebView2SourceSettings)

| Propiedad | Tipo | Predeterminado | Descripción |
| --- | --- | :---: | --- |
| `Location` | `string` | `"about:blank"` | URL a mostrar. |
| `JavaScript` | `string` | `null` | JavaScript a ejecutar cuando se completa la navegación. |
| `Adapter` | `int` | `-1` | Índice del adaptador DXGI (`-1` para cualquier dispositivo). |
| `ProcessingDeadline` | `ulong` | `20000000` | Tiempo máximo de procesamiento para un búfer, en nanosegundos. |
| `UserDataFolder` | `string` | `null` | Ruta absoluta a la carpeta de datos de usuario de WebView2. `null`: `<exe>.WebView2` junto al ejecutable de la aplicación o, si no se puede escribir en esa carpeta (una aplicación en Program Files), una carpeta dentro de `%LocalAppData%\VisioForge\WebView2`. Una aplicación empaquetada (MSIX) usa la carpeta `LocalState` de su paquete. |

#### El pipeline de muestra

```mermaid
graph LR;
    WebView2SourceBlock-->VideoRendererBlock;
```

#### Código de muestra

```csharp
// crear pipeline
var pipeline = new MediaBlocksPipeline();

// crear ajustes de la fuente (pasar la URL a través del constructor)
var settings = new WebView2SourceSettings("https://www.visioforge.com/");

// crear bloque fuente
var webViewSource = new WebView2SourceBlock(settings);

// crear bloque renderizador de video y conectarlo al bloque fuente
var videoRenderer = new VideoRendererBlock(pipeline, VideoView1);
pipeline.Connect(webViewSource.Output, videoRenderer.Input);

// ejecutar pipeline
await pipeline.StartAsync();
```

#### Disponibilidad

`WebView2SourceBlock.IsAvailable()` devuelve `true` si el plugin `webview2` de GStreamer está instalado.

#### Plataformas

Windows.

## Bloques Fuente Push

Los bloques fuente Push permiten alimentar datos de medios (video, audio, imágenes JPEG, o datos genéricos) directamente en el pipeline de Media Blocks desde código de aplicación. Esto es útil cuando sus medios provienen de una fuente personalizada, como un dispositivo de captura propietario, un stream de red no soportado por bloques incorporados, o contenido generado proceduralmente.

El comportamiento de fuentes push está generalmente controlado por ajustes comunes disponibles a través de la interfaz `IPushSourceSettings`, implementada por clases de ajustes de fuente push específicas:

- `IsLive` (bool): Indica si la fuente es en vivo. Predeterminados varían por tipo (ej. `true` para audio/video).
- `DoTimestamp` (bool): Si `true`, el bloque intentará generar timestamps para los datos empujados.
- `StreamType` (`PushSourceStreamType` enum: `Stream` o `SeekableStream`): Define las características del stream.
- `PushFormat` (`PushSourceFormat` enum: `Bytes`, `Time`, `Default`, `Automatic`): Controla cómo se empujan los datos (ej. basado en conteo de bytes o tiempo).
- `BlockPushData` (bool): Si `true`, la operación push bloqueará hasta que los datos sean consumidos por el pipeline.

El tipo específico de fuente push está determinado por el enum `PushSourceType`: `Video`, `Audio`, `Data`, `JPEG`.

### Bloque Fuente Push de Video

Permite empujar frames de video raw en el pipeline.

#### Información del bloque

Nombre: PushVideoSourceBlock.

| Dirección del pin | Tipo de medio         | Conteo de pines |
|-------------------|:----------------------:|:---------------:|
| Salida de video   | Video sin comprimir   | 1               |

#### Ajustes

Configurado usando `PushVideoSourceSettings`:

- `Width` (int): Ancho de los frames de video.
- `Height` (int): Altura de los frames de video.
- `FrameRate` (`VideoFrameRate`): Tasa de frames del video.
- `Format` (`VideoFormatX` enum): Formato de píxel de los frames de video (ej. `RGB`, `NV12`, `I420`).
- Hereda ajustes push comunes como `IsLive` (predeterminado `true`), `DoTimestamp`, `StreamType`, `PushFormat`, `BlockPushData`.

Constructor: `PushVideoSourceSettings(int width, int height, VideoFrameRate frameRate, VideoFormatX format = VideoFormatX.RGB)`

#### El pipeline de muestra

```mermaid
graph LR;
    PushVideoSourceBlock-->VideoEncoderBlock-->MP4SinkBlock;
    PushVideoSourceBlock-->VideoRendererBlock;
```

#### Código de muestra

```csharp
var pipeline = new MediaBlocksPipeline();

// Configurar fuente push de video
var videoPushSettings = new PushVideoSourceSettings(
    width: 640, 
    height: 480, 
    frameRate: new VideoFrameRate(30), 
    format: VideoFormatX.RGB);
// videoPushSettings.IsLive = true; // Predeterminado

var videoPushSource = new PushVideoSourceBlock(videoPushSettings);

var videoRenderer = new VideoRendererBlock(pipeline, VideoView1);
pipeline.Connect(videoPushSource.Output, videoRenderer.Input);

await pipeline.StartAsync();

// Empuje fotogramas desde su aplicación:
// var frame = new VideoFrameX(pixels, width, height, stride, VideoFormatX.RGB);
// videoPushSource.PushFrame(frame);
// frame.Free(); // Liberar la memoria asignada por este constructor
// videoPushSource.ClearQueue(); // Limpiar fotogramas en búfer si es necesario
```

`PushFrame` no conserva ninguna referencia al fotograma, por lo que puede reutilizarlo o liberarlo en cuanto termine la llamada. Libere un fotograma cuya memoria se asigna para usted (constructor con matriz, `Alloc`, `Clone`); de lo contrario, provoca una fuga de memoria. El fotograma deja de poder usarse después. Un fotograma que envuelve un búfer que pertenece a usted o al SDK, por ejemplo de un constructor `IntPtr` o de un evento `OnVideoFrameBuffer`, no necesita `Free()`: ahí no libera nada, y el búfer lo libera su propietario.

#### Plataformas

Windows, macOS, Linux, iOS, Android.

### Bloque Fuente Push de Audio

Permite empujar muestras de audio raw en el pipeline.

#### Información del bloque

Nombre: PushAudioSourceBlock.

| Dirección del pin | Tipo de medio         | Conteo de pines |
|-------------------|:----------------------:|:---------------:|
| Salida de audio   | Audio sin comprimir   | 1               |

#### Ajustes

Configurado usando `PushAudioSourceSettings`:

- `SampleRate` (int): Tasa de muestreo del audio (ej. 44100, 48000).
- `Channels` (int): Número de canales de audio (ej. 1 para mono, 2 para estéreo).
- `Format` (`AudioFormatX` enum): Formato de las muestras de audio (ej. `S16LE` para PCM signed 16-bit little-endian).
- Hereda ajustes push comunes como `IsLive` (predeterminado `true`), `DoTimestamp`, `StreamType`, `PushFormat`, `BlockPushData`.

Constructor: `PushAudioSourceSettings(bool isLive = true, int sampleRate = 48000, int channels = 2, AudioFormatX format = AudioFormatX.S16LE)`

#### El pipeline de muestra

```mermaid
graph LR;
    PushAudioSourceBlock-->AudioEncoderBlock-->MP4SinkBlock;
    PushAudioSourceBlock-->AudioRendererBlock;
```

#### Código de muestra

```csharp
var pipeline = new MediaBlocksPipeline();

// Configurar fuente push de audio
var audioPushSettings = new PushAudioSourceSettings(
    isLive: true, 
    sampleRate: 44100, 
    channels: 2, 
    format: AudioFormatX.S16LE);

var audioPushSource = new PushAudioSourceBlock(audioPushSettings);

var audioRenderer = new AudioRendererBlock();
pipeline.Connect(audioPushSource.Output, audioRenderer.Input);

await pipeline.StartAsync();

// Empuje datos de audio desde su aplicación:
// var frame = new AudioFrame(...);
// audioPushSource.PushData(frame);
// O bytes raw: audioPushSource.PushData(audioData, audioData.Length);
```

#### Plataformas

Windows, macOS, Linux, iOS, Android.

### Bloque Fuente Push de Datos

Permite empujar datos de bytes genéricos en el pipeline. La interpretación de estos datos depende de las `Caps` (capacidades) especificadas.

#### Información del bloque

Nombre: `PushSourceBlock` (configurado para datos).

| Dirección del pin | Tipo de medio | Conteo de pines |
|-------------------|:-------------:|:---------------:|
| Salida de datos   | Personalizado  | 1               |

#### Ajustes

Configurado usando `PushDataSourceSettings`:

- `Caps` (`Gst.Caps`): String de capacidades GStreamer describiendo el formato de datos (ej. "video/x-h264, stream-format=byte-stream"). Esto es crucial para que bloques downstream entiendan los datos.
- `PadMediaType` (`MediaBlockPadMediaType` enum): Especifica el tipo del pad de salida (ej. `Video`, `Audio`, `Data`, `Auto`).
- Hereda ajustes push comunes como `IsLive`, `DoTimestamp`, `StreamType`, `PushFormat`, `BlockPushData`.

#### El pipeline de muestra

```mermaid
graph LR;
    PushDataSourceBlock-->ParserOrDecoder-->Renderer;
```

Ejemplo: Empujando stream byte Annex B H.264

```mermaid
graph LR;
    PushDataSourceBlock-->H264ParseBlock-->H264DecoderBlock-->VideoRendererBlock;
```

#### Código de muestra

```csharp
var pipeline = new MediaBlocksPipeline();

// Configurar fuente push de datos para stream byte H.264
var dataPushSettings = new PushDataSourceSettings();
dataPushSettings.Caps = new Gst.Caps("video/x-h264, stream-format=byte-stream");
dataPushSettings.PadMediaType = MediaBlockPadMediaType.Video;
// dataPushSettings.IsLive = true; // Establecer si en vivo

var dataPushSource = new PushSourceBlock(dataPushSettings);

// Ejemplo: Decodificar y renderizar stream H.264
var h264Parser = new H264ParseBlock();
var h264Decoder = new H264DecoderBlock(); // Decodificador H.264 (auto-selecciona un IH264DecoderSettings concreto)
var videoRenderer = new VideoRendererBlock(pipeline, VideoView1);

pipeline.Connect(dataPushSource.Output, h264Parser.Input);
pipeline.Connect(h264Parser.Output, h264Decoder.Input);
pipeline.Connect(h264Decoder.Output, videoRenderer.Input);

// Iniciar pipeline
await pipeline.StartAsync();

// En un hilo o tarea separada, empujar datos NALU H.264:
// byte[] naluData = ... ; // Sus datos NALU H.264
// dataPushSource.PushFrame(naluData);
```

#### Plataformas

Windows, macOS, Linux, iOS, Android.

### Bloque Fuente Push JPEG

Permite empujar imágenes JPEG individuales, que luego se emiten como un stream de video.

#### Información del bloque

Nombre: `PushSourceBlock` (configurado para JPEG).

| Dirección del pin | Tipo de medio         | Conteo de pines |
|-------------------|:----------------------:|:---------------:|
| Salida de video   | Video sin comprimir   | 1               |

#### Ajustes

Configurado usando `PushJPEGSourceSettings`:

- `Width` (int): Ancho de las imágenes JPEG decodificadas.
- `Height` (int): Altura de las imágenes JPEG decodificadas.
- `FrameRate` (`VideoFrameRate`): La tasa de frames a la que las imágenes JPEG serán presentadas como un stream de video.
- Hereda ajustes push comunes como `IsLive` (predeterminado `true`), `DoTimestamp`, `StreamType`, `PushFormat`, `BlockPushData`.

Constructor: `PushJPEGSourceSettings(int width, int height, VideoFrameRate frameRate)`

#### El pipeline de muestra

```mermaid
graph LR;
    PushJPEGSourceBlock-->VideoRendererBlock;
    PushJPEGSourceBlock-->VideoEncoderBlock-->MP4SinkBlock;
```

#### Código de muestra

```csharp
var pipeline = new MediaBlocksPipeline();

// Configurar fuente push JPEG
var jpegPushSettings = new PushJPEGSourceSettings(
    width: 1280, 
    height: 720, 
    frameRate: new VideoFrameRate(10)); // Presentar JPEGs como video de 10 FPS

var jpegPushSource = new PushSourceBlock(jpegPushSettings);

// Ejemplo: Renderizar el stream de video desde JPEGs
var videoRenderer = new VideoRendererBlock(pipeline, VideoView1);
pipeline.Connect(jpegPushSource.Output, videoRenderer.Input);

// Iniciar pipeline
await pipeline.StartAsync();

// En un hilo o tarea separada, empujar datos de imagen JPEG:
// byte[] jpegImageData = File.ReadAllBytes("image.jpg");
// jpegPushSource.PushFrame(jpegImageData); 
// Llamar PushFrame para cada nueva imagen JPEG.
```

#### Plataformas

Windows, macOS, Linux, iOS, Android.

### Bloque Fuente Push H264

El bloque Fuente Push H264 permite enviar datos H.264 codificados sin procesar directamente a un pipeline de Media Blocks para decodificación y renderizado. Envuelve un elemento `appsrc` de GStreamer configurado para entrada en byte-stream H.264.

Este bloque está diseñado para escenarios en los que recibe datos H.264 codificados sin procesar desde una fuente externa (como un callback RTSP, un transporte de red personalizado o un lector de archivos) y necesita decodificarlos y mostrarlos. Gestiona automáticamente:

- **Conversión AVC a byte-stream**: RTSP y muchas otras fuentes entregan H.264 en formato AVC (unidades NAL con prefijo de longitud de 4 bytes). El bloque convierte automáticamente a formato Annex B byte-stream (start codes) que espera el parser H.264 de GStreamer.
- **Rebase de PTS**: las marcas de tiempo de presentación de fuentes externas (p. ej., cámaras RTSP) están en la base de tiempo de la fuente, que puede estar lejos de cero. El bloque rebasa todas las marcas de tiempo respecto al primer cuadro para que el reloj del pipeline empiece cerca de cero, evitando retrasos en la visualización.

#### Información del bloque

Nombre: H264PushSourceBlock.

| Dirección del pin | Tipo de medio | Conteo de pines |
| --- | :---: | :---: |
| Salida de video | H.264 codificado (byte-stream) | 1 |

#### Propiedades

- `DoTimestamp` (bool): cuando es `true`, el appsrc autogenera marcas de tiempo usando el reloj del pipeline (latencia mínima, pero rompe la sincronía A/V). Cuando es `false` (predeterminado), se usa el PTS proporcionado a `PushData()` tras el rebase. Debe configurarse antes de iniciar el pipeline.
- `InputFormat` (`H264InputFormat`): formato de los datos empujados: `Auto` (predeterminado), `AVC` (unidades NAL con prefijo de longitud de 4 bytes, convertidas a byte-stream) o `ByteStream` (códigos de inicio Annex B, se empujan sin cambios). `Auto` detecta el formato a partir del primer búfer que no deja dudas y lo mantiene hasta que se detiene el pipeline. Una sola unidad NAL tras un código de inicio de 3 bytes también puede leerse como AVC, y un AVC con bytes después de su última unidad NAL, como byte-stream, por lo que conviene que establezca el formato de forma explícita cuando conozca su fuente.

#### Métodos

- `PushData(byte[] data, int length, TimeSpan timestamp)`: envía datos H.264 codificados con una marca de tiempo de presentación. Gestiona la conversión AVC a byte-stream y el rebase de PTS automáticamente. Devuelve el estado `FlowReturn`.
- `PushData(byte[] data, int length)`: envía datos H.264 sin marca de tiempo (usa `TimeSpan.Zero`).
- `SendEOS()`: señala el fin del stream al pipeline.

#### El pipeline de muestra

El pipeline típico conecta H264PushSourceBlock a través de un parser y un decodificador a un renderizador de video:

```mermaid
graph LR;
    H264PushSourceBlock-->H264ParseBlock;
    H264ParseBlock-->H264DecoderBlock;
    H264DecoderBlock-->VideoRendererBlock;
```

#### Arquitectura de dos pipelines con callback RTSP

Un caso de uso habitual es el patrón de dos pipelines: un pipeline captura H.264 sin procesar de una cámara RTSP y un segundo pipeline lo decodifica y lo muestra. Esto da acceso a los bytes codificados sin procesar entre la captura y la decodificación.

```mermaid
graph LR;
    subgraph "Pipeline 1 - Grabber"
        RTSPRAWSourceBlock-->BufferSinkBlock;
    end
    subgraph "Pipeline 2 - Player"
        H264PushSourceBlock-->H264ParseBlock;
        H264ParseBlock-->H264DecoderBlock;
        H264DecoderBlock-->VideoRendererBlock;
    end
    BufferSinkBlock-.PushData callback.->H264PushSourceBlock;
```

#### Código de muestra

```csharp
// === Pipeline 2: Player (decodificar y renderizar) ===
var playerPipeline = new MediaBlocksPipeline();

// Crear la fuente push H264 — aquí se inyectarán los datos H.264 sin procesar
var h264Source = new H264PushSourceBlock();

// Crear parser, decodificador y renderizador
var h264Parser = new H264ParseBlock();
var h264Decoder = new H264DecoderBlock(new FFMPEGH264DecoderSettings());
var videoRenderer = new VideoRendererBlock(playerPipeline, VideoView1);

// Conectar: push source -> parser -> decoder -> renderer
playerPipeline.Connect(h264Source.Output, h264Parser.Input);
playerPipeline.Connect(h264Parser.Output, h264Decoder.Input);
playerPipeline.Connect(h264Decoder.Output, videoRenderer.Input);

// Preload del pipeline player (crea elementos pero queda en estado PAUSED)
await playerPipeline.StartAsync(onlyPreload: true);

// === Pipeline 1: Grabber (captura RTSP) ===
var grabberPipeline = new MediaBlocksPipeline();

var rtspSettings = await RTSPRAWSourceSettings.CreateAsync(
    new Uri("rtsp://admin:password@192.168.1.64:554/stream"),
    "admin", "password");
rtspSettings.Latency = 50;

var rtspSource = new RTSPRAWSourceBlock(rtspSettings);
var bufferSink = new BufferSinkBlock();

// Cablear el callback para enviar datos H.264 sin procesar al pipeline player
bufferSink.OnDataFrameBuffer += (sender, args) =>
{
    // Copiar datos H.264 sin procesar desde memoria no administrada
    var data = new byte[args.Size];
    System.Runtime.InteropServices.Marshal.Copy(args.Data, data, 0, args.Size);

    // Enviar al pipeline player (la conversión AVC a byte-stream es automática)
    h264Source.PushData(data, args.Size, args.Timestamp);
};

grabberPipeline.Connect(rtspSource.Output, bufferSink.Input);

// Iniciar el grabber (inicia la conexión RTSP y la entrega de cuadros H.264)
await grabberPipeline.StartAsync();

// Esperar a que lleguen datos iniciales y luego reanudar el player
await Task.Delay(1000);
await playerPipeline.ResumeAsync();
```

#### Secuencia de inicio del pipeline

El orden de arranque es crítico para streaming en vivo con dos pipelines:

1. **Crear y conectar** los bloques del pipeline player.
2. **Preload** del pipeline player (`StartAsync(onlyPreload: true)`) — transiciona a PAUSED, crea los elementos GStreamer y enlaza los pads.
3. **Crear e iniciar** el pipeline grabber — se establece la conexión RTSP, llegan los cuadros H.264 por el callback.
4. **Enviar datos** al pipeline player pausado — `h264parse` acumula los sets de parámetros SPS/PPS.
5. **Reanudar** el pipeline player (`ResumeAsync()`) — transiciona a PLAYING, el decodificador empieza a producir cuadros.

#### Formato AVC frente a byte-stream

Las fuentes RTSP suelen entregar H.264 en formato AVC, donde cada unidad NAL lleva un prefijo de longitud big-endian de 4 bytes:

```text
AVC:         [00 00 00 17][datos NAL...][00 00 1C CC][datos NAL...]
              length=23                  length=7372
```

`h264parse` de GStreamer espera el formato Annex B byte-stream con start codes:

```text
Byte-stream: [00 00 00 01][datos NAL...][00 00 00 01][datos NAL...]
              start code                 start code
```

El método `PushData()` convierte AVC a byte-stream automáticamente y en el sitio (ambos usan prefijos de 4 bytes, así que no se necesita reasignar el búfer). Los datos ya en formato byte-stream se detectan y se pasan sin cambios.

#### Aplicaciones de muestra

- [RTSP RAW Camera H264 Callback Demo (WPF)](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Blocks%20SDK/WPF/CSharp/RTSP%20RAW%20Camera%20With%20H264%20Callback%20Sample)

#### Plataformas

Windows, macOS, Linux.

## Bloques Fuente de Plataforma Apple

### Bloque Fuente de Video iOS

IOSVideoSourceBlock proporciona captura de video desde la cámara del dispositivo en plataformas iOS. Está disponible solo en iOS (no en macOS Catalyst).

#### Información del bloque

Nombre: IOSVideoSourceBlock.

| Dirección del pin | Tipo de medio         | Conteo de pines |
|-------------------|:----------------------:|:---------------:|
| Salida de video   | Video sin comprimir   | 1               |

#### Enumerar dispositivos disponibles

Use `DeviceEnumerator.Shared.VideoSourcesAsync()` para obtener una lista de dispositivos de video disponibles en iOS. Cada dispositivo está representado por un objeto `VideoCaptureDeviceInfo`.

#### El pipeline de muestra

```mermaid
graph LR;
    IOSVideoSourceBlock-->VideoRendererBlock;
```

#### Código de muestra

```csharp
// crear pipeline
var pipeline = new MediaBlocksPipeline();

// seleccionar el primer dispositivo de video disponible
var device = (await DeviceEnumerator.Shared.VideoSourcesAsync())[0];
VideoCaptureDeviceSourceSettings videoSourceSettings = null;
if (device != null)
{
    var formatItem = device.VideoFormats[0];
    if (formatItem != null)
    {
        videoSourceSettings = new VideoCaptureDeviceSourceSettings(device)
        {
            Format = formatItem.ToFormat()
        };
        if (formatItem.FrameRateList.Count > 0)
        {
            videoSourceSettings.Format.FrameRate = formatItem.FrameRateList[0];
        }
    }
}

// crear bloque fuente de video iOS
var videoSource = new IOSVideoSourceBlock(videoSourceSettings);

// crear bloque renderizador de video
var videoRenderer = new VideoRendererBlock(pipeline, VideoView1);

// conectar bloques
pipeline.Connect(videoSource.Output, videoRenderer.Input);

// iniciar pipeline
await pipeline.StartAsync();
```

#### Plataformas

iOS (no disponible en macOS Catalyst)

---

### Bloque Fuente de Audio macOS

SystemAudioSourceBlock, configurado con `OSXAudioSourceSettings`, proporciona captura de audio desde dispositivos de entrada en plataformas macOS.

#### Información del bloque

Nombre: SystemAudioSourceBlock.

| Dirección del pin | Tipo de medio         | Conteo de pines |
|-------------------|:----------------------:|:---------------:|
| Salida de audio   | Audio sin comprimir   | 1               |

#### Enumerar dispositivos disponibles

Use `DeviceEnumerator.Shared.AudioSourcesAsync()` para obtener una lista de dispositivos de audio disponibles en macOS. Cada dispositivo está representado por un objeto `AudioCaptureDeviceInfo`.

#### El pipeline de muestra

```mermaid
graph LR;
    SystemAudioSourceBlock-->AudioRendererBlock;
```

#### Código de muestra

```csharp
// crear pipeline
var pipeline = new MediaBlocksPipeline();

// seleccionar el primer dispositivo de audio disponible
var devices = await DeviceEnumerator.Shared.AudioSourcesAsync();
var device = devices.Length > 0 ? devices[0] : null;
OSXAudioSourceSettings audioSourceSettings = null;
if (device != null)
{
    // el constructor de dispositivo registra el unique-id estable de CoreAudio y el formato enumerado
    audioSourceSettings = new OSXAudioSourceSettings(device);
}

// crear bloque fuente de audio macOS
var audioSource = new SystemAudioSourceBlock(audioSourceSettings);

// crear bloque renderizador de audio
var audioRenderer = new AudioRendererBlock();

// conectar bloques
pipeline.Connect(audioSource.Output, audioRenderer.Input);

// iniciar pipeline
await pipeline.StartAsync();
```

#### Plataformas

macOS (no disponible en iOS)

---

### Blu-Ray Source Block

El `BluRaySourceBlock` lee flujos de video, audio y subtítulos opcionales desde un disco Blu-Ray o una carpeta de imagen de disco Blu-Ray decodificando el flujo `.m2ts` del disco con el elemento GStreamer `decodebin3`.

#### Información del bloque

Nombre: BluRaySourceBlock.

| Dirección del pin | Tipo de medio | Conteo de pines |
| --- | :---: | :---: |
| Salida video | Video sin comprimir | 0 o 1 |
| Salida audio | Audio sin comprimir | 0 o 1 |
| Salida subtítulo | Subtítulo | 0 o 1 |

#### Configuración

| Propiedad | Tipo | Predeterminado | Descripción |
| --- | --- | :---: | --- |
| `Location` | `string` | requerido | Ruta al dispositivo Blu-Ray o carpeta de imagen de disco |
| `Title` | `int` | `-1` | Título a reproducir (−1 = título principal) |
| `RenderVideo` | `bool` | `true` | Habilitar salida de video |
| `RenderAudio` | `bool` | `true` | Habilitar salida de audio |
| `RenderSubtitle` | `bool` | `false` | Habilitar salida de subtítulos (no recibe datos: los subtítulos PGS no se entregan) |
| `AudioStream` | `int` | `-1` | Índice del flujo de audio (−1 = predeterminado) |
| `SubtitleStream` | `int` | `-1` | Índice del flujo de subtítulos (−1 = predeterminado; sin efecto, los subtítulos PGS no se entregan) |

#### El pipeline de muestra

```mermaid
graph LR;
    BluRaySourceBlock -- Video --> VideoRendererBlock;
    BluRaySourceBlock -- Audio --> AudioRendererBlock;
```

#### Código de muestra

```csharp
var pipeline = new MediaBlocksPipeline();

var settings = new BluRaySourceSettings("/dev/sr0")
{
    Title = -1,
    RenderVideo = true,
    RenderAudio = true
};

var source = new BluRaySourceBlock(settings);

var videoRenderer = new VideoRendererBlock(pipeline, VideoView1);
pipeline.Connect(source.VideoOutput, videoRenderer.Input);

var audioRenderer = new AudioRendererBlock();
pipeline.Connect(source.AudioOutput, audioRenderer.Input);

await pipeline.StartAsync();
```

#### Disponibilidad

```csharp
bool available = BluRaySourceBlock.IsAvailable();
```

#### Plataformas

Windows, macOS, Linux.

---

### DVB Source Block

El `DVBSourceBlock` captura un flujo de televisión digital en vivo desde un adaptador DVB (DVB-T, DVB-C, DVB-S, DVB-S2 o ISDB-T). El bloque sintoniza el canal especificado y emite un flujo MPEG-TS sin procesar.

#### Información del bloque

Nombre: DVBSourceBlock.

| Dirección del pin | Tipo de medio | Conteo de pines |
| --- | :---: | :---: |
| Salida video | Flujo MPEG-TS | 1 |

#### Configuración

`DVBSourceSettings` contiene parámetros de sintonización extensivos. Propiedades principales:

| Propiedad | Tipo | Predeterminado | Descripción |
| --- | --- | :---: | --- |
| `AdapterID` | `int` | `0` | Índice del adaptador DVB |
| `FrontendID` | `int` | `0` | Índice del dispositivo frontend |
| `DeliverySystem` | `DVBDeliverySystem` | Undefined | DVB-T / DVB-C / DVB-S / DVB-S2 / ISDB-T |
| `Frequency` | `uint` | `0` | Frecuencia central en Hz (o kHz para satélite) |
| `Pids` | `string` | `"8192"` | Lista de PIDs (8192 = flujo de transporte completo) |
| `Modulation` | `DVBModulation` | QAM_16 | Esquema de modulación |
| `SymbolRate` | `uint` | `0` | Tasa de símbolo en kBd (satélite) |
| `BandwidthHZ` | `uint` | `0` | Ancho de banda del canal en Hz (DVB-T) |

Eventos durante la sintonización: `TuningStart`, `TuningDone`, `TuningFail`.

#### El pipeline de muestra

```mermaid
graph LR;
    DVBSourceBlock-->DecodeBinBlock;
    DecodeBinBlock -- Video --> VideoRendererBlock;
    DecodeBinBlock -- Audio --> AudioRendererBlock;
```

#### Código de muestra

```csharp
var pipeline = new MediaBlocksPipeline();

var settings = new DVBSourceSettings
{
    AdapterID = 0,
    DeliverySystem = DVBDeliverySystem.DVB_T,
    Frequency = 506000000,
    BandwidthHZ = 8000000
};

var dvb = new DVBSourceBlock(settings);
dvb.TuningDone += (s, e) => Console.WriteLine("Sintonización completa");

var decoder = new DecodeBinBlock();
pipeline.Connect(dvb.Output, decoder.Input);

var videoRenderer = new VideoRendererBlock(pipeline, VideoView1);
pipeline.Connect(decoder.VideoOutput, videoRenderer.Input);

await pipeline.StartAsync();
```

#### Disponibilidad

```csharp
bool available = DVBSourceBlock.IsAvailable();
```

#### Plataformas

Linux. En Windows, los sintonizadores DVB son compatibles mediante BDA con el motor clásico `VideoCaptureCore` de Video Capture SDK .NET (propiedad `BDA_Source`).

---

### PulseAudio Source Block

El `PulseAudioSourceBlock` captura audio desde un dispositivo PulseAudio en Linux. Implementa `IAudioVolumeMute` para control de volumen y silencio en tiempo real.

#### Información del bloque

Nombre: PulseAudioSourceBlock.

| Dirección del pin | Tipo de medio | Conteo de pines |
| --- | :---: | :---: |
| Salida audio | Audio sin comprimir | 1 |

#### Configuración

| Propiedad | Tipo | Predeterminado | Descripción |
| --- | --- | :---: | --- |
| `Device` | `AudioCaptureDeviceInfo` | — | Dispositivo de captura |
| `Format` | `AudioCaptureDeviceFormat` | — | Formato de audio |
| `DeviceName` | `string` | `null` | Nombre del dispositivo PulseAudio (null = predeterminado) |
| `ClientName` | `string` | `"VisioForge"` | Nombre visible en aplicaciones de control de audio |
| `ProvideClock` | `bool` | `true` | Proveer reloj para el pipeline |

#### El pipeline de muestra

```mermaid
graph LR;
    PulseAudioSourceBlock-->AudioRendererBlock;
```

#### Código de muestra

```csharp
var pipeline = new MediaBlocksPipeline();

var devices = await DeviceEnumerator.Shared.AudioSourcesAsync();
var device = devices[0];
var format = device.Formats[0];

var settings = new PulseAudioSourceSettings(device, format);
var audioSource = new PulseAudioSourceBlock(settings);

// Control de volumen en tiempo real
audioSource.SetVolume(0.8);

var audioRenderer = new AudioRendererBlock();
pipeline.Connect(audioSource.Output, audioRenderer.Input);

await pipeline.StartAsync();
```

#### Disponibilidad

```csharp
bool available = PulseAudioSourceBlock.IsAvailable();
```

#### Plataformas

Linux.

---

### Raspberry Pi Source Block

El `RaspberryPiSourceBlock` captura video desde el Módulo de Cámara Raspberry Pi usando el elemento GStreamer `rpicamsrc`. Emite video codificado en H.264 y admite controles de cámara incluyendo rotación, volteo y ajustes de imagen.

#### Información del bloque

Nombre: RaspberryPiSourceBlock.

| Dirección del pin | Tipo de medio | Conteo de pines |
| --- | :---: | :---: |
| Salida video | Video H.264 | 1 |

#### Configuración

| Propiedad | Tipo | Predeterminado | Descripción |
| --- | --- | :---: | --- |
| `CameraNumber` | `int` | `0` | Índice de cámara para configuraciones multi-cámara |
| `Width` | `uint` | `1920` | Ancho de captura en píxeles |
| `Height` | `uint` | `1080` | Alto de captura en píxeles |
| `FrameRate` | `VideoFrameRate` | FPS_30 | Tasa de fotogramas de captura |
| `Bitrate` | `uint` | `17000000` | Bitrate H.264 en bps |
| `Rotation` | `int` | `0` | Rotación en grados: 0, 90, 180, 270 |
| `HorizontalFlip` | `bool` | `false` | Voltear imagen horizontalmente |
| `VerticalFlip` | `bool` | `false` | Voltear imagen verticalmente |
| `Brightness` | `int` | `50` | Brillo: 0–100 |
| `Contrast` | `int` | `0` | Contraste: −100 a 100 |
| `Saturation` | `int` | `0` | Saturación: −100 a 100 |
| `ISO` | `uint` | `0` | Sensibilidad ISO (0 = automático) |
| `ExposureMode` | `string` | `"auto"` | Modo de exposición |
| `AWBMode` | `string` | `"auto"` | Modo de balance de blancos automático |

#### El pipeline de muestra

```mermaid
graph LR;
    RaspberryPiSourceBlock-->H264DecoderBlock;
    H264DecoderBlock-->VideoRendererBlock;
```

#### Código de muestra

```csharp
var pipeline = new MediaBlocksPipeline();

var settings = new RaspberryPiSourceSettings
{
    Width = 1920,
    Height = 1080,
    FrameRate = VideoFrameRate.FPS_30,
    Rotation = 0,
    Bitrate = 17000000
};

var camera = new RaspberryPiSourceBlock(settings);

var decoder = new H264DecoderBlock();
pipeline.Connect(camera.Output, decoder.Input);

var videoRenderer = new VideoRendererBlock(pipeline, VideoView1);
pipeline.Connect(decoder.Output, videoRenderer.Input);

await pipeline.StartAsync();
```

#### Disponibilidad

```csharp
bool available = RaspberryPiSourceBlock.IsAvailable();
```

#### Plataformas

Linux (Raspberry Pi).

---

### Basic File Source Block

El `BasicFileSourceBlock` lee datos binarios sin procesar de un archivo y los expone como un único pad de salida. Una etapa de detección de tipo opcional puede detectar el formato del flujo automáticamente para conectarlo a un demuxer o decodificador.

#### Información del bloque

Nombre: BasicFileSourceBlock.

| Dirección del pin | Tipo de medio | Conteo de pines |
| --- | :---: | :---: |
| Salida | Auto (datos sin procesar) | 1 |

#### Parámetros

| Parámetro | Tipo | Predeterminado | Descripción |
| --- | --- | :---: | --- |
| `filename` | `string` | — | Ruta al archivo de origen |
| `addTypeFind` | `bool` | `false` | Agregar un elemento de detección de tipo para detección automática de formato |

#### El pipeline de muestra

```mermaid
graph LR;
    BasicFileSourceBlock-->DecodeBinBlock;
    DecodeBinBlock -- Video --> VideoRendererBlock;
```

#### Código de muestra

```csharp
var pipeline = new MediaBlocksPipeline();

// Leer archivo con detección automática de tipo
var fileSource = new BasicFileSourceBlock("video.ts", addTypeFind: true);

var decoder = new DecodeBinBlock();
pipeline.Connect(fileSource.Output, decoder.Input);

var videoRenderer = new VideoRendererBlock(pipeline, VideoView1);
pipeline.Connect(decoder.VideoOutput, videoRenderer.Input);

await pipeline.StartAsync();
```

#### Disponibilidad

```csharp
bool available = BasicFileSourceBlock.IsAvailable();
```

#### Plataformas

Windows, macOS, Linux, Android, iOS.

---

### Custom Mixer Source Block

El `CustomMixerSourceBlock` es una fuente de modo push que acepta fotogramas de video y audio proporcionados externamente a través de colas administradas, exponiéndolos como pads de salida en vivo. Está diseñado para pipelines de mezcla y composición personalizados donde los fotogramas provienen del código de la aplicación.

#### Información del bloque

Nombre: CustomMixerSourceBlock.

| Dirección del pin | Tipo de medio | Conteo de pines |
| --- | :---: | :---: |
| Salida video | Video sin comprimir | 1 |
| Salida audio | Audio sin comprimir | 1 |

#### Configuración

| Propiedad | Tipo | Predeterminado | Descripción |
| --- | --- | :---: | --- |
| `Width` | `int` | `1920` | Ancho del video en píxeles |
| `Height` | `int` | `1080` | Alto del video en píxeles |
| `VideoFormat` | `VideoFormatX` | BGRA | Formato de píxeles de video |
| `FrameRate` | `VideoFrameRate` | 30 fps | Tasa de fotogramas de salida |
| `AudioFormat` | `AudioFormatX` | S16LE | Formato de muestra de audio |
| `AudioSampleRate` | `int` | `48000` | Tasa de muestreo de audio en Hz |
| `AudioChannels` | `int` | `2` | Número de canales de audio |
| `IsLive` | `bool` | `true` | Marcar fuente como en vivo |
| `DoTimestamp` | `bool` | `true` | Añadir marcas de tiempo automáticamente a los búferes enviados |
| `EnableThreadedPush` | `bool` | `true` | Enviar fotogramas desde un hilo dedicado |
| `ManagedQueueMaxBuffers` | `int` | `4` | Máximo de fotogramas en cola antes de descartar |

#### Eventos

- `QueueDropped` — se activa cuando la cola administrada descarta un búfer por contrapresión.

#### El pipeline de muestra

```mermaid
graph LR;
    CustomMixerSourceBlock -- Video --> VideoRendererBlock;
    CustomMixerSourceBlock -- Audio --> AudioRendererBlock;
```

#### Código de muestra

```csharp
var pipeline = new MediaBlocksPipeline();

var settings = new CustomMixerSourceSettings
{
    Width = 1280,
    Height = 720,
    FrameRate = VideoFrameRate.FPS_30,
    AudioSampleRate = 48000,
    AudioChannels = 2
};

var mixerSource = new CustomMixerSourceBlock(settings);
mixerSource.QueueDropped += (s, e) => Console.WriteLine("Búfer descartado");

var videoRenderer = new VideoRendererBlock(pipeline, VideoView1);
pipeline.Connect(mixerSource.VideoOutput, videoRenderer.Input);

await pipeline.StartAsync();
```

#### Disponibilidad

```csharp
bool available = CustomMixerSourceBlock.IsAvailable();
```

#### Plataformas

Windows, macOS, Linux, Android, iOS.

---

### Image Video Source Cairo Block

El `ImageVideoSourceCairoBlock` renderiza una imagen estática o animada (incluidos GIFs animados) como un flujo de video continuo usando la biblioteca gráfica 2D Cairo. A diferencia de la fuente de imagen estándar, el tamaño del fotograma de salida se especifica explícitamente mediante el parámetro `Size` del constructor.

#### Información del bloque

Nombre: ImageVideoSourceCairoBlock.

| Dirección del pin | Tipo de medio | Conteo de pines |
| --- | :---: | :---: |
| Salida video | Video sin comprimir | 1 |

#### Parámetros del constructor

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| `pipeline` | `MediaBlocksPipeline` | Pipeline propietario |
| `settings` | `ImageVideoSourceSettings` | Configuración de la fuente de imagen |
| `videoSize` | `Size` | Dimensiones del fotograma de salida en píxeles |

#### Configuración (ImageVideoSourceSettings)

| Propiedad | Tipo | Predeterminado | Descripción |
| --- | --- | :---: | --- |
| `Filename` | `string` | requerido | Ruta al archivo de imagen |
| `FrameRate` | `VideoFrameRate` | 10 fps | Tasa de fotogramas de salida |
| `IsLive` | `bool` | `false` | Marcar fuente como en vivo |
| `NumBuffers` | `int` | `-1` | Fotogramas a emitir (−1 = ilimitado) |
| `AnimationInfiniteLoop` | `bool` | `true` | Repetir imágenes animadas infinitamente |

#### El pipeline de muestra

```mermaid
graph LR;
    ImageVideoSourceCairoBlock-->VideoRendererBlock;
```

#### Código de muestra

```csharp
var pipeline = new MediaBlocksPipeline();

var settings = new ImageVideoSourceSettings("image.png")
{
    FrameRate = VideoFrameRate.FPS_30,
    IsLive = true
};

var imageSource = new ImageVideoSourceCairoBlock(pipeline, settings, new Size(1920, 1080));

var videoRenderer = new VideoRendererBlock(pipeline, VideoView1);
pipeline.Connect(imageSource.Output, videoRenderer.Input);

await pipeline.StartAsync();
```

#### Plataformas

Windows, macOS, Linux.

---

### Universal Source Block Mini

El `UniversalSourceBlockMini` es una variante ligera de `UniversalSourceBlock` que usa los mismos `UniversalSourceSettings`. Usa un pipeline interno simplificado, adecuado para entornos con recursos limitados o escenarios donde la sobrecarga del motor de decodificación completo no es deseable.

#### Información del bloque

Nombre: UniversalSourceBlockMini.

| Dirección del pin | Tipo de medio | Conteo de pines |
| --- | :---: | :---: |
| Salida video | Video sin comprimir | 0 o 1 |
| Salida audio | Audio sin comprimir | 0 o 1 |
| Salida subtítulo | Subtítulo | 0 o 1 |

#### Configuración

Usa `UniversalSourceSettings` — la misma clase que `UniversalSourceBlock`.

| Propiedad | Tipo | Predeterminado | Descripción |
| --- | --- | :---: | --- |
| `URI` | `Uri` | requerido | URI de la fuente de medios |
| `RenderVideo` | `bool` | `true` | Habilitar salida de video |
| `RenderAudio` | `bool` | `true` | Habilitar salida de audio |
| `RenderSubtitle` | `bool` | `false` | Habilitar salida de subtítulos |
| `StartPosition` | `TimeSpan?` | `null` | Posición de inicio de reproducción |
| `StopPosition` | `TimeSpan?` | `null` | Posición de fin de reproducción |

#### El pipeline de muestra

```mermaid
graph LR;
    UniversalSourceBlockMini -- Video --> VideoRendererBlock;
    UniversalSourceBlockMini -- Audio --> AudioRendererBlock;
```

#### Código de muestra

```csharp
var pipeline = new MediaBlocksPipeline();

var settings = await UniversalSourceSettings.CreateAsync(new Uri("file:///video.mp4"));
var source = new UniversalSourceBlockMini(settings);

var videoRenderer = new VideoRendererBlock(pipeline, VideoView1);
pipeline.Connect(source.VideoOutput, videoRenderer.Input);

var audioRenderer = new AudioRendererBlock();
pipeline.Connect(source.AudioOutput, audioRenderer.Input);

await pipeline.StartAsync();
```

#### Disponibilidad

```csharp
bool available = UniversalSourceBlockMini.IsAvailable();
```

#### Plataformas

Windows, macOS, Linux, Android, iOS.

---

### Universal Source Block V2

`UniversalSourceBlockV2` y `UniversalSourceSettingsV2` son alias obsoletos del [Bloque Fuente Universal](#bloque-fuente-universal) y de `UniversalSourceSettings`, y se eliminarán en marzo de 2027. Sustituya `UniversalSourceBlockV2` por `UniversalSourceBlock` y `UniversalSourceSettingsV2` por `UniversalSourceSettings`; pase `sslStrict: true` a `UniversalSourceSettings.CreateAsync` para mantener la comprobación del certificado que `UniversalSourceSettingsV2` hace por defecto: establecer la propiedad `SSLStrict` después deja la lectura de la información del medio sin ella.

## Bloques fuente específicos de Android

### Bloque fuente de cámara USB (UVC) { #usb-uvc-camera-source-block }

AndroidUVCSourceBlock captura video desde una cámara USB (UVC) conectada a un dispositivo Android por OTG: una webcam, un adaptador de captura o un boroscopio. [Fuente de Video del Sistema](#system-video-source) no puede alcanzar una cámara así: Android expone las cámaras USB a través de Camera2 solo en los dispositivos cuyo fabricante incluye el External Camera HAL, y muchos teléfonos populares no lo hacen. Este bloque lee los fotogramas mediante un puente nativo libusb/libuvc incorporado, por lo que funciona con independencia del HAL del fabricante.

`AndroidUVCSourceSettings` también puede asignarse a `VideoCaptureCoreX.Video_Source`, lo que da a la cámara las salidas, los efectos y las instantáneas del motor sin montar un pipeline a mano. `AndroidUVCDevices.GetModes()` enumera las resoluciones, velocidades de fotogramas y formatos que anuncia una cámara en un formato que este bloque puede transmitir.

Para un recorrido completo con permisos, selección de modo y gestión de la desconexión, consulte [Captura desde cámara USB en Android](../../general/guides/android-usb-camera.md).

#### Información del bloque

Nombre: AndroidUVCSourceBlock.

| Dirección del pin | Tipo de medio        | Conteo de pines |
|-------------------|:--------------------:|:---------------:|
| Salida de video   | Video sin comprimir  | 1               |

#### Configuración

`AndroidUVCSourceSettings` selecciona el dispositivo y el formato solicitado.

| Propiedad   | Tipo        | Predeterminado | Descripción                                          |
|-------------|-------------|----------------|------------------------------------------------------|
| `Device`    | `UsbDevice` | -              | La cámara USB desde la que transmitir. Obligatorio.  |
| `Width`     | `int`       | 1280           | Ancho de fotograma solicitado, en píxeles.           |
| `Height`    | `int`       | 720            | Alto de fotograma solicitado, en píxeles.            |
| `FrameRate` | `VideoFrameRate` | 30 | Velocidad de fotogramas solicitada. Las velocidades fraccionarias como 29.97 se emparejan exactamente. |
| `Format` | `AndroidUVCFrameFormat` | `Unknown` | Formato de fotograma preferido. `Unknown` deja elegir al SDK, que favorece MJPEG. Póngalo para transmitir un modo sin comprimir que el valor predeterminado pasaría por alto. |

#### Requisitos

- **Android 9 (nivel de API 28) o posterior.** Compruébelo en tiempo de ejecución con `AndroidUVCDevices.IsSupportedPlatform()`.
- **`android.permission.CAMERA`, declarado y concedido en tiempo de ejecución**: Android se niega a entregar un dispositivo de video USB a una aplicación que no lo posea, aunque nunca se use la API Camera2.
- **Permiso para el propio dispositivo USB**, obtenido mediante `AndroidUVCDevices.RequestPermissionAsync`.
- `android.hardware.usb.host` declarado en `AndroidManifest.xml`.

#### Enumerar dispositivos disponibles

Use `AndroidUVCDevices.FindCameras()` para listar las cámaras USB conectadas. Devuelve los objetos `UsbDevice` que exponen una interfaz de video UVC; `AndroidUVCSourceBlock.GetDevices()` es un atajo equivalente. `AndroidUVCDevices.IsCamera(UsbDevice)` comprueba un único dispositivo y `AndroidUVCDevices.HasPermission(UsbDevice)` indica si el acceso ya se había concedido.

#### El pipeline de muestra

```mermaid
graph LR;
    AndroidUVCSourceBlock-->VideoRendererBlock;
```

#### Código de muestra

Estos tipos se compilan solo para el marco de destino de Android, así que en un proyecto con varios destinos este código va en un archivo exclusivo de Android o dentro de `#if ANDROID`.

```csharp
using VisioForge.Core.GStreamer.Android.UVC;
using VisioForge.Core.MediaBlocks;
using VisioForge.Core.MediaBlocks.Sources;
using VisioForge.Core.MediaBlocks.VideoRendering;
using VisioForge.Core.Types;
using VisioForge.Core.Types.X.Sources.AndroidUVC;

// listar las cámaras USB conectadas
var cameras = AndroidUVCDevices.FindCameras();
if (cameras.Count == 0)
{
    return;
}

var camera = cameras[0];

// solicitar al usuario el acceso a este dispositivo
if (!await AndroidUVCDevices.RequestPermissionAsync(camera))
{
    return;
}

// crear pipeline
var pipeline = new MediaBlocksPipeline();

// el flujo termina cuando se desconecta la cámara
pipeline.OnStop += Pipeline_OnStop;

var settings = new AndroidUVCSourceSettings
{
    Device = camera,
    Width = 1280,
    Height = 720,
    FrameRate = new VideoFrameRate(30),
};

// crear bloque fuente de cámara USB
var videoSource = new AndroidUVCSourceBlock(settings);

// crear bloque renderizador de video
var videoRenderer = new VideoRendererBlock(pipeline, VideoView1) { IsSync = false };

// conectar bloques
pipeline.Connect(videoSource.Output, videoRenderer.Input);

// iniciar pipeline
await pipeline.StartAsync();
```

#### Comentarios

`AndroidUVCSourceBlock.IsAvailable()` indica si la captura USB es posible en el dispositivo actual: si la versión de Android es suficientemente reciente, si están presentes los elementos que necesita cualquier modo y si el puente nativo se carga. No comprueba `jpegdec`, que solo necesita un modo MJPEG, ni si hay una cámara conectada; para eso use `GetDevices()`.

La resolución y la velocidad de fotogramas solicitadas se comparan con los modos que anuncia la cámara en lugar de imponérsele. Gana la resolución más cercana por número de píxeles, se prefiere MJPEG frente a los formatos sin comprimir y, por último, se elige la velocidad de fotogramas más cercana. Una discrepancia genera una advertencia, no un error. El SDK registra el modo que eligió como `USB camera ready: WxH@fps FORMAT`, así que consulte esa línea en logcat si el formato exacto le importa.

Sobre el enlace USB High Speed que ofrecen la mayoría de los teléfonos, MJPEG es la única opción práctica. Una cámara que anuncia 1080p30 en MJPEG normalmente alcanza unos 5 fps sin comprimir a la misma resolución, y los modos 4K suelen estar ausentes por completo de los descriptores.

Desconectar la cámara termina el flujo: el pipeline emite `OnStop` en lugar de quedarse bloqueado en silencio. El renderizador sigue mostrando el último fotograma recibido, y una cámara retirada a mitad de un fotograma entrega uno dañado, así que borre u oculte su vista previa cuando el flujo termine.

Solo un proceso puede transmitir desde una cámara UVC a la vez. Si otra aplicación tiene el dispositivo, `StartAsync` falla.

#### Plataformas

Android.
