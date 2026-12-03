---
title: "Eufy : RTSP et ONVIF par modèle, URL de flux et activation"
description: "Les caméras Eufy gèrent-elles le RTSP ou l'ONVIF ? Tableau des modèles eufyCam, SoloCam et Indoor Cam, activation, URL live0/live1 sur le port 554, code C#."
tags:
  - Video Capture SDK
  - Media Blocks SDK
  - .NET
  - Windows
  - macOS
  - Linux
  - Android
  - iOS
  - Capture
  - Streaming
  - IP Camera
  - RTSP
  - ONVIF
  - C#

---

# Comment se connecter à une caméra Eufy Security en C# .NET

[Video Capture SDK .NET](https://www.visioforge.com/video-capture-sdk-net){ .md-button .md-button--primary target="_blank" } [Media Blocks SDK .NET](https://www.visioforge.com/media-blocks-sdk-net){ .md-button .md-button--primary target="_blank" }

!!! example "Enregistrez votre caméra Eufy en MP4 en C# : code prêt à l'emploi"
    Collez-le dans une application console .NET 8+, indiquez l'IP, le nom d'utilisateur et le mot de passe de votre caméra, puis lancez-le. L'aperçu en direct, les caméras H.265, la détection de mouvement et les mosaïques multicaméras utilisent le même pipeline.

    ```csharp
    // NuGet: VisioForge.DotNet.MediaBlocks + VisioForge.CrossPlatform.Core.Windows.x64 + VisioForge.CrossPlatform.Libav.Windows.x64
    using VisioForge.Core.MediaBlocks;
    using VisioForge.Core.MediaBlocks.Sinks;
    using VisioForge.Core.MediaBlocks.Sources;
    using VisioForge.Core.Types.X.Sources;

    await using var pipeline = new MediaBlocksPipeline();
    pipeline.OnError += (s, e) => Console.WriteLine(e.Message);
    var settings = await RTSPSourceSettings.CreateAsync(
        new Uri("rtsp://192.168.1.90:554/live0"), "rtsp_user", "rtsp_pass", audioEnabled: true);
    var camera = new RTSPSourceBlock(settings);
    var mp4 = new MP4OutputBlock("eufy.mp4");
    pipeline.Connect(camera.VideoOutput, mp4.CreateNewInput(MediaBlockPadMediaType.Video));
    if (camera.AudioOutput != null)
        pipeline.Connect(camera.AudioOutput, mp4.CreateNewInput(MediaBlockPadMediaType.Audio));
    if (!await pipeline.StartAsync())
        return;
    Console.ReadLine();   // enregistre jusqu'à l'appui sur Entrée
    await pipeline.StopAsync();
    ```

    Activez d'abord RTSP dans l'application Eufy Security et utilisez le nom d'utilisateur et le mot de passe que vous y avez définis. Les modèles eufyCam diffusent depuis l'IP de la HomeBase, sur le chemin propre à chaque caméra affiché par l'application au lieu de `/live0` ; les sonnettes Eufy n'ont pas de RTSP.

    [Téléchargez l'essai gratuit](https://www.visioforge.com/media-blocks-sdk-net?from=camera-eufy#download){ .md-button .md-button--primary target="_blank" rel="noopener" onclick="if(window.gtag)gtag('event','try_it_click',{event_category:'engagement',event_label:'camera-eufy:trial'});" } [Media Blocks SDK .NET](https://www.visioforge.com/media-blocks-sdk-net?from=camera-eufy){ .md-button target="_blank" rel="noopener" onclick="if(window.gtag)gtag('event','try_it_click',{event_category:'engagement',event_label:'camera-eufy:product'});" } [Démo complète sur GitHub](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Blocks%20SDK/Console/RTSP%20Capture%20Original){ .md-button target="_blank" rel="noopener" onclick="if(window.gtag)gtag('event','try_it_click',{event_category:'engagement',event_label:'camera-eufy:demo'});" }

## Présentation de la marque

**Eufy Security** est une marque de sécurité de maison connectée détenue par **Anker Innovations**, dont le siège est à Changsha, en Chine. Eufy est réputée pour son stockage local (sans abonnement cloud obligatoire), sa détection basée sur l'IA et une large gamme de caméras intérieures, extérieures, à batterie et sonnettes. La prise en charge RTSP varie considérablement selon le modèle et la version du firmware, et les pages d'assistance Eufy excluent ONVIF pour ses SoloCam, ses caméras projecteur et toutes les sonnettes Video Doorbell.

**Faits clés :**

- **Gammes de produits :** eufyCam (batterie), SoloCam (autonome), Indoor Cam, Floodlight Cam, Video Doorbell, HomeBase
- **Prise en charge des protocoles :** RTSP (modèles sélectionnés, doit être activé), application Eufy Security
- **Port RTSP par défaut :** 554
- **Identifiants par défaut :** Pas de valeurs par défaut standard — définis lors de l'activation RTSP
- **Prise en charge ONVIF :** Non pour les SoloCam, caméras projecteur et toutes les sonnettes Video Doorbell (pages d'assistance Eufy) ; non documentée pour eufyCam et Indoor Cam
- **Sonnettes :** pas de RTSP (FAQ Eufy des sonnettes)
- **Codecs vidéo :** H.264, H.265 (modèles sélectionnés)
- **Stockage local :** Oui — HomeBase ou microSD de la caméra (pas de cloud requis pour l'enregistrement)

!!! info "La prise en charge RTSP varie selon le modèle"
    Eufy a progressivement ajouté la prise en charge RTSP dans sa gamme de produits via des mises à jour de firmware. Tous les modèles ne la proposent pas, et nous n'avons trouvé aucune page Eufy confirmant ONVIF pour un modèle. Vérifiez les paramètres de l'application Eufy Security pour votre caméra spécifique pour voir si RTSP est disponible. Pour les sonnettes, la réponse vaut pour toute la gamme et non par modèle : la FAQ Eufy des sonnettes exclut RTSP et ONVIF pour toutes, et nous n'avons trouvé aucune page propre aux nouveaux E340, C31 ou C30.

## Prise en charge RTSP et ONVIF par modèle { #prise-en-charge-rtsp-par-modele }

| Modèle | RTSP | ONVIF | Notes |
|-------|------|-------|-------|
| eufyCam 2 / 2 Pro | Oui (via HomeBase) | Non documenté | Nécessite HomeBase 2 |
| eufyCam 2C / 2C Pro | Oui (via HomeBase) | Non documenté | Nécessite HomeBase 2 |
| eufyCam 3 / 3C | Oui (via HomeBase 3) | Non documenté | Nécessite HomeBase 3 |
| eufyCam S330 | Oui (via HomeBase 3) | Non documenté | Modèle 4K |
| SoloCam S340 | Oui | Non | Double objectif, RTSP autonome |
| SoloCam C210 | Oui | Non | Autonome avec RTSP |
| Indoor Cam 2K | Oui | Non documenté | Wi-Fi, dépend du firmware |
| Indoor Cam Pan & Tilt | Oui | Non documenté | Wi-Fi, dépend du firmware |
| Floodlight Cam 2 Pro | Oui | Non | Filaire |
| Video Doorbell 2K (Wired / Battery-Powered) | Non | Non | Eufy ne documente pas de prise en charge RTSP ou ONVIF pour ses sonnettes |
| Video Doorbell Dual (Wired / Battery-Powered) | Non | Non | Eufy ne documente pas de prise en charge RTSP ou ONVIF pour ses sonnettes |

## Activation de RTSP

### Pour les caméras connectées à HomeBase (série eufyCam)

1. Ouvrez l'application **Eufy Security**
2. Allez dans **HomeBase Settings > Storage > NAS** ou **RTSP**
3. Activez le streaming RTSP
4. Définissez un nom d'utilisateur et un mot de passe RTSP
5. Notez l'URL RTSP affichée pour chaque caméra

### Pour les caméras autonomes (SoloCam, Indoor Cam, Floodlight)

1. Ouvrez l'application **Eufy Security**
2. Sélectionnez votre caméra → **Settings** (icône d'engrenage)
3. Recherchez **RTSP** ou **Advanced > RTSP Stream**
4. Activez RTSP et définissez les identifiants
5. Notez l'URL RTSP fournie

## Modèles d'URL RTSP

### Format d'URL standard

```
rtsp://[USERNAME]:[PASSWORD]@[IP]:554/live0
```

| Flux | Modèle d'URL | Description |
|--------|-------------|-------------|
| Flux principal | `rtsp://IP:554/live0` | Résolution complète |
| Sous-flux | `rtsp://IP:554/live1` | Résolution inférieure |

### URL RTSP HomeBase

Lorsqu'elle est connectée via une HomeBase, l'URL RTSP pointe vers l'IP de la HomeBase :

```
rtsp://[USERNAME]:[PASSWORD]@[HOMEBASE_IP]:554/live0
```

Pour plusieurs caméras sur une seule HomeBase, chaque caméra obtient un chemin de flux unique affiché dans l'application.

### Formats d'URL alternatifs

| Modèle d'URL | Notes |
|-------------|-------|
| `rtsp://IP:554/live0` | Flux principal (courant) |
| `rtsp://IP:554/live1` | Sous-flux |
| `rtsp://IP:554/stream1` | Format alternatif (certains modèles) |
| `rtsp://IP:554/h264_stream` | H.264 explicite (certains firmwares) |

## Connexion avec le SDK VisioForge

Utilisez l'URL RTSP de votre caméra Eufy avec l'une des trois approches du SDK présentées dans le [guide de démarrage rapide](index.md#quick-start-code) :

```csharp
// Eufy SoloCam S340, flux principal
var uri = new Uri("rtsp://192.168.1.90:554/live0");
var username = "rtsp_user"; // défini dans l'application Eufy Security
var password = "rtsp_pass";
```

Pour accéder au sous-flux, utilisez `/live1` au lieu de `/live0`.

## Dépannage

### L'option RTSP n'est pas visible dans l'application

La prise en charge RTSP nécessite des versions spécifiques de firmware. Mettez à jour le firmware de votre caméra et de votre HomeBase via l'application Eufy Security. Si RTSP n'apparaît toujours pas, votre modèle peut ne pas encore le prendre en charge.

### HomeBase vs RTSP autonome

- **Caméras HomeBase** (série eufyCam) : Les flux RTSP proviennent de l'**IP de la HomeBase**, pas de l'IP de la caméra. La HomeBase agit comme un proxy.
- **Caméras autonomes** (SoloCam, Indoor Cam) : Les flux RTSP proviennent directement de l'**IP de la caméra**.

### Coupures de flux sur les caméras à batterie

Les modèles eufyCam alimentés par batterie peuvent arrêter le streaming RTSP lorsqu'ils sont en mode veille. La caméra doit être en enregistrement actif ou en mode « always streaming » pour un accès RTSP continu. Cela a un impact significatif sur l'autonomie de la batterie.

### Découverte ONVIF

Eufy indique qu'aucune de ses SoloCam, caméras projecteur ou sonnettes Video Doorbell ne prend en charge ONVIF, et ONVIF n'est documenté pour aucune autre caméra : ne comptez pas sur la découverte ONVIF pour les trouver. Activez RTSP dans l'application Eufy Security et utilisez directement l'URL RTSP.

### Incohérences de firmware

Eufy a déployé la prise en charge RTSP progressivement. Différentes caméras de votre installation peuvent avoir des capacités différentes selon leur version de firmware. Mettez toujours à jour tous les appareils avec le firmware le plus récent.

## FAQ

**Les caméras Eufy prennent-elles en charge RTSP ?**

De nombreuses caméras Eufy prennent désormais en charge RTSP, mais cela doit être activé dans l'application Eufy Security et varie selon le modèle. La FAQ des sonnettes Eufy est catégorique : aucune sonnette Eufy ne prend en charge RTSP. Les caméras connectées à HomeBase diffusent RTSP via la HomeBase, tandis que les caméras autonomes diffusent directement. Vérifiez les capacités de votre modèle spécifique dans les paramètres de l'application.

**Les caméras Eufy prennent-elles en charge ONVIF ?**

Non, d'après la documentation Eufy. Ses pages d'assistance excluent ONVIF pour les SoloCam, les caméras projecteur et toutes les sonnettes, et nous n'avons trouvé aucune page Eufy confirmant ONVIF pour les modèles eufyCam ou Indoor Cam. Utilisez plutôt RTSP : activez-le dans l'application Eufy Security et connectez-vous avec l'URL affichée dans l'application.

**Les caméras Eufy nécessitent-elles un abonnement cloud pour RTSP ?**

Non. Le streaming RTSP fonctionne localement sans aucun abonnement cloud. Les caméras Eufy stockent les enregistrements sur la HomeBase ou la carte microSD de la caméra. L'abonnement cloud (Eufy Security Plan) est optionnel et fournit un stockage cloud supplémentaire et d'autres fonctionnalités.

**Puis-je utiliser les caméras Eufy sans l'application Eufy ?**

La configuration initiale nécessite l'application Eufy Security. Après la configuration et l'activation de RTSP, vous pouvez accéder au flux RTSP sans l'application. Cependant, les mises à jour de firmware et les modifications de configuration nécessitent toujours l'application.

**Quelle est la différence entre le RTSP HomeBase et le RTSP autonome ?**

Le RTSP HomeBase diffuse toutes les caméras connectées via l'adresse IP de la HomeBase. La HomeBase agit comme une passerelle. Les caméras autonomes (SoloCam, Indoor Cam, Floodlight) diffusent directement depuis leur propre IP. Le RTSP HomeBase peut avoir une latence légèrement plus élevée.

## Ressources connexes

- [Toutes les marques de caméras — Annuaire des URL RTSP](index.md)
- [Guide de connexion Arlo](arlo.md) — Alternative grand public (pas de RTSP)
- [Guide de connexion Reolink](reolink.md) — Grand public avec RTSP natif
- [Guide de connexion EZVIZ](ezviz.md) — Caméras de maison connectée avec RTSP
- [Tutoriel d'aperçu de caméra IP](../videocapture/video-tutorials/ip-camera-preview.md)
- [Installation du SDK et exemples](index.md#get-started)
