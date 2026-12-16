---
title: "Detección de piratería de video con huellas digitales en C#"
description: "Añada detección de piratería de video en C# con el Video Fingerprinting SDK: genere una huella de cada título, escanee subidas y lea las posiciones."
tags:
  - Video Fingerprinting SDK
  - .NET
  - Windows
  - macOS
  - Linux
  - Fingerprinting
  - C#
  - MP4
primary_api_classes:
  - VFPAnalyzer
  - VFPFingerprintSource
  - VFPFingerPrint

---

# Detección de piratería de video con huellas digitales en C\#

Para incorporar la detección de piratería de video a su propia plataforma, use una biblioteca en lugar de escribir usted mismo la visión por computadora: el Video Fingerprinting SDK de VisioForge calcula las huellas digitales y busca una huella dentro de otra desde C#. Genere la huella digital de cada título propio una sola vez y almacene las huellas en un catálogo; después genere la huella de cada archivo subido por el usuario y búsquela en el catálogo. Las posiciones de las coincidencias muestran dónde una subida reutiliza un título.

## Cómo funciona la detección de piratería de video

1. **Genere la huella digital de cada título propio una sola vez.** Genere una huella de búsqueda para cada película y guárdela con su identificador de título. Es un trabajo por lotes que se hace una sola vez; añadir una subida al catálogo no vuelve a leer los archivos del catálogo.
2. **Genere la huella digital de cada subida.** Cuando llega un archivo, genere una huella de búsqueda para él.
3. **Escanee cada subida contra el catálogo.** Para cada título del catálogo, llame a `VFPAnalyzer.SearchAsync`. La huella digital con menos muestras es la aguja y la otra es el pajar.
4. **Decida y registre.** Un resultado es la lista de posiciones de inicio donde coincide la aguja. Guarde el identificador de título y las posiciones para su revisión; solo se informa de una coincidencia cuando la puntuación de diferencia es inferior al `maxDifference` que indique.

El resto de esta página muestra cada paso en código y, después, un programa completo que los reúne.

## Instalación e inicialización

Añada los paquetes correspondientes al sistema operativo y la arquitectura para los que compila:

- **Todas las plataformas:** `VisioForge.DotNet.Core` y `VisioForge.DotNet.Core.Redist.VideoFingerprinting` (el motor de huellas digitales).
- **Windows x64:** `VisioForge.CrossPlatform.Core.Windows.x64` y `VisioForge.CrossPlatform.Libav.Windows.x64`; en Windows ARM64 o x86, use los paquetes `arm64` o `x86`.
- **macOS:** `VisioForge.CrossPlatform.Core.macOS`.
- **Linux:** `VisioForge.CrossPlatform.Core.Linux.x64` o `VisioForge.CrossPlatform.Core.Linux.arm64`, además de los paquetes de GStreamer del sistema que se describen en la sección de configuración de Linux de [Primeros pasos](getting-started.md).

En Windows, los paquetes CrossPlatform y Libav proporcionan los binarios nativos de decodificación; en macOS, `VisioForge.CrossPlatform.Core.macOS` incluye GStreamer; en Linux, la decodificación usa los paquetes de GStreamer del sistema instalados. Sin ese entorno nativo, la fuente no se puede abrir y todas las llamadas de huella digital devuelven `null`. En Windows, el framework de destino del proyecto necesita el sufijo `-windows` (`net10.0-windows`), en macOS `-macos`; un destino `net10.0` sin sufijo es la compilación para Linux. El paquete opcional de almacenamiento en MongoDB es `VisioForge.DotNet.VideoFingerprinting.MongoDB`.

Inicialice el SDK una vez al iniciar el proceso, establezca la clave de licencia y destrúyalo al cerrar:

```csharp
using VisioForge.Core;
using VisioForge.Core.VideoFingerPrinting;

await VisioForgeX.InitSDKAsync();
VFPAnalyzer.SetLicenseKey("TRIAL"); // reemplace con su clave de licencia
// ... trabajo ...
VisioForgeX.DestroySDK();
```

## Genere la huella digital de cada título propio

Una huella de búsqueda se genera con `VFPAnalyzer.GetSearchFingerprintForVideoFileAsync`:

```csharp
using VisioForge.Core.VideoFingerPrinting;

var source = new VFPFingerprintSource(titlePath);

var titleFp = await VFPAnalyzer.GetSearchFingerprintForVideoFileAsync(
    source,
    error => Console.WriteLine(error),
    progress => Console.WriteLine($"Indexing {titlePath}: {progress}%"));

if (titleFp != null)
{
    titleFp.Tag = titleId;
    titleFp.Save(Path.Combine(catalogDir, titleId + ".vsigx"));
}
```

Qué debe saber sobre esta llamada:

- `new VFPFingerprintSource(path)` lee la duración del contenedor y establece `StopTime` y `OriginalDuration` en la duración completa. El constructor lanza `FileNotFoundException` si el archivo no existe. Establezca `StartTime` y `StopTime` para analizar solo un rango del archivo, por ejemplo para omitir una introducción o unos créditos largos.
- `GetSearchFingerprintForVideoFileAsync` devuelve `null` cuando el archivo no se puede analizar. El motivo se pasa al callback de error; el callback de progreso informa de 0 a 100.
- `VFPFingerPrint.Save(path)` escribe un archivo `.vsigx`: JSON con los metadatos y los datos binarios de la huella. `VFPFingerPrint.Load(path)` y `Load(byte[])` lo vuelven a leer, y `Save()` devuelve la misma carga útil como `byte[]` para su propio almacenamiento. La huella contiene `ID`, `OriginalFilename`, `Duration`, `OriginalDuration`, `Width`, `Height`, `FrameRate`, `Tag` y `IgnoredAreas`.
- Las huellas digitales son de versión 2 de forma predeterminada: `Version = 2` y `SupportsMirrorDetection = true`. Incluyen detección de espejo, que puede consultar explícitamente (vea más abajo).
- Tamaño: la huella almacena una muestra de 112 bytes por cada 100 ms de video, es decir, 1.12 KB por segundo de video, unos 4 MB por hora. Un catálogo de cien películas de 90 minutos ocupa aproximadamente 600 MB en memoria si lo carga entero.
- Ambos métodos de huella digital decodifican con decodificadores de software (`DisableHWDecoders = true`, `UseAdvancedEngine = false`), así que la indexación es trabajo de CPU y corresponde a un proceso por lotes en segundo plano, no a una solicitud de subida.

### Dónde guardar el catálogo

- **Archivos `.vsigx` sueltos**: un archivo por título, como en el fragmento anterior. Son sencillos de inspeccionar y de añadir títulos.
- **`VFPFingerPrintDB`**: un catálogo en un solo archivo de elementos `VFPFingerPrint`. `Items` es la lista; `Save(file)` y `Load(file)` leen y escriben el catálogo completo; `ContainsFile(source)` y `GetFingerprint(source)` comparan por `OriginalFilename` y por las áreas ignoradas. `Load` devuelve una base de datos vacía cuando el archivo está dañado.
- **MongoDB**: el paquete opcional `VisioForge.DotNet.VideoFingerprinting.MongoDB` proporciona `VideoFingerprintDB` (el constructor recibe un nombre de base de datos y, opcionalmente, una cadena de conexión), que almacena las huellas en GridFS. `Upload(fingerprint)` guarda una, `LoadFromDB()` las carga todas en `Items`, y `RemoveByID` / `RemoveByName` eliminan entradas.

Estas clases almacenan y recuperan huellas digitales. Ninguna busca en un catálogo por usted; el bucle de búsqueda es la siguiente sección. Consulte [Integración de base de datos](database-integration.md) para ver esquemas y código.

## Escanee subidas de usuarios en busca de coincidencias

Cargue el catálogo una vez y compare cada subida con todos los títulos:

```csharp
// catálogo: titleId -> VFPFingerPrint, cargado una vez al inicio
var upload = await VFPAnalyzer.GetSearchFingerprintForVideoFileAsync(
    new VFPFingerprintSource(uploadPath),
    error => Console.WriteLine(error));

if (upload == null)
{
    return; // el callback de error imprimió la causa
}

const int maxDifference = 500;

foreach (var (titleId, title) in catalog)
{
    // Toda la aguja debe coincidir con un tramo continuo del pajar, así que
    // la huella digital con menos muestras es la aguja.
    bool uploadIsShort = upload.Data.Length <= title.Data.Length;
    var needle = uploadIsShort ? upload : title;
    var haystack = uploadIsShort ? title : upload;

    var positions = await VFPAnalyzer.SearchAsync(
        needle, haystack, needle.Duration, maxDifference, allowMultipleFragments: true);

    if (positions.Count == 0)
    {
        continue;
    }

    string where = uploadIsShort ? $"title {titleId}" : "the upload";
    foreach (var at in positions)
    {
        Console.WriteLine($"Match for {titleId}: {at:hh\\:mm\\:ss} in {where}");
    }
}
```

Los roles de `needle` y `haystack` dependen de qué huella digital tiene menos muestras (`Data.Length`):

- **Subida más corta que el título** (un clip, un extracto). La subida es la aguja y el título es el pajar. Cada `TimeSpan` devuelto es el inicio de una aparición coincidente dentro del título. Toda la aguja debe coincidir con un tramo continuo del pajar, así que un tráiler montado con muchas escenas no coincide como una sola aguja.
- **Subida de la misma longitud o más larga** (una resubida completa, posiblemente con una introducción). El título es la aguja y la subida es el pajar. Cada `TimeSpan` devuelto es el inicio del título dentro del archivo subido.

Si la subida es una compilación editada de varios extractos, ninguna búsqueda individual los encuentra todos; solo se informa de un tramo que coincida con la aguja de principio a fin.

Para detectar subidas que contienen solo extractos cortos de un título largo, conserve la huella digital del título completo e indexe también ventanas más cortas: genere una huella para cada ventana del título estableciendo `StartTime` y `StopTime` en su propio `VFPFingerprintSource`. Una ventana coincide solo cuando se encuentra por completo dentro de un tramo continuo del pajar, así que una ventana que cruza un corte en una subida compilada no encuentra coincidencia. Elija la longitud de la ventana y el paso entre inicios de ventana de modo que la ventana más el paso no supere el extracto más corto que desea detectar: una cuadrícula de 1 minuto sin solapamiento no detecta extractos de menos de dos minutos que cruzan un límite, mientras que ventanas de 1 minuto con 30 segundos de solapamiento siempre caben en un extracto de 90 segundos o más. Un tráiler montado con muchas escenas cortas coincide solo si un plano contiene una ventana completa. Busque cada ventana con la misma regla de longitud anterior: compare `Data.Length` y haga que la huella más corta sea la aguja, de modo que una ventana sea la aguja dentro de una subida más larga, y una subida más corta que la ventana sea la aguja dentro de esa ventana.

## Umbral y qué devuelve una coincidencia

`VFPAnalyzer.SearchAsync(needle, haystack, duration, maxDifference, allowMultipleFragments)` devuelve `Task<List<TimeSpan>>`:

- **El resultado** es la lista de posiciones de inicio, en orden temporal, con una resolución de 100 ms (múltiplos de 100 ms). Está vacía cuando nada queda por debajo del umbral o cuando alguna de las dos huellas digitales no tiene datos.
- **Las posiciones son relativas al inicio del rango analizado.** Si el `VFPFingerprintSource` del pajar tenía establecido `StartTime`, súmelo de nuevo para obtener la posición en el archivo.
- **`duration`** es la longitud del fragmento que se usa para separar las apariciones. Un valor inferior a la longitud de la huella de la aguja se trata como la longitud propia de la aguja. Con `allowMultipleFragments: true` las apariciones no se solapan; con `false` el resultado contiene solo la mejor coincidencia.
- **Toda la aguja debe caber dentro del pajar.** Una huella de búsqueda descarta el último segundo parcial de su video, así que hasta 0.9 segundos de la aguja, y nunca más de una décima parte de ella, pueden sobresalir del final del pajar.
- **`maxDifference`** es la mayor puntuación de diferencia media aceptada como coincidencia; los valores más bajos exigen coincidencias más cercanas. No es un porcentaje. Las aplicaciones de demostración usan de 200 a 1000 en MMT (predeterminado 500, control deslizante en `MMT/MainWindow.xaml`) y de 200 a 2000 en MMT Live (predeterminado 1100). Empiece por 500: bájelo cuando coincidan subidas no relacionadas, súbalo cuando se pasen por alto resubidas reales.
- **No se devuelve ninguna puntuación junto con las posiciones.** `SearchAsync` informa de dónde está una coincidencia, no de cuánto se aproxima. Cuando su cola de revisión necesite la puntuación, llame al método síncrono `VFPSearch.Search(needle, 0, haystack, 0, out double difference, maxDifference)`: devuelve la posición en segundos de la mejor coincidencia (`int.MaxValue` cuando nada queda por debajo del umbral) y la puntuación de diferencia en `difference`.
- **Espejos.** Las huellas digitales creadas por el SDK actual son de versión 2 y admiten detección de espejo. `VFPSearch.SearchMirror(needle, haystack)` devuelve un `VFPComparisonResult` con `TimeOffset` (en segundos), `Difference` y `MirrorMode` (ninguno, horizontal, vertical o ambos para una rotación de 180 grados), de modo que puede registrar cuándo se volteó una copia. `Success` solo indica que la búsqueda se ejecutó sobre dos huellas utilizables; no es un veredicto de coincidencia. Una coincidencia es un `Difference` por debajo del umbral que elija, igual que `maxDifference` decide para `SearchAsync`.

Una sola llamada busca una aguja contra un pajar. No hay ningún valor de confianza por coincidencia más allá de la puntuación de diferencia, y el umbral es la única regla de aceptación; calíbrelo con su propio material, con copias recodificadas y escaladas de sus títulos como positivos verdaderos y subidas no relacionadas como negativos.

## Superposiciones, recortes y subidas redimensionadas

Las resubidas suelen venir transcodificadas, redimensionadas y recodificadas, y las plataformas a menudo graban un logotipo o un banner directamente en el video. El SDK está diseñado para encontrar coincidencias tras esas transformaciones; tres opciones de `VFPFingerprintSource` gestionan las partes fijas:

- **`IgnoredAreas`**: rectángulos que se ponen a cero en cada fotograma que procesa el analizador antes de calcular la huella digital. Úselos para el logotipo de quien sube el archivo, un banner de la plataforma o un contador integrado. `new Rect(left, top, right, bottom)` usa coordenadas en píxeles del fotograma final analizado: el recorte (`CustomCropSize`) y el redimensionamiento (`CustomResolution`) se aplican antes de la máscara, así que, si establece alguno de los dos, mida el rectángulo sobre el fotograma recortado y redimensionado. En macOS y Linux la máscara recorta el rectángulo al fotograma, de modo que un rectángulo que se extienda más allá del borde del fotograma enmascara solo su parte dentro del fotograma; en Windows todos los rectángulos deben quedar dentro del fotograma. Las subidas llegan con resoluciones desconocidas, así que establezca el mismo `CustomResolution` en títulos y subidas y coloque el rectángulo en ese espacio fijo. La lista se guarda con la huella de búsqueda. Aplique la máscara a la misma región en el título solo si la superposición forma parte del original también.
- **`CustomCropSize`**: recorta los bordes del fotograma antes del análisis, por ejemplo para eliminar un letterbox o una marca de agua en el borde.
- **`CustomResolution`**: redimensiona los fotogramas a un tamaño fijo antes del análisis (`new Size(640, 360)`), lo que estandariza los fotogramas y reduce el trabajo de conversión y de huella digital por fotograma; la decodificación sigue ejecutándose a la resolución de origen.

```csharp
using VisioForge.Core.Types;          // Rect, Size

var source = new VFPFingerprintSource(videoPath);
// Redimensionar a 640x360 y enmascarar una marca de agua fija de 100x33 en
// la esquina inferior derecha de ese fotograma. Úselo para títulos y subidas.
source.CustomResolution = new Size(640, 360);
source.IgnoredAreas.Add(new Rect(540, 327, 640, 360));
```

Use el mismo `CustomResolution` en títulos y subidas para que ambos se analicen con el mismo tamaño de fotograma y el mismo rectángulo de máscara se aplique a los dos. Añada `CustomCropSize` solo donde la geometría esté presente en ambos.

## Ejecute la detección de piratería de video como servicio en segundo plano

El SDK es una biblioteca en proceso. No tiene endpoint REST, ni índice de catálogo, ni cola, así que el servicio a su alrededor es suyo: un hook de subida, almacenamiento temporal de archivos, el catálogo, el bucle de búsqueda, una tabla de resultados y un paso de revisión. Las piezas que el SDK resuelve son el formato de la huella digital y la comparación; las piezas que no proporciona son:

- **La indexación del catálogo y la búsqueda son un bucle en su código.** No hay ningún índice nativo ni búsqueda aproximada de vecinos más cercanos. Cada entrada del catálogo es una llamada a `SearchAsync` contra la subida. La [muestra MMT](samples/mmt.md) hace exactamente esto: guarda las huellas digitales en un `VFPFingerPrintDB`, genera la huella de cada archivo una sola vez y llama a `SearchAsync(ad, broadcast, ad.Duration, sliderValue, true)` para cada fragmento y cada grabación.
- **`SearchAsync` ejecuta la búsqueda nativa en un hilo del grupo de subprocesos** (`Task.Run`), así que `await` no bloquea el hilo de su solicitud. Las muestras la llaman con un par cada vez; cuántas subidas o títulos busca en paralelo su servicio es decisión suya y debe probarse en carga con su hardware.
- **La decodificación domina el costo.** Ambos métodos de huella digital usan decodificación por software. El [tutorial de búsqueda de fragmentos](samples/how-to-search-one-video-fragment-in-another.md) midió un clip de 10 segundos en 480p buscado en 2 horas 18 minutos de video 720p, y encontró las cinco apariciones en unos nueve minutos en la máquina de prueba. Indexe los títulos en un trabajo por lotes, genere una sola vez la huella de cada subida en un proceso de trabajo y mantenga la búsqueda fuera de la ruta de solicitud atendida de forma síncrona.
- **El catálogo vive en memoria durante la búsqueda.** Las huellas digitales ocupan unos 4 MB por hora de video; cargue los títulos una vez por proceso y reutilícelos entre subidas. Guarde el catálogo como archivos `.vsigx`, `VFPFingerPrintDB` o MongoDB GridFS, según lo que mejor se adapte a sus operaciones.
- **Guarde la evidencia.** Registre en su propia base de datos el identificador de la subida, el identificador del título coincidente, las posiciones, el umbral y la fecha, y envíe el resultado a un paso de revisión antes de cualquier aviso de retirada.

## Ejemplo completo

Este programa de consola hace ambas tareas: indexa cada `.mp4` de `titles/` una sola vez en `catalog/*.vsigx` y después genera la huella de cada `.mp4` de `uploads/` y lo busca contra cada título del catálogo. Las posiciones se imprimen como `hh:mm:ss`.

```csharp
using System;
using System.Collections.Generic;
using System.IO;
using VisioForge.Core;
using VisioForge.Core.VideoFingerPrinting;
using static VisioForge.Core.VideoFingerPrinting.VFPAnalyzer;

await VisioForgeX.InitSDKAsync();
try
{
    SetLicenseKey("TRIAL");

    string titlesDir = args.Length > 0 ? args[0] : "titles";
    string uploadsDir = args.Length > 1 ? args[1] : "uploads";
    string catalogDir = args.Length > 2 ? args[2] : "catalog";
    Directory.CreateDirectory(catalogDir);

    // 1. Indexar cada título una sola vez y guardar su huella como archivo .vsigx.
    var catalog = new Dictionary<string, VFPFingerPrint>();
    foreach (var titlePath in Directory.GetFiles(titlesDir, "*.mp4"))
    {
        string id = Path.GetFileNameWithoutExtension(titlePath);
        string fpPath = Path.Combine(catalogDir, id + ".vsigx");

        if (!File.Exists(fpPath))
        {
            var titleFp = await GetSearchFingerprintForVideoFileAsync(
                new VFPFingerprintSource(titlePath), Console.WriteLine);
            if (titleFp == null)
            {
                continue;
            }
            titleFp.Save(fpPath);
        }

        catalog[id] = VFPFingerPrint.Load(fpPath);
    }
    Console.WriteLine($"Catalog: {catalog.Count} title(s)");

    // 2. Generar la huella de cada subida una sola vez y buscarla contra cada título.
    const int maxDifference = 500;
    foreach (var uploadPath in Directory.GetFiles(uploadsDir, "*.mp4"))
    {
        var upload = await GetSearchFingerprintForVideoFileAsync(
            new VFPFingerprintSource(uploadPath), Console.WriteLine);
        if (upload == null)
        {
            continue;
        }

        bool flagged = false;
        foreach (var (titleId, title) in catalog)
        {
            bool uploadIsShort = upload.Data.Length <= title.Data.Length;
            var needle = uploadIsShort ? upload : title;
            var haystack = uploadIsShort ? title : upload;

            var positions = await SearchAsync(
                needle, haystack, needle.Duration, maxDifference, true);
            if (positions.Count == 0)
            {
                continue;
            }

            flagged = true;
            string where = uploadIsShort ? $"title {titleId}" : "the upload";
            foreach (var at in positions)
            {
                Console.WriteLine(
                    $"{Path.GetFileName(uploadPath)} matches {titleId} at {at:hh\\:mm\\:ss} in {where}");
            }
        }

        if (!flagged)
        {
            Console.WriteLine($"{Path.GetFileName(uploadPath)}: no match");
        }
    }
}
finally
{
    VisioForgeX.DestroySDK();
}
```

Cree las carpetas junto al programa, coloque sus películas en `titles/` y las subidas de prueba en `uploads/`, y ejecute `dotnet run`. El archivo de proyecto necesita los paquetes indicados en [Instalación e inicialización](#instalacion-e-inicializacion); el proyecto de tutorial [find-clip-short-console](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Video%20Fingerprinting%20SDK/_VideoTutorials/find-clip-short-console) es una referencia completa para Windows x64. Sin clave de licencia, el SDK funciona en modo de prueba. En Windows, la prueba muestra un diálogo modal «Unregistered version of Video Fingerprinting SDK!» en la primera llamada de huella digital, una vez por proceso, y la llamada se bloquea hasta que haga clic en OK; haga clic en OK en esta ejecución de consola y establezca una clave de licencia para cualquier servicio o proceso de trabajo sin interfaz.

## Aplicaciones de ejemplo

Las aplicaciones listas para usar del SDK cubren los componentes básicos mostrados arriba:

- **[MMT — Herramienta de Monitoreo de Medios](samples/mmt.md)** ([GitHub](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Video%20Fingerprinting%20SDK/MMT)): la demo que ejecuta el bucle del catálogo; genera y almacena en caché una huella digital por archivo en `VFPFingerPrintDB`, después busca cada fragmento contra cada grabación con `SearchAsync` y muestra las posiciones encontradas. Usa la misma secuencia de llamadas que la detección de resubidas, con el catálogo guardando las agujas cortas (anuncios) que se buscan dentro de las grabaciones más largas.
- **[DVS — Escáner de videos duplicados](samples/dvs.md)** ([GitHub](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Video%20Fingerprinting%20SDK/DVS)): el caso de video completo; compara cada par con `VFPAnalyzer.Compare` y agrupa los duplicados. Úselo cuando necesite encontrar copias que ya están en un archivo en lugar de buscar una subida nueva.
- **[MMT Live](samples/mmt-live.md)** ([GitHub](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Video%20Fingerprinting%20SDK/MMT%20Live)): la versión en tiempo real del bucle de monitoreo, para una transmisión en vivo o una emisión en lugar de archivos en disco.
- **[find-clip-short-console](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Video%20Fingerprinting%20SDK/_VideoTutorials/find-clip-short-console)**: la búsqueda mínima en consola de un clip en un video (el código del [tutorial de búsqueda de fragmentos](samples/how-to-search-one-video-fragment-in-another.md)).
- **[VFP Gen](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Video%20Fingerprinting%20SDK/Console/vfp_gen)** y **[VFP Search](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Video%20Fingerprinting%20SDK/Console/vfp_search)**: herramientas de línea de comandos que escriben una huella digital `.vsigx` y buscan una huella guardada dentro de otra.

El SDK no incluye un servicio de detección de resubidas listo para usar ni una API REST alojada; el programa completo anterior es la forma que debe adaptar.

## Próximos pasos

- [Detección de contenido de video pirata](https://www.visioforge.com/es/detecting-pirated-video-content): cómo el SDK marca subidas pirateadas — flujo de trabajo, datos rápidos y un ejemplo en C#.
- [Entendiendo la huella digital de video](../understanding-video-fingerprinting.md): cómo funcionan las huellas digitales y la comparación.
- [Casos de uso de la huella digital de video](../use-cases.md): escenarios de protección de derechos de autor, detección de anuncios y deduplicación de archivos.
- [Cómo comparar dos archivos de video](samples/how-to-compare-two-video-files.md): la guía de comparación de video completo.
- [Integración de base de datos](database-integration.md): almacenar huellas digitales en MongoDB, SQL Server y PostgreSQL.
- [Documentación del Video Fingerprinting SDK](../index.md): descripción general del SDK, plataformas compatibles y todas las guías.
- [Referencia de API](api.md): la API .NET completa.
- [Página del producto](https://www.visioforge.com/es/video-fingerprinting-sdk)
