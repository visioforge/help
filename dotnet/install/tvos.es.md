---
title: "Apple TV (tvOS): configuración de los SDK .NET VisioForge"
description: "Reproduzca vídeo en Apple TV con Media Player SDK .NET y Media Blocks SDK .NET: tvOS 17+, paquetes NuGet, proyecto, VideoView y Siri Remote."
tags:
  - Media Player SDK
  - Media Blocks SDK
  - .NET
  - MediaPlayerCoreX
  - tvOS
  - Apple TV
  - GStreamer
  - C#
  - NuGet
primary_api_classes:
  - VideoView
  - MediaPlayerCoreX
  - VisioForgeX
  - UniversalSourceSettings

---

# Configuración de Apple TV (tvOS)

[Media Player SDK .NET](https://www.visioforge.com/media-player-sdk-net){ .md-button .md-button--primary target="_blank" } [Media Blocks SDK .NET](https://www.visioforge.com/media-blocks-sdk-net){ .md-button .md-button--primary target="_blank" }

Esta guía configura una aplicación .NET para tvOS que reproduce vídeo en Apple TV con el motor multiplataforma `MediaPlayerCoreX` de Media Player SDK .NET. Los bloques de reproducción de Media Blocks SDK .NET funcionan en tvOS de la misma manera.

## Qué funciona en tvOS

- Reproducción de archivos locales, flujos HTTP y HTTPS, HLS y RTSP, con vídeo H.264, HEVC, VP9 y AV1. AV1 se decodifica por software: un flujo 2160p60 de 8 bits a 15 Mbit/s se reproduce en tiempo real en Apple TV 4K (3.ª generación); pruebe las resoluciones altas en modelos anteriores
- Vídeo HDR10 y HLG (HEVC Main 10, VP9 perfil 2), decodificado en 10 bits y mostrado en HDR. Cuando el flujo indica su frecuencia de imagen, el `VideoView` pide al Apple TV su rango dinámico y su frecuencia de imagen: el televisor cambia a ellos cuando la opción de ajustar el contenido (*Match Content*) está activada en los ajustes de vídeo y audio del Apple TV y el televisor admite HDR, y el modo vuelve al detener la reproducción
- El vídeo HDR10 y HLG en un televisor que no puede mostrar HDR se convierte a SDR (BT.709) con mapeo de tonos en la GPU, de modo que conserva su contraste y sus colores en lugar de verse desvaído. Establezca `VideoRendererSettingsX.HDRMode` en `VideoHDRMode.SDR` en el `RendererSettings` del `VideoView` para aplicar el mapeo de tonos también en un televisor HDR. El mapeo de tonos sigue los metadatos de la pantalla de masterización o del nivel de luz del contenido del flujo y, sin ellos, supone un pico de 1000 cd/m²
- Dolby Vision perfil 8.1 se reproduce como su capa base HDR10 y el perfil 8.4 como su capa base HLG; no se usa el modo Dolby Vision en sí. El perfil 5, que no tiene capa base HDR10 ni HLG, se rechaza con un error que lo nombra
- Pausa, reanudación, búsqueda y detención
- Subtítulos: las pistas SSA/ASS, incrustadas o de un archivo externo (`Subtitles_ExternalFile`), conservan sus fuentes, colores y posiciones; SRT, WebVTT y los demás formatos de texto se dibujan como texto. El `VideoView` dibuja los subtítulos como una capa sobre el vídeo en lugar de en cada fotograma, de modo que el vídeo 4K a 60 fps se reproduce a velocidad completa con subtítulos y el vídeo HDR conserva sus 10 bits
- El `VideoView` Metal del espacio de nombres `VisioForge.Core.UI.Apple`, incluido en [VisioForge.DotNet.Core](https://www.nuget.org/packages/VisioForge.DotNet.Core)

No disponible en tvOS: la captura de cámara, pantalla y micrófono (Video Capture SDK .NET), la grabación y la codificación, y Video Edit SDK .NET.

## Requisitos

- Un Apple TV con tvOS 17 o posterior (probado en Apple TV 4K, 3.ª generación)
- Un Mac con la versión de Xcode que requiere su workload de tvOS
- El SDK de .NET 10 con el workload de tvOS: `dotnet workload install tvos`
- Una cuenta de Apple Developer para firmar la aplicación para el dispositivo

## Paquetes NuGet

Añada al proyecto el paquete del SDK y el redist de tvOS:

- [VisioForge.DotNet.MediaPlayer](https://www.nuget.org/packages/VisioForge.DotNet.MediaPlayer) o [VisioForge.DotNet.MediaBlocks](https://www.nuget.org/packages/VisioForge.DotNet.MediaBlocks): ambos incluyen `VisioForge.DotNet.Core`. Use una versión que muestre `net10.0-tvos` entre sus frameworks en NuGet.
- [VisioForge.CrossPlatform.Core.tvOS](https://www.nuget.org/packages/VisioForge.CrossPlatform.Core.tvOS): el motor nativo para dispositivos Apple TV y el simulador de tvOS arm64.

## Archivo de proyecto

El SDK necesita el intérprete de .NET en tvOS, tanto en Debug como en Release. Sin `MtouchInterpreter`, la compilación Release falla en el enlazado.

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <TargetFramework>net10.0-tvos</TargetFramework>
    <OutputType>Exe</OutputType>
    <Nullable>disable</Nullable>
    <ImplicitUsings>true</ImplicitUsings>
    <SupportedOSPlatformVersion>17.0</SupportedOSPlatformVersion>
    <MtouchInterpreter>all</MtouchInterpreter>
  </PropertyGroup>
  <ItemGroup>
    <PackageReference Include="VisioForge.DotNet.MediaPlayer" Version="2026.*" />
    <PackageReference Include="VisioForge.CrossPlatform.Core.tvOS" Version="[2026.12.25]" />
  </ItemGroup>
</Project>
```

## Info.plist

`UIDeviceFamily` 3 corresponde a Apple TV. El manifiesto de escena indica el `SceneDelegate` que crea la ventana, y `NSLocalNetworkUsageDescription` es necesario para reproducir desde servidores multimedia de la red local.

```xml
<key>UIDeviceFamily</key>
<array>
    <integer>3</integer>
</array>
<key>UIRequiredDeviceCapabilities</key>
<array>
    <string>arm64</string>
</array>
<key>NSLocalNetworkUsageDescription</key>
<string>Required to connect to media servers on your local network</string>
<key>UIApplicationSceneManifest</key>
<dict>
    <key>UIApplicationSupportsMultipleScenes</key>
    <false/>
    <key>UISceneConfigurations</key>
    <dict>
        <key>UIWindowSceneSessionRoleApplication</key>
        <array>
            <dict>
                <key>UISceneConfigurationName</key>
                <string>Default Configuration</string>
                <key>UISceneDelegateClassName</key>
                <string>SceneDelegate</string>
            </dict>
        </array>
    </dict>
</dict>
```

## Inicializar el SDK

Llame a `VisioForgeX.InitSDK()` una vez al inicio y cree la ventana en el delegado de escena:

```csharp
using VisioForge.Core;

[Register("AppDelegate")]
public class AppDelegate : UIApplicationDelegate
{
    public override bool FinishedLaunching(UIApplication application, NSDictionary launchOptions)
    {
        VisioForgeX.InitSDK();
        return true;
    }
}

[Register("SceneDelegate")]
public class SceneDelegate : UIResponder, IUIWindowSceneDelegate
{
    [Export("window")]
    public UIWindow Window { get; set; }

    [Export("scene:willConnectToSession:options:")]
    public void WillConnect(UIScene scene, UISceneSession session, UISceneConnectionOptions connectionOptions)
    {
        if (scene is not UIWindowScene windowScene)
        {
            return;
        }

        // PlayerViewController es la pantalla que se muestra más abajo.
        Window = new UIWindow(windowScene) { RootViewController = new PlayerViewController() };
        Window.MakeKeyAndVisible();
    }
}
```

## Reproducir un vídeo

Coloque un `VideoView` en la pantalla, cree `MediaPlayerCoreX` con él, abra la fuente y reproduzca:

```csharp
using VisioForge.Core.MediaPlayerX;
using VisioForge.Core.Types.X.Sources;
using VisioForge.Core.UI.Apple;

public class PlayerViewController : UIViewController
{
    private MediaPlayerCoreX _player;

    private VideoView _videoView;

    public override void ViewDidLoad()
    {
        base.ViewDidLoad();

        _videoView = new VideoView(View.Bounds);
        View.AddSubview(_videoView);
    }

    public override async void ViewDidAppear(bool animated)
    {
        base.ViewDidAppear(animated);

        if (_player != null)
        {
            return;
        }

        _player = new MediaPlayerCoreX(_videoView);
        _player.OnError += (sender, e) => Console.WriteLine(e.Message);

        var source = await UniversalSourceSettings.CreateAsync(NSUrl.FromString("https://test-streams.mux.dev/x36xhzz/x36xhzz.m3u8"));
        if (!await _player.OpenAsync(source) || !await _player.PlayAsync())
        {
            Console.WriteLine("Unable to play the source.");
        }
    }
}
```

`PauseAsync`, `ResumeAsync` y `Position_SetAsync` controlan la reproducción. Detenga y libere el reproductor cuando la pantalla se cierre:

```csharp
await _player.StopAsync();
await _player.DisposeAsync();
_player = null;
```

### El Siri Remote

El botón de reproducción/pausa del Siri Remote llega al controlador de vista como una pulsación:

```csharp
public override async void PressesBegan(NSSet<UIPress> presses, UIPressesEvent evt)
{
    foreach (UIPress press in presses)
    {
        if (press.Type == UIPressType.PlayPause)
        {
            // Alterne la reproducción con PauseAsync / ResumeAsync.
            return;
        }
    }

    base.PressesBegan(presses, evt);
}
```

Los botones de la pantalla se seleccionan con el mando; un clic genera `PrimaryActionTriggered` en un `UIButton`.

## Datos de prueba y de licencia en tvOS

tvOS solo permite a una aplicación escribir en sus carpetas de caché y temporales, y el sistema puede vaciar la caché cuando queda poco espacio. El SDK guarda sus datos del periodo de prueba y su caché de activación de licencia en `Library/Caches`. Cuando tvOS la vacía, el periodo de prueba vuelve a empezar, y una aplicación con licencia valida su licencia en línea en el siguiente inicio, por lo que el Apple TV necesita entonces conexión de red.

## Manifiesto de privacidad de App Store

El redist de tvOS incluye un manifiesto de privacidad de Apple dentro de `GStreamerX.framework` a partir de la versión posterior a 2026.12.24, y la aplicación sigue necesitando su propio `PrivacyInfo.xcprivacy`. Consulte [Manifiesto de privacidad de App Store](../deployment-x/iOS.md#manifiesto-de-privacidad-de-app-store) para ver el archivo de la aplicación y las entradas que declara. Su aplicación también debe declarar `NSPrivacyAccessedAPICategoryUserDefaults` con el motivo `CA92.1`: en tvOS, el código de licencia del SDK guarda un identificador de dispositivo en `NSUserDefaults`, dentro del binario de la aplicación, y el manifiesto del framework no lo cubre.

Apple también pide una firma en algunos SDK de terceros, OpenSSL entre ellos, cuando se añaden como dependencias binarias. `GStreamerX.framework` no lleva ninguna firma de VisioForge: los binarios para dispositivo no están firmados y los binarios para simulador solo llevan una firma ad hoc. Si App Store Connect informa de `ITMS-91065` para `GStreamerX.framework`, escriba al soporte técnico de VisioForge con el texto completo del mensaje.

## Compilar y ejecutar

Compile para el dispositivo con el identificador de runtime `tvos-arm64`, firmado con su certificado de desarrollo, o para el simulador con `tvossimulator-arm64`:

```bash
dotnet build -c Release -r tvos-arm64
```

Pruebe la reproducción en un Apple TV real antes de publicar.

## Páginas relacionadas

- [Implementación en iOS](../deployment-x/iOS.md): el equivalente para iOS, con la misma configuración de `VideoView` y de escena
- [Media Player SDK .NET](../mediaplayer/index.md)
- [Media Blocks SDK .NET](../mediablocks/index.md)
