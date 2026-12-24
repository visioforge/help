---
title: "Cours vidéo H.264 payants en C# .NET : chiffrement et DRM"
description: "Cours H.264 payants : chiffré par mot de passe, lecture dans votre app C#, filigrane par acheteur, contre téléchargement et enregistrement d'écran ; DRM web."
tags:
  - Media Blocks SDK
  - .NET
  - MediaBlocksPipeline
  - Windows
  - macOS
  - Linux
  - Android
  - iOS
  - Encryption
  - DRM
  - Watermark
  - Overlay
  - H.264
  - MP4
  - C#
  - NuGet
primary_api_classes:
  - VideoEncryptor
  - VideoDecryptorStream
  - StreamSourceBlock
  - DecodeBinBlock
  - OverlayManagerBlock
  - OverlayManagerText
  - VideoRendererBlock
  - SimpleVideoMarkBlock
  - SimpleVideoMarkDetectBlock
---

# Comment protéger les cours vidéo H.264 payants du téléchargement et de l'enregistrement d'écran en C# .NET

[Media Blocks SDK .NET](https://www.visioforge.com/media-blocks-sdk-net){ .md-button .md-button--primary target="_blank" }

Pour dissuader le téléchargement et l'enregistrement d'écran de cours vidéo H.264 payants, choisissez la protection selon l'endroit où le lecteur s'exécute. Dans un **navigateur web**, l'approche qui fonctionne est le DRM commercial (Widevine, PlayReady ou FairPlay d'un service DRM) ; dans un **lecteur de bureau que vous développez vous-même** en .NET, VisioForge Media Blocks SDK chiffre chaque leçon H.264, ne la lit que dans votre application avec un déchiffrement à la volée et dessine un filigrane propre à chaque acheteur dans chaque image vidéo.

Un navigateur doit recevoir une clé pour lire quoi que ce soit : la vidéo HTML5 simple ou HLS livre donc les médias au spectateur, et VisioForge n'est pas un SDK de DRM pour navigateur. La même installation convient à une école ou à une activité de cours qui cherche un chiffrement vidéo pour enseignants et créateurs de cours.

## Approches SDK et DRM pour un lecteur vidéo sécurisé qui fonctionnent

| Tâche | SDK .NET VisioForge | Comment |
| --- | --- | --- |
| Chiffrer des leçons H.264 avec un mot de passe | Oui, multiplateforme | `VideoEncryptor` et `VideoDecryptorStream` : AES-128-CBC, clé dérivée d'un mot de passe et d'un sel de 16 octets avec PBKDF2 |
| Lire une vidéo chiffrée uniquement dans votre propre application, sans fichier en clair sur le disque | Oui, multiplateforme | `VideoDecryptorStream` → `StreamSourceBlock` → `DecodeBinBlock` → `VideoRendererBlock` |
| Filigrane par acheteur à la lecture | Oui, multiplateforme | `OverlayManagerBlock` avec `OverlayManagerText` (ou `OverlayManagerImage`) |
| Identifiant de lot visible et lisible par machine dans les images encodées | Oui, multiplateforme | `SimpleVideoMarkBlock` et `SimpleVideoMarkDetectBlock` ; 5 bits (0–31), un encodage par valeur |
| AES-256 | Oui | `EncryptorBlock` et `DecryptorBlock` de Media Blocks (flux seul, sans possibilité de se positionner) avec `AESCipher.AES_256` et une clé et un IV hexadécimaux ; sous Windows aussi les moteurs natifs DirectShow (`FastEncrypt_Start` avec `v9: true`, `Encrypted_File_DS`), voir [Chiffrement AES-256](#chiffrement-aes-256) |
| DRM pour navigateur (Widevine, PlayReady, FairPlay) | Non | Utilisez un service DRM pour le lecteur web |
| Bloquer l'enregistrement d'écran ou une caméra | Non | Absent du SDK |
| Filigrane forensique invisible | Non | Les filigranes que fournit VisioForge sont visibles |

## Fonctionnement du lecteur de bureau

Une leçon est chiffrée une fois, au moment de sa publication. Le lecteur ouvre le fichier chiffré, le déchiffre dans un flux .NET permettant de se positionner, alimente GStreamer avec ce flux pour le décodage, dessine le filigrane de l'acheteur courant sur la vidéo décodée et la restitue. GStreamer lit chaque octet du flux déchiffrant en mémoire, donc aucune copie non chiffrée de la leçon n'est écrite sur le disque.

```mermaid
graph LR
    lesson["lesson-01.mp4"] -->|"VideoEncryptor + salt"| enc["lesson-01.vfenc + .salt"]
    enc -->|"FileStream"| dec["VideoDecryptorStream"]
    dec -->|"Stream"| src["StreamSourceBlock"]
    src --> decode["DecodeBinBlock"]
    decode -->|"video"| overlay["OverlayManagerBlock<br/>filigrane de l'acheteur"]
    overlay --> renderer["VideoRendererBlock"]
    decode -->|"audio"| audio["AudioRendererBlock"]
```

## Prérequis

- .NET 10. Les exemples sont des applications console ; les mêmes blocs fonctionnent dans WPF et WinForms sous Windows, et dans MAUI et Avalonia sous Windows, macOS et Linux. L'outil de chiffrement et le lecteur doivent tous deux cibler .NET 6 ou ultérieur, ou tous deux .NET Framework 4.7.2 — voir [Étape 1](#etape-1-chiffrer-chaque-lecon-avec-un-mot-de-passe).
- Paquet NuGet [`VisioForge.DotNet.MediaBlocks`](https://www.nuget.org/packages/VisioForge.DotNet.MediaBlocks) :

```xml
<PackageReference Include="VisioForge.DotNet.MediaBlocks" Version="[2026.12.24]" />
```

Sous Windows aussi les paquets de runtime natifs :

```xml
<PackageReference Include="VisioForge.CrossPlatform.Core.Windows.x64" Version="[2026.12.22]" />
<PackageReference Include="VisioForge.CrossPlatform.Libav.Windows.x64" Version="[2026.12.22]" />
```

Pour les autres plateformes, consultez le [guide de déploiement](../../deployment-x/index.md). [Téléchargez l'essai gratuit](https://www.visioforge.com/media-blocks-sdk-net?from=protect-paid-video-courses-guide#download) pour exécuter les démos sans licence.

## Étape 1 : chiffrer chaque leçon avec un mot de passe

`VideoEncryptor.EncryptAsync` prend le fichier en clair, le chemin de sortie, un mot de passe et un sel de 16 octets. La clé et l'IV sont dérivés du mot de passe et du sel avec PBKDF2 (10000 itérations), à partir de SHA-256 sous .NET 6 et ultérieur et de SHA-1 sous .NET Framework 4.7.2. Les données sont chiffrées en AES-128-CBC, et un en-tête de 16 octets enregistre la longueur d'origine, de sorte que le déchiffrement restitue le fichier octet pour octet. N'importe quel fichier peut être chiffré, pas seulement un MP4.

Le changement de hachage rend les deux runtimes incompatibles : une leçon chiffrée par un outil .NET 10 ne se déchiffre pas dans un lecteur WPF ou WinForms .NET Framework 4.7.2, et inversement. Chiffrez et lisez du même côté de .NET 6.

Utilisez un sel aléatoire différent pour chaque leçon et conservez le sel à côté du fichier chiffré. Le sel n'est pas un secret ; le mot de passe l'est. Le fichier vidéo chiffré n'est plus un MP4 et aucun lecteur ordinaire ne l'ouvre.

<!-- vf-compile -->
```csharp
using System.IO;
using System.Security.Cryptography;
using VisioForge.Core.VideoEncryption;

// dotnet run -- "course password" lesson-01.mp4 lesson-01.vfenc
var salt = RandomNumberGenerator.GetBytes(16);
await VideoEncryptor.EncryptAsync(args[1], args[2], args[0], salt);
await File.WriteAllBytesAsync(args[2] + ".salt", salt);
```

## Étape 2 : lire la leçon uniquement dans votre application

Le lecteur ci-dessous effectue toute la chaîne de bureau :

- `File.OpenRead` ouvre le fichier chiffré `.vfenc`.
- `VideoDecryptorStream.DecryptToStream` renvoie un `Stream` permettant de se positionner, qui déchiffre à la volée avec le mot de passe et le sel du fichier `.salt`.
- `StreamSourceBlock` lit ce flux dans le pipeline et `DecodeBinBlock` démultiplexe et décode la vidéo H.264 et l'audio AAC.
- `OverlayManagerBlock` dessine le nom de l'acheteur sur la vidéo.
- `VideoRendererBlock` et `AudioRendererBlock` la restituent. Une application console sous Windows ou Linux passe `IntPtr.Zero` pour que le moteur de rendu ouvre sa propre fenêtre ; une application WPF, WinForms, MAUI ou Avalonia passe un `IVideoView` à la place : `new VideoRendererBlock(pipeline, videoView)`.

Sous macOS, le programme console ci-dessus ne lit pas : le moteur de rendu de fenêtre a besoin de la boucle d'exécution AppKit sur le thread principal, et une application console bloque ce thread pendant qu'elle attend une entrée. Utilisez une application avec interface qui passe son `IVideoView`, ou une application `net10.0-macos` qui traite la boucle d'exécution ; voir [Applications console sous macOS](../../deployment-x/macOS.md).

<!-- vf-compile -->
```csharp
using System;
using System.IO;
using System.Threading.Tasks;
using SkiaSharp;
using VisioForge.Core;
using VisioForge.Core.MediaBlocks;
using VisioForge.Core.MediaBlocks.AudioRendering;
using VisioForge.Core.MediaBlocks.Sources;
using VisioForge.Core.MediaBlocks.Special;
using VisioForge.Core.MediaBlocks.VideoProcessing;
using VisioForge.Core.MediaBlocks.VideoRendering;
using VisioForge.Core.Types.X.VideoEffects;
using VisioForge.Core.VideoEncryption;

// dotnet run -- lesson-01.vfenc "course password" buyer@example.com
var encryptedPath = args[0];
var password = args[1];
var buyer = args[2];

await VisioForgeX.InitSDKAsync();

try
{
    using var encryptedStream = File.OpenRead(encryptedPath);
    using var decryptor = new VideoDecryptorStream();
    var decryptedStream = decryptor.DecryptToStream(
        encryptedStream, password, File.ReadAllBytes(encryptedPath + ".salt"));

    await using var pipeline = new MediaBlocksPipeline();
    pipeline.OnError += (_, e) => Console.WriteLine(e.Message);

    var source = new StreamSourceBlock(decryptedStream);
    var decode = new DecodeBinBlock(renderVideo: true, renderAudio: true);

    var overlay = new OverlayManagerBlock();
    var watermark = new OverlayManagerText(buyer, 40, 40)
    {
        Color = SKColors.White,
        Opacity = 0.5
    };
    watermark.Font.Size = 28;
    overlay.Video_Overlay_Add(watermark);

    var videoRenderer = new VideoRendererBlock(pipeline, IntPtr.Zero);
    var audioRenderer = new AudioRendererBlock();

    pipeline.Connect(source.Output, decode.Input);
    pipeline.Connect(decode.VideoOutput, overlay.Input);
    pipeline.Connect(overlay.Output, videoRenderer.Input);
    pipeline.Connect(decode.AudioOutput, audioRenderer.Input);

    if (!await pipeline.StartAsync())
    {
        return;
    }

    Console.WriteLine("Playing. Press Enter to stop.");
    Console.ReadLine();
    await pipeline.StopAsync();
}
finally
{
    VisioForgeX.DestroySDK();
}
```

`StreamSourceBlock` exige un flux sur lequel on peut se positionner, et le flux renvoyé par `VideoDecryptorStream` le permet : le lecteur peut donc se positionner dans la leçon.

## Étape 3 : filigrane par acheteur

Le filigrane est une superposition ordinaire dessinée après le décodage, avant l'affichage. Construisez son texte à partir de l'acheteur connecté (adresse e-mail, numéro de commande ou les deux) pour qu'une capture ou un enregistrement d'écran porte l'identité de l'acheteur :

```csharp
var overlay = new OverlayManagerBlock();

var watermark = new OverlayManagerText($"Licensed to {buyerEmail} · order {orderId}", 40, 40)
{
    Color = SKColors.White,
    Opacity = 0.5
};
watermark.Font.Size = 28;
overlay.Video_Overlay_Add(watermark);

pipeline.Connect(decode.VideoOutput, overlay.Input);
pipeline.Connect(overlay.Output, videoRenderer.Input);
```

- Laissez le texte à l'écran pendant toute la leçon. `StartTime` et `EndTime` contrôlent le moment où une superposition est visible ; les valeurs par défaut l'affichent pendant toute la vidéo.
- `OverlayManagerImage` place un logo ou un badge PNG au lieu de texte ; les deux peuvent être ajoutés au même `OverlayManagerBlock`.
- `OverlayManagerText.TextProvider` renvoie une nouvelle chaîne pour chaque image et reçoit l'horodatage de l'image. Utilisez-le pour ajouter le temps écoulé ou une horloge au filigrane. Il s'exécute sur le thread de streaming GStreamer une fois par image : lisez donc un champ déjà défini plutôt que d'attendre le thread d'interface.

### Un identifiant de lot visible intégré au fichier encodé

La superposition ci-dessus est dessinée par votre lecteur pendant la lecture et ne figure pas dans le fichier chiffré : une copie déchiffrée hors de votre lecteur n'a donc pas de filigrane ; un enregistrement d'écran de la sortie du lecteur lui-même le porte. `SimpleVideoMarkBlock`, en revanche, dessine une rangée de barres de marquage noires et blanches dans les images avant l'encodage ; le motif encode une valeur numérique, et `SimpleVideoMarkDetectBlock` la relit dans un fichier vidéo et déclenche `VideoMarkDetected` avec `DetectedPattern` et `Timestamp`. La marque est visible par conception. Avec les cinq marqueurs de données par défaut, elle encode les cinq bits de poids faible, donc la valeur va de 0 à 31 : un encodage par valeur, ce qui en fait un identifiant de lot ou d'édition plutôt que par acheteur. Utilisez la superposition ci-dessus pour marquer chaque acheteur.

## Chiffrement AES-256

L'assistant de l'étape 1 utilise AES-128-CBC. Pour AES-256, Media Blocks dispose de `EncryptorBlock` et `DecryptorBlock` : définissez `EncryptorDecryptorSettings.Cipher = AESCipher.AES_256` avec une clé hexadécimale de 64 caractères et un IV hexadécimal de 32 caractères, et appelez d'abord `EncryptorBlock.IsAvailable()`.

Ces deux blocs ne fonctionnent qu'en flux. Ils encapsulent `aesenc` et `aesdec` de GStreamer, qui chiffrent et déchiffrent les octets du fichier dans l'ordre et ne peuvent pas se positionner : le lecteur doit donc commencer au début du fichier. Utilisez un MP4 faststart (index en tête) pour cette voie ; un MP4 sans faststart ou un positionnement dans la leçon échoue. La clé et l'IV restent dans votre application : le fichier chiffré ne porte aucun en-tête d'IV. Pour une leçon chiffrée dans laquelle on peut se positionner, protégée par un mot de passe et un sel, utilisez plutôt la voie `VideoEncryptor` et `VideoDecryptorStream` de l'étape 1.

Sous Windows, les moteurs natifs DirectShow chiffrent et lisent aussi les fichiers AES-256, uniquement sous Windows x86 et x64 (il n'y a pas de chiffreur ARM64). Les filtres de chiffrement et de déchiffrement sont fournis dans `VisioForge.DotNet.Core.Redist.Base.x64` pour x64 ou `VisioForge.DotNet.Core.Redist.Base.x86` pour x86. `FastEncrypt_Start` lit l'entrée MP4 via le FFMPEG Source du paquet correspondant `VisioForge.DotNet.Core.Redist.FFMPEG.x64` ou `VisioForge.DotNet.Core.Redist.FFMPEG.x86` ; la source doit contenir de la vidéo H.264 et/ou de l'audio AAC ou PCM.

- **Video Edit SDK .NET** — `VideoEditCore.FastEncrypt_Start(sourceFile, outputFile, EncryptionKeyType.String, key, v9: true, licenseKey: licenseKey)` écrit un fichier AES-256 sans réencodage ; `licenseKey` est la clé de licence facultative d'Encryption SDK. Voir la [démo File Encryptor](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Video%20Edit%20SDK/WPF/CSharp/File%20Encryptor).
- **Media Player SDK .NET** — `Source_Mode = MediaPlayerSourceMode.Encrypted_File_DS` avec les mêmes `Encryption_Key` et `Encryption_KeyType` le lit.

Les filtres, les interfaces et les exemples de code figurent sur la [page Video Encryption SDK](../../../directshow/video-encryption-sdk/index.md).

## Lecteurs web : utilisez un service DRM

H.264 est le codec adapté à la diffusion dans un navigateur, mais le lecteur du navigateur a besoin d'une autre couche de protection. Dans un élément `<video>` HTML5, la vidéo est décodée sur l'ordinateur du spectateur, et une liste HLS chiffrée en AES-128 transporte la clé jusqu'au navigateur : le flux peut être téléchargé et déchiffré.

Une véritable protection dans le navigateur suppose un système DRM commercial (Google Widevine, Microsoft PlayReady ou Apple FairPlay) avec un serveur de licences, servi via les Encrypted Media Extensions. Des services DRM comme VdoCipher, EZDRM, Axinom et PallyCon exploitent cette infrastructure pour vous et ajoutent généralement un filigrane dynamique par session et une dissuasion de l'enregistrement d'écran dans le navigateur. **VisioForge n'a pas de DRM pour navigateur ; utilisez un service DRM pour le lecteur web.** Le SDK couvre le côté application de bureau et mobile du même cours.

## Démos

- **[DynamicTextOverlay](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Blocks%20SDK/Console/DynamicTextOverlay)** — démo console de `OverlayManagerBlock` et `OverlayManagerText`, y compris le texte par image via `TextProvider`.
- **[Stream Player Demo](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Blocks%20SDK/WinForms/CSharp/Stream%20Player%20Demo)** — lecteur WinForms Media Blocks qui alimente un `Stream` .NET via `StreamSourceBlock` et `DecodeBinBlock` jusqu'à un `VideoView`.
- **[Encrypted Memory Playback Demo](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Player%20SDK/WinForms/CSharp/Encrypted%20Memory%20Playback%20Demo)** — la démo classique Media Player SDK qui chiffre et déchiffre avec `VideoEncryptor` et `VideoDecryptorStream` et lit le flux déchiffré depuis la mémoire.
- **[Overlay Manager Demo](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Blocks%20SDK/WPF/CSharp/Overlay%20Manager%20Demo)** — démo WPF du gestionnaire de superpositions avec calques texte, image et animés.
- **[File Encryptor demo](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Video%20Edit%20SDK/WPF/CSharp/File%20Encryptor)** — démo WPF de la voie native AES-256 de Windows reposant sur `FastEncrypt_Start`.

## Voir aussi

- [Video Encryption SDK](../../../directshow/video-encryption-sdk/index.md) — filtres DirectShow AES-256, interfaces et exemples C#/C++/Delphi.
- [Overlay Manager Block](../VideoProcessing/OverlayManagerBlock.md) — calques de superposition, positionnement, animation et synchronisation.
- [Matrice de prise en charge des plateformes](../../platform-matrix.md) — codecs et accélération matérielle par plateforme.
