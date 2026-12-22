---
title: NVIDIA Video Super Resolution en pipelines C# .NET
description: Escale, elimine ruido y desenfoque de video en GPU NVIDIA RTX con NvidiaVideoSuperResolutionBlock en Media Blocks SDK y los motores X para .NET.
sidebar_label: Superresolución de video
tags:
  - Media Blocks SDK
  - Media Player SDK
  - Video Capture SDK
  - .NET
  - Windows
  - Linux
primary_api_classes:
  - NvidiaVideoSuperResolutionBlock
  - NvidiaVideoSuperResolutionVideoEffect
  - NvidiaVideoSuperResolutionSettings
  - NvidiaVideoSuperResolutionMode

---

# NVIDIA Video Super Resolution

[Media Blocks SDK .NET](https://www.visioforge.com/media-blocks-sdk-net){ .md-button .md-button--primary target="_blank" }

NVIDIA Video Super Resolution (VSR) ejecuta un modelo de IA en una GPU RTX. Escala el video a una resolución mayor o elimina el ruido o el desenfoque manteniendo el tamaño original. El SDK lo ofrece mediante `NvidiaVideoSuperResolutionBlock` en pipelines de Media Blocks y mediante `NvidiaVideoSuperResolutionVideoEffect` en `MediaPlayerCoreX` y `VideoCaptureCoreX`.

Los fotogramas permanecen en la memoria de la GPU desde la carga hasta la descarga. El efecto acepta video de 8 y de 10 bits. En un pipeline de Media Blocks, el video de 10 bits sigue siendo de 10 bits a través del efecto, de modo que un codificador de 10 bits posterior recibe fotogramas de 10 bits.

## Requisitos

| Elemento | Requisito |
| --- | --- |
| Sistema operativo | Windows x64, o Linux x64 con GStreamer 1.24 o posterior (Ubuntu 24.04 y posteriores) |
| GPU | NVIDIA RTX con Tensor Cores: Turing (RTX 20) o posterior. Los modos Streaming requieren Ampere (RTX 30) o posterior. |
| Controlador | 570.65 o posterior. Los dispositivos Tesla Compute Cluster (TCC) requieren R595 o posterior. |
| Runtime de NVIDIA | NVIDIA Video Effects (VFX) SDK 1.3 con la función `nvvfxvideosuperres` y sus modelos |
| Paquete del SDK | `VisioForge.CrossPlatform.Core.Windows.x64` o `VisioForge.CrossPlatform.Core.Linux.x64` |

Los paquetes del SDK no incluyen el runtime de NVIDIA. Instálelo en cada equipo que ejecute el efecto.

## Instalar el runtime de NVIDIA

1. Descargue NVIDIA VFX SDK para Windows desde NVIDIA NGC y descomprímalo, por ejemplo en `C:\NVIDIA\VideoFX`.
2. Cree una clave de API de NGC en su cuenta de NGC.
3. En PowerShell, instale la función VSR. El script detecta la GPU y descarga los modelos correspondientes:

```powershell
$Env:NGC_CLI_API_KEY = "<your-ngc-api-key>"
Set-ExecutionPolicy Bypass -Scope Process
cd C:\NVIDIA\VideoFX\features
.\install_feature.ps1 -features nvvfxvideosuperres
```

4. Indique al SDK dónde está el runtime, de una de estas tres formas:
    - asigne a `SdkPath` en la configuración la carpeta del SDK;
    - asigne esa carpeta a la variable de entorno `NV_VIDEO_EFFECTS_PATH`;
    - instale en la carpeta predeterminada, `%ProgramFiles%\NVIDIA Corporation\NVIDIA Video Effects`.

En Linux, instale NVIDIA VFX SDK para Linux como se describe en la guía [Get Started on Linux](https://docs.nvidia.com/maxine/vfx/LinuxVFXSDK/GetStartedonLinux.html) de NVIDIA y la función `nvvfxvideosuperres` con `features/install_feature.sh`. Allí la carpeta predeterminada es `/usr/local/VideoFX`. El GStreamer de la distribución también debe proporcionar `libgstcuda-1.0` y los elementos CUDA (`gstreamer1.0-plugins-bad` en Ubuntu).

El runtime se carga una sola vez por proceso, desde la primera carpeta utilizada. Para usar otra carpeta, reinicie la aplicación.

NVIDIA VFX SDK tiene su propia licencia de NVIDIA. Léala antes de la implementación, sobre todo en servidores o en equipos que usan varias personas.

## Comprobar la disponibilidad

`CheckAvailability` carga el runtime, comprueba la GPU y el controlador, y ejecuta el efecto una vez sobre un fotograma de prueba. Su estado indica qué falta:

| Estado | Significado |
| --- | --- |
| `Available` | El efecto puede ejecutarse con esta configuración. |
| `PluginNotFound` | Falta el complemento del SDK: compruebe el paquete `VisioForge.CrossPlatform.Core.Windows.x64`. |
| `RuntimeNotFound` | No hay runtime NVIDIA VFX en la carpeta indicada ni en la predeterminada. |
| `FeatureNotInstalled` | El runtime está presente, pero la función VSR o sus modelos no. Ejecute `install_feature.ps1`. |
| `GpuNotSupported` | La GPU es anterior a Turing. |
| `DriverNotSupported` | El controlador NVIDIA es demasiado antiguo. |
| `ModeNotSupported` | El modo requiere una GPU más reciente, por ejemplo un modo Streaming en Turing. |
| `Error` | Otro fallo; `Message` contiene los detalles de NVIDIA. |

```csharp
var settings = new NvidiaVideoSuperResolutionSettings(1920, 1080)
{
    SdkPath = @"C:\NVIDIA\VideoFX"
};

var availability = NvidiaVideoSuperResolutionBlock.CheckAvailability(settings);
if (!availability.IsAvailable)
{
    Console.WriteLine($"{availability.Status}: {availability.Message}");
    return;
}
```

La comprobación carga el modelo, lo que tarda uno o dos segundos. Ejecútela una vez al iniciar, no para cada archivo.

## Modos

| Modo | Qué hace | Tamaño de salida |
| --- | --- | --- |
| `Low`, `Medium`, `High`, `Ultra` | Escala con reconstrucción de detalles | `Width` x `Height` |
| `DenoiseLow` ... `DenoiseUltra` | Elimina el ruido | Tamaño de entrada |
| `DeblurLow` ... `DeblurUltra` | Elimina el desenfoque | Tamaño de entrada |
| `HighBitrateLow` ... `HighBitrateUltra` | Escala video limpio de alta tasa de bits | `Width` x `Height`, o el tamaño de entrada si es 0 |
| `StreamingMedium`, `StreamingUltra` | Escala video de streaming comprimido (Ampere o posterior) | `Width` x `Height` |

Los niveles más altos dan mejor calidad y requieren más tiempo de GPU.

## Configuración

| Propiedad | Valor predeterminado | Notas |
| --- | --- | --- |
| `Mode` | `High` | Uno de los valores de `NvidiaVideoSuperResolutionMode`. |
| `Width`, `Height` | 0 | Tamaño de salida de los modos de escalado. Asigne ambos o deje ambos en 0 para mantener el tamaño de entrada. La salida no puede ser menor que la entrada. Los modos de eliminación de ruido y de desenfoque requieren 0. |
| `Strength` | 0.4 | Intensidad de la mejora, de 0 (solo escalado) a 1. Puede cambiarse durante la reproducción. |
| `SdkPath` | null | Carpeta de NVIDIA VFX SDK. Con null se usa `NV_VIDEO_EFFECTS_PATH` y después la carpeta de instalación predeterminada. |

`Validate()` comprueba los valores; el constructor del bloque y el efecto lo llaman y lanzan `ArgumentOutOfRangeException` o `ArgumentException` con el nombre de la propiedad incorrecta.

Para obtener la mejor calidad, mantenga la relación de aspecto de la entrada. NVIDIA recomienda una entrada de al menos 360p.

## Pipeline de Media Blocks

```mermaid
graph LR;
    UniversalSourceBlock-->NvidiaVideoSuperResolutionBlock-->VideoRendererBlock;
```

```csharp
var pipeline = new MediaBlocksPipeline();

var source = new UniversalSourceBlock(await UniversalSourceSettings.CreateAsync(new Uri("input.mp4"), renderAudio: false));

// Escalar de 720p a 1080p
var vsr = new NvidiaVideoSuperResolutionBlock(new NvidiaVideoSuperResolutionSettings(1920, 1080, NvidiaVideoSuperResolutionMode.High));

var renderer = new VideoRendererBlock(pipeline, VideoView1);

pipeline.Connect(source.VideoOutput, vsr.Input);
pipeline.Connect(vsr.Output, renderer.Input);

await pipeline.StartAsync();
```

Para grabar el resultado, conecte la salida del bloque a un codificador y a un sink, por ejemplo `H264EncoderBlock` con `NVENCH264EncoderSettings` y `MP4SinkBlock`. Para video de 10 bits, use `HEVCEncoderBlock` con `NVENCHEVCEncoderSettings { Profile = NVENCHEVCProfile.Main10 }`.

Para cambiar la intensidad durante la reproducción:

```csharp
vsr.Settings.Strength = 0.8;
vsr.ApplySettings();
```

El modo y el tamaño de salida se configuran antes de iniciar el pipeline.

#### Información del bloque

Nombre: NvidiaVideoSuperResolutionBlock.

| Dirección del pin | Tipo de medio | Número de pines |
| --- | :---: | :---: |
| Entrada de video | Video sin comprimir | 1 |
| Salida de video | Video sin comprimir | 1 |

## MediaPlayerCoreX y VideoCaptureCoreX

El mismo efecto funciona en los motores X. Agréguelo antes de iniciar la reproducción o la captura:

```csharp
var settings = new NvidiaVideoSuperResolutionSettings(1920, 1080);
await player.Video_Effects_AddOrUpdateAsync(new NvidiaVideoSuperResolutionVideoEffect(settings));
await player.PlayAsync();
```

`VideoCaptureCoreX` recibe el efecto del mismo modo, con `Video_Effects_AddOrUpdateAsync`. Para cambiar la intensidad con el motor en marcha, asigne `Settings.Strength` en el efecto y llame a `OnUpdateCall()`. El efecto cambia el tamaño del fotograma, por lo que `VideoCaptureCoreX` en marcha rechaza `Video_Effects_AddOrUpdateAsync` para él, y ningún motor lo quita mientras está en marcha. Detenga el motor para cambiar el modo o el tamaño.

## Medir el rendimiento

El rendimiento depende de la GPU, del modo y de los tamaños de entrada y salida. Mídalo en su hardware de destino:

- cuente los fotogramas después del efecto con `VideoSampleGrabberBlock` y divida por el tiempo transcurrido;
- o procese un archivo a través del efecto hacia un codificador y un sink de archivo: sin renderizador, el pipeline funciona tan rápido como lo permite la GPU.

Cargar el modelo tarda un segundo o más al iniciarse el efecto, así que no incluya el primer fotograma en la tasa de fotogramas.

La demo NVIDIA Video Super Resolution Demo, entre los ejemplos WPF de Media Blocks SDK, muestra la tasa de fotogramas y el tiempo hasta el primer fotograma.

## Plataformas

Windows x64 y Linux x64 con una GPU NVIDIA RTX.
