---
title: Guide de déploiement iOS pour les SDK vidéo .NET VisioForge
description: Déployez du .NET sur iOS avec le SDK VisioForge — permissions, architectures et bonnes pratiques de déploiement multiplateforme.
tags:
  - Video Capture SDK
  - Media Player SDK
  - Media Blocks SDK
  - Video Edit SDK
  - .NET
  - VideoCaptureCoreX
  - iOS
  - MAUI
  - Capture
  - Encoding
  - C#
  - NuGet
  - Entitlements
primary_api_classes:
  - VideoView
  - IVideoView
  - VideoCaptureCoreX

---

# Guide de déploiement Apple iOS

[Video Capture SDK .NET](https://www.visioforge.com/video-capture-sdk-net){ .md-button .md-button--primary target="_blank" } [Video Edit SDK .NET](https://www.visioforge.com/video-edit-sdk-net){ .md-button .md-button--primary target="_blank" } [Media Player SDK .NET](https://www.visioforge.com/media-player-sdk-net){ .md-button .md-button--primary target="_blank" } [Media Blocks SDK .NET](https://www.visioforge.com/media-blocks-sdk-net){ .md-button .md-button--primary target="_blank" }

## Vue d'ensemble

Ce guide complet vous accompagne tout au long du processus de déploiement d'applications propulsées par le SDK VisioForge sur des appareils Apple iOS. Le SDK VisioForge fournit un framework puissant pour créer des applications riches en médias sur iOS, offrant une prise en charge robuste de la capture vidéo, de l'édition, de la lecture et des capacités de traitement.

Le processus de déploiement iOS implique plusieurs considérations clés, de la gestion des paquets à la gestion des permissions, en passant par l'optimisation des performances. Ce document vous guidera à travers chaque étape pour garantir une expérience de déploiement fluide.

## Configuration requise

Avant de commencer votre processus de déploiement iOS, assurez-vous que votre environnement de développement satisfait aux exigences suivantes :

### Exigences matérielles

- Ordinateur Apple Mac pour le développement (requis pour la signature des applications iOS)
- Appareil iOS pour les tests (fortement recommandé par rapport aux simulateurs)
- Espace de stockage suffisant pour les outils de développement et les ressources de l'application

### Exigences logicielles

- Appareil Apple iOS sous iOS 18.0 ou ultérieur
- SDK .NET 10 ou .NET 11 avec la charge de travail iOS (`dotnet workload install ios`) ; le SDK cible `net10.0-ios` et `net11.0-ios`
- La version de Xcode exigée par votre charge de travail iOS (Xcode 26 ou ultérieur pour .NET 10, Xcode 27.2 ou ultérieur pour .NET 11)
- Compte Apple Developer (requis pour la signature et la distribution d'applications)
- JetBrains Rider ou Visual Studio Code (Visual Studio for Mac a été retiré en 2024)

## Prise en charge des architectures

Le SDK VisioForge pour iOS fournit une prise en charge native des deux principales architectures d'appareils iOS :

### Prise en charge ARM64

- Compatible avec tous les appareils iOS modernes (iPhone X et plus récents)
- Bibliothèques natives optimisées pour des performances maximales
- Traitement vidéo accéléré matériellement lorsque cela est pris en charge par l'appareil

## Processus d'installation

Suivez ces étapes pour configurer et déployer correctement votre application iOS propulsée par VisioForge :

1. Installez le SDK .NET et la charge de travail iOS
2. Créez un nouveau projet iOS dans l'IDE de votre choix (JetBrains Rider ou Visual Studio Code)
3. Ajoutez les paquets NuGet requis à votre projet (détaillés dans la section suivante)
4. Configurez les permissions et les entitlements nécessaires dans le fichier Info.plist de votre application
5. Implémentez la logique de votre application en utilisant les composants du SDK VisioForge
6. Compilez, signez et déployez votre application sur des appareils de test

## Paquets NuGet

Le SDK VisioForge pour iOS est distribué via des paquets NuGet :

### Paquets principaux

- [VisioForge.DotNet.Core](https://www.nuget.org/packages/VisioForge.DotNet.Core) — paquet principal contenant les classes principales et les contrôles UI, y compris les composants de lecture vidéo et d'affichage. Il est indépendant de la plateforme et peut être utilisé dans n'importe quel projet .NET.

### Paquets UI

Chaque paquet UI offre les mêmes contrôles VideoView mais avec des implémentations différentes selon la plateforme cible :

#### Plateforme cible .NET iOS

- [VisioForge.Core](https://www.nuget.org/packages/VisioForge.DotNet.Core) — contient les contrôles UI et toutes les classes principales pour la plateforme iOS.

#### Plateforme cible .NET MAUI

- [VisioForge.DotNet.Core.UI.MAUI](https://www.nuget.org/packages/VisioForge.DotNet.Core.UI.MAUI) — contient les contrôles UI pour la plateforme MAUI.

### Paquets redistribuables

- [VisioForge.CrossPlatform.Core.iOS](https://www.nuget.org/packages/VisioForge.CrossPlatform.Core.iOS) — contient les composants de redistribution principaux requis pour toute application iOS utilisant les technologies VisioForge.

Vous pouvez ajouter ces paquets via le gestionnaire de paquets NuGet de votre IDE ou en ajoutant ce qui suit à votre fichier projet (utilisez les dernières versions) :

```xml
<ItemGroup Condition="$(TargetFramework.Contains('-ios'))">
  <PackageReference Include="VisioForge.DotNet.Core" Version="2026.*" />
  <PackageReference Include="VisioForge.CrossPlatform.Core.iOS" Version="[2026.12.25]"/>
</ItemGroup>
```

Note : remplacez les numéros de version par les dernières versions disponibles.

### Vision par ordinateur avec OpenCV

Pour les blocs OpenCV (`VisioForge.Core.MediaBlocks.OpenCV`, dont `VideoStabilizationBlock`), ajoutez aussi :

- [VisioForge.CrossPlatform.OpenCV.iOS](https://www.nuget.org/packages/VisioForge.CrossPlatform.OpenCV.iOS)

Le paquet lie à votre application une bibliothèque statique contenant OpenCV, pour les appareils iOS et les simulateurs arm64, et copie dans le bundle de l'application les fichiers de cascades Haar que `CVFaceDetectBlock`, `CVFaceBlurBlock` et `CVHandDetectBlock` chargent par défaut. Le SDK enregistre le plugin au démarrage ; sans le paquet, la méthode `IsAvailable()` de chaque bloc OpenCV renvoie `false`. Dans un projet MAUI multiplateforme, gardez-le dans la condition `-ios` :

```xml
<ItemGroup Condition="$(TargetFramework.Contains('-ios'))">
  <PackageReference Include="VisioForge.CrossPlatform.OpenCV.iOS" Version="[2026.11.12.2]"/>
</ItemGroup>
```

## Permissions et entitlements requis

Les applications iOS exigent des permissions explicites pour accéder aux fonctionnalités de l'appareil telles que les caméras, les microphones et la photothèque. Configurez ces permissions dans le fichier Info.plist de votre application :

### Accès à la caméra

Toute application iOS qui utilise le SDK a besoin de cette clé, même si elle ne fait que lire des fichiers. Le runtime natif contient du code de caméra, et App Store Connect refuse un build sans cette clé avec l'erreur `ITMS-90683`. iOS n'affiche le texte à l'utilisateur que lorsque l'application ouvre la caméra :

```xml
<key>NSCameraUsageDescription</key>
<string>This app requires camera access for video recording</string>
```

### Accès au microphone

Requis pour l'enregistrement audio :

```xml
<key>NSMicrophoneUsageDescription</key>
<string>This app requires microphone access for audio recording</string>
```

### Accès à la photothèque

Requis pour enregistrer des vidéos dans la photothèque de l'appareil :

```xml
<key>NSPhotoLibraryUsageDescription</key>
<string>This app requires access to the photo library to save videos</string>
```

### Exemple de configuration Info.plist

Voici un exemple complet de fichier Info.plist avec toutes les permissions nécessaires :

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>LSRequiresIPhoneOS</key>
    <true/>
    <key>UIDeviceFamily</key>
    <array>
        <integer>1</integer>
        <integer>2</integer>
    </array>
    <key>UIRequiredDeviceCapabilities</key>
    <array>
        <string>arm64</string>
    </array>
    <key>UISupportedInterfaceOrientations</key>
    <array>
        <string>UIInterfaceOrientationPortrait</string>
        <string>UIInterfaceOrientationLandscapeLeft</string>
        <string>UIInterfaceOrientationLandscapeRight</string>
    </array>
    <key>UISupportedInterfaceOrientations~ipad</key>
    <array>
        <string>UIInterfaceOrientationPortrait</string>
        <string>UIInterfaceOrientationPortraitUpsideDown</string>
        <string>UIInterfaceOrientationLandscapeLeft</string>
        <string>UIInterfaceOrientationLandscapeRight</string>
    </array>
    <key>XSAppIconAssets</key>
    <string>Assets.xcassets/appicon.appiconset</string>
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
    <key>NSCameraUsageDescription</key>
    <string>Camera access is required for video recording</string>
    <key>NSMicrophoneUsageDescription</key>
    <string>Microphone access is required for audio recording</string>
    <key>NSPhotoLibraryUsageDescription</key>
    <string>Photo library access is required to save videos</string>
</dict>
</plist>
```

## Manifeste de confidentialité App Store

Apple demande un manifeste de confidentialité à l'application et aux SDK tiers qu'elle lie. À partir de la version qui suit 2026.12.24, `VisioForge.CrossPlatform.Core.iOS` contient un `PrivacyInfo.xcprivacy` à la racine de `GStreamerX.framework`, dans la tranche appareil comme dans la tranche simulateur. Le runtime natif lie OpenSSL, qui figure sur la liste des SDK d'Apple qui demandent un manifeste.

Apple demande aussi une signature sur certains SDK tiers, dont OpenSSL, lorsqu'ils sont ajoutés comme dépendances binaires. `GStreamerX.framework` ne porte pas de signature VisioForge : les binaires pour appareil ne sont pas signés, et les binaires pour simulateur ne portent qu'une signature ad hoc. Si App Store Connect signale `ITMS-91065` pour `GStreamerX.framework`, écrivez au support technique de VisioForge avec le texte complet du message.

Votre application a toujours besoin de son propre `PrivacyInfo.xcprivacy` à la racine de l'application. Le runtime .NET exige le fichier, la bibliothèque statique `VisioForge_VAP` est liée dans le binaire de l'application et le runtime natif appelle `statfs`, une entrée d'espace disque que le manifeste du framework ne déclare pas. Un manifeste minimal pour l'application :

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>NSPrivacyTracking</key>
    <false/>
    <key>NSPrivacyTrackingDomains</key>
    <array/>
    <key>NSPrivacyCollectedDataTypes</key>
    <array/>
    <key>NSPrivacyAccessedAPITypes</key>
    <array>
        <dict>
            <key>NSPrivacyAccessedAPIType</key>
            <string>NSPrivacyAccessedAPICategoryFileTimestamp</string>
            <key>NSPrivacyAccessedAPITypeReasons</key>
            <array>
                <string>C617.1</string>
            </array>
        </dict>
        <dict>
            <key>NSPrivacyAccessedAPIType</key>
            <string>NSPrivacyAccessedAPICategorySystemBootTime</string>
            <key>NSPrivacyAccessedAPITypeReasons</key>
            <array>
                <string>35F9.1</string>
            </array>
        </dict>
        <dict>
            <key>NSPrivacyAccessedAPIType</key>
            <string>NSPrivacyAccessedAPICategoryDiskSpace</string>
            <key>NSPrivacyAccessedAPITypeReasons</key>
            <array>
                <string>E174.1</string>
            </array>
        </dict>
    </array>
</dict>
</plist>
```

Ajoutez `3B52.1` à `NSPrivacyAccessedAPICategoryFileTimestamp` si votre application permet d'ouvrir des fichiers avec le sélecteur de documents.

Si votre application lit ou écrit `NSUserDefaults` elle-même, ou utilise `Preferences` de MAUI, déclarez aussi `NSPrivacyAccessedAPICategoryUserDefaults` avec la raison `CA92.1`.

Le runtime iOS contient aussi des références à `NSUserDefaults` (`standardUserDefaults`) et à `activeInputModes`, la liste des claviers actifs, qu'aucun code du SDK n'appelle. Le manifeste du framework ne déclare donc aucune de ces deux catégories. App Store Connect peut repérer le nom de l'API dans le binaire, ainsi un e-mail `ITMS-91053` peut nommer UserDefaults ou ActiveKeyboards. Ne déclarez la catégorie dans le manifeste de votre propre application que si l'application effectue cet accès : `NSPrivacyAccessedAPICategoryUserDefaults` avec la raison `CA92.1`, comme ci-dessus ; pour `NSPrivacyAccessedAPICategoryActiveKeyboards`, `54BD.1` exige une application avec des champs de texte dont l'interface change selon le clavier actif, et `3EC4.1` une application de clavier personnalisé. Si la référence vient uniquement de `GStreamerX`, aucune raison ne s'applique et le runtime doit retirer la référence ; veuillez contacter le support technique de VisioForge.

Ajoutez le fichier au projet comme `BundleResource` :

```xml
<ItemGroup>
  <BundleResource Include="PrivacyInfo.xcprivacy" LogicalName="PrivacyInfo.xcprivacy" />
</ItemGroup>
```

Dans une application Mac Catalyst, le manifeste de l'application se place dans le dossier `Contents/Resources` du bundle.

Si App Store Connect signale l'API d'espace disque dans un e-mail `ITMS-91053`, déclarez `NSPrivacyAccessedAPICategoryDiskSpace` avec la raison `E174.1` dans le manifeste de votre propre application, comme dans l'exemple ci-dessus.

## Gestion des permissions à l'exécution

En plus de déclarer les permissions dans votre fichier Info.plist, vous devez également les demander à l'exécution. Voici un exemple de demande des permissions caméra et microphone :

```csharp
using System.Diagnostics;
using Photos;

// Demander la permission de la caméra
private async Task RequestCameraPermissionAsync()
{
    var status = await Permissions.RequestAsync<Permissions.Camera>();
    if (status != PermissionStatus.Granted)
    {
        // Gérer le refus de permission
        Debug.WriteLine("Camera permission denied");
    }
}

// Demander la permission du microphone
private async Task RequestMicrophonePermissionAsync()
{
    var status = await Permissions.RequestAsync<Permissions.Microphone>();
    if (status != PermissionStatus.Granted)
    {
        // Gérer le refus de permission
        Debug.WriteLine("Microphone permission denied");
    }
}

// Demander la permission de la photothèque (spécifique à iOS)
private void RequestPhotoLibraryPermission()
{
    PHPhotoLibrary.RequestAuthorization(status =>
    {
        if (status == PHAuthorizationStatus.Authorized)
        {
            Debug.WriteLine("Photo library access granted");
        }
        else
        {
            Debug.WriteLine("Photo library access denied");
        }
    });
}
```

## Initialisation du SDK

Initialisez correctement le SDK VisioForge dans le cycle de vie de votre application :

```csharp
// Dans votre AppDelegate ou code de démarrage d'application
// La fenêtre créée par SceneDelegate est conservée ici
public override UIWindow? Window { get; set; }

public override bool FinishedLaunching(UIApplication app, NSDictionary options)
{
    // Initialiser le SDK VisioForge
    VisioForge.Core.VisioForgeX.InitSDK();
    
    // Votre autre code d'initialisation
    
    return true;
}

// Nettoyer à l'arrêt de l'application
public override void WillTerminate(UIApplication application)
{
    // Nettoyer les ressources du SDK VisioForge
    VisioForge.Core.VisioForgeX.DestroySDK();
    
    // Votre autre code de nettoyage
}
```

!!! warning "iOS 27 : le cycle de vie des scènes est obligatoire"
    Les applications compilées avec le SDK iOS 27 doivent adopter le cycle de vie des scènes UIKit. Sans `UIApplicationSceneManifest` dans `Info.plist`, iOS ferme l'application au lancement, avant l'affichage de toute interface. `InitSDK()` peut rester dans `FinishedLaunching`, mais la fenêtre doit être créée dans un `SceneDelegate` à partir de la `UIWindowScene` qui se connecte, et non dans `FinishedLaunching`.

Ajoutez le manifeste de scènes à `Info.plist` (l'exemple complet ci-dessus l'inclut déjà) :

```xml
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

Créez la fenêtre dans `SceneDelegate.cs` :

```csharp
[Register("SceneDelegate")]
public class SceneDelegate : UIResponder, IUIWindowSceneDelegate
{
    [Export("window")] public UIWindow? Window { get; set; }

    [Export("scene:willConnectToSession:options:")]
    public void WillConnect(UIScene scene, UISceneSession session, UISceneConnectionOptions connectionOptions)
    {
        if (scene is not UIWindowScene windowScene)
        {
            return;
        }

        // Conserver la fenêtre dans AppDelegate : une scène qui se reconnecte retrouve la même fenêtre.
        // MainViewController désigne votre propre contrôleur de vue racine.
        var app = (AppDelegate)UIApplication.SharedApplication.Delegate;
        app.Window ??= new UIWindow(windowScene) { RootViewController = new MainViewController() };
        Window = app.Window;
        Window.WindowScene = windowScene;
        Window.MakeKeyAndVisible();
    }
}
```

### Applications .NET MAUI

Dans une application MAUI, MAUI crée la fenêtre lui-même : le `SceneDelegate` natif ci-dessus n'est donc pas nécessaire. Ajoutez le même `UIApplicationSceneManifest`, avec `__MAUI_DEFAULT_SCENE_CONFIGURATION__` comme `UISceneConfigurationName` (MAUI recherche sa configuration sous ce nom), à `Platforms/iOS/Info.plist` (et à `Platforms/MacCatalyst/Info.plist` si vous ciblez Mac Catalyst), conservez l'`AppDelegate : MauiUIApplicationDelegate` du modèle et ajoutez à côté un `SceneDelegate` vide :

```csharp
// Platforms/iOS/SceneDelegate.cs, et le même fichier dans Platforms/MacCatalyst/
using Foundation;

[Register("SceneDelegate")]
public class SceneDelegate : MauiUISceneDelegate
{
}
```

Les [skills pour agents](../agent-skills/index.md) iOS (`media-player-sdk-x-ios`, `video-capture-sdk-x-ios`, `media-blocks-sdk-net-ios`) incluent un `SceneDelegate.cs` et un `Info.plist` complets.

## Bonnes pratiques d'implémentation

### Utilisation des contrôles VideoView

Le SDK VisioForge fournit un contrôle `VideoView` pour afficher du contenu vidéo. Sur iOS, `VideoView` est une sous-classe de `MTKView` accélérée par Metal qui implémente `IVideoView` directement (utilisez `VideoViewGL` si vous avez besoin de la variante héritée `UIView` basée sur OpenGL) :

```csharp
// Créer une instance VideoView — VideoView implémente IVideoView, donc aucun cast/appel d'aide n'est nécessaire
var videoView = new VisioForge.Core.UI.Apple.VideoView(new CGRect(0, 0, UIScreen.MainScreen.Bounds.Width, UIScreen.MainScreen.Bounds.Height));
View.AddSubview(videoView);

// Passez videoView lui-même là où un IVideoView est attendu
var captureCore = new VideoCaptureCoreX(videoView);
```

Vous pouvez ajouter le VideoView via un storyboard ou en code.

### Gestion des ressources

Les appareils iOS disposent de ressources limitées par rapport aux ordinateurs de bureau. Suivez ces bonnes pratiques :

1. Libérez les ressources lorsqu'elles ne sont pas utilisées
2. Utilisez des paramètres de résolution plus faibles pour le traitement en temps réel
3. Implémentez une gestion appropriée du cycle de vie dans vos ViewControllers
4. Testez sur des appareils réels, pas seulement sur des simulateurs

## Tests et débogage

### Tests sur appareil physique

Bien que le simulateur iOS puisse être utile pour les tests d'interface de base, il présente des limitations importantes pour les applications multimédias :

- Le simulateur peut avoir des problèmes de performance lors de l'encodage vidéo à hautes résolutions
- La caméra et le microphone ne sont pas disponibles dans le simulateur
- Les fonctionnalités d'accélération matérielle peuvent ne pas être disponibles ou se comporter différemment

**Testez toujours votre application multimédia sur des appareils iOS physiques avant la publication.**

### Considérations courantes de performance

Lors du déploiement d'applications multimédias sur iOS, considérez ces facteurs de performance :

1. **Résolution et fréquence d'images :** abaissez ces paramètres pour de meilleures performances sur les appareils plus anciens
2. **Sélection de l'encodeur :** utilisez des encodeurs accélérés matériellement lorsqu'ils sont disponibles
3. **Gestion de la mémoire :** implémentez une libération correcte des grands objets et surveillez l'utilisation de la mémoire
4. **Impact sur la batterie :** le traitement multimédia est gourmand en énergie ; mettez en place des mesures d'économie d'énergie

## Dépannage des problèmes courants

### Refus de permissions

Si votre application ne peut pas accéder à la caméra ou au microphone :

1. Vérifiez que toutes les permissions requises sont présentes dans votre Info.plist
2. Vérifiez que vous demandez les permissions à l'exécution avant de tenter d'utiliser le matériel
3. Vérifiez si l'utilisateur a manuellement refusé les permissions dans les Réglages iOS

### Erreurs de chargement de bibliothèques

Si vous rencontrez des erreurs lors du chargement de bibliothèques natives :

1. Vérifiez que tous les paquets NuGet requis sont correctement installés
2. Recherchez d'éventuels conflits de versions de paquets
3. Assurez-vous de cibler la bonne architecture iOS (ARM64)

## Ressources supplémentaires

- Visitez le [dépôt GitHub VisioForge](https://github.com/visioforge/.Net-SDK-s-samples) pour des exemples de code et des projets d'exemple
- Parcourez la [documentation de l'API VisioForge](https://api.visioforge.org/dotnet/api/index.html) pour une référence complète du SDK

---
En suivant ce guide de déploiement, vous devriez être en mesure de créer, configurer et déployer avec succès des applications propulsées par VisioForge sur des appareils iOS. Pour des questions spécifiques ou des besoins de configuration avancée, veuillez contacter le support technique de VisioForge.
