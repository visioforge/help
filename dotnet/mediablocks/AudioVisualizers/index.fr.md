---
title: Visualiseurs audio .NET — spectre, forme d'onde et niveaux
description: Construisez des applications audio-réactives avec les blocs de visualiseurs VisioForge Media Blocks SDK — Spacescope, Spectroscope, Synaescope et Wavescope.
sidebar_label: Visualiseurs audio
tags:
  - Media Blocks SDK
  - .NET
  - Windows
  - macOS
  - Linux
  - Android
  - iOS
primary_api_classes:
  - VideoRendererBlock
  - UniversalSourceBlock
  - MediaBlocksPipeline
  - UniversalSourceSettings
  - SynaescopeBlock

---

# Blocs de visualiseurs audio

[Media Blocks SDK .NET](https://www.visioforge.com/media-blocks-sdk-net){ .md-button .md-button--primary target="_blank" }

VisioForge Media Blocks SDK .NET inclut un ensemble de blocs de visualiseurs audio qui vous permettent de créer des visualisations audio-réactives pour vos applications. Ces blocs prennent une entrée audio et produisent une sortie vidéo représentant les caractéristiques audio.

Les blocs peuvent être connectés à d'autres blocs de traitement audio et vidéo pour créer des pipelines multimédias complexes.

La plupart des blocs sont disponibles sur toutes les plateformes, y compris Windows, Linux, MacOS, Android et iOS.

## Spacescope

Le bloc Spacescope est un élément simple de visualisation audio qui mappe les canaux audio gauche et droit aux coordonnées X et Y, respectivement, créant un motif de type Lissajous. Cela visualise la relation de phase entre les canaux. L'apparence, telle que l'utilisation de points ou de lignes et de couleurs, peut être personnalisée via `SpacescopeSettings`.

#### Informations sur le bloc

Nom : SpacescopeBlock.

Direction du pin | Type de média | Nombre de pins
--- | :---: | :---:
Entrée | Audio non compressé | 1
Sortie | Vidéo | 1

#### Exemple de pipeline

```mermaid
graph LR;
    UniversalSourceBlock-->SpacescopeBlock;
    SpacescopeBlock-->VideoRendererBlock;
```

#### Exemple de code

```csharp
var pipeline = new MediaBlocksPipeline();

var filename = "test.mp3"; // Ou toute source audio
var fileSource = new UniversalSourceBlock(await UniversalSourceSettings.CreateAsync(filename));

// Les paramètres peuvent être personnalisés, par ex. pour le shader, l'épaisseur de ligne, etc.
// Le style (points, lignes, points colorés, lignes colorées) peut être défini dans SpacescopeSettings.
var spacescopeSettings = new SpacescopeSettings(); 
var spacescope = new SpacescopeBlock(spacescopeSettings);
pipeline.Connect(fileSource.AudioOutput, spacescope.Input);

// En supposant que vous avez un VideoRendererBlock ou un moyen d'afficher la sortie vidéo
var videoRenderer = new VideoRendererBlock(pipeline, VideoView1);
pipeline.Connect(spacescope.Output, videoRenderer.Input);

await pipeline.StartAsync();
```

#### Plateformes

Windows, macOS, Linux, iOS, Android.

## Spectrascope

Le bloc Spectrascope est un élément simple de visualisation du spectre. Il fait le rendu du spectre de fréquences de l'entrée audio sous forme d'une série de barres.

#### Informations sur le bloc

Nom : SpectrascopeBlock.

Direction du pin | Type de média | Nombre de pins
--- | :---: | :---:
Entrée | Audio non compressé | 1
Sortie | Vidéo | 1

#### Exemple de pipeline

```mermaid
graph LR;
    UniversalSourceBlock-->SpectrascopeBlock;
    SpectrascopeBlock-->VideoRendererBlock;
```

#### Exemple de code

```csharp
var pipeline = new MediaBlocksPipeline();

var filename = "test.mp3"; // Ou toute source audio
var fileSource = new UniversalSourceBlock(await UniversalSourceSettings.CreateAsync(filename));

var spectrascope = new SpectrascopeBlock();
pipeline.Connect(fileSource.AudioOutput, spectrascope.Input);

// En supposant que vous avez un VideoRendererBlock ou un moyen d'afficher la sortie vidéo
var videoRenderer = new VideoRendererBlock(pipeline, VideoView1);
pipeline.Connect(spectrascope.Output, videoRenderer.Input);

await pipeline.StartAsync();
```

#### Plateformes

Windows, macOS, Linux, iOS, Android.

## Synaescope

Le bloc Synaescope est un élément de visualisation audio qui analyse les fréquences et les propriétés hors phase de l'audio. Il dessine cette analyse sous forme de nuages dynamiques d'étoiles, créant des motifs colorés et abstraits.

#### Informations sur le bloc

Nom : SynaescopeBlock.

Direction du pin | Type de média | Nombre de pins
--- | :---: | :---:
Entrée | Audio non compressé | 1
Sortie | Vidéo | 1

#### Exemple de pipeline

```mermaid
graph LR;
    UniversalSourceBlock-->SynaescopeBlock;
    SynaescopeBlock-->VideoRendererBlock;
```

#### Exemple de code

```csharp
var pipeline = new MediaBlocksPipeline();

var filename = "test.mp3"; // Ou toute source audio
var fileSource = new UniversalSourceBlock(await UniversalSourceSettings.CreateAsync(filename));

// SynaescopeBlock utilise les valeurs par défaut de GStreamer — il n'y a pas de classe de paramètres sur la surface managée.
var synaescope = new SynaescopeBlock();
pipeline.Connect(fileSource.AudioOutput, synaescope.Input);

// En supposant que vous avez un VideoRendererBlock ou un moyen d'afficher la sortie vidéo
var videoRenderer = new VideoRendererBlock(pipeline, VideoView1);
pipeline.Connect(synaescope.Output, videoRenderer.Input);

await pipeline.StartAsync();
```

#### Plateformes

Windows, macOS, Linux, iOS, Android.

## Wavescope

Le bloc Wavescope est un élément simple de visualisation audio qui fait le rendu des formes d'onde audio, à la manière d'un affichage oscilloscope. Le style de dessin (points, lignes, couleurs) peut être configuré à l'aide de `WavescopeSettings`.

#### Informations sur le bloc

Nom : WavescopeBlock.

Direction du pin | Type de média | Nombre de pins
--- | :---: | :---:
Entrée | Audio non compressé | 1
Sortie | Vidéo | 1

#### Exemple de pipeline

```mermaid
graph LR;
    UniversalSourceBlock-->WavescopeBlock;
    WavescopeBlock-->VideoRendererBlock;
```

#### Exemple de code

```csharp
var pipeline = new MediaBlocksPipeline();

var filename = "test.mp3"; // Ou toute source audio
var fileSource = new UniversalSourceBlock(await UniversalSourceSettings.CreateAsync(filename));

// Les paramètres peuvent être personnalisés, par ex. pour le style, le mode mono/stéréo, etc.
// Le style (points, lignes, points colorés, lignes colorées) peut être défini dans WavescopeSettings.
var wavescopeSettings = new WavescopeSettings(); 
var wavescope = new WavescopeBlock(wavescopeSettings);
pipeline.Connect(fileSource.AudioOutput, wavescope.Input);

// En supposant que vous avez un VideoRendererBlock ou un moyen d'afficher la sortie vidéo
var videoRenderer = new VideoRendererBlock(pipeline, VideoView1);
pipeline.Connect(wavescope.Output, videoRenderer.Input);

await pipeline.StartAsync();
```

#### Plateformes

Windows, macOS, Linux, iOS, Android.
