---
title: Déployer VisioForge .NET sur macOS — Intel et Apple Silicon
description: Déployez VisioForge .NET sur macOS — paquets NuGet, intégration NSView, publication App Store, bibliothèques natives Apple Silicon (ARM64).
tags:
  - Video Capture SDK
  - Media Player SDK
  - Media Blocks SDK
  - Video Edit SDK
  - .NET
  - macOS
  - MAUI
  - GStreamer
  - C#
  - NuGet
  - Entitlements
primary_api_classes:
  - VideoView
  - VideoViewGL

---

# Guide de déploiement Apple macOS

[Video Capture SDK .NET](https://www.visioforge.com/video-capture-sdk-net){ .md-button .md-button--primary target="_blank" } [Video Edit SDK .NET](https://www.visioforge.com/video-edit-sdk-net){ .md-button .md-button--primary target="_blank" } [Media Player SDK .NET](https://www.visioforge.com/media-player-sdk-net){ .md-button .md-button--primary target="_blank" } [Media Blocks SDK .NET](https://www.visioforge.com/media-blocks-sdk-net){ .md-button .md-button--primary target="_blank" }

## Introduction

Les puissants SDK .NET de VisioForge fournissent des capacités complètes de traitement multimédia pour les développeurs macOS. Que vous créiez des applications de capture vidéo, des lecteurs multimédias, des éditeurs vidéo ou des pipelines de traitement multimédia complexes, nos SDK offrent les outils dont vous avez besoin pour livrer des solutions de haute qualité sur les plateformes Apple.

Le SDK VisioForge fournit une prise en charge complète du développement d'applications macOS avec les technologies .NET. Vous pouvez tirer parti de ce SDK pour créer des applications robustes de traitement multimédia qui s'exécutent nativement sur macOS sur Apple Silicon (ARM64).

Ce guide couvre tout ce que vous devez savoir pour configurer, paramétrer et déployer des applications pour les environnements macOS et MacCatalyst à l'aide du SDK VisioForge. Que vous créiez des applications macOS traditionnelles ou des solutions multiplateformes utilisant des frameworks comme MAUI ou Avalonia, ce document vous aidera à naviguer dans le processus d'installation et de déploiement.

## Configuration requise

Avant de commencer le processus d'installation et de déploiement, assurez-vous que votre environnement de développement satisfait aux exigences suivantes :

### Exigences matérielles

- Ordinateur Mac avec Apple Silicon (ARM64) ; 2026.12.3 est la dernière version pour les Mac Intel (x64)
- Minimum 8 Go de RAM (16 Go recommandés pour le traitement vidéo)
- Espace disque suffisant pour les outils de développement et les ressources de l'application

### Exigences logicielles

- macOS 12 (Monterey) ou ultérieur (dernière version recommandée)
  - macOS Monterey (12.x)
  - macOS Ventura (13.x)
  - macOS Sonoma (14.x)
  - Versions ultérieures de macOS (avec mises à jour continues)
- Xcode 12 ou ultérieur avec les Command Line Tools installés
- SDK .NET 6.0 ou ultérieur
- Visual Studio for Mac ou JetBrains Rider (IDE recommandés)

Pour installer les Command Line Tools de Xcode, exécutez la commande suivante dans le Terminal :

```bash
xcode-select --install
```

## Prise en charge des architectures

Le SDK VisioForge pour macOS s'exécute uniquement sur Apple Silicon (ARM64). Ses paquets natifs ne fournissent que des binaires ARM64, pour les applications macOS et Mac Catalyst.

### Prise en charge Intel (x64)

- Les versions actuelles ne s'exécutent pas sur les ordinateurs Mac à base Intel
- **2026.12.3 est la dernière version qui s'exécute sur les Mac Intel.** Une application qui doit encore s'y exécuter garde les paquets du SDK en 2026.12.3 et fixe les paquets natifs, avec des versions exactes (`[...]`), sur leurs dernières versions universelles : `VisioForge.CrossPlatform.Core.macOS` 2026.11.30, `Core.macOS.Adds` 2026.11.29, `OpenCV.macOS` 2026.11.12.2, `AWS.macOS` 2026.12.2, `Core.iOS` 2026.11.26 et `VisioForge.DotNet.Core.Redist.VideoFingerprinting` 2026.11.17
- Une build x64 d'une application ne peut pas charger les bibliothèques natives ARM64, ni sous Rosetta 2 ni autrement

### Prise en charge Apple Silicon (ARM64)

- Prise en charge native des puces M1, M2 et plus récentes Apple Silicon
- Bibliothèques natives ARM64 optimisées pour des performances maximales
- Accélération matérielle exploitant le Neural Engine d'Apple lorsque cela est applicable

### Identificateurs de runtime

Compilez pour `osx-arm64` (Mac Catalyst : `maccatalyst-arm64`). Une build Release d'une application `net*-macos` produit par défaut les deux architectures, et sa moitié x64 n'aurait pas de bibliothèques natives : renseignez donc l'identificateur explicitement :

```xml
<PropertyGroup>
  <RuntimeIdentifiers>osx-arm64</RuntimeIdentifiers>
  <UseHardenedRuntime>true</UseHardenedRuntime>
</PropertyGroup>
```

Les projets `Microsoft.NET.Sdk.Web` (Blazor Server et les autres hôtes ASP.NET Core) ne peuvent pas utiliser cette recette. Sous macOS, une build Release produit un `.app` universel par défaut, et le manifeste des static web assets d'un projet web n'est alors écrit que par identificateur de runtime, alors que la build qui le lit le cherche dans le dossier commun : `dotnet build -c Release` échoue avec `Manifest file at 'obj/Release/net10.0-macos/staticwebassets.build.json' not found`, et définir `RuntimeIdentifiers` explicitement casse aussi Debug de la même manière. Fixez plutôt un seul identificateur de runtime — un hôte du SDK Web a aussi besoin de son propre identificateur de bundle et ne doit pas utiliser le server GC :

```xml
<PropertyGroup>
  <ApplicationId>com.example.myapp</ApplicationId>
  <ServerGarbageCollection>false</ServerGarbageCollection>
  <RuntimeIdentifier Condition="$([MSBuild]::IsOsPlatform('OSX')) and '$(RuntimeIdentifier)' == ''">$(NETCoreSdkRuntimeIdentifier)</RuntimeIdentifier>
</PropertyGroup>
```

`dotnet publish -c Release -r osx-arm64` produit alors le bundle. Si le projet conserve en plus le `RuntimeIdentifiers` au pluriel, la build repasse en multi-RID.

## Technologies fondamentales

Les SDK .NET VisioForge s'appuient sur plusieurs technologies clés pour offrir des capacités multimédias performantes sur macOS :

### Intégration GStreamer

Tous les SDK VisioForge utilisent GStreamer comme framework sous-jacent pour la lecture et l'encodage audio/vidéo. GStreamer offre :

- Traitement multimédia accéléré matériellement
- Large compatibilité avec les formats
- Pipeline de lecture optimisé
- Capacités d'encodage efficaces

Les composants GStreamer sont installés automatiquement par nos paquets redistribuables, ce qui élimine la nécessité d'une configuration manuelle.

## Installation et déploiement des paquets NuGet

La principale méthode de déploiement des composants du SDK VisioForge sur des applications macOS passe par des paquets NuGet. Ces paquets incluent toutes les bibliothèques managées et non managées requises pour votre application.

### Paquets NuGet essentiels

Pour les applications macOS natives, ajoutez ces paquets de base :

1. **Paquet SDK principal** (selon vos besoins) :
   - `VisioForge.DotNet.VideoCapture` pour les applications de capture par caméra
   - `VisioForge.DotNet.VideoEdit` pour les applications d'édition vidéo
   - `VisioForge.DotNet.MediaPlayer` pour les applications de lecture multimédia
   - `VisioForge.DotNet.MediaBlocks` pour les pipelines avancés de traitement multimédia

2. **Paquet UI** :
   - `VisioForge.DotNet.Core` inclut les contrôles UI spécifiques à Apple

3. **Redistribuable de plateforme** :
   - `VisioForge.CrossPlatform.Core.macOS` pour les bibliothèques natives et les dépendances
   - `VisioForge.CrossPlatform.Core.macOS.Adds` pour des plugins GStreamer supplémentaires comme SRT et WebRTC, lorsque votre application les utilise

### Applications macOS

Pour les applications macOS standard ciblant le framework `netX.0-macos` (où X représente la version de .NET), utilisez le paquet NuGet suivant :

- [VisioForge.CrossPlatform.Core.macOS](https://www.nuget.org/packages/VisioForge.CrossPlatform.Core.macOS)

Ce paquet contient :

- Bibliothèques natives pour le traitement multimédia
- Composants GStreamer pour la lecture et l'encodage multimédias
- Assemblies d'interface pour l'intégration .NET
- Binaires ARM64

### Vision par ordinateur avec OpenCV

Pour les applications nécessitant du traitement d'image et de la vision par ordinateur avancés, ajoutez :

- [VisioForge.CrossPlatform.OpenCV.macOS](https://www.nuget.org/packages/VisioForge.CrossPlatform.OpenCV.macOS)

Le paquet fournit un unique plugin GStreamer ARM64 avec OpenCV lié statiquement, donc aucune bibliothèque OpenCV supplémentaire à déployer, ainsi que les fichiers de cascades de Haar que `CVFaceDetectBlock`, `CVFaceBlurBlock` et `CVHandDetectBlock` chargent par défaut. Il fournit les Media Blocks de l'espace de noms `VisioForge.Core.MediaBlocks.OpenCV` :

- Transformation d'image : `CVDewarpBlock`, `CVDilateBlock`, `CVErodeBlock`
- Détection de contours et de caractéristiques : `CVEdgeDetectBlock`, `CVLaplaceBlock`, `CVSobelBlock`
- Traitement du visage : `CVFaceBlurBlock`, `CVFaceDetectBlock`
- Détection de mouvement : `CVMotionCellsBlock`
- Reconnaissance d'objets : `CVTemplateMatchBlock`, `CVHandDetectBlock`
- Amélioration d'image : `CVEqualizeHistogramBlock`, `CVSmoothBlock`
- Suivi et incrustation : `CVTrackerBlock`, `CVTextOverlayBlock`
- Stabilisation : `VideoStabilizationBlock`

### Prise en main des projets macOS natifs

Pour commencer à développer des applications macOS natives avec les SDK VisioForge :

1. **Créez un nouveau projet macOS** dans l'IDE de votre choix (Visual Studio for Mac ou JetBrains Rider)
2. **Ajoutez les paquets NuGet requis** (comme indiqué ci-dessus)
3. **Configurez les paramètres du projet** pour votre architecture cible

## Applications MacCatalyst et MAUI

### Développement multiplateforme avec .NET MAUI

.NET Multi-platform App UI (MAUI) permet de développer des applications qui s'exécutent de manière transparente sur macOS, iOS, Android et Windows à partir d'un code source unique. VisioForge fournit une prise en charge complète du développement MAUI grâce à des paquets et contrôles spécialisés.

Pour les applications MacCatalyst (y compris les projets MAUI) ciblant le framework `netX.0-maccatalyst`, utilisez :

- [VisioForge.CrossPlatform.Core.macOS](https://www.nuget.org/packages/VisioForge.CrossPlatform.Core.macOS)

C'est le même paquet que pour les applications macOS : à partir de 2026.11.13, il sert aussi Mac Catalyst (de même que `VisioForge.CrossPlatform.Core.macOS.Adds`). Les anciens paquets `VisioForge.CrossPlatform.Core.macCatalyst` et `.macCatalyst.Adds` ne sont plus publiés ; remplacez-les par les paquets macOS.

Pour les blocs OpenCV (`VisioForge.Core.MediaBlocks.OpenCV`, dont `VideoStabilizationBlock`), ajoutez aussi [VisioForge.CrossPlatform.OpenCV.macOS](https://www.nuget.org/packages/VisioForge.CrossPlatform.OpenCV.macOS), le même paquet que pour macOS : son plugin fonctionne tel quel sous Mac Catalyst. Dans un projet MAUI multi-cibles, gardez-le dans la condition `-maccatalyst`, comme dans l'extrait ci-dessous, afin qu'il ne soit pas copié dans les builds iOS et Android.

### Configuration des paquets MAUI

Pour les projets MAUI ciblant macOS (via MacCatalyst), ajoutez ces paquets :

```xml
<ItemGroup Condition="$(TargetFramework.Contains('-maccatalyst'))">
  <PackageReference Include="VisioForge.CrossPlatform.Core.macOS" Version="[2026.11.30]"/>
  <PackageReference Include="VisioForge.DotNet.Core.UI.MAUI" Version="[2026.12.3]"/>
  <!-- Uniquement pour les blocs OpenCV -->
  <PackageReference Include="VisioForge.CrossPlatform.OpenCV.macOS" Version="[2026.11.12.2]"/>
</ItemGroup>
```

### Configuration d'un projet MAUI

1. **Initialisez le SDK dans MauiProgram.cs** :

```csharp
builder
  .UseMauiApp<App>()
  .UseSkiaSharp()
  .ConfigureMauiHandlers(handlers => handlers.AddVisioForgeHandlers());
```

2. **Ajoutez le contrôle VideoView en XAML** :

```xml
xmlns:vf="clr-namespace:VisioForge.Core.UI.MAUI;assembly=VisioForge.Core.UI.MAUI"

<vf:VideoView Grid.Row="0"
              HorizontalOptions="FillAndExpand"
              VerticalOptions="FillAndExpand"
              x:Name="videoView"
              Background="Black"/>
```

Les applications MacCatalyst nécessitent une configuration supplémentaire pour s'assurer que les bibliothèques natives sont correctement incluses dans le bundle de l'application. Ajoutez la cible de build personnalisée suivante à votre fichier projet :

```xml
<Target Name="CopyNativeLibrariesToMonoBundle" AfterTargets="BeforeCodeSign" Condition="$(TargetFramework.Contains('-maccatalyst'))">
    <Message Text="Starting CopyNativeLibrariesToMonoBundle target..." Importance="High"/>

    <Error Condition="'$(AppBundleDir)' == ''" Text="AppBundleDir is empty: the Mac Catalyst app bundle was not created; not copying the native libraries." />
    <PropertyGroup>
        <MonoBundleDir>$(AppBundleDir)/Contents/MonoBundle</MonoBundleDir>
    </PropertyGroup>

    <Message Text="AppBundleDir: $(AppBundleDir)" Importance="High"/>
    <Message Text="MonoBundleDir: $(MonoBundleDir)" Importance="High"/>

    <MakeDir Directories="$(MonoBundleDir)" Condition="!Exists('$(MonoBundleDir)')"/>

    <Copy SourceFiles="@(None-&gt;'%(FullPath)')" DestinationFolder="$(MonoBundleDir)" Condition="'%(Extension)' == '.dylib' Or '%(Extension)' == '.so'">
        <Output TaskParameter="CopiedFiles" ItemName="CopiedNativeFiles"/>
    </Copy>

    <Message Text="Copied native files:" Importance="High" Condition="@(CopiedNativeFiles) != ''"/>
    <Message Text=" - %(CopiedNativeFiles.Identity)" Importance="High" Condition="@(CopiedNativeFiles) != ''"/>

    <Message Text="Finished CopyNativeLibrariesToMonoBundle target." Importance="High"/>
</Target>
```

Cette cible accomplit plusieurs tâches cruciales :

1. Identifie le répertoire du bundle d'application
2. Crée le répertoire MonoBundle s'il n'existe pas
3. Copie toutes les bibliothèques natives `.dylib` et `.so` vers le répertoire MonoBundle
4. Émet des informations de diagnostic à des fins de dépannage

Pour les détails complets sur l'intégration MAUI, consultez notre page dédiée [MAUI](../install/maui.md).

## Options de framework UI

Le SDK VisioForge prend en charge plusieurs frameworks UI pour le développement macOS :

### UI macOS native

Pour les applications macOS traditionnelles, le SDK fournit des contrôles `VideoViewGL` qui s'intègrent au framework AppKit natif. Ces contrôles offrent un rendu vidéo hautes performances à l'aide d'OpenGL.

### MAUI

Pour les applications MAUI multiplateformes, utilisez le paquet [VisioForge.DotNet.Core.UI.MAUI](https://www.nuget.org/packages/VisioForge.DotNet.Core.UI.MAUI), qui fournit des vues vidéo compatibles MAUI.

### Avalonia

Pour les applications Avalonia UI, le paquet [VisioForge.DotNet.Core.UI.Avalonia](https://www.nuget.org/packages/VisioForge.DotNet.Core.UI.Avalonia) offre des contrôles vidéo compatibles Avalonia.

## Configuration de l'environnement de développement

### Intégration JetBrains Rider

JetBrains Rider offre une excellente expérience de développement pour les applications macOS et iOS utilisant les SDK VisioForge :

1. Créez un nouveau projet dans Rider ciblant macOS ou iOS
2. Ajoutez les paquets NuGet requis via le gestionnaire de paquets
3. Configurez les paramètres du projet pour votre plateforme cible
4. Ajoutez les contrôles UI et implémentez les fonctionnalités du SDK

Pour des instructions détaillées sur la configuration de Rider, consultez notre [guide d'intégration Rider](../install/rider.md).

### Configuration de Visual Studio for Mac

Malgré son retrait, Visual Studio for Mac fonctionne encore pour développer des applications macOS et iOS avec les SDK VisioForge :

1. Créez un nouveau projet dans Visual Studio for Mac
2. Ajoutez des paquets NuGet via le gestionnaire de paquets NuGet
3. Configurez les paramètres de build nécessaires
4. Ajoutez les contrôles UI à l'interface de votre application

Pour des instructions détaillées sur Visual Studio for Mac, consultez notre [guide Visual Studio for Mac](../install/visual-studio-mac.md).

## Initialisation et nettoyage du SDK

Les moteurs X du SDK VisioForge requièrent une initialisation et un nettoyage explicites pour gérer correctement les ressources :

```csharp
// Initialiser le SDK au démarrage de l'application
VisioForge.Core.VisioForgeX.InitSDK();

// Utiliser les composants du SDK...

// Nettoyer les ressources avant la sortie de l'application
VisioForge.Core.VisioForgeX.DestroySDK();
```

Pour une initialisation asynchrone, utilisez la variante asynchrone. Le nettoyage est synchrone :

```csharp
// Initialisation asynchrone
await VisioForge.Core.VisioForgeX.InitSDKAsync();

// Nettoyage
VisioForge.Core.VisioForgeX.DestroySDK();
```

## Applications console sur macOS

Un exécutable console `net10.0-macos` est une application AppKit. Son thread principal porte un contexte de synchronisation AppKit, et aucune boucle d'exécution `NSApplication` ne tourne pour lui. `async Main` bloque ce même thread : la continuation après le premier `await` — `await VisioForgeX.InitSDKAsync()` ou `await UniversalSourceSettings.CreateAsync(...)` — ne s'exécute jamais. Le processus reste bloqué et n'affiche rien.

Effacez le contexte au début de `Main` et rétablissez le dossier de travail. Le processus démarre à l'intérieur du bundle `.app`, donc un chemin relatif ne trouve pas un fichier que vous avez passé depuis le shell.

```csharp
using System.IO;
using System.Threading;

#if __MACOS__
// Un exécutable macOS a un contexte AppKit sans boucle d'exécution ; les continuations qui y sont postées ne s'exécutent jamais.
SynchronizationContext.SetSynchronizationContext(null);
// Le processus démarre à l'intérieur du bundle .app ; résolvez les chemins relatifs par rapport au dossier du shell.
var shellDir = Environment.GetEnvironmentVariable("PWD");
if (Directory.Exists(shellDir)) Environment.CurrentDirectory = shellDir;
#endif
```

`dotnet run` lance le bundle par `open`, sauf si le projet définit `RunWithOpen` à false. `open` ne transmet pas `PWD` et n'affiche aucune sortie dans le terminal.

```xml
<PropertyGroup>
  <RunWithOpen Condition="$([MSBuild]::IsOsPlatform('OSX'))">false</RunWithOpen>
</PropertyGroup>
```

Un hôte Blazor Server qui cible `net10.0-macos` a besoin du même effacement de contexte et du même réglage `RunWithOpen`. Ne changez pas son dossier de travail : ASP.NET y prend sa racine de contenu. Il lui faut aussi un seul `RuntimeIdentifier` au lieu de la recette `RuntimeIdentifiers` ci-dessus, qui casse son manifeste de static web assets.

## Dépannage des problèmes courants

### Échecs de chargement des bibliothèques natives

Si votre application ne parvient pas à charger les bibliothèques natives :

1. Vérifiez que tous les paquets NuGet requis sont correctement installés
2. Contrôlez la structure du bundle d'application pour vous assurer que les bibliothèques sont au bon emplacement
3. Utilisez les commandes `dtruss` ou `otool` pour diagnostiquer les problèmes de chargement des bibliothèques
4. Assurez-vous que les Command Line Tools de Xcode sont correctement installés

### Problèmes spécifiques à MacCatalyst

Pour les problèmes de déploiement MacCatalyst :

1. Vérifiez que la cible `CopyNativeLibrariesToMonoBundle` est correctement implémentée
2. Vérifiez que le répertoire MonoBundle contient toutes les bibliothèques natives nécessaires
3. Assurez-vous que l'application dispose des entitlements appropriés pour l'accès aux médias

### Optimisation des performances

Pour des performances optimales :

1. Activez l'accélération matérielle lorsqu'elle est disponible
2. Ajustez la résolution vidéo en fonction des capacités de l'appareil
3. Fermez et libérez les objets du SDK lorsqu'ils ne sont plus nécessaires

## Ressources supplémentaires

Pour des exemples de code, des projets d'exemple et davantage de ressources techniques :

- Visitez le [dépôt GitHub VisioForge](https://github.com/visioforge/.Net-SDK-s-samples) pour obtenir des exemples de code
- Rejoignez la communauté des développeurs VisioForge pour du support et des discussions

Notre dépôt d'exemples contient des exemples complets illustrant :

- La capture vidéo à partir de caméras
- Les implémentations de lecture multimédia
- Les flux de travail d'édition vidéo
- Les pipelines avancés de traitement multimédia

## Conclusion

Les SDK .NET VisioForge fournissent de puissantes capacités multimédias aux développeurs macOS et iOS, permettant la création d'applications multimédias sophistiquées. En suivant ce guide d'installation et de déploiement, vous avez établi les bases pour créer des applications multimédias hautes performances sur les plateformes Apple.

Pour toute question supplémentaire ou besoin de support, veuillez contacter notre équipe de support technique ou consulter nos forums pour obtenir de l'aide de la communauté.

---
*Cette documentation est régulièrement mise à jour pour refléter les dernières fonctionnalités du SDK et les informations de compatibilité.*
