---
title: Pipeline Multimedia Modular - Transcodificación y Captura C#
description: Pipelines multimedia en C# con VisioForge Media Blocks SDK. Conecte bloques de fuente, procesamiento y salida para transcodificación, captura y streaming.
sidebar_label: Media Blocks SDK .NET
tags:
  - Media Blocks SDK
  - .NET
  - DirectShow
  - Windows
  - macOS
  - Linux
  - Android
  - iOS
  - Playback
  - Streaming

order: 14
---

# Media Blocks SDK para C# .NET — API de Pipeline Multimedia Modular

[Media Blocks SDK .NET](https://www.visioforge.com/media-blocks-sdk-net){ .md-button .md-button--primary target="_blank" }
[Referencia de bloques](https://www.visioforge.com/media-blocks-sdk-net/blocks){ .md-button target="_blank" }

## Introducción

El Media Blocks SDK para .NET es un framework multimedia basado en pipelines que le permite construir flujos de trabajo personalizados de procesamiento de video y audio en C#. En lugar de usar una API fija con comportamiento predefinido, usted crea un pipeline conectando bloques tipados — fuentes, codificadores, efectos, renderizadores y sinks — para construir exactamente la cadena de procesamiento que su aplicación necesita.

El SDK se ejecuta en Windows, macOS, Linux, Android e iOS. Cubre casos de uso que los SDKs de nivel superior Video Capture SDK y Media Player SDK no pueden cubrir: composición multi-fuente, pipelines de transcodificación personalizados, codificación simultánea a múltiples formatos, cadenas de efectos de video en tiempo real e integración con hardware como Blackmagic Decklink o cámaras industriales.

## Cuándo Usar Media Blocks

El Media Blocks SDK es la elección correcta cuando necesita control total sobre el pipeline multimedia. Úselo en lugar de (o junto con) los otros SDKs de VisioForge cuando:

| Escenario | SDK Recomendado |
| --------- | --------------- |
| Grabación simple de webcam a MP4 | [Video Capture SDK](../videocapture/index.md) |
| Reproducir un archivo de video con controles estándar | [Media Player SDK](../mediaplayer/index.md) |
| Pipeline personalizado: fuente → efectos → codificar → múltiples salidas | **Media Blocks SDK** |
| Composición de video en vivo desde múltiples fuentes | **Media Blocks SDK** |
| Transcodificación / conversión de formato con procesamiento personalizado | **Media Blocks SDK** |
| Grabación RTSP con post-procesamiento (overlay, redimensionar, recodificar) | **Media Blocks SDK** |
| App de medios multiplataforma Avalonia o MAUI | **Media Blocks SDK** |
| Integración con Decklink, GenICam o hardware NVIDIA | **Media Blocks SDK** |

## Casos de Uso Comunes

### Transcodificación y Conversión de Formato de Video

Convierta archivos de video entre formatos (por ejemplo, AVI a MP4, MKV a WebM) con control total sobre codecs, resolución, bitrate y procesamiento. Encadene bloques de redimensionado, desentrelazado o corrección de color entre la fuente y el codificador.

### Captura de Cámara Personalizada con Pipeline de Procesamiento

Construya flujos de trabajo de captura de cámara que van más allá de la grabación simple. Inserte efectos en tiempo real, superposiciones de texto o bloques de visión por computadora entre la fuente de cámara y el sink de archivo. Envíe a múltiples destinos simultáneamente — ventana de previsualización, archivo y stream de red.

Ver: [Tutorial de Aplicación de Visor de Cámara](GettingStarted/camera.md)

### Composición y Mezcla de Video en Vivo

Combine múltiples fuentes de video en una sola salida con el [Compositor de Video en Vivo](LiveVideoCompositor/index.md). Posicione, escale y superponga feeds de video para producción multi-cámara, picture-in-picture o layouts de cuadrícula de vigilancia.

### Grabación de Stream RTSP con Post-Procesamiento

Capture streams RTSP de cámaras IP y aplique procesamiento antes de guardar — redimensione a menor resolución, agregue superposiciones de marca de tiempo, recodifique con diferentes configuraciones de calidad o divida en segmentos.

Ver: [Guía de Guardado de Stream RTSP](Guides/rtsp-save-original-stream.md) | [Captura ONVIF con Post-Procesamiento](Guides/onvif-capture-with-postprocessing.md)

### Superposición de Texto e Imagen / Marca de Agua

Agregue superposiciones de texto, imágenes o SVG a video en vivo o archivos grabados usando el [Bloque de Gestión de Overlay](VideoProcessing/OverlayManagerBlock.md). Útil para marcas de agua, inserción de marca de tiempo, branding y visualización en pantalla.

### Lectura de Códigos de Barras y QR desde Video

Procese feeds de cámara en vivo o archivos de video para detectar y decodificar códigos de barras y códigos QR en tiempo real.

Ver: [Guía de Lector de Códigos de Barras y QR](Guides/barcode-qr-reader-guide.md)

### Grabación Pre-Evento

Implemente grabación con buffer circular que captura video continuamente y escribe clips de eventos (incluyendo metraje anterior al disparador) en disco.

Ver: [Guía de Grabación Pre-Evento](Guides/pre-event-recording.md)

## Soporte de Plataformas

| Plataforma | Frameworks de UI | Notas |
| ---------- | ---------------- | ----- |
| Windows x64 | WinForms, WPF, MAUI, Avalonia, Consola | Conjunto completo de características incluyendo puentes DirectShow |
| macOS | MAUI, Avalonia, Consola | Acceso a cámara AVFoundation |
| Linux x64, ARM64 | Avalonia, Consola | Cámara V4L2, procesamiento basado en GStreamer |
| Android | MAUI | Via integración MAUI |
| iOS | MAUI | Via integración MAUI |

## Componentes Principales del SDK

### Fuentes

Los [Bloques de Fuente](Sources/index.md) ingestan medios desde cámaras, archivos, streams de red, generadores virtuales y hardware de captura.

### Procesamiento de Video

- [Codificadores de Video](VideoEncoders/index.md) — H.264, H.265/HEVC, VP8, VP9, AV1 con aceleración GPU (NVENC, AMF, Quick Sync)
- [Decodificadores de Video](VideoDecoders/index.md) — Decodificación por hardware y software para todos los codecs principales
- [Procesamiento de Video](VideoProcessing/index.md) — Redimensionar, recortar, rotar, corrección de color, desentrelazar, efectos
- [Renderizado de Video](VideoRendering/index.md) — Mostrar video en controles WinForms, WPF, MAUI y Avalonia
- [Compositor de Video en Vivo](LiveVideoCompositor/index.md) — Mezcla y composición multi-fuente
- [Subtítulos ocultos](ClosedCaptions/index.md) — Leer subtítulos CEA-608/708 como texto, SRT o VTT, dibujarlos sobre el video y escribir subtítulos SCC o SRT en H.264/H.265

### IA y Visión por Computador

Bloques de IA en el dispositivo (ONNX / Whisper) que se insertan directamente en un pipeline de Media Blocks: sin nube, sin facturación por llamada. Consulte la [descripción general de IA](../general/ai/index.md) para ver la lista completa y las rutas de integración.

- [Detección de objetos](../general/ai/object-detection.md) — detectar objetos por fotograma con YOLOv8/YOLOX/RT-DETR
- [Analítica de objetos](../general/ai/object-analytics.md) — seguimiento, líneas de disparo y conteo por zonas poligonales
- [Detección de vocabulario abierto](../general/ai/open-vocabulary-detection.md) — detectar objetos mediante indicaciones de texto libre (OWLv2 / Grounding DINO)
- [Subtitulado con VLM](../general/ai/vlm-captioning.md) — subtitular, describir, anclar frases y aplicar OCR a los fotogramas con Florence-2
- [Búsqueda semántica de vídeo](../general/ai/semantic-video-search.md) — indexar fotogramas como embeddings CLIP y buscar por texto
- [OCR](../general/ai/ocr.md) — reconocer regiones de texto con modelos PaddleOCR
- [Reconocimiento facial](../general/ai/face-recognition.md) — detectar e identificar rostros con una galería registrada
- [Reconocimiento de matrículas](../general/ai/license-plate-recognition.md) — detectar y leer matrículas (ANPR)
- [Ocultación de PII](../general/ai/pii-redaction.md) — difuminar o pixelar rostros, matrículas y texto en pantalla
- [Eliminación de fondo](../general/ai/background-removal.md) — sustituir, difuminar o hacer transparente el fondo
- [Auto-reencuadre](../general/ai/auto-reframe.md) — reencuadrar metraje horizontal en vídeo vertical 9:16 que sigue al sujeto
- [Voz a texto](../general/ai/speech-to-text.md) — referencia de SpeechToTextBlock: ajustes, Silero VAD, tamaños de modelo, SRT/VTT
- [Inferencia ONNX genérica](../general/ai/onnx-inference.md) — ejecutar un modelo ONNX personalizado y recibir los tensores en bruto

### Procesamiento de Audio

- [Codificadores de Audio](AudioEncoders/index.md) — Codificación AAC, MP3, Vorbis, Opus, FLAC
- [Procesamiento de Audio](AudioProcessing/index.md) — Filtros, efectos, conversión de frecuencia de muestreo, mezcla de canales
- [Renderizado de Audio](AudioRendering/index.md) — Reproducción en dispositivos de audio del sistema
- [Visualizadores de Audio](AudioVisualizers/index.md) — Bloques de visualización de forma de onda y espectro

### Salida y Conectividad

- [Sinks](Sinks/index.md) — Escribe a archivos MP4, WebM, AVI, MKV, TS y streams de red
- [Bloques de Salida](Outputs/index.md) — Configuraciones de salida de alto nivel
- [Puentes](Bridge/index.md) — Conecta segmentos de pipeline y sincroniza bloques
- [Demuxers](Demuxers/index.md) y [Parsers](Parsers/index.md) — Demultiplexión y análisis de streams

### Hardware y Plataformas Específicas

- [NVIDIA](Nvidia/index.md) — Bloques de aceleración por hardware NVENC/NVDEC
- [Blackmagic Decklink](Decklink/index.md) — Hardware profesional de captura y reproducción
- [OpenCV](OpenCV/index.md) — Integración de visión por computadora
- [OpenGL](OpenGL/index.md) — Procesamiento de video basado en GPU
- [AWS](AWS/index.md) — Bloques de integración con la nube
- [Servidor RTSP](RTSPServer/index.md) — Sirve video como stream RTSP
- [Cámaras USB (UVC) en Android](../general/guides/android-usb-camera.md) — Capture desde una webcam conectada por OTG, que Camera2 no puede ver

## Comenzar

¿Listo para construir su primer pipeline? La Guía de Inicio Rápido para Desarrolladores cubre la instalación, conceptos principales, arquitectura de pipeline y ejemplos de código paso a paso:

[Guía de Inicio Rápido para Desarrolladores](GettingStarted/index.md)

Tutoriales adicionales de inicio:

- [Implementación Completa de Pipeline](GettingStarted/pipeline.md)
- [Desarrollo de Reproductor de Medios](GettingStarted/player.md)
- [Aplicación de Visor de Cámara](GettingStarted/camera.md)
- [Enumeración de Dispositivos](GettingStarted/device-enum.md)

## Guías

- [Guardar Stream RTSP en Archivo](Guides/rtsp-save-original-stream.md)
- [Visor de Stream RTSP y Reproductor de Cámaras IP](Guides/rtsp-player-csharp.md)
- [Cámaras IP RTSP en un navegador web (WHEP)](Guides/rtsp-cameras-in-browser-whep.md)
- [NVR web en Blazor: detección de movimiento y grabación de pre-evento](Guides/web-nvr-blazor.md)
- [Captura ONVIF con Post-Procesamiento](Guides/onvif-capture-with-postprocessing.md)
- [Lector de Códigos de Barras y QR](Guides/barcode-qr-reader-guide.md)
- [Grabación Pre-Evento](Guides/pre-event-recording.md)
- [Etiquetas de Metadatos de Audio](Guides/audio-metadata-tags.md)
- [Efectos de Video Personalizados y Shaders OpenGL](Guides/custom-video-effects-csharp.md)
- [Subtítulos en vivo (Whisper)](Guides/live-subtitles-whisper-csharp.md)
- [Zoom, linterna, enfoque y exposición de la cámara del teléfono (iOS, Android)](Guides/mobile-camera-controls-csharp.md)

## Recursos para Desarrolladores

- [Ejemplos de Código en GitHub](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Blocks%20SDK)
- [Guía de Despliegue](../deployment-x/index.md)
- [Referencia de API](https://api.visioforge.org/dotnet/api/index.html)
- [Registro de Cambios](../changelog.md)
- [Contrato de Licencia de Usuario Final](../../eula.md)
- [Información de Licenciamiento](https://www.visioforge.com/es/licensing)
