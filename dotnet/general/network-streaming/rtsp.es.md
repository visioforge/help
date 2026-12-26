---
title: Servidor RTSP en C# .NET — H.264/HEVC + codificación GPU
description: Servidor RTSP con codificación H.264/AAC, aceleración GPU (NVENC, QSV, AMF), autenticación y ajuste de latencia. Ejemplos C# con VisioForge SDK.
tags:
  - Video Capture SDK
  - Media Blocks SDK
  - Video Edit SDK
  - .NET
  - DirectShow
  - MediaBlocksPipeline
  - VideoCaptureCoreX
  - Windows
  - macOS
  - Linux
  - Android
  - iOS
  - GStreamer
  - Capture
  - Streaming
  - Encoding
  - Editing
  - IP Camera
  - RTSP
  - ONVIF
  - UDP
  - WebRTC
  - MP4
  - H.264
  - H.265
  - AAC
  - C#
primary_api_classes:
  - VideoCaptureCoreX
  - RTSPServerOutput
  - RTSPServerSettings
  - RTSPServerBlock

---

# Dominar la transmisión RTSP con SDKs de VisioForge

[Video Capture SDK .NET](https://www.visioforge.com/video-capture-sdk-net){ .md-button .md-button--primary target="_blank" } [Video Edit SDK .NET](https://www.visioforge.com/video-edit-sdk-net){ .md-button .md-button--primary target="_blank" } [Media Blocks SDK .NET](https://www.visioforge.com/media-blocks-sdk-net){ .md-button .md-button--primary target="_blank" }

!!! info "Soporte multiplataforma"
    El motor `VideoCaptureCoreX` y el Media Blocks SDK funcionan en **Windows, macOS, Linux, Android e iOS** vía GStreamer. Consulte la [matriz de soporte de plataformas](../../platform-matrix.md) para códecs y detalles de aceleración por hardware, y la [guía de despliegue en Linux](../../deployment-x/Ubuntu.md) para configuración en Ubuntu / NVIDIA Jetson / Raspberry Pi.

!!! tip "Agentes de IA: usen el servidor MCP de VisioForge"

    ¿Lo construye con **Claude Code**, **Cursor** u otro agente de IA?
    Conéctese al servidor MCP público de VisioForge
    ([documentación](../mcp-server-usage.md))
    en `https://mcp.visioforge.com/mcp` para consultas estructuradas de la API,
    ejemplos de código ejecutables y guías de despliegue — más preciso que
    buscar en `llms.txt`. Sin autenticación requerida.

    Claude Code: `claude mcp add --transport http visioforge-sdk https://mcp.visioforge.com/mcp`

## Introducción a RTSP

El Protocolo de Transmisión en Tiempo Real (RTSP) es un protocolo de control de red diseñado para su uso en sistemas de entretenimiento y comunicaciones para controlar servidores de medios de transmisión. Actúa como un "control remoto de red", permitiendo a los usuarios reproducir, pausar y detener flujos de medios. Los SDKs de VisioForge aprovechan el poder de RTSP para proporcionar capacidades robustas de transmisión de video y audio.

Nuestros SDKs integran RTSP con códecs estándar de la industria como **H.264 (AVC)** para video y **Advanced Audio Coding (AAC)** para audio. H.264 ofrece una excelente calidad de video a tasas de bits relativamente bajas, lo que lo hace ideal para transmitir a través de diversas condiciones de red. AAC proporciona una compresión de audio eficiente y de alta fidelidad. Esta poderosa combinación asegura una transmisión audiovisual confiable y de alta definición adecuada para aplicaciones exigentes como:

*   **Seguridad y Vigilancia:** Entrega de transmisiones de video claras y en tiempo real desde cámaras IP.
*   **Transmisión en Vivo:** Transmisión de eventos, seminarios web o actuaciones a una amplia audiencia.
*   **Videoconferencia:** Habilitación de comunicación fluida y de alta calidad.
*   **Monitoreo Remoto:** Observación remota de procesos industriales o entornos.

Esta guía profundiza en los detalles de la implementación de la transmisión RTSP utilizando los SDKs de VisioForge, cubriendo tanto enfoques modernos multiplataforma como métodos heredados específicos de Windows.

¿Necesita recibir vídeo de una cámara RTSP en lugar de servir un flujo? [Video Capture SDK .NET](https://www.visioforge.com/es/video-capture-sdk-net) se conecta a cámaras IP RTSP y ONVIF y las graba en MP4 en el mismo pipeline; consulte la [guía de fuentes de cámaras RTSP](../../videocapture/video-sources/ip-cameras/rtsp.md).

## Salida RTSP multiplataforma (recomendado)

[VideoCaptureCoreX](#){ .md-button } [MediaBlocksPipeline](#){ .md-button }

Los SDKs modernos de VisioForge (versiones `CoreX` y Media Blocks) proporcionan una implementación de servidor RTSP multiplataforma flexible y potente construida sobre el robusto marco GStreamer. Este enfoque ofrece mayor control, soporte de códecs más amplio y compatibilidad a través de Windows, Linux, macOS y otras plataformas.

### Componente Principal: `RTSPServerOutput`

La clase `RTSPServerOutput` es el punto de configuración central para establecer una transmisión RTSP dentro del Video Capture SDK (`VideoCaptureCoreX`). Actúa como un puente entre su tubería de captura y la lógica del servidor RTSP subyacente.

**Responsabilidades Clave:**

*   **Implementación de Interfaz:** Implementa `IVideoCaptureXBaseOutput`, por lo que se agrega como salida a una captura `VideoCaptureCoreX`. `VideoEditCoreX` solo genera archivos y no la acepta.
*   **Gestión de Configuraciones:** Mantiene el objeto `RTSPServerSettings`, que contiene todos los parámetros de configuración detallados para la instancia del servidor.
*   **Especificación de Códec:** Define los codificadores de video y audio que se utilizarán para comprimir los medios antes de la transmisión.

**Codificadores Soportados:**

VisioForge proporciona acceso a una amplia gama de codificadores, permitiendo la optimización basada en capacidades de hardware y plataformas de destino:

*   **Codificadores de Video:**
    *   **Acelerados por Hardware (Recomendado para rendimiento):**
        *   `NVENC` (NVIDIA): Aprovecha el hardware de codificación dedicado en GPUs NVIDIA.
        *   `QSV` (Intel Quick Sync Video): Utiliza capacidades de GPU integradas en procesadores Intel.
        *   `AMF` (AMD Advanced Media Framework): Utiliza hardware de codificación en GPUs/APUs AMD.
    *   **Basados en Software (Independiente de plataforma, mayor uso de CPU):**
        *   `OpenH264`: Un codificador de software H.264 ampliamente compatible.
        *   `VP8` / `VP9`: Códecs de video libres de regalías desarrollados por Google, ofreciendo buena compresión (a menudo usados con WebRTC, pero disponibles aquí).
    *   **Específicos de Plataforma:**
        *   `MF HEVC` (Media Foundation HEVC): Codificador H.265/HEVC específico de Windows para compresión de mayor eficiencia.
*   **Codificadores de Audio:**
    *   **Variantes AAC:**
        *   `AVENC AAC`: Codificador AAC multiplataforma basado en FFmpeg (predeterminado).
        *   `MF AAC`: Codificador AAC de Windows Media Foundation.
    *   **Otros Formatos:**
        *   `MP3`: Ampliamente compatible pero menos eficiente que AAC.
        *   `OPUS`: Excelente códec de baja latencia, ideal para aplicaciones interactivas.

### Configurar la transmisión: `RTSPServerSettings`

Esta clase encapsula todos los parámetros necesarios para definir el comportamiento y propiedades de su servidor RTSP.

**Propiedades Detalladas:**

*   **Configuración de Red:**
    *   `Port` (int): El puerto TCP en el que el servidor escucha conexiones RTSP entrantes. El predeterminado es `8554`, una alternativa común al puerto estándar (a menudo restringido) 554. Asegúrese de que este puerto esté abierto en los firewalls.
    *   `Address` (string): El nombre de host o la dirección IP con que los clientes llegan al servidor. Solo define el host de `URL`; no elige las interfaces en las que escucha el servidor. El predeterminado es `"127.0.0.1"`.
    *   `ListenAddress` (string): La dirección IP local en la que escucha el servidor.
        *   `"0.0.0.0"` (Predeterminado): Escucha en todas las interfaces IPv4, así que otras máquinas de la red pueden conectarse.
        *   `"127.0.0.1"`: Escucha solo conexiones desde la máquina local.
        *   IP Específica (ej., `"192.168.1.100"`): Escucha solo en esa interfaz de red.
        *   Dirección IPv6: Necesaria para clientes IPv6, también cuando `Address` viene de un URI IPv6; el predeterminado escucha solo en IPv4. `"::1"` acepta solo la máquina local, `"::"` todas las interfaces IPv6. En Windows, una dirección IPv6 no acepta clientes IPv4.
    *   `Point` (string): El componente de ruta de la URL RTSP (ej., `/live`, `/stream1`). Los clientes se conectarán a `rtsp://<Address>:<Port><Point>`. El predeterminado es `"/live"`.
*   **Configuración de Transmisión:**
    *   `VideoEncoder` (IVideoEncoder): Una instancia de `IVideoEncoder` — típicamente un objeto de configuración de codificador (ej., `OpenH264EncoderSettings`) o el resultado de `H264EncoderBlock.GetDefaultSettings()`. Define el códec, tasa de bits (Kbit/s), calidad, etc.
    *   `AudioEncoder` (IAudioEncoder): Una instancia de `IAudioEncoder` (ej., `AVENCAACEncoderSettings`). Define parámetros del códec de audio.
    *   `Latency` (TimeSpan): Controla el retardo de búfer introducido por el servidor para suavizar la fluctuación de la red. El predeterminado es 250 milisegundos. Valores más altos aumentan la estabilidad pero también el retardo.
*   **Autenticación:**
    *   `Username` (string): El nombre de usuario que los clientes deben proporcionar para la autenticación HTTP Basic o Digest. Establezca tanto `Username` como `Password`; si solo se establece uno de los dos, el flujo se sirve sin inicio de sesión.
    *   `Password` (string): La contraseña que los clientes deben proporcionar junto con el nombre de usuario.
    *   El constructor `Uri` establece ambos a partir de las credenciales de la dirección, como `rtsp://user:password@host:port/live`, con el porcentaje decodificado. `URL` nunca las incluye; un nombre de usuario sin contraseña en la dirección produce `ArgumentException`.
*   **Identidad del Servidor:**
    *   `Name` (string): Un nombre amigable para el servidor, a veces mostrado por aplicaciones cliente.
    *   `Description` (string): Una descripción más detallada del contenido de la transmisión o propósito del servidor.
*   **Propiedad de Conveniencia:**
    *   `URL` (string, solo-lectura): Compone automáticamente la URL RTSP completa a partir de `Address`, `Port` y `Point`. Con los valores por defecto de `RTSPServerSettings` (`Port = 8554`), la URL compuesta es `rtsp://127.0.0.1:8554/live`.

### El Motor: `RTSPServerBlock` (Media Blocks SDK)

Al usar el Media Blocks SDK, el `RTSPServerBlock` representa el elemento real basado en GStreamer que realiza la transmisión.

**Funcionalidad:**

*   **Sumidero de Medios:** Actúa como un punto terminal (sumidero) en una tubería de medios, recibiendo video y audio sin comprimir que codifica con `VideoEncoder` y `AudioEncoder`.
*   **Pads de Entrada:** Proporciona pads `VideoInput` y `AudioInput` distintos para conectar fuentes de video y audio aguas arriba, no bloques codificadores.
*   **Integración GStreamer:** Gestiona el `rtspserver` de GStreamer subyacente y elementos relacionados necesarios para manejar conexiones de clientes y transmitir paquetes RTP.
*   **Verificación de Disponibilidad:** El método estático `IsAvailable()` permite verificar si los complementos de GStreamer necesarios para la transmisión RTSP están presentes en el sistema.
*   **Gestión de Recursos:** Implementa `IDisposable` para la limpieza adecuada de sockets de red y recursos de GStreamer cuando el bloque ya no se necesita.

### Ejemplos prácticos de uso

#### Ejemplo 1: Configuración básica del servidor (VideoCaptureCoreX)

```csharp
// 1. Elegir y configurar codificadores

// Usar aceleración por hardware si está disponible, de lo contrario recurrir a software
var videoEncoder = H264EncoderBlock.GetDefaultSettings();

var audioEncoder = new AVENCAACEncoderSettings(); // AAC multiplataforma confiable

// 2. Configurar ajustes de red del servidor
var settings = new RTSPServerSettings(videoEncoder, audioEncoder)
{
    Port = 8554,
    ListenAddress = "0.0.0.0",  // Todas las interfaces (el predeterminado): otras máquinas de la red pueden conectarse
    Point = "/livefeed"
};

// 3. Crear el objeto de salida
var rtspOutput = new RTSPServerOutput(settings);

// 4. Integrar con el motor SDK
// Para VideoCaptureCoreX:
// videoCapture es una instancia inicializada de VideoCaptureCoreX
videoCapture.Outputs_Add(rtspOutput); 
```

#### Ejemplo 2: Tubería de Media Blocks

```csharp
// Asumir que 'pipeline' es un MediaBlocksPipeline inicializado
// Asumir que 'videoSource' y 'audioSource' proporcionan flujos de medios no codificados

// 1. Crear configuraciones de codificador de video y audio
var videoEncoder = H264EncoderBlock.GetDefaultSettings();

var audioEncoder = new AVENCAACEncoderSettings();

// 2. Crear configuraciones de servidor RTSP con una URL específica
var serverUri = new Uri("rtsp://192.168.1.50:8554/cam1"); 
var rtspSettings = new RTSPServerSettings(serverUri, videoEncoder, audioEncoder)
{
    Description = "Alimentación de Cámara 1 - Almacén"
};

// 3. Crear el Bloque de Servidor RTSP
if (!RTSPServerBlock.IsAvailable())
{
    Console.WriteLine("Componentes de Servidor RTSP no disponibles. Verifique instalación de GStreamer.");
    return; 
}
var rtspSink = new RTSPServerBlock(rtspSettings);

// Conectar fuente directamente al bloque de servidor RTSP, porque el bloque de servidor usará sus propios codificadores
pipeline.Connect(videoSource.Output, rtspSink.VideoInput); // Conectar fuente directamente a entrada de video del bloque de servidor RTSP
pipeline.Connect(audioSource.Output, rtspSink.AudioInput); // Conectar fuente directamente a entrada de audio del bloque de servidor RTSP

// Iniciar la tubería...
await pipeline.StartAsync();
```

#### Ejemplo 3: Configuración avanzada con autenticación

```csharp
// Usando configuraciones del Ejemplo 1...
var secureSettings = new RTSPServerSettings(videoEncoder, audioEncoder)
{
    Port = 8555, // Usar un puerto diferente
    Address = "192.168.1.100",       // El host que usan los clientes, el host de URL
    ListenAddress = "192.168.1.100", // Escuchar solo en esta interfaz interna
    Point = "/secure",
    Username = "viewer",
    Password = "VerySecretPassword!",
    Latency = TimeSpan.FromMilliseconds(400), // Latencia ligeramente mayor
    Name = "SecureStream",
    Description = "Acceso autorizado solamente"
};

var secureRtspOutput = new RTSPServerOutput(secureSettings);

// Agregar a VideoCaptureCoreX como antes
// videoCapture.Outputs_Add(secureRtspOutput); 
```

### Mejores prácticas de transmisión

1.  **Estrategia de Selección de Codificador:**
    *   **Priorizar Hardware:** Siempre prefiera codificadores de hardware (NVENC, QSV, AMF) cuando estén disponibles en el sistema de destino. Reducen drásticamente la carga de CPU, permitiendo resoluciones más altas, velocidades de cuadro o más transmisiones simultáneas.
    *   **Respaldo de Software:** Use `OpenH264` como un respaldo de software confiable para amplia compatibilidad cuando la aceleración por hardware no esté presente o no sea adecuada.
    *   **Elección de Códec:** H.264 sigue siendo el códec más ampliamente compatible para clientes RTSP. HEVC ofrece mejor compresión pero el soporte del cliente podría ser menos universal.
2.  **Ajuste de Latencia:**
    *   **Interactividad vs. Estabilidad:** Una latencia más baja (ej., 100-200ms) es crucial para aplicaciones como videoconferencia pero hace que la transmisión sea más susceptible a problemas de red.
    *   **Transmisión/Vigilancia:** Una latencia más alta (ej., 500ms-1000ms+) proporciona búferes más grandes, mejorando la resistencia de la transmisión sobre redes inestables (como Wi-Fi o Internet) a costa de un mayor retardo. Comience con el predeterminado (250ms) y ajuste según la calidad de transmisión observada y los requisitos.
    *   **Codificador AMD:** `AMFH264EncoderSettings` codifica con `Usage = AMFH264EncoderUsage.Transcoding` de forma predeterminada. Para el menor retardo del codificador, establezca `Usage = AMFH264EncoderUsage.UltraLowLatency` (o `LowLatency`).
3.  **Configuración de Red:**
    *   **Seguridad Primero:** Implemente autenticación de `Username` y `Password` para cualquier transmisión no destinada al acceso público anónimo.
    *   **Dirección de Escucha:** Por defecto el servidor escucha en todas las interfaces (`ListenAddress = "0.0.0.0"`). Para seguridad mejorada, establezca `ListenAddress` en la interfaz de red destinada a conexiones de clientes, o en `"127.0.0.1"` para clientes locales únicamente.
    *   **Reglas de Firewall:** Configure meticulosamente los firewalls del sistema y de red para permitir conexiones TCP entrantes en el `Port` RTSP elegido. Además, recuerde que RTP/RTCP (usado para los datos de medios reales) a menudo usan puertos UDP dinámicos; los firewalls podrían necesitar módulos auxiliares (como `nf_conntrack_rtsp` en Linux) o rangos amplios de puertos UDP abiertos (menos seguro).
4.  **Gestión de Recursos:**
    *   **Patrón Dispose:** Las instancias del servidor RTSP mantienen recursos de red (sockets) y tuberías GStreamer potencialmente complejas. *Siempre* asegúrese de que se eliminen correctamente usando declaraciones `using` o llamadas explícitas `.Dispose()` en bloques `finally` para prevenir fugas de recursos.
    *   **Apagado Elegante:** Al detener el proceso de captura o edición, asegúrese de que la salida se elimine correctamente o la tubería se detenga limpiamente para permitir que el servidor RTSP se apague con gracia.

### Consideraciones de rendimiento

Optimizar la transmisión RTSP implica equilibrar calidad, latencia y uso de recursos:

1.  **Impacto del Codificador:** Este es a menudo el factor más grande.
    *   **Hardware:** Uso de CPU significativamente menor, mayor rendimiento potencial. Requiere hardware y controladores compatibles.
    *   **Software:** Alta carga de CPU, especialmente a resoluciones/velocidades de cuadro más altas. Limita el número de transmisiones concurrentes en una sola máquina pero funciona universalmente.
2.  **Latencia vs. Ancho de Banda:** Configuraciones de latencia más bajas a veces pueden llevar a un mayor uso de ancho de banda pico ya que el sistema tiene menos tiempo para suavizar la transmisión de datos.
3.  **Monitoreo de Recursos:**
    *   **CPU:** Mantenga un ojo cercano en el uso de CPU, particularmente con codificadores de software. La sobrecarga lleva a cuadros perdidos y tartamudeo.
    *   **Memoria:** Monitoree el uso de RAM, especialmente si maneja múltiples transmisiones o tuberías complejas de Media Blocks.
    *   **Red:** Asegúrese de que la interfaz de red del servidor tenga suficiente ancho de banda para la tasa de bits configurada, resolución y número de clientes conectados. Calcule el ancho de banda requerido (Tasa de Bits de Video + Tasa de Bits de Audio) * Número de Clientes.

## Salida RTSP solo Windows (heredado)

[VideoCaptureCore](#){ .md-button } [VideoEditCore](#){ .md-button }

La implementación incluye varios mecanismos de manejo de errores:

Las versiones anteriores del SDK (`VideoCaptureCore`, `VideoEditCore`) incluían un mecanismo de salida RTSP más simple y específico de Windows. Aunque funcional, ofrece menos flexibilidad y soporte de códecs en comparación con el `RTSPServerOutput` multiplataforma. **Generalmente se recomienda usar el enfoque `CoreX` / Media Blocks para nuevos proyectos.**

### Cómo funciona

Este método aprovecha componentes integrados de Windows o filtros específicos incluidos. La configuración se realiza directamente a través de propiedades en el objeto `VideoCaptureCore` o `VideoEditCore`.

Esta salida no está disponible en un proceso Windows ARM64: sus filtros y sus codificadores H.264 y AAC no tienen versión ARM64. En Windows ARM64, use `RTSPServerOutput` en `VideoCaptureCoreX` o `RTSPServerBlock` en Media Blocks SDK .NET.

### Código de configuración de muestra

```csharp
using VisioForge.Core.Types.Output;           // MP4Output, NetworkStreamingFormat, H264Profile
using VisioForge.Core.Types.VideoCapture;
using VisioForge.Core.VideoCapture;           // VideoCaptureCore

// Asumiendo que VideoCapture1 es una instancia de VideoCaptureCore enlazada a un VideoView.

// 1. Habilitar transmisión en red globalmente para el componente
VideoCapture1.Network_Streaming_Enabled = true;

// 2. Habilitar transmisión de audio (opcional)
VideoCapture1.Network_Streaming_Audio_Enabled = true;

// 3. Seleccionar el formato RTSP.
//    RTSP_H264_AAC_SW = H.264 + AAC por software (RTSP Windows basado en DirectShow).
VideoCapture1.Network_Streaming_Format = NetworkStreamingFormat.RTSP_H264_AAC_SW;

// 4. Configurar ajustes del codificador. MP4Output contiene los parámetros H.264 y AAC
//    aunque la transmisión se envíe por RTSP en lugar de escribirse en un archivo.
var mp4Output = new MP4Output();

//    Los ajustes H.264 viven en MP4Output.Video (MP4OutputH264Settings).
mp4Output.Video = new MP4OutputH264Settings
{
    Bitrate = 2000,                // kbps
    Profile = H264Profile.ProfileMain,
    Level = H264Level.Level4,
    RateControl = H264RateControl.VBR
};

//    Los ajustes AAC viven en MP4Output.Audio_AAC (M4AOutput — ya inicializado en el constructor).
mp4Output.Audio_AAC.Bitrate = 128;      // kbps
mp4Output.Audio_AAC.Object = AACObject.Low;
mp4Output.Audio_AAC.Version = AACVersion.MPEG4;

// 5. Asignar el contenedor de configuraciones a la salida de transmisión en red
VideoCapture1.Network_Streaming_Output = mp4Output;

// 6. Definir la URL RTSP que usarán los clientes.
//    El servidor escucha en el puerto especificado en la URL (5554 aquí).
VideoCapture1.Network_Streaming_URL = "rtsp://localhost:5554/vfstream";
//    Usar la IP real de la máquina en lugar de localhost para acceso externo.

// 7. Iniciar como de costumbre (OnError se dispara si el puerto está ocupado o faltan codificadores).
await VideoCapture1.StartAsync();
```

**Nota:** Este método heredado a menudo depende de filtros DirectShow o transformaciones de Media Foundation disponibles en el sistema Windows específico, haciéndolo menos predecible y portátil que la solución multiplataforma basada en GStreamer.

## Ver también

* [Reconexión RTSP y fallback switch](../network-sources/reconnection-and-fallback.md) — maneja desconexiones de cámara con eventos de reconexión, `DisconnectEventInterval` y el `FallbackSwitch` declarativo (fallback de imagen / texto / media) en todos los SDK VisioForge
* [Configuración de fuente de cámara RTSP en C#](../../videocapture/video-sources/ip-cameras/rtsp.md) — referencia de `IPCameraSourceSettings` y `RTSPSourceSettings` con ajuste de transporte UDP/TCP y buffers
* [Integración de cámara IP ONVIF](../../videocapture/video-sources/ip-cameras/onvif.md) — WS-Discovery, selección de perfiles y control PTZ para cámaras estándar
* [Tutorial de vista previa en vivo de cámara IP](../../videocapture/video-tutorials/ip-camera-preview.md) — video explicativo con ejemplo mínimo de vista previa
* [Grabar stream RTSP a MP4](../../videocapture/video-tutorials/ip-camera-capture-mp4.md) — capturar cualquier cámara IP a archivo MP4 en .NET
* [Reproductor RTSP de Media Blocks](../../mediablocks/Guides/rtsp-player-csharp.md) — reproducción RTSP basada en pipeline con Media Blocks SDK
* [Bloque de salida de servidor RTSP](../../mediablocks/RTSPServer/index.md) — transmitir su propio stream de video y audio por RTSP
* [Grid RTSP multi-cámara (muro NVR)](../../mediablocks/Guides/multi-camera-rtsp-grid.md) — construir un muro de vista previa 4×4 con WPF o MAUI, con inicio sincronizado
* [Grabación Pre-Evento con Cámara IP](../../mediablocks/Guides/pre-event-recording.md) — grabar streams RTSP con buffer circular y disparadores de detección de movimiento
* [Guardar Stream RTSP Original](../../mediablocks/Guides/rtsp-save-original-stream.md) — guardar video RTSP sin re-codificación
* [Escáner de Códigos de Barras y QR](../../mediablocks/Guides/barcode-qr-reader-guide.md) — escanear códigos de barras desde streams RTSP de cámaras IP en tiempo real

---
Para ejemplos más detallados y casos de uso avanzados, explore las muestras de código proporcionadas en nuestro [repositorio de GitHub](https://github.com/visioforge/.Net-SDK-s-samples). Para URLs RTSP específicas por marca, consulte nuestro [directorio de marcas de cámaras IP](../../camera-brands/index.md).
