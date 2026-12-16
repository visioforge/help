---
title: "Live Video Compositor en .NET MAUI: estudio móvil en vivo"
description: "Cree un estudio móvil en vivo en C# con .NET MAUI: cámara, clip en imagen en imagen, logotipo, grabación MP4 y transmisión RTMP o YouTube en Android e iOS."
sidebar_label: Estudio móvil en vivo (MAUI)
tags:
  - Media Blocks SDK
  - .NET
  - MAUI
  - Android
  - iOS
  - macOS
  - Live Video Compositor
  - RTMP
  - YouTube
  - C#
primary_api_classes:
  - LiveVideoCompositor
  - LiveVideoCompositorSettings
  - SystemVideoSourceBlock
  - LVCVideoAudioInput
  - OverlayManagerImage
  - MP4OutputBlock
  - YouTubeOutputBlock
---

# Live Video Compositor en .NET MAUI

[Media Blocks SDK .NET](https://www.visioforge.com/media-blocks-sdk-net){ .md-button .md-button--primary target="_blank" }

Esta guía construye un pequeño estudio en vivo para un teléfono con el [Live Video Compositor](../LiveVideoCompositor/index.md)
(LVC) y .NET MAUI: la cámara del teléfono llena el cuadro, un clip de video se reproduce en imagen en imagen en una
esquina, un logotipo queda encima, y el resultado se graba en un archivo MP4 y se transmite a un servidor RTMP o a
YouTube al mismo tiempo. El mismo código C# funciona en Android, iOS, macOS y Windows.

![LVC Mobile Studio en un iPhone: Big Buck Bunny ocupa el lugar de la cámara y llena el cuadro vertical, un clip de Sintel se reproduce en imagen en imagen en la esquina inferior derecha, el logotipo de VisioForge está en la esquina superior izquierda y el selector de mezclador en CPU y los botones Stop, Add clip, Record y Go live están bajo la vista previa](live-video-compositor-maui-csharp.webp)

```mermaid
graph LR;
    Camera[Cámara del teléfono]-->Mixer[Mezclador LVC];
    Clip[Clip de video]-->Mixer;
    Mic[Micrófono]-->Mixer;
    Logo[Logotipo superpuesto]-->Mixer;
    Mixer-->Preview[Vista previa VideoView];
    Mixer-->MP4[Grabación MP4];
    Mixer-->RTMP[RTMP / YouTube];
```

El compositor mezcla todas las entradas en un único cuadro de programa. La vista previa, la grabación y la
transmisión son salidas de ese cuadro: cada una arranca y se detiene por su cuenta, y ninguna reinicia la cámara.

## Requisitos

- Un proyecto .NET MAUI con los destinos `net10.0-android`, `net10.0-ios` y `net10.0-maccatalyst`, más
  `net10.0-windows10.0.19041.0` en Windows. Android 9 (API 28) o posterior; iOS 18 y Mac Catalyst 18.2 o posterior.
- Paquetes NuGet: `VisioForge.DotNet.MediaBlocks`, `VisioForge.DotNet.Core.UI.MAUI` para el control `VideoView`, y
  el redist de cada plataforma: `VisioForge.CrossPlatform.Core.Android`, `VisioForge.CrossPlatform.Core.iOS`,
  `VisioForge.CrossPlatform.Core.macOS`, y `VisioForge.CrossPlatform.Core.Windows.x64` con
  `VisioForge.CrossPlatform.Libav.Windows.x64`. La [guía de instalación de MAUI](../../install/maui.md) muestra el
  archivo de proyecto y la configuración de `MauiProgram`.
- Un servidor RTMP para la transmisión: YouTube Live, o cualquier servidor que acepte RTMP, como MediaMTX en su red.

[Descargue la versión de prueba gratuita](https://www.visioforge.com/media-blocks-sdk-net?from=lvc-maui-guide#download)
para ejecutar la demo sin licencia.

## Paso 1: Pedir la cámara y el micrófono

Android no concede nada por sí solo. Declare ambos permisos en `Platforms/Android/AndroidManifest.xml`:

```xml
<uses-permission android:name="android.permission.CAMERA" />
<uses-permission android:name="android.permission.RECORD_AUDIO" />
```

y solicítelos en tiempo de ejecución, antes del primer inicio:

```csharp
await Permissions.RequestAsync<Permissions.Camera>();
await Permissions.RequestAsync<Permissions.Microphone>();
```

iOS y macOS preguntan al usuario en la primera captura, con el texto de `NSCameraUsageDescription` y
`NSMicrophoneUsageDescription` de `Info.plist`. Transmitir a un servidor de la red local también requiere
`NSLocalNetworkUsageDescription` en iOS y macOS. El sistema pregunta en la primera conexión, y ese primer intento
falla con `No route to host`; cuando el usuario permite el acceso, inicie la transmisión de nuevo.

## Paso 2: Crear el compositor con la forma de la cámara

La cámara de un teléfono entrega sus fotogramas girados según la pantalla, así que en vertical el cuadro es más alto
que ancho. El cuadro de programa toma el tamaño vertical de la cámara: un teléfono en vertical graba y transmite
video vertical.

```csharp
// La cámara trasera de un teléfono, la primera cámara en cualquier otro equipo.
var cameras = await DeviceEnumerator.Shared.VideoSourcesAsync();
var camera = cameras.FirstOrDefault(d => d.Facing == VideoCaptureDeviceFacing.Back) ?? cameras.FirstOrDefault();

var format = camera.GetHDVideoFormatAndFrameRate(out var frameRate);
var cameraSettings = new VideoCaptureDeviceSourceSettings(camera) { Format = format.ToFormat() };
cameraSettings.Format.FrameRate = frameRate;

// La cámara de un teléfono entrega los fotogramas girados según la pantalla: en vertical se intercambian ancho y alto.
var rotation = camera.CalculateVideoRotation();
var portrait = rotation == 90 || rotation == 270;
#if IOS && !MACCATALYST
portrait = cameraSettings.Orientation == IOSVideoSourceOrientation.Portrait
    || cameraSettings.Orientation == IOSVideoSourceOrientation.PortratUpsideDown;
#endif
_width = portrait ? cameraSettings.Format.Height : cameraSettings.Format.Width;
_height = portrait ? cameraSettings.Format.Width : cameraSettings.Format.Height;

var settings = new LiveVideoCompositorSettings(_width, _height, VideoFrameRate.FPS_30)
{
#if IOS || MACCATALYST
    // En Apple, Metal es el mezclador predeterminado y el más rápido (vea las preguntas frecuentes).
    MixerType = LVCMixerType.Metal,
#else
    MixerType = LVCMixerType.OpenGL,
#endif
    AudioEnabled = true,

    // El VideoView de MAUI de la página muestra el programa.
    VideoView = videoView.GetVideoView()
};

_compositor = new LiveVideoCompositor(settings);
```

`GetHDVideoFormatAndFrameRate` elige el formato 720p de la cámara, o el más cercano por debajo. `MixerType` es el
motor del compositor: `OpenGL` compone en la GPU y es el predeterminado en Android; `Metal` compone en la GPU mediante
Metal y es el predeterminado y el más rápido en iOS, iPadOS, macOS y Mac Catalyst (vea las preguntas frecuentes);
`CPU` funciona en todas las plataformas; `D3D11` es una opción más en Windows.

## Paso 3: Añadir la cámara y el micrófono

La cámara es una entrada a cuadro completo; el micrófono, una entrada de audio en su propio formato predeterminado.

```csharp
var cameraInfo = new VideoFrameInfoX(_width, _height, frameRate);
_camera = new SystemVideoSourceBlock(cameraSettings);
var cameraInput = new LVCVideoInput("Camera", _compositor, _camera, cameraInfo,
    new Rect(0, 0, _width, _height), autostart: true);
await _compositor.Input_AddAsync(cameraInput);

var microphone = (await DeviceEnumerator.Shared.AudioSourcesAsync()).FirstOrDefault(d => !d.IsLoopback);
if (microphone != null)
{
    var audioFormat = microphone.GetDefaultFormat();
    var microphoneInput = new LVCAudioInput("Microphone", _compositor,
        new SystemAudioSourceBlock(microphone.CreateSourceSettings(audioFormat)),
        new AudioInfoX(audioFormat.Format, audioFormat.SampleRate, audioFormat.Channels), autostart: true);
    await _compositor.Input_AddAsync(microphoneInput);
}
```

Guarde `_camera`: el paso 7 la pausa y la reanuda en Android.

## Paso 4: Poner un logotipo encima

Un `OverlayManagerImage` dibuja un mapa de bits sobre el cuadro de programa, por encima de todas las entradas. La
demo incluye `logo.png` como recurso sin procesar de MAUI (`Resources/Raw`):

```csharp
using (var stream = await FileSystem.OpenAppPackageFileAsync("logo.png"))
{
    _logoBitmap = SKBitmap.Decode(stream);
    _logo = new OverlayManagerImage(_logoBitmap, 24, 24);
}

_compositor.Video_Overlay_Add(_logo);

await _compositor.StartAsync();
```

La superposición se puede añadir antes o después de `StartAsync`, y quitar con `Video_Overlay_Remove(_logo)`. El
mapa de bits sigue siendo suyo: libérelo después del compositor. La
[guía de gráficos de emisión](live-video-overlays-csharp.md) muestra texto, relojes y superposiciones animadas con
el mismo gestor.

## Paso 5: Reproducir un clip en imagen en imagen

Un archivo de video elegido por el usuario se convierte en una segunda entrada de video, de un tercio del ancho del
cuadro, en la esquina inferior derecha.

```csharp
var file = await FilePicker.PickAsync(new PickOptions { FileTypes = FilePickerFileType.Videos });

#if IOS && !MACCATALYST
var clipSettings = await UniversalSourceSettings.CreateAsync(Foundation.NSUrl.FromFilename(file.FullPath));
#else
var clipSettings = await UniversalSourceSettings.CreateAsync(file.FullPath);
#endif
var info = clipSettings.GetInfo();
var videoInfo = info.GetVideoInfo();

var width = _width / 3;
var height = width * videoInfo.Height / videoInfo.Width;
var rect = new Rect(_width - 24 - width, _height - 24 - height, _width - 24, _height - 24);

// live: false deja que el archivo se decodifique a su ritmo, sincronizado con el reloj del compositor.
var clip = new LVCVideoAudioInput("Clip", _compositor, new UniversalSourceBlock(clipSettings),
    videoInfo, info.GetAudioInfo(), rect, autostart: true, live: false)
{
    ZOrder = 1
};

// Reinicia el clip al llegar al final.
clip.Pipeline.Loop = true;

await _compositor.Input_AddAsync(clip);
```

`ZOrder = 1` mantiene el clip por encima de la cámara. El sonido del clip se mezcla con el micrófono.

## Paso 6: Grabar y salir en vivo a la vez

La grabación y la transmisión son dos salidas más. Cada una se añade mientras el compositor funciona y se quita por
separado; quitar la salida MP4 finaliza el archivo mientras la transmisión continúa.

```csharp
// Los codificadores H.264 y AAC de la plataforma: MediaCodec en Android, VideoToolbox en iOS y macOS.
var file = Path.Combine(folder, $"lvc_{DateTime.Now:yyyyMMdd_HHmmss}.mp4");
var recording = new LVCVideoAudioOutput("MP4", _compositor,
    new MP4OutputBlock(new MP4SinkSettings(file), H264EncoderBlock.GetDefaultSettings(), AACEncoderBlock.GetDefaultSettings()),
    autostart: false);
await _compositor.Output_AddAsync(recording, start: true);

// Una clave de transmisión de YouTube, o la URL completa rtmp:// o rtmps:// de cualquier servidor.
var live = new LVCVideoAudioOutput("Live", _compositor,
    new YouTubeOutputBlock(new YouTubeSinkSettings("rtmp://192.168.1.45:1935/live/phone"),
        H264EncoderBlock.GetDefaultSettings(), AACEncoderBlock.GetDefaultSettings()),
    autostart: false);
await _compositor.Output_AddAsync(live, start: true);
```

```csharp
// Detener la grabación: el archivo MP4 se finaliza y la transmisión sigue.
await _compositor.Output_RemoveAsync(recording.ID);
```

`YouTubeSinkSettings` acepta una clave de transmisión sola para YouTube, o la URL completa de cualquier servidor RTMP.
En Android la demo graba en la carpeta Movies de la aplicación (`GetExternalFilesDir(Environment.DirectoryMovies)`),
visible por USB; en iOS, en Documents, que la aplicación Archivos muestra una vez definidos `UIFileSharingEnabled` y
`LSSupportsOpeningDocumentsInPlace` en `Info.plist`.

## Paso 7: Conservar la cámara durante una pausa en Android

Android retira la cámara a una aplicación que pasa a segundo plano, y el selector de archivos del paso 5 la lleva
allí. Libere la cámara al pausar y ábrala de nuevo al reanudar; mientras tanto, el compositor, la grabación y la
transmisión siguen funcionando.

```csharp
#if ANDROID
Window.Deactivated += (s, e) => _camera?.OnPause();
Window.Activated += (s, e) => _camera?.OnResume();
#endif
```

`OnResume` llamado en el hilo de la interfaz abre la cámara en un hilo en segundo plano y vuelve de inmediato; si la
cámara no se abre, el error llega por el evento `OnError` del compositor.

## Paso 8: Detener

`StopAsync` detiene todas las entradas y salidas y finaliza una grabación que siga en curso. Libere el mapa de bits
del logotipo después del compositor.

```csharp
await _compositor.StopAsync();
await _compositor.DisposeAsync();
_compositor = null;

_logo.Dispose();
_logoBitmap.Dispose();
```

## Demos

- **[LVC Mobile Studio](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Blocks%20SDK/MAUI/LVC%20Mobile%20Studio)** (MAUI): la aplicación de esta guía: cámara, clip en imagen en imagen, logotipo, grabación y transmisión RTMP o YouTube en Android, iOS, macOS y Windows.
- **[Live Video Compositor](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Blocks%20SDK/MAUI/Live%20Video%20Compositor)** (MAUI): una cámara, un archivo y una captura de pantalla mezclados en una vista previa.
- **[Live Video Compositor Demo](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Blocks%20SDK/WPF/CSharp/Live%20Video%20Compositor%20Demo)** (WPF): todos los tipos de fuente y salida del LVC en el escritorio.

Video de la captura: [*Big Buck Bunny*](https://peach.blender.org/), (c) Blender Foundation,
[CC BY 3.0](https://creativecommons.org/licenses/by/3.0/).

## Preguntas frecuentes

### ¿Qué mezclador debe usar un teléfono?

En Android, cualquiera de los dos; `OpenGL` es el predeterminado. En un Samsung Galaxy M55 (Android 14) con un
cuadro vertical de 720x1280, los mezcladores OpenGL y CPU mantuvieron 30 fps con la cámara, un clip en imagen en
imagen, el logotipo, una grabación MP4 y una transmisión RTMP en marcha.

En iOS, `Metal`, el predeterminado allí. En un iPhone 12 Pro Max con el mismo cuadro de 720x1280, el mezclador Metal
mantuvo 30 fps con la cámara, el clip, el logotipo, una grabación MP4 y una transmisión RTMP en marcha; el mezclador
OpenGL dio 8-20 fps. En un iPhone 16 Pro, los mezcladores Metal y CPU mantuvieron 30 fps con todo en marcha.

En macOS, cualquiera de ellos; `Metal` es el predeterminado. En un MacBook Pro con M4 Pro (macOS 27) y un cuadro de
1280x720, los mezcladores Metal, CPU y OpenGL mantuvieron 30 fps con la cámara, el logotipo, el clip, una grabación
MP4 y una transmisión RTMP a la vez.

### ¿En qué se diferencia de transmitir con OBS Studio?

OBS Studio es una aplicación de escritorio y no tiene versión móvil. Aquí la mezcla, la grabación y la transmisión
son llamadas a la API dentro de su propia aplicación MAUI: sus propios botones y diseño, y el mismo código en un
teléfono, una tableta y un equipo de escritorio.

### ¿Puedo transmitir a YouTube y grabar al mismo tiempo?

Sí: el paso 6 añade ambas como salidas de un mismo compositor. El video se codifica una vez por salida, así que una
grabación y una transmisión usan dos sesiones del codificador por hardware; el Galaxy M55 de la pregunta anterior
ejecutó ambas a 30 fps.

### ¿Cómo pruebo la transmisión sin una cuenta de YouTube?

Ejecute [MediaMTX](https://github.com/bluenviron/mediamtx) en un equipo de la misma red y transmita a
`rtmp://<IP del equipo>:1935/live/phone`. Abra `rtmp://<IP del equipo>:1935/live/phone` en VLC o compruébelo con
`ffprobe` para ver la transmisión.

### ¿Puede la transmisión ser horizontal?

Ponga el teléfono en horizontal antes de **Start**: el cuadro de programa toma el tamaño vertical de la cámara al
crear el compositor, así que un teléfono en horizontal transmite 1280x720.

## Véase también

- [Referencia del Live Video Compositor](../LiveVideoCompositor/index.md)
- [Estudio de transmisión en vivo en C#](live-streaming-studio-csharp.md)
- [Gráficos de emisión y superposiciones de video en vivo en C#](live-video-overlays-csharp.md)
- [Controles de cámara móvil en C#](mobile-camera-controls-csharp.md)
