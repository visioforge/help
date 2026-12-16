---
title: Informe de diagnóstico de dispositivos para soporte .NET
description: Informe de diagnóstico para soporte de VisioForge .NET SDK — dispositivos, ONVIF, NDI, DeckLink, formatos, prueba de 5 s y registros. No se sube nada.
sidebar_label: Diagnóstico de dispositivos
tags:
  - Video Capture SDK
  - Media Blocks SDK
  - Media Player SDK
  - .NET
  - Diagnostics
primary_api_classes:
  - VideoCaptureCore
  - VideoCaptureCoreX
  - DeviceEnumerator

---

# Herramienta de informe de diagnóstico de dispositivos

La herramienta **Device Diagnostics** es una demostración WPF que reúne en un ZIP lo que el soporte de VisioForge necesita para entender un problema de dispositivos: los dispositivos de captura de ambos motores, los formatos que informan, si cada uno se abre, el resultado de una prueba de 5 segundos sobre una fuente que usted selecciona y el registro del SDK de esa sesión. Adjunte el ZIP a su ticket de soporte.

## Qué recopila el informe

- **Sistema**: versión y compilación de Windows, arquitectura del proceso, versión de .NET y del SDK, nombres de las GPU y versión de sus controladores, disponibilidad de decodificadores y codificadores de hardware (D3D11, NVENC, Quick Sync, AMF, Media Foundation) y si están presentes el runtime de GStreamer y los redistribuibles clásicos.
- **Dispositivos**: dispositivos locales de vídeo y audio de los motores DirectShow (clásico) y GStreamer (X), dispositivos DeckLink de vídeo y audio, fuentes NDI y cámaras ONVIF descubiertas en la red. Para cada dispositivo: nombre del controlador, versión, proveedor y fecha cuando el registro los tiene, los formatos que informa y si un inicio de prueba entregó datos (`opens`).
- **Pruebas**: para la fuente que usted prueba: el formato solicitado, el ancho y alto negociados y, cuando el motor lo informa, el formato de píxel, el tiempo hasta el primer fotograma, el número de fotogramas o búferes de audio, la velocidad de fotogramas entregada, la duración, cualquier error que informó el SDK y el nombre del archivo de instantánea.
- **Contenido del ZIP**: `report.txt` (los mismos datos en texto), `report.json` (versión 1 del esquema) y `logs/` con los archivos de registro del SDK del escaneo y de las pruebas.

```text
VisioForgeDiagnostics_20261214_120000.zip
  report.txt
  report.json
  logs/<SDK log files>
VisioForgeDiagnostics_20261214_120000_snapshot.jpg
```

## Qué no recopila nunca

- **No se sube nada.** La herramienta escribe los archivos en la carpeta que usted elige y no envía nada por la red. La telemetría se desactiva antes de que arranque el SDK.
- **No se graba vídeo ni audio.** Una prueba inicia la fuente sin salida de grabación, toma una instantánea a los 2 segundos y se detiene a los 5 segundos.
- **Ninguna credencial, dirección IP, ruta de dispositivo, número de serie, nombre de host ni nombre de usuario** llega al informe. Antes de escribir nada, la herramienta sustituye la información de usuario de las URI (`rtsp://user:pass@host`) por `***`, los valores de los parámetros de credenciales (`user`, `password`, `token`, `key` y similares) por `***`, el usuario y la contraseña que escribió para una fuente de red por `***`, y las direcciones IPv4 e IPv6 por `<ip>`. Las fuentes NDI se listan como `NDI source <n>` (el nombre predeterminado de un emisor NDI incluye el nombre de su host) y las cámaras ONVIF como `ONVIF camera <n>`, con el fabricante y el modelo añadidos cuando el inicio de sesión tiene éxito.

## Dónde está la herramienta

El código fuente es la demostración **Device Diagnostics** de los proyectos de demostración instalados con el SDK, en `Demos\Video Capture SDK X\WPF\CSharp\Device Diagnostics`, y en el repositorio de ejemplos: [demostración Device Diagnostics](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Video%20Capture%20SDK%20X/WPF/CSharp/Device%20Diagnostics).

Es un proyecto WPF de .NET 10 para Windows x64 (`Device Diagnostics net10.csproj` en las demostraciones instaladas, `Device Diagnostics.csproj` en el repositorio). Abra la solución `net10` de las demostraciones WPF de Video Capture SDK X o el proyecto mismo en Visual Studio, compile y ejecute. No se requiere ningún componente del instalador: los proyectos instalados con el SDK ya hacen referencia a los paquetes NuGet y, dentro del repositorio, el proyecto hace referencia directamente al código del SDK.

## Licencia

La herramienta funciona con la versión de prueba del SDK o con su propia licencia. Para usar su licencia, haga clic en **Load licence...**, seleccione su archivo `.vflicense`; el certificado se guarda en memoria y se aplica a cada motor antes de que arranque. El campo `system.licence` del informe indica `certificate` o `trial`; el contenido del archivo nunca se escribe en el informe. Cuando la prueba ha expirado y no hay licencia cargada, el inicio se rechaza y el texto del error se registra en los errores de la prueba.

## Escanear, probar y guardar

1. Haga clic en **Scan**. La herramienta enumera los dispositivos de ambos motores, DeckLink, NDI y ONVIF, y después inicia brevemente cada dispositivo local de vídeo y audio (sin salida, tiempo límite de 3 segundos) para comprobar si se abre. Cancel detiene un escaneo en curso.
2. Seleccione un dispositivo, elija un formato (o deje `(default)`) y, para una cámara ONVIF, escriba el usuario y la contraseña. Haga clic en **Probe selected**: la fuente se inicia en el motor que la enumera, la vista previa se muestra en la ventana y a los 5 segundos se detiene. La prueba informa del tiempo hasta el primer fotograma, el número de fotogramas, la velocidad de fotogramas entregada y el formato negociado.
3. Haga clic en **Save report** y elija una carpeta (la predeterminada es `Documents\VisioForge Diagnostics`). La herramienta escribe allí `VisioForgeDiagnostics_<fecha>_<hora>.zip`, con la instantánea `VisioForgeDiagnostics_<fecha>_<hora>_snapshot.jpg` a su lado, nunca dentro del ZIP.

Compare la velocidad de fotogramas entregada con la del formato que solicitó y revise la instantánea: una imagen negra o congelada y una velocidad baja apuntan a un problema de controlador, cable o alimentación en el dispositivo.

## Adjunte el ZIP a su ticket

Adjunte el ZIP a su ticket de soporte e indique en pocas palabras qué falló y qué dispositivo estaba seleccionado. La instantánea es un solo fotograma de vídeo: adjúntela también cuando el problema sea visual. Los archivos de registro reciben la misma limpieza que el informe; puede abrir primero `report.txt` para ver qué envía. Para la recopilación manual de registros sin la herramienta, consulte [Envío de registros](sendlogs.md).
