---
title: Plug-ins de audio VST 3 en un pipeline .NET con C# .NET
description: Cargue, controle y encadene plug-ins de audio VST 3 —reverb, EQ, compresor, supresión de ruido— en un pipeline C# .NET con Media Blocks SDK .NET.
sidebar_label: Plug-ins de audio VST 3
tags:
  - Media Blocks SDK
  - .NET
  - VST 3
  - Audio
  - C#
primary_api_classes:
  - VST3AudioBlock
  - VST3ParameterInfo
---

# Plug-ins de audio VST 3 en un pipeline .NET con C# .NET

[Media Blocks SDK .NET](https://www.visioforge.com/media-blocks-sdk-net){ .md-button .md-button--primary target="_blank" }

![Logotipo VST Compatible](../AudioProcessing/vst-compatible-logo.webp){ width="120" }

## Resumen

VST® 3 es el estándar de plug-ins de audio del mundo de las DAW: miles de efectos —reverberaciones, ecualizadores, compresores, supresión de ruido, de-essers, cadenas de masterización— se distribuyen como paquetes `.vst3`. Con Media Blocks SDK .NET puede colocar cualquier efecto VST 3 instalado en un pipeline de captura, reproducción o edición: micrófono en directo, archivo de audio o la pista de audio de un video.

El `VST3AudioBlock` aloja un efecto. El audio mono y estéreo se convierte al formato de 32 bits en coma flotante del plug-in y de vuelta, la latencia del plug-in se compensa para que la salida siga sincronizada con el video, y todo el grafo permanece dentro del pipeline nativo de GStreamer: ningún código .NET por muestra.

!!! note "No se incluye ningún plug-in"
    El SDK incluye el host, no ningún efecto. La aplicación indica al bloque un paquete `.vst3` instalado en el equipo, exactamente como lo hace una DAW. Los efectos gratuitos para empezar se listan [más abajo](#plug-ins-gratuitos-para-probar).

Esta guía cubre:

1. **Cargar** un plug-in desde su paquete y elegir un efecto cuando el paquete contiene varios.
2. **Leer y configurar parámetros** —controles deslizantes en su propia interfaz, normalizados de 0.0 a 1.0—.
3. **Encadenar** varios efectos y **dividir** el audio procesado hacia los altavoces y un archivo.
4. **Guardar y restaurar presets** en el formato estándar `.vstpreset`.
5. **Abrir la ventana de edición del plug-in** en Windows.
6. **Un ejemplo de consola completo** que procesa un archivo a MP3.

![La demo VST3 Audio Effects: dos efectos en la cadena y los parámetros del efecto seleccionado como controles deslizantes](vst3-audio-plugins-csharp.webp)

## Requisitos previos

- **Paquetes.** `VisioForge.DotNet.MediaBlocks` más el paquete de tiempo de ejecución de la plataforma: `VisioForge.CrossPlatform.Core.Windows.x64` (o `.arm64`), `VisioForge.CrossPlatform.Core.macOS` + `VisioForge.CrossPlatform.Core.macOS.Adds`, `VisioForge.CrossPlatform.Core.Linux.x64` + `VisioForge.CrossPlatform.Core.Linux.Adds.x64`. El paquete **Adds** incluye el host VST 3; sin él, `VST3AudioBlock.IsAvailable()` devuelve `false`.
- **Un efecto VST 3 instalado en el equipo.** Carpetas habituales: `C:\Program Files\Common Files\VST3` en Windows, `/Library/Audio/Plug-Ins/VST3` en macOS, `~/.vst3` o `/usr/lib/vst3` en Linux. El paquete es una carpeta llamada `<Efecto>.vst3` que contiene el binario.
- **Arquitectura compatible.** Un proceso nativo x64 carga solo plug-ins x64; un proceso nativo ARM64 carga solo plug-ins ARM64 (o ARM64X). Un plug-in x64 se ejecuta en una aplicación x64, emulado en Windows on Arm. Un plug-in de 32 bits no puede cargarse desde ninguna aplicación de 64 bits.
- **SDK inicializado:** llame a `await VisioForgeX.InitSDKAsync()` una vez al inicio.

Compruebe la disponibilidad antes de ofrecer la función en la interfaz:

```csharp
using VisioForge.Core.MediaBlocks.AudioProcessing;

if (!VST3AudioBlock.IsAvailable())
{
    Console.WriteLine("The VST 3 host is missing: add the VisioForge.CrossPlatform.Core.*.Adds package for this platform.");
}
```

## Cargar un plug-in

Pase la ruta del paquete `.vst3` al constructor de `VST3AudioBlock`. Cuando un paquete contiene varios efectos, `GetClassNames()` los lista y el argumento `classIndex` del constructor selecciona uno (por defecto `0`).

```csharp
using VisioForge.Core.MediaBlocks.AudioProcessing;

var reverb = new VST3AudioBlock(@"C:\Program Files\Common Files\VST3\DragonflyRoomReverb.vst3");

// Un paquete con varios efectos: lístelos y elija uno.
var bundle = @"C:\Program Files\Common Files\VST3\SomeCollection.vst3";
string[] effects = new VST3AudioBlock(bundle).GetClassNames();
var second = new VST3AudioBlock(bundle, classIndex: 1);
```

El plug-in se carga de forma diferida: en la primera llamada que lo necesita (`GetParameters()`, `GetState()`, `GetClassNames()`), o al iniciar el pipeline. Así, sus parámetros y presets pueden leerse y configurarse **antes** de la reproducción. Un paquete que no puede cargarse —ruta incorrecta, un plug-in de 32 bits, una dependencia ausente— hace que el inicio del pipeline falle con un error que nombra el paquete y la causa, y `GetParameters()` devuelve una matriz vacía con el error registrado.

`ClassName` informa el nombre del efecto cargado, `Bypass` deja pasar el audio sin cambios (con el parámetro de bypass propio del plug-in cuando lo tiene), y ambos pueden usarse durante la reproducción.

## Leer y configurar parámetros

`GetParameters()` devuelve un `VST3ParameterInfo` por cada parámetro del plug-in con su valor actual. Todos los valores están **normalizados: de 0.0 a 1.0**; `Text` y `Units` dan el valor tal como lo muestra el plug-in.

| Campo | Significado |
|---|---|
| `ID` | La clave para `GetParameter` y `SetParameter` |
| `Title`, `ShortTitle` | Nombres para su interfaz |
| `Units` | Unidades mostradas, como `dB` |
| `StepCount` | `0` para un parámetro continuo, `1` para un interruptor, `n + 1` valores para una lista |
| `DefaultValue` | El valor predeterminado del plug-in, normalizado |
| `Flags` | `IsReadOnly`, `IsHidden`, `IsList`, `CanAutomate`, `IsBypass`, … |
| `Value`, `Text` | El valor normalizado actual y su texto mostrado |

```csharp
var size = reverb.GetParameters().First(p => p.Title == "Size");
Console.WriteLine($"{size.ID}: {size}");        // por ejemplo "3: Size: 12.000000 m"

// Una sala más grande: 0.8 normalizado es el rango propio del plug-in.
reverb.SetParameter(size.ID, 0.8);
double now = reverb.GetParameter(size.ID);      // 0.8
```

- `SetParameter` devuelve `false` y `GetParameter` devuelve `-1.0` para un ID que el plug-in no tiene, o cuando el plug-in no se carga.
- Los cambios llegan al plug-in con el siguiente búfer de audio; varios cambios de un mismo parámetro antes de él se reducen al último.
- Omita los parámetros con `IsHidden` y aquellos cuyo `Value` es `NaN` (un plug-in lo informa para un parámetro que no usa) al construir una lista de controles; la [demo](#demos) hace exactamente eso.
- Mientras la ventana de edición del plug-in está abierta, llame a `GetParameter` y `SetParameter` **en el hilo de la interfaz**: el controlador del plug-in espera un único llamador.

Algunos plug-ins cambian sus parámetros por sí mismos: un preset cargado en su editor, parámetros renombrados o renumerados, una recarga. Suscríbase a `ParametersChanged` y lea `GetParameters()` de nuevo. El evento se genera en un hilo del grupo de subprocesos, así que pase al hilo de la interfaz antes de tocar controles:

```csharp
reverb.ParametersChanged += (s, e) => Dispatcher.InvokeAsync(() =>
{
    // La lista de parámetros puede ser distinta ahora: reconstruya los controles.
    UpdateParameterSliders();
});
```

## Encadenar efectos y dividir el audio

Cada bloque tiene una entrada y una salida de audio, así que una cadena es una serie de conexiones: la salida de un efecto alimenta la entrada del siguiente. El orden es el orden de procesamiento: supresión de ruido primero, luego el ecualizador, después el compresor y la reverberación, por ejemplo.

Para enviar el audio procesado a varios destinos, coloque un `TeeBlock` después del último efecto: cada una de sus salidas alimenta un destino; la [demo](#demos) usa uno para los altavoces más una grabación MP3. Un pad admite una sola conexión, así que conectar una salida a otra entrada reemplaza la conexión que tenía.

```mermaid
graph LR;
    Source[UniversalSourceBlock o SystemAudioSourceBlock]-->VST1[VST3AudioBlock];
    VST1-->VST2[VST3AudioBlock];
    VST2-->Tee[TeeBlock];
    Tee-->Renderer[AudioRendererBlock];
    Tee-->MP3[MP3OutputBlock];
```

```csharp
var pipeline = new MediaBlocksPipeline();

var denoise = new VST3AudioBlock(@"C:\Program Files\Common Files\VST3\rnnoise.vst3");
var reverb = new VST3AudioBlock(@"C:\Program Files\Common Files\VST3\DragonflyRoomReverb.vst3");

// La cadena: entrada -> supresión de ruido -> reverberación -> salida.
var input = new SystemAudioSourceBlock(micSettings).Output;
pipeline.Connect(input, denoise.Input);
pipeline.Connect(denoise.Output, reverb.Input);

var tee = new TeeBlock(2, MediaBlockPadMediaType.Audio);
var speakers = new AudioRendererBlock(outputDevice);
var recording = new MP3OutputBlock("processed.mp3", new MP3EncoderSettings());
pipeline.Connect(reverb.Output, tee.Input);
pipeline.Connect(tee.Outputs[0], speakers.Input);
pipeline.Connect(tee.Outputs[1], recording.Input);

await pipeline.StartAsync();
```

Los efectos siguen sonando mientras activa o desactiva `Bypass` o mueve parámetros; añadir y quitar efectos implica reconstruir las conexiones, lo que se hace con el pipeline detenido.

## Guardar y restaurar presets

`GetState()` devuelve todo el estado del plug-in como los bytes de un archivo `.vstpreset` estándar: el mismo formato que leen las DAW y otros hosts VST 3. `SetState(byte[])` lo restaura. Guarde el `byte[]` en su configuración, una base de datos o un archivo; al bloque no le importa.

```csharp
// Guardar la configuración actual.
byte[] preset = reverb.GetState();
if (preset != null)
{
    File.WriteAllBytes("room.vstpreset", preset);
}

// Restaurarla, antes o después de iniciar el pipeline.
if (!reverb.SetState(File.ReadAllBytes("room.vstpreset")))
{
    Console.WriteLine("The plug-in did not accept the preset.");
}
```

`GetState()` devuelve `null` cuando el plug-in no se carga. `SetState` devuelve `false` cuando el plug-in rechaza los datos, y muchos plug-ins generan `ParametersChanged` tras una restauración correcta: relea los parámetros para actualizar su interfaz. `GetState()` también funciona antes de la reproducción: el bloque carga el plug-in para ello.

## Ventana de edición (Windows)

Muchos efectos tienen un editor elaborado —una curva de ecualización, un gráfico de transferencia de compresor— que una lista de controles no puede reproducir. En Windows, la ventana de edición propia del plug-in puede mostrarse con `ShowEditor()`. Lo que el usuario cambia allí llega al audio exactamente igual que `SetParameter`, y `GetParameter` lo lee.

```csharp
// WPF: pase el identificador de la ventana para que el editor quede encima de la ventana de la aplicación.
if (!reverb.ShowEditor(new WindowInteropHelper(this).Handle))
{
    // No hay editor, todavía se está cargando, o no está en el hilo de la interfaz.
}
```

- Llámelo en el **hilo de la interfaz** (WPF, WinForms, WinUI): la ventana pertenece a ese hilo y necesita su bucle de mensajes. Un hilo fuera de un apartamento de un solo hilo recibe `false`; un hilo STA que no ejecuta un bucle de mensajes recibe una ventana que no responde.
- `ShowEditor` devuelve `false` cuando el plug-in no tiene editor, cuando no se carga, mientras el plug-in se recarga a sí mismo (inténtelo de nuevo tras `ParametersChanged`) y en **macOS y Linux**, donde la ventana de edición no está disponible: allí, controle el plug-in mediante sus parámetros.
- `IsEditorOpen` indica si la ventana está abierta; el usuario puede cerrarla en cualquier momento. `CloseEditor()` la cierra, y disponer el bloque también la cierra.
- Mientras el editor está abierto, llame a `GetParameter` y `SetParameter` en el hilo de la interfaz. Cerrar o disponer desde otro hilo espera hasta que el hilo de la interfaz haya cerrado la ventana; nunca bloquee el hilo de la interfaz en esa llamada.

## Latencia y sincronización A/V

Los efectos que miran hacia adelante —limitadores, supresión de ruido, ecualizadores de fase lineal— informan una latencia de procesamiento. El bloque la compensa, así que el audio procesado permanece alineado con el video en el mismo pipeline: no hay nada que configurar.

La propiedad `Latency` expone el valor en muestras (0 hasta que el plug-in ha procesado audio), para una línea de diagnóstico o una indicación en la interfaz. Los efectos encadenados compensan cada uno la suya, así que una cadena completa permanece sincronizada.

## Un ejemplo completo

Un programa de consola completo: un archivo de audio pasa por el plug-in Dragonfly Room Reverb y se escribe como MP3. Pase las rutas de entrada y salida como argumentos de la línea de comandos, o edite las constantes. El archivo se procesa tan rápido como permite la máquina: la salida MP3 es un sink de archivo, no está sincronizada con un reloj de reproducción.

<!-- vf-compile -->
```csharp
using System;
using VisioForge.Core;
using VisioForge.Core.MediaBlocks;
using VisioForge.Core.MediaBlocks.AudioProcessing;
using VisioForge.Core.MediaBlocks.Sinks;
using VisioForge.Core.MediaBlocks.Sources;
using VisioForge.Core.Types.X.AudioEncoders;
using VisioForge.Core.Types.X.Sources;

await VisioForgeX.InitSDKAsync();
await using var pipeline = new MediaBlocksPipeline();
pipeline.OnError += (_, e) => Console.WriteLine(e.Message);

var input = args.Length > 0 ? args[0] : "input.mp3";
var output = args.Length > 1 ? args[1] : "output.mp3";

// La fuente de archivo: su pad de audio alimenta la cadena de efectos.
var source = new UniversalSourceBlock(await UniversalSourceSettings.CreateAsync(input, renderVideo: false, renderAudio: true));

// Cualquier paquete .vst3 instalado. Dragonfly Room Reverb es una reverberación gratuita para Windows, macOS y Linux.
var reverb = new VST3AudioBlock(@"C:\Program Files\Common Files\VST3\DragonflyRoomReverb.vst3");
pipeline.Connect(source.AudioOutput, reverb.Input);

// El audio procesado va al codificador MP3.
var mp3 = new MP3OutputBlock(output, new MP3EncoderSettings());
pipeline.Connect(reverb.Output, mp3.Input);

// El plug-in se carga aquí, antes de la reproducción: lea su nombre y ajuste un parámetro.
var parameters = reverb.GetParameters();
Console.WriteLine($"Effect: {reverb.ClassName}, {parameters.Length} parameters");
var size = Array.Find(parameters, p => p.Title == "Size");
if (size != null)
{
    reverb.SetParameter(size.ID, 0.8);
}

if (!await pipeline.StartAsync())
{
    return;
}

// El final del archivo detiene el pipeline y finaliza el MP3.
await pipeline.WaitForStopAsync();
Console.WriteLine($"Written {output}");
```

## Plataformas y límites

| Plataforma | Compatible | Notas |
|---|---|---|
| Windows x64 | Sí | `VisioForge.CrossPlatform.Core.Windows.Adds.x64` |
| Windows ARM64 | Sí | `VisioForge.CrossPlatform.Core.Windows.Adds.arm64` |
| macOS (Apple Silicon) | Sí | `VisioForge.CrossPlatform.Core.macOS.Adds` |
| Linux x64 | Sí | `VisioForge.CrossPlatform.Core.Linux.Adds.x64`; GStreamer del sistema 1.22 o superior |
| Windows x86, Linux ARM64 | No | sin compilación del host VST 3 para estos destinos |
| iOS, Android | No | no compatible |

- **Solo mono y estéreo.** El audio se convierte al formato de 32 bits en coma flotante del plug-in y de vuelta. Un plug-in que cambia durante la reproducción a una disposición de canales que el flujo no puede transportar detiene el pipeline con un error que nombra la causa.
- **La frecuencia de muestreo y la disposición de canales se negocian** con el plug-in al iniciar el pipeline; no hay nada que configurar.
- **La ventana de edición es solo para Windows** por ahora; en macOS y Linux controle el plug-in mediante sus parámetros.
- **La arquitectura del plug-in debe coincidir con la del proceso**: consulte [Requisitos previos](#requisitos-previos).

## Plug-ins gratuitos para probar

Ninguno de estos se incluye con el SDK: son descargas separadas, cada una de su propio autor, con su propia licencia (varias son GPL/AGPL). Tome la compilación VST3 de 64 bits:

- [RNNoise](https://github.com/werman/noise-suppression-for-voice/releases) — supresión de ruido para voz y micrófonos.
- [ZL Equalizer 2](https://github.com/ZL-Audio/ZLEqualizer/releases) — ecualizador dinámico y de-esser.
- [ZL Compressor](https://github.com/ZL-Audio/ZLCompressor/releases) — compresor.
- [Dragonfly Reverb](https://github.com/michaelwillis/dragonfly-reverb/releases) — reverberaciones de sala, sala grande y placa.
- [Airwindows Consolidated](https://github.com/baconpaul/airwin2rack/releases/tag/DAWPlugin) — una gran colección con limitadores, de-essers y herramientas de masterización.

Copie el paquete `<Efecto>.vst3` descomprimido a la carpeta VST 3 de su plataforma (`C:\Program Files\Common Files\VST3` en Windows).

## Demos

- **[VST3 Audio Effects Demo](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Blocks%20SDK/WPF/CSharp/VST3%20Audio%20Effects%20Demo)** (WPF, Windows) — reproduce un micrófono o un archivo de audio a través de una cadena de hasta cuatro plug-ins, con bypass, controles deslizantes de parámetros y la ventana de edición de cada uno, hacia los altavoces y, opcionalmente, a un archivo MP3.
- **[vst3-short-console](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Blocks%20SDK/_VideoTutorials/vst3-short-console)** (consola, Windows x64) — graba un micrófono a través de RNNoise en un archivo MP3 hasta que se pulsa Enter; el programa completo más corto.

## Tutorial en video

El video hace pasar un micrófono en directo por cuatro efectos en la demo VST3 Audio Effects Demo: RNNoise elimina el ruido de la sala, Airwindows DeBess suaviza las sibilantes, Dragonfly Room Reverb añade una sala pequeña y Airwindows ClipOnly3 mantiene los picos a salvo, cada uno con un interruptor de bypass, controles deslizantes de parámetros y su propia ventana de edición, y graba el resultado en MP3.

<div class="video-wrapper">
  <iframe src="https://www.youtube.com/embed/x3Hsd4z-5Ts?controls=1" frameborder="0" allowfullscreen></iframe>
</div>

## Solución de problemas y preguntas frecuentes

**`IsAvailable()` devuelve `false`.** El host VST 3 no está en la ruta de carga: añada el paquete Adds para esta plataforma y arquitectura (`VisioForge.CrossPlatform.Core.Windows.Adds.x64`, `.arm64`, `macOS.Adds`, `Linux.Adds.x64`) y compruebe que el proceso carga la misma compilación del SDK.

**`GetParameters()` devuelve una matriz vacía y el pipeline falla al iniciar.** El paquete no se cargó:
- compruebe la ruta: es la **carpeta** `.vst3`, por ejemplo `C:\Program Files\Common Files\VST3\DragonflyRoomReverb.vst3`;
- compruebe la arquitectura: una aplicación de 64 bits necesita un plug-in de 64 bits; un proceso nativo ARM64 necesita uno ARM64;
- compruebe que es un **efecto de audio** (efecto VST 3, no un instrumento): los instrumentos no tienen entrada de audio y no se cargan aquí.

**`GetClassNames()` devuelve una lista vacía.** El paquete no puede inspeccionarse: ruta incorrecta o un plug-in con una dependencia ausente. Algunos plug-ins necesitan el tiempo de ejecución redistribuible de su fabricante instalado.

**No hay sonido, o el efecto no hace nada.** Compruebe `Bypass` (puede estar activado) y luego los valores de los parámetros: un parámetro de solo lectura (`IsReadOnly`) lo informa el plug-in y no puede configurarse. Tanto `GetParameter` como `GetClassNames` devuelven un valor de "no encontrado" cuando el plug-in no se cargó.

**El editor no se abre (`ShowEditor` devuelve `false`).** Es solo para Windows; el plug-in puede no tener editor; el plug-in puede estarse recargando: reintente tras el evento `ParametersChanged`; y la llamada debe estar en el hilo de la interfaz de un bucle de mensajes.

**Los controles de parámetros no se mueven cuando el usuario carga un preset en el editor.** Suscríbase a `ParametersChanged` y relea `GetParameters()`; el evento se genera en un hilo del grupo de subprocesos, así que pase al hilo de la interfaz.

**El pipeline se detiene con un error de disposición de canales durante la reproducción.** El plug-in cambió a una disposición que el flujo no puede transportar (por ejemplo, de mono a sonido envolvente). Mantenga el plug-in en una disposición mono o estéreo.

**Un preset de una DAW no se restaura.** El `.vstpreset` debe venir del mismo plug-in (mismo fabricante, ID y versión); algunos plug-ins también validan la versión del chunk.

## Véase también

- [Procesamiento de audio: host de plug-ins VST® 3](../AudioProcessing/index.md#host-de-plug-ins-vst-3) — la referencia del bloque: cada miembro, eventos y el lugar del bloque en el pipeline.
- [Bloques de procesamiento de audio](../AudioProcessing/index.md) — los demás efectos de audio, mezcladores y renderizadores.
- [Media Blocks SDK .NET: primeros pasos](../GettingStarted/index.md) — paquetes, inicialización y el primer pipeline.

---

VST es una marca registrada de Steinberg Media Technologies GmbH.
