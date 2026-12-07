---
title: Licences Developer vs Release — échec de validation
description: Les licences Release ne peuvent pas être utilisées avec un débogueur, et les Developer l'exigent. Utilisez le bon fichier .vflicense et corrigez l'erreur.
sidebar_label: Licences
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

# Licences Developer vs Release : pourquoi la validation échoue avec un débogueur

Un fichier de licence VisioForge est soit une licence **Developer**, soit une licence **Release**, et le SDK refuse une licence dont le type ne correspond pas à la façon dont le processus s'exécute : une licence Release est refusée lorsqu'un débogueur est attaché, et une licence Developer est refusée lorsqu'il ne l'est pas. C'est le débogueur qui compte, pas la configuration Debug ou Release de votre projet.

## Les messages d'erreur

Avec une licence Release et un débogueur attaché :

```text
Release licenses cannot be used while a debugger is attached. Use a Developer license while debugging, or run the application without a debugger. See https://www.visioforge.com/help/docs/dotnet/general/licensing/ for details.
```

Avec une licence Developer et sans débogueur :

```text
Developer licenses require a debugger to be attached. Run the application under a debugger while developing, or use a Release license for production. See https://www.visioforge.com/help/docs/dotnet/general/licensing/ for details.
```

Le moteur écrit le texte sous la forme `License validation failed: …` et considère la licence comme non valide : le SDK revient à la version d'essai de 30 jours — le filigrane d'essai apparaît — et refuse de démarrer une fois l'essai terminé. Lorsque l'essai a déjà expiré, les moteurs Video Capture SDK .NET, Media Player SDK .NET et Video Edit SDK .NET disposant d'une vue vidéo attachée affichent aussi le message dans une boîte de dialogue avant de refuser de démarrer. Sans vue vidéo — comme dans Media Blocks SDK .NET, les vues à rappel (callback) et `PhotoCaptureView` — le message est uniquement consigné dans le journal ; `PhotoCaptureView` ne dessine en outre pas le filigrane d'essai.

## Licence Developer vs Release

| | Licence Developer | Licence Release |
|---|---|---|
| Pour quoi | le développement et le débogage | l'application que vous distribuez à vos utilisateurs |
| Débogueur | un débogueur doit être attaché, sinon la licence est refusée | aucun débogueur, sinon la licence est refusée |
| Activation | activation en ligne requise, nombre limité de machines de développement | aucune, fonctionne entièrement hors ligne |
| Certificat | `.vflicense` avec `"type": "Developer"` | `.vflicense` avec `"type": "Release"` |

Les deux fichiers arrivent dans le même e-mail d'achat, en pièces jointes `.vflicense` séparées. Une licence communautaire gratuite est délivrée de la même façon.

## Que faire

- **Déboguer votre application :** chargez le fichier Developer `.vflicense` avant de démarrer le moteur, puis exécutez avec le débogueur comme d'habitude.
- **Exécuter localement sans débogueur :** chargez le fichier Release `.vflicense` ; utilisez **Démarrer sans débogage** (Ctrl+F5 dans Visual Studio) uniquement avec le certificat Release, car une licence Developer exige un débogueur attaché.
- **Distribuer l'application :** chargez le fichier Release `.vflicense`. Une application distribuée s'exécute sans débogueur : une licence Developer y est donc refusée et l'application revient à la version d'essai.

Chaque instance du moteur charge le certificat elle-même, avant de démarrer :

```csharp
var licensePath = System.IO.Path.Combine(System.AppContext.BaseDirectory, "your.vflicense");
await capture.SetLicenseCertificateAsync(System.IO.File.ReadAllBytes(licensePath));
```

## D'où viennent les licences

- Chaque pack de licence payante contient les fichiers `.vflicense` Developer et Release ; l'e-mail de livraison indique lequel utiliser dans chaque cas : [Comment enregistrer un produit acheté](https://www.visioforge.com/fr/how-to-register-purchased-product).
- Une licence communautaire gratuite, avec les deux fichiers, est disponible sur [Licence communautaire](https://www.visioforge.com/fr/community-license) ; elle conserve le filigrane d'essai et le logo VisioForge sur la vidéo.
- Les éditions et leur contenu sont décrits sur la page [Licences](https://www.visioforge.com/fr/licensing).

## Voir aussi

- [Télémétrie et confidentialité](telemetry.md) — ce que le SDK signale lorsqu'un débogueur est attaché.
- [Résolution des problèmes](troubleshooting.md) — les autres erreurs les plus fréquentes des clients.
