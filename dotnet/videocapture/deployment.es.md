---
title: Desplegar Apps de Captura .NET - NuGet y Redistribuibles
description: Tres métodos de despliegue — NuGet (sin admin), instalador silencioso o registro manual de DLLs. Redistribuibles x86/x64 y motor X multiplataforma.
tags:
  - Video Capture SDK
  - .NET
  - DirectShow
  - VideoCaptureCoreX
  - Windows
  - macOS
  - Linux
  - Android
  - iOS
  - Capture
  - Streaming
  - Encoding
  - IP Camera
  - Screen Capture
  - MP4
  - WebM
  - OGG
  - FLAC
  - NuGet

---

# Guía Completa de Despliegue para Video Capture SDK .NET

[Video Capture SDK .NET](https://www.visioforge.com/video-capture-sdk-net){ .md-button .md-button--primary target="_blank" }

Al desplegar Video Capture SDK .NET en sistemas sin el SDK preinstalado, el despliegue adecuado de componentes es esencial para la funcionalidad. Para aplicaciones AnyCPU, se deben desplegar tanto los redistribuibles x86 como x64 para asegurar compatibilidad a través de diferentes arquitecturas de sistema.

## Resumen de Opciones de Motor

### Motor VideoCaptureCoreX (Compatibilidad Multiplataforma)

Para escenarios de despliegue multiplataforma, consulte nuestra [guía completa de despliegue](../deployment-x/index.md) que detalla requisitos específicos de plataforma y opciones de configuración.

### Motor VideoCaptureCore (Plataforma Windows)

El motor VideoCaptureCore está optimizado específicamente para entornos Windows y ofrece múltiples enfoques de despliegue basados en los requisitos de su aplicación y restricciones del entorno objetivo.

## Métodos de Despliegue

Implemente los filtros que se incluyen con su versión del SDK, desde sus paquetes o instaladores redistribuibles. Con un filtro de otra versión, el SDK muestra la marca de agua de prueba o un mensaje de prueba, incluso con una licencia válida.

### Distribución por Paquete NuGet (Sin Privilegios de Administrador)

El enfoque de paquete NuGet proporciona un método de despliegue simplificado que no requiere privilegios de administrador, haciéndolo ideal para entornos restringidos o al desplegar en múltiples sistemas sin acceso elevado.

Agregue los paquetes NuGet requeridos a su proyecto de aplicación, y después de compilar, los archivos redistribuibles necesarios se incluirán automáticamente en su carpeta de aplicación.

#### Paquetes NuGet Esenciales

**Componentes Principales (Requeridos):**

- Paquete Base del SDK: [x86](https://www.nuget.org/packages/VisioForge.DotNet.Core.Redist.Base.x86) | [x64](https://www.nuget.org/packages/VisioForge.DotNet.Core.Redist.Base.x64) | [ARM64](https://www.nuget.org/packages/VisioForge.DotNet.Core.Redist.Base.arm64) (.NET 5 o posterior)
- Video Capture SDK: [x86](https://www.nuget.org/packages/VisioForge.DotNet.Core.Redist.VideoCapture.x86) | [x64](https://www.nuget.org/packages/VisioForge.DotNet.Core.Redist.VideoCapture.x64) | ARM64: aún no disponible

**Paquetes Específicos por Característica:**

- Integración FFMPEG (cámaras IP con el motor predeterminado `Auto_FFMPEG`, formatos de cámara H.264, salida de archivo incluidas `WebMOutput`, `FLACOutput`, `OGGVorbisOutput` y `SpeexOutput`, y streaming de red): [x86](https://www.nuget.org/packages/VisioForge.DotNet.Core.Redist.FFMPEG.x86) | [x64](https://www.nuget.org/packages/VisioForge.DotNet.Core.Redist.FFMPEG.x64)
- Soporte de Salida MP4: [x86](https://www.nuget.org/packages/VisioForge.DotNet.Core.Redist.MP4.x86) | [x64](https://www.nuget.org/packages/VisioForge.DotNet.Core.Redist.MP4.x64) | [ARM64](https://www.nuget.org/packages/VisioForge.DotNet.Core.Redist.MP4.arm64) (`MP4HWOutput` y las demás salidas de Media Foundation con codificadores de Microsoft, y la fuente RTSP de baja latencia)
- Integración de Fuente VLC (para fuentes de archivo/cámara IP): [x86](https://www.nuget.org/packages/VisioForge.DotNet.Core.Redist.VLC.x86) | [x64](https://www.nuget.org/packages/VisioForge.DotNet.Core.Redist.VLC.x64) | [ARM64](https://www.nuget.org/packages/VisioForge.DotNet.Core.Redist.VLC.arm64)
- Salida WebM, FLAC, Ogg Vorbis y Speex: el paquete FFMPEG anterior, en aplicaciones x86 y x64. Los paquetes WebM y XIPH no son necesarios y ya no se actualizan: elimínelos del proyecto al actualizar el SDK; fijan una versión anterior de `VisioForge.DotNet.Core.Redist.Base.x86`/`.x64` y NuGet informa de un conflicto de versiones.
- Soporte de Cámara Virtual: [x86](https://www.nuget.org/packages/VisioForge.DotNet.Core.Redist.VirtualCamera.x86) | [x64](https://www.nuget.org/packages/VisioForge.DotNet.Core.Redist.VirtualCamera.x64) | [ARM64](https://www.nuget.org/packages/VisioForge.DotNet.Core.Redist.VirtualCamera.arm64)

> **Windows ARM64:** la mayoría de los filtros DirectShow de los motores clásicos aún no tienen una versión ARM64. Una aplicación que se ejecuta como proceso ARM64 no puede cargarlos. Las aplicaciones AnyCPU también suelen ejecutarse allí como ARM64. En Windows ARM64, use `VideoCaptureCoreX` o Media Blocks SDK .NET, o compile la aplicación para x64 (`PlatformTarget` con el valor `x64`; se ejecuta en emulación).

> **Nota:** Al usar el paquete de Cámara Virtual, se requiere registro adicional de archivos de cámara como se describe en la sección de Instalación Manual si desea que la cámara virtual sea accesible desde aplicaciones externas. En Windows ARM64, las compilaciones x64 y ARM64 comparten un mismo registro: registre la compilación que coincida con las aplicaciones que usarán la cámara, porque la última registrada sustituye a la otra.

### Despliegue con Instalador Silencioso (Privilegios de Administrador Requeridos)

Para escenarios donde el acceso de administrador está disponible, los instaladores silenciosos proporcionan un enfoque de despliegue simplificado que maneja el registro de componentes automáticamente.

**Componentes Principales:**

- Paquete Base (requerido): [x86](https://files.visioforge.com/redists_net/redist_dotnet_base_x86.exe) | [x64](https://files.visioforge.com/redists_net/redist_dotnet_base_x64.exe)
- Ensamblados .NET: Pueden instalarse en la Caché Global de Ensamblados (GAC) o usarse desde una carpeta local

**Instaladores Específicos por Característica:**

- Integración FFMPEG: [x86](https://files.visioforge.com/redists_net/redist_dotnet_ffmpeg_x86.exe) | [x64](https://files.visioforge.com/redists_net/redist_dotnet_ffmpeg_x64.exe)
- Soporte de Salida MP4: [x86](https://files.visioforge.com/redists_net/redist_dotnet_mp4_x86.exe) | [x64](https://files.visioforge.com/redists_net/redist_dotnet_mp4_x64.exe)
- Integración de Fuente VLC: [x86](https://files.visioforge.com/redists_net/redist_dotnet_vlc_x86.exe) | [x64](https://files.visioforge.com/redists_net/redist_dotnet_vlc_x64.exe)
    - Los instaladores x86 y x64 se instalan uno junto al otro. En un equipo donde un instalador x64 anterior se ejecutó después del x86, los archivos x64 quedaron en la carpeta x86: instale el nuevo instalador x64 y después ejecute el instalador x86, aunque ya esté instalado (restaura los archivos x86 sin mostrar ventanas).
- La salida WebM, FLAC, Ogg Vorbis y Speex solo necesita el instalador FFMPEG.

> **Nota de Desinstalación:** Para remover el paquete, ejecute el ejecutable del instalador con privilegios de administrador usando el parámetro `/x //`.

### Proceso de Instalación Manual

Para control completo sobre el proceso de despliegue o en entornos con requisitos específicos, la instalación manual proporciona la mayor flexibilidad:

1. **Dependencias de Runtime:** Instale o copie el runtime VC++ 2022 (v143) (x86/x64) y los DLLs de runtime OpenMP. Con derechos de administrador, use el exe redist o módulos MSM; de lo contrario, copie directamente a la carpeta de la aplicación.

2. **Componentes Principales:** Copie los DLLs `VisioForge_MFP`/`VisioForge_MFPX` (o versiones x64) desde la carpeta `Redist\Filters` al directorio de su aplicación.

3. **Ensamblados .NET:** Ya sea copie los ensamblados a su carpeta de aplicación o instálelos en la GAC.

4. **Filtros DirectShow:** Copie los filtros DirectShow del SDK a su carpeta de aplicación o a una carpeta redist designada (configurada vía la propiedad `CustomRedist_Path`).

5. **Configuración:** Llame al método `CustomRedist_Enable(true)` en el evento Window Load.

6. **Manejo de Arquitectura:** Para las DLL de FFmpeg del redist FFMPEG (que usan nombres idénticos para versiones x64 y x86), use carpetas redist separadas para cada arquitectura.

7. **Configuración de Ruta:** Si el ejecutable de su aplicación reside en una ubicación diferente, agregue la carpeta de filtros a la variable de entorno `PATH` del sistema.

#### Componentes Principales

**Características Básicas:**

- Filtros Base: VisioForge_BaseFilters.ax / VisioForge_BaseFilters_x64.ax
- Efectos de Video: VisioForge_Video_Effects_Pro.ax / VisioForge_Video_Effects_Pro_x64.ax
- Procesamiento de Audio: VisioForge_MP3_Splitter.ax / VisioForge_MP3_Splitter_x64.ax, VisioForge_Audio_Mixer.ax / VisioForge_Audio_Mixer_x64.ax
- Puente de Audio y Video (fuentes de cámara IP VLC y FFmpeg con `ForcedFramerate`, salida MP4 con `UseSpecialSyncMode`, captura separada con `SeparateCapture_GMFMode` desactivado): VisioForge_Bridge_Audio.ax / VisioForge_Bridge_Audio_x64.ax, VisioForge_Bridge_Video.ax / VisioForge_Bridge_Video_x64.ax; en Windows ARM64, donde las fuentes VLC y FFmpeg y la captura separada los usan, VisioForge_Bridge_Audio_arm64.ax, VisioForge_Bridge_Video_arm64.ax en la carpeta `arm64` de la aplicación. El puente de video también necesita la DLL `VisioForge_MFPX` de su arquitectura y, en x64, `vcomp140.dll` de la carpeta `Redist\Filters`
- Puente GMF (captura separada con `SeparateCapture_GMFMode` activado, el valor predeterminado): GMFBridge.ax / GMFBridge_x64.ax; en Windows ARM64, GMFBridge_arm64.ax en la carpeta `arm64` de la aplicación

#### Componentes Específicos por Formato

**Salida MP3:**

- VisioForge_LAME.ax / VisioForge_LAME_x64.ax

**Salida MP4/M4A:**

- Versión Legacy (captura H.264 directa desde dispositivos Sensoray): VisioForge_MP4_Muxer.ax, VisioForge_AAC_Encoder_v10.ax con librerías de soporte
- Versión 10: VisioForge_AAC_Encoder_v10.ax, VisioForge_H264_Encoder.ax, VisioForge_MP4_Muxer_v10.ax con librerías de soporte
- Versión 11/Codificación HW: VisioForge_MFT.dll, VisioForge_MF_Mux.ax (con variantes x64); en Windows ARM64, VisioForge_MFT_ARM64.dll y VisioForge_MF_Mux_ARM64.ax en la carpeta `arm64` de la aplicación, sin los codificadores Intel Quick Sync y NVIDIA

**Salida WebM:**

- Los archivos de FFMPEG Encoder indicados en Integración FFMPEG más abajo
- Mejora de Audio: VisioForge_Audio_Enhancer.ax / VisioForge_Audio_Enhancer_x64.ax

**Salida FLAC, Ogg Vorbis y Speex:**

- Los archivos de FFMPEG Encoder indicados en Integración FFMPEG más abajo

#### Componentes de Streaming y Fuente

**Streaming RTSP:**

- VisioForge_RTSP_Sink.ax / VisioForge_RTSP_Sink_x64.ax
- Filtros MP4 (excluyendo Muxer)

**Integración de Fuente VLC:**

- VisioForge_VLC_Source.ax / VisioForge_VLC_Source_x64.ax
- Requiere copiar todos los archivos de la carpeta Redist\VLC, registro COM, y configuración apropiada de variables de entorno

**Integración FFMPEG:**

- VisioForge_FFMPEG_Source.ax / VisioForge_FFMPEG_Source_x64.ax; en Windows ARM64, VisioForge_FFMPEG_Source_ARM64.ax en la carpeta `arm64` de la aplicación
- VisioForge_FFMPEG_Encoder.ax / VisioForge_FFMPEG_Encoder_x64.ax para la salida a archivo con [`FFMPEGOutput`](../general/output-formats/ffmpeg.md), `WebMOutput`, `FLACOutput`, `OGGVorbisOutput` y `SpeexOutput`
- Requiere todos los archivos de la carpeta Redist\FFMPEG (Redist\FFMPEG\arm64 para ARM64) y actualizaciones de la variable PATH
- El setup del SDK instala los archivos `.ax` x86 y x64 de FFMPEG Source una sola vez para todos los productos de VisioForge, en `Program Files\Common Files\VisioForge\FFMPEG Source 2026.12\x64` y `Program Files (x86)\Common Files\VisioForge\FFMPEG Source 2026.12\x86` (`Program Files\Common Files\VisioForge\FFMPEG Source 2026.12\x86` en Windows de 32 bits), no en Redist\FFMPEG (el de ARM64 sigue en Redist\FFMPEG\arm64): cópielos desde esas carpetas o tómelos del paquete NuGet `VisioForge.DotNet.Core.Redist.FFMPEG.<arch>`

#### Componentes Especializados

**Captura de Pantalla:**

- VisioForge_Screen_Capture_DD.ax / VisioForge_Screen_Capture_DD_x64.ax

**Captura de Audio:**

- VisioForge_WhatYouHear_Source.ax / VisioForge_WhatYouHear_Source_x64.ax
- VisioForge_ASIO_Source.ax / VisioForge_ASIO_Source_x64.ax (dispositivos ASIO)

**Cámaras MJPEG:**

- VisioForge_MJPEGDec.ax / VisioForge_MJPEGDec_x64.ax

**Cámara Virtual:**

- VisioForge_Virtual_Camera.ax / VisioForge_Virtual_Camera_x64.ax
- VisioForge_Virtual_Audio_Card.ax / VisioForge_Virtual_Audio_Card_x64.ax
- Windows ARM64: VisioForge_Virtual_Camera_arm64.ax y VisioForge_Virtual_Audio_Card_arm64.ax, en la carpeta `arm64` de la aplicación

**Procesamiento de Video:**

- Push Source: VisioForge_Push_Video_Source.ax / VisioForge_Push_Video_Source_x64.ax
- Streaming de Red: VisioForge_Network_Streamer_Audio.ax, VisioForge_Network_Streamer_Video.ax
- Encriptación de Video: Múltiples componentes incluyendo Desencriptadores, Codificadores, y librerías de soporte
- Picture-In-Picture: VisioForge_Video_Mixer.ax / VisioForge_Video_Mixer_x64.ax

#### Registro de Filtros

Para el registro COM de todos los filtros DirectShow en una carpeta específica, puede desplegar la utilidad `reg_special.exe` del SDK al directorio de filtros y ejecutarla con privilegios de administrador para automatizar el proceso de registro.
