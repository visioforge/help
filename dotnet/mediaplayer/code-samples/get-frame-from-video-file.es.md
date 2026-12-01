---
title: Extraer frames de video en C# .NET como Bitmap o Byte[]
description: Obtenga frames como Bitmap, SkiaSharp SKBitmap o arrays RGB. Busque cualquier timestamp, extracción masiva y genere miniaturas de video.
tags:
  - Media Player SDK
  - .NET
  - MediaPlayerCore
  - VideoEditCore
  - Windows
  - Playback
  - Editing
  - MP4
  - C#
primary_api_classes:
  - MediaInfoReaderX
  - VideoEditCore
  - MediaPlayerCore
  - ExtractFrameWithVideoEditCore
  - ExtractFrameWithMediaPlayerCore

video:
  id: 2GXm1FzzOxA
  upload_date: 2026-12-01T11:10:43Z
  duration: PT9M18S
---

# Extraer frames de video de archivos de video en .NET

[Media Player SDK .NET](https://www.visioforge.com/media-player-sdk-net){ .md-button .md-button--primary target="_blank" }

La extracción de frames de video es un requisito común en muchas aplicaciones multimedia. Ya sea que esté construyendo una herramienta de edición de video, creando miniaturas, o realizando análisis de video, extraer frames específicos de archivos de video es una capacidad esencial. Esta guía explica diferentes enfoques para capturar frames de archivos de video en aplicaciones .NET.

!!! tip "Agentes de IA: use el servidor MCP de VisioForge"

    ¿Lo construye con **Claude Code**, **Cursor** u otro agente de IA?
    Conecte al servidor MCP público de VisioForge
    ([documentación](../../general/mcp-server-usage.md))
    en `https://mcp.visioforge.com/mcp` para consultas estructuradas de la API,
    ejemplos de código ejecutables y guías de despliegue — más preciso que
    buscar en `llms.txt`. Sin autenticación requerida.

    Claude Code: `claude mcp add --transport http visioforge-sdk https://mcp.visioforge.com/mcp`

## ¿Por qué extraer frames de video?

Hay numerosos casos de uso para extracción de frames de video:

- Crear imágenes en miniatura para galerías de video
- Extraer frames clave para análisis de video
- Generar imágenes de vista previa en marcas de tiempo específicas
- Construir herramientas de edición de video con precisión frame por frame
- Crear secuencias timelapse de material de video
- Capturar imágenes fijas de grabaciones de video

## Entender la extracción de frames de video

Los archivos de video contienen secuencias de frames mostrados en intervalos específicos para crear la ilusión de movimiento. Al extraer un frame, esencialmente está capturando una sola imagen en una marca de tiempo específica dentro del video. Este proceso involucra:

1. Abrir el archivo de video
2. Buscar la marca de tiempo específica
3. Decodificar los datos del frame
4. Convertirlo a un formato de imagen

## Métodos de extracción de frames en .NET

Hay varios enfoques para extraer frames de archivos de video en .NET, dependiendo de sus requisitos y entorno.

### Usar componentes SDK específicos de Windows

Para aplicaciones solo Windows, los componentes clásicos del SDK ofrecen métodos directos para extracción de frames:

```csharp
// Usando VideoEditCore para extracción de frames
using VisioForge.Core.VideoEdit;
using VisioForge.Core.Types.MediaPlayer;

public void ExtractFrameWithVideoEditCore()
{
    var videoEdit = new VideoEditCore();
    var bitmap = videoEdit.Helpful_GetFrameFromFile(
        "C:\\Videos\\sample.mp4",
        TimeSpan.FromSeconds(5),
        oldWay: false,
        MediaPlayerSourceMode.FFMPEG);
    bitmap.Save("C:\\Output\\frame.png");
}

// Usando MediaPlayerCore para extracción de frames
using VisioForge.Core.MediaPlayer;
using VisioForge.Core.Types.MediaPlayer;

public void ExtractFrameWithMediaPlayerCore()
{
    var mediaPlayer = new MediaPlayerCore();
    var bitmap = mediaPlayer.Helpful_GetFrameFromFile(
        "C:\\Videos\\sample.mp4",
        TimeSpan.FromSeconds(10),
        oldWay: false,
        MediaPlayerSourceMode.FFMPEG);
    bitmap.Save("C:\\Output\\frame.png");
}
```

El método `Helpful_GetFrameFromFile` simplifica el proceso manejando las operaciones de apertura de archivo, búsqueda y decodificación de frame en una sola llamada. Los cuatro argumentos son obligatorios: la ruta al archivo, la marca de tiempo para el seek, un flag `oldWay` (pase `false` para la ruta moderna de decodificación) y un selector de motor `MediaPlayerSourceMode` (`FFMPEG` o `File_DS`).

### Soluciones multiplataforma con X-Engine

Las aplicaciones .NET modernas a menudo necesitan ejecutarse en múltiples plataformas. El X-engine proporciona capacidades multiplataforma para extracción de frames de video:

#### Extraer frames como System.Drawing.Bitmap

El enfoque más común es extraer frames como objetos `System.Drawing.Bitmap`:

```csharp
using VisioForge.Core.MediaInfoReaderX;

public void ExtractFrameAsBitmap()
{
    // Extraer el frame al inicio del video (TimeSpan.Zero)
    var bitmap = MediaInfoReaderX.GetFileSnapshotBitmap("C:\\Videos\\sample.mp4", TimeSpan.Zero);
    
    // Extraer un frame a los 30 segundos del video
    var frame30sec = MediaInfoReaderX.GetFileSnapshotBitmap("C:\\Videos\\sample.mp4", TimeSpan.FromSeconds(30));
    
    // Guardar el frame extraído
    bitmap.Save("C:\\Output\\primer-frame.png");
    frame30sec.Save("C:\\Output\\frame-30seg.png");
}
```

#### Extraer frames como bitmaps de SkiaSharp

Para aplicaciones que usan SkiaSharp para procesamiento gráfico, puede extraer frames directamente como objetos `SKBitmap`:

```csharp
using VisioForge.Core.MediaInfoReaderX;
using SkiaSharp;

public void ExtractFrameAsSkiaBitmap()
{
    // Extraer el frame a los 15 segundos del video
    var skBitmap = MediaInfoReaderX.GetFileSnapshotSKBitmap("C:\\Videos\\sample.mp4", TimeSpan.FromSeconds(15));
    
    // Trabajar con el SKBitmap
    using (var image = SKImage.FromBitmap(skBitmap))
    using (var data = image.Encode(SKEncodedImageFormat.Png, 100))
    using (var stream = File.OpenWrite("C:\\Output\\frame-skia.png"))
    {
        data.SaveTo(stream);
    }
}
```

#### Guardar un fotograma por minuto como PNG

Una aplicación de consola completa: guarda nueve fotogramas como archivos PNG, uno por minuto de 0:30 a 8:30. `GetFileSnapshotSKBitmap` devuelve `null` cuando no hay fotograma en una posición, por ejemplo después del final del archivo, y esa posición se omite. `SKBitmap.Encode` escribe el PNG. En una película H.264 de 10 minutos y 1280x720, los nueve fotogramas tardaron unos tres segundos.

```csharp
using System;
using System.IO;
using SkiaSharp;
using VisioForge.Core;
using VisioForge.Core.MediaInfoReaderX;

await VisioForgeX.InitSDKAsync();
for (var sec = 30; sec < 540; sec += 60)
{
    using var frame = MediaInfoReaderX
        .GetFileSnapshotSKBitmap("movie.mp4",
            TimeSpan.FromSeconds(sec));
    if (frame == null) continue;
    using var png = frame.Encode(
        SKEncodedImageFormat.Png, 100);
    File.WriteAllBytes($"frame-{sec}.png",
        png.ToArray());
}
VisioForgeX.DestroySDK();
```

El proyecto completo es [extract-frames-short-console](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Player%20SDK%20X/_VideoTutorials/extract-frames-short-console), una aplicación de consola para Windows x64 que referencia los paquetes nativos del SDK para esa plataforma, `VisioForge.CrossPlatform.Core.Windows.x64` y `VisioForge.CrossPlatform.Libav.Windows.x64`. Los nombres de archivo son relativos al directorio de trabajo, así que coloque `movie.mp4` en la carpeta desde la que inicia la aplicación.

El tutorial en video crea una aplicación WPF con la misma llamada: reparte los fotogramas por el archivo, los muestra como miniaturas y los guarda como PNG.

<div class="video-wrapper">
  <iframe src="https://www.youtube.com/embed/2GXm1FzzOxA?controls=1" title="Extraer fotogramas de un video en C# WPF - tutorial de YouTube" frameborder="0" allowfullscreen></iframe>
</div>

[Código fuente en GitHub](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Player%20SDK%20X/_VideoTutorials/extract-frames-csharp-wpf)

??? note "Transcripción del video"

    **Qué vamos a construir**

    Vamos a extraer fotogramas y miniaturas de un archivo de video en una aplicación C# WPF, con el VisioForge Media Player SDK. Esto es lo que vamos a construir. Elija un archivo de video y cuántos fotogramas quiere. La aplicación los reparte de forma uniforme por el archivo, extrae cada uno y los muestra como miniaturas con su tiempo. Haga clic en una para verla a tamaño completo, y guarde un fotograma o todos como archivos PNG. Esta es la aplicación terminada, con ocho fotogramas de Big Buck Bunny, de la Blender Foundation, bajo una licencia Creative Commons Attribution.

    **Requisitos previos**

    Necesita Windows 10 u 11, y Visual Studio 2026 con la carga de trabajo de desarrollo de escritorio de .NET. El proyecto es una aplicación WPF en .NET 10. Y un archivo de video cuyo contenedor indique su duración, como hacen la mayoría de los archivos. La API de fotogramas es MediaInfoReaderX, y las mismas llamadas funcionan en macOS, Linux, Android e iOS.

    **Crear un proyecto WPF**

    En Visual Studio, cree un proyecto nuevo. Busque WPF y elija WPF Application para C#. Llame al proyecto ExtractFramesWpf. Elija .NET 10 y haga clic en Create. Visual Studio abre MainWindow.xaml, con el diseñador arriba y el XAML abajo.

    **Añadir los paquetes NuGet**

    Ahora añada tres paquetes NuGet. El propio Media Player SDK. CrossPlatform Core, el runtime de GStreamer sobre el que se construye el SDK. Y CrossPlatform Libav, con los códecs FFmpeg que decodifican la mayoría de los archivos de video. O use el NuGet Package Manager: haga clic derecho en el proyecto, Manage NuGet Packages, e instale VisioForge.DotNet.MediaPlayer desde la pestaña Browse. Después instale los paquetes Core y Libav para Windows x64. La pestaña Installed muestra los tres. Estos son los paquetes x64, así que establezca PlatformTarget en x64 en el archivo del proyecto.

    **Construir la ventana en XAML**

    La ventana se escribe en XAML: la barra de herramientas arriba, las miniaturas a la izquierda y la vista previa a la derecha, y el diseñador la dibuja de inmediato. La ventana nombra sus controladores Loaded y Closing. El grid tiene tres filas, la barra de herramientas, los fotogramas y una línea de estado, y dos columnas: las miniaturas, y la vista previa al doble de su ancho. La barra de herramientas contiene un cuadro de texto para el archivo con un botón de examinar, un control deslizante que elige de cuatro a dieciséis fotogramas con su valor al lado, y los botones Extract y Save all. Ambos botones empiezan desactivados: Extract hasta que el SDK se haya cargado, y Save all hasta que haya fotogramas. Las miniaturas son un ListBox. Su panel de elementos es un WrapPanel, así que llenan filas. Cada elemento es una imagen de 160 píxeles de ancho con su tiempo debajo, enlazada a un objeto Frame que escribimos a continuación. La vista previa es un solo Image a la derecha. Debajo de los fotogramas van la línea de estado y el botón Save frame.

    **El código subyacente**

    MainWindow.xaml.cs empieza con estos usings: los espacios de nombres de WPF, Microsoft.Win32 para los cuadros de diálogo, SkiaSharp para el mapa de bits del fotograma, y los espacios de nombres de VisioForge. Cada fotograma extraído es una clase pequeña: su posición en el archivo, el tiempo que mostrar, con milisegundos, el fotograma como bytes PNG, y la miniatura a la que se enlaza la lista. La ventana guarda una colección observable de fotogramas, que es el origen de elementos de la lista, y una sola fuente de tokens de cancelación, para un cierre durante una extracción.

    **Inicializar el SDK**

    Cuando se carga la ventana, ejecute await VisioForgeX.InitSDKAsync una vez y luego active Extract. Si la ventana se cerró entretanto, se cierra ahora que el SDK está listo.

    **Repartir los fotogramas por el archivo**

    El botón de examinar muestra un OpenFileDialog filtrado a archivos de video. Extract desactiva los botones, borra los fotogramas antiguos y espera a ExtractAsync con el archivo, el número del control deslizante y el token. Después vuelven los botones. ExtractAsync primero necesita la duración del archivo, y MediaInfoReaderX la lee. OpenAsync devuelve false cuando no puede leer el archivo, y el primer flujo de video lleva la duración. Un archivo sin flujo de video se detiene aquí con un mensaje, y también uno que no indique su duración. Luego un bucle, una pasada por fotograma. Divide el video en partes iguales y toma el centro de cada una, así que ningún fotograma cae en el primer o en el último momento del archivo. La línea de estado va contando.

    **Extraer un fotograma**

    Esta es toda la extracción: una llamada. GetFileSnapshotSKBitmap abre el archivo, salta a la posición, decodifica un fotograma y lo devuelve como un mapa de bits de SkiaSharp, o null cuando no hay fotograma ahí. Se bloquea mientras decodifica, así que se ejecuta en Task.Run, fuera del hilo de la interfaz. El mapa de bits se codifica a bytes PNG de inmediato y se libera. Cada fotograma que vuelve se une a la lista, con una miniatura decodificada a 320 píxeles de ancho: el doble de los 160 en pantalla, para que siga nítida en una pantalla de alta densidad. Por último, la línea de estado dice cuántos fotogramas salieron. LoadImage convierte los bytes PNG en una imagen de WPF. DecodePixelWidth la decodifica más pequeña para una miniatura, y cero mantiene el fotograma completo. Freeze la hace de solo lectura, lo que también la hace más barata de dibujar.

    **Previsualizar y guardar**

    Seleccionar una miniatura decodifica su fotograma completo en la vista previa y activa Save frame. Un archivo guardado se nombra con el tiempo del fotograma, con milisegundos, así que dos fotogramas cercanos nunca comparten nombre. Save frame muestra un SaveFileDialog con ese nombre, y escribe los bytes PNG tal como están, sin una segunda codificación. Un error de escritura va a la línea de estado. Save all pide una carpeta con OpenFolderDialog, nuevo en .NET 8, y escribe cada fotograma allí con su propio nombre.

    **Cerrar la ventana**

    Extract está desactivado mientras se carga el SDK y mientras se extraen fotogramas. Un cierre en ese momento cancela el token y espera: la llamada de instantánea vuelve sin fotograma, el bucle se detiene y la ventana se cierra sola. En caso contrario, DestroySDK libera el SDK.

    **Ejecutarla**

    Ejecute la aplicación desde Visual Studio. Una vez cargado el SDK, Extract está activado. Haga clic en el botón de examinar y elija el video. Haga clic en Extract. Los fotogramas llegan uno a uno, cada uno con su tiempo. Haga clic en una miniatura para ver el fotograma a tamaño completo. Save frame sugiere un nombre de archivo hecho del tiempo del fotograma. Guárdelo. Arrastre el control deslizante a dieciséis y extraiga de nuevo: el doble de fotogramas, más juntos. Save all pide una carpeta y escribe los dieciséis fotogramas allí, y la línea de estado dice dónde. Luego cierre la ventana.

    **Errores frecuentes**

    Algunos errores comunes. Llamar a GetFileSnapshotSKBitmap en el hilo de la interfaz: se bloquea mientras decodifica, y la ventana se congela. No comprobar si es null: más allá del final del archivo no hay fotograma. Un archivo en el que no se puede buscar: el fotograma viene entonces del principio, y el tiempo que lleva es el que pidió, no el que obtuvo. Algunos formatos dan el fotograma decodificable más cercano en vez del exacto. Y omitir el paquete Libav: la mayoría de los archivos de video entonces no se decodifican.

    **Próximos pasos**

    También hay guías para los mismos fotogramas como Bitmap o como bytes RGB sin procesar, para un reproductor de video completo con línea de tiempo, para encontrar un momento en un video describiéndolo en texto, y para desplegar los redists con su aplicación. El código fuente completo está en GitHub, y la documentación en visioforge.com/help. Gracias por ver el video.

#### Trabajar con datos RGB sin procesar

Para escenarios más avanzados o cuando necesita manipulación directa de píxeles, puede extraer frames como arrays de bytes RGB:

```csharp
using VisioForge.Core.MediaInfoReaderX;

public void ExtractFrameAsRGBArray()
{
    // GetFileSnapshotRGB devuelve Tuple<byte[], int, int>: píxeles + ancho + alto.
    var snapshot = MediaInfoReaderX.GetFileSnapshotRGB("C:\\Videos\\sample.mp4", TimeSpan.FromSeconds(20));
    byte[] rgbData = snapshot.Item1;
    int width = snapshot.Item2;
    int height = snapshot.Item3;

    // Procesar los datos RGB — el buffer contiene valores R, G, B por píxel; el ancho y
    // alto vienen directamente de la tupla, por lo que no hace falta consultar metadatos aparte.
}
```

## Mejores prácticas para extracción de frames de video

Al implementar extracción de frames de video en sus aplicaciones, considere estas mejores prácticas:

### Consideraciones de rendimiento

- Extraer frames puede ser intensivo en CPU, especialmente para videos de alta resolución
- Considere implementar mecanismos de caché para frames accedidos frecuentemente
- Para extracción por lotes, implementa procesamiento paralelo donde sea apropiado

```csharp
// Ejemplo de extracción de frames en paralelo
public void ExtractMultipleFramesInParallel(string videoPath, TimeSpan[] timestamps)
{
    Parallel.ForEach(timestamps, timestamp => {
        var bitmap = MediaInfoReaderX.GetFileSnapshotBitmap(videoPath, timestamp);
        bitmap.Save($"C:\\Output\\frame-{timestamp.TotalSeconds}.png");
    });
}
```

### Manejo de Errores

Siempre implementa manejo de errores adecuado al trabajar con archivos de video:

```csharp
public Bitmap SafeExtractFrame(string videoPath, TimeSpan position)
{
    try
    {
        return MediaInfoReaderX.GetFileSnapshotBitmap(videoPath, position);
    }
    catch (FileNotFoundException)
    {
        Console.WriteLine("Archivo de video no encontrado");
    }
    catch (InvalidOperationException)
    {
        Console.WriteLine("Posición inválida en el video");
    }
    catch (Exception ex)
    {
        Console.WriteLine($"Error extrayendo frame: {ex.Message}");
    }
    
    return null;
}
```

### Gestión de Memoria

La gestión adecuada de memoria es crucial, especialmente al trabajar con archivos de video grandes:

```csharp
public void ExtractFrameWithProperDisposal()
{
    Bitmap bitmap = null;
    try
    {
        bitmap = MediaInfoReaderX.GetFileSnapshotBitmap("C:\\Videos\\sample.mp4", TimeSpan.FromSeconds(5));
        // Procesar el bitmap...
    }
    finally
    {
        bitmap?.Dispose();
    }
}
```

## Aplicaciones comunes

La extracción de frames se usa en varias aplicaciones multimedia:

- **Reproductores de Video**: Generando miniaturas de vista previa
- **Librerías de Medios**: Creando miniaturas de video para vistas de galería
- **Análisis de Video**: Extrayendo frames para procesamiento de visión por computadora
- **Gestión de Contenido**: Creando imágenes de vista previa para activos de video
- **Edición de Video**: Proporcionando referencia visual para edición de línea de tiempo

## Conclusión

Extraer frames de archivos de video es una capacidad poderosa para desarrolladores .NET trabajando con contenido multimedia. Ya sea que esté construyendo aplicaciones específicas de Windows o soluciones multiplataforma, los métodos descritos en esta guía proporcionan formas eficientes de capturar y trabajar con frames de video.

Al entender los diferentes enfoques y seguir las mejores prácticas, puede implementar funcionalidad robusta de extracción de frames en sus aplicaciones .NET.

## Véase también

Una vez extraído un fotograma en cualquier marca de tiempo, se puede indexar y buscar en todo el archivo por su contenido:

- [Búsqueda semántica de vídeo](../../general/ai/semantic-video-search.md) — permite localizar un momento describiéndolo en texto simple y luego hacer seek a esa marca de tiempo para extraer el fotograma.
- [Detección de vocabulario abierto](../../general/ai/open-vocabulary-detection.md) — permite detectar cualquier objeto que se pueda nombrar en una indicación de texto, sin datos de entrenamiento.

---
Para más ejemplos de código y muestras, visite nuestro [repositorio de GitHub](https://github.com/visioforge/.Net-SDK-s-samples).