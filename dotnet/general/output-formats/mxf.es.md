---
title: Integración profesional de MXF para aplicaciones .NET
description: Genere archivos MXF de broadcast en .NET con aceleración por hardware, optimización de códecs y flujos de trabajo profesionales para producción de transmisión.
tags:
  - Video Capture SDK
  - Media Blocks SDK
  - Video Edit SDK
  - .NET
  - MediaBlocksPipeline
  - VideoCaptureCoreX
  - VideoEditCoreX
  - Windows
  - macOS
  - Linux
  - Android
  - iOS
  - Capture
  - Encoding
  - Editing
  - MXF
  - H.264
  - MP3
  - C#
primary_api_classes:
  - QSVH264EncoderSettings
  - MXFOutput
  - NVENCH264EncoderSettings
  - AMFH264EncoderSettings

---

# Salida MXF en los SDK .NET de VisioForge

[Video Capture SDK .NET](https://www.visioforge.com/video-capture-sdk-net){ .md-button .md-button--primary target="_blank" } [Video Edit SDK .NET](https://www.visioforge.com/video-edit-sdk-net){ .md-button .md-button--primary target="_blank" } [Media Blocks SDK .NET](https://www.visioforge.com/media-blocks-sdk-net){ .md-button .md-button--primary target="_blank" }

[VideoCaptureCoreX](#){ .md-button } [VideoEditCoreX](#){ .md-button } [MediaBlocksPipeline](#){ .md-button }

Material Exchange Format (MXF) es un formato contenedor estándar de la industria diseñado para aplicaciones profesionales de video. Es ampliamente adoptado en entornos de broadcast, flujos de trabajo de post-producción y sistemas de archivo. Los SDK de VisioForge proporcionan capacidades robustas y multiplataforma de salida MXF que permiten a los desarrolladores integrar este formato profesional en sus aplicaciones.

## Entender el formato MXF

MXF sirve como un envoltorio que puede contener varios tipos de datos de video y audio junto con metadatos. El formato fue diseñado para abordar problemas de interoperabilidad en flujos de trabajo profesionales de video:

- **Estándar de la industria**: Adoptado por las principales emisoras del mundo
- **Metadatos profesionales**: Admite amplios metadatos técnicos y descriptivos
- **Contenedor versátil**: Compatible con numerosos códecs de audio y video
- **Multiplataforma**: Compatible con Windows, macOS y Linux

## Comenzar con la salida MXF

Dos rutas de código cubren el 99% de los casos:

- **`MXFOutput`** (clase en `VisioForge.Core.Types.X.Output`) es un objeto de configuración consumido por `VideoCaptureCoreX.Outputs_Add(...)` o establecido como `VideoEditCoreX.Output_Format`.
- **`MXFSinkBlock`** + **`MXFSinkSettings`** es la ruta de Media Blocks cuando maneja el pipeline a mano.

### Implementación básica

Aquí está el código básico para crear una salida MXF:

```csharp
var mxfOutput = new MXFOutput(
    filename: "output.mxf",
    videoStreamType: MXFVideoStreamType.H264,
    audioStreamType: MXFAudioStreamType.Uncompressed);
```

Esto crea una salida MXF válida con configuraciones de codificación predeterminadas. El audio predeterminado es PCM sin comprimir, que GStreamer puede abrir junto a H.264. Para aplicaciones profesionales, normalmente querrá personalizar los parámetros de codificación.

## Opciones de codificación de video para MXF

La calidad y compatibilidad de su salida MXF depende en gran medida de su elección del codificador de video. Para H.264, `MXFOutput` admite codificadores por hardware y por software, para equilibrar rendimiento, calidad y compatibilidad. Para opciones detalladas de configuración, consulte la [documentación del codificador H.264](../video-encoders/h264.md).

> Las propiedades `Bitrate` de los codificadores de video del espacio X están en **Kbps** (así 8000 = 8 Mbps). No pases bits por segundo directos.

### Codificador predeterminado según el tipo de flujo

Si no indica un codificador de video, `VideoCaptureCoreX` graba con el codificador predeterminado del `videoStreamType` que haya pasado:

| `MXFVideoStreamType` | Codificador de video predeterminado |
|---|---|
| `H264` | Codificador H.264 de la GPU si lo hay; si no, OpenH264 |
| `MPEG2` | `MPEG2VideoEncoderSettings` |
| `MPEG4` | `MPEG4VideoEncoderSettings` |
| `MPEG1` | ninguno; use `CustomVideoEncoderSettings("avenc_mpeg1video")` |
| `JPEG2000` | ninguno; use `CustomVideoEncoderSettings("openjpegenc")` |
| `DV`, `RGB_YUV_Uncompressed`, `DNxHD` | ninguno; el SDK no tiene codificador para este tipo en MXF |

Con un tipo sin codificador predeterminado, `StartAsync` devuelve `false` y `OnError` indica qué configurar. `CustomVideoEncoderSettings` está en el espacio de nombres `VisioForge.Core.Types.X.VideoEncoder`:

```csharp
var mxfOutput = new MXFOutput(
    filename: "output.mxf",
    videoStreamType: MXFVideoStreamType.MPEG1,
    videoEnc: new CustomVideoEncoderSettings("avenc_mpeg1video"));
```

MPEG-1 solo admite velocidades de fotogramas estándar, como 24, 25, 29,97, 30, 50 y 60 fps. Si su fuente usa otra, por ejemplo 20 fps, conviértala antes:

```csharp
mxfOutput.CustomVideoProcessor = new VideoRateBlock(new VideoFrameRate(25));
```

`VideoCaptureCoreX` libera este bloque y vacía la propiedad al detener la grabación, así que asigne un `VideoRateBlock` nuevo antes de cada `StartAsync`.

Los codificadores MPEG-1, MPEG-2 y MPEG-4 son de FFmpeg. En Windows, añada el paquete `VisioForge.CrossPlatform.Libav.Windows.x64` (o `.x86`, `.arm64`). Sin él, una salida `MPEG2` o `MPEG4` con el codificador predeterminado no se inicia: `StartAsync` devuelve `false` y `OnError` indica el paquete. El codificador JPEG 2000 funciona en la CPU, así que compruebe que alcanza el tamaño y la velocidad de fotogramas que necesita.

`VideoEditCoreX` solo escribe video H.264 en MXF.

### Codificadores acelerados por hardware

Para un rendimiento óptimo en aplicaciones en tiempo real, se recomiendan los codificadores acelerados por hardware:

#### Codificadores NVIDIA NVENC

```csharp
// Verificar la disponibilidad primero
if (NVENCH264EncoderSettings.IsAvailable())
{
    var nvencSettings = new NVENCH264EncoderSettings
    {
        Bitrate = 8000, // 8 Mbps (Kbps)
    };

    mxfOutput.Video = nvencSettings;
}
```

#### Codificadores Intel Quick Sync Video (QSV)

```csharp
if (QSVH264EncoderSettings.IsAvailable())
{
    var qsvSettings = new QSVH264EncoderSettings
    {
        Bitrate = 8000,
    };

    mxfOutput.Video = qsvSettings;
}
```

#### Codificadores AMD Advanced Media Framework (AMF)

```csharp
if (AMFH264EncoderSettings.IsAvailable())
{
    var amfSettings = new AMFH264EncoderSettings
    {
        Bitrate = 8000,
    };

    mxfOutput.Video = amfSettings;
}
```

### Codificadores por software

Cuando la aceleración por hardware no está disponible, los codificadores por software proporcionan alternativas confiables:

#### Codificador OpenH264

```csharp
var openH264Settings = new OpenH264EncoderSettings
{
    Bitrate = 8000,
};

mxfOutput.Video = openH264Settings;
```

### HEVC/H.265

El multiplexor MXF no tiene entrada HEVC. Use [MP4](mp4.md) o [MKV](mkv.md) cuando necesite HEVC.

## Codificación de audio para archivos MXF

Mientras que el video a menudo recibe la mayor atención, la codificación adecuada de audio es crucial para salidas MXF profesionales. El multiplexor MXF acepta audio MPEG-1/2 (MP2/MP3) o PCM sin comprimir (Broadcast Wave). No acepta AAC.

Pase `MXFAudioStreamType.Uncompressed` y deje `Audio` sin asignar: `MXFOutput` usa entonces PCM sin comprimir (`UncompressedAudioEncoderSettings`). Ese es el valor predeterminado en todas las plataformas.

Un archivo MXF que combina H.264 con MP3 se escribe, pero el mxfdemux de GStreamer no puede abrirlo: las pistas de video y audio no comparten la misma edit rate. Otras herramientas (por ejemplo ffprobe) sí pueden leerlo. El multiplexor no acepta AAC.

Para la configuración de MP3, consulte la [documentación del codificador MP3](../audio-encoders/mp3.md).

> El `Bitrate` de codificadores de audio del espacio X también está en **Kbps** (así 192 = 192 kbps). `MP3EncoderSettings` carece de setter de tasa de muestreo y sigue el formato de audio de la fuente upstream; la disposición de canales sigue el audio upstream salvo que se reconfigure antes (p. ej., con `AudioResamplerBlock`). El PCM sin comprimir no tiene bitrate: el convertidor negocia formato, tasa y canales con el pad BWF de MXF.

### PCM sin comprimir

Este es el valor predeterminado en todas las plataformas, y el par que GStreamer puede abrir junto a H.264:

```csharp
var mxfOutput = new MXFOutput(
    filename: "output.mxf",
    videoStreamType: MXFVideoStreamType.H264,
    audioStreamType: MXFAudioStreamType.Uncompressed);
```

Deje `Audio` sin asignar, o establezca `mxfOutput.Audio = new UncompressedAudioEncoderSettings();`. No fuerce una tasa de muestreo ni un recuento de canales: el convertidor sigue el pad del multiplexor.

### Codificador MP3

Pase `MXFAudioStreamType.MPEG` y `MP3EncoderSettings` de forma explícita. Con H.264, GStreamer no puede abrir el archivo resultante (véase el límite anterior):

```csharp
var mp3Settings = new MP3EncoderSettings
{
    Bitrate = 320,         // Kbps — debe ser uno de 8, 16, 24, 32, 40, 48, 56, 64, 80, 96, 112, 128, 160, 192, 224, 256, 320
    ForceMono = false      // Por defecto; establecer true para mezclar a mono
};

mxfOutput.Sink.AudioStreamType = MXFAudioStreamType.MPEG;
mxfOutput.Audio = mp3Settings;
```

## Configuración avanzada de MXF

### Pipelines de procesamiento personalizados

Una de las características poderosas de los SDK de VisioForge es la capacidad de agregar procesamiento personalizado a su cadena de salida MXF:

```csharp
// Agregar procesamiento de video personalizado
mxfOutput.CustomVideoProcessor = yourVideoProcessingBlock;

// Agregar procesamiento de audio personalizado
mxfOutput.CustomAudioProcessor = yourAudioProcessingBlock;
```

### Configuración del sink

Afine su salida MXF con configuraciones de sink:

```csharp
// Acceder a las configuraciones del sink (MXFSinkSettings)
mxfOutput.Sink.Filename = "new_output.mxf";
```

## Consideraciones multiplataforma

Construir aplicaciones que funcionen en diferentes plataformas requiere planificación cuidadosa:

```csharp
// Selección de codificador de video específica de plataforma. El audio predeterminado es PCM sin comprimir.
var mxfOutput = new MXFOutput(
    filename: "output.mxf",
    videoStreamType: MXFVideoStreamType.H264,
    audioStreamType: MXFAudioStreamType.Uncompressed);

#if NET_WINDOWS
    if (QSVH264EncoderSettings.IsAvailable())
    {
        mxfOutput.Video = new QSVH264EncoderSettings { Bitrate = 8000 };
    }
#else
    mxfOutput.Video = new OpenH264EncoderSettings { Bitrate = 8000 };
#endif
```

## Manejo de errores y validación

Las implementaciones robustas de MXF requieren manejo adecuado de errores:

```csharp
try
{
    // Crear salida MXF
    var mxfOutput = new MXFOutput(
        filename: Path.Combine(outputDirectory, "output.mxf"),
        videoStreamType: MXFVideoStreamType.H264,
        audioStreamType: MXFAudioStreamType.Uncompressed
    );

    // Validar disponibilidad del codificador
    if (!OpenH264EncoderSettings.IsAvailable())
    {
        throw new ApplicationException("No se encontró un codificador H.264 compatible");
    }

    // Validar el directorio de salida
    var directoryInfo = new DirectoryInfo(Path.GetDirectoryName(mxfOutput.Sink.Filename));
    if (!directoryInfo.Exists)
    {
        Directory.CreateDirectory(directoryInfo.FullName);
    }

    // Adjuntar MXFOutput como salida de VideoCaptureCoreX
    videoCapture.Outputs_Add(mxfOutput, autostart: true);
    await videoCapture.StartAsync();
}
catch (Exception ex)
{
    logger.LogError($"Error de salida MXF: {ex.Message}");
    // Implementar estrategia de fallback
}
```

## Optimización de rendimiento

Para un rendimiento óptimo de salida MXF:

1. **Priorice la aceleración por hardware**: Siempre verifique y use codificadores de hardware primero
2. **Gestión de búfer**: Ajuste tamaños de búfer basado en las capacidades del sistema
3. **Procesamiento paralelo**: Utilice multi-threading donde sea apropiado
4. **Selección de preset**: Elija presets de codificador basados en requisitos de calidad vs. velocidad

## Ejemplo completo de implementación — VideoCaptureCoreX

Aquí tiene un ejemplo completo que demuestra la implementación MXF con opciones de fallback:

```csharp
// Crear salida MXF con tipos de stream específicos
var mxfOutput = new MXFOutput(
    filename: "output.mxf",
    videoStreamType: MXFVideoStreamType.H264,
    audioStreamType: MXFAudioStreamType.Uncompressed
);

// Configurar codificador de video con cadena de fallback priorizada (bitrate en Kbps)
if (NVENCH264EncoderSettings.IsAvailable())
{
    mxfOutput.Video = new NVENCH264EncoderSettings { Bitrate = 8000 };
}
else if (QSVH264EncoderSettings.IsAvailable())
{
    mxfOutput.Video = new QSVH264EncoderSettings { Bitrate = 8000 };
}
else if (AMFH264EncoderSettings.IsAvailable())
{
    mxfOutput.Video = new AMFH264EncoderSettings { Bitrate = 8000 };
}
else
{
    mxfOutput.Video = new OpenH264EncoderSettings { Bitrate = 8000 };
}

// El audio predeterminado es PCM sin comprimir. H.264 + MP3 se escribe si establece MP3EncoderSettings
// con MXFAudioStreamType.MPEG, pero el mxfdemux de GStreamer no puede abrir ese archivo.

// Adjuntar a VideoCaptureCoreX (o VideoEditCoreX: videoEdit.Output_Format = mxfOutput;)
videoCapture.Outputs_Add(mxfOutput, autostart: true);

await videoCapture.StartAsync();
```

## Ejemplo completo de implementación — MediaBlocksPipeline

Cuando maneje el pipeline a mano, use `MXFSinkBlock` + `MXFSinkSettings` en lugar de `MXFOutput`:

```csharp
var pipeline = new MediaBlocksPipeline();

var mxfSettings = new MXFSinkSettings("output.mxf",
    videoStreamType: MXFVideoStreamType.H264,
    audioStreamType: MXFAudioStreamType.Uncompressed);

var mxfSink = new MXFSinkBlock(mxfSettings);

// videoEncoder es una instancia existente de H264EncoderBlock. Para PCM sin comprimir, audioEncoder es un AudioConverterBlock hacia el pad BWF. Para audio MPEG, audioEncoder es new MP3EncoderBlock(new MP3EncoderSettings(), addParser: true) — mxfmux requiere MP3 analizado. H.264 + MP3 se escribe, pero el mxfdemux de GStreamer no puede abrir ese archivo.
pipeline.Connect(videoEncoder.Output, mxfSink.CreateNewInput(MediaBlockPadMediaType.Video));
pipeline.Connect(audioEncoder.Output, mxfSink.CreateNewInput(MediaBlockPadMediaType.Audio));

await pipeline.StartAsync();
```

Siguiendo esta guía, puede implementar salida MXF de calidad profesional en sus aplicaciones usando los SDK .NET de VisioForge, garantizando compatibilidad con flujos de trabajo de broadcast y sistemas de post-producción.
