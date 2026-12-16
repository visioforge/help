---
title: Video Fingerprinting SDK - Detectar y comparar contenido
description: Detecte contenido pirata, encuentre duplicados y compare videos transformados con el Video Fingerprinting SDK de VisioForge para .NET y C++.
tags:
  - Video Fingerprinting SDK
  - .NET
  - C++
  - Windows
  - macOS
  - Linux
  - Fingerprinting

order: 17
sidebar_label: Video Fingerprinting SDK
---

# Video Fingerprinting SDK

## ¿Qué es la huella digital de video?

Nuestra tecnología de huella digital de video de vanguardia crea firmas digitales únicas del contenido de video analizando múltiples dimensiones de datos visuales. El sistema emplea algoritmos sofisticados que se enfocan en:

- **Análisis de escenas** - Detectando transiciones, cortes y composición
- **Reconocimiento de objetos** - Identificando y rastreando elementos visuales clave
- **Detección de movimiento** - Analizando patrones de movimiento y trayectorias
- **Distribución de color** - Mapeando paletas visuales y variaciones tonales
- **Patrones temporales** - Examinando cómo los elementos visuales cambian con el tiempo

Estos elementos se combinan para formar una huella distintiva que identifica únicamente cada video en su base de datos.

## Capacidades y beneficios clave

El SDK puede hacer coincidir videos con precisión a pesar de transformaciones significativas, incluyendo:

- Cambios en resolución (desde SD hasta 4K y más)
- Variaciones en bitrate y calidad de codificación
- Diferentes técnicas de compresión
- Conversión entre formatos de archivo (MP4, AVI, MOV, etc.)
- Coincidencia de contenido parcial (identificando segmentos)
- Videos incrustados dentro de otro contenido
- Presencia de superposiciones, marcas de agua o subtítulos

Esta robustez hace que la tecnología sea ideal para verificación de contenido, protección de derechos de autor y aplicaciones de monitoreo de medios.

## Soporte de plataformas e integración

El SDK ofrece compatibilidad multiplataforma con:

- **Windows** - Soporte completo para Windows 10/11 y entornos de servidor
- **Linux** - Compatible con las principales distribuciones
- **macOS** - Soporte completo para versiones recientes

Los desarrolladores pueden integrar usando múltiples lenguajes de programación:

- [C# y .NET](#documentacion-del-sdk-net) - Código administrado con características ricas
- [C++](#documentacion-del-sdk-c) - Rendimiento y control nativos
- VB.NET - Compatibilidad completa con .NET
- Delphi - Vía interoperabilidad COM
- Otros lenguajes vía bindings

Lea más sobre el SDK en la [página del producto](https://www.visioforge.com/video-fingerprinting-sdk).

## Aplicaciones de ejemplo

Proporcionamos dos potentes aplicaciones de ejemplo construidas con nuestro SDK:

### Herramienta de monitoreo de medios

Una aplicación Windows diseñada para detectar anuncios y segmentos de contenido específicos en transmisiones de video grabadas o en vivo. Ideal para:

- Monitoreo de canales de TV y DVB
- Seguimiento de anuncios publicitarios
- Verificación de cumplimiento de transmisión
- Análisis de contenido para compañías de medios

### Buscador de videos duplicados

Una herramienta Windows especializada para identificar contenido de video duplicado en grandes colecciones. La aplicación puede detectar coincidencias incluso cuando los videos tienen:

- Diferentes resoluciones y relaciones de aspecto
- Bitrates y niveles de calidad variados
- Diferentes formatos de archivo y codecs
- Marcas de agua o subtítulos agregados
- Ediciones menores o recortes

## Elija su SDK

### Documentación del SDK .NET

El SDK .NET proporciona una solución de código administrado con características ricas y desarrollo rápido:

- [Comenzando con .NET](dotnet/getting-started.md) - Instalación y configuración completas
- [Referencia de API .NET](dotnet/api.md) - Documentación completa de API administrada
- [Integración de Base de Datos](dotnet/database-integration.md) - Soporte integrado de MongoDB
- [Buscar resubidas](dotnet/reupload-detection.md) - Indexe sus títulos y escanee subidas en busca de coincidencias en C#
- [Aplicaciones de Ejemplo](dotnet/samples/index.md) - Herramientas GUI y CLI

### Documentación del SDK C++

El SDK C++ ofrece rendimiento nativo y control detallado:

- [Comenzando con C++](cpp/getting-started.md) - Guías de configuración específicas de plataforma
- [Referencia de API C++](cpp/api.md) - Documentación de API nativa
- [Descripción General del SDK C++](cpp/index.md) - Características y capacidades

### Conceptos principales (ambos SDKs)

- [Requisitos del Sistema](system-requirements.md) - Requisitos de plataforma y hardware para ambos SDKs
- [Entendiendo la Huella Digital de Video](understanding-video-fingerprinting.md) - Cómo funciona la tecnología
- [Tipos de Huella Digital Explicados](fingerprint-types.md) - Huellas de Comparación vs Búsqueda (aplica tanto a .NET como a C++)

## Comparación de SDKs

### Tabla de comparación rápida

| Característica | SDK .NET | SDK C++ |
|---------------|----------|---------|
| **Rendimiento** | Excelente rendimiento administrado | Máximo rendimiento nativo |
| **Velocidad de Desarrollo** | Desarrollo rápido, API simple | Más complejo, control total |
| **Gestión de Memoria** | Automática (GC) | Manual (RAII) |
| **Soporte GUI** | WPF, WinForms, MAUI | Qt, MFC, wxWidgets |
| **Integración de BD** | MongoDB integrado | Implementación personalizada |
| **Aplicaciones de Ejemplo** | GUI y CLI extensivos | Enfocado en línea de comandos |
| **Curva de Aprendizaje** | Más fácil para desarrolladores .NET | Más pronunciada, más control |
| **Despliegue** | Requiere runtime .NET | Binarios autocontenidos |

### Elegir el SDK correcto

**Elija el SDK .NET si:**

- Necesita desarrollo rápido de aplicaciones
- Quiere integración de base de datos incorporada
- Prefieres gestión automática de memoria
- Está construyendo aplicaciones GUI
- Tiene infraestructura .NET existente

**Elija el SDK C++ si:**

- Requiere máximo rendimiento
- Necesita control detallado de memoria
- Está integrando con código nativo
- Despliegas en sistemas embebidos
- Quiere dependencias mínimas

## Tutoriales y guías

### Tutoriales paso a paso

- [Cómo Comparar Dos Archivos de Video](dotnet/samples/how-to-compare-two-video-files.md) - Guía de comparación de video (.NET)
- [Cómo Encontrar un Fragmento de Video en Otro](dotnet/samples/how-to-search-one-video-fragment-in-another.md) - Guía de búsqueda de fragmentos (.NET)

### Guías de integración

- [Integración de Base de Datos .NET](dotnet/database-integration.md) - MongoDB con SDK .NET
- [Ejemplos de Línea de Comandos .NET](dotnet/samples/index.md) - Utilidades CLI y ejemplos
- [Ejemplos de Línea de Comandos C++](cpp/samples/index.md) - Ejemplos CLI nativos
- [Patrones de Integración C++](cpp/index.md#patrones-de-integracion) - Ejemplos de integración nativa

## Casos de uso y aplicaciones

- [Casos de Uso del Mundo Real](use-cases.md) - Aplicaciones y escenarios de la industria

## Aplicaciones de ejemplo

### Aplicaciones Windows .NET

- [Herramienta de Monitoreo de Medios (MMT)](dotnet/samples/mmt.md) - Monitoreo de TV y transmisiones
- [MMT Live Edition](dotnet/samples/mmt-live.md) - Análisis de transmisiones en tiempo real
- [Escáner de Videos Duplicados (DVS)](dotnet/samples/dvs.md) - Encuentra videos duplicados

### Herramientas de línea de comandos

- [Herramientas CLI .NET](dotnet/samples/index.md) - Generador VFP, Comparar, Buscar
- [Ejemplos C++](cpp/samples/index.md) - Utilidades nativas de línea de comandos

### Ejemplos de código

- [Ejemplos de Código .NET](dotnet/samples/index.md) - Ejemplos completos de .NET
- [Ejemplos de Código C++](cpp/samples/index.md) - Ejemplos nativos de C++

## Ayuda y soporte

### Recursos esenciales

- **[FAQ](faq.md)** - Preguntas frecuentes con respuestas detalladas

### Documentación de referencia

- [Referencia Completa de API .NET](https://api.visioforge.org/vfpnet/)
- [Registro de Cambios del SDK](changelog.md)

## Recursos adicionales

- [Referencia Completa de API .NET](https://api.visioforge.org/vfpnet/)
- [Registro de Cambios del SDK](changelog.md)
- [Contrato de Licencia de Usuario Final](../eula.md)
- [Información del Producto](https://www.visioforge.com/video-fingerprinting-sdk)
