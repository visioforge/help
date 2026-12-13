---
title: Leer Info de Video en C# .NET — Duración, Codec, Streams
description: La API MediaInfoReader devuelve datos de video, audio, subtítulos, códigos FOURCC y etiquetas ID3 para analizar archivos en VisioForge.
tags:
  - Video Capture SDK
  - Media Player SDK
  - Video Edit SDK
  - .NET
  - Windows
  - Metadata
  - MP4
  - C#
primary_api_classes:
  - MediaInfoReader
  - MediaInfoReaderX
---

# Lectura de Información de Archivos de Medios en C\#

[Video Capture SDK .NET](https://www.visioforge.com/video-capture-sdk-net){ .md-button .md-button--primary target="_blank" } [Video Edit SDK .NET](https://www.visioforge.com/video-edit-sdk-net){ .md-button .md-button--primary target="_blank" } [Media Player SDK .NET](https://www.visioforge.com/media-player-sdk-net){ .md-button .md-button--primary target="_blank" }

## Introducción

Acceder a información detallada incrustada dentro de archivos de medios es esencial para desarrollar aplicaciones sofisticadas como reproductores de medios, editores de video, sistemas de gestión de contenido y herramientas de análisis de archivos. Entender propiedades como códecs, resolución, tasa de frames, tasa de bits, duración y etiquetas incrustadas permite a los desarrolladores construir software más inteligente y amigable para el usuario.

Esta guía demuestra cómo leer información completa de archivos de video y audio usando C# y la clase `MediaInfoReader`. Las técnicas mostradas son aplicables a varios proyectos .NET y proporcionan una base para manejar archivos de medios programáticamente.

## ¿Por qué extraer información de archivos de medios?

La información de archivos de medios sirve múltiples propósitos en el desarrollo de aplicaciones:

- **Experiencia de Usuario**: Mostrar detalles técnicos a usuarios en reproductores de medios
- **Verificaciones de Compatibilidad**: Verificar si los archivos cumplen con las especificaciones requeridas
- **Procesamiento Automatizado**: Configurar parámetros de codificación basándose en propiedades de origen
- **Organización de Contenido**: Catalogar bibliotecas de medios con metadatos precisos
- **Evaluación de Calidad**: Evaluar archivos de medios para problemas potenciales

## Guía de implementación

Exploremos el proceso de extracción de información de archivos de medios en un enfoque paso a paso. Los ejemplos asumen una aplicación WinForms con un control `TextBox` llamado `mmInfo` para mostrar la información extraída.

### Paso 1: Inicializar el lector de información de medios

El primer paso implica crear una instancia de la clase `MediaInfoReader`:

```csharp
// Importar el espacio de nombres necesario
using VisioForge.Core.MediaInfo; // Espacio de nombres para MediaInfoReader
using VisioForge.Core.Helpers;  // Espacio de nombres para TagLibHelper (opcional)

// Localizar los archivos redistribuibles del SDK en la carpeta de la aplicación (una vez, al iniciar, si despliega con los paquetes NuGet)
MediaInfoReader.ConfigureLocalRedist();

// Crear una instancia de MediaInfoReader
var infoReader = new MediaInfoReader();
```

Esta inicialización prepara al lector para procesar archivos de medios.

### Paso 2: Verificar la reproducibilidad del archivo (opcional)

Antes de profundizar en el análisis detallado, a menudo es útil verificar si el archivo es compatible:

```csharp
// Definir variables para mantener información potencial de error
FilePlaybackError errorCode;
string errorText;

// Especificar la ruta al archivo de medios
string filename = @"C:\ruta\a\tu\archivodemedio.mp4"; // Reemplazar con su ruta de archivo real

// Verificar si el archivo es reproducible
if (MediaInfoReader.IsFilePlayable(filename, out errorCode, out errorText))
{
    // Mostrar mensaje de éxito
    mmInfo.Text += "Estado: Este archivo parece ser reproducible." + Environment.NewLine;
}
else
{
    // Mostrar mensaje de error incluyendo el código de error y descripción
    mmInfo.Text += $"Estado: Este archivo podría no ser reproducible. Error: {errorCode} - {errorText}" + Environment.NewLine;
}

mmInfo.Text += "------------------------------------" + Environment.NewLine;
```

Esta verificación proporciona retroalimentación temprana sobre la integridad y compatibilidad del archivo.

### Paso 3: Extraer Información Detallada de Flujos

Ahora podemos extraer los metadatos ricos del archivo:

```csharp
try
{
    // Asignar el nombre de archivo al lector
    infoReader.Filename = filename;

    // Leer la información del archivo (true para análisis completo)
    infoReader.ReadFileInfo(true);

    // Procesar Flujos de Video
    mmInfo.Text += $"Se encontraron {infoReader.VideoStreams.Count} flujo(s) de video." + Environment.NewLine;
    
    for (int i = 0; i < infoReader.VideoStreams.Count; i++)
    {
        var stream = infoReader.VideoStreams[i];

        mmInfo.Text += Environment.NewLine;
        mmInfo.Text += $"--- Flujo de Video #{i + 1} ---" + Environment.NewLine;
        mmInfo.Text += $"  Códec: {stream.Codec}" + Environment.NewLine;
        mmInfo.Text += $"  Duración: {stream.Duration}" + Environment.NewLine;
        mmInfo.Text += $"  Dimensiones: {stream.Width}x{stream.Height}" + Environment.NewLine;
        mmInfo.Text += $"  FOURCC: {stream.FourCC}" + Environment.NewLine;
        
        if (stream.AspectRatio != null && stream.AspectRatio.Item1 > 0 && stream.AspectRatio.Item2 > 0)
        {
             mmInfo.Text += $"  Relación de Aspecto: {stream.AspectRatio.Item1}:{stream.AspectRatio.Item2}" + Environment.NewLine;
        }
        
        // VideoFrameRate es un struct (numerador/denominador) y no implementa IFormattable — formatear mediante .Value (double).
        mmInfo.Text += $"  Tasa de Frames: {stream.FrameRate.Value:F2} fps" + Environment.NewLine;
        mmInfo.Text += $"  Tasa de Bits: {stream.Bitrate / 1000.0:F0} kbps" + Environment.NewLine;
        mmInfo.Text += $"  Conteo de Frames: {stream.FramesCount}" + Environment.NewLine;
    }

    // Procesar Flujos de Audio
    mmInfo.Text += Environment.NewLine;
    mmInfo.Text += $"Se encontraron {infoReader.AudioStreams.Count} flujo(s) de audio." + Environment.NewLine;
    
    for (int i = 0; i < infoReader.AudioStreams.Count; i++)
    {
        var stream = infoReader.AudioStreams[i];

        mmInfo.Text += Environment.NewLine;
        mmInfo.Text += $"--- Flujo de Audio #{i + 1} ---" + Environment.NewLine;
        mmInfo.Text += $"  Códec: {stream.Codec}" + Environment.NewLine;
        mmInfo.Text += $"  Info del Códec: {stream.CodecInfo}" + Environment.NewLine;
        mmInfo.Text += $"  Duración: {stream.Duration}" + Environment.NewLine;
        mmInfo.Text += $"  Tasa de Bits: {stream.Bitrate / 1000.0:F0} kbps" + Environment.NewLine;
        mmInfo.Text += $"  Canales: {stream.Channels}" + Environment.NewLine;
        mmInfo.Text += $"  Tasa de Muestreo: {stream.SampleRate} Hz" + Environment.NewLine;
        mmInfo.Text += $"  Bits por Muestra (BPS): {stream.BPS}" + Environment.NewLine;
        mmInfo.Text += $"  Idioma: {stream.Language}" + Environment.NewLine;
    }

    // Procesar Flujos de Subtítulos
    mmInfo.Text += Environment.NewLine;
    mmInfo.Text += $"Se encontraron {infoReader.Subtitles.Count} flujo(s) de subtítulos." + Environment.NewLine;
    
    for (int i = 0; i < infoReader.Subtitles.Count; i++)
    {
        var stream = infoReader.Subtitles[i];

        mmInfo.Text += Environment.NewLine;
        mmInfo.Text += $"--- Flujo de Subtítulos #{i + 1} ---" + Environment.NewLine;
        mmInfo.Text += $"  Códec/Formato: {stream.Codec}" + Environment.NewLine;
        mmInfo.Text += $"  Nombre: {stream.Name}" + Environment.NewLine;
        mmInfo.Text += $"  Idioma: {stream.Language}" + Environment.NewLine;
    }
}
catch (Exception ex)
{
    // Manejar errores potenciales durante la lectura del archivo
    mmInfo.Text += $"{Environment.NewLine}Error leyendo info del archivo: {ex.Message}{Environment.NewLine}";
}
finally
{
    // Importante: Liberar el lector para liberar manejadores de archivo y recursos
    infoReader.Dispose();
}
```

El código itera a través de cada colección (`VideoStreams`, `AudioStreams` y `Subtitles`), extrayendo y mostrando información relevante para cada flujo encontrado.

### Paso 4: Extraer Etiquetas de Metadatos

Más allá de la información técnica del flujo, los archivos de medios a menudo contienen etiquetas de metadatos:

```csharp
// Leer Etiquetas de Metadatos
mmInfo.Text += Environment.NewLine + "--- Etiquetas de Metadatos ---" + Environment.NewLine;
try
{
    // Usar TagLibHelper para leer etiquetas del archivo
    var tags = TagLibHelper.ReadTags(filename);

    // Verificar si las etiquetas se leyeron exitosamente
    if (tags != null)
    {
        mmInfo.Text += $"Título: {tags.Title}" + Environment.NewLine;
        mmInfo.Text += $"Artista(s): {string.Join(", ", tags.Performers ?? new string[0])}" + Environment.NewLine;
        mmInfo.Text += $"Álbum: {tags.Album}" + Environment.NewLine;
        mmInfo.Text += $"Año: {tags.Year}" + Environment.NewLine;
        mmInfo.Text += $"Género: {string.Join(", ", tags.Genres ?? new string[0])}" + Environment.NewLine;
        mmInfo.Text += $"Comentario: {tags.Comment}" + Environment.NewLine;
    }
    else
    {
        mmInfo.Text += "No se encontraron etiquetas de metadatos estándar o no son legibles." + Environment.NewLine;
    }
}
catch (Exception ex)
{
    // Manejar errores durante la lectura de etiquetas
    mmInfo.Text += $"Error leyendo etiquetas: {ex.Message}" + Environment.NewLine;
}
```

### Paso 5: Leer los capítulos (tabla de contenido)

El lector multiplataforma `MediaInfoReaderX` expone los capítulos del archivo a través de `Info.Container.Chapters`. Los capítulos se leen de la tabla de contenido del contenedor, así que se admiten los archivos MKV y cualquier otro contenedor cuyo demultiplexor publique una. La lista está vacía cuando el archivo no tiene capítulos y nunca es `null`. Un origen abierto con `DeepDiscovery = true` o mediante el pipeline de reserva se lee sin su tabla de contenido, así que su lista también está vacía.

```csharp
using VisioForge.Core.MediaInfoReaderX;

var reader = new MediaInfoReaderX();

if (await reader.OpenAsync(filename))
{
    foreach (var chapter in reader.Info.Container.Chapters)
    {
        // EndTime es null cuando el archivo no da una hora de fin.
        Console.WriteLine($"{chapter.StartTime} - {chapter.EndTime}: {chapter.Title}");
    }
}
```

Cada capítulo lleva su título y su hora de inicio, y su hora de fin cuando el archivo la proporciona. Los capítulos de MP4 y MOV se leen en Windows, macOS, Mac Catalyst, iOS, tvOS y Android, desde la pista de capítulos de QuickTime o, si el archivo no la tiene, desde la caja `chpl` de Nero, donde un capítulo termina al empezar el siguiente y el último al final del archivo. En Linux el SDK usa el GStreamer de la distribución, que no expone los capítulos de MP4, así que allí la lista queda vacía.

## Mejores prácticas para análisis de archivos de medios

Al implementar análisis de archivos de medios en sus aplicaciones, considere estas mejores prácticas:

### Manejo de errores

Siempre envuelva las operaciones de archivo en bloques try-catch apropiados. Los archivos de medios pueden estar corruptos, inaccesibles o en formatos inesperados, lo que podría causar excepciones.

```csharp
try {
    // Operaciones con archivos de medios
}
catch (Exception ex) {
    // Registrar error y proporcionar retroalimentación al usuario
}
```

### Gestión de recursos

Libere apropiadamente los objetos que acceden a recursos de archivo para prevenir problemas de bloqueo de archivos:

```csharp
using (var infoReader = new MediaInfoReader())
{
    // Usar el lector
}
// O manualmente en un bloque finally
try {
    // Operaciones
}
finally {
    infoReader.Dispose();
}
```

### Consideraciones de rendimiento

Para bibliotecas de medios grandes, considere:

1. Implementar mecanismos de caché para análisis repetidos
2. Usar hilos de fondo para procesamiento para mantener la UI responsiva
3. Limitar la profundidad del análisis para escaneos rápidos iniciales

## Componentes requeridos

Para una implementación exitosa, asegúrese de que su proyecto incluya las dependencias necesarias según lo especificado en la documentación del SDK.

## Conclusión

Extraer información de archivos de medios es una capacidad poderosa para desarrolladores que construyen aplicaciones que trabajan con contenido de audio y video. Con las técnicas descritas en esta guía, puede acceder a propiedades técnicas detalladas y etiquetas de metadatos para mejorar la funcionalidad de su aplicación.

La clase `MediaInfoReader` proporciona una manera conveniente y eficiente de extraer los metadatos necesarios, permitiéndole construir características de manejo de medios más sofisticadas en sus aplicaciones C#.

Para escenarios más avanzados, explore las capacidades completas del SDK y consulte la documentación detallada. Puede encontrar ejemplos de código adicionales y muestras en GitHub para expandir aún más sus capacidades de procesamiento de archivos de medios.
