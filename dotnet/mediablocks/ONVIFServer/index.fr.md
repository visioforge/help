---
title: Serveur de caméra ONVIF en C# .NET — Media Blocks SDK
description: Transformez une webcam, un fichier ou toute source en caméra ONVIF Profile S que les NVR et VMS découvrent et enregistrent, avec ONVIFServerBlock.
sidebar_label: Serveur ONVIF
tags:
  - Media Blocks SDK
  - .NET
  - Windows
  - macOS
  - Linux
  - Streaming
  - ONVIF
primary_api_classes:
  - ONVIFServerBlock
  - ONVIFServerSettings
  - RTSPServerSettings

---

# Bloc serveur ONVIF - VisioForge Media Blocks SDK .NET

[Media Blocks SDK .NET](https://www.visioforge.com/media-blocks-sdk-net){ .md-button .md-button--primary target="_blank" }

`ONVIFServerBlock` fait passer votre application pour une caméra IP. Branchez-y n'importe quelle source vidéo (une webcam, un fichier, une capture d'écran, un flux traité) : le logiciel NVR ou VMS la trouve sur le réseau, l'ajoute comme caméra ONVIF et l'enregistre.

Le bloc exécute un [serveur RTSP](../RTSPServer/index.md) pour la vidéo et l'audio et, à côté, les services ONVIF qu'un enregistreur utilise pour trouver et configurer une caméra :

- **WS-Discovery** sur le port UDP 3702, pour que la caméra apparaisse quand l'enregistreur parcourt le réseau.
- **Services Device, Media et Event** sur HTTP (port 8000 par défaut), tels que les définit ONVIF Profile S.
- **Deux profils média** : le flux principal en H.264 avec audio AAC, et un sous-flux en MJPEG avec audio G.711, que les enregistreurs utilisent pour les aperçus et les mosaïques multicaméras.

Il fonctionne sous Windows, macOS et Linux.

## Prérequis

- **Les identifiants sont obligatoires.** Les clients ONVIF se connectent toujours avec un compte ; le bloc refuse donc de démarrer sans `RTSP.Username` et `RTSP.Password`. Le même nom d'utilisateur et le même mot de passe protègent les services ONVIF (WS-UsernameToken ou HTTP Digest) et les flux RTSP (Digest).
- **L'encodeur vidéo doit être H.264** et l'encodeur audio, s'il y en a un, AAC. Profile S ne comprend ni H.265 ni Opus ; le bloc refuse donc les autres encodeurs avec un message qui nomme le problème.
- Le sous-flux MJPEG nécessite les éléments GStreamer `jpegenc`, `rtpjpegpay`, `mulawenc` et `rtppcmupay`. Ils sont fournis dans le redist du SDK ; définissez `MJPEGEnabled = false` pour vous passer du sous-flux.

## Utilisation de base

```csharp
using System;
using System.Threading.Tasks;
using VisioForge.Core;
using VisioForge.Core.MediaBlocks;
using VisioForge.Core.MediaBlocks.Sinks;
using VisioForge.Core.MediaBlocks.Sources;
using VisioForge.Core.MediaBlocks.VideoEncoders;
using VisioForge.Core.Types;
using VisioForge.Core.Types.X.Output;
using VisioForge.Core.Types.X.Sources;

class Program
{
    static async Task Main()
    {
        await VisioForgeX.InitSDKAsync();

        var pipeline = new MediaBlocksPipeline();

        // N'importe quelle source vidéo convient ; une mire garde l'exemple court.
        var source = new VirtualVideoSourceBlock(new VirtualVideoSourceSettings
        {
            Width = 1280,
            Height = 720,
            FrameRate = new VideoFrameRate(25, 1),
        });

        // Vidéo H.264 sur le port RTSP 8554 ; les services ONVIF écoutent sur le port 8000.
        var rtsp = new RTSPServerSettings(H264EncoderBlock.GetDefaultSettings(), null)
        {
            Port = 8554,
            Username = "admin",
            Password = "change-me",
        };

        var onvif = new ONVIFServerBlock(new ONVIFServerSettings(rtsp)
        {
            Name = "Lobby Camera",
            Location = "Building A",
        });

        pipeline.Connect(source.Output, onvif.VideoInput);

        await pipeline.StartAsync();
        Console.WriteLine($"ONVIF device service: {onvif.Settings.DeviceServiceURL}");
        Console.ReadKey();

        await pipeline.StopAsync();
        await pipeline.DisposeAsync();
        VisioForgeX.DestroySDK();
    }
}
```

Pour ajouter l'audio, donnez à `RTSPServerSettings` un encodeur AAC (`AACEncoderBlock.GetDefaultSettings()`) et connectez la source audio à `onvif.AudioInput`.

## Paramètres

`ONVIFServerSettings` enveloppe les `RTSPServerSettings` du flux et y ajoute la partie ONVIF :

| Propriété | Valeur par défaut | Rôle |
|---|---|---|
| `RTSP` | (constructeur) | Les paramètres du serveur RTSP : encodeurs, port RTSP, point de montage, nom d'utilisateur et mot de passe. |
| `Port` | `8000` | Port HTTP des services ONVIF. |
| `ListenAddress` | `"0.0.0.0"` | Adresse locale sur laquelle écoutent les services ONVIF ; `0.0.0.0` signifie toutes les interfaces. |
| `DeviceId` | dérivé du nom de l'ordinateur et du port | L'adresse `urn:uuid:` de l'appareil dans WS-Discovery. Elle ne change pas d'un redémarrage à l'autre, si bien que l'enregistreur continue de reconnaître la caméra. |
| `Manufacturer`, `Model`, `FirmwareVersion`, `SerialNumber`, `HardwareId` | `VisioForge`, `ONVIF Camera Server`, la version du SDK, dérivé de `DeviceId`, vide | Ce que renvoie `GetDeviceInformation`. |
| `Name`, `Location` | le nom de l'ordinateur, vide | Publiés comme portées `onvif://www.onvif.org/name/…` et `…/location/…`. Les enregistreurs affichent le nom dans leur liste d'appareils. |
| `DiscoveryEnabled` | `true` | Répondre aux sondes WS-Discovery et annoncer la caméra par Hello et Bye. Avec `false`, la caméra n'est joignable que par son adresse. |
| `MJPEGEnabled` | `true` | Servir le sous-flux MJPEG + G.711 comme second profil. |
| `MJPEGWidth` | `640` | Largeur du sous-flux ; la hauteur suit le rapport d'aspect de la source. |
| `MJPEGMaxFrameRate` | `10` | Limite d'images par seconde du sous-flux. |
| `MJPEGQuality` | `75` | Qualité JPEG du sous-flux, de 1 à 100. |
| `DeviceServiceURL` | lecture seule | `http://<RTSP.Address>:<Port>/onvif/device_service`. `RTSP.Address` vaut `127.0.0.1` par défaut ; définissez-la sur l'adresse réseau de l'ordinateur pour obtenir l'URL à saisir dans un enregistreur qui ne découvre pas la caméra. |

## Ce que voit un enregistreur

| Jeton de profil | Vidéo | Audio | URI du flux |
|---|---|---|---|
| `profile_main` | H.264 à la résolution et à la cadence de la source | AAC à la fréquence d'échantillonnage de la source | `rtsp://<hôte>:<port RTSP><Point>` |
| `profile_sub` | MJPEG, `MJPEGWidth` de large, jusqu'à `MJPEGMaxFrameRate` i/s | G.711 μ-law, 8 kHz mono | `rtsp://<hôte>:<port RTSP><Point>/sub` |

La résolution, la cadence, le profil H.264 et la longueur de GOP que rapporte le service Media sont lus dans le pipeline en cours d'exécution et dans les paramètres de l'encodeur. Tant que la source n'a pas livré ses premières images, les requêtes Media attendent jusqu'à cinq secondes puis échouent avec une erreur SOAP : l'enregistreur ne reçoit jamais un format inventé.

Les deux profils sont fixes : un client peut lire chaque configuration et la définir à sa valeur actuelle, mais toute modification (une autre résolution, un autre débit) est refusée avec `ter:ConfigModify`. Modifiez plutôt le flux dans votre code, par les paramètres de l'encodeur. Les clients peuvent créer et supprimer leurs propres profils à partir des configurations existantes.

## Opérations ONVIF prises en charge

- **Service Device** : capacités, services, informations sur l'appareil, date et heure, portées (ajout, suppression et définition des portées configurables), mode de découverte, nom d'hôte, DNS, interfaces réseau, protocoles, passerelle par défaut et utilisateurs, le tout en lecture seule. Les opérations qui modifieraient l'ordinateur hôte (redémarrage, réinitialisation d'usine, réseau, utilisateurs, horloge) renvoient `ActionNotSupported`.
- **Service Media** : profils, URI de flux, sources vidéo et audio, configurations de source et d'encodeur avec leurs options, configurations de métadonnées (aucune), point de synchronisation.
- **Service Event** : abonnements pull-point et de base, avec renouvellement et désabonnement. L'appareil ne publie aucun sujet d'événement ; `PullMessages` renvoie donc une liste vide à l'expiration de son délai.

PTZ, réglages d'image, analytique, enregistrement et multidiffusion ne sont pas proposés.

## Enregistreurs testés

- **Agent DVR 8.4** (Windows 11) : trouve la caméra par WS-Discovery, s'y connecte, affiche la vidéo en direct du flux secondaire et enregistre le flux principal.
- **Milestone XProtect** : non testé. Milestone a retiré XProtect Essential+, son édition gratuite : aucune édition ne peut donc être testée sans licence payante.

## Réseau et pare-feu

Ouvrez ces ports au trafic entrant sur l'ordinateur qui exécute le bloc :

| Port | Protocole | Usage |
|---|---|---|
| 3702 | UDP (multidiffusion 239.255.255.250) | WS-Discovery |
| `Port` (8000) | TCP | Services ONVIF |
| `RTSP.Port` (8554) | TCP, plus UDP pour RTP si l'enregistreur reçoit en UDP | RTSP, y compris tunnelisé en HTTP |

WS-Discovery passe par la multidiffusion et ne traverse pas les routeurs. Un enregistreur situé sur un autre sous-réseau peut tout de même ajouter la caméra par `DeviceServiceURL`. Les adresses que renvoie le bloc (URL des services, URI des flux) reprennent l'adresse locale à laquelle le client s'est connecté ; elles restent donc justes sur un ordinateur doté de plusieurs cartes réseau.

## Démo

L'exemple console **ONVIF Camera Server** des exemples de Media Blocks SDK sert une webcam (ou une mire) et, au choix, un micro comme caméra ONVIF.

## Voir aussi

- [Bloc serveur RTSP](../RTSPServer/index.md)
- [Capture de caméras IP ONVIF](../../videocapture/video-sources/ip-cameras/onvif.md)
- [Capture ONVIF avec post-traitement](../Guides/onvif-capture-with-postprocessing.md)
