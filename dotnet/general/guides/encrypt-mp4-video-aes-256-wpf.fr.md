---
title: "Lecture vidéo chiffrée en C# : chiffrement AES-256"
description: "Chiffrez un MP4 en AES-256 en C# et lisez la vidéo chiffrée à la volée dans votre application WPF avec Media Blocks SDK .NET et des conseils de stockage de clé."
sidebar_label: Chiffrer un MP4 en AES-256
tags:
  - Media Blocks SDK
  - Media Player SDK
  - Video Edit SDK
  - .NET
  - C#
  - WPF
  - Encryption
  - AES-256
  - MP4
  - Security
  - Windows
primary_api_classes:
  - MediaBlocksPipeline
  - EncryptorBlock
  - DecryptorBlock
  - DecodeBinBlock
  - EncryptorDecryptorSettings
  - AESCipher
  - VideoEditCore
  - MediaPlayerCore
---

# Chiffrer une vidéo MP4 en AES-256 en C# et la lire dans votre application WPF

[Media Blocks SDK .NET](https://www.visioforge.com/media-blocks-sdk){ .md-button .md-button--primary target="_blank" }

VisioForge Media Blocks SDK .NET chiffre des fichiers vidéo MP4 préenregistrés en AES-256 via `EncryptorBlock` et les lit dans votre propre application de bureau WPF en déchiffrant à la volée avec `DecryptorBlock`. Le SDK est la bibliothèque pour les deux côtés : vous n'avez donc pas besoin de relier LibVLCSharp à `AesGcm` ni d'ajouter un paquet de cryptographie distinct. Un fichier copié est du texte chiffré AES-256-CBC sans aucune structure MP4 restante, illisible sans la clé que détient votre application, et la lecture n'écrit jamais de copie déchiffrée sur le disque.

Le reste de ce guide montre les deux extrémités en C# : un petit programme qui chiffre un MP4 avec une clé de 256 bits, et une fenêtre WPF qui lit le fichier chiffré avec la même clé. Si votre projet est réservé à Windows et utilise déjà les moteurs DirectShow, la [section des moteurs classiques](#chiffrer-avec-les-moteurs-classiques-windows) montre les appels équivalents de `VideoEditCore`, `VideoCaptureCore` et `MediaPlayerCore`.

## Déchiffrer à la volée ou recourir à une bibliothèque : ce qu'offre le SDK .NET

| Voie | Chiffrement | Où elle s'exécute | Quand l'utiliser |
|---|---|---|---|
| Media Blocks (`EncryptorBlock`, `DecryptorBlock`) | AES-128-CBC par défaut ; définissez `Cipher = AESCipher.AES_256` pour AES-256 | Media Blocks SDK .NET, multiplateforme ; une application WPF a besoin des paquets Windows x64 | Applications WPF nouvelles et tout ce qui devra plus tard s'exécuter sous macOS ou Linux. Aucune clé de licence Video Encryption SDK distincte n'est en jeu. |
| Moteurs classiques (`VideoEditCore`, `VideoCaptureCore`, `MediaPlayerCore`) | AES-128 (v8) ou AES-256 (v9) | Windows x86/x64 uniquement, DirectShow ; il n'existe pas de version ARM64 des filtres chiffreur et déchiffreur | Code DirectShow existant, chiffrement pendant l'enregistrement ou passe sans perte `FastEncrypt_Start`. |

Il n'y a pas de mode AES-GCM dans le SDK. Media Blocks utilise AES-CBC avec une clé de 256 bits, un vecteur d'initialisation (IV) de 16 octets et un remplissage PKCS7 sur le dernier bloc ; les filtres classiques v9 utilisent eux aussi AES-256-CBC.

## Fonctionnement de la lecture vidéo chiffrée

AES agit sur des octets, pas sur les boîtes MP4. Les deux blocs de Media Blocks entourent l'intégralité du flux d'octets du conteneur : le fichier `.enc` chiffré est constitué des octets MP4 d'origine passés par AES-CBC ; le pipeline qui le lit doit donc déchiffrer d'abord, puis seulement transmettre les octets au démultiplexeur et au décodeur.

Pour chiffrer un fichier :

```mermaid
graph LR;
    src["BasicFileSourceBlock (MP4 en clair)"] --> enc["EncryptorBlock (AES-256-CBC)"] --> sink["FileSinkBlock (.enc)"];
```

Pour le lire dans votre application WPF :

```mermaid
graph LR;
    file["BasicFileSourceBlock (.enc)"] --> dec["DecryptorBlock (AES-256-CBC)"] --> queue["QueueBlock"] --> decode["DecodeBinBlock"];
    decode --> vr["VideoRendererBlock"] --> view["WPF VideoView"];
    decode --> ar["AudioRendererBlock"];
```

Les octets déchiffrés n'existent que dans la mémoire du pipeline : `DecryptorBlock` les écrit dans `QueueBlock` et `DecodeBinBlock` les analyse et les décode pour `VideoRendererBlock` et `AudioRendererBlock`. Rien dans cette chaîne n'écrit de fichier en clair : la vidéo est donc déchiffrée à la volée.

## Configuration du projet

Créez une application WPF ciblant `net10.0-windows` et ajoutez les paquets Media Blocks. Sous Windows, le moteur GStreamer se trouve dans `VisioForge.CrossPlatform.Core.Windows.x64`, qui fournit aussi les décodeurs H.264 intégrés et le décodeur AAC Media Foundation utilisés pour la lecture MP4 courante ; `VisioForge.CrossPlatform.Libav.Windows.x64` ajoute les décodeurs Libav pour d'autres codecs et conteneurs. Le plugin AES de GStreamer (`gstaes.dll`) se trouve dans `VisioForge.CrossPlatform.Core.Windows.Adds.x64`, et non dans `Core.Windows.x64` : le paquet Adds est donc requis pour le chiffrement et le déchiffrement :

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <OutputType>WinExe</OutputType>
    <TargetFramework>net10.0-windows</TargetFramework>
    <UseWPF>true</UseWPF>
    <PlatformTarget>x64</PlatformTarget>
  </PropertyGroup>
  <ItemGroup>
    <PackageReference Include="VisioForge.DotNet.MediaBlocks" Version="2026.*" />
    <PackageReference Include="VisioForge.CrossPlatform.Core.Windows.x64" Version="2026.*" />
    <PackageReference Include="VisioForge.CrossPlatform.Core.Windows.Adds.x64" Version="2026.*" />
    <PackageReference Include="VisioForge.CrossPlatform.Libav.Windows.x64" Version="2026.*" />
  </ItemGroup>
</Project>
```

Appelez `VisioForgeX.InitSDKAsync()` une fois avant de créer le pipeline, comme le fait le code de la fenêtre WPF ci-dessous, ou dans `App.OnStartup`. Consultez [Installation](../../install/index.md) pour la liste des paquets et les autres redistribuables.

## Étape 1 : créer une clé de 256 bits et un IV

`EncryptorDecryptorSettings` prend la clé et l'IV sous forme de chaînes hexadécimales. Pour AES-256, la clé doit faire 32 octets (64 caractères hexadécimaux) ; l'IV fait toujours 16 octets (32 caractères hexadécimaux). Utilisez `RandomNumberGenerator` et gardez l'hexadécimal en minuscules :

<!-- vf-compile -->
```csharp
using System;
using System.Security.Cryptography;

// Clé AES-256 : 32 octets = 64 caractères hexadécimaux.
string keyHex = Convert.ToHexString(RandomNumberGenerator.GetBytes(32)).ToLowerInvariant();

// Vecteur d'initialisation CBC : 16 octets = 32 caractères hexadécimaux.
string ivHex = Convert.ToHexString(RandomNumberGenerator.GetBytes(16)).ToLowerInvariant();

Console.WriteLine("Key: " + keyHex);
Console.WriteLine("IV:  " + ivHex);
```

Le SDK rejette une clé ou un IV absent, non hexadécimal ou de mauvaise longueur. `StartAsync` renvoie `false` et l'erreur indique la longueur attendue : 32 caractères hexadécimaux pour une clé AES-128, 64 pour AES-256 et 32 pour l'IV. `DecryptorBlock` ne vérifie pas l'IV lorsque `SerializeIV` vaut `true`, car il lit l'IV dans le fichier.

Générez un nouvel IV aléatoire pour chaque fichier que vous chiffrez et conservez-le à côté du fichier (dans une ligne de base de données, un fichier annexe ou votre propre en-tête). Par défaut, `EncryptorBlock` n'écrit pas l'IV dans la sortie. Si vous définissez `SerializeIV = true` dans `EncryptorDecryptorSettings`, le fichier chiffré commence par l'IV de 16 octets et fait 16 octets de plus ; `DecryptorBlock` avec le même réglage lit l'IV à cet endroit et ignore `IV`. `DecryptorPlayerBlock` n'a pas ce réglage et ne peut pas lire un fichier chiffré ainsi ; il a toujours besoin de l'IV, comme les versions du SDK antérieures à ce changement. Dans ces versions, `SerializeIV = true` était sans effet, donc un fichier chiffré avec elles ne contient pas l'IV : déchiffrez-le avec `SerializeIV = false` et l'IV d'origine, car avec `SerializeIV = true` les 16 premiers octets du texte chiffré sont pris pour l'IV et le début de la sortie est corrompu (pour un MP4, son bloc d'en-tête `ftyp`) ; tous les blocs suivants se déchiffrent toujours correctement. L'IV n'est pas secret et doit seulement être unique par fichier et identique au moment du déchiffrement. C'est la clé qui protège le fichier et elle ne doit pas voyager avec le fichier chiffré.

### Conseils de stockage de la clé

- N'inscrivez pas la clé en dur dans le code source et ne la commitez pas dans le dépôt, et ne la livrez pas dans le même dossier que les fichiers `.enc`.
- Sous Windows, stockez-la protégée pour l'utilisateur courant avec DPAPI (`ProtectedData`, du paquet `System.Security.Cryptography.ProtectedData`) ou dans le Gestionnaire d'identifiants Windows, et chargez-la à l'exécution.
- Si la clé provient du mot de passe d'un utilisateur, dérivez les 32 octets avec PBKDF2 (`Rfc2898DeriveBytes.Pbkdf2` avec SHA-256 et un sel aléatoire) et stockez le sel ; n'utilisez pas de hachage MD5 ou SHA-256 sans sel.
- Si la lecture doit être limitée aux utilisateurs connectés ou payants, émettez une clé par utilisateur (ou une clé chiffrée avec la clé publique de cet utilisateur) depuis votre serveur après la vérification des droits, au lieu d'intégrer une clé unique dans chaque copie de l'application. Changez la clé lorsque l'accès d'un utilisateur prend fin.
- Une application de bureau capable de déchiffrer sans serveur doit contenir ou obtenir la clé sur la machine de l'utilisateur ; un utilisateur déterminé peut l'extraire du processus et déchiffrer le fichier. Le chiffrement de fichiers n'est pas un DRM.

## Étape 2 : chiffrer des fichiers vidéo MP4 préenregistrés en AES-256

Ce programme console chiffre le fichier d'entrée vers un fichier `.enc`. Il définit `Cipher = AESCipher.AES_256` explicitement car la valeur par défaut de `EncryptorDecryptorSettings` est `AESCipher.AES_128`. Il vérifie aussi `EncryptorBlock.IsAvailable()`, qui renvoie `false` lorsque l'élément GStreamer `aesenc` (`gstaes.dll`) est absent, et s'abonne à `OnError` pour afficher les erreurs GStreamer et arrêter l'exécution sur les erreurs fatales.

<!-- vf-compile -->
```csharp
using System;
using System.IO;
using System.Security.Cryptography;
using System.Threading.Tasks;
using VisioForge.Core;
using VisioForge.Core.MediaBlocks;
using VisioForge.Core.MediaBlocks.Sinks;
using VisioForge.Core.MediaBlocks.Sources;
using VisioForge.Core.MediaBlocks.Special;
using VisioForge.Core.Types.X.Special;

internal static class Program
{
    public static async Task<int> Main(string[] args)
    {
        if (args.Length < 3)
        {
            Console.WriteLine("Usage: EncryptMp4 <input.mp4> <output.enc> <64-hex-char AES-256 key>");
            return 1;
        }

        var inputFile = args[0];
        var outputFile = args[1];
        var keyHex = args[2];

        if (keyHex.Length != 64 || !IsHex(keyHex))
        {
            Console.WriteLine("The key must be 64 hexadecimal characters for AES-256.");
            return 1;
        }

        if (string.Equals(Path.GetFullPath(inputFile), Path.GetFullPath(outputFile), StringComparison.OrdinalIgnoreCase))
        {
            Console.WriteLine("The input and output files must be different.");
            return 1;
        }

        // Le fichier chiffré ne contient pas l'IV : stockez-le à côté du fichier.
        var ivHex = Convert.ToHexString(RandomNumberGenerator.GetBytes(16)).ToLowerInvariant();

        await VisioForgeX.InitSDKAsync();

        try
        {
            if (!EncryptorBlock.IsAvailable())
            {
                Console.WriteLine("The GStreamer AES plugin (gstaes) is missing. Add VisioForge.CrossPlatform.Core.Windows.Adds.x64.");
                return 1;
            }

            var settings = new EncryptorDecryptorSettings(keyHex, ivHex)
            {
                Cipher = AESCipher.AES_256
            };

            await using var pipeline = new MediaBlocksPipeline();
            var completed = new TaskCompletionSource<bool>(TaskCreationOptions.RunContinuationsAsynchronously);
            pipeline.OnError += (_, e) =>
            {
                Console.WriteLine("Error: " + e.Message);
                if (e.IsFatal)
                {
                    completed.TrySetResult(false);
                }
            };
            pipeline.OnStop += (_, _) => completed.TrySetResult(true);

            var source = new BasicFileSourceBlock(inputFile);
            var encryptor = new EncryptorBlock(settings);
            var sink = new FileSinkBlock(outputFile, false);

            pipeline.Connect(source.Output, encryptor.Input);
            pipeline.Connect(encryptor.Output, sink.Input);

            if (!await pipeline.StartAsync())
            {
                Console.WriteLine("The encryption pipeline did not start.");
                return 1;
            }

            if (!await completed.Task)
            {
                await pipeline.StopAsync(true);
                return 1;
            }

            await pipeline.StopAsync(true);

            Console.WriteLine("Encrypted: " + outputFile);
            Console.WriteLine("IV (hex): " + ivHex);
            return 0;
        }
        finally
        {
            VisioForgeX.DestroySDK();
        }
    }

    private static bool IsHex(string value)
    {
        foreach (char c in value)
        {
            if (!char.IsAsciiHexDigit(c))
            {
                return false;
            }
        }

        return true;
    }
}
```

Exécutez-le depuis le dossier du projet :

```powershell
dotnet run -- "C:\media\lecture.mp4" "C:\media\lecture.enc" "<64-hex-key-from-step-1>"
```

`BasicFileSourceBlock` lit le fichier comme des octets bruts et `EncryptorBlock` chiffre ce flux d'octets : aucun décodage ni réencodage n'a lieu et l'entrée peut être dans n'importe quel format. Notez l'IV affiché à la fin et conservez-le à côté du fichier : la clé déchiffre le texte chiffré, et l'IV est nécessaire pour restaurer correctement les 16 premiers octets de l'en-tête MP4. Pour protéger un nouvel enregistrement, enregistrez-le normalement et exécutez cette passe sur le fichier terminé, ou utilisez le chiffrement pendant l'enregistrement des moteurs classiques de la section suivante.

## Étape 3 : lire la vidéo chiffrée dans votre application WPF en déchiffrant à la volée

Placez un contrôle `VideoView` dans la fenêtre WPF. Il réside dans l'espace de noms `VisioForge.Core.UI.WPF`, dans l'assembly `VisioForge.Core` ; WPF n'a besoin d'aucun paquet d'interface supplémentaire :

```xml
<Window x:Class="MyEncryptedPlayer.MainWindow"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        xmlns:wpf="clr-namespace:VisioForge.Core.UI.WPF;assembly=VisioForge.Core"
        Title="Encrypted Player" Width="960" Height="540"
        Loaded="Window_Loaded" Closing="Window_Closing">
    <Grid>
        <wpf:VideoView x:Name="VideoView1" />
    </Grid>
</Window>
```

Cette classe d'assistance construit le pipeline de lecture : fichier source, déchiffreur AES-256 avec la même clé et le même IV, file d'attente, décodeur et les moteurs de rendu vidéo et audio. C'est `DecodeBinBlock` qui analyse les octets MP4 déchiffrés et décode H.264 et AAC ; les décodeurs H.264 et AAC viennent avec `Core.Windows.x64` et `Libav.Windows.x64` ajoute des codecs au-delà, tandis que le plugin AES a toujours besoin de `Adds.x64`.

<!-- vf-compile -->
```csharp
using System;
using System.Threading.Tasks;
using VisioForge.Core.MediaBlocks;
using VisioForge.Core.MediaBlocks.AudioRendering;
using VisioForge.Core.MediaBlocks.Sources;
using VisioForge.Core.MediaBlocks.Special;
using VisioForge.Core.MediaBlocks.VideoRendering;
using VisioForge.Core.Types;
using VisioForge.Core.Types.X.Special;

public static class EncryptedPlayback
{
    public static bool IsAvailable => DecryptorBlock.IsAvailable() && DecodeBinBlock.IsAvailable();

    public static bool IsValidKeyHex(string value) => IsHex(value, 64);

    public static bool IsValidIvHex(string value) => IsHex(value, 32);

    public static MediaBlocksPipeline Create(IVideoView videoView, string encryptedFile, string keyHex, string ivHex)
    {
        if (!IsValidKeyHex(keyHex))
        {
            throw new ArgumentException("The AES-256 key must be 64 hexadecimal characters.", nameof(keyHex));
        }

        if (!IsValidIvHex(ivHex))
        {
            throw new ArgumentException("The IV must be 32 hexadecimal characters.", nameof(ivHex));
        }

        var pipeline = new MediaBlocksPipeline();
        var settings = new EncryptorDecryptorSettings(keyHex, ivHex)
        {
            Cipher = AESCipher.AES_256
        };

        var source = new BasicFileSourceBlock(encryptedFile);
        var decryptor = new DecryptorBlock(settings);
        var queue = new QueueBlock();
        var decodeBin = new DecodeBinBlock();
        var videoRenderer = new VideoRendererBlock(pipeline, videoView);
        var audioRenderer = new AudioRendererBlock();

        pipeline.Connect(source.Output, decryptor.Input);
        pipeline.Connect(decryptor.Output, queue.Input);
        pipeline.Connect(queue.Output, decodeBin.Input);
        pipeline.Connect(decodeBin.VideoOutput, videoRenderer.Input);
        pipeline.Connect(decodeBin.AudioOutput, audioRenderer.Input);

        return pipeline;
    }

    private static bool IsHex(string value, int length)
    {
        if (value == null || value.Length != length)
        {
            return false;
        }

        foreach (char c in value)
        {
            if (!char.IsAsciiHexDigit(c))
            {
                return false;
            }
        }

        return true;
    }
}
```

`DecryptorPlayerBlock` combine ces mêmes quatre blocs (source fichier, déchiffreur, file d'attente, décodeur) en un seul bloc, mais son constructeur crée son `DecryptorBlock` avec `new EncryptorDecryptorSettings(key: key, iv: iv)`, dont le chiffre est l'`AESCipher.AES_128` par défaut. Pour un fichier AES-256, laissez le bloc composite hors de la chaîne et connectez vous-même `DecryptorBlock` avec `Cipher = AESCipher.AES_256` comme ci-dessus.

Le code de la fenêtre démarre le pipeline et gère les erreurs. `PlayEncryptedAsync` arrête et libère d'abord tout pipeline précédent ; `StopPlaybackAsync` est ce qu'appelle un bouton Arrêter :

```csharp
using System;
using System.Threading.Tasks;
using System.Windows;
using VisioForge.Core;
using VisioForge.Core.MediaBlocks;

namespace MyEncryptedPlayer
{
    public partial class MainWindow : Window
    {
        private MediaBlocksPipeline _pipeline;
        private bool _loading;
        private bool _closeAfterInit;

        private async void Window_Loaded(object sender, RoutedEventArgs e)
        {
            _loading = true;
            try
            {
                await VisioForgeX.InitSDKAsync();
            }
            finally
            {
                _loading = false;
            }

            if (_closeAfterInit)
            {
                Close();
            }
        }

        private async Task PlayEncryptedAsync(string encryptedFile, string keyHex, string ivHex)
        {
            if (!EncryptedPlayback.IsValidKeyHex(keyHex) || !EncryptedPlayback.IsValidIvHex(ivHex))
            {
                MessageBox.Show("The AES-256 key must be 64 hex characters and the IV 32 hex characters.");
                return;
            }

            if (!EncryptedPlayback.IsAvailable)
            {
                MessageBox.Show("The GStreamer AES plugin or decodebin3 is missing. The AES plugin is in VisioForge.CrossPlatform.Core.Windows.Adds.x64; decodebin3 is in VisioForge.CrossPlatform.Core.Windows.x64.");
                return;
            }

            if (_pipeline != null)
            {
                await _pipeline.StopAsync(true);
                await _pipeline.DisposeAsync();
            }

            _pipeline = EncryptedPlayback.Create(VideoView1, encryptedFile, keyHex, ivHex);
            _pipeline.OnError += (_, e) =>
            {
                if (e.IsFatal)
                {
                    Dispatcher.BeginInvoke(new Action(() => MessageBox.Show(e.Message)));
                }
            };

            if (!await _pipeline.StartAsync())
            {
                MessageBox.Show("Playback could not start. Check that the key and IV match the file.");
            }
        }

        private async Task StopPlaybackAsync()
        {
            if (_pipeline != null)
            {
                await _pipeline.StopAsync(true);
                await _pipeline.DisposeAsync();
                _pipeline = null;
            }
        }

        private void Window_Closing(object sender, System.ComponentModel.CancelEventArgs e)
        {
            if (_loading)
            {
                e.Cancel = true;
                _closeAfterInit = true;
                return;
            }

            if (_pipeline != null)
            {
                _pipeline.Stop(true);
                _pipeline.Dispose();
                _pipeline = null;
            }

            VisioForgeX.DestroySDK();
        }
    }
}
```

Appelez `PlayEncryptedAsync(fileName, keyHex, ivHex)` avec la clé chargée par votre application ; par exemple depuis un bouton qui lit le chemin du fichier chiffré et l'IV stocké à côté. `EncryptedPlayback.Create` vérifie que la clé fait 64 caractères hexadécimaux et l'IV 32 avant de créer le moindre bloc ; une valeur incorrecte lève donc une `ArgumentException` avant la construction du pipeline. Le déchiffreur doit avoir le même chiffre, la même clé et le même IV que le chiffreur. Une mauvaise clé produit des données incohérentes que `DecodeBinBlock` rejette, tandis qu'un mauvais IV corrompt le premier bloc de 16 octets (l'en-tête MP4) : `StartAsync` échoue ou la lecture s'arrête sur une erreur.

Lisez les fichiers chiffrés depuis le début et n'exposez pas de barre de déplacement dans ce pipeline. Lors d'un test avec un MP4 H.264/AAC de 10 secondes chiffré par `EncryptorBlock`, un `.enc` faststart comme un `.enc` avec le moov en fin de fichier se sont lus depuis le début, mais appeler `Position_SetAsync(TimeSpan.FromSeconds(6))` pendant la lecture n'a livré aucune image après le déplacement, a laissé la position signalée à 0 et a déclenché `Cipher finalization failed` depuis `aesdec`.

## À quoi ressemble un fichier `.enc` copié ou volé

Le fichier chiffré est l'intégralité du flux d'octets MP4 chiffré en AES-256-CBC, sans rien devant. Ses premiers octets sont du texte chiffré, et non la boîte `ftyp` qu'attend un lecteur, aussi Windows Media Player, VLC, les navigateurs et les éditeurs vidéo le rejettent comme fichier inconnu ; ouvert dans un éditeur hexadécimal, il montre des octets d'apparence aléatoire, ni `ftyp` ni `moov`. Sa taille est proche de celle du MP4 d'origine, et le fichier seul ne contient ni clé ni IV.

| Ce qui se passe | Résultat |
|---|---|
| Quelqu'un copie `lecture.enc` sur un autre PC et l'ouvre dans VLC, Media Player ou un navigateur | Échoue : le fichier n'a pas d'en-tête MP4, seulement du texte chiffré |
| Quelqu'un obtient le `.enc` et essaie une autre clé | Sortie incohérente ; le déchiffrement et le décodage échouent |
| Quelqu'un obtient le `.enc` et essaie un autre IV | Seuls les 16 premiers octets (le bloc d'en-tête MP4) sont erronés, le fichier ne s'ouvre donc pas ; le reste se déchiffre toujours avec la bonne clé |
| Quelqu'un ouvre votre application WPF et lit le fichier | Fonctionne, car votre application détient la clé et l'IV stocké à côté du fichier |
| Quelqu'un enregistre l'écran pendant que votre application lit | Non empêché ; la vidéo est visible à l'écran et en mémoire à ce moment |
| Quelqu'un fait de l'ingénierie inverse sur votre application | Peut récupérer une clé stockée dans le binaire ou envoyée à celui-ci ; utilisez des clés par utilisateur depuis votre serveur si cela compte |

## Chiffrer avec les moteurs classiques Windows

Si votre application utilise déjà les moteurs DirectShow classiques (`VideoEditCore`, `VideoCaptureCore`, `MediaPlayerCore`), vous pouvez aussi chiffrer en AES-256 avec eux. Cette voie est réservée à Windows x86/x64 (les filtres chiffreur et déchiffreur n'ont pas de version ARM64), et les filtres v9 sont des composants sous licence du Video Encryption SDK : passez la clé de licence du Video Encryption SDK dans `Encryption_LicenseKey` (ou dans l'argument `licenseKey` de `FastEncrypt_Start`) ; sans elle, les filtres fonctionnent en mode essai. Sous Windows, les filtres sont livrés dans `VisioForge.DotNet.Core.Redist.Base.x64` pour les applications x64 (`VisioForge.DotNet.Core.Redist.Base.x86` pour x86) ; `MP4Output` et la sortie MP4 de `VideoCaptureCore` ont aussi besoin des encodeurs H.264/AAC et du multiplexeur MP4 de `VisioForge.DotNet.Core.Redist.MP4.x64` (`.x86` pour les applications 32 bits) ; `FastEncrypt_Start` lit l'entrée MP4 via FFMPEG Source de `VisioForge.DotNet.Core.Redist.FFMPEG.x64` (`.x86` pour les applications 32 bits), et l'entrée doit contenir de la vidéo H.264 et/ou de l'audio AAC ou PCM. `ErrorsEventArgs.IsFatal` n'est défini que pour les erreurs du pipeline Media Blocks ; les erreurs des moteurs classiques signalent `false`, aussi les exemples ci-dessous s'arrêtent à tout `OnError` de niveau Error.

### Chiffrer un fichier sans réencodage

`FastEncrypt_Start` chiffre un fichier H.264/AAC existant par copie de flux. Définissez `v9: true` pour AES-256 (`false` sélectionne les filtres v8 en AES-128) ; la fin arrive via `OnStop` (l'événement `OnProgress` n'est pas déclenché sur cette voie, interrogez donc `FastEncrypt_GetProgress()` pour une barre de progression), et `FastEncrypt_Stop` arrête le travail. Gardez l'éditeur actif jusqu'à ce que `OnStop` se déclenche :

<!-- vf-compile -->
```csharp
using System;
using System.Threading.Tasks;
using VisioForge.Core.Types;
using VisioForge.Core.Types.Output;
using VisioForge.Core.VideoEdit;

string licenseKey = Environment.GetEnvironmentVariable("VF_ENCRYPTION_LICENSE") ?? string.Empty;
string inputFile = @"C:\media\lecture.mp4";
string outputFile = @"C:\media\lecture.enc";
string key = "your-password-or-key-file";

using var editor = new VideoEditCore();
var completed = new TaskCompletionSource<bool>();
editor.OnStop += (_, _) => completed.TrySetResult(true);
editor.OnError += (_, e) =>
{
    Console.WriteLine("Error: " + e.Message);
    if (e.Level == DebugLevel.Error)
    {
        completed.TrySetResult(false);
    }
};

if (editor.FastEncrypt_Start(inputFile, outputFile, EncryptionKeyType.String, key, v9: true, licenseKey: licenseKey))
{
    await completed.Task;
}
```

`EncryptionKeyType.String` transmet directement une chaîne de mot de passe ; `EncryptionKeyType.File` lit un fichier et hache ses octets avec SHA-256, et `EncryptionKeyType.Binary` hache un `byte[]` avec SHA-256. Utilisez le même type et la même valeur lors de la lecture du fichier.

### Chiffrer pendant la conversion ou l'enregistrement

Pour la voie de réencodage, définissez les propriétés sur `MP4Output` et choisissez `EncryptionMode.V9_AES256`. `VideoEditCore` convertit vers cette sortie ; l'exemple ajoute le flux audio uniquement quand l'entrée en contient un (comme le fait la démo File Encryptor), et `StartAsync` revient dès que le graphe a démarré : attendez donc `OnStop` avant de libérer l'éditeur :

<!-- vf-compile -->
```csharp
using System;
using System.Threading.Tasks;
using VisioForge.Core.MediaInfo;
using VisioForge.Core.Types;
using VisioForge.Core.Types.Output;
using VisioForge.Core.Types.VideoEdit;
using VisioForge.Core.VideoEdit;

string licenseKey = Environment.GetEnvironmentVariable("VF_ENCRYPTION_LICENSE") ?? string.Empty;
string inputFile = @"C:\media\lecture.mp4";
string outputFile = @"C:\media\lecture.enc";
string key = "your-password-or-key-file";

var mediaInfo = new MediaInfoReader();
mediaInfo.Filename = inputFile;
mediaInfo.ReadFileInfo(true);

var mp4 = new MP4Output
{
    Encryption = true,
    Encryption_Mode = EncryptionMode.V9_AES256,
    Encryption_Format = EncryptionFormat.MP4_H264_SW_AAC,
    Encryption_KeyType = EncryptionKeyType.String,
    Encryption_Key = key,
    Encryption_LicenseKey = licenseKey
};

using var editor = new VideoEditCore();
var completed = new TaskCompletionSource<bool>();
bool started = false;
editor.OnStop += (_, _) => completed.TrySetResult(true);
editor.OnError += (_, e) =>
{
    Console.WriteLine("Error: " + e.Message);
    if (started && e.Level == DebugLevel.Error)
    {
        completed.TrySetResult(false);
    }
};

editor.Input_Clear_List();
editor.Input_AddVideoFile(inputFile);
if (mediaInfo.AudioStreams.Count > 0)
{
    editor.Input_AddAudioFile(inputFile, inputFile);
}
editor.Output_Filename = outputFile;
editor.Output_Format = mp4;
editor.Mode = VideoEditMode.Convert;
if (await editor.StartAsync())
{
    started = true;
    await completed.Task;
}
```

`VideoEditCore` avec `MP4Output` chiffre via les encodeurs H.264 et AAC : la sortie est donc un nouveau flux MP4 chiffré, indépendant des codecs d'entrée. Dans `VideoCaptureCore`, affectez le même `MP4Output` à `Output_Format` et définissez `Output_Filename` pour chiffrer pendant l'enregistrement. Ce chiffrement n'est pas disponible avec les sorties Media Foundation ; utilisez la voie `MP4Output` montrée ici.

### Lire un fichier chiffré dans le lecteur classique

`MediaPlayerCore` lit les fichiers `.enc` avec `MediaPlayerSourceMode.Encrypted_File_DS`. Définissez la clé sur le lecteur avant d'ajouter le fichier ; le lecteur choisit lui-même le déchiffreur correspondant v8 (AES-128) ou v9 (AES-256), et la lecture échoue lorsque la clé est mauvaise :

<!-- vf-compile -->
```csharp
using System.Threading.Tasks;
using VisioForge.Core.MediaPlayer;
using VisioForge.Core.Types;
using VisioForge.Core.Types.MediaPlayer;
using VisioForge.Core.Types.Output;

public static class ClassicEncryptedPlayback
{
    public static MediaPlayerCore Create(IVideoView videoView, string key)
    {
        var player = new MediaPlayerCore(videoView);
        player.Source_Mode = MediaPlayerSourceMode.Encrypted_File_DS;
        player.Encryption_KeyType = EncryptionKeyType.String;
        player.Encryption_Key = key;
        return player;
    }

    public static async Task PlayAsync(MediaPlayerCore player, string encryptedFile)
    {
        player.Playlist_Add(encryptedFile);
        await player.PlayAsync();
    }
}
```

Gardez l'instance `MediaPlayerCore` active pendant toute la lecture et libérez-la à la fermeture de la fenêtre ; `PlayAsync` revient dès que le fichier est ouvert et que la lecture a commencé. Pour un `byte[]` ou un fichier de clé au lieu d'une chaîne, définissez `Encryption_KeyType` sur `Binary` ou `File` et affectez la valeur `Encryption_Key` correspondante.

## Démos

- **[File Encryptor](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Video%20Edit%20SDK/WPF/CSharp/File%20Encryptor)** — application WPF qui chiffre un fichier avec `VideoEditCore.FastEncrypt_Start` (`v9: true`, AES-256) ou réencode vers `MP4Output` avec `VideoEditCore`.
- **[Media Player SDK .NET Main Demo](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Player%20SDK/WPF/CSharp/Main%20Demo)** — lecteur WPF avec le mode de source `Encrypted_File_DS`, les types de clé et la lecture chiffrée.
- **[Simple Player Demo WPF](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Blocks%20SDK/WPF/CSharp/Simple%20Player%20Demo%20WPF)** — lecteur WPF Media Blocks simple qui montre le même câblage `VideoRendererBlock` et `VideoView` ; ajoutez `DecryptorBlock` de l'étape 3 pour lire les fichiers chiffrés avec Media Blocks.

## Voir aussi

- [Blocs spéciaux de Media Blocks](../../mediablocks/Special/index.md) — référence pour `EncryptorBlock`, `DecryptorBlock` et `DecryptorPlayerBlock`.
- [Video Encryption SDK (DirectShow)](../../../directshow/video-encryption-sdk/index.md) — les filtres chiffreur et déchiffreur natifs et des exemples ; [référence des interfaces](../../../directshow/video-encryption-sdk/interface-reference.md) pour `IVFCryptoConfig`.
- [Installation](../../install/index.md) — paquets NuGet et redistribuables natifs.
- [Windows sur ARM64](windows-arm64.md) — quels filtres classiques n'ont pas de version ARM64.
