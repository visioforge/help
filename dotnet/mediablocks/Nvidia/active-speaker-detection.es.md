---
title: "NVIDIA Active Speaker Detection: quién habla, en C# .NET"
description: Detecte qué rostro habla y asocie cada pista de audio a su rostro en GPU NVIDIA RTX con NvidiaActiveSpeakerDetectionBlock en Media Blocks SDK.
sidebar_label: Active Speaker Detection
tags:
  - Media Blocks SDK
  - Video Capture SDK
  - .NET
  - Windows
  - Linux
primary_api_classes:
  - NvidiaActiveSpeakerDetectionBlock
  - NvidiaActiveSpeakerDetectionSettings
  - NvidiaActiveSpeakerEventArgs
  - NvidiaActiveSpeakerFace
  - NvidiaActiveSpeakerStateEventArgs

---

# NVIDIA Active Speaker Detection

[Media Blocks SDK .NET](https://www.visioforge.com/media-blocks-sdk-net){ .md-button .md-button--primary target="_blank" }

NVIDIA Active Speaker Detection ejecuta un modelo de IA en una GPU RTX. Encuentra los rostros del vídeo, determina cuál está hablando y asocia cada pista de audio al rostro cuyos labios se mueven con ella. Puede usarlo para cambiar una cámara o un diseño hacia quien habla, para etiquetar a los interlocutores de una grabación o para vincular una transcripción con los rostros. El SDK lo ejecuta mediante `NvidiaActiveSpeakerDetectionBlock` en los pipelines de Media Blocks y en `VideoCaptureCoreX`.

El bloque informa de cada fotograma con el evento `SpeakerDetected`. También puede dibujar los rostros sobre el vídeo: un recuadro rojo mientras no hay audio asociado al rostro, azul cuando lo hay y verde mientras el rostro habla.

## Cómo funciona

El detector evalúa un fotograma por el sonido que lo rodea, así que responde a cada fotograma unos tres segundos después de recibirlo. De forma predeterminada el bloque retiene el vídeo y el sonido durante ese tiempo, y cada fotograma sale junto con su resultado. La reproducción y las grabaciones empiezan unos tres segundos tarde, con el audio y el vídeo sincronizados.

El audio llega de una de dos formas:

| Modo | Entradas de audio | Quién habla y cuándo |
| --- | --- | --- |
| `Tracks` (predeterminado) | Una por interlocutor, de 1 a 5: micrófonos separados o pistas separadas de una grabación. | El detector lo averigua a partir de cada pista. |
| `Mixed` | Una, con todos los interlocutores. | Su aplicación se lo indica al bloque, por ejemplo a partir de una [diarización de hablantes](../../general/ai/speaker-diarization.md) del archivo. |

Cada entrada tiene un ID de audio. Cuando el detector asocia una entrada a un rostro, el rostro informa de ese ID, de modo que usted sabe qué voz pertenece a qué rostro.

## Requisitos

| Elemento | Requisito |
| --- | --- |
| SO | Windows x64, o Linux x64 con GStreamer 1.24 o posterior (Ubuntu 24.04 y posteriores) |
| GPU | NVIDIA RTX con Tensor Cores: Turing (RTX 20) o posterior |
| Controlador | 570.65 o posterior en Windows, 570.26 o posterior en Linux |
| Runtime de NVIDIA | NVIDIA AR SDK 1.2 con la función `nvaractivespeakerdetection` y sus modelos |
| Paquete del SDK | `VisioForge.CrossPlatform.Core.Windows.x64` o `VisioForge.CrossPlatform.Core.Linux.x64` |
| Vídeo | Una velocidad de fotogramas constante de 1 a 120 fps y un tamaño de 360x360 a 3840x2160. Si la fuente tiene una velocidad variable o fuera de ese rango, coloque un `VideoRateBlock` antes del bloque. Escale una imagen más pequeña o más grande con un `VideoResizeBlock`. |

Los paquetes del SDK no incluyen el runtime de NVIDIA. Instálelo en cada equipo que ejecute el bloque. En Linux el plugin también necesita `libcairo2`, que las instalaciones de escritorio ya incluyen.

## Instalar el runtime de NVIDIA

1. Descargue NVIDIA AR SDK para Windows desde NVIDIA NGC y descomprímalo, por ejemplo en `C:\NVIDIA\ARSDK`.
2. Cree una clave de API de NGC en su cuenta de NGC.
3. En PowerShell, instale la función. El script detecta la GPU y descarga los modelos correspondientes, junto con la función de detección de rostros que Active Speaker Detection necesita:

```powershell
$Env:NGC_CLI_API_KEY = "<your-ngc-api-key>"
Set-ExecutionPolicy Bypass -Scope Process
cd C:\NVIDIA\ARSDK\features
.\install_feature.ps1 -features nvaractivespeakerdetection
```

4. Indique al SDK dónde está el runtime, de una de estas tres formas:
    - establezca `SdkPath` en la configuración con la carpeta del SDK;
    - establezca la variable de entorno `NV_AR_SDK_PATH` con esa carpeta;
    - instálelo en la carpeta predeterminada, `%ProgramFiles%\NVIDIA Corporation\NVIDIA AR SDK`.

En Linux, descomprima NVIDIA AR SDK para Linux e instale la función con `features/install_feature.sh`. La carpeta predeterminada es `/usr/local/ARSDK`. El GStreamer de la distribución también debe ofrecer `libgstcuda-1.0` y los elementos CUDA (`gstreamer1.0-plugins-bad` en Ubuntu).

El runtime se carga una vez por proceso, desde la primera carpeta usada. Para usar otra carpeta, reinicie la aplicación.

NVIDIA AR SDK tiene su propia licencia de NVIDIA. Léala antes de desplegar, sobre todo en servidores o en equipos que usan varias personas.

## Comprobar la disponibilidad

`CheckAvailability` carga el runtime, comprueba la GPU y el controlador, y carga el modelo una vez. Su estado indica qué falta:

| Estado | Significado |
| --- | --- |
| `Available` | El bloque puede ejecutarse con esta configuración. |
| `PluginNotFound` | Falta el plugin del SDK o el plugin CUDA de GStreamer (nvcodec): revise el paquete `VisioForge.CrossPlatform.Core` de su plataforma y, en Linux, GStreamer 1.24 o posterior con `libgstcuda-1.0`, el paquete `gstreamer1.0-plugins-bad` y `libcairo2`. |
| `RuntimeNotFound` | No hay NVIDIA AR SDK en la carpeta indicada ni en la predeterminada. |
| `FeatureNotInstalled` | El runtime está, pero falta Active Speaker Detection o la detección de rostros que necesita. Ejecute `install_feature.ps1`. |
| `ModelNotFound` | Las funciones están, pero faltan sus modelos o se crearon para otra GPU. Ejecute de nuevo `install_feature.ps1` en este equipo. |
| `GpuNotSupported` | No se encontró una GPU o un controlador de NVIDIA, o la GPU es anterior a Turing. |
| `DriverNotSupported` | El controlador de NVIDIA es demasiado antiguo. |
| `Error` | Otro fallo; `Message` contiene los detalles de NVIDIA. |

```csharp
var settings = new NvidiaActiveSpeakerDetectionSettings(new NvidiaActiveSpeakerAudioInput(0))
{
    SdkPath = @"C:\NVIDIA\ARSDK"
};

var availability = NvidiaActiveSpeakerDetectionBlock.CheckAvailability(settings);
if (!availability.IsAvailable)
{
    Console.WriteLine($"{availability.Status}: {availability.Message}");
    return;
}
```

La comprobación tarda unos segundos, la mayor parte en cargar el modelo. Ejecútela una vez al iniciar, no para cada pipeline.

## Configuración

| Propiedad | Valor predeterminado | Notas |
| --- | --- | --- |
| `Mode` | `Tracks` | `Tracks` o `Mixed`, vea más arriba. |
| `Inputs` | vacía | Un `NvidiaActiveSpeakerAudioInput` (ID de audio y un nombre opcional) por entrada de audio, en el orden de los pads. `Tracks`: de 1 a 5 entradas con ID distintos de 0 a 32767. `Mixed`: exactamente una. |
| `SpeakerAudioIds` | vacío | Solo `Mixed`: asigna a cada ID de interlocutor de su diarización el ID de audio que informa su rostro. De 1 a 5 interlocutores con ID de audio distintos. La actividad de un interlocutor que no está en el mapa se ignora. |
| `VoiceActivityFilter` | `Vad` | Solo `Tracks`. `Vad`: detección de actividad de voz en cada pista. `SilentTracks`: solo se descartan las pistas en silencio. `None`: cualquier sonido cuenta como voz. `Mixed` necesita `Vad`. |
| `Smoothing` | `Default` | Suavizado de la actividad de voz en el tiempo: `Off`, `Low`, `High`. `Default` es bajo con pistas y alto con audio mezclado, como en el ejemplo de NVIDIA. |
| `ShotChange` | `Auto` | `Auto` detecta los cortes del vídeo y vuelve a empezar el seguimiento de rostros tras cada uno. `None`: el vídeo es un único plano continuo. |
| `SyncTolerance` | null | La puntuación mínima de sincronía entre labios y audio, mayor que 0 y menor que 1, para que un rostro cuente como hablando. Con null se mantiene el valor predeterminado de NVIDIA. |
| `MaxSyncFaces` | null | El máximo de rostros comprobados por fotograma para la sincronía entre labios y audio, de 1 a 255. Con null se mantiene el valor predeterminado de NVIDIA. |
| `HoldVideo` | `true` | `true`: los fotogramas esperan sus resultados, vea [Retener el vídeo](#retener-el-video). |
| `DrawOverlay` | `false` | Dibuja los rostros sobre el vídeo con sus ID de pista y de audio. Necesita `HoldVideo`. |
| `SdkPath` | null | Carpeta de NVIDIA AR SDK. Con null se usa `NV_AR_SDK_PATH` y después la carpeta de instalación predeterminada. |

`Validate()` comprueba los valores. El constructor del bloque lo llama y lanza `ArgumentOutOfRangeException` o `ArgumentException` con el nombre de la propiedad incorrecta. El bloque guarda su propia copia de la configuración, así que cámbiela antes de crear el bloque.

## Eventos

`StateChanged` indica cuándo se carga el modelo y cuándo sale el primer resultado. `NvidiaActiveSpeakerStateEventArgs` contiene:

- `State`: `Initializing` mientras se carga el modelo, `Ready` en cuanto sale el primer resultado.
- `Lookahead` y `LookaheadFrames`: cuánto se retrasa el resultado respecto a su fotograma, unos tres segundos (89 fotogramas a 30 fps). El bloque los mide mientras retiene el vídeo; con `HoldVideo = false` ambos valen cero.
- `Elapsed`: cuánto tardó el inicio.

Tras una búsqueda el bloque vuelve a `Initializing`.

`SpeakerDetected` se produce una vez por fotograma, incluidos los fotogramas sin rostro. `NvidiaActiveSpeakerEventArgs` contiene:

- `Timestamp`: la posición del fotograma en el flujo.
- `Faces`: un `NvidiaActiveSpeakerFace` por rostro.

Cada `NvidiaActiveSpeakerFace` tiene:

| Propiedad | Significado |
| --- | --- |
| `TrackId` | Un número que se mantiene con el mismo rostro de un fotograma a otro. La numeración vuelve a empezar tras una búsqueda o un reinicio. |
| `AudioId` | El ID de audio asociado al rostro, o null mientras no hay ninguno. |
| `IsSpeaking` | `true` mientras el rostro habla en este fotograma. |
| `Confidence` | La seguridad del detector sobre el rostro, de 0 a 1. |
| `FaceBox` | El rectángulo del rostro en píxeles del fotograma. |

Los eventos se generan en el hilo del bus del pipeline, no en el hilo de la interfaz. Copie lo que necesite, páselo al hilo de la interfaz y vuelva; no bloquee el controlador.

## Modo Tracks

Cada interlocutor tiene su propio micrófono o su propia pista. Conecte cada uno a la siguiente entrada de audio del bloque. Cada salida de audio transmite su entrada sin cambios, retenida tanto como el vídeo. Conecte todas las salidas de audio, a un multiplexor, a un renderizador o a un `NullRendererBlock`.

```mermaid
graph LR;
    UniversalSourceBlock-->NvidiaActiveSpeakerDetectionBlock;
    Track0[UniversalSourceBlock audio 0]-->NvidiaActiveSpeakerDetectionBlock;
    Track1[UniversalSourceBlock audio 1]-->NvidiaActiveSpeakerDetectionBlock;
    NvidiaActiveSpeakerDetectionBlock-->VideoRendererBlock;
    NvidiaActiveSpeakerDetectionBlock-->AudioRendererBlock;
    NvidiaActiveSpeakerDetectionBlock-->NullRendererBlock;
```

```csharp
var pipeline = new MediaBlocksPipeline();

var video = new UniversalSourceBlock(await UniversalSourceSettings.CreateAsync(new Uri("meeting.mp4"), renderAudio: false));
var host = new UniversalSourceBlock(await UniversalSourceSettings.CreateAsync(new Uri("host.wav"), renderVideo: false));
var guest = new UniversalSourceBlock(await UniversalSourceSettings.CreateAsync(new Uri("guest.wav"), renderVideo: false));

var settings = new NvidiaActiveSpeakerDetectionSettings(
    new NvidiaActiveSpeakerAudioInput(0, "Host"),
    new NvidiaActiveSpeakerAudioInput(1, "Guest"))
{
    DrawOverlay = true
};

var detector = new NvidiaActiveSpeakerDetectionBlock(settings);
detector.SpeakerDetected += (s, e) =>
{
    foreach (var face in e.Faces.Where(f => f.IsSpeaking))
    {
        Debug.WriteLine($"{e.Timestamp}: face {face.TrackId} speaks, audio {face.AudioId}");
    }
};

pipeline.Connect(video.VideoOutput, detector.Input);
pipeline.Connect(host.AudioOutput, detector.AudioInputs[0]);
pipeline.Connect(guest.AudioOutput, detector.AudioInputs[1]);

pipeline.Connect(detector.Output, new VideoRendererBlock(pipeline, VideoView1).Input);
pipeline.Connect(detector.AudioOutputs[0], new AudioRendererBlock().Input);
pipeline.Connect(detector.AudioOutputs[1], new NullRendererBlock(MediaBlockPadMediaType.Audio).Input);

await pipeline.StartAsync();
```

Para grabar el resultado, conecte la salida de vídeo a un codificador y a un sink, por ejemplo `H264EncoderBlock` con `NVENCH264EncoderSettings` y `MP4SinkBlock`, y las salidas de audio al mismo sink.

## Modo Mixed

Una entrada de audio lleva a todos los interlocutores, y su aplicación le indica al bloque quién habla y cuándo:

- `SetSpeakerTimeline` recibe toda la línea de tiempo de una vez, como una diarización del archivo hecha antes;
- `AddSpeakerActivity(speakerId, start, end)` añade un intervalo, y `CompleteSpeakerActivity(upTo)` indica que toda la actividad hasta esa posición ya está añadida. `TimeSpan.MaxValue` significa toda.

Los tiempos son posiciones en el audio mezclado. Un fotograma espera hasta que la actividad lo cubre, así que un pipeline en directo tiene que seguir llamando a `CompleteSpeakerActivity`. Puede llamar a estos métodos antes de que el pipeline arranque y desde cualquier hilo. En el modo Tracks lanzan `InvalidOperationException`.

```csharp
var settings = new NvidiaActiveSpeakerDetectionSettings(new NvidiaActiveSpeakerAudioInput(0))
{
    Mode = NvidiaActiveSpeakerDetectionMode.Mixed
};

// Los interlocutores 0 y 1 de la diarización informan de los ID de audio 0 y 1.
settings.SpeakerAudioIds[0] = 0;
settings.SpeakerAudioIds[1] = 1;

var detector = new NvidiaActiveSpeakerDetectionBlock(settings);
detector.SetSpeakerTimeline(segments);

pipeline.Connect(source.VideoOutput, detector.Input);
pipeline.Connect(source.AudioOutput, detector.AudioInput);
pipeline.Connect(detector.Output, videoRenderer.Input);
pipeline.Connect(detector.AudioOutput, audioRenderer.Input);
```

`segments` es una lista de `SpeakerSegment`, por ejemplo la línea de tiempo que devuelve un `SpeakerDiarizationBlock` tras una primera pasada por el archivo.

## Retener el vídeo

Con `HoldVideo` (el valor predeterminado) los fotogramas esperan unos tres segundos a sus resultados. Las salidas de audio se retienen lo mismo, de modo que imagen y sonido siguen sincronizados y cada evento `SpeakerDetected` llega con su fotograma.

Con `HoldVideo = false` los fotogramas siguen de inmediato y los resultados llegan unos tres segundos después. `Timestamp` sigue indicando el fotograma al que pertenece cada resultado. Úselo cuando solo necesite los eventos y el retraso importe, por ejemplo para cambiar de cámara en una producción en directo que añade su propio retraso. La superposición necesita `HoldVideo`.

#### Información del bloque

Nombre: NvidiaActiveSpeakerDetectionBlock.

| Dirección del pin | Tipo de medio | Número de pines |
| --- | :---: | :---: |
| Entrada de vídeo | Vídeo sin comprimir | 1 |
| Salida de vídeo | Vídeo sin comprimir | 1 |
| Entrada de audio | Audio sin comprimir | De 1 a 5, una por entrada de `Inputs` |
| Salida de audio | Audio sin comprimir, la entrada transmitida | Una por entrada de audio |

## VideoCaptureCoreX

`VideoCaptureCoreX` admite el bloque en sus cadenas de vídeo y de audio. La fuente de audio de la captura pasa a ser la primera entrada de audio, así que configure una entrada en el modo Tracks:

```csharp
var block = new NvidiaActiveSpeakerDetectionBlock(
    new NvidiaActiveSpeakerDetectionSettings(new NvidiaActiveSpeakerAudioInput(0)) { DrawOverlay = true });
block.SpeakerDetected += (s, e) => Debug.WriteLine($"{e.Timestamp}: {e.Faces.Count(f => f.IsSpeaking)} speaking");

capture.Video_Processing_AddBlock(block);
capture.Audio_Processing_AddBlock(block);

await capture.StartAsync();
```

Añada el bloque a las dos cadenas. Si solo está en una, tiene más de una entrada de audio o la captura no tiene fuente de vídeo o de audio, `StartAsync` falla con un error que indica cuál. `MediaPlayerCoreX` no admite el bloque.

## Solución de problemas

- Ejecute primero `CheckAvailability`. Su mensaje indica la carpeta en la que buscó y qué falta en ella.
- El pipeline falla al arrancar con un mensaje que menciona `VideoRateBlock`: la velocidad de fotogramas de la fuente es variable, o constante pero inferior a 1 fps o superior a 120 fps. Coloque antes del bloque un `VideoRateBlock` con una velocidad dentro de ese rango.
- El pipeline falla al arrancar con un mensaje que indica el tamaño del vídeo: el bloque admite de 360x360 a 3840x2160. Coloque un `VideoResizeBlock` antes de él.
- El pipeline no arranca o se detiene: conecte todas las salidas de audio del bloque.
- Ningún rostro recibe un ID de audio: la boca del interlocutor tiene que verse y el audio tiene que ir sincronizado con el vídeo. En el modo Tracks cada pista debería llevar a un solo interlocutor. Para pistas con ruido de fondo, pruebe `VoiceActivityFilter.SilentTracks`.
- El modo Mixed no muestra nada: los fotogramas esperan la actividad de los interlocutores. Llame a `CompleteSpeakerActivity` o pase toda la línea de tiempo con `SetSpeakerTimeline`.
- Los errores durante la ejecución, como la pérdida de la GPU, llegan al evento `OnError` del pipeline con el texto de error de NVIDIA.

La NVIDIA Active Speaker Detection Demo de los ejemplos WPF de Media Blocks SDK muestra quién habla. Acepta una cámara y un micrófono, un archivo con un archivo de audio por interlocutor, o un archivo con su audio mezclado y una diarización.

## Plataformas

Windows x64 y Linux x64 con una GPU NVIDIA RTX.
