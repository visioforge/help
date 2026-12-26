---
title: "Apple TV (tvOS) : configuration des SDK .NET VisioForge"
description: "Lisez des vidéos sur Apple TV avec Media Player SDK .NET et Media Blocks SDK .NET : tvOS 17+, paquets NuGet, projet, VideoView et Siri Remote."
tags:
  - Media Player SDK
  - Media Blocks SDK
  - .NET
  - MediaPlayerCoreX
  - tvOS
  - Apple TV
  - GStreamer
  - C#
  - NuGet
primary_api_classes:
  - VideoView
  - MediaPlayerCoreX
  - VisioForgeX
  - UniversalSourceSettings

---

# Configuration pour Apple TV (tvOS)

[Media Player SDK .NET](https://www.visioforge.com/media-player-sdk-net){ .md-button .md-button--primary target="_blank" } [Media Blocks SDK .NET](https://www.visioforge.com/media-blocks-sdk-net){ .md-button .md-button--primary target="_blank" }

Ce guide configure une application .NET pour tvOS qui lit des vidéos sur Apple TV avec le moteur multiplateforme `MediaPlayerCoreX` de Media Player SDK .NET. Les blocs de lecture de Media Blocks SDK .NET fonctionnent de la même manière sur tvOS.

## Ce qui fonctionne sur tvOS

- Lecture de fichiers locaux, de flux HTTP et HTTPS, HLS et RTSP, avec de la vidéo H.264, HEVC, VP9 et AV1. AV1 est décodé de manière logicielle : un flux 2160p60 8 bits à 15 Mbit/s est lu en temps réel sur Apple TV 4K (3e génération) ; testez les hautes résolutions sur les modèles plus anciens
- Vidéo HDR10 et HLG (HEVC Main 10, VP9 profil 2), décodée en 10 bits et affichée en HDR. Lorsque le flux indique sa fréquence d'images, le `VideoView` demande à l'Apple TV sa plage dynamique et sa fréquence d'images : le téléviseur passe à celles-ci lorsque l'option de correspondance du contenu (*Match Content*) est activée dans les réglages vidéo et audio de l'Apple TV et que le téléviseur prend en charge le HDR, et le mode est rétabli à l'arrêt de la lecture
- La vidéo HDR10 et HLG sur un téléviseur qui ne peut pas afficher le HDR est convertie en SDR (BT.709) par un mappage tonal sur le GPU : elle garde son contraste et ses couleurs au lieu de paraître délavée. Réglez `VideoRendererSettingsX.HDRMode` sur `VideoHDRMode.SDR` dans le `RendererSettings` du `VideoView` pour appliquer le mappage tonal aussi sur un téléviseur HDR. Le mappage tonal suit les métadonnées de l'écran de mastering ou du niveau de lumière du contenu du flux et, sans elles, suppose un pic de 1000 cd/m²
- Dolby Vision profil 8.1 est lu comme sa couche de base HDR10 et le profil 8.4 comme sa couche de base HLG ; le mode Dolby Vision lui-même n'est pas utilisé. Le profil 5, qui n'a pas de couche de base HDR10 ni HLG, est refusé avec une erreur qui le nomme
- Pause, reprise, déplacement dans la vidéo et arrêt
- Sous-titres : les pistes SSA/ASS, intégrées ou chargées depuis un fichier externe (`Subtitles_ExternalFile`), conservent leurs polices, couleurs et positions ; SRT, WebVTT et les autres formats texte sont affichés comme du texte. Le `VideoView` dessine les sous-titres dans un calque au-dessus de la vidéo plutôt que dans chaque image : une vidéo 4K à 60 i/s est lue à pleine vitesse avec les sous-titres et une vidéo HDR garde ses 10 bits
- Le `VideoView` Metal de l'espace de noms `VisioForge.Core.UI.Apple`, fourni dans [VisioForge.DotNet.Core](https://www.nuget.org/packages/VisioForge.DotNet.Core)

Non disponible sur tvOS : la capture de caméra, d'écran et de microphone (Video Capture SDK .NET), l'enregistrement et l'encodage, et Video Edit SDK .NET.

## Prérequis

- Un Apple TV sous tvOS 17 ou ultérieur (testé sur Apple TV 4K, 3e génération)
- Un Mac avec la version de Xcode requise par votre workload tvOS
- Le SDK .NET 10 avec le workload tvOS : `dotnet workload install tvos`
- Un compte Apple Developer, pour signer l'application pour l'appareil

## Paquets NuGet

Ajoutez au projet le paquet du SDK et le redist tvOS :

- [VisioForge.DotNet.MediaPlayer](https://www.nuget.org/packages/VisioForge.DotNet.MediaPlayer) ou [VisioForge.DotNet.MediaBlocks](https://www.nuget.org/packages/VisioForge.DotNet.MediaBlocks) : tous deux apportent `VisioForge.DotNet.Core`. Utilisez une version qui affiche `net10.0-tvos` parmi ses frameworks sur NuGet.
- [VisioForge.CrossPlatform.Core.tvOS](https://www.nuget.org/packages/VisioForge.CrossPlatform.Core.tvOS) : le moteur natif pour les appareils Apple TV et le simulateur tvOS arm64.

## Fichier de projet

Le SDK a besoin de l'interpréteur .NET sur tvOS, en Debug comme en Release. Sans `MtouchInterpreter`, l'édition de liens d'une compilation Release échoue.

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <TargetFramework>net10.0-tvos</TargetFramework>
    <OutputType>Exe</OutputType>
    <Nullable>disable</Nullable>
    <ImplicitUsings>true</ImplicitUsings>
    <SupportedOSPlatformVersion>17.0</SupportedOSPlatformVersion>
    <MtouchInterpreter>all</MtouchInterpreter>
  </PropertyGroup>
  <ItemGroup>
    <PackageReference Include="VisioForge.DotNet.MediaPlayer" Version="2026.*" />
    <PackageReference Include="VisioForge.CrossPlatform.Core.tvOS" Version="[2026.12.25]" />
  </ItemGroup>
</Project>
```

## Info.plist

`UIDeviceFamily` 3 désigne Apple TV. Le manifeste de scène nomme le `SceneDelegate` qui crée la fenêtre, et `NSLocalNetworkUsageDescription` est nécessaire pour lire depuis des serveurs multimédias du réseau local.

```xml
<key>UIDeviceFamily</key>
<array>
    <integer>3</integer>
</array>
<key>UIRequiredDeviceCapabilities</key>
<array>
    <string>arm64</string>
</array>
<key>NSLocalNetworkUsageDescription</key>
<string>Required to connect to media servers on your local network</string>
<key>UIApplicationSceneManifest</key>
<dict>
    <key>UIApplicationSupportsMultipleScenes</key>
    <false/>
    <key>UISceneConfigurations</key>
    <dict>
        <key>UIWindowSceneSessionRoleApplication</key>
        <array>
            <dict>
                <key>UISceneConfigurationName</key>
                <string>Default Configuration</string>
                <key>UISceneDelegateClassName</key>
                <string>SceneDelegate</string>
            </dict>
        </array>
    </dict>
</dict>
```

## Initialiser le SDK

Appelez `VisioForgeX.InitSDK()` une fois au démarrage et créez la fenêtre dans le délégué de scène :

```csharp
using VisioForge.Core;

[Register("AppDelegate")]
public class AppDelegate : UIApplicationDelegate
{
    public override bool FinishedLaunching(UIApplication application, NSDictionary launchOptions)
    {
        VisioForgeX.InitSDK();
        return true;
    }
}

[Register("SceneDelegate")]
public class SceneDelegate : UIResponder, IUIWindowSceneDelegate
{
    [Export("window")]
    public UIWindow Window { get; set; }

    [Export("scene:willConnectToSession:options:")]
    public void WillConnect(UIScene scene, UISceneSession session, UISceneConnectionOptions connectionOptions)
    {
        if (scene is not UIWindowScene windowScene)
        {
            return;
        }

        // PlayerViewController est l'écran présenté ci-dessous.
        Window = new UIWindow(windowScene) { RootViewController = new PlayerViewController() };
        Window.MakeKeyAndVisible();
    }
}
```

## Lire une vidéo

Placez un `VideoView` à l'écran, créez `MediaPlayerCoreX` avec celui-ci, ouvrez la source et lancez la lecture :

```csharp
using VisioForge.Core.MediaPlayerX;
using VisioForge.Core.Types.X.Sources;
using VisioForge.Core.UI.Apple;

public class PlayerViewController : UIViewController
{
    private MediaPlayerCoreX _player;

    private VideoView _videoView;

    public override void ViewDidLoad()
    {
        base.ViewDidLoad();

        _videoView = new VideoView(View.Bounds);
        View.AddSubview(_videoView);
    }

    public override async void ViewDidAppear(bool animated)
    {
        base.ViewDidAppear(animated);

        if (_player != null)
        {
            return;
        }

        _player = new MediaPlayerCoreX(_videoView);
        _player.OnError += (sender, e) => Console.WriteLine(e.Message);

        var source = await UniversalSourceSettings.CreateAsync(NSUrl.FromString("https://test-streams.mux.dev/x36xhzz/x36xhzz.m3u8"));
        if (!await _player.OpenAsync(source) || !await _player.PlayAsync())
        {
            Console.WriteLine("Unable to play the source.");
        }
    }
}
```

`PauseAsync`, `ResumeAsync` et `Position_SetAsync` contrôlent la lecture. Arrêtez et libérez le lecteur lorsque l'écran se ferme :

```csharp
await _player.StopAsync();
await _player.DisposeAsync();
_player = null;
```

### La Siri Remote

Le bouton lecture/pause de la Siri Remote parvient au contrôleur de vue sous forme d'appui :

```csharp
public override async void PressesBegan(NSSet<UIPress> presses, UIPressesEvent evt)
{
    foreach (UIPress press in presses)
    {
        if (press.Type == UIPressType.PlayPause)
        {
            // Basculez la lecture avec PauseAsync / ResumeAsync.
            return;
        }
    }

    base.PressesBegan(presses, evt);
}
```

Les boutons à l'écran se sélectionnent avec la télécommande ; un clic déclenche `PrimaryActionTriggered` sur un `UIButton`.

## Données d'essai et de licence sur tvOS

tvOS ne permet à une application d'écrire que dans ses dossiers de cache et temporaires, et le système peut vider le cache lorsque l'espace de stockage vient à manquer. Le SDK conserve ses données de période d'essai et son cache d'activation de licence dans `Library/Caches`. Lorsque tvOS le vide, la période d'essai recommence, et une application sous licence valide sa licence en ligne au démarrage suivant : l'Apple TV a alors besoin d'une connexion réseau.

## Manifeste de confidentialité App Store

Le redist tvOS contient un manifeste de confidentialité Apple dans `GStreamerX.framework` à partir de la version qui suit 2026.12.24, et l'application a toujours besoin de son propre `PrivacyInfo.xcprivacy`. Consultez [Manifeste de confidentialité App Store](../deployment-x/iOS.md#manifeste-de-confidentialite-app-store) pour le fichier de l'application et les entrées qu'il déclare. L'application doit aussi déclarer `NSPrivacyAccessedAPICategoryUserDefaults` avec la raison `CA92.1` : sur tvOS, le code de licence du SDK enregistre un identifiant d'appareil dans `NSUserDefaults`, dans le binaire de l'application, que le manifeste du framework ne couvre pas.

Apple demande aussi une signature sur certains SDK tiers, dont OpenSSL, lorsqu'ils sont ajoutés comme dépendances binaires. `GStreamerX.framework` ne porte pas de signature VisioForge : les binaires pour appareil ne sont pas signés, et les binaires pour simulateur ne portent qu'une signature ad hoc. Si App Store Connect signale `ITMS-91065` pour `GStreamerX.framework`, écrivez au support technique de VisioForge avec le texte complet du message.

## Compiler et exécuter

Compilez pour l'appareil avec l'identificateur de runtime `tvos-arm64`, signé avec votre certificat de développement, ou pour le simulateur avec `tvossimulator-arm64` :

```bash
dotnet build -c Release -r tvos-arm64
```

Testez la lecture sur un véritable Apple TV avant la publication.

## Pages associées

- [Déploiement sur iOS](../deployment-x/iOS.md) : l'équivalent iOS, avec la même configuration de `VideoView` et de scène
- [Media Player SDK .NET](../mediaplayer/index.md)
- [Media Blocks SDK .NET](../mediablocks/index.md)
