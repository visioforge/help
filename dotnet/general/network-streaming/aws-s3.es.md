---
title: Streaming de Video y Audio a Amazon S3 en .NET SDK
description: Implemente streaming de video y audio a AWS S3 en .NET con configuración, ajustes de codificación, manejo de errores y mejores prácticas para salida de medios.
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

# Salida AWS S3

[Video Capture SDK .NET](https://www.visioforge.com/video-capture-sdk-net){ .md-button .md-button--primary target="_blank" } [Media Blocks SDK .NET](https://www.visioforge.com/media-blocks-sdk-net){ .md-button .md-button--primary target="_blank" }

[VideoCaptureCoreX](#){ .md-button } [MediaBlocksPipeline](#){ .md-button }

La funcionalidad de salida AWS S3 en los SDK de VisioForge habilita streaming directo de salida de video y audio al almacenamiento Amazon S3. Esta guía lo guiará a través de la configuración y uso de la salida AWS S3 en sus aplicaciones.

## Descripción general

La clase `AWSS3Output` es un manejador de salida especializado dentro de los SDK de VisioForge que facilita el streaming de salida de video y audio al almacenamiento Amazon Web Services (AWS) S3. Esta clase implementa `IVideoCaptureXBaseOutput` para escenarios de captura de video, junto con capacidades de procesamiento para contenido de video y audio. `VideoEditCoreX` solo genera archivos locales y no la acepta.

## Implementación de la clase

```csharp
public class AWSS3Output : IVideoCaptureXBaseOutput, IOutputVideoProcessor, IOutputAudioProcessor
```

## Características clave

La clase `AWSS3Output` proporciona una solución completa para streaming de contenido de medios a AWS S3 gestionando:

- Configuración de codificación de video
- Configuración de codificación de audio
- Procesamiento de medios personalizado
- Configuraciones específicas de AWS S3

## Propiedades

### Configuración del codificador de video

```csharp
public IVideoEncoder Video { get; set; }
```

Controla el proceso de codificación de video. El codificador de video seleccionado debe ser compatible con la configuración de sink configurada. Esta propiedad le permite especificar métodos de compresión, ajustes de calidad y otros parámetros específicos de video.

### Configuración del codificador de audio

```csharp
public IAudioEncoder Audio { get; set; }
```

Gestiona la configuración de codificación de audio. Como el codificador de video, el codificador de audio debe ser compatible con la configuración de sink. Esta propiedad habilita el control sobre calidad de audio, compresión y configuración de formato.

### Configuración de sink

```csharp
public IMediaBlockSettings Sink { get; set; }
```

Define la configuración del destino de salida. En este contexto, contiene configuraciones específicas de AWS S3 para el flujo de salida de medios.

### Bloques de procesamiento personalizado

```csharp
public MediaBlock CustomVideoProcessor { get; set; }
```

```csharp
public MediaBlock CustomAudioProcessor { get; set; }
```

Permiten procesamiento adicional de flujos de video y audio antes de que sean codificados y subidos a S3. Estos bloques pueden usarse para implementar filtros personalizados, transformaciones o análisis del contenido de medios.

### Configuración de AWS S3

```csharp
public AWSS3SinkSettings Settings { get; set; }
```

Contiene todas las opciones de configuración específicas de AWS S3, incluyendo:

- Credenciales de acceso (Access Key, Secret Access Key)
- Información de bucket y clave de objeto
- Configuración de región
- Configuración de comportamiento de carga
- Preferencias de manejo de errores

## Constructor

```csharp
public AWSS3Output(AWSS3SinkSettings settings, 
                   IVideoEncoder videoEnc, 
                   IAudioEncoder audioEnc, 
                   IMediaBlockSettings sink)
```

Crea una nueva instancia de la clase `AWSS3Output` con la configuración especificada:

- `settings`: Configuración específica de AWS S3
- `videoEnc`: Configuración del codificador de video
- `audioEnc`: Configuración del codificador de audio
- `sink`: Configuración de sink de medios

## Métodos

### Gestión de archivos

```csharp
public string GetFilename()
```

```csharp
public void SetFilename(string filename)
```

Estos métodos gestionan el objeto que se escribe en S3:

- `GetFilename()`: Devuelve el URI S3 actual, con la región, el bucket y la clave del objeto
- `SetFilename(string filename)`: Establece el objeto, como un URI completo `s3://region/bucket/key` o como una clave de objeto: en la región y el bucket del `Uri` actual cuando el sink lo acepta como un URI `s3://region/bucket/key` con clave, o si no en el bucket indicado en `AWSS3SinkSettings.Bucket`. Un `filename` nulo o vacío borra el URI, y el destino se forma con `Region`, `Bucket` y `Key`.

### Un objeto por grabación

Una salida de captura separada (`autostart: false`) toma el nombre del objeto de `StartCaptureAsync`, de modo que cada grabación va a su propio objeto:

```csharp
videoCapture.Outputs_Add(s3Output, autostart: false);
await videoCapture.StartAsync();

await videoCapture.StartCaptureAsync(0, "camera1/2026-12-23-0900.mp4");
// grabe y luego detenga la salida
await videoCapture.StopCaptureAsync(0);

await videoCapture.StartCaptureAsync(0, "camera1/2026-12-23-1000.mp4");
// grabe y luego detenga la salida
await videoCapture.StopCaptureAsync(0);
```

El nombre puede darse de dos formas:

- un URI completo `s3://region/bucket/key`, por ejemplo `s3://eu-west-1/recordings/camera1.mp4`. La región va primero, a diferencia de la forma `s3://bucket/key` que muestra la consola de AWS.
- una clave de objeto: en la región y el bucket del `Uri` actual cuando el sink lo acepta como un URI `s3://region/bucket/key` con clave, o si no en el bucket indicado en `AWSS3SinkSettings.Bucket`, por ejemplo `camera1/2026-12-23-0900.mp4`. Un `Uri` actual que el sink acepta tiene prioridad sobre `Bucket`.

Una clave de objeto se codifica en porcentaje: los espacios, `/` y los caracteres especiales se codifican automáticamente. En la forma de URI se rechaza un `?` o `#` sin codificar: escríbalos como `%3F` y `%23`. El sink rechaza un nombre que no sea ninguna de las dos formas, o una clave de objeto cuando no hay ni un bucket ni un `Uri` utilizable: `StartCaptureAsync` devuelve `false` y `OnError` indica las formas esperadas.

Si el nombre que se pasa a `StartCaptureAsync` es nulo o vacío, se mantiene el destino actual: el último nombre usado o, si aún no se usó ninguno, el `Uri` configurado, o `Region`, `Bucket` y `Key`. Un objeto que ya existe con el mismo nombre se sobrescribe.

Un `Uri` definido directamente en la configuración que el sink no puede interpretar, como `s3://bucket/key` sin región, se ignora cuando `Bucket` y `Key` están definidos: el objeto va a `Region`, `Bucket` y `Key`, y la misma `Key` sobrescribe el objeto anterior. Este respaldo solo registra un aviso cuando `Debug_Mode` está activado.

### Soporte de codificadores

Todos los codificadores son soportados. Asegúrese de que la configuración del codificador sea compatible con la configuración del sink.

## Ejemplo de uso

```csharp
// Crear configuración de sink AWS S3
var s3Settings = new AWSS3SinkSettings
{
    AccessKey = "su-clave-de-acceso",
    SecretAccessKey = "su-clave-secreta",
    Bucket = "nombre-de-su-bucket",
    Key = "clave-de-archivo-de-salida",
    Region = "us-west-1"
};

// Configurar codificadores
IVideoEncoder videoEncoder = /* su configuración de codificador de video */;
IAudioEncoder audioEncoder = /* su configuración de codificador de audio */;
IMediaBlockSettings sinkSettings = /* su configuración de sink */;

// Crear la salida AWS S3
var s3Output = new AWSS3Output(s3Settings, videoEncoder, audioEncoder, sinkSettings);

// Opcional: Configurar procesadores personalizados
s3Output.CustomVideoProcessor = /* su procesador de video personalizado */;
s3Output.CustomAudioProcessor = /* su procesador de audio personalizado */;
```

## Mejores prácticas

1. Siempre asegure que sus credenciales de AWS estén debidamente aseguradas y no codificadas directamente en la aplicación.
2. Configure intentos de reintento apropiados y tiempos de espera de solicitud basándose en sus condiciones de red y tamaños de archivo.
3. Seleccione codificadores de video y audio compatibles para su caso de uso objetivo.
4. Considere implementar procesadores personalizados para requisitos específicos como marcas de agua o normalización de audio.

## Manejo de errores

La clase trabaja en conjunto con la enumeración `S3SinkOnError` definida en `AWSS3SinkSettings`, que proporciona tres estrategias de manejo de errores:

- Abort: Detiene el proceso de carga en caso de error
- Complete: Intenta completar la carga a pesar de los errores
- DoNothing: Ignora errores durante la carga

## Componentes relacionados

- AWSS3SinkSettings: Contiene configuración detallada para conectividad AWS S3
- IVideoEncoder: Interfaz para configuración de codificación de video
- IAudioEncoder: Interfaz para configuración de codificación de audio
- IMediaBlockSettings: Interfaz para configuración de salida de medios
