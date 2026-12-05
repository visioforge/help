---
title: Conectar Cámara Aqara en C# .NET — URL RTSP por Modelo
description: "RTSP de Aqara en C# / .NET: G5 Pro, G350, G400, G410 y G100 usan RTSP LAN Preview con URL de la aplicación; G3, G2H Pro, E1 y G4 solo con HomeKit."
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
  - IP Camera
  - RTSP
  - ONVIF
  - H.264
  - C#
primary_api_classes:
  - RTSPSourceSettings

---

# Cómo conectar la cámara Aqara en C# .NET

[Video Capture SDK .NET](https://www.visioforge.com/video-capture-sdk-net){ .md-button .md-button--primary target="_blank" } [Media Blocks SDK .NET](https://www.visioforge.com/media-blocks-sdk-net){ .md-button .md-button--primary target="_blank" }

!!! example "Grabe su cámara Aqara en MP4 con C#: código listo"
    Péguelo en una aplicación de consola .NET 8+, ponga la URL, el usuario y la contraseña de Aqara Home → RTSP LAN Preview y ejecútelo. Solo los modelos con RTSP LAN Preview pueden usar esta ruta: G5 Pro, G350, G400, G410 y G100. G2H, G3, E1 y G4 no tienen RTSP.

    ```csharp
    // NuGet: VisioForge.DotNet.MediaBlocks + VisioForge.CrossPlatform.Core.Windows.x64 + VisioForge.CrossPlatform.Libav.Windows.x64
    using VisioForge.Core.MediaBlocks;
    using VisioForge.Core.MediaBlocks.Sinks;
    using VisioForge.Core.MediaBlocks.Sources;
    using VisioForge.Core.Types.X.Sources;

    await using var pipeline = new MediaBlocksPipeline();
    pipeline.OnError += (s, e) => Console.WriteLine(e.Message);
    var settings = await RTSPSourceSettings.CreateAsync(
        new Uri("rtsp://192.168.1.90:8554/ch1"), "YOUR_USERNAME", "YOUR_PASSWORD", audioEnabled: true);
    var camera = new RTSPSourceBlock(settings);
    var mp4 = new MP4OutputBlock("aqara.mp4");
    pipeline.Connect(camera.VideoOutput, mp4.CreateNewInput(MediaBlockPadMediaType.Video));
    if (camera.AudioOutput != null)
        pipeline.Connect(camera.AudioOutput, mp4.CreateNewInput(MediaBlockPadMediaType.Audio));
    if (!await pipeline.StartAsync())
        return;
    Console.ReadLine();   // graba hasta que se pulse Enter
    await pipeline.StopAsync();
    ```

    Copie la URL exacta de la aplicación: la ruta del flujo (`/ch1` en G100 y G410) varía según el modelo y el firmware.

    [Descargue la prueba gratuita](https://www.visioforge.com/media-blocks-sdk-net?from=camera-aqara#download){ .md-button .md-button--primary target="_blank" rel="noopener" onclick="if(window.gtag)gtag('event','try_it_click',{event_category:'engagement',event_label:'camera-aqara:trial'});" } [Media Blocks SDK .NET](https://www.visioforge.com/media-blocks-sdk-net?from=camera-aqara){ .md-button target="_blank" rel="noopener" onclick="if(window.gtag)gtag('event','try_it_click',{event_category:'engagement',event_label:'camera-aqara:product'});" } [Demo completa en GitHub](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Blocks%20SDK/Console/RTSP%20Capture%20Original){ .md-button target="_blank" rel="noopener" onclick="if(window.gtag)gtag('event','try_it_click',{event_category:'engagement',event_label:'camera-aqara:demo'});" }

## Descripción de la marca

**Aqara** es una marca china de hogar inteligente (de Lumi United Technology) que produce dispositivos de hogar inteligente basados en Zigbee/Thread y cámaras. Las cámaras Aqara son únicas en el mercado porque varios modelos funcionan como hubs de hogar inteligente (gateway Zigbee) además de funcionar como cámaras de seguridad. Aqara se integra principalmente con Apple HomeKit; la nueva línea de cámaras también ofrece streaming RTSP local.

**Datos clave:**

- **Líneas de producto:** Camera Hub G5 Pro, Camera Hub G350, Doorbell Camera G400 (Wired), Doorbell Camera Hub G410 y Camera G100 (RTSP); Camera Hub G2H/G2H Pro, Camera Hub G3, Camera E1 y Video Doorbell G4 (solo HomeKit)
- **Soporte de protocolos:** RTSP (RTSP LAN Preview), Apple HomeKit Secure Video, Zigbee/Thread (modelos hub)
- **Puerto RTSP:** 8554 (la aplicación muestra la URL exacta)
- **Credenciales predeterminadas:** Ninguna — Aqara Home muestra el usuario y la contraseña junto con la URL del flujo en RTSP LAN Preview
- **Soporte ONVIF:** Camera Hub G5 Pro y Doorbell Camera G400 (Wired); los demás modelos no lo documentan
- **Códecs de vídeo:** H.264
- **Característica única:** Las cámaras funcionan como hubs Zigbee de hogar inteligente

!!! info "RTSP se llama RTSP LAN Preview en Aqara Home"
    RTSP solo está disponible en las cámaras nuevas y debe habilitarse en la aplicación **Aqara Home** en **RTSP LAN Preview**. La aplicación muestra la URL completa del flujo, el usuario y la contraseña; el flujo funciona solo dentro de la red local. El acceso RTSP funciona independientemente de HomeKit Secure Video.

## Habilitación de RTSP en cámaras Aqara

1. Abra la aplicación **Aqara Home** en su teléfono
2. Seleccione su cámara
3. Vaya a **Camera Settings** (icono de engranaje)
4. Abra **More Settings**
5. Abra **RTSP LAN Preview** y habilítelo
6. Anote la URL del flujo, el usuario y la contraseña que muestra la aplicación
7. Utilice estos valores en su aplicación

## Patrones de URL RTSP

### Formato de URL estándar

Aqara no publica un patrón fijo de URL RTSP. Con RTSP LAN Preview habilitado, Aqara Home muestra la URL completa de cada flujo junto con el usuario y la contraseña. La forma observada es:

```
rtsp://USERNAME:PASSWORD@IP:8554/chN
```

En el G100 y el G410, `/ch1` es el flujo principal, `/ch2` es 720p y `/ch3` es 360p; el G400 usa las mismas rutas `/chN`. En el G5 Pro se han visto `/1520p` y `/ch4`, así que copie la URL de la aplicación en lugar de construirla.

### Modelos de cámara

| Modelo | Tipo | RTSP | Resolución | Notas |
|--------|------|------|------------|-------|
| Camera Hub G5 Pro | Hub + cámara | Sí | 2688x1520 | RTSP LAN Preview, Wi-Fi, PoE, ONVIF |
| Camera Hub G350 | Hub + cámara | Sí | 3840x2160 (4K) | RTSP LAN Preview |
| Doorbell Camera G400 (Wired) | Timbre | Sí | 1536x2048 (2K) | RTSP LAN Preview, ONVIF |
| Doorbell Camera Hub G410 | Hub + timbre | Sí | 2K (4:3) | RTSP LAN Preview, solo con alimentación por cable |
| Camera G100 | Solo cámara | Sí | 2304x1296 (2K) | RTSP LAN Preview, `/ch1`–`/ch3` |
| Camera Hub G2H / G2H Pro | Hub + cámara | No | 1920x1080 | Solo HomeKit |
| Camera Hub G3 | Hub + cámara | No | 2304x1296 (2K) | Solo HomeKit |
| Camera E1 | Solo cámara | No | 2304x1296 (2K) | Solo HomeKit |
| Video Doorbell G4 | Timbre | No | 1920x1080 | Solo HomeKit |

### Rutas de flujo

| Patrón de URL | Descripción |
|---------------|-------------|
| `rtsp://USER:PASSWORD@IP:8554/ch1` | Flujo principal (G100, G410) |
| `rtsp://USER:PASSWORD@IP:8554/ch2` | Flujo 720p (G100, G410) |
| `rtsp://USER:PASSWORD@IP:8554/ch3` | Flujo 360p (G100, G410) |
| URL de Aqara Home | G5 Pro, G350 y G400: copie la ruta que muestra la aplicación |

## Conexión con el SDK de VisioForge

Utilice la URL RTSP de su cámara Aqara con cualquiera de los tres enfoques del SDK mostrados en la [Guía de Inicio Rápido](index.md#codigo-de-inicio-rapido):

```csharp
// Aqara G100, flujo principal (URL, usuario y contraseña de Aqara Home → RTSP LAN Preview)
var uri = new Uri("rtsp://192.168.1.90:8554/ch1");
var username = "YOUR_USERNAME";
var password = "YOUR_PASSWORD";
```

!!! tip "Las credenciales vienen de Aqara Home"
    Aqara no utiliza credenciales RTSP predeterminadas ni autenticación por token. El usuario y la contraseña se generan para cada cámara y se muestran junto a la URL en **RTSP LAN Preview**. Páselos a `RTSPSourceSettings.CreateAsync()` como de costumbre.

## Solución de problemas

### La URL RTSP no funciona

1. Verifique que **RTSP LAN Preview** esté habilitado en la aplicación Aqara Home
2. Copie la URL, el usuario y la contraseña exactamente como los muestra la aplicación: la ruta varía según el modelo
3. Asegúrese de que la cámara y su aplicación estén en la misma red local; RTSP LAN Preview no funciona por internet
4. En el timbre G410, RTSP funciona solo mientras el timbre está conectado a la alimentación por cable
5. Compruebe que su modelo soporte RTSP (consulte la tabla anterior)

### El modelo no tiene RTSP

Los Camera Hub G2H y G2H Pro, el Camera Hub G3, la Camera E1 y el Video Doorbell G4 transmiten solo a través de Apple HomeKit. No exponen una URL RTSP y no hay ninguna opción para habilitarla.

### La URL o las credenciales cambian

La URL del flujo y las credenciales se generan para cada cámara. La aplicación indica que solo un restablecimiento de fábrica genera unas nuevas; deshabilitar y volver a habilitar RTSP LAN Preview mantiene los valores actuales. Si el flujo deja de funcionar, abra RTSP LAN Preview y copie los valores que muestra.

### Descubrimiento ONVIF

El Camera Hub G5 Pro y el Doorbell Camera G400 (Wired) soportan ONVIF y funcionan con NVR y aplicaciones compatibles con ONVIF. Los demás modelos (G350, G410, G100) no lo documentan; utilice la URL de RTSP LAN Preview con ellos.

### Vídeo H.264

Las cámaras Aqara transmiten H.264 por RTSP, que el SDK decodifica en todas las plataformas compatibles sin paquetes de códecs adicionales.

## Preguntas frecuentes

**¿Cuál es la URL RTSP predeterminada para las cámaras Aqara?**

No hay una URL predeterminada fija. En los modelos con RTSP LAN Preview, Aqara Home muestra la URL completa (normalmente `rtsp://USER:PASSWORD@IP:8554/ch1`) junto con el usuario y la contraseña.

**¿La Aqara G3 soporta RTSP?**

No. El Camera Hub G3, al igual que el G2H, el G2H Pro y el E1, transmite solo por HomeKit. RTSP aparece en la nueva línea: G5 Pro, G350, G400, G410 y G100.

**¿El timbre Aqara G4 soporta RTSP?**

No. El Video Doorbell G4 no tiene RTSP; el Doorbell G410 añade RTSP LAN Preview, y solo con alimentación por cable.

**¿Puedo usar una cámara Aqara con HomeKit y RTSP simultáneamente?**

Sí, en los modelos con RTSP LAN Preview. HomeKit Secure Video y RTSP pueden funcionar al mismo tiempo. Sin embargo, ejecutar ambos flujos puede reducir ligeramente el rendimiento de la cámara.

**¿Las cámaras Aqara funcionan como hubs Zigbee mientras transmiten RTSP?**

Sí en los hubs con cámara: el G5 Pro, el G350 y el G410 son hubs Zigbee/Thread y cámaras RTSP al mismo tiempo. El G100 y el G400 no incluyen hub Zigbee.

**¿Las cámaras Aqara soportan ONVIF?**

El Camera Hub G5 Pro y el Doorbell Camera G400 (Wired) soportan ONVIF y funcionan con NVR y aplicaciones compatibles con ONVIF. Los demás modelos RTSP no documentan ONVIF; para ellos, utilice la URL de RTSP LAN Preview.

## Recursos relacionados

- [Todas las Marcas de Cámaras — Directorio de URLs RTSP](index.md)
- [Guía de Conexión EZVIZ](ezviz.md) — Otra marca de cámaras de hogar inteligente
- [Guía de Conexión TP-Link](tp-link.md) — Cámaras de consumo con RTSP
- [Tutorial de Vista Previa de Cámara IP](../videocapture/video-tutorials/ip-camera-preview.md)
- [Instalación del SDK y Ejemplos](index.md#comenzar)
