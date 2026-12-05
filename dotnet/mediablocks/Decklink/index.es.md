---
title: Blackmagic DeckLink SDI/HDMI - Captura y Salida en C# .NET
description: Capture y renderice video SDI/HDMI con tarjetas Blackmagic DeckLink usando VisioForge Media Blocks SDK. Multi-dispositivo, detección de formato y keying.
tags:
  - Media Blocks SDK
  - .NET
  - Windows
  - macOS
  - Linux
  - Capture
primary_api_classes:
  - DecklinkVideoAudioSourceBlock
  - DecklinkAudioSinkSettings
  - DecklinkAudioSourceSettings
  - DecklinkVideoSinkSettings
  - DecklinkVideoSourceSettings

sidebar_label: Blackmagic DeckLink
video:
  id: fJ0wVQK4muw
  upload_date: 2026-11-29T11:05:00Z
  duration: PT8M19S
---

# Integración Blackmagic DeckLink con Media Blocks SDK

[Media Blocks SDK .NET](https://www.visioforge.com/media-blocks-sdk-net){ .md-button .md-button--primary target="_blank" }

## Introducción a la Integración DeckLink

El VisioForge Media Blocks SDK para .NET proporciona soporte robusto para dispositivos Blackmagic DeckLink, permitiendo a los desarrolladores implementar funcionalidad de audio y video de grado profesional en sus aplicaciones. Esta integración permite operaciones de captura y renderizado sin problemas usando el hardware de alta calidad de DeckLink.

Nuestro SDK incluye bloques especializados diseñados específicamente para dispositivos DeckLink, dándole acceso completo a sus capacidades incluyendo SDI, HDMI y otras entradas/salidas. Estos bloques están optimizados para rendimiento y ofrecen una API directa para implementar flujos de trabajo de medios complejos.

### Capacidades Principales

- **Captura y Renderizado de Audio**: Capture y emita audio a través de dispositivos DeckLink
- **Captura y Renderizado de Video**: Capture y emita video en varios formatos y resoluciones
- **Soporte Multi-Dispositivo**: Trabaje con múltiples dispositivos DeckLink simultáneamente
- **Opciones de E/S Profesional**: Utilice SDI, HDMI y otras interfaces profesionales
- **Procesamiento de Alta Calidad**: Mantenga la calidad profesional de video/audio a través del pipeline
- **Bloques Combinados de Audio/Video**: Manejo simplificado de flujos de audio y video sincronizados con bloques source y sink dedicados.

## Requisitos del Sistema

Antes de usar los bloques DeckLink, asegúrese de que su sistema cumpla estos requisitos:

- **Hardware**: Dispositivo Blackmagic DeckLink compatible
- **Software**: SDK o drivers de Blackmagic DeckLink instalados

## Grabar una entrada DeckLink en MP4

La aplicación de consola siguiente graba la primera entrada DeckLink en un archivo MP4. No se fija ningún `Mode`, así que la tarjeta detecta el formato de la señal, y `DropNoSignalFrames` descarta todos los frames marcados como sin señal, antes de que la tarjeta se enganche a la señal y tras una pérdida de señal. Sin ninguna entrada, el programa lo indica y termina. Pulse Intro para detener: `StopAsync` finaliza el archivo.

```csharp
using VisioForge.Core;
using VisioForge.Core.MediaBlocks;
using VisioForge.Core.MediaBlocks.Decklink;
using VisioForge.Core.MediaBlocks.Sinks;
using VisioForge.Core.Types.X.Decklink;

await VisioForgeX.InitSDKAsync();
await using var p = new MediaBlocksPipeline();
p.OnError += (_, e) =>
    Console.WriteLine(e.Message);
var inputs = await DecklinkVideoSourceBlock
    .GetDevicesAsync();
if (inputs.Length == 0)
{
    Console.WriteLine("No DeckLink input");
    return;
}
var sdi = new DecklinkVideoSourceBlock(
    new DecklinkVideoSourceSettings(inputs[0])
    {
        DropNoSignalFrames = true
    });
var mp4 = new MP4OutputBlock("decklink.mp4");
p.Connect(sdi.Output, mp4.CreateNewInput(
    MediaBlockPadMediaType.Video));
if (!await p.StartAsync()) return;
Console.ReadLine();
await p.StopAsync();
```

La misma captura con vista previa en directo, la lista de entradas y el audio incrustado, en una ventana WPF, usa `DecklinkVideoAudioSourceBlock`, un `TeeBlock`, un `VideoRendererBlock` y `MP4OutputBlock`:

- **[DeckLink Capture WPF](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Blocks%20SDK/_VideoTutorials/decklink-capture-wpf)**: la lista de entradas, una vista previa en directo y una grabación MP4 con el audio incrustado.
- **[DeckLink Capture consola](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Blocks%20SDK/_VideoTutorials/decklink-capture-short-console)**: el programa anterior.

## Tutorial en video

El video crea el ejemplo WPF en Visual Studio: la lista de entradas, una vista previa en vivo de una entrada de DeckLink Duo 2 a 1080p60 y una grabación MP4 con el audio integrado.

<div class="video-wrapper">
  <iframe src="https://www.youtube.com/embed/fJ0wVQK4muw?controls=1" frameborder="0" allowfullscreen></iframe>
</div>

## Tipos de Bloques DeckLink

El SDK proporciona varios tipos de bloques para trabajar con dispositivos DeckLink:

1. **Bloque Audio Sink**: Para salida de audio a dispositivos DeckLink.
2. **Bloque Audio Source**: Para captura de audio desde dispositivos DeckLink.
3. **Bloque Video Sink**: Para salida de video a dispositivos DeckLink.
4. **Bloque Video Source**: Para captura de video desde dispositivos DeckLink.
5. **Bloque Video + Audio Sink**: Para salida sincronizada de video y audio a dispositivos DeckLink usando un solo bloque.
6. **Bloque Video + Audio Source**: Para captura sincronizada de video y audio desde dispositivos DeckLink usando un solo bloque.

Cada tipo de bloque está diseñado para manejar operaciones de medios específicas mientras mantiene sincronización y calidad.

## Trabajando con el Bloque DeckLink Audio Sink

El bloque DeckLink Audio Sink permite la salida de audio a dispositivos Blackmagic DeckLink. Este bloque maneja las complejidades de temporización de audio e interfaz con el dispositivo.

### Enumeración de Dispositivos

Antes de crear un bloque audio sink, necesitará enumerar los dispositivos disponibles:

```csharp
var devices = await DecklinkAudioSinkBlock.GetDevicesAsync();
foreach (var item in devices)
{
    Console.WriteLine($"Dispositivo encontrado: {item.Name}, Número de Dispositivo: {item.DeviceNumber}");
}
```

Este código recupera todos los dispositivos DeckLink disponibles que soportan funcionalidad de salida de audio.

### Creación y Configuración del Bloque

Una vez que haya identificado el dispositivo objetivo, puede crear y configurar el bloque audio sink:

```csharp
// Obtener el primer dispositivo disponible
var deviceInfo = (await DecklinkAudioSinkBlock.GetDevicesAsync()).FirstOrDefault();

// Crear configuraciones para el dispositivo seleccionado
DecklinkAudioSinkSettings audioSinkSettings = null;
if (deviceInfo != null)
{
    audioSinkSettings = new DecklinkAudioSinkSettings(deviceInfo);
    // Ejemplo: audioSinkSettings.DeviceNumber = deviceInfo.DeviceNumber; (ya establecido por el constructor)
    // Configuración adicional:
    // audioSinkSettings.BufferTime = TimeSpan.FromMilliseconds(100);
    // audioSinkSettings.IsSync = true;
}

// Crear el bloque con las configuraciones configuradas
var decklinkAudioSink = new DecklinkAudioSinkBlock(audioSinkSettings);
```

### Configuraciones Principales de Audio Sink

La clase `DecklinkAudioSinkSettings` incluye propiedades como:

- `DeviceNumber`: La instancia del dispositivo de salida a usar.
- `PersistentID`: El identificador persistente del dispositivo, tomado de la información del dispositivo. Cuando está establecido, el bloque abre ese dispositivo físico sin importar el orden en que el controlador enumera las tarjetas; déjelo en -1 para seleccionar por `DeviceNumber`.
- `BufferTime`: Latencia mínima reportada por el sink (predeterminado: 50ms).
- `AlignmentThreshold`: Umbral de alineación de marca de tiempo (predeterminado: 40ms).
- `DiscontWait`: Tiempo de espera antes de crear una discontinuidad (predeterminado: 1s).
- `IsSync`: Habilita sincronización (predeterminado: true).

### Conectando al Pipeline

El bloque audio sink incluye un pad `Input` que acepta datos de audio de otros bloques en su pipeline:

```csharp
// Ejemplo: Conectar un codificador/fuente de audio al sink de audio Decklink
audioEncoder.Output.Connect(decklinkAudioSink.Input);
```

## Trabajando con el Bloque DeckLink Audio Source

El bloque DeckLink Audio Source permite capturar audio desde dispositivos Blackmagic DeckLink. Soporta varios formatos y configuraciones de audio.

### Enumeración de Dispositivos

Enumere los dispositivos de fuente de audio disponibles:

```csharp
var devices = await DecklinkAudioSourceBlock.GetDevicesAsync();
foreach (var item in devices)
{
    Console.WriteLine($"Fuente de audio disponible: {item.Name}, Número de Dispositivo: {item.DeviceNumber}");
}
```

### Creación y Configuración del Bloque

Cree y configure el bloque audio source:

```csharp
// Obtener el primer dispositivo disponible
var deviceInfo = (await DecklinkAudioSourceBlock.GetDevicesAsync()).FirstOrDefault();

// Crear configuraciones para el dispositivo seleccionado
DecklinkAudioSourceSettings audioSourceSettings = null;
if (deviceInfo != null)
{
    // crear objeto de configuraciones
    audioSourceSettings = new DecklinkAudioSourceSettings(deviceInfo);
    // Configuración adicional:
    // audioSourceSettings.Channels = DecklinkAudioChannels.Ch2;
    // audioSourceSettings.Connection = DecklinkAudioConnection.Embedded;
    // audioSourceSettings.Format = DecklinkAudioFormat.S16LE; // SampleRate es fijo a 48000
}

// Crear el bloque con las configuraciones configuradas
var audioSource = new DecklinkAudioSourceBlock(audioSourceSettings);
```

### Configuraciones Principales de Audio Source

La clase `DecklinkAudioSourceSettings` incluye propiedades como:

- `DeviceNumber`: La instancia del dispositivo de entrada a usar.
- `PersistentID`: El identificador persistente del dispositivo, tomado de la información del dispositivo. Cuando está establecido, el bloque abre ese dispositivo físico sin importar el orden en que el controlador enumera las tarjetas; déjelo en -1 para seleccionar por `DeviceNumber`.
- `Channels`: Canales de audio a capturar (ej., `DecklinkAudioChannels.Ch2`, `Ch8`, `Ch16`). Predeterminado `Ch2`.
- `Format`: Formato de muestra de audio (ej., `DecklinkAudioFormat.S16LE`). Predeterminado `S16LE`. La tasa de muestreo es fija a 48000 Hz.
- `Connection`: Tipo de conexión de audio (ej., `DecklinkAudioConnection.Embedded`, `AES`, `Analog`). Predeterminado `Auto`.
- `BufferSize`: Tamaño de buffer interno en frames (predeterminado: 5).
- `DisableAudioConversion`: Establezca en `true` para deshabilitar la conversión de audio interna. Predeterminado `false`.

### Conectando al Pipeline

El bloque audio source proporciona un pad `Output` que puede conectarse a otros bloques:

```csharp
// Ejemplo: Conectar la fuente de audio a un codificador o procesador de audio
audioSource.Output.Connect(audioProcessor.Input);
```

## Trabajando con el Bloque DeckLink Video Sink

El bloque DeckLink Video Sink permite la salida de video a dispositivos Blackmagic DeckLink, soportando varios formatos de video y resoluciones.

### Enumeración de Dispositivos

Encuentre los dispositivos video sink disponibles:

```csharp
var devices = await DecklinkVideoSinkBlock.GetDevicesAsync();
foreach (var item in devices)
{
    Console.WriteLine($"Dispositivo de salida de video disponible: {item.Name}, Número de Dispositivo: {item.DeviceNumber}");
}
```

### Creación y Configuración del Bloque

Cree y configure el bloque video sink:

```csharp
// Obtener el primer dispositivo disponible
var deviceInfo = (await DecklinkVideoSinkBlock.GetDevicesAsync()).FirstOrDefault();

// Crear configuraciones para el dispositivo seleccionado
// Nota: Mode es requerido y debe especificarse en el constructor
DecklinkVideoSinkSettings videoSinkSettings = null;
if (deviceInfo != null)
{
    // Mode es requerido - especifica la resolución de video y tasa de frames de salida
    videoSinkSettings = new DecklinkVideoSinkSettings(deviceInfo, DecklinkMode.HD1080i60)
    {
        VideoFormat = DecklinkVideoFormat.YUV_10bit,
        // Opcional: Configuración adicional
        // KeyerMode = DecklinkKeyerMode.Internal,
        // KeyerLevel = 128,
        // Profile = DecklinkProfileID.Default,
        // TimecodeFormat = DecklinkTimecodeFormat.RP188Any
    };
}

// Crear el bloque con las configuraciones configuradas
var decklinkVideoSink = new DecklinkVideoSinkBlock(videoSinkSettings);
```

### Configuraciones Principales de Video Sink

La clase `DecklinkVideoSinkSettings` incluye propiedades como:

- `DeviceNumber`: La instancia del dispositivo de salida a usar (solo lectura, se establece via constructor).
- `PersistentID`: El identificador persistente del dispositivo, tomado de la información del dispositivo. Cuando está establecido, el bloque abre ese dispositivo físico sin importar el orden en que el controlador enumera las tarjetas; déjelo en -1 para seleccionar por `DeviceNumber`.
- `Mode`: Especifica la resolución de video y tasa de frames (ej., `DecklinkMode.HD1080i60`, `HD720p60`). **Requerido** - debe especificarse en el constructor. Un modo entrelazado como `HD1080i60` acepta una fuente progresiva; el sink la entrelaza a la tasa de frames del modo. Una fuente a la tasa de campos (50p para `HD1080i50`, como una entrada DeckLink desentrelazada) se entrelaza dos frames en uno; las demás tasas progresivas pasan a la tasa de frames del modo o a la tasa de campos, la que esté más cerca (en `HD1080i50`, 24p pasa a 25p, un frame por frame entrelazado, y 60p pasa a 50p). En los modos NTSC de 23.98 cada frame se mantiene entero a 23.98, y 47.95p (una fuente de 23.98 desentrelazada) se vuelve a entrelazar dos frames en uno. Una tasa de frames desconocida o variable toma la tasa de frames del modo. En un modo entrelazado la salida se reproduce un frame de la fuente más tarde que en uno progresivo (20 ms para 50p, 40 ms para 25p o 25i). Una fuente ya entrelazada no se modifica.
- `VideoFormat`: Define el formato de píxel usando enum `DecklinkVideoFormat` (ej., `DecklinkVideoFormat.YUV_8bit`, `YUV_10bit`). Predeterminado `YUV_8bit`.
- `KeyerMode`: Controla opciones de keying/composición usando `DecklinkKeyerMode`. Predeterminado `Off`. El keying requiere una tarjeta y un perfil que lo admitan: en tarjetas con varios conectores, como la DeckLink Duo 2, es un perfil full duplex (`Profile = DecklinkProfileID.OneSubDeviceFull`). Un perfil se aplica a todo el grupo de conectores y sigue activo en el controlador después de cerrar la aplicación: en `OneSubDeviceFull`, los demás subdispositivos del grupo quedan inactivos (en la DeckLink Duo 2, el otro conector del par). En Windows, un inicio con `Internal` o `External` en un dispositivo que no puede hacer keying en el perfil elegido falla, y `OnError` indica el dispositivo, el modo y el perfil.
- `KeyerLevel`: Establece el nivel de keyer (0-255). Predeterminado `255`.
- `Profile`: Especifica el perfil DeckLink a usar con `DecklinkProfileID`.
- `TimecodeFormat`: Especifica el formato de timecode para reproducción usando `DecklinkTimecodeFormat`. Predeterminado `RP188Any`.
- `CustomVideoSize`: Efecto de redimensionado opcional a aplicar antes de la salida.
- `CustomFrameRate`: Conversión de tasa de frames opcional antes de la salida.
- `IsSync`: Habilita sincronización (predeterminado: true).

**Importante**: El parámetro `Mode` es requerido y determina la tasa de frames y resolución de salida. Si no se especifica correctamente, el hardware DeckLink puede emitir a una tasa de frames inesperada.

## Trabajando con el Bloque DeckLink Video Source

El bloque DeckLink Video Source permite capturar video desde dispositivos Blackmagic DeckLink, soportando varios formatos de entrada y resoluciones.

### Enumeración de Dispositivos

Enumere los dispositivos de captura de video:

```csharp
var devices = await DecklinkVideoSourceBlock.GetDevicesAsync();
foreach (var item in devices)
{
    Console.WriteLine($"Dispositivo de captura de video disponible: {item.Name}, Número de Dispositivo: {item.DeviceNumber}");
}
```

### Creación y Configuración del Bloque

Cree y configure el bloque video source:

```csharp
// Obtener el primer dispositivo disponible
var deviceInfo = (await DecklinkVideoSourceBlock.GetDevicesAsync()).FirstOrDefault();

// Crear configuraciones para el dispositivo seleccionado
DecklinkVideoSourceSettings videoSourceSettings = null;
if (deviceInfo != null)
{
    videoSourceSettings = new DecklinkVideoSourceSettings(deviceInfo);
    
    // Configurar formato de entrada de video y modo
    videoSourceSettings.Mode = DecklinkMode.HD1080i60;
    videoSourceSettings.Connection = DecklinkConnection.SDI; 
    // videoSourceSettings.VideoFormat = DecklinkVideoFormat.Auto; // Frecuentemente usado con Mode=Unknown (detección de formato)
}

// Crear el bloque con configuraciones configuradas
var videoSourceBlock = new DecklinkVideoSourceBlock(videoSourceSettings);
```

### Configuraciones Principales de Video Source

La clase `DecklinkVideoSourceSettings` incluye propiedades como:

- `DeviceNumber`: La instancia del dispositivo de entrada a usar.
- `PersistentID`: El identificador persistente del dispositivo, tomado de la información del dispositivo. Cuando está establecido, el bloque abre ese dispositivo físico sin importar el orden en que el controlador enumera las tarjetas; déjelo en -1 para seleccionar por `DeviceNumber`.
- `Mode`: Especifica la resolución de entrada esperada y tasa de frames (ej., `DecklinkMode.HD1080i60`). Predeterminado `Unknown`.
- `Connection`: Define qué entrada física usar, usando enum `DecklinkConnection` (ej., `DecklinkConnection.HDMI`, `DecklinkConnection.SDI`). Predeterminado `Auto`.
- `VideoFormat`: Especifica el tipo de formato de video para entrada, usando enum `DecklinkVideoFormat`. Predeterminado `Auto`. Con detección de formato (`Mode` `Unknown`) la tarjeta captura en el formato detectado y los frames se convierten a un `VideoFormat` explícito justo después de la fuente, como los capturaría un `Mode` fijo.
- `Profile`: Especifica el perfil DeckLink usando `DecklinkProfileID`. Predeterminado `Default`.
- `DropNoSignalFrames`: Si `true`, descarta frames marcados como sin señal de entrada. Predeterminado `false`. Con `Mode = DecklinkMode.Unknown` los frames anteriores al primer enganche de la tarjeta a la señal se descartan en cualquier caso, así que una grabación empieza en el formato detectado; actívelo para descartar también los frames de una pérdida de señal posterior.
- `OutputAFDBar`: Si `true`, extrae y emite datos AFD/Bar como Meta. Predeterminado `false`.
- `OutputCC`: Si `true`, extrae y emite Closed Captions como Meta. Predeterminado `false`.
- `TimecodeFormat`: Especifica el formato de timecode usando `DecklinkTimecodeFormat`. Predeterminado `RP188Any`.
- `DisableVideoConversion`: Establezca en `true` para deshabilitar la conversión de video interna. La conversión a un `VideoFormat` explícito con detección de formato se sigue haciendo. Predeterminado `false`.
- `EnableAutoDeinterlacing`: Desentrelaza la entrada en un `Mode` entrelazado (`HD1080i50`, `NTSC`, `PAL`, …) y en `Unknown`, donde decide la señal detectada: una señal entrelazada se desentrelaza y una progresiva pasa sin cambios. La salida va a la tasa de campos, así que 1080i50 pasa a 1080p50 y NTSC a 59.94p. Una señal entrelazada de 10 bits (v210) sale como I422_10LE, también con `DisableVideoConversion`. Establezca en `false` para conservar los frames entrelazados a la tasa de frames. Predeterminado `true`.

## Trabajando con el Bloque DeckLink Video + Audio Source

El `DecklinkVideoAudioSourceBlock` simplifica la captura de flujos de video y audio sincronizados desde un solo dispositivo DeckLink.

### Enumeración de Dispositivos y Configuración

La selección de dispositivos se gestiona a través de `DecklinkVideoSourceSettings` y `DecklinkAudioSourceSettings`. Típicamente enumeraría dispositivos de video usando `DecklinkVideoSourceBlock.GetDevicesAsync()` y dispositivos de audio usando `DecklinkAudioSourceBlock.GetDevicesAsync()`, luego configuraría los objetos de configuraciones respectivos para el dispositivo elegido. El `DecklinkVideoAudioSourceBlock` también proporciona `GetDevicesAsync()` que enumera fuentes de video.

```csharp
// Enumerar dispositivos de video (para la parte de video de la fuente combinada)
var videoDeviceInfo = (await DecklinkVideoAudioSourceBlock.GetDevicesAsync()).FirstOrDefault(); // o DecklinkVideoSourceBlock.GetDevicesAsync()
var audioDeviceInfo = (await DecklinkAudioSourceBlock.GetDevicesAsync()).FirstOrDefault(d => d.DeviceNumber == videoDeviceInfo.DeviceNumber); // Ejemplo: coincidir por número de dispositivo

DecklinkVideoSourceSettings videoSettings = null;
if (videoDeviceInfo != null)
{
    videoSettings = new DecklinkVideoSourceSettings(videoDeviceInfo);
    videoSettings.Mode = DecklinkMode.HD1080i60;
    videoSettings.Connection = DecklinkConnection.SDI;
}

DecklinkAudioSourceSettings audioSettings = null;
if (audioDeviceInfo != null)
{
    audioSettings = new DecklinkAudioSourceSettings(audioDeviceInfo);
    audioSettings.Channels = DecklinkAudioChannels.Ch2;
}

// Crear el bloque con configuraciones configuradas
if (videoSettings != null && audioSettings != null)
{
    var decklinkVideoAudioSource = new DecklinkVideoAudioSourceBlock(videoSettings, audioSettings);

    // Conectar salidas
    // decklinkVideoAudioSource.VideoOutput.Connect(videoProcessor.Input);
    // decklinkVideoAudioSource.AudioOutput.Connect(audioProcessor.Input);
}
```

### Creación y Configuración del Bloque

Usted instancia `DecklinkVideoAudioSourceBlock` proporcionando objetos `DecklinkVideoSourceSettings` y `DecklinkAudioSourceSettings` preconfigurados.

```csharp
// Asumiendo que videoSourceSettings y audioSourceSettings están configurados como arriba
var videoAudioSource = new DecklinkVideoAudioSourceBlock(videoSourceSettings, audioSourceSettings);
```

### Conectando al Pipeline

El bloque proporciona pads `VideoOutput` y `AudioOutput` separados:

```csharp
// Ejemplo: Conectar a procesadores/codificadores de video y audio
videoAudioSource.VideoOutput.Connect(videoEncoder.Input);
videoAudioSource.AudioOutput.Connect(audioEncoder.Input);
```

## Trabajando con el Bloque DeckLink Video + Audio Sink

El `DecklinkVideoAudioSinkBlock` simplifica el envío de flujos de video y audio sincronizados a un solo dispositivo DeckLink.

### Enumeración de Dispositivos y Configuración

Similar a la fuente combinada, la selección de dispositivos se gestiona vía `DecklinkVideoSinkSettings` y `DecklinkAudioSinkSettings`. Enumere dispositivos usando `DecklinkVideoSinkBlock.GetDevicesAsync()` y `DecklinkAudioSinkBlock.GetDevicesAsync()`.

```csharp
var videoSinkDeviceInfo = (await DecklinkVideoSinkBlock.GetDevicesAsync()).FirstOrDefault();
var audioSinkDeviceInfo = (await DecklinkAudioSinkBlock.GetDevicesAsync()).FirstOrDefault(d => d.DeviceNumber == videoSinkDeviceInfo.DeviceNumber); // Ejemplo de coincidencia

DecklinkVideoSinkSettings videoSinkSettings = null;
if (videoSinkDeviceInfo != null)
{
    // El modo es requerido en el constructor para garantizar una configuración correcta de la velocidad de fotogramas
    videoSinkSettings = new DecklinkVideoSinkSettings(videoSinkDeviceInfo, DecklinkMode.HD1080i60)
    {
        VideoFormat = DecklinkVideoFormat.YUV_8bit
    };
}

DecklinkAudioSinkSettings audioSinkSettings = null;
if (audioSinkDeviceInfo != null)
{
    audioSinkSettings = new DecklinkAudioSinkSettings(audioSinkDeviceInfo);
}

// Crear el bloque
if (videoSinkSettings != null && audioSinkSettings != null)
{
    var decklinkVideoAudioSink = new DecklinkVideoAudioSinkBlock(videoSinkSettings, audioSinkSettings);
    
    // Conectar entradas
    // videoEncoder.Output.Connect(decklinkVideoAudioSink.VideoInput);
    // audioEncoder.Output.Connect(decklinkVideoAudioSink.AudioInput);
}
```

### Creación y Configuración del Bloque

Instancie `DecklinkVideoAudioSinkBlock` con `DecklinkVideoSinkSettings` y `DecklinkAudioSinkSettings` configurados.

```csharp
// Asumiendo que videoSinkSettings y audioSinkSettings están configurados
var videoAudioSink = new DecklinkVideoAudioSinkBlock(videoSinkSettings, audioSinkSettings);
```

### Conectando al Pipeline

El bloque proporciona pads `VideoInput` y `AudioInput` separados:

```csharp
// Ejemplo: Conectar desde codificadores de video y audio
videoEncoder.Output.Connect(videoAudioSink.VideoInput);
audioEncoder.Output.Connect(videoAudioSink.AudioInput);
```

## Ejemplos de Uso Avanzado

### Captura Sincronizada de Audio/Video

**Usando bloques source separados:**

```csharp
// Asuma que videoSourceSettings y audioSourceSettings están configurados para el mismo dispositivo/temporización
var videoSource = new DecklinkVideoSourceBlock(videoSourceSettings);
var audioSource = new DecklinkAudioSourceBlock(audioSourceSettings);

// Crear un codificador MP4
var mp4Settings = new MP4SinkSettings("output.mp4");
var sink = new MP4SinkBlock(mp4Settings);

// Crear codificador de video
var videoEncoder = new H264EncoderBlock();

// Crear codificador de audio
var audioEncoder = new AACEncoderBlock();

// Conectar fuentes de video y audio
pipeline.Connect(videoSource.Output, videoEncoder.Input);
pipeline.Connect(audioSource.Output, audioEncoder.Input);

// Conectar codificador de video al sink
pipeline.Connect(videoEncoder.Output, sink.CreateNewInput(MediaBlockPadMediaType.Video));

// Conectar codificador de audio al sink
pipeline.Connect(audioEncoder.Output, sink.CreateNewInput(MediaBlockPadMediaType.Audio));

// Iniciar el pipeline
await pipeline.StartAsync();
```

**Usando `DecklinkVideoAudioSourceBlock` para captura sincronizada simplificada:**
Si usa `DecklinkVideoAudioSourceBlock` (como está configurado en su sección dedicada), la configuración de fuente se convierte en:

```csharp
// Asumiendo que videoSourceSettings y audioSourceSettings están configurados para el mismo dispositivo
var videoAudioSource = new DecklinkVideoAudioSourceBlock(videoSourceSettings, audioSourceSettings);

// ... (configuración de codificadores y sink como arriba) ...

// Conectar video y audio desde la fuente combinada
pipeline.Connect(videoAudioSource.VideoOutput, videoEncoder.Input);
pipeline.Connect(videoAudioSource.AudioOutput, audioEncoder.Input);

// ... (conectar codificadores al sink e iniciar pipeline como arriba) ...
```

Esto asegura que audio y video se obtienen del dispositivo DeckLink de manera sincronizada por el SDK.

## Consejos de Solución de Problemas

- **No se Encuentran Dispositivos**: Asegúrese de que los drivers/SDK de Blackmagic estén instalados y actualizados. Verifique si el dispositivo es reconocido por Blackmagic Desktop Video Setup.
- **Desajuste de Formato**: Verifique que el dispositivo soporte su modo de video/audio, formato y tipo de conexión seleccionados. Para fuentes con `Mode = DecklinkMode.Unknown` (auto-detección), asegúrese de que haya una señal estable presente.
- **Problemas de Rendimiento**: Verifique recursos del sistema (CPU, RAM, E/S de disco). Considere reducir resolución/tasa de frames si los problemas persisten.
- **Detección de Señal**: Para dispositivos de entrada, verifique las conexiones de cable y asegúrese de que el dispositivo fuente esté emitiendo una señal válida.
- **Errores "Unable to build ...Block"**: Verifique que todas las configuraciones sean válidas para el dispositivo y modo seleccionados. Asegúrese de usar el `DeviceNumber` correcto si hay múltiples tarjetas DeckLink presentes.

## Aplicaciones de Ejemplo

Para ejemplos de trabajo completos, consulte estas aplicaciones de ejemplo:

- [DeckLink Capture WPF](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Blocks%20SDK/_VideoTutorials/decklink-capture-wpf): la lista de entradas, una vista previa en directo y una grabación MP4.
- [Demo DeckLink](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Blocks%20SDK/WPF/CSharp/Decklink%20Demo)

## Conclusión

Los bloques Blackmagic DeckLink en el VisioForge Media Blocks SDK proporcionan una forma potente y flexible de integrar hardware de video y audio profesional en sus aplicaciones .NET. Al aprovechar los bloques source y sink específicos, incluyendo los bloques combinados de audio/video, puede implementar eficientemente flujos de trabajo complejos de captura y reproducción. Siempre consulte las clases de configuraciones específicas para opciones de configuración detalladas.

## Transcripción del video

### Qué vamos a construir

Vamos a capturar vídeo de una tarjeta Blackmagic Design DeckLink en una aplicación C# WPF, verlo en una vista previa y grabarlo en MP4 con el VisioForge Media Blocks SDK. Esto es lo que vamos a construir. Una aplicación WPF que lista las entradas de las tarjetas DeckLink del equipo. Elija una y haga clic en Start: la tarjeta detecta el formato de la señal por sí sola, la imagen se muestra en una vista previa en directo y el vídeo, con su audio integrado, se graba en un archivo MP4. Esta es la aplicación terminada. Una DeckLink Duo 2 recibe una señal 1080p60 en su primera entrada y la aplicación la muestra mientras graba.

### Requisitos previos

Necesita Windows 10 u 11 y Visual Studio 2022 o 2026 con la carga de trabajo de desarrollo de escritorio de .NET. El proyecto tiene como destino .NET 8 o posterior. Luego el hardware: una tarjeta Blackmagic Design DeckLink, con el controlador Desktop Video instalado, y una fuente de vídeo conectada a una de sus entradas SDI o HDMI.

### Crear un proyecto WPF

En Visual Studio, cree un proyecto nuevo. Busque WPF y elija WPF Application para C#. Ponga al proyecto el nombre DecklinkCaptureWpf, elija .NET 10 y haga clic en Create.

### Añadir los paquetes NuGet

Ahora añada dos paquetes NuGet. El propio Media Blocks SDK y CrossPlatform Core, el runtime sobre el que se ejecutan los bloques. Incluye los elementos de captura DeckLink y los codificadores H.264 y AAC que necesita el archivo MP4. O use el Administrador de paquetes NuGet: haga clic con el botón derecho en el proyecto, Manage NuGet Packages, e instale VisioForge.DotNet.MediaBlocks desde la pestaña Browse. Después, instale el paquete Core para Windows x64. La pestaña Installed muestra los dos. Estos paquetes son x64, así que ajuste PlatformTarget a x64 en el archivo del proyecto.

### Construir la ventana en XAML

La ventana se escribe en XAML. Primero la ventana en sí, con dos columnas y una vista de vídeo, y el diseñador la dibuja al momento. Asigne al espacio de nombres VisioForge.Core.UI.WPF un prefijo, aquí vf. La cuadrícula tiene una columna para los controles y otra para VideoView1, la vista previa. La ventana empieza deshabilitada, hasta que el SDK se ha cargado. Después, los controles. Un StackPanel en la columna izquierda: un cuadro combinado para las entradas DeckLink, un cuadro de texto para el nombre del archivo y Start y Stop. Stop empieza deshabilitado, hasta que hay una grabación en curso. Cada controlador que nombra el XAML va en MainWindow.xaml.cs, y los siguientes capítulos los escriben.

### Listar las entradas DeckLink

MainWindow.xaml.cs empieza con estos usings: el núcleo del SDK, el pipeline, los bloques DeckLink y sus ajustes, el sink de MP4, el tee y el renderizador de vídeo. Dos campos: el pipeline y el array de entradas del que Start toma la seleccionada. Cuando se carga la ventana, haga un await de VisioForgeX.InitSDKAsync, una sola vez. Después, DecklinkVideoSourceBlock.GetDevicesAsync lista las entradas. Una tarjeta con varios conectores, como la DeckLink Duo 2, lista cada uno de ellos.

### Capturar y grabar

Start no hace nada si la lista está vacía y deshabilita la ventana hasta que el pipeline ha arrancado. Crea el pipeline y envía sus errores a la barra de título. Los ajustes de la fuente se crean a partir de la entrada seleccionada. No se fija ningún modo de vídeo, así que la tarjeta detecta el formato de la señal. Los ajustes de audio toman el PersistentID de la entrada, así que el audio viene de la misma tarjeta que el vídeo. DecklinkVideoAudioSourceBlock lee el vídeo y el audio integrados en la misma señal. ¿Por qué DropNoSignalFrames? Sin modo fijado, la tarjeta detecta el formato de la señal y, hasta que se sincroniza con él, envía fotogramas pequeños marcados como sin señal. Un archivo MP4 no puede cambiar el tamaño de fotograma después del primero, así que esos fotogramas no deben llegar a él. DropNoSignalFrames descarta todos los fotogramas marcados como sin señal, antes de que la tarjeta se sincronice y después de una pérdida de señal, y la grabación empieza en el formato real. Un modo fijo también funciona, pero debe coincidir exactamente con la señal: 59.94 fotogramas por segundo no son 60. Un TeeBlock divide el vídeo en dos: una copia va a un VideoRendererBlock en VideoView1, la vista previa, y la otra a un MP4OutputBlock. Codifica vídeo H.264 y audio AAC con los ajustes predeterminados. El audio va directamente a una segunda entrada de esa misma salida MP4. StartAsync devuelve si el pipeline arrancó; si no lo hizo, el pipeline se detiene y se libera. StopAsync espera al StopAsync del pipeline, que cierra el archivo MP4, y luego a DisposeAsync. Stop deshabilita la ventana, espera a StopAsync y vuelve a cambiar los botones. Si la ventana se cierra mientras graba, cancele el cierre, detenga el pipeline para que el archivo quede completo y vuelva a cerrar. En ese segundo paso se libera el SDK.

### Ejecutarla

Ejecute la aplicación. Cuando el SDK se ha cargado, la lista muestra las cuatro entradas de la DeckLink Duo 2. La primera entrada tiene una señal 1080p60. Haga clic en Start: la tarjeta detecta el formato, la vista previa se ejecuta y la grabación ha comenzado. Haga clic en Stop y decklink.mp4 queda terminado. Este es el archivo: 1920 por 1080 a 60 fotogramas por segundo, vídeo H.264 con audio AAC, desde el primer fotograma.

### Errores frecuentes

Algunos errores habituales. Si la lista está vacía, falta el controlador Desktop Video. Una entrada solo puede estar abierta en una aplicación a la vez, así que cierre antes Media Express o cualquier otra aplicación de captura. Una imagen negra viene de un modo fijo que no es el de la señal, así que deje el modo sin fijar. Y sin señal en la entrada elegida, no se graba nada. Pase lo que pase, el pipeline lo informa en el evento OnError.

### Próximos pasos

También hay guías para reproducir vídeo por una salida DeckLink, para emitir una entrada por SRT, RTMP o NDI y para la captura DeckLink con el Video Capture SDK. El código fuente completo está en GitHub y la documentación, en visioforge.com/help. Gracias por ver el vídeo.
