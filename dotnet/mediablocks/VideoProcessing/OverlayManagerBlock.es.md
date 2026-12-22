---
title: Composición de superposición de video en C# .NET — guía
description: Añada superposiciones de texto, imágenes, formas y PiP a video en vivo con VisioForge Media Blocks SDK OverlayManagerBlock y gestión de capas.
tags:
  - Media Blocks SDK
  - .NET
  - MediaBlocksPipeline
  - Windows
  - macOS
  - Linux
  - Android
  - iOS
  - GStreamer
  - Playback
  - Streaming
  - Effects
  - Decklink
  - NDI Source
  - RTSP
  - NDI
  - MP4
  - GIF
  - C#
primary_api_classes:
  - OverlayManagerBlock
  - OverlayManagerShadowSettings
  - VideoView
  - FontSettings
  - IVideoView
  - IOverlayManagerDrawable

---

# Guía de uso del bloque Overlay Manager

## Descripción general

El `OverlayManagerBlock` es un componente poderoso de MediaBlocks que proporciona composición dinámica de superposiciones de video multicapa y gestión. Le permite agregar varios elementos de superposición (imágenes, texto, formas, animaciones) sobre el contenido de video con actualizaciones en tiempo real, gestión de capas y características avanzadas como sombras, rotación y control de opacidad.

## Características principales

- **Múltiples Tipos de Superposición**: Texto, texto desplazable, imágenes, secuencias de imágenes, GIFs, SVG, formas (rectángulos, círculos, triángulos, estrellas, líneas), archivos de video/URLs, video en vivo (NDI, Decklink), contenido web WebView2 (Windows), controles WPF (Windows)
- **Superposiciones de Archivos de Video**: Reproduce archivos de video o URLs de streaming como superposiciones con control completo de reproducción y salida de audio opcional
- **Superposiciones de Controles WPF**: Renderiza elementos WPF en vivo con animaciones y data binding como superposiciones de video (solo Windows)
- **Grupos de Superposiciones**: Sincroniza múltiples superposiciones para inicio/parada coordinados con soporte de precarga
- **Efectos Squeezeback**: Escala el video a un rectángulo personalizado con imagen superpuesta (estilo broadcast)
- **Transformaciones de Video**: Efectos de zoom y panorámica que transforman todo el cuadro de video
- **Soporte de Animación**: Anima la posición/escala del video con funciones de suavizado
- **Efectos de Desvanecimiento**: Fade in/out para video y elementos superpuestos
- **Gestión de Capas**: Ordenamiento por z-index para apilamiento correcto de superposiciones
- **Efectos Avanzados**: Sombras, rotación, opacidad, posicionamiento personalizado
- **Actualizaciones en Tiempo Real**: Modificación dinámica de superposiciones durante la reproducción
- **Visualización Basada en Tiempo**: Mostrar/ocultar superposiciones en marcas de tiempo específicas
- **Dibujo Personalizado**: Soporte de callback para operaciones de dibujo Cairo personalizadas, más un contrato `IOverlayManagerDrawable` para tipos de elementos definidos por el usuario
- **Fuentes de Video en Vivo**: Soporte para fuentes de red NDI y tarjetas de captura Decklink
- **Multiplataforma**: Funciona en Windows, Linux, macOS, iOS y Android

## Referencia de clase

### OverlayManagerBlock

**Namespace**: `VisioForge.Core.MediaBlocks.VideoProcessing`

```csharp
public class OverlayManagerBlock : MediaBlock, IMediaBlockInternals
```

#### Propiedades

| Propiedad | Tipo | Descripción |
|-----------|------|-------------|
| `Type` | `MediaBlockType` | Retorna `MediaBlockType.OverlayManager` |
| `Input` | `MediaBlockPad` | Pad de entrada de video |
| `Output` | `MediaBlockPad` | Pad de salida de video con superposiciones |

#### Métodos

##### Métodos estáticos

```csharp
public static bool IsAvailable()
```

Verifica si el overlay manager está disponible en el entorno actual (requiere soporte de overlay Cairo).

##### Métodos de instancia

```csharp
public void Video_Overlay_Add(IOverlayManagerElement overlay)
```

Agrega un nuevo elemento de superposición a la composición de video. Lanza `ObjectDisposedException` para un `OverlayManagerSVG`, `OverlayManagerGIF`, `OverlayManagerImage` u `OverlayManagerGroup` ya liberado, que no dibujaría nada. `Video_Overlay_Remove`, `Video_Overlay_RemoveAt` y `Video_Overlay_Clear` los liberan: cree uno nuevo para agregarlo otra vez. Un `OverlayManagerVideo` eliminado necesita `Initialize` de nuevo antes de dibujar.

```csharp
public void Video_Overlay_Remove(IOverlayManagerElement overlay)
```

Elimina un elemento de superposición específico y lo libera si implementa `IDisposable`.

```csharp
public void Video_Overlay_RemoveAt(int index)
```

Elimina una superposición en el índice especificado y la libera si implementa `IDisposable`.

```csharp
public void Video_Overlay_Clear()
```

Elimina todos los elementos de superposición y libera los que implementan `IDisposable`.

```csharp
public void Video_Overlay_Update(IOverlayManagerElement overlay)
```

Actualiza una superposición existente con sus nuevas propiedades y la mantiene activa. La superposición pasa al final de la lista. Lanza `ObjectDisposedException` en los mismos casos que `Video_Overlay_Add`.

## Tipos de elementos de superposición

### Propiedades Comunes (IOverlayManagerElement)

Todos los elementos de superposición implementan la interfaz `IOverlayManagerElement` con estas propiedades comunes:

| Propiedad | Tipo | Predeterminado | Descripción |
|-----------|------|----------------|-------------|
| `Name` | `string` | - | Nombre opcional para identificación |
| `Enabled` | `bool` | `true` | Habilitar/deshabilitar la superposición |
| `StartTime` | `TimeSpan` | `Zero` | Cuándo comenzar a mostrar (opcional) |
| `EndTime` | `TimeSpan` | `Zero` | Cuándo dejar de mostrar (opcional); `Zero` significa sin fin. fuera de sus ventanas, el `OverlayManagerFade` u `OverlayManagerPan` más cercano mantiene su estado (ver más abajo) |
| `Opacity` | `double` | `1.0` | Transparencia (0.0-1.0) |
| `Rotation` | `double` | `0.0` | Ángulo de rotación en grados (0-360) |
| `ZIndex` | `int` | `0` | Orden de capa (mayor = encima) |
| `Shadow` | `OverlayManagerShadowSettings` | - | Configuración de sombra |

Cualquiera de los dos límites temporales define por sí solo una ventana. `StartTime = TimeSpan.Zero`
con un `EndTime` distinto de cero muestra el elemento desde el principio hasta ese momento; un
`EndTime` igual a cero significa que el elemento no tiene fin. Ambos valores se comparan con la marca
de tiempo del fotograma, contada desde el arranque del pipeline, no con el reloj del sistema.

### OverlayManagerText

Muestra texto con fondo y formato opcionales.

```csharp
public class OverlayManagerText : IOverlayManagerElement
```

| Propiedad | Tipo | Predeterminado | Descripción |
|-----------|------|----------------|-------------|
| `Text` | `string` | "Hello!!!" | Texto a mostrar |
| `TextProvider` | `Func<TimeSpan, string>` | `null` | Devolución de llamada opcional por fotograma; tiene prioridad sobre `Text` |
| `X` | `int` | `100` | X de la esquina superior izquierda, en píxeles. `0` es el borde izquierdo del fotograma. |
| `Y` | `int` | `100` | Y de la esquina superior izquierda, en píxeles. `0` es el borde superior; la primera línea queda visible. |
| `Font` | `FontSettings` | Predeterminado del sistema | Configuración de fuente |
| `Color` | `SKColor` | `Red` | Color del texto |
| `Background` | `IOverlayManagerBackground` | `null` | Fondo opcional |
| `CustomWidth` | `int` | `0` | Ancho de límite personalizado (0 = auto) |
| `CustomHeight` | `int` | `0` | Alto de límite personalizado (0 = auto) |

**Ejemplo:**

```csharp
var text = new OverlayManagerText("¡Hola Mundo!", 100, 100);
text.Color = SKColors.White;
text.Font.Size = 48;
text.Font.Name = "Arial";
text.Shadow = new OverlayManagerShadowSettings(true, depth: 5, direction: 45);
overlayManager.Video_Overlay_Add(text);
```

#### Texto que cambia en cada fotograma

El texto se redibuja en cada fotograma, por lo que no hay paso de «aplicar» ni hace falta quitar y
volver a añadir el elemento. Hay dos formas de mantenerlo al día, y ninguna toca el pipeline:

**Asignar `Text` cada vez que cambie el valor.** Seguro desde cualquier hilo; el nuevo valor aparece
en el siguiente fotograma. Úselo cuando las actualizaciones las provocan sus propios eventos.

```csharp
// Desde una devolución de llamada de sensor, un evento de interfaz, un hilo de fondo: donde sea.
text.Text = $"Sensor: {reading:F1}";
```

**Definir `TextProvider` cuando el texto deba reconstruirse en cada fotograma**: un reloj, un contador
de fotogramas o una plantilla que mezcle varios valores en vivo. La devolución de llamada recibe la
marca de tiempo del fotograma, contada desde el arranque del pipeline.

```csharp
var text = new OverlayManagerText(string.Empty, 40, 40);
text.Color = SKColors.Yellow;
text.Font.Size = 28;

text.TextProvider = ts => "Cámara 1\nOperador: demo\nREC\n"
    + $"Sensor {_sensorValue:F1}   {DateTime.Now:HH:mm:ss}   {ts:hh\\:mm\\:ss}";

overlayManager.Video_Overlay_Add(text);
```

Ambas vías son baratas: la maquetación del texto (división en líneas y medidas) se cachea en el
elemento y solo se recalcula cuando la cadena, la fuente o la geometría cambian de verdad, así que un
valor que no varía no cuesta nada adicional.

Tres reglas para `TextProvider`:

- Se ejecuta en el hilo de streaming de GStreamer, **mientras la lista de superposiciones está
  bloqueada**, con el mismo bloqueo que toman `Video_Overlay_Add` y `Video_Overlay_Remove`. Por eso
  bloquearse ahí sobre otro hilo arriesga un interbloqueo, no solo un fotograma perdido: llamar a
  `Dispatcher.Invoke` para leer un valor de la interfaz se bloquea del todo si el hilo de interfaz
  está justo añadiendo o quitando una superposición. Lea en su lugar un campo que el hilo de
  interfaz ya haya escrito, como en el ejemplo anterior.
- Devolver `null` recae en `Text`. Una devolución de llamada que lance una excepción se registra una
  sola vez y después **ya no se vuelve a llamar**: el elemento recae en `Text`, porque reintentarla
  en cada fotograma desenrollaría una excepción al ritmo de los fotogramas mientras se mantiene el
  bloqueo de las superposiciones. Volver a asignar `TextProvider` la reactiva, incluida
  la misma instancia del delegado.
- `OverlayManagerDateTime` hereda la propiedad, y su token `[DATETIME]` se sustituye dentro de lo que
  haya devuelto la devolución de llamada.

Para todo lo que vaya más allá del texto -formas personalizadas, indicadores, mapas de bits
compuestos- use [OverlayManagerCallback](#overlaymanagercallback), que le entrega el contexto Cairo
del fotograma.

### OverlayManagerImage

Muestra imágenes estáticas con modos de estiramiento.

```csharp
public class OverlayManagerImage : IOverlayManagerElement, IDisposable
```

| Propiedad | Tipo | Predeterminado | Descripción |
|-----------|------|----------------|-------------|
| `X` | `int` | - | Posición X |
| `Y` | `int` | - | Posición Y |
| `Width` | `int` | - | Ancho de visualización (0 = original) |
| `Height` | `int` | - | Alto de visualización (0 = original) |
| `StretchMode` | `OverlayManagerImageStretchMode` | `None` | Modo de escalado de imagen |

**Modos de Estiramiento:**

- `None` - Tamaño original
- `Stretch` - Llenar área objetivo (puede distorsionar)
- `Letterbox` - Ajustar dentro del área (mantener relación de aspecto)
- `CropToFill` - Llenar área recortando (mantener relación de aspecto)

**Constructores:**

```csharp
// Desde archivo
new OverlayManagerImage(string filename, int x, int y, double alpha = 1.0)

// Desde bitmap de SkiaSharp
new OverlayManagerImage(SKBitmap image, int x, int y, double alpha = 1.0)

// Desde System.Drawing.Bitmap (solo Windows)
new OverlayManagerImage(System.Drawing.Bitmap image, int x, int y, double alpha = 1.0)
```

**Ejemplo:**

```csharp
var image = new OverlayManagerImage("logo.png", 10, 10);
image.StretchMode = OverlayManagerImageStretchMode.Letterbox;
image.Width = 200;
image.Height = 100;
overlayManager.Video_Overlay_Add(image);
```

### OverlayManagerGIF

Muestra imágenes GIF animadas.

```csharp
public class OverlayManagerGIF : IOverlayManagerElement, IDisposable
```

| Propiedad | Tipo | Descripción |
|-----------|------|-------------|
| `Position` | `SKPoint` | Posición del GIF |
| `AnimationLength` | `TimeSpan` | Duración total de la animación |

**Ejemplo:**

```csharp
var gif = new OverlayManagerGIF("animacion.gif", new SKPoint(150, 150));
overlayManager.Video_Overlay_Add(gif);
```

### OverlayManagerImageSequence

Muestra una secuencia de imágenes, cada una mostrada durante una duración especificada, con soporte para bucle, animación, efectos de desvanecimiento y todas las propiedades estándar de superposición.

```csharp
public class OverlayManagerImageSequence : IOverlayManagerElement, IDisposable
```

| Propiedad         | Tipo                             | Predeterminado | Descripción                                        |
|-------------------|----------------------------------|----------------|----------------------------------------------------|
| `X`               | `int`                            | -              | Posición X                                         |
| `Y`               | `int`                            | -              | Posición Y                                         |
| `Width`           | `int`                            | `0`            | Ancho de visualización (0 = original)              |
| `Height`          | `int`                            | `0`            | Alto de visualización (0 = original)               |
| `Loop`            | `bool`                           | `true`         | Reiniciar secuencia después del último cuadro      |
| `StretchMode`     | `OverlayManagerImageStretchMode` | `None`         | Modo de escalado de imagen                         |
| `AnimationLength` | `TimeSpan`                       | -              | Duración total de todos los cuadros (solo lectura) |
| `FrameCount`      | `int`                            | -              | Número de cuadros cargados (solo lectura)          |

**Propiedades de Animación:**

| Propiedad             | Tipo                      | Predeterminado | Descripción                            |
|-----------------------|---------------------------|----------------|----------------------------------------|
| `AnimationEnabled`    | `bool`                    | `false`        | Habilitar animación de posición/tamaño |
| `TargetX`             | `int`                     | `0`            | X destino de la animación              |
| `TargetY`             | `int`                     | `0`            | Y destino de la animación              |
| `TargetWidth`         | `int`                     | `0`            | Ancho destino (0 = mantener actual)    |
| `TargetHeight`        | `int`                     | `0`            | Alto destino (0 = mantener actual)     |
| `AnimationStartTime`  | `TimeSpan`                | `Zero`         | Tiempo de inicio de la animación       |
| `AnimationEndTime`    | `TimeSpan`                | `Zero`         | Tiempo de fin de la animación          |
| `Easing`              | `OverlayManagerPanEasing` | `Linear`       | Función de suavizado de posición       |

**Propiedades de Desvanecimiento:**

| Propiedad       | Tipo                      | Predeterminado | Descripción                                |
|-----------------|---------------------------|----------------|--------------------------------------------|
| `FadeEnabled`   | `bool`                    | `false`        | Habilitar animación de desvanecimiento     |
| `FadeType`      | `OverlayManagerFadeType`  | `FadeIn`       | Dirección del desvanecimiento              |
| `FadeStartTime` | `TimeSpan`                | `Zero`         | Tiempo de inicio del desvanecimiento       |
| `FadeEndTime`   | `TimeSpan`                | `Zero`         | Tiempo de fin del desvanecimiento          |
| `FadeEasing`    | `OverlayManagerPanEasing` | `Linear`       | Función de suavizado                       |

**Constructores:**

```csharp
// Básico: solo posición
new OverlayManagerImageSequence(IEnumerable<ImageSequenceItem> items, int x, int y)

// Completo: posición, tamaño y modo de escalado
new OverlayManagerImageSequence(
    IEnumerable<ImageSequenceItem> items,
    int x, int y,
    int width, int height,
    OverlayManagerImageStretchMode stretchMode = None)
```

**Métodos:**

```csharp
// Agregar un cuadro dinámicamente durante la reproducción
void AddFrame(string filename, TimeSpan duration)

// Iniciar animación de posición/tamaño
void StartAnimation(int targetX, int targetY, int targetWidth, int targetHeight,
    TimeSpan startTime, TimeSpan duration, OverlayManagerPanEasing easing = Linear)

// Obtener posición/tamaño interpolado en el tiempo dado
(int X, int Y, int Width, int Height) GetCurrentRect(TimeSpan currentTime)

// Efectos de desvanecimiento
void StartFadeIn(TimeSpan startTime, TimeSpan duration, OverlayManagerPanEasing easing = Linear)
void StartFadeOut(TimeSpan startTime, TimeSpan duration, OverlayManagerPanEasing easing = Linear)
double GetCurrentOpacity(TimeSpan currentTime)
```

**Ejemplo - Secuencia de Imágenes Básica:**

```csharp
// Definir imágenes con duraciones por cuadro
var items = new List<ImageSequenceItem>
{
    new ImageSequenceItem("diapositiva1.png", TimeSpan.FromSeconds(3)),
    new ImageSequenceItem("diapositiva2.png", TimeSpan.FromSeconds(2)),
    new ImageSequenceItem("diapositiva3.png", TimeSpan.FromSeconds(4))
};

// Crear secuencia en posición (100, 100), escalada a 320x240
var sequence = new OverlayManagerImageSequence(items, 100, 100, 320, 240)
{
    Loop = true,
    Opacity = 0.9,
    ZIndex = 5,
    Name = "SlideShow"
};

overlayManager.Video_Overlay_Add(sequence);
```

**Ejemplo - Con Animación y Desvanecimiento:**

```csharp
// Animar la secuencia desde arriba a la izquierda hacia el centro en 3 segundos
sequence.StartAnimation(
    targetX: 400, targetY: 200,
    targetWidth: 640, targetHeight: 480,
    startTime: TimeSpan.FromSeconds(2),
    duration: TimeSpan.FromSeconds(3),
    easing: OverlayManagerPanEasing.EaseInOut);

// Aparecer gradualmente durante los primeros 1.5 segundos
sequence.StartFadeIn(
    startTime: TimeSpan.Zero,
    duration: TimeSpan.FromSeconds(1.5),
    easing: OverlayManagerPanEasing.EaseOut);
```

**Ejemplo - Agregar cuadros dinámicamente:**

```csharp
// Agregar un nuevo cuadro a una secuencia en ejecución
sequence.AddFrame("slide4.png", TimeSpan.FromSeconds(2.5));
```

**Métodos de Conveniencia en OverlayManagerBlock:**

```csharp
// Agregar superposición de secuencia de imágenes
var element = overlayManager.Video_Overlay_AddImageSequence(
    items, x: 100, y: 100, width: 320, height: 240,
    loop: true, name: "SlideShow");

// Actualizar posición
overlayManager.Video_Overlay_UpdateImageSequencePosition(
    "SlideShow", x: 200, y: 150, width: 400, height: 300);

// Animar posición/tamaño
overlayManager.Video_Overlay_AnimateImageSequence(
    "SlideShow", targetX: 500, targetY: 300, targetWidth: 640, targetHeight: 480,
    startTime: currentPosition, duration: TimeSpan.FromSeconds(2),
    easing: OverlayManagerPanEasing.EaseInOut);

// Efectos de desvanecimiento
overlayManager.Video_Overlay_ImageSequenceFadeIn(
    "SlideShow", startTime: currentPosition, duration: TimeSpan.FromSeconds(1));
overlayManager.Video_Overlay_ImageSequenceFadeOut(
    "SlideShow", startTime: currentPosition, duration: TimeSpan.FromSeconds(1));
```

#### ImageSequenceItem

Representa un cuadro de imagen individual en una secuencia de imágenes.

```csharp
public class ImageSequenceItem
```

| Propiedad  | Tipo       | Descripción                               |
|------------|------------|-------------------------------------------|
| `Filename` | `string`   | Ruta completa al archivo de imagen        |
| `Duration` | `TimeSpan` | Duración de visualización de esta imagen  |

```csharp
// Constructores
new ImageSequenceItem()
new ImageSequenceItem(string filename, TimeSpan duration)
```

### OverlayManagerDateTime

Muestra fecha/hora actual con formato personalizado.

```csharp
public class OverlayManagerDateTime : IOverlayManagerElement
```

| Propiedad | Tipo | Predeterminado | Descripción |
|-----------|------|----------------|-------------|
| `Text` | `string` | "[DATETIME]" | Plantilla de texto |
| `Format` | `string` | "MM/dd/yyyy HH:mm:ss" | Formato de DateTime |
| `X` | `int` | `100` | Posición X |
| `Y` | `int` | `100` | Posición Y |
| `Font` | `FontSettings` | Predeterminado del sistema | Configuración de fuente |
| `Color` | `SKColor` | `Red` | Color del texto |

**Ejemplo:**

```csharp
var dateTime = new OverlayManagerDateTime();
dateTime.Format = "yyyy-MM-dd HH:mm:ss";
dateTime.X = 10;
dateTime.Y = 30;
overlayManager.Video_Overlay_Add(dateTime);
```

### OverlayManagerScrollingText

Muestra texto desplazable que se mueve a través del video en una dirección especificada.

```csharp
public class OverlayManagerScrollingText : IOverlayManagerElement
```

| Propiedad | Tipo | Predeterminado | Descripción |
|-----------|------|----------------|-------------|
| `Text` | `string` | "Scrolling Text" | Texto a mostrar |
| `X` | `int` | `0` | Posición X del área de desplazamiento |
| `Y` | `int` | `100` | Posición Y del área de desplazamiento |
| `Width` | `int` | `0` | Ancho del área de desplazamiento (0 = usa DefaultWidth) |
| `Height` | `int` | `0` | Alto del área de desplazamiento (0 = auto según fuente) |
| `DefaultWidth` | `int` | `1920` | Ancho predeterminado cuando Width es 0 (configurar al ancho del video) |
| `DefaultHeight` | `int` | `1080` | Alto predeterminado cuando Height es 0 para desplazamiento vertical |
| `Speed` | `int` | `5` | Velocidad de desplazamiento en píxeles por cuadro |
| `Direction` | `ScrollDirection` | `RightToLeft` | Dirección de desplazamiento |
| `Font` | `FontSettings` | Predeterminado del sistema | Configuración de fuente |
| `Color` | `SKColor` | `White` | Color del texto |
| `BackgroundTransparent` | `bool` | `true` | Si el fondo es transparente |
| `BackgroundColor` | `SKColor` | `Black` | Color de fondo (cuando no es transparente) |
| `Infinite` | `bool` | `true` | Repetir desplazamiento infinitamente |
| `TextRestarted` | `EventHandler` | `null` | Se llama cuando el texto vuelve al inicio |

**Enumeración ScrollDirection:**

- `LeftToRight` - El texto se desplaza de izquierda a derecha
- `RightToLeft` - El texto se desplaza de derecha a izquierda
- `BottomToTop` - El texto se desplaza de abajo hacia arriba
- `TopToBottom` - El texto se desplaza de arriba hacia abajo

**Ejemplo:**

```csharp
// Crear un texto desplazable estilo ticker de noticias
var scrollingText = new OverlayManagerScrollingText(
    "Última hora: VisioForge Media Framework ahora soporta superposiciones de texto desplazable!",
    x: 0,
    y: 50,
    speed: 3,
    direction: ScrollDirection.RightToLeft);

scrollingText.Font.Size = 24;
scrollingText.Color = SKColors.Yellow;
scrollingText.BackgroundTransparent = false;
scrollingText.BackgroundColor = SKColors.DarkBlue;

// Establecer el ancho predeterminado para coincidir con la resolución de video
// Se usa cuando Width no está configurado explícitamente
scrollingText.DefaultWidth = 1920; // Ancho Full HD

// O configurar Width directamente para un ancho específico del área de desplazamiento
// scrollingText.Width = 1920;

// Agregar manejador de evento para cuando el texto se reinicie
scrollingText.TextRestarted += (sender, e) => {
    Console.WriteLine("El texto desplazable se reinició");
};

overlayManager.Video_Overlay_Add(scrollingText);

// Para reiniciar la posición de desplazamiento
scrollingText.Reset();

// Para actualizar después de cambiar texto o fuente
scrollingText.Text = "Texto de noticias actualizado...";
scrollingText.Update();
```

### Superposiciones de video

El Overlay Manager soporta superposiciones de video de múltiples fuentes, incluyendo archivos de video/URLs, tarjetas de captura Decklink y fuentes de red NDI. Las superposiciones de video se reproducen dentro de la composición con control completo de reproducción.

#### OverlayManagerVideo

Reproduce archivos de video o URLs de streaming como superposiciones en la composición de video. Cada superposición de video ejecuta su propio pipeline de reproducción interno con salida de audio opcional.

```csharp
public class OverlayManagerVideo : IOverlayManagerElement, IDisposable
```

| Propiedad | Tipo | Predeterminado | Descripción |
|-----------|------|----------------|-------------|
| `Source` | `string` | - | Ruta del archivo de video o URL |
| `X` | `int` | - | Posición X |
| `Y` | `int` | - | Posición Y |
| `Width` | `int` | - | Ancho de superposición |
| `Height` | `int` | - | Alto de superposición |
| `Loop` | `bool` | `true` | Si el video se repite en bucle |
| `PlaybackRate` | `double` | `1.0` | Velocidad de reproducción (1.0 = normal) |
| `StretchMode` | `OverlayManagerImageStretchMode` | `Letterbox` | Cómo ajustar el video |
| `VideoView` | `IVideoView` | `null` | Ventana de vista previa de video externa opcional |
| `VideoRendererSettings` | `VideoRendererSettingsX` | `null` | Configuración del renderizador para VideoView (`null`: Direct3D 11 en Windows; no se usa con un VideoView de WPF) |
| `AudioOutput` | `AudioOutputDeviceInfo` | `null` | Dispositivo de salida de audio (null = descartar audio) |
| `AudioOutput_Volume` | `double` | `1.0` | Volumen de audio (0.0-1.0+, superior a 1.0 amplifica) |
| `AudioOutput_Mute` | `bool` | `false` | Silenciar salida de audio |

Como todos los elementos de superposición, admite las propiedades comunes de `IOverlayManagerElement`, incluida la ventana de visibilidad `StartTime`/`EndTime` — consulte [Propiedades Comunes](#propiedades-comunes-ioverlaymanagerelement).

**Métodos:**

- `Initialize(bool autoStart)` - Inicializar el pipeline de video. Si `autoStart` es true, comienza la reproducción inmediatamente; si es false, precarga en estado PAUSED.
- `Play()` - Iniciar o reanudar reproducción de video
- `Pause()` - Pausar reproducción de video
- `Stop()` - Detener reproducción de video
- `Seek(TimeSpan position)` - Ir a una posición específica en el video
- `UpdateSource(string source)` - Cambiar la fuente de video dinámicamente
- `Dispose()` - Liberar recursos

**Ejemplo - Superposición de Archivo de Video:**

```csharp
// Crear una superposición de archivo de video
var videoOverlay = new OverlayManagerVideo(
    source: "intro.mp4",
    x: 100,
    y: 100,
    width: 640,
    height: 360)
{
    Loop = true,
    Opacity = 0.9,
    StretchMode = OverlayManagerImageStretchMode.Letterbox,
    StartTime = TimeSpan.FromSeconds(5),   // mostrar desde los 5 s del video principal
    EndTime = TimeSpan.FromSeconds(30),    // ocultar después de los 30 s
    ZIndex = 5
};

// Opcionalmente habilitar salida de audio
var audioOutputs = await AudioRendererBlock.GetDevicesAsync(AudioOutputDeviceAPI.DirectSound);
videoOverlay.AudioOutput = audioOutputs[0];
videoOverlay.AudioOutput_Volume = 0.5;

// Inicializar y agregar al overlay manager
if (videoOverlay.Initialize(autoStart: true))
{
    overlayManager.Video_Overlay_Add(videoOverlay);
}

// Controlar reproducción en tiempo de ejecución
videoOverlay.Pause();
videoOverlay.Seek(TimeSpan.FromSeconds(10));
videoOverlay.Play();

// Cambiar fuente dinámicamente
videoOverlay.UpdateSource("outro.mp4");

// Limpiar cuando termine
videoOverlay.Stop();
videoOverlay.Dispose();
```

**Ejemplo - Picture-in-Picture:**

```csharp
// Crear un video PiP pequeño en la esquina
var pipVideo = new OverlayManagerVideo(
    source: "camera_feed.mp4",
    x: 20,
    y: 20,
    width: 240,
    height: 135)
{
    Loop = true,
    Opacity = 0.9,
    StretchMode = OverlayManagerImageStretchMode.Letterbox,
    ZIndex = 100,
    Shadow = new OverlayManagerShadowSettings
    {
        Enabled = true,
        Color = SKColors.DarkGray,
        Opacity = 0.7,
        BlurRadius = 8,
        Depth = 3,
        Direction = 45
    }
};

if (pipVideo.Initialize(autoStart: true))
{
    overlayManager.Video_Overlay_Add(pipVideo);
}
```

**Ejemplo - Superposición de URL de Streaming:**

```csharp
// Superponer un stream de red
var streamOverlay = new OverlayManagerVideo(
    source: "rtsp://192.168.1.21:554/Streaming/Channels/101",
    x: 400,
    y: 50,
    width: 320,
    height: 240)
{
    Loop = false,
    StretchMode = OverlayManagerImageStretchMode.Letterbox,
    ZIndex = 10
};

if (streamOverlay.Initialize(autoStart: true))
{
    overlayManager.Video_Overlay_Add(streamOverlay);
}
```

**Video transparente**

Un WebM VP8 o VP9 con canal alfa (`yuva420p`) se dibuja con esa alfa, incluidos los bordes suaves y los fundidos. H.264 en un MP4 no tiene canal alfa, así que permanece opaco.

Remotion escribe ese archivo con `--image-format=png --pixel-format=yuva420p --codec=vp8` (o `--codec=vp9`).

#### OverlayManagerDecklinkVideo

Captura y muestra video de tarjetas de captura Blackmagic Decklink.

```csharp
public class OverlayManagerDecklinkVideo : IOverlayManagerElement
```

| Propiedad | Tipo | Predeterminado | Descripción |
|-----------|------|----------------|-------------|
| `DecklinkSettings` | `DecklinkVideoSourceSettings` | - | Configuración del dispositivo Decklink |
| `X` | `int` | - | Posición X |
| `Y` | `int` | - | Posición Y |
| `Width` | `int` | - | Ancho de superposición |
| `Height` | `int` | - | Alto de superposición |
| `StretchMode` | `OverlayManagerImageStretchMode` | `Letterbox` | Cómo ajustar el video |
| `VideoView` | `IVideoView` | `null` | Vista previa de video opcional |
| `VideoRendererSettings` | `VideoRendererSettingsX` | `null` | Configuración del renderizador (`null`: Direct3D 11 en Windows) |

**Ejemplo:**

```csharp
// Obtener dispositivos Decklink
var devices = await DecklinkVideoSourceBlock.GetDevicesAsync();
var decklinkSettings = new DecklinkVideoSourceSettings(devices[0]);
decklinkSettings.Mode = DecklinkMode.HD1080p2997;

// Crear superposición Decklink
var decklinkOverlay = new OverlayManagerDecklinkVideo(
    decklinkSettings, 
    x: 10, 
    y: 10, 
    width: 640, 
    height: 360);

// Inicializar y agregar al overlay manager
if (decklinkOverlay.Initialize(autoStart: true))
{
    overlayManager.Video_Overlay_Add(decklinkOverlay);
}

// Limpiar cuando termine
decklinkOverlay.Stop();
decklinkOverlay.Dispose();
```

#### OverlayManagerNDIVideo

Captura y muestra video de fuentes NDI (Network Device Interface).

No disponible en iOS: el runtime GStreamer de iOS del SDK no incluye el plugin NDI.

```csharp
public class OverlayManagerNDIVideo : IOverlayManagerElement
```

| Propiedad | Tipo | Predeterminado | Descripción |
|-----------|------|----------------|-------------|
| `NDISettings` | `NDISourceSettings` | - | Configuración de fuente NDI |
| `X` | `int` | - | Posición X |
| `Y` | `int` | - | Posición Y |
| `Width` | `int` | - | Ancho de superposición |
| `Height` | `int` | - | Alto de superposición |
| `StretchMode` | `OverlayManagerImageStretchMode` | `Letterbox` | Cómo ajustar el video |
| `VideoView` | `IVideoView` | `null` | Vista previa de video opcional |
| `VideoRendererSettings` | `VideoRendererSettingsX` | `null` | Configuración del renderizador (`null`: Direct3D 11 en Windows) |

**Ejemplo:**

```csharp
// Descubrir fuentes NDI en la red
var ndiSources = await DeviceEnumerator.Shared.NDISourcesAsync();
var ndiSettings = await NDISourceSettings.CreateAsync(
    null, 
    ndiSources[0].Name, 
    ndiSources[0].URL);

// Crear superposición NDI
var ndiOverlay = new OverlayManagerNDIVideo(
    ndiSettings, 
    x: 10, 
    y: 10, 
    width: 640, 
    height: 360);

// Inicializar y agregar al overlay manager
if (ndiOverlay.Initialize(autoStart: true))
{
    overlayManager.Video_Overlay_Add(ndiOverlay);
}

// Limpiar cuando termine
ndiOverlay.Stop();
ndiOverlay.Dispose();
```

**Métodos Comunes para Superposiciones de Video:**

- `Initialize(bool autoStart)` - Inicializar el pipeline de video
- `Play()` - Iniciar o reanudar reproducción/captura de video
- `Pause()` - Pausar reproducción/captura de video
- `Stop()` - Detener reproducción/captura de video
- `Dispose()` - Limpiar recursos

**Métodos Adicionales (solo OverlayManagerVideo):**

- `Seek(TimeSpan position)` - Ir a una posición específica
- `UpdateSource(string source)` - Cambiar la fuente de video dinámicamente

### OverlayManagerWPFControl (solo Windows)

Renderiza un `FrameworkElement` de WPF como superposición de video. Esto permite usar cualquier árbol visual de WPF — incluyendo controles con animaciones Storyboard, data binding y layouts complejos — como superposición. El elemento se captura periódicamente a una tasa de refresco configurable.

> **Nota**: Este tipo de superposición solo está disponible en Windows (target de compilación `NET_WINDOWS`).

```csharp
public class OverlayManagerWPFControl : IOverlayManagerElement, IDisposable
```

| Propiedad | Tipo | Predeterminado | Descripción |
|-----------|------|----------------|-------------|
| `ElementFactory` | `Func<FrameworkElement>` | - | Fábrica que crea el elemento WPF en el hilo STA interno |
| `X` | `int` | - | Posición X |
| `Y` | `int` | - | Posición Y |
| `Width` | `int` | - | Ancho de superposición (debe ser > 0) |
| `Height` | `int` | - | Alto de superposición (debe ser > 0) |
| `StretchMode` | `OverlayManagerImageStretchMode` | `Stretch` | Cómo ajustar el control renderizado |
| `RefreshRate` | `int` | `15` | Capturas por segundo (1-60) |
| `Dpi` | `double` | `96` | DPI para renderizado |

**Métodos:**

- `Initialize()` - Inicializar la superposición de control WPF y comenzar renderizado periódico
- `InvokeOnUIThread(Action action)` - Ejecutar una acción en el hilo STA de WPF para actualizaciones seguras en tiempo de ejecución
- `InvokeOnUIThread<T>(Func<T> func)` - Ejecutar una función en el hilo STA de WPF y retornar el resultado
- `Dispose()` - Liberar recursos

**Método de Conveniencia en OverlayManagerBlock:**

```csharp
public OverlayManagerWPFControl Video_Overlay_AddWPFControl(
    Func<FrameworkElement> elementFactory,
    int x, int y, int width, int height,
    int refreshRate = 15,
    string name = null)
```

Crea, inicializa y agrega una superposición de control WPF en una sola llamada. Retorna la instancia de la superposición, o `null` si la inicialización falló.

**Ejemplo - Usando Método de Conveniencia:**

```csharp
// Agregar una superposición de texto con cambio de color usando el método de conveniencia
var wpfOverlay = overlayManager.Video_Overlay_AddWPFControl(
    elementFactory: () =>
    {
        var border = new Border
        {
            Width = 350,
            Height = 60,
            Background = new SolidColorBrush(Color.FromArgb(160, 0, 0, 0)),
            CornerRadius = new CornerRadius(8),
            Padding = new Thickness(15, 5, 15, 5)
        };

        var text = new TextBlock
        {
            Text = "VisioForge Media Framework",
            FontSize = 28,
            FontWeight = FontWeights.Bold,
            VerticalAlignment = VerticalAlignment.Center,
            HorizontalAlignment = HorizontalAlignment.Center
        };

        var brush = new SolidColorBrush(Colors.Red);
        text.Foreground = brush;
        border.Child = text;

        // Animar color del texto
        var colorAnim = new ColorAnimationUsingKeyFrames
        {
            Duration = TimeSpan.FromSeconds(5),
            RepeatBehavior = RepeatBehavior.Forever
        };
        colorAnim.KeyFrames.Add(new LinearColorKeyFrame(Colors.Red, KeyTime.FromPercent(0.0)));
        colorAnim.KeyFrames.Add(new LinearColorKeyFrame(Colors.Gold, KeyTime.FromPercent(0.25)));
        colorAnim.KeyFrames.Add(new LinearColorKeyFrame(Colors.Cyan, KeyTime.FromPercent(0.5)));
        colorAnim.KeyFrames.Add(new LinearColorKeyFrame(Colors.Magenta, KeyTime.FromPercent(0.75)));
        colorAnim.KeyFrames.Add(new LinearColorKeyFrame(Colors.Red, KeyTime.FromPercent(1.0)));
        brush.BeginAnimation(SolidColorBrush.ColorProperty, colorAnim);

        return border;
    },
    x: 50, y: 300, width: 350, height: 60,
    refreshRate: 30, name: "ColorText");

if (wpfOverlay == null)
{
    // La inicialización falló
}
```

**Ejemplo - Creación Manual con Reloj Animado:**

```csharp
// Crear una superposición de reloj analógico WPF manualmente
var clockOverlay = new OverlayManagerWPFControl(
    elementFactory: () =>
    {
        var canvas = new Canvas { Width = 200, Height = 200 };

        // Esfera del reloj
        var face = new Ellipse
        {
            Width = 180, Height = 180,
            Stroke = Brushes.White, StrokeThickness = 3
        };
        Canvas.SetLeft(face, 10);
        Canvas.SetTop(face, 10);
        canvas.Children.Add(face);

        // Manecilla de segundos con animación de rotación
        var secondHand = new Line
        {
            X1 = 100, Y1 = 100, X2 = 100, Y2 = 25,
            Stroke = Brushes.Red, StrokeThickness = 1
        };
        var secondRotate = new RotateTransform(DateTime.Now.Second * 6, 100, 100);
        secondHand.RenderTransform = secondRotate;
        canvas.Children.Add(secondHand);

        var anim = new DoubleAnimation
        {
            From = DateTime.Now.Second * 6,
            To = DateTime.Now.Second * 6 + 360,
            Duration = TimeSpan.FromSeconds(60),
            RepeatBehavior = RepeatBehavior.Forever
        };
        secondRotate.BeginAnimation(RotateTransform.AngleProperty, anim);

        return canvas;
    },
    x: 20, y: 20, width: 200, height: 200, refreshRate: 30);

if (clockOverlay.Initialize())
{
    overlayManager.Video_Overlay_Add(clockOverlay);
}

// Actualizar control WPF en tiempo de ejecución (seguro entre hilos)
clockOverlay.InvokeOnUIThread(() =>
{
    // Es seguro modificar elementos WPF aquí
});

// Limpiar
clockOverlay.Dispose();
```

### OverlayManagerWebView2Video (solo Windows)

Renderiza contenido web en vivo (HTML, CSS, JavaScript) como una superposición de video usando Microsoft WebView2. Esto permite mostrar páginas web, dashboards HTML dinámicos, contenido web animado, tickers de noticias o cualquier contenido renderizado por navegador como superposición en su video. La página web se renderiza fuera de pantalla y se captura como cuadros de video a la tasa de refresco nativa del navegador.

> **Nota**: Este tipo de superposición solo está disponible en Windows (target de compilación `NET_WINDOWS`). Requiere el Runtime de Microsoft WebView2 y el plugin GStreamer WebView2 (`webview2src`).

```csharp
public class OverlayManagerWebView2Video : IOverlayManagerElement, IDisposable
```

| Propiedad | Tipo | Predeterminado | Descripción |
|-----------|------|----------------|-------------|
| `Location` | `string` | `"about:blank"` | URL a mostrar en la superposición |
| `JavaScript` | `string` | `null` | Código JavaScript a ejecutar después de cada navegación completada |
| `Adapter` | `int` | `-1` | Índice del adaptador DXGI para selección de GPU (-1 = cualquier dispositivo disponible) |
| `UserDataFolder` | `string` | `null` | Ruta absoluta a la carpeta de datos de usuario de WebView2 para caché y datos de perfil. `null`: `<exe>.WebView2` junto al ejecutable de la aplicación o, si no se puede escribir en esa carpeta (una aplicación en Program Files), una carpeta dentro de `%LocalAppData%\VisioForge\WebView2`. Una aplicación empaquetada (MSIX) usa la carpeta `LocalState` de su paquete. |
| `X` | `int` | - | Posición X |
| `Y` | `int` | - | Posición Y |
| `Width` | `int` | - | Ancho de la superposición |
| `Height` | `int` | - | Alto de la superposición |
| `StretchMode` | `OverlayManagerImageStretchMode` | `Letterbox` | Cómo ajustar el contenido renderizado |
| `VideoView` | `IVideoView` | `null` | Ventana de vista previa de video externa opcional |
| `VideoRendererSettings` | `VideoRendererSettingsX` | `null` | Configuración del renderizador para VideoView (`null`: Direct3D 11 en Windows) |

**Métodos:**

- `Initialize(bool autoStart = true)` - Inicializa el pipeline de renderizado WebView2. Si `autoStart` es true, comienza a renderizar inmediatamente; si es false, precarga en estado PAUSADO. Retorna `true` si tiene éxito.
- `Play()` - Inicia o reanuda el renderizado de la página web
- `Pause()` - Pausa el renderizado de la página web
- `Stop()` - Detiene el renderizado de la página web
- `UpdateLocation(string location)` - Cambia la URL mostrada dinámicamente
- `Dispose()` - Libera recursos

**Ejemplo - Superposición Básica de Página Web:**

```csharp
// Mostrar una página web como superposición de video
var webOverlay = new OverlayManagerWebView2Video(
    location: "https://example.com/dashboard",
    x: 50,
    y: 50,
    width: 640,
    height: 480)
{
    Opacity = 0.9,
    StretchMode = OverlayManagerImageStretchMode.Letterbox,
    ZIndex = 5
};

// Inicializar y agregar al overlay manager
if (webOverlay.Initialize(autoStart: true))
{
    overlayManager.Video_Overlay_Add(webOverlay);
}
else
{
    webOverlay.Dispose();
}
```

**Ejemplo - Superposición Web con Inyección de JavaScript:**

```csharp
// Superponer una página web e inyectar JavaScript para personalizarla
var tickerOverlay = new OverlayManagerWebView2Video(
    location: "https://example.com/ticker",
    x: 0,
    y: 680,
    width: 1920,
    height: 40)
{
    // JavaScript se ejecuta después de cada navegación completada
    JavaScript = "document.body.style.background = 'transparent';",
    Opacity = 0.8,
    ZIndex = 10,
    Shadow = new OverlayManagerShadowSettings
    {
        Enabled = true,
        Color = SKColors.Black,
        Opacity = 0.5,
        BlurRadius = 5,
        Depth = 5,
        Direction = 45
    }
};

if (tickerOverlay.Initialize(autoStart: true))
{
    overlayManager.Video_Overlay_Add(tickerOverlay);
}
```

**Ejemplo - Actualización Dinámica de URL en Tiempo de Ejecución:**

```csharp
// Cambiar la página mostrada en tiempo de ejecución
webOverlay.UpdateLocation("https://example.com/new-page");

// Controlar el renderizado
webOverlay.Pause();
webOverlay.Play();

// Liberar recursos cuando termine
webOverlay.Stop();
webOverlay.Dispose();
```

### Superposiciones de formas

#### OverlayManagerLine

```csharp
public class OverlayManagerLine : IOverlayManagerElement
```

| Propiedad | Tipo | Descripción |
|-----------|------|-------------|
| `Start` | `SKPoint` | Punto de inicio de línea |
| `End` | `SKPoint` | Punto de fin de línea |
| `Color` | `SKColor` | Color de línea |

#### OverlayManagerRectangle

```csharp
public class OverlayManagerRectangle : IOverlayManagerElement
```

| Propiedad | Tipo | Descripción |
|-----------|------|-------------|
| `Rectangle` | `SKRect` | Límites del rectángulo |
| `Color` | `SKColor` | Color de relleno/trazo |
| `Fill` | `bool` | Rellenar o solo trazo |

#### OverlayManagerCircle

```csharp
public class OverlayManagerCircle : IOverlayManagerElement
```

| Propiedad | Tipo | Descripción |
|-----------|------|-------------|
| `Center` | `SKPoint` | Centro del círculo |
| `Radius` | `double` | Radio del círculo |
| `Color` | `SKColor` | Color de relleno/trazo |
| `Fill` | `bool` | Rellenar o solo trazo |

#### OverlayManagerTriangle

```csharp
public class OverlayManagerTriangle : IOverlayManagerElement
```

| Propiedad | Tipo | Descripción |
|-----------|------|-------------|
| `Point1` | `SKPoint` | Primer vértice |
| `Point2` | `SKPoint` | Segundo vértice |
| `Point3` | `SKPoint` | Tercer vértice |
| `Color` | `SKColor` | Color de relleno/trazo |
| `Fill` | `bool` | Rellenar o solo trazo |

#### OverlayManagerStar

```csharp
public class OverlayManagerStar : IOverlayManagerElement
```

| Propiedad | Tipo | Descripción |
|-----------|------|-------------|
| `Center` | `SKPoint` | Centro de la estrella |
| `OuterRadius` | `double` | Radio de puntas externas |
| `InnerRadius` | `double` | Radio de puntas internas |
| `StrokeColor` | `SKColor` | Color de trazo |
| `FillColor` | `SKColor` | Color de relleno |

### OverlayManagerSVG

Muestra gráficos vectoriales SVG. El SVG se renderiza una sola vez, a su propio tamaño, al crear el elemento, y lo que se dibuja es esa imagen: un SVG rotado se remuestrea a partir de ella y un SVG grande conserva su memoria hasta `Dispose`.

El constructor lanza una excepción si el archivo no se puede usar: `GLib.GException` con el mensaje de librsvg si no se puede cargar, `Exception` si no tiene tamaño, supera los 32767 píxeles por lado o no se puede renderizar.

```csharp
public class OverlayManagerSVG : IOverlayManagerElement, IDisposable
```

| Propiedad | Tipo | Descripción |
|-----------|------|-------------|
| `X` | `int` | Posición X |
| `Y` | `int` | Posición Y |
| `Width` | `int` | Ancho del archivo, en píxeles (solo lectura) |
| `Height` | `int` | Alto del archivo, en píxeles (solo lectura) |
| `Opacity` | `double` | Opacidad de 0.0 (transparente) a 1.0 (opaco) |
| `Rotation` | `double` | Rotación alrededor del centro, en grados |
| `Shadow` | `OverlayManagerShadowSettings` | Sombra, con la forma de la transparencia del SVG |

### OverlayManagerCallback

Dibujo personalizado usando gráficos Cairo.

```csharp
public class OverlayManagerCallback : IOverlayManagerElement
```

**Evento:**

```csharp
public event EventHandler<OverlayManagerCallbackEventArgs> OnDraw;
```

**Ejemplo:**

```csharp
var callback = new OverlayManagerCallback();
callback.OnDraw += (sender, e) => {
    var ctx = e.Context;
    ctx.SetSourceRGB(1, 0, 0);
    ctx.Arc(200, 200, 50, 0, 2 * Math.PI);
    ctx.Fill();
};
overlayManager.Video_Overlay_Add(callback);
```

### IOverlayManagerDrawable

El punto de extensión para un elemento de superposición definido por el usuario. `Video_Overlay_Add`
acepta cualquier `IOverlayManagerElement`, pero solo los tipos de elementos integrados se dibujan
automáticamente. Un tipo personalizado que implementa `IOverlayManagerDrawable` recibe el contexto
Cairo activo de la trama — igual que `OverlayManagerCallback` — en lugar de omitirse silenciosamente.

```csharp
public interface IOverlayManagerDrawable
{
    void Draw(OverlayManagerCallbackEventArgs e);
}
```

Un elemento que implementa `IOverlayManagerElement` pero ni esta interfaz ni un tipo integrado no se
dibuja y se notifica una vez en el registro.

`Draw` se ejecuta en el hilo de streaming de GStreamer **mientras la lista de superposiciones está
bloqueada** — el mismo bloqueo que toman `Video_Overlay_Add` y `Video_Overlay_Remove`. Manténgalo corto
y no bloquee: llamar de vuelta a un despachador de UI desde él puede provocar un bloqueo mutuo en vez
de simplemente descartar una trama. Una excepción lanzada desde `Draw` se notifica una vez, y el
elemento se sigue dibujando en tramas posteriores.

**Ejemplo:**

```csharp
public class MyOverlay : IOverlayManagerElement, IOverlayManagerDrawable
{
    public string Name { get; set; } = "MyOverlay";
    public object Cache { get; set; }
    public TimeSpan StartTime { get; set; }
    public TimeSpan EndTime { get; set; }
    public bool Enabled { get; set; } = true;
    public OverlayManagerShadowSettings Shadow { get; set; } = new OverlayManagerShadowSettings();
    public double Opacity { get; set; } = 1.0;
    public double Rotation { get; set; }
    public int ZIndex { get; set; }

    public void Draw(OverlayManagerCallbackEventArgs e)
    {
        var ctx = e.Context;
        ctx.SetSourceRGB(1, 0, 0);
        ctx.Arc(200, 200, 50, 0, 2 * Math.PI);
        ctx.Fill();
    }
}

overlayManager.Video_Overlay_Add(new MyOverlay());
```

`OverlayManagerCallbackEventArgs` expone el `Context` (`Cairo.Context`) de la trama junto con su
`Timestamp` y `Duration`, y un ayudante `DrawImage` que reutiliza `Rotation`, `Shadow` y `Opacity`
del elemento.

### OverlayManagerGroup

Agrupa múltiples superposiciones para gestión sincronizada del ciclo de vida. Esto es especialmente útil cuando necesita precargar múltiples superposiciones de video e iniciarlas exactamente al mismo tiempo.

```csharp
public class OverlayManagerGroup : IOverlayManagerElement, IDisposable
```

| Propiedad | Tipo | Predeterminado | Descripción |
|-----------|------|----------------|-------------|
| `Overlays` | `List<IOverlayManagerElement>` | Lista vacía | Superposiciones en este grupo (solo lectura) |

> **Nota**: Las propiedades estándar de `IOverlayManagerElement` (`Opacity`, `Rotation`, `ZIndex`, `Shadow`) están presentes en el grupo pero no se aplican a nivel de grupo — se usan las propiedades individuales de cada superposición dentro del grupo para el renderizado.

**Métodos:**

- `Add(IOverlayManagerElement overlay)` - Agregar una superposición al grupo. Lanza `InvalidOperationException` si ya está inicializado.
- `Remove(IOverlayManagerElement overlay)` - Eliminar una superposición del grupo. Lanza `InvalidOperationException` si ya está inicializado.
- `Initialize()` - Precargar todas las superposiciones `OverlayManagerVideo` en el grupo a estado PAUSED. Retorna `true` si todas tuvieron éxito. Otros tipos de superposición (Decklink, NDI) deben inicializarse manualmente.
- `Play()` - Iniciar todas las superposiciones `OverlayManagerVideo` sincrónicamente. Debe llamar `Initialize()` primero. Otros tipos de superposición de video deben llamar `Play()` individualmente.
- `Pause()` - Pausar todas las superposiciones `OverlayManagerVideo` en el grupo.
- `Stop()` - Detener todas las superposiciones `OverlayManagerVideo` en el grupo.
- `GetRenderableOverlays()` - Retorna todas las superposiciones habilitadas en el grupo (uso interno).
- `Dispose()` - Detener y liberar todas las superposiciones en el grupo.

> **Importante**: No se pueden agregar ni eliminar superposiciones después de que se haya llamado `Initialize()`.

**¿Por qué agregar superposiciones que no son de video a un grupo?** Mientras que `Initialize()`, `Play()`, `Pause()` y `Stop()` solo controlan instancias de `OverlayManagerVideo`, agregar otros tipos de superposición (Decklink, NDI, texto, imágenes) a un grupo proporciona agrupación organizativa para renderizado y liberación centralizada de recursos — `Dispose()` limpia **todas** las superposiciones del grupo independientemente de su tipo.

**Ejemplo - Grupo Sincronizado de Video + Decklink:**

```csharp
// Crear un grupo para superposiciones que deben iniciar simultáneamente
var group = new OverlayManagerGroup("SyncGroup");

// Agregar una superposición de archivo de video
var videoOverlay = new OverlayManagerVideo(
    source: "intro.mp4",
    x: 10, y: 10, width: 640, height: 360)
{
    Loop = true,
    ZIndex = 10
};
group.Add(videoOverlay);

// Agregar una superposición de captura Decklink
var decklinkSettings = new DecklinkVideoSourceSettings(deviceNumber);
decklinkSettings.Mode = DecklinkMode.HD1080p2997;

var decklinkOverlay = new OverlayManagerDecklinkVideo(
    settings: decklinkSettings,
    x: 660, y: 10, width: 640, height: 360)
{
    ZIndex = 11
};

// Inicializar Decklink manualmente (el grupo maneja solo OverlayManagerVideo)
decklinkOverlay.Initialize(autoStart: false);
group.Add(decklinkOverlay);

// También puede mezclar superposiciones que no son de video
var label = new OverlayManagerText("Camera 1", 10, 380);
label.Font.Size = 14;
label.Color = SKColors.White;
group.Add(label);

// Agregar grupo al overlay manager
overlayManager.Video_Overlay_Add(group);

// Iniciar todas las superposiciones OverlayManagerVideo del grupo
group.Play();
// Decklink debe iniciarse por separado (group.Play() solo maneja OverlayManagerVideo)
decklinkOverlay.Play();

// Más tarde, pausar/detener todas a la vez
group.Pause();
group.Stop();

// Limpiar
group.Dispose();
```

## Efectos de transformación de video

El OverlayManagerBlock soporta efectos avanzados de transformación de video que modifican todo el cuadro de video, no solo las superposiciones encima.

### OverlayManagerZoom

Aplica un efecto de zoom al cuadro de video, escalándolo horizontal y verticalmente.

```csharp
public class OverlayManagerZoom : IOverlayManagerElement
```

| Propiedad | Tipo | Predeterminado | Descripción |
|-----------|------|----------------|-------------|
| `ZoomX` | `double` | `1.0` | Nivel de zoom horizontal (1.0 = sin zoom, 2.0 = 2x zoom) |
| `ZoomY` | `double` | `1.0` | Nivel de zoom vertical (1.0 = sin zoom, 2.0 = 2x zoom) |
| `ShiftX` | `int` | `0` | Desplazamiento horizontal del cuadro ampliado, en píxeles |
| `ShiftY` | `int` | `0` | Desplazamiento vertical del cuadro ampliado, en píxeles |
| `InterpolationMode` | `OverlayManagerInterpolationMode` | `Bilinear` | Balance calidad/velocidad |

**Ejemplo:**

```csharp
// Crear zoom 1.5x
var zoom = new OverlayManagerZoom
{
    ZoomX = 1.5,
    ZoomY = 1.5,
    Name = "VideoZoom"
};
zoom.ZIndex = -1000; // Procesar antes de otras superposiciones
overlayManager.Video_Overlay_Add(zoom);

// Animar el zoom con el tiempo
zoom.ZoomX = 2.0; // Actualizar dinámicamente
zoom.ZoomY = 2.0;
```

### OverlayManagerPan

Aplica un efecto de panorámica (traslación) al cuadro de video.

```csharp
public class OverlayManagerPan : IOverlayManagerElement
```

| Propiedad | Tipo | Predeterminado | Descripción |
|-----------|------|----------------|-------------|
| `StartX` / `StartY` / `StartWidth` / `StartHeight` | `int` | `0` | Rectángulo del cuadro en `StartTime` |
| `StopX` / `StopY` / `StopWidth` / `StopHeight` | `int` | `0` | Rectángulo del cuadro en `EndTime` |
| `StartTime` / `EndTime` | `TimeSpan` | `Zero` | Cuándo empieza y termina la panorámica |
| `InterpolationMode` | `OverlayManagerInterpolationMode` | `Bilinear` | Balance calidad/velocidad |

**Ejemplo:**

```csharp
// Panorámica del video 100 píxeles a la derecha y 50 hacia abajo durante 2 segundos
var pan = OverlayManagerPan.FromRectangles(
    (0, 0, 1920, 1080),
    (100, 50, 1920, 1080),
    TimeSpan.Zero,
    TimeSpan.FromSeconds(2));
pan.Name = "VideoPan";
pan.ZIndex = -1000; // Procesar antes de otras superposiciones
overlayManager.Video_Overlay_Add(pan);
```

Después de `EndTime`, el rectángulo final permanece en pantalla hasta que empieza la siguiente panorámica; antes de que empiece la primera panorámica, se muestra su rectángulo inicial.

### OverlayManagerFade

Aplica un efecto de desvanecimiento a todo el cuadro de video.

```csharp
public class OverlayManagerFade : IOverlayManagerElement
```

| Propiedad | Tipo | Predeterminado | Descripción |
|-----------|------|----------------|-------------|
| `FadeType` | `OverlayManagerFadeType` | `FadeIn` | `FadeIn` o `FadeOut` |
| `StartTime` | `TimeSpan` | `Zero` | Cuándo comienza el fade |
| `EndTime` | `TimeSpan` | `Zero` | Cuándo termina el fade |
| `FadeColor` | `(byte R, byte G, byte B)` | `(0, 0, 0)` | Color al que se desvanece el cuadro |
| `Opacity` | `double` | `1.0` | No se usa: la opacidad la controla la animación de desvanecimiento |
| `Easing` | `OverlayManagerPanEasing` | `Linear` | Curva de interpolación |

**Ejemplo:**

```csharp
// Fade in del video durante 2 segundos a partir de la posición de reproducción
var position = await pipeline.Position_GetAsync();
var fade = OverlayManagerFade.CreateFadeIn(TimeSpan.FromSeconds(2), position);
fade.Name = "VideoFade";
overlayManager.Video_Overlay_Add(fade);
```

Entre dos desvanecimientos, se mantiene el estado final del primero hasta que empieza el siguiente: después de un `FadeOut`, el cuadro sigue cubierto. Antes de que empiece el primer desvanecimiento, se muestra su estado inicial: un `FadeIn` mantiene el cuadro cubierto.

### OverlayManagerSqueezeback

Crea un efecto "squeezeback" estilo broadcast donde el video se escala a un rectángulo personalizado y una imagen superpuesta (típicamente PNG con transparencia alfa) se dibuja encima. Se usa comúnmente para tercios inferiores, marcos y gráficos de transmisión.

```csharp
public class OverlayManagerSqueezeback : IOverlayManagerElement
```

| Propiedad | Tipo | Predeterminado | Descripción |
|-----------|------|----------------|-------------|
| `BackgroundImageFilename` | `string` | - | Ruta de imagen superpuesta (PNG con alfa recomendado) |
| `VideoRect` | `Rect` | - | Dónde se escala y posiciona el video |
| `BackgroundRect` | `Rect` | `null` | Posición de imagen superpuesta (null = cuadro completo) |
| `VideoOnTop` | `bool` | `false` | Orden de capas (false = video abajo, imagen encima) |
| `VideoOpacity` | `double` | `1.0` | Opacidad de capa de video |
| `BackgroundOpacity` | `double` | `1.0` | Opacidad de imagen superpuesta |

**Propiedades de Animación:**

| Propiedad | Tipo | Descripción |
|-----------|------|-------------|
| `VideoAnimationEnabled` | `bool` | Habilitar animación de posición de video |
| `VideoAnimationStartRect` | `Rect` | Posición inicial de animación |
| `VideoAnimationTargetRect` | `Rect` | Posición final de animación |
| `VideoAnimationStartTime` | `TimeSpan` | Tiempo de inicio de animación |
| `VideoAnimationEndTime` | `TimeSpan` | Tiempo de fin de animación |
| `VideoAnimationEasing` | `OverlayManagerPanEasing` | Función de suavizado |

**Propiedades de Desvanecimiento:**

| Propiedad | Tipo | Descripción |
|-----------|------|-------------|
| `VideoFadeEnabled` | `bool` | Habilitar el fade de video |
| `VideoFadeType` | `OverlayManagerFadeType` | Tipo de fade de video (`FadeIn` o `FadeOut`) |
| `VideoFadeStartTime` | `TimeSpan` | Tiempo de inicio de fade de video |
| `VideoFadeEndTime` | `TimeSpan` | Tiempo de fin de fade de video |
| `VideoFadeEasing` | `OverlayManagerPanEasing` | Función de suavizado |
| `BackgroundFadeEnabled` | `bool` | Habilitar el fade de fondo |
| `BackgroundFadeType` | `OverlayManagerFadeType` | Tipo de fade de fondo |
| `BackgroundFadeStartTime` | `TimeSpan` | Tiempo de inicio de fade de fondo |
| `BackgroundFadeEndTime` | `TimeSpan` | Tiempo de fin de fade de fondo |
| `BackgroundFadeEasing` | `OverlayManagerPanEasing` | Función de suavizado |

Los métodos `StartVideoFadeIn` / `StartVideoFadeOut` / `StartBackgroundFadeIn` / `StartBackgroundFadeOut` establecen estas propiedades desde código; cada uno toma un inicio `TimeSpan`, una duración `TimeSpan` y un suavizado opcional.

**Ejemplo - Squeezeback Básico:**

```csharp
// Crear squeezeback con video en esquina inferior derecha
var squeezeback = new OverlayManagerSqueezeback
{
    BackgroundImageFilename = "marco.png", // PNG con centro transparente
    VideoRect = new Rect(960, 540, 1920, 1080), // Cuadrante inferior derecho
    Name = "Squeezeback"
};
squeezeback.ZIndex = -2000; // Procesar primero
overlayManager.Video_Overlay_Add(squeezeback);
```

**Ejemplo - Squeezeback Animado:**

```csharp
// Obtener posición actual de reproducción
var position = await pipeline.Position_GetAsync();

// Animar el video desde su VideoRect actual hacia una esquina en 2 segundos.
// AnimateVideo no acepta startRect — la posición inicial es implícita (el VideoRect
// actual del elemento); configúrelo antes si necesita un punto de partida específico.
var squeezeback = overlayManager.Video_Overlay_GetByName("Squeezeback") as OverlayManagerSqueezeback;
squeezeback.VideoRect = new Rect(0, 0, 1920, 1080); // Punto inicial pantalla completa
squeezeback.AnimateVideo(
    targetRect: new Rect(1280, 720, 1920, 1080), // Esquina inferior derecha
    startTime: position,
    duration: TimeSpan.FromSeconds(2),
    easing: OverlayManagerPanEasing.EaseInOut
);
```

**Ejemplo - Efectos de fade:**

```csharp
var position = await pipeline.Position_GetAsync();

// Fade out del video durante 1.5 segundos
squeezeback.StartVideoFadeOut(position, TimeSpan.FromSeconds(1.5));

// Más tarde, fade in de vuelta
squeezeback.StartVideoFadeIn(position, TimeSpan.FromSeconds(1.5));

// Fade de la imagen de fondo de forma independiente
squeezeback.StartBackgroundFadeOut(position, TimeSpan.FromSeconds(1));
```

**Métodos de Conveniencia en OverlayManagerBlock:**

```csharp
// Agregar squeezeback
var element = overlayManager.Video_Overlay_AddSqueezeback(
    backgroundImageFilename: "marco.png",
    videoRect: new Rect(960, 540, 1920, 1080),
    backgroundRect: null,  // Cuadro completo
    name: "Squeezeback"
);

// Actualizar posición de video
overlayManager.Video_Overlay_Squeezeback_UpdateVideoPosition("Squeezeback", newRect);

// Animar video (sin startRect — el inicio es el VideoRect actual del elemento).
overlayManager.Video_Overlay_Squeezeback_AnimateVideo(
    "Squeezeback", targetRect, startTime, duration, easing);

// Controles de fade
overlayManager.Video_Overlay_Squeezeback_VideoFadeIn("Squeezeback", startTime, duration);
overlayManager.Video_Overlay_Squeezeback_VideoFadeOut("Squeezeback", startTime, duration);

// Orden de capas
overlayManager.Video_Overlay_Squeezeback_SetVideoOnTop("Squeezeback");
overlayManager.Video_Overlay_Squeezeback_SetBackgroundOnTop("Squeezeback");
```

### Funciones de suavizado (Easing)

Opciones de suavizado de animación disponibles via `OverlayManagerPanEasing`:

| Valor | Descripción |
|-------|-------------|
| `Linear` | Velocidad constante |
| `EaseIn` | Inicio lento, final rápido |
| `EaseOut` | Inicio rápido, final lento |
| `EaseInOut` | Inicio y final lentos |
| `EaseInCubic` | Inicio lento cúbico |
| `EaseOutCubic` | Final lento cúbico |
| `EaseInOutCubic` | Inicio y final lentos cúbicos |

### Modos de interpolación

Balance calidad/rendimiento para escalado via `OverlayManagerInterpolationMode`:

| Valor | Descripción |
|-------|-------------|
| `None` | Más rápido, bordes pixelados |
| `Bilinear` | Buen balance calidad/velocidad |
| `Bicubic` | Mayor calidad, más lento |
| `Lanczos` | Máxima calidad, el más lento |

## Configuración de sombras

Configure sombras paralelas para elementos de superposición:

```csharp
public class OverlayManagerShadowSettings
```

| Propiedad | Tipo | Rango | Predeterminado | Descripción |
|-----------|------|-------|----------------|-------------|
| `Enabled` | `bool` | - | `false` | Habilitar sombras |
| `Depth` | `double` | 0-30 | `5.0` | Distancia de desplazamiento de sombra |
| `Direction` | `double` | 0-360° | `45.0` | Dirección de sombra |
| `Opacity` | `double` | 0-1 | `0.5` | Transparencia de sombra |
| `BlurRadius` | `double` | 0-10 | `2.0` | Cantidad de desenfoque de sombra |
| `Color` | `SKColor` | - | `Black` | Color de sombra |

**Referencia de Dirección:**

- 0° = Derecha
- 90° = Abajo
- 180° = Izquierda
- 270° = Arriba

## Fondos de texto

Las superposiciones de texto pueden tener varias formas de fondo:

### OverlayManagerBackgroundRectangle

```csharp
var text = new OverlayManagerText("Info", 100, 100);
text.Background = new OverlayManagerBackgroundRectangle {
    Color = SKColors.Black.WithAlpha(128),
    Fill = true,
    Margin = new Rect(5, 3, 5, 3)   // Margin es VisioForge.Core.Types.Rect (Left/Top/Right/Bottom)
};
```

### OverlayManagerBackgroundSquare

Similar a rectángulo pero mantiene relación de aspecto cuadrada.

### OverlayManagerBackgroundImage

Use una imagen como fondo de texto con modos de estiramiento.

### OverlayManagerBackgroundTriangle/Star

Fondos de forma personalizada para texto.

## Configuración de fuente

Configure la apariencia del texto:

```csharp
public class FontSettings
```

| Propiedad | Tipo | Descripción |
|-----------|------|-------------|
| `Name` | `string` | Nombre de familia de fuente |
| `Size` | `int` | Tamaño de fuente en puntos |
| `Style` | `FontStyle` | Normal, Italic, Oblique |
| `Weight` | `FontWeight` | Normal, Bold, Light, etc. |

## Ejemplo completo

```csharp
// Crear pipeline y bloques
var pipeline = new MediaBlocksPipeline();
var fileSource = new UniversalSourceBlock(await UniversalSourceSettings.CreateAsync(videoUri));
var overlayManager = new OverlayManagerBlock();
var videoRenderer = new VideoRendererBlock(pipeline, videoView);

// Conectar pipeline
pipeline.Connect(fileSource.VideoOutput, overlayManager.Input);
pipeline.Connect(overlayManager.Output, videoRenderer.Input);

// Agregar marca de agua con logo
var logo = new OverlayManagerImage("logo.png", 10, 10);
logo.Opacity = 0.5;
logo.ZIndex = 10; // Encima
overlayManager.Video_Overlay_Add(logo);

// Agregar marca de tiempo — posicionar contra la altura conocida de salida (establecida al configurar el overlay manager block)
const int frameHeight = 720;
var timestamp = new OverlayManagerDateTime();
timestamp.X = 10;
timestamp.Y = frameHeight - 30;
timestamp.Font.Size = 16;
timestamp.Color = SKColors.White;
timestamp.Shadow = new OverlayManagerShadowSettings(true);
overlayManager.Video_Overlay_Add(timestamp);

// Agregar título animado (aparece después de 5 segundos)
var title = new OverlayManagerText("¡Bienvenido!", 100, 100);
title.Font.Size = 72;
title.Color = SKColors.Yellow;
title.StartTime = TimeSpan.FromSeconds(5);
title.EndTime = TimeSpan.FromSeconds(10);
title.Rotation = -10; // Ligera inclinación
title.Background = new OverlayManagerBackgroundRectangle {
    Color = SKColors.DarkBlue,
    Fill = true
};
overlayManager.Video_Overlay_Add(title);

// Iniciar reproducción
await pipeline.StartAsync();

// Actualizar superposiciones dinámicamente
title.Text = "¡Texto Actualizado!";
overlayManager.Video_Overlay_Update(title);
```

## Aplicación de ejemplo

Para un ejemplo funcional completo que demuestra todos los tipos de superposición, consulte:

- [Overlay Manager Demo](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Blocks%20SDK/WPF/CSharp/Overlay%20Manager%20Demo)

## Consideraciones de rendimiento

1. **Ordenamiento Z-Index**: Los elementos se ordenan por Z-index antes del renderizado. Use valores apropiados para minimizar sobrecarga de ordenamiento.

2. **Formatos de Imagen**: Use imágenes formato RGBA8888 cuando sea posible para evitar conversión de color.

3. **Efectos de Sombra**: Las sombras con desenfoque son computacionalmente costosas. Úsalas con moderación para aplicaciones en tiempo real.

4. **Actualizaciones**: Use `Video_Overlay_Update()` para elementos existentes en lugar de operaciones de eliminar/agregar.

5. **Gestión de Recursos**: Libera superposiciones de imagen, GIF y secuencia de imágenes cuando ya no se necesiten para liberar memoria.

6. **Superposiciones de Video**: Cada superposición `OverlayManagerVideo` ejecuta su propio pipeline interno de GStreamer. Limite la cantidad de superposiciones de video simultáneas para evitar uso excesivo de CPU y memoria.

7. **Superposiciones de Controles WPF**: Valores más altos de `RefreshRate` aumentan el uso de CPU. Use la tasa de refresco mínima necesaria para actualizaciones visuales fluidas — 15 fps es suficiente para la mayoría del contenido estático o que cambia lentamente.

8. **Superposiciones WebView2**: Cada superposición `OverlayManagerWebView2Video` ejecuta su propio pipeline de renderizado interno con un navegador fuera de pantalla. Limite la cantidad de superposiciones WebView2 simultáneas para evitar uso excesivo de CPU, GPU y memoria.

9. **Grupos de Superposiciones**: Use `OverlayManagerGroup` para precargar superposiciones de video. Esto evita tiempos de inicio escalonados cuando múltiples superposiciones de video necesitan comenzar simultáneamente.

## Notas de plataforma

- **Windows**: Soporta System.Drawing.Bitmap además de SkiaSharp
- **Windows (WPF)**: Soporta `OverlayManagerWPFControl` para renderizar elementos visuales WPF como superposiciones. Requiere target de compilación `NET_WINDOWS`.
- **Windows (WebView2)**: Soporta `OverlayManagerWebView2Video` para renderizar contenido web en vivo (HTML/CSS/JS) como superposiciones. Requiere el Runtime de Microsoft WebView2 y el plugin GStreamer WebView2 (`webview2src`).
- **iOS**: La fuente predeterminada es "System-ui"
- **Android**: La fuente predeterminada es "System-ui"
- **Linux/macOS**: Enumera fuentes disponibles en tiempo de ejecución

## Seguridad de hilos

El overlay manager usa bloqueo interno para operaciones seguras entre hilos. Puede agregar, eliminar o actualizar superposiciones de forma segura desde cualquier hilo.

## Solución de problemas

1. **Superposición no visible**: Verifique la propiedad `Enabled`, `StartTime`/`EndTime` y ordenamiento `ZIndex`.

2. **El texto aparece borroso**: Asegura que el tamaño de fuente sea apropiado para la resolución del video.

3. **Uso de memoria**: Libere superposiciones de imagen/GIF/secuencia de imágenes no usadas y use tamaños de imagen apropiados.

4. **La superposición de video no muestra cuadros**: Asegúrese de que `Initialize()` retorne `true` antes de agregar al overlay manager. Verifique que la ruta del archivo fuente sea válida y accesible, y que GStreamer tenga los codecs necesarios.

5. **La superposición WPF no se actualiza**: Verifique que `RefreshRate` sea apropiado para su contenido. Use `InvokeOnUIThread()` para todas las modificaciones de elementos WPF para evitar excepciones de hilos cruzados.

6. **La superposición WebView2 no renderiza**: Asegúrese de que el Runtime de Microsoft WebView2 esté instalado en la máquina de destino. Verifique que `Initialize()` retorne `true` antes de agregar al overlay manager. El plugin GStreamer WebView2 (`webview2src`) debe estar disponible.

7. **Las superposiciones del grupo no inician juntas**: Asegúrese de que todas las superposiciones se agreguen al grupo antes de llamar `Initialize()`. No se pueden agregar superposiciones después de la inicialización.

## Preguntas frecuentes

### ¿Cómo superpongo un archivo de video encima de otro video en C#?

Use `OverlayManagerVideo` para reproducir un archivo de video o URL de streaming como superposición. Cree una instancia con la ruta fuente, posición y dimensiones, luego llame `Initialize()` y agréguelo al `OverlayManagerBlock`. Tiene control completo de reproducción con los métodos `Play()`, `Pause()`, `Stop()` y `Seek()`, además de salida de audio opcional. Consulte la sección [OverlayManagerVideo](#overlaymanagervideo) para ejemplos.

### ¿Puedo usar controles WPF como superposiciones de video en vivo?

Sí. `OverlayManagerWPFControl` renderiza cualquier `FrameworkElement` de WPF como superposición de video, incluyendo controles con animaciones Storyboard, data binding y árboles visuales complejos. El elemento se captura periódicamente a una tasa de refresco configurable (1-60 fps). Esto es solo para Windows y requiere el target de compilación `NET_WINDOWS`. Use el método de conveniencia `Video_Overlay_AddWPFControl()` para la configuración más simple. Consulte la sección [OverlayManagerWPFControl](#overlaymanagerwpfcontrol-solo-windows).

### ¿Cómo sincronizo múltiples superposiciones de video para que inicien al mismo tiempo?

Use `OverlayManagerGroup` para agrupar superposiciones que necesitan ciclo de vida coordinado. Agregue todas las superposiciones al grupo antes de llamar `Initialize()`, que precarga las superposiciones de video a estado PAUSED. Luego llame `Play()` para iniciarlas todas simultáneamente. Esto es especialmente útil para composiciones multi-cámara. Consulte la sección [OverlayManagerGroup](#overlaymanagergroup).

### ¿Puedo reproducir audio desde una superposición de archivo de video?

Sí. Establezca la propiedad `AudioOutput` en `OverlayManagerVideo` a un dispositivo de salida de audio antes de llamar `Initialize()`. Controle el volumen con `AudioOutput_Volume` (0.0-1.0+) y silencie con `AudioOutput_Mute`. Si `AudioOutput` es null (valor predeterminado), el audio del archivo de video se descarta.

### ¿Qué tipos de superposición soporta OverlayManagerBlock?

El OverlayManagerBlock soporta: texto (`OverlayManagerText`), fecha/hora (`OverlayManagerDateTime`), texto desplazable (`OverlayManagerScrollingText`), imágenes (`OverlayManagerImage`), GIFs animados (`OverlayManagerGIF`), secuencias de imágenes (`OverlayManagerImageSequence`), gráficos SVG (`OverlayManagerSVG`), formas (rectángulo, círculo, triángulo, estrella, línea), archivos de video/URLs (`OverlayManagerVideo`), tarjetas de captura Decklink (`OverlayManagerDecklinkVideo`), fuentes de red NDI (`OverlayManagerNDIVideo`), contenido web WebView2 (`OverlayManagerWebView2Video`, solo Windows), controles WPF (`OverlayManagerWPFControl`, solo Windows), grupos de superposiciones (`OverlayManagerGroup`), dibujo personalizado con Cairo (`OverlayManagerCallback`), y efectos de transformación de video (zoom, panorámica, desvanecimiento, squeezeback).

### ¿Puedo renderizar contenido web en vivo como superposición de video?

Sí. `OverlayManagerWebView2Video` renderiza cualquier página web (HTML, CSS, JavaScript) como superposición de video usando Microsoft WebView2. Puede mostrar dashboards, contenido web animado, tickers o cualquier contenido renderizado por navegador. Soporta inyección de JavaScript después de la navegación para personalizar la página mostrada. Esto es solo para Windows y requiere el Runtime de Microsoft WebView2. Consulte la sección [OverlayManagerWebView2Video](#overlaymanagerwebview2video-solo-windows).
