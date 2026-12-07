---
title: Licencias Developer vs Release — falla la validación
description: Las licencias Release no se pueden usar con un depurador adjunto, y las Developer lo exigen. Use el archivo .vflicense correcto y resuelva el error.
sidebar_label: Licencias
tags:
  - Video Capture SDK
  - Media Player SDK
  - Video Edit SDK
  - Media Blocks SDK
  - .NET
  - Licensing
  - Troubleshooting
primary_api_classes:
  - LicenseManager
  - CertificateValidator

---

# Licencias Developer vs Release: por qué falla la validación con un depurador

Un archivo de licencia de VisioForge es una licencia **Developer** o **Release**, y el SDK rechaza una licencia cuyo tipo no coincide con la forma en que se ejecuta el proceso: una licencia Release se rechaza mientras hay un depurador adjunto, y una Developer se rechaza cuando no lo hay. Lo que importa es el depurador, no la configuración Debug o Release de su proyecto.

## Los mensajes de error

Con una licencia Release y un depurador adjunto:

```text
Release licenses cannot be used while a debugger is attached. Use a Developer license while debugging, or run the application without a debugger. See https://www.visioforge.com/help/docs/dotnet/general/licensing/ for details.
```

Con una licencia Developer y sin depurador:

```text
Developer licenses require a debugger to be attached. Run the application under a debugger while developing, or use a Release license for production. See https://www.visioforge.com/help/docs/dotnet/general/licensing/ for details.
```

El motor escribe el texto como `License validation failed: …` y trata la licencia como no válida, por lo que el SDK vuelve a la versión de prueba de 30 días —aparece la marca de agua de prueba— y deja de iniciar cuando la prueba ha terminado. Si la prueba ya ha expirado, los motores Video Capture SDK .NET, Media Player SDK .NET y Video Edit SDK .NET con una vista de video adjunta también muestran el mensaje en un cuadro de diálogo antes de negarse a iniciar. Sin vista de video, como en Media Blocks SDK .NET, las vistas basadas en callbacks y `PhotoCaptureView`, el mensaje solo se registra en el log; `PhotoCaptureView` además no dibuja la marca de agua de prueba.

## Licencia Developer vs Release

| | Licencia Developer | Licencia Release |
|---|---|---|
| Para qué sirve | desarrollo y depuración | la aplicación que distribuye a sus usuarios |
| Depurador | debe haber un depurador adjunto, o la licencia se rechaza | no debe haber depurador, o la licencia se rechaza |
| Activación | requiere activación en línea, con un número limitado de máquinas de desarrollo | ninguna, funciona totalmente sin conexión |
| Certificado | `.vflicense` con `"type": "Developer"` | `.vflicense` con `"type": "Release"` |

Ambos archivos llegan en el mismo correo de compra, como adjuntos `.vflicense` separados. Una licencia comunitaria gratuita se emite de la misma forma.

## Qué hacer

- **Depurar su aplicación:** cargue el archivo Developer `.vflicense` antes de iniciar el motor y ejecute con el depurador como de costumbre.
- **Ejecutar localmente sin depurador:** cargue el archivo Release `.vflicense`; use **Iniciar sin depuración** (Ctrl+F5 en Visual Studio) solo con el certificado Release, porque una licencia Developer necesita un depurador adjunto.
- **Distribuir la aplicación:** cargue el archivo Release `.vflicense`. Una aplicación distribuida se ejecuta sin depurador, así que una licencia Developer se rechaza allí y la aplicación vuelve a la versión de prueba.

Cada instancia del motor carga el certificado por sí misma, antes de iniciarse:

```csharp
var licensePath = System.IO.Path.Combine(System.AppContext.BaseDirectory, "your.vflicense");
await capture.SetLicenseCertificateAsync(System.IO.File.ReadAllBytes(licensePath));
```

## De dónde vienen las licencias

- Todo paquete de licencia de pago incluye los archivos `.vflicense` Developer y Release; el correo de entrega explica cuál usar en cada caso: [Cómo registrar un producto comprado](https://www.visioforge.com/es/how-to-register-purchased-product).
- Una licencia comunitaria gratuita, con ambos archivos, está disponible en [Licencia comunitaria](https://www.visioforge.com/es/community-license); mantiene la marca de agua de prueba y el logotipo de VisioForge en el video.
- Las ediciones y lo que cubre cada una están en la página de [Licenciamiento](https://www.visioforge.com/es/licensing).

## Relacionado

- [Telemetría y privacidad](telemetry.md): qué informa el SDK mientras hay un depurador adjunto.
- [Solución de problemas](troubleshooting.md): los demás errores más frecuentes de los clientes.
