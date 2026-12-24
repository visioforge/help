---
title: Leer y escribir subtítulos ocultos CEA-608/708 en C# .NET
description: Lea subtítulos CEA-608/708 de video H.264, H.265 y MPEG-TS en C# y guárdelos en SRT o VTT, o escriba en el video subtítulos de archivos SCC y SRT.
sidebar_label: Subtítulos ocultos
tags:
  - Media Blocks SDK
  - .NET
  - Windows
  - macOS
  - Linux
  - Android
  - iOS
primary_api_classes:
  - CCExtractorBlock
  - H264CCExtractorBlock
  - H265CCExtractorBlock
  - ClosedCaptionDecoderBlock
  - ClosedCaptionOverlayBlock
  - CCCombinerBlock
  - H264CCInserterBlock
  - H265CCInserterBlock
  - SCCSourceBlock
  - TextToCaptionBlock
  - CCConverterBlock

---

# Bloques de subtítulos ocultos

[Media Blocks SDK .NET](https://www.visioforge.com/media-blocks-sdk-net){ .md-button .md-button--primary target="_blank" }

CEA-608 y CEA-708 son los subtítulos ocultos (closed captions) de la televisión norteamericana. Viajan dentro del propio stream de video, no en una pista de subtítulos, así que un reproductor solo los ve si los busca ahí. Estos bloques leen los subtítulos del video y escriben subtítulos nuevos en él. La lectura da el texto con sus tiempos y puede dibujar los subtítulos sobre los fotogramas. La escritura toma los subtítulos de un archivo SCC o del texto de un archivo SRT.

| Bloque | Qué hace |
| --- | --- |
| `CCExtractorBlock` | Extrae los subtítulos del video decodificado |
| `H264CCExtractorBlock` | Lee los subtítulos de un stream H.264 codificado |
| `H265CCExtractorBlock` | Lee los subtítulos de un stream H.265 codificado |
| `ClosedCaptionDecoderBlock` | Genera un evento con el texto de cada subtítulo y escribe archivos SRT y VTT |
| `ClosedCaptionOverlayBlock` | Dibuja los subtítulos sobre el video decodificado |
| `CCCombinerBlock` | Une un stream de subtítulos al video, fotograma a fotograma |
| `H264CCInserterBlock` | Escribe los subtítulos unidos en un stream H.264 codificado |
| `H265CCInserterBlock` | Escribe los subtítulos unidos en un stream H.265 codificado |
| `SCCSourceBlock` | Lee los subtítulos de un archivo Scenarist Closed Caption (.scc) |
| `TextToCaptionBlock` | Convierte texto, como las entradas de un archivo SRT, en subtítulos CEA-608 |
| `CCConverterBlock` | Convierte un stream de subtítulos a otro formato CEA-608/708 |

## Qué se puede leer

`ClosedCaptionDecoderBlock` lee el texto de los canales CEA-608 CC1 a CC4. Las emisiones con subtítulos CEA-708 suelen llevar también los CEA-608, y esos sí se leen. Un stream que solo tiene subtítulos CEA-708 no da texto. `ClosedCaptionOverlayBlock` dibuja ambos tipos, así que puede mostrar esos subtítulos sobre el video.

## Guardar los subtítulos de un archivo en SRT

Si solo necesita el texto, lea el stream codificado. El video no se decodifica y el archivo se procesa más rápido que en tiempo real.

```mermaid
graph LR;
    BasicFileSourceBlock-->QTDemuxBlock;
    QTDemuxBlock-->H264CCExtractorBlock;
    H264CCExtractorBlock-->ClosedCaptionDecoderBlock;
```

```csharp
var pipeline = new MediaBlocksPipeline();

var source = new BasicFileSourceBlock("input.mp4");
var demux = new QTDemuxBlock(renderVideo: true, renderAudio: false);
var extractor = new H264CCExtractorBlock();
var decoder = new ClosedCaptionDecoderBlock(new ClosedCaptionDecoderSettings
{
    Channel = ClosedCaptionChannel.CC1,
    OutputSrtPath = "captions.srt",
    OutputVttPath = "captions.vtt"
});

decoder.OnClosedCaptionDecoded += (sender, e) =>
    Console.WriteLine($"{e.StartTime} - {e.EndTime}: {e.Text}");

pipeline.Connect(source.Output, demux.Input);
pipeline.Connect(demux.VideoOutput, extractor.Input);
pipeline.Connect(extractor.Output, decoder.Input);

await pipeline.StartAsync();
```

Para H.265 use `H265CCExtractorBlock`. Para un archivo MPEG-TS use `MPEGTSDemuxBlock` en lugar de `QTDemuxBlock`.

Algunos archivos MOV guardan los subtítulos en una pista propia. Cree el demultiplexor con `renderSubtitle: true` y conecte su `SubtitleOutput` directamente a `ClosedCaptionDecoderBlock`.

## Mostrar los subtítulos durante la reproducción

`CCExtractorBlock` deja pasar el video por `Output` y entrega los subtítulos por `CaptionOutput`. Puede dejar `CaptionOutput` sin conectar.

```mermaid
graph LR;
    UniversalSourceBlock-->CCExtractorBlock;
    CCExtractorBlock-- video -->ClosedCaptionOverlayBlock;
    ClosedCaptionOverlayBlock-->VideoRendererBlock;
    CCExtractorBlock-- subtítulos -->ClosedCaptionDecoderBlock;
```

```csharp
var pipeline = new MediaBlocksPipeline();

var settings = await UniversalSourceSettings.CreateAsync("input.mp4", renderAudio: false);
var source = new UniversalSourceBlock(settings);
var extractor = new CCExtractorBlock();
var decoder = new ClosedCaptionDecoderBlock();
var overlay = new ClosedCaptionOverlayBlock();
var renderer = new VideoRendererBlock(pipeline, VideoView1);

pipeline.Connect(source.VideoOutput, extractor.Input);
pipeline.Connect(extractor.CaptionOutput, decoder.Input);
pipeline.Connect(extractor.Output, overlay.Input);
pipeline.Connect(overlay.Output, renderer.Input);

await pipeline.StartAsync();
```

`new CCExtractorBlock(removeCaptionMeta: true)` quita los subtítulos del video que deja pasar. En ese caso `ClosedCaptionOverlayBlock` no tiene nada que dibujar.

## Eventos de subtítulos

`OnClosedCaptionDecoded` llega cuando un subtítulo desaparece de la pantalla, porque solo entonces se conoce su tiempo final. Por eso, en un stream en vivo el texto llega con un retraso igual al tiempo que el subtítulo estuvo visible. Para mostrar los subtítulos a la vez que el video en vivo, use `ClosedCaptionOverlayBlock`.

Los subtítulos pop-on y paint-on llegan completos. Los subtítulos roll-up, habituales en la televisión en vivo, llegan línea por línea: cada línea una sola vez, y termina donde empieza la siguiente.

Un salto termina el subtítulo que está en pantalla. En la reproducción inversa no se leen subtítulos.

El evento se genera en un hilo de streaming. Termine rápido y pase al hilo de la interfaz antes de modificar controles.

| Propiedad | Significado |
| --- | --- |
| `Text` | El texto del subtítulo. Las líneas se separan con `\n`. |
| `StartTime`, `EndTime` | Cuándo estuvo el subtítulo en pantalla, en tiempo del stream. Un subtítulo que sigue en pantalla cuando termina el stream recibe el tiempo de los últimos datos de subtítulos. |
| `Channel` | El canal del que procede |

Un stream sin subtítulos no genera eventos. Su archivo SRT queda vacío y su archivo VTT contiene solo la cabecera.

## Configuración

### ClosedCaptionDecoderSettings

| Propiedad | Valor predeterminado | Significado |
| --- | --- | --- |
| `Channel` | `CC1` | El canal CEA-608 que se lee. Un bloque lee un canal. |
| `OutputSrtPath` | `null` | Archivo SRT que se escribe, o `null` para ninguno. Un archivo existente se sobrescribe al iniciar. |
| `OutputVttPath` | `null` | Archivo WebVTT que se escribe, o `null` para ninguno. Un archivo existente se sobrescribe al iniciar. |

Los archivos mantienen los subtítulos en orden de tiempo. Tras un salto hacia atrás, un bucle o una repetición, cada subtítulo sigue generando su evento, pero en los archivos solo se añaden los posteriores al último escrito. Si salta hacia delante y luego vuelve atrás, la parte omitida no se guarda.

Para leer dos canales a la vez, conecte los subtítulos a un `TeeBlock` creado con `MediaBlockPadMediaType.Subtitle` y asigne a cada canal su propio decodificador.

### ClosedCaptionOverlaySettings

| Propiedad | Valor predeterminado | Significado |
| --- | --- | --- |
| `Channel` | `CC1` | El canal CEA-608 que se dibuja |
| `Service` | 0 | El servicio CEA-708 que se dibuja, de 1 a 31, en lugar de `Channel`. El 1 es el principal. Con 0 se dibuja `Channel`. |
| `Timeout` | `null` | Cuánto permanece un subtítulo cuando no llegan más datos de subtítulos, 16 segundos o más. Con `null` se mantiene hasta que el stream lo borra. |

La configuración se lee al iniciar el pipeline. Un valor fuera de rango o un archivo que no se puede crear impiden el inicio, y `OnError` indica el motivo.

## Escribir subtítulos en un archivo de video

`CCCombinerBlock` une un stream de subtítulos al video, fotograma a fotograma. Después, `H264CCInserterBlock` o `H265CCInserterBlock` escribe los subtítulos en el stream codificado, donde los buscan los reproductores y otras herramientas. Coloque el combinador después del codificador: este orden funciona con cualquier codificador y con fotogramas B.

```mermaid
graph LR;
    UniversalSourceBlock-->H264EncoderBlock;
    H264EncoderBlock-->CCCombinerBlock;
    SCCSourceBlock-- subtítulos -->CCCombinerBlock;
    CCCombinerBlock-->H264CCInserterBlock;
    H264CCInserterBlock-->MP4SinkBlock;
```

```csharp
var pipeline = new MediaBlocksPipeline();

var settings = await UniversalSourceSettings.CreateAsync("input.mp4", renderAudio: false);
var source = new UniversalSourceBlock(settings);
var encoder = new H264EncoderBlock(new OpenH264EncoderSettings());
var combiner = new CCCombinerBlock();
var captions = new SCCSourceBlock(new SCCSourceSettings("captions.scc"));
var inserter = new H264CCInserterBlock();
var sink = new MP4SinkBlock(new MP4SinkSettings("output.mp4"));

pipeline.Connect(source.VideoOutput, encoder.Input);
pipeline.Connect(encoder.Output, combiner.Input);
pipeline.Connect(captions.Output, combiner.CaptionInput);
pipeline.Connect(combiner.Output, inserter.Input);
pipeline.Connect(inserter.Output, sink.CreateNewInput(MediaBlockPadMediaType.Video));

await pipeline.StartAsync();
```

Para H.265 use `HEVCEncoderBlock` y `H265CCInserterBlock`. Para MPEG-TS use `MPEGTSSinkBlock` en lugar de `MP4SinkBlock`.

Para escribir el texto de un archivo SRT, léalo con `SubtitleSourceBlock` y conviértalo en subtítulos CEA-608 con `TextToCaptionBlock`:

```csharp
var subtitles = new SubtitleSourceBlock(new SubtitleSourceSettings("captions.srt"));
var text = new TextToCaptionBlock();

pipeline.Connect(subtitles.Output, text.Input);
pipeline.Connect(text.Output, combiner.CaptionInput);
```

### Qué se escribe

- Los subtítulos que ya tiene el video se sustituyen cuando el video se decodifica y se vuelve a codificar, como en el pipeline anterior. El log lo indica una vez.
- Los codificadores por GPU, como NVENC, Quick Sync y Direct3D 12, escriben ellos mismos en el stream los subtítulos que encontró el decodificador, así que por defecto los subtítulos antiguos quedan junto a los nuevos. Para sustituirlos, asigne `ClosedCaptionInsertMode.Disabled` a `CCInsertMode` en `NVENCH264EncoderSettings`, `NVENCHEVCEncoderSettings` o `D3D12H264EncoderSettings` (`QSVH264EncSEIInsertMode.Disabled` o `QSVHEVCEncSEIInsertMode.Disabled` en la configuración de Quick Sync), o codifique con OpenH264, como en el ejemplo.
- Un video codificado que sale directamente de un demultiplexor y se escribe sin volver a codificarlo conserva los subtítulos de su bitstream. El insertador añade los nuevos junto a ellos. Mientras el stream de subtítulos está activo, cada fotograma lleva ambos, y el SDK y FFmpeg muestran los nuevos; cuando termina antes que el video, vuelven a aparecer los antiguos. Otros reproductores pueden mostrar cualquiera de los dos. Para sustituirlos, decodifique el video y vuelva a codificarlo antes del combinador.
- Si `CaptionInput` no está conectado, el video pasa sin cambios, con sus propios subtítulos.
- El texto va al canal CC1 y cada entrada se muestra entera (pop-on). Una fila admite 32 caracteres, así que una entrada más larga se divide por palabras en más filas.
- CEA-608 transporta dos caracteres por fotograma, así que un subtítulo aparece cuando se han enviado sus últimos caracteres: unos 0,3 s después del inicio de la entrada si es corta, alrededor de 1 s con 56 caracteres. Desaparece de la pantalla con un retraso parecido.
- Las letras que CEA-608 no tiene, entre ellas las cirílicas, se escriben como espacios.
- Los subtítulos SCC conservan el canal escrito en sus códigos. Solo se escribe el campo 1.
- Los subtítulos que llegan tarde van en los fotogramas siguientes. El combinador guarda 30 y después descarta los más antiguos.
- Al codificar un archivo, el video espera datos de subtítulos o el final del stream de subtítulos. Una rama de subtítulos que nunca envía nada y nunca termina detiene el video.
- Por debajo de 24 fps no hay fotogramas suficientes para los subtítulos, y cuanto más largo es el texto, más tarde llegan. A 15 fps una entrada de 41 caracteres aparece con unos 3 s de retraso y se ve solo un instante; a 10 fps una entrada puede perderse. Use 24 fps o más antes del codificador, por ejemplo con `VideoRateBlock`.

### Archivos SCC que empiezan en la primera hora

Los archivos SCC de emisión suelen empezar en 01:00:00:00. Asigne a `TimeOffset` menos una hora y el primer subtítulo quedará al inicio del video:

```csharp
var captions = new SCCSourceBlock(new SCCSourceSettings("captions.scc")
{
    TimeOffset = TimeSpan.FromHours(-1)
});
```

Si el primer subtítulo de un archivo está en la hora uno o más tarde y `TimeOffset` es cero, una advertencia en el log nombra `TimeOffset`. Una segunda advertencia aparece cuando el video termina antes del primer subtítulo.

| Propiedad | Valor predeterminado | Significado |
| --- | --- | --- |
| `Filename` | | El archivo SCC. Si no existe, el inicio se detiene y `OnError` indica el motivo. |
| `TimeOffset` | `TimeSpan.Zero` | Se suma a cada código de tiempo del archivo. Un valor negativo adelanta los subtítulos. |

### Combinador antes del codificador

El combinador también acepta video sin codificar, antes del codificador. Entonces los subtítulos solo se conservan si el codificador los mantiene. OpenH264 los mantiene, y el insertador colocado después escribe los subtítulos. NVENC, Quick Sync y Direct3D 12 los escriben ellos mismos en el stream: no coloque un insertador después de ellos, o cada fotograma llevará los subtítulos dos veces. Si su codificador los descarta, use el orden anterior.

### Convertir entre formatos de subtítulos

`CCConverterBlock` reempaqueta un stream de subtítulos en otro formato: `Cea608Raw`, `Cea608S3341A`, `Cea708CcData` o `Cea708Cdp`. No convierte texto CEA-608 en servicios CEA-708. `CCCombinerBlock` convierte su entrada por sí mismo, así que este bloque solo hace falta para un stream de subtítulos que va a otro destino.

## Plataformas

Lectura:

| Plataforma | `CCExtractorBlock` | `H264CCExtractorBlock`, `H265CCExtractorBlock` | `ClosedCaptionDecoderBlock` | `ClosedCaptionOverlayBlock` |
| --- | :---: | :---: | :---: | :---: |
| Windows | Sí | Sí | Sí | Sí |
| macOS | Sí | Sí | Sí | Sí |
| iOS | Sí | Sí | Sí | Sí |
| Android | Sí | Sí | Sí | No |
| Linux (Ubuntu 24.04) | Sí | No | Sí | No |

Escritura:

| Plataforma | `CCCombinerBlock`, `CCConverterBlock` | `H264CCInserterBlock`, `H265CCInserterBlock` | `SCCSourceBlock`, `TextToCaptionBlock` |
| --- | :---: | :---: | :---: |
| Windows | Sí | Sí | Sí |
| macOS | Sí | Sí | Sí |
| iOS | Sí | Sí | Sí |
| Android | Sí | Sí | No |
| Linux (Ubuntu 24.04) | Sí | No | No |

En Linux los bloques usan el GStreamer de la distribución, por lo que uno más reciente puede incluir más. Para comprobarlo, llame al método estático `IsAvailable()` del bloque. Si falta algo, `StartAsync` devuelve `false` y `OnError` nombra el elemento que falta.

## Demo

La demo Closed Captions Demo de los ejemplos WPF de Media Blocks SDK reproduce un archivo, muestra la lista de sus subtítulos, los dibuja sobre el video y guarda un archivo SRT. También escribe una copia del video con los subtítulos de un archivo SCC o SRT.
