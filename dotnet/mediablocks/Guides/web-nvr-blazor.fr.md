---
title: NVR web en Blazor - mouvement et pré-événement en C#
description: Créez un NVR dans le navigateur en C# avec Blazor Server - caméras IP en direct en WebRTC, détection de mouvement, clips MP4 pré-événement dans la page.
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

# NVR web en Blazor : caméras en direct, détection de mouvement et enregistrement pré-événement

[Media Blocks SDK .NET](https://www.visioforge.com/media-blocks-sdk-net){ .md-button .md-button--primary target="_blank" }

!!! info "Exemple de démonstration"
    Le code de ce guide provient de la démo [Web NVR Blazor Server](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Blocks%20SDK/Blazor/Web%20NVR%20Blazor%20Server) (Windows x64, .NET 10). Elle lit les caméras dans `appsettings.json`, les affiche en direct dans une grille, enregistre des clips sur mouvement et les lit dans la même page, le tout derrière une seule connexion.

## Ce que vous allez construire

![La démo Web NVR Blazor Server du Media Blocks SDK .NET : deux caméras IP en direct dans la grille, l'une d'elles en enregistrement, et la liste Events des clips de mouvement avec le clip sélectionné lu au-dessus](web-nvr-blazor.webp)

Un petit enregistreur vidéo réseau qui fonctionne dans le navigateur :

- une grille avec toutes les caméras en direct en WebRTC, avec moins d'une seconde de retard ;
- un indicateur de mouvement sur chaque vignette ;
- un clip MP4 avec le son de la caméra pour chaque événement de mouvement, qui commence plusieurs secondes **avant** le début du mouvement ;
- une liste d'événements où un clic lit le clip dans la page ;
- HTTPS et un seul identifiant et mot de passe tirés de `appsettings.json`.

Le H.264 de la caméra n'est jamais réencodé. La vue en direct, l'enregistreur et le détecteur de mouvement reçoivent le flux tel que la caméra l'a envoyé, et seul le détecteur de mouvement le décode.

## Le pipeline d'une caméra

Chaque caméra a son propre `MediaBlocksPipeline` : une caméra qui se déconnecte n'arrête donc pas les autres.

```mermaid
graph LR;
    cam["Caméra IP"] -- "RTSP" --> RTSPRAWSourceBlock;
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
    WHEPServerSinkBlock -- "WebRTC" --> browser["Navigateur"];
```

- `RTSPRAWSourceBlock` fournit le H.264 et l'audio de la caméra sans les décoder.
- `TeeBlock` copie la vidéo vers trois branches.
- `WHEPServerSinkBlock` envoie le H.264 à chaque navigateur qui ouvre la page. Il reçoit l'audio décodé et l'encode en Opus, le codec que les navigateurs acceptent en WebRTC.
- `PreEventRecordingBlock` garde en mémoire les dernières secondes de vidéo et d'audio. Au déclenchement, il les écrit dans un fichier MP4 et continue d'enregistrer en direct jusqu'à la fin du délai post-événement.
- `H264DecoderBlock` et `MotionDetectionBlock` mesurent le mouvement dans chaque image ; `NullRendererBlock` termine cette branche.

```csharp
// Vidéo encodée directement depuis la caméra, et son audio s'il y en a un (sinon CreateAsync désactive l'audio).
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

## Enregistrer le son de la caméra

La vue en direct et le clip ont besoin de l'audio sous des formes différentes : WebRTC transporte de l'Opus, et un MP4 lu par le navigateur contient de l'AAC. L'AAC d'une caméra entre dans le clip sans modification. Pour une caméra qui envoie du G.711, l'audio est décodé une fois puis encodé en AAC pour le clip.

```csharp
if (rtspSettings.AudioEnabled)
{
    // WHEP reçoit l'audio décodé (il encode l'Opus pour le navigateur), le clip MP4 reçoit de l'AAC.
    var audioDecoder = new DecodeBinBlock(renderVideo: false, renderAudio: true, renderSubtitle: false);
    var audioTee = new TeeBlock(2, MediaBlockPadMediaType.Audio);
    var cameraSendsAac = rtspSettings.GetInfo().RTPStreams.FirstOrDefault(s => s.Type == CapsType.Audio)?.EncodingName == "MPEG4-GENERIC";
    if (cameraSendsAac)
    {
        // L'AAC de la caméra entre dans le clip tel quel.
        pipeline.Connect(rtsp.AudioOutput, audioTee.Input);
        pipeline.Connect(audioTee.Outputs[0], recorder.AudioInput);
        pipeline.Connect(audioTee.Outputs[1], audioDecoder.Input);
        pipeline.Connect(audioDecoder.AudioOutput, whep.AudioInput);
    }
    else
    {
        // G.711 et autres codecs que le navigateur ne lit pas depuis un MP4 : décoder une fois, encoder en AAC pour le clip.
        var aacEncoder = new AACEncoderBlock();
        pipeline.Connect(rtsp.AudioOutput, audioDecoder.Input);
        pipeline.Connect(audioDecoder.AudioOutput, audioTee.Input);
        pipeline.Connect(audioTee.Outputs[0], whep.AudioInput);
        pipeline.Connect(audioTee.Outputs[1], aacEncoder.Input);
        pipeline.Connect(aacEncoder.Output, recorder.AudioInput);
    }
}
```

Avec `AudioEnabled` activé, l'enregistreur n'accepte un déclenchement qu'après réception du premier échantillon audio. Une caméra qui annonce de l'audio dans sa description RTSP sans jamais en envoyer n'enregistre rien, et sa vue en direct reste noire : le serveur WHEP ne démarre qu'une fois que chaque entrée a envoyé son format. Désactivez l'audio dans les réglages de la caméra.

## Le mouvement déclenche l'enregistrement

`OnMotionDetected` se déclenche à chaque image dont le niveau de mouvement atteint `MotionThreshold`. Le premier appel démarre un clip. Pendant l'enregistrement d'un clip, `TriggerRecording` ne fait que relancer la minuterie post-événement : le clip dure donc aussi longtemps que le mouvement.

```csharp
// Levé à chaque image au-dessus du seuil : le premier démarre un clip, les suivants le prolongent.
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

La partie pré-événement d'un clip commence sur une image clé. Avec une image clé toutes les 4 secondes et `PreEventSeconds` = 10, un clip contient entre 6 et 10 secondes avant le mouvement. Réglez l'intervalle des images I de la caméra sur 1 à 2 secondes pour une durée pré-événement stable.

## La partie web

La page Blazor lit l'état des caméras deux fois par seconde et lit chaque vignette avec un petit lecteur WHEP en JavaScript (`wwwroot/whep.js`). Trois parties de `Program.cs` placent la page et la vidéo derrière HTTPS et une connexion.

**Connexion par cookie.** Un identifiant et un mot de passe tirés de `appsettings.json`. Toutes les pages Razor sauf `/login` l'exigent, de même que le hub Blazor.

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

**Proxy WHEP.** Chaque `WHEPServerSinkBlock` écoute en HTTP non chiffré sur `127.0.0.1` et n'envoie pas d'en-têtes CORS. La page atteint le serveur de la caméra N via `/cam/N/whep/` sur sa propre origine HTTPS, ce qui évite le contenu mixte et place la vidéo en direct derrière la même connexion.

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
        // L'URL de session que le lecteur supprime en partant, sous le même préfixe /cam/N.
        context.Response.Headers.Location = $"/cam/{camera}{reply.Headers.Location.OriginalString}";
    }

    context.Response.StatusCode = (int)reply.StatusCode;
    context.Response.ContentType = reply.Content.Headers.ContentType?.ToString();
    await reply.Content.CopyToAsync(context.Response.Body);
}).RequireAuthorization();
```

**Lecture des clips.** Un clip terminé est un MP4 ordinaire avec H.264 et AAC, que tous les principaux navigateurs lisent dans un élément `<video>`. Les requêtes de plage permettent au navigateur de se déplacer dans le clip.

```csharp
app.MapGet("/recordings/{file}", (string file, NvrService nvr) =>
{
    var path = Path.Combine(nvr.RecordingsFolder, Path.GetFileName(file));
    return File.Exists(path) ? Results.File(path, "video/mp4", enableRangeProcessing: true) : Results.NotFound();
}).RequireAuthorization();
```

## Configuration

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

`MotionThreshold` est un niveau de 0 à 100. Commencez à 5 et augmentez-le si des feuilles, la pluie ou le bruit de la caméra déclenchent des enregistrements.

## Avant le déploiement

- **CPU.** La détection de mouvement décode la vidéo de chaque caméra. Avec de nombreuses caméras, pointez le NVR vers le sous-flux de chaque caméra (résolution plus basse).
- **Mémoire.** Le tampon pré-événement garde `PreEventSeconds` de vidéo et d'audio encodés par caméra, soit quelques mégaoctets aux débits courants. `PreEventRecordingSettings.MaxBufferBytes` le plafonne.
- **Certificat.** En développement, `dotnet dev-certs https --trust` donne à `localhost` un certificat de confiance. Sur un serveur, configurez Kestrel avec votre propre certificat.
- **Spectateurs distants.** Les médias WebRTC circulent directement entre le serveur et le navigateur. À travers un NAT, définissez `WHEPServerSinkSettings.StunServer` ou `TurnServer`.
- **Caméras H.265.** La plupart des navigateurs ne lisent pas le H.265 en WebRTC ni depuis un MP4. Utilisez le flux H.264 de la caméra.

## Voir aussi

- [Enregistrement pré-événement](pre-event-recording.md) — le tampon, les événements et les réglages de l'enregistreur en détail
- [Caméras IP RTSP dans un navigateur web avec WHEP](rtsp-cameras-in-browser-whep.md) — la vue en direct seule, avec plusieurs caméras
- [Blocs sink → Serveur WHEP](../Sinks/index.md#serveur-whep)
