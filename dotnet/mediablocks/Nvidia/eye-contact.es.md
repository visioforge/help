---
title: NVIDIA Eye Contact y estimación de la mirada en C# .NET
description: Redirija la mirada hacia la cámara o mida hacia dónde miran las personas en GPU NVIDIA RTX con NvidiaEyeContactBlock en Media Blocks SDK y VideoCaptureCoreX.
sidebar_label: Eye Contact
tags:
  - Media Blocks SDK
  - Video Capture SDK
  - .NET
  - Windows
  - Linux
primary_api_classes:
  - NvidiaEyeContactBlock
  - NvidiaEyeContactVideoEffect
  - NvidiaEyeContactSettings
  - NvidiaEyeContactGazeEventArgs
  - NvidiaEyeContactFace

---

# NVIDIA Eye Contact

[Media Blocks SDK .NET](https://www.visioforge.com/media-blocks-sdk-net){ .md-button .md-button--primary target="_blank" }

NVIDIA Eye Contact ejecuta un modelo de IA en una GPU RTX. En el modo de redirección orienta los ojos hacia la cámara, de modo que un presentador que lee sus notas o mira otra ventana parece mirar al espectador. En el modo de estimación la imagen no cambia y usted obtiene la dirección de la mirada y la pose de la cabeza de cada rostro. El SDK lo ejecuta mediante `NvidiaEyeContactBlock` en los pipelines de Media Blocks y mediante `NvidiaEyeContactVideoEffect` en `VideoCaptureCoreX`.

Ambos modos informan de cada fotograma con el evento `GazeEstimated`. La redirección solo modifica los ojos; el resto del fotograma pasa sin cambios, al igual que el tamaño, la velocidad de fotogramas y las marcas de tiempo.

![El mismo fotograma antes y después de NVIDIA Eye Contact: a la izquierda el hombre mira hacia un lado, a la derecha sus ojos se dirigen a la cámara](eye-contact-before-after.webp)

## Requisitos

| Elemento | Requisito |
| --- | --- |
| SO | Windows x64, o Linux x64 con GStreamer 1.24 o posterior (Ubuntu 24.04 y posteriores) |
| GPU | NVIDIA RTX con Tensor Cores: Turing (RTX 20) o posterior |
| Controlador | 570.65 o posterior en Windows, 570.26 o posterior en Linux |
| Runtime de NVIDIA | NVIDIA AR SDK 1.2 con la función `nvargazeredirection` y sus modelos |
| Paquete del SDK | `VisioForge.CrossPlatform.Core.Windows.x64` o `VisioForge.CrossPlatform.Core.Linux.x64` |

Los paquetes del SDK no incluyen el runtime de NVIDIA. Instálelo en cada equipo que ejecute el efecto.

## Instalar el runtime de NVIDIA

1. Descargue NVIDIA AR SDK para Windows desde NVIDIA NGC y descomprímalo, por ejemplo en `C:\NVIDIA\ARSDK`.
2. Cree una clave de API de NGC en su cuenta de NGC.
3. En PowerShell, instale la función de redirección de la mirada. El script detecta la GPU y descarga los modelos correspondientes, junto con las funciones de detección de rostros y de puntos faciales que la redirección necesita:

```powershell
$Env:NGC_CLI_API_KEY = "<your-ngc-api-key>"
Set-ExecutionPolicy Bypass -Scope Process
cd C:\NVIDIA\ARSDK\features
.\install_feature.ps1 -features nvargazeredirection
```

4. Indique al SDK dónde está el runtime, de una de estas tres formas:
    - establezca `SdkPath` en la configuración con la carpeta del SDK;
    - establezca la variable de entorno `NV_AR_SDK_PATH` con esa carpeta;
    - instálelo en la carpeta predeterminada, `%ProgramFiles%\NVIDIA Corporation\NVIDIA AR SDK`.

En Linux, descomprima NVIDIA AR SDK para Linux e instale la función con `features/install_feature.sh`. La carpeta predeterminada es `/usr/local/ARSDK`. El GStreamer de la distribución también debe ofrecer `libgstcuda-1.0` y los elementos CUDA (`gstreamer1.0-plugins-bad` en Ubuntu).

El runtime se carga una vez por proceso, desde la primera carpeta usada. Para usar otra carpeta, reinicie la aplicación.

NVIDIA AR SDK tiene su propia licencia de NVIDIA. Léala antes de desplegar, sobre todo en servidores o en equipos que usan varias personas.

## Comprobar la disponibilidad

`CheckAvailability` carga el runtime, comprueba la GPU y el controlador, y ejecuta el efecto una vez sobre un fotograma de prueba. Su estado indica qué falta:

| Estado | Significado |
| --- | --- |
| `Available` | El efecto puede ejecutarse con esta configuración. |
| `PluginNotFound` | Falta el plugin del SDK o el plugin CUDA de GStreamer (nvcodec): revise el paquete `VisioForge.CrossPlatform.Core` de su plataforma y, en Linux, GStreamer 1.24 o posterior con `libgstcuda-1.0`, el paquete `gstreamer1.0-plugins-bad` y `libcairo2`. |
| `RuntimeNotFound` | No hay NVIDIA AR SDK en la carpeta indicada ni en la predeterminada. |
| `FeatureNotInstalled` | El runtime está, pero falta la redirección de la mirada o una de las funciones que necesita. Ejecute `install_feature.ps1`. |
| `ModelNotFound` | Las funciones están, pero faltan sus modelos o se crearon para otra GPU. Ejecute de nuevo `install_feature.ps1` en este equipo. |
| `GpuNotSupported` | No se encontró una GPU o un controlador de NVIDIA, o la GPU es anterior a Turing. |
| `DriverNotSupported` | El controlador de NVIDIA es demasiado antiguo. |
| `Error` | Otro fallo; `Message` contiene los detalles de NVIDIA. |

```csharp
var settings = new NvidiaEyeContactSettings
{
    SdkPath = @"C:\NVIDIA\ARSDK"
};

var availability = NvidiaEyeContactBlock.CheckAvailability(settings);
if (!availability.IsAvailable)
{
    Console.WriteLine($"{availability.Status}: {availability.Message}");
    return;
}
```

La comprobación carga el modelo, lo que lleva alrededor de un segundo. Ejecútela una vez al iniciar, no para cada pipeline. Los pipelines que ya ejecutan el efecto esperan hasta que la comprobación termina de cargar el modelo.

## Modos

| Modo | Imagen | Eventos |
| --- | --- | --- |
| `Redirection` (predeterminado) | Ojos orientados hacia la cámara | Cada fotograma |
| `Estimation` | Sin cambios | Cada fotograma |

Puede cambiar el modo mientras se reproduce el vídeo. El nuevo modo se aplica desde el fotograma siguiente, sin volver a cargar el modelo.

## Configuración

| Propiedad | Valor predeterminado | Notas |
| --- | --- | --- |
| `Mode` | `Redirection` | `Redirection` o `Estimation`. |
| `MultiPerson` | `false` | `false`: solo se sigue y redirige el rostro más grande. `true`: hasta 8 rostros, todos redirigidos e informados. |
| `EyeSizeSensitivity` | 3 | De 2 a 5. Ajusta la redirección al tamaño de los ojos. |
| `EnableLookAway` | `false` | Hace que los ojos se aparten de la cámara de vez en cuando, para que una mirada larga parezca menos fija. |
| `LookAwayOffsetMax` | 5 | Ángulo máximo de esa desviación, de 0 a 10 grados. |
| `LookAwayIntervalMin` | 100 | Mínimo de fotogramas entre dos desviaciones, de 1 a 600. |
| `LookAwayIntervalRange` | 250 | Margen aleatorio que se suma a ese intervalo, de 1 a 600 fotogramas. |
| `HeadYawThresholdLow`, `HeadYawThresholdHigh` | 25, 30 | Giro de la cabeza a izquierda o derecha, en grados. |
| `HeadPitchThresholdLow`, `HeadPitchThresholdHigh` | 15, 25 | Inclinación de la cabeza arriba o abajo, en grados. |
| `GazePitchThresholdLow`, `GazePitchThresholdHigh` | 20, 30 | Mirada arriba o abajo, en grados. |
| `GazeYawThresholdLow`, `GazeYawThresholdHigh` | 20, 30 | Mirada a izquierda o derecha, en grados. |
| `SdkPath` | null | Carpeta de NVIDIA AR SDK. Con null se usa `NV_AR_SDK_PATH` y después la carpeta de instalación predeterminada. |

Los umbrales fijan dónde actúa la redirección. Hasta el valor bajo los ojos se redirigen por completo, entre el valor bajo y el alto la redirección se atenúa, y más allá del valor alto los ojos quedan como están. Así, una persona que se aparta de la cámara conserva su propia mirada en lugar de quedarse mirándola. Cada umbral va de 10 a 35 grados, y el valor bajo debe ser menor que el alto.

`Validate()` comprueba los valores. El constructor del bloque, `ApplySettings()` y el efecto lo llaman y lanzan `ArgumentOutOfRangeException` o `ArgumentException` con el nombre de la propiedad incorrecta.

## Eventos de mirada

`GazeEstimated` se dispara una vez por fotograma, también en los fotogramas sin rostro. `NvidiaEyeContactGazeEventArgs` contiene:

- `Timestamp`: la posición del fotograma en la secuencia.
- `FaceDetected`: `true` cuando se encontró al menos un rostro.
- `Faces`: un `NvidiaEyeContactFace` por rostro. Sin `MultiPerson`, la lista tiene como máximo un rostro.

Cada `NvidiaEyeContactFace` tiene:

| Propiedad | Significado |
| --- | --- |
| `TrackId` | Un número que se mantiene con la misma persona de un fotograma a otro. |
| `FaceBox` | El rectángulo del rostro en píxeles del fotograma. |
| `Confidence` | La seguridad del modelo sobre los puntos faciales, de 0 a 1. |
| `GazePitch`, `GazeYaw` | Los ángulos de la mirada en grados: pitch arriba o abajo, yaw a izquierda o derecha. Si ambos están cerca de 0, la persona mira a la cámara. |
| `HeadPoseX`, `HeadPoseY`, `HeadPoseZ`, `HeadPoseW` | La rotación de la cabeza como cuaternión unitario en los ejes de cámara de OpenGL: X a la derecha, Y hacia arriba, Z hacia el espectador. |

`GazePitch` y `GazeYaw` son null cuando el modelo encuentra el rostro pero no su mirada: los ojos están cerrados o tapados, o la cabeza está demasiado girada. O los dos son null, o los dos tienen valor.

El runtime de NVIDIA no numera los rostros, así que lo hace el SDK. Cada rostro toma el `TrackId` del rostro del fotograma anterior con cuyo rectángulo más se solapa; un rostro que no se solapa con ninguno recibe un número nuevo. Cuando dos personas pasan muy cerca una de otra, sus números pueden intercambiarse. La numeración vuelve a empezar en 1 tras una búsqueda o un reinicio.

El evento se genera en un hilo de streaming. Copie lo que necesite, páselo al hilo de la interfaz y vuelva; no bloquee el controlador.

## Pipeline de Media Blocks

```mermaid
graph LR;
    SystemVideoSourceBlock-->NvidiaEyeContactBlock-->VideoRendererBlock;
```

```csharp
var pipeline = new MediaBlocksPipeline();

var camera = (await DeviceEnumerator.Shared.VideoSourcesAsync())[0];
var format = camera.GetHDVideoFormatAndFrameRate(out var frameRate);
var cameraSettings = new VideoCaptureDeviceSourceSettings(camera) { Format = format.ToFormat() };
cameraSettings.Format.FrameRate = frameRate;
var source = new SystemVideoSourceBlock(cameraSettings);

var eyeContact = new NvidiaEyeContactBlock(new NvidiaEyeContactSettings());
eyeContact.GazeEstimated += (s, e) =>
{
    foreach (var face in e.Faces)
    {
        if (face.GazePitch.HasValue)
        {
            Debug.WriteLine($"{e.Timestamp} #{face.TrackId}: pitch {face.GazePitch:F1}, yaw {face.GazeYaw:F1}");
        }
    }
};

var renderer = new VideoRendererBlock(pipeline, VideoView1);

pipeline.Connect(source.Output, eyeContact.Input);
pipeline.Connect(eyeContact.Output, renderer.Input);

await pipeline.StartAsync();
```

Para grabar el resultado, conecte la salida del bloque a un codificador y a un sumidero, por ejemplo `H264EncoderBlock` con `NVENCH264EncoderSettings` y `MP4SinkBlock`. El audio no pasa por el bloque y se mantiene sincronizado con el vídeo.

Para cambiar la configuración mientras se reproduce el vídeo, modifíquela en `Settings` y llame a `ApplySettings()`:

```csharp
eyeContact.Settings.Mode = NvidiaEyeContactMode.Estimation;
eyeContact.ApplySettings();
```

Un cambio de modo se aplica desde el fotograma siguiente. Cualquier otro cambio vuelve a cargar el modelo, y el vídeo espera alrededor de medio segundo. Los demás pipelines de la misma aplicación que usan el efecto también esperan durante esa carga, porque el runtime de NVIDIA atiende un solo efecto a la vez. `SdkPath` solo se lee al iniciar el pipeline.

#### Información del bloque

Nombre: NvidiaEyeContactBlock.

| Dirección del pin | Tipo de medio | Número de pines |
| --- | :---: | :---: |
| Entrada de vídeo | Vídeo sin comprimir | 1 |
| Salida de vídeo | Vídeo sin comprimir | 1 |

## VideoCaptureCoreX

El mismo efecto funciona en `VideoCaptureCoreX`. Añádalo antes de iniciar la captura y suscríbase a su evento `GazeEstimated`:

```csharp
var effect = new NvidiaEyeContactVideoEffect(new NvidiaEyeContactSettings());
effect.GazeEstimated += (s, e) => Debug.WriteLine($"{e.Timestamp}: {e.Faces.Count} face(s)");

await capture.Video_Effects_AddOrUpdateAsync(effect);
await capture.StartAsync();
```

Para cambiar un ajuste durante la captura, modifíquelo en `effect.Settings` y llame a `effect.OnUpdateCall()`.

## Solución de problemas

- Ejecute primero `CheckAvailability`. Su mensaje indica la carpeta revisada y qué falta en ella.
- No hay rostros en los eventos: el rostro debe verse de frente o ligeramente de lado. Un vídeo muy oscuro o borroso reduce `Confidence`, y los rostros por debajo del límite de confianza del modelo no se informan.
- Se informa del rostro pero los ojos no se redirigen: la cabeza o la mirada superan los umbrales altos. Súbalos si la cámara está lejos de la pantalla que mira la persona.
- El primer fotograma tarda: el modelo se carga cuando llega el primer fotograma. Ejecute `CheckAvailability` al iniciar para detectar problemas antes de arrancar el pipeline.

La demo NVIDIA Eye Contact Demo de los ejemplos WPF de Media Blocks SDK .NET usa una cámara o un archivo, cambia de modo durante la ejecución y muestra la mirada de cada rostro.

## Plataformas

Windows x64 y Linux x64 con una GPU NVIDIA RTX.
