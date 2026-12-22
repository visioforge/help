---
title: Servidor de cámara ONVIF en C# .NET — Media Blocks SDK
description: Convierta una webcam, un archivo o cualquier fuente en una cámara ONVIF Profile S que los NVR y VMS descubren y graban, con ONVIFServerBlock.
sidebar_label: Servidor ONVIF
tags:
  - Media Blocks SDK
  - .NET
  - Windows
  - macOS
  - Linux
  - Streaming
  - ONVIF
primary_api_classes:
  - ONVIFServerBlock
  - ONVIFServerSettings
  - RTSPServerSettings

---

# Bloque de servidor ONVIF - VisioForge Media Blocks SDK .NET

[Media Blocks SDK .NET](https://www.visioforge.com/media-blocks-sdk-net){ .md-button .md-button--primary target="_blank" }

`ONVIFServerBlock` hace que su aplicación se presente como una cámara IP. Conecte a él cualquier fuente de video (una webcam, un archivo, una captura de pantalla, un flujo procesado) y el software NVR o VMS la encuentra en la red, la agrega como cámara ONVIF y la graba.

El bloque ejecuta un [servidor RTSP](../RTSPServer/index.md) para el video y el audio y, junto a él, los servicios ONVIF que un grabador usa para encontrar y configurar una cámara:

- **WS-Discovery** en el puerto UDP 3702, para que la cámara aparezca cuando el grabador explora la red.
- **Servicios Device, Media y Event** sobre HTTP (puerto 8000 por defecto), tal como los define ONVIF Profile S.
- **Dos perfiles de medios**: el flujo principal en H.264 con audio AAC y un subflujo en MJPEG con audio G.711, que los grabadores usan para vistas previas y cuadrículas de varias cámaras.

Funciona en Windows, macOS y Linux.

## Requisitos

- **Las credenciales son obligatorias.** Los clientes ONVIF siempre inician sesión, por lo que el bloque no arranca sin `RTSP.Username` y `RTSP.Password`. El mismo usuario y contraseña protegen los servicios ONVIF (WS-UsernameToken o HTTP Digest) y los flujos RTSP (Digest).
- **El codificador de video debe ser H.264** y el de audio, si lo hay, AAC. Profile S no incluye H.265 ni Opus, así que el bloque rechaza otros codificadores con un mensaje que indica el problema.
- El subflujo MJPEG necesita los elementos de GStreamer `jpegenc`, `rtpjpegpay`, `mulawenc` y `rtppcmupay`. Vienen en el redist del SDK; establezca `MJPEGEnabled = false` para prescindir del subflujo.

## Uso básico

```csharp
using System;
using System.Threading.Tasks;
using VisioForge.Core;
using VisioForge.Core.MediaBlocks;
using VisioForge.Core.MediaBlocks.Sinks;
using VisioForge.Core.MediaBlocks.Sources;
using VisioForge.Core.MediaBlocks.VideoEncoders;
using VisioForge.Core.Types;
using VisioForge.Core.Types.X.Output;
using VisioForge.Core.Types.X.Sources;

class Program
{
    static async Task Main()
    {
        await VisioForgeX.InitSDKAsync();

        var pipeline = new MediaBlocksPipeline();

        // Sirve cualquier fuente de video; un patrón de prueba mantiene el ejemplo corto.
        var source = new VirtualVideoSourceBlock(new VirtualVideoSourceSettings
        {
            Width = 1280,
            Height = 720,
            FrameRate = new VideoFrameRate(25, 1),
        });

        // Video H.264 en el puerto RTSP 8554; los servicios ONVIF escuchan en el puerto 8000.
        var rtsp = new RTSPServerSettings(H264EncoderBlock.GetDefaultSettings(), null)
        {
            Port = 8554,
            Username = "admin",
            Password = "change-me",
        };

        var onvif = new ONVIFServerBlock(new ONVIFServerSettings(rtsp)
        {
            Name = "Lobby Camera",
            Location = "Building A",
        });

        pipeline.Connect(source.Output, onvif.VideoInput);

        await pipeline.StartAsync();
        Console.WriteLine($"ONVIF device service: {onvif.Settings.DeviceServiceURL}");
        Console.ReadKey();

        await pipeline.StopAsync();
        await pipeline.DisposeAsync();
        VisioForgeX.DestroySDK();
    }
}
```

Para agregar audio, pase a `RTSPServerSettings` un codificador AAC (`AACEncoderBlock.GetDefaultSettings()`) y conecte la fuente de audio a `onvif.AudioInput`.

## Configuración

`ONVIFServerSettings` envuelve los `RTSPServerSettings` del flujo y añade la parte ONVIF:

| Propiedad | Valor por defecto | Significado |
|---|---|---|
| `RTSP` | (constructor) | La configuración del servidor RTSP: codificadores, puerto RTSP, punto de montaje, usuario y contraseña. |
| `Port` | `8000` | Puerto HTTP de los servicios ONVIF. |
| `ListenAddress` | `"0.0.0.0"` | Dirección local en la que escuchan los servicios ONVIF; `0.0.0.0` significa todas las interfaces. |
| `DeviceId` | derivado del nombre del equipo y del puerto | La dirección `urn:uuid:` del dispositivo en WS-Discovery. No cambia entre reinicios, así que el grabador sigue reconociendo la cámara. |
| `Manufacturer`, `Model`, `FirmwareVersion`, `SerialNumber`, `HardwareId` | `VisioForge`, `ONVIF Camera Server`, la versión del SDK, derivado de `DeviceId`, vacío | Lo que devuelve `GetDeviceInformation`. |
| `Name`, `Location` | el nombre del equipo, vacío | Se publican como los ámbitos `onvif://www.onvif.org/name/…` y `…/location/…`. Los grabadores muestran el nombre en su lista de dispositivos. |
| `DiscoveryEnabled` | `true` | Responder a las sondas WS-Discovery y anunciar la cámara con Hello y Bye. Con `false` solo se puede llegar a ella por dirección. |
| `MJPEGEnabled` | `true` | Servir el subflujo MJPEG + G.711 como segundo perfil. |
| `MJPEGWidth` | `640` | Ancho del subflujo; la altura sigue la relación de aspecto de la fuente. |
| `MJPEGMaxFrameRate` | `10` | Límite de fotogramas por segundo del subflujo. |
| `MJPEGQuality` | `75` | Calidad JPEG del subflujo, de 1 a 100. |
| `DeviceServiceURL` | solo lectura | `http://<RTSP.Address>:<Port>/onvif/device_service`. `RTSP.Address` es `127.0.0.1` por defecto; establézcala en la dirección de red del equipo para obtener la URL que se escribe en un grabador que no puede descubrir la cámara. |

## Lo que ve un grabador

| Token de perfil | Video | Audio | URI del flujo |
|---|---|---|---|
| `profile_main` | H.264 con la resolución y la frecuencia de la fuente | AAC con la frecuencia de muestreo de la fuente | `rtsp://<host>:<puerto RTSP><Point>` |
| `profile_sub` | MJPEG, `MJPEGWidth` de ancho, hasta `MJPEGMaxFrameRate` fps | G.711 μ-law, 8 kHz mono | `rtsp://<host>:<puerto RTSP><Point>/sub` |

La resolución, la frecuencia de fotogramas, el perfil H.264 y la longitud de GOP que informa el servicio Media se leen del pipeline en ejecución y de la configuración del codificador. Hasta que la fuente entrega sus primeros fotogramas, las peticiones a Media esperan hasta cinco segundos y luego fallan con un fallo SOAP, de modo que el grabador nunca recibe un formato inventado.

Ambos perfiles son fijos: un cliente puede leer cada configuración y establecerla en su valor actual, pero un cambio (otra resolución, otra tasa de bits) se rechaza con `ter:ConfigModify`. Cambie el flujo en su código mediante la configuración del codificador. Los clientes pueden crear y eliminar sus propios perfiles a partir de las configuraciones existentes.

## Operaciones ONVIF admitidas

- **Servicio Device**: capacidades, servicios, información del dispositivo, fecha y hora, ámbitos (agregar, quitar y establecer los configurables), modo de descubrimiento, nombre de host, DNS, interfaces de red, protocolos, puerta de enlace predeterminada y usuarios, todo de solo lectura. Las operaciones que cambiarían el equipo anfitrión (reinicio, restablecimiento de fábrica, red, usuarios, reloj) devuelven `ActionNotSupported`.
- **Servicio Media**: perfiles, URI de flujos, fuentes de video y audio, configuraciones de fuente y de codificador con sus opciones, configuraciones de metadatos (ninguna), punto de sincronización.
- **Servicio Event**: suscripciones pull-point y base con renovación y cancelación. El dispositivo no publica temas de eventos, así que `PullMessages` devuelve una lista vacía al cumplirse su tiempo de espera.

No se ofrecen PTZ, imagen, analítica, grabación ni multidifusión.

## Grabadores probados

- **Agent DVR 8.4** (Windows 11): encuentra la cámara por WS-Discovery, inicia sesión, muestra el video en vivo del flujo secundario y graba el flujo principal.
- **Milestone XProtect**: no probado. Milestone retiró XProtect Essential+, su edición gratuita, así que no hay ninguna edición que se pueda probar sin una licencia de pago.

## Red y cortafuegos

Abra estos puertos para el tráfico entrante en el equipo que ejecuta el bloque:

| Puerto | Protocolo | Uso |
|---|---|---|
| 3702 | UDP (multidifusión 239.255.255.250) | WS-Discovery |
| `Port` (8000) | TCP | Servicios ONVIF |
| `RTSP.Port` (8554) | TCP, y UDP para RTP si el grabador recibe por UDP | RTSP, también por túnel HTTP |

WS-Discovery es multidifusión y no atraviesa routers. Un grabador en otra subred puede agregar la cámara igualmente mediante `DeviceServiceURL`. Las direcciones que devuelve el bloque (URL de servicios, URI de flujos) usan la dirección local a la que se conectó el cliente, así que son correctas en un equipo con varios adaptadores de red.

## Demo

El ejemplo de consola **ONVIF Camera Server** de los ejemplos de Media Blocks SDK sirve una webcam (o un patrón de prueba) y, si se desea, un micrófono como cámara ONVIF.

## Véase también

- [Bloque de servidor RTSP](../RTSPServer/index.md)
- [Captura de cámaras IP ONVIF](../../videocapture/video-sources/ip-cameras/onvif.md)
- [Captura ONVIF con posprocesamiento](../Guides/onvif-capture-with-postprocessing.md)
