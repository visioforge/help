---
title: Installer les SDK VisioForge .NET dans MAUI via NuGet
description: Ajoutez capture, lecture et édition vidéo dans des applis .NET MAUI. Configuration NuGet pour Windows, Android, iOS et macOS avec les contrôles VideoView.
tags:
  - Video Capture SDK
  - Media Player SDK
  - Media Blocks SDK
  - Video Edit SDK
  - .NET
  - C++
  - MediaPlayerCoreX
  - Windows
  - macOS
  - Android
  - iOS
  - MAUI
  - Playback
  - C#
  - NuGet
primary_api_classes:
  - VideoView
  - MediaPlayerCoreX

---

# Intégrer les SDK VisioForge à des applications .NET MAUI

## Vue d'ensemble

.NET Multi-platform App UI (MAUI) permet aux développeurs de créer des applications multiplateformes pour mobile et bureau à partir d'une seule base de code. VisioForge propose une prise en charge complète des applications MAUI via le paquet NuGet `VisioForge.DotNet.Core.UI.MAUI` (espace de noms : `VisioForge.Core.UI.MAUI`), qui contient des contrôles d'interface utilisateur spécialement conçus pour la plateforme .NET MAUI.

Nos SDK apportent de puissantes capacités multimédias sur toutes les plateformes prises en charge par MAUI :

[Video Capture SDK .NET](https://www.visioforge.com/video-capture-sdk-net){ .md-button .md-button--primary target="_blank" } [Video Edit SDK .NET](https://www.visioforge.com/video-edit-sdk-net){ .md-button .md-button--primary target="_blank" } [Media Blocks SDK .NET](https://www.visioforge.com/media-blocks-sdk-net){ .md-button .md-button--primary target="_blank" } [Media Player SDK .NET](https://www.visioforge.com/media-player-sdk-net){ .md-button .md-button--primary target="_blank" }

!!! tip "Vous cherchez un tutoriel concret ?"
    Une fois les paquets installés, suivez le [Guide du lecteur vidéo .NET MAUI](../mediaplayer/guides/maui-player.md) — une implémentation complète de `VideoView` + `MediaPlayerCoreX` avec sélecteur de fichiers, recherche et volume, qui fonctionne sur iOS, Android, macOS et Windows à partir d'une seule base de code.

## Prise en main

### Installation

Pour commencer à utiliser VisioForge avec votre projet MAUI, installez les paquets NuGet requis :

1. Le paquet SDK correspondant au produit utilisé - l'un des suivants :
   - `VisioForge.DotNet.VideoCapture` - capture caméra, écran et caméra IP (`VideoCaptureCoreX`)
   - `VisioForge.DotNet.MediaPlayer` - lecture de fichiers et de flux réseau (`MediaPlayerCoreX`)
   - `VisioForge.DotNet.VideoEdit` - montage sur timeline et rendu (`VideoEditCoreX`)
   - `VisioForge.DotNet.MediaBlocks` - pipelines personnalisés (`MediaBlocksPipeline`)
2. Le paquet d'interface utilisateur principal : `VisioForge.DotNet.Core.UI.MAUI` - le contrôle `VideoView`
3. Le redistribuable spécifique à la plateforme (détaillé dans les sections par plateforme ci-dessous)

```xml
<ItemGroup>
  <!-- Remplacez par le paquet SDK utilisé par votre application. -->
  <PackageReference Include="VisioForge.DotNet.MediaPlayer" Version="2026.*" />
  <PackageReference Include="VisioForge.DotNet.Core.UI.MAUI" Version="2026.*" />
</ItemGroup>
```

`VisioForge.DotNet.Core.UI.MAUI` ne fournit que le contrôle `VideoView`. À lui seul, il ne peut
pas compiler `VideoCaptureCoreX`, `MediaPlayerCoreX` ni `VideoEditCoreX` - c'est le paquet SDK
ci-dessus qui les apporte.

### Initialisation du SDK

Une initialisation correcte est essentielle pour que les SDK VisioForge fonctionnent correctement au sein de votre application MAUI. Ce processus doit être effectué dans votre fichier `MauiProgram.cs`.

```csharp
using SkiaSharp.Views.Maui.Controls.Hosting;
using VisioForge.Core.UI.MAUI;

public static class MauiProgram
{
    public static MauiApp CreateMauiApp()
    {
        var builder = MauiApp.CreateBuilder();
        builder
          .UseMauiApp<App>()
          // Initialiser le paquet SkiaSharp en ajoutant la ligne de code ci-dessous
          .UseSkiaSharp()
          // Initialiser le paquet VisioForge MAUI en ajoutant la ligne de code ci-dessous
          .ConfigureMauiHandlers(handlers => handlers.AddVisioForgeHandlers())
          // Après avoir initialisé le paquet VisioForge MAUI, vous pouvez éventuellement ajouter des polices supplémentaires
          .ConfigureFonts(fonts =>
          {
              fonts.AddFont("OpenSans-Regular.ttf", "OpenSansRegular");
              fonts.AddFont("OpenSans-Semibold.ttf", "OpenSansSemibold");
          });

        // Continuez à initialiser votre application .NET MAUI ici
        return builder.Build();
    }
}
```

`AddVisioForgeHandlers` enregistre le handler du `VideoView`. Il ne charge pas le stack natif -
c'est un appel distinct, qui doit s'exécuter avant la construction du premier
`VideoCaptureCoreX`, `MediaPlayerCoreX`, `VideoEditCoreX` ou `MediaBlocksPipeline`. Sans lui, le
constructeur lève une `DllNotFoundException` sur une machine vierge :

```csharp
using VisioForge.Core;

// Initialisation asynchrone (recommandée - le premier appel construit le registre GStreamer
// et peut prendre plusieurs centaines de millisecondes, ce qui figerait le thread UI).
await VisioForgeX.InitSDKAsync();

// Ou initialisation synchrone.
VisioForgeX.InitSDK();
```

Libérez le SDK à la fermeture de la page ou de l'application :

```csharp
VisioForgeX.DestroySDK();
```

## Utiliser les contrôles VisioForge en XAML

Le contrôle `VideoView` est l'interface principale pour afficher du contenu vidéo dans votre application MAUI. Pour utiliser les contrôles VisioForge dans vos fichiers XAML :

1. Ajoutez l'espace de noms VisioForge à votre fichier XAML :

```xaml
xmlns:vf="clr-namespace:VisioForge.Core.UI.MAUI;assembly=VisioForge.Core.UI.MAUI"
```

2. Ajoutez le contrôle VideoView à votre disposition :

```xaml
<vf:VideoView Grid.Row="0"               
                HorizontalOptions="FillAndExpand"
                VerticalOptions="FillAndExpand"
                x:Name="videoView"
                Background="Black"/>
```

Le contrôle VideoView s'adapte aux capacités de rendu natives de chaque plateforme tout en exposant une API cohérente pour votre code applicatif.

### Attendre le VideoView avant de démarrer

`videoView.GetVideoView()` renvoie `null` tant que MAUI n'a pas créé le handler de la vue, et sur Android et iOS c'est encore possible dans l'événement `Appearing` de la page. Un pipeline construit avec ce `null` n'affiche aucune vidéo : il journalise un avertissement indiquant que le moteur de rendu n'a pas de vue vidéo ou, si le GStreamer de l'application n'inclut pas `glimagesink`, ne démarre pas et signale une erreur qui le précise. Utilisez plutôt `await GetVideoViewAsync()` : la méthode renvoie la vue immédiatement si elle est prête, sinon dès qu'elle l'est.

```csharp
protected override async void OnAppearing()
{
    base.OnAppearing();

    var vv = await videoView.GetVideoViewAsync();
    _pipeline = new MediaBlocksPipeline();
    var renderer = new VideoRendererBlock(_pipeline, vv);
    // ...connect a source to renderer.Input, then await _pipeline.StartAsync()
}
```

## Configuration spécifique à la plateforme

Sur iOS et Mac Catalyst, ne définissez pas `PublishTrimmed` : le SDK .NET décide lui-même quand ces cibles sont trimmées, et un projet qui cible `net11.0-ios` ou `net11.0-maccatalyst` ne compile pas si la propriété est définie (sauf si `PublishAot` est activé) ; contrôlez le trimming avec `MtouchLink` à la place. Si vous l'avez ajoutée en suivant une version précédente de cette page, supprimez-la.

### Implémentation Android

Android nécessite des étapes de configuration supplémentaires pour fonctionner correctement :

#### 1. Ajouter la bibliothèque de bindings Java

Le SDK VisioForge s'appuie sur des fonctionnalités natives d'Android qui requièrent une bibliothèque personnalisée de bindings Java :

1. Clonez la bibliothèque de bindings depuis notre [dépôt GitHub](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/AndroidDependency)
2. Utilisez `VisioForge.Core.Android.X10.csproj` de ce dossier. Il cible `net10.0-android`, et une application `net11.0-android` peut aussi le référencer.
3. Ajoutez la référence à votre fichier projet :

```xml
<ItemGroup Condition="$(TargetFramework.Contains('-android'))">
  <ProjectReference Include="..\..\..\AndroidDependency\VisioForge.Core.Android.X10.csproj" />
</ItemGroup>
```

#### 2. Ajouter le paquet redistribuable Android

Incluez le paquet redistribuable spécifique à Android :

```xml
<ItemGroup Condition="$(TargetFramework.Contains('-android'))">
  <PackageReference Include="VisioForge.CrossPlatform.Core.Android" Version="2026.*" />
</ItemGroup>
```

#### 3. Permissions Android

Veillez à ce que votre AndroidManifest.xml inclue les permissions nécessaires pour accéder à la caméra, au microphone et au stockage selon les fonctionnalités de votre application. Les permissions couramment requises sont :

- `android.permission.CAMERA`
- `android.permission.RECORD_AUDIO`
- `android.permission.READ_EXTERNAL_STORAGE`
- `android.permission.WRITE_EXTERNAL_STORAGE`

### Configuration iOS

L'intégration iOS demande moins d'étapes mais comporte quelques considérations importantes :

#### 1. Ajouter le redistribuable iOS

Ajoutez le paquet spécifique à iOS à votre projet :

```xml
<ItemGroup Condition="$(TargetFramework.Contains('-ios'))">
  <!-- La version du redistribuable iOS est volontairement en retard sur celle du SDK - elle suit
       le rythme de reconstruction de GStreamer-iOS, pas celui du wrapper. Ne l'alignez pas sur
       VisioForge.DotNet.* ; il n'existe pas de version 2026.x sur nuget.org. -->
  <PackageReference Include="VisioForge.CrossPlatform.Core.iOS" Version="[2026.12.25]"/>
</ItemGroup>
```

#### 2. Notes importantes pour le développement iOS

- **Version minimale d'iOS** : définissez `<SupportedOSPlatformVersion Condition="$([MSBuild]::GetTargetPlatformIdentifier('$(TargetFramework)')) == 'ios'">18.0</SupportedOSPlatformVersion>` dans le projet. Les bibliothèques natives iOS sont compilées pour iOS 18.0, et le modèle MAUI utilise 15.0 par défaut.
- **Interpréteur pour XAML (`net10.0-ios` et frameworks cibles antérieurs)** : définissez `<UseInterpreter Condition="$([MSBuild]::GetTargetPlatformIdentifier('$(TargetFramework)')) == 'ios'">true</UseInterpreter>` dans le projet. Sans elle, l'application peut s'arrêter au démarrage avec une erreur JIT `aot-only mode` dans le code XAML. Cela dépend du framework cible, pas du SDK installé : une application `net11.0-ios` s'exécute sur CoreCLR, où le SDK avertit que la propriété n'a aucun effet ; supprimez-la dans ce cas.
- **Utilisez des appareils physiques** : le SDK requiert des tests sur des appareils iOS physiques plutôt que sur des simulateurs pour bénéficier de toutes les fonctionnalités.
- **Descriptions de confidentialité** : ajoutez les chaînes de description d'usage nécessaires dans votre fichier Info.plist pour l'accès à la caméra et au microphone :
  - `NSCameraUsageDescription`
  - `NSMicrophoneUsageDescription`
  - `NSLocalNetworkUsageDescription` — requis pour joindre un serveur ou un appareil sur le réseau local. Sans cette clé, iOS 14+ bloque silencieusement le trafic LAN (pas de demande, pas d'erreur).

### Configuration macOS

Pour les applications macOS Catalyst :

#### 1. Accès au réseau local

Si votre application se connecte à un serveur ou à un appareil du réseau local, ajoutez
`NSLocalNetworkUsageDescription` à l'`Info.plist` de Mac Catalyst. Sans cette clé, iOS et
Mac Catalyst peuvent bloquer silencieusement le trafic du réseau local sans afficher de demande d'autorisation.

#### 2. Configurer les identifiants de runtime

Les applications Mac Catalyst s'exécutent uniquement sur les Mac Apple Silicon (2026.12.3 est la dernière version pour les Mac Intel) : compilez donc pour `maccatalyst-arm64` :

```xml
<PropertyGroup Condition="$([MSBuild]::IsOSPlatform('osx')) AND '$([System.Runtime.InteropServices.RuntimeInformation]::OSArchitecture)' == 'Arm64' AND $(TargetFramework.Contains('-maccatalyst'))">
  <RuntimeIdentifier>maccatalyst-arm64</RuntimeIdentifier>
</PropertyGroup>
```

#### 3. Interpréteur pour XAML

Pour `net10.0-maccatalyst` et les frameworks cibles antérieurs, activez l'interpréteur pour la même raison que sur iOS (voir les notes iOS ci-dessus). Omettez-le pour `net11.0-maccatalyst` :

```xml
<PropertyGroup>
  <UseInterpreter Condition="$([MSBuild]::GetTargetPlatformIdentifier('$(TargetFramework)')) == 'maccatalyst'">true</UseInterpreter>
</PropertyGroup>
```

#### 4. Ajouter le redistribuable macOS

Ajoutez le paquet redistribuable macOS - celui que les applications macOS utilisent. Il contient les bibliothèques natives dont Mac Catalyst a besoin :

```xml
<!-- Custom NuGet package and target code for maccatalyst to copy NuGet redist files to app file -->
<ItemGroup Condition="$(TargetFramework.Contains('-maccatalyst'))">
  <PackageReference Include="VisioForge.CrossPlatform.Core.macOS" Version="[2026.12.24]" />
</ItemGroup>
```

#### 5. Copier les bibliothèques natives dans le bundle de l'application

Mac Catalyst ne copie pas ces bibliothèques natives dans le bundle `.app` de lui-même. Ajoutez cette cible : elle s'exécute une fois le bundle créé et avant la signature du code, et copie chaque `.dylib` et `.so` dans `Contents/MonoBundle`, où le SDK les recherche. Sans elle, l'application se compile et se lance, mais le premier appel au SDK lève `DllNotFoundException` :

```xml
<Target Name="CopyNativeLibrariesToMonoBundle" AfterTargets="BeforeCodeSign" Condition="$(TargetFramework.Contains('-maccatalyst'))">
  <Message Text="Starting CopyNativeLibrariesToMonoBundle target..." Importance="High" />
  <Error Condition="'$(AppBundleDir)' == ''" Text="AppBundleDir is empty: the Mac Catalyst app bundle was not created; not copying the native libraries." />
  <PropertyGroup>
    <MonoBundleDir>$(AppBundleDir)/Contents/MonoBundle</MonoBundleDir>
  </PropertyGroup>
  <Message Text="AppBundleDir: $(AppBundleDir)" Importance="High" />
  <Message Text="MonoBundleDir: $(MonoBundleDir)" Importance="High" />
  <MakeDir Directories="$(MonoBundleDir)" Condition="!Exists('$(MonoBundleDir)')" />
  <Copy SourceFiles="@(None-&gt;'%(FullPath)')" DestinationFolder="$(MonoBundleDir)" Condition="'%(Extension)' == '.dylib' Or '%(Extension)' == '.so'">
    <Output TaskParameter="CopiedFiles" ItemName="CopiedNativeFiles" />
  </Copy>
  <Message Text="Copied native files:" Importance="High" Condition="@(CopiedNativeFiles) != ''" />
  <Message Text=" - %(CopiedNativeFiles.Identity)" Importance="High" Condition="@(CopiedNativeFiles) != ''" />
  <Message Text="Finished CopyNativeLibrariesToMonoBundle target." Importance="High" />
</Target>
```

Après une compilation, vérifiez le dossier `Contents/MonoBundle` dans le `.app` : il doit contenir les fichiers `.dylib`. La compilation par défaut masque les messages de la cible - le journaliseur de terminal de .NET 9 et versions ultérieures ne les affiche pas -, donc pour voir la liste des copies, compilez avec `dotnet build -v:d -tl:off` ou passez `-bl` et ouvrez le `.binlog` dans MSBuild Structured Log Viewer ; la cible affiche alors `AppBundleDir:` et chaque fichier copié sous `Copied native files:`. Si le dossier ne contient aucune bibliothèque native, celles-ci n'ont pas atteint le bundle.

Pour des informations plus détaillées sur le déploiement macOS, consultez notre page de documentation [macOS](../deployment-x/macOS.md).

### Configuration Windows

Pour les applications Windows, vous devez inclure plusieurs paquets redistribuables :

#### 1. Ajouter les redistribuables Windows de base

Incluez les paquets Windows principaux :

```xml
<ItemGroup Condition="$(TargetFramework.Contains('-windows'))">
  <PackageReference Include="VisioForge.CrossPlatform.Core.Windows.x64" Version="2026.*" />
</ItemGroup>
```

#### 2. Ajouter la prise en charge étendue des codecs (optionnel mais recommandé)

Pour une prise en charge étendue des formats multimédias, incluez le paquet libAV (FFMPEG) :

```xml
<ItemGroup Condition="$(TargetFramework.Contains('-windows'))">
  <PackageReference Include="VisioForge.CrossPlatform.Libav.Windows.x64" Version="2026.*" />
</ItemGroup>
```

### Optimisation des performances

Pour des performances optimales sur toutes les plateformes :

1. Utilisez l'accélération matérielle lorsqu'elle est disponible
2. Adaptez la résolution vidéo en fonction des capacités de l'appareil cible
3. Tenez compte des contraintes mémoire des appareils mobiles lors du traitement de fichiers multimédias volumineux

## Résolution des problèmes courants

- **Affichage vidéo vide** : assurez-vous que les permissions appropriées sont accordées sur les plateformes mobiles
- **Codecs manquants** : vérifiez que tous les paquets redistribuables spécifiques à la plateforme sont correctement installés
- **Problèmes de performance** : vérifiez que l'accélération matérielle est activée lorsqu'elle est disponible
- **Erreurs de déploiement** : confirmez que les identifiants de runtime sont correctement spécifiés pour la plateforme cible

## Conclusion

Le SDK VisioForge fournit une solution complète pour ajouter de puissantes capacités multimédias à vos applications .NET MAUI. En suivant les instructions de configuration spécifiques à chaque plateforme et les bonnes pratiques décrites dans ce guide, vous pourrez créer des applications multiplateformes riches avec des fonctions vidéo et audio avancées.

Pour des exemples supplémentaires et du code d'exemple, consultez notre [dépôt GitHub](https://github.com/visioforge/.Net-SDK-s-samples).

## Étapes suivantes

- [Guide du lecteur vidéo .NET MAUI](../mediaplayer/guides/maui-player.md) — tutoriel `VideoView` complet avec recherche, volume et sélecteur de fichiers
- [Guide du lecteur Avalonia](../mediaplayer/guides/avalonia-player.md) — alternative multiplateforme orientée bureau (inclut Linux)
- [Guide du lecteur Android](../mediaplayer/guides/android-player.md) — détails de déploiement spécifiques à Android
