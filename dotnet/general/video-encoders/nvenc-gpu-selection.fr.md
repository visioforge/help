---
title: "Sélection du GPU NVENC : comment choisir le GPU NVIDIA"
description: "Épinglez les encodeurs NVENC H.264, HEVC et AV1 sur un GPU NVIDIA choisi dans VisioForge .NET : AdapterLuid sous Windows, CudaDeviceId sous Windows et Linux."
sidebar_label: Sélection du GPU NVENC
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

# Sélection du GPU NVENC

[Video Capture SDK .NET](https://www.visioforge.com/video-capture-sdk-net){ .md-button .md-button--primary target="_blank" } [Video Edit SDK .NET](https://www.visioforge.com/video-edit-sdk-net){ .md-button .md-button--primary target="_blank" } [Media Blocks SDK .NET](https://www.visioforge.com/media-blocks-sdk-net){ .md-button .md-button--primary target="_blank" }

Par défaut, un encodeur NVENC s'exécute sur le GPU NVIDIA choisi par l'élément encodeur. Avec le réglage décrit ici, l'encodeur s'exécute sur le GPU que vous désignez.

## Quand l'utiliser

Il est nécessaire sur une machine dotée de plusieurs GPU NVIDIA : un portable avec un GPU intégré et une carte dédiée, une station de travail avec deux cartes, ou un serveur où le GPU d'affichage ne doit pas encoder. Sans ce réglage, l'encodeur peut se retrouver sur l'un ou l'autre GPU, et le flux entre alors en concurrence avec le bureau pour l'adaptateur d'affichage.

## Choisir le GPU sous Windows

`NVENCBaseEncoderSettings.AdapterLuid` prend le LUID d'adaptateur DXGI du GPU. `DXGIAdapterEnumerator.Enumerate()` énumère les adaptateurs de la machine ; filtrez la liste pour ne garder que les entrées NVIDIA (`VendorId` 0x10DE) qui ne sont pas l'adaptateur logiciel (`IsSoftware` false), puis présentez-la à l'utilisateur.

```csharp
using System.Linq;
using VisioForge.Core.MediaBlocks.VideoEncoders;
using VisioForge.Core.Types.X.VideoEncoders;
using VisioForge.Core.Windows;

// Les adaptateurs NVIDIA présents sur cette machine.
var nvidia = DXGIAdapterEnumerator.Enumerate()
    .Where(a => a.VendorId == 0x10DE && !a.IsSoftware)
    .ToList();

// Épinglez l'encodeur H.264 sur le GPU choisi par l'utilisateur (son Luid est la valeur acceptée par l'encodeur).
var settings = new NVENCH264EncoderSettings
{
    Bitrate = 5000,
    AdapterLuid = nvidia[0].Luid
};

var encoder = new H264EncoderBlock(settings);
```

La même propriété existe sur `NVENCHEVCEncoderSettings` et `NVENCAV1EncoderSettings` ; elle vient de `NVENCBaseEncoderSettings` et s'applique de la même façon au pipeline Media Blocks, à `VideoCaptureCoreX`, à `VideoEditCoreX` et à la sortie du serveur RTSP.

Avec `AdapterLuid`, le SDK écrit aussi l'identifiant de périphérique CUDA que CUDA signale pour cet adaptateur (`cuDeviceGetLuid`) : le SDK fournit les images en mémoire système et l'élément à sélection automatique de GPU encode cette entrée via son périphérique CUDA, donc les deux valeurs sont nécessaires pour épingler la session. La correspondance vient du pilote CUDA, pas de l'ordre d'énumération DXGI, et reste donc correcte sur une machine à deux cartes NVIDIA. Si `AdapterLuid` et `CudaDeviceId` sont définis tous les deux, `AdapterLuid` l'emporte.

## Choisir le GPU par identifiant de périphérique CUDA

`NVENCBaseEncoderSettings.CudaDeviceId` prend l'identifiant de périphérique CUDA et fonctionne sous Windows et Linux. Sous Linux, c'est la seule option : `AdapterLuid` est une propriété Windows, et une session Linux qui la définit ne démarre pas et renvoie une erreur au lieu d'encoder sur un autre GPU.

```csharp
var settings = new NVENCH264EncoderSettings
{
    CudaDeviceId = 1
};
```

## Ce qui se passe lorsque le GPU ne peut pas être appliqué

Avec un GPU défini, l'encodeur passe par l'élément NVENC à sélection automatique de GPU (`nvautogpuh264enc`, `nvautogpuh265enc` ou `nvautogpuav1enc`) au lieu de la famille `nvh264enc` simple, car seuls ces éléments acceptent la propriété. Le SDK relit la valeur depuis l'élément : lorsque l'élément conserve sa propre valeur - un LUID ou un identifiant de périphérique qui ne correspond à aucun GPU de la machine, une version de GStreamer sans les éléments à sélection automatique, ou `AdapterLuid` sur un système non Windows - le pipeline ne démarre pas et renvoie une erreur indiquant la valeur demandée et celle conservée par l'élément. Il ne se rabat jamais silencieusement sur un autre GPU.

Sans aucune des deux propriétés, rien ne change : le SDK continue d'utiliser l'élément simple, exactement comme dans les versions précédentes.

## Limitations

- `AdapterLuid` est réservé à Windows ; `CudaDeviceId` fonctionne sous Windows et Linux.
- Le plugin NVENC de GStreamer enregistre les éléments à sélection automatique de GPU sous Windows comme sous Linux (`gst-plugins-bad`, `sys/nvcodec/plugin.c`) : H.264 et HEVC depuis 1.22, AV1 depuis 1.26. Les runtimes redistribués les contiennent ; avec un plugin plus ancien, l'encodeur signale qu'il n'est pas disponible.
- `AdapterLuid` est résolu en identifiant de périphérique CUDA par le pilote CUDA (`cuDeviceGetLuid`), pas par l'ordre d'énumération DXGI : deux cartes NVIDIA ne peuvent donc pas être confondues. Si `nvcuda.dll` est absent ou si aucun périphérique CUDA ne porte ce LUID, le pipeline ne démarre pas au lieu de deviner.
- Cette page ne traite que de NVENC. Les encodeurs AMD AMF, Intel QSV, Media Foundation et D3D12 épinglent un GPU par le nom de l'élément par périphérique (`amfh264device1enc`, `qsvh264device1enc`, ...), pas par une propriété de réglage.
