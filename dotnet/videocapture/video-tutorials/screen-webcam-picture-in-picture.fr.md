---
title: Enregistrer écran et webcam en MP4 en C# — incrustation
description: Enregistrez l'écran avec la webcam dans un coin et le microphone dans un seul MP4 en C# WPF - incrustation pour webinaires et démonstrations.
sidebar_label: Écran et webcam en incrustation
tags:
  - Video Capture SDK
  - .NET
  - VideoCaptureCoreX
  - Windows
  - WPF
  - GStreamer
  - Capture
  - Screen Capture
  - Webcam
  - Picture-in-Picture
  - MP4
  - H.264
  - C#
  - NuGet
primary_api_classes:
  - VideoCaptureCoreX
  - VideoMixerSourceSettings
  - ScreenCaptureD3D11SourceSettings
  - VideoCaptureDeviceSourceSettings
  - MP4Output
  - DeviceEnumerator
  - VideoView
video:
  id: GL6fFBtkF3I
  upload_date: 2026-12-02T18:00:09Z
  duration: PT10M1S

---

# Enregistrer l'écran et la webcam dans un seul MP4

[Video Capture SDK .NET](https://www.visioforge.com/video-capture-sdk-net){ .md-button .md-button--primary target="_blank" }

Ce tutoriel enregistre un webinaire ou une démonstration depuis une application C# WPF avec le moteur multiplateforme `VideoCaptureCoreX` :

- l'écran remplit l'image ;
- la webcam est dans le coin inférieur droit, par-dessus l'écran ;
- le microphone est enregistré avec eux ;
- le tout va dans un seul fichier MP4, vidéo H.264 et audio AAC, avec un aperçu en direct dans la fenêtre.

`VideoMixerSourceSettings` assemble l'écran et la caméra en une image 1920x1080 à 30 images par seconde avant l'encodage, le fichier n'a donc besoin d'aucun montage ensuite. Le mixeur vidéo nécessite l'édition PREMIUM de Video Capture SDK .NET.

!!! note "Version du SDK"
    `ScreenCaptureD3D11SourceSettings` est une entrée du mixeur vidéo depuis la version 2026.12.2 du SDK. Les versions antérieures n'y acceptent que `ScreenCaptureDX9SourceSettings`, obsolète.

## Tutoriel YouTube

<div class="video-wrapper">
  <iframe src="https://www.youtube.com/embed/GL6fFBtkF3I?controls=1" frameborder="0" allowfullscreen></iframe>
</div>

[Code source sur GitHub](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Video%20Capture%20SDK%20X/_VideoTutorials/screen-webcam-pip-wpf)

### La version courte

Le même enregistrement sous forme d'application console : l'écran principal, la première caméra et le premier microphone, sans aperçu, jusqu'à l'appui sur Entrée.

```csharp
using VisioForge.Core;
using VisioForge.Core.Types;
using VisioForge.Core.Types.X.Output;
using VisioForge.Core.Types.X.Sources;
using VisioForge.Core.VideoCaptureX;

await VisioForgeX.InitSDKAsync();
await using var cap = new VideoCaptureCoreX();
cap.OnError += (_, e) =>
    Console.WriteLine(e.Message);
var fps = new VideoFrameRate(30);
var mix = new VideoMixerSourceSettings(
    1920, 1080, fps);
mix.Add(new ScreenCaptureD3D11SourceSettings
    { FrameRate = fps },
    new Rect(0, 0, 1920, 1080));
var cams = await DeviceEnumerator.Shared
    .VideoSourcesAsync();
mix.Add(new VideoCaptureDeviceSourceSettings(
    cams[0]), new Rect(1408, 778, 1888, 1048));
cap.Video_Source = mix;
var mics = await DeviceEnumerator.Shared
    .AudioSourcesAsync();
cap.Audio_Source =
    mics[0].CreateSourceSettingsVC();
cap.Audio_Record = true;
cap.Audio_Play = false;
cap.Outputs_Add(new MP4Output("webinar.mp4"));
if (!await cap.StartAsync()) return;
Console.ReadLine();
await cap.StopAsync();
```

Arrêtez-la avec Entrée : fermer la fenêtre ou Ctrl+C termine l'application sans `StopAsync`, et le fichier MP4 reste inachevé. Son code : [screen-webcam-pip-short-console sur GitHub](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Video%20Capture%20SDK%20X/_VideoTutorials/screen-webcam-pip-short-console).

## Paquets NuGet requis

- [VisioForge.DotNet.VideoCapture](https://www.nuget.org/packages/VisioForge.DotNet.VideoCapture/) — le SDK ; le `VideoView` WPF y est inclus
- [VisioForge.CrossPlatform.Core.Windows.x64](https://www.nuget.org/packages/VisioForge.CrossPlatform.Core.Windows.x64/) — le runtime GStreamer sur lequel tourne le moteur X, avec les sources écran et caméra et le mixeur vidéo
- [VisioForge.CrossPlatform.Libav.Windows.x64](https://www.nuget.org/packages/VisioForge.CrossPlatform.Libav.Windows.x64/) — l'encodeur audio AAC

Ce sont les paquets x64, le projet définit donc `<PlatformTarget>x64</PlatformTarget>` ; une application 32 bits utilise les paquets `.x86`. Voir [Déploiement sous Windows](../../deployment-x/Windows.md) pour la liste complète.

```bash
dotnet add package VisioForge.DotNet.VideoCapture
dotnet add package VisioForge.CrossPlatform.Core.Windows.x64
dotnet add package VisioForge.CrossPlatform.Libav.Windows.x64
```

## La fenêtre en XAML

La caméra et le microphone se choisissent à gauche, l'aperçu est à droite. Start est désactivé tant que le SDK n'est pas chargé, et Stop tant que l'enregistrement n'a pas commencé.

```xml
<Window x:Class="ScreenWebcamPipWpf.MainWindow"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        xmlns:vf="clr-namespace:VisioForge.Core.UI.WPF;assembly=VisioForge.Core"
        Title="Screen + webcam to MP4" Height="560" Width="1000"
        Loaded="Window_Loaded" Closing="Window_Closing">
    <Grid Margin="10">
        <Grid.ColumnDefinitions>
            <ColumnDefinition Width="260" />
            <ColumnDefinition Width="*" />
        </Grid.ColumnDefinitions>

        <StackPanel Grid.Column="0" Margin="0,0,10,0">
            <Label Content="Camera" />
            <ComboBox x:Name="cbCamera" />
            <Label Content="Microphone" Margin="0,10,0,0" />
            <ComboBox x:Name="cbMicrophone" />

            <StackPanel Orientation="Horizontal" Margin="0,20,0,0">
                <Button x:Name="btStart" Content="Start" Width="100" IsEnabled="False"
                        Click="btStart_Click" />
                <Button x:Name="btStop" Content="Stop" Width="100" Margin="10,0,0,0"
                        IsEnabled="False" Click="btStop_Click" />
            </StackPanel>
        </StackPanel>

        <vf:VideoView x:Name="VideoView1" Grid.Column="1" Background="Black" />
    </Grid>
</Window>
```

## Le code de la fenêtre

```csharp
using System.ComponentModel;
using System.IO;
using System.Windows;
using VisioForge.Core;
using VisioForge.Core.Types;
using VisioForge.Core.Types.X.Output;
using VisioForge.Core.Types.X.Sources;
using VisioForge.Core.VideoCaptureX;
using Rect = VisioForge.Core.Types.Rect; // pas le Rect de WPF

namespace ScreenWebcamPipWpf;

public partial class MainWindow : Window
{
    private VideoCaptureCoreX videoCapture1 = null!;

    private VideoCaptureDeviceInfo[] cameras = null!;

    private AudioCaptureDeviceInfo[] microphones = null!;

    public MainWindow()
    {
        InitializeComponent();
    }

    private async void Window_Loaded(object sender, RoutedEventArgs e)
    {
        await VisioForgeX.InitSDKAsync();

        videoCapture1 = new VideoCaptureCoreX(VideoView1);

        // Affiche les erreurs du SDK dans la barre de titre
        videoCapture1.OnError += (_, args) => Dispatcher.InvokeAsync(() => Title = args.Message);

        cameras = await DeviceEnumerator.Shared.VideoSourcesAsync();
        foreach (var device in cameras)
            cbCamera.Items.Add(device.DisplayName);

        microphones = await DeviceEnumerator.Shared.AudioSourcesAsync();
        foreach (var device in microphones)
            cbMicrophone.Items.Add(device.DisplayName);

        if (cbCamera.Items.Count > 0) cbCamera.SelectedIndex = 0;
        if (cbMicrophone.Items.Count > 0) cbMicrophone.SelectedIndex = 0;

        btStart.IsEnabled = true;
    }

    private async void btStart_Click(object sender, RoutedEventArgs e)
    {
        if (cbCamera.SelectedIndex < 0)
        {
            Title = "No camera";
            return;
        }

        Title = "Screen + webcam to MP4";

        // Une image 1920x1080 à 30 fps : l'écran la remplit, la caméra est dans le coin inférieur droit
        var mixer = new VideoMixerSourceSettings(1920, 1080, new VideoFrameRate(30));
        mixer.Add(new ScreenCaptureD3D11SourceSettings { FrameRate = new VideoFrameRate(30) },
            new Rect(0, 0, 1920, 1080));
        mixer.Add(new VideoCaptureDeviceSourceSettings(cameras[cbCamera.SelectedIndex]),
            new Rect(1408, 778, 1888, 1048)); // 480x270, à 32 pixels des bords
        videoCapture1.Video_Source = mixer;

        var hasMic = cbMicrophone.SelectedIndex >= 0;
        videoCapture1.Audio_Source = hasMic ? microphones[cbMicrophone.SelectedIndex].CreateSourceSettingsVC() : null;
        videoCapture1.Audio_Record = hasMic; // pas de microphone : n'enregistre que la vidéo
        videoCapture1.Audio_Play = false; // enregistre le microphone sans le restituer

        // H.264 sur l'encodeur GPU s'il y en a un, sinon OpenH264 ; audio AAC
        videoCapture1.Outputs_Clear();
        videoCapture1.Outputs_Add(new MP4Output(Path.Combine(
            Environment.GetFolderPath(Environment.SpecialFolder.MyVideos), $"webinar_{DateTime.Now:yyyyMMdd_HHmmss}.mp4")));

        btStart.IsEnabled = false;
        var started = await videoCapture1.StartAsync();
        btStop.IsEnabled = started;
        btStart.IsEnabled = !started;
    }

    private async void btStop_Click(object sender, RoutedEventArgs e)
    {
        btStop.IsEnabled = false;
        await videoCapture1.StopAsync();
        btStart.IsEnabled = true;
    }

    private async void Window_Closing(object sender, CancelEventArgs e)
    {
        if (btStart.IsEnabled)
        {
            videoCapture1.Dispose();
            VisioForgeX.DestroySDK();
            return;
        }

        e.Cancel = true; // chargement ou enregistrement en cours : finaliser d'abord le MP4
        if (!btStop.IsEnabled) return; // déjà en chargement, en démarrage ou en arrêt
        btStop.IsEnabled = false;
        await videoCapture1.StopAsync();
        btStart.IsEnabled = true;
        await Dispatcher.InvokeAsync(Close); // pas Close() : WPF lève une exception dans Closing
    }
}
```

## Fonctionnement

1. **Initialisation du SDK** — `VisioForgeX.InitSDKAsync` s'exécute une fois, au chargement de la fenêtre. Le premier lancement sur un PC prend plus de temps, Start n'est donc activé qu'à son retour. `VisioForgeX.DestroySDK` le libère à la fermeture de la fenêtre.
2. **Le mixeur** — `VideoMixerSourceSettings` est la source vidéo du moteur. Son constructeur fixe la taille et la fréquence d'images de l'image enregistrée, et chaque `Add` y place une entrée. `Rect` correspond à gauche, haut, droite et bas dans cette image : `new Rect(1408, 778, 1888, 1048)` est donc un cadre de 480x270 à 32 pixels des bords droit et inférieur. Une entrée ajoutée plus tard est dessinée par-dessus les précédentes, c'est pourquoi la caméra est ajoutée en second.
3. **L'écran** — `ScreenCaptureD3D11SourceSettings` capture tout l'écran principal avec le curseur de la souris. Il utilise DXGI Desktop Duplication, qui démarre aussitôt même sur un écran immobile, et se rabat sur Windows Graphics Capture là où Desktop Duplication n'est pas pris en charge. Sa fréquence par défaut est de 10 fps, le code fixe donc 30, celle du mixeur. L'écran est mis à l'échelle du cadre 1920x1080 : un écran 4K est enregistré à la moitié de sa taille.
4. **La caméra** — `new VideoCaptureDeviceSourceSettings(camera)` choisit 1920x1080 à 25 fps ou plus si la caméra le propose, sinon 1280x720, sinon un autre format. Le mixeur la met à l'échelle du cadre du coin.
5. **Le microphone** — `CreateSourceSettingsVC` transforme le microphone choisi en `Audio_Source` du moteur. `Audio_Record` l'inclut dans le fichier, et `Audio_Play` vaut `false`, il n'est donc pas restitué sur les haut-parleurs.
6. **Sortie MP4** — `MP4Output` sans réglages d'encodeur choisit NVIDIA NVENC, puis AMD AMF, puis Intel Quick Sync, et OpenH264 sur le CPU si aucun n'est présent. L'audio est en AAC. Une sortie reste dans le moteur après un enregistrement, `Outputs_Clear` s'exécute donc avant chaque nouvel enregistrement.
7. **Démarrage, arrêt et fermeture** — `StartAsync` indique si l'enregistrement a démarré, et `StopAsync` finalise le fichier MP4. Fermer la fenêtre pendant un enregistrement annule la fermeture, attend `StopAsync`, puis referme.

## Remarques

- WPF a son propre type `Rect` dans `System.Windows`, le fichier désigne donc celui du SDK avec `using Rect = VisioForge.Core.Types.Rect;`.
- Le mixeur ne conserve pas le rapport d'aspect d'une entrée : une caméra 4:3 ou un écran 16:10 est étiré dans son cadre 16:9. Donnez à une telle entrée un cadre à ses propres proportions, par exemple `new Rect(1528, 778, 1888, 1048)` (360x270) pour une caméra 4:3.
- L'aperçu montre l'écran qu'il enregistre, la fenêtre de l'application apparaît donc en elle-même, dans l'aperçu et dans le fichier. Sur un PC à deux écrans, déplacez la fenêtre sur celui qui n'est pas enregistré, ou enregistrez un autre écran avec `MonitorIndex` ; avec un seul écran, réduisez-la après Start et restaurez-la pour arrêter.
- La première caméra de la liste n'est pas toujours une webcam : une carte de capture sans signal y figure aussi comme caméra et n'enregistre rien. Choisissez alors la caméra par son nom.
- Sans microphone dans la liste, le MP4 ne contient que la vidéo.
- Sans licence, le SDK fonctionne en version d'essai et ajoute son filigrane à l'enregistrement.

## Questions fréquentes

### Comment déplacer la webcam dans un autre coin ou changer sa taille ?

Modifiez le `Rect` de l'entrée caméra. Il correspond à gauche, haut, droite et bas dans l'image du mixeur : pour le coin inférieur gauche, utilisez `new Rect(32, 778, 512, 1048)`, pour le coin supérieur droit `new Rect(1408, 32, 1888, 302)`. Un cadre plus grand donne une caméra plus grande ; gardez-lui les proportions de la caméra pour éviter l'étirement. `VideoMixerSourceSettings` accepte aussi l'entrée sous forme d'entiers `left, top, right, bottom` dans la surcharge `Add(source, left, top, right, bottom)`.

### Puis-je enregistrer un autre écran ou une partie de l'écran ?

Oui. Définissez `MonitorIndex` sur `ScreenCaptureD3D11SourceSettings` pour enregistrer un autre écran (`0` est le premier écran, `-1` l'écran principal), ou son `Rectangle` pour enregistrer une zone de l'écran. Gardez le cadre de l'écran dans le mixeur aux proportions de la zone, sinon la zone est étirée. Voir [Configuration de la source écran](../video-sources/screen.md) pour toutes les options.

### Puis-je enregistrer le son du système en plus du microphone ?

Oui. `AudioMixerSourceSettings` mixe plusieurs sources audio en une seule piste. Dans `btStart_Click`, remplacez la ligne `hasMic` et les trois lignes `Audio_` qui la suivent par le code ci-dessous : il ajoute aux `Inputs` du mixeur le microphone choisi et un `LoopbackAudioCaptureDeviceSourceSettings` pour les haut-parleurs par défaut du système (les premiers si aucun n'est marqué par défaut), et enregistre les deux, ou celle que le PC possède. `DeviceEnumerator.Shared.AudioOutputsAsync(AudioOutputDeviceAPI.WASAPI2)` liste les haut-parleurs ; le tutoriel [capture d'écran vers MP4](screen-capture-mp4.md) laisse l'utilisateur en choisir un.

```csharp
// Le microphone et le son des haut-parleurs par défaut, mixés en une seule piste
var speakers = await DeviceEnumerator.Shared.AudioOutputsAsync(AudioOutputDeviceAPI.WASAPI2);
var speaker = Array.Find(speakers, device => device.IsDefault) ?? speakers.FirstOrDefault();

var audio = new AudioMixerSourceSettings();
if (cbMicrophone.SelectedIndex >= 0) audio.Inputs.Add(microphones[cbMicrophone.SelectedIndex].CreateSourceSettingsVC());
if (speaker != null) audio.Inputs.Add(new LoopbackAudioCaptureDeviceSourceSettings(speaker));

// Enregistre le mix, ou la vidéo seule si le PC n'a ni l'un ni l'autre
videoCapture1.Audio_Source = audio.Inputs.Count > 0 ? audio : null;
videoCapture1.Audio_Record = audio.Inputs.Count > 0;
videoCapture1.Audio_Play = false;
```

### Quelle édition de Video Capture SDK .NET me faut-il ?

Le mixeur vidéo, et donc l'incrustation, nécessite l'édition PREMIUM. Sans licence, le SDK fonctionne en version d'essai avec un filigrane dans la vidéo. Consultez la [page du produit](https://www.visioforge.com/video-capture-sdk-net) pour les éditions et les prix.

## Voir aussi

- [Capture d'écran vers MP4](screen-capture-mp4.md) — l'écran seul, avec le son du système
- [Mixage vidéo et incrustation](../video-processing/video-mixing.md) — le mixeur en détail : plus d'entrées, chroma key, changements de disposition pendant l'enregistrement
- [Configuration de la source écran](../video-sources/screen.md) — zone de capture, multi-écrans, curseur et fréquence d'images
- [Webcam vers MP4 en WPF](video-capture-webcam-mp4-wpf.md) — la webcam seule
- [Video Capture SDK .NET](https://www.visioforge.com/video-capture-sdk-net) — page du produit et téléchargements
