---
title: Renderizador de Video en C# .NET - DirectX, OpenGL, Metal
description: Muestre video en aplicaciones WPF, WinForms, Avalonia y MAUI con renderizado acelerado por hardware usando VisioForge Media Blocks SDK para .NET.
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
  - VideoView
  - MediaBlocksPipeline
  - UniversalSourceSettings

sidebar_label: Video Renderer
---

# Bloque Renderizador de Video

[Media Blocks SDK .NET](https://www.visioforge.com/media-blocks-sdk-net){ .md-button .md-button--primary target="_blank" }

## Visión General

El bloque Renderizador de Video es un componente esencial diseñado para desarrolladores que necesitan mostrar flujos de video en sus aplicaciones. Esta poderosa herramienta le permite renderizar contenido de video en áreas específicas de ventanas o pantallas a través de varias plataformas y frameworks de UI.

El bloque utiliza un control visual específico de plataforma llamado `VideoView` que aprovecha la tecnología DirectX en sistemas Windows e implementa típicamente renderizado OpenGL en otras plataformas. El SDK soporta completamente el desarrollo multiplataforma con compatibilidad para los frameworks de UI Avalonia y MAUI.

Una de las ventajas clave de este bloque es su flexibilidad - los desarrolladores pueden implementar múltiples vistas de video y renderizadores para mostrar el mismo flujo de video en diferentes ubicaciones simultáneamente, ya sea en secciones separadas de una ventana o a través de múltiples ventanas.

## Tecnologías de Renderizado

### Integración DirectX

En plataformas Windows, el Bloque Renderizador de Video se integra perfectamente con DirectX para renderizado acelerado por hardware de alto rendimiento. Esta integración proporciona varios beneficios:

- **Aceleración de hardware**: Utiliza la GPU para procesamiento y renderizado eficiente de video
- **Reproducción de baja latencia**: Minimiza el retraso entre el procesamiento de frames y la visualización
- **Compartición de superficies Direct3D**: Permite gestión eficiente de memoria y copia reducida de datos de video
- **Soporte de múltiples pantallas**: Maneja el renderizado a través de varias configuraciones de pantalla
- **Soporte para Alto DPI**: Asegura renderizado nítido en pantallas de alta resolución

El renderizador selecciona automáticamente la versión apropiada de DirectX basándose en las capacidades de su sistema, soportando DirectX 11 y DirectX 12 donde estén disponibles.

### Implementación OpenGL

Para compatibilidad multiplataforma, el Renderizador de Video usa OpenGL en Linux y sistemas macOS antiguos:

- **API de renderizado consistente**: Proporciona un enfoque unificado a través de diferentes sistemas operativos
- **Procesamiento basado en shaders**: Permite efectos de video avanzados y transformaciones de color
- **Optimización de mapeo de texturas**: Maneja eficientemente la presentación de frames de video
- **Soporte de objetos framebuffer**: Permite renderizado fuera de pantalla y composición compleja
- **Escalado acelerado por hardware**: Ofrece redimensionamiento de alta calidad con impacto mínimo en rendimiento

Las variantes OpenGL ES se utilizan en plataformas móviles para asegurar rendimiento óptimo mientras mantienen compatibilidad con el pipeline de renderizado principal.

### Soporte del Framework Metal

En plataformas Apple más nuevas (macOS, iOS, iPadOS), el Renderizador de Video puede aprovechar Metal - la API moderna de gráficos y cómputo de Apple:

- **Integración nativa con Apple**: Optimizado específicamente para hardware Apple
- **Sobrecarga de CPU reducida**: Minimiza cuellos de botella de procesamiento comparado con OpenGL
- **Ejecución paralela mejorada**: Mejor utilización de procesadores multi-núcleo
- **Ancho de banda de memoria mejorado**: Manejo más eficiente de frames de video
- **Integración con la cadena de herramientas de video de Apple**: Interoperabilidad perfecta con AV Foundation y Core Video

El renderizador selecciona automáticamente Metal cuando está disponible en plataformas Apple, recurriendo a OpenGL cuando es necesario en versiones anteriores.

## Especificaciones Técnicas

### Información del Bloque

Nombre: VideoRendererBlock

| Dirección del pin | Tipo de medio | Cantidad de pines |
| --- | :---: | :---: |
| Entrada de video | video sin comprimir | uno o más |
| Entrada de subtítulos | subtítulos de texto o de imagen | uno (opcional) |
| Entrada de segundos subtítulos | subtítulos de texto | uno (opcional) |

## Guía de Implementación

### Configurando su Vista de Video

El componente Video View sirve como el elemento visual donde se mostrará su contenido de video. Necesita integrarse correctamente en el diseño de UI de su aplicación.

### Creando un Pipeline Básico

A continuación se muestra una representación visual de una implementación simple de pipeline:

```mermaid
graph LR;
    UniversalSourceBlock-->VideoRendererBlock;
```

Este diagrama ilustra cómo un bloque fuente se conecta directamente al renderizador de video para crear un sistema funcional de reproducción de video.

### Ejemplo de Implementación de Código

El siguiente ejemplo demuestra cómo implementar un pipeline básico de renderizado de video:

```csharp
// Crear un pipeline
var pipeline = new MediaBlocksPipeline();

// crear un bloque fuente
var filename = "test.mp4";
var fileSource = new UniversalSourceBlock(await UniversalSourceSettings.CreateAsync(filename));

// crear un bloque renderizador de video
var videoRenderer = new VideoRendererBlock(pipeline, VideoView1);

// conectar los bloques
pipeline.Connect(fileSource.VideoOutput, videoRenderer.Input);

// iniciar el pipeline
await pipeline.StartAsync();
```

### Mostrar Subtítulos Incrustados

Conecte la salida de subtítulos de una fuente a `SubtitleInput` y active `SubtitleEnabled` para dibujar la pista de subtítulos del archivo sobre el video: subtítulos de texto (SRT, SSA/ASS, tx3g) y de imagen (DVD, DVB, PGS). Funciona con cualquier vista de video. Para dibujar un archivo externo en su lugar, establezca `SubtitleExternalFile` y deje `SubtitleInput` sin conectar.

Las pistas SSA/ASS incrustadas y los archivos SSA/ASS establecidos en `SubtitleExternalFile` se dibujan con su propio estilo (fuentes, incluidas las fuentes adjuntas a un archivo MKV, colores, posiciones y efectos) en Android, iOS y Apple TV (tvOS), y en Windows y macOS cuando la aplicación referencia el paquete `VisioForge.CrossPlatform.Core.Windows.Adds.*` o `VisioForge.CrossPlatform.Core.macOS.Adds`, y en Linux cuando el GStreamer del sistema incluye el plugin assrender (gst-plugins-bad). En ese caso la fuente de `SubtitleSettings` no los modifica; se aplica a los subtítulos de texto simple, como SRT y tx3g. `SubtitleSettings.Offset` y `Visible` se aplican a todas las pistas de subtítulos.

```csharp
var fileSource = new UniversalSourceBlock(
    await UniversalSourceSettings.CreateAsync(filename, renderSubtitle: true));

var videoRenderer = new VideoRendererBlock(pipeline, VideoView1);

pipeline.Connect(fileSource.VideoOutput, videoRenderer.Input);
// SubtitleOutput es null cuando el archivo no tiene pista de subtítulos
if (fileSource.SubtitleOutput != null)
{
    videoRenderer.SubtitleEnabled = true;
    pipeline.Connect(fileSource.SubtitleOutput, videoRenderer.SubtitleInput);
}
```

### Mostrar dos pistas de subtítulos

`VideoRendererBlock` puede dibujar una segunda pista de texto en la parte superior de la imagen mientras la principal sigue abajo, por ejemplo el idioma original de la película y una traducción. Active `SecondSubtitleEnabled` y conecte una salida de subtítulos a `SecondSubtitleInput` o indique un archivo en `SecondSubtitleExternalFile`. `SecondSubtitleSettings` tiene su propia fuente, su desplazamiento y su `Color`.

```csharp
var outputs = fileSource.SubtitleOutputs;
if (outputs.Count > 1)
{
    videoRenderer.SubtitleEnabled = true;
    pipeline.Connect(outputs[0], videoRenderer.SubtitleInput);

    videoRenderer.SecondSubtitleEnabled = true;
    videoRenderer.SecondSubtitleSettings = new SecondSubtitleOverlaySettings { Color = SKColors.LightBlue };
    pipeline.Connect(outputs[1], videoRenderer.SecondSubtitleInput);
}
```

La segunda pista debe ser de texto. Una pista SSA/ASS se dibuja sin su estilo y una pista de imagen no se puede usar. En Android, un video HDR se reproduce como SDR mientras la segunda pista está activa.

### Mantener el último fotograma después de detener

De forma predeterminada, la vista se limpia a su fondo cuando el medio termina o el pipeline se detiene. Establezca `KeepLastFrame` para que la vista conserve el último fotograma, por ejemplo para mostrar dónde terminó una película:

```csharp
var videoRenderer = new VideoRendererBlock(pipeline, VideoView1)
{
    KeepLastFrame = true,
};
```

Los motores X leen la misma opción de la vista: `VideoView1.RendererSettings.KeepLastFrame = true` antes de iniciar.

- El valor predeterminado es `false`, que mantiene el comportamiento de las versiones anteriores.
- El fotograma permanece hasta el siguiente inicio. Letterbox se le aplica igual que al video. Una excepción: en Android, `VideoViewTX` (que usan allí las vistas de MAUI y Uno) lo borra si la vista cambia de tamaño o se recrea su superficie mientras está detenida, por ejemplo al girar el dispositivo.
- En iOS, tvOS y Mac Catalyst, las vistas Metal (`VideoView`, `VideoViewMetal` y las vistas de MAUI, Uno y Avalonia) y `VideoViewSampleBuffer` conservan el fotograma hasta que la sesión siguiente muestra el primero, así que al reiniciar en la misma vista no hay un intervalo en negro. Si la sesión siguiente no tiene video, el fotograma anterior sigue en pantalla.
- En iOS, `VideoViewGL` conserva el fotograma hasta que empieza la siguiente sesión con video. Si la siguiente sesión no tiene video, el fotograma anterior también sigue en pantalla.
- En Apple TV, `VideoView` conserva también el modo de pantalla (frecuencia de fotogramas y HDR) mientras mantiene el fotograma, de modo que un reinicio no cambia el modo del televisor dos veces. El modo se devuelve cuando la vista sale de su ventana o se libera.
- Mientras el pipeline está detenido, `Snapshot_Get` y `Snapshot_GetAsync` devuelven ese fotograma, para que la aplicación pueda guardarlo o usarlo como portada.
- `LiveVideoCompositor` con `KeepLastFrame` en su vista principal detiene su pipeline principal antes que sus entradas, de modo que la vista conserva la última imagen compuesta y no el fondo del compositor.
- Los motores DirectShow clásicos (`VideoCaptureCore`, `MediaPlayerCore`, `VideoEditCore`) tienen su propia configuración de renderizado y siguen limpiando la vista al detenerse.

| Plataforma | Vistas | Comprobado en (desactivado y activado) |
|------------|--------|----------------------------------------|
| Windows | WinForms, WPF, Avalonia | Escritorio de Windows 11 |
| Windows | WinUI, MAUI (`VideoViewX`, `SkiaVideoView`) | Escritorio de Windows 11 |
| Windows | Uno | Aún no comprobado |
| Linux | Avalonia | Ubuntu 24.04, X11 |
| Android | `VideoView`, `VideoViewGL`, `VideoViewTX` | Teléfono con Android 16, emulador de Android |
| Android | MAUI, Uno, Avalonia | Aún no comprobado |
| iOS | Vistas de Apple, MAUI | Aún no comprobado en un dispositivo |
| Mac Catalyst | Vistas de Apple, MAUI | Escritorio de macOS 27 |
| macOS | Vistas de Apple, Avalonia | Escritorio de macOS 27 |

## Compatibilidad de Plataformas

El bloque Renderizador de Video ofrece amplia compatibilidad a través de múltiples sistemas operativos y dispositivos:

- Windows
- macOS
- Linux
- iOS
- Android

Esto lo hace una solución ideal para desarrolladores que construyen aplicaciones multiplataforma que requieren capacidades consistentes de renderizado de video.
