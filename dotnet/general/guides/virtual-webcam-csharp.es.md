---
title: "Cámara virtual en C# para Windows: Teams, Zoom, navegadores"
description: Cree una cámara virtual en Windows con C# y envíe sus fotogramas para que Teams, Zoom, OBS y los navegadores vean una webcam. DirectShow, formatos y límites.
sidebar_label: Cámara virtual en C#
tags:
  - Virtual Camera SDK
  - .NET
  - C#
  - Windows
  - Virtual Camera
  - Webcam
  - Teams
  - Zoom
  - OBS
  - DirectShow
primary_api_classes:
  - VirtualVideoWriter
  - VirtualAudioWriter
---

# Envíe fotogramas desde su aplicación C# a Teams, Zoom y los navegadores como webcam virtual

[Virtual Camera SDK](https://www.visioforge.com/virtual-camera-sdk){ .md-button .md-button--primary target="_blank" }

Su aplicación dibuja un fotograma cada 33 ms, y Microsoft Teams, Zoom o un navegador deben mostrar esa imagen como una webcam. La biblioteca Virtual Camera SDK gestiona por usted la parte del dispositivo: añada el paquete NuGet `VisioForge.DotNet.VirtualCamera`, pase cada fotograma renderizado a `VirtualVideoWriter`, y esas aplicaciones muestran **VisioForge Virtual Camera** como una webcam normal. Un filtro de origen DirectShow en modo usuario, `VisioForge_Virtual_Camera_x64.ax` del paquete redist, es ese dispositivo: no escribe ningún grafo DirectShow, ni un controlador del kernel, ni una fuente de medios de Media Foundation.

El programa de consola siguiente se compila con el paquete publicado: envía fotogramas de 1280x720 a 30 fps y termina tras 30 segundos. El resto de la página cubre los formatos y límites de entrada, el micrófono virtual, qué aplicaciones ven la cámara y las licencias.

## Cómo funciona la API push

```mermaid
graph LR
    app["Aplicación C#: fotograma renderizado"] --> writer["VirtualVideoWriter"]
    writer -->|"memoria compartida: VideoStream1"| filter["VisioForge Virtual Camera: filtro de origen DirectShow"]
    filter --> apps["Teams, Zoom, navegadores, OBS, aplicaciones DirectShow"]
```

`VirtualVideoWriter` copia cada fotograma en un anillo de tres ranuras en memoria compartida. El filtro de origen VisioForge Virtual Camera, un componente COM en modo usuario que se ejecuta dentro de la aplicación que lee la cámara, toma el fotograma más reciente de ese búfer y lo sirve como dispositivo de webcam. El proceso que envía fotogramas no necesita ventana ni bomba de mensajes, así que una aplicación de consola funciona. El filtro se registra una vez en el equipo y se encarga de la parte del dispositivo: usted nunca construye un grafo DirectShow, y no hay controlador ni archivo INF que instalar.

La cámara anuncia video YUY2, tamaños de 320x180 a 4096x2160 y velocidades de fotogramas de 1 a 60 fps.

## Qué necesita

- **Windows 10 (versión 1809 o posterior) o Windows 11**, x64 o ARM64.
- **`VisioForge.DotNet.VirtualCamera`** — la API push (`VirtualVideoWriter`, `VirtualAudioWriter`) del espacio de nombres `VisioForge.VirtualCamera`. Tiene como destino .NET Framework 4.7.2, .NET 8 en Windows y .NET 10 en Windows, y no depende del resto del SDK de VisioForge.
- **Filtros nativos de un paquete redist** — la aplicación consumidora carga la versión del filtro que coincide con su propia arquitectura. En Windows x64 es `VisioForge.DotNet.Core.Redist.VirtualCamera.x64`: incluye `VisioForge_Virtual_Camera_x64.ax`, `VisioForge_Virtual_Audio_Card_x64.ax` y las DLL que cargan, y atrae `VisioForge.DotNet.Core.Redist.Shared.x64` con `VisioForge_MFPX64.dll`, la conversión nativa que usan los envíos BGRA y BGR24. En Windows ARM64, Edge, Chrome, Teams, Zoom y OBS nativos para ARM64 cargan la versión arm64, así que haga referencia también a `VisioForge.DotNet.Core.Redist.VirtualCamera.arm64` y registre su `VisioForge_Virtual_Camera_arm64.ax` y `VisioForge_Virtual_Audio_Card_arm64.ax` junto a los filtros x64 que cargan las aplicaciones x64 bajo emulación. Una aplicación emisora de 32 bits usa `Redist.VirtualCamera.x86` y solo llega a consumidores de 32 bits; una aplicación emisora nativa para ARM64 escribe el flujo de 64 bits y, si llama a `PushFrameBgra` o `PushFrameBgr24`, referencia también `VisioForge.DotNet.Core.Redist.Shared.arm64` para la conversión de color.
- **Una clave de licencia de Virtual Camera SDK** para eliminar la franja TRIAL; consulte [Licencias](#licencias).

```xml
<PackageReference Include="VisioForge.DotNet.VirtualCamera" Version="[2026.12.15]" />
<PackageReference Include="VisioForge.DotNet.Core.Redist.VirtualCamera.x64" Version="[2026.12.15]" />
```

Compile la aplicación emisora como **x64** (o ARM64 nativa). En Windows x64, Zoom, OBS y los navegadores cargan el filtro x64 de 64 bits, y una aplicación solo ve los fotogramas enviados por un proceso con su mismo número de bits (32 o 64): un proceso de 32 bits envía a un flujo que solo leen las aplicaciones de 32 bits. En Windows ARM64, las aplicaciones ARM64 nativas cargan el filtro arm64 (`Redist.VirtualCamera.arm64`) y las aplicaciones x64 en ejecución bajo emulación cargan el filtro x64 (`Redist.VirtualCamera.x64`); haga referencia a ambos y registre los dos.

## Registrar el filtro de cámara una vez

Los filtros de origen son componentes COM. Regístrelos una vez en cada equipo donde deba aparecer la cámara, desde un proceso con privilegios elevados: su instalador lo hace en el momento de la instalación, o usted ejecuta `regsvr32` una vez en un equipo de desarrollo. El paquete redist copia los archivos `.ax` junto a su ejecutable:

<!-- vf-compile -->
```csharp
using System;
using System.Diagnostics;
using System.IO;

// El paquete redist copia los filtros en la carpeta de la aplicación.
var dir = AppContext.BaseDirectory;
var regsvrArgs = $"/s \"{Path.Combine(dir, "VisioForge_Virtual_Camera_x64.ax")}\" " +
                 $"\"{Path.Combine(dir, "VisioForge_Virtual_Audio_Card_x64.ax")}\"";

// Un solo aviso de UAC para ambos filtros; /s evita que regsvr32 muestre su propio diálogo.
var info = new ProcessStartInfo(Path.Combine(Environment.SystemDirectory, "regsvr32.exe"), regsvrArgs)
{
    UseShellExecute = true,
    Verb = "runas",
};

using var process = Process.Start(info);
if (process is null)
{
    throw new InvalidOperationException("regsvr32 did not start.");
}

process.WaitForExit();
if (process.ExitCode != 0)
{
    throw new InvalidOperationException($"regsvr32 failed with exit code {process.ExitCode}.");
}
```

La aplicación consumidora carga la versión del filtro que coincide con su propia arquitectura y ve los fotogramas de una aplicación emisora x64 o ARM64: los filtros x64 anteriores sirven a Zoom, OBS y los navegadores x64, incluidas las aplicaciones x64 que se ejecutan bajo emulación en Windows ARM64. Para consumidores de 32 bits, registre también `VisioForge_Virtual_Camera.ax` y `VisioForge_Virtual_Audio_Card.ax` del redist `.x86`; en Windows ARM64, para consumidores ARM64 nativos, `VisioForge_Virtual_Camera_arm64.ax` y `VisioForge_Virtual_Audio_Card_arm64.ax` de la subcarpeta `arm64` que el redist `.arm64` crea en la carpeta de la aplicación. Un instalador puede registrar los mismos archivos de forma silenciosa; consulte [Registro de filtros](../../../directshow/deployment/filter-registration.md).

## Enviar fotogramas desde su aplicación C\#

### Ejemplo de consola completo

El programa siguiente dibuja una barra verde en movimiento en un búfer BGRA de 1280x720 y envía 30 fotogramas por segundo durante 30 segundos. Añada las dos referencias de paquete anteriores, compílelo para x64, ejecútelo y elija **VisioForge Virtual Camera** en una llamada de Teams o Zoom, en Google Meet en un navegador o en OBS Studio.

<!-- vf-compile -->
```csharp
using System;
using System.Diagnostics;
using System.Runtime.InteropServices;
using System.Threading.Tasks;
using VisioForge.VirtualCamera;

const int width = 1280;
const int height = 720;
const int fps = 30;

// Un fotograma BGRA: 0xAARRGGBB en un uint es B, G, R, A en memoria en Windows little-endian.
var pixels = new uint[width * height];

// Pase la clave que recibió con Virtual Camera SDK; null deja la franja TRIAL en la imagen.
using var video = new VirtualVideoWriter(width, height, fps, "VideoStream1", null, "YOUR-LICENSE-KEY");
video.Start();

var clock = Stopwatch.StartNew();
for (long frame = 0; frame < fps * 30; frame++)
{
    RenderFrame(pixels, width, height, frame);

    // El alfa se ignora; el stride es el número de bytes de una fila a la siguiente.
    video.PushFrameBgra(MemoryMarshal.AsBytes(pixels.AsSpan()), width * 4);

    // Envíe en tiempo real: un fotograma cada 1/30 s.
    var wait = TimeSpan.FromSeconds((frame + 1) / (double)fps) - clock.Elapsed;
    if (wait > TimeSpan.Zero)
    {
        await Task.Delay(wait);
    }
}

video.Stop();

// Sustituya esto por su propio renderizador: llene el búfer con la fila superior primero, un color 0xAARRGGBB por píxel.
static void RenderFrame(uint[] pixels, int width, int height, long frame)
{
    Array.Fill(pixels, 0xFF101010u);

    int barWidth = width / 8;
    int left = (int)(frame * 24 % (width + barWidth)) - barWidth;
    int from = Math.Max(0, left);
    int to = Math.Min(width, left + barWidth);
    for (int y = 0; y < height && to > from; y++)
    {
        Array.Fill(pixels, 0xFF8CC63Fu, y * width + from, to - from);
    }
}
```

El constructor recibe el tamaño del fotograma, la velocidad de fotogramas y el nombre del flujo. `VideoStream1` es el nombre que lee el filtro de la cámara virtual; páselo como se muestra. El constructor lanza `ArgumentException` cuando el ancho es impar o no positivo, la altura no es positiva o la velocidad de fotogramas no es positiva. Los fotogramas se envían con tres métodos:

| Método | Diseño de entrada | Origen habitual | DLL nativa necesaria |
|---|---|---|---|
| `PushFrameBgra(data, stride)` | 4 bytes por píxel: B, G, R, A; filas de arriba abajo, alfa ignorado. `stride` es al menos `width * 4`, y los datos al menos `stride * (height - 1) + width * 4` bytes. | WPF `Bgra32`, `Pbgra32` con píxeles opacos, GDI+ `Format32bppArgb`, Direct3D `B8G8R8A8` | `VisioForge_MFPX64.dll` |
| `PushFrameBgr24(data, stride)` | 3 bytes por píxel: B, G, R; filas de arriba abajo. `stride` es al menos `width * 3`, y los datos al menos `stride * (height - 1) + width * 3` bytes. | WPF `Bgr24`, GDI+ `Format24bppRgb`, OpenCV `CV_8UC3` | `VisioForge_MFPX64.dll` |
| `PushFrame(yuy2Data)` | YUY2, exactamente `width * height * 2` bytes. Cualquier otra longitud lanza `ArgumentException`. | Un convertidor de hardware o un codificador que ya produce YUY2 | ninguna |

Los dos primeros convierten el fotograma a YUY2 de forma nativa en la biblioteca `VisioForge_MFPX` basada en IPP de la arquitectura del proceso (`VisioForge_MFPX.dll` en x86, `VisioForge_MFPX_ARM64.dll` en ARM64) y lo voltean para que las filas de arriba abajo lleguen en la orientación correcta. Use `PushFrame` cuando su renderizador o ruta de captura ya produzca YUY2: omite la conversión y no necesita DLL nativa. Llame a `Start` antes del primer envío; un envío antes de `Start` lanza `InvalidOperationException`.

Si su imagen proviene de WPF, copie los píxeles de un `WriteableBitmap` o `RenderTargetBitmap` con `CopyPixels` en una matriz de bytes y pase `width * 4` como stride. La [Virtual Camera Push Demo](#demo) hace exactamente esto con un `RenderTargetBitmap` en `Pbgra32`.

Cómo se comportan los escritores:

- **Enviar más rápido de lo que alguien lee no es problema.** Cada llamada sobrescribe el fotograma no leído más antiguo cuando el consumidor se retrasa; cuando ninguna aplicación tiene abierta la cámara, las llamadas siguen teniendo éxito y el anillo simplemente conserva los fotogramas más recientes.
- **Un envío no se bloquea indefinidamente.** Toma dos mutex con un tiempo de espera de 100 ms cada uno, así que un consumidor atascado puede retrasar un envío unos 200 ms como máximo; después, `PushFrameBgra`, `PushFrameBgr24` o `PushFrame` devuelve `false`, el fotograma se descarta y la siguiente llamada empieza desde un estado limpio.
- **Envíe en tiempo real.** Cada fotograma lleva una marca de tiempo según la velocidad de fotogramas que dio al constructor: el fotograma N cubre de `N / fps` a `(N + 1) / fps`. La cámara ofrece de 1 a 60 fps; 1280x720 a 30 fps es una buena opción predeterminada para conferencias.
- **Ajuste el tamaño que envía al tamaño que abren las aplicaciones.** El filtro anuncia sus propios modos de 320x180 a 4096x2160. Una aplicación elige uno de ellos y el filtro escala su fotograma cuando los tamaños difieren.
- **Libere el escritor antes de iniciar otro con un tamaño de fotograma distinto en el mismo nombre de flujo.** Un escritor conserva el flujo compartido, y su tamaño de fotograma, hasta que se libera (`Stop` por sí solo no lo libera). Mientras un escritor anterior o una aplicación que lee la cámara retiene el flujo, `Start` lanza `InvalidOperationException` si el tamaño difiere. Se acepta otra velocidad de fotogramas, pero una aplicación que ya abrió la cámara sigue informando de la velocidad con la que la abrió.

### Añadir un micrófono virtual

`VirtualAudioWriter` envía PCM de 16 bits a la Virtual Audio Card, con la frecuencia de muestreo y el número de canales que usted elija. Envíe también el audio en tiempo real:

```csharp
using VisioForge.VirtualCamera;

// PCM de 48 kHz, estéreo, 16 bits para el micrófono "VisioForge Virtual Audio Card".
using (var audio = new VirtualAudioWriter(48000, 2, 16, "AudioStream1", null))
{
    audio.Start();

    // Un número entero de tramas de muestra; una trama son canales * 2 bytes, 4 bytes aquí.
    audio.PushSamples(pcmBytes);

    audio.Stop();
}
```

Solo se admiten 16 bits por muestra; cualquier otro valor lanza `ArgumentOutOfRangeException`. La tarjeta guarda seis búferes de hasta un segundo cada uno. Mientras una aplicación lee el micrófono, un fragmento se añade al búfer no leído más reciente si cabe, así que los fragmentos pequeños comparten un búfer; si no, ocupa un búfer propio, uno por cada segundo iniciado del fragmento. Cuando no hay ningún búfer libre, la siguiente llamada sustituye al búfer no leído más antiguo. El audio enviado por delante del tiempo real espera en esos búferes y llega con ese mismo retraso, así que envíe una fuente en directo en tiempo real. Cuando `PushSamples` devuelve `false`, mire cuánto creció `BytesWritten` durante la llamada: esa parte se aceptó y el resto se puede enviar desde ese desplazamiento.

**La Virtual Audio Card es un dispositivo de captura de audio DirectShow.** Se registra en la categoría de entrada de audio de DirectShow, no como un punto de conexión de Core Audio o Media Foundation, así que las aplicaciones DirectShow la ven como un micrófono. Teams, Zoom, Google Meet y los navegadores no la listan: enumeran los micrófonos a través de Core Audio o Media Foundation, donde la tarjeta nunca aparece. La ruta del micrófono es opcional: omita `VirtualAudioWriter` cuando solo necesite video.

## Qué aplicaciones ven la cámara virtual

La cámara es un dispositivo de captura de video DirectShow. Las aplicaciones que enumeran cámaras DirectShow la listan; las aplicaciones que enumeran cámaras solo a través de Media Foundation no. Medimos la tabla siguiente en diciembre de 2026 en Windows 11 24H2 (build 26100), x64. Un «sí» significa que la aplicación listó **VisioForge Virtual Camera** y la abrió: Chrome, Edge, Firefox, OBS y ffmpeg recibieron fotogramas de la cámara, y en Zoom, Google Meet y Teams la imagen de la cámara llegó a un segundo participante. Ningún escritor estaba enviando durante las pruebas de conferencia, así que la imagen que transportaban era la tarjeta TRIAL de la cámara; la prueba demuestra que el video de la cámara llega al otro lado.

| Aplicación | Ve la cámara | Notas |
|---|---|---|
| Zoom Workplace de escritorio | Sí | Seleccionada de la lista de cámaras; el otro participante recibió la imagen de la cámara. |
| Microsoft Teams de escritorio (cliente nuevo 26304) | Sí | Igual que Zoom. |
| Google Meet en Chrome | Sí | Igual que Zoom. |
| Chrome, Edge, Firefox | Sí | La captura de cámara WebRTC recibió fotogramas de la cámara. |
| OBS Studio 33 | Sí | Añadida como dispositivo de captura de video DirectShow. |
| ffmpeg (`-f dshow -i video="VisioForge Virtual Camera"`) | Sí | Captura DirectShow, versión 9.0.2. |
| Aplicación Cámara de Windows | No | Solo lista cámaras de Media Foundation. |
| Configuración > Cámaras | No | Solo lista cámaras de Media Foundation. |
| Aplicaciones empaquetadas (UWP/Store) que usan `MediaCapture` | No | Solo enumeración de cámaras de Media Foundation. |

!!! note "La Virtual Audio Card no está en estas aplicaciones"
    La tabla cubre el video. **VisioForge Virtual Audio Card** es un dispositivo de captura de audio DirectShow: Teams, Zoom, Google Meet y los navegadores no la listan como micrófono, solo lo hacen las aplicaciones de audio DirectShow. Consulte [Añadir un micrófono virtual](#anadir-un-microfono-virtual).

!!! note "Una entrada adicional «(Windows Virtual Camera)» en Windows 11 24H2"

    Después de que Chrome o Edge abren la cámara DirectShow en 24H2, Windows puede añadir un segundo dispositivo
    llamado **VisioForge Virtual Camera (Windows Virtual Camera)** que no se abre (`NotReadableError`
    en el navegador, "Cámara no disponible" en Meet). El sistema operativo crea ese contenedor alrededor del
    dispositivo DirectShow; no se observó en 25H2. Elija la entrada simple **VisioForge Virtual Camera**.

La tabla se midió en Windows x64, donde estas aplicaciones cargan el filtro x64 de 64 bits, que lee el flujo que escribe una aplicación emisora x64 o ARM64. Compile su aplicación para x64 (o ARM64 nativa) y haga referencia a `Redist.VirtualCamera.x64` (una aplicación nativa para ARM64 también a `Redist.Shared.arm64` para la conversión BGRA y BGR24), o ninguna de ellas verá sus fotogramas. En Windows ARM64, las compilaciones nativas ARM64 de Edge, Chrome, Teams, Zoom y OBS cargan en su lugar `VisioForge_Virtual_Camera_arm64.ax`: haga referencia a `Redist.VirtualCamera.arm64` y registre los filtros arm64, ya que los filtros x64 solo sirven a las aplicaciones x64 que se ejecutan bajo emulación. Una aplicación de 32 bits solo alimenta a consumidores de 32 bits que cargan el filtro `.x86`; consulte [Registrar el filtro de cámara](#registrar-el-filtro-de-camara-una-vez).

## Licencias

La cámara virtual es un producto comercial y necesita una **clave de licencia de Virtual Camera SDK**. Sin una clave válida, la cámara dibuja una franja TRIAL sobre la imagen; la imagen se sigue transmitiendo.

Pase la clave que recibió con su compra al constructor de `VirtualVideoWriter`, como hace el ejemplo en lugar de `"YOUR-LICENSE-KEY"`. Una clave `null` o una clave incorrecta deja la franja TRIAL activa. Como alternativa, guarde la clave en el registro en la vista de 64 bits; el filtro la lee cada vez que se carga:

```reg
Windows Registry Editor Version 5.00

[HKEY_LOCAL_MACHINE\SOFTWARE\VisioForge\Virtual Camera SDK]
"License"="YOUR-LICENSE-KEY"
```

Una clave escrita por una herramienta de 32 bits en `WOW6432Node` no se lee. El constructor de `VirtualAudioWriter` no recibe ninguna clave de licencia. Para conocer las condiciones completas del producto, consulte la [página del producto Virtual Camera SDK](https://www.visioforge.com/virtual-camera-sdk).

## Demo

**[Virtual Camera Push Demo](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Virtual%20Camera%20SDK/WPF/CSharp/Virtual%20Camera%20Push%20Demo)** es una aplicación WPF que dibuja una imagen en movimiento con WPF, la envía a 1280x720 y 30 fps con `PushFrameBgra`, manda un tono de 440 Hz a la Virtual Audio Card con `VirtualAudioWriter` y registra los filtros desde un botón con un solo aviso de UAC. Su código es la versión WPF del ejemplo de consola anterior.

## Solución de problemas

| Lo que ve | Lo que significa |
|---|---|
| **VisioForge Virtual Camera** no está en la lista de cámaras de la aplicación | Los filtros no están registrados, o se registraron desde una carpeta que se movió. Ejecute `regsvr32` de nuevo desde la carpeta actual de la aplicación. Compruebe también la arquitectura: la aplicación consumidora carga la versión del filtro que coincide con su propia arquitectura — filtros x64 para Zoom, OBS y los navegadores x64, filtros arm64 de `Redist.VirtualCamera.arm64` para sus compilaciones nativas ARM64 en Windows ARM64 — alimentada por un proceso emisor x64 o ARM64; una aplicación de 32 bits necesita los filtros `.x86` y un proceso emisor de 32 bits. |
| La cámara aparece en la lista, la imagen es negra | Ningún escritor está enviando: no se llamó a `Start`, o el escritor se detuvo y se liberó. Sin un escritor, la cámara muestra un fotograma negro, o la imagen definida en `BackgroundImage`; `StartupEXE` puede iniciar su aplicación cuando una aplicación abre la cámara. Ambos son valores REG_SZ bajo la misma clave `HKLM\SOFTWARE\VisioForge\Virtual Camera SDK`. |
| Una franja TRIAL cruza la imagen | No hay clave de licencia válida: pásela a `VirtualVideoWriter` o establezca el valor `License` del registro en la vista de 64 bits. |
| `Start` lanza `InvalidOperationException` | Otro escritor con el mismo nombre de flujo aún retiene el flujo, o una aplicación que lee la cámara lo retiene con otro tamaño de fotograma. Libere el escritor anterior, cierre la cámara en la aplicación que la lee y vuelva a llamar a `Start` un momento más tarde. En Virtual Audio Writer ocurre lo mismo con otra frecuencia de muestreo, número de canales o tamaño de muestra: cierre primero el micrófono en la aplicación que lo lee. |
| `PushFrameBgra` o `PushFrameBgr24` lanza `DllNotFoundException` | Falta `VisioForge_MFPX64.dll` (o su compilación x86/ARM64) en la carpeta de salida. Haga referencia a `VisioForge.DotNet.Core.Redist.VirtualCamera.x64`; este aporta `VisioForge.DotNet.Core.Redist.Shared.x64`, que incluye la DLL. Una aplicación que no es x64 necesita además `VisioForge.DotNet.Core.Redist.Shared.x86` o `.arm64`. |
| Un envío devuelve `false` | Todas las ranuras del anillo estaban ocupadas, por ejemplo porque el consumidor está atascado; el fotograma se descartó. En el siguiente ciclo, vuelva a enviar el fotograma nuevo. |
| La imagen en la aplicación tiene un tamaño distinto del enviado | La cámara ofrece sus propios modos; la aplicación abrió uno de ellos y el filtro escaló el fotograma. Elija 1280x720 a 30 fps en la aplicación, coincidiendo con el escritor. |
| El audio llega tarde o se repite el mismo sonido | El audio se encola en hasta seis búferes de un segundo. Envíe el audio en directo en tiempo real; cuando `PushSamples` devuelva `false`, reenvíe solo la parte posterior al desplazamiento anterior usando `BytesWritten`. |

## Documentación relacionada

- [API push .NET](../../../directshow/virtual-camera-sdk/push-api.md) — la referencia de cada método, límite y error.
- [Virtual Camera SDK](../../../directshow/virtual-camera-sdk/index.md) — la descripción general del producto, el registro y la configuración sin señal.
- [Virtual Camera Sink](../../mediablocks/Sinks/index.md) — cuando es un pipeline de Media Blocks SDK .NET, y no su propio renderizador, el que produce los fotogramas.
- [Página del producto Virtual Camera SDK](https://www.visioforge.com/virtual-camera-sdk)
