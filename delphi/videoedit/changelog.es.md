---
title: Changelog de TVFVideoEdit - Actualizaciones del SDK Delphi
description: Historial de versiones de TVFVideoEdit de 2.1 a 10.0 con funciones, correcciones, integración FFMPEG, soporte Windows 8 y efectos de video.
tags:
  - All-in-One Media Framework
  - Delphi
  - ActiveX
  - Windows
  - VCL
  - Streaming
  - Editing
primary_api_classes:
  - TVFVideoEdit

---

# Biblioteca TVFVideoEdit: Historial Completo de Versiones

## Versión 2026.12.24 - Filtros de la misma versión

- **Filtros de la misma versión**: los filtros FFMPEG Source, FFMPEG Encoder, VLC Source, H264 Encoder v10, MP4 Muxer v10, MF Mux, RTSP Sink y Video Encryptor deben ser de esta versión. Con una copia anterior, el componente muestra la marca de agua de prueba o un mensaje de prueba incluso con licencia. Actualice los instaladores redistribuibles junto con la biblioteca.

## Versión 2026.12.2 - FFMPEG Source sustituye a LAV Filters

- **Un filtro de salida que no puede crearse ahora detiene la conversión**: cuando un filtro que el formato seleccionado necesita —como el multiplexor MP4 o el codificador H.264, el Encryptor, el multiplexor AVI, DV o WebM, o el File Writer— no puede crearse, `Start` informa del error propio de ese filtro mediante `OnError` y se detiene de inmediato, disparando `OnStop` como con sus demás errores de inicio. Antes, la conversión continuaba y fallaba más tarde con «Unable to connect …», o no generaba ningún archivo. Un codificador de audio que no puede crearse es opcional en las salidas AVI y MKV, MP4, DV y personalizadas: su error va a `OnError` y la conversión continúa sin audio, como antes.
- **LAV Filters eliminado**: los instaladores ya no instalan ni registran LAV Filters, y se elimina `IP_Auto_LAV`: el código que lo utiliza ya no compila. Utilice `IP_Auto_FFMPEG`, que reproduce a través de VisioForge FFMPEG Source.
- **Cámaras IP FFMPEG en aplicaciones de 32 y 64 bits**: los tipos de cámara IP FFMPEG reproducen a través de la versión actual de VisioForge FFMPEG Source; se elimina el antiguo motor FFMPEG.
- **Redistribuible FFMPEG para ambas arquitecturas**: `redist_video_edit_ffmpeg` instala FFMPEG Source con sus decodificadores de video y audio y el codificador FFMPEG para aplicaciones de 32 y 64 bits; antes solo cubría las aplicaciones de 32 bits.
- **`Format_FFMPEG` con el codificador FFMPEG, 32 y 64 bits**: `Format_FFMPEG` ya no usa el antiguo FFMPEG Wrapper (FFmpeg 2.x, solo 32 bits); cada `FFMPEG_OutputFormat` escribe a través del codificador FFMPEG actual. `FFMPEGOutputFormat_FLV` lleva ahora H.264 y AAC; los formatos MPEG-1, VCD, MPEG-2, MPEG-2 TS, SVCD y DVD escriben video MPEG-1 o MPEG-2 con audio MP2, y VCD, SVCD y DVD toman su tamaño, sus tasas de bits, su búfer de vídeo y su GOP estándar para los valores `FFMPEG_*` que quedan en 0; los demás formatos codifican a 2 Mbps cuando `FFMPEG_VideoBitrate` es 0. `FFMPEG_AspectRatioW` y `FFMPEG_AspectRatioH` se aplican con cualquier tamaño de salida. Con audio MP2, un `FFMPEG_AudioBitrate` fuera de la tabla de audio MPEG se notifica mediante `OnError` y el inicio se rechaza. `FFMPEG_TVSystem` elige 576 (PAL) o 480 (NTSC, Film) líneas; la velocidad de fotogramas sigue siendo la de la fuente, y MPEG-1 y VCD necesitan una estándar (de 23,976 a 60 fps). `FFMPEG_VideoMinBitrate`, `FFMPEG_VideoMaxBitrate` y `FFMPEG_VideoBufferSize` se expresan en bits (por segundo). El Wrapper, `VFFFMPEG.dll` y las DLL de FFmpeg 2.x ya no se instalan; `Redist\FFMPEG` solo conserva el texto de la licencia. Con audio MP2, una frecuencia de muestreo o un número de canales que MP2 no admite se notifica mediante `OnError` y el codificador elige uno.
- **El codificador H.264 XP ya no se instala**: los instaladores del SDK ya no instalan `VisioForge_H264_Encoder_XP.ax`, `VisioForge_H264_Encoder_XP_x64.ax` ni el runtime XP de Intel Media SDK `libmfxxp32.dll` / `libmfxxp64.dll`.
- **MP4 con varias pistas de audio**: ahora se escriben todas las pistas de audio de la 2 a la 8; antes el lugar de la segunda pista quedaba vacío o el inicio fallaba, y la última pista se perdía.
- **Se aplica la tasa de bits AAC de MP4**: `MP4_Audio_AAC_Bitrate` no tenía efecto desde Windows 8 y el codificador AAC usaba su valor por defecto; ahora el valor establecido llega al codificador (0 conserva el valor por defecto), así que revíselo si su código lo establece. El codificador admite 12, 16, 20, 24, 32, 40, 48, 56, 64, 72, 80, 88, 96, 104, 112, 120, 128, 140, 160, 192 o 224 kbps; otro valor se notifica mediante `OnError` y se usan 224 kbps. Con frecuencias de muestreo bajas el codificador limita la tasa a 6 bits por muestra y canal (por ejemplo, 192 kbps para 16 kHz estéreo), sin `OnError`.
- **Salida MP4 por debajo de Windows 8**: `Format_MP4` usaba allí filtros MP4 antiguos que ningún instalador instala, por lo que el inicio fallaba; ahora usa siempre los codificadores H.264 y AAC y el multiplexor MP4 actuales.
- **Los errores de inicio terminan la conversión**: un error detectado antes de que la conversión se ejecute (sin archivos de entrada, un archivo de salida que no se puede crear, una tasa de bits MP2 rechazada, la comprobación de licencia) ahora dispara `OnStop` y deja el componente libre, de modo que el siguiente `Start` empieza enseguida; antes el componente seguía ocupado y `OnStop` nunca llegaba. Cuando el error se detecta dentro de `Start`, `OnStop` se dispara antes de que `Start` regrese: un manejador de `OnStop` no debe llamar a `Start` directamente.
- **Estabilidad**: se corrige un bloqueo por corrupción del heap al construir el grafo.

- **Una reanudación fallida termina la conversión**: cuando `Run` fallaba en `Position_Set` o en `Resume`, el fallo solo se informaba mediante `OnError`, así que la conversión continuaba con el grafo en pausa y `OnStop` no llegaba nunca. Ese fallo ahora detiene la conversión igual que `Stop`: la conversión termina, `OnStop` se dispara y el siguiente `Start` comienza de inmediato.

- **Corrupción del heap en una aplicación que no crea hilos propios**: el trabajador de conversión y las llamadas de retorno de los filtros asignan memoria en el mismo gestor que el hilo principal, pero una aplicación que no crea ningún `TThread` propio dejaba ese gestor sin protección: podía fallar con infracciones de acceso aleatorias o quedarse con un grafo roto durante una conversión. La conversión y las llamadas de retorno de los filtros ya son seguras en esas aplicaciones, y una conversión ya no pierde un identificador de hilo en cada `Start`.
- **`Stop` y el cierre del formulario durante una conversión**: con una conversión en curso, un `Stop` o el cierre del formulario podían liberar el grafo bajo el hilo de conversión y cerrar la aplicación. El desmontaje ahora espera a que ese hilo termine, así que un `Stop` emitido justo después de `Start` espera a la conversión que ya está en marcha; un `Stop` o un `Start` emitido desde un manejador `OnStart`, `OnStop`, `OnProgress`, `OnMotion` o de fotogramas de vídeo se ejecuta cuando la conversión ya no está bloqueada en ese manejador.

## Versión 10.0

### Mejoras Principales

- **Compatibilidad de Medios Mejorada**: Se agregó componente dedicado de divisor MP3 para resolver problemas de reproducción con archivos MP3 problemáticos que fallan con el divisor predeterminado
- **Mejoras en Procesamiento de Audio**: Se mejoró significativamente la extracción de información y lectura de metadatos para archivos de audio Speex
- **Optimización de Rendimiento**: Se corrigió fuga de memoria crítica en la implementación de fuente FFMPEG para mejor gestión de recursos
- **Soporte de Formatos Expandido**: El filtro YUV2RGB ahora soporta completamente el formato HDYC para flujos de trabajo de video profesional

## Versión 8.7 - Actualizaciones del Motor

### Mejoras Técnicas

- **Integración VLC**: Se actualizó el motor VLC a la última versión estable (libVLC 2.2.1.0) para mejor soporte de códecs
- **Capacidades de Decodificación**: Se implementó la última versión del motor FFMPEG con compatibilidad de formatos expandida

## Versión 8.6 - Mejoras de Estabilidad

### Correcciones de Errores y Adiciones

- **Gestión de Memoria**: Se resolvió fuga de memoria crítica que afectaba aplicaciones de larga ejecución
- **Manejo de Archivos**: Se corrigieron problemas con archivos de entrada y salida cerrados incorrectamente que causaban bloqueo de recursos
- **Soporte WebM**: Se agregaron nuevos filtros WebM de alto rendimiento basados en las especificaciones oficiales del proyecto WebM

## Versión 8.4 - Expansión de Plataforma

### Soporte de Entorno de Desarrollo

- **Delphi Moderno**: Se agregó integración completa y compatibilidad con Delphi XE8
- **Expansión de Arquitectura**: Se introdujeron implementaciones de 64-bit (x64) tanto para Delphi como ActiveX

## Versión 8.3.1 - Actualización de Compatibilidad

### Herramientas de Desarrollo

- **Soporte de IDE**: Se agregó compatibilidad e integración completa con Delphi XE7

## Versión 8.3 - Versión de Rendimiento

### Mejoras Principales

- **Actualización del Decodificador**: Se mejoró sustancialmente la implementación del decodificador FFMPEG
- **Estabilidad**: Se corrigieron múltiples errores que afectaban la confiabilidad y el rendimiento

## Versión 8.0 - Actualización Mayor del Motor

### Características Clave

- **Arquitectura de Reproducción**: Se implementó motor VLC para capacidades mejoradas de reproducción de archivos de video/audio
- **Confiabilidad**: Se resolvieron varios errores críticos que afectaban el rendimiento

## Versión 7.15 - Características de Seguridad

### Protección de Medios

- **Seguridad de Contenido**: Se agregó funcionalidad de reproducción de archivos de video encriptados
- **Estabilidad**: Se implementaron correcciones menores de errores para mejor confiabilidad

## Versión 7.2 - Efectos y Rendimiento

### Mejoras Visuales

- **Implementación FFMPEG**: Se actualizó el decodificador FFMPEG para mejor soporte de formatos
- **Efectos de Video**: Se agregaron capacidades profesionales de efecto pan/zoom de video
- **Confiabilidad**: Se corrigieron errores menores para mejor estabilidad

## Versión 7.0 - Windows 8 y FFMPEG

### Soporte de Plataforma

- **Sistema Operativo**: Se agregó soporte completo para Windows 8 RTM
- **Manejo de Medios**: Se integraron capacidades completas de decodificación FFMPEG
- **Efectos Visuales**: Se mejoró sustancialmente la calidad del procesamiento de efectos de video

## Versión 6.0 - Vista Previa de Windows 8

### Expansión de Plataforma

- **Adopción Temprana**: Se agregó compatibilidad con Windows 8 Developer Preview
- **Procesamiento Visual**: Se mejoró la calidad y rendimiento de los efectos de video

## Versión 3.4 - Versión de Mantenimiento

### Mejoras de Estabilidad

- **Correcciones de Errores**: Se resolvieron múltiples problemas que afectaban la confiabilidad

## Versión 3.3 - Soporte para Delphi XE2

### Herramientas de Desarrollador

- **Compatibilidad de IDE**: Se agregó soporte e integración completa con Delphi XE2
- **Estabilidad**: Se implementaron varias correcciones de errores para mejor confiabilidad

## Versión 3.2 - Efectos y Demos

### Capacidades Mejoradas

- **Efectos Visuales**: Se mejoró significativamente el procesamiento de efectos de video
- **Recursos para Desarrolladores**: Se agregaron aplicaciones demo adicionales para implementación más fácil

## Versión 3.1 - Actualización de Efectos

### Procesamiento Visual

- **Motor de Efectos**: Se mejoraron las capacidades de procesamiento de efectos de video
- **Estabilidad**: Se corrigieron múltiples errores para mejor confiabilidad

## Versión 3.0 - Expansión de Características

### Mejoras Mayores

- **Sistema de Efectos**: Se mejoró sustancialmente la funcionalidad del filtro de efectos
- **Transmisión**: Se agregó soporte de reproducción de flujos MMS / WMV
- **Análisis de Video**: Se implementaron capacidades de detección de movimiento
- **Composición**: Se agregó funcionalidad profesional de chroma-key
- **Rendimiento Principal**: Se mejoró significativamente el motor subyacente

## Versión 2.2 - Actualización de Efectos

### Procesamiento Visual

- **Calidad de Efectos**: Se mejoró la implementación del filtro de efectos para mejores resultados visuales

## Versión 2.1 - Efectos Iniciales

### Primeras Implementaciones

- **Procesamiento Visual**: Se introdujeron las capacidades iniciales del filtro de efectos
