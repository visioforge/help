---
title: Windows Virtual Camera SDK — DirectShow for Zoom, OBS
description: Create virtual webcams recognized by Zoom, OBS, and browsers. VisioForge DirectShow SDK streams any video source with audio to virtual camera devices.
sidebar_label: Virtual Camera SDK
order: 6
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

---

# DirectShow Virtual Camera SDK

## Overview

Our robust DirectShow-based Virtual Camera SDK enables developers to implement powerful virtual camera functionality in their applications. The SDK provides sink filters that can be utilized as output in Video Capture SDK or Video Edit SDK environments, while the source filters can be employed as video sources for various capture applications.

With this versatile toolkit, you can stream video content from virtually any source directly to a virtual camera device. These virtual devices work with `Zoom`, OBS Studio, web browsers, and numerous other applications that support DirectShow virtual cameras. The SDK also includes comprehensive audio streaming capabilities for complete multimedia solutions. The Virtual Audio Card is a DirectShow audio device, so DirectShow applications see it as a microphone.

To help you get started quickly, the SDK package includes a fully-functional sample application that demonstrates how to stream video content from files to virtual camera devices.

Download the SDK from our [product page](https://www.visioforge.com/virtual-camera-sdk) to start integrating virtual camera functionality into your applications today.

---

## Installation

Before using the code samples and integrating the SDK into your application, you must first install the Virtual Camera SDK from the [product page](https://www.visioforge.com/virtual-camera-sdk).

**Installation Steps**:

1. Download the SDK installer from the product page
2. Run the installer with administrative privileges
3. The installer will register the virtual camera driver and all necessary DirectShow filters
4. Sample applications and source code will be available in the installation directory

**Note**: The virtual camera driver and filters must be properly registered on the system before they can be used in your applications. The installer handles this automatically.

---

## Key Features and Capabilities

* **Multiple Source Support**: Stream video to virtual camera from files, network streams, or capture devices
* **Architecture Compatibility**: x86, x64 and ARM64 filters
* **High-Resolution Support**: Stream video content up to 4K resolution
* **Customization Options**: Define and implement custom camera names
* **SDK Integration**: Seamless integration with other development tools
* **Audio Support**: Complete audio streaming capabilities
* **Professional Applications**: Perfect for teleconferencing, streaming, and professional video applications
* **.NET Push API**: Send your own frames and audio from C# with the `VisioForge.DotNet.VirtualCamera` NuGet package — see [.NET Push API](push-api.md) and the guide [Send Frames from Your C# App to Teams, Zoom and Browsers as a Virtual Webcam](../../dotnet/general/guides/virtual-webcam-csharp.md)

## Technical Implementation

### Sample DirectShow Graph Architecture

The diagram below illustrates the standard DirectShow graph implementation when using the Virtual Camera SDK:

![Sample DirectShow graph](demo.webp)

### License Registration via Registry

You can register the filter with your valid license key using the Windows registry system.

The video virtual camera filter reads a string (REG_SZ) value named `License` under the `HKEY_LOCAL_MACHINE\SOFTWARE\VisioForge\Virtual Camera SDK` key, in the 64-bit registry view. A value written by a 32-bit tool into `WOW6432Node` is not read.

Add the value with Registry Editor, or save and import a `.reg` file like this one:

```reg
Windows Registry Editor Version 5.00

[HKEY_LOCAL_MACHINE\SOFTWARE\VisioForge\Virtual Camera SDK]
"License"="YOUR-LICENSE-KEY"
```

The value licenses the video virtual camera and removes the TRIAL strip.

### Deployment Guidelines

For proper deployment, copy the SDK DirectShow filters (the `.ax` files in the `Redist` folder) together with the DLLs they load, and COM-register the `.ax` files. Each DLL goes into the same folder as the `.ax` that loads it:

* x86: `VisioForge_Virtual_Camera.ax`, `VisioForge_MFP.dll`, `VisioForge_MFPX.dll`
* x64: `VisioForge_Virtual_Camera_x64.ax`, `VisioForge_MFP64.dll`, `VisioForge_MFPX64.dll`, `vcomp140.dll`
* ARM64: `VisioForge_Virtual_Camera_arm64.ax`, `VisioForge_MFP_ARM64.dll`, `VisioForge_MFPX_ARM64.dll`

The video bridge filters (`VisioForge_Bridge_Video*.ax`) need the same `VisioForge_MFPX*.dll` (and `vcomp140.dll` on x64) as the camera filter of their architecture. The Virtual Audio Card and audio bridge filters (`VisioForge_Virtual_Audio_Card*.ax`, `VisioForge_Bridge_Audio*.ax`) need no extra files. Registration can be performed using `regsvr32.exe` or through COM registration in your application installer. Please note that administrative privileges are required for successful registration.

### No-Signal Application Configuration

You can configure an application to run automatically when the virtual camera is not connected to any video source.

Configure the no-signal application with a string (REG_SZ) value named `StartupEXE` under the `HKEY_LOCAL_MACHINE\SOFTWARE\VisioForge\Virtual Camera SDK` key, in the 64-bit registry view. Set it to the executable file name.

### No-Signal Image Configuration

Instead of displaying a black screen when no video source is available, you can configure a custom image to be shown.

Configure the no-signal image with a string (REG_SZ) value named `BackgroundImage` under the `HKEY_LOCAL_MACHINE\SOFTWARE\VisioForge\Virtual Camera SDK` key, in the 64-bit registry view. Set it to the image file path.

## Interface Reference

### IVFVirtualCameraSink Interface

The `IVFVirtualCameraSink` interface is used to configure the virtual camera sink filter, primarily for license registration.

**Interface GUID**: `{A96631D2-4AC9-4F09-9F34-FF8229087DEB}`

**Inherits From**: `IUnknown`

#### C# Definition

<!-- vf-compile -->
```csharp
using System;
using System.Runtime.InteropServices;

/// <summary>
/// Virtual camera sink interface for license configuration.
/// </summary>
[ComImport]
[System.Security.SuppressUnmanagedCodeSecurity]
[Guid("A96631D2-4AC9-4F09-9F34-FF8229087DEB")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface IVFVirtualCameraSink
{
    /// <summary>
    /// Sets the license key for the virtual camera sink filter.
    /// </summary>
    /// <param name="license">License key string ("TRIAL" for trial version)</param>
    /// <returns>HRESULT (0 for success)</returns>
    [PreserveSig]
    int set_license([MarshalAs(UnmanagedType.LPStr)] string license);
}
```

!!! note "Native C++/Delphi take ANSI; the SDK's bundled C# demo uses LPWStr"
    The native `IVFVirtualCameraSink::set_license` parameter is `LPCSTR` (ANSI) in C++ and `PAnsiChar` in Delphi. The C# demo wrapper bundled with the SDK declares `[MarshalAs(UnmanagedType.LPWStr)]` — a known marshaling discrepancy in the demo. Pure-ASCII license keys (e.g., `"TRIAL"`, hex-encoded license strings) round-trip cleanly either way; if you need to match the native ABI exactly, use `LPStr` as shown above.

**Usage Example (C#)**:

```csharp
// Add Virtual Camera Sink filter
var sinkFilter = FilterGraphTools.AddFilterFromClsid(
    filterGraph,
    Consts.CLSID_VFVirtualCameraSink,
    "VisioForge Virtual Camera Sink");

// Set license
var sinkIntf = sinkFilter as IVFVirtualCameraSink;
if (sinkIntf != null)
{
    sinkIntf.set_license("YOUR-LICENSE-KEY"); // or "TRIAL" for trial version
}
```

#### C++ Definition

```cpp
#include <unknwn.h>

// {A96631D2-4AC9-4F09-9F34-FF8229087DEB}
DEFINE_GUID(IID_IVFVirtualCameraSink,
    0xa96631d2, 0x4ac9, 0x4f09, 0x9f, 0x34, 0xff, 0x82, 0x29, 0x8, 0x7d, 0xeb);

/// <summary>
/// Virtual camera sink interface for license configuration.
/// </summary>
DECLARE_INTERFACE_(IVFVirtualCameraSink, IUnknown)
{
    /// <summary>
    /// Sets the license key for the virtual camera sink filter.
    /// </summary>
    /// <param name="license">License key ANSI string ("TRIAL" for trial version)</param>
    /// <returns>HRESULT (S_OK for success)</returns>
    STDMETHOD(set_license) (THIS_
        LPCSTR license
        ) PURE;
};
```

**Usage Example (C++)**:

```cpp
IBaseFilter* pSinkFilter = nullptr;
IVFVirtualCameraSink* pSinkIntf = nullptr;

// Create Virtual Camera Sink filter
hr = CoCreateInstance(CLSID_VFVirtualCameraSink, NULL, CLSCTX_INPROC_SERVER,
                     IID_IBaseFilter, (void**)&pSinkFilter);

if (SUCCEEDED(hr))
{
    // Query interface
    hr = pSinkFilter->QueryInterface(IID_IVFVirtualCameraSink, (void**)&pSinkIntf);
    if (SUCCEEDED(hr))
    {
        // Set license — LPCSTR (ANSI), not wide string
        hr = pSinkIntf->set_license("YOUR-LICENSE-KEY"); // or "TRIAL"
        pSinkIntf->Release();
    }
}
```

#### Delphi Definition

```delphi
uses
  ActiveX, ComObj;

const
  IID_IVFVirtualCameraSink: TGUID = '{A96631D2-4AC9-4F09-9F34-FF8229087DEB}';

type
  /// <summary>
  /// Virtual camera sink interface for license configuration.
  /// </summary>
  IVFVirtualCameraSink = interface(IUnknown)
    ['{A96631D2-4AC9-4F09-9F34-FF8229087DEB}']

    /// <summary>
    /// Sets the license key for the virtual camera sink filter.
    /// </summary>
    /// <param name="license">License key ANSI string ('TRIAL' for trial version)</param>
    /// <returns>HRESULT (S_OK for success)</returns>
    function set_license(license: PAnsiChar): HRESULT; stdcall;
  end;
```

**Usage Example (Delphi)**:

```delphi
var
  SinkFilter: IBaseFilter;
  SinkIntf: IVFVirtualCameraSink;
begin
  // Create Virtual Camera Sink filter
  if Succeeded(CoCreateInstance(CLSID_VFVirtualCameraSink, nil,
                                CLSCTX_INPROC_SERVER,
                                IID_IBaseFilter, SinkFilter)) then
  begin
    // Query interface
    if Succeeded(SinkFilter.QueryInterface(IID_IVFVirtualCameraSink, SinkIntf)) then
    begin
      // Set license — PAnsiChar (ANSI string)
      SinkIntf.set_license(PAnsiChar(AnsiString('YOUR-LICENSE-KEY'))); // or AnsiString('TRIAL')
      SinkIntf := nil;
    end;
  end;
end;
```

---

## Third-Party Libraries and Integration

The Virtual Camera SDK contains third-party components that are used in the demo applications. These components are not required for the core SDK functionality.

The Delphi and .NET demonstration applications utilize third-party libraries to simplify DirectShow development. The C++ demo applications are built without external dependencies.

### .NET Integration

.NET applications leverage [DirectShowLib.NET (LGPL)](https://sourceforge.net/projects/directshownet/) to implement DirectShow functionality in managed code environments.

Developers can create console applications, WinForms, or WPF applications using .NET. The included demo applications utilize WinForms for the user interface.

### Delphi Integration

Delphi applications use [DSPack (MPL)](https://code.google.com/archive/p/dspack/) to implement DirectShow functionality. While modern Delphi versions include built-in DirectShow support, DSPack is utilized in the demo applications to maintain compatibility with older Delphi versions.

### C++ Integration

The C++ demo applications do not require third-party libraries and are built using the standard DirectShow SDK (part of Windows SDK).

Developers can utilize MFC, ATL, or other C++ frameworks to build their applications. The included demo applications are built with MFC.

## System Requirements

The SDK is compatible with the following Microsoft Windows operating systems:

* Windows 10 (version 1809 or newer)
* Windows 11 (all versions)
* Windows Server 2019 and newer (with Desktop Experience)

The filters are built for x86, x64 and ARM64. The SDK installer itself is an x64 package: it does not run on 32-bit Windows or on Windows 10 on ARM.

The filters are native: no .NET or Visual C++ runtime has to be installed. `VisioForge_MFPX64.dll` loads `vcomp140.dll`, which ships next to it in the installer's `Redist` folder and in the `VisioForge.DotNet.Core.Redist.Shared.x64` package. .NET is needed only for the .NET samples and the `VisioForge.DotNet.VirtualCamera` package.

## Version History and Updates

### Version 2026.11

* `VisioForge.DotNet.VirtualCamera` NuGet package: push BGRA, BGR24 or YUY2 frames and PCM audio from .NET, with a license key parameter
* Virtual Camera Push Demo (WPF, C#)

### Version 14.0

* Performance optimizations and enhancements
* Improved Windows 11 compatibility
* Enhanced support for modern web browsers
* Minor updates and bug fixes

### Version 12.0

* Windows 10 support improvements
* Performance enhancements
* 8K resolution support added
* Improved Mozilla Firefox and Microsoft Edge compatibility
* Various minor updates

### Version 11.0

* Critical bug fixes implemented
* Updated Google Chrome compatibility
* Resolved audio clicks issues in various web browsers and applications

### Version 10.0

* High frame rate support added
* Significant performance improvements
* Minor updates and bug fixes

### Version 9.0

* 4K video resolution support added
* Updated support for contemporary web browsers
* Various minor updates and improvements

### Version 8.0

* Added background image functionality for no-signal scenarios
* Implemented application auto-run for no-signal conditions
* Enhanced Skype compatibility

### Version 7.1

* Audio streaming support via virtual audio output and virtual microphone input
* PCM audio format support with customizable sample rates and channel configuration
* Bug fixes and performance improvements
* Additional video resolutions added

### Version 7.0

* Initial release as a standalone product
* Previously included in Video Edit SDK and Video Capture SDK
* Compatible with any DirectShow application

## Additional Resources

* [End User License Agreement](../../eula.md)
