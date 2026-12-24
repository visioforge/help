---
title: Archivos redistribuibles de filtros DirectShow de VisioForge
description: Lista completa de archivos redistribuibles para SDKs DirectShow de VisioForge con dependencias, archivos de arquitectura y requisitos de despliegue.
tags:
  - DirectShow
  - C++
  - Windows
  - Streaming
  - Encoding
  - Decoding
  - Mixing
  - Screen Capture
  - WebM
  - H.264
  - MP3

---

# SDKs DirectShow - Referencia de archivos redistribuibles

## Descripción general

Este documento proporciona una lista completa de archivos requeridos para redistribuir cada SDK DirectShow con su aplicación. Todos los archivos deben incluirse en su instalador o paquete de despliegue.

Si su aplicación usa los filtros a través de un SDK de VisioForge para .NET, Delphi o ActiveX, implemente los filtros que se incluyen con esa versión del SDK. Un filtro de otra versión muestra allí la marca de agua de prueba o un mensaje de prueba, incluso con una licencia válida. Si usa el Video Encryption SDK, implemente sus filtros de cifrado y el codificador H.264 de la misma versión.

---
## Filtro FFMPEG Source
### Archivos principales
El mismo archivo `.ax` contiene también el filtro FFMPEG Video Decoder (CLSID `{934BBFAE-DE28-46C9-A2EC-85C84A1992BA}`): al registrar el archivo se registran ambos filtros, y el decodificador no necesita más archivos que los indicados a continuación.
#### x86 (32-bit)
**Filtro**:
- `VisioForge_FFMPEG_Source.ax` - Filtro DirectShow principal
**Bibliotecas FFmpeg** (requeridas):
- `avcodec-63.dll` - Biblioteca de códec de video/audio
- `avformat-63.dll` - Manejo de formatos de contenedor
- `avutil-61.dll` - Funciones de utilidad
- `swresample-7.dll` - Remuestreo de audio
- `swscale-10.dll` - Escalado de video y conversión de color
- `cacert.pem` - Certificados raíz; necesarios para fuentes https://, rtmps:// y tls://
- `dav1d-license.txt` - Aviso de licencia de dav1d, se distribuye con las bibliotecas FFmpeg
- `libxml2-license.txt` - Aviso de licencia de libxml2, se distribuye con las bibliotecas FFmpeg
**Runtime de Visual C++** (junto al filtro, consulte Dependencias):
- `msvcp140.dll`
- `vcruntime140.dll`
**Tamaño total**: ~33 MB
#### x64 (64-bit)
**Filtro**:
- `VisioForge_FFMPEG_Source_x64.ax` - Filtro DirectShow principal (64-bit)
**Bibliotecas FFmpeg** (requeridas):
- `avcodec-63.dll` - Versión 64-bit
- `avformat-63.dll` - Versión 64-bit
- `avutil-61.dll` - Versión 64-bit
- `swresample-7.dll` - Versión 64-bit
- `swscale-10.dll` - Versión 64-bit
- `cacert.pem` - Certificados raíz; necesarios para fuentes https://, rtmps:// y tls://
- `dav1d-license.txt` - Aviso de licencia de dav1d, se distribuye con las bibliotecas FFmpeg
- `libxml2-license.txt` - Aviso de licencia de libxml2, se distribuye con las bibliotecas FFmpeg
**Runtime de Visual C++** (junto al filtro, consulte Dependencias):
- `msvcp140.dll`
- `vcruntime140.dll`
- `vcruntime140_1.dll`
**Tamaño total**: ~45 MB
### Estructura del directorio de instalación
```
YourApp\
├── x86\
│   ├── VisioForge_FFMPEG_Source.ax
│   ├── avcodec-63.dll
│   ├── avformat-63.dll
│   ├── avutil-61.dll
│   ├── swresample-7.dll
│   ├── swscale-10.dll
│   ├── cacert.pem
│   ├── dav1d-license.txt
│   ├── libxml2-license.txt
│   ├── msvcp140.dll
│   └── vcruntime140.dll
└── x64\
    ├── VisioForge_FFMPEG_Source_x64.ax
    ├── avcodec-63.dll
    ├── avformat-63.dll
    ├── avutil-61.dll
    ├── swresample-7.dll
    ├── swscale-10.dll
    ├── cacert.pem
    ├── dav1d-license.txt
    ├── libxml2-license.txt
    ├── msvcp140.dll
    ├── vcruntime140.dll
    └── vcruntime140_1.dll
```
Las DLL de FFmpeg x86 y x64 tienen los mismos nombres, por lo que cada arquitectura necesita su propia carpeta junto a su filtro.
### Archivos de licencia
- `license.rtf` - Acuerdo de licencia del SDK (incluir en instalador)
### Dependencias
- **Runtime de Visual C++ 2015-2022**: distribuya `msvcp140.dll` y `vcruntime140*.dll` junto al filtro, como hace el setup de FFMPEG Source, o instale el Visual C++ Redistributable 2015-2022 de la arquitectura del filtro
  - Descargar: https://aka.ms/vs/17/release/vc_redist.x64.exe (x64), https://aka.ms/vs/17/release/vc_redist.x86.exe (x86)
---

## Filtro VLC Source

### Archivos principales

#### x86, x64 y ARM64

**Filtro** (uno por arquitectura):
- `VisioForge_VLC_Source.ax` - Filtro DirectShow principal (x86)
- `VisioForge_VLC_Source_x64.ax` - Filtro DirectShow principal (x64)
- `VisioForge_VLC_Source_arm64.ax` - Filtro DirectShow principal (ARM64, del paquete NuGet `VisioForge.DotNet.Core.Redist.VLC.arm64`; el instalador incluye x86, x64 y ARM64, y el instalador ARM64 también está disponible como [descarga independiente](https://files.visioforge.com/trials/visioforge_vlc_source_filter_setup_arm64.exe))

**Bibliotecas VLC** (requeridas):
- `libvlc.dll` - Biblioteca principal VLC
- `libvlccore.dll` - Funcionalidad principal VLC

**Directorio de plugins VLC** (requerido):
- `plugins\` - Carpeta completa de plugins VLC (~100+ DLLs de plugins)
  - `plugins\access\` - Protocolos de entrada
  - `plugins\audio_filter\` - Procesamiento de audio
  - `plugins\audio_mixer\` - Mezcla de audio
  - `plugins\audio_output\` - Salida de audio
  - `plugins\codec\` - Códecs
  - `plugins\control\` - Interfaces de control
  - `plugins\demux\` - Demultiplexores
  - `plugins\misc\` - Misceláneos
  - `plugins\packetizer\` - Empaquetadores
  - `plugins\services_discovery\` - Descubrimiento de servicios
  - `plugins\stream_filter\` - Filtros de stream
  - `plugins\stream_out\` - Salida de stream
  - `plugins\text_renderer\` - Renderizado de texto
  - `plugins\video_chroma\` - Conversión de color
  - `plugins\video_filter\` - Filtros de video
  - `plugins\video_output\` - Salida de video
  - `plugins\visualization\` - Visualizaciones

**Directorios de datos VLC**:
- `locale\` - Archivos de localización (opcional, ~50+ carpetas de idiomas)
- `lua\` - Scripts Lua para listas de reproducción y extensiones
- `hrtfs\` - Archivos de audio HRTF
  - `dodeca_and_7channel_3DSL_HRTF.sofa`

**Tamaño total**: ~150-200 MB (con todos los plugins y locales)

### Estructura del directorio de instalación

```
YourApp\
├── VisioForge_VLC_Source.ax          (x86; _x64.ax o _arm64.ax para x64 / ARM64)
├── libvlc.dll
├── libvlccore.dll
├── plugins\
│   ├── access\
│   ├── audio_filter\
│   ├── codec\
│   └── ... (todos los directorios de plugins)
├── locale\           (opcional)
├── lua\
└── hrtfs\
```

### Archivos de licencia

- `license.rtf` - Acuerdo de licencia del SDK

### Dependencias

- **Visual C++ Redistributable 2015-2022** (misma arquitectura que el filtro)

### Notas importantes

- **Todos los plugins VLC deben incluirse** - Los plugins faltantes causarán fallos de reproducción para ciertos formatos
- **Mantener estructura de directorios** - VLC espera plugins en subdirectorio `plugins\`
- **Una arquitectura por carpeta** - Cada compilación incluye sus propios `libvlc.dll`, `libvlccore.dll` y `plugins\`; despliegue el conjunto que corresponde al filtro y no los mezcle en una misma carpeta. Una aplicación AnyCPU guarda cada conjunto en su propia subcarpeta (por ejemplo `x86\` y `x64\`)

---
## Processing Filters Pack
### Filtros principales
#### x86 (32-bit)
**Procesamiento de video**:
- `VisioForge_Video_Effects_Pro.ax` - Filtro de efectos de video (35+ efectos)
- `VisioForge_Video_Mixer.ax` - Mezclador de video multi-fuente
- `VisioForge_Screen_Capture_DD.ax` - Captura de pantalla DirectDraw
**Procesamiento de audio**:
- `VisioForge_Audio_Enhancer.ax` - Filtro de mejora de audio
- `VisioForge_Audio_Effects_4.ax` - Efectos de audio (opcional)
- `VisioForge_Audio_Mixer.ax` - Mezclador de audio
**Filtros base** (requeridos):
- `VisioForge_BaseFilters.ax` - Biblioteca de filtros base principal
- `VisioForge_AsyncEx.ax` - Lector de archivos asíncrono (opcional)
**Bibliotecas auxiliares**:
- `VisioForge_MFP.dll` - Auxiliar Media Foundation
- `VisioForge_MFPX.dll` - Funciones MF extendidas
#### x64 (64-bit)
**Procesamiento de video**:
- `VisioForge_Video_Effects_Pro_x64.ax`
- `VisioForge_Video_Mixer_x64.ax`
- `VisioForge_Screen_Capture_DD_x64.ax`
**Procesamiento de audio**:
- `VisioForge_Audio_Enhancer_x64.ax`
- `VisioForge_Audio_Mixer_x64.ax`
**Filtros base** (requeridos):
- `VisioForge_BaseFilters_x64.ax`
- `VisioForge_AsyncEx_x64.ax` (opcional)
**Bibliotecas auxiliares**:
- `VisioForge_MFP64.dll`
- `VisioForge_MFPX64.dll`
#### ARM64
**Procesamiento de video**:
- `VisioForge_Video_Effects_Pro_ARM64.ax`
- `VisioForge_Video_Mixer_ARM64.ax`
- `VisioForge_Screen_Capture_DD_ARM64.ax`
**Procesamiento de audio**:
- `VisioForge_Audio_Enhancer_ARM64.ax`
- `VisioForge_Audio_Mixer_ARM64.ax`
**Filtros base** (requeridos):
- `VisioForge_BaseFilters_ARM64.ax`
**Bibliotecas auxiliares**:
- `VisioForge_MFP_ARM64.dll`
- `VisioForge_MFPX_ARM64.dll`

Las compilaciones ARM64 las instala el instalador ARM64 independiente, `visioforge_processing_filters_pack_setup_arm64.exe`; AsyncEx y Audio Effects 4 son solo x86/x64.
### FFMPEG Source (reemplaza a los filtros LAV)
Desde la versión 2026.12.2, el Processing Filters Pack instala y registra el FFMPEG Source en lugar de los filtros LAV. Un solo archivo `.ax` contiene tres filtros: FFMPEG Source (abre un archivo y entrega video y audio decodificados), FFMPEG Video Decoder y FFMPEG Audio Decoder.

En Windows on Arm, los procesos de 64 bits usan solo el módulo `arm64`: lo instala y registra el instalador FFMPEG Source Filter (ARM64) o el instalador ARM64 del Processing Filters Pack (el mismo componente compartido), y la copia x64 no se instala allí. El módulo x86 sigue instalándose y registrándose para los procesos de 32 bits (vea [Registro de filtros](filter-registration.md)).
El FFMPEG Source se licencia aparte del Processing Filters Pack. Sin su propia clave de licencia del FFMPEG Source funciona en modo de prueba: dibuja una marca de agua en el video que entrega y, en modo splitter, su salida comprimida solo se conecta a los decodificadores FFMPEG y a VisioForge Encryptor.
#### x86
**Filtro**:
- `VisioForge_FFMPEG_Source.ax` - FFMPEG Source, FFMPEG Video Decoder y FFMPEG Audio Decoder
**Bibliotecas FFmpeg**:
- `avcodec-63.dll`
- `avformat-63.dll`
- `avutil-61.dll`
- `swresample-7.dll`
- `swscale-10.dll`
**Archivos adicionales**:
- `cacert.pem` - Certificados raíz para fuentes https://, rtmps:// y tls://
- `msvcp140.dll`, `vcruntime140.dll` - Runtime de Visual C++
**Licencia**:
- `dav1d-license.txt` - Aviso de licencia de dav1d
- `libxml2-license.txt` - Aviso de licencia de libxml2
#### x64
Mismos archivos que x86 pero versiones de 64-bit: `VisioForge_FFMPEG_Source_x64.ax` en lugar de `VisioForge_FFMPEG_Source.ax`, y además `vcruntime140_1.dll`.
### Estructura del directorio de instalación
```
YourApp\
├── Filters\
│   ├── VisioForge_Video_Effects_Pro.ax
│   ├── VisioForge_Video_Effects_Pro_x64.ax
│   ├── VisioForge_Video_Mixer.ax
│   ├── VisioForge_Video_Mixer_x64.ax
│   ├── VisioForge_Audio_Enhancer.ax
│   ├── VisioForge_Audio_Enhancer_x64.ax
│   ├── VisioForge_BaseFilters.ax
│   ├── VisioForge_BaseFilters_x64.ax
│   ├── VisioForge_MFP.dll
│   ├── VisioForge_MFP64.dll
│   ├── VisioForge_MFPX.dll
│   └── VisioForge_MFPX64.dll
└── FFMPEG\
    ├── x86\
    │   ├── VisioForge_FFMPEG_Source.ax
    │   ├── avcodec-63.dll
    │   └── ... (otros archivos del FFMPEG Source)
    └── x64\
        ├── VisioForge_FFMPEG_Source_x64.ax
        ├── avcodec-63.dll
        └── ... (otros archivos del FFMPEG Source)
```
### Archivos de licencia
- `license.rtf` - Licencia del SDK VisioForge
- `VisioForge_AsyncEx_license.htm` - Licencia del filtro Async
- `VisioForge_Audio_Effects_4_note.txt` - Notas de efectos de audio
- `dav1d-license.txt` - Aviso de licencia de dav1d (en el directorio FFMPEG)
- `libxml2-license.txt` - Aviso de licencia de libxml2 (en el directorio FFMPEG)
### Tamaño total
- **Sin el FFMPEG Source**: ~20-30 MB
- **Con el FFMPEG Source**: ~100-110 MB
---

## Encoding Filters Pack

### Filtros principales

#### x86 (32-bit)

**Codificadores de video**:
- `VisioForge_NVENC.ax` - Codificador hardware NVIDIA
- `VisioForge_H264_Encoder.ax` - Codificador software H.264
- `VisioForge_H264_Encoder_v9.ax` - Codificador H.264 v9
- `VisioForge_H264_Decoder.ax` - Decodificador H.264
- `VisioForge_WebM_VP8_Encoder.ax` - Codificador VP8
- `VisioForge_WebM_VP9_Encoder.ax` - Codificador VP9 (en x64)
- `VisioForge_WebM_VP8_Decoder.ax` - Decodificador VP8
- `VisioForge_WebM_VP9_Decoder.ax` - Decodificador VP9

**Codificadores de audio**:
- `VisioForge_AAC_Encoder_v10.ax` - Codificador AAC v10
- `VisioForge_LAME.ax` - Codificador MP3 (LAME)
- `VisioForge_WebM_Vorbis_Encoder.ax` - Codificador Vorbis
- `VisioForge_WebM_Vorbis_Decoder.ax` - Decodificador Vorbis

**Muxers/demuxers**:
- `VisioForge_MP4_Muxer.ax` - Muxer de contenedor MP4
- `VisioForge_MP4_Muxer_v10.ax` - Muxer MP4 v10
- `VisioForge_MF_Mux.ax` - Muxer Media Foundation
- `VisioForge_WebM_Mux.ax` - Muxer WebM
- `VisioForge_WebM_Split.ax` - Splitter WebM
- `VisioForge_WebM_Source.ax` - Fuente WebM
- `VisioForge_WebM_Ogg_Source.ax` - Fuente Ogg

**Red**:
- `VisioForge_RTSP_Sink.ax` - Sink RTSP
- `VisioForge_RTSP_Source_Live555.ax` - Fuente RTSP

**Filtros base** (requeridos):
- `VisioForge_BaseFilters.ax`

**Bibliotecas auxiliares** (requeridas):
- `VisioForge_MFP.dll` - Auxiliar Media Foundation
- `VisioForge_MFP64.dll` - Auxiliar MF 64-bit
- `VisioForge_MFPX.dll` - Funciones MF extendidas
- `VisioForge_MFPX64.dll` - MF extendido 64-bit
- `VisioForge_MFT.dll` - Media Foundation Transform

**Intel QuickSync** (opcional):
- `libmfxsw32.dll` - Biblioteca software QuickSync

#### x64 (64-bit)

**Codificadores de video**:
- `VisioForge_NVENC_x64.ax`
- `VisioForge_H264_Encoder_x64.ax`
- `VisioForge_H264_Encoder_v9_x64.ax`
- `VisioForge_H264_Decoder_x64.ax`
- `VisioForge_WebM_VP8_Encoder_x64.ax`
- `VisioForge_WebM_VP9_Encoder_x64.ax`
- `VisioForge_WebM_VP8_Decoder_x64.ax`
- `VisioForge_WebM_VP9_Decoder_x64.ax`

**Codificadores de audio**:
- `VisioForge_AAC_Encoder_v10_x64.ax`
- `VisioForge_LAME_x64.ax`
- `VisioForge_WebM_Vorbis_Encoder_x64.ax`
- `VisioForge_WebM_Vorbis_Decoder_x64.ax`

**Muxers/demuxers**:
- `VisioForge_MP4_Muxer_x64.ax`
- `VisioForge_MP4_Muxer_v10_x64.ax`
- `VisioForge_MF_Mux_x64.ax`
- `VisioForge_WebM_Mux_x64.ax`
- `VisioForge_WebM_Split_x64.ax`
- `VisioForge_WebM_Source_x64.ax`
- `VisioForge_WebM_Ogg_Source_x64.ax`

**Red**:
- `VisioForge_RTSP_Sink_x64.ax`
- `VisioForge_RTSP_Source_Live555_x64.ax`

**Filtros base** (requeridos):
- `VisioForge_BaseFilters_x64.ax`

**Bibliotecas auxiliares** (igual que x86):
- `VisioForge_MFP64.dll`
- `VisioForge_MFPX64.dll`
- `VisioForge_MFT64.dll`

**Intel QuickSync** (opcional):
- `libmfxsw64.dll`

#### ARM64

El setup Encoding Filters Pack ARM64 (`visioforge_encoding_filters_pack_setup_arm64.exe`) instala un conjunto más reducido para aplicaciones ARM64 nativas en Windows on Arm:

- `VisioForge_AAC_Encoder_v10_ARM64.ax`
- `VisioForge_LAME_arm64.ax`
- `VisioForge_MF_Mux_ARM64.ax`
- `VisioForge_RTSP_Sink_ARM64.ax`
- `VisioForge_RTSP_Source_Live555_ARM64.ax`
- `VisioForge_BaseFilters_ARM64.ax`
- `VisioForge_MFP_ARM64.dll`, `VisioForge_MFPX_ARM64.dll`, `VisioForge_MFT_ARM64.dll`

Los filtros NVENC, H.264 (v9 y v10), el multiplexor MP4, WebM y RTSP Sink X no tienen compilación ARM64. El setup ARM64 no se puede instalar junto al pack x86/x64: sus filtros x64 y ARM64 registran los mismos CLSID. Desinstale uno antes de instalar el otro. El setup ARM64 no tiene filtros x86, por lo que en Windows on Arm una aplicación x86 necesita el pack x86/x64.

### Codificador FFMPEG

El codificador FFMPEG tiene su propio conjunto de bibliotecas FFmpeg:

#### x86

**Filtro**:
- `VisioForge_FFMPEG_Encoder.ax`

**Bibliotecas FFmpeg**:
- `avcodec-63.dll`
- `avdevice-63.dll`
- `avfilter-12.dll`
- `avformat-63.dll`
- `avutil-61.dll`
- `swresample-7.dll`
- `swscale-10.dll`
- `cacert.pem` - Certificados raíz; necesarios para publicar en salidas rtmps:// y tls://
- `dav1d-license.txt` - Aviso de licencia de dav1d, se distribuye con las bibliotecas FFmpeg
- `libxml2-license.txt` - Aviso de licencia de libxml2, se distribuye con las bibliotecas FFmpeg

**Información**:
- `vfffmpeg_info.txt` - Información de compilación de FFmpeg

**Runtime de Visual C++** (junto al filtro, consulte [Dependencias comunes](#dependencias-comunes)):
- `msvcp140.dll`
- `vcruntime140.dll`

#### x64

Mismos archivos que x86 pero versiones de 64-bit, además de `vcruntime140_1.dll` junto a los archivos del runtime de Visual C++.

#### ARM64

`VisioForge_FFMPEG_Encoder_ARM64.ax` con las compilaciones ARM64 de las mismas bibliotecas FFmpeg (`avdevice-63.dll` no hace falta), `cacert.pem` y el runtime de Visual C++ que cargan las bibliotecas FFmpeg, `msvcp140.dll` y `vcruntime140.dll` (ARM64). Mantenga todos ellos en la carpeta del codificador. Este FFmpeg no tiene los codificadores NVENC, QuickSync ni AMF.

### Estructura del directorio de instalación

```
YourApp\
├── Filters\
│   ├── VisioForge_NVENC.ax
│   ├── VisioForge_NVENC_x64.ax
│   ├── VisioForge_H264_Encoder.ax
│   ├── VisioForge_H264_Encoder_x64.ax
│   ├── VisioForge_AAC_Encoder_v10.ax
│   ├── VisioForge_AAC_Encoder_v10_x64.ax
│   ├── VisioForge_MP4_Muxer.ax
│   ├── VisioForge_MP4_Muxer_x64.ax
│   ├── VisioForge_BaseFilters.ax
│   ├── VisioForge_BaseFilters_x64.ax
│   ├── VisioForge_MFP.dll
│   ├── VisioForge_MFP64.dll
│   ├── VisioForge_MFPX.dll
│   ├── VisioForge_MFPX64.dll
│   ├── VisioForge_MFT.dll
│   ├── VisioForge_MFT64.dll
│   ├── libmfxsw32.dll        (QuickSync)
│   ├── libmfxsw64.dll        (QuickSync)
│   └── ... (otros filtros)
└── FFMPEG\
    ├── x86\
    │   ├── VisioForge_FFMPEG_Encoder.ax
    │   ├── avcodec-63.dll
    │   ├── avformat-63.dll
    │   └── ... (otros DLL de FFmpeg)
    └── x64\
        ├── VisioForge_FFMPEG_Encoder_x64.ax
        └── ... (DLL de FFmpeg)
```

### Archivos de licencia

- `license.rtf` - Licencia del SDK

### Tamaño total

- **Solo filtros principales**: ~40-60 MB
- **Con codificador FFMPEG**: ~120-150 MB
- **Paquete completo**: ~150-180 MB

### Requisitos de hardware

- **NVENC**: Requiere GPU NVIDIA (GeForce GTX 600+ o Quadro K+) y drivers
- **QuickSync**: Requiere CPU Intel con gráficos integrados (4ta gen+)

---
## Virtual Camera SDK
### Archivos principales
#### x86 (32-bit)
**Filtros de cámara virtual**:
- `VisioForge_Virtual_Camera.ax` - Filtro de fuente DirectShow de la cámara virtual
- `VisioForge_Virtual_Audio_Card.ax` - Filtro de fuente DirectShow de la tarjeta de audio virtual
**Filtros de fuente**:
- `VisioForge_Push_Video_Source.ax` - Fuente push para streaming a cámara virtual
- `VisioForge_Screen_Capture_DD.ax` - Captura de pantalla DirectDraw
**Procesamiento** (incluido):
- `VisioForge_Video_Effects_Pro.ax` - Efectos de video
**Filtros base** (requeridos):
- `VisioForge_BaseFilters.ax`
**Bibliotecas auxiliares** (requeridas):
- `VisioForge_MFP.dll`
- `VisioForge_MFPX.dll`
#### x64 (64-bit)
**Filtros de cámara virtual**:
- `VisioForge_Virtual_Camera_x64.ax`
- `VisioForge_Virtual_Audio_Card_x64.ax`
**Filtros de fuente**:
- `VisioForge_Push_Video_Source_x64.ax`
- `VisioForge_Screen_Capture_DD_x64.ax`
**Procesamiento**:
- `VisioForge_Video_Effects_Pro_x64.ax`
**Filtros base** (requeridos):
- `VisioForge_BaseFilters_x64.ax`
**Bibliotecas auxiliares** (requeridas):
- `VisioForge_MFP64.dll`
- `VisioForge_MFPX64.dll`
**Runtime** (requerido):
- `vcomp140.dll` - Runtime Visual C++ OpenMP, cargado por `VisioForge_MFPX64.dll`
#### ARM64
**Filtros de cámara virtual**:
- `VisioForge_Virtual_Camera_arm64.ax`
- `VisioForge_Virtual_Audio_Card_arm64.ax`
**Bibliotecas auxiliares** (requeridas):
- `VisioForge_MFP_ARM64.dll`
- `VisioForge_MFPX_ARM64.dll`
### Estructura del directorio de instalación
```
YourApp\
├── VisioForge_Virtual_Camera.ax
├── VisioForge_Virtual_Camera_x64.ax
├── VisioForge_Virtual_Audio_Card.ax
├── VisioForge_Virtual_Audio_Card_x64.ax
├── VisioForge_Push_Video_Source.ax
├── VisioForge_Push_Video_Source_x64.ax
├── VisioForge_Screen_Capture_DD.ax
├── VisioForge_Screen_Capture_DD_x64.ax
├── VisioForge_Video_Effects_Pro.ax
├── VisioForge_Video_Effects_Pro_x64.ax
├── VisioForge_BaseFilters.ax
├── VisioForge_BaseFilters_x64.ax
├── VisioForge_MFP.dll
├── VisioForge_MFP64.dll
├── VisioForge_MFPX.dll
├── VisioForge_MFPX64.dll
├── VisioForge_Virtual_Camera_arm64.ax
├── VisioForge_Virtual_Audio_Card_arm64.ax
├── VisioForge_MFP_ARM64.dll
├── VisioForge_MFPX_ARM64.dll
└── vcomp140.dll
```
### Archivos de licencia
- `license.rtf` - Licencia del SDK
### Tamaño total
~15-20 MB
### Notas importantes
- Los dispositivos de cámara virtual aparecen como cámaras web en Zoom, OBS Studio, los navegadores y otras aplicaciones de video
- Soporta hasta 4 instancias de cámara virtual
- A diferencia de los demás SDK, no necesita Visual C++ Redistributable (la nota de [Dependencias comunes](#dependencias-comunes) no se aplica): los filtros enlazan el runtime de C de forma estática, y `vcomp140.dll` (solo x64) está en la lista anterior
- Los filtros se registran con `regsvr32` (el instalador lo hace)
---

## Dependencias comunes

### Visual C++ Redistributables

Todos los SDKs salvo Virtual Camera SDK requieren el runtime de Visual C++ 2015-2022, que instala el Visual C++ Redistributable 2015-2022. FFMPEG Source puede distribuir en su lugar las DLL del runtime junto al filtro (consulte su sección).

**Enlaces de descarga**:
- x86: https://aka.ms/vs/17/release/vc_redist.x86.exe
- x64: https://aka.ms/vs/17/release/vc_redist.x64.exe

**Verificación de instalación** (programática):
```cpp
// Verificar si VC++ Redistributable está instalado
bool IsVCRedistInstalled()
{
    HKEY hKey;
    LONG result = RegOpenKeyEx(HKEY_LOCAL_MACHINE,
        L"SOFTWARE\\Microsoft\\VisualStudio\\14.0\\VC\\Runtimes\\x64",
        0, KEY_READ, &hKey);

    if (result == ERROR_SUCCESS)
    {
        RegCloseKey(hKey);
        return true;
    }
    return false;
}
```

### RGB24 a YV12 con cualquier tamaño de fotograma

`VisioForge_MFPX.dll`, `VisioForge_MFPX64.dll` y `VisioForge_MFPX_ARM64.dll`, con versión de archivo 2026.12.22.0 o posterior (incluidas en las versiones del SDK posteriores a la 2026.12.22), exportan `MFPX_RGB24ToYV12Full`, que convierte un fotograma RGB24 almacenado de abajo arriba de cualquier ancho y alto, también impares:

```cpp
int __stdcall MFPX_RGB24ToYV12Full(BYTE* pSource, BYTE* pDest, int width, int height, int srcStride);
```

- `srcStride` es la longitud en bytes de una fila de origen, como mínimo `width * 3`.
- `pDest` recibe el plano Y, después V y después U, sin relleno: `width * height + 2 * ((width + 1) / 2) * ((height + 1) / 2)` bytes. Los planos tienen el tamaño del formato `yuv420p` de FFmpeg, que guarda U antes que V.
- Un valor de retorno negativo es un error, por ejemplo un puntero nulo o un `srcStride` demasiado corto.

El filtro RGB2YUV de `VisioForge_BaseFilters` escribe la misma disposición, así que distribuya `VisioForge_BaseFilters` y `VisioForge_MFPX` de la misma versión. Con un ancho impar, sus fotogramas YV12 son mayores que en las versiones anteriores: 463 043 bytes en lugar de 462 561 para 641x481.

### Utilidad de registro

Todos los SDKs incluyen:
- `reg_special.exe` - Utilidad de registro personalizada

Esta herramienta puede usarse en lugar de `regsvr32` para registro de filtros.

---
## Lista de verificación de despliegue
### Archivos mínimos requeridos
Para cada SDK, debe incluir:
1. ✅ **Archivos de filtros** - Todos los archivos .ax para su arquitectura (x86/x64)
2. ✅ **Filtros base** - VisioForge_BaseFilters.ax (si el SDK lo requiere)
3. ✅ **DLLs auxiliares** - VisioForge_MFP*.dll, VisioForge_MFPX*.dll
4. ✅ **Dependencias** - DLLs FFmpeg, bibliotecas VLC, etc.
5. ✅ **Archivo de licencia** - license.rtf (mostrar en instalador)
6. ✅ **VC++ Redistributable** - Incluir o descargar en instalador
### Archivos opcionales
- 📄 **FFMPEG Source** - Abre la mayoría de los formatos de video (Processing Filters Pack; modo de prueba sin su propia clave de licencia)
- 📄 **DLLs QuickSync** - Codificación hardware Intel (Encoding Filters Pack)
- 📄 **Locale VLC** - Soporte multi-idioma (VLC Source)
- 📄 **Utilidad de registro** - reg_special.exe (alternativa a regsvr32)
### Consideraciones de arquitectura
**Aplicación 32-bit**:
- Incluir solo archivos x86 (.ax)
- No se necesitan versiones x64
**Aplicación 64-bit**:
- Incluir solo archivos x64 (_x64.ax)
- No se necesitan versiones x86
**Aplicación AnyCPU/.NET**:
- Incluir versiones x86 y x64
- Registrar ambas durante la instalación
- La aplicación usará la arquitectura apropiada en tiempo de ejecución
---

## Resumen de tamaño de archivos

| SDK | Tamaño mínimo | Con todas las opciones |
|-----|---------------|------------------------|
| **FFMPEG Source** | ~33 MB (x86) | ~78 MB (ambas arq.) |
| **VLC Source** | ~150 MB | ~200 MB (con locales) |
| **Processing Filters** | ~20 MB | ~110 MB (con FFMPEG Source) |
| **Encoding Filters** | ~40 MB | ~300 MB (completo) |
| **Virtual Camera** | ~15 MB | ~35 MB (ambas arq.) |

---
## Prueba del paquete de despliegue
Antes de lanzar, verifique que todos los archivos estén incluidos. Coloque el script en la carpeta del paquete y ejecútelo en una máquina de prueba limpia: al terminar, anula el registro del filtro.
```batch
@echo off
setlocal
echo Testing Filter Registration...

REM Verificar privilegios de administrador
net session >nul 2>&1
if %errorLevel% neq 0 (
    echo ERROR: This script must be run as Administrator!
    exit /b 1
)

REM Probar cada filtro
regsvr32 /s "%~dp0VisioForge_FFMPEG_Source_x64.ax"
if %errorLevel% neq 0 (
    echo ERROR: FFMPEG Source failed to register
    echo Check that the .ax file and all FFmpeg DLLs are in the script folder
    exit /b 1
)
REM Probar creación de filtro
"%~dp0YourTestApp.exe"
set TEST_RESULT=%errorLevel%
REM Quitar el registro de prueba
regsvr32 /s /u "%~dp0VisioForge_FFMPEG_Source_x64.ax"
if %TEST_RESULT% neq 0 (
    echo ERROR: YourTestApp.exe could not create the filter
    exit /b 1
)
echo FFMPEG Source test passed!
```
---

## Ver también

- [Registro de filtros](filter-registration.md) - Cómo registrar filtros
- [Integración con instaladores](installer-integration.md) - Creación de instaladores
- [Descripción del despliegue](index.md) - Guía principal de despliegue
