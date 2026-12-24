---
title: Changelog del SDK Delphi Video Capture y Notas de Versión
description: Historial de versiones de TVFVideoCapture - aceleración GPU, capacidades de streaming, actualizaciones de formatos desde la versión 4.1 hasta la 11.0.
tags:
  - All-in-One Media Framework
  - Delphi
  - ActiveX
  - Windows
  - VCL
  - Capture
  - Streaming
primary_api_classes:
  - TVFVideoCapture
  - TVFMediaPlayer

---

# Historial de Versiones de TVFVideoCapture

## Versión 2026.12.24 - Filtros de la misma versión

- **Filtros de la misma versión**: los filtros FFMPEG Source, FFMPEG Encoder, VLC Source, H264 Encoder v10, MP4 Muxer v10, MF Mux, RTSP Sink y Video Encryptor deben ser de esta versión. Con una copia anterior, el componente muestra la marca de agua de prueba o un mensaje de prueba incluso con licencia. Actualice los instaladores redistribuibles junto con la biblioteca.

## Versión 2026.12.2 - FFMPEG Source y el codificador FFMPEG sustituyen a LAV Filters

- **Un filtro de salida que no puede crearse ahora detiene el inicio**: cuando un filtro que el formato seleccionado necesita —como el multiplexor MP4 o el codificador H.264, el Encryptor, el multiplexor AVI, DV o WebM, o el File Writer— no puede crearse, `Start` informa del error propio de ese filtro mediante `OnError` y se detiene de inmediato, dejando el componente libre como con sus demás errores de inicio. Antes, el inicio continuaba y fallaba más tarde con «Unable to connect …», o no generaba ningún archivo. Un codificador de audio que no puede crearse es opcional en las salidas AVI y MKV, MP4, DV y personalizadas: su error va a `OnError` y la grabación continúa sin audio, como antes.
- **LAV Filters eliminado**: los instaladores ya no instalan ni registran LAV Filters, y se elimina `IP_Auto_LAV`. Utilice `IP_Auto_FFMPEG`, que reproduce a través de VisioForge FFMPEG Source. Un formulario guardado con `IP_Camera_Type = IP_Auto_LAV` ya no se carga («Invalid property value»): seleccione `IP_Auto_FFMPEG` en el Object Inspector (o en el .dfm) y vuelva a guardarlo. El control ActiveX reproduce el valor antiguo a través de FFMPEG Source.
- **Cámaras IP FFMPEG en aplicaciones de 32 y 64 bits**: los tipos de cámara IP FFMPEG reproducen a través de la versión actual de VisioForge FFMPEG Source; se elimina el antiguo motor FFMPEG. En las demos, la opción de cámara IP es ahora «Auto (FFMPEG Source)».
- **Salida FFMPEG con el codificador actual**: `Format_FFMPEGX` (32 y 64 bits) graba con el codificador FFMPEG actual, que no incluye x264: `FFMPEGX_SINK_VIDEO_CODEC_X264` codifica con OpenH264. `FFMPEGX_VideoRateControl` y `FFMPEGX_AudioRateControl` se aplican como opciones propias del códec seleccionado; las dos pasadas, y un modo para el que el códec no tiene opción (CRF en OpenH264, que no tiene nivel de calidad), se notifican mediante `OnError` y se ignoran. Con AAC, `FFMPEGX_AudioQualityFactor` fija la calidad VBR en décimas (1-20 para 0,1-2).
- **Redistribuible FFMPEG para ambas arquitecturas**: `redist_video_capture_ffmpeg` instala FFMPEG Source con sus decodificadores de video y audio y el codificador FFMPEG para aplicaciones de 32 y 64 bits; antes solo cubría las aplicaciones de 32 bits.
- **`Format_FFMPEG` con el codificador FFMPEG, 32 y 64 bits**: `Format_FFMPEG` ya no usa el antiguo FFMPEG Wrapper (FFmpeg 2.x, solo 32 bits); cada `FFMPEG_OutputFormat` escribe a través del codificador FFMPEG actual. `FFMPEGOutputFormat_FLV` lleva ahora H.264 y AAC; los formatos MPEG-1, VCD, MPEG-2, MPEG-2 TS, SVCD y DVD escriben video MPEG-1 o MPEG-2 con audio MP2, y VCD, SVCD y DVD toman su tamaño, sus tasas de bits, su búfer de vídeo y su GOP estándar para los valores `FFMPEG_*` que quedan en 0; los demás formatos codifican a 2 Mbps cuando `FFMPEG_VideoBitrate` es 0. `FFMPEG_AspectRatioW` y `FFMPEG_AspectRatioH` se aplican con cualquier tamaño de salida. Con audio MP2, un `FFMPEG_AudioBitrate` fuera de la tabla de audio MPEG se notifica mediante `OnError` y el inicio se rechaza. `FFMPEG_TVSystem` elige 576 (PAL) o 480 (NTSC, Film) líneas; la velocidad de fotogramas sigue siendo la de la fuente, y MPEG-1 y VCD necesitan una estándar (de 23,976 a 60 fps). `FFMPEG_VideoMinBitrate`, `FFMPEG_VideoMaxBitrate` y `FFMPEG_VideoBufferSize` se expresan en bits (por segundo). El Wrapper, `VFFFMPEG.dll` y las DLL de FFmpeg 2.x ya no se instalan; `Redist\FFMPEG` solo conserva el texto de la licencia.
- **`Format_FFMPEG` y `Format_FFMPEGX` en captura solo de audio**: en `Mode_Audio_Capture`, estos formatos provocaban una violación de acceso en `Start`, porque la parte de audio usaba un codificador que solo creaba la parte de vídeo. Ahora el inicio crea el codificador por sí mismo con los mismos ajustes y graba un archivo solo de audio: MPEG-1, MPEG-2 o FLV para `Format_FFMPEG`, y el contenedor de `FFMPEGX_*` para `Format_FFMPEGX`. Una secuencia que no puede conectarse al codificador —la de vídeo o la de audio— se notifica mediante `OnError` con el código de error, y el inicio se rechaza.
- **Audio reproducido mientras graba una salida FFMPEG**: con `Format_FFMPEG` o `Format_FFMPEGX` y `Audio_PlayAudio` activado (el valor por defecto), el audio se grababa pero no se reproducía. Ahora las salidas FFMPEG también conectan el audio al dispositivo de reproducción, como hacen las salidas AVI, MKV, MP4, DV y WebM. `Format_WMV`, `Format_Custom`, `Format_WMA` y `Format_PCM_ACM` tenían la misma carencia y también se corrigen.
- **`Format_WMV`, `Format_Custom`, `Format_AVI`, `Format_MKV`, `Format_DV`, `Format_WebM` y `Format_MP4` en captura solo de audio**: en `Mode_Audio_Capture`, estos formatos provocaban una violación de acceso en `Start`, porque la parte de audio usaba un codificador que solo creaba la parte de vídeo. Estas salidas necesitan el codificador y el perfil de la parte de vídeo, así que el inicio ahora informa mediante `OnError` de que el formato necesita la parte de vídeo y no está disponible en los modos de solo audio, y se detiene. `Format_Encrypted` comparte la salida MP4 y se comporta igual.
- **Una conexión de audio fallida rechaza el inicio**: con las salidas WMV, personalizada, WMA, PCM, LAME, AVI, MKV, DV, WebM, MP4 y cifrada, una secuencia de audio que no podía conectarse al codificador no detenía el inicio: `Format_WMV` lo notificaba mediante `OnError` y la grabación continuaba, y las demás ni eso. Ahora el fallo se informa mediante `OnError` con el código de error y el inicio se rechaza.
- **Tamaño y audio en `Format_FFMPEGX`**: `FFMPEGX_VideoWidth`, `FFMPEGX_VideoHeight`, `FFMPEGX_AudioSampleRate` y `FFMPEGX_AudioChannels` (1, 2 o 6) se ignoraban; ahora se aplican cuando son mayores que 0, y 0 conserva los de la fuente. Con audio MP2, una frecuencia de muestreo o un número de canales que MP2 no admite se notifica mediante `OnError` y el codificador elige uno; una tasa de bits fuera de la tabla de audio MPEG rechaza el inicio. `FFMPEGX_VideoGOPSize` 0, el valor por defecto, convertía cada fotograma en fotograma clave (MPEG, NVENC, VP8/VP9) o dejaba OpenH264 con uno solo; ahora conserva el GOP del codificador, de 24 fotogramas, y 1 convierte cada fotograma en fotograma clave.
- **El codificador H.264 XP ya no se instala**: los instaladores del SDK ya no instalan `VisioForge_H264_Encoder_XP.ax`, `VisioForge_H264_Encoder_XP_x64.ax` ni el runtime XP de Intel Media SDK `libmfxxp32.dll` / `libmfxxp64.dll`.
- **Se aplica la tasa de bits AAC de MP4**: `MP4_Audio_AAC_Bitrate` no tenía efecto desde Windows 8 y el codificador AAC usaba su valor por defecto; ahora el valor establecido llega al codificador (0 conserva el valor por defecto), así que revíselo si su código lo establece. El codificador admite 12, 16, 20, 24, 32, 40, 48, 56, 64, 72, 80, 88, 96, 104, 112, 120, 128, 140, 160, 192 o 224 kbps; otro valor se notifica mediante `OnError` y se usan 224 kbps. Con frecuencias de muestreo bajas el codificador limita la tasa a 6 bits por muestra y canal (por ejemplo, 192 kbps para 16 kHz estéreo), sin `OnError`.
- **Salida MP4 por debajo de Windows 8**: `Format_MP4` usaba allí filtros MP4 antiguos que ningún instalador instala, por lo que el inicio fallaba; ahora usa siempre los codificadores H.264 y AAC y el multiplexor MP4 actuales.
- **Estabilidad**: se corrige un bloqueo por corrupción del heap al construir el grafo.
- **`OnStop` tras un inicio con hilo que falla se ejecuta en el hilo principal**: con `RunInIndependentThread` (el valor predeterminado), un `Start` que fallaba dentro del hilo de captura detenía la captura desde ese hilo, de modo que `OnStop` y la limpieza de la ventana de vídeo se ejecutaban fuera del hilo principal, y un manejador de `OnStop` que actualiza controles VCL podía fallar o congelarse. La detención ahora pasa por el hilo principal una vez que existe la ventana del componente, que es el caso normal en un formulario mostrado; un inicio que se ejecuta antes de crear la ventana conserva el comportamiento anterior. Una excepción que escape del hilo de captura se notifica mediante `OnError` en lugar de perderse. `Stop` llamado desde el hilo principal o desde su propio hilo conserva su comportamiento; una detención lanzada desde el propio hilo de captura de ese componente, por ejemplo desde un manejador de `OnStart` o `OnError`, ahora también se ejecuta en el hilo principal.
- **`Stop` y el cierre del formulario durante un inicio con hilo**: con `RunInIndependentThread` (el valor predeterminado), `Start` construye el grafo en un segundo hilo, y un `Stop`, el cierre del formulario o un segundo `Start` durante ese tiempo destruían el grafo bajo el hilo en ejecución: la aplicación podía cerrarse de golpe. Ahora el desmontaje espera a que ese hilo termine, de modo que un `Stop` justo después de `Start` espera a la construcción del grafo que ya estaba en marcha; un `Stop` o un `Start` lanzado desde un manejador de `OnStart` o `OnError` al que llega el inicio se ejecuta cuando termina la construcción del grafo. `OnStart` y `OnError` durante la construcción del grafo se ejecutan ahora en el hilo principal una vez que existe la ventana del componente, por lo que un manejador que actualiza controles VCL es seguro.

- **Una reanudación o un cambio de nombre de archivo en marcha que fallan terminan la captura**: cuando `Run` fallaba en `Resume` o en `OutputFilename_ChangeOnTheFly`, el fallo solo se informaba mediante `OnError`: el componente seguía en estado de trabajo con el grafo detenido, `OnStop` no llegaba nunca y un cambio de nombre de archivo que no se aplicaba —una ruta no válida o un formato de salida que no admite el cambio en marcha— seguía devolviendo `True`. Ese fallo ahora termina la captura igual que un `Start` fallido: el estado pasa a libre, `OnStop` se dispara y `OutputFilename_ChangeOnTheFly` devuelve `False`.

- **Exploración de canales con un sintonizador de TV en aplicaciones de 64 bits**: `OnTVTunerTuneChannels` se llamaba desde un registro `TVFTVChannel` cuya dirección se truncaba a 32 bits, así que el manejador recibía valores basura o la aplicación se cerraba al explorar canales. Ahora se pasa la dirección completa del registro, y la exploración FM y el aviso de fin de exploración pasan por el mismo mensaje de ventana que la exploración de TV, de modo que `OnTVTunerTuneChannels` y `OnError` se ejecutan en el hilo principal durante toda la exploración.

- **Corrupción del heap en una aplicación que no crea hilos propios**: el trabajador de captura, el hilo de eventos del dispositivo DV y las llamadas de retorno de los filtros asignan memoria en el mismo gestor que el hilo principal, pero una aplicación que no crea ningún `TThread` propio dejaba ese gestor sin protección: podía fallar con infracciones de acceso aleatorias o quedarse con un grafo roto durante la captura. La captura y las llamadas de retorno de los filtros ya son seguras en esas aplicaciones, y una captura DV ya no pierde un identificador de hilo en cada `Start`. Un `Stop` emitido desde un manejador de evento de filtro se ejecuta cuando el manejador retorna.

## Versión 11.00 - Codificación GPU Mejorada y Soporte para Delphi Moderno

- **Compatibilidad de Framework Expandida**: Añadido soporte para entornos de desarrollo Delphi 10.4 y 11.0
- **Aceleración GPU AMD Avanzada**: Implementada codificación de video MP4 (H264/AAC) utilizando unidades de procesamiento gráfico AMD
- **Codificación Hardware GPU Intel**: Añadida codificación de video MP4 (H264/AAC) a través de GPUs Intel integradas y discretas
- **Aceleración NVIDIA CUDA**: Introducida codificación de video MP4 (H264/AAC) potenciada por hardware gráfico NVIDIA
- **Mejoras en Formato de Contenedor**: MKV mejorado con rendimiento y fiabilidad optimizados
- **Nuevo Formato de Salida**: Añadido soporte para formato contenedor MOV para compatibilidad con ecosistema Apple

## Versión 10.0 - Optimizaciones de Rendimiento y Soporte Multi-Plataforma

- **Mejora MP4**: Capacidades de salida MP4 actualizadas y mejoradas exhaustivamente
- **Mejoras de Streaming**: Filtro de fuente VLC actualizado con soporte mejorado para RTMP y HTTPS
- **Gestión de Memoria**: Corregida fuga de memoria crítica del codificador CUDA para codificación estable de larga duración
- **Optimización de Recursos**: Resuelta fuga de memoria de fuente FFMPEG para estabilidad de aplicación mejorada
- **Captura de Audio**: Filtro What You Hear mejorado para grabación superior de audio del sistema
- **Arquitectura de 64 bits**: Añadida fuente VLC x64 para TVFMediaPlayer y TVFVideoCapture (tanto Delphi como ActiveX)
- **Soporte de Formato Extendido**: Filtro YUV2RGB mejorado con soporte de formato HDYC
- **Codificación de Audio**: Codificador LAME actualizado con corrección para problemas de audio mono de baja tasa de bits
- **Entorno de Desarrollo**: Añadido soporte para Delphi 10, 10.1 para flujos de trabajo de desarrollo moderno

## Versión 8.7 - Actualizaciones del Motor Principal

- **Integración VLC**: Motor VLC actualizado a libVLC 2.2.1.0 para capacidades de streaming mejoradas
- **Mejora de Decodificador**: Motor FFMPEG actualizado para mejor compatibilidad de formatos y rendimiento

## Versión 8.6 - Mejoras de Fiabilidad y Soporte de Formatos

- **Gestión de Recursos**: Corregida fuga de memoria crítica para estabilidad de aplicación mejorada
- **Manejo de Archivos**: Resueltos problemas con archivos de entrada y salida cerrados incorrectamente
- **Nuevo Soporte de Formato**: Añadidos filtros WebM personalizados basados en las especificaciones del proyecto WebM

## Versión 8.4 - Expansión de Arquitectura

- **Delphi Moderno**: Añadido soporte para Delphi XE8 para los entornos de desarrollo más recientes
- **Arquitectura de 64 bits**: Introducidas versiones Delphi y ActiveX x64 para rendimiento en sistemas modernos

## Versión 8.31 - Actualización del Entorno de Desarrollo

- **Compatibilidad de Framework**: Añadido soporte para Delphi XE7 para opciones de desarrollo expandidas

## Versión 8.3 - Mejoras de API y Rendimiento

- **Mejora de Interfaz**: API ActiveX actualizada para experiencia de desarrollador mejorada
- **Optimización de Decodificador**: Decodificador FFMPEG mejorado para mejor rendimiento y soporte de formatos
- **Estabilidad**: Implementadas varias correcciones de errores críticos y mejoras de rendimiento

## Versión 8.0 - Capacidades de Streaming

- **Streaming de Red**: Introducido motor VLC para capacidades de captura de video IP
- **Fiabilidad**: Corregidos varios errores para estabilidad mejorada en todos los componentes

## Versión 7.15 - Opciones de Salida Avanzadas y Seguridad

- **Captura de Red**: Motor de captura IP mejorado para mejor estabilidad de conexión y rendimiento
- **Soporte de Formato Moderno**: Añadida salida MP4 con H264/AAC para compatibilidad de estándar de la industria
- **Característica de Seguridad**: Implementado cifrado de video para flujos de trabajo de contenido protegido
- **Integración de Sistema**: Añadida salida de Cámara Virtual para escenarios de integración de software
- **Estabilidad**: Múltiples pequeñas correcciones de errores para fiabilidad mejorada

## Versión 7.0 - Mejoras del Motor de Captura

- **Rendimiento de Red**: Motor de captura IP mejorado con rendimiento y fiabilidad mejorados
- **Captura de Escritorio**: Motor de captura de pantalla actualizado para mejor rendimiento y calidad
- **Opciones de Salida**: Salida FFMPEG mejorada para soporte de formato expandido
- **Efectos Visuales**: Añadido efecto de video Pan/zoom para manipulación avanzada de video
- **Fiabilidad**: Implementadas múltiples pequeñas correcciones de errores para estabilidad mejorada

## Versión 6.0 - Multi-Fuente y Compatibilidad con Windows 8

- **Composición Avanzada**: Picture-In-Picture mejorado con soporte para cualquier fuente de video incluyendo captura de pantalla y cámaras IP
- **Protocolo de Streaming**: Soporte de fuentes RTSP mejorado para mejor integración de video de red
- **Modo de Captura Especial**: Añadido soporte de captura de pantalla de ventanas en capas para grabación de UI compleja
- **Soporte de Hardware**: Implementado soporte de cámaras iCube para aplicaciones de imagen especializadas
- **Compatibilidad de SO**: Añadido soporte para Windows 8 Developer Preview para compatibilidad hacia adelante
- **Procesamiento Visual**: Efectos de video mejorados con nuevas opciones y rendimiento mejorado
- **Gestión de Audio**: Introducido soporte de múltiples streams de audio para salidas AVI y WMV

## Versión 5.5 - Mejoras de Estabilidad y Características

- **Procesamiento Visual**: Efectos de video mejorados con calidad y rendimiento mejorados
- **Video de Red**: Soporte de cámaras IP mejorado para mejor conectividad y compatibilidad
- **Fiabilidad**: Corregidos varios errores para estabilidad general mejorada

## Versión 5.4 - Soporte para Delphi Moderno

- **Entorno de Desarrollo**: Añadido soporte para Delphi XE2 para desarrollo de aplicaciones modernas
- **Estabilidad**: Implementadas varias correcciones de errores para fiabilidad mejorada

## Versión 5.3 - Mejoras de Procesamiento de Video

- **Efectos Visuales**: Efectos de video mejorados con opciones adicionales y mejor rendimiento
- **Video de Red**: Soporte de cámaras IP mejorado para compatibilidad de dispositivos más amplia
- **Fiabilidad**: Corregidos múltiples errores para operación más estable

## Versión 5.2 - Mejoras de Procesamiento de Fotogramas

- **Efectos Visuales**: Efectos de video mejorados y funcionalidad de captura de fotogramas de video
- **Estabilidad**: Corregidos varios errores para fiabilidad mejorada

## Versión 5.1 - Mejoras de Video de Red y Efectos

- **Integración de Cámara IP**: Soporte de cámara IP mejorado para conectividad mejorada
- **Procesamiento Visual**: Calidad y rendimiento de efectos de video mejorados
- **Fiabilidad**: Corregidos varios problemas para mejor estabilidad

## Versión 5.0 - Expansión Mayor de Soporte de Formatos

- **Video de Red**: Añadido soporte de cámara IP RTSP/HTTP (MJPEG/MPEG-4/H264 con o sin audio)
- **Formato Moderno**: Implementada salida WebM para compatibilidad de estándares web abiertos
- **Flexibilidad de Formato**: Añadida salida MPEG-1/2/4 y FLV usando integración FFMPEG

## Versión 4.22 - Mejoras de Captura de Pantalla

- **Grabación de Escritorio**: Corregidos errores en filtro de captura de pantalla para calidad de grabación mejorada

## Versión 4.21 - Mejoras de Captura de Pantalla

- **Grabación de Escritorio**: Implementadas múltiples correcciones de errores y mejoras en filtro de captura de pantalla

## Versión 4.2 - Mejora de Procesamiento de Audio

- **Efectos de Sonido**: Filtro de efectos de audio mejorado con calidad y rendimiento mejorados

## Versión 4.1 - Integración de Delphi Moderno

- **Entorno de Desarrollo**: Añadido soporte para Delphi 2010 para la edición Delphi
- **Estabilidad**: Corregidos varios errores para fiabilidad mejorada
