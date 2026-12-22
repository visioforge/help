---
title: Guía de despliegue multiplataforma .NET para Ubuntu
description: "Despliegue sus aplicaciones multimedia .NET en Ubuntu Linux: configuración de GStreamer y del hardware, y optimización del rendimiento."
tags:
  - Video Capture SDK
  - Media Player SDK
  - Media Blocks SDK
  - Video Edit SDK
  - .NET
  - Linux
  - GStreamer
  - NuGet

---

# Guía de despliegue para Ubuntu de aplicaciones del SDK de VisioForge

[Video Capture SDK .NET](https://www.visioforge.com/video-capture-sdk-net){ .md-button .md-button--primary target="_blank" } [Video Edit SDK .NET](https://www.visioforge.com/video-edit-sdk-net){ .md-button .md-button--primary target="_blank" } [Media Player SDK .NET](https://www.visioforge.com/media-player-sdk-net){ .md-button .md-button--primary target="_blank" } [Media Blocks SDK .NET](https://www.visioforge.com/media-blocks-sdk-net){ .md-button .md-button--primary target="_blank" }

## Introducción

Desplegar aplicaciones .NET con SDKs de VisioForge en Ubuntu Linux ofrece múltiples beneficios, incluyendo compatibilidad multiplataforma, acceso a hardware específico de Linux y la capacidad de ejecutar sus aplicaciones multimedia en entornos que van desde infraestructura de servidor hasta dispositivos edge. Esta guía completa le llevará a través del proceso completo de configurar su entorno Ubuntu, instalar las dependencias necesarias y desplegar su aplicación .NET con VisioForge.

La familia de SDKs de VisioForge funciona en Ubuntu y otras distribuciones Linux que soporten bibliotecas `GStreamer`. Las plataformas adicionales soportadas incluyen dispositivos `Nvidia Jetson` y `Raspberry Pi`, haciéndolo perfecto para una amplia gama de aplicaciones desde software multimedia de escritorio hasta soluciones IoT.

## Requisitos del sistema

Antes de desplegar su aplicación, asegúrese de que su entorno Ubuntu cumpla estos requisitos mínimos:

- Ubuntu 22.04 LTS o posterior (GStreamer 1.20); algunas funciones, como los bloques OpenCV y el canal de retorno de audio ONVIF, necesitan GStreamer 1.22 o posterior, como Ubuntu 24.04 o Debian 12
- Runtime .NET 8.0 o posterior
- Al menos 4GB RAM (8GB recomendado para procesamiento de video)
- Arquitectura x86_64 o ARM64
- Conexión a internet para instalación de paquetes

## Instalación y configuración

### Instalar .NET

Descargue el último paquete de [instalador .NET](https://dotnet.microsoft.com/en-us/download/dotnet) del sitio web de Microsoft y siga las instrucciones de instalación.

## Instalación de GStreamer

GStreamer forma la columna vertebral multimedia para los SDKs de VisioForge en plataformas Linux. Proporciona funcionalidad esencial para captura, procesamiento y reproducción de audio y video.

### Paquetes GStreamer requeridos

Instale los siguientes paquetes GStreamer usando apt-get. Requerimos v1.20.0 o posterior (v1.22.0 o posterior para algunas funciones, como los bloques OpenCV y el canal de retorno de audio ONVIF), aunque v1.24.0+ es altamente recomendado para acceso a las últimas características y optimizaciones:

- `gstreamer1.0-plugins-base`: Plugins esenciales de línea base
- `gstreamer1.0-plugins-good`: Plugins de alta calidad, bien probados
- `gstreamer1.0-plugins-bad`: Plugins más nuevos de calidad variable
- `gstreamer1.0-plugins-ugly`: Demultiplexor ASF/WMV y otros plugins de formatos con restricciones de licencia
- `gstreamer1.0-alsa`: Soporte de audio ALSA
- `gstreamer1.0-gl`: Soporte de renderizado OpenGL
- `gstreamer1.0-pulseaudio`: Integración con PulseAudio
- `libges-1.0-0`: GStreamer Editing Services
- `libgstrtspserver-1.0-0`: biblioteca de servidor RTSP de GStreamer, necesaria para `RTSPServerBlock` y `ONVIFServerBlock`
- `gstreamer1.0-libav`: Integración FFMPEG, necesaria para el codificador de audio AAC predeterminado de las salidas de grabación y streaming (MP4, MOV, MKV, M4A, MPEG-TS, FLV, HLS, DASH, RTMP, SRT, RIST, grabación previa al evento) y para un soporte de formatos más amplio

### Script de instalación completo

Los siguientes comandos actualizarán sus repositorios de paquetes e instalarán todos los componentes GStreamer requeridos:

```bash
sudo apt update
```

```bash
sudo apt install gstreamer1.0-plugins-base gstreamer1.0-plugins-good gstreamer1.0-plugins-bad gstreamer1.0-plugins-ugly gstreamer1.0-alsa gstreamer1.0-gl gstreamer1.0-pulseaudio gstreamer1.0-libav libges-1.0-0 libgstrtspserver-1.0-0
```

### Requisitos adicionales para Raspberry Pi

Para Raspberry Pi, adicionalmente, necesita instalar los siguientes paquetes:

```bash
sudo apt install gstreamer1.0-libcamera
```

### Verificar la instalación de GStreamer

Después de la instalación, verifique su configuración de GStreamer ejecutando:

```bash
gst-inspect-1.0 --version
```

Esto debería mostrar la versión instalada de GStreamer. Asegúrese de que cumpla el requisito mínimo (1.20.0+, o 1.22.0+ para algunas funciones) o idealmente muestre 1.24.0 o posterior.

## Paquetes NuGet requeridos

Al desplegar su aplicación .NET en Ubuntu, necesitará incluir paquetes NuGet adicionales específicos de plataforma que proporcionen las bibliotecas nativas y bindings necesarios.

### Paquete principal adicional de Linux

Añada el paquete [VisioForge.CrossPlatform.Core.Linux.x64](https://www.nuget.org/packages/VisioForge.CrossPlatform.Core.Linux.x64), o [VisioForge.CrossPlatform.Core.Linux.arm64](https://www.nuget.org/packages/VisioForge.CrossPlatform.Core.Linux.arm64) en ARM64, a toda aplicación Linux. Contiene las bibliotecas nativas propias del SDK (la conversión de color que usan las capturas de imagen, la conversión de fotogramas a mapas de bits y las superposiciones, el efecto 3D LUT, Data Matrix) y nada de GStreamer, que procede de los paquetes del sistema instalados anteriormente. Referencie solo el de su arquitectura de destino.

### Visión por computadora con OpenCV

Para los bloques OpenCV (`VisioForge.Core.MediaBlocks.OpenCV`, entre ellos `VideoStabilizationBlock`), añada también el paquete de su arquitectura:

- [VisioForge.CrossPlatform.OpenCV.Linux.x64](https://www.nuget.org/packages/VisioForge.CrossPlatform.OpenCV.Linux.x64)
- [VisioForge.CrossPlatform.OpenCV.Linux.arm64](https://www.nuget.org/packages/VisioForge.CrossPlatform.OpenCV.Linux.arm64)

El paquete copia junto a su aplicación un plugin de GStreamer con OpenCV enlazado en su interior, además de los archivos de cascada Haar que `CVFaceDetectBlock`, `CVFaceBlurBlock` y `CVHandDetectBlock` cargan por defecto; el SDK carga el plugin al iniciarse. Funciona con GStreamer 1.22 o posterior de la distribución: Debian 12, Ubuntu 24.04 y versiones posteriores. Ubuntu 22.04 incluye GStreamer 1.20 y no es compatible con estos bloques. No use en su lugar el paquete `gstreamer1.0-opencv` de la distribución: no incluye `vfdeshake`, por lo que `VideoStabilizationBlock` sigue sin estar disponible, y sus demás elementos no tienen las correcciones del SDK. Si de todos modos está instalado, el SDK usa los elementos de este paquete en su lugar solo mientras nada cargue ese plugin antes de que el SDK se inicialice: ambos plugins definen los mismos tipos de elementos y gana el que se carga primero. No lo cargue usted mismo (por ejemplo con `Gst.Plugin.LoadByName("opencv")`); desinstalarlo (`sudo apt remove gstreamer1.0-opencv`) descarta el conflicto.

### Entorno de desarrollo

Puede usar Rider para desarrollar su proyecto en Linux. Por favor consulte la página de instalación de [Rider](../install/rider.md) para más información.

## Despliegue de la aplicación

Siga estos pasos para desplegar su aplicación en Ubuntu:

### Publicar su aplicación

Para crear un despliegue autocontenido que incluya todas las dependencias del runtime .NET:

```bash
dotnet publish -c Release -r linux-x64 --self-contained true
```

Para despliegues más pequeños donde la máquina objetivo ya tiene .NET instalado:

```bash
dotnet publish -c Release -r linux-x64 --self-contained false
```

En ARM64, use `-r linux-arm64` en ambos comandos; los dos paquetes core contienen los mismos nombres de archivo, así que un proyecto referencia exactamente uno, y este fragmento lo elige según el identificador de runtime, también el de un perfil de publicación, o según la arquitectura de la máquina de compilación cuando no se indica ninguno:

```xml
<ItemGroup>
  <PackageReference Include="VisioForge.CrossPlatform.Core.Linux.arm64" Version="[2026.10.26]" Condition="$(RuntimeIdentifier.EndsWith('-arm64')) or ('$(RuntimeIdentifier)' == '' and $(NETCoreSdkRuntimeIdentifier.EndsWith('-arm64')))"/>
  <PackageReference Include="VisioForge.CrossPlatform.Core.Linux.x64" Version="[2026.12.22]" Condition="!($(RuntimeIdentifier.EndsWith('-arm64')) or ('$(RuntimeIdentifier)' == '' and $(NETCoreSdkRuntimeIdentifier.EndsWith('-arm64'))))"/>
</ItemGroup>
```

El fragmento es para un proyecto que solo tiene Linux como destino y guarda las versiones de los paquetes en el archivo de proyecto. Un proyecto que también se compila para Windows o macOS, o que usa la administración central de paquetes, toma la variante de la [instalación de Avalonia](../install/avalonia.md).

### Estructura de despliegue

Su carpeta de despliegue debería contener:

- Su ejecutable de aplicación
- DLLs de la aplicación
- Ensamblados del SDK de VisioForge
- Bibliotecas nativas de Linux de los paquetes NuGet de VisioForge

### Establecer permisos de ejecución

Asegúrese de que su ejecutable de aplicación tenga los permisos adecuados:

```bash
chmod +x ./NombreDeTuAplicacion
```

## Consideraciones de hardware

### Soporte de cámaras

Ubuntu soporta varios tipos de cámaras:

- **Webcams USB**: La mayoría de las webcams USB funcionan directamente
- **Cámaras IP**: Soportadas vía RTSP, streams HTTP
- **Cámaras profesionales**: Muchas cámaras profesionales con drivers Linux son soportadas
- **Dispositivos virtuales**: v4l2loopback puede usarse para creación de cámaras virtuales

Para listar dispositivos de cámara disponibles:

```bash
v4l2-ctl --list-devices
```

### Dispositivos de audio

La captura y reproducción de audio es soportada a través de:

- ALSA (Advanced Linux Sound Architecture)
- PulseAudio

Para listar dispositivos de audio disponibles:

```bash
arecord -L  # Para dispositivos de grabación
aplay -L    # Para dispositivos de reproducción
```

## Ejecución bajo WSL (WSLg)

WSLg es conveniente para el desarrollo, y todo excepto la vista previa de video funciona en él igual que en una instalación nativa. La vista previa de video es la única excepción: cuando el control `VideoView` crea su ventana hija nativa (HWND en Windows, X11/XEmbed en Linux), la pila de ventanas de WSLg no consigue inicializarla y la aplicación se cierra en cuanto llega el primer fotograma — normalmente con errores de Mesa como `ZINK: failed to choose pdev` o `failed to create dri2 screen` en la consola. Es una limitación de WSLg, no un defecto de la aplicación ni del SDK.

Para desarrollar dentro de WSL, cambie el `VideoView` a renderizado por software antes de iniciar el pipeline — el video se dibuja dentro del árbol visual de Avalonia, no se crea ninguna ventana hija nativa y las vistas previas funcionan bajo WSLg:

```cs
videoView.SetNativeRendering(false);
```

El modo software cuesta una copia de CPU por fotograma y está pensado para desarrollo y escenarios de superposición; en una instalación nativa de Ubuntu, la incrustación nativa por defecto sigue siendo la vía recomendada. Véase [Superponer controles Avalonia sobre el video](../general/code-samples/avalonia-controls-over-video.md) para más detalles.

## Solución de problemas

### Problemas de permisos

Los problemas de acceso a cámara o dispositivos de audio a menudo pueden resolverse agregando su usuario a los grupos apropiados:

```bash
sudo usermod -a -G video,audio $USER
```

Recuerde cerrar sesión y volver a entrar para que los cambios de grupo tomen efecto.

### El inicio de la reproducción no termina (GStreamer 1.24.11 y posteriores)

GStreamer 1.24.11 y posteriores, tal como se distribuyen en Debian 13 (1.26) y Ubuntu 26.04 LTS (1.28), contienen un error de GStreamer ([gstreamer#4472](https://gitlab.freedesktop.org/gstreamer/gstreamer/-/issues/4472)): en muy raras ocasiones, el inicio de la reproducción de un archivo nunca termina, y detener o liberar el reproductor después también se bloquea. Ubuntu 22.04, Ubuntu 24.04 y Debian 12 incluyen versiones anteriores de GStreamer y no se ven afectados. Se ha propuesto una corrección en GStreamer ([!13249](https://gitlab.freedesktop.org/gstreamer/gstreamer/-/merge_requests/13249)). Si su aplicación no puede tolerarlo, despliéguela en Ubuntu 24.04 LTS o Debian 12.

### Optimización de rendimiento

Para rendimiento óptimo en Ubuntu:

- Use la última versión de GStreamer (1.24.0+)
- Habilite la aceleración de hardware donde esté disponible
- Para GPUs NVIDIA, instale los paquetes apropiados de CUDA y nvcodec
- Ajuste la prioridad del proceso usando `nice` para aplicaciones intensivas en recursos

## Conclusión

Desplegar aplicaciones del SDK de VisioForge en Ubuntu proporciona un entorno potente y flexible para aplicaciones multimedia. Siguiendo esta guía, puede asegurar que su aplicación .NET aproveche las capacidades completas del ecosistema del SDK de VisioForge en plataformas Linux.

Para escenarios de despliegue específicos o asistencia de solución de problemas, consulte la documentación completa disponible en el sitio web de VisioForge o contacte a nuestro equipo de soporte técnico.

---
Visite nuestra página de [GitHub](https://github.com/visioforge/.Net-SDK-s-samples) para obtener más ejemplos de código.