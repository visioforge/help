---
title: Axis RTSP — axis-media/media.amp y puerto 554 en C# .NET
description: URLs RTSP de cámaras Axis (/axis-media/media.amp), puerto 554, perfiles de flujo, rutas de instantánea VAPIX y acceso root, con código C# .NET.
tags:
  - Video Capture SDK
  - Media Blocks SDK
  - .NET
  - Windows
  - macOS
  - Linux
  - Android
  - iOS
  - Capture
  - Streaming
  - Encoding
  - IP Camera
  - RTSP
  - ONVIF
  - H.264
  - H.265
  - MJPEG
  - C#

---

# Cómo conectar una cámara IP Axis en C# .NET

[Video Capture SDK .NET](https://www.visioforge.com/video-capture-sdk-net){ .md-button .md-button--primary target="_blank" } [Media Blocks SDK .NET](https://www.visioforge.com/media-blocks-sdk-net){ .md-button .md-button--primary target="_blank" }

!!! example "Grabe su cámara Axis en MP4 con C#: código listo"
    Péguelo en una aplicación de consola .NET 8+, ponga la IP y la contraseña de su cámara y ejecútelo. La vista previa en vivo, las cámaras H.265, la detección de movimiento y las cuadrículas multicámara usan el mismo pipeline.

    ```csharp
    // NuGet: VisioForge.DotNet.MediaBlocks + VisioForge.CrossPlatform.Core.Windows.x64 + VisioForge.CrossPlatform.Libav.Windows.x64
    using VisioForge.Core.MediaBlocks;
    using VisioForge.Core.MediaBlocks.Sinks;
    using VisioForge.Core.MediaBlocks.Sources;
    using VisioForge.Core.Types.X.Sources;

    await using var pipeline = new MediaBlocksPipeline();
    pipeline.OnError += (s, e) => Console.WriteLine(e.Message);
    var settings = await RTSPSourceSettings.CreateAsync(
        new Uri("rtsp://192.168.1.50:554/axis-media/media.amp"), "root", "YourPassword", audioEnabled: true);
    var camera = new RTSPSourceBlock(settings);
    var mp4 = new MP4OutputBlock("axis.mp4");
    pipeline.Connect(camera.VideoOutput, mp4.CreateNewInput(MediaBlockPadMediaType.Video));
    if (camera.AudioOutput != null)
        pipeline.Connect(camera.AudioOutput, mp4.CreateNewInput(MediaBlockPadMediaType.Audio));
    if (!await pipeline.StartAsync())
        return;
    Console.ReadLine();   // graba hasta que se pulse Enter
    await pipeline.StopAsync();
    ```

    El usuario predeterminado de Axis es `root`, no `admin`. En los modelos Artpec-7 y posteriores, añada `?videocodec=h265` a la URL para H.265.

    [Descargue la prueba gratuita](https://www.visioforge.com/media-blocks-sdk-net?from=camera-axis#download){ .md-button .md-button--primary target="_blank" rel="noopener" onclick="if(window.gtag)gtag('event','try_it_click',{event_category:'engagement',event_label:'camera-axis:trial'});" } [Media Blocks SDK .NET](https://www.visioforge.com/media-blocks-sdk-net?from=camera-axis){ .md-button target="_blank" rel="noopener" onclick="if(window.gtag)gtag('event','try_it_click',{event_category:'engagement',event_label:'camera-axis:product'});" } [Demo completa en GitHub](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Blocks%20SDK/Console/RTSP%20Capture%20Original){ .md-button target="_blank" rel="noopener" onclick="if(window.gtag)gtag('event','try_it_click',{event_category:'engagement',event_label:'camera-axis:demo'});" }

## Descripción de la marca

**Axis Communications** es un fabricante sueco ampliamente reconocido como el pionero de las cámaras de red, habiendo creado la primera cámara IP del mundo en 1996. Con sede en Lund, Suecia y ahora subsidiaria de Canon, Axis produce cámaras IP premium, codificadores y productos de audio en red principalmente para el mercado de vigilancia profesional y empresarial.

**Datos clave:**

- **Líneas de producto:** Serie M (compacta/mini), serie P (fija), serie Q (profesional), serie F (modular), serie V (antivandalismo), cámaras PTZ
- **Soporte de protocolos:** ONVIF Profile S/G/T, RTSP, VAPIX (API HTTP propietaria de Axis), HTTP/MJPEG
- **Puerto RTSP predeterminado:** 554
- **Credenciales predeterminadas:** root / (establecido durante la configuración inicial; firmware antiguo: root / pass)
- **Soporte ONVIF:** Completo -- Axis fue miembro fundador de ONVIF
- **Códecs de video:** H.264, H.265 (modelos más recientes), MJPEG
- **Características únicas:** API HTTP VAPIX para control integral de la cámara, ACAP (Axis Camera Application Platform)

## Patrones de URL RTSP

Las cámaras Axis usan la ruta RTSP `axis-media/media.amp` con parámetros opcionales para control de resolución y códec.

### Formato de URL

```
rtsp://[USUARIO]:[CONTRASEÑA]@[IP]:[PUERTO]/axis-media/media.amp
```

### URLs RTSP principales

| Serie de Modelo | URL RTSP | Códec | Audio |
|-------------|----------|-------|-------|
| Todos los modelos modernos | `rtsp://IP:554/axis-media/media.amp` | H.264 (predeterminado) | Posible |
| Todos los modelos modernos | `rtsp://IP:554/axis-media/media.amp?videocodec=h264` | H.264 (explícito) | Posible |
| Todos los modelos modernos | `rtsp://IP:554/axis-media/media.amp?videocodec=h265` | H.265 | Posible |
| Perfil ONVIF | `rtsp://IP:554/onvif-media/media.amp` | H.264 | Sí |
| Modelos legacy | `rtsp://IP:554/mpeg4/media.amp` | MPEG-4 | Posible |

### Selección de perfil de flujo

Las cámaras Axis soportan perfiles de flujo nombrados que se pueden seleccionar mediante parámetro de URL:

| Patrón de URL | Notas |
|-------------|-------|
| `rtsp://IP:554/axis-media/media.amp?streamprofile=Quality` | Perfil de alta calidad |
| `rtsp://IP:554/axis-media/media.amp?streamprofile=Balanced` | Perfil equilibrado |
| `rtsp://IP:554/axis-media/media.amp?streamprofile=Bandwidth` | Perfil de bajo ancho de banda |
| `rtsp://IP:554/axis-media/media.amp?resolution=1920x1080` | Resolución explícita |
| `rtsp://IP:554/axis-media/media.amp?resolution=640x480` | Resolución más baja |
| `rtsp://IP:554/axis-media/media.amp?fps=15` | Límite de tasa de fotogramas |

### Modelos multicanal (codificadores, multisensor)

Para dispositivos multicanal como codificadores de video (M7001, P7214) y cámaras multisensor:

| Dispositivo | URL RTSP | Canal |
|--------|----------|---------|
| Canal 1 | `rtsp://IP:554/axis-media/media.amp?camera=1` | 1 |
| Canal 2 | `rtsp://IP:554/axis-media/media.amp?camera=2` | 2 |
| Canal 3 | `rtsp://IP:554/axis-media/media.amp?camera=3` | 3 |
| Canal 4 | `rtsp://IP:554/axis-media/media.amp?camera=4` | 4 |

### Formatos de URL legacy

Las cámaras Axis más antiguas (serie 200, primeras series 1000) pueden requerir estos formatos:

| Patrón de URL | Modelos | Notas |
|-------------|--------|-------|
| `rtsp://IP:554/mpeg4/media.amp` | 200, 205, 206, 207 | Flujo MPEG-4 |
| `http://IP/axis-cgi/mjpg/video.cgi` | Todos los modelos | MJPEG sobre HTTP |
| `http://IP/mjpg/video.mjpg` | Serie 200 | Flujo MJPEG directo |
| `http://IP/axis-cgi/mjpg/video.cgi?camera=1` | Multicanal | Canal específico |
| `http://IP/axis-cgi/mjpg/video.cgi?resolution=640x480` | Todos los modelos | Resolución específica |

## Conexión con VisioForge SDK

Use la URL RTSP de su cámara Axis con cualquiera de los tres enfoques del SDK mostrados en la [Guía de Inicio Rápido](index.md#codigo-de-inicio-rapido):

```csharp
// Axis camera, H.264 main stream
var uri = new Uri("rtsp://192.168.1.50:554/axis-media/media.amp");
var username = "root";
var password = "YourPassword";
```

Para acceder al subflujo, agregue el parámetro `?resolution=640x480`.

Para previsualizar y grabar cámaras Axis en MP4 desde una aplicación C#, [Video Capture SDK .NET](https://www.visioforge.com/es/video-capture-sdk-net) usa la URL RTSP anterior y se encarga de la decodificación y la grabación en un solo pipeline, sin una biblioteca cliente RTSP aparte.

### Descubrimiento ONVIF

Axis fue miembro fundador de ONVIF y tiene cumplimiento ONVIF líder en la industria. Consulte la [guía de integración ONVIF](../mediablocks/Sources/index.md) para ejemplos de código de descubrimiento.

## URLs de captura y MJPEG (API VAPIX)

Las cámaras Axis proporcionan la API HTTP VAPIX, que es más rica en funciones que la mayoría de las otras marcas:

| Tipo | Patrón de URL | Notas |
|------|-------------|-------|
| Captura JPEG | `http://IP/axis-cgi/jpg/image.cgi` | Fotograma actual |
| Captura (dimensionada) | `http://IP/axis-cgi/jpg/image.cgi?resolution=1920x1080` | Resolución específica |
| Captura (con superposición) | `http://IP/axis-cgi/jpg/image.cgi?date=1&clock=1` | Superposición de fecha/hora |
| Captura (selección de cámara) | `http://IP/axis-cgi/jpg/image.cgi?camera=1` | Dispositivo multicanal |
| Captura simple | `http://IP/jpg/image.jpg` | Captura JPEG básica |
| Captura dimensionada | `http://IP/jpg/image.jpg?size=3` | Tamaño predefinido (1-5) |
| Flujo MJPEG | `http://IP/axis-cgi/mjpg/video.cgi` | MJPEG continuo |
| MJPEG (resolución) | `http://IP/axis-cgi/mjpg/video.cgi?resolution=640x480` | MJPEG dimensionado |
| MJPEG (directo) | `http://IP/mjpg/video.mjpg` | MJPEG directo (legacy) |

## Solución de problemas

### Audio "Posible" vs "Sí"

Axis marca el soporte de audio como "Posible" en muchos flujos RTSP porque la disponibilidad de audio depende de si el modelo de cámara tiene micrófono integrado o entrada de audio externa. La URL RTSP es la misma tenga o no audio -- el SDK detectará y usará automáticamente el audio si está disponible.

### Errores "401 Unauthorized"

- Las cámaras Axis usan autenticación digest por defecto para RTSP
- Asegúrese de usar las credenciales correctas (el nombre de usuario predeterminado es `root`, no `admin`)
- En firmware más reciente, la contraseña debe cumplir requisitos de complejidad (mínimo 8 caracteres)

### Flujo MPEG-4 no disponible en modelos más recientes

Las cámaras Axis modernas (firmware 5.x+) han eliminado el soporte MPEG-4. Use `/axis-media/media.amp` (H.264) en lugar de `/mpeg4/media.amp`.

### La resolución no coincide con la salida esperada

Las cámaras Axis negocian la resolución dinámicamente. Para forzar una resolución específica, agregue el parámetro `resolution`:
`rtsp://IP:554/axis-media/media.amp?resolution=1920x1080`

### Conexiones de codificador multicanal

Al conectarse a un codificador Axis (M7001, P7214, etc.), debe especificar el parámetro de cámara/canal. Sin él, obtiene el canal 1 por defecto.

## Preguntas frecuentes

**¿Cuál es la URL RTSP predeterminada para cámaras Axis?**

La URL estándar es `rtsp://root:password@IP_CAMARA:554/axis-media/media.amp`. Esto funciona para prácticamente todas las cámaras Axis modernas (series M, P, Q, F, V). El nombre de usuario predeterminado es `root` (no `admin` como en la mayoría de las otras marcas).

**¿Cómo cambio entre H.264 y H.265 en cámaras Axis?**

Agregue el parámetro `videocodec` a la URL RTSP: `rtsp://IP:554/axis-media/media.amp?videocodec=h265` para H.265, o `videocodec=h264` para H.264. Tenga en cuenta que H.265 solo está disponible en modelos Axis más recientes con chipsets Artpec-7 o posteriores.

**¿Puedo controlar la calidad del flujo mediante la URL RTSP?**

Sí. Axis soporta varios parámetros de URL: `resolution` (ej., `1920x1080`), `fps` (tasa de fotogramas), `compression` (0-100) y `streamprofile` (perfiles nombrados configurados en la cámara). Ejemplo: `rtsp://IP:554/axis-media/media.amp?resolution=1280x720&fps=15`.

**¿Por qué Axis usa "root" como nombre de usuario predeterminado en lugar de "admin"?**

Las cámaras Axis ejecutan Linux embebido y, siguiendo las convenciones de Unix, el usuario administrativo se llama `root`. Esto es diferente de la mayoría de las otras marcas de cámaras que usan `admin`.

## Recursos relacionados

- [Todas las Marcas de Cámaras — Directorio de URLs RTSP](index.md)
- [Guía de Conexión Bosch](bosch.md) — Par de vigilancia empresarial
- [Guía de Conexión Hanwha Vision](hanwha.md) — Par de vigilancia empresarial
- [Tutorial de Vista Previa de Cámara IP](../videocapture/video-tutorials/ip-camera-preview.md)
- [Instalación del SDK y Ejemplos](index.md#comenzar)
