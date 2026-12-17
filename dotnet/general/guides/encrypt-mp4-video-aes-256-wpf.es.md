---
title: "Reproducción de video cifrado en C#: cifrado AES-256"
description: "Cifre archivos MP4 con AES-256 en C# y reproduzca video cifrado al vuelo en su aplicación WPF con Media Blocks SDK .NET; consejos para almacenar la clave."
sidebar_label: Cifrar MP4 con AES-256
tags:
  - Media Blocks SDK
  - Media Player SDK
  - Video Edit SDK
  - .NET
  - C#
  - WPF
  - Encryption
  - AES-256
  - MP4
  - Security
  - Windows
primary_api_classes:
  - MediaBlocksPipeline
  - EncryptorBlock
  - DecryptorBlock
  - DecodeBinBlock
  - EncryptorDecryptorSettings
  - AESCipher
  - VideoEditCore
  - MediaPlayerCore
---

# Cifrar video MP4 con AES-256 en C# y reproducirlo en su aplicación WPF

[Media Blocks SDK .NET](https://www.visioforge.com/media-blocks-sdk){ .md-button .md-button--primary target="_blank" }

VisioForge Media Blocks SDK .NET cifra archivos de video MP4 pregrabados con AES-256 mediante `EncryptorBlock` y los reproduce en su propia aplicación de escritorio WPF descifrándolos al vuelo con `DecryptorBlock`. El SDK es la biblioteca para ambos lados, así que no necesita unir LibVLCSharp con `AesGcm` ni añadir un paquete de criptografía aparte. Un archivo copiado es texto cifrado AES-256-CBC sin estructura MP4 residual, ilegible sin la clave que guarda su aplicación, y la reproducción nunca escribe una copia descifrada en el disco.

El resto de esta guía muestra ambos extremos en C#: un pequeño programa que cifra un MP4 con una clave de 256 bits y una ventana WPF que reproduce el archivo cifrado con la misma clave. Si su proyecto es solo para Windows y ya usa los motores DirectShow, la [sección de los motores clásicos](#cifrar-con-los-motores-clasicos-de-windows) muestra las llamadas equivalentes de `VideoEditCore`, `VideoCaptureCore` y `MediaPlayerCore`.

## Descifrado al vuelo o con una biblioteca: qué ofrece el SDK .NET

| Vía | Cifrado | Dónde se ejecuta | Cuándo usarla |
|---|---|---|---|
| Media Blocks (`EncryptorBlock`, `DecryptorBlock`) | AES-128-CBC de forma predeterminada; establezca `Cipher = AESCipher.AES_256` para AES-256 | Media Blocks SDK .NET, multiplataforma; una aplicación WPF necesita los paquetes de Windows x64 | Aplicaciones WPF nuevas y cualquier cosa que vaya a ejecutarse más adelante en macOS o Linux. No implica ninguna clave de licencia del Video Encryption SDK independiente. |
| Motores clásicos (`VideoEditCore`, `VideoCaptureCore`, `MediaPlayerCore`) | AES-128 (v8) o AES-256 (v9) | Solo Windows x86/x64, DirectShow; los filtros de cifrado y descifrado no tienen compilación ARM64 | Código DirectShow existente, cifrado durante la grabación o la pasada sin pérdida de `FastEncrypt_Start`. |

En el SDK no hay modo AES-GCM. Media Blocks usa AES-CBC con una clave de 256 bits, un vector de inicialización (IV) de 16 bytes y relleno PKCS7 en el bloque final; los filtros clásicos v9 usan también AES-256-CBC.

## Cómo funciona la reproducción de video cifrado

AES trabaja con bytes, no con cajas MP4. Los dos bloques de Media Blocks rodean el flujo de bytes completo del contenedor: el archivo `.enc` cifrado son los bytes MP4 originales pasados por AES-CBC, así que el pipeline que lo reproduce debe descifrar primero y solo después entregar los bytes al demultiplexor y al decodificador.

Al cifrar un archivo:

```mermaid
graph LR;
    src["BasicFileSourceBlock (MP4 sin cifrar)"] --> enc["EncryptorBlock (AES-256-CBC)"] --> sink["FileSinkBlock (.enc)"];
```

Al reproducirlo dentro de su aplicación WPF:

```mermaid
graph LR;
    file["BasicFileSourceBlock (.enc)"] --> dec["DecryptorBlock (AES-256-CBC)"] --> queue["QueueBlock"] --> decode["DecodeBinBlock"];
    decode --> vr["VideoRendererBlock"] --> view["WPF VideoView"];
    decode --> ar["AudioRendererBlock"];
```

Los bytes descifrados solo existen en la memoria del pipeline: `DecryptorBlock` los escribe en `QueueBlock` y `DecodeBinBlock` los analiza y decodifica para `VideoRendererBlock` y `AudioRendererBlock`. Nada en esta cadena escribe un archivo en claro, así que el video se descifra al vuelo.

## Configuración del proyecto

Cree una aplicación WPF con destino `net10.0-windows` y añada los paquetes de Media Blocks. En Windows el motor de GStreamer está en `VisioForge.CrossPlatform.Core.Windows.x64`, que también incluye los decodificadores H.264 integrados y el decodificador AAC de Media Foundation que se usa en la reproducción habitual de MP4; `VisioForge.CrossPlatform.Libav.Windows.x64` añade decodificadores Libav para otros códecs y contenedores. El plugin AES de GStreamer (`gstaes.dll`) está en `VisioForge.CrossPlatform.Core.Windows.Adds.x64`, no en `Core.Windows.x64`, así que el paquete Adds es necesario para el cifrado y el descifrado:

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <OutputType>WinExe</OutputType>
    <TargetFramework>net10.0-windows</TargetFramework>
    <UseWPF>true</UseWPF>
    <PlatformTarget>x64</PlatformTarget>
  </PropertyGroup>
  <ItemGroup>
    <PackageReference Include="VisioForge.DotNet.MediaBlocks" Version="2026.*" />
    <PackageReference Include="VisioForge.CrossPlatform.Core.Windows.x64" Version="2026.*" />
    <PackageReference Include="VisioForge.CrossPlatform.Core.Windows.Adds.x64" Version="2026.*" />
    <PackageReference Include="VisioForge.CrossPlatform.Libav.Windows.x64" Version="2026.*" />
  </ItemGroup>
</Project>
```

Llame a `VisioForgeX.InitSDKAsync()` una vez antes de crear el pipeline, como hace el código de la ventana WPF de abajo, o en `App.OnStartup`. Consulte [Instalación](../../install/index.md) para ver la lista de paquetes y los demás redistribuibles.

## Paso 1: Crear una clave de 256 bits y un IV

`EncryptorDecryptorSettings` recibe la clave y el IV como cadenas hexadecimales. Para AES-256 la clave debe ser de 32 bytes (64 caracteres hexadecimales); el IV siempre tiene 16 bytes (32 caracteres hexadecimales). Use `RandomNumberGenerator` y mantenga el hexadecimal en minúsculas:

<!-- vf-compile -->
```csharp
using System;
using System.Security.Cryptography;

// Clave AES-256: 32 bytes = 64 caracteres hexadecimales.
string keyHex = Convert.ToHexString(RandomNumberGenerator.GetBytes(32)).ToLowerInvariant();

// Vector de inicialización CBC: 16 bytes = 32 caracteres hexadecimales.
string ivHex = Convert.ToHexString(RandomNumberGenerator.GetBytes(16)).ToLowerInvariant();

Console.WriteLine("Key: " + keyHex);
Console.WriteLine("IV:  " + ivHex);
```

El SDK rechaza una clave o un IV que falte, no sea hexadecimal o tenga una longitud incorrecta. `StartAsync` devuelve `false` y el error indica la longitud esperada: 32 caracteres hexadecimales para una clave AES-128, 64 para AES-256 y 32 para el IV. `DecryptorBlock` omite la comprobación del IV cuando `SerializeIV` es `true`, porque lee el IV del archivo.

Genere un IV aleatorio nuevo para cada archivo que cifre y guárdelo junto al archivo (en una fila de base de datos, un archivo auxiliar o su propio encabezado). De forma predeterminada, `EncryptorBlock` no escribe el IV en la salida. Si establece `SerializeIV = true` en `EncryptorDecryptorSettings`, el archivo cifrado empieza con el IV de 16 bytes y es 16 bytes más largo; `DecryptorBlock` con el mismo ajuste lee el IV de ahí e ignora `IV`. `DecryptorPlayerBlock` no tiene ese ajuste y no puede reproducir un archivo cifrado así; sigue necesitando el IV, igual que las versiones del SDK anteriores a este cambio. En esas versiones `SerializeIV = true` no tenía efecto, así que un archivo cifrado con ellas no guarda el IV: descífrelo con `SerializeIV = false` y el IV original, porque con `SerializeIV = true` se toman los primeros 16 bytes del texto cifrado como IV y se corrompe el inicio de la salida (para un MP4, su bloque de encabezado `ftyp`); todos los bloques posteriores se siguen descifrando correctamente. El IV no es secreto y solo necesita ser único por archivo y el mismo en el momento de descifrar. La clave es lo que protege el archivo y no debe viajar con el archivo cifrado.

### Consejos para almacenar la clave

- No escriba la clave directamente en el código fuente ni la incluya en un commit del repositorio, y no la distribuya en la misma carpeta que los archivos `.enc`.
- En Windows, guárdela protegida para el usuario actual con DPAPI (`ProtectedData`, del paquete `System.Security.Cryptography.ProtectedData`) o en el Administrador de credenciales de Windows, y cárguela en tiempo de ejecución.
- Si la clave proviene de la contraseña de un usuario, derive los 32 bytes con PBKDF2 (`Rfc2898DeriveBytes.Pbkdf2` con SHA-256 y una sal aleatoria) y guarde la sal; no use un hash MD5 ni SHA-256 sin sal.
- Si la reproducción debe limitarse a usuarios con sesión iniciada o de pago, emita una clave por usuario (o una clave cifrada con la clave pública de ese usuario) desde su servidor después de comprobar el derecho de acceso, en lugar de incrustar una misma clave en todas las copias de la aplicación. Rote la clave cuando termine el acceso de un usuario.
- Una aplicación de escritorio que puede descifrar sin un servidor debe contener u obtener la clave en la máquina del usuario; un usuario decidido puede extraerla del proceso y descifrar el archivo. El cifrado de archivos no es DRM.

## Paso 2: Cifrar archivos de video MP4 pregrabados con AES-256

Este programa de consola cifra el archivo de entrada en un archivo `.enc`. Establece `Cipher = AESCipher.AES_256` de forma explícita porque el valor predeterminado en `EncryptorDecryptorSettings` es `AESCipher.AES_128`. También comprueba `EncryptorBlock.IsAvailable()`, que devuelve `false` cuando falta el elemento `aesenc` de GStreamer (`gstaes.dll`), y engancha `OnError` para imprimir los errores de GStreamer y detener la ejecución ante errores fatales.

<!-- vf-compile -->
```csharp
using System;
using System.IO;
using System.Security.Cryptography;
using System.Threading.Tasks;
using VisioForge.Core;
using VisioForge.Core.MediaBlocks;
using VisioForge.Core.MediaBlocks.Sinks;
using VisioForge.Core.MediaBlocks.Sources;
using VisioForge.Core.MediaBlocks.Special;
using VisioForge.Core.Types.X.Special;

internal static class Program
{
    public static async Task<int> Main(string[] args)
    {
        if (args.Length < 3)
        {
            Console.WriteLine("Usage: EncryptMp4 <input.mp4> <output.enc> <64-hex-char AES-256 key>");
            return 1;
        }

        var inputFile = args[0];
        var outputFile = args[1];
        var keyHex = args[2];

        if (keyHex.Length != 64 || !IsHex(keyHex))
        {
            Console.WriteLine("The key must be 64 hexadecimal characters for AES-256.");
            return 1;
        }

        if (string.Equals(Path.GetFullPath(inputFile), Path.GetFullPath(outputFile), StringComparison.OrdinalIgnoreCase))
        {
            Console.WriteLine("The input and output files must be different.");
            return 1;
        }

        // El archivo cifrado no lleva el IV: guárdelo junto al archivo.
        var ivHex = Convert.ToHexString(RandomNumberGenerator.GetBytes(16)).ToLowerInvariant();

        await VisioForgeX.InitSDKAsync();

        try
        {
            if (!EncryptorBlock.IsAvailable())
            {
                Console.WriteLine("The GStreamer AES plugin (gstaes) is missing. Add VisioForge.CrossPlatform.Core.Windows.Adds.x64.");
                return 1;
            }

            var settings = new EncryptorDecryptorSettings(keyHex, ivHex)
            {
                Cipher = AESCipher.AES_256
            };

            await using var pipeline = new MediaBlocksPipeline();
            var completed = new TaskCompletionSource<bool>(TaskCreationOptions.RunContinuationsAsynchronously);
            pipeline.OnError += (_, e) =>
            {
                Console.WriteLine("Error: " + e.Message);
                if (e.IsFatal)
                {
                    completed.TrySetResult(false);
                }
            };
            pipeline.OnStop += (_, _) => completed.TrySetResult(true);

            var source = new BasicFileSourceBlock(inputFile);
            var encryptor = new EncryptorBlock(settings);
            var sink = new FileSinkBlock(outputFile, false);

            pipeline.Connect(source.Output, encryptor.Input);
            pipeline.Connect(encryptor.Output, sink.Input);

            if (!await pipeline.StartAsync())
            {
                Console.WriteLine("The encryption pipeline did not start.");
                return 1;
            }

            if (!await completed.Task)
            {
                await pipeline.StopAsync(true);
                return 1;
            }

            await pipeline.StopAsync(true);

            Console.WriteLine("Encrypted: " + outputFile);
            Console.WriteLine("IV (hex): " + ivHex);
            return 0;
        }
        finally
        {
            VisioForgeX.DestroySDK();
        }
    }

    private static bool IsHex(string value)
    {
        foreach (char c in value)
        {
            if (!char.IsAsciiHexDigit(c))
            {
                return false;
            }
        }

        return true;
    }
}
```

Ejecútelo desde la carpeta del proyecto:

```powershell
dotnet run -- "C:\media\lecture.mp4" "C:\media\lecture.enc" "<64-hex-key-from-step-1>"
```

`BasicFileSourceBlock` lee el archivo como bytes sin procesar y `EncryptorBlock` cifra ese flujo de bytes, así que no hay decodificación ni recodificación y la entrada puede ser de cualquier formato. Anote el IV que se imprime al final y guárdelo junto al archivo: la clave descifra el texto cifrado y el IV es necesario para restaurar correctamente los primeros 16 bytes del encabezado MP4. Para proteger una grabación nueva, grábela con normalidad y ejecute esta pasada sobre el archivo terminado, o use el cifrado durante la grabación de los motores clásicos de la sección siguiente.

## Paso 3: Reproducir video cifrado en su aplicación WPF descifrando al vuelo

Coloque un control `VideoView` en la ventana WPF. Vive en el espacio de nombres `VisioForge.Core.UI.WPF`, en el ensamblado `VisioForge.Core`; WPF no necesita ningún paquete de interfaz adicional:

```xml
<Window x:Class="MyEncryptedPlayer.MainWindow"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        xmlns:wpf="clr-namespace:VisioForge.Core.UI.WPF;assembly=VisioForge.Core"
        Title="Encrypted Player" Width="960" Height="540"
        Loaded="Window_Loaded" Closing="Window_Closing">
    <Grid>
        <wpf:VideoView x:Name="VideoView1" />
    </Grid>
</Window>
```

Esta clase auxiliar construye el pipeline de reproducción: archivo de origen, descifrador AES-256 con la misma clave e IV, cola, decodificador y los renderizadores de video y audio. `DecodeBinBlock` es el que analiza los bytes MP4 descifrados y decodifica H.264 y AAC; los decodificadores H.264 y AAC vienen con `Core.Windows.x64` y `Libav.Windows.x64` añade códecs más allá de ellos, mientras que el plugin AES sigue necesitando `Adds.x64`.

<!-- vf-compile -->
```csharp
using System;
using System.Threading.Tasks;
using VisioForge.Core.MediaBlocks;
using VisioForge.Core.MediaBlocks.AudioRendering;
using VisioForge.Core.MediaBlocks.Sources;
using VisioForge.Core.MediaBlocks.Special;
using VisioForge.Core.MediaBlocks.VideoRendering;
using VisioForge.Core.Types;
using VisioForge.Core.Types.X.Special;

public static class EncryptedPlayback
{
    public static bool IsAvailable => DecryptorBlock.IsAvailable() && DecodeBinBlock.IsAvailable();

    public static bool IsValidKeyHex(string value) => IsHex(value, 64);

    public static bool IsValidIvHex(string value) => IsHex(value, 32);

    public static MediaBlocksPipeline Create(IVideoView videoView, string encryptedFile, string keyHex, string ivHex)
    {
        if (!IsValidKeyHex(keyHex))
        {
            throw new ArgumentException("The AES-256 key must be 64 hexadecimal characters.", nameof(keyHex));
        }

        if (!IsValidIvHex(ivHex))
        {
            throw new ArgumentException("The IV must be 32 hexadecimal characters.", nameof(ivHex));
        }

        var pipeline = new MediaBlocksPipeline();
        var settings = new EncryptorDecryptorSettings(keyHex, ivHex)
        {
            Cipher = AESCipher.AES_256
        };

        var source = new BasicFileSourceBlock(encryptedFile);
        var decryptor = new DecryptorBlock(settings);
        var queue = new QueueBlock();
        var decodeBin = new DecodeBinBlock();
        var videoRenderer = new VideoRendererBlock(pipeline, videoView);
        var audioRenderer = new AudioRendererBlock();

        pipeline.Connect(source.Output, decryptor.Input);
        pipeline.Connect(decryptor.Output, queue.Input);
        pipeline.Connect(queue.Output, decodeBin.Input);
        pipeline.Connect(decodeBin.VideoOutput, videoRenderer.Input);
        pipeline.Connect(decodeBin.AudioOutput, audioRenderer.Input);

        return pipeline;
    }

    private static bool IsHex(string value, int length)
    {
        if (value == null || value.Length != length)
        {
            return false;
        }

        foreach (char c in value)
        {
            if (!char.IsAsciiHexDigit(c))
            {
                return false;
            }
        }

        return true;
    }
}
```

`DecryptorPlayerBlock` combina los mismos cuatro bloques (origen de archivo, descifrador, cola y decodificador) en uno solo, pero su constructor crea su `DecryptorBlock` con `new EncryptorDecryptorSettings(key: key, iv: iv)`, cuyo cifrado es el `AESCipher.AES_128` predeterminado. Para un archivo AES-256, deje el bloque compuesto fuera de la cadena y conecte usted mismo `DecryptorBlock` con `Cipher = AESCipher.AES_256` como arriba.

El código de la ventana inicia el pipeline y gestiona los errores. `PlayEncryptedAsync` detiene y libera primero cualquier pipeline anterior; `StopPlaybackAsync` es lo que llama un botón Detener:

```csharp
using System;
using System.Threading.Tasks;
using System.Windows;
using VisioForge.Core;
using VisioForge.Core.MediaBlocks;

namespace MyEncryptedPlayer
{
    public partial class MainWindow : Window
    {
        private MediaBlocksPipeline _pipeline;
        private bool _loading;
        private bool _closeAfterInit;

        private async void Window_Loaded(object sender, RoutedEventArgs e)
        {
            _loading = true;
            try
            {
                await VisioForgeX.InitSDKAsync();
            }
            finally
            {
                _loading = false;
            }

            if (_closeAfterInit)
            {
                Close();
            }
        }

        private async Task PlayEncryptedAsync(string encryptedFile, string keyHex, string ivHex)
        {
            if (!EncryptedPlayback.IsValidKeyHex(keyHex) || !EncryptedPlayback.IsValidIvHex(ivHex))
            {
                MessageBox.Show("The AES-256 key must be 64 hex characters and the IV 32 hex characters.");
                return;
            }

            if (!EncryptedPlayback.IsAvailable)
            {
                MessageBox.Show("The GStreamer AES plugin or decodebin3 is missing. The AES plugin is in VisioForge.CrossPlatform.Core.Windows.Adds.x64; decodebin3 is in VisioForge.CrossPlatform.Core.Windows.x64.");
                return;
            }

            if (_pipeline != null)
            {
                await _pipeline.StopAsync(true);
                await _pipeline.DisposeAsync();
            }

            _pipeline = EncryptedPlayback.Create(VideoView1, encryptedFile, keyHex, ivHex);
            _pipeline.OnError += (_, e) =>
            {
                if (e.IsFatal)
                {
                    Dispatcher.BeginInvoke(new Action(() => MessageBox.Show(e.Message)));
                }
            };

            if (!await _pipeline.StartAsync())
            {
                MessageBox.Show("Playback could not start. Check that the key and IV match the file.");
            }
        }

        private async Task StopPlaybackAsync()
        {
            if (_pipeline != null)
            {
                await _pipeline.StopAsync(true);
                await _pipeline.DisposeAsync();
                _pipeline = null;
            }
        }

        private void Window_Closing(object sender, System.ComponentModel.CancelEventArgs e)
        {
            if (_loading)
            {
                e.Cancel = true;
                _closeAfterInit = true;
                return;
            }

            if (_pipeline != null)
            {
                _pipeline.Stop(true);
                _pipeline.Dispose();
                _pipeline = null;
            }

            VisioForgeX.DestroySDK();
        }
    }
}
```

Llame a `PlayEncryptedAsync(fileName, keyHex, ivHex)` con la clave que haya cargado su aplicación; por ejemplo, desde un botón que lea la ruta del archivo cifrado y el IV guardado junto a él. `EncryptedPlayback.Create` comprueba que la clave tiene 64 caracteres hexadecimales y el IV 32 antes de crear cualquier bloque, así que un valor incorrecto lanza una `ArgumentException` antes de construir la pipeline. El descifrador debe tener el mismo cifrado, clave e IV que el cifrador. Una clave incorrecta produce datos basura que `DecodeBinBlock` rechaza, mientras que un IV incorrecto corrompe el primer bloque de 16 bytes (el encabezado MP4), así que `StartAsync` falla o la reproducción se detiene con un error.

Reproduzca los archivos cifrados desde el principio y no muestre una barra de posición en este pipeline. En una prueba con un MP4 H.264/AAC de 10 segundos cifrado por `EncryptorBlock`, tanto un `.enc` con faststart como uno con el moov al final se reprodujeron desde el principio, pero llamar a `Position_SetAsync(TimeSpan.FromSeconds(6))` durante la reproducción no entregó fotogramas después de la búsqueda, dejó la posición informada en 0 y provocó `Cipher finalization failed` desde `aesdec`.

## Qué aspecto tiene un archivo `.enc` copiado o robado

El archivo cifrado es todo el flujo de bytes MP4 cifrado con AES-256-CBC, sin nada más delante. Sus primeros bytes son texto cifrado, no la caja `ftyp` que espera un reproductor, así que Windows Media Player, VLC, los navegadores y los editores de video lo rechazan como un archivo desconocido; al abrirlo en un editor hexadecimal se ven bytes que parecen aleatorios, no `ftyp` ni `moov`. Su tamaño es parecido al del MP4 original, y el archivo por sí solo no lleva ni la clave ni el IV.

| Qué ocurre | Resultado |
|---|---|
| Alguien copia `lecture.enc` a otro PC y lo abre en VLC, Media Player o un navegador | Falla: el archivo no tiene encabezado MP4, solo texto cifrado |
| Alguien obtiene el `.enc` y prueba con otra clave | Salida basura; el descifrado y la decodificación fallan |
| Alguien obtiene el `.enc` y prueba con otro IV | Solo los primeros 16 bytes (el bloque de encabezado MP4) son incorrectos, así que el archivo no se abre; el resto se sigue descifrando con la clave correcta |
| Alguien abre su aplicación WPF y reproduce el archivo | Funciona, porque su aplicación tiene la clave y el IV guardado junto al archivo |
| Alguien graba la pantalla mientras su aplicación reproduce | No se impide; el video es visible en pantalla y en memoria en ese momento |
| Alguien aplica ingeniería inversa a su aplicación | Puede recuperar una clave almacenada en el binario o enviada a él; use claves por usuario desde su servidor si esto importa |

## Cifrar con los motores clásicos de Windows

Si su aplicación ya usa los motores clásicos DirectShow (`VideoEditCore`, `VideoCaptureCore`, `MediaPlayerCore`), también puede cifrar con AES-256 en ellos. Esta vía solo funciona en Windows x86/x64 (los filtros de cifrado y descifrado no tienen compilación ARM64), y los filtros v9 son componentes con licencia del Video Encryption SDK: pase la clave de licencia del Video Encryption SDK en `Encryption_LicenseKey` (o en el argumento `licenseKey` de `FastEncrypt_Start`); sin ella los filtros funcionan en modo de prueba. En Windows, los filtros se incluyen en `VisioForge.DotNet.Core.Redist.Base.x64` para aplicaciones x64 (`VisioForge.DotNet.Core.Redist.Base.x86` para x86); `MP4Output` y la salida MP4 de `VideoCaptureCore` también necesitan los codificadores H.264/AAC y el multiplexor MP4 de `VisioForge.DotNet.Core.Redist.MP4.x64` (`.x86` para aplicaciones de 32 bits); `FastEncrypt_Start` lee la entrada MP4 a través de FFMPEG Source de `VisioForge.DotNet.Core.Redist.FFMPEG.x64` (`.x86` para aplicaciones de 32 bits), y la entrada debe contener video H.264 y/o audio AAC o PCM. `ErrorsEventArgs.IsFatal` solo se establece para errores del pipeline de Media Blocks; los errores de los motores clásicos informan `false`, así que los ejemplos de abajo se detienen ante cualquier `OnError` de nivel Error.

### Cifrar un archivo sin volver a codificar

`FastEncrypt_Start` cifra un archivo H.264/AAC existente mediante copia de flujo. Establezca `v9: true` para AES-256 (`false` selecciona los filtros v8 de AES-128); la finalización llega a través de `OnStop` (el evento `OnProgress` no se genera en esta vía, así que consulte `FastEncrypt_GetProgress()` para una barra de progreso), y `FastEncrypt_Stop` detiene el trabajo. Mantenga vivo el editor hasta que se dispare `OnStop`:

<!-- vf-compile -->
```csharp
using System;
using System.Threading.Tasks;
using VisioForge.Core.Types;
using VisioForge.Core.Types.Output;
using VisioForge.Core.VideoEdit;

string licenseKey = Environment.GetEnvironmentVariable("VF_ENCRYPTION_LICENSE") ?? string.Empty;
string inputFile = @"C:\media\lecture.mp4";
string outputFile = @"C:\media\lecture.enc";
string key = "your-password-or-key-file";

using var editor = new VideoEditCore();
var completed = new TaskCompletionSource<bool>();
editor.OnStop += (_, _) => completed.TrySetResult(true);
editor.OnError += (_, e) =>
{
    Console.WriteLine("Error: " + e.Message);
    if (e.Level == DebugLevel.Error)
    {
        completed.TrySetResult(false);
    }
};

if (editor.FastEncrypt_Start(inputFile, outputFile, EncryptionKeyType.String, key, v9: true, licenseKey: licenseKey))
{
    await completed.Task;
}
```

`EncryptionKeyType.String` pasa una cadena de contraseña directamente; `EncryptionKeyType.File` lee un archivo y calcula el hash SHA-256 de sus bytes, y `EncryptionKeyType.Binary` calcula el hash SHA-256 de un `byte[]`. Use el mismo tipo y valor al reproducir el archivo.

### Cifrar al convertir o grabar

Para la vía de recodificación, establezca las propiedades en `MP4Output` y elija `EncryptionMode.V9_AES256`. `VideoEditCore` convierte a él; el ejemplo añade el flujo de audio solo cuando la entrada tiene uno (como hace la demo File Encryptor), y `StartAsync` vuelve cuando el grafo ha arrancado, así que espere a `OnStop` antes de liberar el editor:

<!-- vf-compile -->
```csharp
using System;
using System.Threading.Tasks;
using VisioForge.Core.MediaInfo;
using VisioForge.Core.Types;
using VisioForge.Core.Types.Output;
using VisioForge.Core.Types.VideoEdit;
using VisioForge.Core.VideoEdit;

string licenseKey = Environment.GetEnvironmentVariable("VF_ENCRYPTION_LICENSE") ?? string.Empty;
string inputFile = @"C:\media\lecture.mp4";
string outputFile = @"C:\media\lecture.enc";
string key = "your-password-or-key-file";

var mediaInfo = new MediaInfoReader();
mediaInfo.Filename = inputFile;
mediaInfo.ReadFileInfo(true);

var mp4 = new MP4Output
{
    Encryption = true,
    Encryption_Mode = EncryptionMode.V9_AES256,
    Encryption_Format = EncryptionFormat.MP4_H264_SW_AAC,
    Encryption_KeyType = EncryptionKeyType.String,
    Encryption_Key = key,
    Encryption_LicenseKey = licenseKey
};

using var editor = new VideoEditCore();
var completed = new TaskCompletionSource<bool>();
bool started = false;
editor.OnStop += (_, _) => completed.TrySetResult(true);
editor.OnError += (_, e) =>
{
    Console.WriteLine("Error: " + e.Message);
    if (started && e.Level == DebugLevel.Error)
    {
        completed.TrySetResult(false);
    }
};

editor.Input_Clear_List();
editor.Input_AddVideoFile(inputFile);
if (mediaInfo.AudioStreams.Count > 0)
{
    editor.Input_AddAudioFile(inputFile, inputFile);
}
editor.Output_Filename = outputFile;
editor.Output_Format = mp4;
editor.Mode = VideoEditMode.Convert;
if (await editor.StartAsync())
{
    started = true;
    await completed.Task;
}
```

`VideoEditCore` con `MP4Output` cifra a través de los codificadores H.264 y AAC, así que la salida es un flujo MP4 cifrado nuevo e independiente de los códecs de entrada. En `VideoCaptureCore`, asigne el mismo `MP4Output` a `Output_Format` y establezca `Output_Filename` para cifrar durante la grabación. Este cifrado no está disponible con las salidas de Media Foundation; use la vía `MP4Output` que se muestra aquí.

### Reproducir un archivo cifrado en el reproductor clásico

`MediaPlayerCore` reproduce archivos `.enc` con `MediaPlayerSourceMode.Encrypted_File_DS`. Establezca la clave en el reproductor antes de añadir el archivo; el reproductor elige por sí mismo el descifrador correspondiente v8 (AES-128) o v9 (AES-256), y la reproducción falla cuando la clave es incorrecta:

<!-- vf-compile -->
```csharp
using System.Threading.Tasks;
using VisioForge.Core.MediaPlayer;
using VisioForge.Core.Types;
using VisioForge.Core.Types.MediaPlayer;
using VisioForge.Core.Types.Output;

public static class ClassicEncryptedPlayback
{
    public static MediaPlayerCore Create(IVideoView videoView, string key)
    {
        var player = new MediaPlayerCore(videoView);
        player.Source_Mode = MediaPlayerSourceMode.Encrypted_File_DS;
        player.Encryption_KeyType = EncryptionKeyType.String;
        player.Encryption_Key = key;
        return player;
    }

    public static async Task PlayAsync(MediaPlayerCore player, string encryptedFile)
    {
        player.Playlist_Add(encryptedFile);
        await player.PlayAsync();
    }
}
```

Mantenga viva la instancia de `MediaPlayerCore` durante toda la reproducción y libérela al cerrar la ventana; `PlayAsync` vuelve cuando el archivo se ha abierto y la reproducción ha comenzado. Para usar un `byte[]` o un archivo de clave en lugar de una cadena, establezca `Encryption_KeyType` en `Binary` o `File` y asigne el valor correspondiente a `Encryption_Key`.

## Demos

- **[File Encryptor](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Video%20Edit%20SDK/WPF/CSharp/File%20Encryptor)** — aplicación WPF que cifra un archivo con `VideoEditCore.FastEncrypt_Start` (`v9: true`, AES-256) o recodifica en `MP4Output` con `VideoEditCore`.
- **[Media Player SDK .NET Main Demo](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Player%20SDK/WPF/CSharp/Main%20Demo)** — reproductor WPF con el modo de origen `Encrypted_File_DS`, los tipos de clave y la reproducción cifrada.
- **[Simple Player Demo WPF](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Media%20Blocks%20SDK/WPF/CSharp/Simple%20Player%20Demo%20WPF)** — reproductor WPF sencillo de Media Blocks que muestra el mismo cableado de `VideoRendererBlock` y `VideoView`; añada `DecryptorBlock` del paso 3 para reproducir archivos cifrados con Media Blocks.

## Véase también

- [Bloques especiales de Media Blocks](../../mediablocks/Special/index.md) — referencia de `EncryptorBlock`, `DecryptorBlock` y `DecryptorPlayerBlock`.
- [Video Encryption SDK (DirectShow)](../../../directshow/video-encryption-sdk/index.md) — los filtros nativos de cifrado y descifrado y ejemplos; [referencia de interfaces](../../../directshow/video-encryption-sdk/interface-reference.md) para `IVFCryptoConfig`.
- [Instalación](../../install/index.md) — paquetes NuGet y redistribuibles nativos.
- [Windows en ARM64](windows-arm64.md) — qué filtros clásicos no tienen compilación ARM64.
