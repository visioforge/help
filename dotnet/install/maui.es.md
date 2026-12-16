---
title: Video Capture SDK .NET para MAUI - Guía de Instalación
description: Implemente capacidades de video y medios en aplicaciones multiplataforma .NET MAUI para Windows, Android, iOS y macOS con SDKs de VisioForge.
tags:
  - Video Capture SDK
  - Media Player SDK
  - Media Blocks SDK
  - Video Edit SDK
  - .NET
  - C++
  - MediaPlayerCoreX
  - Windows
  - macOS
  - Android
  - iOS
  - MAUI
  - Playback
  - C#
  - NuGet
primary_api_classes:
  - VideoView
  - MediaPlayerCoreX

---

# Integrar SDKs de VisioForge con aplicaciones .NET MAUI

## Descripción general

.NET Multi-platform App UI (MAUI) permite a los desarrolladores construir aplicaciones multiplataforma para móviles y escritorio desde una única base de código. VisioForge proporciona soporte completo para aplicaciones MAUI a través del paquete NuGet `VisioForge.DotNet.Core.UI.MAUI` (espacio de nombres: `VisioForge.Core.UI.MAUI`), que contiene controles de UI especializados diseñados específicamente para la plataforma .NET MAUI.

Nuestros SDKs habilitan potentes capacidades multimedia en todas las plataformas soportadas por MAUI:

[Video Capture SDK .NET](https://www.visioforge.com/video-capture-sdk-net){ .md-button .md-button--primary target="_blank" } [Video Edit SDK .NET](https://www.visioforge.com/video-edit-sdk-net){ .md-button .md-button--primary target="_blank" } [Media Blocks SDK .NET](https://www.visioforge.com/media-blocks-sdk-net){ .md-button .md-button--primary target="_blank" } [Media Player SDK .NET](https://www.visioforge.com/media-player-sdk-net){ .md-button .md-button--primary target="_blank" }

!!! tip "¿Busca un tutorial funcional?"
    Una vez instalados los paquetes, siga la [Guía del Reproductor de Video .NET MAUI](../mediaplayer/guides/maui-player.md) — una implementación completa de `VideoView` + `MediaPlayerCoreX` con selector de archivos, búsqueda y volumen que funciona en iOS, Android, macOS y Windows desde una sola base de código.

## Comenzar

### Instalación

Para comenzar a usar VisioForge con su proyecto MAUI, instale los paquetes NuGet requeridos:

1. El paquete SDK para el producto que esté usando - uno de:
   - `VisioForge.DotNet.VideoCapture` - captura de cámara, pantalla y cámara IP (`VideoCaptureCoreX`)
   - `VisioForge.DotNet.MediaPlayer` - reproducción de archivos y de red (`MediaPlayerCoreX`)
   - `VisioForge.DotNet.VideoEdit` - edición de línea de tiempo y renderizado (`VideoEditCoreX`)
   - `VisioForge.DotNet.MediaBlocks` - pipelines personalizados (`MediaBlocksPipeline`)
2. El paquete de UI principal: `VisioForge.DotNet.Core.UI.MAUI` - el control `VideoView`
3. Redistributable específico de plataforma (detallado en las secciones de plataforma a continuación)

```xml
<ItemGroup>
  <!-- Sustituir por el paquete SDK que use su aplicación. -->
  <PackageReference Include="VisioForge.DotNet.MediaPlayer" Version="2026.*" />
  <PackageReference Include="VisioForge.DotNet.Core.UI.MAUI" Version="2026.*" />
</ItemGroup>
```

`VisioForge.DotNet.Core.UI.MAUI` solo proporciona el control `VideoView`. Por sí solo no puede
compilar `VideoCaptureCoreX`, `MediaPlayerCoreX` ni `VideoEditCoreX` - el paquete SDK anterior es
lo que los incorpora.

### Inicialización del SDK

La inicialización adecuada es esencial para que los SDKs de VisioForge funcionen correctamente dentro de su aplicación MAUI. Este proceso debe completarse en su archivo `MauiProgram.cs`.

```csharp
using SkiaSharp.Views.Maui.Controls.Hosting;
using VisioForge.Core.UI.MAUI;

public static class MauiProgram
{
    public static MauiApp CreateMauiApp()
    {
        var builder = MauiApp.CreateBuilder();
        builder
          .UseMauiApp<App>()
          // Inicializa el paquete SkiaSharp agregando la línea de código a continuación
          .UseSkiaSharp()
          // Inicializa el paquete MAUI de VisioForge agregando la línea de código a continuación
          .ConfigureMauiHandlers(handlers => handlers.AddVisioForgeHandlers())
          // Después de inicializar el paquete MAUI de VisioForge, opcionalmente agregar fuentes adicionales
          .ConfigureFonts(fonts =>
          {
              fonts.AddFont("OpenSans-Regular.ttf", "OpenSansRegular");
              fonts.AddFont("OpenSans-Semibold.ttf", "OpenSansSemibold");
          });

        // Continuar inicializando su App .NET MAUI aquí
        return builder.Build();
    }
}
```

`AddVisioForgeHandlers` registra el handler de `VideoView`. No carga el stack nativo - eso es una
llamada aparte, y debe ejecutarse antes de construir el primer `VideoCaptureCoreX`,
`MediaPlayerCoreX`, `VideoEditCoreX` o `MediaBlocksPipeline`. Sin ella, el constructor lanza
`DllNotFoundException` en una máquina limpia:

```csharp
using VisioForge.Core;

// Inicialización asíncrona (recomendada - la primera llamada construye el registro de
// GStreamer y puede tardar cientos de milisegundos, lo que bloquearía el hilo de la UI).
await VisioForgeX.InitSDKAsync();

// O inicialización síncrona.
VisioForgeX.InitSDK();
```

Libera el SDK cuando la página o la aplicación se cierren:

```csharp
VisioForgeX.DestroySDK();
```

## Usar controles de VisioForge en XAML

El control `VideoView` es la interfaz principal para mostrar contenido de video en su aplicación MAUI. Para usar controles de VisioForge en sus archivos XAML:

1. Agregue el espacio de nombres de VisioForge a su archivo XAML:

```xaml
xmlns:vf="clr-namespace:VisioForge.Core.UI.MAUI;assembly=VisioForge.Core.UI.MAUI"
```

2. Agregue el control VideoView a su diseño:

```xaml
<vf:VideoView Grid.Row="0"               
                HorizontalOptions="FillAndExpand"
                VerticalOptions="FillAndExpand"
                x:Name="videoView"
                Background="Black"/>
```

El control VideoView se adapta a las capacidades de renderizado nativas de cada plataforma mientras proporciona una API consistente para el código de su aplicación.

### Espere al VideoView antes de iniciar

`videoView.GetVideoView()` devuelve `null` hasta que MAUI ha creado el handler de la vista, y en Android e iOS eso puede ocurrir todavía en el evento `Appearing` de la página. Un pipeline creado con ese `null` no muestra video: registra una advertencia de que el renderizador no tiene vista de video o, si el GStreamer de la aplicación no incluye `glimagesink`, no se inicia y muestra un error que lo indica. Use `await GetVideoViewAsync()` en su lugar: devuelve la vista de inmediato si ya está lista y, si no, en cuanto lo esté.

```csharp
protected override async void OnAppearing()
{
    base.OnAppearing();

    var vv = await videoView.GetVideoViewAsync();
    _pipeline = new MediaBlocksPipeline();
    var renderer = new VideoRendererBlock(_pipeline, vv);
    // ...connect a source to renderer.Input, then await _pipeline.StartAsync()
}
```

## Configuración específica de plataforma

En iOS y Mac Catalyst, no establezca `PublishTrimmed`: el SDK de .NET decide cuándo se recortan esos destinos, y un proyecto que tiene como destino `net11.0-ios` o `net11.0-maccatalyst` no compila si la propiedad está establecida (salvo con `PublishAot` habilitado); controle el recorte con `MtouchLink` en su lugar. Si la añadió siguiendo una versión anterior de esta página, elimínela.

### Implementación en Android

Android requiere pasos de configuración adicionales para asegurar el funcionamiento adecuado:

#### 1. Agregar biblioteca de bindings Java

El SDK de VisioForge depende de funcionalidad nativa de Android que requiere una biblioteca de bindings Java personalizada:

1. Clone la biblioteca de binding de nuestro [repositorio de GitHub](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/AndroidDependency)
2. Use `VisioForge.Core.Android.X10.csproj` de esa carpeta. Su destino es `net10.0-android`, y una aplicación `net11.0-android` también puede referenciarlo.
3. Agregue la referencia a su archivo de proyecto:

```xml
<ItemGroup Condition="$(TargetFramework.Contains('-android'))">
  <ProjectReference Include="..\..\..\AndroidDependency\VisioForge.Core.Android.X10.csproj" />
</ItemGroup>
```

#### 2. Agregar paquete redistributable de Android

Incluye el paquete redistributable específico de Android:

```xml
<ItemGroup Condition="$(TargetFramework.Contains('-android'))">
  <PackageReference Include="VisioForge.CrossPlatform.Core.Android" Version="2026.*" />
</ItemGroup>
```

#### 3. Permisos de Android

Asegúrese de que su AndroidManifest.xml incluya los permisos necesarios para acceso a cámara, micrófono y almacenamiento dependiendo de la funcionalidad de su aplicación. Los permisos comúnmente requeridos incluyen:

- `android.permission.CAMERA`
- `android.permission.RECORD_AUDIO`
- `android.permission.READ_EXTERNAL_STORAGE`
- `android.permission.WRITE_EXTERNAL_STORAGE`

### Configuración de iOS

La integración con iOS requiere menos pasos pero tiene algunas consideraciones importantes:

#### 1. Agregar redistributable de iOS

Agregue el paquete específico de iOS a su proyecto:

```xml
<ItemGroup Condition="$(TargetFramework.Contains('-ios'))">
  <!-- La versión del redistribuable de iOS va por detrás de la versión del SDK a propósito - sigue
       el ciclo de reconstrucción de GStreamer-iOS, no el lanzamiento del wrapper. No subirla para
       igualar VisioForge.DotNet.*; no existe una versión 2026.x en nuget.org. -->
  <PackageReference Include="VisioForge.CrossPlatform.Core.iOS" Version="[2026.12.14]"/>
</ItemGroup>
```

#### 2. Notas importantes para desarrollo iOS

- **Versión mínima de iOS**: establezca `<SupportedOSPlatformVersion Condition="$([MSBuild]::GetTargetPlatformIdentifier('$(TargetFramework)')) == 'ios'">18.0</SupportedOSPlatformVersion>` en el proyecto. Las bibliotecas nativas de iOS están compiladas para iOS 18.0, y la plantilla de MAUI usa 15.0 por defecto.
- **Intérprete para XAML (`net10.0-ios` y marcos de destino anteriores)**: establezca `<UseInterpreter Condition="$([MSBuild]::GetTargetPlatformIdentifier('$(TargetFramework)')) == 'ios'">true</UseInterpreter>` en el proyecto. Sin ella, la aplicación puede detenerse al iniciar con un error de JIT `aot-only mode` dentro del código XAML. Depende del marco de destino, no del SDK instalado: una aplicación `net11.0-ios` se ejecuta sobre CoreCLR, donde el SDK advierte que la propiedad no tiene efecto, así que elimínela allí.
- **Use dispositivos físicos**: El SDK requiere pruebas en dispositivos iOS físicos en lugar de simuladores para funcionalidad completa.
- **Descripciones de privacidad**: Agregue las cadenas de descripción de uso necesarias en su archivo Info.plist para acceso a cámara y micrófono:
  - `NSCameraUsageDescription`
  - `NSMicrophoneUsageDescription`
  - `NSLocalNetworkUsageDescription` — necesario para alcanzar un servidor o dispositivo en la red local. Sin esta clave, iOS 14+ descarta el tráfico LAN en silencio (sin diálogo ni error).

### Configuración de macOS

Para aplicaciones macOS Catalyst:

#### 1. Acceso a la red local

Si su aplicación se conecta a un servidor o dispositivo de la red local, agregue
`NSLocalNetworkUsageDescription` al `Info.plist` de Mac Catalyst. Sin esta clave, iOS y
Mac Catalyst pueden bloquear silenciosamente el tráfico de la red local sin mostrar un aviso de permiso.

#### 2. Configurar identificadores de runtime

Las aplicaciones Mac Catalyst se ejecutan solo en Mac con Apple Silicon (2026.12.3 es la última versión para Mac Intel), así que compile para `maccatalyst-arm64`:

```xml
<PropertyGroup Condition="$([MSBuild]::IsOSPlatform('osx')) AND '$([System.Runtime.InteropServices.RuntimeInformation]::OSArchitecture)' == 'Arm64' AND $(TargetFramework.Contains('-maccatalyst'))">
  <RuntimeIdentifier>maccatalyst-arm64</RuntimeIdentifier>
</PropertyGroup>
```

#### 3. Intérprete para XAML

Para `net10.0-maccatalyst` y marcos de destino anteriores, habilite el intérprete por el mismo motivo que en iOS (consulte las notas de iOS anteriores). Omítalo para `net11.0-maccatalyst`:

```xml
<PropertyGroup>
  <UseInterpreter Condition="$([MSBuild]::GetTargetPlatformIdentifier('$(TargetFramework)')) == 'maccatalyst'">true</UseInterpreter>
</PropertyGroup>
```

#### 4. Agregar el redistribuible de macOS

Agregue el paquete redistribuible de macOS - el mismo que usan las aplicaciones macOS. Contiene las bibliotecas nativas que Mac Catalyst necesita:

```xml
<!-- Custom NuGet package and target code for maccatalyst to copy NuGet redist files to app file -->
<ItemGroup Condition="$(TargetFramework.Contains('-maccatalyst'))">
  <PackageReference Include="VisioForge.CrossPlatform.Core.macOS" Version="[2026.12.14]" />
</ItemGroup>
```

#### 5. Copiar las bibliotecas nativas al bundle de la aplicación

Mac Catalyst no copia estas bibliotecas nativas al bundle `.app` por sí solo. Agregue este objetivo: se ejecuta después de crear el bundle y antes de la firma del código, y copia cada `.dylib` y `.so` a `Contents/MonoBundle`, donde el SDK las busca. Sin él, la aplicación se compila y se inicia, pero la primera llamada al SDK lanza `DllNotFoundException`:

```xml
<Target Name="CopyNativeLibrariesToMonoBundle" AfterTargets="BeforeCodeSign" Condition="$(TargetFramework.Contains('-maccatalyst'))">
  <Message Text="Starting CopyNativeLibrariesToMonoBundle target..." Importance="High" />
  <Error Condition="'$(AppBundleDir)' == ''" Text="AppBundleDir is empty: the Mac Catalyst app bundle was not created; not copying the native libraries." />
  <PropertyGroup>
    <MonoBundleDir>$(AppBundleDir)/Contents/MonoBundle</MonoBundleDir>
  </PropertyGroup>
  <Message Text="AppBundleDir: $(AppBundleDir)" Importance="High" />
  <Message Text="MonoBundleDir: $(MonoBundleDir)" Importance="High" />
  <MakeDir Directories="$(MonoBundleDir)" Condition="!Exists('$(MonoBundleDir)')" />
  <Copy SourceFiles="@(None-&gt;'%(FullPath)')" DestinationFolder="$(MonoBundleDir)" Condition="'%(Extension)' == '.dylib' Or '%(Extension)' == '.so'">
    <Output TaskParameter="CopiedFiles" ItemName="CopiedNativeFiles" />
  </Copy>
  <Message Text="Copied native files:" Importance="High" Condition="@(CopiedNativeFiles) != ''" />
  <Message Text=" - %(CopiedNativeFiles.Identity)" Importance="High" Condition="@(CopiedNativeFiles) != ''" />
  <Message Text="Finished CopyNativeLibrariesToMonoBundle target." Importance="High" />
</Target>
```

Después de una compilación, compruebe la carpeta `Contents/MonoBundle` dentro del `.app`: debe contener los archivos `.dylib`. La compilación predeterminada oculta los mensajes del objetivo - el registrador de terminal de .NET 9 y posteriores no los imprime -, así que para ver la lista de copias compile con `dotnet build -v:d -tl:off` o pase `-bl` y abra el `.binlog` en MSBuild Structured Log Viewer; el objetivo imprime entonces `AppBundleDir:` y cada archivo copiado bajo `Copied native files:`. Si la carpeta no contiene bibliotecas nativas, estas no llegaron al bundle.

Para información más detallada sobre el despliegue en macOS, consulte nuestra página de documentación de [macOS](../deployment-x/macOS.md).

### Configuración de Windows

Para aplicaciones Windows, necesita incluir varios paquetes redistributables:

#### 1. Agregar redistributables base de Windows

Incluye los paquetes principales de Windows:

```xml
<ItemGroup Condition="$(TargetFramework.Contains('-windows'))">
  <PackageReference Include="VisioForge.CrossPlatform.Core.Windows.x64" Version="2026.*" />
</ItemGroup>
```

#### 2. Agregar soporte extendido de codecs (opcional pero recomendado)

Para soporte mejorado de formatos de medios, incluye el paquete libAV (FFMPEG):

```xml
<ItemGroup Condition="$(TargetFramework.Contains('-windows'))">
  <PackageReference Include="VisioForge.CrossPlatform.Libav.Windows.x64" Version="2026.*" />
</ItemGroup>
```

### Optimización de rendimiento

Para rendimiento óptimo en todas las plataformas:

1. Use aceleración de hardware cuando esté disponible
2. Ajuste la resolución de video basándose en las capacidades del dispositivo objetivo
3. Considere las restricciones de memoria en dispositivos móviles al procesar archivos de medios grandes

## Solución de problemas comunes

- **Pantalla de video en blanco**: Asegúrese de que los permisos adecuados estén otorgados en plataformas móviles
- **Codecs faltantes**: Verifique que todos los paquetes redistributables específicos de plataforma estén correctamente instalados
- **Problemas de rendimiento**: Verifique que la aceleración de hardware esté habilitada cuando esté disponible
- **Errores de despliegue**: Confirme que los identificadores de runtime estén correctamente especificados para la plataforma objetivo

## Conclusión

El SDK de VisioForge proporciona una solución completa para agregar potentes capacidades multimedia a sus aplicaciones .NET MAUI. Siguiendo las instrucciones de configuración específicas de plataforma y las mejores prácticas descritas en esta guía, puede crear aplicaciones multiplataforma ricas con características avanzadas de video y audio.

Para ejemplos adicionales y código de muestra, visite nuestro [repositorio de GitHub](https://github.com/visioforge/.Net-SDK-s-samples).

## Siguientes pasos

- [Guía del Reproductor de Video .NET MAUI](../mediaplayer/guides/maui-player.md) — tutorial completo de `VideoView` con búsqueda, volumen y selector de archivos
- [Guía del Reproductor Avalonia](../mediaplayer/guides/avalonia-player.md) — alternativa multiplataforma orientada al escritorio (incluye Linux)
- [Guía del Reproductor Android](../mediaplayer/guides/android-player.md) — detalles de despliegue solo para Android
