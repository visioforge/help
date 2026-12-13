---
title: Real-Time Video Processing Filters for DirectShow Apps
description: Add 35+ real-time video effects, multi-source video mixer (2-16 inputs), chroma key, deinterlacing, and noise reduction to Windows apps. VisioForge COM filters.
sidebar_label: Processing Filters Pack
order: 7
tags:
  - DirectShow
  - C++
  - Windows

---

# DirectShow Processing Filters for Media Applications

## Introduction to DirectShow Processing Filters

The DirectShow Processing Filters Pack delivers a powerful collection of specialized filters built for sophisticated audio and video manipulation in Windows applications. These filters enable developers to implement professional-grade media processing capabilities without developing complex algorithms from scratch.

Designed for developers seeking to enhance their applications with advanced media functionality, this toolkit offers a streamlined approach to implementing robust audio-visual features with minimal code overhead.

---

## Installation

Before using the code samples and integrating the filters into your application, you must first install the DirectShow Processing Filters Pack from the [product page](https://www.visioforge.com/processing-filters-pack).

**Installation Steps**:

1. Download the Processing Filters Pack installer from the product page
2. Run the installer with administrative privileges
3. The installer will register all processing filters
4. Sample applications and source code will be available in the installation directory

**Note**: All filters must be properly registered on the system before they can be used in your applications. The installer handles this automatically.

**Windows on Arm**: an ARM64 setup is available — [visioforge_processing_filters_pack_setup_arm64.exe](https://files.visioforge.com/trials/visioforge_processing_filters_pack_setup_arm64.exe). It installs and registers the ARM64 builds of Base Filters, Video Effects Pro, Video Mixer, Audio Mixer, Audio Enhancer and Screen Capture DD; AsyncEx and Audio Effects 4 are x86/x64 only. Install the x86/x64 setup first, then the ARM64 one, so the ARM64 filter registrations are written last. Repairing the x86/x64 pack re-registers its x64 filters, and uninstalling either pack deregisters the other's 64-bit filters, so repair the remaining pack afterwards.

---

## Licensing

The filters in this pack do not implement `IVFRegister` and ask for no license key at run time. Of the two DirectShow filter packs, only the [DirectShow Encoding Filters Pack](../filters-enc/index.md) contains filters that accept a key.

---

## Key Capabilities and Benefits

### Video Processing Capabilities

#### Advanced Visual Effects

- **Dynamic Effects Processing**: Apply real-time effects to video streams including blur, sharpen, sepia, grayscale, and numerous artistic filters
- **Custom Effect Chaining**: Combine multiple effects sequentially for complex visual transformations
- **Adjustable Parameters**: Fine-tune effect intensity and characteristics for precise control

#### Professional Video Mixing

- **Multi-Source Blending**: Seamlessly combine multiple video streams into a unified output
- **Transition Effects**: Implement smooth transitions between video sources
- **Picture-in-Picture**: Create overlay configurations with customizable positioning and scaling

#### Image and Text Overlay System

- **Dynamic Text Rendering**: Overlay customizable text with font control and animation
- **Image Integration**: Add logos, watermarks, and informational graphics to video content
- **Alpha Channel Support**: Maintain transparency information for professional compositing

#### High-Quality Resize Functionality

- **Multiple Algorithms**: Choose from nearest neighbor, bilinear, bicubic, and Lanczos scaling
- **Aspect Ratio Control**: Maintain or adjust aspect ratios as needed
- **Resolution Optimization**: Scale content for specific output requirements while preserving quality

#### Video Manipulation Tools

- **Rotation and Cropping**: Adjust video orientation and framing with precise control
- **Deinterlacing Options**: Multiple modes available for converting interlaced content
- **Noise Reduction**: Advanced algorithms for improving video clarity and quality

### Audio Processing Capabilities

#### Audio Enhancement Suite

- **Effect Processing**: Apply various audio effects for sound enhancement and creative manipulation
- **Channel Management**: Control stereo imaging and multi-channel configurations

#### Advanced Audio Controls

- **Volume Optimization**: Precise volume adjustment with normalization options
- **Balance Adjustment**: Fine-tune left/right channel balance for optimal sound distribution
- **Pitch Modification**: Alter pitch while maintaining or changing tempo
- **Delay Implementation**: Add customizable delay effects with feedback control

#### Professional Sound Effects

- **Echo Generation**: Create spatial echo effects with adjustable parameters
- **Equalizer System**: Multi-band equalization for frequency adjustment
- **Chorus Effects**: Add richness and depth to audio streams
- **Flanger Processing**: Create sweeping, psychedelic audio effects

## System Requirements

### Compatible Operating Systems

- Windows 11, 10, 8.1, 8, and 7 (32-bit and 64-bit; ARM64 with the ARM64 setup)

### Development Environment Support

- **Microsoft Visual Studio**: Versions 2022, 2019, 2017, 2015, 2013, 2012, and 2010
- **Embarcadero Tools**: Compatible with Delphi and C++ Builder
- **Additional Environments**: Works with any development platform supporting DirectShow filters

### Technical Prerequisites

- DirectX 9 or later installation
- Minimum 4GB RAM (8GB+ recommended for high-resolution processing)
- Multi-core processor recommended for optimal performance

## Additional Resources

- [Complete Product Information](https://www.visioforge.com/processing-filters-pack)
- [API Documentation](https://api.visioforge.org/proc_filters/api/index.html)
- [Licensing Information](../../eula.md)

## Version History and Updates

### Version 15.1 Enhancements

- Integration with .NET SDKs 15.1 architecture
- Significant improvements to audio and video mixing engines
- Enhanced multithreading support for better performance on multi-core systems
- Expanded video effects library with new processing options
- Resolution of audio click artifacts in mixer component
- Optimized support for ultra-high-definition 4K and 8K content processing

### Version 15.0 Improvements

- Full alignment with .NET SDKs 15.0 framework
- Optimized high-resolution processing for brightness, contrast, saturation, and hue filters

### Version 14.0 Updates

- Complete compatibility with .NET SDKs 14.0
- Performance optimization for video resize operations
- Enhanced bicubic video resize algorithm for superior quality

### Version 12.0 Refinements

- Integration with .NET SDKs 12.0 infrastructure
- Redesigned audio mixer with improved performance
- Fixed stability issues when using crop or resize with incorrect parameters

### Version 11.0 Features

- Updated to match .NET SDKs 11.0 specifications
- Improved audio tempo and pitch manipulation algorithms
- Optimized video balance performance for smoother processing

### Version 10.0 Developments

- Alignment with .NET SDKs 10.0 architecture
- Completely revamped Video Mixer component

### Version 9.0 Advancements

- Integration with .NET SDKs 9.2 framework
- Enhanced video effects library
- Specific optimizations for 4K content processing

### Version 8.5 Initial Release

- First public release, featuring filters from .NET SDKs 8.5
- Introduction of Lanczos support in video resize filter for superior quality scaling
