---
title: Desplegar TVFVideoEdit en aplicaciones Delphi y ActiveX
description: Despliegue TVFVideoEdit en aplicaciones Delphi y ActiveX con instaladores automáticos o configuración manual para componentes y dependencias requeridos.
tags:
  - All-in-One Media Framework
  - Delphi
  - ActiveX
  - DirectShow
  - Windows
  - VCL
  - Encoding
  - Editing
  - IP Camera
  - MP4
  - WebM
  - H.264
  - AAC
primary_api_classes:
  - TVFVideoEdit

---

# Guía de despliegue de la biblioteca TVFVideoEdit

## Introducción

La biblioteca TVFVideoEdit proporciona potentes capacidades de edición de video para sus aplicaciones Delphi y ActiveX. Esta guía explica cómo desplegar correctamente todos los componentes necesarios para asegurar que su aplicación funcione correctamente en sistemas de usuarios finales sin requerir el marco de desarrollo completo.

Implemente los filtros que se incluyen con su versión de la biblioteca, desde sus instaladores redistribuibles. Con un filtro de otra versión, el componente muestra la marca de agua de prueba o un mensaje de prueba, incluso con una licencia válida.

## Opciones de despliegue

Tiene dos métodos principales para desplegar los componentes de la biblioteca TVFVideoEdit: instaladores automáticos o instalación manual. Cada enfoque tiene ventajas específicas dependiendo de sus requisitos de distribución.

### Instaladores silenciosos automáticos

Para un despliegue optimizado, ofrecemos paquetes de instaladores silenciosos que manejan toda la instalación de componentes necesarios sin interacción del usuario:

#### Paquete base requerido

* **Componentes base** (siempre requeridos):
  * [Versión Delphi](https://files.visioforge.com/redists_delphi/redist_video_edit_base_delphi.exe)
  * [Versión ActiveX](https://files.visioforge.com/redists_delphi/redist_video_edit_base_ax.exe)

#### Paquetes de características opcionales

* **Paquete FFMPEG** (requerido para soporte de archivos y cámaras IP (solo para motor de fuente FFMPEG)):
  * [Arquitectura x86](https://files.visioforge.com/redists_delphi/redist_video_edit_ffmpeg.exe)
  * Registra FFMPEG Source para aplicaciones de 32 y 64 bits.

* **Paquete de salida MP4** (para creación de video MP4):
  * [Arquitectura x86](https://files.visioforge.com/redists_delphi/redist_video_edit_mp4.exe)

### Proceso de instalación manual

Para situaciones donde necesita control preciso sobre el despliegue de componentes, siga estos pasos detallados:

1. **Instalar dependencias de Visual C++**
   * Instale el redistribuible VC++ 2010 SP1:
     * [Versión x86](https://files.visioforge.com/shared/vcredist_2010_x86.exe)
     * [Versión x64](https://files.visioforge.com/shared/vcredist_2010_x64.exe)

2. **Desplegar componentes core de Media Foundation**
   * Copie todos los DLLs MFP del directorio `Redist\Filters` a la carpeta de su aplicación

3. **Registrar filtros DirectShow**
   * Copie y registre COM estos filtros DirectShow esenciales usando [regsvr32.exe](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/regsvr32).
   * **Bitness:** el nombre de archivo simple es el filtro **x86 (32 bits)**; el filtro **x64 (64 bits)** correspondiente lleva el sufijo `_x64` (por ejemplo `VisioForge_Video_Effects_Pro_x64.ax`). Ambos se incluyen en el paquete redistribuible; despliegue y registre la variante que coincida con la arquitectura objetivo de su aplicación. Las aplicaciones de 64 bits deben registrar las variantes `_x64`.
     * `VisioForge_Audio_Effects_4.ax`
     * `VisioForge_Dump.ax`
     * `VisioForge_RGB2YUV.ax`
     * `VisioForge_Video_Effects_Pro.ax`
     * `VisioForge_Video_Mixer.ax`
     * `VisioForge_Video_Resize.ax`
     * `VisioForge_WavDest.ax`
     * `VisioForge_YUV2RGB.ax`
     * `VisioForge_FFMPEG_Source.ax`

   La funcionalidad de captura de pantalla (anteriormente entregada como `VisioForge_Screen_Capture.ax`) ahora forma parte de los filtros base y no requiere un paso de registro separado.

4. **Configurar ajustes de ruta**
   * Agregue la carpeta que contiene estos filtros a la variable de entorno del sistema `PATH` si el ejecutable de su aplicación reside en un directorio diferente

## Instalación de componentes adicionales

### Integración FFMPEG

Para habilitar soporte avanzado de formatos de medios:

* Copie `Redist\FFMPEGv7\x86` para una aplicación de 32 bits, o `Redist\FFMPEGv7\x64` para una de 64 bits
* Registre sus archivos .ax con `regsvr32.exe` como administrador: FFMPEG Source lee los archivos de entrada y FFMPEG Encoder escribe `Format_FFMPEG`
* Distribuya con ellos `Redist\FFMPEG\LICENSE.TXT` (la licencia LGPL de FFmpeg); la carpeta ya no contiene nada más desde que se eliminó el antiguo FFMPEG Wrapper

### Soporte VLC

Para compatibilidad de formatos extendida:

* Copie todos los archivos de la carpeta `Redist\VLC`
* Registre COM el archivo .ax usando regsvr32.exe
* Cree una variable de entorno llamada `VLC_PLUGIN_PATH`
* Establezca su valor para apuntar a la carpeta `VLC\plugins`

### Soporte de salida de audio

Para capacidades de codificación MP3:

* Copie el archivo lame.ax de la carpeta `Redist\Formats`
* Registre el archivo lame.ax usando regsvr32.exe

### Soporte de formato WebM

Para codificación y decodificación WebM:

* Instale los códecs gratuitos necesarios disponibles en el [sitio web xiph.org](https://www.xiph.org/dshow/)

### Soporte de contenedor Matroska

Para compatibilidad con formato MKV:

* Instale [Haali Matroska Splitter](https://haali.net/mkv/) para codificación y decodificación apropiada

### Salida MP4 H264/AAC

Para creación de MP4 de alta calidad con códecs modernos:

* Copie los archivos `libmfxsw32.dll` / `libmfxsw64.dll`
* Registre estos filtros DirectShow:
  * `VisioForge_H264_Encoder.ax`
  * `VisioForge_MP4_Muxer.ax`
  * `VisioForge_AAC_Encoder_v10.ax`
  * `VisioForge_Video_Resize.ax`

## Utilidad de registro masivo

Para simplificar el proceso de registro para múltiples filtros DirectShow:

* Coloque la utilidad `reg_special.exe` del paquete redistribuible en la carpeta que contiene sus filtros
* Ejecútela con privilegios de administrador para registrar todos los filtros compatibles en ese directorio

## Consejos de solución de problemas

Los problemas comunes durante el despliegue a menudo incluyen:

* Dependencias faltantes
* Registro incorrecto de componentes COM
* Problemas de configuración de ruta
* Permisos de usuario insuficientes

Asegúrese de que todos los archivos requeridos estén correctamente desplegados y registrados antes de iniciar su aplicación.

---
Por favor contacte a [nuestro equipo de soporte](https://helpdesk.visioforge.com/helpdesk/my-tickets/new) si encuentra algún problema con este proceso de despliegue. Visite nuestro [repositorio de GitHub](https://github.com/visioforge/) para ejemplos de código adicionales y ejemplos de implementación.