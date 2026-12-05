---
title: Connecter une caméra Aqara en C# .NET — URL RTSP par modèle
description: "RTSP Aqara en C# / .NET : G5 Pro, G350, G400, G410 et G100 via RTSP LAN Preview ; G3, G2H Pro, E1 et G4 sont HomeKit uniquement."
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
  - H.264
  - C#
primary_api_classes:
  - RTSPSourceSettings

---

# Comment connecter une caméra Aqara en C# .NET

[Video Capture SDK .NET](https://www.visioforge.com/video-capture-sdk-net){ .md-button .md-button--primary target="_blank" } [Media Blocks SDK .NET](https://www.visioforge.com/media-blocks-sdk-net){ .md-button .md-button--primary target="_blank" }

!!! example "Enregistrez votre caméra Aqara en MP4 en C# : code prêt à l'emploi"
    Collez-le dans une application console .NET 8+, renseignez l'URL, le nom d'utilisateur et le mot de passe depuis Aqara Home → RTSP LAN Preview, puis lancez-le. Seuls les modèles avec RTSP LAN Preview peuvent utiliser cette voie : G5 Pro, G350, G400, G410 et G100. G2H, G3, E1 et G4 n'ont pas de RTSP.

    ```csharp
    // NuGet: VisioForge.DotNet.MediaBlocks + VisioForge.CrossPlatform.Core.Windows.x64 + VisioForge.CrossPlatform.Libav.Windows.x64
    using VisioForge.Core.MediaBlocks;
    using VisioForge.Core.MediaBlocks.Sinks;
    using VisioForge.Core.MediaBlocks.Sources;
    using VisioForge.Core.Types.X.Sources;

    await using var pipeline = new MediaBlocksPipeline();
    pipeline.OnError += (s, e) => Console.WriteLine(e.Message);
    var settings = await RTSPSourceSettings.CreateAsync(
        new Uri("rtsp://192.168.1.90:8554/ch1"), "YOUR_USERNAME", "YOUR_PASSWORD", audioEnabled: true);
    var camera = new RTSPSourceBlock(settings);
    var mp4 = new MP4OutputBlock("aqara.mp4");
    pipeline.Connect(camera.VideoOutput, mp4.CreateNewInput(MediaBlockPadMediaType.Video));
    if (camera.AudioOutput != null)
        pipeline.Connect(camera.AudioOutput, mp4.CreateNewInput(MediaBlockPadMediaType.Audio));
    if (!await pipeline.StartAsync())
        return;
    Console.ReadLine();   // enregistre jusqu'à Entrée
    await pipeline.StopAsync();
    ```

    Copiez l'URL exacte depuis l'application : le chemin du flux (`/ch1` sur G100 et G410) varie selon le modèle et le firmware.

    [Téléchargez l'essai gratuit](https://www.visioforge.com/media-blocks-sdk-net?from=camera-aqara#download){ .md-button .md-button--primary target="_blank" rel="noopener" onclick="if(window.gtag)gtag('event','try_it_click',{event_category:'engagement',event_label:'camera-aqara:trial'});" } [Media Blocks SDK .NET](https://www.visioforge.com/media-blocks-sdk-net?from=camera-aqara){ .md-button target="_blank" rel="noopener" onclick="if(window.gtag)gtag('event','try_it_click',{event_category:'engagement',event_label:'camera-aqara:product'});" } [Démo complète sur GitHub](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Blocks%20SDK/Console/RTSP%20Capture%20Original){ .md-button target="_blank" rel="noopener" onclick="if(window.gtag)gtag('event','try_it_click',{event_category:'engagement',event_label:'camera-aqara:demo'});" }

## Présentation de la marque

**Aqara** est une marque chinoise de maison connectée (de Lumi United Technology) qui produit des appareils de maison connectée et des caméras basés sur Zigbee/Thread. Les caméras Aqara sont uniques sur le marché parce que plusieurs modèles font office de hubs de maison connectée (passerelle Zigbee) tout en fonctionnant comme caméras de sécurité. Aqara s'intègre principalement à Apple HomeKit ; la nouvelle gamme de caméras propose aussi du streaming RTSP local.

**Faits clés :**

- **Gammes de produits :** Camera Hub G5 Pro, Camera Hub G350, Doorbell Camera G400 (Wired), Doorbell Camera Hub G410 et Camera G100 (RTSP) ; Camera Hub G2H/G2H Pro, Camera Hub G3, Camera E1 et Video Doorbell G4 (HomeKit uniquement)
- **Prise en charge des protocoles :** RTSP (RTSP LAN Preview), Apple HomeKit Secure Video, Zigbee/Thread (modèles hub)
- **Port RTSP :** 8554 (l'application affiche l'URL exacte)
- **Identifiants par défaut :** Aucun — Aqara Home affiche le nom d'utilisateur et le mot de passe avec l'URL du flux dans RTSP LAN Preview
- **Prise en charge ONVIF :** Camera Hub G5 Pro et Doorbell Camera G400 (Wired) ; les autres modèles ne la documentent pas
- **Codecs vidéo :** H.264
- **Caractéristique unique :** Les caméras servent de hubs de maison connectée Zigbee

!!! info "RTSP s'appelle RTSP LAN Preview dans Aqara Home"
    RTSP n'est disponible que sur les caméras récentes et doit être activé dans l'application **Aqara Home**, sous **RTSP LAN Preview**. L'application affiche l'URL complète du flux, le nom d'utilisateur et le mot de passe ; le flux ne fonctionne que dans le réseau local. L'accès RTSP fonctionne indépendamment de HomeKit Secure Video.

## Activation de RTSP sur les caméras Aqara

1. Ouvrez l'application **Aqara Home** sur votre téléphone
2. Sélectionnez votre caméra
3. Allez dans **Camera Settings** (icône d'engrenage)
4. Ouvrez **More Settings**
5. Ouvrez **RTSP LAN Preview** et activez-le
6. Notez l'URL du flux, le nom d'utilisateur et le mot de passe affichés
7. Utilisez ces valeurs dans votre application

## Modèles d'URL RTSP

### Format d'URL standard

Aqara ne publie pas de format d'URL RTSP fixe. Une fois RTSP LAN Preview activé, Aqara Home affiche l'URL complète de chaque flux avec le nom d'utilisateur et le mot de passe. La forme observée est :

```
rtsp://USERNAME:PASSWORD@IP:8554/chN
```

Sur le G100 et le G410, `/ch1` est le flux principal, `/ch2` est en 720p et `/ch3` en 360p ; le G400 utilise les mêmes chemins `/chN`. Le G5 Pro a été signalé avec `/1520p` et `/ch4` : copiez donc l'URL depuis l'application au lieu de la construire.

### Modèles de caméra

| Modèle | Type | RTSP | Résolution | Remarques |
|--------|------|------|------------|-----------|
| Camera Hub G5 Pro | Hub + caméra | Oui | 2688x1520 | RTSP LAN Preview, Wi-Fi, PoE, ONVIF |
| Camera Hub G350 | Hub + caméra | Oui | 3840x2160 (4K) | RTSP LAN Preview |
| Doorbell Camera G400 (Wired) | Sonnette | Oui | 1536x2048 (2K) | RTSP LAN Preview, ONVIF |
| Doorbell Camera Hub G410 | Hub + sonnette | Oui | 2K (4:3) | RTSP LAN Preview, uniquement avec alimentation filaire |
| Camera G100 | Caméra seule | Oui | 2304x1296 (2K) | RTSP LAN Preview, `/ch1`–`/ch3` |
| Camera Hub G2H / G2H Pro | Hub + caméra | Non | 1920x1080 | HomeKit uniquement |
| Camera Hub G3 | Hub + caméra | Non | 2304x1296 (2K) | HomeKit uniquement |
| Camera E1 | Caméra seule | Non | 2304x1296 (2K) | HomeKit uniquement |
| Video Doorbell G4 | Sonnette | Non | 1920x1080 | HomeKit uniquement |

### Chemins de flux

| Format d'URL | Description |
|--------------|-------------|
| `rtsp://USER:PASSWORD@IP:8554/ch1` | Flux principal (G100, G410) |
| `rtsp://USER:PASSWORD@IP:8554/ch2` | Flux 720p (G100, G410) |
| `rtsp://USER:PASSWORD@IP:8554/ch3` | Flux 360p (G100, G410) |
| URL depuis Aqara Home | G5 Pro, G350 et G400 : copiez le chemin affiché dans l'application |

## Connexion avec le SDK VisioForge

Utilisez l'URL RTSP de votre caméra Aqara avec l'une des trois approches du SDK présentées dans le [guide de démarrage rapide](index.md#quick-start-code) :

```csharp
// Aqara G100, flux principal (URL, nom d'utilisateur et mot de passe depuis Aqara Home → RTSP LAN Preview)
var uri = new Uri("rtsp://192.168.1.90:8554/ch1");
var username = "YOUR_USERNAME";
var password = "YOUR_PASSWORD";
```

!!! tip "Les identifiants viennent d'Aqara Home"
    Aqara n'utilise ni identifiants RTSP par défaut ni authentification par jeton. Le nom d'utilisateur et le mot de passe sont générés pour chaque caméra et affichés à côté de l'URL dans **RTSP LAN Preview**. Transmettez-les à `RTSPSourceSettings.CreateAsync()` comme d'habitude.

## Dépannage

### L'URL RTSP ne fonctionne pas

1. Vérifiez que **RTSP LAN Preview** est activé dans l'application Aqara Home
2. Copiez l'URL, le nom d'utilisateur et le mot de passe exactement comme affichés : le chemin varie selon le modèle
3. Assurez-vous que la caméra et votre application sont sur le même réseau local ; RTSP LAN Preview ne fonctionne pas via internet
4. Sur la sonnette G410, RTSP ne fonctionne que lorsque la sonnette est alimentée par câble
5. Vérifiez que votre modèle prend en charge RTSP (voir le tableau ci-dessus)

### Le modèle n'a pas de RTSP

Les Camera Hub G2H et G2H Pro, le Camera Hub G3, la Camera E1 et la Video Doorbell G4 diffusent uniquement via Apple HomeKit. Ils n'exposent aucune URL RTSP et aucune option ne permet de l'activer.

### L'URL ou les identifiants changent

L'URL du flux et les identifiants sont générés pour chaque caméra. L'application indique que seule une réinitialisation d'usine en génère de nouveaux ; désactiver puis réactiver RTSP LAN Preview conserve les valeurs actuelles. Si le flux s'arrête, rouvrez RTSP LAN Preview et copiez les valeurs affichées.

### Découverte ONVIF

Le Camera Hub G5 Pro et la Doorbell Camera G400 (Wired) prennent en charge ONVIF et fonctionnent avec les NVR et applications compatibles ONVIF. Les autres modèles (G350, G410, G100) ne la documentent pas ; utilisez l'URL de RTSP LAN Preview avec eux.

### Vidéo H.264

Les caméras Aqara diffusent du H.264 sur RTSP, que le SDK décode sur toutes les plateformes prises en charge sans pack de codecs supplémentaire.

## FAQ

**Quelle est l'URL RTSP par défaut des caméras Aqara ?**

Il n'y a pas d'URL fixe par défaut. Sur les modèles avec RTSP LAN Preview, Aqara Home affiche l'URL complète (généralement `rtsp://USER:PASSWORD@IP:8554/ch1`) avec le nom d'utilisateur et le mot de passe.

**L'Aqara G3 prend-elle en charge RTSP ?**

Non. Le Camera Hub G3, comme le G2H, le G2H Pro et l'E1, diffuse uniquement via HomeKit. RTSP apparaît sur la nouvelle gamme : G5 Pro, G350, G400, G410 et G100.

**La sonnette Aqara G4 prend-elle en charge RTSP ?**

Non. La Video Doorbell G4 n'a pas de RTSP ; la Doorbell G410 ajoute RTSP LAN Preview, et uniquement avec une alimentation filaire.

**Puis-je utiliser une caméra Aqara avec HomeKit et RTSP simultanément ?**

Oui, sur les modèles avec RTSP LAN Preview. HomeKit Secure Video et RTSP peuvent fonctionner en même temps. Toutefois, exécuter les deux flux peut légèrement réduire les performances de la caméra.

**Les caméras Aqara fonctionnent-elles comme hubs Zigbee pendant le streaming RTSP ?**

Oui sur les hubs-caméras : le G5 Pro, le G350 et le G410 sont à la fois hubs Zigbee/Thread et caméras RTSP. Le G100 et le G400 n'incluent pas de hub Zigbee.

**Les caméras Aqara prennent-elles en charge ONVIF ?**

Le Camera Hub G5 Pro et la Doorbell Camera G400 (Wired) prennent en charge ONVIF et fonctionnent avec les NVR et applications compatibles ONVIF. Les autres modèles RTSP ne documentent pas ONVIF ; pour eux, utilisez l'URL de RTSP LAN Preview.

## Ressources associées

- [Toutes les marques de caméras — Annuaire des URL RTSP](index.md)
- [Guide de connexion EZVIZ](ezviz.md) — Une autre marque de caméras de maison connectée
- [Guide de connexion TP-Link](tp-link.md) — Caméras grand public avec RTSP
- [Tutoriel de prévisualisation de caméra IP](../videocapture/video-tutorials/ip-camera-preview.md)
- [Installation du SDK et exemples](index.md#get-started)
