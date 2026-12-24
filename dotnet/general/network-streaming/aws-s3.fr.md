---
title: Streaming vidéo et audio vers Amazon S3 en SDK .NET
description: Implémentez la diffusion vidéo et audio AWS S3 en .NET avec configuration, paramètres d'encodage, gestion des erreurs et bonnes pratiques pour la sortie média.
tags:
  - Video Capture SDK
  - Media Blocks SDK
  - .NET
  - MediaBlocksPipeline
  - VideoCaptureCoreX
  - Windows
  - macOS
  - Linux
  - Android
  - iOS
  - Capture
  - Streaming
  - Encoding
  - C#
primary_api_classes:
  - AWSS3Output
  - AWSS3SinkSettings
  - IVideoEncoder
  - IAudioEncoder
  - IMediaBlockSettings

---

# Sortie AWS S3

[Video Capture SDK .NET](https://www.visioforge.com/video-capture-sdk-net){ .md-button .md-button--primary target="_blank" } [Media Blocks SDK .NET](https://www.visioforge.com/media-blocks-sdk-net){ .md-button .md-button--primary target="_blank" }

[VideoCaptureCoreX](#){ .md-button } [MediaBlocksPipeline](#){ .md-button }

La fonctionnalité de sortie AWS S3 dans les SDK VisioForge permet la diffusion directe de sortie vidéo et audio vers le stockage Amazon S3. Ce guide vous accompagnera dans la configuration et l'utilisation de la sortie AWS S3 dans vos applications.

## Présentation

La classe `AWSS3Output` est un gestionnaire de sortie spécialisé au sein des SDK VisioForge qui facilite la diffusion de sortie vidéo et audio vers le stockage Amazon Web Services (AWS) S3. Cette classe implémente `IVideoCaptureXBaseOutput` pour les scénarios de capture vidéo, ainsi que des capacités de traitement pour les contenus vidéo et audio. `VideoEditCoreX` produit uniquement des fichiers locaux et ne l'accepte pas.

## Implémentation de la classe

```csharp
public class AWSS3Output : IVideoCaptureXBaseOutput, IOutputVideoProcessor, IOutputAudioProcessor
```

## Fonctionnalités clés

La classe `AWSS3Output` fournit une solution complète pour diffuser du contenu média vers AWS S3 en gérant :

- La configuration de l'encodage vidéo
- La configuration de l'encodage audio
- Le traitement média personnalisé
- Les paramètres spécifiques à AWS S3

## Propriétés

### Paramètres de l'encodeur vidéo

```csharp
public IVideoEncoder Video { get; set; }
```

Contrôle le processus d'encodage vidéo. L'encodeur vidéo sélectionné doit être compatible avec les paramètres de puits configurés. Cette propriété vous permet de spécifier les méthodes de compression, les paramètres de qualité et d'autres paramètres spécifiques à la vidéo.

### Paramètres de l'encodeur audio

```csharp
public IAudioEncoder Audio { get; set; }
```

Gère la configuration de l'encodage audio. Comme pour l'encodeur vidéo, l'encodeur audio doit être compatible avec les paramètres du puits. Cette propriété permet le contrôle de la qualité audio, de la compression et des paramètres de format.

### Paramètres du puits

```csharp
public IMediaBlockSettings Sink { get; set; }
```

Définit la configuration de la destination de sortie. Dans ce contexte, elle contient les paramètres spécifiques à AWS S3 pour le flux de sortie média.

### Blocs de traitement personnalisés

```csharp
public MediaBlock CustomVideoProcessor { get; set; }
```

```csharp
public MediaBlock CustomAudioProcessor { get; set; }
```

Permettent un traitement supplémentaire des flux vidéo et audio avant qu'ils ne soient encodés et téléversés vers S3. Ces blocs peuvent être utilisés pour implémenter des filtres personnalisés, des transformations ou des analyses du contenu média.

### Configuration AWS S3

```csharp
public AWSS3SinkSettings Settings { get; set; }
```

Contient toutes les options de configuration spécifiques à AWS S3, notamment :

- Identifiants d'accès (clé d'accès, clé d'accès secrète)
- Informations de bucket et de clé d'objet
- Configuration de la région
- Paramètres de comportement de téléversement
- Préférences de gestion des erreurs

## Constructeur

```csharp
public AWSS3Output(AWSS3SinkSettings settings, 
                   IVideoEncoder videoEnc, 
                   IAudioEncoder audioEnc, 
                   IMediaBlockSettings sink)
```

Crée une nouvelle instance de la classe `AWSS3Output` avec la configuration spécifiée :

- `settings` : configuration spécifique à AWS S3
- `videoEnc` : paramètres de l'encodeur vidéo
- `audioEnc` : paramètres de l'encodeur audio
- `sink` : configuration du puits média

## Méthodes

### Gestion de fichiers

```csharp
public string GetFilename()
```

```csharp
public void SetFilename(string filename)
```

Ces méthodes gèrent l'objet écrit dans S3 :

- `GetFilename()` : retourne l'URI S3 actuelle, avec la région, le bucket et la clé de l'objet
- `SetFilename(string filename)` : définit l'objet, soit par un URI complet `s3://region/bucket/key`, soit par une clé d'objet : dans la région et le bucket de l'`Uri` en cours lorsque le sink l'accepte comme un URI `s3://region/bucket/key` avec une clé, sinon dans le bucket indiqué dans `AWSS3SinkSettings.Bucket`. Un `filename` nul ou vide efface l'URI, et la cible est construite à partir de `Region`, `Bucket` et `Key`.

### Un objet par enregistrement

Une sortie de capture séparée (`autostart: false`) prend le nom de l'objet dans `StartCaptureAsync`, si bien que chaque enregistrement va dans son propre objet :

```csharp
videoCapture.Outputs_Add(s3Output, autostart: false);
await videoCapture.StartAsync();

await videoCapture.StartCaptureAsync(0, "camera1/2026-12-23-0900.mp4");
// enregistrez, puis arrêtez la sortie
await videoCapture.StopCaptureAsync(0);

await videoCapture.StartCaptureAsync(0, "camera1/2026-12-23-1000.mp4");
// enregistrez, puis arrêtez la sortie
await videoCapture.StopCaptureAsync(0);
```

Le nom peut être donné sous deux formes :

- un URI complet `s3://region/bucket/key`, par exemple `s3://eu-west-1/recordings/camera1.mp4`. La région vient en premier, contrairement à la forme `s3://bucket/key` affichée par la console AWS.
- une clé d'objet : dans la région et le bucket de l'`Uri` en cours lorsque le sink l'accepte comme un URI `s3://region/bucket/key` avec une clé, sinon dans le bucket indiqué dans `AWSS3SinkSettings.Bucket`, par exemple `camera1/2026-12-23-0900.mp4`. Un `Uri` en cours que le sink accepte a la priorité sur `Bucket`.

Une clé d'objet est encodée en pourcentage : les espaces, `/` et les caractères spéciaux sont encodés automatiquement. Dans la forme URI, un `?` ou un `#` brut est refusé : écrivez-les `%3F` et `%23`. Le sink refuse un nom qui n'est ni l'une ni l'autre forme, ou une clé d'objet quand il n'y a ni bucket ni `Uri` utilisable : `StartCaptureAsync` retourne `false` et `OnError` indique les formes attendues.

Si le nom passé à `StartCaptureAsync` est nul ou vide, la cible actuelle est conservée : le dernier nom utilisé ou, si aucun ne l'a encore été, l'`Uri` configuré, ou `Region`, `Bucket` et `Key`. Un objet qui existe déjà sous le même nom est écrasé.

Un `Uri` défini directement dans les paramètres que le sink ne peut pas interpréter, comme `s3://bucket/key` sans région, est ignoré lorsque `Bucket` et `Key` sont tous deux définis : l'objet va dans `Region`, `Bucket` et `Key`, et la même `Key` écrase l'objet précédent. Ce repli n'écrit un avertissement que lorsque `Debug_Mode` est activé.

### Prise en charge des encodeurs

Tous les encodeurs sont pris en charge. Assurez-vous que les paramètres de l'encodeur sont compatibles avec les paramètres du puits.

## Exemple d'utilisation

```csharp
// Créer les paramètres du puits AWS S3
var s3Settings = new AWSS3SinkSettings
{
    AccessKey = "your-access-key",
    SecretAccessKey = "your-secret-key",
    Bucket = "your-bucket-name",
    Key = "output-file-key",
    Region = "us-west-1"
};

// Configurer les encodeurs
IVideoEncoder videoEncoder = /* votre configuration d'encodeur vidéo */;
IAudioEncoder audioEncoder = /* votre configuration d'encodeur audio */;
IMediaBlockSettings sinkSettings = /* vos paramètres de puits */;

// Créer la sortie AWS S3
var s3Output = new AWSS3Output(s3Settings, videoEncoder, audioEncoder, sinkSettings);

// Optionnel : configurer des processeurs personnalisés
s3Output.CustomVideoProcessor = /* votre processeur vidéo personnalisé */;
s3Output.CustomAudioProcessor = /* votre processeur audio personnalisé */;
```

## Bonnes pratiques

1. Assurez-vous toujours que vos identifiants AWS sont correctement sécurisés et non codés en dur dans l'application.
2. Configurez des nombres de tentatives et des délais d'attente appropriés en fonction de vos conditions réseau et tailles de fichier.
3. Sélectionnez des encodeurs vidéo et audio compatibles avec votre cas d'usage cible.
4. Envisagez d'implémenter des processeurs personnalisés pour des exigences spécifiques comme l'ajout d'un filigrane ou la normalisation audio.

## Gestion des erreurs

La classe fonctionne en conjonction avec l'énumération `S3SinkOnError` définie dans `AWSS3SinkSettings`, qui fournit trois stratégies de gestion des erreurs :

- Abort : arrête le processus de téléversement en cas d'erreur
- Complete : tente de terminer le téléversement malgré les erreurs
- DoNothing : ignore les erreurs pendant le téléversement

## Composants associés

- AWSS3SinkSettings : contient la configuration détaillée pour la connectivité AWS S3
- IVideoEncoder : interface pour la configuration de l'encodage vidéo
- IAudioEncoder : interface pour la configuration de l'encodage audio
- IMediaBlockSettings : interface pour la configuration de la sortie média
