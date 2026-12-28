# Changelog / Historique

## English

### 0.1.5

- Updates blocked on some Windows PCs: an old expired certificate in the Windows store made the check fail, and the application reported it was “up to date”. Expired certificates are now set aside, backup roots ship with the application (verification always stays on), and a failure says “Could not check”, with a button to the download page. If your old version offers nothing, install this one once by hand.
- More accurate incident reports: a real crash is no longer left out, the computer going to sleep is no longer taken for a freeze, and reports left waiting are sent instead of being erased.

### 0.1.4

- First real run against Finale 27.4 (22 tutorial scores, plus a MIDI file): all exported. Fixes found there:
  the Open/Export boxes filled in by Da Capo itself are no longer reported as unexpected (every score was
  marked “to check”) nor closed by force; progress windows (“MIDI File Status”, conversions) are left alone
  instead of being cancelled; an options box with a text field is no longer mistaken for a file box;
  Finale's start-up window is closed without being reported; “Don't check” is chosen in the update box.

### 0.1.3

- Security: bundled Python 3.14.10 (3.12.10 no longer received security fixes on Windows); the interpreter downloaded at build time is checked against its SHA-256. Incident reports: no more false “watchdog without heartbeat” warning at start-up.

### 0.1.2

- Signed updates: Da Capo installs an update only if its archive is listed in a manifest
  signed by the publisher's key (Ed25519, kept off GitHub); a stolen GitHub access can no longer
  push code to installed copies. The address reached after redirects is checked as well.

### 0.1.1

- Windows: the “File name” box of the modern Save As dialog is now found (it is not where the
  older dialog keeps it). Checked on Windows by driving Notepad end to end.

### 0.1.0

- First version. Finds every Finale score (.mus, .musx) in the chosen folders, makes verified
  safety copies (the originals are never opened), drives Finale to export each copy to MusicXML
  and, optionally, a reference PDF, checks every MusicXML file (parts, bars, notes, lyrics),
  prepares MuseScore files with a PDF to compare, and writes a report. Resumes where it left off.
- Picks the most recent Finale installed (better MusicXML), recognises menus in French and English,
  records every unexpected Finale message, restarts Finale if it hangs.
- Diagnostics: records Finale's menus and windows, to adapt Da Capo to an unknown version.

## Francais

### 0.1.5

- Mises à jour bloquées sur certains Windows : un vieux certificat périmé du magasin de Windows faisait échouer la recherche, et l'application se disait « à jour ». Les certificats périmés sont écartés, des racines de secours sont livrées avec l'application (la vérification reste toujours active), et un échec s'affiche « Impossible de vérifier », avec un bouton vers la page de téléchargement. Si ton ancienne version ne propose rien, installe celle-ci une fois à la main.
- Rapports d'incident plus justes : un vrai plantage n'est plus passé sous silence, la mise en veille de l'ordinateur n'est plus prise pour un gel, et les rapports restés en attente sont envoyés au lieu d'être effacés.

### 0.1.4

- Premier essai réel contre Finale 27.4 (22 partitions de tutoriel, plus un fichier MIDI) : tout est exporté.
  Corrections trouvées à cette occasion : les boîtes Ouvrir / Exporter remplies par Da Capo lui-même ne sont
  plus signalées comme imprévues (toutes les partitions passaient « à vérifier ») ni fermées de force ; les
  fenêtres de progression (« MIDI File Status », conversions) sont laissées tranquilles au lieu d'être
  annulées ; une boîte d'options avec un champ texte n'est plus prise pour une boîte de fichier ; la
  fenêtre de lancement de Finale est refermée sans être signalée ; « Ne pas vérifier » est choisi dans la
  boîte de mise à jour.

### 0.1.3

- Sécurité : Python embarqué 3.14.10 (la 3.12.10 ne recevait plus de correctifs de sécurité sous Windows) ; l'interpréteur téléchargé à la construction est vérifié par son empreinte SHA-256. Rapports d'incident : plus de faux avertissement « vigie sans battement » au démarrage.

### 0.1.2

- Mises à jour signées : Da Capo n'installe plus une mise à jour que si son archive figure
  dans un manifeste signé par la clé de l'éditeur (Ed25519, hors de GitHub) ; un accès GitHub volé
  ne peut plus pousser de code sur les postes. L'adresse atteinte après les redirections est
  vérifiée elle aussi.

### 0.1.1

- Windows : le champ « Nom du fichier » de la boîte Enregistrer sous moderne est trouvé (il n'est
  pas au même endroit que dans l'ancienne). Vérifié sous Windows en pilotant le Bloc-notes de bout en bout.

### 0.1.0

- Première version. Trouve toutes les partitions Finale (.mus, .musx) des dossiers choisis, en fait
  des copies de sécurité vérifiées (les originaux ne sont jamais ouverts), pilote Finale pour
  exporter chaque copie en MusicXML et, au choix, en PDF de référence, relit chaque MusicXML
  (parties, mesures, notes, paroles), prépare les fichiers MuseScore avec un PDF pour comparer, et
  rédige un rapport. Reprend là où il s'était arrêté.
- Choisit le Finale le plus récent installé (MusicXML plus fidèle), reconnaît les menus en français
  et en anglais, consigne chaque message imprévu de Finale, relance Finale s'il se fige.
- Diagnostic : relève les menus et les fenêtres de Finale, pour adapter Da Capo à une version inconnue.
