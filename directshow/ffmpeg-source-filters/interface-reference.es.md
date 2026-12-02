---
title: IFFmpegSourceSettings - API filtro FFMPEG DirectShow
description: Interfaz IFFmpegSourceSettings con aceleración por hardware, modos de buffering, opciones FFmpeg personalizadas y callbacks para DirectShow.
tags:
  - DirectShow
  - C++
  - Windows
  - Streaming
  - Decoding
  - RTSP
  - C#
primary_api_classes:
  - IFFmpegSourceSettings
  - IFileSourceFilter
  - IFFMPEGSourceSettings

---

# Referencia de Interfaz IFFMPEGSourceSettings

## Descripción General

La interfaz `IFFMPEGSourceSettings` proporciona opciones de configuración avanzadas para el filtro DirectShow FFMPEG Source. Esta interfaz permite a los desarrolladores controlar la aceleración por hardware, el comportamiento del buffering, opciones FFmpeg personalizadas y varios callbacks para la reproducción de medios.

> Los headers .NET / C++ / Delphi escriben esta interfaz como `IFFMPEGSourceSettings` (todo en mayúsculas `FFMPEG`). Las rutas heredadas de archivos `IFFmpegSourceSettings.h` / `.cs` mantienen el nombre histórico de archivo en mayúsculas/minúsculas mixtas — pero el símbolo expuesto por los tres lenguajes es la forma toda en mayúsculas. Los dos son identificadores equivalentes en C#; esta página usa la forma toda en mayúsculas de manera consistente con examples.md / index.md.

## Definición de Interfaz

- **Nombre de Interfaz**: `IFFMPEGSourceSettings`
- **CLSID del Filtro al que consulta**: `{C5255DE3-50A7-4714-B763-D99E96E4CD52}` (el filtro FFMPEG Source — el IID de la interfaz es `{1974D893-83E4-4F89-9908-795C524CC17E}`).
- **Hereda De**: `IUnknown`

### Archivos de Definición de Interfaz

Las definiciones completas de interfaz están disponibles en GitHub:

- **C# (.NET)**: [IFFmpegSourceSettings.cs](https://github.com/visioforge/directshow-samples/blob/main/Interfaces/dotnet/IFFmpegSourceSettings.cs)
- **Header C++**: [IFFmpegSourceSettings.h](https://github.com/visioforge/directshow-samples/blob/main/Interfaces/cpp/FFMPEG%20Source/IFFmpegSourceSettings.h)
- **Delphi**: [VCFiltersAPI.pas](https://github.com/visioforge/directshow-samples/blob/main/Interfaces/delphi/VCFiltersAPI.pas) (buscar `IFFMPEGSourceSettings`)

Todas las definiciones de interfaz incluyen:

- Firmas de métodos completas con atributos de marshalling apropiados
- Definiciones de delegados de callback
- Tipos de enumeración (modos de buffering, tipos de medios)
- Documentación de uso y ejemplos

## Referencia de Métodos

### Aceleración por Hardware

#### GetHWAccelerationEnabled

Obtiene el estado actual de aceleración por hardware.

**Sintaxis (C++)**:

```cpp
BOOL GetHWAccelerationEnabled();
```

**Sintaxis (C#)**:

```csharp
[PreserveSig]
bool GetHWAccelerationEnabled();
```

**Retorna**: `TRUE` si la aceleración por hardware está habilitada, `FALSE` en caso contrario.

**Predeterminado**: `TRUE`

---
#### SetHWAccelerationEnabled
Habilita o deshabilita la aceleración de decodificación de video por hardware.
**Sintaxis (C++)**:
```cpp
HRESULT SetHWAccelerationEnabled(BOOL enabled);
```
**Sintaxis (C#)**:
```csharp
[PreserveSig]
int SetHWAccelerationEnabled([MarshalAs(UnmanagedType.Bool)] bool enabled);
```
**Parámetros**:
- `enabled`: Establezca a `TRUE` para habilitar aceleración por hardware, `FALSE` para deshabilitar.
**Retorna**: `S_OK` (0) en éxito, código de error en caso contrario.
**Notas de Uso**:
- Debe llamarse **antes** de conectar filtros de video downstream
- Cuando está habilitado, el filtro intenta usar decodificación por hardware (DXVA, NVDEC, QuickSync, etc.)
- Retrocede a decodificación por software si la aceleración por hardware no está disponible
- Un filtro sin licencia (versión de prueba) siempre decodifica por software: active la licencia antes de conectar el filtro
- La aceleración por hardware mejora significativamente el rendimiento para códecs H.264, H.265, VP9 y AV1
**Ejemplo (C++)**:
```cpp
IFFmpegSourceSettings* pSettings = nullptr;
pFilter->QueryInterface(IID_IFFmpegSourceSettings, (void**)&pSettings);
// Habilitar aceleración por hardware
pSettings->SetHWAccelerationEnabled(TRUE);
pSettings->Release();
```
**Ejemplo (C#)**:
```csharp
var settings = filter as IFFmpegSourceSettings;
if (settings != null)
{
    // Habilitar aceleración por hardware
    settings.SetHWAccelerationEnabled(true);
}
```
---

### Configuración de Timeout de Carga

#### GetLoadTimeOut

Obtiene el valor actual del timeout de carga de fuente.

**Sintaxis (C++)**:

```cpp
DWORD GetLoadTimeOut();
```

**Sintaxis (C#)**:

```csharp
[PreserveSig]
uint GetLoadTimeOut();
```

**Retorna**: Valor de timeout en milisegundos.

**Predeterminado**: `15000` (15 segundos)

---
#### SetLoadTimeOut
Establece la duración del timeout para operaciones de carga de fuente.
**Sintaxis (C++)**:
```cpp
HRESULT SetLoadTimeOut(DWORD milliseconds);
```
**Sintaxis (C#)**:
```csharp
[PreserveSig]
int SetLoadTimeOut(uint milliseconds);
```
**Parámetros**:
- `milliseconds`: Duración del timeout en milisegundos.
**Retorna**: `S_OK` (0) en éxito.
**Notas de Uso**:
- Debe llamarse **antes** de cargar el archivo/URL fuente
- Particularmente importante para streams de red que pueden tener tiempos de conexión lentos
- Establezca valores más altos para conexiones de red lentas o archivos grandes
- Establezca valores más bajos para fallar rápidamente en fuentes inalcanzables
- Para URLs `rtsp://` también limita el stream: la conexión y cada lectura de red esperan como máximo la mitad del valor, así que una cámara que deja de enviar termina el stream tras aproximadamente este tiempo. `SetCustomOption("timeout", ...)` reemplaza la espera por lectura (microsegundos); `"0"` espera indefinidamente
**Ejemplo (C++)**:
```cpp
// Establecer timeout de 30 segundos para streams de red
pSettings->SetLoadTimeOut(30000);
// Cargar stream RTSP
IFileSourceFilter* pFileSource = nullptr;
pFilter->QueryInterface(IID_IFileSourceFilter, (void**)&pFileSource);
pFileSource->Load(L"rtsp://example.com/stream", nullptr);
```
---

### Configuración de Buffering

#### GetBufferingMode

Obtiene el modo de buffering actual.

**Sintaxis (C++)**:

```cpp
FFMPEG_SOURCE_BUFFERING_MODE GetBufferingMode();
```

**Sintaxis (C#)**:

```csharp
[PreserveSig]
FFMPEG_SOURCE_BUFFERING_MODE GetBufferingMode();
```

**Retorna**: Modo de buffering actual (ver enumeración abajo).

**Predeterminado**: `FFMPEG_SOURCE_BUFFERING_MODE_AUTO`

---
#### SetBufferingMode
Establece el modo de buffering para fuentes en vivo.
**Sintaxis (C++)**:
```cpp
HRESULT SetBufferingMode(FFMPEG_SOURCE_BUFFERING_MODE mode);
```
**Sintaxis (C#)**:
```csharp
[PreserveSig]
int SetBufferingMode(FFMPEG_SOURCE_BUFFERING_MODE mode);
```
**Parámetros**:
- `mode`: Modo de buffering a usar.
**Retorna**: `S_OK` (0) en éxito.
**Notas de Uso**:
- Debe llamarse **antes** de cargar la fuente
- Afecta latencia y estabilidad para streams en vivo
**Modos de Buffering**:
| Modo | Valor | Descripción | Caso de Uso |
|------|-------|-------------|-------------|
| `FFMPEG_SOURCE_BUFFERING_MODE_AUTO` | 0 | Detectar automáticamente si se necesita buffering | Predeterminado - recomendado para la mayoría de escenarios |
| `FFMPEG_SOURCE_BUFFERING_MODE_ON` | 1 | Forzar buffering habilitado | Usar para streams de red inestables |
| `FFMPEG_SOURCE_BUFFERING_MODE_OFF` | 2 | Forzar buffering deshabilitado | Usar para streams en vivo de baja latencia |
**Ejemplo (C++)**:
```cpp
// Deshabilitar buffering para stream RTSP de baja latencia
pSettings->SetBufferingMode(FFMPEG_SOURCE_BUFFERING_MODE_OFF);
pSettings->SetLoadTimeOut(5000); // timeout de 5 segundos
```
**Ejemplo (C#)**:
```csharp
// Habilitar buffering para red inestable
settings.SetBufferingMode(FFMPEG_SOURCE_BUFFERING_MODE.ON);
```
---

### Opciones FFmpeg Personalizadas

#### SetCustomOption

Establece una opción FFmpeg personalizada para el demuxer o decodificador.

**Sintaxis (C++)**:

```cpp
HRESULT SetCustomOption(LPSTR name, LPSTR value);
```

**Sintaxis (C#)**:

```csharp
[PreserveSig]
int SetCustomOption([MarshalAs(UnmanagedType.LPStr)] string name,
                     [MarshalAs(UnmanagedType.LPStr)] string value);
```

**Parámetros**:

- `name`: Nombre de la opción (cadena ASCII).
- `value`: Valor de la opción (cadena ASCII).

**Retorna**: `S_OK` (0) en éxito.

**Notas de Uso**:

- Debe llamarse **antes** de cargar la fuente
- Acepta opciones de formato, demultiplexor y protocolo de FFmpeg (AVFormatContext, las del demultiplexor y las del protocolo) por su nombre exacto, que distingue mayúsculas y minúsculas; las opciones del decodificador (AVCodecContext), como `threads` o `flags`, no están entre ellas
- Las opciones se pasan directamente a las bibliotecas FFmpeg
- **Una opción que la entrada abierta no acepta hace fallar `Load`** con `0x80040A07` (`FFMPEG_SOURCE_E_OPTION`); la información de error COM (`GetErrorInfo`) nombra cada una de esas opciones. También cuenta una opción de otro protocolo: `rtsp_transport` hace fallar una fuente `http://`. Hasta la versión de diciembre de 2026 esas opciones se ignoraban sin aviso
- Un nombre que solo difiere en mayúsculas y minúsculas de otra opción establecida, o de una que el propio filtro establece (`timeout` en una fuente `rtsp://`), hace fallar `Load` de la misma manera, antes de abrir nada; la información de error nombra ambas grafías

**Opciones Comunes**:

| Opción | Valor | Descripción |
|--------|-------|-------------|
| `rtsp_transport` | `tcp` o `udp` | Forzar protocolo de transporte RTSP |
| `timeout` | Microsegundos | Timeout de red para protocolos |
| `buffer_size` | Bytes | Tamaño del búfer del socket (RTSP, UDP) |
| `analyzeduration` | Microsegundos | Duración para analizar stream |
| `probesize` | Bytes | Tamaño de datos a sondear |
| `fflags` | `nobuffer` | Deshabilitar buffering |

**Ejemplo (C++)**:

```cpp
// Configurar RTSP para usar transporte TCP
pSettings->SetCustomOption("rtsp_transport", "tcp");

// Establecer timeout de red a 5 segundos
pSettings->SetCustomOption("timeout", "5000000"); // 5 segundos en microsegundos

// Aumentar tamaño de sondeo para mejor detección de formato
pSettings->SetCustomOption("probesize", "10000000"); // 10MB
```

**Ejemplo (C#)**:

```csharp
// Configuración de baja latencia
settings.SetCustomOption("fflags", "nobuffer");
settings.SetCustomOption("probesize", "32");
```

---
#### ClearCustomOptions
Limpia todas las opciones personalizadas establecidas previamente.
**Sintaxis (C++)**:
```cpp
HRESULT ClearCustomOptions();
```
**Sintaxis (C#)**:
```csharp
[PreserveSig]
int ClearCustomOptions();
```
**Retorna**: `S_OK` (0) en éxito.
**Notas de Uso**:
- Debe llamarse **antes** de cargar la fuente
- Restablece todas las opciones personalizadas a los valores predeterminados de FFmpeg
**Ejemplo (C++)**:
```cpp
pSettings->ClearCustomOptions();
```
---

### Configuración de Callbacks

#### SetDataCallback

Establece una función de callback para recibir datos de video/audio decodificados.

**Sintaxis (C++)**:

```cpp
HRESULT SetDataCallback(FFMPEGDataCallbackDelegate callback);
```

**Sintaxis (C#)**:

```csharp
[PreserveSig]
int SetDataCallback([MarshalAs(UnmanagedType.FunctionPtr)] FFMPEGDataCallbackDelegate callback);
```

**Parámetros**:

- `callback`: Puntero a función de callback.

**Retorna**: `S_OK` (0) en éxito.

**Firma del Callback (C++)**:

```cpp
typedef HRESULT(_stdcall* FFMPEGDataCallbackDelegate) (
    BYTE* buffer,        // Puntero al buffer de datos
    int bufferLen,       // Longitud del buffer en bytes
    int dataType,        // 0 = video, 1 = audio
    LONGLONG startTime,  // Marca de tiempo de inicio (unidades de 100 nanosegundos)
    LONGLONG stopTime    // Marca de tiempo de fin (unidades de 100 nanosegundos)
);
```

**Notas de Uso**:

- El callback se invoca para cada frame/muestra de audio decodificado
- Se llama desde el hilo de streaming del filtro - mantener el procesamiento mínimo
- Los datos del buffer son válidos solo durante la ejecución del callback
- Retornar `S_OK` del callback para continuar el procesamiento

**Ejemplo (C++)**:

```cpp
HRESULT __stdcall DataCallback(BYTE* buffer, int bufferLen, int dataType,
                                LONGLONG startTime, LONGLONG stopTime)
{
    if (dataType == 0) // Video
    {
        // Procesar frame de video
        ProcessVideoFrame(buffer, bufferLen, startTime);
    }
    else // Audio
    {
        // Procesar datos de audio
        ProcessAudioData(buffer, bufferLen);
    }
    return S_OK;
}

// Establecer callback
pSettings->SetDataCallback(&DataCallback);
```

---
#### SetTimestampCallback
Establece una función de callback para recibir información de marcas de tiempo.
**Sintaxis (C++)**:
```cpp
HRESULT SetTimestampCallback(FFMPEGTimestampCallbackDelegate callback);
```
**Sintaxis (C#)**:
```csharp
[PreserveSig]
int SetTimestampCallback([MarshalAs(UnmanagedType.FunctionPtr)] FFMPEGTimestampCallbackDelegate callback);
```
**Parámetros**:
- `callback`: Puntero a función de callback.
**Retorna**: `S_OK` (0) en éxito.
**Firma del Callback (C++)**:
```cpp
typedef HRESULT(_stdcall* FFMPEGTimestampCallbackDelegate) (
    int mediaType,              // 0 = video, 1 = audio
    __int64 demuxerStartTime,   // Tiempo de inicio del demuxer
    __int64 streamStartTime,    // Tiempo de inicio del stream
    __int64 timestamp           // Marca de tiempo actual
);
```
**Notas de Uso**:
- Útil para análisis de marcas de tiempo y depuración de sincronización
- Se llama para cada frame/muestra decodificada
---

### Control de Audio
#### SetAudioEnabled
Habilita o deshabilita el procesamiento de stream de audio.
**Sintaxis (C++)**:
```cpp
HRESULT SetAudioEnabled(BOOL enabled);
```
**Sintaxis (C#)**:
```csharp
[PreserveSig]
int SetAudioEnabled([MarshalAs(UnmanagedType.Bool)] bool enabled);
```
**Parámetros**:
- `enabled`: Establezca a `TRUE` para habilitar audio, `FALSE` para deshabilitar.
**Retorna**: `S_OK` (0) en éxito.
**Notas de Uso**:
- Debe llamarse **antes** de cargar la fuente
- Cuando está deshabilitado, los streams de audio no se decodifican (ahorra CPU/memoria)
- Útil para aplicaciones solo video

**Ejemplo (C++)**:

```cpp
// Deshabilitar audio para procesamiento solo de video
pSettings->SetAudioEnabled(FALSE);
```

## IFFmpegSourceSettings3: modo divisor (splitter)

`IFFmpegSourceSettings3` (IID `{7AF7B95C-681A-46B1-82CB-39D2FFA240F9}`) convierte el filtro en un divisor: sus pines de vídeo y audio entregan los flujos comprimidos en lugar de fotogramas decodificados, para el VisioForge FFMPEG Video Decoder y el FFMPEG Audio Decoder. Así un archivo se reproduce sin un divisor de terceros, también en aplicaciones Windows ARM64.

```cpp
MIDL_INTERFACE("7AF7B95C-681A-46B1-82CB-39D2FFA240F9")
IFFmpegSourceSettings3 : IUnknown
{
    STDMETHOD(SetSplitterMode)(BOOL enabled) = 0;
    STDMETHOD_(BOOL, GetSplitterMode)() = 0;
};

// En un único .cpp, incluya antes <initguid.h>: en otro lugar DEFINE_GUID solo declara el GUID.
// {934BBFAE-DE28-46C9-A2EC-85C84A1992BA}
DEFINE_GUID(CLSID_FFmpegVideoDecoderFilter,
    0x934bbfae, 0xde28, 0x46c9, 0xa2, 0xec, 0x85, 0xc8, 0x4a, 0x19, 0x92, 0xba);

// {628842F2-F2E5-4D3F-8FA8-88C8B7C3CBAE}
DEFINE_GUID(CLSID_FFmpegAudioDecoderFilter,
    0x628842f2, 0xf2e5, 0x4d3f, 0x8f, 0xa8, 0x88, 0xc8, 0xb7, 0xc3, 0xcb, 0xae);

// Un pin por cada flujo de audio: una clase COM para CoCreateInstance, no un filtro registrado.
// {5DC3E475-0B71-42AF-A49E-CFDE05F1278A}
DEFINE_GUID(CLSID_FFmpegSourceAllAudio,
    0x5dc3e475, 0x0b71, 0x42af, 0xa4, 0x9e, 0xcf, 0xde, 0x05, 0xf1, 0x27, 0x8a);

// 0x80040A06
#define FFMPEG_SOURCE_E_SPLITTER_TRIAL MAKE_HRESULT(SEVERITY_ERROR, FACILITY_ITF, 0x0A06)
```

Los archivos de definición enlazados arriba aún no contienen estas declaraciones; cópielas de esta página.

- `SetSplitterMode(TRUE)` se aplica en el siguiente `Load`. El filtro debe estar detenido; si no, devuelve `VFW_E_NOT_STOPPED`. El valor predeterminado es `FALSE`: el filtro decodifica.
- `GetSplitterMode` devuelve el ajuste para el siguiente `Load`, no el modo de los pines ya creados.
- Un flujo que no puede describirse como tipo de medio DirectShow (su códec no tiene ninguno, se desconocen su tamaño de imagen, velocidad de fotogramas, frecuencia de muestreo o canales, o una propiedad como la profundidad de bits LPCM no es compatible) no recibe pin. Si ningún flujo de vídeo o audio recibe pin, `Load` devuelve `VFW_E_UNSUPPORTED_STREAM`. Con `CLSID_FFmpegSourceAllAudio`, un flujo de audio sin tipo de medio hace fallar `Load`.
- Un archivo o URL sin duración (una fuente en directo) se rechaza: `Load` devuelve `VFW_E_UNSUPPORTED_STREAM`.
- Los pines de paquetes entregan los flujos de vídeo y audio predeterminados del archivo (con `CLSID_FFmpegSourceAllAudio`, todos los flujos de audio). Un archivo con subtítulos recibe además el pin `Subtitle` decodificado habitual. No es posible cambiar de flujo: `IAMStreamSelect::Enable` devuelve `E_NOTIMPL` en modo divisor.
- H.264 de contenedores que guardan `avcC` (MP4, MOV, Matroska, FLV) es `AVC1` en un `MPEG2VIDEOINFO`, como lo tipa LAV Splitter: unidades NAL con prefijo de longitud, el tamaño de ese prefijo en `dwFlags` y los conjuntos de parámetros en el encabezado de secuencia. HEVC de contenedores que guardan `hvcC` conserva sus unidades NAL con prefijo de longitud y esos extradata en un `VIDEOINFOHEADER2`, que otros decodificadores pueden no aceptar. Use los decodificadores VisioForge FFMPEG.
- Los decodificadores VisioForge FFMPEG están registrados con `MERIT_DO_NOT_USE`: `IGraphBuilder::Render` y `Connect` no los añaden al grafo. Créelos con `CoCreateInstance` y añádalos con `AddFilter`; después `IGraphBuilder::Connect`, `ConnectDirect` o `IPin::Connect` conectan los pines a ellos.
- Sin licencia, los pines solo se conectan a los decodificadores VisioForge FFMPEG y a VisioForge Encryptor v8 y v9. `IPin::Connect` o `IFilterGraph::ConnectDirect` a otro filtro que acepta el tipo de medio falla con `FFMPEG_SOURCE_E_SPLITTER_TRIAL`; `IGraphBuilder::Connect` y `Render` devuelven su propio error.

**Ejemplo (C++)**:

```cpp
CComQIPtr<IFFmpegSourceSettings3> pSplitter(pFilter);
if (!pSplitter)
    return; // un FFMPEG Source anterior sin modo divisor
if (FAILED(pSplitter->SetSplitterMode(TRUE)))
    return; // VFW_E_NOT_STOPPED: detenga primero el grafo
if (FAILED(pFileSource->Load(L"C:\\Videos\\movie.mp4", nullptr)))
    return; // por ejemplo VFW_E_UNSUPPORTED_STREAM: una fuente en directo, o ningún flujo con tipo de medio
// Cree los decodificadores con CoCreateInstance(CLSID_FFmpegVideoDecoderFilter, ...) y
// CoCreateInstance(CLSID_FFmpegAudioDecoderFilter, ...), añádalos al grafo y
// conecte a ellos los pines "Video" y "Audio".
```

## Interfaces Relacionadas
- **IFileSourceFilter** - Interfaz DirectShow estándar para cargar archivos/URLs
- **IAMStreamSelect** - Seleccionar entre múltiples streams de audio/video
- **IMediaSeeking** - Buscar posiciones específicas en los medios
- **IAMStreamConfig** - Configurar formato de video/audio
## Ver También
### Documentación
- [Descripción del Filtro FFMPEG Source](index.md) - Descripción del producto y características
- [Ejemplos de Código](examples.md) - Muestras de código funcionales completas
### Definiciones de Interfaz
- [Interfaz C# (.NET)](https://github.com/visioforge/directshow-samples/blob/main/Interfaces/dotnet/IFFmpegSourceSettings.cs) - Definición completa de interfaz .NET
- [Header de Interfaz C++](https://github.com/visioforge/directshow-samples/blob/main/Interfaces/cpp/FFMPEG%20Source/IFFmpegSourceSettings.h) - Archivo header C++
- [Interfaz Delphi](https://github.com/visioforge/directshow-samples/blob/main/Interfaces/delphi/VCFiltersAPI.pas) - Definición de interfaz Delphi
### Muestras Funcionales
- [Repositorio de Muestras GitHub](https://github.com/visioforge/directshow-samples) - Ejemplos funcionales completos para todas las plataformas
### Recursos Externos
- [Documentación FFmpeg](https://ffmpeg.org/documentation.html) - Documentación de bibliotecas FFmpeg
- [SDK DirectShow](https://learn.microsoft.com/en-us/windows/win32/DirectShow/directshow) - Documentación Microsoft DirectShow