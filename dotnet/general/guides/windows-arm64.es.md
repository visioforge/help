---
title: Ejecutar el SDK .NET de forma nativa en Windows ARM64
description: Compile una aplicación nativa para Windows en Arm con Media Blocks SDK .NET. Paquetes de runtime ARM64 y los problemas de empaquetado de Smart App Control.
sidebar_label: Windows en ARM64
tags:
  - Media Blocks SDK
  - .NET
  - Windows
  - ARM64
  - WinForms
  - GStreamer
  - NuGet
  - Deployment
primary_api_classes:
  - MediaBlocksPipeline
  - UniversalSourceBlock
  - VideoRendererBlock
---

# Ejecutar el SDK .NET de forma nativa en Windows ARM64

[Media Blocks SDK .NET](https://www.visioforge.com/media-blocks-sdk){ .md-button .md-button--primary target="_blank" }

En una máquina Windows en Arm, una compilación x64 de la aplicación se ejecuta en emulación. Media Blocks
SDK .NET también se ejecuta como proceso ARM64 nativo, que es más rápido y utiliza las bibliotecas ARM64
propias de la máquina. Esta página muestra qué hay que ajustar en el archivo de proyecto, qué paquetes hay
que referenciar y dónde están los dos problemas conocidos.

## Qué se ejecuta de forma nativa

| Motor | En un proceso ARM64 nativo |
|---|---|
| Media Blocks SDK .NET (`MediaBlocksPipeline`) | Sí. GStreamer, los plugins de códecs, el renderizador de video y los decodificadores de archivos son ARM64. |
| `VideoCaptureCoreX`, `VideoEditCoreX`, `MediaPlayerCoreX` | Sí. |
| `VideoCaptureCore`, `VideoEditCore`, `MediaPlayerCore` (DirectShow) | En parte. `VisioForge.DotNet.Core.Redist.Base.arm64` contiene los filtros base, los efectos de video, el realzador de audio, los mezcladores de video y audio, el renderizador de audio WASAPI, la fuente de audio ASIO, la captura de pantalla por Desktop Duplication y el puente GMF de la captura separada; `Redist.MP4.arm64` las salidas MP4, MPEG-TS, MKV y HLS con los codificadores H.264/H.265 de Media Foundation; `Redist.FFMPEG.arm64` el filtro FFMPEG Source, los decodificadores de video y audio FFMPEG y el ejecutable de FFmpeg para `FFMPEGEXEOutput`, así que `MediaPlayerCore` reproduce archivos de forma nativa con `MediaPlayerSourceMode.FFMPEG`. Los componentes de la lista siguiente no tienen versión ARM64. |

NDI y los SDK de cámaras Basler, Allied Vision y Spinnaker no tienen versión ARM64, y sus bloques
informan de un error en un proceso ARM64. Las cámaras GenICam y RealSense y los bloques ElevenLabs
funcionan de forma nativa con `VisioForge.CrossPlatform.GenICam.Windows.arm64`,
`VisioForge.CrossPlatform.RealSense.Windows.arm64` y `VisioForge.CrossPlatform.ElevenLabs.Windows.arm64`.
El efecto de audio Csound (`CsoundAudioEffect`, `CsoundFilterBlock`) también funciona de forma nativa:
su plugin y el runtime de Csound 7 vienen en `VisioForge.CrossPlatform.Core.Windows.Adds.arm64`.

## Componentes de los motores clásicos sin versión ARM64

Un proceso ARM64 nativo no puede cargar un filtro DirectShow x64. Estos componentes de los motores
clásicos no tienen versión ARM64:

| Componente | Función y motor |
|---|---|
| Decklink Source | Captura Decklink en `VideoCaptureCore`. |
| What You Hear Source | Captura del audio del sistema en `VideoCaptureCore`. |
| MJPEG Decoder | El respaldo para cámaras MJPEG cuando faltan los decodificadores FFMPEG, en `VideoCaptureCore`; con `Redist.FFMPEG.arm64` las cámaras MJPEG funcionan de forma nativa. |
| Matroska Muxer | La salida MKV heredada, `MKVv1Output`, en `VideoCaptureCore`. |
| VSFilter | Subtítulos externos en `MediaPlayerCore`. |
| Memory Source | Reproducción de un flujo en memoria mediante un splitter personalizado en `MediaPlayerCore`; sin un splitter personalizado, la fuente FFMPEG lo reproduce de forma nativa. |
| Audio Tempo | El control de tempo de audio, de 0,5× a 4×, en `MediaPlayerCore`. |
| Network Streamer y RTSP Sink | El streaming `NetworkStreamingFormat.External` en `VideoCaptureCore` y `VideoEditCore`. En `VideoCaptureCore`, un `FFMPEGEXEOutput` con `UsePipe = false`, para grabar o para el streaming por red `*_FFMPEG_EXE`; FFmpeg.exe en modo pipe (`UsePipe = true`, el valor predeterminado) funciona de forma nativa con el FFmpeg.exe ARM64 de `Redist.FFMPEG.arm64`. El `UsePipe` que cuenta para el streaming es el de `Output_Format` cuando es un `FFMPEGEXEOutput` en el modo `VideoCapture`, `IPCapture`, `PushSourceCapture`, `CustomCapture` o `DecklinkSourceCapture` (un solo FFmpeg.exe graba y transmite); en otro caso, el de `Network_Streaming_Output`. En `VideoEditCore`, el streaming por red `UDP_FFMPEG_EXE`, `RTMP_FFMPEG_EXE` y `RTSP_FFMPEG_EXE` en la vista previa, que nunca usa un pipe; su grabación con FFmpeg.exe siempre usa un pipe y funciona de forma nativa. La salida RTSP (`NetworkStreamingFormat.RTSP_H264_AAC_SW`) también necesita los codificadores H.264 y AAC de la salida MP4 heredada y no está disponible en ARM64; `RTSPServerOutput` en `VideoCaptureCoreX` y `RTSPServerBlock` en Media Blocks SDK .NET transmiten RTSP de forma nativa. |
| Encryptor y Decryptor v8 y v9 | Reproducción de archivos cifrados en `MediaPlayerCore`; grabación cifrada en `VideoCaptureCore` y `VideoEditCore`. |
| FFMPEG Encoder | Salida FFmpeg, `FFMPEGOutput`, y las salidas WebM, FLAC, Ogg Vorbis y Speex, en `VideoCaptureCore` y `VideoEditCore`. |
| LAV Filters | Decodificación mediante los filtros LAV que usted mismo indique con `Custom_Splitter` o `Custom_Video_Decoder` en `MediaPlayerCore`. |
| Codificadores y muxers DirectShow heredados | La salida MP4 heredada, `MP4Output`, con sus codificadores H.264, AAC y NVENC, en `VideoCaptureCore` y `VideoEditCore`. |

El puente GMF tiene una versión ARM64 en `Redist.Base.arm64`, que carga la captura separada. La captura de sintonizador de TV (BDA) en `VideoCaptureCore`, y la captura separada sin el redist activado (`CustomRedist`), crean el puente a través de su registro COM, así que no son compatibles en un proceso ARM64.

El modo de origen `FFMPEG` de `MediaPlayerCore` e `IPSourceEngine.Auto_FFMPEG`, que sustituyen a los
modos LAV y GPU y a `Auto_LAV` ya eliminados, reproducen mediante la fuente FFMPEG, así que funcionan en ARM64. Una aplicación que necesite
cualquier otra función de la lista se compila para x64 y se ejecuta en emulación en Windows en Arm.

Una aplicación ARM64 nativa toma las bibliotecas nativas del SDK de los paquetes NuGet; no hay
instalador redistribuible para ARM64. En un equipo con el instalador del SDK instalado, este añade su carpeta de FFmpeg ARM64
al PATH, así que `FFMPEGEXEOutput` en una aplicación ARM64 nativa sin `Redist.FFMPEG.arm64` ni `Redist.FFMPEG.x64` ejecuta el
`vfffmpeg_arm64.exe` instalado (reinicie Visual Studio o el terminal después de instalar el SDK para que la aplicación
reciba el nuevo PATH); una aplicación que incluye `Redist.FFMPEG.x64` sigue ejecutando su propia versión x64 bajo emulación. Los equipos
donde usted despliega la aplicación no tienen el instalador del SDK: distribuya `Redist.FFMPEG.arm64` con la aplicación.

## Aplicaciones .NET Framework

Los motores clásicos se ejecutan de forma nativa en ARM64 solo en una aplicación compilada para .NET 8
o posterior. La compilación .NET Framework del SDK no puede cargar las bibliotecas ARM64 VisioForge_MFP,
VisioForge_MFPX, VisioForge_DXP, VisioForge_MFT y MediaInfo, así que una aplicación .NET Framework con
`VideoCaptureCore`, `MediaPlayerCore` o `VideoEditCore` se ejecuta como proceso x64 en Windows en Arm:

- Compile la aplicación como x64, o como AnyCPU con **Preferir 32 bits** desactivado. Windows 11 en Arm
  ejecuta esa aplicación en emulación x64, también la que tiene como destino .NET Framework 4.8.1, así que
  carga las bibliotecas nativas x64. Los proyectos ejecutables AnyCPU clásicos tienen **Preferir 32 bits**
  activado de forma predeterminada: desactívelo.
- Haga referencia a los paquetes redistribuibles `.x64`, como en un equipo x64.
- No establezca `PlatformTarget` en `ARM64` ni `PreferNativeArm64` en `true` en un proyecto .NET Framework,
  ni incluya `arm64` en `supportedArchitectures` de un manifiesto de aplicación propio (`PreferNativeArm64`
  escribe esa entrada). La aplicación se inicia
  entonces como proceso ARM64 nativo y el motor registra al iniciarse un error que enlaza con esta sección.
  Una vista previa sencilla de la cámara y la reproducción FFMPEG pueden seguir iniciándose, pero toda función
  que use una de esas bibliotecas falla: por ejemplo, `VideoEditCore` no encuentra ninguna secuencia de video
  en sus archivos de entrada, y las llamadas a esas bibliotecas lanzan `DllNotFoundException`
  (`BadImageFormatException` cuando hay una copia x64 de alguna en la carpeta de la aplicación).

## Ajustes del proyecto

```xml
<PropertyGroup>
  <TargetFramework>net10.0-windows</TargetFramework>
  <PlatformTarget>ARM64</PlatformTarget>
  <RuntimeIdentifier>win-arm64</RuntimeIdentifier>
</PropertyGroup>

<ItemGroup>
  <PackageReference Include="VisioForge.DotNet.MediaBlocks" Version="2026.*" />
  <PackageReference Include="VisioForge.CrossPlatform.Core.Windows.arm64" Version="2026.*" />
  <PackageReference Include="VisioForge.CrossPlatform.Libav.Windows.arm64" Version="2026.*" />
</ItemGroup>
```

`PlatformTarget` y los paquetes deben coincidir. Con `PlatformTarget` en `x64` y los paquetes ARM64
referenciados, la aplicación se compila igualmente como proceso x64, se ejecuta en emulación e intenta
cargar las bibliotecas nativas x64.

`VisioForge.DotNet.MediaBlocks` es el mismo paquete gestionado para todas las arquitecturas; solo
cambian los paquetes de runtime nativo. `Core.Windows.arm64` contiene el runtime de GStreamer. `Libav.Windows.arm64` contiene los plugins de
FFmpeg (`gstlibav`) que decodifican H.264, HEVC y los demás formatos habituales a través de la fuente de
archivo; el paquete Core no los incluye. Añada `VisioForge.CrossPlatform.Core.Windows.Adds.arm64` solo
para los plugins opcionales que incluye, igual que haría en x64.

Compile y publique en cualquier máquina, incluida una x64:

```powershell
dotnet build -c Release -r win-arm64
dotnet publish -c Release -r win-arm64
```

La carpeta de salida contiene la misma subcarpeta `arm64` con el runtime nativo que la compilación x64
deja en `x64`, así que no hace falta ningún paso de copia adicional.

Esa carpeta también contiene el runtime de Microsoft Visual C++ que necesitan los binarios ARM64
(`vcruntime140.dll`, `msvcp140.dll`, `concrt140.dll`), igual que los paquetes x64, así que el equipo de
destino no necesita el Visual C++ ARM64 Redistributable. Los paquetes ARM64 anteriores no lo incluían, y en
un equipo sin ese redistribuible GStreamer podía no cargarse. Actualice los paquetes ARM64 a la versión
actual o instale el Microsoft Visual C++ Redistributable para ARM64 más reciente.

## Problemas conocidos

**Salida de publicación duplicada (`NETSDK1152`).** Los paquetes ARM64 anteriores incluían las DLL de
FFmpeg tanto en `Core.Windows.arm64` como en `Libav.Windows.arm64`. `dotnet build` funcionaba y
`dotnet publish -r win-arm64` fallaba con *Found multiple publish output files with the same relative
path*. Está corregido en los paquetes actuales: mantenga ambas referencias en una versión 2026 actual y
la publicación funciona.

**Smart App Control.** En una instalación limpia de Windows 11 Arm, Smart App Control se niega a cargar
cualquier binario que no esté firmado con Authenticode. Los archivos de los paquetes publicados de
VisioForge están firmados; el EXE de su aplicación no lo está salvo que usted lo firme, y Smart App Control
lo bloquea, así que la aplicación no arranca. Si compila el SDK desde el código fuente, sus ensamblados
tampoco están firmados y el SDK informa de un "módulo no encontrado" silencioso. Firme el EXE y las DLL que
distribuya, o desarrolle en una máquina con Smart App Control desactivado o en modo de evaluación.

## Ejemplo completo

**[ARM64 Player Demo](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Blocks%20SDK/WinForms/CSharp/ARM64%20Player%20Demo)**
es una aplicación WinForms que reproduce un archivo en una vista previa en vivo e imprime la arquitectura
del proceso, para que se vea que realmente se ejecuta como `Arm64`. Su archivo de proyecto son los ajustes
anteriores más los paquetes de runtime ARM64, y su readme detalla las diferencias de ARM64.
