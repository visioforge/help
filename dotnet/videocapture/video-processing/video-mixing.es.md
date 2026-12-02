---
title: Mezcla de video en .NET con Picture-in-Picture y Multicámara
description: Implemente Picture-in-Picture con múltiples fuentes de video en .NET usando ejemplos de código C# para mezclar flujos con layouts personalizados.
tags:
  - Video Capture SDK
  - .NET
  - VideoCaptureCoreX
  - Windows
  - macOS
  - Linux
  - Android
  - iOS
  - Capture
  - Mixing
  - IP Camera
  - Screen Capture
  - MP4
  - C#
  - NuGet
primary_api_classes:
  - VideoCaptureCoreX
  - ScreenCaptureSourceSettings
  - VideoMixerSourceSettings
  - IPCameraSourceSettings
  - VideoCaptureDeviceSourceSettings

---

# Mezclar múltiples flujos de video en aplicaciones .NET

[Video Capture SDK .NET](https://www.visioforge.com/video-capture-sdk-net){ .md-button .md-button--primary target="_blank" }

## Introducción a la mezcla de flujos de video

El SDK proporciona capacidades poderosas para mezclar varios flujos de video con diferentes resoluciones y tasas de fotogramas. Esta funcionalidad es esencial para crear aplicaciones de video profesionales que requieren efectos Picture-in-Picture, vistas multi-cámara o salidas de visualización combinadas.

## Características clave de la mezcla de video

- Combinar múltiples fuentes de video en una sola salida
- Soporte para diferentes resoluciones de video y tasas de fotogramas
- Múltiples opciones de layout (horizontal, vertical, cuadrícula, personalizado)
- Ajustes de posición y parámetros en tiempo real
- Controles de transparencia y volteo
- Soporte para diversas fuentes de entrada (cámaras, pantallas, cámaras IP)

## Motor VideoCaptureCore

El proceso de implementación implica tres pasos principales:

1. Configurar el modo de mezcla de video
2. Añadir múltiples fuentes de video
3. Configurar y ajustar parámetros de fuentes

Exploremos cada paso en detalle con ejemplos de código.

### Configurar modo de mezcla de video

El SDK soporta varios layouts predefinidos así como configuraciones personalizadas.

#### Layout de pila horizontal

Este modo organiza todas las fuentes de video horizontalmente en una fila:

```cs
VideoCapture1.PIP_Mode = PIPMode.Horizontal;
```

#### Layout de pila vertical

Este modo organiza todas las fuentes de video verticalmente en una columna:

```cs
VideoCapture1.PIP_Mode = PIPMode.Vertical;
```

#### Layout de cuadrícula (2×2)

Este modo organiza hasta cuatro fuentes de video en una cuadrícula cuadrada:

```cs
VideoCapture1.PIP_Mode = PIPMode.Mode2x2;
```

#### Layout personalizado con resolución específica

Para escenarios avanzados, puede definir un layout personalizado con dimensiones de salida precisas:

```cs
VideoCapture1.PIP_Mode = PIPMode.Custom;
VideoCapture1.PIP_CustomOutputSize_Set(1920, 1080);
```

### Añadir fuentes de video

La primera fuente configurada sirve como entrada principal, mientras que fuentes adicionales pueden añadirse usando la API PIP. `Stop`/`StopAsync` elimina y libera todas las fuentes PIP, así que vuelva a añadirlas antes de cada `StartAsync`, normalmente en el mismo controlador que inicia la captura.

#### Añadir un dispositivo de captura de video

Para incorporar una cámara u otro dispositivo de captura de video:

```cs
// Firma: (string deviceName, string format, bool useBestFormat, VideoFrameRate frameRate,
//         string crossbarInput, int left, int top, int width, int height) → bool
VideoCapture1.PIP_Sources_Add_VideoCaptureDevice(
    deviceName:     "USB Camera",                     // nombre obtenido de Video_CaptureDevices()
    format:         "1280x720 30fps",                 // string de formato, o vacío + useBestFormat=true
    useBestFormat:  false,
    frameRate:      new VideoFrameRate(30),
    input:          null,                             // nombre del crossbar input, o null
    left: 100, top: 100, width: 320, height: 240);
```

#### Añadir una fuente de cámara IP

Para cámaras basadas en red:

```cs
var fuenteCamaraIP = new IPCameraSourceSettings
{
    URL = new Uri("rtsp://192.168.1.1:554/live") // URL es Uri, no string
};

// Establecer parámetros adicionales de cámara IP según sea necesario
// Autenticación, protocolo, buffering, etc.

VideoCapture1.PIP_Sources_Add_IPCamera(
    fuenteCamaraIP,
    izquierda,
    arriba,
    ancho,
    alto);
```

#### Añadir una fuente de captura de pantalla

Para incluir escritorio o ventanas de aplicación:

```cs
ScreenCaptureSourceSettings fuentePantalla = new ScreenCaptureSourceSettings();
fuentePantalla.Mode = ScreenCaptureMode.Screen;
fuentePantalla.FullScreen = true;
VideoCapture1.PIP_Sources_Add_ScreenSource(
    fuentePantalla,
    izquierda,
    arriba,
    ancho,
    alto);
```

### Ajustes dinámicos de fuentes

Una ventaja principal del SDK es la capacidad de ajustar parámetros de fuentes en tiempo real durante la operación.

#### Reposicionar fuentes

Puede modificar la posición y dimensiones de cualquier fuente:

```cs
// SetSourcePositionAsync recibe (int index, Rectangle rect).
await VideoCapture1.PIP_Sources_SetSourcePositionAsync(
    indice,                                            // 0 es fuente principal, 1+ son fuentes adicionales
    new System.Drawing.Rectangle(izquierda, arriba, ancho, alto));
```

#### Ajustar propiedades visuales

Ajuste finamente la apariencia con controles de transparencia y orientación:

```cs
int transparencia = 127; // Rango: 0-255
bool voltearX = false;
bool voltearY = false;

// SetSourceSettingsAsync recibe (int index, int transparency, bool flipX, bool flipY, bool disabled = false).
await VideoCapture1.PIP_Sources_SetSourceSettingsAsync(
    indice,
    transparencia,
    voltearX,
    voltearY);
```

### Dependencias requeridas

Para usar la funcionalidad de mezcla de video, asegúrese de incluir los paquetes redistribuibles apropiados:

- Video capture redistributables:
  - [Paquete x86](https://www.nuget.org/packages/VisioForge.DotNet.Core.Redist.VideoCapture.x86/)
  - [Paquete x64](https://www.nuget.org/packages/VisioForge.DotNet.Core.Redist.VideoCapture.x64/)

## Motor VideoCaptureCoreX

El motor VideoCaptureCoreX es una versión más nueva del motor VideoCaptureCore que proporciona características adicionales y mejoras.

### Mezcla de video con VideoCaptureCoreX

El motor VideoCaptureCoreX ofrece un enfoque más flexible y poderoso para la mezcla de video a través de la clase `VideoMixerSourceSettings`.

#### Configuración básica

```cs
using System;
using System.Threading.Tasks;
using VisioForge.Core.Types.MediaInfo;
using VisioForge.Core.Types.X.Sources;
using VisioForge.Core.Types.X.VideoCapture;

// Crear un mezclador de video con resolución 1080p a 30fps
var mezcladorVideo = new VideoMixerSourceSettings(1920, 1080, VideoFrameRate.FPS_30);

// Inicializar el motor VideoCaptureCoreX
var captureX = new VideoCaptureCoreX();
captureX.Video_Source = mezcladorVideo;
```

#### Añadir múltiples fuentes

`ScreenCaptureD3D11SourceSettings` es una entrada del mezclador desde la versión 2026.12.2 del SDK; en las versiones anteriores use aquí la obsoleta `ScreenCaptureDX9SourceSettings`.

Puede añadir varias fuentes de video al mezclador, posicionando cada una exactamente donde se necesite:

```cs
// Rect usa (left, top, right, bottom) — NO (left, top, width, height). Width y
// Height se calculan como Right-Left / Bottom-Top, así que pasar width/height aquí
// da dimensiones negativas en cualquier rectángulo que no comience en el origen.

// Añadir una cámara como primera fuente (fondo de pantalla completa, canvas 1920×1080).
var fuenteCamara = new VideoCaptureDeviceSourceSettings();

// Configurar ajustes de cámara
// ...

mezcladorVideo.Add(fuenteCamara, new Rect(0, 0, 1920, 1080));

// Añadir una fuente de captura de pantalla en la esquina superior derecha, región 640×480.
var fuentePantalla = new ScreenCaptureD3D11SourceSettings();
fuentePantalla.CaptureCursor = true;
fuentePantalla.FrameRate = VideoFrameRate.FPS_30;

// left = 1280, top = 0, right = 1280+640 = 1920, bottom = 0+480 = 480.
mezcladorVideo.Add(fuentePantalla, new Rect(1280, 0, 1920, 480));
```

El [tutorial de pantalla y webcam en imagen dentro de imagen](../video-tutorials/screen-webcam-picture-in-picture.md) construye una aplicación WPF completa con la disposición contraria: la pantalla de fondo y la cámara en una esquina.


#### Reconfigurar fuentes antes de Start

`VideoMixerSourceSettings` es configuración — sus fuentes quedan fijadas en `StartAsync`. Para cambiar el layout muta la lista de settings (vía `Get`/`RemoveAt`/`Add`) **antes** de iniciar el pipeline:

```cs
// Inspeccionar una fuente en el índice 1 (devuelve Tuple<IVideoMixerSource, Rect, ChromaKeySettingsX>).
var (source, currentRect, chromaKey) = mezcladorVideo.Get(1);

// Intercambiar su rectángulo removiendo y re-añadiendo en su lugar.
mezcladorVideo.RemoveAt(1);
mezcladorVideo.Add(source, new Rect(0, 0, 1280, 720), chromaKey);
```

Las mismas entradas también son accesibles directamente como `mezcladorVideo.Sources`, una `List<VideoMixerSourceStream>` donde cada elemento lleva su `Source`, su `Rectangle` y sus `ChromaKeySettings` opcionales. Esa lista es lo que se escribe cuando los settings se guardan en un documento de pipeline de Media Blocks, de modo que una composición guardada se restaura con sus fuentes, sus posiciones y sus chroma keys.

Para cambios de layout **en runtime** (actualizar posición mientras el pipeline corre), baja a Media Blocks: construya su pipeline con un `VideoMixerBlock` y use sus métodos `Input_Get(Guid)` / `Input_Update(VideoMixerStream)` para mutar posición, tamaño, alpha o z-order sin reiniciar. Ver [referencia video-processing de Media Blocks](../../mediablocks/VideoProcessing/index.md) para la API de `VideoMixerBlock`.

#### Configuración de salida

Configure el destino de salida para su video mezclado:

```cs
// Configurar grabación MP4
captureX.Outputs_Add(new MP4Output("output.mp4"));

// Iniciar captura
await captureX.StartAsync();

// Detener después de un tiempo
await Task.Delay(TimeSpan.FromMinutes(5));
await captureX.StopAsync();
```

### Comparación con Motor VideoCaptureCore

| Característica | VideoCaptureCore | VideoCaptureCoreX |
|----------------|------------------|-------------------|
| Estilo de API | Enfoque basado en métodos | Orientado a objetos con clases de configuración |
| Flexibilidad | Layouts predefinidos | Posicionamiento de fuentes completamente personalizable |
| Gestión de Fuentes | API fija para añadir fuentes | Añadir cualquier fuente que implemente IVideoMixerSource |
| Rendimiento | Bueno | Mejorado con pipeline de renderizado optimizado |
| Cambios en Tiempo Real | Limitado | Manipulación completa de fuentes |

### Dependencias requeridas

Consulte la página principal de [Despliegue](../deployment.md) para las dependencias más recientes.

## Escenarios de uso avanzado

Las capacidades de mezcla de video habilitan numerosos escenarios de aplicación:

- Monitoreo de seguridad multi-cámara
- Videoconferencia con compartir pantalla, o la grabación de un webinar con la webcam sobre la pantalla ([tutorial](../video-tutorials/screen-webcam-picture-in-picture.md))
- Broadcasting con superposición de comentarista
- Presentaciones educativas con múltiples entradas
- Streams de gaming con cámara de jugador

## Consejos de solución de problemas

- Asegure que los recursos de hardware sean suficientes para el número de flujos
- Monitoree uso de CPU y memoria durante la operación
- Considere resoluciones más bajas para rendimiento más fluido con muchas fuentes
- Pruebe diferentes configuraciones de layout para resultados visuales óptimos

---
Visite nuestra página de [GitHub](https://github.com/visioforge/.Net-SDK-s-samples) para muestras de código adicionales y ejemplos de implementación.