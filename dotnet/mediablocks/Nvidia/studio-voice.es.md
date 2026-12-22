---
title: Mejora de voz NVIDIA Studio Voice en aplicaciones C# .NET
description: Elimine el ruido y el eco de la voz para que suene como un micrófono de estudio en GPU NVIDIA RTX con NvidiaStudioVoiceBlock y VideoCaptureCoreX.
sidebar_label: Studio Voice
tags:
  - Media Blocks SDK
  - Video Capture SDK
  - .NET
  - Windows
  - Linux
primary_api_classes:
  - NvidiaStudioVoiceBlock
  - NvidiaStudioVoiceAudioEffect
  - NvidiaStudioVoiceSettings
  - NvidiaStudioVoiceMode
  - NvidiaStudioVoiceMicProfile

---

# NVIDIA Studio Voice

[Media Blocks SDK .NET](https://www.visioforge.com/media-blocks-sdk-net){ .md-button .md-button--primary target="_blank" }

NVIDIA Studio Voice es un modelo de IA que limpia la voz en una GPU RTX. Elimina el ruido de fondo y el eco de la sala y hace que el micrófono de un portátil o de una webcam suene más parecido a uno de estudio. El SDK lo ofrece mediante `NvidiaStudioVoiceBlock` en pipelines de Media Blocks y mediante `NvidiaStudioVoiceAudioEffect` en `VideoCaptureCoreX`.

El bloque acepta audio con cualquier frecuencia de muestreo y número de canales. Lo mezcla a mono y lo remuestrea a la frecuencia del modelo, así que la salida siempre es mono. El retardo del modelo se elimina: la salida tiene el mismo número de muestras que la entrada y la voz queda sincronizada con el video.

## Requisitos

| Elemento | Requisito |
| --- | --- |
| Sistema operativo | Windows x64, Linux x64 |
| GPU | NVIDIA RTX con Tensor Cores: Turing (RTX 20) o posterior |
| Controlador | Windows 572.61 o posterior, Linux 570.26 o posterior |
| Runtime de NVIDIA | NVIDIA Audio Effects (AFX) SDK 3.0 con las funciones de Studio Voice y los modelos para su GPU |
| Paquete del SDK | `VisioForge.CrossPlatform.Core.Windows.x64` o `VisioForge.CrossPlatform.Core.Linux.x64` |

Los paquetes del SDK no incluyen el runtime de NVIDIA ni sus modelos. Instálelos en cada equipo que ejecute el efecto.

## Instalar el runtime de NVIDIA

### Windows

1. Descargue el NVIDIA Audio Effects SDK para Windows desde NVIDIA NGC y descomprímalo, por ejemplo en `C:\NVIDIA\AudioFX`.
2. Cree una clave de API de NGC en su cuenta de NGC.
3. En PowerShell, descargue las funciones y los modelos de Studio Voice. Sin `--gpu_architecture`, el script detecta la GPU:

```powershell
$Env:NGC_CLI_API_KEY = "<your-ngc-api-key>"
cd C:\NVIDIA\AudioFX\features
powershell -ExecutionPolicy Bypass -File ./download_features.ps1 `
  --effects "studio_voice_high_quality-16k,studio_voice_high_quality-48k,studio_voice_low_latency-48k"
```

Descargue solo los modos que use. El modo de alta calidad necesita sus dos modelos, de 16 kHz y de 48 kHz. El script también descarga el modelo de perfiles de micrófono que necesitan los perfiles.

### Linux

1. Descargue el NVIDIA Audio Effects SDK para Linux desde NVIDIA NGC y descomprímalo, por ejemplo en `/opt/nvidia/AudioFX`.
2. Descargue los modelos de Studio Voice para su GPU:

```bash
export NGC_API_KEY=<your-ngc-api-key>
cd /opt/nvidia/AudioFX/features
./download_features.sh --effects "studio_voice-16k studio_voice-48k"
```

Las bibliotecas CUDA propias del SDK se encuentran dentro de su carpeta; no hace falta añadirlas a `LD_LIBRARY_PATH`.

### Indicar al SDK dónde está el runtime

Asigne a `SdkPath` en la configuración la carpeta del AFX SDK, o asigne esa carpeta a la variable de entorno `AFX_SDK_ROOT`.

El runtime se carga una vez por proceso, desde la primera carpeta usada. Para usar otra carpeta, reinicie la aplicación.

El NVIDIA Audio Effects SDK y sus modelos tienen sus propias licencias de NVIDIA. La licencia de los modelos permite el uso gratuito en producción solo en un PC o estación de trabajo RTX de un solo usuario; los servidores y los equipos que atienden a varios usuarios necesitan una licencia de NVIDIA AI Enterprise. Lea ambas licencias antes de desplegar.

## Comprobar la disponibilidad

`CheckAvailability` busca el runtime, la función y el modelo para esta GPU, carga el modelo y lo ejecuta una vez sobre un bloque corto de silencio. Su estado indica lo que falta:

| Estado | Significado |
| --- | --- |
| `Available` | El efecto puede ejecutarse con esta configuración. |
| `PluginNotFound` | Falta el plugin del SDK: compruebe el paquete `VisioForge.CrossPlatform.Core` de su plataforma. |
| `RuntimeNotFound` | No hay runtime de AFX en `SdkPath` ni en `AFX_SDK_ROOT`. |
| `FeatureNotInstalled` | El runtime está, pero no la función de Studio Voice para este modo. |
| `ModelNotFound` | La función está, pero no el modelo para esta GPU, frecuencia de muestreo o perfil de micrófono. Vuelva a ejecutar el script de descarga. |
| `GpuNotSupported` | La GPU es anterior a Turing. |
| `DriverNotSupported` | No hay controlador de NVIDIA o es demasiado antiguo. |
| `Error` | Otro fallo; `Message` contiene los detalles. |

```csharp
var settings = new NvidiaStudioVoiceSettings(NvidiaStudioVoiceMode.LowLatency)
{
    SdkPath = @"C:\NVIDIA\AudioFX"
};

var availability = NvidiaStudioVoiceBlock.CheckAvailability(settings);
if (!availability.IsAvailable)
{
    Console.WriteLine($"{availability.Status}: {availability.Message}");
    return;
}
```

La comprobación carga el modelo, lo que tarda de uno a cuatro segundos. Ejecútela una vez al iniciar, no para cada archivo.

## Modos

| Modo | Uso | Retardo | Frecuencia de salida |
| --- | --- | --- | --- |
| `LowLatency` | Micrófonos en vivo, llamadas, streaming | unos 80 ms, 110 ms con perfil de micrófono | 48 kHz |
| `HighQuality` | Archivos y grabaciones | unos 6 s hasta la primera salida | 16 kHz para una fuente de 16 kHz, 48 kHz en los demás casos |

El modo de alta calidad procesa el audio en bloques de 6 segundos, por eso está pensado para archivos. El de baja latencia procesa 10 ms cada vez y sirve para audio en vivo. En ambos modos el SDK elimina el retardo propio del modelo, así que la voz mejorada coincide con la línea de tiempo original. Un pipeline en vivo comunica la latencia adicional a GStreamer y el sink la espera.

Un archivo más corto que un bloque conserva su duración exacta: al final del flujo, la cola se completa con silencio.

## Perfiles de micrófono

En el modo `LowLatency`, un perfil de micrófono da a la voz el timbre de un tipo concreto de micrófono:

`Passthrough` (sin perfil), `Bright`, `Vibrant`, `Flat`, `Full`, `Thin`, `Warm`.

Los perfiles necesitan el modelo de perfiles de micrófono junto al modelo de baja latencia. `HighQuality` no tiene perfiles: `Validate()` rechaza esa combinación.

## Configuración

| Propiedad | Valor predeterminado | Notas |
| --- | --- | --- |
| `Mode` | `LowLatency` | Un valor de `NvidiaStudioVoiceMode`. |
| `MicProfile` | `Passthrough` | Solo en modo de baja latencia. |
| `Bypass` | false | Deja pasar el audio original con la misma temporización. Se puede cambiar mientras suena el audio, útil para una comparación A/B. |
| `SdkPath` | null | Carpeta del AFX SDK. Con null se usa `AFX_SDK_ROOT`. |

`Validate()` comprueba los valores; el constructor del bloque y el efecto lo llaman y lanzan `ArgumentOutOfRangeException` o `ArgumentException` con el nombre de la propiedad incorrecta.

## Pipeline de Media Blocks

```mermaid
graph LR;
    SystemAudioSourceBlock-->NvidiaStudioVoiceBlock-->AudioRendererBlock;
```

```csharp
var pipeline = new MediaBlocksPipeline();

var device = (await DeviceEnumerator.Shared.AudioSourcesAsync())[0];
var microphone = new SystemAudioSourceBlock(device.CreateSourceSettings(device.GetDefaultFormat()));

var studioVoice = new NvidiaStudioVoiceBlock(new NvidiaStudioVoiceSettings(NvidiaStudioVoiceMode.LowLatency));

var speakers = new AudioRendererBlock();

pipeline.Connect(microphone.Output, studioVoice.Input);
pipeline.Connect(studioVoice.Output, speakers.Input);

await pipeline.StartAsync();
```

Para un archivo, use `UniversalSourceBlock` y el modo `HighQuality`. Para grabar el resultado, conecte la salida del bloque a un codificador y un sink, por ejemplo `AACEncoderBlock` y `MP4SinkBlock` junto al video, o `WAVSinkBlock`.

Para escuchar el audio original mientras el pipeline funciona:

```csharp
studioVoice.Settings.Bypass = true;
studioVoice.ApplySettings();
```

El modo, el perfil de micrófono y la carpeta del SDK se configuran antes de iniciar el pipeline.

#### Información del bloque

Nombre: NvidiaStudioVoiceBlock.

| Dirección del pin | Tipo de medio | Número de pines |
| --- | :---: | :---: |
| Entrada de audio | Audio sin comprimir | 1 |
| Salida de audio | Audio sin comprimir, mono | 1 |

## VideoCaptureCoreX

`VideoCaptureCoreX` admite Studio Voice como efecto de audio sobre el micrófono. Solo funciona en modo `LowLatency`; el efecto lanza `ArgumentException` con `HighQuality`, que retrasaría el audio en vivo 6 segundos.

```csharp
var studioVoice = new NvidiaStudioVoiceAudioEffect(new NvidiaStudioVoiceSettings
{
    MicProfile = NvidiaStudioVoiceMicProfile.Warm
});

capture.Audio_Effects_AddOrUpdate(studioVoice);
await capture.StartAsync();

// Más tarde, para comparar con el original:
studioVoice.Settings.Bypass = true;
studioVoice.OnUpdateCall();
```

Agregue el efecto antes de `StartAsync` y use `Bypass` para activarlo y desactivarlo durante la grabación. Si lo agrega durante una grabación, convierte su salida de vuelta al formato de la grabación, y el audio tiene un hueco de uno a cuatro segundos mientras se carga el modelo. Quitarlo durante una grabación se rechaza si cambió el formato, lo que ocurre con un micrófono estéreo o con uno que no funciona a 48 kHz. Quítelo cuando la captura se haya detenido.

## Medir el rendimiento

Cargar el modelo tarda de uno a cuatro segundos al iniciar el efecto. Después, mida en su hardware de destino:

- cuente el audio después del bloque con `AudioSampleGrabberBlock` y compárelo con el tiempo transcurrido;
- o pase un archivo por el bloque hacia un sink de archivo: sin renderizador, el pipeline va tan rápido como lo permita la GPU.

Cada instancia en ejecución mantiene su propio modelo en la memoria de la GPU.

La NVIDIA Studio Voice Demo de los ejemplos WPF de Media Blocks SDK muestra el tiempo de carga del modelo y la velocidad de procesamiento del audio.

## Plataformas

Windows x64 y Linux x64 con una GPU NVIDIA RTX.
