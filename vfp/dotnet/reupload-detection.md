---
title: "Video Fingerprinting for Piracy Detection in C# .NET"
description: "Add video piracy detection in C# with the Video Fingerprinting SDK: fingerprint every title once, scan user uploads for matches, read the positions."
tags:
  - Video Fingerprinting SDK
  - .NET
  - Windows
  - macOS
  - Linux
  - Fingerprinting
  - C#
  - MP4
primary_api_classes:
  - VFPAnalyzer
  - VFPFingerprintSource
  - VFPFingerPrint

---

# Video Piracy Detection with Video Fingerprinting in C\#

To build video piracy detection into your own platform, use a library rather than writing the computer vision yourself: the VisioForge Video Fingerprinting SDK computes the fingerprints and searches one fingerprint inside another from C#. Fingerprint every title you own once and store the fingerprints as a catalog, then fingerprint each user upload and search it against the catalog; the match positions show where an upload reuses a title.

## How Video Piracy Detection Works

1. **Fingerprint every title you own once.** Generate a search fingerprint for each film and store it under its title ID. This is a one-time batch job; adding an upload to the catalog does not re-read the catalog files.
2. **Fingerprint each upload.** When a file arrives, generate one search fingerprint for it.
3. **Scan each upload against the catalog.** For every catalog title, call `VFPAnalyzer.SearchAsync`. The fingerprint with fewer samples is the needle and the other is the haystack.
4. **Decide and record.** A result is the list of start positions where the needle matches. Store the title ID and positions for review; a match is reported only when the difference score is below the `maxDifference` you pass.

The rest of this page shows each step in code, then a complete program that puts them together.

## Install and Initialize

Add the packages for the OS and architecture you build for:

- **All platforms:** `VisioForge.DotNet.Core` and `VisioForge.DotNet.Core.Redist.VideoFingerprinting` (the fingerprinting engine).
- **Windows x64:** `VisioForge.CrossPlatform.Core.Windows.x64` and `VisioForge.CrossPlatform.Libav.Windows.x64`; on Windows ARM64 or x86, use the `arm64` or `x86` packages.
- **macOS:** `VisioForge.CrossPlatform.Core.macOS`.
- **Linux:** `VisioForge.CrossPlatform.Core.Linux.x64` or `VisioForge.CrossPlatform.Core.Linux.arm64`, plus the system GStreamer packages from the Linux Setup section of [Getting Started](getting-started.md).

On Windows the CrossPlatform and Libav packages provide the decoding natives; on macOS `VisioForge.CrossPlatform.Core.macOS` bundles GStreamer; on Linux decoding uses the installed system GStreamer packages. Without that native runtime the source cannot open and every fingerprint call returns `null`. On Windows the project's target framework needs the `-windows` suffix (`net10.0-windows`), on macOS `-macos`; a plain `net10.0` target is the Linux build. The optional MongoDB storage package is `VisioForge.DotNet.VideoFingerprinting.MongoDB`.

Initialize the SDK once when the process starts, set the licence key, and destroy it on shutdown:

```csharp
using VisioForge.Core;
using VisioForge.Core.VideoFingerPrinting;

await VisioForgeX.InitSDKAsync();
VFPAnalyzer.SetLicenseKey("TRIAL"); // replace with your licence key
// ... work ...
VisioForgeX.DestroySDK();
```

## Fingerprint Every Title You Own

A search fingerprint is produced by `VFPAnalyzer.GetSearchFingerprintForVideoFileAsync`:

```csharp
using VisioForge.Core.VideoFingerPrinting;

var source = new VFPFingerprintSource(titlePath);

var titleFp = await VFPAnalyzer.GetSearchFingerprintForVideoFileAsync(
    source,
    error => Console.WriteLine(error),
    progress => Console.WriteLine($"Indexing {titlePath}: {progress}%"));

if (titleFp != null)
{
    titleFp.Tag = titleId;
    titleFp.Save(Path.Combine(catalogDir, titleId + ".vsigx"));
}
```

What to know about this call:

- `new VFPFingerprintSource(path)` reads the container duration and sets `StopTime` and `OriginalDuration` to the full duration. The constructor throws `FileNotFoundException` if the file does not exist. Set `StartTime` and `StopTime` to analyze only a range of the file, for example to skip a long intro or credits.
- `GetSearchFingerprintForVideoFileAsync` returns `null` when the file cannot be analyzed. The reason is passed to the error callback; the progress callback reports 0 to 100.
- `VFPFingerPrint.Save(path)` writes a `.vsigx` file: JSON with the metadata and the binary fingerprint data. `VFPFingerPrint.Load(path)` and `Load(byte[])` read it back, and `Save()` returns the same payload as a `byte[]` for your own storage. The fingerprint carries `ID`, `OriginalFilename`, `Duration`, `OriginalDuration`, `Width`, `Height`, `FrameRate`, `Tag` and `IgnoredAreas`.
- Fingerprints are version 2 by default: `Version = 2` and `SupportsMirrorDetection = true`. They carry mirror detection, which you can query explicitly (see below).
- Size: the fingerprint stores one 112-byte sample per 100 ms of video, so 1.12 KB for each second of video, about 4 MB per hour. A catalog of a hundred 90-minute films is roughly 600 MB in memory if you load all of it.
- Both fingerprint methods decode with software decoders (`DisableHWDecoders = true`, `UseAdvancedEngine = false`), so indexing is CPU work and belongs in a background batch, not in an upload request.

### Where to Keep the Catalog

- **Loose `.vsigx` files** — one file per title, as in the snippet above. Simple to inspect and to add titles to.
- **`VFPFingerPrintDB`** — a single-file catalog of `VFPFingerPrint` items. `Items` is the list, `Save(file)` and `Load(file)` read and write the whole catalog, `ContainsFile(source)` and `GetFingerprint(source)` match on `OriginalFilename` and the ignored areas. `Load` returns an empty database when the file is damaged.
- **MongoDB** — the optional `VisioForge.DotNet.VideoFingerprinting.MongoDB` package provides `VideoFingerprintDB` (constructor takes a database name and optionally a connection string), which stores fingerprints in GridFS. `Upload(fingerprint)` saves one, `LoadFromDB()` loads all of them into `Items`, and `RemoveByID` / `RemoveByName` delete entries.

These classes store and retrieve fingerprints. None of them searches a catalog for you; the search loop is the next section. See [Database Integration](database-integration.md) for schemas and code.

## Scan User Uploads for Matches

Load the catalog once, then compare each upload against every title:

```csharp
// catalog: titleId -> VFPFingerPrint, loaded once at start-up
var upload = await VFPAnalyzer.GetSearchFingerprintForVideoFileAsync(
    new VFPFingerprintSource(uploadPath),
    error => Console.WriteLine(error));

if (upload == null)
{
    return; // the error callback printed the cause
}

const int maxDifference = 500;

foreach (var (titleId, title) in catalog)
{
    // The whole needle must match a continuous stretch of the haystack, so
    // the fingerprint with fewer samples is the needle.
    bool uploadIsShort = upload.Data.Length <= title.Data.Length;
    var needle = uploadIsShort ? upload : title;
    var haystack = uploadIsShort ? title : upload;

    var positions = await VFPAnalyzer.SearchAsync(
        needle, haystack, needle.Duration, maxDifference, allowMultipleFragments: true);

    if (positions.Count == 0)
    {
        continue;
    }

    string where = uploadIsShort ? $"title {titleId}" : "the upload";
    foreach (var at in positions)
    {
        Console.WriteLine($"Match for {titleId}: {at:hh\\:mm\\:ss} in {where}");
    }
}
```

The `needle` and `haystack` roles follow which fingerprint has the fewer samples (`Data.Length`):

- **Upload shorter than the title** (a clip, an excerpt). The upload is the needle and the title is the haystack. Each returned `TimeSpan` is the start of a matched occurrence inside the title. The whole needle must match one continuous stretch of the haystack, so a trailer cut from many scenes does not match as a single needle.
- **Upload the same length or longer** (a full re-upload, possibly with an intro). The title is the needle and the upload is the haystack. Each returned `TimeSpan` is the start of the title inside the upload.

If the upload is an edited compilation of several excerpts, no single search finds all of them; only a stretch that matches the needle throughout is reported.

To catch uploads that contain only short excerpts of a long title, keep the whole-title fingerprint and index shorter windows as well: build a fingerprint for each window from the title by setting `StartTime` and `StopTime` on its own `VFPFingerprintSource`. A window matches only when it lies wholly inside one continuous stretch of the haystack, so a window that crosses a cut in a compiled upload finds no match. Choose the window length and the step between window starts so that window plus step is no longer than the shortest excerpt you want to catch: a 1-minute non-overlapping grid misses excerpts shorter than two minutes that straddle a boundary, while 1-minute windows overlapping by 30 seconds always fit in an excerpt of 90 seconds or more. A trailer cut from many short scenes matches only if one shot contains a whole window. Search each window with the same length rule as above: compare `Data.Length` and make the shorter fingerprint the needle, so a window is the needle inside a longer upload, and an upload shorter than the window is the needle inside that window.

## Threshold and What a Match Returns

`VFPAnalyzer.SearchAsync(needle, haystack, duration, maxDifference, allowMultipleFragments)` returns `Task<List<TimeSpan>>`:

- **The result** is the list of start positions, in time order, at 100 ms resolution (multiples of 100 ms). It is empty when nothing is below the threshold or when either fingerprint has no data.
- **Positions are relative to the start of the analyzed range.** If the haystack's `VFPFingerprintSource` had `StartTime` set, add it back to get the position in the file.
- **`duration`** is the fragment length used to keep occurrences apart. A value shorter than the needle fingerprint is treated as the needle's own length. With `allowMultipleFragments: true` occurrences do not overlap; with `false` the result holds only the best match.
- **The whole needle must fit inside the haystack.** A search fingerprint drops the last partial second of its video, so up to 0.9 seconds of the needle, and never more than a tenth of it, may run past the end of the haystack.
- **`maxDifference`** is the largest average difference score accepted as a match; lower values require closer matches. It is not a percentage. The demo applications use 200 to 1000 in MMT (default 500, slider in `MMT/MainWindow.xaml`) and 200 to 2000 in MMT Live (default 1100). Start at 500: lower it when unrelated uploads match, raise it when real re-uploads are missed.
- **No score is returned with the positions.** `SearchAsync` reports where a match is, not how close it is. When your review queue needs the score, call the synchronous `VFPSearch.Search(needle, 0, haystack, 0, out double difference, maxDifference)`: it returns the position in seconds of the best match (`int.MaxValue` when nothing is below the threshold) and the difference score in `difference`.
- **Mirrors.** Fingerprints created by the current SDK are version 2 and support mirror detection. `VFPSearch.SearchMirror(needle, haystack)` returns a `VFPComparisonResult` with `TimeOffset` (seconds), `Difference` and `MirrorMode` (none, horizontal, vertical, or both for a 180-degree rotation), so you can record when a copy was flipped. `Success` only says the search ran on two usable fingerprints; it is not a match verdict. A match is `Difference` below the threshold you choose, the same way `maxDifference` decides for `SearchAsync`.

A single call searches one needle against one haystack. There is no per-match confidence value beyond the difference score, and the threshold is the only acceptance rule; calibrate it on your own material, with re-encoded and scaled copies of your titles as true positives and unrelated uploads as negatives.

## Overlays, Crops and Resized Uploads

Re-uploads are usually transcoded, resized and re-encoded, and platforms often burn a logo or a banner into them. The SDK is built to match after such transformations; three options on `VFPFingerprintSource` handle the fixed parts:

- **`IgnoredAreas`** — rectangles zeroed in every frame the analyzer processes before the fingerprint is computed. Use them for an uploader's logo, a platform banner, a burned-in counter. `new Rect(left, top, right, bottom)` uses pixel coordinates of the final analyzed frame: cropping (`CustomCropSize`) and resizing (`CustomResolution`) happen before the mask, so when you set either, measure the rectangle on the cropped and resized frame. On macOS and Linux the mask clips the rectangle to the frame, so a rectangle extending past the frame edge masks only its part inside the frame; on Windows every rectangle must lie inside the frame. Uploads arrive at unknown resolutions, so set the same `CustomResolution` on titles and uploads and put the rectangle in that fixed space. The list is stored with a search fingerprint. Mask the same region on the title only if the overlay is part of the original too.
- **`CustomCropSize`** — crops the frame edges before analysis, for example to cut off a letterbox or an edge watermark.
- **`CustomResolution`** — resizes frames to a fixed size before analysis (`new Size(640, 360)`), which standardizes the frames and lowers the per-frame conversion and fingerprinting work; decoding still runs at the source resolution.

```csharp
using VisioForge.Core.Types;          // Rect, Size

var source = new VFPFingerprintSource(videoPath);
// Resize to 640x360, then mask a fixed 100x33 watermark in that frame's
// bottom-right corner. Use this for titles and uploads alike.
source.CustomResolution = new Size(640, 360);
source.IgnoredAreas.Add(new Rect(540, 327, 640, 360));
```

Use the same `CustomResolution` on titles and uploads so both are analyzed at the same frame size and the same mask rectangle applies to both. Add `CustomCropSize` only where the geometry is present in both.

## Run Video Piracy Detection as a Background Service

The SDK is an in-process library. It has no REST endpoint, no catalog index and no queue, so the service around it is yours: an upload hook, temporary file storage, the catalog, the search loop, a results table and a review step. The pieces the SDK decides are the fingerprint format and the comparison; the pieces it does not provide are:

- **Catalog indexing and search are a loop in your code.** There is no native index or approximate-nearest-neighbour search. Each catalog entry is one `SearchAsync` call against the upload. The [MMT sample](samples/mmt.md) does exactly this: it keeps fingerprints in a `VFPFingerPrintDB`, generates each file's fingerprint once, and calls `SearchAsync(ad, broadcast, ad.Duration, sliderValue, true)` for every fragment and every recording.
- **`SearchAsync` runs the native search on a thread-pool thread** (`Task.Run`), so awaiting it does not block your request thread. The samples call it one pair at a time; how many uploads or titles your service searches in parallel is your decision and should be load-tested on your hardware.
- **Decoding dominates the cost.** Both fingerprint methods use software decoding. The [fragment search tutorial](samples/how-to-search-one-video-fragment-in-another.md) measured a 10-second 480p clip searched across 2 hours 18 minutes of 720p video, finding all five occurrences in about nine minutes on the test machine. Index titles in a batch job, fingerprint each upload once in a worker, and keep the search itself off the synchronously handled request path.
- **The catalog lives in memory while searching.** Fingerprints are about 4 MB per hour of video; load the titles once per process and reuse them across uploads. Store the catalog as `.vsigx` files, `VFPFingerPrintDB`, or MongoDB GridFS, whichever fits your operations.
- **Store the evidence.** Record the upload ID, the matched title ID, the positions, the threshold and the date in your own database, and send the result to a review step before any removal notice.

## Complete Example

This console program does both jobs: it indexes every `.mp4` in `titles/` once into `catalog/*.vsigx`, then fingerprints each `.mp4` in `uploads/` and searches it against every catalog title. Positions are printed as `hh:mm:ss`.

<!-- vf-compile -->
```csharp
using System;
using System.Collections.Generic;
using System.IO;
using VisioForge.Core;
using VisioForge.Core.VideoFingerPrinting;
using static VisioForge.Core.VideoFingerPrinting.VFPAnalyzer;

await VisioForgeX.InitSDKAsync();
try
{
    SetLicenseKey("TRIAL");

    string titlesDir = args.Length > 0 ? args[0] : "titles";
    string uploadsDir = args.Length > 1 ? args[1] : "uploads";
    string catalogDir = args.Length > 2 ? args[2] : "catalog";
    Directory.CreateDirectory(catalogDir);

    // 1. Index every title once and keep its fingerprint as a .vsigx file.
    var catalog = new Dictionary<string, VFPFingerPrint>();
    foreach (var titlePath in Directory.GetFiles(titlesDir, "*.mp4"))
    {
        string id = Path.GetFileNameWithoutExtension(titlePath);
        string fpPath = Path.Combine(catalogDir, id + ".vsigx");

        if (!File.Exists(fpPath))
        {
            var titleFp = await GetSearchFingerprintForVideoFileAsync(
                new VFPFingerprintSource(titlePath), Console.WriteLine);
            if (titleFp == null)
            {
                continue;
            }
            titleFp.Save(fpPath);
        }

        catalog[id] = VFPFingerPrint.Load(fpPath);
    }
    Console.WriteLine($"Catalog: {catalog.Count} title(s)");

    // 2. Fingerprint each upload once and search it against every title.
    const int maxDifference = 500;
    foreach (var uploadPath in Directory.GetFiles(uploadsDir, "*.mp4"))
    {
        var upload = await GetSearchFingerprintForVideoFileAsync(
            new VFPFingerprintSource(uploadPath), Console.WriteLine);
        if (upload == null)
        {
            continue;
        }

        bool flagged = false;
        foreach (var (titleId, title) in catalog)
        {
            bool uploadIsShort = upload.Data.Length <= title.Data.Length;
            var needle = uploadIsShort ? upload : title;
            var haystack = uploadIsShort ? title : upload;

            var positions = await SearchAsync(
                needle, haystack, needle.Duration, maxDifference, true);
            if (positions.Count == 0)
            {
                continue;
            }

            flagged = true;
            string where = uploadIsShort ? $"title {titleId}" : "the upload";
            foreach (var at in positions)
            {
                Console.WriteLine(
                    $"{Path.GetFileName(uploadPath)} matches {titleId} at {at:hh\\:mm\\:ss} in {where}");
            }
        }

        if (!flagged)
        {
            Console.WriteLine($"{Path.GetFileName(uploadPath)}: no match");
        }
    }
}
finally
{
    VisioForgeX.DestroySDK();
}
```

Create the folders next to the program, drop your films into `titles/` and test uploads into `uploads/`, and run `dotnet run`. The project file needs the packages listed under [Install and Initialize](#install-and-initialize); the [find-clip-short-console](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Video%20Fingerprinting%20SDK/_VideoTutorials/find-clip-short-console) tutorial project is a complete reference for Windows x64. Without a licence key the SDK runs in trial mode. On Windows the trial shows a modal "Unregistered version of Video Fingerprinting SDK!" dialog on the first fingerprint call, once per process, and the call blocks until you click OK; click OK for this console run, and set a licence key for any headless service or worker.

## Sample Applications

The SDK's ready-made applications cover the building blocks shown above:

- **[MMT — Media Monitoring Tool](samples/mmt.md)** ([GitHub](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Video%20Fingerprinting%20SDK/MMT)) — the demo that runs the catalog loop: it generates and caches a fingerprint per file in `VFPFingerPrintDB`, then searches every fragment against every recording with `SearchAsync` and lists the positions found. It uses the same call sequence as re-upload detection, with the catalog holding the short needles (ads) that are searched inside the longer recordings.
- **[DVS — Duplicate Video Scanner](samples/dvs.md)** ([GitHub](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Video%20Fingerprinting%20SDK/DVS)) — the whole-video case: compares every pair with `VFPAnalyzer.Compare` and groups duplicates. Use it when you need to find copies already in one archive rather than searching a new upload.
- **[MMT Live](samples/mmt-live.md)** ([GitHub](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Video%20Fingerprinting%20SDK/MMT%20Live)) — the real-time version of the monitoring loop, for a live stream or broadcast instead of files on disk.
- **[find-clip-short-console](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Video%20Fingerprinting%20SDK/_VideoTutorials/find-clip-short-console)** — the minimal console search for one clip in one video (the code from the [fragment search tutorial](samples/how-to-search-one-video-fragment-in-another.md)).
- **[VFP Gen](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Video%20Fingerprinting%20SDK/Console/vfp_gen)** and **[VFP Search](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Video%20Fingerprinting%20SDK/Console/vfp_search)** — command-line tools that write a `.vsigx` fingerprint and search a saved fingerprint in another.

The SDK does not ship a ready-made re-upload service or a hosted REST API; the complete program above is the shape to adapt.

## Next Steps

- [Detecting Pirated Video Content](https://www.visioforge.com/detecting-pirated-video-content) — how the SDK flags pirated uploads: workflow, quick facts and a C# example.
- [Understanding Video Fingerprinting](../understanding-video-fingerprinting.md) — how the fingerprints and the comparison work.
- [Video Fingerprinting Use Cases](../use-cases.md) — copyright protection, ad detection and archive deduplication scenarios.
- [How to Compare Two Video Files](samples/how-to-compare-two-video-files.md) — the whole-video comparison guide.
- [Database Integration](database-integration.md) — storing fingerprints in MongoDB, SQL Server and PostgreSQL.
- [Video Fingerprinting SDK Documentation](../index.md) — SDK overview, platform support and all guides.
- [API Reference](api.md) — the full .NET API.
- [Product Page](https://www.visioforge.com/video-fingerprinting-sdk)
