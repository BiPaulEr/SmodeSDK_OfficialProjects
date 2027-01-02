# 2027 : le projet modèle et ses briques

Depuis le 23/12/2026, ce dossier reçoit le travail nouveau : `ProjetModele.project`, le modèle de tous les spectacles à venir, et les briques qu'il référence. Subkultur, Festival et MainReferenceProject sont d'anciennes versions. Les projets de test restent dans `../Tests/`.

Tout ce qui suit est lu dans les fichiers le 23/12 : `ProjetModele.project/.content`, les briques, la config Engine de ce PC. ❔ = déduit, pas vérifié dans Smode.

## 1. Le dossier

```
2027/
├─ README.md                       ce document
├─ ProjetModele.project/           le projet modèle (.content = le projet, en texte)
├─ Audio/
│   └─ AubioReactifSystem.compo    brique audio : énergie, BPM, vitesse, rapports OSC (+ .bin : ses données)
├─ 2DModifier/
│   ├─ 2DModifierOrchestrator.2dm        orchestrateur vidéo : effets 2D au hasard, au rythme de la musique
│   ├─ 2DModifierBandsOrchestrator.2dm   sa version Bands : lit aussi « Aubio Bands »
│   └─ 30th movie look.2dm               un look couleur, utilisé par les deux orchestrateurs vidéo
├─ Laser/
│   └─ LaserBrique.compo           brique laser : une image devient des lignes laser
├─ Led/
│   ├─ Led_160_400_Vertical_Orchestrator.compo        orchestrateur LED : fabrique l'image 160 x 400 des LED
│   └─ Led_160_400_Vertical_BandsOrchestrator.compo   sa version Bands
├─ Utility/
│   └─ OrchestratorMidi.compo      boîtier MIDI, glissé dans chaque orchestrateur (jamais dans le projet)
└─ GrandMa/
    ├─ Subkulture_fixtures.csv          les 5 fixtures grandMA : nom, type, univers, canaux, position x y z
    └─ Subkulture_types_fixtures.json   les 3 types : MINIWASH710 (RGBW), MS60 (roue de couleurs), BLZSTROBE (RVB)

(.versions/, dans 3 dossiers : les sauvegardes automatiques de Smode)
```

## 2. Les mots

| Mot | Ce que c'est |
|---|---|
| Brique | Un fichier `.compo` ou `.2dm` que le projet **référence** : il le lit sans le copier. Une correction de brique arrive dans tous les spectacles. |
| Content map | Une image du projet, de taille fixe. Les calques dessinent dedans ; les sorties, la surface et les fixtures la lisent. |
| Élément partagé | Une image calculée une seule fois, que plusieurs calques lisent. |
| Banque de liens | Une liste de liens : une valeur (la source) recopiée sur une ou plusieurs cibles. |
| Orchestrateur | Un « Random System » : il change tout seul les effets, au rythme de l'énergie et du BPM. |
| Numero et Menu | Chaque orchestrateur a un Numero (1 à 5). Le potard Menu choisit celui qui écoute le MIDI. 99 = sourd, et pas d'onglet dans OscSoftware. |
| Copie maître | Pour chaque brique, Smode fait tourner une copie de plus, avec les valeurs du fichier. C'est pourquoi les briques sont enregistrées éteintes (« Actif » éteint, Numero 99) : le projet les allume. |

## 3. Le schéma du projet

```
ProjetModele.project                       Smode 15.1618, 24 images/s
│
├─ Outil du projet
│   └─ GrandmaFixtureConfig    lit 2027/GrandMa/Subkulture_fixtures.csv et Subkulture_types_fixtures.json
│                              remplit "GrandMaFixturesGroup" et "GrandMaFixturesBank" ; couleurs lues dans "Main"
│
├─ Content maps
│   ├─ "Main"   2048 x 1080    la vidéo : lue par la surface, le laser, les fixtures grandMA
│   ├─ "LedV"   16 x 40        zones VL1..VL8 (+ une zone "CUBE12" que rien ne lit)
│   └─ "Cube"   48 x 20        zones "Cube1" et "Cube2", 8 zones C1..C8 chacune
├─ Processor "VideoOutput1"    4096 x 2160, montre "Main"
│
├─ Stage
│   ├─ Outils : "Laser Output 1"   device "LAser" ; vise "Laser Projector" et "MainSurface"
│   │           "Line Field"       reçoit les lignes laser, pour de futurs effets Line
│   ├─ Surface "MainSurface"                 plan 2,70 x 1,52 m              <- "Main"
│   ├─ Vidéoprojecteur "Laser Projector"     le modèle optique du laser (la calibration)
│   ├─ [éteint] Groupe "LedVertical"
│   │     ├─ FixtureTypeBank "BarresLeds"    L1..L8, 40 LED verticales       <- zones VL1..VL8 de "LedV"
│   │     │                                  Send Through DMX "GrandMaArtNet", décoché
│   │     └─ "LedVerticalLeft" (barres L1..L4) et "LedVerticalRight" (barres L5..L8)
│   ├─ [allumé] Groupe "Cubes"
│   │     ├─ FixtureTypeBank (sans nom)      16 bandes C1-F1..C8-B2, 20 LED  <- zones C1..C8 de "Cube"
│   │     │                                  Send Through DMX "LEDs", coché
│   │     └─ Groupe "Cubes" : "Cube1" (univers 0) et "Cube2" (univers 5), chacun "Front" + "Back"
│   ├─ Groupe "GrandMaFixturesGroup"         LMW710 1, RMW710 3, MS60 1, MS60 6, BLZStrobe 1
│   │                                        univers 1, canaux 6 / 20 / 34 / 47 / 55
│   └─ FixtureTypeBank "GrandMaFixturesBank" BLZSTROBE, MINIWASH710, MS60    <- "Main"
│
├─ Sorties
│   ├─ "Main"          -> "GrandMaFixtureMapper"   couleurs en Art-Net vers la grandMA
│   └─ "VideoOutput1"  -> "MainVideoOutput"        une fenêtre ; sans elle, le laser reste noir
│
└─ Master scene (« Show » dans Smode)
    ├─ Outils
    │   ├─ "Lis-moi"               note : le mode d'emploi court
    │   ├─ "Aubio Analyzer"        l'analyse du son (frame 1024, hop 256)
    │   ├─ "Aubio Bands"           graves, médiums, aigus ; lit "Aubio Analyzer"
    │   ├─ "AudioLinks"            banque de liens : le son vers les orchestrateurs et l'OSC (§4)
    │   ├─ "Menu"                  banque : "Menu" (0 à l'ouverture), "Menu MIDI brut", états "Menu 1".."Menu 5"
    │   ├─ "Menu MIDI"             banque de liens, un seul lien : Pocket Control CC 11 -> le Menu
    │   ├─ "General", "General Report", "ReportGeneral"     le rapport /Smode/ReportGeneral
    │   ├─ "GrandMaOSCSenderEnergy", "GrandMaOSCSenderBPM", "GrandMaOSCSenderSectioChange"   les /audio/*
    │   └─ Éléments partagés
    │       ├─ "MainSurfaceShared"   compo 2048 x 1080, vide : tes vidéos et ta timeline
    │       ├─ "LED16x400"           compo 160 x 400
    │       │     ├─ [allumé] "Led 16x40 - Numero 2 (Led_160_400_Vertical_Orchestrator)"
    │       │     │             référence 2027/Led/Led_160_400_Vertical_Orchestrator.compo
    │       │     └─ [éteint] "Led 16x40 Bands - Numero 1, off (Led_160_400_Vertical_BandsOrchestrator)"
    │       │                   référence 2027/Led/Led_160_400_Vertical_BandsOrchestrator.compo
    │       └─ "Image Laser"         "MainSurfaceShared" recadrée, masquée par "LED16x400"
    ├─ Timeline principale (TimelineCue, vide)
    └─ Calques
        ├─ [allumé] "Audio"               référence 2027/Audio/AubioReactifSystem.compo      -> "Main"
        │             Actif allumé ; Analyzer, Analyzer BPM = "Aubio Analyzer" ; Audio Bands Bar Phase = "Aubio Bands"
        ├─ [allumé] "LedVertical"         compo 160 x 400 : "MainSurfaceShared" masquée par "LED16x400"
        │                                                                         -> "LedV" et "Cube"
        ├─ [allumé] "MainSurfaceOutput"   compo 2048 x 1080 : "MainSurfaceShared" + 2 modificateurs -> "Main"
        │             ├─ [allumé] "2D Modifier - Numero 3 (2DModifierOrchestrator)"
        │             │             référence 2027/2DModifier/2DModifierOrchestrator.2dm
        │             └─ [éteint] "2D Modifier Bands - Numero 4, off (2DModifierBandsOrchestrator)"
        │                           référence 2027/2DModifier/2DModifierBandsOrchestrator.2dm
        └─ [allumé] "Laser"               référence 2027/Laser/LaserBrique.compo             -> "Main"
                      Image LED = "Image Laser" ; Laser Output = "Laser Output 1" ; Line Field = "Line Field"
                      Actif et Source LED allumés ; Source Pose et Voir les lignes éteints ;
                      Points ou lignes = lignes ; Masque alpha coché
```

Les 4 orchestrateurs ont les mêmes réglages : Energy -> CDP / CS / CBT Proba = 0,5 / 0,2 / 0,1, Manual Mode décoché, Menu = 0. Les deux versions Bands ont en plus le pointeur Audio Bands = "Aubio Bands". Le Menu 5 reste libre. L'audio : BPM = Aubio, vitesse = Bar Phase -> Speed, Standard Deviation Factor = 3.

## 4. Les flux

**Le son et le MIDI**

```
🎤 entrée audio de Smode ─► "Aubio Analyzer" ─► "Aubio Bands" ─► pointeur Audio Bands des 2 versions Bands
                                │ (pointeurs)        │
                                ▼                    ▼
                     calque "Audio" = AubioReactifSystem.compo
                        │  ├─► /Smode/ReportEnergy, /Smode/ReportBPM, /Smode/ReportSpeed ─► « Osc sender »
                        │  sorties : Energy, Energy Ordonnanceur, Bar Phase, BPM, Speed, EnergyChgtDetector
                        ▼
                     banque de liens "AudioLinks"
                        ├─ "EnergyChgtDetector -> 4 orchestrators + /audio/section_change"
                        ├─ "Energy -> 4 orchestrators"
                        ├─ "Bar Phase -> 4 orchestrators"
                        ├─ "Energy Ordonnanceur -> /audio/energy"
                        ├─ "Track level -> Speed Energy" (allumé), "Energy (video) -> Speed Energy" (éteint) : la source de l'état "Energy -> Speed", un seul allumé à la fois
                        ├─ "BPM -> /audio/bpm"
                        └─ "Speed -> main timeline speed (off, as in Subkultur)"   [éteint]

/audio/section_change, /audio/energy, /audio/bpm ─► « OscGrandMa » ─► OrdonnanceurBridge ─► grandMA3 (cues)

🎛️ Pocket Control CC 11 ─► "Menu MIDI" ─► "Menu MIDI brut" (0..127) ─► état "Menu 1".."Menu 5" ─► "Menu" (1..5)
     "Menu" ─┬─► le Menu des 4 orchestrateurs
             └─► "General" ─► "General Report" ─► "ReportGeneral" (/Smode/ReportGeneral) ─► « Osc sender »

Dans chaque orchestrateur, OrchestratorMidi.compo lit la Pocket et le MidiMix, seulement si Numero = Menu.
Chaque orchestrateur envoie /Smode/ReportRandomSystem ─► « Osc sender » ─► OscSoftware.
```

**Les images**

```
"MainSurfaceShared" (tes vidéos)
 ├─► calque "MainSurfaceOutput" + 2D Modifier n°3 ─────────────► "Main"
 ├─► calque "LedVertical", masqué par "LED16x400" ─┬─► "LedV" ─► Stage "LedVertical" [éteint]
 │                                                 └─► "Cube" ─► Stage "Cubes" ─► DMX, device « LEDs »
 └─► "Image Laser", masquée par "LED16x400" ─► calque "Laser" ─┬─► "Laser Output 1" ─► « LAser » (DAC Ether Dream)
                                                               └─► "Line Field" (aucun effet Line dans le modèle)
"LED16x400" = l'orchestrateur LED n°2 : la forme des LED, qui sert de masque.

"Main" ─► "VideoOutput1" ─► « MainVideoOutput » (fenêtre)
"Main" ─► « GrandMaFixtureMapper » : la couleur de "Main" à la place de chaque fixture ─► « GrandMaArtNet » ─► grandMA3
```

**Les devices.** Ils vivent dans la config Engine de ce PC (`Engine_15_1618.configuration`), pas dans le projet.

| Device | Sorte | Va vers |
|---|---|---|
| « Osc sender » | OSC | OscSoftware, 127.0.0.1:13000 |
| « OscGrandMa » | OSC | OrdonnanceurBridge, 192.168.1.199:9000 |
| « GrandMaArtNet » | Art-Net | grandMA3, 192.168.1.199:6454 |
| « GrandMaFixtureMapper » | sortie (plugin) | « Fixture Config » = le GrandmaFixtureConfig du modèle ; Art-Net par « GrandMaArtNet » |
| « MainVideoOutput » | sortie vidéo | une fenêtre |
| « LAser » | DAC Ether Dream | MAC 66:e6:37:a5:d8:6a |
| « Pocket Control », « MidiMix » | MIDI USB | — |
| « LEDs » | DMX des Cubes | **absent de la config** : à créer pour allumer les Cubes |

## 5. Pour un nouveau spectacle

1. **Copie** le dossier `2027/ProjetModele.project` dans `2027/`, sous le nom du spectacle (par exemple `2027/MonShow.project`). Les chemins des briques partent de la racine de la bibliothèque (`2027/Led/...`) : la copie les retrouve sans rien changer.
2. **Supprime** ce qui ne sert pas : le matériel absent, et une version de chaque orchestrateur (classique ou Bands). Pour un orchestrateur supprimé, retire aussi ses 3 cibles dans « AudioLinks » et sa cible dans « Menu ». Si tu gardes une version Bands, allume-la : elle est enregistrée éteinte.
3. **Place le matériel en 3D** (tableau ci-dessous).
4. **Mets tes vidéos** dans « MainSurfaceShared ».
5. **Règle** la résolution de « Main », les fichiers de fixtures du lieu (« Fixtures CSV » et « Fixture Types JSON » de GrandmaFixtureConfig) et la calibration du laser (« Laser Projector »).
6. **Règle les probas** de chaque orchestrateur dans le projet, jamais dans la brique.
7. **Vérifie** : Numeros uniques de 1 à 5, jamais 99 ; « Actif » allumé sur « Audio » et « Laser » ; dans les devices de Smode, le « Fixture Config » de « GrandMaFixtureMapper » vise le GrandmaFixtureConfig du spectacle. La copie garde son identifiant : il devrait suivre ❔.
8. **Teste** (niveau 1). Ferme Smode avant : un seul Smode à la fois. Dans PowerShell, depuis `C:\ProgramData\Smode SDK\src\Plugins` :
   ```
   pwsh -NoProfile -File tests\SmodeProjectTest.ps1 -Project C:\Users\PaulE\Documents\Smode\OfficialSmodeBackUpSDK\2027\<Show>.project
   ```
   Le script ouvre le projet dans Smode (80 s environ), le referme et lit le journal. Code de sortie 0 = réussi. Les messages qui dépendent de la machine (MIDI ou DAC débranché, device absent) ne comptent pas. Ensuite, les essais à la main de `../TestsAFaireALaMain.md`. Joue.

**Où placer chaque matériel**

| Matériel | Où tu le places |
|---|---|
| Écran vidéo | Stage → « MainSurface » : position, orientation, taille du plan. |
| Laser | Stage → « Laser Projector » : position et optique. C'est la calibration, à refaire par lieu. |
| Barres LED verticales | Stage → « LedVertical » → « LedVerticalLeft », « LedVerticalRight ». |
| Cubes LED | Stage → « Cubes » → « Cube1 », « Cube2 ». |
| Fixtures grandMA | **Dans le CSV** (colonnes x, y, z), pas dans le Stage. Puis « Reload » sur GrandmaFixtureConfig : il réécrit « GrandMaFixturesGroup » et recalcule où chaque fixture prend sa couleur dans « Main ». |
| Vidéoprojecteurs | Pas encore dans le modèle. Le seul vidéoprojecteur du Stage est « Laser Projector », le modèle optique du laser. |

## 6. Ce que le fichier dit autrement que les fiches

Le `.content` fait foi.
- `/audio/energy` part de « Energy Ordonnanceur », une énergie plus lente que « Energy ». La fiche (§2) écrit « Energy ».
- La note « Lis-moi » dit encore de copier le modèle « à la racine de la bibliothèque ». Depuis le 23/12, c'est dans `2027/` (fiche, §3).
- « LedVertical » : la fiche donne le device « GrandMaArtNet ». Le nom y est, mais Send Through DMX est décoché sur « BarresLeds », et le groupe est éteint. Pour s'en servir : allumer le groupe et cocher Send Through DMX ❔.

## 7. Pour aller plus loin

- [La fiche du modèle](../ProjetModele_Conception.md) : le but, les règles, les tests.
- [Les références](../MainReferenceProject_README.md) : ce qui passe entre le projet et une brique.
- [La brique laser](../LaserBrique_Conception.md) et [la brique MIDI, le Menu et les Numeros](../OrchestratorMidi_Conception.md).
- [La chaîne couleur grandMA](../Tests/GrandMa/README.md) : comment ça marche, les deux fichiers, les erreurs, et son projet de test `Tests/GrandmaTest.project`.
- [La carte du système](../CarteDuSysteme.md) : machines, ports, OSC, grandMA.
- [Les tests à la main](../TestsAFaireALaMain.md).
