---
title: "Virtual Camera SDK: cámara virtual Windows para Zoom y OBS"
description: Cree cámaras web virtuales para Zoom, OBS y navegadores con SDK DirectShow para transmitir cualquier fuente de video con soporte de audio.
tags:
  - Virtual Camera SDK
  - DirectShow
  - C++
  - Windows
  - Streaming
  - Virtual Camera
primary_api_classes:
  - IVFVirtualCameraSink
  - SinkFilter
  - IBaseFilter

order: 6
sidebar_label: Virtual Camera SDK
---

# DirectShow Virtual Camera SDK

## Descripción General

Nuestro robusto Virtual Camera SDK basado en DirectShow permite a los desarrolladores implementar potente funcionalidad de cámara virtual en sus aplicaciones. El SDK proporciona filtros sink que pueden utilizarse como salida en entornos de Video Capture SDK o Video Edit SDK, mientras que los filtros source pueden emplearse como fuentes de video para varias aplicaciones de captura.

Con este versátil kit de herramientas, puede transmitir contenido de video desde prácticamente cualquier fuente directamente a un dispositivo de cámara virtual. Estos dispositivos virtuales funcionan con `Zoom`, OBS Studio, navegadores web y numerosas otras aplicaciones que soportan cámaras virtuales DirectShow. El SDK también incluye capacidades completas de streaming de audio para soluciones multimedia completas. La Virtual Audio Card es un dispositivo de audio DirectShow, por lo que las aplicaciones DirectShow la ven como un micrófono.

Para ayudarle a comenzar rápidamente, el paquete SDK incluye una aplicación de ejemplo completamente funcional que demuestra cómo transmitir contenido de video desde archivos a dispositivos de cámara virtual.

Descargue el SDK desde nuestra [página del producto](https://www.visioforge.com/virtual-camera-sdk) para comenzar a integrar funcionalidad de cámara virtual en sus aplicaciones hoy.

---

## Instalación

Antes de usar los ejemplos de código e integrar el SDK en su aplicación, primero debe instalar el Virtual Camera SDK desde la [página del producto](https://www.visioforge.com/virtual-camera-sdk).

**Pasos de Instalación**:

1. Descargue el instalador del SDK desde la página del producto
2. Ejecute el instalador con privilegios administrativos
3. El instalador registrará el driver de cámara virtual y todos los filtros DirectShow necesarios
4. Las aplicaciones de ejemplo y el código fuente estarán disponibles en el directorio de instalación

**Nota**: El driver de cámara virtual y los filtros deben estar correctamente registrados en el sistema antes de poder usarlos en sus aplicaciones. El instalador maneja esto automáticamente.

---

## Características y Capacidades Principales

* **Soporte de Múltiples Fuentes**: Transmita video a la cámara virtual desde archivos, streams de red o dispositivos de captura
* **Compatibilidad de Arquitectura**: filtros para x86, x64 y ARM64
* **Soporte de Alta Resolución**: Transmita contenido de video hasta resolución 4K
* **Opciones de Personalización**: Defina e implemente nombres de cámara personalizados
* **Integración SDK**: Integración perfecta con otras herramientas de desarrollo
* **Soporte de Audio**: Capacidades completas de streaming de audio
* **Aplicaciones Profesionales**: Perfecto para teleconferencias, streaming y aplicaciones de video profesionales
* **API push .NET**: Envíe sus propios fotogramas y audio desde C# con el paquete NuGet `VisioForge.DotNet.VirtualCamera` — consulte [API push .NET](push-api.md) y la guía [Envíe fotogramas desde su aplicación C# a Teams, Zoom y los navegadores como webcam virtual](../../dotnet/general/guides/virtual-webcam-csharp.md)

## Implementación Técnica

### Arquitectura de Grafo DirectShow de Ejemplo

El diagrama a continuación ilustra la implementación estándar de grafo DirectShow al usar el Virtual Camera SDK:

![Grafo DirectShow de ejemplo](demo.webp)

### Registro de Licencia vía Registro

Puede registrar el filtro con su clave de licencia válida usando el sistema de registro de Windows.

El filtro de cámara virtual de video lee un valor de cadena (REG_SZ) llamado `License` bajo la clave `HKEY_LOCAL_MACHINE\SOFTWARE\VisioForge\Virtual Camera SDK`, en la vista de registro de 64-bits. Un valor escrito por una herramienta de 32 bits en `WOW6432Node` no se lee.

Agregue el valor con el Editor del Registro o guarde e importe un archivo `.reg` como este:

```reg
Windows Registry Editor Version 5.00

[HKEY_LOCAL_MACHINE\SOFTWARE\VisioForge\Virtual Camera SDK]
"License"="YOUR-LICENSE-KEY"
```

El valor licencia la cámara virtual de video y quita la franja TRIAL.

### Directrices de Despliegue

Para un despliegue adecuado, copie los filtros DirectShow del SDK (los archivos `.ax` de la carpeta `Redist`) junto con las DLL que cargan, y registre COM los archivos `.ax`. Cada DLL va en la misma carpeta que el `.ax` que la carga:

* x86: `VisioForge_Virtual_Camera.ax`, `VisioForge_MFP.dll`, `VisioForge_MFPX.dll`
* x64: `VisioForge_Virtual_Camera_x64.ax`, `VisioForge_MFP64.dll`, `VisioForge_MFPX64.dll`, `vcomp140.dll`
* ARM64: `VisioForge_Virtual_Camera_arm64.ax`, `VisioForge_MFP_ARM64.dll`, `VisioForge_MFPX_ARM64.dll`

Los filtros bridge de video (`VisioForge_Bridge_Video*.ax`) necesitan las mismas `VisioForge_MFPX*.dll` (y `vcomp140.dll` en x64) que el filtro de cámara de su arquitectura. Los filtros Virtual Audio Card y bridge de audio (`VisioForge_Virtual_Audio_Card*.ax`, `VisioForge_Bridge_Audio*.ax`) no necesitan archivos adicionales. El registro puede realizarse usando `regsvr32.exe` o a través del registro COM en su instalador de aplicación. Por favor note que se requieren privilegios administrativos para un registro exitoso.

### Configuración de Aplicación Sin Señal

Puede configurar una aplicación para ejecutarse automáticamente cuando la cámara virtual no está conectada a ninguna fuente de video.

Configure la aplicación sin señal con un valor de cadena (REG_SZ) llamado `StartupEXE` bajo la clave `HKEY_LOCAL_MACHINE\SOFTWARE\VisioForge\Virtual Camera SDK`, en la vista de registro de 64-bits. Establézcalo con el nombre del archivo ejecutable.

### Configuración de Imagen Sin Señal

En lugar de mostrar una pantalla negra cuando no hay fuente de video disponible, puede configurar una imagen personalizada para mostrar.

Configure la imagen sin señal con un valor de cadena (REG_SZ) llamado `BackgroundImage` bajo la clave `HKEY_LOCAL_MACHINE\SOFTWARE\VisioForge\Virtual Camera SDK`, en la vista de registro de 64-bits. Establézcala con la ruta del archivo de imagen.

## Referencia de Interfaz

### Interfaz IVFVirtualCameraSink

La interfaz `IVFVirtualCameraSink` se usa para configurar el filtro sink de cámara virtual, principalmente para registro de licencia.

**GUID de Interfaz**: `{A96631D2-4AC9-4F09-9F34-FF8229087DEB}`

**Hereda De**: `IUnknown`

#### Definición C\#

```csharp
using System;
using System.Runtime.InteropServices;

/// <summary>
/// Interfaz sink de cámara virtual para configuración de licencia.
/// </summary>
[ComImport]
[System.Security.SuppressUnmanagedCodeSecurity]
[Guid("A96631D2-4AC9-4F09-9F34-FF8229087DEB")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface IVFVirtualCameraSink
{
    /// <summary>
    /// Establece la clave de licencia para el filtro sink de cámara virtual.
    /// </summary>
    /// <param name="license">Cadena de clave de licencia ("TRIAL" para versión de prueba)</param>
    /// <returns>HRESULT (0 para éxito)</returns>
    [PreserveSig]
    int set_license([MarshalAs(UnmanagedType.LPStr)] string license);
}
```

!!! note "C++/Delphi nativos esperan ANSI; el demo C# del SDK usa LPWStr"
    El parámetro nativo de `IVFVirtualCameraSink::set_license` es `LPCSTR` (ANSI) en C++ y `PAnsiChar` en Delphi. El wrapper C# de demostración incluido en el SDK declara `[MarshalAs(UnmanagedType.LPWStr)]` — una discrepancia conocida del marshaling en el demo. Las claves de licencia en ASCII puro (p. ej. `"TRIAL"` o cadenas hex) viajan correctamente con cualquiera de las dos opciones; si necesita coincidir exactamente con la ABI nativa, use `LPStr` como se muestra arriba.

**Ejemplo de Uso (C#)**:

```csharp
// Agregar filtro Virtual Camera Sink
var sinkFilter = FilterGraphTools.AddFilterFromClsid(
    filterGraph,
    Consts.CLSID_VFVirtualCameraSink,
    "VisioForge Virtual Camera Sink");

// Establecer licencia
var sinkIntf = sinkFilter as IVFVirtualCameraSink;
if (sinkIntf != null)
{
    sinkIntf.set_license("YOUR-LICENSE-KEY"); // o "TRIAL" para versión de prueba
}
```

#### Definición C++

```cpp
#include <unknwn.h>

// {A96631D2-4AC9-4F09-9F34-FF8229087DEB}
DEFINE_GUID(IID_IVFVirtualCameraSink,
    0xa96631d2, 0x4ac9, 0x4f09, 0x9f, 0x34, 0xff, 0x82, 0x29, 0x8, 0x7d, 0xeb);

/// <summary>
/// Interfaz sink de cámara virtual para configuración de licencia.
/// </summary>
DECLARE_INTERFACE_(IVFVirtualCameraSink, IUnknown)
{
    /// <summary>
    /// Establece la clave de licencia para el filtro sink de cámara virtual.
    /// </summary>
    /// <param name="license">Cadena ANSI de clave de licencia ("TRIAL" para versión de prueba)</param>
    /// <returns>HRESULT (S_OK para éxito)</returns>
    STDMETHOD(set_license) (THIS_
        LPCSTR license
        ) PURE;
};
```

**Ejemplo de Uso (C++)**:

```cpp
IBaseFilter* pSinkFilter = nullptr;
IVFVirtualCameraSink* pSinkIntf = nullptr;

// Crear filtro Virtual Camera Sink
hr = CoCreateInstance(CLSID_VFVirtualCameraSink, NULL, CLSCTX_INPROC_SERVER,
                     IID_IBaseFilter, (void**)&pSinkFilter);

if (SUCCEEDED(hr))
{
    // Consultar interfaz
    hr = pSinkFilter->QueryInterface(IID_IVFVirtualCameraSink, (void**)&pSinkIntf);
    if (SUCCEEDED(hr))
    {
        // Establecer licencia — LPCSTR (ANSI), no cadena ancha
        hr = pSinkIntf->set_license("YOUR-LICENSE-KEY"); // o "TRIAL"
        pSinkIntf->Release();
    }
}
```

#### Definición Delphi

```delphi
uses
  ActiveX, ComObj;

const
  IID_IVFVirtualCameraSink: TGUID = '{A96631D2-4AC9-4F09-9F34-FF8229087DEB}';

type
  /// <summary>
  /// Interfaz sink de cámara virtual para configuración de licencia.
  /// </summary>
  IVFVirtualCameraSink = interface(IUnknown)
    ['{A96631D2-4AC9-4F09-9F34-FF8229087DEB}']

    /// <summary>
    /// Establece la clave de licencia para el filtro sink de cámara virtual.
    /// </summary>
    /// <param name="license">Cadena ANSI de clave de licencia ('TRIAL' para versión de prueba)</param>
    /// <returns>HRESULT (S_OK para éxito)</returns>
    function set_license(license: PAnsiChar): HRESULT; stdcall;
  end;
```

**Ejemplo de Uso (Delphi)**:

```delphi
var
  SinkFilter: IBaseFilter;
  SinkIntf: IVFVirtualCameraSink;
begin
  // Crear filtro Virtual Camera Sink
  if Succeeded(CoCreateInstance(CLSID_VFVirtualCameraSink, nil,
                                CLSCTX_INPROC_SERVER,
                                IID_IBaseFilter, SinkFilter)) then
  begin
    // Consultar interfaz
    if Succeeded(SinkFilter.QueryInterface(IID_IVFVirtualCameraSink, SinkIntf)) then
    begin
      // Establecer licencia — PAnsiChar (cadena ANSI)
      SinkIntf.set_license(PAnsiChar(AnsiString('YOUR-LICENSE-KEY'))); // o AnsiString('TRIAL')
      SinkIntf := nil;
    end;
  end;
end;
```

---

## Bibliotecas de Terceros e Integración

El Virtual Camera SDK contiene componentes de terceros que se usan en las aplicaciones de demostración. Estos componentes no son requeridos para la funcionalidad principal del SDK.

Las aplicaciones de demostración de Delphi y .NET utilizan bibliotecas de terceros para simplificar el desarrollo DirectShow. Las aplicaciones de demostración C++ están construidas sin dependencias externas.

### Integración .NET

Las aplicaciones .NET aprovechan [DirectShowLib.NET (LGPL)](https://sourceforge.net/projects/directshownet/) para implementar funcionalidad DirectShow en entornos de código administrado.

Los desarrolladores pueden crear aplicaciones de consola, WinForms o WPF usando .NET. Las aplicaciones de demostración incluidas utilizan WinForms para la interfaz de usuario.

### Integración Delphi

Las aplicaciones Delphi usan [DSPack (MPL)](https://code.google.com/archive/p/dspack/) para implementar funcionalidad DirectShow. Aunque las versiones modernas de Delphi incluyen soporte DirectShow incorporado, DSPack se utiliza en las aplicaciones de demostración para mantener compatibilidad con versiones anteriores de Delphi.

### Integración C++

Las aplicaciones de demostración C++ no requieren bibliotecas de terceros y están construidas usando el SDK DirectShow estándar (parte del Windows SDK).

Los desarrolladores pueden utilizar MFC, ATL u otros frameworks C++ para construir sus aplicaciones. Las aplicaciones de demostración incluidas están construidas con MFC.

## Requisitos del Sistema

El SDK es compatible con los siguientes sistemas operativos Microsoft Windows:

* Windows 10 (versión 1809 o posterior)
* Windows 11 (todas las versiones)
* Windows Server 2019 y posteriores (con Experiencia de escritorio)

Los filtros están compilados para x86, x64 y ARM64. El instalador del SDK es un paquete x64: no se ejecuta en Windows de 32 bits ni en Windows 10 en ARM.

Los filtros son nativos: no es necesario instalar .NET ni el runtime de Visual C++. `VisioForge_MFPX64.dll` carga `vcomp140.dll`, que se incluye junto a ella en la carpeta `Redist` del instalador y en el paquete `VisioForge.DotNet.Core.Redist.Shared.x64`. .NET solo es necesario para los ejemplos de .NET y el paquete `VisioForge.DotNet.VirtualCamera`.

## Historial de Versiones y Actualizaciones

### Versión 2026.11

* Paquete NuGet `VisioForge.DotNet.VirtualCamera`: envío de fotogramas BGRA, BGR24 o YUY2 y audio PCM desde .NET, con un parámetro de clave de licencia
* Virtual Camera Push Demo (WPF, C#)

### Versión 14.0

* Optimizaciones de rendimiento y mejoras
* Compatibilidad mejorada con Windows 11
* Soporte mejorado para navegadores web modernos
* Actualizaciones menores y correcciones de errores

### Versión 12.0

* Mejoras de soporte Windows 10
* Mejoras de rendimiento
* Soporte de resolución 8K agregado
* Compatibilidad mejorada con Mozilla Firefox y Microsoft Edge
* Varias actualizaciones menores

### Versión 11.0

* Correcciones de errores críticos implementadas
* Compatibilidad actualizada con Google Chrome
* Resueltos problemas de clics de audio en varios navegadores web y aplicaciones

### Versión 10.0

* Soporte de alta tasa de frames agregado
* Mejoras significativas de rendimiento
* Actualizaciones menores y correcciones de errores

### Versión 9.0

* Soporte de resolución de video 4K agregado
* Soporte actualizado para navegadores web contemporáneos
* Varias actualizaciones y mejoras menores

### Versión 8.0

* Funcionalidad de imagen de fondo agregada para escenarios sin señal
* Implementada ejecución automática de aplicación para condiciones sin señal
* Compatibilidad mejorada con Skype

### Versión 7.1

* Soporte de streaming de audio vía salida de audio virtual y entrada de micrófono virtual
* Soporte de formato de audio PCM con tasas de muestreo y configuración de canales personalizables
* Correcciones de errores y mejoras de rendimiento
* Resoluciones de video adicionales agregadas

### Versión 7.0

* Lanzamiento inicial como producto independiente
* Anteriormente incluido en Video Edit SDK y Video Capture SDK
* Compatible con cualquier aplicación DirectShow

## Recursos Adicionales

* [Acuerdo de Licencia de Usuario Final](../../eula.md)
