---
title: NVIDIA TrueHDR, conversión de SDR a HDR10 en C# .NET
description: Convierta video SDR a HDR10 en GPU NVIDIA RTX con NvidiaTrueHdrBlock en Media Blocks SDK y los motores X para .NET, y grabe archivos HEVC Main10.
sidebar_label: TrueHDR
tags:
  - Media Blocks SDK
  - Media Player SDK
  - Video Capture SDK
  - .NET
  - Windows
  - Linux
primary_api_classes:
  - NvidiaTrueHdrBlock
  - NvidiaTrueHdrVideoEffect
  - NvidiaTrueHdrSettings
  - NvidiaTrueHdrMasteringDisplay

---

# NVIDIA TrueHDR

[Media Blocks SDK .NET](https://www.visioforge.com/media-blocks-sdk-net){ .md-button .md-button--primary target="_blank" }

NVIDIA TrueHDR ejecuta un modelo de IA en una GPU RTX que convierte video SDR en HDR10. El SDK lo ofrece mediante `NvidiaTrueHdrBlock` en pipelines de Media Blocks y mediante `NvidiaTrueHdrVideoEffect` en `MediaPlayerCoreX` y `VideoCaptureCoreX`.

La salida conserva el tamaño y la frecuencia de fotogramas de la entrada. Es video de 10 bits con primarios BT.2020 y la transferencia PQ (SMPTE ST 2084), el formato de color de HDR10. Para conservarlo como HDR10 en un archivo, codifíquelo con NVENC HEVC Main10. Para verlo en HDR, reprodúzcalo en una pantalla con HDR activado en Windows.

## Requisitos

| Elemento | Requisito |
| --- | --- |
| Sistema operativo | Windows x64, o Linux x64 con GStreamer 1.24 o posterior (Ubuntu 24.04 y posteriores) |
| GPU | NVIDIA RTX con Tensor Cores: Turing (RTX 20) o posterior |
| Controlador | 570.65 o posterior |
| Runtime de NVIDIA | NVIDIA Video Effects (VFX) SDK 1.3 con la función `nvvfxtruehdr` |
| Paquete del SDK | `VisioForge.CrossPlatform.Core.Windows.x64` o `VisioForge.CrossPlatform.Core.Linux.x64` |
| Archivo HDR10 | Una GPU NVIDIA con codificación NVENC HEVC de 10 bits |
| Imagen HDR | Una pantalla con HDR activado en la configuración de pantalla de Windows |

Los paquetes del SDK no incluyen el runtime de NVIDIA. Instálelo en cada equipo que ejecute el efecto.

## Instalar el runtime de NVIDIA

1. Descargue NVIDIA VFX SDK para Windows desde NVIDIA NGC y descomprímalo, por ejemplo en `C:\NVIDIA\VideoFX`.
2. Cree una clave de API de NGC en su cuenta de NGC.
3. En PowerShell, instale la función TrueHDR:

```powershell
$Env:NGC_CLI_API_KEY = "<your-ngc-api-key>"
Set-ExecutionPolicy Bypass -Scope Process
cd C:\NVIDIA\VideoFX\features
.\install_feature.ps1 -features nvvfxtruehdr
```

4. Indique al SDK dónde está el runtime, de una de estas tres formas:
    - asigne a `SdkPath` en la configuración la carpeta del SDK;
    - asigne esa carpeta a la variable de entorno `NV_VIDEO_EFFECTS_PATH`;
    - instálelo en la carpeta predeterminada, `%ProgramFiles%\NVIDIA Corporation\NVIDIA Video Effects`.

En Linux, instale NVIDIA VFX SDK para Linux como se describe en la guía [Get Started on Linux](https://docs.nvidia.com/maxine/vfx/LinuxVFXSDK/GetStartedonLinux.html) de NVIDIA y la función `nvvfxtruehdr` con `features/install_feature.sh`. La carpeta predeterminada allí es `/usr/local/VideoFX`. El GStreamer de la distribución también debe proporcionar `libgstcuda-1.0` y los elementos CUDA (`gstreamer1.0-plugins-bad` en Ubuntu).

El runtime se carga una vez por proceso, desde la primera carpeta utilizada. Para usar otra carpeta, reinicie la aplicación. Un mismo runtime sirve a TrueHDR, Video Super Resolution y Video Frame Generation: instale todas las funciones que use en la misma carpeta.

NVIDIA VFX SDK tiene su propia licencia de NVIDIA. Léala antes de desplegar, sobre todo en servidores o en equipos que usan varias personas.

## Comprobar la disponibilidad

`CheckAvailability` carga el runtime, comprueba la GPU y el controlador, y ejecuta el efecto una vez sobre un fotograma de prueba. Su estado indica lo que falta:

| Estado | Significado |
| --- | --- |
| `Available` | El efecto puede ejecutarse con esta configuración. |
| `PluginNotFound` | Falta el plugin del SDK: compruebe el paquete `VisioForge.CrossPlatform.Core.Windows.x64` o `.Linux.x64`. |
| `RuntimeNotFound` | No hay runtime de NVIDIA VFX en la carpeta indicada ni en la predeterminada. |
| `FeatureNotInstalled` | El runtime está, pero la función TrueHDR no. Ejecute `install_feature.ps1 -features nvvfxtruehdr`. |
| `GpuNotSupported` | La GPU es anterior a Turing. |
| `DriverNotSupported` | El controlador de NVIDIA es demasiado antiguo. |
| `Error` | Otro fallo; `Message` contiene los detalles de NVIDIA. |

```csharp
var settings = new NvidiaTrueHdrSettings
{
    SdkPath = @"C:\NVIDIA\VideoFX"
};

var availability = NvidiaTrueHdrBlock.CheckAvailability(settings);
if (!availability.IsAvailable)
{
    Console.WriteLine($"{availability.Status}: {availability.Message}");
    return;
}
```

La comprobación carga el modelo, lo que tarda uno o dos segundos. Ejecútela una vez al iniciar, no para cada archivo.

## Configuración

| Propiedad | Valor predeterminado | Rango | Notas |
| --- | --- | --- | --- |
| `Contrast` | 100 | 0 a 200 | Contraste de la imagen HDR. Se puede cambiar durante la reproducción. |
| `Saturation` | 100 | 0 a 200 | Saturación del color. Se puede cambiar durante la reproducción. |
| `MiddleGray` | 50 | 10 a 100 | Brillo de los tonos medios. Se puede cambiar durante la reproducción. |
| `PeakLuminance` | 650 | 400 a 2000 | Luz más intensa en nits. Ajústela al brillo máximo de la pantalla de destino. Se puede cambiar durante la reproducción. |
| `Debanding` | true | | Suaviza el bandeado en los degradados. Se puede cambiar durante la reproducción. |
| `MasteringDisplay` | null | | Descripción de la pantalla de masterización que se escribe en el archivo. Consulte [Metadatos HDR10](#metadatos-hdr10). |
| `MaxContentLightLevel` | 0 | 0 a 65535 | MaxCLL en nits que se escribe en el archivo; 0 no escribe nada. |
| `MaxFrameAverageLightLevel` | 0 | 0 a 65535 | MaxFALL en nits; no mayor que `MaxContentLightLevel`. |
| `SdkPath` | null | | Carpeta de NVIDIA VFX SDK. Con null se usa `NV_VIDEO_EFFECTS_PATH` y después la carpeta de instalación predeterminada. |

`Validate()` comprueba los valores; el constructor del bloque y el efecto lo llaman y lanzan `ArgumentOutOfRangeException` con el nombre de la propiedad incorrecta.

## Metadatos HDR10

Cada fotograma que produce el efecto lleva las etiquetas de señal HDR10: primarios BT.2020, la transferencia PQ y la matriz BT.2020 de luminancia no constante. El codificador las escribe en el archivo, y los reproductores las usan para reconocer HDR10.

La pantalla de masterización (`MasteringDisplay`) y los niveles de luz (`MaxContentLightLevel`, `MaxFrameAverageLightLevel`) son metadatos estáticos de HDR10. Describen la pantalla en la que se etalonó el video y su píxel y su fotograma más brillantes. El SDK solo los escribe cuando usted los establece, porque no puede medirlos por usted: con valores incorrectos, un televisor ajusta los tonos peor que sin ningún valor.

```csharp
var settings = new NvidiaTrueHdrSettings
{
    PeakLuminance = 1000,
    MasteringDisplay = NvidiaTrueHdrMasteringDisplay.DisplayP3D65(maxLuminance: 1000, minLuminance: 0.005),
    MaxContentLightLevel = 1000,
    MaxFrameAverageLightLevel = 400,
};
```

`NvidiaTrueHdrMasteringDisplay.DisplayP3D65` rellena los primarios de Display P3 con el punto blanco D65, la descripción habitual de un monitor de masterización HDR10. Para otro monitor, establezca usted mismo `RedX` ... `WhiteY` (CIE 1931 xy) y `MaxLuminance`, `MinLuminance` (nits).

## Pipeline de Media Blocks

```mermaid
graph LR;
    UniversalSourceBlock-->NvidiaTrueHdrBlock-->HEVCEncoderBlock-->MP4SinkBlock;
```

Convierta un archivo SDR en un archivo MP4 HDR10:

```csharp
var pipeline = new MediaBlocksPipeline();

var source = new UniversalSourceBlock(await UniversalSourceSettings.CreateAsync(new Uri("input.mp4")));

var trueHdr = new NvidiaTrueHdrBlock(new NvidiaTrueHdrSettings { PeakLuminance = 1000 });

// HDR10 necesita un codificador HEVC de 10 bits
var encoder = new HEVCEncoderBlock(new NVENCHEVCEncoderSettings { Profile = NVENCHEVCProfile.Main10 });
var aac = new AACEncoderBlock();
var sink = new MP4SinkBlock(new MP4SinkSettings("output-hdr10.mp4"));

pipeline.Connect(source.VideoOutput, trueHdr.Input);
pipeline.Connect(trueHdr.Output, encoder.Input);
pipeline.Connect(encoder.Output, sink.CreateNewInput(MediaBlockPadMediaType.Video));
pipeline.Connect(source.AudioOutput, aac.Input);
pipeline.Connect(aac.Output, sink.CreateNewInput(MediaBlockPadMediaType.Audio));

await pipeline.StartAsync();
```

Un codificador de 8 bits después del bloque, como H.264, reduce la imagen a 8 bits y no escribe la señalización HDR10, de modo que el archivo se ve deslavado. Use `HEVCEncoderBlock` con `NVENCHEVCEncoderSettings { Profile = NVENCHEVCProfile.Main10 }`.

Para la vista previa, conecte el bloque a `VideoRendererBlock`. En Windows con HDR activado, el renderizador muestra la imagen HDR10. En una pantalla SDR, o con `Settings.HDRMode` en `VideoHDRMode.SDR`, ajusta los tonos de la imagen a SDR para la vista previa; una grabación hecha al mismo tiempo sigue siendo HDR10.

Para cambiar un control creativo durante la reproducción:

```csharp
trueHdr.Settings.PeakLuminance = 1500;
trueHdr.Settings.Contrast = 120;
trueHdr.ApplySettings();
```

La pantalla de masterización, los niveles de luz y la carpeta del SDK se establecen antes de iniciar el pipeline.

El bloque puede ir después de `NvidiaVideoSuperResolutionBlock`: primero se escala y después se convierte a HDR10.

#### Información del bloque

Nombre: NvidiaTrueHdrBlock.

| Dirección del pin | Tipo de medio | Número de pines |
| --- | :---: | :---: |
| Entrada de video | Video sin comprimir | 1 |
| Salida de video | Video sin comprimir, HDR10 de 10 bits (P010) | 1 |

## Video de entrada

El efecto trabaja con video SDR. Su entrada es RGBA de 8 bits en la GPU: el video SDR de 10 bits se convierte a 8 bits antes del efecto, y el SDK lo registra una vez. El video que ya es HDR (transferencia PQ o HLG) se rechaza con un error, para no convertir dos veces el video HDR.

## MediaPlayerCoreX y VideoCaptureCoreX

El mismo efecto funciona en los motores X. Agréguelo antes de iniciar la reproducción o la captura:

```csharp
var settings = new NvidiaTrueHdrSettings { PeakLuminance = 1000 };
await player.Video_Effects_AddOrUpdateAsync(new NvidiaTrueHdrVideoEffect(settings));
await player.PlayAsync();
```

`VideoCaptureCoreX` acepta el efecto de la misma forma mediante `Video_Effects_AddOrUpdateAsync`. Para cambiar un control creativo mientras el motor está en marcha, modifique `Settings` en el efecto y llame a `OnUpdateCall()`. El efecto cambia el formato del video, por lo que un `VideoCaptureCoreX` en marcha rechaza `Video_Effects_AddOrUpdateAsync` para él, y ninguno de los dos motores lo quita mientras está en marcha.

Con el efecto activado, cada salida de `VideoCaptureCoreX` que recibe video debe codificarlo con NVENC HEVC Main10. En caso contrario, `StartAsync` devuelve false y `OnError` indica qué establecer:

```csharp
capture.Outputs_Add(new MP4Output("capture-hdr10.mp4")
{
    Video = new NVENCHEVCEncoderSettings { Profile = NVENCHEVCProfile.Main10 }
}, autostart: true);
```

Live Video Compositor no acepta el efecto en su salida compuesta. Use `NvidiaTrueHdrBlock` en un pipeline de Media Blocks.

## Solución de problemas

- **El archivo se ve deslavado o gris.** El reproductor o la pantalla muestran HDR10 como SDR. Compruebe que el archivo es HEVC Main 10 con la transferencia PQ y reprodúzcalo con HDR activado.
- **`StartAsync` devuelve false en `VideoCaptureCoreX`.** Una salida codifica el video con algo distinto de NVENC HEVC Main10; `OnError` indica qué salida.
- **"This input is already HDR".** La fuente ya es HDR10 o HLG. Reprodúzcala sin el efecto.
- **`FeatureNotInstalled`.** La carpeta del runtime no tiene la función TrueHDR: ejecute `install_feature.ps1 -features nvvfxtruehdr` en esa carpeta.

## Medir el rendimiento

El coste depende de la GPU y del tamaño del fotograma. Mida en su hardware de destino: pase un archivo por el efecto hacia un codificador y un sink de archivo sin renderizador, para que el pipeline funcione tan rápido como lo permita la GPU, y divida el número de fotogramas entre el tiempo transcurrido. La carga del modelo tarda un segundo o más al iniciarse el efecto, así que déjela fuera de la frecuencia de fotogramas.

La demo NVIDIA TrueHDR Demo de los ejemplos WPF de Media Blocks SDK convierte un archivo, lo muestra y graba un archivo MP4 HDR10.

## Plataformas

Windows x64 y Linux x64 con una GPU NVIDIA RTX.
