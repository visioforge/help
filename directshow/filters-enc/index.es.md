---
title: Filtros de Codificación DirectShow con H.264, H.265 y GPU
description: Codificadores DirectShow de video/audio con H.264, H.265, VP8, VP9, AAC, MP3 y aceleración GPU (NVENC, QuickSync, AMF) para aplicaciones Windows.
tags:
  - DirectShow
  - C++
  - Windows
  - Streaming

order: 8
sidebar_label: DirectShow Encoding Filters Pack
---

# DirectShow Encoding Filters Pack

## Introducción

El DirectShow Encoding Filters Pack proporciona un potente conjunto de componentes de codificación de medios diseñados específicamente para desarrolladores de software que construyen aplicaciones multimedia profesionales. Este kit de herramientas permite la integración fluida de capacidades de codificación de alto rendimiento para streams de audio y video en una amplia variedad de formatos populares.

---

## Instalación

Antes de usar los ejemplos de código e integrar los filtros en su aplicación, primero debe instalar el DirectShow Encoding Filters Pack desde la [página del producto](https://www.visioforge.com/encoding-filters-pack).

**Pasos de Instalación**:

1. Descargue el instalador del Encoding Filters Pack desde la página del producto
2. Ejecute el instalador con privilegios administrativos
3. El instalador registrará todos los filtros de codificación y muxing
4. Las aplicaciones de ejemplo y código fuente estarán disponibles en el directorio de instalación

**Nota**: Todos los filtros deben estar correctamente registrados en el sistema antes de poder usarlos en sus aplicaciones. El instalador maneja esto automáticamente.

**Windows on Arm**: para aplicaciones ARM64 nativas, instale en su lugar el setup Encoding Filters Pack ARM64. Incluye el FFMPEG Encoder, el codificador AAC (v10), el codificador MP3 (LAME), MF Mux, RTSP Sink, RTSP Source y los filtros base; los demás filtros no tienen compilación ARM64. No tiene filtros x86 y no se puede instalar junto al pack x86/x64, por lo que una aplicación x86 en Windows on Arm necesita el pack x86/x64. Consulte [Archivos redistribuibles](../deployment/redistributable-files.md#encoding-filters-pack).

---

## Licencias

El instalador registra los filtros en el sistema; no los activa. Un filtro que acepta una clave de licencia la recibe a través de `IVFRegister`: obtenga la interfaz del filtro y llame a `SetLicenseKey` antes de configurarlo o de ejecutar el grafo. La declaración de la interfaz para C++, C# y Delphi está en la [guía de registro del SDK](../how-to-register.md).

Sin clave, el codificador FFMPEG, el codificador H.264 (v10), MF Mux y RTSP Sink X ponen una marca de prueba en la esquina superior izquierda del vídeo.

El codificador FFMPEG, el codificador H.264 (v10), el muxer MP4 (v10) y MF Mux muestran además una vez un cuadro de diálogo modal **Unregistered version**, en la primera llamada que los configura (el nombre del archivo de salida o los parámetros del codificador), y siguen funcionando. Los filtros RTSP Sink aceptan la clave y nunca muestran un diálogo, así que establezca la clave en RTSP Sink X antes de transmitir.

`SetLicenseKey` devuelve `S_OK` tanto si la clave es válida como si no. Una clave incorrecta o caducada se nota en tiempo de ejecución, por la marca o el diálogo, y no como una llamada fallida.

Si tiene una clave del Video Encryption SDK, establézcala también en el codificador H.264 (v10). El codificador la acepta igual que la suya propia.

### Claves de licencia por filtro

| Filtro | Binario | IVFRegister |
|---|---|---|
| Codificador H.264 (v10) | `VisioForge_H264_Encoder.ax` | Sí |
| Muxer MP4 (v10) | `VisioForge_MP4_Muxer_v10.ax` | Sí |
| MF Mux | `VisioForge_MF_Mux.ax` | Sí |
| Codificador FFMPEG | `VisioForge_FFMPEG_Encoder.ax` | Sí |
| RTSP Sink | `VisioForge_RTSP_Sink.ax` | Sí |
| RTSP Sink X | `VisioForge_RTSP_Sink_X_x64.ax` | Sí |
| NVENC | `VisioForge_NVENC.ax` | No |
| Codificador H.264 v9 | `VisioForge_H264_Encoder_v9.ax` | No |
| Decodificador H.264 | `VisioForge_H264_Decoder.ax` | No |
| Muxer MP4 v9 | `VisioForge_MP4_Muxer.ax` | No |
| Codificador AAC (v10) | `VisioForge_AAC_Encoder_v10.ax` | No |
| Codificador MP3 (LAME) | `VisioForge_LAME.ax` | No |
| Filtros WebM | `VisioForge_WebM_*.ax` | No |
| RTSP Source | `VisioForge_RTSP_Source_Live555.ax` | No |
| Filtros base | `VisioForge_BaseFilters.ax` | No |

Los filtros marcados con No no implementan `IVFRegister`: `QueryInterface` devuelve `E_NOINTERFACE` y no necesitan clave.

### C++

```cpp
// Justo después de crear el filtro, antes de configurarlo o de ejecutar el grafo
IVFRegister* pRegister = nullptr;
if (SUCCEEDED(pFilter->QueryInterface(IID_IVFRegister, reinterpret_cast<void**>(&pRegister))))
{
    WCHAR licenseKey[] = L"YOUR-LICENSE-KEY";
    pRegister->SetLicenseKey(licenseKey);
    pRegister->Release();
}
```

### C\#

```cs
var registration = filter as IVFRegister;
registration?.SetLicenseKey(licenseKey);
```

---

## Características Principales

### Soporte de Codificación Multi-Formato

El paquete de filtros soporta numerosos formatos estándar de la industria, incluyendo:

- **Contenedor MP4** con códecs H264, HEVC y AAC
- Streams **MPEG-TS**
- Contenedores **MKV** (Matroska)
- Formato **WebM** con códecs de video VP8/VP9
- Múltiples formatos de audio incluyendo **Vorbis**, **MP3**, **FLAC** y **Opus**

### Aceleración por Hardware

Los desarrolladores pueden aprovechar la aceleración GPU para mejorar el rendimiento de codificación:

- Tecnología **Intel** QuickSync
- Aceleración por hardware **AMD/ATI**
- Soporte de codificación **Nvidia** NVENC

Esta optimización por hardware mejora dramáticamente las velocidades de codificación mientras reduce la carga de CPU en sus aplicaciones.

### Opciones de Implementación Flexibles

El paquete incluye:

- Codificadores H264/AAC independientes utilizando recursos de CPU
- Componentes muxer especializados con codificadores de video y audio integrados
- Opciones para rutas de codificación basadas en CPU y GPU

## Capacidades Técnicas

Los componentes de filtros se integran perfectamente en pipelines de aplicaciones DirectShow, proporcionando a los desarrolladores:

- Codificación de video de alta calidad a varias tasas de bits y resoluciones
- Compresión de audio eficiente con ajustes de calidad configurables
- Soporte de formatos de contenedor avanzado con parámetros personalizables
- Compatibilidad con grafos de filtros DirectShow para implementación directa

Para especificaciones detalladas y una lista completa de todos los codificadores de video/audio soportados y formatos de salida, visite la [página del producto](https://www.visioforge.com/encoding-filters-pack).

## Historial de Versiones

### Versión 2026.12

- Eliminado el filtro muxer SSF (`VisioForge_SSF_Muxer.ax`, salida Microsoft IIS Smooth Streaming); Microsoft ya no mantiene IIS Media Services
- Eliminado el filtro codificador AAC legacy v9 (`VisioForge_AAC_Encoder.ax`); el paquete ahora incluye el codificador AAC v10

### Versión 11.4

- Componentes de filtros actualizados para coincidir con implementaciones actuales del SDK .NET
- Codificadores AMD AMF H264/H265 mejorados con últimas optimizaciones
- Codificadores Intel QuickSync H265 mejorados para mejor rendimiento
- Aplicaciones de ejemplo actualizadas con nuevos ejemplos de código

### Versión 11.0

- Filtros sincronizados con versiones actuales del SDK .NET
- Codificadores Nvidia NVENC H264/H265 actualizados para mejor calidad
- Introducido nuevo componente de filtro muxer SSF

### Versión 10.0

- Todos los filtros actualizados para alinear con implementaciones del SDK .NET
- Codificadores Media Foundation mejorados (H264, H265, AAC)
- Agregado filtro de codificador de video NVENC dedicado como reemplazo del codificador CUDA

### Versión 9.0

- Contenedor MP4 optimizado con salida H264/AAC
- Soporte de formato WebM expandido con capacidades de codificación VP9
- Rendimiento del filtro codificador H265 mejorado
- Codificadores Intel QuickSync H264 mejorados

### Versión 8.6

- Implementado filtro sink RTSP para aplicaciones de streaming
- Agregado filtro sink RTMP en estado BETA
- Filtro codificador AAC actualizado con mejoras de calidad

### Versión 8.5 - Lanzamiento Inicial

- Primer lanzamiento público incluyendo filtros de SDKs .NET
- Componentes principales: codificador AAC, codificadores H264 (CPU/GPU)
- Codificadores adicionales: H265 (CPU/GPU), VP8, Vorbis
- Soporte de contenedor: muxer MP4, muxer WebM
- Capacidades de streaming: fuente RTSP, fuente RTMP

---

## Recursos

- [Página del Producto](https://www.visioforge.com/encoding-filters-pack) - Compra, licenciamiento e información del producto
- [Ejemplos de Código](https://github.com/visioforge/directshow-samples/tree/main/Encoding%20Filters%20Pack) - Aplicaciones de ejemplo y ejemplos de implementación

---

## Ver También

- [Referencia de Códecs](codecs-reference.md) - Documentación completa de códecs de video y audio
- [Referencia de Muxers](muxers-reference.md) - Especificaciones de formatos de contenedor
- [Interfaz NVENC](interfaces/nvenc.md) - API del codificador hardware NVIDIA
- [Ejemplos de Código](examples.md) - Ejemplos prácticos de codificación
