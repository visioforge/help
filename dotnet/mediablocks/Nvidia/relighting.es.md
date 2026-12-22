---
title: NVIDIA Relighting y fondos con panoramas HDRI en C# .NET
description: Vuelva a iluminar a las personas del video con un panorama HDRI y cambie el fondo en GPU NVIDIA RTX con NvidiaRelightingBlock en Media Blocks SDK.
sidebar_label: Relighting
tags:
  - Media Blocks SDK
  - Media Player SDK
  - Video Capture SDK
  - .NET
  - Windows
  - Linux
primary_api_classes:
  - NvidiaRelightingBlock
  - NvidiaRelightingVideoEffect
  - NvidiaRelightingSettings
  - NvidiaRelightingBackgroundMode
  - NvidiaRelightingMatteSource

---

# NVIDIA Relighting

[Media Blocks SDK .NET](https://www.visioforge.com/media-blocks-sdk-net){ .md-button .md-button--primary target="_blank" }

NVIDIA Relighting ejecuta modelos de IA en una GPU RTX que iluminan a la persona del video como si estuviera dentro de un panorama HDRI, por ejemplo un estudio fotográfico o un campo soleado. Primero una máscara separa a la persona del fondo. Después la persona iluminada se coloca sobre el fondo original, sobre una imagen que usted elija, sobre el propio panorama o sobre nada. El SDK lo ejecuta mediante `NvidiaRelightingBlock` en los pipelines de Media Blocks y mediante `NvidiaRelightingVideoEffect` en `MediaPlayerCoreX` y `VideoCaptureCoreX`.

El tamaño del fotograma, la velocidad de fotogramas y las marcas de tiempo no cambian, y el audio pasa intacto.

![Un mismo fotograma de tres maneras: el original, la persona iluminada por el panorama de un estudio fotográfico sobre el fondo original, y la persona sobre el panorama proyectado](relighting-before-after.webp)

## Requisitos

| Elemento | Requisito |
| --- | --- |
| Sistema operativo | Windows x64, o Linux x64 con GStreamer 1.24 o posterior (Ubuntu 24.04 y posteriores) |
| GPU | NVIDIA RTX con Tensor Cores: Turing (RTX 20) o posterior |
| Controlador | 570.65 o posterior |
| Runtime de NVIDIA | NVIDIA Video Effects (VFX) SDK 1.3 con la función `nvvfxrelighting`, y `nvvfxgreenscreen` para la máscara por IA |
| Paquete del SDK | `VisioForge.CrossPlatform.Core.Windows.x64` o `VisioForge.CrossPlatform.Core.Linux.x64` |
| Panorama | Un HDRI equirrectangular, `.hdr` o `.exr`, con relación de aspecto 2:1 |

Los paquetes del SDK no incluyen el runtime de NVIDIA. Instálelo en cada equipo que ejecute el efecto.

## Instalar el runtime de NVIDIA

1. Descargue el NVIDIA VFX SDK para Windows desde NVIDIA NGC y descomprímalo, por ejemplo en `C:\NVIDIA\VideoFX`.
2. Cree una clave de API de NGC en su cuenta de NGC.
3. En PowerShell, instale las funciones Relighting y AI Green Screen:

```powershell
$Env:NGC_CLI_API_KEY = "<your-ngc-api-key>"
Set-ExecutionPolicy Bypass -Scope Process
cd C:\NVIDIA\VideoFX\features
.\install_feature.ps1 -features nvvfxrelighting,nvvfxgreenscreen
```

4. Indique al SDK dónde está el runtime, de una de estas tres formas:
    - asigne a `SdkPath` en la configuración la carpeta del SDK;
    - asigne esa carpeta a la variable de entorno `NV_VIDEO_EFFECTS_PATH`;
    - instale en la carpeta predeterminada, `%ProgramFiles%\NVIDIA Corporation\NVIDIA Video Effects`.

Si solo usa su propia máscara (consulte [La máscara](#la-mascara)), `nvvfxgreenscreen` no es necesario.

En Linux, instale el NVIDIA VFX SDK para Linux según la guía [Get Started on Linux](https://docs.nvidia.com/maxine/vfx/LinuxVFXSDK/GetStartedonLinux.html) de NVIDIA y las dos funciones con `features/install_feature.sh`. Allí la carpeta predeterminada es `/usr/local/VideoFX`. El GStreamer de la distribución también debe proporcionar `libgstcuda-1.0` y los elementos CUDA (`gstreamer1.0-plugins-bad` en Ubuntu).

El runtime se carga una vez por proceso, desde la primera carpeta utilizada. Para usar otra carpeta, reinicie la aplicación. Un mismo runtime sirve a Relighting, TrueHDR, Video Super Resolution y Video Frame Generation: instale todas las funciones que use en la misma carpeta.

El NVIDIA VFX SDK tiene su propia licencia de NVIDIA. Léala antes de desplegar, sobre todo en servidores o en equipos que usan varias personas.

## Comprobar la disponibilidad

`CheckAvailability` carga el runtime, comprueba la GPU y el controlador, y ejecuta el efecto una vez sobre un fotograma de prueba. Comprueba la función AI Green Screen solo cuando `MatteSource` la necesita. Su estado indica lo que falta:

| Estado | Significado |
| --- | --- |
| `Available` | El efecto puede ejecutarse con esta configuración. |
| `PluginNotFound` | Falta el plugin del SDK: revise el paquete `VisioForge.CrossPlatform.Core.Windows.x64` o `.Linux.x64`. |
| `RuntimeNotFound` | No hay runtime de NVIDIA VFX en la carpeta indicada ni en la predeterminada. |
| `FeatureNotInstalled` | El runtime está, pero falta la función Relighting o AI Green Screen. `Message` indica cuál. |
| `GpuNotSupported` | La GPU es anterior a Turing. |
| `DriverNotSupported` | El controlador de NVIDIA es demasiado antiguo. |
| `Error` | Otro fallo; `Message` contiene los detalles de NVIDIA. |

```csharp
var availability = NvidiaRelightingBlock.CheckAvailability(new NvidiaRelightingSettings
{
    SdkPath = @"C:\NVIDIA\VideoFX"
});

if (!availability.IsAvailable)
{
    Console.WriteLine($"{availability.Status}: {availability.Message}");
    return;
}
```

La comprobación carga los modelos, lo que tarda uno o dos segundos. Ejecútela una vez al iniciar, no para cada archivo.

## Panoramas HDRI

La luz procede de un panorama HDRI equirrectangular: una imagen de 360° por 180° con relación de aspecto 2:1, guardada como Radiance HDR (`.hdr`) u OpenEXR (`.exr`). Un panorama 2K (2048 x 1024) es suficiente. Los archivos más grandes tardan más en cargarse.

[Poly Haven](https://polyhaven.com/hdris) publica cientos de panoramas de este tipo bajo CC0, libres para cualquier uso. El NVIDIA Relighting Demo incluye tres de ellos.

Un archivo que no existe, tiene otra extensión, no es 2:1 o no se puede decodificar se rechaza indicando su nombre y el motivo. El SDK nunca estira un panorama ni recurre a uno predeterminado.

`Pan` gira el panorama alrededor de la persona, de modo que la luz llega desde otro lado. `VerticalFieldOfView` define cuánto del panorama se ve detrás de la persona en el modo de fondo `Environment`.

## Fondos

| `BackgroundMode` | Qué hay detrás de la persona |
| --- | --- |
| `Original` | El fondo original del fotograma. Solo se vuelve a iluminar a la persona. |
| `Image` | `BackgroundImageFile` (`.png`, `.jpg`, `.jpeg` o `.bmp`), escalada para cubrir el fotograma y recortada por el centro. |
| `Environment` | El propio panorama, visto desde `Pan` con `VerticalFieldOfView`. |
| `Transparent` | Nada: la persona sale con la máscara en el canal alfa (directo, no premultiplicado). Solo en Media Blocks. |

## La máscara

La máscara indica al efecto qué píxeles son la persona.

- `NvidiaRelightingMatteSource.AIGreenScreen` (predeterminado) ejecuta NVIDIA AI Green Screen en cada fotograma. `GreenScreenMode` elige `Quality` o `Performance`; `Performance` es más rápido.
- `NvidiaRelightingMatteSource.InputAlpha` toma la máscara del canal alfa del video de entrada: 255 es la persona, 0 es el fondo. Úselo cuando la máscara proceda de otra fuente: un chroma key, un modelo de segmentación propio o un video con alfa.

## Configuración

| Propiedad | Predeterminado | Rango | Notas |
| --- | --- | --- | --- |
| `HdriFile` | null | | El panorama, `.hdr` o `.exr`, 2:1. Obligatorio. |
| `Pan` | 0 | -360 a 360 | Grados que gira el panorama alrededor de la persona. |
| `VerticalFieldOfView` | 60 | 10 a 170 | Grados del panorama que se ven detrás de la persona en el modo `Environment`. |
| `BackgroundMode` | `Original` | | Consulte [Fondos](#fondos). |
| `BackgroundImageFile` | null | | Imagen de fondo para el modo `Image`. |
| `MatteSource` | `AIGreenScreen` | | Consulte [La máscara](#la-mascara). |
| `GreenScreenMode` | `Quality` | | `Quality` o `Performance`. |
| `SdkPath` | null | | Carpeta del NVIDIA VFX SDK. Con null se usa `NV_VIDEO_EFFECTS_PATH` y después la carpeta de instalación predeterminada. Se asigna antes de iniciar el pipeline. |

Todos los valores excepto `SdkPath` se pueden cambiar mientras se reproduce el video. `Validate()` comprueba los valores y los archivos; el constructor del bloque, `ApplySettings` y el efecto lo llaman y lanzan `ArgumentException` (`ArgumentOutOfRangeException` para un valor fuera de rango) con el nombre de la propiedad incorrecta.

## Pipeline de Media Blocks

```mermaid
graph LR;
    UniversalSourceBlock-->NvidiaRelightingBlock-->H264EncoderBlock-->MP4SinkBlock;
```

Ilumine a un presentador con el panorama de un estudio y colóquelo sobre una imagen de fondo:

```csharp
var pipeline = new MediaBlocksPipeline();

var source = new UniversalSourceBlock(await UniversalSourceSettings.CreateAsync(new Uri("presenter.mp4")));

var relighting = new NvidiaRelightingBlock(new NvidiaRelightingSettings
{
    HdriFile = "studio_small_05_2k.hdr",
    BackgroundMode = NvidiaRelightingBackgroundMode.Image,
    BackgroundImageFile = "office.jpg",
});

var encoder = new H264EncoderBlock(new NVENCH264EncoderSettings());
var aac = new AACEncoderBlock();
var sink = new MP4SinkBlock(new MP4SinkSettings("relit.mp4"));

pipeline.Connect(source.VideoOutput, relighting.Input);
pipeline.Connect(relighting.Output, encoder.Input);
pipeline.Connect(encoder.Output, sink.CreateNewInput(MediaBlockPadMediaType.Video));
pipeline.Connect(source.AudioOutput, aac.Input);
pipeline.Connect(aac.Output, sink.CreateNewInput(MediaBlockPadMediaType.Audio));

await pipeline.StartAsync();
```

Para girar la luz o cambiar el fondo mientras se reproduce el video:

```csharp
relighting.Settings.Pan = 90;
relighting.Settings.BackgroundMode = NvidiaRelightingBackgroundMode.Environment;
relighting.ApplySettings();
```

El cambio se aplica desde el siguiente fotograma. Un nuevo panorama o imagen de fondo se lee y decodifica dentro de `ApplySettings`, en el hilo que lo llama; un panorama 2K tarda una fracción de segundo. Si el archivo no se puede usar, el evento `OnError` del pipeline indica su nombre y el motivo.

La salida es RGBA. En el modo `Transparent`, manténgala en un formato con alfa, por ejemplo hacia un compositor o un `VideoSampleGrabberBlock` con `VideoFormatX.RGBA`; un codificador H.264 o HEVC descarta el alfa.

#### Información del bloque

Nombre: NvidiaRelightingBlock.

| Dirección del pin | Tipo de medio | Número de pines |
| --- | :---: | :---: |
| Entrada de video | Video sin comprimir | 1 |
| Salida de video | Video sin comprimir, RGBA | 1 |

## MediaPlayerCoreX y VideoCaptureCoreX

El mismo efecto funciona en los motores X:

```csharp
var settings = new NvidiaRelightingSettings
{
    HdriFile = "brown_photostudio_02_2k.hdr",
    BackgroundMode = NvidiaRelightingBackgroundMode.Environment,
};

await capture.Video_Effects_AddOrUpdateAsync(new NvidiaRelightingVideoEffect(settings));
```

Para cambiar un valor mientras el motor se ejecuta, modifique `Settings` en el efecto y llame a `OnUpdateCall()`. Los motores X no llevan el canal alfa a sus renderizadores ni codificadores, por lo que `NvidiaRelightingVideoEffect` rechaza `Transparent` con una `ArgumentException`; para ese modo use `NvidiaRelightingBlock`.

## Rendimiento

El coste depende de la GPU y casi nada del tamaño del fotograma. En una RTX 4070 Ti medimos unos 15 ms por fotograma para AI Green Screen y Relighting juntos, casi lo mismo desde 480 x 270 hasta 4K. Cargar ambos modelos al llegar el primer fotograma llevó menos de un segundo, y cada efecto en ejecución usó alrededor de 1 GB de memoria de GPU. Mida en su hardware de destino: pase un archivo por el bloque hacia un codificador y un sink de archivo sin renderizador, y divida el número de fotogramas por el tiempo transcurrido.

El NVIDIA Relighting Demo de los ejemplos WPF de Media Blocks SDK toma una cámara o un archivo y permite elegir el panorama, girar la luz, cambiar el fondo y grabar a MP4.

## Solución de problemas

- **"The HDRI file ... is 1366x1024; an equirectangular panorama with a 2:1 aspect ratio is required."** La imagen no es un panorama equirrectangular. Use un `.hdr` o `.exr` 2:1.
- **"The background mode 'image' needs a background image file".** Asigne `BackgroundImageFile` o elija otro `BackgroundMode`.
- **`FeatureNotInstalled`.** Ejecute `install_feature.ps1 -features nvvfxrelighting,nvvfxgreenscreen` en la carpeta del SDK que usa el efecto.
- **Se ilumina todo el fotograma, fondo incluido.** `MatteSource` es `InputAlpha` y el video no tiene alfa, así que cada píxel cuenta como la persona. Use `AIGreenScreen`.

## Plataformas

Windows x64 y Linux x64 con una GPU NVIDIA RTX.
