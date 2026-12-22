---
title: "Caméra virtuelle C# sous Windows : Teams, Zoom, navigateurs"
description: Créez une caméra virtuelle sous Windows en C# et envoyez vos images pour que Teams, Zoom, OBS et les navigateurs voient une webcam. DirectShow, formats, limites
sidebar_label: Caméra virtuelle en C#
tags:
  - Virtual Camera SDK
  - .NET
  - C#
  - Windows
  - Virtual Camera
  - Webcam
  - Teams
  - Zoom
  - OBS
  - DirectShow
primary_api_classes:
  - VirtualVideoWriter
  - VirtualAudioWriter
---

# Envoyez des images depuis votre application C# vers Teams, Zoom et les navigateurs comme webcam virtuelle

[Virtual Camera SDK](https://www.visioforge.com/virtual-camera-sdk){ .md-button .md-button--primary target="_blank" }

Votre application dessine une image toutes les 33 ms, et Microsoft Teams, Zoom ou un navigateur doit afficher cette image comme une webcam. La bibliothèque Virtual Camera SDK prend en charge la partie périphérique à votre place : vous ajoutez le paquet NuGet `VisioForge.DotNet.VirtualCamera`, passez chaque image rendue à `VirtualVideoWriter`, et ces applications listent **VisioForge Virtual Camera** comme une webcam ordinaire. Un filtre source DirectShow en mode utilisateur, `VisioForge_Virtual_Camera_x64.ax` du paquet redist, est ce périphérique : vous n'écrivez aucun graphe DirectShow, aucun pilote noyau ni aucune source média Media Foundation.

Le programme console ci-dessous se compile contre le paquet publié : il envoie des images 1280x720 à 30 fps et se termine au bout de 30 secondes. Le reste de la page couvre les formats et les limites d'entrée, le microphone virtuel, les applications qui voient la caméra, ainsi que les licences.

## Fonctionnement de l'API push

```mermaid
graph LR
    app["Application C# : image rendue"] --> writer["VirtualVideoWriter"]
    writer -->|"mémoire partagée : VideoStream1"| filter["VisioForge Virtual Camera : filtre source DirectShow"]
    filter --> apps["Teams, Zoom, navigateurs, OBS, applications DirectShow"]
```

`VirtualVideoWriter` copie chaque image dans un anneau de trois emplacements en mémoire partagée. Le filtre source VisioForge Virtual Camera, un composant COM en mode utilisateur qui s'exécute dans l'application qui lit la caméra, prend l'image la plus récente de ce tampon et la fournit comme périphérique webcam. Le processus émetteur n'a besoin ni de fenêtre ni de pompe à messages : une application console fonctionne donc. Le filtre est enregistré une fois sur la machine et prend en charge la partie périphérique : vous ne construisez jamais de graphe DirectShow, et il n'y a ni pilote ni fichier INF à installer.

La caméra annonce de la vidéo YUY2, des tailles de 320x180 à 4096x2160 et des fréquences d'images de 1 à 60 fps.

## Ce dont vous avez besoin

- **Windows 10 (version 1809 ou ultérieure) ou Windows 11**, x64 ou ARM64.
- **`VisioForge.DotNet.VirtualCamera`** — l'API push (`VirtualVideoWriter`, `VirtualAudioWriter`) dans l'espace de noms `VisioForge.VirtualCamera`. Il cible .NET Framework 4.7.2, .NET 8 sous Windows et .NET 10 sous Windows, et n'a aucune dépendance envers le reste du SDK VisioForge.
- **Des filtres natifs d'un paquet redist** — l'application consommatrice charge la version du filtre qui correspond à sa propre architecture. Sous Windows x64, c'est `VisioForge.DotNet.Core.Redist.VirtualCamera.x64` : il contient `VisioForge_Virtual_Camera_x64.ax`, `VisioForge_Virtual_Audio_Card_x64.ax` et les DLL qu'ils chargent, et tire `VisioForge.DotNet.Core.Redist.Shared.x64` avec `VisioForge_MFPX64.dll`, la conversion native utilisée par les envois BGRA et BGR24. Sous Windows ARM64, Edge, Chrome, Teams, Zoom et OBS natifs ARM64 chargent la version arm64 : référencez donc aussi `VisioForge.DotNet.Core.Redist.VirtualCamera.arm64` et enregistrez ses `VisioForge_Virtual_Camera_arm64.ax` et `VisioForge_Virtual_Audio_Card_arm64.ax` à côté des filtres x64 que chargent les applications x64 en émulation. Une application émettrice 32 bits utilise `Redist.VirtualCamera.x86` et n'atteint que les consommateurs 32 bits ; une application émettrice native ARM64 écrit le flux 64 bits et, si elle appelle `PushFrameBgra` ou `PushFrameBgr24`, référence aussi `VisioForge.DotNet.Core.Redist.Shared.arm64` pour la conversion des couleurs.
- **Une clé de licence Virtual Camera SDK** pour retirer la bande TRIAL ; voir [Licences](#licences).

```xml
<PackageReference Include="VisioForge.DotNet.VirtualCamera" Version="[2026.12.22]" />
<PackageReference Include="VisioForge.DotNet.Core.Redist.VirtualCamera.x64" Version="[2026.12.22]" />
```

Compilez l'application émettrice en **x64** (ou ARM64 natif). Sous Windows x64, Zoom, OBS et les navigateurs chargent le filtre x64 64 bits, et une application ne voit que les images envoyées par un processus de même nombre de bits (32 ou 64 bits) : un processus 32 bits envoie vers un flux que seules les applications 32 bits lisent. Sous Windows ARM64, les applications ARM64 natives chargent le filtre arm64 (`Redist.VirtualCamera.arm64`) et les applications x64 s'exécutant en émulation chargent le filtre x64 (`Redist.VirtualCamera.x64`) ; référencez et enregistrez les deux.

## Enregistrer le filtre de caméra une fois

Les filtres source sont des composants COM. Enregistrez-les une fois sur chaque machine où la caméra doit apparaître, depuis un processus élevé — votre programme d'installation le fait à l'installation, ou vous exécutez `regsvr32` une fois sur une machine de développement. Le paquet redist copie les fichiers `.ax` à côté de votre exécutable :

<!-- vf-compile -->
```csharp
using System;
using System.Diagnostics;
using System.IO;

// Le paquet redist copie les filtres dans le dossier de l'application.
var dir = AppContext.BaseDirectory;
var regsvrArgs = $"/s \"{Path.Combine(dir, "VisioForge_Virtual_Camera_x64.ax")}\" " +
                 $"\"{Path.Combine(dir, "VisioForge_Virtual_Audio_Card_x64.ax")}\"";

// Une seule invite UAC pour les deux filtres ; /s évite à regsvr32 d'afficher sa propre boîte de dialogue.
var info = new ProcessStartInfo(Path.Combine(Environment.SystemDirectory, "regsvr32.exe"), regsvrArgs)
{
    UseShellExecute = true,
    Verb = "runas",
};

using var process = Process.Start(info);
if (process is null)
{
    throw new InvalidOperationException("regsvr32 did not start.");
}

process.WaitForExit();
if (process.ExitCode != 0)
{
    throw new InvalidOperationException($"regsvr32 failed with exit code {process.ExitCode}.");
}
```

L'application consommatrice charge la version du filtre qui correspond à sa propre architecture et voit les images d'une application émettrice x64 ou ARM64 : les filtres x64 ci-dessus servent Zoom, OBS et les navigateurs x64, y compris les applications x64 s'exécutant en émulation sous Windows ARM64. Pour les consommateurs 32 bits, enregistrez aussi `VisioForge_Virtual_Camera.ax` et `VisioForge_Virtual_Audio_Card.ax` du redist `.x86` ; sous Windows ARM64, pour les consommateurs ARM64 natifs, `VisioForge_Virtual_Camera_arm64.ax` et `VisioForge_Virtual_Audio_Card_arm64.ax` du sous-dossier `arm64` que le redist `.arm64` crée dans le dossier de l'application. Un programme d'installation peut enregistrer les mêmes fichiers en silence ; voir [Enregistrement des filtres](../../../directshow/deployment/filter-registration.md).

## Envoyer des images depuis votre application C\#

### Exemple console complet

Le programme ci-dessous dessine une barre verte mobile dans un tampon BGRA 1280x720 et envoie 30 images par seconde pendant 30 secondes. Ajoutez les deux références de paquets ci-dessus, compilez-le pour x64, exécutez-le, puis choisissez **VisioForge Virtual Camera** dans un appel Teams ou Zoom, dans Google Meet dans un navigateur, ou dans OBS Studio.

<!-- vf-compile -->
```csharp
using System;
using System.Diagnostics;
using System.Runtime.InteropServices;
using System.Threading.Tasks;
using VisioForge.VirtualCamera;

const int width = 1280;
const int height = 720;
const int fps = 30;

// Une image BGRA : 0xAARRGGBB dans un uint est B, G, R, A en mémoire sur Windows little-endian.
var pixels = new uint[width * height];

// Passez la clé reçue avec Virtual Camera SDK ; null laisse la bande TRIAL sur l'image.
using var video = new VirtualVideoWriter(width, height, fps, "VideoStream1", null, "YOUR-LICENSE-KEY");
video.Start();

var clock = Stopwatch.StartNew();
for (long frame = 0; frame < fps * 30; frame++)
{
    RenderFrame(pixels, width, height, frame);

    // L'alpha est ignoré ; le stride est le nombre d'octets d'une ligne à la suivante.
    video.PushFrameBgra(MemoryMarshal.AsBytes(pixels.AsSpan()), width * 4);

    // Envoyez en temps réel : une image toutes les 1/30 s.
    var wait = TimeSpan.FromSeconds((frame + 1) / (double)fps) - clock.Elapsed;
    if (wait > TimeSpan.Zero)
    {
        await Task.Delay(wait);
    }
}

video.Stop();

// Remplacez ceci par votre propre moteur de rendu : remplissez le tampon ligne du haut d'abord, une couleur 0xAARRGGBB par pixel.
static void RenderFrame(uint[] pixels, int width, int height, long frame)
{
    Array.Fill(pixels, 0xFF101010u);

    int barWidth = width / 8;
    int left = (int)(frame * 24 % (width + barWidth)) - barWidth;
    int from = Math.Max(0, left);
    int to = Math.Min(width, left + barWidth);
    for (int y = 0; y < height && to > from; y++)
    {
        Array.Fill(pixels, 0xFF8CC63Fu, y * width + from, to - from);
    }
}
```

Le constructeur prend la taille d'image, la fréquence d'images et le nom du flux. `VideoStream1` est le nom que lit le filtre de caméra virtuelle ; passez-le comme indiqué. Le constructeur lève `ArgumentException` lorsque la largeur est impaire ou non positive, que la hauteur n'est pas positive ou que la fréquence d'images n'est pas positive. Les images s'envoient avec trois méthodes :

| Méthode | Disposition d'entrée | Source typique | DLL native nécessaire |
|---|---|---|---|
| `PushFrameBgra(data, stride)` | 4 octets par pixel : B, G, R, A ; lignes de haut en bas, alpha ignoré. `stride` vaut au moins `width * 4`, les données au moins `stride * (height - 1) + width * 4` octets. | WPF `Bgra32`, `Pbgra32` avec des pixels opaques, GDI+ `Format32bppArgb`, Direct3D `B8G8R8A8` | `VisioForge_MFPX64.dll` |
| `PushFrameBgr24(data, stride)` | 3 octets par pixel : B, G, R ; lignes de haut en bas. `stride` vaut au moins `width * 3`, les données au moins `stride * (height - 1) + width * 3` octets. | WPF `Bgr24`, GDI+ `Format24bppRgb`, OpenCV `CV_8UC3` | `VisioForge_MFPX64.dll` |
| `PushFrame(yuy2Data)` | YUY2, exactement `width * height * 2` octets. Toute autre longueur lève `ArgumentException`. | Un convertisseur matériel ou un encodeur qui produit déjà du YUY2 | aucune |

Les deux premières convertissent l'image en YUY2 en natif dans la bibliothèque `VisioForge_MFPX` basée sur IPP de l'architecture du processus (`VisioForge_MFPX.dll` sur x86, `VisioForge_MFPX_ARM64.dll` sur ARM64) et l'inversent pour que les lignes de haut en bas arrivent à l'endroit. Utilisez `PushFrame` quand votre moteur de rendu ou votre chemin de capture produit déjà du YUY2 : il évite la conversion et n'a besoin d'aucune DLL native. Appelez `Start` avant le premier envoi ; un envoi avant `Start` lève `InvalidOperationException`.

Si votre image provient de WPF, copiez les pixels d'un `WriteableBitmap` ou d'un `RenderTargetBitmap` avec `CopyPixels` dans un tableau d'octets et passez `width * 4` comme stride. Le [Virtual Camera Push Demo](#demo) fait exactement cela avec un `RenderTargetBitmap` en `Pbgra32`.

Comportement des writers :

- **Envoyer plus vite que quiconque ne lit ne pose pas de problème.** Chaque appel remplace l'image non lue la plus ancienne quand le consommateur prend du retard ; quand aucune application n'a la caméra ouverte, les appels réussissent quand même et l'anneau conserve simplement les images les plus récentes.
- **Un envoi ne bloque pas indéfiniment.** Il prend deux mutex avec un délai de 100 ms chacun, si bien qu'un consommateur bloqué peut retarder un envoi d'environ 200 ms au pire ; puis `PushFrameBgra`, `PushFrameBgr24` ou `PushFrame` renvoie `false`, l'image est perdue et l'appel suivant repart d'un état propre.
- **Envoyez en temps réel.** Chaque image est horodatée d'après la fréquence d'images donnée au constructeur : l'image N couvre `N / fps` à `(N + 1) / fps`. La caméra propose de 1 à 60 fps ; 1280x720 à 30 fps est un bon choix par défaut pour la visioconférence.
- **Alignez la taille que vous envoyez sur celle que les applications ouvrent.** Le filtre liste ses propres modes de 320x180 à 4096x2160. Une application en choisit un et le filtre met votre image à l'échelle quand les tailles diffèrent.
- **Libérez le writer avant d'en démarrer un autre avec une taille d'image différente sur le même nom de flux.** Un writer conserve le flux partagé, et sa taille d'image, jusqu'à sa libération (`Stop` seul ne le libère pas). Tant qu'un writer précédent ou une application qui lit la caméra retient le flux, `Start` lève `InvalidOperationException` si la taille diffère. Une autre fréquence d'images est acceptée, mais une application qui a déjà ouvert la caméra continue d'annoncer celle avec laquelle elle l'a ouverte.

### Ajouter un microphone virtuel

`VirtualAudioWriter` envoie du PCM 16 bits à la Virtual Audio Card, avec la fréquence d'échantillonnage et le nombre de canaux que vous choisissez. Envoyez aussi l'audio en temps réel :

```csharp
using VisioForge.VirtualCamera;

// PCM 48 kHz stéréo 16 bits pour le micro « VisioForge Virtual Audio Card ».
using (var audio = new VirtualAudioWriter(48000, 2, 16, "AudioStream1", null))
{
    audio.Start();

    // Un nombre entier de trames d'échantillons ; une trame fait canaux * 2 octets, 4 octets ici.
    audio.PushSamples(pcmBytes);

    audio.Stop();
}
```

Seuls 16 bits par échantillon sont pris en charge ; toute autre valeur lève `ArgumentOutOfRangeException`. La carte conserve six tampons d'une seconde chacun au plus. Tant qu'une application lit le microphone, un bloc est ajouté au tampon non lu le plus récent s'il y tient, donc les petits blocs partagent un tampon ; sinon il occupe son propre tampon, un par seconde entamée du bloc. Quand aucun tampon n'est libre, l'appel suivant remplace le tampon non lu le plus ancien. L'audio envoyé en avance sur le temps réel attend dans ces tampons et arrive avec autant de retard : envoyez donc une source en direct en temps réel. Quand `PushSamples` renvoie `false`, regardez de combien `BytesWritten` a augmenté pendant l'appel : cette partie a été acceptée, et le reste peut être envoyé à partir de ce décalage.

**La Virtual Audio Card est un périphérique de capture audio DirectShow.** Elle s'enregistre dans la catégorie d'entrée audio de DirectShow, et non comme point de terminaison Core Audio ou Media Foundation ; les applications DirectShow la voient donc comme un microphone. Teams, Zoom, Google Meet et les navigateurs ne la listent pas : ils énumèrent les microphones via Core Audio ou Media Foundation, où la carte n'apparaît jamais. Le chemin microphone est facultatif : omettez `VirtualAudioWriter` quand vous n'avez besoin que de la vidéo.

## Quelles applications voient la caméra virtuelle

La caméra est un périphérique de capture vidéo DirectShow. Les applications qui énumèrent les caméras DirectShow la listent ; celles qui n'énumèrent les caméras que via Media Foundation ne la listent pas. Nous avons mesuré le tableau ci-dessous en décembre 2026 sur Windows 11 24H2 (build 26100), x64. Un « oui » signifie que l'application a listé **VisioForge Virtual Camera** et l'a ouverte : Chrome, Edge, Firefox, OBS et ffmpeg ont reçu des images de la caméra, et pour Zoom, Google Meet et Teams l'image de la caméra est parvenue à un second participant. Aucun writer n'envoyait pendant les essais de visioconférence, si bien que l'image transmise était la carte TRIAL de la caméra ; le test montre que la vidéo de la caméra arrive à l'autre bout.

| Application | Voit la caméra | Remarques |
|---|---|---|
| Zoom Workplace (bureau) | Oui | Choisie dans la liste des caméras ; l'autre participant a reçu l'image de la caméra. |
| Microsoft Teams (bureau, nouveau client 26304) | Oui | Comme Zoom. |
| Google Meet dans Chrome | Oui | Comme Zoom. |
| Chrome, Edge, Firefox | Oui | La capture caméra WebRTC a reçu des images de la caméra. |
| OBS Studio 33 | Oui | Ajoutée comme périphérique de capture vidéo DirectShow. |
| ffmpeg (`-f dshow -i video="VisioForge Virtual Camera"`) | Oui | Capture DirectShow, version 9.0.2. |
| Application Caméra de Windows | Non | Ne liste que les caméras Media Foundation. |
| Paramètres > Caméras | Non | Ne liste que les caméras Media Foundation. |
| Applications packagées (UWP/Store) utilisant `MediaCapture` | Non | Énumération de caméras Media Foundation uniquement. |

!!! note "La Virtual Audio Card n'apparaît pas dans ces applications"
    Le tableau couvre la vidéo. **VisioForge Virtual Audio Card** est un périphérique de capture audio DirectShow : Teams, Zoom, Google Meet et les navigateurs ne la listent pas comme microphone, seules les applications audio DirectShow le font. Voir [Ajouter un microphone virtuel](#ajouter-un-microphone-virtuel).

!!! note "Une entrée « (Windows Virtual Camera) » supplémentaire sous Windows 11 24H2"

    Après que Chrome ou Edge a ouvert la caméra DirectShow sous 24H2, Windows peut ajouter un second périphérique
    nommé **VisioForge Virtual Camera (Windows Virtual Camera)** qui refuse de s'ouvrir (`NotReadableError`
    dans le navigateur, « Caméra indisponible » dans Meet). Le système d'exploitation crée cet enrobage autour du
    périphérique DirectShow ; il n'a pas été observé sous 25H2. Choisissez l'entrée simple **VisioForge Virtual Camera**.

Le tableau a été mesuré sous Windows x64, où ces applications chargent le filtre x64 64 bits, qui lit le flux écrit par une application émettrice x64 ou ARM64. Compilez votre application en x64 (ou ARM64 natif) et référencez `Redist.VirtualCamera.x64` (une application native ARM64 aussi `Redist.Shared.arm64` pour la conversion BGRA et BGR24), sinon aucune d'elles ne verra ses images. Sous Windows ARM64, les versions natives ARM64 d'Edge, Chrome, Teams, Zoom et OBS chargent `VisioForge_Virtual_Camera_arm64.ax` à la place : référencez `Redist.VirtualCamera.arm64` et enregistrez les filtres arm64, car les filtres x64 ne servent qu'aux applications x64 en émulation. Une application 32 bits n'alimente que les consommateurs 32 bits qui chargent le filtre `.x86` ; voir [Enregistrer le filtre de caméra](#enregistrer-le-filtre-de-camera-une-fois).

## Licences

La caméra virtuelle est un produit commercial et exige une **clé de licence Virtual Camera SDK**. Sans clé valide, la caméra dessine une bande TRIAL sur l'image ; l'image elle-même continue d'être diffusée.

Passez la clé reçue lors de votre achat au constructeur de `VirtualVideoWriter`, comme le fait l'exemple à la place de `"YOUR-LICENSE-KEY"`. Une clé `null` ou une clé erronée laisse la bande TRIAL. Sinon, stockez la clé dans le registre, dans la vue 64 bits ; le filtre la lit à chaque chargement :

```reg
Windows Registry Editor Version 5.00

[HKEY_LOCAL_MACHINE\SOFTWARE\VisioForge\Virtual Camera SDK]
"License"="YOUR-LICENSE-KEY"
```

Une clé écrite par un outil 32 bits dans `WOW6432Node` n'est pas lue. Le constructeur de `VirtualAudioWriter` ne prend aucune clé de licence. Pour les conditions complètes du produit, voir la [page du produit Virtual Camera SDK](https://www.visioforge.com/virtual-camera-sdk).

## Démo

**[Virtual Camera Push Demo](https://github.com/visioforge/.Net-SDK-s-samples/tree/master/Virtual%20Camera%20SDK/WPF/CSharp/Virtual%20Camera%20Push%20Demo)** est une application WPF qui dessine une image animée avec WPF, l'envoie en 1280x720 à 30 fps via `PushFrameBgra`, envoie une tonalité de 440 Hz à la Virtual Audio Card avec `VirtualAudioWriter`, et enregistre les filtres depuis un bouton avec une seule invite UAC. Son code est le pendant WPF de l'exemple console ci-dessus.

## Dépannage

| Ce que vous voyez | Ce que cela signifie |
|---|---|
| **VisioForge Virtual Camera** n'apparaît pas dans la liste des caméras de l'application | Les filtres ne sont pas enregistrés, ou ils l'ont été depuis un dossier qui a été déplacé. Relancez `regsvr32` depuis le dossier actuel de l'application. Vérifiez aussi l'architecture : le consommateur charge la version du filtre qui correspond à sa propre architecture — filtres x64 pour Zoom, OBS et les navigateurs x64, filtres arm64 de `Redist.VirtualCamera.arm64` pour leurs versions natives ARM64 sous Windows ARM64 — alimentée par un processus émetteur x64 ou ARM64 ; une application 32 bits a besoin des filtres `.x86` et d'un processus émetteur 32 bits. |
| La caméra est listée, l'image est noire | Aucun writer n'envoie : `Start` n'a pas été appelé, ou le writer a été arrêté et libéré. Sans writer, la caméra affiche une image noire, ou l'image définie dans `BackgroundImage` ; `StartupEXE` peut lancer votre application quand une application ouvre la caméra. Ce sont tous deux des valeurs REG_SZ sous la même clé `HKLM\SOFTWARE\VisioForge\Virtual Camera SDK`. |
| Une bande TRIAL traverse l'image | Pas de clé de licence valide : passez-la à `VirtualVideoWriter`, ou définissez la valeur `License` du registre dans la vue 64 bits. |
| `Start` lève `InvalidOperationException` | Un autre writer sur le même nom de flux retient encore le flux, ou une application qui lit la caméra le retient avec une autre taille d'image. Libérez l'ancien writer, fermez la caméra dans l'application qui la lit, puis rappelez `Start` un instant plus tard. Pour le Virtual Audio Writer, il en va de même avec une autre fréquence d'échantillonnage, un autre nombre de canaux ou une autre taille d'échantillon : fermez d'abord le microphone dans l'application qui le lit. |
| `PushFrameBgra` ou `PushFrameBgr24` lève `DllNotFoundException` | `VisioForge_MFPX64.dll` (ou sa version x86/ARM64) manque dans le dossier de sortie. Référencez `VisioForge.DotNet.Core.Redist.VirtualCamera.x64` ; il apporte `VisioForge.DotNet.Core.Redist.Shared.x64`, qui contient la DLL. Une application qui n'est pas x64 a aussi besoin de `VisioForge.DotNet.Core.Redist.Shared.x86` ou `.arm64`. |
| Un envoi renvoie `false` | Tous les emplacements de l'anneau étaient occupés, par exemple parce que le consommateur est bloqué ; l'image a été perdue. Au cycle suivant, renvoyez la nouvelle image. |
| L'image dans l'application a une taille différente de celle envoyée | La caméra propose ses propres modes ; l'application en a ouvert un et le filtre a mis l'image à l'échelle. Choisissez 1280x720 à 30 fps dans l'application, comme le writer. |
| L'audio arrive en retard, ou le même son se répète | L'audio est mis en file dans jusqu'à six tampons d'une seconde. Envoyez l'audio en direct en temps réel ; quand `PushSamples` renvoie `false`, renvoyez uniquement la partie située après le décalage précédent en utilisant `BytesWritten`. |

## Documentation associée

- [API push .NET](../../../directshow/virtual-camera-sdk/push-api.md) — la référence de chaque méthode, limite et erreur.
- [Virtual Camera SDK](../../../directshow/virtual-camera-sdk/index.md) — présentation du produit, enregistrement et paramètres sans signal.
- [Virtual Camera Sink](../../mediablocks/Sinks/index.md) — quand un pipeline Media Blocks SDK .NET, et non votre propre moteur de rendu, produit les images.
- [Page du produit Virtual Camera SDK](https://www.visioforge.com/virtual-camera-sdk)
