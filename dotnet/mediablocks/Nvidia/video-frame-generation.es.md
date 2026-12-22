---
title: NVIDIA Video Frame Generation en pipelines C# .NET
description: Duplique o cuadruplique la frecuencia de fotogramas en GPU NVIDIA RTX con NvidiaVideoFrameGenerationBlock en Media Blocks SDK y los motores X.
sidebar_label: Generación de fotogramas
tags:
  - Media Blocks SDK
  - Media Player SDK
  - Video Capture SDK
  - .NET
  - Windows
  - Linux
primary_api_classes:
  - NvidiaVideoFrameGenerationBlock
  - NvidiaVideoFrameGenerationVideoEffect
  - NvidiaVideoFrameGenerationSettings
  - NvidiaVideoFrameGenerationMultiplier

---

# NVIDIA Video Frame Generation

[Media Blocks SDK .NET](https://www.visioforge.com/media-blocks-sdk-net){ .md-button .md-button--primary target="_blank" }

NVIDIA Video Frame Generation ejecuta en una GPU RTX un modelo de IA que crea fotogramas nuevos entre dos fotogramas del origen. Así, un video de 30 fps se reproduce a 60 o 120 fps. El SDK lo ofrece mediante `NvidiaVideoFrameGenerationBlock` en pipelines de Media Blocks y mediante `NvidiaVideoFrameGenerationVideoEffect` en `MediaPlayerCoreX` y `VideoCaptureCoreX`.

Cada fotograma del origen sale sin cambios, con su propia marca de tiempo. Los fotogramas generados se sitúan a intervalos iguales entre dos fotogramas del origen, de modo que el video dura lo mismo que antes y sigue sincronizado con el audio. Con una frecuencia de fotogramas variable, cada fotograma generado divide su propio intervalo. El tamaño y el formato de los fotogramas no cambian; se admite video de 8 y de 10 bits, y los fotogramas permanecen en la memoria de la GPU desde la carga hasta la descarga.

## Cómo se marcan los fotogramas en el tiempo

Con un multiplicador M, cada intervalo del origen entre el fotograma A y el fotograma B recibe M-1 fotogramas nuevos en A + (B-A)·k/M. El fotograma original A sale primero, con una duración de (B-A)/M. El último fotograma del flujo conserva su propia duración.

El efecto necesita ver el fotograma B antes de escribir los fotogramas entre A y B, por lo que la salida va un fotograma del origen por detrás de la entrada. La latencia del pipeline aumenta en la duración de un fotograma del origen.

No se generan fotogramas a través de:

- el final del flujo, una búsqueda, un vaciado (flush) o un nuevo segmento;
- un cambio de caps;
- un evento de hueco (gap) o un búfer marcado como discontinuidad;
- una marca de tiempo que retrocede;
- un intervalo de más de cuatro fotogramas del origen, o de más de un segundo cuando el origen no tiene frecuencia de fotogramas.

En estos casos, el fotograma anterior a la interrupción sale solo, con su propia duración, y la generación se reanuda a partir del siguiente par.

## Requisitos

| Elemento | Requisito |
| --- | --- |
| Sistema operativo | Windows x64, o Linux x64 con GStreamer 1.24 o posterior (Ubuntu 24.04 y posteriores) |
| GPU | NVIDIA RTX con Tensor Cores: Ada (RTX 40) o posterior |
| Controlador | 570.65 o posterior |
| Runtime de NVIDIA | NVIDIA Video Effects (VFX) SDK 1.3 con la función `nvvfxvideoframegeneration` y sus modelos |
| Paquete del SDK | `VisioForge.CrossPlatform.Core.Windows.x64` o `VisioForge.CrossPlatform.Core.Linux.x64` |

Los paquetes del SDK no incluyen el runtime de NVIDIA. Instálelo en cada equipo que ejecute el efecto. En Linux, el GStreamer de la distribución también debe proporcionar `libgstcuda-1.0` y los elementos CUDA (`gstreamer1.0-plugins-bad` en Ubuntu).

## Instalar el runtime de NVIDIA

En Windows:

1. Descargue NVIDIA VFX SDK para Windows desde NVIDIA NGC y descomprímalo, por ejemplo en `C:\NVIDIA\VideoFX`.
2. Cree una clave de API de NGC en su cuenta de NGC.
3. En PowerShell, instale la función. El script detecta la GPU y descarga los modelos correspondientes:

```powershell
$Env:NGC_CLI_API_KEY = "<your-ngc-api-key>"
Set-ExecutionPolicy Bypass -Scope Process
cd C:\NVIDIA\VideoFX\features
.\install_feature.ps1 -features nvvfxvideoframegeneration
```

En Linux, instale NVIDIA VFX SDK para Linux como se describe en la guía [Get Started on Linux](https://docs.nvidia.com/maxine/vfx/LinuxVFXSDK/GetStartedonLinux.html) de NVIDIA y, después, instale la función `nvvfxvideoframegeneration` con `features/install_feature.sh`.

Luego indique al SDK dónde está el runtime, de una de estas tres formas:

- asigne a `SdkPath` en la configuración la carpeta del SDK;
- asigne esa carpeta a la variable de entorno `NV_VIDEO_EFFECTS_PATH`;
- instale en la carpeta predeterminada: `%ProgramFiles%\NVIDIA Corporation\NVIDIA Video Effects` en Windows, `/usr/local/VideoFX` en Linux.

El runtime se carga una sola vez por proceso, desde la primera carpeta utilizada. Para usar otra carpeta, reinicie la aplicación.

NVIDIA VFX SDK tiene su propia licencia de NVIDIA. Léala antes de la implementación, sobre todo en servidores o en equipos que usan varias personas.

## Comprobar la disponibilidad

`CheckAvailability` carga el runtime, comprueba la GPU y el controlador, y genera un fotograma de prueba. Su estado indica qué falta:

| Estado | Significado |
| --- | --- |
| `Available` | El efecto puede ejecutarse con esta configuración. |
| `PluginNotFound` | Falta el plugin del SDK: revise el paquete `VisioForge.CrossPlatform.Core` de su plataforma y, en Linux, GStreamer 1.24 con `libgstcuda-1.0`. |
| `RuntimeNotFound` | No hay runtime de NVIDIA VFX en la carpeta indicada ni en la predeterminada. |
| `FeatureNotInstalled` | El runtime está instalado, pero la función Video Frame Generation o sus modelos no. Instale la función. |
| `GpuNotSupported` | La GPU es anterior a Ada (RTX 40). |
| `DriverNotSupported` | El controlador de NVIDIA es demasiado antiguo. |
| `Error` | Otro fallo; `Message` contiene los detalles de NVIDIA. |

```csharp
var settings = new NvidiaVideoFrameGenerationSettings(NvidiaVideoFrameGenerationMultiplier.X2)
{
    SdkPath = @"C:\NVIDIA\VideoFX"
};

var availability = NvidiaVideoFrameGenerationBlock.CheckAvailability(settings);
if (!availability.IsAvailable)
{
    Console.WriteLine($"{availability.Status}: {availability.Message}");
    return;
}
```

La comprobación carga el modelo, lo que tarda uno o dos segundos. Ejecútela una vez al iniciar, no para cada archivo.

## Configuración

| Propiedad | Valor predeterminado | Notas |
| --- | --- | --- |
| `Multiplier` | `X2` | `X2` duplica la frecuencia de fotogramas, `X4` la multiplica por cuatro. |
| `Quality` | `Medium` | `Low`, `Medium` o `High`. Una calidad mayor requiere más tiempo de GPU. |
| `AutomaticShotChangeDetection` | `true` | NVIDIA detecta los cortes de escena y repite el fotograma en lugar de mezclar dos escenas. |
| `SdkPath` | null | Carpeta de NVIDIA VFX SDK. Con null se usa `NV_VIDEO_EFFECTS_PATH` y, después, la carpeta de instalación predeterminada. |

`Validate()` comprueba los valores; el constructor del bloque y el efecto lo llaman y lanzan `ArgumentOutOfRangeException` con el nombre de la propiedad incorrecta. La configuración se aplica al iniciar el pipeline. Para cambiarla, detenga el pipeline e inícielo de nuevo.

## Pipeline de Media Blocks

```mermaid
graph LR;
    UniversalSourceBlock-->NvidiaVideoFrameGenerationBlock-->VideoRendererBlock;
```

```csharp
var pipeline = new MediaBlocksPipeline();

var source = new UniversalSourceBlock(await UniversalSourceSettings.CreateAsync(new Uri("input.mp4"), renderAudio: false));

// 30 fps de entrada, 60 fps de salida
var vfg = new NvidiaVideoFrameGenerationBlock(new NvidiaVideoFrameGenerationSettings(NvidiaVideoFrameGenerationMultiplier.X2));

var renderer = new VideoRendererBlock(pipeline, VideoView1);

pipeline.Connect(source.VideoOutput, vfg.Input);
pipeline.Connect(vfg.Output, renderer.Input);

await pipeline.StartAsync();
```

Para grabar el resultado, conecte la salida del bloque a un codificador y a un sink, por ejemplo `H264EncoderBlock` con `NVENCH264EncoderSettings` y `MP4SinkBlock`. El archivo recibe la nueva frecuencia de fotogramas. Para video de 10 bits, use `HEVCEncoderBlock` con `NVENCHEVCEncoderSettings { Profile = NVENCHEVCProfile.Main10 }`.

#### Información del bloque

Nombre: NvidiaVideoFrameGenerationBlock.

| Dirección del pin | Tipo de medio | Número de pines |
| --- | :---: | :---: |
| Entrada de video | Video sin comprimir | 1 |
| Salida de video | Video sin comprimir | 1 |

## MediaPlayerCoreX y VideoCaptureCoreX

El mismo efecto funciona en los motores X. Agréguelo antes de que empiece la reproducción o la captura:

```csharp
var settings = new NvidiaVideoFrameGenerationSettings(NvidiaVideoFrameGenerationMultiplier.X2);
await player.Video_Effects_AddOrUpdateAsync(new NvidiaVideoFrameGenerationVideoEffect(settings));
await player.PlayAsync();
```

`VideoCaptureCoreX` acepta el efecto de la misma forma mediante `Video_Effects_AddOrUpdateAsync`, y sus salidas graban con la nueva frecuencia de fotogramas. Se sincronizan con el reloj aunque `Video_Output_IsSync` o `Audio_Output_IsSync` sea false, porque los fotogramas generados les llegan junto con su original. El efecto cambia la frecuencia de fotogramas, por lo que un motor en ejecución rechaza `Video_Effects_AddOrUpdateAsync` para él y no lo quita. Detenga el motor para agregar, cambiar o quitar el efecto. Live Video Compositor no acepta el efecto en su salida compuesta, porque sus salidas funcionan a la frecuencia de fotogramas del compositor.

## Medir el rendimiento

El coste depende de la GPU, del tamaño del fotograma, del multiplicador y de la calidad. Mida en el hardware de destino:

- cuente los fotogramas después del efecto con `VideoSampleGrabberBlock` y divida entre el tiempo transcurrido;
- o pase un archivo por el efecto hacia un codificador y un sink de archivo: sin renderizador, el pipeline funciona tan rápido como lo permite la GPU.

Cargar el modelo tarda un segundo o más cuando el efecto se inicia, así que deje el primer fotograma fuera de la frecuencia de fotogramas.

La demo NVIDIA Video Frame Generation Demo de los ejemplos WPF de Media Blocks SDK muestra la frecuencia de fotogramas de salida y el tiempo hasta el primer fotograma.

## Plataformas

Windows x64 y Linux x64 con una GPU NVIDIA RTX serie 40 o posterior.

## Consulte también

- [NVIDIA Video Super Resolution](video-super-resolution.md): escalado, eliminación de ruido y de desenfoque con IA sobre el mismo runtime de NVIDIA.
