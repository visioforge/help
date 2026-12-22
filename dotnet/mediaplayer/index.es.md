---
title: Media Player SDK .NET - Reproductor de video en C#
description: Media Player SDK .NET para C# — reproduce MP4, AVI, MKV, transmite RTSP/HLS. API multiplataforma para Windows, macOS, Linux, Android, iOS.
sidebar_label: Media Player SDK .NET
tags:
  - Media Player SDK
  - .NET
  - DirectShow
  - Windows
  - macOS
  - Linux
  - Android
  - iOS
  - Playback
  - Streaming
primary_api_classes:
  - UniversalSourceSettings
  - MediaPlayerCoreX
  - VideoView

order: 13
video:
  id: N8AHGRvkYSQ
  upload_date: 2026-12-01T14:41:24Z
  duration: PT10M16S
---

# Media Player SDK para C# .NET — Reproductor de video, reproductor de audio y API de streaming

[Media Player SDK .NET](https://www.visioforge.com/media-player-sdk-net){ .md-button .md-button--primary target="_blank" }

## Introducción

El Media Player SDK para .NET es una API de reproductor de video en C# que le permite reproducir archivos de video y audio, streams de red (RTSP, HLS, MPEG-DASH) y contenido especial como videos de 360 grados en sus aplicaciones .NET. Reemplaza el código de reproducción DirectShow de bajo nivel y la integración con Windows Media Player SDK con una API async moderna — abra un archivo, inicie la reproducción y controle la búsqueda y el volumen en pocas líneas de C#.

El SDK tiene dos motores de reproducción. **MediaPlayerCoreX** es el motor multiplataforma: decodificación basada en GStreamer con aceleración por hardware en Windows, macOS, Linux, Android e iOS. **MediaPlayerCore** es el motor clásico, solo para Windows: reproducción DirectShow con filtros FFMPEG o VLC opcionales y compatibilidad con DVD. Ya sea que necesite construir un reproductor de vídeo de escritorio, integrar la reproducción multimedia en una aplicación de kiosco o transmitir flujos RTSP desde cámaras IP, la API lo cubre.

## Inicio rápido

### 1. Instalar paquetes NuGet

```bash
dotnet add package VisioForge.DotNet.MediaPlayer
```

Agrega dependencias nativas específicas de plataforma:

```xml
<!-- Windows x64 -->
<PackageReference Include="VisioForge.CrossPlatform.Core.Windows.x64" Version="[2026.12.17]"/>
<PackageReference Include="VisioForge.CrossPlatform.Libav.Windows.x64" Version="[2026.12.17]"/>

<!-- macOS -->
<PackageReference Include="VisioForge.CrossPlatform.Core.macOS" Version="[2026.12.22]"/>

<!-- Linux x64 (requiere GStreamer 1.20+ del sistema) -->
<PackageReference Include="VisioForge.CrossPlatform.Core.Linux.x64" Version="[2026.12.22]"/>
```

En Linux ARM64, `VisioForge.CrossPlatform.Core.Linux.arm64` sustituye al paquete `.Linux.x64`; consulte la [implementación en Ubuntu](../deployment-x/Ubuntu.md) para un fragmento de proyecto que elige uno según el identificador de runtime.

Para la lista completa de paquetes y soporte de frameworks de UI (WinForms, WPF, MAUI, Avalonia), consulte la [Guía de Instalación](../install/index.md).

### 2. Inicializar el SDK

Llama a `InitSDKAsync()` una vez al iniciar la aplicación antes de usar cualquier funcionalidad de reproducción:

```csharp
using VisioForge.Core;

await VisioForgeX.InitSDKAsync();
```

### 3. Reproducir video en C# (ejemplo mínimo)

El ejemplo usa el motor multiplataforma **MediaPlayerCoreX** (la API X).

```csharp
using VisioForge.Core;
using VisioForge.Core.MediaPlayerX;
using VisioForge.Core.Types.X.Sources;

// Crear instancia del reproductor vinculada a un control VideoView
var player = new MediaPlayerCoreX(videoView);

// Abrir un archivo de video
var source = await UniversalSourceSettings.CreateAsync(
    "C:\\Videos\\sample.mp4");
await player.OpenAsync(source);

// Iniciar reproducción
await player.PlayAsync();

// ... cuando termine:
await player.StopAsync();
await player.DisposeAsync();
```

### 4. Limpieza al cerrar

```csharp
VisioForgeX.DestroySDK();
```

## Flujo de trabajo principal

Toda aplicación de reproductor de medios sigue el mismo patrón:

1. **Inicializar SDK** — `VisioForgeX.InitSDKAsync()` (una vez por vida de la aplicación)
2. **Crear reproductor** — `new MediaPlayerCoreX(videoView)` para video, o sin vista para solo audio
3. **Abrir medio** — `await player.OpenAsync(source)` con una ruta de archivo o URL de stream
4. **Reproducir** — `await player.PlayAsync()`
5. **Controlar reproducción** — buscar con `Position_SetAsync()`, pausar con `PauseAsync()`, ajustar volumen
6. **Detener** — `await player.StopAsync()`
7. **Liberar** — `await player.DisposeAsync()` libera todos los recursos
8. **Destruir SDK** — `VisioForgeX.DestroySDK()` al cerrar la aplicación

## Escenarios comunes de reproductor de video en C\#

### Reproducir archivo de video en C# (MP4, AVI, MKV)

Abra y reproduzca cualquier archivo de video soportado con detección automática de codecs:

```csharp
var source = await UniversalSourceSettings.CreateAsync(
    "movie.mp4");
await player.OpenAsync(source);
await player.PlayAsync();
```

Ver tutorial completo: [Construir un Reproductor de Video en C#](guides/video-player-csharp.md)

### Reproducir Stream RTSP en C\#

Reproduce video en vivo desde cámaras IP y fuentes RTSP. Soporta RTSP, HTTP, HLS y MPEG-DASH:

```csharp
var source = await UniversalSourceSettings.CreateAsync(
    new Uri("rtsp://admin:password@192.168.1.100:554/stream"));
await player.OpenAsync(source);
await player.PlayAsync();
```

### Reproducir un stream HTTP/HTTPS en C\#

`HTTPSourceSettings` abre una URL HTTP o HTTPS a través de la fuente HTTP del propio SDK, con las opciones de petición que una cámara IP o un CDN suelen exigir: cabeceras personalizadas, cookies, usuario y contraseña, proxy, user agent y tiempos de espera. Úselo en lugar de `UniversalSourceSettings` cuando el servidor las necesite.

```csharp
var source = new HTTPSourceSettings(new Uri("https://camera.example.com/stream"), isLive: true)
{
    UserID = "user",
    UserPassword = "password",
    UserAgent = "MyApp/1.0",
    Timeout = TimeSpan.FromSeconds(10)
};

// ExtraHeaders es un diccionario, así que se pueden añadir tantas cabeceras como haga falta.
source.ExtraHeaders["Referer"] = "https://example.com/";

await player.OpenAsync(source);
await player.PlayAsync();
```

`isLive: true` (el valor predeterminado del constructor) indica que el stream es en vivo: no tiene duración y `Position_SetAsync` no puede posicionarse. Abra una grabación de duración fija con `isLive: false` para obtener la duración y el posicionamiento.

La fuente HTTP utiliza `souphttpsrc` de GStreamer, que se incluye en los redistribuibles de Windows y macOS, proviene de los paquetes de GStreamer de la distribución en Linux y está integrado en el GStreamer del SDK en Android e iOS.

Un stream en vivo protegido con un token Bearer, desde el controlador `Loaded` de una ventana WPF (`_player` es un campo `MediaPlayerCoreX`, `VideoView1` el `VideoView` de la ventana):

```csharp
// En el controlador Loaded de la ventana, una vez por aplicación
await VisioForgeX.InitSDKAsync();

// Sin el token, responde 401 Unauthorized
var http = new HTTPSourceSettings(new Uri("http://localhost:8080/live.ts"));
http.ExtraHeaders["Authorization"] = "Bearer demo-token";

_player = new MediaPlayerCoreX(VideoView1);
_player.OnError += (_, e) => Dispatcher.InvokeAsync(() => MessageBox.Show(e.Message));

if (await _player.OpenAsync(http))
    await _player.PlayAsync();
```

El proyecto WPF completo: [fuente HTTP con un bearer token en GitHub](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Player%20SDK%20X/_VideoTutorials/http-source-auth-short-wpf).

Un servidor que rechaza el usuario y la contraseña o el token responde 401 Unauthorized. Con un stream en vivo como este, el reproductor lo notifica mediante `OnError` y mantiene el stream abierto, sin ningún `OnStop`. Llame a `StopAsync` para liberarlo: entonces se produce `OnStop` en un hilo de trabajo, así que restablezca la interfaz mediante `Dispatcher.InvokeAsync`, igual que con `OnError`.

El video crea este reproductor en Visual Studio: una ventana WPF que abre un archivo protegido con usuario y contraseña y un stream en vivo protegido con un token Bearer, y muestra el 401 cuando falta alguno de los dos.

<div class="video-wrapper">
  <iframe src="https://www.youtube.com/embed/N8AHGRvkYSQ?controls=1" frameborder="0" allowfullscreen></iframe>
</div>

Código fuente del reproductor del video: [fuente HTTP con encabezados y usuario en GitHub](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Player%20SDK%20X/_VideoTutorials/http-source-auth-csharp-wpf).

### Reproducción solo de audio

Reproduce archivos de audio (MP3, AAC, FLAC, WAV) sin vista de video:

```csharp
var player = new MediaPlayerCoreX(); // no se necesita VideoView
var source = await UniversalSourceSettings.CreateAsync(
    "music.mp3");
await player.OpenAsync(source);
await player.PlayAsync();
```

### Extraer fotograma del video

Captura una imagen fija de la posición de reproducción actual:

```csharp
// Guarda el frame actual directamente a disco — el camino más simple.
bool saved = await player.Snapshot_SaveAsync("screenshot.jpg", SkiaSharp.SKEncodedImageFormat.Jpeg, quality: 85);

// O toma el VideoFrameX crudo para procesamiento en memoria (el caller posee el buffer de píxeles).
var frame = await player.Snapshot_GetAsync();
if (frame != null)
{
    // frame.Data (IntPtr), frame.DataSize, frame.Width, frame.Height, frame.Stride, frame.Format.
    // Libera el buffer no manejado cuando termines:
    frame.Free();
}
```

Ver: [Obtener un Fotograma Específico de un Archivo de Video](code-samples/get-frame-from-video-file.md)

### Control de búsqueda, volumen y velocidad

```csharp
// Buscar una posición específica
await player.Position_SetAsync(TimeSpan.FromSeconds(30));

// Obtener posición actual y duración
var position = await player.Position_GetAsync();
var duration = await player.DurationAsync();

// Ajustar volumen (0.0 a 1.0)
player.Audio_OutputDevice_Volume = 0.8;

// Cambiar velocidad de reproducción (0.25x a 4.0x)
await player.Rate_SetAsync(1.5);
```

### Reproducción en bucle y reproducción de segmentos

Reproduce un segmento específico de un archivo o repite continuamente:

```csharp
// Habilitar modo bucle
player.Loop = true;

// Reproducir un rango de tiempo específico
player.Segment_Start = TimeSpan.FromSeconds(10);
player.Segment_Stop = TimeSpan.FromSeconds(60);
```

Ver: [Modo Bucle y Reproducción por Rango de Posición](guides/loop-and-position-range.md)

## Formatos soportados

| Categoría | Formatos |
| --------- | -------- |
| Contenedores de Video | MP4, AVI, MKV, WMV, WebM, MOV, TS, MTS, FLV |
| Formatos de Audio | MP3, AAC, WAV, WMA, FLAC, OGG, Vorbis |
| Codecs de Video | H.264, H.265/HEVC, VP8, VP9, AV1, MPEG-2 |
| Protocolos de Streaming | RTSP, HTTP, HLS, MPEG-DASH |

## Soporte de plataformas

| Plataforma | Frameworks de UI | Notas |
| ---------- | ---------------- | ----- |
| Windows x64 | WinForms, WPF, WinUI, MAUI, Avalonia, Consola | Conjunto completo de características incluyendo motor DirectShow |
| macOS | MAUI, Avalonia, Consola | Renderizado basado en AVFoundation |
| Linux x64, ARM64 | Avalonia, Consola | Decodificación basada en GStreamer |
| Android | MAUI | Via integración MAUI |
| iOS | MAUI | Via integración MAUI |

Todas las plataformas anteriores usan **MediaPlayerCoreX**; el motor **MediaPlayerCore**, solo para Windows, añade la reproducción DirectShow.

Para implementaciones multiplataforma, consulte la [Guía del reproductor Avalonia](guides/avalonia-player.md) (escritorio, incluye Linux) o la [Guía del reproductor .NET MAUI](guides/maui-player.md) (móvil + escritorio).

## Documentación para desarrolladores

### Guías

* [Construir un Reproductor de Video en C# (WinForms / WPF)](guides/video-player-csharp.md)
* [Construir un Reproductor de Video en VB.NET](guides/video-player-vb-net.md)
* [Implementación de Reproductor Avalonia](guides/avalonia-player.md)
* [Reproductor .NET MAUI](guides/maui-player.md)
* [Implementación de Reproductor Android](guides/android-player.md)
* [Modo Bucle y Rango de Posición](guides/loop-and-position-range.md)
* [Todas las Guías](guides/index.md)

### Ejemplos de código

* [Obtener un Fotograma de un Archivo de Video](code-samples/get-frame-from-video-file.md)
* [Reproducir un Fragmento de un Archivo](code-samples/play-fragment-file.md)
* [Mostrar el Primer Fotograma](code-samples/show-first-frame.md)
* [Reproducción desde Memoria](code-samples/memory-playback.md)
* [API de Lista de Reproducción](code-samples/playlist-api.md)
* [Reproducción de Video en Reversa](code-samples/reverse-video-playback.md)
* [Todos los Ejemplos de Código](code-samples/index.md)

### Despliegue

* [Guía de Despliegue](deployment.md)

## Recursos para desarrolladores

* [Ejemplos de Código en GitHub](https://github.com/visioforge/.Net-SDK-s-samples/)
* [Referencia de API](https://api.visioforge.org/dotnet/api/index.html)
* [Registro de Cambios](../changelog.md)
* [Contrato de Licencia de Usuario Final](../../eula.md)
* [Información de Licenciamiento](https://www.visioforge.com/es/licensing)
