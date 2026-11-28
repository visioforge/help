---
title: Manejo de múltiples pistas de audio en video (.NET)
description: Maneje archivos de video con múltiples pistas de audio en .NET usando técnicas de implementación, soluciones alternativas y ejemplos de código completos.
tags:
  - Video Edit SDK
  - .NET
  - DirectShow
  - VideoEditCore
  - Windows
  - Editing
  - AVI
  - NuGet

---

# Trabajar con múltiples pistas de audio en archivos de video

[Video Edit SDK .NET](https://www.visioforge.com/video-edit-sdk-net){ .md-button .md-button--primary target="_blank" } [VideoEditCore](#){ .md-button }

## Introducción a múltiples pistas de audio

Los archivos de video comúnmente contienen múltiples pistas de audio para soportar diferentes idiomas, pistas de comentarios o calidades de audio. Para desarrolladores que construyen aplicaciones de edición o procesamiento de video, manejar correctamente estas múltiples pistas es esencial para crear software de grado profesional. Esta guía explora los desafíos técnicos y soluciones para trabajar con archivos de video con múltiples pistas de audio en aplicaciones .NET.

Las múltiples pistas de audio sirven varios propósitos importantes en aplicaciones de video:

- **Soporte multilingüe**: Proporcionar pistas de audio en diferentes idiomas
- **Pistas de comentarios**: Incluir comentarios del director o narración alternativa
- **Variaciones de calidad de audio**: Ofrecer diferentes tasas de bits o formatos (estéreo/envolvente)
- **Canales de audio especiales**: Soportar audio descriptivo para accesibilidad

## Antecedentes técnicos sobre manejo de pistas de audio

### Cómo abre VideoEditCore un clip

VideoEditCore construye su línea de tiempo con DirectShow Editing Services (DES). DES toma una pista de audio de un clip por el número del pin de salida de audio del filtro de origen, y `AudioSource.StreamNumber` (el argumento `streamNumber` del constructor de `AudioSource`) es ese número.

VideoEditCore abre los archivos WMV, ASF, WMA, WAV y MP3 con los filtros de Windows, y cualquier otro clip (MP4, MKV, MOV, AVI, MPEG-TS, WebM y los demás) con VisioForge FFMPEG Source del paquete `VisioForge.DotNet.Core.Redist.FFMPEG`. Los filtros LAV no se usan, aunque estén instalados, y `DirectShow_Filters_Blacklist_Add` no cambia qué filtro abre un clip.

## Seleccionar una pista de audio

FFMPEG Source entrega a DES un solo pin de audio: la primera pista de audio del archivo.

- `StreamNumber = 0`, el valor predeterminado, toma la primera pista de audio.
- `StreamNumber = 1` o superior en un clip abierto con FFMPEG Source falla: `OnError` informa `Invalid stream number for a source` (`HRESULT=0x80040265`) y `StartAsync` devuelve `false`. Se midió con archivos MP4, MKV y AVI con dos pistas de audio.

## Enfoque recomendado

### Método de archivo de audio externo

Para usar una pista distinta de la primera, guárdela en su propio archivo WAV o MP3 y agregue ese archivo como entrada de audio, junto al video del archivo original:

```csharp
// El video del archivo original, el audio de su segunda pista guardada como WAV
var duration = TimeSpan.FromSeconds(60);
await videoEdit.Input_AddVideoFileAsync(new VideoSource("movie.mkv", TimeSpan.Zero, duration));
await videoEdit.Input_AddAudioFileAsync(new AudioSource("movie-audio2.wav", TimeSpan.Zero, duration));
```

Cualquier herramienta que extraiga una pista de audio sirve; con la línea de comandos de FFmpeg, `ffmpeg -i movie.mkv -map 0:a:1 movie-audio2.wav` guarda la segunda pista de audio. Use WAV o MP3 para ese archivo: VideoEditCore rechaza un archivo solo de audio en otro contenedor, como M4A o MKA, con `No audio streams found in input file`.

Para ejemplos de implementación más detallados, consulte el tutorial [Unir video y audio sin recodificar](output-file-from-multiple-sources.md).

## Consideraciones de rendimiento

Trabajar con múltiples pistas de audio puede impactar el rendimiento, especialmente con video de alta resolución o requisitos de procesamiento complejos. Considere estas estrategias de optimización:

- Pre-extraer pistas de audio para proyectos de edición complejos
- Usar aceleración por hardware cuando esté disponible
- Implementar mecanismos de búfer para reproducción más suave
- Considerar submuestreo temporal durante operaciones de vista previa

## Componentes y dependencias requeridos

Para implementar las técnicas descritas en esta guía, necesitará incluir las siguientes dependencias:

- Redistribuible de Video Edit SDK [x86](https://www.nuget.org/packages/VisioForge.DotNet.Core.Redist.VideoEdit.x86/) [x64](https://www.nuget.org/packages/VisioForge.DotNet.Core.Redist.VideoEdit.x64/)
- Redistribuible FFMPEG, que abre MP4, MKV, MOV, AVI y los demás clips [x86](https://www.nuget.org/packages/VisioForge.DotNet.Core.Redist.FFMPEG.x86/) [x64](https://www.nuget.org/packages/VisioForge.DotNet.Core.Redist.FFMPEG.x64/)

Para información sobre cómo desplegar estas dependencias en sistemas de usuarios finales, consulte la [documentación de despliegue](../deployment.md).

## Conclusión

VideoEditCore toma la primera pista de audio de un clip. Para usar otra, guárdela como un archivo WAV o MP3 aparte y agregue ese archivo como entrada de audio, como se muestra arriba.

Para escenarios de implementación avanzados y ejemplos de código adicionales, consulte nuestro [repositorio de GitHub](https://github.com/visioforge/.Net-SDK-s-samples).

---
Visite nuestra página de [GitHub](https://github.com/visioforge/.Net-SDK-s-samples) para obtener más muestras de código.