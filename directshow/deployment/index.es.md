---
title: Guía de despliegue de filtros DirectShow para Windows
description: Despliegue filtros DirectShow con registro COM, integración de instaladores WiX/NSIS/Inno Setup, lista de archivos redistribuibles y solución de problemas.
sidebar_label: Despliegue
tags:
  - DirectShow
  - C++
  - Windows
  - Streaming

---

# SDKs de DirectShow - Guía de despliegue

## Descripción general

Esta guía de despliegue completa cubre todo lo que necesita saber sobre el despliegue de SDKs de VisioForge DirectShow en entornos de producción. Desde el registro de filtros hasta la creación de instaladores profesionales, esta guía asegura que sus aplicaciones se desplieguen sin problemas.

Si su aplicación usa los filtros a través de un SDK de VisioForge para .NET, Delphi o ActiveX, implemente los filtros que se incluyen con esa versión del SDK. Un filtro de otra versión muestra allí la marca de agua de prueba o un mensaje de prueba, incluso con una licencia válida. Si usa el Video Encryption SDK, implemente sus filtros de cifrado y el codificador H.264 de la misma versión.

---

## Qué se cubre

### Temas principales de despliegue

#### [Registro de filtros](filter-registration.md)

Aprenda cómo registrar filtros DirectShow utilizando múltiples métodos.

**Temas**:

- Registro manual con regsvr32
- Registro programático (C++, C#)
- Scripts por lotes para automatización
- Técnicas de verificación
- Solución de problemas de registro
- COM sin registro

**Cuándo leer**: Esencial para todos los escenarios de despliegue

---

#### [Archivos redistribuibles](redistributable-files.md)

Referencia completa de archivos para incluir en su despliegue.

**Temas**:

- Archivos del FFMPEG Source DirectShow Filter (~80-100MB)
- Archivos del VLC Source DirectShow Filter (~150-200MB)
- Archivos del Processing Filters Pack (~20-180MB)
- Archivos del Encoding Filters Pack (~40-300MB)
- Archivos del Virtual Camera SDK (~15-35MB)
- Dependencias y estructuras de directorios

**Cuándo leer**: Antes de crear instaladores o paquetes de despliegue

---

#### [Integración con instaladores](installer-integration.md)

Cree instaladores profesionales con WiX, NSIS, InstallShield e Inno Setup.

**Temas**:

- WiX Toolset (MSI)
- Scripts NSIS
- Proyectos InstallShield
- Scripts Inno Setup
- Acciones personalizadas para registro
- Instalación silenciosa
- Empaquetado de prerrequisitos

**Cuándo leer**: Al crear paquetes de instalación automatizados

---

## Inicio rápido

### Flujo de trabajo de despliegue

Siga este flujo de trabajo recomendado para desplegar filtros DirectShow:

```mermaid
graph TD
    A[Identificar SDKs requeridos] --> B[Recopilar archivos redistribuibles]
    B --> C[Elegir método de despliegue]
    C --> D{¿Método de instalación?}
    D -->|Manual| E[Crear scripts por lotes]
    D -->|Instalador| F[Crear paquete de instalador]
    E --> G[Registrar filtros]
    F --> G
    G --> H[Probar despliegue]
    H --> I{¿Funciona?}
    I -->|No| J[Solucionar problemas]
    I -->|Sí| K[Desplegar a producción]
    J --> H
```

### Inicio rápido paso a paso

#### Paso 1: Identifique sus SDKs

Determine qué SDKs utiliza su aplicación:

| SDK | Propósito | Archivo clave |
|-----|-----------|---------------|
| **FFMPEG Source** | Reproducción de medios, streaming | VisioForge_FFMPEG_Source_x64.ax |
| **VLC Source** | Reproducción multipista | VisioForge_VLC_Source_x64.ax |
| **Processing Filters** | Efectos, mezcla | VisioForge_Video_Effects_Pro_x64.ax |
| **Encoding Filters** | Codificación de video | VisioForge_NVENC_x64.ax |
| **Virtual Camera** | Dispositivos virtuales | VisioForge_Virtual_Camera_x64.ax |

[Ver listas completas de archivos →](redistributable-files.md)

---

#### Paso 2: Recopilar archivos

Cree la estructura de carpetas de despliegue:

```
YourApp\
├── YourApp.exe
├── YourApp.exe.config
└── Filters\
    ├── VisioForge_FFMPEG_Source_x64.ax
    ├── avcodec-63.dll
    ├── avformat-63.dll
    ├── cacert.pem
    └── ... (otras dependencias)
```

[Ver estructuras de directorios →](redistributable-files.md#estructura-del-directorio-de-instalacion)

---

#### Paso 3: Elegir método de despliegue

| Método | Mejor para | Complejidad |
|--------|------------|-------------|
| **Script por lotes** | Despliegue interno, pruebas | Baja |
| **WiX (MSI)** | Empresa, automatización TI | Media-Alta |
| **NSIS** | Instaladores pequeños, UI personalizada | Media |
| **InstallShield** | Apps comerciales, características avanzadas | Media |
| **Inno Setup** | Instaladores simples, código abierto | Baja-Media |

[Ver comparaciones de instaladores →](#eligiendo-una-tecnologia-de-instalador)

---

#### Paso 4: Registrar filtros

**Opción A: Registro manual (desarrollo/pruebas)**

```batch
@echo off
REM Verificar privilegios de administrador
net session >nul 2>&1
if %errorLevel% neq 0 (
    echo ERROR: This script must be run as Administrator!
    exit /b 1
)
regsvr32 /s "%~dp0Filters\VisioForge_FFMPEG_Source_x64.ax"
if %ERRORLEVEL% EQU 0 (
    echo Registration successful
) else (
    echo Registration failed
)
```

**Opción B: Acción personalizada del instalador (producción)**

Vea la [Guía de integración con instaladores](installer-integration.md) para ejemplos de WiX, NSIS y otros.

[Ver todos los métodos de registro →](filter-registration.md)

---

#### Paso 5: Probar despliegue

**Lista de verificación**:

- [ ] Instalar en máquina de prueba limpia
- [ ] Verificar que todos los archivos se copiaron correctamente
- [ ] Comprobar registro de filtros en el registro
- [ ] Probar filtro con GraphEdit/GraphStudioNext
- [ ] Ejecutar prueba de extremo a extremo de la aplicación
- [ ] Verificar que la desinstalación elimina todos los componentes
- [ ] Probar en Windows 10 y Windows 11
- Probar tanto x64 como x86 (si aplica)

[Ver procedimientos de prueba →](#probando-despliegues)

---

## Eligiendo una tecnología de instalador

### WiX Toolset

**Pros**:

- Formato MSI estándar de la industria
- Excelente para despliegue empresarial
- Soporte de Políticas de Grupo
- Fuerte integración con Windows Installer
- Comunidad activa y documentación

**Contras**:

- La sintaxis basada en XML tiene curva de aprendizaje
- Requiere paso de compilación
- UI menos flexible que instaladores personalizados

**Recomendado para**:

- Aplicaciones empresariales
- Despliegues gestionados por TI
- Aplicaciones que requieren despliegue por Política de Grupo
- Organizaciones con infraestructura MSI existente

[Ver ejemplos WiX →](installer-integration.md#ejemplos-wix-toolset)

---

### NSIS

**Pros**:

- Tamaño de instalador muy pequeño
- Ejecución rápida
- UI altamente personalizable
- Lenguaje de scripting simple
- Sin dependencias externas

**Contras**:

- No basado en MSI (puede no adaptarse a todas las empresas)
- Menos integración con Windows Installer
- Gestión manual de actualizaciones

**Recomendado para**:

- Aplicaciones de consumo
- Instaladores pequeños a medianos
- Aplicaciones que requieren UI personalizada
- Creación de aplicaciones portátiles

[Ver ejemplos NSIS →](installer-integration.md#ejemplos-nsis)

---

### InstallShield

**Pros**:

- Diseñador GUI profesional
- Conjunto completo de características
- Integración con Visual Studio
- Manejo avanzado de prerrequisitos
- Creación de suite/paquete

**Contras**:

- Requiere licencia comercial (excepto Edición Limitada)
- Puede ser complejo para instaladores simples
- Curva de aprendizaje mayor

**Recomendado para**:

- Productos de software comercial
- Requisitos de instalación complejos
- Apariencia de instalador profesional
- Organizaciones con experiencia en InstallShield

[Ver guía InstallShield →](installer-integration.md#integracion-installshield)

---

### Inno Setup

**Pros**:

- Gratuito y de código abierto
- Scripting Pascal fácil de aprender
- Buena documentación
- Soporte Unicode
- Desarrollo activo

**Contras**:

- No basado en MSI
- Menos características avanzadas que herramientas comerciales
- Características empresariales limitadas

**Recomendado para**:

- Proyectos de código abierto
- Instaladores simples
- Aplicaciones pequeñas
- Despliegues conscientes del presupuesto

[Ver ejemplos Inno Setup →](installer-integration.md#ejemplos-inno-setup)

---

## Escenarios comunes de despliegue

### Escenario 1: Aplicación de reproductor multimedia

**Requisitos**:

- FFMPEG Source DirectShow Filter
- Processing Filters (efectos de video)
- Instalador amigable para el usuario

**Enfoque recomendado**:

1. Usar **NSIS** o **Inno Setup** para instalador amigable al consumidor
2. Incluir verificación de Visual C++ Redistributable
3. Registrar filtros durante la instalación
4. Crear acceso directo en escritorio
5. Asociar tipos de archivos multimedia (opcional)

**Archivos para desplegar** (~100-150MB):

- VisioForge_FFMPEG_Source_x64.ax + DLLs de FFmpeg
- VisioForge_Video_Effects_Pro_x64.ax + dependencias

[Ver lista completa de archivos →](redistributable-files.md#filtro-ffmpeg-source)

---

### Escenario 2: Procesamiento de video empresarial

**Requisitos**:

- FFMPEG Source + Encoding Filters
- Soporte de instalación silenciosa
- Despliegue basado en MSI
- Despliegue por Política de Grupo

**Enfoque recomendado**:

1. Usar **WiX Toolset** para creación de MSI
2. Empaquetar Visual C++ Redistributable
3. Soportar parámetros de instalación silenciosa
4. Implementar registro (logging) adecuado
5. Crear documentación de despliegue

**Ejemplo**:

```bash
msiexec /i EnterpriseVideoApp.msi /quiet /norestart /l*v install.log
```

[Ver ejemplos de paquete WiX →](installer-integration.md#empaquetado-de-dependencias)

---

### Escenario 3: Solución de cámara virtual

**Requisitos**:

- Virtual Camera SDK
- Instalación de controladores
- Acceso a nivel de sistema

**Enfoque recomendado**:

1. Usar **WiX** o **InstallShield** para soporte de controladores
2. Requerir privilegios de administrador
3. Instalar controladores de cámara virtual
4. Registrar filtros DirectShow
5. Proporcionar instrucciones claras de instalación

**Consideraciones especiales**:

- Los controladores requieren firmas digitales
- Puede necesitar reinicio del sistema
- Advertencias de seguridad mejoradas

[Ver archivos de Virtual Camera SDK →](redistributable-files.md#virtual-camera-sdk)

---

### Escenario 4: Redistribución de SDK de desarrollo

**Requisitos**:

- Incluir filtros con su SDK
- Soportar tanto x86 como x64
- Integración flexible

**Enfoque recomendado**:

1. Proporcionar paquetes separados x86/x64
2. Incluir scripts por lotes de registro
3. Proporcionar documentación para desarrolladores
4. Considerar distribución por paquete NuGet
5. Incluir archivos de cabecera y bibliotecas de tipos

**Estructura del paquete**:

```
YourSDK\
├── bin\
│   ├── x86\
│   │   └── Filters\
│   └── x64\
│       └── Filters\
├── docs\
├── samples\
└── tools\
    └── register_filters.bat
```

---

## Prerrequisitos y dependencias

### Visual C++ Redistributable

**Versión requerida**: Visual C++ 2015-2022 Redistributable

**Enlaces de descarga**:

- x64: <https://aka.ms/vs/17/release/vc_redist.x64.exe>
- x86: <https://aka.ms/vs/17/release/vc_redist.x86.exe>

**Claves de registro de detección**:

```
x64: HKLM\SOFTWARE\Microsoft\VisualStudio\14.0\VC\Runtimes\x64
x86: HKLM\SOFTWARE\Microsoft\VisualStudio\14.0\VC\Runtimes\x86
Value: "Installed" = 1 (DWORD)
```

**Integración de instalador**:

Vea [Empaquetado de dependencias](installer-integration.md#empaquetado-de-dependencias) para ejemplos de WiX, NSIS y otros.

---

### Requisitos .NET

Si su aplicación usa .NET:

- **.NET Framework 4.8** - Para aplicaciones .NET Framework
- **.NET 8.0 Runtime** - Para aplicaciones .NET modernas

**Detección**:

- .NET Framework: Verificar registro `HKLM\SOFTWARE\Microsoft\NET Framework Setup\NDP\v4\Full`
- .NET 8.0: Verificar `dotnet --list-runtimes`

---

### Requisitos de hardware (opcional)

Para características de aceleración por hardware:

| Característica | Requisito |
|----------------|-----------|
| **Codificación NVENC** | GPU NVIDIA (GTX 600+) |
| **QuickSync** | CPU Intel con gráficos integrados |
| **Decodificación DXVA** | GPU compatible con DirectX 11 |

Documente los requisitos de hardware en su instalador o documentación.

---

## Probando despliegues

### Configuración del entorno de prueba

Cree entornos de prueba aislados:

1. **VM Windows 10 limpia** - Probar en instalación fresca
2. **VM Windows 11 limpia** - Probar último SO
3. **Instalación mínima** - Sin Visual Studio o herramientas de desarrollo
4. **Diferentes cuentas de usuario** - Probar usuario estándar vs. admin

### Lista de verificación de pruebas

#### Pruebas de instalación

- [ ] El instalador se ejecuta sin errores
- [ ] Todos los archivos copiados a ubicaciones correctas
- [ ] Filtros registrados exitosamente
- [ ] Accesos directos del menú inicio creados
- [ ] Entradas de registro creadas
- [ ] Prerrequisitos detectados/instalados
- [ ] El usuario puede lanzar la aplicación
- [ ] La aplicación funciona correctamente

#### Pruebas de desinstalación

- [ ] El desinstalador se ejecuta sin errores
- [ ] Todos los archivos eliminados
- [ ] Filtros desregistrados
- [ ] Entradas de registro limpiadas
- [ ] Accesos directos del menú inicio eliminados
- [ ] No quedan archivos huérfanos

#### Pruebas de actualización

- [ ] La actualización desde versión anterior funciona
- [ ] Datos de usuario preservados
- [ ] Configuraciones mantenidas
- [ ] Filtros antiguos reemplazados con nuevas versiones

#### Pruebas de instalación silenciosa

```batch
REM Instalar silenciosamente
MyAppSetup.exe /S

REM Verificar instalación
reg query "HKLM\SOFTWARE\MyApp" /v InstallDir

REM Desinstalar silenciosamente
"%ProgramFiles%\MyApp\Uninstall.exe" /S
```

### Script de prueba automatizada

```powershell
# Script de prueba de despliegue PowerShell
param(
    [string]$InstallerPath,
    [string]$FilterCLSID
)

Write-Host "Testing installation..." -ForegroundColor Cyan

# Instalar
Start-Process $InstallerPath -ArgumentList "/S" -Wait

# Verificar registro de filtro
$regPath = "HKLM:\SOFTWARE\Classes\CLSID\$FilterCLSID"
if (Test-Path $regPath) {
    Write-Host "✓ Filter registered" -ForegroundColor Green
} else {
    Write-Host "✗ Filter NOT registered" -ForegroundColor Red
    Exit 1
}

# Probar con GraphEdit
$graphEdit = "C:\Program Files (x86)\Windows Kits\10\bin\*\x64\graphedt.exe"
if (Test-Path $graphEdit) {
    Write-Host "✓ Testing with GraphEdit..." -ForegroundColor Cyan
    # Agregar automatización de GraphEdit aquí
}

# Desinstalar
$uninstaller = Get-ChildItem "C:\Program Files\MyApp\Uninstall.exe" -ErrorAction SilentlyContinue
if ($uninstaller) {
    Start-Process $uninstaller.FullName -ArgumentList "/S" -Wait
    Write-Host "✓ Uninstall completed" -ForegroundColor Green
}

# Verificar limpieza
if (Test-Path $regPath) {
    Write-Host "✗ Filter still registered after uninstall" -ForegroundColor Red
    Exit 1
} else {
    Write-Host "✓ Filter unregistered successfully" -ForegroundColor Green
}

Write-Host "All tests passed!" -ForegroundColor Green
```

---

## Consideraciones de arquitectura

### Despliegue x86 vs x64

**Aplicaciones x64**:

- Usar solo filtros x64
- Instalar en `C:\Program Files\YourApp`
- Registrar en vista de registro de 64-bits

**Aplicaciones x86**:

- Usar solo filtros x86
- Instalar en `C:\Program Files (x86)\YourApp`
- Registrar en vista de registro de 32-bits (regsvr32 maneja automáticamente)

**Aplicaciones mixtas**:

- Incluir filtros tanto x86 como x64
- Subdirectorios separados: `Filters\x86` y `Filters\x64`
- Registro condicional basado en arquitectura del proceso

### Consideraciones de registro

**Vistas de registro de Windows 64-bits**:

```
HKLM\SOFTWARE\Classes\CLSID\{GUID}           ← vista 64-bits
HKLM\SOFTWARE\Wow6432Node\Classes\CLSID\{GUID} ← vista 32-bits
```

**Importante**: regsvr32 usa automáticamente la vista de registro correcta:

- `C:\Windows\System32\regsvr32.exe` → registro 64-bits
- `C:\Windows\SysWOW64\regsvr32.exe` → registro 32-bits

---

## Consideraciones de seguridad

### Firma de código

**Recomendado**: Firmar todos los ejecutables e instaladores con certificado Authenticode.

```batch
REM Firmar instalador con certificado
signtool sign /f MyCert.pfx /p password /t https://timestamp.digicert.com MyAppSetup.exe
```

**Beneficios**:

- Elimina advertencias de SmartScreen
- Establece confianza con los usuarios
- Requerido para controladores en modo kernel (Virtual Camera)

### Requisitos de permisos

**El registro de filtros requiere**:

- Privilegios de administrador
- Acceso de escritura al registro HKLM
- Acceso de escritura a System32 (si se registra allí)

**Mejores prácticas**:

- Siempre solicitar elevación en manifiesto del instalador
- Verificar privilegios antes del registro
- Proporcionar mensajes de error claros para problemas de permisos

```xml
<!-- Manifiesto de instalador requiriendo elevación -->
<requestedExecutionLevel level="requireAdministrator" />
```

---

## Solución de problemas comunes

### Problema: Falla el registro de filtro

**Síntomas**: regsvr32 devuelve error, filtro no está en registro

**Posibles causas**:

1. Dependencias faltantes (Visual C++ Runtime, DLLs)
2. Privilegios insuficientes
3. Archivo de filtro corrupto
4. Desajuste de arquitectura

**Soluciones**:

1. Usar Dependency Walker para verificar dependencias
2. Ejecutar instalador como administrador
3. Verificar integridad de archivo (checksums)
4. Asegurar que app x86 use filtro x86, app x64 use filtro x64

[Ver solución de problemas completa →](filter-registration.md#solucion-de-problemas)

---

### Problema: La aplicación no puede encontrar el filtro

**Síntomas**: La aplicación falla al crear gráfico de filtros, CLSID no encontrado

**Posibles causas**:

1. Filtro no registrado
2. CLSID incorrecto usado
3. App de 32-bits buscando filtro de 64-bits

**Soluciones**:

```cpp
// Verificar registro de filtro programáticamente
HRESULT hr = CoCreateInstance(CLSID_FFMPEGSource, NULL, CLSCTX_INPROC_SERVER,
                               IID_IBaseFilter, (void**)&pFilter);
if (hr == REGDB_E_CLASSNOTREG) {
    // Filtro no registrado - preguntar al usuario
}
```

---

### Problema: La instalación silenciosa se cuelga

**Síntomas**: El instalador deja de responder durante instalación silenciosa

**Posibles causas**:

1. Esperando entrada del usuario
2. Reinicio requerido
3. Instalación de prerrequisito solicitando confirmación

**Soluciones**:

```bash
# Agregar parámetro /norestart
msiexec /i MyApp.msi /quiet /norestart

# NSIS: Verificar modo silencioso en script
${IfSilent}
  # Saltar interacciones UI
${EndIf}
```

---

### Problema: La desinstalación deja archivos

**Síntomas**: El directorio de la aplicación todavía existe después de desinstalar

**Posibles causas**:

1. Archivos creados después de la instalación no rastreados
2. Identificadores de archivo abiertos previniendo eliminación
3. Acción personalizada de desinstalación no ejecutándose

**Soluciones**:

- Usar tabla RemoveFile de Windows Installer para archivos dinámicos
- Implementar limpieza de archivos en acción personalizada de desinstalación
- Asegurar que la aplicación no esté ejecutándose durante desinstalación

---

## Resumen de mejores prácticas

### HACER

✅ **Siempre** requerir privilegios de administrador para instalación
✅ **Siempre** empaquetar o verificar Visual C++ Redistributable
✅ **Siempre** probar en máquinas limpias antes del lanzamiento
✅ **Siempre** implementar desinstalación adecuada
✅ **Siempre** registrar pasos de instalación para solución de problemas
✅ **Siempre** verificar registro de filtros después de instalar
✅ **Hacer** soporte de instalación silenciosa para despliegues empresariales
✅ **Hacer** firmar instaladores con certificado Authenticode
✅ **Hacer** proporcionar mensajes de error claros
✅ **Hacer** documentar requisitos del sistema

### NO HACER

❌ **Nunca** registrar filtros en directorio System32
❌ **Nunca** sobrescribir archivos más nuevos con versiones más antiguas
❌ **Nunca** fallar instalación si falla registro (advertir en su lugar)
❌ **Nunca** dejar entradas de registro después de desinstalar
❌ **Nunca** requerir que el usuario registre filtros manualmente
❌ **No** saltar verificaciones de prerrequisitos
❌ **No** usar rutas codificadas
❌ **No** olvidar probar escenarios de actualización
❌ **No** ignorar valores de retorno HRESULT
❌ **No** desplegar compilaciones de depuración a producción

---

## Lista de verificación de despliegue

Use esta lista de verificación antes de lanzar su instalador:

### Prelanzamiento

- [ ] Todos los archivos redistribuibles identificados
- [ ] Arquitectura correcta (x86/x64) seleccionada
- [ ] Dependencias documentadas
- [ ] Instalador creado y probado
- [ ] Instalación silenciosa probada
- [ ] Desinstalación probada completamente
- [ ] Firma de código completada
- [ ] Guía de instalación escrita
- [ ] Requisitos del sistema documentados

### Pruebas

- [ ] Probado en Windows 10 (21H2 o posterior)
- [ ] Probado en Windows 11
- [ ] Probado en VM limpia sin herramientas de desarrollo
- [ ] Probado con cuenta de usuario estándar
- [ ] Probado actualización desde versión anterior
- [ ] Probado limpieza de desinstalación
- [ ] Probado instalación silenciosa
- [ ] Verificado registro de filtros
- [ ] Probada funcionalidad de aplicación

### Documentación

- [ ] Instrucciones de instalación escritas
- [ ] Instrucciones de desinstalación proporcionadas
- [ ] Sección de solución de problemas incluida
- [ ] Requisitos del sistema listados
- [ ] Información de contacto de soporte proporcionada

---

## Recursos adicionales

### Documentación

- [Guía de registro de filtros](filter-registration.md) - Referencia completa de registro
- [Archivos redistribuibles](redistributable-files.md) - Todos los archivos SDK listados
- [Integración con instaladores](installer-integration.md) - Ejemplos WiX, NSIS, InstallShield

### Recursos externos

- [Registro DirectShow (Microsoft)](https://learn.microsoft.com/en-us/windows/win32/directshow/how-to-register-directshow-filters)
- [Mejores prácticas de Windows Installer](https://learn.microsoft.com/en-us/windows/win32/msi/windows-installer-best-practices)
- [WiX Toolset](https://www.firegiant.com/wixtoolset/)
- [NSIS](https://nsis.sourceforge.io/Main_Page)
- [Inno Setup](https://jrsoftware.org/isinfo.php)

### Herramientas

- **GraphEdit** - Pruebas de filtros (Windows SDK)
- **GraphStudioNext** - Pruebas de filtros avanzadas
- **Dependency Walker** - Análisis de dependencias DLL
- **Process Monitor** - Solución de problemas de instalación
- **Editor del Registro** - Verificación de registro

---

## Soporte

Para asistencia de despliegue:

1. Revise la sección [Solución de problemas](#solucion-de-problemas-comunes)
2. Revise [Registro de filtros](filter-registration.md#solucion-de-problemas)
3. Contacte soporte VisioForge: <support@visioforge.com>
4. Visite: <https://www.visioforge.com/>
