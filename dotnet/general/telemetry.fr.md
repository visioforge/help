---
title: Télémétrie et collecte de données dans les SDK .NET
description: Ce que les SDK .NET VisioForge signalent lorsqu'un débogueur est attaché, ce qui n'est jamais collecté et comment désactiver la télémétrie.
sidebar_label: Télémétrie et confidentialité
tags:
  - Video Capture SDK
  - Media Player SDK
  - Video Edit SDK
  - Media Blocks SDK
  - .NET
primary_api_classes:
  - VideoCaptureCoreX
  - MediaPlayerCoreX
  - VideoEditCoreX
  - MediaBlocksPipeline

---

# Télémétrie et confidentialité

Chaque moteur expose une propriété `Debug_Telemetry`. Lorsqu'elle vaut `true` **et qu'un débogueur est attaché à votre processus**, le SDK signale ses propres erreurs à VisioForge, afin que les défaillances que vous rencontrez en intégrant le SDK nous parviennent sans que personne ait à ouvrir un ticket, ainsi que les noms des fonctionnalités du SDK que vous utilisez, afin que nous sachions lesquelles comptent pour vous.

Pour les erreurs d'un moteur, les trois conditions sont requises, et toutes sont vérifiées chaque fois qu'un événement serait envoyé ; les erreurs survenant hors d'un moteur ne demandent que les deux dernières (voir ci-dessous) :

- `Debug_Telemetry` vaut `true` (la valeur par défaut).
- `VisioForgeX.Debug_Telemetry` vaut `true` (la valeur par défaut) - l'interrupteur global, voir ci-dessous.
- `System.Diagnostics.Debugger.IsAttached` vaut `true`.

Une application que vous compilez et distribuez à vos utilisateurs s'exécute sans débogueur : **une application publiée n'envoie donc rien** de tout cela ; seule une application sans licence, ou dont la licence ne couvre pas ce qu'elle utilise, envoie les deux [événements d'essai](#evenements-de-la-version-dessai). Détacher le débogueur arrête le signalement immédiatement ; en attacher un en cours de session le démarre.

## Comment la désactiver

Définissez la propriété sur `false` avant de démarrer le moteur :

```csharp
// N'importe lequel des moteurs - VideoCaptureCoreX, VideoCaptureCore, MediaPlayerCoreX,
// MediaPlayerCore, VideoEditCoreX, VideoEditCore, SimplePlayerX,
// LiveVideoCompositor, VideoFrameSource, FrameSource.
core.Debug_Telemetry = false;
```

```csharp
var pipeline = new MediaBlocksPipeline();
pipeline.Debug_Telemetry = false;
```

Pour tout désactiver d'un coup - tous les moteurs, ainsi que les erreurs survenant hors d'un moteur (fabriques de paramètres de source comme `UniversalSourceSettings.CreateAsync`, énumération des périphériques, lecture des informations média) et les exceptions qu'elles lèvent - utilisez l'interrupteur global. Ces erreurs hors moteur ne dépendent que de cet interrupteur, pas de la propriété d'un moteur :

```csharp
VisioForgeX.Debug_Telemetry = false;
```

La propriété peut être définie à tout moment ; ce qui compte, c'est son état à l'instant où l'erreur survient.

## Ce qui est envoyé

- Le nom de la classe et de la méthode ainsi que le niveau de l'événement de journal.
- Le message de journal, débarrassé des identifiants, chemins de fichiers, noms d'hôtes, adresses IP et MAC, identifiants d'appareil, GUID et adresses e-mail.
- Le type d'exception, son message expurgé et les trames de pile. Une trame conserve le nom de la méthode et le numéro de ligne ; le chemin du fichier source est supprimé, car il reflète l'arborescence de votre machine de compilation.
- Jusqu'à 50 lignes de journal précédentes en fil d'Ariane, expurgées de la même façon, ainsi que jusqu'à 30 avertissements et erreurs GStreamer précédents, expurgés de la même façon.
- Lorsqu'un pipeline GStreamer signale une erreur - un `MediaBlocksPipeline`, ou celui sur lequel tourne `VideoCaptureCoreX` ou `MediaPlayerCoreX` -, la première erreur de ce type de chaque pipeline au cours d'une exécution (un moteur peut en faire tourner plusieurs) emporte le graphe de ce pipeline : le type et le nom de chaque élément, la façon dont les éléments sont reliés, le format média de chaque liaison (par exemple `video/x-raw, format=NV12, width=1920, height=1080`), l'état des éléments, et les valeurs non par défaut des pads que GStreamer inscrit dans le graphe, comme la position d'une entrée de mixeur. Les propriétés des éléments - là où se trouvent les noms de fichiers, les URL et les noms d'appareils - en sont exclues, et le graphe est expurgé de la même façon que les messages.
- La version du SDK et si le SDK lui-même est une build debug ou release, le runtime .NET, la description du système d'exploitation, l'architecture du processus, le framework cible, le nom du moteur et un identifiant aléatoire régénéré à chaque démarrage du processus.
- Au démarrage d'un moteur ou d'un pipeline, ou lors d'une tentative de démarrage, les noms des fonctionnalités du SDK qu'il utilise : le moteur (`VideoCaptureCoreX`, `MediaBlocksPipeline`, ...), les noms de types SDK de ses blocs, de son format de sortie et de son mode (`MP4OutputBlock`, `VideoCaptureMode.VideoCapture`, ...). Les deux conditions sont vérifiées au démarrage du moteur. Chaque nom est envoyé une seule fois par processus et par moteur (de nouveau au démarrage suivant si l'envoi a échoué), avec l'indication du type de build du SDK lui-même (debug ou release). Seuls les types déclarés par le SDK sont nommés : une classe à vous, comme un bloc personnalisé, n'est jamais signalée.

## Ce qui n'est jamais envoyé

- Vos paramètres : hormis le mode du moteur ainsi que les formats média et les valeurs de pads du graphe de pipeline mentionnés ci-dessus, aucune valeur de propriété d'un bloc, d'une source, d'une sortie ou d'un moteur n'est envoyée. La liste de fonctionnalités ne nomme que des types du SDK ; elle ne décrit pas la façon dont vous les avez connectés ou configurés.
- Les noms ou chemins de fichiers.
- Les identifiants d'appareil : chemins d'instance PnP, moniker DirectShow et GUID.
- L'identité de l'utilisateur, sous quelque forme que ce soit.
- Les variables d'environnement.
- Le contenu multimédia - ni images, ni échantillons, ni captures.
- Aucun identifiant survivant à un redémarrage. L'identifiant aléatoire sert uniquement à regrouper les événements d'une session de débogage, et il disparaît à la fin du processus.

Une chose que cette liste ne promet pas : un message d'erreur nomme souvent l'élément ou le codec concerné - « Failed to link h264parse to qtmux » en est un exemple typique -, si bien que des noms d'éléments et de codecs apparaissent bel et bien dans les messages signalés. Ce qui n'est jamais envoyé, c'est une description de votre configuration au-delà du graphe d'un pipeline en échec ; ce qui est envoyé, c'est le texte de l'erreur elle-même.

La charge utile ne contient aucun objet utilisateur ni aucune adresse IP. La connexion elle-même révèle nécessairement votre adresse au serveur, qui est configuré pour l'écarter plutôt que de la conserver avec l'événement.

## Ce qui est signalé

Le niveau de journalisation du SDK détermine ce qui peut être signalé :

- Avec `Debug_Mode` **désactivé**, le SDK ne journalise que les erreurs : elles sont donc la seule chose qui puisse être envoyée, et les fils d'Ariane ne contiennent que les avertissements et erreurs propres à GStreamer.
- Avec `Debug_Mode` **activé**, le SDK journalise à partir de `Debug`. Les avertissements et les erreurs sont signalés ; les lignes de débogage et d'information ne sont conservées que comme fils d'Ariane attachés à l'erreur suivante.
- Dès qu'un moteur ou un pipeline dont `Debug_Telemetry` est activé démarre sous un débogueur, le niveau de journalisation par défaut de GStreamer passe des erreurs aux avertissements pour le reste du processus, sauf si vous avez donné à `VisioForgeX.DebugLevel` une valeur autre que sa valeur par défaut. Le SDK ne transmet ces avertissements qu'aux fils d'Ariane, pas à votre sortie de débogage ; la sortie console propre à GStreamer (stderr) les affiche toutefois.

## Où cela va

Les rapports sont envoyés en HTTPS à `https://telemetry.visioforge.org`, un serveur exploité par VisioForge. Les avertissements sont mis en file d'attente et délivrés par un thread d'arrière-plan : en journaliser un ne coûte donc rien au thread appelant. Une erreur, c'est différent : le thread qui l'a journalisée attend jusqu'à 300 millisecondes la fin de l'envoi, car « Arrêter le débogage » tue le processus et la dernière erreur est celle qui compte. Passé ce délai, le thread poursuit son exécution et la requête se termine en arrière-plan. Si le réseau est indisponible, ou si le plafond de fréquence d'envoi est atteint, le rapport est abandonné plutôt que réessayé indéfiniment.

Les noms de fonctionnalités sont envoyés en HTTPS à `https://analytics.visioforge.org`, un serveur d'analyse distinct exploité par VisioForge, depuis une tâche d'arrière-plan qui ne retarde jamais l'appelant. Un envoi qui échoue n'est pas réessayé en arrière-plan ; ses noms sont renvoyés au prochain démarrage du moteur. Ce serveur ne conserve aucune adresse IP : il dérive de la connexion un hachage quotidien anonyme, et le sel de ce hachage est supprimé au bout de deux jours.

La première fois qu'un processus envoie quelque chose, le SDK écrit une ligne indiquant ce qui est envoyé, où, et comment le désactiver, à la fois dans le journal et dans la sortie de débogage.

## Événements de la version d'essai

Tant que le SDK fonctionne en version d'essai (aucun certificat de licence, ou un certificat qui ne couvre pas ce que l'on demande au moteur), il envoie deux événements anonymes, avec ou sans débogueur, afin que nous puissions compter les essais :

- `trial_started`, une fois, quand l'essai de 30 jours commence pour un compte utilisateur sur un ordinateur.
- `trial_expired`, une fois par compte utilisateur, la première fois qu'un moteur refuse de démarrer parce que l'essai est terminé.

Chacun porte le nom de l'événement, le moteur qui a vérifié l'essai (par exemple `VideoCaptureCoreX`), la version du SDK (seule une build de publication du SDK les envoie), la famille du système d'exploitation (Windows, macOS, Linux, Android, iOS, macCatalyst) et l'architecture, ainsi que le runtime .NET. Rien d'autre : ni nom d'ordinateur, ni nom d'utilisateur, ni chemin, ni nom d'application, ni données de licence, et aucun identifiant : chaque événement en porte un aléatoire qui lui est propre. Sur Android, iOS et dans une application macOS ou Mac Catalyst en bac à sable, l'essai, et donc chaque événement, appartient à l'application et non à l'appareil.

Ils partent en HTTPS vers `https://analytics.visioforge.org`, le serveur qui reçoit les noms des fonctionnalités, depuis une tâche en arrière-plan : la vérification de l'essai ne l'attend pas et un envoi échoué n'est pas retenté : un processus qui se termine aussitôt peut donc ne jamais l'envoyer. Une application dont la licence couvre ce qu'elle utilise ne les envoie jamais, ni sur votre ordinateur ni sur ceux de vos utilisateurs.

Pour les désactiver, définissez l'interrupteur global avant le démarrage du premier moteur :

```csharp
VisioForgeX.Debug_Telemetry = false;
```

Ou bien, pour un processus dont vous ne modifiez pas le code (un serveur de build qui exécute vos tests, par exemple), donnez la valeur `0` à la variable d'environnement `VISIOFORGE_TRIALREPORT`.

## Rapports d'installation

En dehors de la télémétrie de débogage décrite ci-dessus, les programmes d'installation VisioForge ci-dessous signalent une installation, afin que nous puissions compter les installations de chaque produit et voir quels programmes d'installation échouent :

- Les programmes d'installation Windows (le SDK .NET ; FFMPEG Source, VLC Source, RTSP, Video Encryption SDK et les Encoding et Processing Filters Packs ; les SDK Delphi et ActiveX All-in-One) indiquent si l'installation a commencé, s'est terminée, a échoué ou a été annulée, le produit, sa version et s'il s'agit d'une première installation ou d'une mise à niveau. Chacun de ces programmes d'installation affiche la case « Send an anonymous installation report to VisioForge » sur la page où vous acceptez la licence, cochée par défaut ; décochez-la et rien n'est envoyé. Pour une installation sans l'assistant d'installation (silencieuse, passive ou avec interface de base), lancez le programme d'installation avec `INSTALLREPORT=0` sur la ligne de commande.
- Le package macOS signale une installation terminée, le produit et sa version. Pour le désactiver, créez le fichier `/Users/Shared/VisioForge/no-install-report` avant l'installation.
- Le package Unity signale, avec la version du package, la première ouverture dans l'éditeur Unity d'un projet qui le contient : une fois par dossier de projet pour chaque compte utilisateur. Il demande d'abord, une seule fois, par un avis avec les boutons Send et Don't send ; Don't send n'envoie rien. Il n'envoie rien en mode batch (CI) ni lorsque la variable d'environnement `VISIOFORGE_INSTALLREPORT` vaut `0`. Définissez la variable avant la première ouverture du projet, dans l'environnement avec lequel l'éditeur Unity ou Unity Hub démarre - une variable d'environnement utilisateur sous Windows, `launchctl setenv VISIOFORGE_INSTALLREPORT 0` sous macOS (perdue à la déconnexion ou au redémarrage : redéfinissez-la avant d'ouvrir un nouveau projet) - puis redémarrez Unity Hub. Un dossier de projet ouvert pendant que la variable vaut `0` n'est jamais signalé pour ce compte utilisateur, même une fois la variable supprimée.

Le rapport part par HTTPS vers `https://www.visioforge.com/api/installer-report` et ne contient rien d'autre : aucun nom, nom d'utilisateur, nom d'ordinateur, chemin de fichier ni autre identifiant. Comme toute requête web, il parvient au serveur depuis votre adresse IP, qui n'est pas enregistrée avec le rapport ni transmise à des tiers. Les rapports sont comptés dans Google Analytics. Si un rapport ne peut pas être envoyé, l'installation n'est pas affectée. Les packages NuGet et les redistribuables que vous livrez avec votre application n'en envoient jamais.

## Voir aussi

- [Envoi des journaux](sendlogs.md) - collecter le journal de débogage complet pour le support
- [Politique de confidentialité](https://www.visioforge.com/privacy-policy) - la politique d'entreprise dont relève cette fonctionnalité
