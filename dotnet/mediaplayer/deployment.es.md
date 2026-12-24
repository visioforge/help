---
title: Despliegue de Media Player SDK .NET con NuGet y filtros
description: Despliegue aplicaciones de Media Player SDK con paquetes NuGet, dependencias de runtime, filtros DirectShow para Windows y entornos multiplataforma.
tags:
  - Media Player SDK
  - .NET
  - DirectShow
  - MediaPlayerCoreX
  - Windows
  - macOS
  - Linux
  - Android
  - iOS
  - Playback
  - Streaming
  - Decoding
  - IP Camera
  - MP4
  - WebM
  - OGG
  - FLAC
  - Vorbis
  - NuGet

---

# Guía de Despliegue de Media Player SDK .NET

[Media Player SDK .NET](https://www.visioforge.com/media-player-sdk-net){ .md-button .md-button--primary target="_blank" }

Esta guía completa cubre todos los escenarios de despliegue para el Media Player SDK .NET, asegurando que sus aplicaciones funcionen correctamente en diferentes entornos. Ya sea que esté desarrollando aplicaciones multiplataforma o soluciones específicas de Windows, esta guía proporciona los pasos necesarios para un despliegue exitoso.

## Descripción General de Tipos de Motor

El Media Player SDK .NET ofrece dos tipos principales de motor, cada uno diseñado para escenarios de despliegue específicos:

### Motor MediaPlayerCoreX (Multiplataforma)

MediaPlayerCoreX es nuestra solución multiplataforma que funciona en múltiples sistemas operativos. Para instrucciones detalladas de despliegue específicas de este motor, consulte la [Guía de Despliegue Multiplataforma](../deployment-x/index.md) principal.

### Motor MediaPlayerCore (Solo Windows)

El motor MediaPlayerCore está optimizado específicamente para entornos Windows. Cuando despliegue aplicaciones que usan este motor en computadoras sin el SDK preinstalado, debe incluir los componentes necesarios del SDK con su aplicación.

> **Importante**: Para aplicaciones AnyCPU, debe desplegar tanto los redistribuibles x86 como x64 para asegurar compatibilidad en diferentes arquitecturas de sistema.

## Opciones de Despliegue

Implemente los filtros que se incluyen con su versión del SDK, desde sus paquetes o instaladores redistribuibles. Con un filtro de otra versión, el SDK muestra la marca de agua de prueba o un mensaje de prueba, incluso con una licencia válida.

Hay tres métodos principales para desplegar los componentes del Media Player SDK .NET:

1. Usando paquetes NuGet (recomendado para la mayoría de escenarios)
2. Usando instaladores silenciosos automáticos (requiere privilegios administrativos)
3. Instalación manual (para control completo sobre el proceso de despliegue)

## Despliegue con Paquetes NuGet

Los paquetes NuGet proporcionan el método de despliegue más simple, manejando automáticamente la inclusión de archivos necesarios en la carpeta de su aplicación durante el proceso de compilación.

### Paquetes NuGet Requeridos

#### Paquetes Principales (Siempre Requeridos)

* **Paquete Base del SDK**:
  * [Versión x86](https://www.nuget.org/packages/VisioForge.DotNet.Core.Redist.Base.x86/)
  * [Versión x64](https://www.nuget.org/packages/VisioForge.DotNet.Core.Redist.Base.x64/)
  * [Versión ARM64](https://www.nuget.org/packages/VisioForge.DotNet.Core.Redist.Base.arm64/) (.NET 5 o posterior)
* **Paquete Media Player SDK**:
  * [Versión x86](https://www.nuget.org/packages/VisioForge.DotNet.Core.Redist.MediaPlayer.x86/)
  * [Versión x64](https://www.nuget.org/packages/VisioForge.DotNet.Core.Redist.MediaPlayer.x64/)
  * ARM64: aún no disponible. Una aplicación ARM64 reproduce en `MediaPlayerSourceMode.FFMPEG` con el paquete Base ARM64 y [`VisioForge.DotNet.Core.Redist.FFMPEG.arm64`](https://www.nuget.org/packages/VisioForge.DotNet.Core.Redist.FFMPEG.arm64/) en su lugar

#### Paquetes Específicos de Características (Añadir según sea necesario)

##### Soporte de Formatos Multimedia

* **Paquete FFMPEG** (el modo de fuente predeterminado `FFMPEG`: archivos, transmisiones de red, flujos en memoria, Blu-ray, miniaturas y captura de fotogramas):
  * [Versión x86](https://www.nuget.org/packages/VisioForge.DotNet.Core.Redist.FFMPEG.x86/)
  * [Versión x64](https://www.nuget.org/packages/VisioForge.DotNet.Core.Redist.FFMPEG.x64/)
  * [Versión ARM64](https://www.nuget.org/packages/VisioForge.DotNet.Core.Redist.FFMPEG.arm64/)
* **Paquete de Salida MP4**:
  * [Versión x86](https://www.nuget.org/packages/VisioForge.DotNet.Core.Redist.MP4.x86/)
  * [Versión x64](https://www.nuget.org/packages/VisioForge.DotNet.Core.Redist.MP4.x64/)
  * [Versión ARM64](https://www.nuget.org/packages/VisioForge.DotNet.Core.Redist.MP4.arm64/)
* **WebM**: sin paquete aparte; el paquete FFMPEG reproduce WebM. `VisioForge.DotNet.Core.Redist.WebM.x86` y `.x64` ya no son necesarios y ya no se actualizan: elimínelos del proyecto al actualizar el SDK; fijan una versión anterior de `VisioForge.DotNet.Core.Redist.Base.x86`/`.x64` y NuGet informa de un conflicto de versiones.

##### Soporte de Fuentes

* **Paquete Fuente VLC** (para fuentes de archivo/cámara IP):
  * [Versión x86](https://www.nuget.org/packages/VisioForge.DotNet.Core.Redist.VLC.x86/)
  * [Versión x64](https://www.nuget.org/packages/VisioForge.DotNet.Core.Redist.VLC.x64/)
  * [Versión ARM64](https://www.nuget.org/packages/VisioForge.DotNet.Core.Redist.VLC.arm64/)

##### Soporte de Formatos de Audio

* **Ogg Vorbis, FLAC y Speex**: sin paquete aparte; el paquete FFMPEG los reproduce. `VisioForge.DotNet.Core.Redist.XIPH.x86` y `.x64` ya no son necesarios y ya no se actualizan: elimínelos del proyecto al actualizar el SDK; fijan una versión anterior de `VisioForge.DotNet.Core.Redist.Base.x86`/`.x64` y NuGet informa de un conflicto de versiones.

> **Filtros LAV:** `MediaPlayerCore` ya no usa los filtros LAV y no necesita ningún paquete LAV. Los modos de fuente `LAV` y `GPU` se eliminaron: use `FFMPEG` y establezca `Source_FFMPEG_HWDecoder` para elegir un decodificador por hardware. Los filtros LAV que instale usted mismo aún pueden indicarse con `Custom_Splitter` y `Custom_Video_Decoder`. En `File_DS`, cuando ningún divisor (splitter) de DirectShow instalado puede abrir el archivo —Windows de fábrica no incluye divisor para MP4 ni MKV—, el SDK lo reproduce con la fuente FFMPEG, así que el paquete FFMPEG también es necesario para esos archivos. Las asignaciones de varios flujos de vídeo (`Multiple_Video_Streams_Mappings_Add`) siguen necesitando un divisor del sistema.

## Instaladores Silenciosos Automáticos

Para escenarios donde prefieras despliegue basado en instaladores, el SDK ofrece instaladores silenciosos automáticos que requieren privilegios administrativos.

### Instaladores Disponibles

#### Componentes Principales

* **Paquete Base** (siempre requerido):
  * [Instalador x86](https://files.visioforge.com/redists_net/redist_dotnet_base_x86.exe)
  * [Instalador x64](https://files.visioforge.com/redists_net/redist_dotnet_base_x64.exe)

#### Soporte de Formatos Multimedia

* **Paquete FFMPEG** (para fuentes de archivo/cámara IP):
  * [Instalador x86](https://files.visioforge.com/redists_net/redist_dotnet_ffmpeg_x86.exe)
  * [Instalador x64](https://files.visioforge.com/redists_net/redist_dotnet_ffmpeg_x64.exe)

#### Soporte de Fuentes

* **Paquete Fuente VLC** (para fuentes de archivo/cámara IP):
  * [Instalador x86](https://files.visioforge.com/redists_net/redist_dotnet_vlc_x86.exe)
  * [Instalador x64](https://files.visioforge.com/redists_net/redist_dotnet_vlc_x64.exe)
  * Los instaladores x86 y x64 se instalan uno junto al otro. En un equipo donde un instalador x64 anterior se ejecutó después del x86, los archivos x64 quedaron en la carpeta x86: instale el nuevo instalador x64 y después ejecute el instalador x86, aunque ya esté instalado (restaura los archivos x86 sin mostrar ventanas).

#### Soporte de Formatos de Audio

* **Ogg Vorbis, FLAC y Speex**: sin instalador aparte; el instalador FFMPEG los cubre. Los instaladores XIPH ya no son necesarios.

## Instalación Manual

Para escenarios de despliegue avanzados que requieren control preciso sobre la instalación de componentes, siga estos pasos:

### Paso 1: Dependencias de Runtime

* **Con Privilegios Administrativos**: Instale el runtime VC++ 2022 (v143) (x86/x64) y las DLLs de runtime OpenMP usando ejecutables redistribuibles o módulos MSM.
* **Sin Privilegios Administrativos**: Copie las DLLs de runtime VC++ 2022 (v143) (x86/x64) y runtime OpenMP directamente a la carpeta de su aplicación.

### Paso 2: Componentes Principales

* Copie las DLLs VisioForge_MFP/VisioForge_MFPX (o versiones x64) desde el directorio Redist\Filters a la carpeta de su aplicación.

### Paso 3: Ensamblados .NET

* Copie los ensamblados .NET a la carpeta de su aplicación o instálelos en el Caché de Ensamblados Global (GAC).

### Paso 4: Filtros DirectShow

* Copie y registre en COM los filtros DirectShow del SDK usando [regsvr32.exe](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/regsvr32) u otro método adecuado.

### Paso 5: Configuración del Entorno

* Añada la carpeta que contiene los filtros a la variable de entorno PATH del sistema si el ejecutable de su aplicación está ubicado en un directorio diferente.

## Configuración de Filtros DirectShow

El SDK usa varios filtros DirectShow para funcionalidad específica. A continuación se presenta una lista completa organizada por categoría de característica:

### Filtros de Características Básicas

* VisioForge_Video_Effects_Pro.ax
* VisioForge_MP3_Splitter.ax
* VisioForge_H264_Decoder.ax
* VisioForge_Audio_Mixer.ax

### Filtros de Efectos de Audio

* VisioForge_Audio_Effects_4.ax (efectos de audio legacy)

### Filtros de Soporte de Streaming

#### Streaming RTSP

* VisioForge_RTSP_Sink.ax
* Filtros MP4 (legacy/modernos, excluyendo muxer)

### Filtros de Fuente

#### Fuente VLC

* VisioForge_VLC_Source.ax
* Carpeta Redist\VLC completa con registro COM
* Variable de entorno VLC_PLUGIN_PATH apuntando a carpeta VLC\plugins

#### Fuente FFMPEG

* VisioForge_FFMPEG_Source.ax (x86), VisioForge_FFMPEG_Source_x64.ax (x64) o VisioForge_FFMPEG_Source_ARM64.ax (ARM64)
* Carpeta Redist\FFMPEG completa de esa arquitectura (Redist\FFMPEG\arm64 para ARM64), añadida a la variable PATH de Windows
* El setup del SDK instala los archivos `.ax` x86 y x64 de FFMPEG Source una sola vez para todos los productos de VisioForge, en `Program Files\Common Files\VisioForge\FFMPEG Source 2026.12\x64` y `Program Files (x86)\Common Files\VisioForge\FFMPEG Source 2026.12\x86` (`Program Files\Common Files\VisioForge\FFMPEG Source 2026.12\x86` en Windows de 32 bits), no en Redist\FFMPEG (el de ARM64 sigue en Redist\FFMPEG\arm64): cópielos desde esas carpetas o tómelos del paquete NuGet `VisioForge.DotNet.Core.Redist.FFMPEG.<arch>`

#### Fuente de Memoria

* VisioForge_AsyncEx.ax

#### Decodificación WebM

* Sin filtros aparte: los archivos WebM se reproducen con el FFMPEG Source de arriba.

#### Fuentes de Streaming en Red

* VisioForge_RTSP_Source.ax
* VisioForge_RTSP_Source_Live555.ax
* Filtros FFMPEG o VLC

#### Fuentes de Formato de Audio

* Sin filtros aparte: los archivos Ogg Vorbis, FLAC y Speex se reproducen con el FFMPEG Source de arriba.

### Filtros de Características Especiales

#### Encriptación de Video

* VisioForge_Encryptor_v8.ax
* VisioForge_Encryptor_v9.ax

#### Aceleración GPU

* VisioForge_DXP.dll / VisioForge_DXP64.dll (efectos de video GPU DirectX 11)

### Consejo de Registro de Filtros

Para simplificar el proceso de registro COM para todos los filtros DirectShow en un directorio, coloque el archivo "reg_special.exe" del redistribuible del SDK en la carpeta de filtros y ejecútelo con privilegios administrativos.

---
Para más ejemplos de código y ejemplos, visite nuestro [repositorio de GitHub](https://github.com/visioforge/.Net-SDK-s-samples).