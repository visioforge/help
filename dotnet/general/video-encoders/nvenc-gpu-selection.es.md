---
title: "Selección de GPU NVENC: elegir la GPU NVIDIA correcta"
description: "Fije los codificadores NVENC H.264, HEVC y AV1 a una GPU NVIDIA concreta en VisioForge .NET: AdapterLuid en Windows, CudaDeviceId en Windows y Linux."
sidebar_label: Selección de GPU NVENC
tags:
  - Video Capture SDK
  - Media Blocks SDK
  - Video Edit SDK
  - .NET
  - MediaBlocksPipeline
  - VideoCaptureCoreX
  - VideoEditCoreX
  - Windows
  - Linux
  - Encoding
  - NVENC
  - C#
primary_api_classes:
  - NVENCH264EncoderSettings
  - NVENCHEVCEncoderSettings
  - NVENCAV1EncoderSettings
  - NVENCBaseEncoderSettings
  - DXGIAdapterEnumerator

---

# Selección de GPU NVENC

[Video Capture SDK .NET](https://www.visioforge.com/video-capture-sdk-net){ .md-button .md-button--primary target="_blank" } [Video Edit SDK .NET](https://www.visioforge.com/video-edit-sdk-net){ .md-button .md-button--primary target="_blank" } [Media Blocks SDK .NET](https://www.visioforge.com/media-blocks-sdk-net){ .md-button .md-button--primary target="_blank" }

De forma predeterminada, un codificador NVENC se ejecuta en la GPU NVIDIA que elige el elemento codificador. Con la opción que se describe aquí, el codificador se ejecuta en la GPU que usted indique.

## Cuándo usarla

Se necesita en un equipo con más de una GPU NVIDIA: un portátil con GPU integrada y tarjeta dedicada, una estación de trabajo con dos tarjetas o un servidor donde la GPU de pantalla no debe codificar. Sin esta opción, el codificador puede acabar en cualquiera de las GPU, y el flujo compite entonces con el escritorio por el adaptador de pantalla.

## Elegir la GPU en Windows

`NVENCBaseEncoderSettings.AdapterLuid` acepta el LUID del adaptador DXGI de la GPU. `DXGIAdapterEnumerator.Enumerate()` enumera los adaptadores del equipo; filtre la lista para quedarse con las entradas NVIDIA (`VendorId` 0x10DE) que no sean el adaptador de software (`IsSoftware` false) y muéstrelas al usuario.

```csharp
using System.Linq;
using VisioForge.Core.MediaBlocks.VideoEncoders;
using VisioForge.Core.Types.X.VideoEncoders;
using VisioForge.Core.Windows;

// Los adaptadores NVIDIA que tiene este equipo.
var nvidia = DXGIAdapterEnumerator.Enumerate()
    .Where(a => a.VendorId == 0x10DE && !a.IsSoftware)
    .ToList();

// Fije el codificador H.264 a la GPU que eligió el usuario (su Luid es lo que acepta el codificador).
var settings = new NVENCH264EncoderSettings
{
    Bitrate = 5000,
    AdapterLuid = nvidia[0].Luid
};

var encoder = new H264EncoderBlock(settings);
```

La misma propiedad existe en `NVENCHEVCEncoderSettings` y `NVENCAV1EncoderSettings`; procede de `NVENCBaseEncoderSettings` y se aplica por igual al pipeline de Media Blocks, a `VideoCaptureCoreX`, a `VideoEditCoreX` y a la salida del servidor RTSP.

Con `AdapterLuid`, el SDK escribe además el id de dispositivo CUDA que CUDA informa para ese adaptador (`cuDeviceGetLuid`): el SDK entrega los fotogramas en memoria del sistema y el elemento de GPU automática codifica esa entrada a través de su dispositivo CUDA, por lo que ambos valores son necesarios para fijar la sesión. La correspondencia procede del controlador CUDA, no del orden de enumeración DXGI, así que sigue siendo correcta en un equipo con dos tarjetas NVIDIA. Si se definen `AdapterLuid` y `CudaDeviceId` a la vez, prevalece `AdapterLuid`.

## Elegir la GPU por id de dispositivo CUDA

`NVENCBaseEncoderSettings.CudaDeviceId` acepta el id de dispositivo CUDA y funciona en Windows y Linux. En Linux es la única opción: `AdapterLuid` es una propiedad de Windows, y una sesión de Linux que la defina no arranca y devuelve un error en lugar de codificar en otra GPU.

```csharp
var settings = new NVENCH264EncoderSettings
{
    CudaDeviceId = 1
};
```

## Qué ocurre cuando la GPU no se puede aplicar

Con una GPU definida, el codificador funciona mediante el elemento NVENC de GPU automática (`nvautogpuh264enc`, `nvautogpuh265enc` o `nvautogpuav1enc`) en lugar de la familia `nvh264enc` simple, porque solo aquellos aceptan la propiedad. El SDK vuelve a leer el valor del elemento: cuando el elemento conserva su propio valor - un LUID o un id de dispositivo que no corresponde a ninguna GPU del equipo, una compilación de GStreamer sin los elementos de GPU automática, o `AdapterLuid` en un sistema que no es Windows - el pipeline no arranca y devuelve un error que indica el valor solicitado y el que conservó el elemento. Nunca recurre a otra GPU en silencio.

Sin ninguna de las dos propiedades no cambia nada: el SDK sigue usando el elemento simple, exactamente como en versiones anteriores.

## Limitaciones

- `AdapterLuid` es exclusivo de Windows; `CudaDeviceId` funciona en Windows y Linux.
- El plugin NVENC de GStreamer registra los elementos de GPU automática tanto en Windows como en Linux (`gst-plugins-bad`, `sys/nvcodec/plugin.c`): H.264 y HEVC desde 1.22, AV1 desde 1.26. Los runtimes redistribuidos los incluyen; con un plugin anterior, el codificador informa de que no está disponible.
- `AdapterLuid` se resuelve al id de dispositivo CUDA mediante el controlador CUDA (`cuDeviceGetLuid`), no mediante el orden de enumeración DXGI, así que no se pueden confundir dos tarjetas NVIDIA. Cuando falta `nvcuda.dll` o ningún dispositivo CUDA tiene ese LUID, el pipeline no arranca en lugar de adivinar.
- Esta página trata solo de NVENC. Los codificadores AMD AMF, Intel QSV, Media Foundation y D3D12 fijan una GPU mediante el nombre del elemento por dispositivo (`amfh264device1enc`, `qsvh264device1enc`, ...), no mediante una propiedad de la configuración.
