---
title: TVFVideoEdit - Video Editing SDK para Delphi y ActiveX
description: Cree software de edición de video en Delphi con TVFVideoEdit - múltiples formatos, efectos, transiciones, edición de línea de tiempo y cifrado.
tags:
  - All-in-One Media Framework
  - Delphi
  - ActiveX
  - Windows
  - VCL
  - Editing
primary_api_classes:
  - TVFVideoEdit

sidebar_label: TVFVideoEdit
---

# TVFVideoEdit para Desarrollo en Delphi / ActiveX

## Introducción a TVFVideoEdit

La biblioteca TVFVideoEdit capacita a los desarrolladores de Delphi para integrar funcionalidad sofisticada de edición de video en sus aplicaciones. Este robusto SDK proporciona un marco completo para manejar diversas operaciones de medios mientras mantiene un excelente rendimiento y estabilidad en proyectos de complejidad variable.

## Capacidades Principales

### Soporte de Formatos

TVFVideoEdit acomoda una amplia variedad de formatos de video y audio, permitiendo trabajar sin problemas con la mayoría de los tipos de medios estándar de la industria. Esta extensa compatibilidad asegura que su aplicación pueda procesar virtualmente cualquier archivo que los usuarios puedan importar.

### Procesamiento de Video

La biblioteca sobresale en tareas fundamentales de manipulación de video, ofreciendo control preciso sobre:

- Ajuste de resolución
- Conversión de tasa de cuadros
- Modificación de relación de aspecto
- Herramientas de corrección de color
- Algoritmos de mejora de calidad

### Efectos y Transiciones

Mejore su aplicación con:

- Efectos visuales profesionales
- Transiciones suaves entre clips
- Capacidades de animación personalizada
- Funcionalidad de vista previa en tiempo real
- Superposición de texto con control de fuente
- Composición de imágenes
- Capacidades de marca de agua
- Inserción de gráficos personalizados

#### Procesamiento de Audio

Cree soluciones multimedia completas con:

- Normalización de volumen
- Herramientas de ecualización
- Aplicación de efectos de audio
- Opciones de mejora de voz

## Ventajas Técnicas

### Flexibilidad de Salida

Exporte proyectos terminados en múltiples formatos con configuraciones de calidad personalizables para cumplir con requisitos específicos de distribución.

### Precisión de Línea de Tiempo

El marco de edición basado en línea de tiempo proporciona a los desarrolladores control granular sobre el posicionamiento de medios, transiciones y sincronización de efectos.

### Compatibilidad Multi-Plataforma

Despliegue sus soluciones de edición de video en diferentes entornos Windows con rendimiento y confiabilidad consistentes.

### Derechos de Distribución

TVFVideoEdit soporta distribución libre de regalías, convirtiéndolo en una solución rentable para el desarrollo de software comercial.

## Errores de inicio y OnStop

Un error detectado antes de que la conversión se ejecute (sin archivos de entrada, un archivo de salida que no se puede crear o una tasa de bits MP2 fuera de la tabla de audio MPEG) dispara `OnError` y después `OnStop`, y el componente queda libre para el siguiente `Start`. Una comprobación de licencia fallida muestra su mensaje y dispara `OnStop` sin `OnError`. Cuando el error se detecta dentro de `Start`, ambos eventos se disparan antes de que `Start` regrese, por lo que un manejador de `OnStop` no debe llamar a `Start` directamente: ponga en cola la siguiente conversión e iníciela cuando el manejador haya terminado (por ejemplo, desde un temporizador o un mensaje publicado).

## Recursos para Desarrolladores

Acelere su desarrollo con estos valiosos recursos:

- [Información del Producto](https://www.visioforge.com/all-in-one-media-framework)
- [Documentación de API](https://api.visioforge.org/delphi/video_edit_sdk/index.html)
- [Historial de Cambios](changelog.md)
- [Guía de Instalación](install/index.md)
- [Instrucciones de Despliegue](deployment.md)
- [Acuerdo de Licencia](../../eula.md)
