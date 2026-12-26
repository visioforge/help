---
title: Bloques sink - guardar a MP4, MKV y transmitir en C# .NET
description: Escriba medios a MP4, MKV, AVI o transmita vía RTMP, HLS, SRT con los bloques destino de VisioForge Media Blocks SDK en C# .NET.
tags:
  - Media Blocks SDK
  - .NET
  - Windows
  - macOS
  - Linux
  - Android
  - iOS
  - Streaming
primary_api_classes:
  - UniversalSourceBlock
  - MediaBlockPadMediaType
  - H264EncoderBlock
  - AACEncoderBlock
  - MediaBlocksPipeline

sidebar_label: Sinks
---

# Sinks

[Media Blocks SDK .NET](https://www.visioforge.com/media-blocks-sdk-net){ .md-button .md-button--primary target="_blank" }

Los sinks son bloques que guardan o transmiten datos. Son los últimos bloques en el pipeline.
Opcionalmente, algunos sinks pueden tener pines de salida para pasar datos al siguiente bloque en el pipeline.

El SDK proporciona muchos sinks diferentes para diferentes propósitos.

**Sinks de archivo**

Los siguientes sinks de archivo están disponibles:

- [ASF](#asf)
- [AVI](#avi)
- [Archivo](#archivo-raw)
- [MKV](#mkv)
- [MOV](#mov)
- [MP4](#mp4)
- [MPEG-PS](#mpeg-ps)
- [MPEG-TS](#mpeg-ts)
- [MXF](#mxf)
- [OGG](#ogg)
- [WAV](#wav)
- [WebM](#webm)

**Transmisión en red**

Los siguientes sinks de transmisión en red están disponibles:

- [DASH](#dash)
- [Facebook Live](#facebook-live)
- [HLS](#hls)
- [MJPEG sobre HTTP](#mjpeg-sobre-http)
- [NDI](#ndi)
- [SRT](#srt)
- [SRT MPEG-TS](#srt-mpeg-ts)
- [RTMP](#rtmp)
- [Shoutcast](#shoutcast)
- [WHIP](#whip)
- [WebRTC](#webrtc)
- [Servidor WHEP](#servidor-whep)
- [YouTube Live](#youtube-live)
- [RIST MPEG-TS](#rist-mpeg-ts)

**Sinks de utilidad**

Los siguientes sinks de utilidad están disponibles:

- [Sink de Stream](#sink-de-stream)
- [Sink de Descriptor de Archivo](#sink-de-descriptor-de-archivo)
- [Sink de Archivo KLV](#sink-de-archivo-klv)
- [Sink de Búfer](#sink-de-bufer)
- [Sink de Cámara Virtual](#sink-de-camara-virtual)

## Sinks de archivo

### ASF

`ASF (Advanced Systems Format)`: Un formato contenedor digital de Microsoft usado para almacenar datos multimedia, diseñado para ser independiente de la plataforma y soportar tipos de medios escalables como audio y video.

Use la clase `ASFSinkSettings` para establecer los parámetros.

#### Información del bloque

Nombre: ASFSinkBlock.

| Dirección del pin | Tipo de medio | Cantidad de pines |
| --- | :---: | :---: |
| Entrada audio | audio/x-raw | uno o más |
| | audio/mpeg | |
| | audio/x-ac3 | |
| | audio/x-alaw | |
| | audio/x-mulaw | |
| | audio/x-wma | |
| Entrada video | video/x-raw | uno o más |
| | image/jpeg | |
| | video/x-divx | |
| | video/x-msmpeg | |
| | video/mpeg | |
| | video/x-h263 | |
| | video/x-h264 | |
| | video/x-dv | |
| | video/x-huffyuv | |
| | video/x-wmv | |
| | video/x-jpc | |
| | video/x-vp8 | |
| | image/png | |

#### Pipeline de ejemplo

```mermaid
graph LR;
    UniversalSourceBlock-->WMVEncoderBlock;
    UniversalSourceBlock-->WMAEncoderBlock;
    WMVEncoderBlock-->ASFSinkBlock;
    WMAEncoderBlock-->ASFSinkBlock;
```

#### Código de ejemplo

```csharp
var pipeline = new MediaBlocksPipeline();

var filename = "test.mp4";
var fileSource = new UniversalSourceBlock(await UniversalSourceSettings.CreateAsync(filename));

// Bloque codificador de audio
var audioEncoderBlock = new WMAEncoderBlock(new WMAEncoderSettings());
pipeline.Connect(fileSource.AudioOutput, audioEncoderBlock.Input);

// Bloque codificador de video
var videoEncoderBlock = new WMVEncoderBlock(new WMVEncoderSettings());
pipeline.Connect(fileSource.VideoOutput, videoEncoderBlock.Input);

// Bloque sink para archivo ASF
var sinkBlock = new ASFSinkBlock(new ASFSinkSettings(@"output.wmv"));
pipeline.Connect(audioEncoderBlock.Output, sinkBlock.CreateNewInput(MediaBlockPadMediaType.Audio));
pipeline.Connect(videoEncoderBlock.Output, sinkBlock.CreateNewInput(MediaBlockPadMediaType.Video));

await pipeline.StartAsync();
```

#### Plataformas

Windows, macOS, Linux, iOS, Android.

### AVI

AVI (Audio Video Interleave) es un formato contenedor multimedia introducido por Microsoft. Permite la reproducción simultánea de audio con video alternando segmentos de datos de audio y video.

Use la clase `AVISinkSettings` para establecer los parámetros.

#### Información del bloque

Nombre: AVISinkBlock.

| Dirección del pin | Tipo de medio | Cantidad de pines |
| --- | :---: | :---: |
| Entrada audio | audio/x-raw | uno o más |
| | audio/mpeg | |
| | audio/x-ac3 | |
| | audio/x-alaw | |
| | audio/x-mulaw | |
| Entrada video | video/x-raw | uno o más |
| | image/jpeg | |
| | video/x-divx | |
| | video/x-msmpeg | |
| | video/mpeg | |
| | video/x-h263 | |
| | video/x-h264 | |
| | video/x-dv | |
| | video/x-huffyuv | |
| | image/png | |

#### Pipeline de ejemplo

```mermaid
graph LR;
    UniversalSourceBlock-->MP3EncoderBlock;
    UniversalSourceBlock-->H264EncoderBlock;
    MP3EncoderBlock-->AVISinkBlock;
    H264EncoderBlock-->AVISinkBlock;
```

#### Código de ejemplo

```csharp
var pipeline = new MediaBlocksPipeline();

var filename = "test.mp4";
var fileSource = new UniversalSourceBlock(await UniversalSourceSettings.CreateAsync(filename));

// Configurar codificador de audio MP3
var audioEncoderBlock = new MP3EncoderBlock(new MP3EncoderSettings() { Bitrate = 192 });
pipeline.Connect(fileSource.AudioOutput, audioEncoderBlock.Input);

// Configurar codificador de video H.264
var videoEncoderBlock = new H264EncoderBlock(new OpenH264EncoderSettings());
pipeline.Connect(fileSource.VideoOutput, videoEncoderBlock.Input);

// Crear sink AVI y conectar las entradas
var sinkBlock = new AVISinkBlock(new AVISinkSettings(@"output.avi"));
pipeline.Connect(audioEncoderBlock.Output, sinkBlock.CreateNewInput(MediaBlockPadMediaType.Audio));
pipeline.Connect(videoEncoderBlock.Output, sinkBlock.CreateNewInput(MediaBlockPadMediaType.Video));

await pipeline.StartAsync();
```

#### Plataformas

Windows, macOS, Linux, iOS, Android.

### Archivo RAW

Salida universal a un archivo. Este sink se usa dentro de todos los otros sinks de nivel superior, ej. MP4Sink. Puede usarse para escribir video o audio RAW a un archivo.

#### Información del bloque

Nombre: FileSinkBlock.

| Dirección del pin | Tipo de medio | Cantidad de pines |
| --- | :---: | :---: |
| Entrada | Cualquier formato de flujo | 1 |

#### Pipeline de ejemplo

```mermaid
graph LR;
    UniversalSourceBlock-->MP3EncoderBlock;
    MP3EncoderBlock-->AVISinkBlock;
```

#### Código de ejemplo

```csharp
var pipeline = new MediaBlocksPipeline();

var filename = "test.mp3";
var fileSource = new UniversalSourceBlock(await UniversalSourceSettings.CreateAsync(filename));

// Codificar audio a MP3
var mp3EncoderBlock = new MP3EncoderBlock(new MP3EncoderSettings() { Bitrate = 192 });
pipeline.Connect(fileSource.AudioOutput, mp3EncoderBlock.Input);

// Guardar a archivo
var fileSinkBlock = new FileSinkBlock(@"output.mp3");
pipeline.Connect(mp3EncoderBlock.Output, fileSinkBlock.Input);

await pipeline.StartAsync();
```

#### Plataformas

Windows, macOS, Linux, iOS, Android.

### MKV

MKV (Matroska) es un formato contenedor de estándar abierto y gratuito, similar a MP4 y AVI pero con más flexibilidad y características avanzadas.

Use la clase `MKVSinkSettings` para establecer los parámetros.

#### Información del bloque

Nombre: MKVSinkBlock.

| Dirección del pin | Tipo de medio | Cantidad de pines |
| --- | :---: | :---: |
| Entrada audio | audio/x-raw | uno o más |
| | audio/mpeg | |
| | audio/x-ac3 | |
| | audio/x-alaw | |
| | audio/x-mulaw | |
| | audio/x-wma | |
| | audio/x-vorbis | |
| | audio/x-opus | |
| | audio/x-flac | |
| Entrada video | video/x-raw | uno o más |
| | image/jpeg | |
| | video/x-divx | |
| | video/x-msmpeg | |
| | video/mpeg | |
| | video/x-h263 | |
| | video/x-h264 | |
| | video/x-h265 | |
| | video/x-dv | |
| | video/x-huffyuv | |
| | video/x-wmv | |
| | video/x-jpc | |
| | video/x-vp8 | |
| | video/x-vp9 | |
| | video/x-theora | |
| | image/png | |

#### Pipeline de ejemplo

```mermaid
graph LR;
    UniversalSourceBlock-->VorbisEncoderBlock;
    UniversalSourceBlock-->VPXEncoderBlock;
    VorbisEncoderBlock-->MKVSinkBlock;
    VPXEncoderBlock-->MKVSinkBlock;
```

#### Código de ejemplo

```csharp
var pipeline = new MediaBlocksPipeline();

var filename = "test.mp4";
var fileSource = new UniversalSourceBlock(await UniversalSourceSettings.CreateAsync(filename));

// Codificador de audio Vorbis
var audioEncoderBlock = new VorbisEncoderBlock(new VorbisEncoderSettings() { Bitrate = 192 });
pipeline.Connect(fileSource.AudioOutput, audioEncoderBlock.Input);

// Codificador de video VP9
var videoEncoderBlock = new VPXEncoderBlock(new VP9EncoderSettings() { TargetBitrate = 2000 });
pipeline.Connect(fileSource.VideoOutput, videoEncoderBlock.Input);

// Sink MKV
var sinkBlock = new MKVSinkBlock(new MKVSinkSettings(@"output.mkv"));
pipeline.Connect(audioEncoderBlock.Output, sinkBlock.CreateNewInput(MediaBlockPadMediaType.Audio));
pipeline.Connect(videoEncoderBlock.Output, sinkBlock.CreateNewInput(MediaBlockPadMediaType.Video));

await pipeline.StartAsync();
```

#### Plataformas

Windows, macOS, Linux, iOS, Android.

### MOV

MOV (QuickTime File Format) es un formato contenedor multimedia desarrollado por Apple para almacenar video, audio y otros medios basados en tiempo. Soporta varios códecs y es ampliamente usado para contenido multimedia en plataformas Apple, y también en edición de video profesional.

Use la clase `MOVSinkSettings` para establecer los parámetros.

#### Información del bloque

Nombre: MOVSinkBlock.

| Dirección del pin | Tipo de medio | Cantidad de pines |
| --- | :---: | :---: |
| Entrada audio | audio/x-raw | uno o más |
| | audio/mpeg | |
| | audio/x-ac3 | |
| | audio/x-alaw | |
| | audio/x-mulaw | |
| | audio/AAC | |
| Entrada video | video/x-raw | uno o más |
| | image/jpeg | |
| | video/x-divx | |
| | video/x-msmpeg | |
| | video/mpeg | |
| | video/x-h263 | |
| | video/x-h264 | |
| | video/x-h265 | |
| | video/x-dv | |
| | video/x-huffyuv | |
| | image/png | |
| Entrada de subtítulos | text/x-raw | uno o más |

Las pistas de subtítulos, tanto SRT como ASS/SSA, se escriben como texto plano tx3g: los estilos ASS se descartan, los dibujos vectoriales ASS se escriben como sus comandos de dibujo y, de los subtítulos que se solapan en el tiempo, se conserva uno.

#### Pipeline de ejemplo

```mermaid
graph LR;
    UniversalSourceBlock-->AACEncoderBlock;
    UniversalSourceBlock-->H264EncoderBlock;
    AACEncoderBlock-->MOVSinkBlock;
    H264EncoderBlock-->MOVSinkBlock;
```

#### Código de ejemplo

```csharp
var pipeline = new MediaBlocksPipeline();

var filename = "test.mp4";
var fileSource = new UniversalSourceBlock(await UniversalSourceSettings.CreateAsync(filename));

// Codificador de audio AAC
var audioEncoderBlock = new AACEncoderBlock(AACEncoderBlock.GetDefaultSettings());
pipeline.Connect(fileSource.AudioOutput, audioEncoderBlock.Input);

// Codificador de video H.264
var videoEncoderBlock = new H264EncoderBlock(new OpenH264EncoderSettings());
pipeline.Connect(fileSource.VideoOutput, videoEncoderBlock.Input);

// Sink MOV
var sinkBlock = new MOVSinkBlock(new MOVSinkSettings(@"output.mov"));
pipeline.Connect(audioEncoderBlock.Output, sinkBlock.CreateNewInput(MediaBlockPadMediaType.Audio));
pipeline.Connect(videoEncoderBlock.Output, sinkBlock.CreateNewInput(MediaBlockPadMediaType.Video));

await pipeline.StartAsync();
```

#### Plataformas

Windows, macOS, Linux, iOS, Android.

### MP4

MP4 (MPEG-4 Parte 14) es un formato contenedor multimedia digital usado para almacenar video, audio y otros datos como subtítulos e imágenes. Es ampliamente usado para compartir contenido de video en línea y es compatible con una amplia gama de dispositivos y plataformas.

Use la clase `MP4SinkSettings` para establecer los parámetros.

#### Información del bloque

Nombre: MP4SinkBlock.

| Dirección del pin | Tipo de medio | Cantidad de pines |
| --- | :---: | :---: |
| Entrada audio | audio/x-raw | uno o más |
| | audio/mpeg | |
| | audio/x-ac3 | |
| | audio/x-alaw | |
| | audio/x-mulaw | |
| | audio/AAC | |
| Entrada video | video/x-raw | uno o más |
| | image/jpeg | |
| | video/x-divx | |
| | video/x-msmpeg | |
| | video/mpeg | |
| | video/x-h263 | |
| | video/x-h264 | |
| | video/x-h265 | |
| | video/x-dv | |
| | video/x-huffyuv | |
| | image/png | |
| Entrada de subtítulos | text/x-raw | uno o más |

Las pistas de subtítulos, tanto SRT como ASS/SSA, se escriben como texto plano tx3g: los estilos ASS se descartan, los dibujos vectoriales ASS se escriben como sus comandos de dibujo y, de los subtítulos que se solapan en el tiempo, se conserva uno.

#### Pipeline de ejemplo

```mermaid
graph LR;
    UniversalSourceBlock-->AACEncoderBlock;
    UniversalSourceBlock-->H264EncoderBlock;
    AACEncoderBlock-->MP4SinkBlock;
    H264EncoderBlock-->MP4SinkBlock;
```

#### Código de ejemplo

```csharp
var pipeline = new MediaBlocksPipeline();

var filename = "test.mp4";
var fileSource = new UniversalSourceBlock(await UniversalSourceSettings.CreateAsync(filename));

// Codificador de audio AAC
var audioEncoderBlock = new AACEncoderBlock(AACEncoderBlock.GetDefaultSettings());
pipeline.Connect(fileSource.AudioOutput, audioEncoderBlock.Input);

// Codificador de video H.264
var videoEncoderBlock = new H264EncoderBlock(new OpenH264EncoderSettings());
pipeline.Connect(fileSource.VideoOutput, videoEncoderBlock.Input);

// Sink MP4
var sinkBlock = new MP4SinkBlock(new MP4SinkSettings(@"output.mp4"));
pipeline.Connect(audioEncoderBlock.Output, sinkBlock.CreateNewInput(MediaBlockPadMediaType.Audio));
pipeline.Connect(videoEncoderBlock.Output, sinkBlock.CreateNewInput(MediaBlockPadMediaType.Video));

await pipeline.StartAsync();
```

Para grabar una cámara mientras se muestra en pantalla, la página [Vista previa de webcam y grabación MP4](../GettingStarted/camera-to-mp4.md) divide el video con un `TeeBlock` y lo codifica con `MP4OutputBlock`.

#### Plataformas

Windows, macOS, Linux, iOS, Android.

### MPEG-PS

MPEG-PS (MPEG Program Stream) es un formato contenedor para multiplexar audio, video y otros datos digitales. Está diseñado para medios razonablemente confiables, como DVDs, CD-ROMs y otros medios de disco.

Construya con `new MPEGPSSinkBlock(string filename)` — el bloque solo expone un constructor con nombre de archivo; no existe una clase de configuración separada.

#### Información del bloque

Nombre: MPEGPSSinkBlock.

| Dirección del pin | Tipo de medio | Cantidad de pines |
| --- | :---: | :---: |
| Entrada audio | audio/x-raw | uno o más |
| | audio/mpeg | |
| | audio/x-ac3 | |
| | audio/x-alaw | |
| | audio/x-mulaw | |
| Entrada video | video/x-raw | uno o más |
| | image/jpeg | |
| | video/x-msmpeg | |
| | video/mpeg | |
| | video/x-h263 | |
| | video/x-h264 | |

#### Pipeline de ejemplo

```mermaid
graph LR;
    UniversalSourceBlock-->MP2EncoderBlock;
    UniversalSourceBlock-->MPEG2EncoderBlock;
    MP2EncoderBlock-->MPEGPSSinkBlock;
    MPEG2EncoderBlock-->MPEGPSSinkBlock;
```

#### Código de ejemplo

```csharp
var pipeline = new MediaBlocksPipeline();

var filename = "test.mp4";
var fileSource = new UniversalSourceBlock(await UniversalSourceSettings.CreateAsync(filename));

// Codificador de audio MP2
var audioEncoderBlock = new MP2EncoderBlock(new MP2EncoderSettings() { Bitrate = 192 });
pipeline.Connect(fileSource.AudioOutput, audioEncoderBlock.Input);

// Codificador de video MPEG-2
var videoEncoderBlock = new MPEG2EncoderBlock(new MPEG2VideoEncoderSettings());
pipeline.Connect(fileSource.VideoOutput, videoEncoderBlock.Input);

// Sink MPEG-PS
var sinkBlock = new MPEGPSSinkBlock(@"output.mpg");
pipeline.Connect(audioEncoderBlock.Output, sinkBlock.CreateNewInput(MediaBlockPadMediaType.Audio));
pipeline.Connect(videoEncoderBlock.Output, sinkBlock.CreateNewInput(MediaBlockPadMediaType.Video));

await pipeline.StartAsync();
```

#### Plataformas

Windows, macOS, Linux, iOS, Android.

### MPEG-TS

MPEG-TS (MPEG Transport Stream) es un formato contenedor digital estándar para transmisión y almacenamiento de audio, video y datos del Protocolo de Información de Programa y Sistema (PSIP). Se usa en sistemas de transmisión como DVB, ATSC e IPTV.

Use la clase `MPEGTSSinkSettings` para establecer los parámetros.

Establezca `SCTE35PID` en un PID de 0x50 a 0x1FFE para escribir un flujo SCTE-35: las secciones de empalme leídas por un `MPEGTSDemuxBlock` con `EnableSCTE35` pasan a la salida, e `InsertSpliceOut` / `InsertSpliceIn` añaden las suyas. Consulte [Eventos de empalme SCTE-35](../Guides/scte35-splice-events-mpegts-csharp.md).

#### Información del bloque

Nombre: MPEGTSSinkBlock.

| Dirección del pin | Tipo de medio | Cantidad de pines |
| --- | :---: | :---: |
| Entrada audio | audio/x-raw | uno o más |
| | audio/mpeg | |
| | audio/x-ac3 | |
| | audio/x-alaw | |
| | audio/x-mulaw | |
| | audio/AAC | |
| Entrada video | video/x-raw | uno o más |
| | image/jpeg | |
| | video/x-msmpeg | |
| | video/mpeg | |
| | video/x-h263 | |
| | video/x-h264 | |
| | video/x-h265 | |

#### Pipeline de ejemplo

```mermaid
graph LR;
    UniversalSourceBlock-->AACEncoderBlock;
    UniversalSourceBlock-->H264EncoderBlock;
    AACEncoderBlock-->MPEGTSSinkBlock;
    H264EncoderBlock-->MPEGTSSinkBlock;
```

#### Código de ejemplo

```csharp
var pipeline = new MediaBlocksPipeline();

var filename = "test.mp4";
var fileSource = new UniversalSourceBlock(await UniversalSourceSettings.CreateAsync(filename));

// Codificador de audio AAC
var audioEncoderBlock = new AACEncoderBlock(AACEncoderBlock.GetDefaultSettings());
pipeline.Connect(fileSource.AudioOutput, audioEncoderBlock.Input);

// Codificador de video H.264
var videoEncoderBlock = new H264EncoderBlock(new OpenH264EncoderSettings());
pipeline.Connect(fileSource.VideoOutput, videoEncoderBlock.Input);

// Sink MPEG-TS
var sinkBlock = new MPEGTSSinkBlock(new MPEGTSSinkSettings(@"output.ts"));
pipeline.Connect(audioEncoderBlock.Output, sinkBlock.CreateNewInput(MediaBlockPadMediaType.Audio));
pipeline.Connect(videoEncoderBlock.Output, sinkBlock.CreateNewInput(MediaBlockPadMediaType.Video));

await pipeline.StartAsync();
```

#### Plataformas

Windows, macOS, Linux, iOS, Android.

### MXF

MXF (Material Exchange Format) es un formato contenedor para video y audio digital profesional, desarrollado para abordar problemas como intercambio de archivos, interoperabilidad y para mejorar el flujo de trabajo entre casas de producción y proveedores de contenido/equipos.

Use la clase `MXFSinkSettings` para establecer los parámetros.

#### Información del bloque

Nombre: MXFSinkBlock.

| Dirección del pin | Tipo de medio | Cantidad de pines |
| --- | :---: | :---: |
| Entrada audio | audio/x-raw | uno o más |
| | audio/mpeg | |
| | audio/x-ac3 | |
| | audio/x-alaw | |
| | audio/x-mulaw | |
| | audio/AAC | |
| Entrada video | video/x-raw | uno o más |
| | image/jpeg | |
| | video/x-divx | |
| | video/x-msmpeg | |
| | video/mpeg | |
| | video/x-h263 | |
| | video/x-h264 | |
| | video/x-h265 | |
| | video/x-dv | |
| | image/png | |

#### Pipeline de ejemplo

```mermaid
graph LR;
    UniversalSourceBlock-->ALAWEncoderBlock;
    UniversalSourceBlock-->H264EncoderBlock;
    ALAWEncoderBlock-->MXFSinkBlock;
    H264EncoderBlock-->MXFSinkBlock;
```

#### Código de ejemplo

```csharp
var pipeline = new MediaBlocksPipeline();

var filename = "test.mp4";
var fileSource = new UniversalSourceBlock(await UniversalSourceSettings.CreateAsync(filename));

// Bloque de audio ALAW
var audioBlock = new ALAWEncoderBlock();
pipeline.Connect(fileSource.AudioOutput, audioBlock.Input);

// Codificador de video H.264
var videoEncoderBlock = new H264EncoderBlock(new OpenH264EncoderSettings());
pipeline.Connect(fileSource.VideoOutput, videoEncoderBlock.Input);

// Sink MXF
var sinkBlock = new MXFSinkBlock(new MXFSinkSettings(@"output.mxf", MXFVideoStreamType.H264, MXFAudioStreamType.ALAW));
pipeline.Connect(audioBlock.Output, sinkBlock.CreateNewInput(MediaBlockPadMediaType.Audio));
pipeline.Connect(videoEncoderBlock.Output, sinkBlock.CreateNewInput(MediaBlockPadMediaType.Video));

await pipeline.StartAsync();
```

#### Plataformas

Windows, macOS, Linux, iOS, Android.

### OGG

OGG es un formato contenedor gratuito y abierto diseñado para transmisión eficiente y manipulación de multimedia digital de alta calidad. Es desarrollado por la Fundación Xiph.Org y soporta códecs de audio como Vorbis, Opus y FLAC, y códecs de video como Theora.

Use la clase `OGGSinkSettings` para establecer los parámetros.

#### Información del bloque

Nombre: OGGSinkBlock.

| Dirección del pin | Tipo de medio | Cantidad de pines |
| --- | :---: | :---: |
| Entrada audio | audio/x-raw | uno o más |
| | audio/x-vorbis | |
| | audio/x-flac | |
| | audio/x-speex | |
| | audio/x-celt | |
| | audio/x-opus | |
| Entrada video | video/x-raw | uno o más |
| | video/x-theora | |
| | video/x-dirac | |

#### Pipeline de ejemplo

```mermaid
graph LR;
    UniversalSourceBlock-->VorbisEncoderBlock;
    UniversalSourceBlock-->TheoraEncoderBlock;
    VorbisEncoderBlock-->OGGSinkBlock;
    TheoraEncoderBlock-->OGGSinkBlock;
```

#### Código de ejemplo

```csharp
var pipeline = new MediaBlocksPipeline();

var filename = "test.mp4";
var fileSource = new UniversalSourceBlock(await UniversalSourceSettings.CreateAsync(filename));

// Codificador de audio Vorbis
var audioEncoderBlock = new VorbisEncoderBlock(new VorbisEncoderSettings() { Bitrate = 192 });
pipeline.Connect(fileSource.AudioOutput, audioEncoderBlock.Input);

// Codificador de video Theora
var videoEncoderBlock = new TheoraEncoderBlock(new TheoraEncoderSettings());
pipeline.Connect(fileSource.VideoOutput, videoEncoderBlock.Input);

// Sink OGG
var sinkBlock = new OGGSinkBlock(new OGGSinkSettings(@"output.ogg"));
pipeline.Connect(audioEncoderBlock.Output, sinkBlock.CreateNewInput(MediaBlockPadMediaType.Audio));
pipeline.Connect(videoEncoderBlock.Output, sinkBlock.CreateNewInput(MediaBlockPadMediaType.Video));

await pipeline.StartAsync();
```

#### Plataformas

Windows, macOS, Linux, iOS, Android.

### WAV

WAV (Waveform Audio File Format) es un estándar de formato de archivo de audio desarrollado por IBM y Microsoft para almacenar flujos de bits de audio en PCs. Es el formato principal usado en sistemas Windows para audio crudo y típicamente sin comprimir.

El sink recibe su destino como argumento filename o como un objeto `WAVSinkSettings`, que es también la forma que lleva un documento de pipeline guardado. Acepta audio crudo en cualquier formato de muestras, número de canales y disposición; el audio no intercalado se convierte a intercalado. El archivo WAV conserva el formato de muestras de la entrada cuando WAV lo admite; los demás formatos crudos se convierten al más cercano que WAV acepta. Para grabar en otro formato de muestras, frecuencia de muestreo o número de canales, ponga un `AudioResamplerBlock` con `AudioResamplerSettings(format, sampleRate, channels)` delante del sink.

#### Información del bloque

Nombre: WAVSinkBlock.

| Dirección del pin | Tipo de medio | Cantidad de pines |
| --- | :---: | :---: |
| Entrada audio | audio/x-raw | uno |

#### Pipeline de ejemplo

```mermaid
graph LR;
    UniversalSourceBlock-->AudioConverterBlock;
    AudioConverterBlock-->WAVSinkBlock;
```

### Código de ejemplo

```csharp
var pipeline = new MediaBlocksPipeline();

var filename = "test.mp3";
var fileSource = new UniversalSourceBlock(await UniversalSourceSettings.CreateAsync(filename));

// Conversión de audio a PCM para el sink WAV
var audioBlock = new AudioConverterBlock();
pipeline.Connect(fileSource.AudioOutput, audioBlock.Input);

// Sink WAV
var sinkBlock = new WAVSinkBlock(@"output.wav");
pipeline.Connect(audioBlock.Output, sinkBlock.Input);

await pipeline.StartAsync();
```

#### Plataformas

Windows, macOS, Linux, iOS, Android.

### WebM

WebM es un formato de archivo de medios abierto, libre de regalías, diseñado para la web. WebM define la estructura del contenedor de archivo, formatos de video y audio. Los archivos WebM consisten en flujos de video comprimidos con los códecs de video VP8 o VP9 y flujos de audio comprimidos con los códecs de audio Vorbis u Opus.

Use la clase `WebMSinkSettings` para establecer los parámetros.

#### Información del bloque

Nombre: WebMSinkBlock.

| Dirección del pin | Tipo de medio | Cantidad de pines |
| --- | :---: | :---: |
| Entrada audio | audio/x-raw | uno o más |
| | audio/x-vorbis | |
| | audio/x-opus | |
| Entrada video | video/x-raw | uno o más |
| | video/x-vp8 | |
| | video/x-vp9 | |

#### Pipeline de ejemplo

```mermaid
graph LR;
    UniversalSourceBlock-->VorbisEncoderBlock;
    UniversalSourceBlock-->VPXEncoderBlock;
    VorbisEncoderBlock-->WebMSinkBlock;
    VPXEncoderBlock-->WebMSinkBlock;
```

#### Código de ejemplo

```csharp
var pipeline = new MediaBlocksPipeline();

var filename = "test.mp4";
var fileSource = new UniversalSourceBlock(await UniversalSourceSettings.CreateAsync(filename));

// Codificador de audio Vorbis
var audioEncoderBlock = new VorbisEncoderBlock(new VorbisEncoderSettings() { Bitrate = 192 });
pipeline.Connect(fileSource.AudioOutput, audioEncoderBlock.Input);

// Codificador de video VP9
var videoEncoderBlock = new VPXEncoderBlock(new VP9EncoderSettings());
pipeline.Connect(fileSource.VideoOutput, videoEncoderBlock.Input);

// Sink WebM
var sinkBlock = new WebMSinkBlock(new WebMSinkSettings(@"output.webm"));
pipeline.Connect(audioEncoderBlock.Output, sinkBlock.CreateNewInput(MediaBlockPadMediaType.Audio));
pipeline.Connect(videoEncoderBlock.Output, sinkBlock.CreateNewInput(MediaBlockPadMediaType.Video));

await pipeline.StartAsync();
```

#### Plataformas

Windows, macOS, Linux, iOS, Android.

## Sinks de transmisión en red

### RTMP

`RTMP (Real-Time Messaging Protocol)`: Desarrollado por Adobe, RTMP es un protocolo usado para transmitir audio, video y datos a través de Internet, optimizado para transmisión de alto rendimiento. Permite comunicación eficiente y de baja latencia, comúnmente usado en transmisiones en vivo como eventos deportivos y conciertos.

Use la clase `RTMPSinkSettings` para establecer los parámetros.

#### Información del bloque

Nombre: RTMPSinkBlock.

| Dirección del pin | Tipo de medio | Cantidad de pines |
| --- |:------------:|:-----------:|
| Entrada audio | audio/mpeg [1,2,4] | uno |
| | audio/x-adpcm | |
| | PCM [U8, S16LE] | |
| | audio/x-speex | |
| | audio/x-mulaw | |
| | audio/x-alaw | |
| | audio/x-nellymoser | |
| Entrada video | video/x-h264 | uno |

#### Pipeline de ejemplo

```mermaid
graph LR;
    VirtualVideoSourceBlock-->H264EncoderBlock;
    VirtualAudioSourceBlock-->AACEncoderBlock;
    H264EncoderBlock-->RTMPSinkBlock;
    AACEncoderBlock-->RTMPSinkBlock;
```

#### Código de ejemplo

```csharp
// Pipeline
var pipeline = new MediaBlocksPipeline();

// Fuentes de video y audio
var virtualVideoSource = new VirtualVideoSourceSettings
{
    Width = 1280,
    Height = 720,
    FrameRate = VideoFrameRate.FPS_25,
};

var videoSource = new VirtualVideoSourceBlock(virtualVideoSource);

var virtualAudioSource = new VirtualAudioSourceSettings
{
     Channels = 2,
     SampleRate = 44100,
};

var audioSource = new VirtualAudioSourceBlock(virtualAudioSource);

// Codificadores H264/AAC
var h264Encoder = new H264EncoderBlock(new OpenH264EncoderSettings());
var aacEncoder = new AACEncoderBlock();

pipeline.Connect(videoSource.Output, h264Encoder.Input);
pipeline.Connect(audioSource.Output, aacEncoder.Input);

// Sink RTMP
var sink = new RTMPSinkBlock(new RTMPSinkSettings());
pipeline.Connect(h264Encoder.Output, sink.CreateNewInput(MediaBlockPadMediaType.Video));
pipeline.Connect(aacEncoder.Output, sink.CreateNewInput(MediaBlockPadMediaType.Audio));

// Iniciar
await pipeline.StartAsync();
```

#### Plataformas

Windows, macOS, Linux, iOS, Android.

### Facebook Live

Facebook Live es una función que permite transmisión en vivo de video en Facebook. La transmisión en vivo puede publicarse en perfiles personales, páginas o grupos.

Use la clase `FacebookLiveSinkSettings` para establecer los parámetros.

#### Información del bloque

Nombre: FacebookLiveSinkBlock.

| Dirección del pin | Tipo de medio | Cantidad de pines |
| --- |:------------:|:-----------:|
| Entrada audio | audio/mpeg [1,2,4] | uno |
| | audio/x-adpcm | |
| | PCM [U8, S16LE] | |
| | audio/x-speex | |
| | audio/x-mulaw | |
| | audio/x-alaw | |
| | audio/x-nellymoser | |
| Entrada video | video/x-h264 | uno |

#### Pipeline de ejemplo

```mermaid
graph LR;
    VirtualVideoSourceBlock-->H264EncoderBlock;
    VirtualAudioSourceBlock-->AACEncoderBlock;
    H264EncoderBlock-->FacebookLiveSinkBlock;
    AACEncoderBlock-->FacebookLiveSinkBlock;
```

#### Código de ejemplo

```csharp
// Pipeline
var pipeline = new MediaBlocksPipeline();

// Fuentes de video y audio
var virtualVideoSource = new VirtualVideoSourceSettings
{
    Width = 1280,
    Height = 720,
    FrameRate = VideoFrameRate.FPS_25,
};

var videoSource = new VirtualVideoSourceBlock(virtualVideoSource);

var virtualAudioSource = new VirtualAudioSourceSettings
{
     Channels = 2,
     SampleRate = 44100,
};

var audioSource = new VirtualAudioSourceBlock(virtualAudioSource);

// Codificadores H264/AAC
var h264Encoder = new H264EncoderBlock(new OpenH264EncoderSettings());
var aacEncoder = new AACEncoderBlock();

pipeline.Connect(videoSource.Output, h264Encoder.Input);
pipeline.Connect(audioSource.Output, aacEncoder.Input);

// Sink de Facebook Live — FacebookLiveSinkSettings recibe la CLAVE de stream, no una URL; el certificado de ingesta se valida de forma predeterminada (TLSValidationFlags = RTMPTLSCertificateFlags.NONE la desactiva).
var sink = new FacebookLiveSinkBlock(new FacebookLiveSinkSettings("tu_clave_de_stream"));
pipeline.Connect(h264Encoder.Output, sink.CreateNewInput(MediaBlockPadMediaType.Video));
pipeline.Connect(aacEncoder.Output, sink.CreateNewInput(MediaBlockPadMediaType.Audio));

// Iniciar
await pipeline.StartAsync();
```

#### Plataformas

Windows, macOS, Linux, iOS, Android.

### HLS

HLS (HTTP Live Streaming) es un protocolo de comunicaciones de transmisión adaptativa basado en HTTP desarrollado por Apple. Permite transmisión de tasa de bits adaptativa dividiendo el flujo en una secuencia de pequeños segmentos de archivo basados en HTTP.

El sink HLS soporta múltiples implementaciones:
- **hlssink3** (recomendado): Última implementación con segmentos MPEG-TS y características avanzadas
- **hlsmultivariantsink**: Transmisión adaptativa multi-bitrate con generación automática de lista de reproducción maestra
- **hlscmafsink**: Segmentos CMAF/fMP4 para mejor compatibilidad con reproductores modernos
- **hlssink2** (legacy): Implementación original con segmentos MPEG-TS

Use la clase `HLSSinkSettings` para configurar los parámetros. El sink selecciona automáticamente la mejor implementación disponible por defecto.

#### Información del bloque

Nombre: HLSSinkBlock.

| Dirección del pin | Tipo de medio | Cantidad de pines |
| --- | :---: | :---: |
| Entrada audio | audio/mpeg | uno o más |
| | audio/x-ac3 | |
| | audio/x-alaw | |
| | audio/x-mulaw | |
| | audio/AAC | |
| Entrada video | video/x-raw | uno o más |
| | image/jpeg | |
| | video/x-msmpeg | |
| | video/mpeg | |
| | video/x-h263 | |
| | video/x-h264 | |
| | video/x-h265 | |

#### Pipeline de ejemplo

```mermaid
graph LR;
    UniversalSourceBlock-->AACEncoderBlock;
    UniversalSourceBlock-->H264EncoderBlock;
    AACEncoderBlock-->HLSSinkBlock;
    H264EncoderBlock-->HLSSinkBlock;
```

#### Código de ejemplo

##### Transmisión HLS básica (modo Auto)

```csharp
var pipeline = new MediaBlocksPipeline();

var filename = "test.mp4";
var fileSource = new UniversalSourceBlock(await UniversalSourceSettings.CreateAsync(filename));

var audioEncoderBlock = new AACEncoderBlock(AACEncoderBlock.GetDefaultSettings());
pipeline.Connect(fileSource.AudioOutput, audioEncoderBlock.Input);

var videoEncoderBlock = new H264EncoderBlock(new OpenH264EncoderSettings { Bitrate = 3000 });
pipeline.Connect(fileSource.VideoOutput, videoEncoderBlock.Input);

// Configurar sink HLS con selección automática (prefiere hlssink3)
var hlsSettings = new HLSSinkSettings()
{
    Location = @"c:\inetpub\wwwroot\hls\segment_%05d.ts",
    PlaylistLocation = @"c:\inetpub\wwwroot\hls\playlist.m3u8",
    PlaylistRoot = "http://localhost/hls/",
    TargetDuration = TimeSpan.FromSeconds(6),
    PlaylistLength = 5,
    MaxFiles = 10,
    PlaylistType = HLSPlaylistType.Event,
    Custom_HTTP_Server_Enabled = true,
    Custom_HTTP_Server_Port = 8080
};

var sinkBlock = new HLSSinkBlock(hlsSettings);

pipeline.Connect(audioEncoderBlock.Output, sinkBlock.CreateNewInput(MediaBlockPadMediaType.Audio));
pipeline.Connect(videoEncoderBlock.Output, sinkBlock.CreateNewInput(MediaBlockPadMediaType.Video));

await pipeline.StartAsync();
```

##### Streaming CMAF/fMP4 (mejor compatibilidad)

```csharp
// Configurar el sink HLS con segmentos CMAF/fMP4
var hlsSettings = new HLSSinkSettings()
{
    SinkType = HLSSinkType.HlsCmafSink,
    Location = @"c:\inetpub\wwwroot\hls\segment_%05d.m4s",
    InitLocation = @"c:\inetpub\wwwroot\hls\init_%03d.mp4",
    PlaylistLocation = @"c:\inetpub\wwwroot\hls\playlist.m3u8",
    TargetDuration = TimeSpan.FromSeconds(6),
    PlaylistType = HLSPlaylistType.Event,
    EnableProgramDateTime = true,
    Sync = true  // Necesario para streaming en vivo con CMAF
};

var sinkBlock = new HLSSinkBlock(hlsSettings);

// hlscmafsink acepta un único stream: conecte una entrada de video o una de audio, no ambas
pipeline.Connect(videoEncoderBlock.Output, sinkBlock.CreateNewInput(MediaBlockPadMediaType.Video));
```

##### Streaming VOD (vídeo bajo demanda)

```csharp
// Configurar el sink HLS para VOD
var hlsSettings = new HLSSinkSettings()
{
    SinkType = HLSSinkType.HlsSink3,
    Location = @"c:\videos\hls\segment_%05d.ts",
    PlaylistLocation = @"c:\videos\hls\playlist.m3u8",
    TargetDuration = TimeSpan.FromSeconds(10),
    PlaylistType = HLSPlaylistType.Vod,  // Modo VOD
    EnableEndlist = true,  // Añade la etiqueta #EXT-X-ENDLIST
    PlaylistLength = 0  // Mantener todos los segmentos para VOD
};

var sinkBlock = new HLSSinkBlock(hlsSettings);
// Conecte los streams como en el ejemplo básico
```

##### Archivo multimedia único (playlist con rangos de bytes)

Para VOD y almacenamiento en archivo, `SingleMediaFile` escribe todos los segmentos en un único archivo multimedia y la playlist los direcciona con desplazamientos `#EXT-X-BYTERANGE`, en lugar de escribir un archivo de segmento por fragmento. `Location` no se utiliza en este modo y `MaxFiles` no puede eliminar el archivo de respaldo.

```csharp
var hlsSettings = new HLSSinkSettings()
{
    SinkType = HLSSinkType.HlsSink3,
    SingleMediaFile = @"c:\videos\hls\archive.ts",  // todos los segmentos en un solo archivo
    PlaylistLocation = @"c:\videos\hls\playlist.m3u8",
    TargetDuration = TimeSpan.FromSeconds(10),
    PlaylistType = HLSPlaylistType.Vod,
    EnableEndlist = true,
    PlaylistLength = 0
};

var sinkBlock = new HLSSinkBlock(hlsSettings);
// Conecte los streams como en el ejemplo básico
```

Con `HLSSinkType.HlsCmafSink` el segmento de init y los fragmentos comparten un único archivo `.mp4`, y la playlist incluye el rango de bytes del propio segmento de init en `#EXT-X-MAP`; `InitLocation` no se utiliza.

La playlist hace referencia al archivo multimedia por su nombre, por lo que el archivo debe ser accesible desde la URL de la playlist: manténgalo en la misma carpeta que la playlist o defina `PlaylistRoot`.

!!! warning "El servidor HTTP debe admitir rangos de bytes"
    Un reproductor que lee una playlist con rangos de bytes solicita al servidor los desplazamientos indicados en `#EXT-X-BYTERANGE`, por lo que el servidor debe responder con `206 Partial Content` y ese fragmento, en lugar del archivo completo. El servidor integrado (`Custom_HTTP_Server_Enabled`) respeta `Range`; cualquier otro servidor debe hacer lo mismo.

`SingleMediaFile` se aplica a `HlsSink3` y `HlsCmafSink`. Definirlo en otro tipo de sink hace fallar el arranque con un error en lugar de escribir silenciosamente salida segmentada, y lo mismo ocurre con un runtime de GStreamer anterior a 1.24.

##### Streaming adaptativo multi-variante (playlist maestra)

Cada entrada se añade con una variante (`HLSVariantStream`: URI de la playlist de medios y ancho de banda en bits por segundo) o una renditión alternativa (`HLSAlternateRendition`). Las URI son relativas a la playlist maestra; cada playlist de medios y sus segmentos se escriben en la carpeta que indica su URI, por lo que cada variante y renditión necesita su propia carpeta, y `Location` no se utiliza.

```csharp
// Dividir el video en dos renditiones de distinto tamaño y bitrate
var tee = new TeeBlock(2, MediaBlockPadMediaType.Video);
pipeline.Connect(fileSource.VideoOutput, tee.Input);

var resizeHi = new VideoResizeBlock(1280, 720);
var resizeLo = new VideoResizeBlock(640, 360);
pipeline.Connect(tee.Outputs[0], resizeHi.Input);
pipeline.Connect(tee.Outputs[1], resizeLo.Input);

var encoderHi = new H264EncoderBlock(new OpenH264EncoderSettings { Bitrate = 3000 });
var encoderLo = new H264EncoderBlock(new OpenH264EncoderSettings { Bitrate = 800 });
pipeline.Connect(resizeHi.Output, encoderHi.Input);
pipeline.Connect(resizeLo.Output, encoderLo.Input);

var hlsSettings = new HLSSinkSettings()
{
    SinkType = HLSSinkType.HlsMultivariantSink,
    MultivariantMuxerType = HLSMultivariantMuxerType.Cmaf,
    PlaylistLocation = @"c:\inetpub\wwwroot\hls\master.m3u8",
    TargetDuration = TimeSpan.FromSeconds(6)
};

var sinkBlock = new HLSSinkBlock(hlsSettings);

// Dos variantes de video que se reproducen con el grupo de audio "aac"
pipeline.Connect(encoderHi.Output, sinkBlock.CreateNewInput(MediaBlockPadMediaType.Video,
    new HLSVariantStream("hi/video.m3u8", 3000000) { AudioGroupId = "aac" }));
pipeline.Connect(encoderLo.Output, sinkBlock.CreateNewInput(MediaBlockPadMediaType.Video,
    new HLSVariantStream("lo/video.m3u8", 800000) { AudioGroupId = "aac" }));

// Audio como renditión alternativa del grupo "aac"
pipeline.Connect(audioEncoderBlock.Output, sinkBlock.CreateNewInput(MediaBlockPadMediaType.Audio,
    new HLSAlternateRendition("audio/audio.m3u8", "aac", "English") { Language = "en", Default = true }));
```

Con `MultivariantMuxerType = HLSMultivariantMuxerType.MpegTs`, una entrada de video y una de audio añadidas con la misma URI de variante se multiplexan en un único stream MPEG-TS. Con CMAF cada variante y renditión lleva un único stream, por lo que el audio va en una renditión alternativa.

#### Características del sink HLS

##### Tipos de sink

- **Auto** (predeterminado): selecciona automáticamente la mejor implementación disponible (hlssink3, con hlssink2 como alternativa)
- **HlsSink3**: implementación más reciente con segmentos MPEG-TS, soporta tipos de playlist, program date time y funciones mejoradas
- **HlsMultivariantSink**: streaming adaptativo multi-bitrate con generación automática de playlist maestra para múltiples variantes de calidad; cada entrada necesita un `HLSVariantStream` o un `HLSAlternateRendition`
- **HlsCmafSink**: segmentos CMAF/fMP4 para mejor compatibilidad con navegadores y reproductores modernos; acepta un único stream (una entrada de video o una de audio)
- **HlsSink2**: implementación heredada para compatibilidad hacia atrás

Cualquier tipo distinto de Auto hace fallar el inicio si su elemento no está disponible en el runtime; solo Auto recurre a una alternativa.

##### Tipos de playlist

- **Unspecified**: streaming en vivo sin etiqueta explícita de tipo de playlist
- **Event**: playlist tipo evento en la que los segmentos no se eliminan. Se añade #EXT-X-ENDLIST al final
- **Vod**: playlist Video on Demand. Se comporta como Event pero establece #EXT-X-PLAYLIST-TYPE:VOD al finalizar

##### Propiedades clave

| Propiedad | Descripción | Soporte por sink |
|----------|-------------|------------------|
| `SinkType` | Implementación de sink (Auto, HlsSink2, HlsSink3, HlsCmafSink, HlsMultivariantSink) | Todos |
| `MultivariantMuxerType` | Contenedor de los segmentos (Cmaf, MpegTs) | HlsMultivariantSink |
| `Location` | Patrón del archivo de segmento (p. ej., segment_%05d.ts o .m4s) | Todos excepto HlsMultivariantSink |
| `InitLocation` | Patrón del segmento de init para CMAF (p. ej., init_%03d.mp4) | HlsCmafSink |
| `SingleMediaFile` | Un archivo multimedia que contiene todos los segmentos, direccionado por rangos de bytes en la playlist (vacío = un archivo por segmento) | HlsSink3, HlsCmafSink |
| `PlaylistLocation` | Ruta del archivo de playlist de salida (.m3u8; la playlist maestra en multivariante) | Todos |
| `PlaylistRoot` | URL base para los segmentos en la playlist; null (el valor predeterminado) los lista por nombre de archivo, relativos a la playlist | Todos excepto HlsMultivariantSink |
| `TargetDuration` | Duración objetivo del segmento (TimeSpan) | Todos |
| `PlaylistLength` | Número de segmentos en la playlist (0 = sin límite) | Todos |
| `MaxFiles` | Máximo de archivos conservados en disco | Todos |
| `PlaylistType` | Tipo de playlist (Unspecified, Event, Vod) | HlsSink3, HlsCmafSink, HlsMultivariantSink |
| `EnableProgramDateTime` | Añade etiquetas #EXT-X-PROGRAM-DATE-TIME | HlsSink3, HlsCmafSink |
| `EnableEndlist` | Añade #EXT-X-ENDLIST al final | HlsSink3, HlsCmafSink |
| `IFramesOnly` | Crea playlist de solo I-frames | HlsSink3 |
| `Sync` | Sincroniza con el reloj (necesario para CMAF en vivo) | HlsCmafSink |
| `Latency` | Latencia (TimeSpan) | HlsCmafSink |
| `SendKeyframeRequests` | Solicita keyframes al codificador | HlsSink2, HlsSink3 |

#### Plataformas

Windows, macOS, Linux, iOS, Android.

### MJPEG sobre HTTP

HTTP MJPEG (Motion JPEG) Live es un formato de transmisión de video donde cada fotograma de video se comprime por separado como una imagen JPEG y se transmite sobre HTTP. Es ampliamente usado en cámaras IP y webcams debido a su simplicidad, aunque es menos eficiente que los códecs modernos.

Construya con `new HTTPMJPEGLiveSinkBlock(int port)` — el bloque solo expone un constructor con puerto; la ruta de URL es fija (`http://<host>:<puerto>/`). No existe una clase de configuración separada.

#### Información del bloque

Nombre: HTTPMJPEGLiveSinkBlock.

| Dirección del pin | Tipo de medio | Cantidad de pines |
| --- | :---: | :---: |
| Entrada video | video/x-raw | uno |
| | image/jpeg | |

#### Pipeline de ejemplo

```mermaid
graph LR;
    VirtualVideoSourceBlock-->MJPEGEncoderBlock;
    MJPEGEncoderBlock-->HTTPMJPEGLiveSinkBlock;
```

#### Código de ejemplo

```csharp
var pipeline = new MediaBlocksPipeline();

// Crear fuente de video virtual
var virtualVideoSource = new VirtualVideoSourceSettings
{
    Width = 1280,
    Height = 720,
    FrameRate = VideoFrameRate.FPS_30,
};

var videoSource = new VirtualVideoSourceBlock(virtualVideoSource);

// Codificador MJPEG
var mjpegEncoder = new MJPEGEncoderBlock(new MJPEGEncoderSettings { Quality = 80 });
pipeline.Connect(videoSource.Output, mjpegEncoder.Input);

// Servidor HTTP MJPEG (solo puerto — escucha en http://<host>:8080/)
var sink = new HTTPMJPEGLiveSinkBlock(8080);
pipeline.Connect(mjpegEncoder.Output, sink.Input);

// Iniciar
await pipeline.StartAsync();

Console.WriteLine("Flujo MJPEG disponible en http://localhost:8080/stream");
Console.WriteLine("Presione cualquier tecla para detener...");
Console.ReadKey();
```

### Plataformas

Windows, macOS, Linux, iOS, Android.

### NDI

NDI (Network Device Interface) es un estándar de transporte de video libre de regalías desarrollado por NewTek que permite que productos compatibles con video se comuniquen, entreguen y reciban video de calidad de transmisión de manera de alta calidad y baja latencia a través de redes Ethernet estándar.

Use la clase `NDISinkSettings` para establecer los parámetros.

#### Información del bloque

Nombre: NDISinkBlock.

| Dirección del pin | Tipo de medio | Cantidad de pines |
| --- | :---: | :---: |
| Entrada audio | audio/x-raw | uno |
| Entrada video | video/x-raw | uno |

#### Pipeline de ejemplo

```mermaid
graph LR;
    UniversalSourceBlock-->NDISinkBlock;
```

#### Código de ejemplo

```csharp
var pipeline = new MediaBlocksPipeline();

var filename = "test.mp4";
var fileSource = new UniversalSourceBlock(await UniversalSourceSettings.CreateAsync(filename));

var sinkBlock = new NDISinkBlock(new NDISinkSettings("Mi Flujo NDI"));
// NDISinkBlock expone pads dinámicos vía CreateNewInput — sin propiedades fijas AudioInput/VideoInput.
pipeline.Connect(fileSource.AudioOutput, sinkBlock.CreateNewInput(MediaBlockPadMediaType.Audio));
pipeline.Connect(fileSource.VideoOutput, sinkBlock.CreateNewInput(MediaBlockPadMediaType.Video));

await pipeline.StartAsync();
```

#### Plataformas

Windows (x86, x64), macOS, Linux. No disponible en un proceso nativo de Windows ARM64 (`IsAvailable()` devuelve `false`); una compilación x64 ejecuta NDI en Windows on Arm mediante emulación.

### SRT

SRT (Secure Reliable Transport) es un protocolo de transporte de video de código abierto que permite la entrega de video de alta calidad, seguro y de baja latencia a través de redes impredecibles como el internet público. Fue desarrollado por Haivision.

Use la clase `SRTSinkSettings` para establecer los parámetros.

#### Información del bloque

Nombre: SRTSinkBlock.

| Dirección del pin | Tipo de medio | Cantidad de pines |
| --- | :---: | :---: |
| Entrada | Cualquier formato de flujo | 1 |

#### Pipeline de ejemplo

```mermaid
graph LR;
    UniversalSourceBlock-->AACEncoderBlock;
    UniversalSourceBlock-->H264EncoderBlock;
    AACEncoderBlock-->MPEGTSSinkBlock;
    H264EncoderBlock-->MPEGTSSinkBlock;
    MPEGTSSinkBlock-->SRTSinkBlock;
```

#### Código de ejemplo

```csharp
var pipeline = new MediaBlocksPipeline();

var filename = "test.mp4";
var fileSource = new UniversalSourceBlock(await UniversalSourceSettings.CreateAsync(filename));

var audioEncoderBlock = new AACEncoderBlock(AACEncoderBlock.GetDefaultSettings());
pipeline.Connect(fileSource.AudioOutput, audioEncoderBlock.Input);

var videoEncoderBlock = new H264EncoderBlock(new OpenH264EncoderSettings());
pipeline.Connect(fileSource.VideoOutput, videoEncoderBlock.Input);

// SRTSinkBlock envía un único flujo ya multiplexado: codifique y multiplexe a MPEG-TS primero.
// Para prescindir del multiplexor, use SRTMPEGTSSinkBlock (abajo).
var muxer = new MPEGTSSinkBlock(new MPEGTSSinkSettings(string.Empty) { FileOutput = false });
pipeline.Connect(audioEncoderBlock.Output, muxer.CreateNewInput(MediaBlockPadMediaType.Audio));
pipeline.Connect(videoEncoderBlock.Output, muxer.CreateNewInput(MediaBlockPadMediaType.Video));

// Crear sink SRT en modo caller (conectándose a un listener).
var srtSettings = new SRTSinkSettings
{
    Uri = "srt://servidor-srt.ejemplo.com:1234",
    Mode = SRTConnectionMode.Caller,
    Latency = TimeSpan.FromMilliseconds(200),
    Passphrase = "frase-de-cifrado-opcional"
};

var srtSink = new SRTSinkBlock(srtSettings);
pipeline.Connect(muxer.Output, srtSink.Input);

await pipeline.StartAsync();
```

#### Plataformas

Windows, macOS, Linux, iOS, Android.

### SRT MPEG-TS

SRT MPEG-TS es una combinación del protocolo de transporte SRT con el formato contenedor MPEG-TS. Esto permite transporte seguro y confiable de flujos MPEG-TS sobre redes públicas, lo cual es útil para transmisión y flujos de trabajo de video profesional.

Use la clase `SRTSinkSettings` para establecer los parámetros.

Establezca `SCTE35PID` en la configuración en un PID de 0x50 a 0x1FFE para transportar marcadores publicitarios SCTE-35: `InsertSpliceOut` / `InsertSpliceIn` los añaden mientras se transmite, y las secciones de empalme leídas por un `MPEGTSDemuxBlock` con `EnableSCTE35` pasan al flujo. Consulte [Eventos de empalme SCTE-35](../Guides/scte35-splice-events-mpegts-csharp.md).

#### Información del bloque

Nombre: SRTMPEGTSSinkBlock.

| Dirección del pin | Tipo de medio | Cantidad de pines |
| --- | :---: | :---: |
| Entrada audio | audio/x-raw | uno o más |
| | audio/mpeg | |
| | audio/x-ac3 | |
| | audio/x-alaw | |
| | audio/x-mulaw | |
| | audio/AAC | |
| Entrada video | video/x-raw | uno o más |
| | image/jpeg | |
| | video/x-msmpeg | |
| | video/mpeg | |
| | video/x-h263 | |
| | video/x-h264 | |
| | video/x-h265 | |

#### Pipeline de ejemplo

```mermaid
graph LR;
    UniversalSourceBlock-->AACEncoderBlock;
    UniversalSourceBlock-->H264EncoderBlock;
    AACEncoderBlock-->SRTMPEGTSSinkBlock;
    H264EncoderBlock-->SRTMPEGTSSinkBlock;
```

#### Código de ejemplo

```csharp
var pipeline = new MediaBlocksPipeline();

var filename = "test.mp4";
var fileSource = new UniversalSourceBlock(await UniversalSourceSettings.CreateAsync(filename));

var audioEncoderBlock = new AACEncoderBlock(AACEncoderBlock.GetDefaultSettings());
pipeline.Connect(fileSource.AudioOutput, audioEncoderBlock.Input);

var videoEncoderBlock = new H264EncoderBlock(new OpenH264EncoderSettings());
pipeline.Connect(fileSource.VideoOutput, videoEncoderBlock.Input);

// Configurar sink SRT MPEG-TS
var srtMpegtsSinkSettings = new SRTSinkSettings
{
    Uri = "srt://servidor-srt.ejemplo.com:1234",
    Mode = SRTConnectionMode.Caller,
    Latency = TimeSpan.FromMilliseconds(200),
    Passphrase = "frase-de-cifrado-opcional"
};

var sinkBlock = new SRTMPEGTSSinkBlock(srtMpegtsSinkSettings);
pipeline.Connect(audioEncoderBlock.Output, sinkBlock.CreateNewInput(MediaBlockPadMediaType.Audio));
pipeline.Connect(videoEncoderBlock.Output, sinkBlock.CreateNewInput(MediaBlockPadMediaType.Video));

await pipeline.StartAsync();
```

#### Plataformas

Windows, macOS, Linux, iOS, Android.

### YouTube Live

YouTube Live es un servicio de transmisión en vivo proporcionado por YouTube. Permite a los creadores transmitir videos en vivo a su audiencia a través de la plataforma de YouTube.

Use la clase `YouTubeSinkSettings` para establecer los parámetros.

#### Información del bloque

Nombre: YouTubeSinkBlock.

| Dirección del pin | Tipo de medio | Cantidad de pines |
| --- |:------------:|:-----------:|
| Entrada audio | audio/mpeg [1,2,4] | uno |
| | audio/x-adpcm | |
| | PCM [U8, S16LE] | |
| | audio/x-speex | |
| | audio/x-mulaw | |
| | audio/x-alaw | |
| | audio/x-nellymoser | |
| Entrada video | video/x-h264 | uno |

#### Pipeline de ejemplo

```mermaid
graph LR;
    VirtualVideoSourceBlock-->H264EncoderBlock;
    VirtualAudioSourceBlock-->AACEncoderBlock;
    H264EncoderBlock-->YouTubeSinkBlock;
    AACEncoderBlock-->YouTubeSinkBlock;
```

#### Código de ejemplo

```csharp
// Pipeline
var pipeline = new MediaBlocksPipeline();

// Fuentes de video y audio
var virtualVideoSource = new VirtualVideoSourceSettings
{
    Width = 1920,
    Height = 1080,
    FrameRate = VideoFrameRate.FPS_30,
};

var videoSource = new VirtualVideoSourceBlock(virtualVideoSource);

var virtualAudioSource = new VirtualAudioSourceSettings
{
     Channels = 2,
     SampleRate = 48000,
};

var audioSource = new VirtualAudioSourceBlock(virtualAudioSource);

// Codificadores H264/AAC
var h264Settings = new OpenH264EncoderSettings
{
    Bitrate = 4000, // 4 Mbps para 1080p
    KeyframeInterval = 2 // Keyframe cada 2 segundos
};
var h264Encoder = new H264EncoderBlock(h264Settings);

var aacSettings = AACEncoderBlock.GetDefaultSettings();
var aacEncoder = new AACEncoderBlock(aacSettings);

pipeline.Connect(videoSource.Output, h264Encoder.Input);
pipeline.Connect(audioSource.Output, aacEncoder.Input);

// Sink de YouTube Live — YouTubeSinkSettings recibe la CLAVE de stream, no una URL; el certificado de ingesta se valida de forma predeterminada (TLSValidationFlags = RTMPTLSCertificateFlags.NONE la desactiva).
var sink = new YouTubeSinkBlock(new YouTubeSinkSettings("tu_clave_de_stream_youtube"));
pipeline.Connect(h264Encoder.Output, sink.CreateNewInput(MediaBlockPadMediaType.Video));
pipeline.Connect(aacEncoder.Output, sink.CreateNewInput(MediaBlockPadMediaType.Audio));

// Iniciar
await pipeline.StartAsync();
```

#### Plataformas

Windows, macOS, Linux, iOS, Android.

### Shoutcast

`Shoutcast` es un servicio para transmitir medios sobre internet a reproductores de medios, usando su propio software propietario multiplataforma. Permite que contenido de audio digital, principalmente en formato MP3 o High-Efficiency Advanced Audio Coding (HE-AAC), sea transmitido. El uso más común de Shoutcast es para crear o escuchar transmisiones de audio de Internet.

Use la clase `ShoutcastSinkSettings` para establecer los parámetros.

#### Información del bloque

Nombre: ShoutcastSinkBlock.

| Dirección del pin | Tipo de medio | Cantidad de pines |
| ------------- | :----------------: | :--------: |
| Entrada audio | audio/mpeg | uno |
| | audio/aac | |
| | audio/x-aac | |

#### Pipeline de ejemplo

```mermaid
graph LR;
    subgraph PipelinePrincipal
        direction LR
        A[Fuente de Audio ej. UniversalSourceBlock o VirtualAudioSourceBlock] --> B{Codificador de Audio Opcional ej. MP3EncoderBlock};
        B --> C[ShoutcastSinkBlock];
    end
    subgraph AlternativaSiFuenteCodificada
         A2[Fuente de Audio Codificado] --> C2[ShoutcastSinkBlock];
    end
```

#### Código de ejemplo

```csharp
// Pipeline
var pipeline = new MediaBlocksPipeline();

// Fuente de audio (ej., de un archivo con MP3/AAC o audio crudo)
var universalSource = new UniversalSourceBlock(await UniversalSourceSettings.CreateAsync("input.mp3"));
// O usar VirtualAudioSourceBlock para entrada de audio crudo en vivo:
// var audioSource = new VirtualAudioSourceBlock(new VirtualAudioSourceSettings { Channels = 2, SampleRate = 44100 });

// Opcional: Codificador de Audio (si la fuente es audio crudo o necesita re-codificación para Shoutcast)
// Ejemplo: MP3EncoderBlock si el servidor Shoutcast espera MP3
var mp3Encoder = new MP3EncoderBlock(new MP3EncoderSettings() { Bitrate = 128000 }); // Bitrate en bps
pipeline.Connect(universalSource.AudioOutput, mp3Encoder.Input);
// Si usa VirtualAudioSourceBlock: pipeline.Connect(audioSource.Output, mp3Encoder.Input);

// Sink Shoutcast
// Configurar los detalles de conexión al servidor Shoutcast/Icecast
var shoutcastSettings = new ShoutcastSinkSettings
{
    IP = "ip-servidor-shoutcast", // Nombre de host del servidor o dirección IP
    Port = 8000,                   // Puerto del servidor
    Mount = "/mountpoint",         // Punto de montaje (ej., "/stream", "/live.mp3")
    Password = "tu-contraseña",    // Contraseña de fuente para el servidor
    Protocol = ShoutProtocol.ICY,  // ShoutProtocol.ICY para Shoutcast v1/v2 (ej., icy://)
                                   // ShoutProtocol.HTTP para Icecast 2.x (ej., http://)
                                   // ShoutProtocol.XAudiocast para Shoutcast/XAudioCast más antiguos

    // Metadatos para el flujo
    StreamName = "Mi Radio Stream",
    Genre = "Varios",
    Description = "Mi increíble estación de radio por internet",
    URL = "https://mi-sitio-radio.com", // URL de página principal para su flujo (aparece en metadatos del directorio)
    Public = true,                       // Establecer a true para listar en directorios públicos (si el servidor soporta)
    Username = "source"                  // Nombre de usuario para autenticación (frecuentemente "source"; verificar configuración del servidor)
    // Otros parámetros del flujo como bitrate de audio, samplerate, canales son típicamente determinados
    // por las propiedades del flujo de audio codificado de entrada alimentado al ShoutcastSinkBlock.
};
var shoutcastSink = new ShoutcastSinkBlock(shoutcastSettings);

// Conectar salida del codificador (o salida de audio de fuente si ya está codificada y es compatible) al sink Shoutcast
pipeline.Connect(mp3Encoder.Output, shoutcastSink.Input);
// Si la fuente ya está codificada y es compatible (ej. archivo MP3 a Shoutcast MP3): 
// pipeline.Connect(universalSource.AudioOutput, shoutcastSink.Input);

// Iniciar el pipeline
await pipeline.StartAsync();

// Para propósitos de visualización, puede construir una cadena representando la conexión:
string protocolScheme = shoutcastSettings.Protocol switch
{
    ShoutProtocol.ICY => "icy",
    ShoutProtocol.HTTP => "http",
    ShoutProtocol.XAudiocast => "xaudiocast", // Nota: el esquema real podría ser http para XAudiocast
    _ => "desconocido"
};
Console.WriteLine($"Transmitiendo al servidor Shoutcast: {protocolScheme}://{shoutcastSettings.IP}:{shoutcastSettings.Port}{shoutcastSettings.Mount}");
Console.WriteLine($"URL de metadatos del flujo (para directorios): {shoutcastSettings.URL}");
Console.WriteLine("Presione cualquier tecla para detener el flujo...");
Console.ReadKey();

// Detener el pipeline (importante para desconexión elegante y limpieza de recursos)
await pipeline.StopAsync();
```

#### Plataformas

Windows, macOS, Linux, iOS, Android.

---

### DASH

El `DASHSinkBlock` crea salida MPEG-DASH (Dynamic Adaptive Streaming over HTTP) — un manifiesto MPD y segmentos de medios — compatible con cualquier reproductor DASH. Admite modos VOD (estático) y en vivo (dinámico). Se pueden conectar múltiples flujos de video y audio simultáneamente para crear manifiestos de bitrate adaptativo.

#### Información del bloque

Nombre: DASHSinkBlock.

| Dirección del pin | Tipo de medio | Conteo de pines |
| --- | :---: | :---: |
| Entrada de video | video/x-h264 | uno o más |
| | video/x-h265 | |
| | video/x-vp9 | |
| | video/x-av1 | |
| Entrada de audio | audio/mpeg | uno o más |
| | audio/x-aac | |
| | audio/x-opus | |

#### Configuración

Use `DASHSinkSettings` para configurar la salida DASH:

| Propiedad | Tipo | Valor por defecto | Descripción |
| --- | --- | --- | --- |
| `MPDFilename` | `string` | `VisioForge\dash\manifest.mpd` en la carpeta Vídeos del usuario en Windows (la carpeta personal en un Windows sin ella); en otras plataformas, en la carpeta personal (la carpeta Documents de la app en iOS) | Ruta completa del archivo de manifiesto MPD; los segmentos de medios se escriben en la misma carpeta |
| `MPDBaseURL` | `string` | `""` | URL base antepuesta a los nombres de segmentos en el manifiesto |
| `TargetDuration` | `TimeSpan` | 5 s | Duración objetivo por segmento de medios, redondeada hacia arriba a segundos enteros; `TimeSpan.Zero` desactiva la segmentación |
| `MinBufferTime` | `TimeSpan` | 2 s | Tiempo mínimo de buffer anunciado en el manifiesto |
| `Dynamic` | `bool` | `false` | `false` = VOD/estático; `true` = transmisión en vivo |
| `PresentationDelay` | `TimeSpan` | 0 | Retraso de presentación (solo en vivo) |
| `MinimumUpdatePeriod` | `TimeSpan` | 0 | Intervalo de actualización del MPD (solo en vivo) |
| `TimeShiftBufferDepth` | `TimeSpan` | 0 | No se aplica: el sink DASH subyacente no tiene ajuste de ventana DVR |
| `SendKeyframeRequests` | `bool` | `true` | Solicitar keyframes en los límites de segmentos |
| `Custom_HTTP_Server_Enabled` | `bool` | `false` | Habilitar servidor HTTP integrado para servir segmentos |
| `Custom_HTTP_Server_Port` | `int` | 80 | Puerto del servidor HTTP integrado |

Llame a `settings.CheckAndCreateFolders()` antes de iniciar el pipeline para asegurarse de que el directorio de salida exista.

Los pines de entrada se crean dinámicamente: llame a `dashSink.CreateNewInput(MediaBlockPadMediaType.Video)` o `dashSink.CreateNewInput(MediaBlockPadMediaType.Audio)` para obtener un pin, luego conecte la salida de su codificador.

#### El pipeline de muestra

```mermaid
graph LR;
    UniversalSourceBlock -- Video Sin Comprimir --> H264EncoderBlock;
    UniversalSourceBlock -- Audio Sin Comprimir --> AACEncoderBlock;
    H264EncoderBlock -- Video H.264 --> DASHSinkBlock;
    AACEncoderBlock -- Audio AAC --> DASHSinkBlock;
```

#### Código de muestra

```csharp
var pipeline = new MediaBlocksPipeline();

var dashSettings = new DASHSinkSettings
{
    MPDFilename = @"c:\output\dash\manifest.mpd",
    MPDBaseURL = "http://localhost/dash/",
    TargetDuration = TimeSpan.FromSeconds(5),
    Dynamic = false // modo VOD/estático; establecer true para transmisión en vivo
};
dashSettings.CheckAndCreateFolders();
var dashSink = new DASHSinkBlock(dashSettings);

var universalSource = new UniversalSourceBlock(await UniversalSourceSettings.CreateAsync("input.mp4"));
var h264Encoder = new H264EncoderBlock(new OpenH264EncoderSettings());
var aacEncoder = new AACEncoderBlock();

pipeline.Connect(universalSource.VideoOutput, h264Encoder.Input);
pipeline.Connect(universalSource.AudioOutput, aacEncoder.Input);
pipeline.Connect(h264Encoder.Output, dashSink.CreateNewInput(MediaBlockPadMediaType.Video));
pipeline.Connect(aacEncoder.Output, dashSink.CreateNewInput(MediaBlockPadMediaType.Audio));

await pipeline.StartAsync();
```

#### Disponibilidad

Verificar disponibilidad usando `DASHSinkBlock.IsAvailable()`. Requiere el plugin `dash` de GStreamer y el paquete de redistribución SDK correcto.

#### Plataformas

Windows, macOS, Linux.

---

### WHIP

El `WHIPSinkBlock` transmite medios a servidores WebRTC usando WHIP (WebRTC-HTTP Ingestion Protocol), permitiendo transmisión en vivo de baja latencia a servicios como MediaMTX, Janus, Cloudflare Stream y otros endpoints compatibles con WHIP. El video debe estar codificado en H.264 y el audio en Opus — el bloque maneja internamente el empaquetado RTP.

Para una guía paso a paso, con la publicación de la pantalla y el micrófono en MediaMTX, la autenticación, STUN y TURN, y los límites que conviene comprobar antes de publicar, consulte [Transmitir la pantalla o una cámara a navegadores web por WebRTC y publicar con WHIP](../Guides/webrtc-whip.md#parte-2-publicar-en-un-servidor-de-medios-con-whipsinkblock).

#### Información del bloque

Nombre: WHIPSinkBlock.

| Dirección del pin | Tipo de medio | Conteo de pines |
| --- | :---: | :---: |
| Entrada de video | video/x-h264 | 1 |
| Entrada de audio | audio/x-opus | 1 |

#### Configuración

Use `WHIPSinkSettings` para configurar el endpoint WHIP:

| Propiedad | Tipo | Valor por defecto | Descripción |
| --- | --- | --- | --- |
| `Location` | `string` | `http://localhost:8889/stream/whip` | URL del endpoint WHIP |
| `AuthToken` | `string` | `null` | Token Bearer enviado en el encabezado HTTP `Authorization` |
| `StunServer` | `string` | `null` | URL del servidor STUN (formato: `stun://hostname:port`) |
| `TurnServer` | `string` | `null` | URL del servidor TURN (formato: `turn(s)://usuario:contraseña@host:port`) |
| `UseLinkHeaders` | `bool` | `true` | Configurar automáticamente servidores ICE desde encabezados `Link` de respuesta del servidor WHIP |
| `Timeout` | `TimeSpan` | 15 s | Tiempo de espera para solicitudes HTTP WHIP, redondeado hacia arriba a segundos enteros y limitado a una hora; `TimeSpan.Zero`, un valor negativo o `Timeout.InfiniteTimeSpan` dan ese máximo de una hora, de modo que una detención nunca espera indefinidamente a un servidor que dejó de responder |
| `IceTransportPolicy` | `WHIPIceTransportPolicy` | `All` | `All` = usar STUN y TURN; `Relay` = solo relay TURN |

Los pines de entrada se crean dinámicamente: llame a `whipSink.CreateNewInput(MediaBlockPadMediaType.Video)` y `whipSink.CreateNewInput(MediaBlockPadMediaType.Audio)` para obtener los pines, luego conecte sus codificadores.

#### El pipeline de muestra

```mermaid
graph LR;
    UniversalSourceBlock -- Video Sin Comprimir --> H264EncoderBlock;
    UniversalSourceBlock -- Audio Sin Comprimir --> OPUSEncoderBlock;
    H264EncoderBlock -- Video H.264 --> WHIPSinkBlock;
    OPUSEncoderBlock -- Audio Opus --> WHIPSinkBlock;
```

#### Código de muestra

```csharp
var pipeline = new MediaBlocksPipeline();

var whipSettings = new WHIPSinkSettings
{
    Location = "http://localhost:8889/live/whip",
    AuthToken = "tu-token-bearer", // opcional
    StunServer = "stun://stun.l.google.com:19302"
};
var whipSink = new WHIPSinkBlock(whipSettings);

var universalSource = new UniversalSourceBlock(await UniversalSourceSettings.CreateAsync("input.mp4"));
var h264Encoder = new H264EncoderBlock(new OpenH264EncoderSettings());
var opusEncoder = new OPUSEncoderBlock();

pipeline.Connect(universalSource.VideoOutput, h264Encoder.Input);
pipeline.Connect(universalSource.AudioOutput, opusEncoder.Input);
pipeline.Connect(h264Encoder.Output, whipSink.CreateNewInput(MediaBlockPadMediaType.Video));
pipeline.Connect(opusEncoder.Output, whipSink.CreateNewInput(MediaBlockPadMediaType.Audio));

await pipeline.StartAsync();
```

#### Disponibilidad

Verificar disponibilidad usando `WHIPSinkBlock.IsAvailable()`. Requiere el plugin `rswebrtc` de GStreamer (`whipclientsink`, de gst-plugins-rs), `capssetter` (gst-plugins-good) y el paquete de redistribución SDK correcto. En iOS viene en `VisioForge.CrossPlatform.Core.iOS` 2026.11.23 o posterior.

#### Plataformas

Windows, macOS, Linux, iOS.

### WebRTC

El `WebRTCSinkBlock` transmite audio y video directamente a navegadores web por WebRTC, con una latencia inferior a un segundo y sin servidor multimedia. El bloque ejecuta su propio servidor de señalización WebSocket y, opcionalmente, un servidor HTTP para la página de visualización. Cada navegador que se conecta obtiene su propia sesión WebRTC, su codificador y su control de congestión, de modo que un espectador en una red lenta no reduce la calidad para los demás.

Las entradas aceptan video y audio sin comprimir — el bloque los codifica para cada espectador, el video en VP8 y el audio en Opus — o video ya codificado en VP8 y audio Opus, que se envían sin recodificar.

Para una guía paso a paso, con el programa completo para la pantalla, una ventana o una cámara, la página de visualización, los espectadores en otros equipos y los límites que conviene comprobar antes de publicar, consulte [Transmitir la pantalla o una cámara a navegadores web por WebRTC y publicar con WHIP](../Guides/webrtc-whip.md).

#### Información del bloque

Nombre: WebRTCSinkBlock.

| Dirección del pin | Tipo de medio | Conteo de pines |
| --- | :---: | :---: |
| Entrada de video | video sin comprimir, VP8 | uno o más |
| Entrada de audio | audio sin comprimir, Opus | uno o más |

#### Configuración

Use `WebRTCSinkSettings` para configurar los servidores y la tasa de bits:

| Propiedad | Tipo | Predeterminado | Descripción |
| --- | --- | --- | --- |
| `SignallingServerHost` | `string` | `127.0.0.1` | Dirección en la que escucha el servidor de señalización; el valor predeterminado solo acepta espectadores de este equipo, `0.0.0.0` acepta los de otros equipos |
| `SignallingServerPort` | `int` | `8443` | Puerto del servidor de señalización |
| `SignallingServerCertificate` | `string` | `null` | Archivo PEM del certificado (con su cadena); junto con `SignallingServerKey`, el servidor de señalización habla `wss://`, que necesita una página de visualización en un sitio `https://` |
| `SignallingServerKey` | `string` | `null` | Archivo PEM de la clave privada de ese certificado, sin cifrar |
| `WebServerDirectory` | `string` | `null` | Carpeta con la página de visualización servida por HTTP; `null` no ejecuta ningún servidor web |
| `WebServerAddress` | `string` | `http://127.0.0.1:8080/` | Dirección en la que escucha el servidor web |
| `StunServer` | `string` | `null` | Servidor STUN (`stun://hostname:port`); `null` mantiene `stun://stun.l.google.com:19302` |
| `TurnServers` | `string[]` | `null` | Servidores TURN (`turn(s)://username:password@host:port`) |
| `CongestionControl` | `WebRTCSinkCongestionControl` | `GCC` | `Disabled`, `Homegrown` o `GCC` (Google Congestion Control) |
| `StartBitrate` | `uint` | `2048000` | Tasa de bits inicial de cada espectador, en bits por segundo |
| `MaxBitrate` | `uint` | `8192000` | Tasa de bits máxima que puede alcanzar el control de congestión, en bits por segundo |

Los eventos `ConsumerAdded` y `ConsumerRemoved` informan de cada espectador que se conecta y se desconecta, con su identificador de par de señalización. Se generan en un hilo de GStreamer. `ConsumerRemoved` no se genera para los espectadores que siguen conectados cuando el pipeline se detiene: sus sesiones terminan con él.

El servidor web solo admite direcciones `http://`. `Build` falla, con un mensaje `OnError`, si `SignallingServerHost` está vacío, si `SignallingServerPort` está fuera del rango 1–65535, si `StartBitrate` es menor que 1000 o supera `MaxBitrate`, si una entrada de `TurnServers` está vacía, si solo se establece uno de `SignallingServerCertificate` y `SignallingServerKey`, si no se puede leer alguno de los archivos, si la clave no corresponde al certificado (se comprueba en .NET 5 y posteriores), si se establece un certificado junto con `WebServerDirectory`, si `WebServerAddress` no es una dirección `http://` con un puerto en el rango 1–65535 o si su puerto ya está en uso.

#### La página de visualización

El navegador habla el protocolo de señalización del elemento `webrtcsink` de GStreamer (JSON sobre WebSocket). La demo WebRTC Browser Streamer Demo del [repositorio de ejemplos](https://github.com/visioforge/.Net-SDK-s-samples) incluye un único archivo `index.html` que lo implementa en unas 100 líneas de JavaScript: apunte `WebServerDirectory` a su carpeta y abra `http://<host>:8080/?signalling=8443`. Recibir WebRTC no requiere HTTPS, por lo que los espectadores de la red local pueden usar `http://` sin más.

#### El pipeline de muestra

```mermaid
graph LR;
    SystemVideoSourceBlock -- Video sin comprimir --> WebRTCSinkBlock;
    SystemAudioSourceBlock -- Audio sin comprimir --> WebRTCSinkBlock;
```

#### Código de muestra

```csharp
var pipeline = new MediaBlocksPipeline();

var webrtcSink = new WebRTCSinkBlock(new WebRTCSinkSettings
{
    SignallingServerHost = "0.0.0.0",
    SignallingServerPort = 8443,
    WebServerDirectory = Path.Combine(AppContext.BaseDirectory, "wwwroot"),
    WebServerAddress = "http://0.0.0.0:8080/"
});

webrtcSink.ConsumerAdded += (s, e) => Console.WriteLine($"Viewer connected: {e.PeerId}");

var videoSource = new SystemVideoSourceBlock(videoSourceSettings);
var audioSource = new SystemAudioSourceBlock(audioSourceSettings);

pipeline.Connect(videoSource.Output, webrtcSink.CreateNewInput(MediaBlockPadMediaType.Video));
pipeline.Connect(audioSource.Output, webrtcSink.CreateNewInput(MediaBlockPadMediaType.Audio));

await pipeline.StartAsync();
```

#### Disponibilidad

Verifique la disponibilidad con `WebRTCSinkBlock.IsAvailable()`. Requiere el plugin `rswebrtc` de GStreamer: en Windows del paquete `VisioForge.CrossPlatform.Core.Windows.Adds.x64` (`.x86`, `.arm64`), en macOS de `VisioForge.CrossPlatform.Core.macOS.Adds`, en Linux de `VisioForge.CrossPlatform.Core.Linux.Adds.x64` (`.arm64`), además de `gstreamer1.0-plugins-bad` y `gstreamer1.0-nice` de la distribución; en iOS lo incluye `VisioForge.CrossPlatform.Core.iOS`.

#### Plataformas

Windows, macOS, Linux x64/arm64, iOS.

### Servidor WHEP

El `WHEPServerSinkBlock` muestra una cámara en navegadores web por WebRTC mediante WHEP (WebRTC-HTTP Egress Protocol). Ejecuta un servidor WHEP: un navegador, o cualquier otro reproductor WHEP, envía su oferta al endpoint del bloque y obtiene su propia sesión WebRTC.

Conecte video H.264 ya codificado, por ejemplo la salida de `RTSPRAWSourceBlock`: el bloque envía el flujo de la cámara a cada espectador tal como llega, sin decodificar ni codificar, de modo que una cámara apenas consume CPU sin importar cuántos espectadores la vean. Conecte audio sin comprimir a `AudioInput` (el AAC o G.711 de la cámara decodificado por `DecodeBinBlock`) y el bloque lo codifica a Opus para cada espectador; una fuente mono se envía como dos canales idénticos. Esta es la respuesta a «cómo muestro mis cámaras RTSP en una página web» para aplicaciones de videovigilancia y NVR.

#### Información del bloque

Nombre: WHEPServerSinkBlock.

| Dirección del pin | Tipo de medio | Conteo de pines |
| --- | :---: | :---: |
| Entrada de video | H.264 | uno |
| Entrada de audio | audio sin comprimir | uno (opcional) |

#### Configuración

Use `WHEPServerSinkSettings` para configurar el servidor:

| Propiedad | Tipo | Predeterminado | Descripción |
| --- | --- | --- | --- |
| `ServerAddress` | `string` | `http://127.0.0.1:9090` | Dirección en la que escucha el servidor WHEP; el valor predeterminado acepta reproductores solo en este equipo, `http://0.0.0.0:9090` acepta reproductores de otros equipos |
| `StunServer` | `string` | `null` | Servidor STUN (`stun://hostname:port`); `null` no usa ninguno, lo que basta en una red local |
| `TurnServer` | `string` | `null` | Servidor TURN (`turn(s)://username:password@host:port`) |

Los reproductores envían su oferta a `/whep/endpoint` en el servidor; la propiedad `EndpointUrl` del bloque devuelve esa URL. Use un bloque por cámara, cada uno en su propio puerto.

Los eventos `ConsumerAdded` y `ConsumerRemoved` informan de cada reproductor que se conecta y se desconecta, con su ID de sesión. Se generan en un hilo de GStreamer. `ConsumerRemoved` no se genera para los reproductores que siguen conectados cuando el pipeline se detiene: sus sesiones terminan con él.

El servidor solo acepta direcciones `http://`. `Build` falla, con un mensaje `OnError`, cuando `ServerAddress` no es una dirección `http://` con un puerto entre 1 y 65535, o cuando su puerto ya está en uso. La entrada de vídeo solo acepta H.264 codificado: el vídeo sin comprimir u otro códec hacen fallar el inicio en lugar de codificarse para cada espectador. Conecte `AudioInput` solo cuando la fuente tenga audio: el servidor empieza a escuchar solo cuando cada entrada conectada ha entregado su formato.

#### La página web

El servidor WHEP no envía encabezados CORS, por lo que un navegador acepta sus respuestas solo en una página servida desde la misma dirección y el mismo puerto. Sirva la página desde su propio servidor HTTP y reenvíe las solicitudes WHEP (`POST`, `PATCH`, `DELETE` bajo `/whep/`) al servidor del bloque, en su aplicación o con un proxy inverso como nginx o IIS. Si reenvía varias cámaras bajo rutas distintas, reescriba el encabezado `Location` de la respuesta con la misma ruta.

En el navegador bastan unas 20 líneas de JavaScript: cree un `RTCPeerConnection` con transceptores de video y audio solo de recepción, envíe su oferta al endpoint con `Content-Type: application/sdp` y aplique la respuesta. Recibir WebRTC no requiere HTTPS, así que los espectadores de la red local pueden usar `http://`.

En nuestras pruebas, Chrome y Edge reprodujeron H.264 de perfil Baseline, Main y High. Sin decodificador H.264 por hardware no incluyen High en su oferta, así que la página tiene que nombrarlo, como hace el reproductor de [Perfiles H.264 y navegadores](../Guides/rtsp-cameras-in-browser-whep.md#perfiles-h264-y-navegadores). Un navegador que solo acepta constrained baseline no muestra imagen de una cámara con perfil Main o High: abra la página en Chrome o Edge, o cambie el flujo de la cámara al perfil Baseline si la cámara lo ofrece. La mayoría de los navegadores no puede reproducir H.265 por WebRTC: use el flujo H.264 de la cámara.

`WHEPSourceBlock` (el elemento `whepclientsrc` de GStreamer) ofrece H.264 solo como constrained baseline con el `profile-level-id` exacto `42e016`, y el servidor envía un flujo sin modificar solo cuando el de la cámara coincide; las cámaras y los codificadores escriben `42c0…` para el mismo perfil, así que `WHEPSourceBlock` no recibe imagen de este bloque. Use un navegador u otro reproductor que envíe `level-asymmetry-allowed=1`, como hacen los navegadores.

El RTSP WHEP Camera Grid Demo del [repositorio de ejemplos](https://github.com/visioforge/.Net-SDK-s-samples) añade cámaras por URL RTSP, sirve una página con una cuadrícula de todas las cámaras y reenvía `/cam/N/whep/...` al bloque de la cámara N.

Para una guía paso a paso, con el código completo del servidor y del navegador, varias cámaras y los límites que conviene comprobar antes de publicar, consulte [Cámaras IP RTSP en el navegador con WHEP](../Guides/rtsp-cameras-in-browser-whep.md).

#### El pipeline de muestra

```mermaid
graph LR;
    RTSPRAWSourceBlock -- H.264 --> WHEPServerSinkBlock;
    RTSPRAWSourceBlock -- AAC --> DecodeBinBlock;
    DecodeBinBlock -- PCM --> WHEPServerSinkBlock;
```

#### Código de muestra

```csharp
var pipeline = new MediaBlocksPipeline();

// H.264 codificado directamente de la cámara, y su audio si lo tiene.
var rtspSettings = await RTSPRAWSourceSettings.CreateAsync(new Uri("rtsp://192.168.1.64:554/stream1"), "admin", "password", audioEnabled: true);
var rtsp = new RTSPRAWSourceBlock(rtspSettings);

var whep = new WHEPServerSinkBlock(new WHEPServerSinkSettings
{
    ServerAddress = "http://127.0.0.1:9100"
});

whep.ConsumerAdded += (s, e) => Console.WriteLine($"Viewer connected: {e.PeerId}");

pipeline.Connect(rtsp.VideoOutput, whep.VideoInput);

// El AAC o G.711 de la cámara, decodificado; el bloque lo codifica a Opus para cada espectador.
if (rtspSettings.AudioEnabled)
{
    var audioDecoder = new DecodeBinBlock(renderVideo: false, renderAudio: true, renderSubtitle: false);
    pipeline.Connect(rtsp.AudioOutput, audioDecoder.Input);
    pipeline.Connect(audioDecoder.AudioOutput, whep.AudioInput);
}

await pipeline.StartAsync();

// Reenvíe las solicitudes WHEP de la página a este endpoint.
Console.WriteLine(whep.EndpointUrl); // http://127.0.0.1:9100/whep/endpoint
```

#### Disponibilidad

Verifique la disponibilidad con `WHEPServerSinkBlock.IsAvailable()`. Requiere el plugin `rswebrtc` de GStreamer del paquete `Adds` de la plataforma: `VisioForge.CrossPlatform.Core.Windows.Adds.x64`, `VisioForge.CrossPlatform.Core.macOS.Adds` o `VisioForge.CrossPlatform.Core.Linux.Adds.x64` / `.arm64`. En Linux necesita además los paquetes `gstreamer1.0-plugins-bad` y `gstreamer1.0-nice` de la distribución. En iOS viene en `VisioForge.CrossPlatform.Core.iOS` 2026.11.23 o posterior.

#### Plataformas

Windows x64, macOS, Linux x64/arm64, iOS.

### RIST MPEG-TS

El `RISTMPEGTSSinkBlock` multiplexa flujos de audio y video en MPEG-TS, encapsula el transporte en RTP y lo envía mediante el protocolo RIST (Reliable Internet Stream Transport). RIST añade retransmisión basada en ARQ sobre UDP, proporcionando entrega de medios fiable y de baja latencia sin la sobrecarga de TCP.

Se admiten múltiples pines de entrada de audio y video. Llame a `CreateNewInput(MediaBlockPadMediaType.Video)` y `CreateNewInput(MediaBlockPadMediaType.Audio)` para obtener los pines antes de conectar los codificadores.

Establezca `SCTE35PID` en la configuración en un PID de 0x50 a 0x1FFE para transportar marcadores publicitarios SCTE-35: `InsertSpliceOut` / `InsertSpliceIn` los añaden mientras se transmite, y las secciones de empalme leídas por un `MPEGTSDemuxBlock` con `EnableSCTE35` pasan al flujo. Consulte [Eventos de empalme SCTE-35](../Guides/scte35-splice-events-mpegts-csharp.md).

#### Información del bloque

Nombre: RISTMPEGTSSinkBlock.

| Dirección del pin | Tipo de medio | Conteo de pines |
| --- | :---: | :---: |
| Entrada de video | Video codificado | Dinámico |
| Entrada de audio | Audio codificado | Dinámico |

#### Configuración

Use `RISTSinkSettings` para configurar el destino:

| Propiedad | Tipo | Predeterminado | Descripción |
| --- | --- | --- | --- |
| `Address` | `string` | `"localhost"` | Dirección IPv4 o IPv6 de destino |
| `Port` | `uint` | `5004` | Puerto RTP de destino (debe ser par; RTCP usa Puerto + 1) |
| `SenderBuffer` | `TimeSpan` | 1200 ms | Tamaño de la cola de retransmisión |
| `BondingAddresses` | `string` | `null` | Pares `dirección:puerto` separados por comas para bonding; reemplaza Address/Port |
| `BondingMethod` | `RISTBondingMethod` | `Broadcast` | `Broadcast` = enviar a todos; `RoundRobin` = alternar |
| `MulticastInterface` | `string` | `null` | Interfaz de red para multicast |
| `MulticastTTL` | `int` | `1` | Tiempo de vida del multicast |
| `DropNullTSPackets` | `bool` | `false` | Eliminar paquetes de relleno MPEG-TS nulos |
| `SequenceNumberExtension` | `bool` | `false` | Añadir extensión de número de secuencia RTP |
| `MinRTCPInterval` | `uint` | `100` | Intervalo mínimo de paquetes RTCP (ms) |

#### El pipeline de muestra

```mermaid
graph LR;
    UniversalSourceBlock -- Video sin procesar --> H264EncoderBlock;
    UniversalSourceBlock -- Audio sin procesar --> AACEncoderBlock;
    H264EncoderBlock --> RISTMPEGTSSinkBlock;
    AACEncoderBlock --> RISTMPEGTSSinkBlock;
```

#### Código de muestra

```csharp
var pipeline = new MediaBlocksPipeline();

var source = new UniversalSourceBlock(await UniversalSourceSettings.CreateAsync("input.mp4"));

var h264Encoder = new H264EncoderBlock(new OpenH264EncoderSettings());
var aacEncoder = new AACEncoderBlock();

pipeline.Connect(source.VideoOutput, h264Encoder.Input);
pipeline.Connect(source.AudioOutput, aacEncoder.Input);

var ristSettings = new RISTSinkSettings
{
    Address = "192.168.1.100",
    Port = 5004,
    SenderBuffer = TimeSpan.FromMilliseconds(1200)
};

var ristSink = new RISTMPEGTSSinkBlock(ristSettings);
pipeline.Connect(h264Encoder.Output, ristSink.CreateNewInput(MediaBlockPadMediaType.Video));
pipeline.Connect(aacEncoder.Output, ristSink.CreateNewInput(MediaBlockPadMediaType.Audio));

await pipeline.StartAsync();
```

#### Disponibilidad

`RISTMPEGTSSinkBlock.IsAvailable()` devuelve `true` si el plugin GStreamer `rist` está presente.

#### Plataformas

Windows, macOS, Linux.

### UDP

UDP (User Datagram Protocol) es un protocolo de transporte ligero y sin conexión que proporciona streaming de baja latencia con sobrecarga mínima. A diferencia de los protocolos basados en TCP, UDP no garantiza la entrega de paquetes, lo que lo hace ideal para aplicaciones en tiempo real en las que la velocidad es crítica.

Use la clase `UDPSinkSettings` para configurar los parámetros.

#### Información del bloque

Nombre: UDPSinkBlock.

| Dirección del pin | Tipo de medio | Conteo de pines |
| --- | :---: | :---: |
| Entrada | Cualquier formato de stream | 1 |

#### El pipeline de muestra

```mermaid
graph LR;
    UniversalSourceBlock-->UDPMPEGTSSinkBlock;
```

#### Código de muestra

```csharp
var pipeline = new MediaBlocksPipeline();

var filename = "test.mp4";
var fileSource = new UniversalSourceBlock(await UniversalSourceSettings.CreateAsync(filename));

// UDPMPEGTSSinkBlock envuelve el muxer MPEG-TS internamente —
// conecte los streams elementales codificados directamente mediante CreateNewInput.
var udpSettings = new UDPSinkSettings
{
    Host = "192.168.1.100",
    Port = 5004
};
var udpSink = new UDPMPEGTSSinkBlock(udpSettings);
pipeline.Connect(fileSource.AudioOutput, udpSink.CreateNewInput(MediaBlockPadMediaType.Audio));
pipeline.Connect(fileSource.VideoOutput, udpSink.CreateNewInput(MediaBlockPadMediaType.Video));

await pipeline.StartAsync();
```

#### Plataformas

Windows, macOS, Linux, iOS, Android.

### UDP MPEG-TS

UDP MPEG-TS combina el multiplexado MPEG-TS con el transporte UDP. Esto permite la entrega de baja latencia de streams de audio y video multiplexados sobre UDP, ampliamente utilizado en broadcast, IPTV y flujos de videovigilancia.

Use la clase `UDPSinkSettings` para configurar los parámetros.

Establezca `SCTE35PID` en la configuración en un PID de 0x50 a 0x1FFE para transportar marcadores publicitarios SCTE-35: `InsertSpliceOut` / `InsertSpliceIn` los añaden mientras se transmite, y las secciones de empalme leídas por un `MPEGTSDemuxBlock` con `EnableSCTE35` pasan al flujo. Consulte [Eventos de empalme SCTE-35](../Guides/scte35-splice-events-mpegts-csharp.md).

#### Información del bloque

Nombre: UDPMPEGTSSinkBlock.

| Dirección del pin | Tipo de medio | Conteo de pines |
| --- | :---: | :---: |
| Entrada de audio | audio/x-raw | uno o más |
| | audio/mpeg | |
| | audio/x-ac3 | |
| | audio/x-alaw | |
| | audio/x-mulaw | |
| | audio/AAC | |
| Entrada de video | video/x-raw | uno o más |
| | image/jpeg | |
| | video/x-msmpeg | |
| | video/mpeg | |
| | video/x-h263 | |
| | video/x-h264 | |
| | video/x-h265 | |

#### Configuración

| Propiedad | Tipo | Predeterminado | Descripción |
| --- | --- | --- | --- |
| `Host` | `string` | `"localhost"` | Host/IP/grupo multicast de destino |
| `Port` | `int` | `5004` | Puerto de destino |
| `TTL` | `int` | `64` | Time-to-live para unicast |
| `MulticastTTL` | `int` | `1` | Time-to-live para multicast |
| `AutoMulticast` | `bool` | `true` | Unirse/abandonar grupos multicast automáticamente |
| `MulticastInterface` | `string` | `null` | Interfaz de red para multicast |
| `Loop` | `bool` | `true` | Loopback multicast |
| `BufferSize` | `int` | `0` | Tamaño del buffer de envío del kernel (0 = predeterminado) |
| `QosDscp` | `int` | `-1` | Valor DSCP (-1 = predeterminado) |
| `BindAddress` | `string` | `null` | Dirección local a la que enlazar |
| `BindPort` | `int` | `0` | Puerto local al que enlazar (0 = auto) |
| `MuxerLatency` | `TimeSpan` | 1000 ms | Latencia del agregador del muxer MPEG-TS |

#### El pipeline de muestra

```mermaid
graph LR;
    UniversalSourceBlock-->AACEncoderBlock;
    UniversalSourceBlock-->H264EncoderBlock;
    AACEncoderBlock-->UDPMPEGTSSinkBlock;
    H264EncoderBlock-->UDPMPEGTSSinkBlock;
```

#### Código de muestra

```csharp
var pipeline = new MediaBlocksPipeline();

var filename = "test.mp4";
var fileSource = new UniversalSourceBlock(await UniversalSourceSettings.CreateAsync(filename));

var audioEncoderBlock = new AACEncoderBlock(AACEncoderBlock.GetDefaultSettings());
pipeline.Connect(fileSource.AudioOutput, audioEncoderBlock.Input);

var videoEncoderBlock = new H264EncoderBlock(new OpenH264EncoderSettings());
pipeline.Connect(fileSource.VideoOutput, videoEncoderBlock.Input);

// Configurar el sink UDP MPEG-TS
var udpSettings = new UDPSinkSettings
{
    Host = "192.168.1.100",
    Port = 5004,
    TTL = 64
};

var sinkBlock = new UDPMPEGTSSinkBlock(udpSettings);
pipeline.Connect(audioEncoderBlock.Output, sinkBlock.CreateNewInput(MediaBlockPadMediaType.Audio));
pipeline.Connect(videoEncoderBlock.Output, sinkBlock.CreateNewInput(MediaBlockPadMediaType.Video));

await pipeline.StartAsync();
```

#### Disponibilidad

`UDPMPEGTSSinkBlock.IsAvailable()` devuelve `true` si el plugin GStreamer `udp` está presente.

#### Plataformas

Windows, macOS, Linux, iOS, Android.

### UDP multidestino

El `MultiUDPSinkBlock` envía datos sin procesar por UDP a uno o varios destinatarios simultáneamente. Los destinos se especifican como pares host:port separados por comas y pueden gestionarse mediante métodos auxiliares en la clase de configuración.

Use la clase `MultiUDPSinkSettings` para configurar los parámetros.

#### Información del bloque

Nombre: MultiUDPSinkBlock.

| Dirección del pin | Tipo de medio | Conteo de pines |
| --- | :---: | :---: |
| Entrada | Cualquier formato de stream | 1 |

#### El pipeline de muestra

```mermaid
graph LR;
    UniversalSourceBlock-->MultiUDPMPEGTSSinkBlock;
```

#### Código de muestra

```csharp
var pipeline = new MediaBlocksPipeline();

var filename = "test.mp4";
var fileSource = new UniversalSourceBlock(await UniversalSourceSettings.CreateAsync(filename));

// MultiUDPMPEGTSSinkBlock envuelve el muxer MPEG-TS internamente —
// registre destinos mediante AddClient y conecte los streams elementales mediante CreateNewInput.
var multiUdpSettings = new MultiUDPSinkSettings();
multiUdpSettings.AddClient("192.168.1.100", 5004);
multiUdpSettings.AddClient("192.168.1.101", 5004);

var multiUdpSink = new MultiUDPMPEGTSSinkBlock(multiUdpSettings);
pipeline.Connect(fileSource.AudioOutput, multiUdpSink.CreateNewInput(MediaBlockPadMediaType.Audio));
pipeline.Connect(fileSource.VideoOutput, multiUdpSink.CreateNewInput(MediaBlockPadMediaType.Video));

await pipeline.StartAsync();
```

#### Plataformas

Windows, macOS, Linux, iOS, Android.

### UDP MPEG-TS multidestino

El `MultiUDPMPEGTSSinkBlock` multiplexa streams de audio y video en MPEG-TS y envía el resultado por UDP a uno o varios destinos simultáneamente. Resulta útil para distribuir el mismo stream a múltiples receptores, servidores de grabación o endpoints redundantes.

Se admiten varios pads de entrada de audio y video. Llame a `CreateNewInput(MediaBlockPadMediaType.Video)` y `CreateNewInput(MediaBlockPadMediaType.Audio)` para obtener pads antes de conectar los codificadores.

Establezca `SCTE35PID` en la configuración en un PID de 0x50 a 0x1FFE para transportar marcadores publicitarios SCTE-35: `InsertSpliceOut` / `InsertSpliceIn` los añaden mientras se transmite, y las secciones de empalme leídas por un `MPEGTSDemuxBlock` con `EnableSCTE35` pasan al flujo. Consulte [Eventos de empalme SCTE-35](../Guides/scte35-splice-events-mpegts-csharp.md).

#### Información del bloque

Nombre: MultiUDPMPEGTSSinkBlock.

| Dirección del pin | Tipo de medio | Conteo de pines |
| --- | :---: | :---: |
| Entrada de audio | audio/x-raw | uno o más |
| | audio/mpeg | |
| | audio/x-ac3 | |
| | audio/x-alaw | |
| | audio/x-mulaw | |
| | audio/AAC | |
| Entrada de video | video/x-raw | uno o más |
| | image/jpeg | |
| | video/x-msmpeg | |
| | video/mpeg | |
| | video/x-h263 | |
| | video/x-h264 | |
| | video/x-h265 | |

#### Configuración

Use `MultiUDPSinkSettings` para configurar los destinos:

| Propiedad | Tipo | Predeterminado | Descripción |
| --- | --- | --- | --- |
| `Clients` | `string` | `""` | Pares `host:port` separados por comas |
| `SendDuplicates` | `bool` | `true` | Enviar duplicados cuando se añade el mismo destino varias veces |
| `TTL` | `int` | `64` | Time-to-live para unicast |
| `MulticastTTL` | `int` | `1` | Time-to-live para multicast |
| `AutoMulticast` | `bool` | `true` | Unirse/abandonar grupos multicast automáticamente |
| `MulticastInterface` | `string` | `null` | Interfaz de red para multicast |
| `Loop` | `bool` | `true` | Loopback multicast |
| `BufferSize` | `int` | `0` | Tamaño del buffer de envío del kernel (0 = predeterminado) |
| `QosDscp` | `int` | `-1` | Valor DSCP (-1 = predeterminado) |
| `BindAddress` | `string` | `null` | Dirección local a la que enlazar |
| `BindPort` | `int` | `0` | Puerto local al que enlazar (0 = auto) |
| `MuxerLatency` | `TimeSpan` | 1000 ms | Latencia del agregador del muxer MPEG-TS |

#### El pipeline de muestra

```mermaid
graph LR;
    UniversalSourceBlock -- Video sin procesar --> H264EncoderBlock;
    UniversalSourceBlock -- Audio sin procesar --> AACEncoderBlock;
    H264EncoderBlock --> MultiUDPMPEGTSSinkBlock;
    AACEncoderBlock --> MultiUDPMPEGTSSinkBlock;
```

#### Código de muestra

```csharp
var pipeline = new MediaBlocksPipeline();

var source = new UniversalSourceBlock(await UniversalSourceSettings.CreateAsync("input.mp4"));

var h264Encoder = new H264EncoderBlock(new OpenH264EncoderSettings());
var aacEncoder = new AACEncoderBlock();

pipeline.Connect(source.VideoOutput, h264Encoder.Input);
pipeline.Connect(source.AudioOutput, aacEncoder.Input);

var multiUdpSettings = new MultiUDPSinkSettings();
multiUdpSettings.AddClient("192.168.1.100", 5004);
multiUdpSettings.AddClient("192.168.1.101", 5004);

var multiUdpSink = new MultiUDPMPEGTSSinkBlock(multiUdpSettings);
pipeline.Connect(h264Encoder.Output, multiUdpSink.CreateNewInput(MediaBlockPadMediaType.Video));
pipeline.Connect(aacEncoder.Output, multiUdpSink.CreateNewInput(MediaBlockPadMediaType.Audio));

await pipeline.StartAsync();
```

#### Disponibilidad

`MultiUDPMPEGTSSinkBlock.IsAvailable()` devuelve `true` si el plugin GStreamer `udp` está presente.

#### Plataformas

Windows, macOS, Linux, iOS, Android.

## Sinks de utilidad

### Sink de stream

El `StreamSinkBlock` escribe datos multimedia en cualquier objeto `Stream` de .NET, permitiendo salida flexible a búferes de memoria, archivos, conexiones de red, capas de cifrado o cualquier stream escribible.

El stream debe permanecer abierto y escribible durante toda la vida del pipeline. El bloque no elimina el stream cuando el pipeline se detiene.

#### Información del bloque

Nombre: StreamSinkBlock.

| Dirección del pin | Tipo de medio | Conteo de pines |
| --- | :---: | :---: |
| Entrada | Cualquiera | 1 |

#### Código de muestra

```csharp
var pipeline = new MediaBlocksPipeline();

var filename = "test.mp4";
var fileSource = new UniversalSourceBlock(await UniversalSourceSettings.CreateAsync(filename));

using var outputStream = new FileStream("output.raw", FileMode.Create, FileAccess.Write);
var streamSink = new StreamSinkBlock(outputStream);
pipeline.Connect(fileSource.VideoOutput, streamSink.Input);

await pipeline.StartAsync();
```

#### Disponibilidad

`StreamSinkBlock.IsAvailable()` devuelve `true` si el elemento GStreamer `appsink` está disponible.

#### Plataformas

Windows, macOS, Linux, iOS, Android.

### Sink de descriptor de archivo

El `FDSinkBlock` escribe datos multimedia en un descriptor de archivo Unix (un manejador entero). Esto es útil para enviar datos a tuberías (pipes), sockets o stdin de un proceso hijo.

Pase `addQueue: true` (predeterminado) para añadir una cola de búfer que evita que el pipeline se bloquee en escrituras lentas al descriptor.

El descriptor debe estar abierto y ser escribible antes de que el pipeline inicie. El bloque no lo cierra cuando el pipeline se detiene. El bloque escribe a través de su propia copia del descriptor, creada al construir el pipeline y cerrada al detenerlo, por lo que cerrar su descriptor mientras el pipeline graba no detiene la grabación ni cierra la aplicación, y un archivo que abra después de cerrarlo, que puede recibir el mismo número, no recibe nada del flujo. La copia mantiene abiertos el archivo o la tubería hasta la detención, así que, tras cerrar su descriptor, un lector en el otro extremo de una tubería solo ve el final del flujo al detenerse el pipeline. Un reinicio crea una copia nueva: para entonces el descriptor debe volver a estar abierto, o su número puede pertenecer ya a otro archivo.

#### Información del bloque

Nombre: FDSinkBlock.

| Dirección del pin | Tipo de medio | Conteo de pines |
| --- | :---: | :---: |
| Entrada | Cualquiera | 1 |

#### Código de muestra

```csharp
var pipeline = new MediaBlocksPipeline();

var filename = "test.mp4";
var fileSource = new UniversalSourceBlock(await UniversalSourceSettings.CreateAsync(filename));

// Escribir en stdout (fd 1)
var fdSink = new FDSinkBlock(descriptor: 1);
pipeline.Connect(fileSource.VideoOutput, fdSink.Input);

await pipeline.StartAsync();
```

#### Disponibilidad

`FDSinkBlock.IsAvailable()` devuelve `true` si el elemento GStreamer `fdsink` está disponible.

#### Plataformas

Linux, macOS. Soporte limitado en Windows.

### Sink de archivo KLV

El `KLVFileSinkBlock` escribe flujos de metadatos KLV (Key-Length-Value) en un archivo. KLV se usa en aplicaciones compatibles con MISB/STANAG 4609 — incluyendo video de UAV, vigilancia y aeroespacial — para insertar metadatos geoespaciales junto con el video.

El bloque acepta datos `meta/x-klv` en su entrada y los escribe directamente en el archivo especificado a través del elemento GStreamer `filesink`.

#### Información del bloque

Nombre: KLVFileSinkBlock.

| Dirección del pin | Tipo de medio | Conteo de pines |
| --- | :---: | :---: |
| Entrada | meta/x-klv | 1 |

#### Código de muestra

```csharp
// El SDK no incluye un bloque fuente KLV dedicado — los flujos KLV se producen
// desde fuentes MPEG-TS / compatibles con MISB upstream o desde la propia aplicación,
// y luego se enrutan a KLVFileSinkBlock para el almacenamiento en archivo.
var pipeline = new MediaBlocksPipeline();

var klvFileSink = new KLVFileSinkBlock("output_metadata.klv");
pipeline.Connect(klvProducer.Output, klvFileSink.Input); // klvProducer = su bloque emisor de KLV

await pipeline.StartAsync();
```

Para un flujo de trabajo completo — extraer KLV de un archivo MPEG-TS, decodificar elementos MISB ST 0601 y multiplexar KLV de nuevo en MPEG-TS — consulte la guía [Metadatos KLV / MISB en MPEG-TS](../Guides/klv-metadata-mpegts-csharp.md).

#### Plataformas

Windows, macOS, Linux.

### Sink de búfer

El `BufferSinkBlock` captura datos multimedia en memoria y los entrega fotograma a fotograma mediante callbacks de eventos. A diferencia de los sinks de archivo o red, devuelve muestras de medios en crudo directamente al código de su aplicación.

Tres constructores controlan el tipo de datos capturados:

- `BufferSinkBlock(VideoFormatX videoFormat, bool allowFrameDrop = false)` — captura fotogramas de video con conversión de formato opcional; establezca `allowFrameDrop: true` para descartar fotogramas cuando los callbacks no puedan seguir el ritmo del medio.
- `BufferSinkBlock(AudioFormatX audioFormat, bool allowFrameDrop = false)` — captura muestras de audio con remuestreo opcional.
- `BufferSinkBlock()` — detecta automáticamente el tipo de medio entrante; genera `OnDataFrameBuffer` u `OnSample` para cualquier medio.

Eventos clave:

- `OnVideoFrameBuffer` — se genera para cada fotograma de video decodificado
- `OnAudioFrameBuffer` — se genera para cada muestra de audio decodificada
- `OnDataFrameBuffer` — se genera para streams de datos que no son audio/video
- `OnSample` — acceso de bajo nivel a la muestra GStreamer; cuando hay suscriptores suprime los tres eventos anteriores. **Siempre libere la muestra después de usarla** para evitar fugas de memoria.

#### Información del bloque

Nombre: BufferSinkBlock.

| Dirección del pin | Tipo de medio | Conteo de pines |
| --- | :---: | :---: |
| Entrada | Cualquiera | 1 |

#### Configuración

| Propiedad | Tipo | Predeterminado | Descripción |
| --- | --- | :---: | --- |
| `AllowFrameDrop` | `bool` | `false` | Descarta fotogramas cuando el consumidor es demasiado lento |
| `IsSync` | `bool` | `true` | Sincroniza la entrega de búferes con el reloj del pipeline |

#### El pipeline de muestra

```mermaid
graph LR;
    UniversalSourceBlock-->BufferSinkBlock;
```

#### Código de muestra

```csharp
var pipeline = new MediaBlocksPipeline();

var source = new UniversalSourceBlock(await UniversalSourceSettings.CreateAsync("input.mp4"));

// VideoFormatX es un enum (BGRA / RGBA / NV12 / I420 / ...). El tamaño de fotograma y
// la tasa se heredan de los caps aguas arriba; pase allowFrameDrop=true si su callback
// puede quedarse por detrás de la fuente.
var bufferSink = new BufferSinkBlock(VideoFormatX.BGRA, allowFrameDrop: false);
bufferSink.OnVideoFrameBuffer += (sender, e) =>
{
    // e.Frame contiene los datos de píxeles, dimensiones y timestamp
    Console.WriteLine($"Fotograma en {e.Frame.Timestamp}: {e.Frame.Width}x{e.Frame.Height}");
};

pipeline.Connect(source.VideoOutput, bufferSink.Input);
await pipeline.StartAsync();
```

#### Disponibilidad

`BufferSinkBlock.IsAvailable()` devuelve `true` si el elemento GStreamer `appsink` está disponible.

#### Plataformas

Windows, macOS, Linux, iOS, Android.

### Sink de cámara virtual

El `VirtualCameraSinkBlock` expone la salida del pipeline como una cámara virtual y una tarjeta de audio virtual del sistema: Zoom, OBS, un navegador o cualquier otra aplicación que admita cámaras DirectShow puede recibir el video procesado como si proviniera de una webcam real, y las aplicaciones DirectShow también pueden recibir el audio como un micrófono. Los fotogramas se entregan a los filtros de fuente DirectShow Virtual Camera y Virtual Audio Card de VisioForge a través de memoria compartida.

Ambas entradas son opcionales: cree una entrada de video, una entrada de audio, o ambas. Use `CreateNewInput(MediaBlockPadMediaType.Video)` y `CreateNewInput(MediaBlockPadMediaType.Audio)` para añadir los pads que necesite.

Este bloque es **solo para Windows**. Los filtros de fuente Virtual Camera y Virtual Audio Card deben estar registrados como COM en la máquina antes de que aparezcan los dispositivos virtuales. Use `VirtualCameraSinkBlock.IsCOMRegistered()` para comprobarlo, y `VirtualCameraSinkBlock.COMRegisterAsAdmin()` para registrarlos con una solicitud de elevación (UAC). Un registro que apunta a una compilación anterior a la de la carpeta de la aplicación se reemplaza; un registro que apunta a una compilación más reciente nunca se reemplaza por la compilación anterior de la aplicación.

Configure la salida con `VirtualCameraSinkSettings`.

Sin una clave de licencia de Virtual Camera SDK, la cámara virtual muestra una franja TRIAL sobre la imagen. Virtual Camera SDK se licencia por separado: una licencia de Media Blocks SDK .NET no elimina la franja. Indique en `LicenseKey` la clave que recibió con su licencia de Virtual Camera SDK.

#### Información del bloque

Nombre: VirtualCameraSinkBlock.

| Dirección del pin | Tipo de medio | Cantidad de pines |
| --- | :---: | :---: |
| Entrada de video | video/x-raw | cero o uno |
| Entrada de audio | audio/x-raw | cero o uno |

#### Configuración

| Propiedad | Tipo | Predeterminado | Descripción |
| --- | --- | --- | --- |
| `Width` | `int` | `1280` | Ancho del fotograma de video en píxeles (debe ser par) |
| `Height` | `int` | `720` | Alto del fotograma de video en píxeles |
| `FrameRate` | `double` | `30.0` | Tasa de fotogramas objetivo |
| `VideoStreamName` | `string` | `"VideoStream1"` | Nombre del stream de memoria compartida; debe coincidir con el filtro de fuente de la cámara virtual |
| `AudioSampleRate` | `int` | `48000` | Tasa de muestreo de audio en Hz |
| `AudioChannels` | `int` | `2` | Número de canales de audio (1 = mono, 2 = estéreo) |
| `AudioBitsPerSample` | `int` | `16` | Bits por muestra de audio. Solo se admite 16; cualquier otro valor hace fallar la construcción del pipeline si hay una entrada de audio conectada |
| `AudioStreamName` | `string` | `"AudioStream1"` | Nombre del stream de memoria compartida; debe coincidir con el filtro de fuente de la tarjeta de audio virtual |
| `CustomVideoProcessor` | `MediaBlock` | `null` | Bloque opcional de procesamiento de video personalizado |
| `CustomAudioProcessor` | `MediaBlock` | `null` | Bloque opcional de procesamiento de audio personalizado |
| `LicenseKey` | `string` | `null` | Clave de licencia de Virtual Camera SDK; sin ella, la cámara virtual muestra una franja TRIAL |

#### El pipeline de muestra

```mermaid
graph LR;
    UniversalSourceBlock-->VirtualCameraSinkBlock;
```

#### Código de muestra

```csharp
var pipeline = new MediaBlocksPipeline();

var source = new UniversalSourceBlock(await UniversalSourceSettings.CreateAsync("input.mp4"));

var settings = new VirtualCameraSinkSettings
{
    Width = 1280,
    Height = 720,
    FrameRate = 30.0,

    // su clave de licencia de Virtual Camera SDK; sin ella, la cámara muestra una franja TRIAL
    LicenseKey = "YOUR-VIRTUAL-CAMERA-SDK-KEY"
};

var virtualCameraSink = new VirtualCameraSinkBlock(settings);

// conectar video y audio (ambas entradas son opcionales)
pipeline.Connect(source.VideoOutput, virtualCameraSink.CreateNewInput(MediaBlockPadMediaType.Video));
pipeline.Connect(source.AudioOutput, virtualCameraSink.CreateNewInput(MediaBlockPadMediaType.Audio));

await pipeline.StartAsync();
```

#### Disponibilidad

`VirtualCameraSinkBlock.IsAvailable()` devuelve `true` si el sink de cámara virtual subyacente está disponible en este sistema. `VirtualCameraSinkBlock.IsCOMRegistered()` devuelve `true` cuando ambos filtros de fuente, Virtual Camera y Virtual Audio Card, están registrados desde una compilación que no es anterior a la que hay en la carpeta de la aplicación. En Windows ARM64, las compilaciones x64 y ARM64 comparten un mismo registro, por lo que cuenta el registro de cualquiera de ellas.

#### Plataformas

Windows.
