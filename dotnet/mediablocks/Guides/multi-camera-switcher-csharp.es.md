---
title: "Guía de un conmutador multicámara en vivo en C# y .NET"
description: "Cree un conmutador multicámara en vivo en C#: cámaras NDI, RTSP y DeckLink en un multiview, corte con audio que sigue al vídeo, salida SDI y MP4."
sidebar_label: Conmutador multicámara
tags:
  - Media Blocks SDK
  - .NET
  - Windows
  - Live Video Compositor
  - NDI
  - RTSP
  - DeckLink
  - C#
primary_api_classes:
  - LiveVideoCompositor
  - LVCVideoAudioInput
  - VideoMixerStream
  - DecklinkVideoAudioSinkBlock
  - MP4OutputBlock
---

# Conmutador multicámara en C# .NET

[Media Blocks SDK .NET](https://www.visioforge.com/media-blocks-sdk-net){ .md-button .md-button--primary target="_blank" }

Esta guía crea un conmutador en vivo con el [Live Video Compositor](../LiveVideoCompositor/index.md) (LVC): hasta
cuatro cámaras - emisores NDI, cámaras RTSP y una entrada DeckLink -, cada una en su propio mosaico del multiview, y
una de ellas en programa. Un clic en un mosaico corta a esa cámara, y su audio sigue al corte. El programa sale a la
vez por una salida SDI DeckLink, por los altavoces y a un archivo MP4, y una cámara que se cae de la red mantiene su
último fotograma en lugar de parpadear en negro. Es el multiview y el programa de un mezclador por hardware, o del modo
estudio de OBS Studio, dentro de su propia aplicación C#.

![La Multi-Camera Switcher Demo: cuatro mosaicos de cámaras RTSP a la izquierda - una vista aérea de un aparcamiento y una autopista, la sala principal de Grand Central, el tráfico en una noche de lluvia y un cruce de calle concurrido - y la cámara 2 en programa a la derecha, con un borde rojo de tally; la salida de programa SDI está configurada en DeckLink Duo (2)](multi-camera-switcher-csharp.webp)

```mermaid
graph LR;
    NDI[Cámaras NDI]-->Mixer[Mezclador LVC];
    RTSP[Cámara RTSP]-->Mixer;
    SDIIn[Entrada DeckLink]-->Mixer;
    NDI-->Tiles[Mosaicos del multiview];
    RTSP-->Tiles;
    SDIIn-->Tiles;
    Mixer-->Program[Vista de programa];
    Mixer-->SDIOut[Salida SDI DeckLink];
    Mixer-->MP4[Grabación MP4];
    Mixer-->Speakers[Altavoces];
```

Cada cámara es una entrada a pantalla completa de un único compositor. El corte no reconstruye nada: hace opaca la
cámara elegida y transparentes las demás, así que es instantáneo, y todas las salidas - SDI, grabación, vista
previa - cambian a la vez.

## Requisitos

- Windows 10 u 11 y un proyecto WPF; la demo usa `net10.0-windows`.
- Paquetes NuGet: `VisioForge.DotNet.MediaBlocks`, `VisioForge.CrossPlatform.Core.Windows.x64` y
  `VisioForge.CrossPlatform.Libav.Windows.x64`.
- Cámaras: cualquier combinación de emisores NDI en la red, cámaras RTSP y entradas Blackmagic DeckLink. Para la
  salida SDI, una tarjeta DeckLink con salida (con el controlador Desktop Video instalado).

[Descargue la prueba gratuita](https://www.visioforge.com/media-blocks-sdk-net?from=multi-camera-switcher-guide#download)
para ejecutar la demo sin licencia.

## Paso 1: Crear el compositor

Un compositor de 1920x1080 a 25 fps con audio, el audio del programa en los altavoces predeterminados y un monitor de
programa. La frecuencia de fotogramas coincide con el modo SDI del paso 4.

```csharp
var settings = new LiveVideoCompositorSettings(1920, 1080, VideoFrameRate.FPS_25)
{
    AudioEnabled = true,

    // El audio del programa en los altavoces predeterminados.
    AudioOutput = new AudioRendererBlock(),

    // Una cámara que deja de enviar mantiene su último fotograma 30 segundos y luego pasa a negro.
    InputFrameHoldTimeout = TimeSpan.FromSeconds(30)
};

_compositor = new LiveVideoCompositor(settings);

// El monitor de programa: la salida compuesta.
await _compositor.Output_AddAsync(new LVCVideoViewOutput("Program", _compositor, ProgramView, autostart: true));
```

`InputFrameHoldTimeout` se explica en el paso 6.

## Paso 2: Añadir las cámaras y el multiview

Cada cámara es una entrada a pantalla completa. Su propiedad `VideoView` muestra la imagen propia de la cámara en un
mosaico del multiview, antes del mezclador, así que cada mosaico sigue en vivo sea cual sea la cámara en programa.

Un emisor NDI y una cámara RTSP informan de su formato por sí mismos: `NDISourceSettings.CreateAsync` y
`RTSPSourceSettings.CreateAsync` lo leen del flujo. Una cámara que envía audio se convierte en una
`LVCVideoAudioInput`, y una sin audio en una `LVCVideoInput`.

```csharp
// Un emisor NDI encontrado en la red.
var ndiSources = await DeviceEnumerator.Shared.NDISourcesAsync();
var ndi = await NDISourceSettings.CreateAsync(new ContextX(), ndiSources[0]);
var camera1 = CreateInput("Camera 1", new NDISourceBlock(ndi), ndi.GetInfo(), View1);

// Una cámara RTSP.
var rtsp = await RTSPSourceSettings.CreateAsync(new Uri("rtsp://192.168.1.45:8554/camera"), null, null, audioEnabled: true);
var camera2 = CreateInput("Camera 2", new RTSPSourceBlock(rtsp), rtsp.GetInfo(), View2);
```

```csharp
// El formato de una cámara de red se lee del propio flujo. Una con audio se convierte en una entrada de vídeo y audio.
private LVCInput CreateInput(string name, MediaBlock source, MediaFileInfo info, VideoView preview)
{
    if (info == null || info.VideoStreams.Count == 0)
    {
        Log($"{name}: the source sends no video.");
        source.Dispose();
        return null;
    }

    if (info.AudioStreams.Count > 0)
    {
        return new LVCVideoAudioInput(name, _compositor, source, info.GetVideoInfo(), info.GetAudioInfo(), FullFrame, autostart: true)
        {
            VideoView = preview
        };
    }

    return new LVCVideoInput(name, _compositor, source, info.GetVideoInfo(), FullFrame, autostart: true)
    {
        VideoView = preview
    };
}
```

Una entrada DeckLink funciona en el modo que usted elija. Su audio incrustado es la mitad de audio del mismo
subdispositivo: empareje ambos por `PersistentID`, porque los números de dispositivo de las listas de vídeo y de audio
no siempre coinciden.

```csharp
var mode = DecklinkMode.HD1080p25;
var video = new DecklinkVideoSourceSettings(device) { Mode = mode };

var audioDevice = (await DeviceEnumerator.Shared.DecklinkAudioSourcesAsync()).FirstOrDefault(x => x.PersistentID == device.PersistentID);
var audio = audioDevice != null ? new DecklinkAudioSourceSettings(audioDevice) : new DecklinkAudioSourceSettings(device.DeviceNumber);

mode.GetVideoInfoFromMode(out var width, out var height, out var frameRate);
var audioInfo = new AudioInfoX(audio.Format.ToFormat(), audio.SampleRate, (int)audio.Channels);

var camera3 = new LVCVideoAudioInput("Camera 3", _compositor, new DecklinkVideoAudioSourceBlock(video, audio),
    new VideoFrameInfoX(width, height, frameRate), audioInfo, FullFrame, autostart: true)
{
    VideoView = View3
};
```

`device` es uno de los elementos de `await DeviceEnumerator.Shared.DecklinkVideoSourcesAsync()`. Añada cada cámara con
`Input_AddAsync` antes de `StartAsync` y después inicie el compositor. `Input_AddAsync` recibe el tipo propio de la
entrada y `CreateInput` devuelve la clase base común `LVCInput`, así que un pequeño método auxiliar la convierte de
nuevo:

```csharp
// Input_AddAsync tiene una sobrecarga por tipo de entrada, así que una cámara tipada como LVCInput se convierte a su propio tipo.
private Task<bool> AddInputAsync(LVCInput input)
{
    return input is LVCVideoAudioInput videoAudio
        ? _compositor.Input_AddAsync(videoAudio)
        : _compositor.Input_AddAsync((LVCVideoInput)input);
}
```

```csharp
// _cameras, un campo LVCInput[4], guarda las cámaras que entraron; Cut, en el paso 3, conmuta entre ellas.
var cameras = new[] { camera1, camera2, camera3 };
for (var i = 0; i < cameras.Length; i++)
{
    // null: la fuente no envió vídeo (CreateInput lo registró).
    if (cameras[i] == null)
    {
        continue;
    }

    if (await AddInputAsync(cameras[i]))
    {
        _cameras[i] = cameras[i];
    }
    else
    {
        // El compositor rechazó la cámara: libere su fuente.
        cameras[i].Dispose();
    }
}

await _compositor.StartAsync();
```

`FullFrame` es `new Rect(0, 0, 1920, 1080)`: cada cámara cubre todo el fotograma del programa, escalada para encajar.

## Paso 3: Cortar a una cámara, con el audio detrás

El corte ajusta el flujo del mezclador de cada cámara: `Alpha = 1` para la cámara elegida y `0` para las demás. El
audio la sigue con `Input_AudioMute_Set`, que silencia o devuelve el sonido de una entrada en la mezcla. La demo lo
llama con un clic en un mosaico y con las teclas 1-4.

```csharp
// El corte: la cámara elegida pasa a ser totalmente opaca y las demás transparentes, y su audio es el único
// que se oye (el audio sigue al vídeo).
private void Cut(int index)
{
    if (_compositor == null || index < 0 || _cameras[index] == null)
    {
        return;
    }

    for (var i = 0; i < _cameras.Length; i++)
    {
        var camera = _cameras[i];
        if (camera == null)
        {
            continue;
        }

        var stream = _compositor.Input_VideoStream_Get(camera);
        if (stream != null)
        {
            stream.Alpha = i == index ? 1.0 : 0.0;
            _compositor.Input_VideoStream_Update(stream);
        }

        // false para una cámara sin audio: no hay nada que silenciar.
        _compositor.Input_AudioMute_Set(camera, i != index);

        _tiles[i].BorderBrush = i == index ? Brushes.Red : new SolidColorBrush(Color.FromRgb(0x33, 0x33, 0x33));
    }

    lbProgram.Text = $"Program: camera {index + 1}";
}
```

`Input_VideoStream_Get` devuelve el flujo una vez iniciado el compositor, así que haga el primer corte después de
`StartAsync`. Para mantener en la mezcla el sonido de todas las cámaras - el micrófono de un presentador en una
entrada, por ejemplo -, deje esa entrada sin silenciar o fije un nivel con `Input_AudioVolume_Set(input, 0.5)`. Ambos
valores se conservan tras detener e iniciar de nuevo el compositor.

## Paso 4: Enviar el programa por SDI

Un `DecklinkVideoAudioSinkBlock` en una salida DeckLink envía el programa por SDI con su audio. El modo debe coincidir
con el compositor: 1920x1080 a 25 fps es `HD1080p25`. Igual que en la entrada, la mitad de audio de la salida se
empareja por `PersistentID`.

```csharp
private async Task AddSdiOutputAsync(DecklinkVideoSinkInfo device)
{
    // La mitad de audio del mismo subdispositivo: emparejada por persistent ID, no por número.
    var audioDevice = (await DeviceEnumerator.Shared.DecklinkAudioSinksAsync()).FirstOrDefault(x => x.PersistentID == device.PersistentID);
    var audio = audioDevice != null ? new DecklinkAudioSinkSettings(audioDevice) : new DecklinkAudioSinkSettings(device.DeviceNumber);

    var sink = new DecklinkVideoAudioSinkBlock(new DecklinkVideoSinkSettings(device, SdiMode), audio);
    var output = new LVCVideoAudioOutput($"SDI {device.Name}", _compositor, sink, autostart: true);
    if (!await _compositor.Output_AddAsync(output))
    {
        Log($"The SDI output {device.Name} was not added.");
        output.Dispose();
    }
}
```

`device` es uno de los elementos de `await DeviceEnumerator.Shared.DecklinkVideoSinksAsync()`. La demo añade la salida
SDI antes de `StartAsync`; la misma llamada la añade también a un conmutador en marcha.

## Paso 5: Grabar el programa en MP4

La grabación es una salida más del mismo compositor, que se añade con el conmutador en marcha y se quita cuando se
detiene. Al quitarla, el archivo se finaliza.

```csharp
var file = Path.Combine(Environment.GetFolderPath(Environment.SpecialFolder.MyVideos), $"switcher_{DateTime.Now:yyyyMMdd_HHmmss}.mp4");
var mp4 = new MP4OutputBlock(new MP4SinkSettings(file), H264EncoderBlock.GetDefaultSettings(), AACEncoderBlock.GetDefaultSettings());
var output = new LVCVideoAudioOutput("Recording", _compositor, mp4, autostart: true);
if (await _compositor.Output_AddAsync(output, start: true))
{
    _recording = output;
}
```

```csharp
// Detener la grabación.
await _compositor.Output_RemoveAsync(_recording.ID);
_recording = null;
```

El SDI, los altavoces y la grabación llevan el mismo programa; un corte los cambia todos en el mismo fotograma.

## Paso 6: Una cámara caída mantiene su último fotograma

Cuando una cámara deja de enviar - un corte de red, un emisor que se cierra -, el compositor repite su último
fotograma durante `InputFrameHoldTimeout` y solo entonces la muestra en negro. Una caída breve en programa no se ve como
un destello negro. El valor predeterminado es de 24 horas, así que una cámara que no vuelve queda congelada; la demo
fija 30 segundos, de modo que una cámara muerta pasa a negro y el operador ve cuál ha fallado:

```csharp
InputFrameHoldTimeout = TimeSpan.FromSeconds(30)
```

Asígnelo antes de `StartAsync`; el valor se lee al construir las entradas. Una cámara que cae antes de que su primer
fotograma llegue al compositor no tiene nada que mantener y se ve en negro de inmediato.

## Un conmutador en la Live Video Compositor Demo

La Live Video Compositor Demo principal añade las mismas fuentes desde su menú **Add source** - **NDI source**,
**RTSP source** y **Decklink source** - y una salida **Decklink device**. Allí cada fuente tiene su propia posición en
el fotograma, así que el mismo compositor muestra todas las cámaras a la vez: una forma rápida de comprobar una cámara
antes de llevarla a un conmutador.

## Demos

- **[Multi-Camera Switcher Demo](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Blocks%20SDK/WPF/CSharp/Multi-Camera%20Switcher%20Demo)** (WPF) - el conmutador de esta guía: cuatro ranuras de cámara (NDI, RTSP, DeckLink), multiview, corte con el audio detrás, salida SDI y grabación MP4.
- **[Live Video Compositor Demo](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Blocks%20SDK/WPF/CSharp/Live%20Video%20Compositor%20Demo)** (WPF) - todos los tipos de fuente y salida del LVC.
- **[Live Streaming Studio Demo](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Blocks%20SDK/WPF/CSharp/Live%20Streaming%20Studio%20Demo)** (WPF) - fuentes, escenas, grabación y emisión.

Vídeo de las capturas: [*Carpark and freeway traffic*](https://mixkit.co/free-stock-video/carpark-and-freeway-traffic-2037/),
[*Commuters at New York's Grand Central station*](https://mixkit.co/free-stock-video/commuters-at-new-yorks-grand-central-station-4180/),
[*Traffic on a rainy night*](https://mixkit.co/free-stock-video/traffic-on-a-rainy-night-4331/) y
[*Crowds of people cross a street junction*](https://mixkit.co/free-stock-video/crowds-of-people-cross-a-street-junction-4401/),
todos de Mixkit, [Mixkit Stock Video Free License](https://mixkit.co/license/#videoFree).

## Preguntas frecuentes

### ¿Qué me da un conmutador con un SDK que no me dé OBS Studio?

OBS Studio es una aplicación: su modo estudio tiene vista previa y programa, pero funciona en su propia ventana y con
su propia interfaz. Aquí el multiview, el corte y cada salida son llamadas a la API en su aplicación: un corte desde
sus propios botones, una luz de tally, un script de automatización o un mando a distancia, la salida SDI y la grabación
iniciadas y detenidas por separado, y ninguna ventana si el conmutador funciona como servicio.

### ¿Cuántas cámaras puedo conmutar?

El compositor no tiene un límite fijo; la demo tiene cuatro ranuras. Cada cámara se decodifica todo el tiempo, así que
el límite es la CPU o la GPU que decodifica los flujos. Cuatro cámaras 1080p funcionan en un equipo de escritorio
normal.

### ¿Puedo hacer un fundido entre cámaras en lugar de un corte seco?

Sí. Cambie el `Alpha` de los dos flujos a lo largo de unos cientos de milisegundos - uno sube y el otro baja - con
`Input_VideoStream_Update` en cada paso. La guía [Estudio de streaming en vivo](live-streaming-studio-csharp.md)
cambia sus escenas con el mismo `Alpha`.

### Mi salida SDI está en negro. ¿Qué debo comprobar?

El modo debe ser uno que admita la tarjeta y debe coincidir con la frecuencia de fotogramas del compositor:
`HD1080p25` para un compositor a 25 fps. Compruebe también que ninguna otra aplicación, como Blackmagic Media Express,
ocupa la misma salida.

### Una cámara se congeló en programa. ¿Está averiada?

Dejó de enviar y el compositor mantiene su último fotograma (paso 6). Corte a otra cámara; cuando la cámara vuelva, su
imagen se moverá de nuevo.

## Véase también

- [Referencia del Live Video Compositor](../LiveVideoCompositor/index.md)
- [Estudio de streaming en vivo en C#](live-streaming-studio-csharp.md)
- [Gráficos de emisión y superposiciones en vivo en C#](live-video-overlays-csharp.md)
- [Clave de croma y un plató virtual en C#](chroma-key-virtual-set-csharp.md)
