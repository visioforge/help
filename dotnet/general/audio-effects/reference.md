---
title: Audio Effects API Reference for .NET - Parameters & Examples
description: API reference for 30+ audio effects in VisioForge .NET SDKs. Volume, EQ, compressor, reverb, echo, filters, pitch shift, and noise reduction with C# examples.
sidebar_label: Audio Effects Reference
tags:
  - Video Capture SDK
  - Media Blocks SDK
  - Video Edit SDK
  - Media Player SDK
  - .NET
  - MediaPlayerCoreX
  - VideoCaptureCoreX
  - VideoEditCore
  - Windows
  - macOS
  - Linux
  - Android
  - iOS
  - GStreamer
  - Capture
  - Playback
  - Streaming
  - Editing
  - Effects
  - C#
primary_api_classes:
  - VolumeAudioEffect
  - Equalizer10AudioEffect
  - BandPassAudioEffect
  - BalanceAudioEffect
  - WideStereoAudioEffect

---

# Audio Effects API Reference

[Video Capture SDK .NET](https://www.visioforge.com/video-capture-sdk-net){ .md-button .md-button--primary target="_blank" } [Video Edit SDK .NET](https://www.visioforge.com/video-edit-sdk-net){ .md-button .md-button--primary target="_blank" } [Media Player SDK .NET](https://www.visioforge.com/media-player-sdk-net){ .md-button .md-button--primary target="_blank" } [Media Blocks SDK .NET](https://www.visioforge.com/media-blocks-sdk-net){ .md-button .md-button--primary target="_blank" }

Complete parameter reference for all audio effects available in VisioForge .NET SDKs. Each cross-platform effect wraps a GStreamer element and supports real-time parameter changes from C# code during playback. Cross-platform effects work on Windows, macOS, Linux, iOS, and Android.

For an overview of effect categories and usage patterns, see [Audio Effects](index.md).

## Volume and Dynamics Effects

### VolumeAudioEffect

**GStreamer Element**: `volume`

**Purpose**: Control audio volume level with optional mute.

**Parameters**:

- `Level` (double): Volume multiplier
    - Range: 0.0 to unlimited
    - Default: 1.0 (100%)
    - Examples: 0.5 = 50%, 2.0 = 200%
- `Mute` (bool): Mute audio output
    - Default: false

**Usage**:

```csharp
var effect = new VolumeAudioEffect(1.5); // 150% volume
effect.Mute = true; // Temporarily mute
```

---

### AmplifyAudioEffect

**GStreamer Element**: `audioamplify`

**Purpose**: Amplify audio with clipping control.

**Parameters**:

- `Level` (double): Amplification level
    - Range: 1.0 to 10.0
    - Default: 1.0
- `ClippingMethod` (AmplifyClippingMethod): How to handle peaks
    - Options: Normal, WrapNegative, WrapPositive, NoClip
    - Default: Normal

**Usage**:

```csharp
var effect = new AmplifyAudioEffect(2.0);
effect.ClippingMethod = AmplifyClippingMethod.NoClip;
```

---

### CompressorExpanderAudioEffect

**GStreamer Element**: `audiodynamic`

**Purpose**: Dynamic range compression or expansion.

**Parameters**:

- `Threshold` (double): Activation threshold
    - Range: 0.0 to 1.0
    - Default: 0.0
- `Ratio` (double): Compression/expansion ratio
    - Range: 1.0+
    - Default: 1.0
    - Typical: 2:1 to 10:1 for compression
- `Mode` (AudioCompressorMode): Compressor or Expander
    - Default: Compressor
- `Characteristics` (AudioDynamicCharacteristics): HardKnee or SoftKnee
    - Default: SoftKnee

**Usage**:

```csharp
var effect = new CompressorExpanderAudioEffect();
effect.Threshold = 0.5;
effect.Ratio = 4.0; // 4:1 compression
effect.Characteristics = AudioDynamicCharacteristics.SoftKnee;
```

---

### DynamicAmplifyAudioEffect

**Purpose**: Adaptive gain control.

**Parameters**:

- `AttackTime` (uint): Response time in ms
    - Typical: 10-100 ms
- `MaxAmplification` (uint): Maximum gain
    - 10000 = 1x (no change)
    - 20000 = 2x amplification
    - Default: 10000
- `ReleaseTime` (TimeSpan): Time before resuming amplification
    - Typical: 100-1000 ms

**Usage**:

```csharp
var effect = new DynamicAmplifyAudioEffect(50, 20000, TimeSpan.FromMilliseconds(500));
```

---

## Equalization Effects

### Equalizer10AudioEffect

**GStreamer Element**: `equalizer-10bands`

**Purpose**: 10-band graphic equalizer with fixed frequencies.

**Frequency Bands**:

1. 29 Hz (Sub-bass)
2. 59 Hz (Bass)
3. 119 Hz (Bass)
4. 237 Hz (Low midrange)
5. 474 Hz (Midrange)
6. 947 Hz (Midrange)
7. 1889 Hz (Upper midrange)
8. 3770 Hz (Presence)
9. 7523 Hz (Brilliance)
10. 15011 Hz (Air)

**Parameters**:

- `Levels` (double[]): Gain for each band in dB
    - Range per band: -24 to +12 dB
    - Array must contain exactly 10 values
    - Assigning a new array applies it during playback; writing one element of it does not
- `SetLevel(band, level)`: sets the gain of one band (0 to 9) and applies it during playback

**Usage**:

```csharp
var levels = new double[] {
    3.0,   // 29 Hz: +3 dB
    2.0,   // 59 Hz: +2 dB
    0.0,   // 119 Hz: 0 dB (no change)
    -2.0,  // 237 Hz: -2 dB
    0.0,   // 474 Hz
    0.0,   // 947 Hz
    1.0,   // 1889 Hz: +1 dB
    2.0,   // 3770 Hz: +2 dB
    3.0,   // 7523 Hz: +3 dB
    4.0    // 15011 Hz: +4 dB
};
var effect = new Equalizer10AudioEffect(levels);
```

---

### EqualizerParametricAudioEffect

**GStreamer Element**: `equalizer-nbands`

**Purpose**: Parametric equalizer with configurable bands.

**Parameters**:

- `Bands` (ParametricEqualizerBand[]): Array of bands
    - Count: 1 to 64 bands
    - Each band: Frequency, Gain, Width (bandwidth in Hz)

**Usage**:

```csharp
var effect = new EqualizerParametricAudioEffect(3);
effect.Bands[0].Frequency = 100;  // Hz
effect.Bands[0].Gain = -6;        // dB
effect.Bands[0].Width = 1.0f;     // bandwidth
// Configure other bands...
effect.Update(); // Apply changes
```

---

### TrebleEnhancerAudioEffect

**Purpose**: Boost high frequencies.

**Parameters**:

- `Frequency` (int): Starting frequency in Hz
    - Typical: 4000-8000 Hz
    - Frequencies above this are boosted
    - In the cross-platform SDKs it goes up to one sixth of the sample rate: 8000 Hz at 48 kHz, 7350 Hz at 44.1 kHz. A higher value works at that limit and raises one `OnError`
- `Volume` (ushort): Boost amount
    - Range: 0 to 10000
    - 0 = no effect
    - 8000 boosts the band 20x or more, so loud material clips well below that

**Usage**:

```csharp
var effect = new TrebleEnhancerAudioEffect(6000, 5000);
```

---

### TrueBassAudioEffect

**Purpose**: Boost low frequencies.

**Parameters**:

- `Frequency` (int): Upper frequency limit in Hz
    - Typical: 100-300 Hz
    - Frequencies below this are boosted
    - In the cross-platform SDKs it goes up to one sixth of the sample rate: 8000 Hz at 48 kHz, 7350 Hz at 44.1 kHz. A higher value works at that limit and raises one `OnError`
- `Volume` (ushort): Boost amount
    - Range: 0 to 10000
    - 0 = no effect
    - Output in the band is about `1 + Volume / 400` times the input (1000 = 3.5x, 5000 = 13.5x, 10000 = 26x), so loud material clips at low values already

**Usage**:

```csharp
var effect = new TrueBassAudioEffect(150, 5000);
```

---

## Filter Effects

### HighPassAudioEffect

**Implementation**: GStreamer `audiocheblimit` (cross-platform SDKs), Custom DSP (IIR high-pass filter) (Classic SDKs)

**Purpose**: Remove low frequencies.

**Parameters**:

- `CutOff` (uint): Cutoff frequency in Hz
    - In the cross-platform SDKs it has to be below half the sample rate. At or above it the output is silence, and one `OnError` is raised
    - Frequencies below are attenuated
    - Typical: 80-200 Hz for voice, 40 Hz for music

**Common Frequencies**:

- 20-40 Hz: Sub-sonic removal
- 60-80 Hz: Rumble removal
- 100-150 Hz: Clarity improvement

**Usage**:

```csharp
var effect = new HighPassAudioEffect(100); // Remove frequencies below 100 Hz
```

---

### LowPassAudioEffect

**Implementation**: GStreamer `audiocheblimit` (cross-platform SDKs), Custom DSP (IIR low-pass filter) (Classic SDKs)

**Purpose**: Remove high frequencies.

**Parameters**:

- `CutOff` (uint): Cutoff frequency in Hz
    - In the cross-platform SDKs it has to be below half the sample rate. At or above it the sound passes unfiltered, and one `OnError` is raised
    - Frequencies above are attenuated
    - Typical: 8000-12000 Hz for hiss removal

**Common Frequencies**:

- 15000-20000 Hz: Gentle air reduction
- 8000-10000 Hz: Warmth
- 3000-5000 Hz: Telephone effect

**Usage**:

```csharp
var effect = new LowPassAudioEffect(10000); // Remove frequencies above 10 kHz
```

---

### BandPassAudioEffect

**Implementation**: GStreamer `audiochebband` (cross-platform SDKs), Custom DSP (state-variable filter) (Classic SDKs)

**Purpose**: Allow only specific frequency range.

**Parameters**:

- `CutOffHigh` (float): Upper frequency boundary in Hz
- `CutOffLow` (float): Lower frequency boundary in Hz
    - In the cross-platform SDKs it has to be below `CutOffHigh` and below half the sample rate. Below `CutOffHigh` is checked first: if it fails, the filter keeps its previous band, and with no previous band the output is silence. If only the sample rate check fails, the output is silence. Either way one `OnError` is raised

**Usage**:

```csharp
// Constructor: BandPassAudioEffect(cutOffHigh, cutOffLow)
var effect = new BandPassAudioEffect(5000, 300); // Allow 300-5000 Hz
```

---

### NotchAudioEffect

**Implementation**: GStreamer `audiochebband` (cross-platform SDKs), Custom DSP (band-reject filter) (Classic SDKs)

**Purpose**: Remove specific frequency.

**Parameters**:

- `CutOff` (uint): Center frequency to remove in Hz
    - In the cross-platform SDKs the filter removes 10% of this frequency to either side of it, so the band gets wider as the frequency goes up: 7200 to 8800 Hz at 8000 Hz
    - The lower edge of that band has to be below half the sample rate. At or above it the sound passes unfiltered, and one `OnError` is raised
    - In the Classic SDKs the cut is a narrower notch: at 1000 Hz, 950 and 1050 Hz keep about half their level and 900 and 1100 Hz about 70%, and toward half the sample rate the notch gets narrower still. The frequency can go up to just below half the sample rate; a higher one is lowered to that, with no error
    - Typical: 50/60 Hz for hum removal

**Usage**:

```csharp
var effect = new NotchAudioEffect(60); // Remove 60 Hz hum
```

---

### ChebyshevLimitAudioEffect

**GStreamer Element**: `audiocheblimit`

**Purpose**: Sharp low/high-pass filtering with ripple control.

**Parameters**:

- `CutOffFrequency` (float): Cutoff frequency in Hz
- `Mode` (ChebyshevLimitAudioEffectMode): LowPass or HighPass
- `Poles` (int): Filter order (2-8 typical)
    - Default: 4
    - More poles = steeper rolloff
- `Ripple` (float): Passband ripple in dB
    - Default: 0.25
- `Type` (int): Chebyshev type (1 or 2)
    - Default: 1

**Usage**:

```csharp
var effect = new ChebyshevLimitAudioEffect();
effect.CutOffFrequency = 100;
effect.Mode = ChebyshevLimitAudioEffectMode.HighPass;
effect.Poles = 6;
```

---

### ChebyshevBandPassRejectAudioEffect

**GStreamer Element**: `audiochebband`

**Purpose**: Sharp band-pass or band-reject filtering.

**Parameters**:

- `LowerFrequency` (float): Lower band boundary in Hz
- `UpperFrequency` (float): Upper band boundary in Hz
- `Mode` (ChebyshevBandPassRejectAudioEffectMode): BandPass or BandReject
- `Poles` (int): Filter order (2-8 typical)
    - Default: 4
- `Ripple` (float): Passband ripple in dB
    - Default: 0.25
- `Type` (int): Chebyshev type (1 or 2)
    - Default: 1

**Usage**:

```csharp
var effect = new ChebyshevBandPassRejectAudioEffect();
effect.LowerFrequency = 300;
effect.UpperFrequency = 3000;
effect.Mode = ChebyshevBandPassRejectAudioEffectMode.BandPass;
```

---

## Spatial and Stereo Effects

### BalanceAudioEffect

**GStreamer Element**: `audiopanorama`

**Purpose**: Stereo balance (pan) control.

**Parameters**:

- `Level` (double): Balance position
    - Range: -1.0 to 1.0
    - -1.0 = full left
    - 0.0 = center
    - 1.0 = full right
    - Default: 0.0

**Usage**:

```csharp
var effect = new BalanceAudioEffect(-0.5); // Pan 50% left
```

---

### WideStereoAudioEffect

**GStreamer Element**: `stereo`

**Purpose**: Enhance stereo width.

**Parameters**:

- `Level` (float): Widening intensity
    - Range: 0.0+
    - Default: 0.01
    - Typical: 0.01 to 1.0
    - Higher values = wider stereo field

**Usage**:

```csharp
var effect = new WideStereoAudioEffect();
effect.Level = 0.5f;
```

---

### Sound3DAudioEffect

**Purpose**: 3D spatial audio simulation. In the cross-platform SDKs it processes stereo only; any other stream passes through unprocessed and raises one `OnError`.

**Parameters**:

- `Value` (uint): Spatial amplification
    - Range: 1 to 20000
    - 1000 = neutral (disabled)
    - < 1000 = narrower stereo, down to half the width at 500
    - > 1000 = wider stereo
    - > 10000 may distort

**Usage**:

```csharp
var effect = new Sound3DAudioEffect(2000); // 2x spatial width
```

---

### PhaseInvertAudioEffect

**Purpose**: Invert audio phase by 180 degrees.

**Parameters**: None.

**Usage**:

```csharp
var effect = new PhaseInvertAudioEffect();
```

---

### HRTFRenderAudioEffect

**GStreamer Element**: `hrtfrender` (rsaudiofx)

**Purpose**: HRTF-based 3D spatial audio.

**Parameters**:

- `HrirFile` (string): Path to an hrtfrender HRIR binary (not a SOFA file)
- `InterpolationSteps` (ulong): Interpolation quality
    - Default: 8
- `BlockLength` (ulong): Processing block size
    - Default: 512
- `DistanceGain` (float): Distance attenuation factor
    - Default: 1.0

**Usage**:

Download a compatible HRIR binary from [hrir_sphere_builder](https://github.com/mrDIMAS/hrir_sphere_builder/tree/master/hrtf_base/IRCAM).

```csharp
var effect = new HRTFRenderAudioEffect("IRC_1002_C.bin");
effect.InterpolationSteps = 16; // Higher quality
```

---

## Time-Based Effects

### EchoAudioEffect

**GStreamer Element**: `audioecho`

**Purpose**: Echo and delay effects.

**Parameters**:

- `Delay` (TimeSpan): Echo delay time
    - Must not exceed MaxDelay
- `MaxDelay` (TimeSpan): Maximum delay buffer
    - Must be >= Delay
    - Default: the delay passed to the constructor plus one second
    - Read when the effect is added, also during playback: set it before adding the effect. While the echo plays, a longer `Delay` is cut to it
- `Intensity` (float): Echo volume
    - Range: 0.0 to 1.0
    - Default: 1.0
- `Feedback` (float): Echo repetition amount
    - Range: 0.0 to 1.0
    - Default: 0.0
    - Higher = more echoes

**Usage**:

```csharp
var delay = TimeSpan.FromMilliseconds(500);
var effect = new EchoAudioEffect(delay);
effect.Intensity = 0.7f;
effect.Feedback = 0.4f;
```

---

### RSAudioEchoAudioEffect

**GStreamer Element**: `rsaudioecho` (rsaudiofx)

**Purpose**: Enhanced echo with advanced controls.

**Parameters**:

- `Delay` (TimeSpan): Echo delay time
- `MaxDelay` (TimeSpan): Maximum delay buffer
- `Intensity` (double): Echo intensity
    - Range: 0.0 to 1.0
- `Feedback` (double): Feedback amount
    - Range: 0.0 to 1.0

**Usage**:

```csharp
var effect = new RSAudioEchoAudioEffect();
effect.Delay = TimeSpan.FromMilliseconds(750);
effect.Intensity = 0.6;
effect.Feedback = 0.3;
```

---

### ReverberationAudioEffect

**GStreamer Element**: `freeverb`. On Windows, macOS and Mac Catalyst it ships in the Core Adds package (`VisioForge.CrossPlatform.Core.Windows.Adds.x64`, `.x86` or `.arm64`, `VisioForge.CrossPlatform.Core.macOS.Adds`): add it next to the core package. Android and iOS carry it in the core package; on Linux it comes with the system GStreamer `plugins-bad`.

**Purpose**: Room reverberation simulation.

**Parameters**:

- `RoomSize` (float): Virtual room size
    - Range: 0.0 to 1.0
    - Default: 0.5
    - Larger = longer reverb tail
- `Damping` (float): High-frequency absorption
    - Range: 0.0 to 1.0
    - Default: 0.2
    - Higher = darker reverb
- `Level` (float): Wet/dry mix
    - Range: 0.0 to 1.0
    - Default: 0.5
    - 0 = dry, 1 = wet
- `Width` (float): Stereo width
    - Range: 0.0 to 1.0
    - Default: 1.0
    - 0 = mono, 1 = full stereo

Each property change applies to a playing effect at once in Media Player SDK, Video Capture SDK and Media Blocks SDK. Video Edit SDK reads the properties when it builds the effect: at `Start` for `Audio_Effects`, and when the file is added for the `Effects` of an `AudioFileSource`.

**Usage**:

```csharp
var effect = new ReverberationAudioEffect();
effect.RoomSize = 0.8f; // Large room
effect.Damping = 0.3f;
effect.Level = 0.4f;
```

---

### FadeAudioEffect

**Purpose**: Volume fade in/out automation.

**Parameters**:

- `StartVolume` (uint): Volume at start time, in percent from 0 to 100 (100 = the original volume)
- `StopVolume` (uint): Volume at stop time, in percent from 0 to 100
- `StartTime` (TimeSpan): When fade begins. Before it the audio plays at `StartVolume`
- `StopTime` (TimeSpan): When fade completes. After it the audio plays at `StopVolume`

A start or stop volume above 100 plays at 100 and raises `OnError`. A `StopTime` before `StartTime` leaves the audio unchanged and also raises `OnError`.

**Usage**:

```csharp
// Fade out over 3 seconds starting at 10 seconds
var effect = new FadeAudioEffect(
    100, 0,
    TimeSpan.FromSeconds(10),
    TimeSpan.FromSeconds(13)
);
```

---

## Modulation Effects

### PhaserAudioEffect

**Purpose**: Phaser effect with LFO modulation.

**Parameters**:

- `Depth` (byte): Sweep depth
    - Range: 0 to 255
- `DryWetRatio` (byte): Mix ratio
    - Range: 0 to 255
    - 0 = dry, 255 = wet
- `Feedback` (byte): Resonance, 0 to 100. In the cross-platform SDKs a higher value works at 100 and raises one `OnError`
    - Range: -100 to 100
- `Frequency` (float): LFO speed in Hz
    - Typical: 0.1 to 5 Hz
- `Stages` (byte): Number of stages
    - Range: 2 to 24 recommended
    - More = stronger effect
- `StartPhase` (float): LFO start phase in radians

**Usage**:

```csharp
var effect = new PhaserAudioEffect(
    150,      // depth
    128,      // 50% mix
    50,       // feedback
    0.5f,     // 0.5 Hz LFO
    6,        // 6 stages
    0f        // start phase
);
```

---

### FlangerAudioEffect

**Purpose**: Flanging effect with delay modulation.

**Parameters**:

- `Delay` (TimeSpan): Base delay time
    - Typical: 1-15 ms
- `Frequency` (float): LFO speed in Hz
    - Typical: 0.1 to 5 Hz
- `PhaseInvert` (bool): Invert delayed signal phase
    - Default: false

**Usage**:

```csharp
var effect = new FlangerAudioEffect(
    TimeSpan.FromMilliseconds(5),
    1.0f,
    false
);
```

---

## Pitch and Tempo Effects

### PitchAudioEffect

**GStreamer Element**: `pitch` (SoundTouch)

**Purpose**: Change pitch without changing speed (with `Tempo` and `Rate` left at 1.0).

**Parameters**:

- `PitchSemitones` (double): Pitch shift in semitones
    - Range: -12 to +12 when set (a value outside it is clamped). Reading it returns the semitones of the current `Pitch`, unclamped: a `Pitch` of 4.0 reads back as about +24
    - Default: 0 (no change)
- `Pitch` (float): The same shift as a ratio
    - 1.0 = no change
    - 2.0 = one octave up
    - 0.5 = one octave down
- `Tempo` (float): Speed multiplier that keeps the pitch, 1.0 = no change
- `Rate` (float): Speed multiplier that moves the pitch with it, as a faster or slower tape does, 1.0 = no change
- `Tempo` and `Rate` change the speed of the audio only, not of the video: leave them at 1.0 when the audio plays with video
- `Pitch`, `Tempo` and `Rate` take 0.1 to 10: the GStreamer element ignores a value outside that range and keeps the previous one

Each property change applies to a playing effect at once in Media Player SDK, Video Capture SDK and Media Blocks SDK. Video Edit SDK reads the properties when it builds the effect: at `Start` for `Audio_Effects`, and when the file is added for the `Effects` of an `AudioFileSource`. `PitchShiftAudioEffect` is obsolete: use `PitchAudioEffect`.

**Musical Intervals**:

- `PitchSemitones = -12` (`Pitch` 0.5): one octave down
- `PitchSemitones = 1` (`Pitch` 1.059): one semitone up
- `PitchSemitones = 7` (`Pitch` 1.498): a fifth up
- `PitchSemitones = 12` (`Pitch` 2.0): one octave up

**Usage**:

```csharp
var effect = new PitchAudioEffect { PitchSemitones = 7 }; // Up by a fifth
```

---

### ScaleTempoAudioEffect

**GStreamer Element**: `scaletempo`; `pitch` (SoundTouch) for `Rate` in `VideoEditCoreX`

**Purpose**: Keep the pitch when the playback rate changes (WSOLA algorithm), or change the tempo of a `VideoEditCoreX` render.

**Parameters**:

- `Rate` (double): Tempo multiplier
    - Default: 1.0
    - Range: 0.1 to 10
    - `VideoEditCoreX`: each clip the effect applies to plays at this tempo with its pitch kept, and its video at the same speed. 1.5 renders 6 s of source in 4 s, and the clips after it move to follow. Only clips with audio change: a video-only clip, such as one paired with a separate audio file, keeps its speed, so use a file with both for picture in step. A clip on the same layer that starts inside the one that changed, an overlap for a transition, moves with its end, so the overlap is kept; an overlap that does not fit in the new duration raises `OnError`, and that clip plays at its original speed. `Stride`, `Overlap` and `Search` do not apply at a rate other than 1.0. A value out of range raises `OnError` and the effect is left out
    - Media Blocks, `MediaPlayerCoreX` and `VideoCaptureCoreX`: ignored. The speed comes from the playback rate, `MediaBlocksPipeline.Rate_SetAsync` or `MediaPlayerCoreX.Rate_SetAsync`, and the effect keeps the pitch at that rate. `VideoCaptureCoreX` has no playback rate, so there the audio passes through unchanged
- `Stride` (TimeSpan): Processing stride
    - Default: 30 ms
    - Range: 1 to 5000 ms
- `Overlap` (double): Overlap percentage
    - Range: 0.0 to 1.0
    - Default: 0.2
- `Search` (TimeSpan): Search window
    - Default: 14 ms
    - Range: 0 to 500 ms

`Stride`, `Overlap` and `Search` change the sound only when the playback rate is not 1.0; at 1.0 the audio passes through unchanged

**Usage**:

```csharp
// mediaPlayer is a MediaPlayerCoreX.
var effect = new ScaleTempoAudioEffect { Stride = TimeSpan.FromMilliseconds(20), Overlap = 0.3 };
mediaPlayer.Audio_Effects_AddOrUpdate(effect);

// The effect keeps the pitch while the player plays at 1.5x.
await mediaPlayer.Rate_SetAsync(1.5);
```

```csharp
// videoEdit is a VideoEditCoreX: the render plays its clips at 1.5x with the pitch kept.
videoEdit.Audio_Effects.Add(new ScaleTempoAudioEffect(1.5));
```

---

## Special Effects

### KaraokeAudioEffect

**GStreamer Element**: `audiokaraoke`

**Purpose**: Remove center-panned vocals.

**Parameters**:

- `FilterBand` (float): Center frequency in Hz
    - Default: 220 Hz
    - Typical: 80-400 Hz
- `FilterWidth` (float): Filter bandwidth in Hz
    - Default: 100 Hz
- `Level` (float): Effect intensity
    - Range: 0.0 to 1.0
    - Default: 1.0
- `MonoLevel` (float): Mono channel level
    - Range: 0.0 to 1.0
    - Default: 1.0

**Usage**:

```csharp
var effect = new KaraokeAudioEffect();
effect.FilterBand = 250f;
effect.Level = 1.0f;
```

---

### RemoveSilenceAudioEffect

**Purpose**: Automatically remove silent sections.

**Parameters**:

- `Threshold` (double): Silence detection threshold, a linear amplitude
    - Range: 0.0 to 1.0, converted to the decibels the element uses (`20 * log10(value)`, clamped to -70..70 dB)
    - Default: 0.001 (-60 dB, the element's own default)
    - Lower = less audio is treated as silence. 1.0 is full scale and classifies everything as silence
- `Squash` (bool): what happens to the timeline after silence is dropped
    - true = pull the surviving buffers back to close the gap
    - false = keep their original timestamps
    - Default: false (keeps the original timeline, so audio stays in sync with video)

**Usage**:

```csharp
var effect = new RemoveSilenceAudioEffect("silence-remover");
effect.Threshold = 0.001;
effect.Squash = false;
```

---

### CsoundAudioEffect

**GStreamer Element**: `csoundfilter`

**Purpose**: Csound-based audio programming.

**Platforms**: Windows x64, Windows ARM64 and macOS, shipped in the `VisioForge.CrossPlatform.Core.Windows.Adds.x64`, `VisioForge.CrossPlatform.Core.Windows.Adds.arm64` and `VisioForge.CrossPlatform.Core.macOS.Adds` packages. Built on Csound 7. Linux needs the gst-plugins-rs `csound` plugin and Csound 7 installed on the system. An unpatched plugin aborts the process when the score offset is anything but 0, or when the pipeline stops before the audio format is negotiated. On Windows and macOS the SDK loads no external Csound opcode plugins unless `OPCODE7DIR64` names their directory before the SDK is initialized.

**Parameters**:

- `CsdText` (string): Csound CSD document as text
- `Location` (string): Path to CSD file
- `Loop` (bool): Loop score continuously
    - Default: false
- `ScoreOffset` (double): Start time in seconds
    - Default: 0.0

**Usage**:

```csharp
var csd = @"<CsoundSynthesizer>
<CsInstruments>
; Your Csound code here
</CsInstruments>
<CsScore>
; Your score here
</CsScore>
</CsoundSynthesizer>";

var effect = new CsoundAudioEffect("my-csound", csd);
effect.Loop = false;
```

---

## Noise Reduction and Measurement

### AudioRNNoiseAudioEffect

**GStreamer Element**: `audiornnoise` (rsaudiofx)

**Purpose**: AI-based noise reduction.

**Sample rate**: 48 kHz only. A running stream at another rate does not take this effect, so add it before the start. If a Media Blocks pipeline with it does not start, put an `AudioResamplerBlock` set to 48 kHz before `AudioEffectsBlock`.

**Parameters**:

- `VadThreshold` (float): Voice activity detection threshold
    - Range: 0.0 to 1.0
    - Default: 0.0
    - Higher = more sensitive to voice

**Usage**:

```csharp
var effect = new AudioRNNoiseAudioEffect();
effect.VadThreshold = 0.5f;
```

---

### NvidiaStudioVoiceAudioEffect

**GStreamer Element**: `nvafxstudiovoice` (nvafx, VisioForge)

**Purpose**: AI speech enhancement on an NVIDIA RTX GPU: removes noise and room echo and gives the voice a studio microphone sound. Needs Windows x64 or Linux x64 and the NVIDIA Audio Effects SDK. `VideoCaptureCoreX` only, low-latency mode only.

**Parameters** (`Settings`, a `NvidiaStudioVoiceSettings`):

- `MicProfile` (NvidiaStudioVoiceMicProfile): Microphone tone
    - Options: Passthrough, Bright, Vibrant, Flat, Full, Thin, Warm
    - Default: Passthrough
- `Bypass` (bool): Pass the original audio through; can be changed while running
    - Default: false
- `SdkPath` (string): NVIDIA AFX SDK folder; null uses `AFX_SDK_ROOT`

**Usage**:

```csharp
var effect = new NvidiaStudioVoiceAudioEffect(new NvidiaStudioVoiceSettings
{
    MicProfile = NvidiaStudioVoiceMicProfile.Warm
});
```

See [NVIDIA Studio Voice](../../mediablocks/Nvidia/studio-voice.md).

---

### AudioLoudNormAudioEffect

**GStreamer Element**: `audioloudnorm` (rsaudiofx)

**Purpose**: EBU R128 loudness normalization. The output keeps the sample rate and channels of the input.

The effect delays the audio by 3 seconds to measure it. If you add it to a live preview, the preview has no sound for 3 seconds and then plays 3 seconds late. You can remove the effect while the pipeline is running. A Media Blocks recording keeps all of its audio, and a live preview skips the 3 seconds it was behind. `VideoCaptureCoreX` skips them in the recording too. If the source has changed its sample rate since the start, the removal is refused until the pipeline stops.

**Parameters**:

- `LoudnessTarget` (double): Target loudness in LUFS
    - Range: -70.0 to -5.0
    - Default: -24.0
- `LoudnessRangeTarget` (double): Target range in LU
    - Range: 1.0 to 20.0
    - Default: 7.0
- `MaxTruePeak` (double): Max true peak in dbTP
    - Range: -9.0 to 0.0
    - Default: -2.0
- `Offset` (double): Offset gain in LU
    - Range: -99.0 to 99.0
    - Default: 0.0

**Usage**:

```csharp
var effect = new AudioLoudNormAudioEffect();
effect.LoudnessTarget = -16.0; // Streaming standard
effect.MaxTruePeak = -1.0;
```

---

### EbuR128LevelAudioEffect

**GStreamer Element**: `ebur128level` (rsaudiofx)

**Purpose**: EBU R128 loudness measurement.

**Parameters**:

- `Mode` (EbuR128Mode): Measurement types to calculate
    - Options: Momentary, ShortTerm, Global, LoudnessRange, SamplePeak, TruePeak, All
    - Default: All
- `PostMessages` (bool): Post measurement messages
    - Default: true
- `Interval` (TimeSpan): Measurement update interval
    - Default: 1 second

**Usage**:

```csharp
var effect = new EbuR128LevelAudioEffect();
effect.Mode = EbuR128Mode.All;
effect.Interval = TimeSpan.FromSeconds(0.5);
```

---

## Channel Management

### ChannelOrderAudioEffect

**Purpose**: Remap audio channels.

**Parameters**:

- `Orders` (byte[,]): 2D array of [target, source] pairs
    - Format: [[target0, source0], [target1, source1], ...]
    - Channels are zero-indexed

**Usage**:

```csharp
// Swap left and right channels
var orders = new byte[2, 2] {
    { 0, 1 },  // Output channel 0 gets input channel 1 (right)
    { 1, 0 }   // Output channel 1 gets input channel 0 (left)
};
var effect = new ChannelOrderAudioEffect(orders);
```

---

### DownMixAudioEffect

**Implementation**: Custom DSP (channel averaging)

**Purpose**: Reduce channel count (e.g., 5.1 to stereo).

**Parameters**: None (automatic downmixing).

**Usage**:

```csharp
var effect = new DownMixAudioEffect();
```

---

## DirectSound Effects (Classic SDKs, Windows Only)

The following effects are available only in Video Capture SDK (VideoCaptureCore), Media Player SDK (MediaPlayerCore), and Video Edit SDK (VideoEditCore) on Windows. They use DirectSound/DirectX technology.

### DS Chorus

Creates a chorus effect with multiple delayed and modulated copies.

**Properties**:

- **WetDryMix** (float): Dry/wet mix (0-100)
- **Depth** (float): Modulation depth (0-100)
- **Feedback** (float): Feedback amount (0-100)
- **Frequency** (float): LFO frequency (0-10 Hz)
- **Waveform**: Sine or Triangle
- **Delay** (float): Base delay (0-20 ms)
- **Phase**: Phase relationship for stereo (-180 to 180 degrees)

**Usage**:

```csharp
// Signature: (int streamIndex, string name, float delay, float depth,
//             float feedback, float frequency, DSChorusPhase phase,
//             DSChorusWaveForm waveformTriangle, float wetDryMix)
videoCaptureCore.Audio_Effects_DS_Chorus(0, "chorus",
    delay: 16, depth: 25, feedback: 25, frequency: 1.1f,
    phase: DSChorusPhase.Phase90, waveformTriangle: DSChorusWaveForm.Sine,
    wetDryMix: 50);
```

---

### DS Distortion

Adds distortion/overdrive to audio signal.

**Properties**:

- **Gain** (float): Pre-distortion gain (-60 to 0 dB)
- **Edge** (float): Distortion amount (0-100%)
- **PostEQCenterFrequency** (float): Post-EQ center (100-8000 Hz)
- **PostEQBandwidth** (float): Post-EQ bandwidth (100-8000 Hz)
- **PreLowpassCutoff** (float): Pre-distortion lowpass (100-8000 Hz)

**Usage**:

```csharp
// Signature: (int streamIndex, string name, float edge, float gain,
//             float postEQBandwidth, float postEQCenterFrequency,
//             float preLowpassCutOff)
videoCaptureCore.Audio_Effects_DS_Distortion(0, "distortion",
    edge: 50, gain: -18, postEQBandwidth: 2400,
    postEQCenterFrequency: 2400, preLowpassCutOff: 8000);
```

---

### DS Gargle

Creates a gargling/tremolo modulation effect.

**Properties**:

- **RateHz** (int): Modulation rate (1-1000 Hz)
- **WaveForm**: Triangle or Square wave

**Usage**:

```csharp
// Signature: (int streamIndex, string name, int rateHz, DSGargleWaveForm waveForm)
videoCaptureCore.Audio_Effects_DS_Gargle(0, "gargle",
    rateHz: 20, waveForm: DSGargleWaveForm.Triangle);
```

---

### DS Reverb (I3DL2)

Professional reverb with environmental modeling.

**Availability**: Windows 11 may not register the I3DL2 reverb DMO. Then the effect is skipped, `OnError` names it, and the other audio effects keep working; use DS Waves Reverb instead.

**Properties**:

- **Room** (int): Room effect level (-10000 to 0 mB)
- **RoomHF** (int): High-frequency room effect (-10000 to 0 mB)
- **RoomRolloffFactor** (float): Rolloff factor (0 to 10)
- **DecayTime** (float): Decay time (0.1 to 20 seconds)
- **DecayHFRatio** (float): HF decay ratio (0.1 to 2.0)
- **Reflections** (int): Early reflections (-10000 to 1000 mB)
- **ReflectionsDelay** (float): Reflections delay (0 to 0.3 seconds)
- **Reverb** (int): Late reverb level (-10000 to 2000 mB)
- **ReverbDelay** (float): Reverb delay (0 to 0.1 seconds)
- **Diffusion** (float): Diffusion (0 to 100%)
- **Density** (float): Density (0 to 100%)
- **HFReference** (float): Reference HF (20 to 20000 Hz)

---

### DS Waves Reverb

Simplified reverb with basic parameters.

**Properties**:

- **InGain** (float): Input gain (0 to 96 dB)
- **ReverbMix** (float): Reverb mix (0 to 96 dB)
- **ReverbTime** (float): Reverb time (0.001 to 3000 ms)
- **HighFreqRTRatio** (float): HF reverb time ratio (0.001 to 0.999)

**Usage**:

```csharp
// Signature: (int streamIndex, string name, float highFreqRTRatio,
//             float inGain, float reverbMix, float reverbTime)
videoCaptureCore.Audio_Effects_DS_WavesReverb(0, "reverb",
    highFreqRTRatio: 0.001f, inGain: 0, reverbMix: -10, reverbTime: 1000);
```

---

## Effects Availability Matrix

| Effect | Cross-Platform SDKs | Classic SDKs | Platforms |
|--------|---------------------|--------------|-----------|
| **Volume/Level Control** | | | |
| Volume | Yes | Yes | Cross-platform / Windows |
| Amplify | Yes | Yes | Cross-platform / Windows |
| **Stereo Processing** | | | |
| Balance | Yes | No | Cross-platform |
| Wide Stereo | Yes | No | Cross-platform |
| Karaoke | Yes | No | Cross-platform |
| **Delay and Modulation** | | | |
| Echo | Yes | Yes | Cross-platform / Windows |
| Reverberation (Freeverb) | Yes | No | Cross-platform |
| Flanger | Yes | Yes | Cross-platform / Windows |
| Phaser | Yes | Yes | Cross-platform / Windows |
| **Pitch and Tempo** | | | |
| Pitch Shift | Yes | Yes | Cross-platform / Windows |
| Scale Tempo | Yes | No | Cross-platform |
| Tempo | Yes | Yes | Cross-platform / Windows |
| **Equalization** | | | |
| Equalizer 10-band | Yes | No | Cross-platform |
| Equalizer Parametric | Yes | Yes | Cross-platform / Windows |
| **Filtering** | | | |
| High-Pass | Yes | Yes | Cross-platform / Windows |
| Low-Pass | Yes | Yes | Cross-platform / Windows |
| Band-Pass | Yes | Yes | Cross-platform / Windows |
| Notch | Yes | Yes | Cross-platform / Windows |
| Chebyshev Band Pass/Reject | Yes | No | Cross-platform |
| Chebyshev Limit | Yes | No | Cross-platform |
| **Dynamic Processing** | | | |
| Compressor/Expander | Yes | No | Cross-platform |
| Dynamic Amplify | Yes | Yes | Cross-platform / Windows |
| **Frequency Enhancement** | | | |
| TrueBass | Yes | Yes | Cross-platform / Windows |
| Treble Enhancer | Yes | Yes | Cross-platform / Windows |
| **Advanced Effects** | | | |
| Phase Invert | Yes | Yes | Cross-platform / Windows |
| Sound 3D | Yes | Yes | Cross-platform / Windows |
| Channel Order | Yes | Yes | Cross-platform / Windows |
| Down Mix | Yes | Yes | Cross-platform / Windows |
| Fade | Yes | Yes | Cross-platform / Windows |
| **Noise Reduction** | | | |
| Remove Silence | Yes | No | Cross-platform |
| Audio RNNoise | Yes | No | Cross-platform (requires plugin) |
| NVIDIA Studio Voice | Yes | No | Windows x64, Linux x64 (NVIDIA RTX) |
| Audio Loud Norm | Yes | No | Cross-platform (requires plugin) |
| **Analysis** | | | |
| EBU R128 Level | Yes | No | Cross-platform (requires plugin) |
| **Spatial Audio** | | | |
| HRTF Render | Yes | No | Cross-platform (requires plugin) |
| **Specialized** | | | |
| RS Audio Echo | Yes | No | Cross-platform (requires plugin) |
| Csound Filter | Yes | No | Windows x64, Windows ARM64, macOS (Adds package); Linux (requires Csound) |
| **DirectSound Effects (Windows Classic Only)** | | | |
| DS Chorus | No | Yes | Windows only |
| DS Distortion | No | Yes | Windows only |
| DS Gargle | No | Yes | Windows only |
| DS Reverb (I3DL2) | No | Yes | Windows only |
| DS Waves Reverb | No | Yes | Windows only |

**Legend**:

- **Cross-platform SDKs** = Media Blocks SDK, Video Capture SDK (VideoCaptureCoreX), Media Player SDK (MediaPlayerCoreX)
- **Classic SDKs** = Video Capture SDK (VideoCaptureCore), Media Player SDK (MediaPlayerCore), Video Edit SDK (VideoEditCore) — Windows only

## Audio Elements Reference

| Effect | Audio Element | Plugin |
|--------|---------------|--------|
| Volume | volume | coreelements |
| Amplify | audioamplify | audiofx |
| Balance | audiopanorama | audiofx |
| Echo | audioecho | audiofx |
| Karaoke | audiokaraoke | audiofx |
| Wide Stereo | stereo | audiofx |
| Reverberation | freeverb | freeverb |
| Equalizer 10-band | equalizer-10bands | audiofx |
| High-Pass | audiocheblimit | audiofx |
| Low-Pass | audiocheblimit | audiofx |
| Chebyshev Band | audiochebband | audiofx |
| Chebyshev Limit | audiocheblimit | audiofx |
| Compressor | audiodynamic | audiofx |
| Scale Tempo | scaletempo | audiofx |
| Pitch Shift | pitch | soundtouch |
| Audio RNNoise | audiornnoise | rsaudiofx |
| NVIDIA Studio Voice | nvafxstudiovoice | nvafx |
| Audio Loud Norm | audioloudnorm | rsaudiofx |
| EBU R128 Level | ebur128level | rsaudiofx |
| RS Audio Echo | rsaudioecho | rsaudiofx |
| HRTF Render | hrtfrender | rsaudiofx |
| Csound Filter | csoundfilter | csound |

## Frequently Asked Questions

???+ "What is the default value for audio effect parameters?"
    Each effect has documented defaults that represent neutral/bypass behavior. For example, `VolumeAudioEffect` defaults to level 1.0 (100%), `Equalizer10AudioEffect` defaults all bands to 0 dB, and `ReverberationAudioEffect` defaults to a moderate room simulation. See each effect's parameter table above for specific defaults.

???+ "How do I reset an audio effect to its default settings?"
    Create a new instance of the effect with default constructor parameters and call `Audio_Effects_AddOrUpdate()` to replace the current settings. Each effect's default constructor initializes all parameters to their documented defaults.

???+ "Can I use multiple instances of the same effect type?"
    Yes. Effect **names** are used as unique identifiers, not effect types. To run multiple instances of the same type simultaneously, give each instance a distinct name. Calling `Audio_Effects_AddOrUpdate()` with an effect whose name matches an existing one replaces that instance; a new name adds a new instance to the chain.

???+ "What sample rates and channel configurations are supported?"
    All cross-platform audio effects support standard sample rates (8 kHz to 192 kHz) and channel configurations (mono, stereo, multi-channel). The effects adapt to the audio format of the input stream when the pipeline starts. Some effects like `BalanceAudioEffect`, `Sound3DAudioEffect` and `WideStereoAudioEffect` require stereo input, and `AudioRNNoiseAudioEffect` works only at 48 kHz.

    In a running stream an effect has to keep the current sample rate and channel count, because an encoder cannot take a new format in the middle of a recording. These effects are not added to a running stream, during a preview either:

    - `AudioRNNoiseAudioEffect`, unless the stream is 48 kHz
    - `KaraokeAudioEffect`, `ReverberationAudioEffect`, `BalanceAudioEffect`, `WideStereoAudioEffect` and `HRTFRenderAudioEffect`, unless the stream is stereo
    - `RemoveSilenceAudioEffect`, unless the stream is mono

    `OnError` is raised and the stream goes on. The effect applies from the next start. If it was meant to replace an effect with the same name, the old one keeps working.

    `MediaPlayerCoreX` refuses only a new sample rate, unless `Custom_Audio_Outputs` or `Audio_OutputBlock` is set. Its effects last for one playback, so add a refused effect again before the next `OpenAsync()`.

???+ "How do I remove an audio effect during playback?"
    Use the `Audio_Effects_Remove()` method with the effect type to remove it from the processing chain during playback. The stream goes on without a break. Only `VideoCaptureCoreX` skips the audio the effect still holds: 3 seconds for `AudioLoudNormAudioEffect`, a fraction of a second for pitch shifting and Csound.

    An effect that changes the channel count of the stream, such as `ReverberationAudioEffect` or `KaraokeAudioEffect` on a mono source, stays until the stop, and `OnError` is raised. `MediaPlayerCoreX` removes it during playback, unless `Custom_Audio_Outputs` or `Audio_OutputBlock` is set.

## See Also

- [Audio Effects Overview](index.md)
- [Audio Sample Grabber](audio-sample-grabber.md)
- [Audio Processing Blocks (Media Blocks SDK)](../../mediablocks/AudioProcessing/index.md)
