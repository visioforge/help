---
title: "Cursos de vídeo H.264 de pago en C# .NET: cifrado y DRM"
description: "Cifre con contraseña cursos H.264 de pago frente a descargas y grabación de pantalla: reprodúzcalos solo en su app C# y marque a cada comprador; DRM web."
tags:
  - Media Blocks SDK
  - .NET
  - MediaBlocksPipeline
  - Windows
  - macOS
  - Linux
  - Android
  - iOS
  - Encryption
  - DRM
  - Watermark
  - Overlay
  - H.264
  - MP4
  - C#
  - NuGet
primary_api_classes:
  - VideoEncryptor
  - VideoDecryptorStream
  - StreamSourceBlock
  - DecodeBinBlock
  - OverlayManagerBlock
  - OverlayManagerText
  - VideoRendererBlock
  - SimpleVideoMarkBlock
  - SimpleVideoMarkDetectBlock
---

# Cómo proteger cursos de vídeo H.264 de pago frente a descargas y grabación de pantalla en C# .NET

[Media Blocks SDK .NET](https://www.visioforge.com/media-blocks-sdk-net){ .md-button .md-button--primary target="_blank" }

Para disuadir la descarga y la grabación de pantalla de cursos de vídeo H.264 de pago, elija la protección según dónde se ejecute el reproductor. En un **navegador web** el enfoque que funciona es el DRM comercial (Widevine, PlayReady o FairPlay de un servicio de DRM); en un **reproductor de escritorio que usted mismo cree** en .NET, VisioForge Media Blocks SDK cifra cada lección H.264, la reproduce solo dentro de su aplicación con descifrado al vuelo y dibuja una marca de agua por comprador en cada fotograma de vídeo.

Un navegador tiene que recibir una clave para reproducir cualquier contenido, así que el vídeo HTML5 simple o HLS entrega los medios al espectador, y VisioForge no es un SDK de DRM para navegadores. La misma configuración encaja en una escuela o en un negocio de cursos que busca cifrado de vídeo para profesores y creadores de cursos.

## Enfoques de SDK y DRM para un reproductor de vídeo seguro que funcionan

| Tarea | SDK .NET de VisioForge | Cómo |
| --- | --- | --- |
| Cifrar lecciones H.264 con una contraseña | Sí, multiplataforma | `VideoEncryptor` y `VideoDecryptorStream`: AES-128-CBC, clave derivada de una contraseña y una sal de 16 bytes con PBKDF2 |
| Reproducir vídeo cifrado solo en su propia aplicación, sin archivo en claro en disco | Sí, multiplataforma | `VideoDecryptorStream` → `StreamSourceBlock` → `DecodeBinBlock` → `VideoRendererBlock` |
| Marca de agua por comprador en la reproducción | Sí, multiplataforma | `OverlayManagerBlock` con `OverlayManagerText` (o `OverlayManagerImage`) |
| Identificador de lote visible y legible por máquina en los fotogramas codificados | Sí, multiplataforma | `SimpleVideoMarkBlock` y `SimpleVideoMarkDetectBlock`; 5 bits (0–31), una codificación por valor |
| AES-256 | Sí | `EncryptorBlock` y `DecryptorBlock` de Media Blocks (solo flujo, sin búsqueda) con `AESCipher.AES_256` y una clave y un IV hexadecimales; en Windows también los motores nativos DirectShow (`FastEncrypt_Start` con `v9: true`, `Encrypted_File_DS`), vea [Cifrado AES-256](#cifrado-aes-256) |
| DRM para navegador (Widevine, PlayReady, FairPlay) | No | Use un servicio de DRM para el reproductor web |
| Bloquear la grabación de pantalla o una cámara | No | No está en el SDK |
| Marca de agua forense invisible | No | Las marcas de agua que ofrece VisioForge son visibles |

## Cómo funciona el reproductor de escritorio

Una lección se cifra una vez, al publicarla. El reproductor abre el archivo cifrado, lo descifra en un flujo .NET con búsqueda, alimenta el flujo a GStreamer para su decodificación, dibuja la marca de agua del comprador actual sobre el vídeo decodificado y lo muestra. GStreamer lee cada byte del flujo que descifra en memoria, así que no se escribe ninguna copia sin cifrar de la lección en disco.

```mermaid
graph LR
    lesson["lesson-01.mp4"] -->|"VideoEncryptor + salt"| enc["lesson-01.vfenc + .salt"]
    enc -->|"FileStream"| dec["VideoDecryptorStream"]
    dec -->|"Stream"| src["StreamSourceBlock"]
    src --> decode["DecodeBinBlock"]
    decode -->|"video"| overlay["OverlayManagerBlock<br/>marca de agua del comprador"]
    overlay --> renderer["VideoRendererBlock"]
    decode -->|"audio"| audio["AudioRendererBlock"]
```

## Requisitos previos

- .NET 10. Los ejemplos son aplicaciones de consola; los mismos bloques funcionan en WPF y WinForms en Windows, y en MAUI y Avalonia en Windows, macOS y Linux. La herramienta de cifrado y el reproductor deben apuntar ambos a .NET 6 o posterior, o ambos a .NET Framework 4.7.2 — vea el [Paso 1](#paso-1-cifrar-cada-leccion-con-una-contrasena).
- Paquete NuGet [`VisioForge.DotNet.MediaBlocks`](https://www.nuget.org/packages/VisioForge.DotNet.MediaBlocks):

```xml
<PackageReference Include="VisioForge.DotNet.MediaBlocks" Version="[2026.12.22]" />
```

En Windows también los paquetes de runtime nativos:

```xml
<PackageReference Include="VisioForge.CrossPlatform.Core.Windows.x64" Version="[2026.12.17]" />
<PackageReference Include="VisioForge.CrossPlatform.Libav.Windows.x64" Version="[2026.12.17]" />
```

Para otras plataformas vea la [guía de despliegue](../../deployment-x/index.md). [Descargue la versión de prueba gratuita](https://www.visioforge.com/media-blocks-sdk-net?from=protect-paid-video-courses-guide#download) para ejecutar las demos sin licencia.

## Paso 1: Cifrar cada lección con una contraseña

`VideoEncryptor.EncryptAsync` recibe el archivo en claro, la ruta de salida, una contraseña y una sal de 16 bytes. La clave y el IV se derivan de la contraseña y la sal con PBKDF2 (10000 iteraciones), usando SHA-256 en .NET 6 y posteriores y SHA-1 en .NET Framework 4.7.2. Los datos se cifran con AES-128-CBC, y una cabecera de 16 bytes registra la longitud original, de modo que el descifrado devuelve el archivo byte a byte. Se puede cifrar cualquier archivo, no solo MP4.

El cambio de hash hace que los dos runtimes sean incompatibles: una lección cifrada por una herramienta .NET 10 no se descifra en un reproductor WPF o WinForms de .NET Framework 4.7.2, ni al revés. Cifre y reproduzca en el mismo lado de .NET 6.

Use una sal aleatoria distinta para cada lección y guarde la sal junto al archivo cifrado. La sal no es un secreto; la contraseña sí. El archivo de vídeo cifrado ya no es un MP4 y ningún reproductor normal lo abre.

<!-- vf-compile -->
```csharp
using System.IO;
using System.Security.Cryptography;
using VisioForge.Core.VideoEncryption;

// dotnet run -- "course password" lesson-01.mp4 lesson-01.vfenc
var salt = RandomNumberGenerator.GetBytes(16);
await VideoEncryptor.EncryptAsync(args[1], args[2], args[0], salt);
await File.WriteAllBytesAsync(args[2] + ".salt", salt);
```

## Paso 2: Reproducir la lección solo dentro de su aplicación

El reproductor siguiente hace toda la cadena de escritorio:

- `File.OpenRead` abre el archivo cifrado `.vfenc`.
- `VideoDecryptorStream.DecryptToStream` devuelve un `Stream` con búsqueda que descifra al vuelo con la contraseña y la sal del archivo `.salt`.
- `StreamSourceBlock` lee ese flujo dentro del pipeline y `DecodeBinBlock` demultiplexa y decodifica vídeo H.264 y audio AAC.
- `OverlayManagerBlock` dibuja el nombre del comprador sobre el vídeo.
- `VideoRendererBlock` y `AudioRendererBlock` lo reproducen. Una aplicación de consola en Windows o Linux pasa `IntPtr.Zero` para que el renderizador abra su propia ventana; una aplicación WPF, WinForms, MAUI o Avalonia pasa un `IVideoView` en su lugar: `new VideoRendererBlock(pipeline, videoView)`.

En macOS el programa de consola anterior no reproduce: el renderizador de ventana necesita el bucle de ejecución de AppKit en el hilo principal, y una aplicación de consola mantiene ese hilo bloqueado mientras espera la entrada. Use una aplicación de interfaz que pase su `IVideoView`, o una aplicación `net10.0-macos` que atienda el bucle de ejecución; vea [Aplicaciones de consola en macOS](../../deployment-x/macOS.md).

<!-- vf-compile -->
```csharp
using System;
using System.IO;
using System.Threading.Tasks;
using SkiaSharp;
using VisioForge.Core;
using VisioForge.Core.MediaBlocks;
using VisioForge.Core.MediaBlocks.AudioRendering;
using VisioForge.Core.MediaBlocks.Sources;
using VisioForge.Core.MediaBlocks.Special;
using VisioForge.Core.MediaBlocks.VideoProcessing;
using VisioForge.Core.MediaBlocks.VideoRendering;
using VisioForge.Core.Types.X.VideoEffects;
using VisioForge.Core.VideoEncryption;

// dotnet run -- lesson-01.vfenc "course password" buyer@example.com
var encryptedPath = args[0];
var password = args[1];
var buyer = args[2];

await VisioForgeX.InitSDKAsync();

try
{
    using var encryptedStream = File.OpenRead(encryptedPath);
    using var decryptor = new VideoDecryptorStream();
    var decryptedStream = decryptor.DecryptToStream(
        encryptedStream, password, File.ReadAllBytes(encryptedPath + ".salt"));

    await using var pipeline = new MediaBlocksPipeline();
    pipeline.OnError += (_, e) => Console.WriteLine(e.Message);

    var source = new StreamSourceBlock(decryptedStream);
    var decode = new DecodeBinBlock(renderVideo: true, renderAudio: true);

    var overlay = new OverlayManagerBlock();
    var watermark = new OverlayManagerText(buyer, 40, 40)
    {
        Color = SKColors.White,
        Opacity = 0.5
    };
    watermark.Font.Size = 28;
    overlay.Video_Overlay_Add(watermark);

    var videoRenderer = new VideoRendererBlock(pipeline, IntPtr.Zero);
    var audioRenderer = new AudioRendererBlock();

    pipeline.Connect(source.Output, decode.Input);
    pipeline.Connect(decode.VideoOutput, overlay.Input);
    pipeline.Connect(overlay.Output, videoRenderer.Input);
    pipeline.Connect(decode.AudioOutput, audioRenderer.Input);

    if (!await pipeline.StartAsync())
    {
        return;
    }

    Console.WriteLine("Playing. Press Enter to stop.");
    Console.ReadLine();
    await pipeline.StopAsync();
}
finally
{
    VisioForgeX.DestroySDK();
}
```

`StreamSourceBlock` requiere un flujo con búsqueda, y el flujo que devuelve `VideoDecryptorStream` admite búsqueda, así que el reproductor puede buscar dentro de la lección.

## Paso 3: Marca de agua por comprador

La marca de agua es una superposición normal dibujada después de la decodificación, antes del renderizado. Construya su texto a partir del comprador que ha iniciado sesión (correo electrónico, número de pedido o ambos) para que una captura de pantalla o una grabación de pantalla lleve la identidad del comprador:

```csharp
var overlay = new OverlayManagerBlock();

var watermark = new OverlayManagerText($"Licensed to {buyerEmail} · order {orderId}", 40, 40)
{
    Color = SKColors.White,
    Opacity = 0.5
};
watermark.Font.Size = 28;
overlay.Video_Overlay_Add(watermark);

pipeline.Connect(decode.VideoOutput, overlay.Input);
pipeline.Connect(overlay.Output, videoRenderer.Input);
```

- Mantenga el texto en pantalla durante toda la lección. `StartTime` y `EndTime` controlan cuándo es visible una superposición; los valores predeterminados la muestran durante todo el vídeo.
- `OverlayManagerImage` coloca un logotipo o insignia PNG en lugar de texto; ambos pueden añadirse al mismo `OverlayManagerBlock`.
- `OverlayManagerText.TextProvider` devuelve una nueva cadena para cada fotograma y recibe la marca de tiempo del fotograma. Úselo para añadir el tiempo transcurrido o un reloj a la marca de agua. Se ejecuta en el hilo de streaming de GStreamer una vez por fotograma, así que lea un campo que ya esté establecido en lugar de bloquearse en el hilo de la interfaz.

### Un identificador de lote visible incrustado en el archivo codificado

La superposición anterior la dibuja su reproductor mientras se muestra y no está en el archivo cifrado, así que una copia descifrada fuera de su reproductor no lleva marca de agua; una grabación de pantalla de la salida del propio reproductor sí la lleva. En cambio, `SimpleVideoMarkBlock` dibuja una fila de barras marcadoras negras y blancas en los fotogramas antes de codificar; el patrón codifica un valor numérico, y `SimpleVideoMarkDetectBlock` lo lee de un archivo de vídeo y genera `VideoMarkDetected` con `DetectedPattern` y `Timestamp`. La marca es visible por diseño. Con los cinco marcadores de datos predeterminados codifica los cinco bits bajos, así que el valor va de 0 a 31: una codificación por valor, lo que la convierte en un identificador de lote o de edición más que por comprador. Use la superposición anterior para etiquetar a cada comprador.

## Cifrado AES-256

El asistente del Paso 1 es AES-128-CBC. Para AES-256, Media Blocks dispone de `EncryptorBlock` y `DecryptorBlock`: establezca `EncryptorDecryptorSettings.Cipher = AESCipher.AES_256` con una clave hexadecimal de 64 caracteres y un IV hexadecimal de 32 caracteres, y llame primero a `EncryptorBlock.IsAvailable()`.

Estos dos bloques solo funcionan en flujo. Envuelven `aesenc` y `aesdec` de GStreamer, que cifran y descifran los bytes del archivo en orden y no pueden buscar, así que el reproductor debe empezar por el principio del archivo. Use un MP4 faststart (índice al principio) para esta ruta; un MP4 sin faststart o la búsqueda dentro de la lección fallan. La clave y el IV permanecen en su aplicación: el archivo cifrado no lleva cabecera de IV. Para una lección cifrada con búsqueda protegida por contraseña y sal, use en cambio la ruta `VideoEncryptor` y `VideoDecryptorStream` del Paso 1.

En Windows, los motores nativos DirectShow también cifran y reproducen archivos AES-256, solo en Windows x86 y x64 (no hay cifrador ARM64). Los filtros de cifrado y descifrado se incluyen en `VisioForge.DotNet.Core.Redist.Base.x64` para x64 o `VisioForge.DotNet.Core.Redist.Base.x86` para x86. `FastEncrypt_Start` lee la entrada MP4 mediante el FFMPEG Source del paquete correspondiente `VisioForge.DotNet.Core.Redist.FFMPEG.x64` o `VisioForge.DotNet.Core.Redist.FFMPEG.x86`; el original debe contener vídeo H.264 y/o audio AAC o PCM.

- **Video Edit SDK .NET** — `VideoEditCore.FastEncrypt_Start(sourceFile, outputFile, EncryptionKeyType.String, key, v9: true, licenseKey: licenseKey)` escribe un archivo AES-256 sin recodificar; `licenseKey` es la clave de licencia opcional de Encryption SDK. Vea la [demo File Encryptor](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Video%20Edit%20SDK/WPF/CSharp/File%20Encryptor).
- **Media Player SDK .NET** — `Source_Mode = MediaPlayerSourceMode.Encrypted_File_DS` con la misma `Encryption_Key` y `Encryption_KeyType` lo reproduce.

Los filtros, las interfaces y los ejemplos de código están en la [página de Video Encryption SDK](../../../directshow/video-encryption-sdk/index.md).

## Reproductores web: use un servicio de DRM

H.264 es el códec adecuado para la entrega en navegador, pero el reproductor del navegador necesita otra capa de protección. En un elemento `<video>` de HTML5 el vídeo se decodifica en el ordenador del espectador, y una lista HLS con cifrado AES-128 lleva la clave al navegador; el flujo se puede descargar y descifrar.

La protección real en el navegador implica un sistema de DRM comercial (Google Widevine, Microsoft PlayReady o Apple FairPlay) con un servidor de licencias, servido mediante Extensiones de medios cifrados (Encrypted Media Extensions). Servicios de DRM como VdoCipher, EZDRM, Axinom y PallyCon ejecutan esa infraestructura por usted y suelen añadir marcas de agua dinámicas por sesión y disuasión de la grabación de pantalla en el navegador. **VisioForge no tiene DRM para navegador; use un servicio de DRM para el reproductor web.** El SDK cubre el lado de la aplicación de escritorio y móvil del mismo curso.

## Demos

- **[DynamicTextOverlay](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Blocks%20SDK/Console/DynamicTextOverlay)** — demo de consola de `OverlayManagerBlock` y `OverlayManagerText`, incluido texto por fotograma mediante `TextProvider`.
- **[Stream Player Demo](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Blocks%20SDK/WinForms/CSharp/Stream%20Player%20Demo)** — reproductor WinForms de Media Blocks que alimenta un `Stream` de .NET a través de `StreamSourceBlock` y `DecodeBinBlock` hasta un `VideoView`.
- **[Encrypted Memory Playback Demo](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Player%20SDK/WinForms/CSharp/Encrypted%20Memory%20Playback%20Demo)** — la demo clásica de Media Player SDK que cifra y descifra con `VideoEncryptor` y `VideoDecryptorStream` y reproduce el flujo descifrado desde memoria.
- **[Overlay Manager Demo](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Blocks%20SDK/WPF/CSharp/Overlay%20Manager%20Demo)** — demo WPF del gestor de superposiciones con capas de texto, imagen y animadas.
- **[File Encryptor demo](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Video%20Edit%20SDK/WPF/CSharp/File%20Encryptor)** — demo WPF de la ruta nativa AES-256 de Windows basada en `FastEncrypt_Start`.

## Véase también

- [Video Encryption SDK](../../../directshow/video-encryption-sdk/index.md) — filtros DirectShow AES-256, interfaces y ejemplos C#/C++/Delphi.
- [Overlay Manager Block](../VideoProcessing/OverlayManagerBlock.md) — capas de superposición, posicionamiento, animación y sincronización.
- [Matriz de soporte de plataformas](../../platform-matrix.md) — códecs y aceleración por hardware por plataforma.
