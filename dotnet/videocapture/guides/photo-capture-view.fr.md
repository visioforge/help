---
title: Capture photo par caméra en .NET MAUI — PhotoCaptureView
description: "Prenez des photos en pleine résolution en .NET MAUI sous Windows, Android et iOS avec PhotoCaptureView : caméras, résolution, flux photo ou aperçu."
tags:
  - Video Capture SDK
  - .NET
  - MAUI
  - Windows
  - Android
  - iOS
  - Capture
  - Webcam
  - C#
primary_api_classes:
  - PhotoCaptureView
  - CameraInfo
  - CameraResult

---

# Prendre des photos avec PhotoCaptureView sous Windows, Android et iOS

`PhotoCaptureView` (espace de noms `VisioForge.Core.PhotoCapture`) est le contrôle caméra pour les photos dans les applications .NET MAUI et mobiles natives. Il liste les caméras, démarre un aperçu à la résolution que vous choisissez et renvoie chaque photo sous forme de `SKBitmap` ou l'enregistre dans un fichier. Il fonctionne sous Windows (avec un framework cible Windows 10, par exemple `net10.0-windows10.0.19041.0`), Android et iOS ; Mac Catalyst n'est pas pris en charge.

Pour des photos depuis une webcam dans une application de bureau Windows construite avec `VideoCaptureCore`, consultez [Capture de photo avec webcam](make-photo-using-webcam.md).

## Obtenir la liste des caméras

Sous Windows, le constructeur ne bloque pas : les caméras sont énumérées en arrière-plan, ce qui prend environ une seconde (davantage avec plus de caméras branchées), et `Cameras` reste vide jusqu'à la fin. Attendez `GetCamerasAsync()` avant de lire la liste. Sous Android et iOS, la liste est prête tout de suite et `GetCamerasAsync()` la renvoie immédiatement : le code qui suit le constructeur est donc le même sur toutes les plateformes (le constructeur y prend un `Context` Android ou un cadre `CGRect` iOS).

```csharp
using VisioForge.Core.PhotoCapture;

// Windows. Sous Android : new PhotoCaptureView(context) ; sous iOS : new PhotoCaptureView(frame).
var photoView = new PhotoCaptureView();

// Attend l'énumération en arrière-plan sous Windows ; renvoie immédiatement sous Android et iOS.
var cameras = await photoView.GetCamerasAsync();
if (cameras.Count == 0)
{
    return; // aucune caméra
}

photoView.Camera = cameras[0];
```

`StartCameraAsync` attend aussi l'énumération, mais vous avez besoin de la liste pour choisir d'abord `Camera`.

Chaque `CameraInfo` porte `Name`, `Position` (avant, arrière ou inconnue), `HasFlashUnit`, la plage de zoom et `AvailableResolutions`. Sous Windows, lorsque les capacités d'un périphérique ne peuvent pas être lues (par exemple une carte d'acquisition qui refuse l'interrogation, ou une caméra qu'une autre application utilise en exclusivité), la caméra reste dans la liste, son `AvailableResolutions` est vide et l'erreur du périphérique, avec son HRESULT, est écrite dans le journal. Aucune résolution n'est inventée pour elle.

## Choisir la résolution

Passez à `StartCameraAsync` l'une des `AvailableResolutions` de la caméra, ou ne passez rien :

```csharp
using VisioForge.Core.Types;

// Explicite : doit faire partie de photoView.Camera.AvailableResolutions.
var result = await photoView.StartCameraAsync(new Size(1920, 1080));

// Ou laissez le SDK choisir.
// var result = await photoView.StartCameraAsync();

if (result != CameraResult.Success)
{
    // AccessDenied, ResolutionNotAvailable, AccessError, NoCameraSelected, ...
}
```

Sans résolution, le SDK prend la première entrée de 1920 pixels de large de `AvailableResolutions`, sinon la première entrée de la liste (sous Windows, la liste est triée de la plus grande à la plus petite). Si la liste est vide, la caméra démarre dans son mode actuel. Une résolution absente de la liste renvoie `CameraResult.ResolutionNotAvailable`.

## Flux photo et flux d'aperçu sous Windows

Certaines caméras ont un flux photo à elles, distinct de l'aperçu : par exemple les caméras intégrées des tablettes Surface. La plupart des webcams USB n'ont qu'un seul flux, partagé par l'aperçu et les photos. `PhotoCaptureView` gère les deux cas :

| Caméra | Origine de la photo | Résolution de la photo |
|--------|---------------------|------------------------|
| Possède son propre flux photo | Le flux photo ; l'aperçu garde son propre mode | La résolution photo choisie (par exemple 3264x2448 sur la caméra arrière d'une Surface Go) |
| Un flux partagé (la plupart des webcams USB) | Le flux d'aperçu | La résolution choisie ; l'aperçu tourne aussi à cette résolution |

`AvailableResolutions` liste les résolutions photo du flux dont proviennent les photos ; lorsqu'il s'agit du flux d'aperçu, seules les tailles que la caméra peut diffuser sans compression sont listées, de sorte que chaque entrée peut être démarrée. Lorsque les photos proviennent du flux d'aperçu, un message d'information dans le journal l'indique. Sur ces caméras, une résolution élevée signifie aussi une image d'aperçu plus grande et, sur certaines caméras, une fréquence d'images d'aperçu plus basse ; choisissez la résolution en conséquence.

Sous Android et iOS, la photo est toujours prise par la chaîne de capture d'images fixes de la plateforme, à la résolution choisie.

## Prendre et enregistrer une photo

```csharp
using SkiaSharp;

// Sous forme de SKBitmap : il vous appartient et vous devez le libérer.
using (var photo = await photoView.TakePhotoAsync())
{
    if (photo != null)
    {
        // photo.Width x photo.Height est la résolution du flux photo.
    }
}

// Ou directement dans un fichier (JPEG, qualité 85, enregistré par défaut dans la galerie d'images de l'appareil).
bool saved = await photoView.SavePhotoAsync("photo.jpg");
```

Arrêtez la caméra avec `StopCameraAsync()` et appelez `Dispose()` lorsque la vue n'est plus nécessaire.

## Utilisation dans une page .NET MAUI

Enregistrez les gestionnaires VisioForge dans `MauiProgram.cs` avec `.ConfigureMauiHandlers(handlers => handlers.AddVisioForgeHandlers())`, placez un `VisioForge.Core.UI.MAUI.PhotoCaptureView` sur la page et travaillez avec la vue principale que crée son gestionnaire :

```csharp
using VisioForge.Core.UI.MAUI;

var core = (photoCaptureView.Handler as PhotoCaptureViewHandler).Core;

var cameras = await core.GetCamerasAsync();
if (cameras.Count > 0)
{
    core.Camera = cameras[0];
    await core.StartCameraAsync();
}
```

## Applications d'exemple

- **[MAUI PhotoCapture](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Video%20Capture%20SDK%20X/MAUI/PhotoCapture)** — changement de caméra, aperçu et enregistrement de photos sous Windows, Android et iOS.
- **[Android PhotoCapture](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Video%20Capture%20SDK%20X/Android/PhotoCapture)** — la même chose dans une application native .NET pour Android.
- **[iOS PhotoCapture](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Video%20Capture%20SDK%20X/iOS/PhotoCapture)** — la même chose dans une application native .NET pour iOS.
