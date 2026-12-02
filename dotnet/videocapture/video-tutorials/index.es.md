---
title: Captura de video en C# y .NET - tutoriales con ejemplos
description: Implemente captura de video en aplicaciones .NET - aprenda a capturar desde cámaras IP, webcams y pantallas con ejemplos detallados de código y pasos.
tags:
  - Video Capture SDK
  - .NET
  - DirectShow
  - Capture

order: 1
sidebar_label: Video Tutorials With Sample Code
---

# Tutoriales de captura de video .NET con ejemplos de código fuente

¿Está buscando implementar capacidades de captura de video de grado profesional en sus aplicaciones .NET? Estos tutoriales proporcionan guía paso a paso con ejemplos de código completamente funcionales para integrar varios escenarios de captura de video en sus proyectos.

## Tutoriales de integración de cámaras IP

Conectarse a cámaras IP le permite incorporar feeds de seguridad, monitoreo remoto y funcionalidad de vigilancia en sus aplicaciones.

* [**Guía de Grabación de Cámara IP a MP4**](ip-camera-capture-mp4.md) - Aprenda cómo conectarse a cámaras IP y grabar archivos MP4 de alta calidad con compresión H.264
* [**Audio bidireccional con cámara IP**](ip-camera-two-way-audio.md) - Hable por el altavoz de la cámara: el micrófono del PC llega a la cámara por el backchannel de audio ONVIF mientras la aplicación muestra y reproduce la cámara
* [**Implementación de Vista Previa en Vivo de Cámara IP**](ip-camera-preview.md) - Descubra cómo mostrar feeds de cámara IP en tiempo real en su aplicación con tasas de cuadros configurables

Nuestros tutoriales cubren protocolos RTSP, HTTP y ONVIF para conectarse a una amplia gama de modelos de cámaras IP de los principales fabricantes. Consulte nuestro [directorio de marcas de cámaras IP](../../camera-brands/index.md) para URLs RTSP específicas por marca.

## Tutoriales de grabación de pantalla

Capture su escritorio, ventanas de aplicaciones o regiones específicas de pantalla con precisión de píxel. Ideal para crear tutoriales, demos o herramientas de asistencia remota.

* [**Captura de Pantalla a Formato AVI**](screen-capture-avi.md) - Implemente captura de pantalla completa o de región al formato AVI estándar de la industria con codecs configurables
* [**Grabación de Pantalla a Archivos MP4**](screen-capture-mp4.md) - Cree grabaciones MP4 eficientes de la actividad del escritorio con configuraciones de calidad ajustables
* [**Pantalla y webcam en imagen dentro de imagen**](screen-webcam-picture-in-picture.md) - Grabe la pantalla con la webcam en una esquina y el micrófono en un solo MP4, para webinars y demostraciones
* [**Captura de Pantalla con Salida WMV**](screen-capture-wmv.md) - Utilice el formato WMV para grabaciones de pantalla con tamaño de archivo optimizado y compatibilidad

Aprenda a capturar movimientos del mouse, clics y actividad del teclado junto con sus grabaciones de pantalla para demostraciones completas.

## Tutoriales de captura de webcam

Integre funcionalidad de webcam en sus aplicaciones para videoconferencia, reconocimiento facial, detección de movimiento o creación de contenido.

* [**Grabación de Video de Webcam a AVI**](video-capture-camera-avi.md) - Integre grabación de webcam con formato de salida AVI y compatibilidad DirectShow
* [**Captura de Webcam a Archivos MP4**](video-capture-webcam-mp4.md) - Implemente grabación de webcam de alta calidad con compresión H.264 para tamaño de archivo óptimo
* [**Webcam a MP4 en WPF**](video-capture-webcam-mp4-wpf.md) - La misma grabadora de webcam en una ventana WPF definida en XAML
* [**Grabación de Webcam con Salida WMV**](video-capture-webcam-wmv.md) - Cree grabaciones en formato WMV eficientes desde entrada de webcam con compatibilidad Windows Media
* [**Webcam a MP4 y WebM con FFmpeg**](../../general/output-formats/ffmpeg-exe.md) - Grabe una webcam en MP4 con H.264 o HEVC, o en WebM con VP9 y Opus, mediante `FFMPEGEXEOutput`
* [**Streaming de webcam por RTMP en WPF**](../network-streaming/index.md) - Muestre la vista previa de una webcam y transmítala con el micrófono por RTMP, H.264 y AAC, a MediaMTX, YouTube Live o cualquier servidor RTMP
* [**Superposición de Texto en Grabaciones de Webcam**](webcam-capture-text-overlay.md) - Dibuje un rótulo que se puede cambiar durante la grabación, la fecha y hora, el número de fotograma y el tiempo de grabación sobre un MP4 de webcam
* [**Vista previa de webcam y captura de fotogramas**](camera-video-preview.md) - Muestre la vista previa en directo de una webcam y guarde el fotograma actual en un archivo JPEG

Nuestro SDK soporta una amplia gama de resoluciones de webcam, tasas de cuadros y características especiales como enfoque automático y mejora de luz baja.

---

## Recursos adicionales

Para más ejemplos de implementación avanzada y código fuente, visite nuestro [repositorio de GitHub](https://github.com/visioforge/.Net-SDK-s-samples) que contiene la colección completa de ejemplos de código del SDK .NET. Nuestros ejemplos de código siguen las mejores prácticas para rendimiento, gestión de recursos y manejo de errores para ayudarle a crear soluciones robustas de captura de video.

¿Necesita ayuda de implementación personalizada o tiene requisitos específicos? Nuestro equipo de desarrollo está disponible para proporcionar guía técnica y revisión de código para asegurar el éxito de su proyecto.
