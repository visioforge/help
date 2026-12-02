---
title: Grabar pantalla y webcam en MP4 en C# — imagen en imagen
description: Grabe la pantalla con la webcam en una esquina y el micrófono en un solo MP4 desde C# WPF - imagen dentro de imagen para webinars y demostraciones.
sidebar_label: Pantalla y webcam en imagen dentro de imagen
tags:
  - Video Capture SDK
  - .NET
  - VideoCaptureCoreX
  - Windows
  - WPF
  - GStreamer
  - Capture
  - Screen Capture
  - Webcam
  - Picture-in-Picture
  - MP4
  - H.264
  - C#
  - NuGet
primary_api_classes:
  - VideoCaptureCoreX
  - VideoMixerSourceSettings
  - ScreenCaptureD3D11SourceSettings
  - VideoCaptureDeviceSourceSettings
  - MP4Output
  - DeviceEnumerator
  - VideoView
video:
  id: GL6fFBtkF3I
  upload_date: 2026-12-02T18:00:09Z
  duration: PT10M1S

---

# Grabar la pantalla y la webcam en un solo MP4

[Video Capture SDK .NET](https://www.visioforge.com/video-capture-sdk-net){ .md-button .md-button--primary target="_blank" }

Este tutorial graba un webinar o una demostración desde una aplicación C# WPF con el motor multiplataforma `VideoCaptureCoreX`:

- la pantalla llena la imagen;
- la webcam va en la esquina inferior derecha, sobre la pantalla;
- el micrófono se graba con ellas;
- todo va a un solo archivo MP4, vídeo H.264 y audio AAC, con vista previa en directo en la ventana.

`VideoMixerSourceSettings` combina la pantalla y la cámara en una imagen de 1920x1080 a 30 fotogramas por segundo antes de codificarla, así que el archivo no necesita edición posterior. El mezclador de vídeo requiere la edición PREMIUM de Video Capture SDK .NET.

!!! note "Versión del SDK"
    `ScreenCaptureD3D11SourceSettings` es una entrada del mezclador de vídeo desde la versión 2026.12.2 del SDK. Las versiones anteriores solo admiten ahí la obsoleta `ScreenCaptureDX9SourceSettings`.

## Tutorial de YouTube

<div class="video-wrapper">
  <iframe src="https://www.youtube.com/embed/GL6fFBtkF3I?controls=1" frameborder="0" allowfullscreen></iframe>
</div>

[Código fuente en GitHub](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Video%20Capture%20SDK%20X/_VideoTutorials/screen-webcam-pip-wpf)

### La versión corta

La misma grabación como aplicación de consola: la pantalla principal, la primera cámara y el primer micrófono, sin vista previa, hasta pulsar Intro.

```csharp
using VisioForge.Core;
using VisioForge.Core.Types;
using VisioForge.Core.Types.X.Output;
using VisioForge.Core.Types.X.Sources;
using VisioForge.Core.VideoCaptureX;

await VisioForgeX.InitSDKAsync();
await using var cap = new VideoCaptureCoreX();
cap.OnError += (_, e) =>
    Console.WriteLine(e.Message);
var fps = new VideoFrameRate(30);
var mix = new VideoMixerSourceSettings(
    1920, 1080, fps);
mix.Add(new ScreenCaptureD3D11SourceSettings
    { FrameRate = fps },
    new Rect(0, 0, 1920, 1080));
var cams = await DeviceEnumerator.Shared
    .VideoSourcesAsync();
mix.Add(new VideoCaptureDeviceSourceSettings(
    cams[0]), new Rect(1408, 778, 1888, 1048));
cap.Video_Source = mix;
var mics = await DeviceEnumerator.Shared
    .AudioSourcesAsync();
cap.Audio_Source =
    mics[0].CreateSourceSettingsVC();
cap.Audio_Record = true;
cap.Audio_Play = false;
cap.Outputs_Add(new MP4Output("webinar.mp4"));
if (!await cap.StartAsync()) return;
Console.ReadLine();
await cap.StopAsync();
```

Deténgala con Intro: cerrar la ventana o Ctrl+C termina la aplicación sin `StopAsync` y el archivo MP4 queda sin terminar. Su código: [screen-webcam-pip-short-console en GitHub](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Video%20Capture%20SDK%20X/_VideoTutorials/screen-webcam-pip-short-console).

## Paquetes NuGet requeridos

- [VisioForge.DotNet.VideoCapture](https://www.nuget.org/packages/VisioForge.DotNet.VideoCapture/) — el SDK; el `VideoView` de WPF viene en él
- [VisioForge.CrossPlatform.Core.Windows.x64](https://www.nuget.org/packages/VisioForge.CrossPlatform.Core.Windows.x64/) — el runtime de GStreamer sobre el que funciona el motor X, con las fuentes de pantalla y de cámara y el mezclador de vídeo
- [VisioForge.CrossPlatform.Libav.Windows.x64](https://www.nuget.org/packages/VisioForge.CrossPlatform.Libav.Windows.x64/) — el codificador de audio AAC

Son los paquetes x64, por eso el proyecto establece `<PlatformTarget>x64</PlatformTarget>`; una aplicación de 32 bits usa los paquetes `.x86`. Consulte [Implementación en Windows](../../deployment-x/Windows.md) para la lista completa.

```bash
dotnet add package VisioForge.DotNet.VideoCapture
dotnet add package VisioForge.CrossPlatform.Core.Windows.x64
dotnet add package VisioForge.CrossPlatform.Libav.Windows.x64
```

## La ventana en XAML

La cámara y el micrófono se eligen a la izquierda; la vista previa está a la derecha. Start está desactivado hasta que el SDK se ha cargado, y Stop hasta que la grabación ha empezado.

```xml
<Window x:Class="ScreenWebcamPipWpf.MainWindow"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        xmlns:vf="clr-namespace:VisioForge.Core.UI.WPF;assembly=VisioForge.Core"
        Title="Screen + webcam to MP4" Height="560" Width="1000"
        Loaded="Window_Loaded" Closing="Window_Closing">
    <Grid Margin="10">
        <Grid.ColumnDefinitions>
            <ColumnDefinition Width="260" />
            <ColumnDefinition Width="*" />
        </Grid.ColumnDefinitions>

        <StackPanel Grid.Column="0" Margin="0,0,10,0">
            <Label Content="Camera" />
            <ComboBox x:Name="cbCamera" />
            <Label Content="Microphone" Margin="0,10,0,0" />
            <ComboBox x:Name="cbMicrophone" />

            <StackPanel Orientation="Horizontal" Margin="0,20,0,0">
                <Button x:Name="btStart" Content="Start" Width="100" IsEnabled="False"
                        Click="btStart_Click" />
                <Button x:Name="btStop" Content="Stop" Width="100" Margin="10,0,0,0"
                        IsEnabled="False" Click="btStop_Click" />
            </StackPanel>
        </StackPanel>

        <vf:VideoView x:Name="VideoView1" Grid.Column="1" Background="Black" />
    </Grid>
</Window>
```

## El código de la ventana

```csharp
using System.ComponentModel;
using System.IO;
using System.Windows;
using VisioForge.Core;
using VisioForge.Core.Types;
using VisioForge.Core.Types.X.Output;
using VisioForge.Core.Types.X.Sources;
using VisioForge.Core.VideoCaptureX;
using Rect = VisioForge.Core.Types.Rect; // no el Rect de WPF

namespace ScreenWebcamPipWpf;

public partial class MainWindow : Window
{
    private VideoCaptureCoreX videoCapture1 = null!;

    private VideoCaptureDeviceInfo[] cameras = null!;

    private AudioCaptureDeviceInfo[] microphones = null!;

    public MainWindow()
    {
        InitializeComponent();
    }

    private async void Window_Loaded(object sender, RoutedEventArgs e)
    {
        await VisioForgeX.InitSDKAsync();

        videoCapture1 = new VideoCaptureCoreX(VideoView1);

        // Muestra los errores del SDK en la barra de título
        videoCapture1.OnError += (_, args) => Dispatcher.InvokeAsync(() => Title = args.Message);

        cameras = await DeviceEnumerator.Shared.VideoSourcesAsync();
        foreach (var device in cameras)
            cbCamera.Items.Add(device.DisplayName);

        microphones = await DeviceEnumerator.Shared.AudioSourcesAsync();
        foreach (var device in microphones)
            cbMicrophone.Items.Add(device.DisplayName);

        if (cbCamera.Items.Count > 0) cbCamera.SelectedIndex = 0;
        if (cbMicrophone.Items.Count > 0) cbMicrophone.SelectedIndex = 0;

        btStart.IsEnabled = true;
    }

    private async void btStart_Click(object sender, RoutedEventArgs e)
    {
        if (cbCamera.SelectedIndex < 0)
        {
            Title = "No camera";
            return;
        }

        Title = "Screen + webcam to MP4";

        // Una imagen de 1920x1080 a 30 fps: la pantalla la llena, la cámara va en la esquina inferior derecha
        var mixer = new VideoMixerSourceSettings(1920, 1080, new VideoFrameRate(30));
        mixer.Add(new ScreenCaptureD3D11SourceSettings { FrameRate = new VideoFrameRate(30) },
            new Rect(0, 0, 1920, 1080));
        mixer.Add(new VideoCaptureDeviceSourceSettings(cameras[cbCamera.SelectedIndex]),
            new Rect(1408, 778, 1888, 1048)); // 480x270, a 32 píxeles de los bordes
        videoCapture1.Video_Source = mixer;

        var hasMic = cbMicrophone.SelectedIndex >= 0;
        videoCapture1.Audio_Source = hasMic ? microphones[cbMicrophone.SelectedIndex].CreateSourceSettingsVC() : null;
        videoCapture1.Audio_Record = hasMic; // sin micrófono: graba solo vídeo
        videoCapture1.Audio_Play = false; // graba el micrófono sin reproducirlo

        // H.264 en el codificador de la GPU si lo hay, OpenH264 si no; audio AAC
        videoCapture1.Outputs_Clear();
        videoCapture1.Outputs_Add(new MP4Output(Path.Combine(
            Environment.GetFolderPath(Environment.SpecialFolder.MyVideos), $"webinar_{DateTime.Now:yyyyMMdd_HHmmss}.mp4")));

        btStart.IsEnabled = false;
        var started = await videoCapture1.StartAsync();
        btStop.IsEnabled = started;
        btStart.IsEnabled = !started;
    }

    private async void btStop_Click(object sender, RoutedEventArgs e)
    {
        btStop.IsEnabled = false;
        await videoCapture1.StopAsync();
        btStart.IsEnabled = true;
    }

    private async void Window_Closing(object sender, CancelEventArgs e)
    {
        if (btStart.IsEnabled)
        {
            videoCapture1.Dispose();
            VisioForgeX.DestroySDK();
            return;
        }

        e.Cancel = true; // aún cargando o grabando: primero se finaliza el MP4
        if (!btStop.IsEnabled) return; // ya está cargando, iniciando o deteniéndose
        btStop.IsEnabled = false;
        await videoCapture1.StopAsync();
        btStart.IsEnabled = true;
        await Dispatcher.InvokeAsync(Close); // no Close(): WPF lanza una excepción dentro de Closing
    }
}
```

## Cómo funciona

1. **Inicialización del SDK** — `VisioForgeX.InitSDKAsync` se ejecuta una vez, al cargar la ventana. La primera ejecución en un PC tarda más, por eso Start se activa solo cuando termina. `VisioForgeX.DestroySDK` lo libera al cerrar la ventana.
2. **El mezclador** — `VideoMixerSourceSettings` es la fuente de vídeo del motor. Su constructor fija el tamaño y la frecuencia de fotogramas de la imagen grabada, y cada `Add` coloca una entrada en ella. `Rect` es izquierda, arriba, derecha y abajo en esa imagen, así que `new Rect(1408, 778, 1888, 1048)` es un recuadro de 480x270 a 32 píxeles de los bordes derecho e inferior. Una entrada añadida después se dibuja sobre las anteriores, por eso la cámara va en segundo lugar.
3. **La pantalla** — `ScreenCaptureD3D11SourceSettings` captura todo el monitor principal con el cursor del ratón. Usa DXGI Desktop Duplication, que empieza al instante incluso con la pantalla quieta, y recurre a Windows Graphics Capture donde Desktop Duplication no está disponible. Su frecuencia predeterminada es 10 fps, así que el código fija 30, la del mezclador. El monitor se escala al recuadro de 1920x1080: una pantalla 4K se graba a la mitad de su tamaño.
4. **La cámara** — `new VideoCaptureDeviceSourceSettings(camera)` elige 1920x1080 a 25 fps o más si la cámara lo tiene, si no 1280x720, si no otro formato. El mezclador la escala al recuadro de la esquina.
5. **El micrófono** — `CreateSourceSettingsVC` convierte el micrófono elegido en el `Audio_Source` del motor. `Audio_Record` lo incluye en el archivo, y `Audio_Play` es `false`, así que no se reproduce en los altavoces.
6. **Salida MP4** — `MP4Output` sin ajustes de codificador elige NVIDIA NVENC, luego AMD AMF, luego Intel Quick Sync, y OpenH264 en la CPU si no hay ninguno. El audio es AAC. Una salida permanece en el motor tras una grabación, por eso `Outputs_Clear` se ejecuta antes de cada nueva.
7. **Inicio, parada y cierre** — `StartAsync` devuelve si la grabación empezó, y `StopAsync` finaliza el archivo MP4. Cerrar la ventana durante una grabación cancela el cierre, espera a `StopAsync` y vuelve a cerrar.

## Notas

- WPF tiene su propio tipo `Rect` en `System.Windows`, por eso el archivo nombra el del SDK con `using Rect = VisioForge.Core.Types.Rect;`.
- El mezclador no conserva la relación de aspecto de una entrada: una cámara 4:3 o un monitor 16:10 se estira a su recuadro 16:9. Dé a esa entrada un recuadro con sus propias proporciones, por ejemplo `new Rect(1528, 778, 1888, 1048)` (360x270) para una cámara 4:3.
- La vista previa muestra la pantalla que graba, así que la ventana de la aplicación aparece dentro de sí misma, en la vista previa y en el archivo. En un PC con dos monitores, mueva la ventana al que no se graba, o grabe otro monitor con `MonitorIndex`; con un solo monitor, minimícela tras Start y restáurela para detener.
- La primera cámara de la lista no siempre es una webcam: una tarjeta de captura sin señal también aparece como cámara y no graba nada. En ese caso, elija la cámara por su nombre.
- Sin micrófono en la lista, el MP4 contiene solo vídeo.
- Sin licencia, el SDK funciona como versión de prueba y dibuja su marca de agua en la grabación.

## Preguntas frecuentes

### ¿Cómo muevo la webcam a otra esquina o cambio su tamaño?

Cambie el `Rect` de la entrada de la cámara. Es izquierda, arriba, derecha y abajo en la imagen del mezclador: para la esquina inferior izquierda use `new Rect(32, 778, 512, 1048)`, para la superior derecha `new Rect(1408, 32, 1888, 302)`. Un recuadro más grande da una cámara más grande; mantenga sus proporciones iguales a las de la cámara para no estirarla. `VideoMixerSourceSettings` también acepta la entrada como enteros `left, top, right, bottom` en la sobrecarga `Add(source, left, top, right, bottom)`.

### ¿Puedo grabar otro monitor o una parte de la pantalla?

Sí. Establezca `MonitorIndex` en `ScreenCaptureD3D11SourceSettings` para grabar otro monitor (`0` es el primer monitor, `-1` el principal), o su `Rectangle` para grabar una zona del monitor. Mantenga el recuadro de la pantalla en el mezclador con las proporciones de la zona, o la zona se estira. Consulte [Configuración de la fuente de pantalla](../video-sources/screen.md) para todas las opciones.

### ¿Puedo grabar el sonido del sistema además del micrófono?

Sí. `AudioMixerSourceSettings` mezcla varias fuentes de audio en una sola pista. En `btStart_Click`, sustituya la línea `hasMic` y las tres líneas `Audio_` que la siguen por el código de abajo: añade a los `Inputs` del mezclador el micrófono elegido y una `LoopbackAudioCaptureDeviceSourceSettings` de los altavoces predeterminados del sistema (los primeros si ninguno está marcado como predeterminado), y graba las dos, o la que tenga el PC. `DeviceEnumerator.Shared.AudioOutputsAsync(AudioOutputDeviceAPI.WASAPI2)` enumera los altavoces; el tutorial de [captura de pantalla a MP4](screen-capture-mp4.md) deja que el usuario elija uno.

```csharp
// El micrófono y el sonido de los altavoces predeterminados, mezclados en una sola pista
var speakers = await DeviceEnumerator.Shared.AudioOutputsAsync(AudioOutputDeviceAPI.WASAPI2);
var speaker = Array.Find(speakers, device => device.IsDefault) ?? speakers.FirstOrDefault();

var audio = new AudioMixerSourceSettings();
if (cbMicrophone.SelectedIndex >= 0) audio.Inputs.Add(microphones[cbMicrophone.SelectedIndex].CreateSourceSettingsVC());
if (speaker != null) audio.Inputs.Add(new LoopbackAudioCaptureDeviceSourceSettings(speaker));

// Graba la mezcla, o solo vídeo si el PC no tiene ninguno de los dos
videoCapture1.Audio_Source = audio.Inputs.Count > 0 ? audio : null;
videoCapture1.Audio_Record = audio.Inputs.Count > 0;
videoCapture1.Audio_Play = false;
```

### ¿Qué edición de Video Capture SDK .NET necesito?

El mezclador de vídeo, y con él la imagen dentro de imagen, requiere la edición PREMIUM. Sin licencia, el SDK funciona como versión de prueba con una marca de agua en el vídeo. Visite la [página del producto](https://www.visioforge.com/video-capture-sdk-net) para ver las ediciones y los precios.

## Ver también

- [Captura de pantalla a MP4](screen-capture-mp4.md) — solo la pantalla, con el sonido del sistema
- [Mezcla de vídeo e imagen dentro de imagen](../video-processing/video-mixing.md) — el mezclador en detalle: más entradas, chroma key, cambios de disposición durante la grabación
- [Configuración de la fuente de pantalla](../video-sources/screen.md) — zona de captura, varios monitores, cursor y frecuencia de fotogramas
- [Webcam a MP4 en WPF](video-capture-webcam-mp4-wpf.md) — solo la webcam
- [Video Capture SDK .NET](https://www.visioforge.com/video-capture-sdk-net) — página del producto y descargas
