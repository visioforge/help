---
title: Captura de fotos con cámara en .NET MAUI — PhotoCaptureView
description: "Capture fotos a resolución completa en .NET MAUI en Windows, Android e iOS con PhotoCaptureView: cámaras, resolución, flujo de foto o vista previa."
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

# Tomar fotos con PhotoCaptureView en Windows, Android e iOS

`PhotoCaptureView` (espacio de nombres `VisioForge.Core.PhotoCapture`) es el control de cámara para fotos fijas en aplicaciones .NET MAUI y móviles nativas. Enumera las cámaras, inicia una vista previa a la resolución que usted elija y devuelve cada foto como un `SKBitmap` o la guarda en un archivo. Funciona en Windows (con un framework de destino de Windows 10, como `net10.0-windows10.0.19041.0`), Android e iOS; Mac Catalyst no es compatible.

Para fotos desde una webcam en una aplicación de escritorio de Windows creada con `VideoCaptureCore`, consulte [Captura de foto con webcam](make-photo-using-webcam.md).

## Obtener la lista de cámaras

En Windows el constructor no bloquea: las cámaras se enumeran en segundo plano, lo que tarda alrededor de un segundo (más con más cámaras conectadas), y `Cameras` permanece vacía hasta que termina. Espere a `GetCamerasAsync()` antes de leer la lista. En Android e iOS la lista está lista de inmediato y `GetCamerasAsync()` la devuelve al instante, de modo que el código posterior al constructor es el mismo en todas las plataformas (allí el constructor recibe un `Context` de Android o un marco `CGRect` de iOS).

```csharp
using VisioForge.Core.PhotoCapture;

// Windows. En Android: new PhotoCaptureView(context); en iOS: new PhotoCaptureView(frame).
var photoView = new PhotoCaptureView();

// Espera la enumeración en segundo plano en Windows; en Android e iOS devuelve al instante.
var cameras = await photoView.GetCamerasAsync();
if (cameras.Count == 0)
{
    return; // sin cámara
}

photoView.Camera = cameras[0];
```

`StartCameraAsync` también espera la enumeración, pero usted necesita la lista para elegir antes `Camera`.

Cada `CameraInfo` contiene `Name`, `Position` (frontal, trasera o desconocida), `HasFlashUnit`, el rango de zoom y `AvailableResolutions`. En Windows, cuando no se pueden leer las capacidades de un dispositivo (por ejemplo, una tarjeta de captura que rechaza la consulta o una cámara que otra aplicación usa en exclusiva), la cámara sigue en la lista, su `AvailableResolutions` está vacía y el error del dispositivo, con su HRESULT, se escribe en el registro. No se inventan resoluciones para ella.

## Elegir la resolución

Pase a `StartCameraAsync` una de las `AvailableResolutions` de la cámara, o no pase nada:

```csharp
using VisioForge.Core.Types;

// Explícita: debe ser una de photoView.Camera.AvailableResolutions.
var result = await photoView.StartCameraAsync(new Size(1920, 1080));

// O deje que el SDK elija.
// var result = await photoView.StartCameraAsync();

if (result != CameraResult.Success)
{
    // AccessDenied, ResolutionNotAvailable, AccessError, NoCameraSelected, ...
}
```

Sin resolución, el SDK toma la primera entrada de 1920 píxeles de ancho de `AvailableResolutions` y, si no la hay, la primera entrada de la lista (en Windows la lista está ordenada de mayor a menor). Si la lista está vacía, la cámara se inicia en su modo actual. Una resolución que no está en la lista devuelve `CameraResult.ResolutionNotAvailable`.

## Flujo de foto y flujo de vista previa en Windows

Algunas cámaras tienen un flujo de foto propio, separado de la vista previa: por ejemplo, las cámaras integradas de las tabletas Surface. La mayoría de las webcams USB tienen un solo flujo, compartido por la vista previa y las fotos. `PhotoCaptureView` maneja ambos casos:

| Cámara | De dónde sale la foto | Resolución de la foto |
|--------|------------------------|------------------------|
| Tiene flujo de foto propio | Del flujo de foto; la vista previa conserva su propio modo | La resolución de foto seleccionada (por ejemplo, 3264x2448 en la cámara trasera de una Surface Go) |
| Un flujo compartido (la mayoría de las webcams USB) | Del flujo de vista previa | La resolución seleccionada; la vista previa también funciona a ella |

`AvailableResolutions` enumera las resoluciones de foto del flujo del que se toman las fotos; cuando es el flujo de vista previa, solo se enumeran los tamaños que la cámara puede transmitir sin comprimir, de modo que cualquier entrada se puede iniciar. Cuando las fotos salen del flujo de vista previa, un mensaje informativo en el registro lo indica. En esas cámaras una resolución alta implica también un fotograma de vista previa más grande y, en algunas cámaras, una frecuencia de fotogramas de vista previa menor; elija la resolución teniéndolo en cuenta.

En Android e iOS la foto siempre la toma la canalización de captura de fotos fijas de la plataforma, a la resolución seleccionada.

## Tomar y guardar una foto

```csharp
using SkiaSharp;

// Como SKBitmap: le pertenece a usted y debe liberarlo.
using (var photo = await photoView.TakePhotoAsync())
{
    if (photo != null)
    {
        // photo.Width x photo.Height es la resolución del flujo de foto.
    }
}

// O directamente a un archivo (JPEG, calidad 85, guardado de forma predeterminada en la galería de imágenes del dispositivo).
bool saved = await photoView.SavePhotoAsync("photo.jpg");
```

Detenga la cámara con `StopCameraAsync()` y llame a `Dispose()` cuando ya no necesite la vista.

## Uso en una página .NET MAUI

Registre los controladores de VisioForge en `MauiProgram.cs` con `.ConfigureMauiHandlers(handlers => handlers.AddVisioForgeHandlers())`, coloque un `VisioForge.Core.UI.MAUI.PhotoCaptureView` en la página y trabaje con la vista principal que crea su controlador:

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

## Aplicaciones de ejemplo

- **[MAUI PhotoCapture](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Video%20Capture%20SDK%20X/MAUI/PhotoCapture)** — cambio de cámara, vista previa y guardado de fotos en Windows, Android e iOS.
- **[Android PhotoCapture](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Video%20Capture%20SDK%20X/Android/PhotoCapture)** — lo mismo en una aplicación nativa de .NET para Android.
- **[iOS PhotoCapture](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Video%20Capture%20SDK%20X/iOS/PhotoCapture)** — lo mismo en una aplicación nativa de .NET para iOS.
