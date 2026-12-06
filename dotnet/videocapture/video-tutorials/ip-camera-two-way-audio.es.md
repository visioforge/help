---
title: Audio bidireccional cámara IP en C# WPF — intercomunicador
description: "Hable por el altavoz de una cámara IP desde C# WPF: vista previa RTSP con el sonido de la cámara y el micrófono del PC en G.711 por el backchannel ONVIF."
tags:
  - Video Capture SDK
  - .NET
  - VideoCaptureCoreX
  - Windows
  - WPF
  - Capture
  - IP Camera
  - RTSP
  - ONVIF
  - Audio
  - C#
  - NuGet
primary_api_classes:
  - VideoCaptureCoreX
  - RTSPSourceSettings
  - AudioRendererSettings
  - DeviceEnumerator
  - VisioForgeX
video:
  id: FiIi5t47KeE
  upload_date: 2026-12-05T13:06:43Z
  duration: PT5M52S

---

# Audio bidireccional con una cámara IP en C# WPF

[Video Capture SDK .NET](https://www.visioforge.com/video-capture-sdk-net){ .md-button .md-button--primary target="_blank" }

## Descripción general

Este tutorial construye un pequeño intercomunicador en una aplicación C# WPF con el motor multiplataforma `VideoCaptureCoreX`:

- la URL RTSP de la cámara, su usuario y su contraseña se escriben en la ventana;
- un `VideoView` muestra la cámara en directo, y el propio micrófono de la cámara suena en los altavoces del PC elegidos en la ventana;
- el micrófono del PC elegido en la ventana suena en el altavoz de la cámara, enviado por el backchannel de audio RTSP de ONVIF;
- Start y Stop abren y cierran las dos direcciones a la vez.

Sirve para videoporteros, estaciones de intercomunicación y cámaras con altavoz o salida de audio. Cómo funciona el backchannel, la versión con Media Blocks y el volumen del altavoz por ONVIF se describen en la página de [audio bidireccional](../video-sources/ip-cameras/two-way-audio.md).

!!! note "Versión del SDK"
    `Audio_BackchannelSource` está en las versiones del SDK posteriores a 2026.11.16.

## Tutorial de implementación en vídeo

El siguiente vídeo construye la aplicación paso a paso:

<div class="video-wrapper">
  <iframe src="https://www.youtube.com/embed/FiIi5t47KeE?controls=1" frameborder="0" allowfullscreen></iframe>
</div>

## Repositorio del código fuente

El proyecto completo está en GitHub:

[Código fuente en GitHub](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Video%20Capture%20SDK%20X/_VideoTutorials/ip-camera-two-way-audio-wpf)

## Paquetes necesarios

- [VisioForge.DotNet.VideoCapture](https://www.nuget.org/packages/VisioForge.DotNet.VideoCapture/) — el SDK; el `VideoView` de WPF viene en él
- [VisioForge.CrossPlatform.Core.Windows.x64](https://www.nuget.org/packages/VisioForge.CrossPlatform.Core.Windows.x64/) — el runtime de GStreamer sobre el que funciona el motor X, con la fuente RTSP, los decodificadores y el codificador G.711 que usa el backchannel
- [VisioForge.CrossPlatform.Libav.Windows.x64](https://www.nuget.org/packages/VisioForge.CrossPlatform.Libav.Windows.x64/) — el decodificador AAC, para las cámaras que envían el sonido en AAC

Son los paquetes x64, por eso el proyecto indica `<PlatformTarget>x64</PlatformTarget>`; una aplicación de 32 bits usa los paquetes `.x86`. La lista completa está en [Implementación en Windows](../../deployment-x/Windows.md).

```bash
dotnet add package VisioForge.DotNet.VideoCapture
dotnet add package VisioForge.CrossPlatform.Core.Windows.x64
dotnet add package VisioForge.CrossPlatform.Libav.Windows.x64
```

## Ejemplo de implementación en C\#

### La ventana (MainWindow.xaml)

Los ajustes están a la izquierda y la cámara a la derecha. `PasswordBox` muestra puntos. Start está desactivado hasta que el SDK se ha cargado, y Stop hasta que la cámara ha arrancado; los ajustes están desactivados mientras se habla.

```xml
<Window x:Class="IpCameraTwoWayAudioWpf.MainWindow"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        xmlns:vf="clr-namespace:VisioForge.Core.UI.WPF;assembly=VisioForge.Core"
        Title="IP Camera Two-Way Audio" Height="560" Width="1000"
        Loaded="Window_Loaded" Closing="Window_Closing">
    <Grid Margin="10">
        <Grid.ColumnDefinitions>
            <ColumnDefinition Width="260" />
            <ColumnDefinition Width="*" />
        </Grid.ColumnDefinitions>

        <StackPanel Grid.Column="0" Margin="0,0,10,0">
            <StackPanel x:Name="pnlSettings">
                <Label Content="Camera URL" />
                <TextBox x:Name="edURL" />
                <Label Content="Login" Margin="0,10,0,0" />
                <TextBox x:Name="edLogin" />
                <Label Content="Password" Margin="0,10,0,0" />
                <PasswordBox x:Name="edPassword" />
                <Label Content="Microphone (to the camera speaker)" Margin="0,10,0,0" />
                <ComboBox x:Name="cbMicrophone" />
                <Label Content="Speakers (the camera's sound)" Margin="0,10,0,0" />
                <ComboBox x:Name="cbSpeakers" />
            </StackPanel>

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

### El código (MainWindow.xaml.cs)

```csharp
using System.ComponentModel;
using System.Windows;
using VisioForge.Core;
using VisioForge.Core.Types.X.AudioRenderers;
using VisioForge.Core.Types.X.Output;
using VisioForge.Core.Types.X.Sources;
using VisioForge.Core.VideoCaptureX;

namespace IpCameraTwoWayAudioWpf;

public partial class MainWindow : Window
{
    private VideoCaptureCoreX videoCapture1 = null!;

    private AudioCaptureDeviceInfo[] microphones = null!;

    private AudioOutputDeviceInfo[] speakers = null!;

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

        // Las entradas WASAPI2, sin sus entradas loopback (de altavoz)
        microphones = (await DeviceEnumerator.Shared.AudioSourcesAsync(AudioCaptureDeviceAPI.WASAPI2)).Where(device => !device.IsLoopback).ToArray();
        foreach (var device in microphones)
            cbMicrophone.Items.Add(device.DisplayName);

        // Preselecciona la entrada predeterminada de WASAPI2, que sigue al micrófono predeterminado del sistema
        if (cbMicrophone.Items.Count > 0) cbMicrophone.SelectedIndex = Math.Max(0, Array.FindIndex(microphones, device => device.IsDefault));

        speakers = await DeviceEnumerator.Shared.AudioOutputsAsync(AudioOutputDeviceAPI.WASAPI2);
        foreach (var device in speakers)
            cbSpeakers.Items.Add(device.DisplayName);

        // Preselecciona la salida predeterminada del sistema
        if (cbSpeakers.Items.Count > 0) cbSpeakers.SelectedIndex = Math.Max(0, Array.FindIndex(speakers, device => device.IsDefault));

        btStart.IsEnabled = true;
    }

    private async void btStart_Click(object sender, RoutedEventArgs e)
    {
        // Una URL http(s) es la dirección del servicio de dispositivo ONVIF de la cámara, resuelta a su flujo RTSP
        if (!Uri.TryCreate(edURL.Text, UriKind.Absolute, out var url)
            || url.Host.Length == 0
            || (url.Scheme != "rtsp" && url.Scheme != "rtsps" && url.Scheme != "http" && url.Scheme != "https"))
        {
            Title = "Enter the camera URL";
            return;
        }

        if (cbMicrophone.SelectedIndex < 0)
        {
            Title = "No microphone";
            return;
        }

        Title = "Connecting...";
        btStart.IsEnabled = false;
        pnlSettings.IsEnabled = false;

        var started = false;
        try
        {
            // El vídeo de la cámara y su propio micrófono, reproducidos en los altavoces elegidos
            videoCapture1.Video_Source = await RTSPSourceSettings.CreateAsync(url, edLogin.Text, edPassword.Password, audioEnabled: true);
            videoCapture1.Audio_OutputDevice = cbSpeakers.SelectedIndex < 0 ? null : new AudioRendererSettings(speakers[cbSpeakers.SelectedIndex]);
            videoCapture1.Audio_Play = true;

            // El micrófono del PC, enviado al altavoz de la cámara por el backchannel de audio ONVIF
            videoCapture1.Audio_BackchannelSource = microphones[cbMicrophone.SelectedIndex].CreateSourceSettingsVC();

            started = await videoCapture1.StartAsync();
        }
        catch (Exception ex)
        {
            Title = ex.Message;
        }

        // Un error del SDK publicado durante el inicio se queda en el título
        if (Title == "Connecting...") Title = started ? "Talking to the camera" : "The camera did not start";
        btStop.IsEnabled = started;
        btStart.IsEnabled = !started;
        pnlSettings.IsEnabled = !started;
    }

    private async void btStop_Click(object sender, RoutedEventArgs e)
    {
        btStop.IsEnabled = false;
        await videoCapture1.StopAsync();
        Title = "IP Camera Two-Way Audio";
        btStart.IsEnabled = true;
        pnlSettings.IsEnabled = true;
    }

    private async void Window_Closing(object sender, CancelEventArgs e)
    {
        if (btStart.IsEnabled)
        {
            videoCapture1.Dispose();
            VisioForgeX.DestroySDK();
            return;
        }

        e.Cancel = true; // todavía cargando o hablando: primero detener
        if (!btStop.IsEnabled) return; // ya cargando, iniciando o deteniendo
        btStop.IsEnabled = false;
        await videoCapture1.StopAsync();
        btStart.IsEnabled = true;
        await Dispatcher.InvokeAsync(Close); // no Close(): WPF lanza una excepción dentro de Closing
    }
}
```

## Características clave de la implementación

1. **Inicialización del SDK** - `VisioForgeX.InitSDKAsync` se ejecuta una vez, al cargarse la ventana. La primera ejecución en un PC tarda más, por eso Start se activa solo cuando termina. `VisioForgeX.DestroySDK` lo libera al cerrar la ventana
2. **La cámara** - `RTSPSourceSettings.CreateAsync` recibe la URL, el usuario y la contraseña como argumentos separados, de modo que la URL no los lleva. Con `audioEnabled: true` se usa el propio sonido de la cámara cuando su flujo lo tiene, y `Audio_Play` lo reproduce en los altavoces indicados en `Audio_OutputDevice`, ya que `Audio_Source` se deja vacío. Sin `Audio_OutputDevice` se reproduce en la salida predeterminada del sistema. El [directorio de marcas de cámaras IP](../../camera-brands/index.md) recoge las rutas RTSP de muchas cámaras
3. **El backchannel** - `Audio_BackchannelSource` acepta las mismas fuentes de audio que `Audio_Source`; `CreateSourceSettingsVC` convierte el micrófono elegido en una de ellas. La lista contiene las entradas WASAPI2 sin sus entradas loopback, que capturan lo que suena en los altavoces, así que cada micrófono aparece una vez con su propio nombre, además de la entrada "Default Audio Capture Device" de WASAPI2, que representa al micrófono predeterminado de Windows y lo sigue cuando cambia. Esa entrada queda preseleccionada, así que el micrófono predeterminado aparece dos veces: con su nombre y como esa entrada. Al iniciar, el SDK pide a la cámara su backchannel de audio ONVIF y le envía el micrófono en G.711 mu-law (PCMU) a 8000 Hz, el códec que ONVIF exige a toda cámara con salida de audio; a una cámara cuyo backchannel solo ofrece G.711 A-law (PCMA) le envía A-law. El sonido sale del PC tal como se captura, sin añadir el búfer de recepción RTSP
4. **El inicio** - una cámara que no responde tarda en fallar, por eso el título dice "Connecting..." y Start queda desactivado hasta que `StartAsync` termina. Un mensaje de `OnError` publicado durante el inicio se queda en el título
5. **Detener y cerrar** - `StopAsync` cierra las dos direcciones. Cerrar la ventana mientras funciona cancela el cierre, espera a `StopAsync` y vuelve a cerrar; mientras el SDK se carga, o hay un inicio o una detención en curso, el cierre se cancela: vuelva a cerrar la ventana cuando termine

## Solución de problemas

- **La cámara rechaza la conexión** - la ruta no corresponde a la marca de la cámara, o el usuario o la contraseña son incorrectos. Varias contraseñas erróneas seguidas hacen que muchas cámaras bloqueen la cuenta durante un tiempo
- **No llega ninguna imagen, con la URL y la contraseña correctas** - pedir el backchannel añade la cabecera ONVIF `Require: www.onvif.org/ver20/backchannel` a la petición DESCRIBE y al SETUP del backchannel, y una cámara sin backchannel puede rechazar cualquiera de ellas (responde 551 Option Not Supported): entonces un error sustituye al título, aunque el inicio ya haya indicado éxito. Deje `Audio_BackchannelSource` vacío y vuelva a iniciar: si llega la imagen, la cámara no tiene backchannel
- **Llega la imagen, pero el altavoz de la cámara está en silencio** - la cámara no ofrece backchannel, o no ofrece ni G.711 mu-law ni A-law a 8000 Hz: el SDK indica en el título de la ventana los códecs que ofrece la cámara. Compruebe que el audio bidireccional está activado en la interfaz web de la cámara, que ninguna aplicación del fabricante ni ningún NVR ocupa su canal de conversación, y suba el volumen del altavoz (consulte [Volumen del altavoz por ONVIF](../video-sources/ip-cameras/two-way-audio.md#volumen-del-altavoz-por-onvif))
- **No se oye a sí mismo por el micrófono de la cámara** - es lo esperado. Las cámaras con altavoz lo cancelan en su micrófono, así que compruebe el altavoz de oído, junto a la cámara
- **La persona junto a la cámara oye un eco** - el PC reproduce el sonido de la cámara en sus altavoces mientras su micrófono envía a la cámara, así que el micrófono del PC vuelve a captar el sonido de la cámara y lo devuelve. Use unos auriculares con micrófono en el PC, o ponga `Audio_Play` a `false`

## Transcripción del vídeo

### Qué vamos a construir

Hablemos a través del altavoz de una cámara IP desde una aplicación WPF de C#, con VisioForge Video Capture SDK. Esto es lo que vamos a construir: un pequeño intercomunicador. La ventana muestra la cámara en directo, y el propio micrófono de la cámara suena en los altavoces del PC. El micrófono del PC va en sentido contrario, al altavoz de la cámara. Start y Stop abren y cierran ambas direcciones a la vez. Sirve para videoporteros, estaciones de intercomunicación y cualquier cámara con altavoz.

### Cómo funciona

¿Cómo funciona? RTSP trae la imagen y el sonido de la cámara, como siempre. Las cámaras ONVIF con altavoz ofrecen además un canal de retorno de audio en la misma sesión RTSP. Usted asigna un micrófono a Audio_BackchannelSource, y al iniciar el SDK pide a la cámara ese canal de retorno. Envía el micrófono como G.711 a 8000 hercios: ley mu, que ONVIF exige, o ley A cuando la cámara solo ofrece esa.

### Requisitos previos

Necesita Windows 10 u 11, x64, y Visual Studio 2022 o 2026, con WPF en .NET 8 o posterior. Una cámara ONVIF con altavoz o salida de audio, con el audio bidireccional activado en su interfaz web. Y un micrófono en el PC. El motor es VideoCaptureCoreX, el motor multiplataforma del SDK, basado en GStreamer.

### Los paquetes

El proyecto usa tres paquetes NuGet. El propio Video Capture SDK, con el VideoView de WPF. El paquete core multiplataforma: el runtime de GStreamer para Windows x64, con la fuente RTSP y el codificador G.711. Y el paquete Libav, para cámaras que envían sonido AAC.

### La ventana

La ventana tiene la URL de la cámara, su usuario y su contraseña en un PasswordBox. Luego dos cuadros combinados: el micrófono que va a la cámara y los altavoces que reproducen la cámara. Start permanece desactivado hasta que el SDK se ha cargado, y Stop hasta que la cámara ha arrancado. El VideoView de la derecha muestra la cámara.

### Cargar el SDK

Cuando la ventana se carga, InitSDKAsync carga el SDK. VideoCaptureCoreX se crea con el VideoView, y OnError muestra cualquier mensaje del SDK en la barra de título. DeviceEnumerator enumera los micrófonos WASAPI2 sin sus entradas loopback, además de la entrada Default Audio Capture Device de WASAPI2, que sigue al micrófono predeterminado del sistema. Esa entrada queda preseleccionada. Los altavoces salen de las salidas WASAPI2, y también se preselecciona la salida predeterminada.

### Empezar a hablar

Al pulsar Start, RTSPSourceSettings.CreateAsync toma la URL, el usuario y la contraseña, con el audio de la cámara activado. Audio_OutputDevice son los altavoces elegidos, y Audio_Play reproduce en ellos el sonido de la cámara. Esta es la parte nueva. CreateSourceSettingsVC convierte el micrófono elegido en una fuente de audio, y Audio_BackchannelSource lo envía al altavoz de la cámara. Luego StartAsync abre ambas direcciones.

### Detener y cerrar

Stop llama a StopAsync, que cierra la imagen, el sonido de la cámara y el canal de retorno. Cerrar la ventana mientras habla cancela el cierre, espera a StopAsync y vuelve a cerrar. Cuando no hay nada en marcha, se libera el motor, y DestroySDK libera el SDK.

### Ejecutarla

Ejecute la aplicación y escriba la dirección RTSP de la cámara, su usuario y su contraseña. Elija el micrófono que va a la cámara y los altavoces para el sonido de la cámara. Haga clic en Start. La cámara aparece, y el título dice Talking to the camera. Ahora todo lo que oye el micrófono suena en el altavoz de la cámara. Aquí un cable de audio virtual sustituye al micrófono y reproduce una frase de voz grabada, y el medidor muestra lo que va a la cámara. Las cámaras cancelan su propio altavoz en su micrófono, así que el altavoz se comprueba de oído, junto a la cámara. Haga clic en Stop. Ambas direcciones se cierran.

### Solución de problemas

Si la imagen no llega, puede que la cámara rechace la petición del canal de retorno: deje Audio_BackchannelSource vacío e inicie de nuevo. Si la imagen llega pero el altavoz sigue en silencio, el título indica los códecs que ofrece la cámara. Si la persona junto a la cámara oye eco, el micrófono del PC capta el sonido de la cámara desde los altavoces: use unos auriculares con micrófono. Y compruebe que el audio bidireccional está activado en la interfaz web de la cámara, y que ninguna aplicación del fabricante ni grabador ocupa su canal de habla.

### Próximos pasos

A continuación, ajuste el volumen del altavoz de la cámara por ONVIF. O construya el mismo intercomunicador con Media Blocks, a través de la entrada de canal de retorno del bloque de fuente RTSP. O grabe una cámara IP en un archivo MP4. La guía escrita enlaza con todo ello. El código fuente completo está en GitHub, y la documentación en visioforge.com/help. Gracias por ver el vídeo.

## Guías relacionadas

- [Audio bidireccional con cámaras IP](../video-sources/ip-cameras/two-way-audio.md) — cómo funciona el backchannel, Media Blocks, volumen del altavoz por ONVIF
- [Grabar una cámara IP en MP4](ip-camera-capture-mp4.md) — la misma conexión con la cámara, grabada en un archivo
- [Configuración de la fuente RTSP](../video-sources/ip-cameras/rtsp.md) — transporte UDP/TCP, baja latencia
- [Integración de cámaras IP ONVIF](../video-sources/ip-cameras/onvif.md) — detección y elección de perfil

---
Visite nuestra página de [GitHub](https://github.com/visioforge/.Net-SDK-s-samples) para obtener más ejemplos de código. ¿Necesita la URL RTSP de su cámara? Consulte nuestro [directorio de marcas de cámaras IP](../../camera-brands/index.md).
