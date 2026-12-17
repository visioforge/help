---
title: NVR web en Blazor - movimiento y grabación pre-evento C#
description: Cree un NVR en el navegador con C# y Blazor Server - cámaras IP en vivo por WebRTC, detección de movimiento y clips MP4 con pre-evento en la página.
sidebar_label: NVR web en Blazor
tags:
  - Media Blocks SDK
  - .NET
  - MediaBlocksPipeline
  - Windows
  - IP Camera
  - RTSP
  - WebRTC
  - Motion Detection
  - Recording
  - MP4
  - H.264
  - AAC
  - Blazor
  - C#
primary_api_classes:
  - RTSPRAWSourceBlock
  - WHEPServerSinkBlock
  - PreEventRecordingBlock
  - MotionDetectionBlock
  - TeeBlock
  - MediaBlocksPipeline

---

# NVR web en Blazor: cámaras en vivo, detección de movimiento y grabación de pre-evento

[Media Blocks SDK .NET](https://www.visioforge.com/media-blocks-sdk-net){ .md-button .md-button--primary target="_blank" }

!!! info "Ejemplo de demostración"
    El código de esta guía procede de la demo [Web NVR Blazor Server](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Blocks%20SDK/Blazor/Web%20NVR%20Blazor%20Server) (Windows x64, .NET 10). Lee las cámaras de `appsettings.json`, las muestra en vivo en una cuadrícula, graba clips de movimiento y los reproduce en la misma página, todo tras un único inicio de sesión.

## Qué va a construir

![La demo Web NVR Blazor Server del Media Blocks SDK .NET: dos cámaras IP en vivo en la cuadrícula, una de ellas grabando, y la lista Events de clips de movimiento con el clip seleccionado reproduciéndose encima](web-nvr-blazor.webp)

Un pequeño grabador de vídeo en red que funciona en el navegador:

- una cuadrícula con todas las cámaras en vivo por WebRTC, con menos de un segundo de retardo;
- un indicador de movimiento en cada mosaico;
- un clip MP4 con el sonido de la cámara por cada evento de movimiento, que empieza varios segundos **antes** de que comenzara el movimiento;
- una lista de eventos en la que un clic reproduce el clip en la página;
- HTTPS y un único usuario y contraseña de `appsettings.json`.

El H.264 de la cámara nunca se recodifica. La vista en vivo, el grabador y el detector de movimiento reciben el flujo tal como lo envió la cámara, y solo el detector de movimiento lo decodifica.

## El pipeline de una cámara

Cada cámara tiene su propio `MediaBlocksPipeline`, así que una cámara que se desconecta no detiene a las demás.

```mermaid
graph LR;
    cam["Cámara IP"] -- "RTSP" --> RTSPRAWSourceBlock;
    RTSPRAWSourceBlock -- "H.264" --> TeeBlock;
    TeeBlock --> WHEPServerSinkBlock;
    TeeBlock --> PreEventRecordingBlock;
    TeeBlock --> H264DecoderBlock;
    H264DecoderBlock --> MotionDetectionBlock;
    MotionDetectionBlock --> NullRendererBlock;
    RTSPRAWSourceBlock -- "AAC" --> PreEventRecordingBlock;
    RTSPRAWSourceBlock -- "AAC" --> DecodeBinBlock;
    DecodeBinBlock -- "PCM" --> WHEPServerSinkBlock;
    MotionDetectionBlock -. "OnMotionDetected → TriggerRecording" .-> PreEventRecordingBlock;
    WHEPServerSinkBlock -- "WebRTC" --> browser["Navegador"];
```

- `RTSPRAWSourceBlock` entrega el H.264 y el audio de la cámara sin decodificarlos.
- `TeeBlock` copia el vídeo a tres ramas.
- `WHEPServerSinkBlock` envía el H.264 a cada navegador que abre la página. Recibe audio decodificado y lo codifica a Opus, el códec que los navegadores aceptan por WebRTC.
- `PreEventRecordingBlock` guarda en memoria los últimos segundos de vídeo y audio. Al dispararse, los escribe en un archivo MP4 y sigue grabando en vivo hasta que se agota el tiempo post-evento.
- `H264DecoderBlock` y `MotionDetectionBlock` miden el movimiento en cada fotograma; `NullRendererBlock` cierra esa rama.

```csharp
// Vídeo codificado directamente de la cámara, y su audio si lo tiene (CreateAsync desactiva el audio en caso contrario).
var rtspSettings = await RTSPRAWSourceSettings.CreateAsync(new Uri(camera.Url), camera.Login, camera.Password, audioEnabled: true);

var pipeline = new MediaBlocksPipeline();

var rtsp = new RTSPRAWSourceBlock(rtspSettings);
var videoTee = new TeeBlock(3, MediaBlockPadMediaType.Video);
var whep = new WHEPServerSinkBlock(new WHEPServerSinkSettings { ServerAddress = $"http://127.0.0.1:{FirstWhepPort + index}" });
var recorder = new PreEventRecordingBlock(new PreEventRecordingSettings
{
    PreEventDuration = TimeSpan.FromSeconds(_settings.PreEventSeconds),
    PostEventDuration = TimeSpan.FromSeconds(_settings.PostEventSeconds),
})
{
    AudioEnabled = rtspSettings.AudioEnabled,
};
var decoder = new H264DecoderBlock();
var motion = new MotionDetectionBlock(new MotionDetectionBlockSettings { MotionThreshold = _settings.MotionThreshold });
var motionSink = new NullRendererBlock(MediaBlockPadMediaType.Video);

pipeline.Connect(rtsp.VideoOutput, videoTee.Input);
pipeline.Connect(videoTee.Outputs[0], whep.VideoInput);
pipeline.Connect(videoTee.Outputs[1], recorder.VideoInput);
pipeline.Connect(videoTee.Outputs[2], decoder.Input);
pipeline.Connect(decoder.Output, motion.Input);
pipeline.Connect(motion.Output, motionSink.Input);
```

## Grabar el sonido de la cámara

La vista en vivo y el clip necesitan el audio en formas distintas: WebRTC transporta Opus, y un MP4 que reproduce el navegador lleva AAC. El AAC de una cámara entra en el clip sin cambios. Si la cámara envía G.711, su audio se decodifica una vez y se codifica a AAC para el clip.

```csharp
if (rtspSettings.AudioEnabled)
{
    // WHEP recibe audio decodificado (codifica Opus para el navegador), el clip MP4 recibe AAC.
    var audioDecoder = new DecodeBinBlock(renderVideo: false, renderAudio: true, renderSubtitle: false);
    var audioTee = new TeeBlock(2, MediaBlockPadMediaType.Audio);
    var cameraSendsAac = rtspSettings.GetInfo().RTPStreams.FirstOrDefault(s => s.Type == CapsType.Audio)?.EncodingName == "MPEG4-GENERIC";
    if (cameraSendsAac)
    {
        // El AAC de la cámara entra en el clip tal cual.
        pipeline.Connect(rtsp.AudioOutput, audioTee.Input);
        pipeline.Connect(audioTee.Outputs[0], recorder.AudioInput);
        pipeline.Connect(audioTee.Outputs[1], audioDecoder.Input);
        pipeline.Connect(audioDecoder.AudioOutput, whep.AudioInput);
    }
    else
    {
        // G.711 y otros códecs que el navegador no reproduce desde MP4: decodificar una vez, codificar AAC para el clip.
        var aacEncoder = new AACEncoderBlock();
        pipeline.Connect(rtsp.AudioOutput, audioDecoder.Input);
        pipeline.Connect(audioDecoder.AudioOutput, audioTee.Input);
        pipeline.Connect(audioTee.Outputs[0], whep.AudioInput);
        pipeline.Connect(audioTee.Outputs[1], aacEncoder.Input);
        pipeline.Connect(aacEncoder.Output, recorder.AudioInput);
    }
}
```

Con `AudioEnabled` activado, el grabador acepta un disparo solo después de recibir la primera muestra de audio. Una cámara que anuncia audio en su descripción RTSP pero nunca lo envía no graba nada, y su vista en vivo también queda en negro: el servidor WHEP arranca solo cuando cada entrada ha enviado su formato. Desactive el audio en la configuración de la cámara.

## El movimiento inicia la grabación

`OnMotionDetected` se dispara en cada fotograma cuyo nivel de movimiento alcanza `MotionThreshold`. La primera llamada inicia un clip. Mientras se graba un clip, `TriggerRecording` solo reinicia el temporizador post-evento, de modo que el clip dura lo que dura el movimiento.

```csharp
// Se lanza en cada fotograma por encima del umbral: el primero inicia un clip, los siguientes lo prolongan.
motion.OnMotionDetected += (s, e) =>
{
    state.LastMotion = DateTime.Now;
    recorder.TriggerRecording(Path.Combine(RecordingsFolder, $"cam{index}_{DateTime.Now:yyyyMMdd_HHmmss}.mp4"));
};

var started = DateTime.Now;
recorder.OnRecordingStarted += (s, e) =>
{
    started = DateTime.Now;
    state.Recording = true;
};
recorder.OnRecordingStopped += (s, e) =>
{
    state.Recording = false;
    lock (_events) _events.Insert(0, new NvrEvent(state.Name, started, Path.GetFileName(e.Filename)));
};
```

La parte de pre-evento de un clip empieza en un fotograma clave. Con un fotograma clave cada 4 segundos y `PreEventSeconds` = 10, un clip contiene entre 6 y 10 segundos anteriores al movimiento. Configure el intervalo de fotogramas I de la cámara en 1-2 segundos para obtener una duración de pre-evento estable.

## La parte web

La página Blazor lee el estado de las cámaras dos veces por segundo y reproduce cada mosaico con un pequeño reproductor WHEP en JavaScript (`wwwroot/whep.js`). Tres partes de `Program.cs` ponen la página y el vídeo tras HTTPS y un inicio de sesión.

**Inicio de sesión con cookie.** Un usuario y una contraseña de `appsettings.json`. Todas las páginas Razor salvo `/login` lo exigen, y también el hub de Blazor.

```csharp
builder.Services.AddAuthentication(CookieAuthenticationDefaults.AuthenticationScheme)
    .AddCookie(options => options.LoginPath = "/login");
builder.Services.AddAuthorization();

builder.Services.AddRazorPages(options =>
{
    options.Conventions.AuthorizeFolder("/");
    options.Conventions.AllowAnonymousToPage("/Login");
});
```

**Proxy WHEP.** Cada `WHEPServerSinkBlock` escucha en HTTP sin cifrar en `127.0.0.1` y no envía cabeceras CORS. La página llega al servidor de la cámara N a través de `/cam/N/whep/` en su propio origen HTTPS, lo que evita el contenido mixto y pone el vídeo en vivo tras el mismo inicio de sesión.

```csharp
var whepClient = new HttpClient();
app.Map("/cam/{camera:int}/whep/{**rest}", async (HttpContext context, int camera, string rest, NvrService nvr) =>
{
    if (camera < 0 || camera >= nvr.Cameras.Count)
    {
        context.Response.StatusCode = StatusCodes.Status404NotFound;
        return;
    }

    using var forward = new HttpRequestMessage(new HttpMethod(context.Request.Method), $"http://127.0.0.1:{NvrService.FirstWhepPort + camera}/whep/{rest}");
    if (context.Request.ContentLength > 0)
    {
        forward.Content = new StreamContent(context.Request.Body);
        forward.Content.Headers.TryAddWithoutValidation("Content-Type", context.Request.ContentType);
    }

    using var reply = await whepClient.SendAsync(forward);
    if (reply.Headers.Location != null)
    {
        // La URL de sesión que el reproductor elimina al salir, bajo el mismo prefijo /cam/N.
        context.Response.Headers.Location = $"/cam/{camera}{reply.Headers.Location.OriginalString}";
    }

    context.Response.StatusCode = (int)reply.StatusCode;
    context.Response.ContentType = reply.Content.Headers.ContentType?.ToString();
    await reply.Content.CopyToAsync(context.Response.Body);
}).RequireAuthorization();
```

**Reproducción de clips.** Un clip terminado es un MP4 normal con H.264 y AAC, que cualquier navegador principal reproduce en un elemento `<video>`. Las solicitudes de rango permiten al navegador buscar dentro del clip.

```csharp
app.MapGet("/recordings/{file}", (string file, NvrService nvr) =>
{
    var path = Path.Combine(nvr.RecordingsFolder, Path.GetFileName(file));
    return File.Exists(path) ? Results.File(path, "video/mp4", enableRangeProcessing: true) : Results.NotFound();
}).RequireAuthorization();
```

## Configuración

```json
"Nvr": {
  "Login": "admin",
  "Password": "change-me",
  "RecordingsFolder": "Recordings",
  "PreEventSeconds": 10,
  "PostEventSeconds": 10,
  "MotionThreshold": 5,
  "Cameras": [
    { "Name": "Front door", "Url": "rtsp://192.168.1.10:554/stream1", "Login": "admin", "Password": "" }
  ]
}
```

`MotionThreshold` es un nivel de 0 a 100. Empiece con 5 y súbalo si las hojas, la lluvia o el ruido de la cámara inician grabaciones.

## Antes de desplegarlo

- **CPU.** La detección de movimiento decodifica el vídeo de cada cámara. Con muchas cámaras, apunte el NVR al subflujo de cada cámara (menor resolución).
- **Memoria.** El búfer de pre-evento guarda `PreEventSeconds` de vídeo y audio codificados por cámara, unos pocos megabytes con tasas de bits habituales. `PreEventRecordingSettings.MaxBufferBytes` lo limita.
- **Certificado.** Para desarrollo, `dotnet dev-certs https --trust` da a `localhost` un certificado de confianza. En un servidor, configure Kestrel con su propio certificado.
- **Espectadores remotos.** Los medios WebRTC van directamente entre el servidor y el navegador. A través de NAT, configure `WHEPServerSinkSettings.StunServer` o `TurnServer`.
- **Cámaras H.265.** La mayoría de los navegadores no reproducen H.265 por WebRTC ni desde MP4. Use el flujo H.264 de la cámara.

## Véase también

- [Grabación de pre-evento](pre-event-recording.md) — el búfer, los eventos y los ajustes del grabador en detalle
- [Cámaras IP RTSP en un navegador web con WHEP](rtsp-cameras-in-browser-whep.md) — solo la vista en vivo, con varias cámaras
- [Bloques sink → servidor WHEP](../Sinks/index.md#servidor-whep)
