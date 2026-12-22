---
title: Estimación de la pose corporal NVIDIA en C# .NET para vídeo
description: Siga a las personas y obtenga 77 articulaciones del cuerpo, manos y pies en 2D o 3D en GPU NVIDIA RTX con NvidiaBodyPoseBlock y VideoCaptureCoreX.
sidebar_label: Body Pose
tags:
  - Media Blocks SDK
  - Video Capture SDK
  - .NET
  - Windows
  - Linux
primary_api_classes:
  - NvidiaBodyPoseBlock
  - NvidiaBodyPoseVideoEffect
  - NvidiaBodyPoseSettings
  - NvidiaBodyPoseEventArgs
  - NvidiaBodyPosePerson
  - NvidiaBodyPoseJoint

---

# NVIDIA Body Pose

[Media Blocks SDK .NET](https://www.visioforge.com/media-blocks-sdk-net){ .md-button .md-button--primary target="_blank" }

NVIDIA Body Pose ejecuta dos modelos de IA en una GPU RTX. Uno encuentra a las personas en cada fotograma y asigna a cada una un número de seguimiento que la acompaña de un fotograma a otro. El otro estima 77 articulaciones por persona: la columna, la cabeza, los brazos, cada articulación de los dedos, las piernas y los pies. En el modo 2D usted obtiene la posición de cada articulación en píxeles y una confianza. En el modo 3D obtiene además su posición en metros y su rotación, junto con la pose de reposo de la persona y la pose de la raíz (la pelvis). El SDK lo ejecuta mediante `NvidiaBodyPoseBlock` en los pipelines de Media Blocks y mediante `NvidiaBodyPoseVideoEffect` en `VideoCaptureCoreX`.

El evento `PoseEstimated` informa de cada fotograma. El bloque también puede dibujar sobre el vídeo el recuadro, los huesos y las articulaciones de cada persona, con un color por número de seguimiento. Con la superposición desactivada, el vídeo pasa sin cambios.

## Requisitos

| Elemento | Requisito |
| --- | --- |
| SO | Windows x64, o Linux x64 con GStreamer 1.24 o posterior (Ubuntu 24.04 y posteriores) |
| GPU | NVIDIA RTX con Tensor Cores: Turing (RTX 20) o posterior |
| Controlador | 570.65 o posterior en Windows, 570.26 o posterior en Linux |
| Runtime de NVIDIA | NVIDIA AR SDK 1.2 con las funciones `nvar3dbodyposeestimation` y `nvarbodydetection` y sus modelos |
| Paquete del SDK | `VisioForge.CrossPlatform.Core.Windows.x64` o `VisioForge.CrossPlatform.Core.Linux.x64` |

Los paquetes del SDK no incluyen el runtime de NVIDIA. Instálelo en cada equipo que ejecute el bloque.

## Instalar el runtime de NVIDIA

1. Descargue el NVIDIA AR SDK para Windows desde NVIDIA NGC y descomprímalo, por ejemplo en `C:\NVIDIA\ARSDK`.
2. Cree una clave de API de NGC en su cuenta de NGC.
3. En PowerShell, instale las dos funciones. El script detecta la GPU y descarga los modelos correspondientes:

```powershell
$Env:NGC_CLI_API_KEY = "<your-ngc-api-key>"
Set-ExecutionPolicy Bypass -Scope Process
cd C:\NVIDIA\ARSDK\features
.\install_feature.ps1 -features nvar3dbodyposeestimation,nvarbodydetection
```

4. Indique al SDK dónde está el runtime, de una de estas tres formas:
    - asigne a `SdkPath` en la configuración la carpeta del SDK;
    - asigne esa carpeta a la variable de entorno `NV_AR_SDK_PATH`;
    - instálelo en la carpeta predeterminada, `%ProgramFiles%\NVIDIA Corporation\NVIDIA AR SDK`.

En Linux, descomprima el NVIDIA AR SDK para Linux e instale las funciones con `features/install_feature.sh`. Allí la carpeta predeterminada es `/usr/local/ARSDK`. El GStreamer de la distribución también debe proporcionar `libgstcuda-1.0` y los elementos CUDA (`gstreamer1.0-plugins-bad` en Ubuntu).

El runtime se carga una vez por proceso, desde la primera carpeta utilizada. Para usar otra carpeta, reinicie la aplicación.

El NVIDIA AR SDK tiene su propia licencia de NVIDIA. Léala antes de implementar, sobre todo en servidores o equipos que usan varias personas.

## Comprobar la disponibilidad

`CheckAvailability` carga el runtime, comprueba la GPU y el controlador, y ejecuta los dos modelos una vez sobre un fotograma de prueba. Su estado indica lo que falta:

| Estado | Significado |
| --- | --- |
| `Available` | El bloque puede ejecutarse con esta configuración. |
| `PluginNotFound` | Falta el plugin del SDK o el plugin CUDA de GStreamer (nvcodec): compruebe el paquete `VisioForge.CrossPlatform.Core` de su plataforma y, en Linux, GStreamer 1.24 o posterior con `libgstcuda-1.0` y el paquete `gstreamer1.0-plugins-bad`. |
| `RuntimeNotFound` | No hay NVIDIA AR SDK en la carpeta indicada ni en la predeterminada. |
| `FeatureNotInstalled` | El runtime está, pero falta la estimación de la pose corporal o la detección de cuerpos. Ejecute `install_feature.ps1`. |
| `ModelNotFound` | Las funciones están, pero sus modelos faltan o se hicieron para otra GPU. Vuelva a ejecutar `install_feature.ps1` en este equipo. |
| `GpuNotSupported` | No se encontró ninguna GPU ni controlador de NVIDIA, o la GPU es anterior a Turing. |
| `DriverNotSupported` | El controlador de NVIDIA es demasiado antiguo. |
| `Error` | Otro fallo; `Message` contiene los detalles de NVIDIA. |

```csharp
var settings = new NvidiaBodyPoseSettings
{
    SdkPath = @"C:\NVIDIA\ARSDK"
};

var availability = NvidiaBodyPoseBlock.CheckAvailability(settings);
if (!availability.IsAvailable)
{
    Console.WriteLine($"{availability.Status}: {availability.Message}");
    return;
}
```

La comprobación carga los dos modelos, lo que tarda unos segundos, más en 3D. Ejecútela una vez al inicio, no para cada pipeline. Los demás efectos NVIDIA AR que ya se ejecutan en la aplicación se detienen mientras se cargan.

## Modos

| Modo | Resultados | Retardo del vídeo |
| --- | --- | --- |
| `Pose2D` (predeterminado) | Posiciones de las articulaciones en píxeles con confianza | Ninguno |
| `Pose3D` | Los resultados 2D más las posiciones 3D, la pose de reposo, las rotaciones de las articulaciones y la pose de la raíz | 119 fotogramas |

En 3D, el modelo de NVIDIA responde a un fotograma 119 fotogramas después de recibirlo: unos 4 segundos a 30 fps, 2,4 segundos a 50 fps. El bloque retiene el vídeo durante esos 119 fotogramas, de modo que cada fotograma sale del bloque junto con su propia pose y la superposición coincide con la imagen. El bloque comunica ese retardo al pipeline como latencia, por lo que el sonido sigue sincronizado con el vídeo. Al final del flujo entrega los fotogramas que aún retiene. Los fotogramas retenidos permanecen en la memoria de la GPU, unos 750 MB en 1080p.

Un archivo con sonido necesita un bloque más en 3D. El audio llega al multiplexor unos 119 fotogramas antes que su vídeo, y el multiplexor espera al vídeo. Las colas de audio cortas de la fuente se llenan, la fuente deja de leer y la canalización se detiene. Coloque un `QueueBlock` sin límites en la rama de audio, para que retenga el sonido durante todo el retardo con cualquier velocidad de fotogramas (119 fotogramas duran 4 segundos a 30 fps y 12 segundos a 10 fps):

```csharp
// Sin límites (0): la cola retiene el audio mientras el vídeo espera en el bloque Body Pose.
var audioQueue = new QueueBlock(new TeeQueueSettings { MaxSizeBuffers = 0, MaxSizeBytes = 0, MaxSizeTime = 0 });
pipeline.Connect(source.AudioOutput, audioQueue.Input);
pipeline.Connect(audioQueue.Output, audioEncoder.Input);
```

El retardo cuenta como latencia solo cuando el vídeo tiene una velocidad de fotogramas fija. Para un vídeo sin ella, el bloque registra una advertencia.

Por ese retardo, el modo 3D es más adecuado para grabaciones y análisis que para una vista previa en directo. Use 2D cuando necesite el resultado de inmediato.

El modo se lee al iniciar el pipeline. Tras una búsqueda en 3D, el bloque descarta los resultados que aún debe de fotogramas anteriores a la búsqueda, para que ningún fotograma reciba la pose de otro.

## Configuración

| Propiedad | Valor predeterminado | Notas |
| --- | --- | --- |
| `Mode` | `Pose2D` | `Pose2D` o `Pose3D`. Se lee al iniciar el pipeline. |
| `MaxPeople` | 0 | 0 estima a todas las personas detectadas, hasta 50. De 1 a 50 conserva solo ese número de las personas más grandes de cada fotograma. Cambia en el siguiente fotograma. |
| `FocalLength` | 0 | La distancia focal de la cámara en píxeles, que fija la escala de los resultados 3D. 0 usa la diagonal del fotograma, como hace NVIDIA. Cambia en el siguiente fotograma. |
| `DrawOverlay` | `false` | Dibuja sobre el vídeo el recuadro, los huesos y las articulaciones de cada persona. Cambia en el siguiente fotograma. |
| `SdkPath` | null | Carpeta del NVIDIA AR SDK. Null usa `NV_AR_SDK_PATH` y después la carpeta de instalación predeterminada. |

`Validate()` comprueba los valores. El constructor del bloque, `ApplySettings()` y el efecto lo llaman y lanzan `ArgumentOutOfRangeException` con el nombre de la propiedad incorrecta.

### Tiempo de GPU

El modelo de pose se ejecuta una vez por persona, así que el coste crece con el número de personas. En una RTX 4070 Ti en 1080p:

| | 2D | 3D |
| --- | --- | --- |
| Detección, por fotograma | unos 3 ms | unos 3 ms |
| Pose, por persona | unos 14 ms | unos 37 ms |
| 24 personas en el fotograma | unos 430 ms | unos 900 ms |

Un fotograma 720p cuesta más o menos lo mismo que uno 1080p. Para mantener una fuente en directo a la velocidad de fotogramas completa, limite el número de personas con `MaxPeople`. Conservar solo a las personas más grandes no rompe los números de seguimiento.

## Eventos de pose

`PoseEstimated` se dispara una vez por cada fotograma que sale del bloque, incluidos los fotogramas sin nadie. `NvidiaBodyPoseEventArgs` contiene:

- `Timestamp`: la posición del fotograma en el flujo. En 3D el evento llega 119 fotogramas después de que el fotograma entrara en el bloque, pero la marca de tiempo sigue siendo la del propio fotograma.
- `Mode`: el modo en que se estimaron los resultados.
- `People`: un `NvidiaBodyPosePerson` por persona, de mayor a menor cuando `MaxPeople` las limita.

Cada `NvidiaBodyPosePerson` tiene:

| Propiedad | Significado |
| --- | --- |
| `TrackId` | El número de seguimiento de NVIDIA. Acompaña a la misma persona mientras sigue a la vista. Las personas que se cruzan muy de cerca, o que salen y vuelven, pueden recibir uno nuevo. |
| `Box` | El rectángulo de la persona en píxeles del fotograma. |
| `Keypoints` | 77 entradas `NvidiaBodyPoseKeypoint`; el índice es el valor de `NvidiaBodyPoseJoint`. `person[NvidiaBodyPoseJoint.LeftWrist]` devuelve una articulación. |
| `RootTranslation`, `RootRotation` | Solo 3D: dónde está la pelvis y cómo está girado el cuerpo. Null en 2D. |

Cada `NvidiaBodyPoseKeypoint` tiene:

| Propiedad | Significado |
| --- | --- |
| `Joint` | Qué articulación es. |
| `X`, `Y` | Posición en píxeles desde la esquina superior izquierda del fotograma. Una articulación oculta también recibe una posición: la estimación del modelo. |
| `Confidence` | Aproximadamente de 0 a 1, a veces algo más de 1. Una articulación oculta o estimada tiene un valor bajo. |
| `Position3D` | Solo 3D: posición en metros. |
| `RestPosition` | Solo 3D: la posición de la articulación en la pose de reposo de la persona, en metros. |
| `Rotation` | Solo 3D: la rotación de la articulación como cuaternión unitario (X, Y, Z, W). |

Los ejes 3D son los de la cámara: X hacia la derecha, Y hacia abajo, Z alejándose de la cámara. Las distancias se obtienen del fotograma y de `FocalLength`, no de una calibración, así que trátelas como estimaciones. Indicar la distancia focal real de la cámara en píxeles las acerca a la escala real.

El evento se lanza en un hilo de streaming. Copie lo que necesite, páselo al hilo de la interfaz y regrese; no bloquee el controlador.

### Articulaciones

Las articulaciones siguen el esquema de 77 puntos de NVIDIA. Izquierda y derecha son las de la propia persona: alguien de frente a la cámara tiene el brazo izquierdo en el lado derecho de la imagen.

| Valores | Articulaciones |
| --- | --- |
| 0 a 10 | `Pelvis`, `Spine1`, `Spine2`, `Spine3`, `Neck1`, `Neck2`, `Head`, `HeadTop`, `HeadCenter`, `HeadLeft`, `HeadRight` |
| 11 a 14 | `LeftClavicle`, `LeftShoulder`, `LeftElbow`, `LeftWrist` |
| 15 a 38 | Mano izquierda: `LeftThumb1` a `LeftThumb4`, después `LeftIndex1` a `LeftIndex5`, `LeftMiddle1` a 5, `LeftRing1` a 5, `LeftPinky1` a 5 |
| 39 a 42 | `RightClavicle`, `RightShoulder`, `RightElbow`, `RightWrist` |
| 43 a 66 | Mano derecha, en el mismo orden que la izquierda |
| 67 a 71 | `LeftHip`, `LeftKnee`, `LeftAnkle`, `LeftFoot`, `LeftToe` |
| 72 a 76 | `RightHip`, `RightKnee`, `RightAnkle`, `RightFoot`, `RightToe` |

Las articulaciones de los dedos se numeran desde la muñeca hacia fuera, y la última es la punta. La columna va de `Pelvis` a `Head`, y los cuatro puntos de la cabeza cuelgan de `Head`. Cada brazo va de `Spine3` por la clavícula, el hombro y el codo hasta la muñeca, y cada dedo empieza en su muñeca. Cada pierna va de `Pelvis` por la cadera, la rodilla, el tobillo y el pie hasta la punta del pie.

## Superposición

Con `DrawOverlay` activado, el bloque dibuja en la GPU antes de que el fotograma salga: el recuadro de la persona, una línea por cada hueso y un punto por cada articulación. El grosor de las líneas y el tamaño de los puntos siguen la altura del fotograma.

Cada persona recibe uno de diez colores, elegido por su número de seguimiento, de modo que conserva su color mientras se la sigue. Como en el ejemplo de NVIDIA, una articulación solo se dibuja cuando su confianza es mayor que 0 y está dentro del recuadro ampliado una cuarta parte por cada lado. La superposición no dibuja texto.

## Pipeline de Media Blocks

```mermaid
graph LR;
    SystemVideoSourceBlock-->NvidiaBodyPoseBlock-->VideoRendererBlock;
```

```csharp
var pipeline = new MediaBlocksPipeline();

var camera = (await DeviceEnumerator.Shared.VideoSourcesAsync())[0];
var format = camera.GetHDVideoFormatAndFrameRate(out var frameRate);
var cameraSettings = new VideoCaptureDeviceSourceSettings(camera) { Format = format.ToFormat() };
cameraSettings.Format.FrameRate = frameRate;
var source = new SystemVideoSourceBlock(cameraSettings);

var bodyPose = new NvidiaBodyPoseBlock(new NvidiaBodyPoseSettings { MaxPeople = 4, DrawOverlay = true });
bodyPose.PoseEstimated += (s, e) =>
{
    foreach (var person in e.People)
    {
        var wrist = person[NvidiaBodyPoseJoint.RightWrist];
        var head = person[NvidiaBodyPoseJoint.Head];
        if (wrist.Confidence > 0.5 && wrist.Y < head.Y)
        {
            Debug.WriteLine($"{e.Timestamp} #{person.TrackId} raised the right hand");
        }
    }
};

var renderer = new VideoRendererBlock(pipeline, VideoView1);

pipeline.Connect(source.Output, bodyPose.Input);
pipeline.Connect(bodyPose.Output, renderer.Input);

await pipeline.StartAsync();
```

Para grabar el resultado, conecte la salida del bloque a un codificador y a un sink, por ejemplo `H264EncoderBlock` con `NVENCH264EncoderSettings` y `MP4SinkBlock`. El audio no pasa por el bloque y sigue sincronizado con el vídeo en ambos modos. En 3D, un archivo con sonido necesita además la cola de audio descrita en [Modos](#modos).

Para cambiar la configuración mientras se reproduce el vídeo, asígnela en `Settings` y llame a `ApplySettings()`:

```csharp
bodyPose.Settings.MaxPeople = 1;
bodyPose.Settings.DrawOverlay = false;
bodyPose.ApplySettings();
```

`MaxPeople`, `FocalLength` y `DrawOverlay` se aplican desde el siguiente fotograma. `Mode` y `SdkPath` solo se leen al iniciar el pipeline.

#### Información del bloque

Nombre: NvidiaBodyPoseBlock.

| Dirección del pin | Tipo de medio | Número de pines |
| --- | :---: | :---: |
| Entrada de vídeo | Vídeo sin comprimir | 1 |
| Salida de vídeo | Vídeo sin comprimir | 1 |

## VideoCaptureCoreX

El mismo efecto funciona en `VideoCaptureCoreX`. Añádalo antes de iniciar la captura y suscríbase a su evento `PoseEstimated`:

```csharp
var effect = new NvidiaBodyPoseVideoEffect(new NvidiaBodyPoseSettings { DrawOverlay = true });
effect.PoseEstimated += (s, e) => Debug.WriteLine($"{e.Timestamp}: {e.People.Count} people");

await capture.Video_Effects_AddOrUpdateAsync(effect);
await capture.StartAsync();
```

Para cambiar un ajuste durante la captura, asígnelo en `effect.Settings` y llame a `effect.OnUpdateCall()`.

## Exportar a JSON

El SDK no escribe archivos de poses por sí mismo; el evento contiene todo lo necesario para escribir los suyos. La demo NVIDIA Body Pose Demo escribe un objeto JSON por fotograma (JSON Lines) en el formato del ejemplo BodyPose3DApp de NVIDIA, con la marca de tiempo del fotograma y los nombres de las articulaciones añadidos:

```json
{"frame_id": 0, "timestamp_ms": 0, "keypoint_names": ["Pelvis", "Spine1", "..."],
 "detections": [{"tracking_id": 1, "bbox": [742, 138, 296, 890],
   "keypoints_2d": [[889.4, 568.1], "..."], "keypoints_confidence": [0.98, "..."],
   "keypoints_3d": [[0.02, 0.11, 4.37], "..."], "rest_pose": [[0, 0, 0], "..."],
   "joint_rotations": [[0.01, -0.12, 0.02, 0.99], "..."],
   "root_pose": {"rotation": [0.01, -0.12, 0.02, 0.99], "translation": [0.02, 0.11, 4.37]}}]}
```

Los campos 3D solo aparecen en el modo 3D. El ejemplo está partido en varias líneas para la página; en el archivo cada fotograma ocupa una línea.

## Solución de problemas

- Ejecute primero `CheckAvailability`. Su mensaje indica la carpeta en la que buscó y lo que falta allí.
- `FeatureNotInstalled` con la pose corporal instalada: la detección de cuerpos es una función aparte. Instale las dos.
- El vídeo da tirones con muchas personas en el fotograma: la GPU no llega a estimarlas todas a tiempo. Reduzca `MaxPeople` o use 2D.
- En 3D el primer fotograma llega segundos después del inicio: es el retardo de 119 fotogramas más la carga de los modelos.
- Una grabación 3D de un archivo con sonido se detiene tras unos segundos: añada el `QueueBlock` de audio descrito en [Modos](#modos).
- Con un micrófono en vivo en 3D, GStreamer puede registrar `Can't record audio fast enough` una vez mientras el bloque arranca. La grabación conserva ambas pistas.
- Las distancias 3D parecen demasiado grandes o pequeñas: asigne a `FocalLength` la distancia focal de la cámara en píxeles.

La demo NVIDIA Body Pose Demo, entre los ejemplos WPF de Media Blocks SDK, toma una cámara o un archivo, muestra los esqueletos y un resumen por persona, graba en MP4 y exporta las poses a JSONL.

## Plataformas

Windows x64 y Linux x64 con una GPU NVIDIA RTX.
