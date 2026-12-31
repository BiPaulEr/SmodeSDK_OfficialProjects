# Carte du système — état au 21/12/2026

Ce document décrit **le système tel qu'il est aujourd'hui** : le show `Subkultur.project`, les fichiers qu'il référence, les 8 plugins, OrdonnanceurBridge, OscSoftware et GrandMA3. Il dit ensuite ce qui cloche et ce qui reste à faire.

> ⚠️ **Subkultur est le show le plus récent, mais il est en retard sur les plugins.** Il n'utilise pas AudioBands, et son laser est celui d'avant, alors que le laser peut maintenant prendre la détection de pose. Cette carte décrit Subkultur tel qu'il est. Le système à jour sera un nouveau projet, fait à la fin (section 7, étape 4).

> ✅ **Mise à jour du 22/12 au soir.** Subkultur a été nettoyé : à l'ouverture dans Smode R15, **70 lignes d'erreur sont tombées à 4**. Restent 3 lignes de Topology au format R14, qui partiront au réenregistrement en R15, et « Missing Laser Output ». Le détail est dans la section 6, et les décisions dans [A_valider.md](A_valider.md), section 4. Commits : 059eeac, d728f7e, fe01452, 14fb0d3, et le correctif des lignes `tempo`.

> 📁 **Rangement du 23/12.** Le travail nouveau est dans `2027/` : le projet modèle `2027/ProjetModele.project` et ses briques (`2027/Audio`, `2027/2DModifier`, `2027/Laser`, `2027/Led`, `2027/Utility`, `2027/GrandMa`). Subkultur pointe aussi vers ces briques : les chemins `2026/...` de cette carte qui les citent ont été mis à jour. Les projets de test sont dans `Tests/`. Subkultur, Festival et MainReferenceProject sont d'anciennes versions.

> 🎵 **Mise à jour du 31/12, projet modèle seulement.** Dans `2027/ProjetModele.project`, l'outil « Aubio Structure » dit ce que fait la musique, et l'Ordonnanceur suit cet état au lieu de le calculer. Trois adresses de plus partent vers lui : `/audio/state`, `/audio/section` et `/audio/track_energy` (tableau OSC, section 4). Subkultur n'a pas changé : avec la nouvelle version de l'Ordonnanceur, il ne lui envoie pas d'état.

Sources : les graphes Graphify des plugins, d'OrdonnanceurBridge et d'OscSoftware, le code, les fichiers de projet (lus, pas ouverts dans Smode) et la configuration Smode (`%APPDATA%\Smode SDK\configurations\Engine_15_1618.configuration`). Le graphe du SDK était en cours de régénération.

Légende : ✅ branché et actif · ⚠️ incohérent ou à vérifier · ❌ cassé · 🔇 éteint ou muet · 💤 jamais utilisé · ❔ déduit, pas vérifié

Complément : [MainReferenceProject_README.md](MainReferenceProject_README.md) explique les références (ce qui passe entre un parent et un fichier référencé).

---

## 1. Vue d'ensemble

```
 🎛️ Pocket Control (USB)     🎛️ MIDI Mix (USB)      🎤 Audio « System Virtual Line (MSI Sound Tune) »
          │                         │                              │
          ▼                         ▼                              ▼
┌──────────────────────── PC « MSI » 192.168.1.200 ─────────────────────────────────────┐
│ SMODE — Subkultur.project (enregistré avec le SDK 14.1015)                             │
│                                                                                       │
│  🎧 AubioReactifSystem.compo ── banque AudioLinks ──► 🎲 2DModifierOrchestrator.2dm ×3 │
│     énergie, BPM, vitesse,      (Energy, Bar Phase,       🟩 Led_160_400_Vertical_         │
│     rapports JSON               EnergyChgtDetector)      Orchestrator.compo            │
│                                                                                       │
│  📺 Vidéos (TimelineCue) → cartes Main / Mannequin1 / Mannequin2 → MainVideoOutput     │
│  🔦 Laser : 2027/Laser/LaserBrique.compo + « Laser Output 1 »                          │
│  💡 GrandmaFixtureConfig + sortie « GrandMA Fixture Mapper » (réactivée)               │
│  💡 Cubes LED → device Art-Net « Led » (selon le spectacle)                            │
│                                                                                       │
│  🖥️ OscSoftware ◄── OSC JSON sur 127.0.0.1:13000 ── rapports /Smode/Report…            │
└───────────────────────────────────────────────────────────────────────────────────────┘
        │ OSC → 192.168.1.199:9000 : /audio/bpm ✅, /audio/section_change ✅, /audio/energy ✅
        │ Art-Net → 192.168.1.199:6454 (device réactivé le 21/12 ✅)
        ▼
┌──────────────────── PC 192.168.1.199 (confirmé, peut changer) ─────────────────────────┐
│  🧠 OrdonnanceurBridge : états SILENCE / INTRO / AMBIANCE / BUILD / PEAK / BREAK        │
│        └─ OSC /cmd → 127.0.0.1:8000 : « Goto Cue … », « FaderMaster … At … »           │
│  💡 GrandMA3 → MiniWash710 ×2, MS60 ×2, BLZ Strobe                                     │
└───────────────────────────────────────────────────────────────────────────────────────┘

 🔦 DAC Ether Dream « LAser » (UDP 7654 / TCP 7765) — rien ne lui envoie dans Subkultur
```

En une phrase : **Smode analyse l'audio et fait tourner les Random Systems (vidéo, LED), il envoie des rapports à OscSoftware et deux valeurs à l'Ordonnanceur, qui pilote GrandMA3**. Le laser est encore à l'ancien format (R14). L'Art-Net et le Fixture Mapper sont réactivés depuis le 21/12. Les devices DMX/Art-Net changent d'un spectacle à l'autre : la configuration n'est pas la même partout.

---

## 2. Machines, logiciels et ports

| Machine | Logiciel | Écoute | Envoie à |
|---|---|---|---|
| PC « MSI » 192.168.1.200 | Smode | audio, MIDI USB | OscSoftware (127.0.0.1:13000), Ordonnanceur (192.168.1.199:9000), Art-Net (192.168.1.199:6454), Ether Dream |
| PC « MSI » | OscSoftware | UDP **127.0.0.1:13000** (local seulement) | — (n'envoie rien) |
| 192.168.1.199 (confirmé, peut changer) | OrdonnanceurBridge | **0.0.0.0:9000** (`/audio/*`), **0.0.0.0:9001** (retours GrandMA3) | GrandMA3 **127.0.0.1:8000** |
| 192.168.1.199 (confirmé, peut changer) | GrandMA3 | OSC :8000, Art-Net :6454 | — |
| réseau | DAC Ether Dream | annonce UDP 7654, flux TCP 7765 | — |
| PC « MSI » | serveur StreamDiffusion (tests seulement) | TCP 127.0.0.1:4191 | — |

Devices déclarés dans la config Smode :

| Device | Type | Adresse | État |
|---|---|---|---|
| Osc sender | OSC | → 127.0.0.1:13000 | ✅ |
| OscGrandMa | OSC | 192.168.1.200:13001 → 192.168.1.199:9000 | ✅ |
| GrandMaArtNet | Art-Net | → 192.168.1.199:6454 | ✅ réactivé le 21/12 (`mute = false`) |
| GrandMaFixtureMapper | sortie vidéo (plugin) | Art-Net via GrandMaArtNet | ✅ réactivé le 21/12 (`mute = false`) |
| LAser | Ether Dream | MAC 66:e6:37:a5:d8:6a | ✅ déclaré |
| Pocket Control | MIDI USB (vid 0218) | — | ✅ |
| MidiMix | MIDI USB « MIDI Mix » (vid 09e8) | — | ✅ |
| Video Input 1 | caméra « HD Camera 1 » | — | ✅ |
| « Led », « Control 2 » | DMX | **absents de la config** | ❌ utilisés par Subkultur |

---

## 3. Ce que contient Subkultur

| Élément | Fichier | Mode | Va vers |
|---|---|---|---|
| Calque audio (sans nom) | `2027/Audio/AubioReactifSystem.compo` | instance | carte Main (ne dessine rien d'utile, sert à faire tourner l'analyse) |
| SharedElement « LED16x400 » | `2027/Led/Led_160_400_Vertical_Orchestrator.compo` | instance dans une compo 160×400 | masque de « LedVertical » et de « Laser » |
| Calque « MainSurfaceOutput » | MainSurfaceShared + `2027/2DModifier/2DModifierOrchestrator.2dm` | **2DModifierOrchestrator n°1** | carte Main |
| Calque « Mannequin1Output » | Mannequin1Shared + 2DModifierOrchestrator | **2DModifierOrchestrator n°2** | carte Mannequin1 |
| Calque « [Mannequin2Output » | Mannequin2Shared + 2DModifierOrchestrator | **2DModifierOrchestrator n°3** | carte Mannequin2 |
| Calque « LedVertical » | MainSurfaceShared masqué par LED16x400 | partagé | cartes LedV et Cube |
| Calque « Laser » | `2027/Laser/LaserBrique.compo` (hub laser), image = élément partagé « Image Laser » (MainSurfaceShared masqué par LED16x400) | instance | carte Main, « Laser Output 1 » |
| Tool GrandmaFixtureConfig | `2027/GrandMa/Subkulture_fixtures.csv` + `Subkulture_types_fixtures.json` | — | sortie GrandMaFixtureMapper |

Les vidéos : une TimelineCue joue « VideoExplorateur » (compo intégrée « Live_V2_Ignare_album_1 », vidéos HAP EXplorateur1), « VideoMannequin1 » (`mannequin.hap.mov`) et « VideoMannequin2 ». 2DModifierOrchestrator référence lui-même `30th movie look.2dm` (Standard Pack).

Sorties vidéo : processeur « VideoOutput1 » 4096×2160 = Main + deux vidéoprojecteurs « VP 1 M1 » et « VP 1 M2 » (mannequins) → **MainVideoOutput** (fenêtre). Surfaces du Stage : MainSurface 2,70 × 1,52 m ← Main ; deux surfaces mannequins.

---

## 4. Les flux, par type

### 🎧 Audio → valeurs (dans `AubioReactifSystem.compo`)

```
🎤 entrée audio
 ├─ AudioEnergyExtractor (objet Smode, PAS Aubio), 22–5069 Hz
 │    └─ Energy ──► StandardDeviationLinkModifier ──► DetectionFilter (max 0,93 Hz) ──► EnergyChgtDetector
 ├─ AubioAnalyzerDevice (frame 1024, hop 256)
 │    ├─ bpm ──► « BPM » (si la banque « BPM State » = Aubio)
 │    ├─ beatPhaseSlow ──► Bar Phase  ❌ cette variable n'existe plus dans le plugin
 │    └─ AubioColor ──► Hue / Exposure / Contraste / Saturation (exposés, 💤 non utilisés par Subkultur)
 ├─ ManualBPMDetector (tap tempo, Pocket CC1/CC2) ──► « BPM » (si « BPM State » = Manual)
 │    └─ longueur de boucle ──► FunctionCue « Bar Phase » ──► Bar Phase
 └─ Vitesse : banque « VideoSpeedState » (Manual / Energy / BPM / Bar Phase)
      └─ Main Timeline Speed ──► pointeur exposé « Speed Target » ──► paramètre « Speed » de Subkultur (🔇 inactif) ──► TimelineCue
```

- ✅ Subkultur choisit **« Aubio » pour le BPM** et **« Bar Phase -> Speed » pour la vitesse** (vérifié dans les fichiers le 22/12). Le choix ne se fait pas par un numéro d'état. Subkultur envoie 1, c'est-à-dire 100 %, aux paramètres exposés « BPM State Current State Index » et « VideoSpeedState Current State Index ». Dans la compo, une courbe transforme ce pourcentage en état : 0 % donne le premier état, 100 % le dernier.
  - Banque « BPM State » : Manual, Aubio. 100 % donne Aubio.
  - Banque « VideoSpeedState » : Manual SPeed, Energy -> Speed, BPM -> Speed, Bar Phase -> Speed. 100 % donne Bar Phase -> Speed.
  - En jeu, le CC4 du MIDI Mix (« Speed State ») peut changer l'état de la vitesse. Aujourd'hui le MIDI Mix ne s'ouvre pas, donc ce réglage reste.
- **AubioBands et AubioEnergy ne sont pas dans le show.** On ne les trouve que dans `2DModifier/VideoModifierBandsOrchestrator.compo` (test du BandsParameterBankBridge).

La banque **AudioLinks** de Subkultur distribue les valeurs exposées par l'audio :

| Source | Cibles |
|---|---|
| EnergyChgtDetector | 2DModifierOrchestrator ×3, Led_160_400_Vertical_Orchestrator, OSC `/audio/section_change` → Ordonnanceur ✅ |
| Energy | 2DModifierOrchestrator ×3, Led_160_400_Vertical_Orchestrator, OSC `/audio/energy` → Ordonnanceur (✅ émetteur réactivé) |
| Bar Phase | 2DModifierOrchestrator ×3, Led_160_400_Vertical_Orchestrator |
| « BPM » | OSC `/audio/bpm` → Ordonnanceur ✅ |
| ❌ source disparue (@4cf69c4d…) | vitesse de la TimelineCue |

### 🎲 Random Systems (dans Smode)

Chaque **2DModifierOrchestrator.2dm** (×3) et **Led_160_400_Vertical_Orchestrator.compo** contient la même mécanique, du plugin AudioReactiveStructureTool :

```
Energy ──► ProbabilityTriggerLinkModifier ──► déclencheurs CDP / CS / CBT ─┐
Bar Phase  ──► TriggerProbabilityModifier     ──► déclencheurs Invert / Shape ─┤
MIDI Pocket (CC 6–10, 26–31) ─────────────────────────────────────────────┤
                                                                          ▼
          VirtualParameterBankOrchestrator « Orchestrator » (+ navigateurs aléatoires)
                 │ choisit le projet (banque), les slots qui bougent, leur intensité, l'état
                 ▼
          BPMParameterBankBridge « Bridge » (phase = Bar Phase) ──► paramètres des effets
          BPMSlotFunction Invert / Shape ──► forme des courbes des slots
                 │
          ListObjectStateUi ──► OSC /Smode/ReportRandomSystem ──► OscSoftware
```

- CDP, CS, CBT correspondent probablement aux déclencheurs de l'orchestrateur Change Duo Parameter, Change State et Change Bank Trigger ❔.
- Banques de 2DModifierOrchestrator : Glitch_1, Curtains_2, Zoom_Alpha_3, Paperizer_4, AddRenderer_5.
- Banques de Led_160_400_Vertical_Orchestrator : H/V, Spectrum, Waveform, Stack, plus une banque d'états de couleur.
- Probabilités réglées par Subkultur : 2DModifierOrchestrator n°1 CDP/CS/CBT = 0,8 / 0,5 / 0,1 ; n°2 et n°3 = 0,5 / 0,2 / 0,1 ; Led_160_400_Vertical_Orchestrator = 0,5 / 0,2 / 0,1.

### 🎛️ MIDI

Subkultur lui-même n'a **aucun lien MIDI** : tout est dans les fichiers référencés.

| Contrôleur | CC | Rôle | Où |
|---|---|---|---|
| Pocket | 1, 2, 64, 14 | tap tempo : start, record, restart Bar Phase, valeur BPM | audio |
| Pocket | 4 | choix de l'état de vitesse (MidiToActionModifier) | audio |
| Pocket | 5, 15, 16, 23 | facteurs de vitesse, vitesse manuelle, répétitions | audio |
| Pocket | 67 | « BPM System Reset » | audio ❌ pas de cible |
| Pocket | 6, 7, 8 | probabilités Energy → CDP / CS / CBT | 2DModifierOrchestrator ×3 + Led_160_400_Vertical_Orchestrator |
| Pocket | 9, 10 | probabilités Bar Phase → Invert / Modificator | 2DModifierOrchestrator ×3 + Led_160_400_Vertical_Orchestrator |
| Pocket | 26–31 | CDP, CS, CBT, Invert, Shape, répétitions | 2DModifierOrchestrator ×3 + Led_160_400_Vertical_Orchestrator |
| MIDI Mix | 25, 50, 28 | détecteur d'énergie : Hz max, facteur d'écart type, mode | audio |
| MIDI Mix | 56, 58, 59 | LED : proba de changement de couleur, StackBuffer | Led_160_400_Vertical_Orchestrator |
| MIDI Mix | 60 | état de couleur LED (MidiToActionModifier) | Led_160_400_Vertical_Orchestrator |
| MIDI Mix | 22 | « Led16_40 Act » | Led_160_400_Vertical_Orchestrator ❌ pas de cible |

**Chaque potard Pocket 6–10 et 26–31 pilote 4 Random Systems à la fois** (les trois 2DModifierOrchestrator et Led_160_400_Vertical_Orchestrator).

### 📡 OSC

Aucun projet ne **reçoit** d'OSC : Smode ne fait qu'envoyer.

| Adresse | Envoyé par | Vers | Lu par | État |
|---|---|---|---|---|
| `/Smode/ReportEnergy` (JSON) | audio, « Report Energy » | 127.0.0.1:13000 | OscSoftware, onglet Energy | ✅ |
| `/Smode/ReportEnergy` (JSON) : état, énergie du morceau, les 3 courbes des changements vidéo (force, rythme, notes) | ProjetModele : groupe Audio, « Report Structure » | 127.0.0.1:13000 | OscSoftware, onglet Energy | ✅ depuis le 31/12, absent de Subkultur |
| `/Smode/ReportBPM` (JSON) | audio, « Report BPM » | 127.0.0.1:13000 | OscSoftware, onglet BPM | ✅ |
| `/Smode/ReportSpeed` (JSON) | audio, « Report Speed » | 127.0.0.1:13000 | OscSoftware, onglet Speed | ✅ |
| `/Smode/ReportRandomSystem` (JSON) | 2DModifierOrchestrator ×3 et Led_160_400_Vertical_Orchestrator (pareil pour leurs variantes Bands), chacun avec son Identifier, son Numero, et les clés Mode (« Parameters » / « Manual ») et Activation (« active » / « inactive ») | 127.0.0.1:13000 | OscSoftware, un onglet par Identifier | ✅ |
| `/Smode/ReportHighFrequencySystem` | seulement l'ancien `AudioReactifSystem.compo` (MainReference) | 127.0.0.1:13000 | onglet HighFrequency | 💤 vide avec Subkultur |
| `/Smode/ReportGeneral` (JSON, clé `Menu`) | Subkultur, ListObjectStateUi « General » | 127.0.0.1:13000 | OscSoftware : change d'onglet automatiquement | ✅ |
| `/audio/bpm` (entier) | AudioLinks « BPM » | 192.168.1.199:9000 | Ordonnanceur | ✅ |
| `/audio/section_change` | AudioLinks EnergyChgtDetector | 192.168.1.199:9000 | Ordonnanceur | ✅ |
| `/audio/energy` (réel) | AudioLinks Energy | 192.168.1.199:9000 | Ordonnanceur | ✅ |
| `/audio/state` (entier, 0 à 4), `/audio/section` (1 ou 2), `/audio/track_energy` (réel) | ProjetModele : groupe Audio, « Aubio Structure » | 127.0.0.1:9000 (OscGrandMaLocal) | Ordonnanceur | ✅ depuis le 31/12, absents de Subkultur |
| `/cmd` « Goto Cue x.y Fade f Page 1 Executor 202 » | Ordonnanceur, à chaque changement d'état | 127.0.0.1:8000 | GrandMA3 | ✅ |
| `/cmd` « FaderMaster Page 1.209 At \<énergie\> » | Ordonnanceur, 25 fois/s | 127.0.0.1:8000 | GrandMA3 | ✅ |
| `/cmd` « FaderMaster Page 1.210 At BPM \<bpm\> » | Ordonnanceur, quand le BPM change | 127.0.0.1:8000 | GrandMA3 (Speed1, tempo entier) | ✅ |
| `/cmd` « Master 3.2 At BPM \<bpm÷2\> » et « Master 3.3 At BPM \<bpm÷4\> » | Ordonnanceur, quand le BPM change | 127.0.0.1:8000 | GrandMA3 (Speed2 ½, Speed3 ¼) | ✅ commande testée sur onPC |

Formats différents : OscSoftware attend une **chaîne JSON** (il ignore les nombres), l'Ordonnanceur attend des **nombres OSC**.

L'Ordonnanceur n'utilise les `/audio/*` que si sa source est sur « Input ». États → cues GrandMA3 (la colonne « Entrée » décrit la version du 22/12 ; depuis le 31/12, l'état vient de Smode, et BREAK suit un PEAK de plus de 16 mesures) :

| État | Cues | Entrée |
|---|---|---|
| SILENCE | 0.1 | énergie < 0,05 |
| INTRO | 1.1 | < 0,10 |
| AMBIANCE | 2.1–2.3 | < 0,45 |
| BUILD | 3.1–3.2 | ≥ 0,45 |
| PEAK | 4.1–4.2 | section_change + énergie > 0,75 + délai depuis le dernier PEAK |
| BREAK | 5.1–5.3 | sortie de PEAK |

### 💡 Lumières : DMX, Art-Net, GrandMA3

Deux chemins vers les projecteurs :

1. **Les cues** : l'Ordonnanceur envoie à GrandMA3 « Goto Cue » et les deux FaderMaster (énergie et BPM).
2. **Les couleurs** : Smode lit les pixels de la carte Main à la position de chaque projecteur (GrandmaFixtureConfig + sortie GrandMA Fixture Mapper) et les envoie en Art-Net. GrandMA3 fusionne les deux en HTP (voir `2026/GrandMa/merge_artnet_couleur_grandma3.md`).

| Groupe dans le Stage | Fixtures | Univers | Device | État |
|---|---|---|---|---|
| GrandMaFixturesGroup | LMW710 1, RMW710 3, MS60 1, MS60 6, BLZStrobe 1 | 1 (canaux 6, 20, 34, 47, 55) | sortie GrandMA Fixture Mapper → GrandMaArtNet | 🔇 sortie inactive + 2 devices muets |
| Cubes (16 bandes × 20 LED) | Cube1 C1–C8 F1/F2/B1/B2, Cube2 | 0 et **5** | Remote Control « Led » | ❌ device non défini |
| LedVertical (barres L1–L8, 40 LED) | L1–L4 / L5–L8 | 0 / 1 | Remote Control « Control 2 » | 🔇 groupe inactif, ❌ device non défini |

Tel que les fichiers sont enregistrés, **aucun Art-Net ne sort de Smode** ❔ (à confirmer en ouvrant le show).

### 🔦 Laser

Depuis le 22/12 (79a37ed), le hub laser `2027/Laser/LaserBrique.compo` :

```
Calque « Laser » (sur Main) = 2027/Laser/LaserBrique.compo   (Actif, Source LED ; Source Pose éteinte)
   ├─ Image LED ◄── élément partagé « Image Laser » (MainSurface masquée par LED16x400)
   └─ Laser Renderer ──► « Laser Output 1 » (device « LAser ») ──► DAC
Dans le projet : « Laser Output 1 », « Line Field », « Laser Projector » (pointeurs donnés à la brique)
```

- Main sort sur MainVideoOutput (active) : sans sortie vidéo active, le laser reste noir.
- ❔ Pas encore essayé avec le vrai DAC.
- La carte « Laser » 256×256 de Subkultur n'est utilisée par rien 💤. On s'en servira le jour où des effets Line modifieront Main.

### 🎨 Hors du show

| Quoi | Où |
|---|---|
| StreamDiffusion | `Tests/SDBridgeTest.project` (image en entrée) |
| Human Pose, Line Field, effets Line | `Tests/LaserTest.project`, `Tests/LaserPoseTest.project` |
| AubioBands, AubioEnergy, BandsParameterBankBridge | `2026/2DModifier/VideoModifierBandsOrchestrator.compo` + `2027/2DModifier/2DModifierBandsOrchestrator.2dm` |
| Autres shows | `MainReferenceProject.project` (ancien audio `AudioReactifSystem.compo`, VideoModifier.2dm, Led_16_40_Vertical.compo), `Festival.project` |

### 🖥️ Afficheurs

| Afficheur | Montre | Reçoit |
|---|---|---|
| OscSoftware (PC MSI) | onglets Speed, Energy, BPM, HighFrequency, RS Laser, RS Led 16x40, RS 2D/3D, RS Video, RS Mask Binaire | `/Smode/Report…` en JSON |
| Interface de l'Ordonnanceur | courbe d'énergie sur 20 s, état, historique des commandes GrandMA3 | `/audio/*` |
| Widgets Smode | dans les projets MainReference (VideoRS, LedRS) | — |

---

## 5. Les plugins : où ils servent

| Plugin | Objets principaux | Dans Subkultur ? | Réseau |
|---|---|---|---|
| AubioAnalyzer | AubioAnalyzerDevice, AubioColor, AubioEnergy, AubioBands, ExpSmoothModifier | ✅ Device + Color (audio) ; Bands/Energy 💤 | aucun |
| AudioReactiveStructureTool | Orchestrator, Bridges BPM/Bands, navigateurs, Invert/Shape, DefaultValue, modificateurs de liens | ✅ 2DModifierOrchestrator ×3, Led_160_400_Vertical_Orchestrator, audio | aucun |
| LiveControlTools | ManualBPMDetector, BPM/EnergyToSpeed, IncrementalModifier, MidiToActionModifier, ListObjectStateUi | ✅ audio, 2DModifierOrchestrator, Led_160_400_Vertical_Orchestrator | aucun (l'OSC passe par les envoyeurs de Smode) |
| VideoToGeometry | Texture Lines, Human Pose | ✅ Texture Lines dans `LaserBrique.compo` (Source LED) ; Human Pose 💤 (Source Pose éteinte) | aucun |
| EtherDreamLaser | Laser Output, Laser Renderer, device Ether Dream | ✅ `LaserBrique.compo` et « Laser Output 1 » (22/12) ; ❔ pas essayé avec le DAC | LAN : UDP 7654, TCP 7765 |
| VideoFX | Line Field, Line Field Renderer, effets Line | 💤 | aucun |
| GrandmaFixtureMapper | GrandmaFixtureConfig, sortie GrandMA Fixture Mapper | ⚠️ config présente, sortie éteinte | Art-Net via le device Smode |
| StreamDiffusionBridge | StreamDiffusion | 💤 | local 127.0.0.1:4191 |

Liens entre plugins : BandsParameterBankBridge lit AubioBands **par nom** de variable ; les géométries (Texture Lines, Human Pose) alimentent Laser Renderer et Line Field Renderer dans le même calque de géométrie ; Laser Renderer → Laser Output et Line Field Renderer → Line Field passent par des pointeurs.

---

## 6. État des lieux

### ❌ Cassé

1. **Laser dans Subkultur** : ✅ corrigé le 22/12 (14fb0d3). Le Laser Renderer de `Laser2DModifier.2dm` est au format R15, les 5 paramètres morts sont supprimés, et un paramètre « Laser Output » (pointeur) attend d'être rempli. ✅ Depuis le 22/12 au soir (79a37ed), Subkultur passe par `2027/Laser/LaserBrique.compo`, avec « Laser Output 1 » dans le projet : plus de « Missing Laser Output ».
2. **Bar Phase depuis Aubio** : ✅ corrigé le 22/12 (059eeac). Bar Phase lit `AubioBands.barPhase`, une mesure de 4 temps.
3. **Vitesse de la timeline** : ✅ corrigé le 22/12 (fe01452, 14fb0d3). `AubioReactifSystem.compo` publie « Speed », et le lien d'AudioLinks la lit. Ce lien est **inactif**, comme avant : l'activer suffit pour que l'audio pilote la timeline.
4. **Devices DMX** : ✅ « Control 2 » pointe sur « GrandMaArtNet » (d728f7e). ⏳ « Led » s'appelle maintenant « LEDs », et ce device reste à créer dans Smode.
5. **Liens MIDI sans cible** : Pocket CC67, MIDI Mix CC22, et la banque « Led16x40 Pocket To RS » de Led_160_400_Vertical_Orchestrator (tous ses liens). ⏳ Ils partiront avec la brique MIDI partagée (A_valider.md, section 4).
6. MainReference : ✅ le pointeur « High Frequency -> ColorBank » a disparu avec le passage à `AubioReactifSystem.compo` (fe01452).

### 🔍 Vu en ouvrant Subkultur dans Smode R15 (21/12, 23 h 18)

Subkultur a été ouvert tel quel dans Smode 15.1618, puis fermé sans enregistrer. Le fichier n'a pas bougé, et la machine 192.168.1.199 était éteinte, donc rien n'est parti vers GrandMA3. Voici ce que dit le log :

| Message du log | Où | Ce que ça veut dire |
|---|---|---|
| `Could not find class "AudioEnergyExtractor"` | `AubioReactifSystem.compo` | ❌ **La classe Smode qui calcule l'énergie n'existe pas dans Smode SDK R15.** Elle a pu être retirée, renommée ou être absente de l'édition SDK ❔. En R15, toute la chaîne énergie est donc morte : Energy, détecteur de changement, `/audio/section_change`, ReportEnergy. ✅ Remplacée par AubioEnergy le 22/12 (059eeac). |
| `Unknown variable restartWithActivation in ManualBPMDetector` | `AubioReactifSystem.compo` | ✅ Rien de perdu : la variable a été retirée du plugin le 18/11, parce qu'elle ne servait à rien. Ligne supprimée le 22/12 (fe01452). |
| `Unknown variable device / generator / uvwrap in LaserGeometryRenderer`, `Laser Renderer Missing Laser Output` | `Laser2DModifier.2dm` | ✅ Format R15 depuis le 22/12 (14fb0d3). « Missing Laser Output » reste tant qu'il n'y a pas de Laser Output dans le show (accepté). |
| `Wrong type: expected string, found weakPointer` + `StandalonePlayer loading failure` ×2 | `2DModifierOrchestrator.2dm`, lecteurs de Bad TV et Glitch Shifter (banque « Glitch_1 ») | ✅ Corrigé le 22/12. La cause était un champ `tempo` vide, écrit par R14 sous une forme que R15 ne lit plus. R15 remplaçait donc les deux lecteurs par des lecteurs par défaut. Ligne supprimée : ils rechargent tes réglages. |
| `UID Conflict` ×34 sur « Invert », « Shape », « Default Value » | références chargées par le show | ✅ Corrigé le 22/12 (d728f7e). Les orchestrateurs exposaient Invert et Shape deux fois, comme paramètres de banque et comme outils. « Expose » est décoché sur les outils. |
| `Could not find device Led` | Cubes | ⏳ Devenu « LEDs » le 22/12 : le device reste à créer dans Smode (ignoré par les tests, car il dépend de la machine). |
| `Source doesn't have a type`, `Target "<Disconnected>" has no value` | AudioLinks, Energy Midi Links (MusicMeanExtractor, CC 28), Speed → Main Timeline Speed, 5 paramètres de Laser2DModifier | ✅ Tous corrigés le 22/12 : 0 ligne « Disconnected » et 0 « Source doesn't have a type » au dernier test. |
| `Topology -> MSI (172.25.0.1) Preferred address not found` | Topology | ✅ Remise sur 192.168.1.200 le 22/12. Le message reste tant que le PC n'a pas cette adresse, et 3 lignes R14 partiront au réenregistrement en R15. |
| `Project Timebase 25/1 does not match requested frame rate 24/1` | Pipeline | ✅ Subkultur passé à 24 images/s le 22/12. |
| `echoing_void_cubes.mp4 timeout` toutes les 3 s, viewport « Waiting for the engine thread » | **bibliothèque SmodeVideo (V:)**, pas Subkultur | ❌ Smode fabrique la vignette de ce mp4 à chaque ouverture. Le moteur reste bloqué, **quel que soit le projet ouvert**. |

`beatPhaseSlow` n'apparaît pas dans le log : un lien qui vise une variable disparue ne produit pas forcément d'erreur.

Ignoré, car cela dépend de la machine : MIDI Mix et Pocket non branchés, DAC « LAser » absent, lignes de licence `CmAccess`, `FFmpegProxyArtefactGenerator` du Standard Pack de Smode.

### 🔇 Éteint ou muet : où exactement

- ✅ **Émetteur OSC `/audio/energy`** vers l'Ordonnanceur : élément « GrandMaOSCSenderEnergy » de Subkultur, à côté de GrandMaOSCSenderBPM et GrandMaOSCSenderSectioChange. Il est réactivé (plus de `activation = "inactive"`).
- ✅ **Device Art-Net « GrandMaArtNet »** et **sortie « GrandMaFixtureMapper »** : les Mute étaient des tests temporaires. Ils ont été réactivés le 21/12 dans `Engine_15_1618.configuration` (lignes 40 et 164, `mute = false`). Ce sont des réglages de la machine, pas du projet.
- **GrandmaFixturesGroup** : sa sortie est inactive dans Subkultur.
- Paramètre « Speed » de Subkultur inactif : la vitesse calculée par l'audio n'atteint pas la TimelineCue.
- Groupe LedVertical inactif.

### ⚠️ Incohérent

- **Étiquettes MIDI fausses** : « C1C17/18/19 » = en réalité CC6/7/8 ; « CDP C1C27 » pilote CS ; « Modificator C1C30 » pilote Shape.
- **Un potard pilote 4 Random Systems** (Pocket 6–10, 26–31). C'est voulu, mais à repenser. Le potard servait à choisir un random state et à faire varier la fréquence (énergie et probabilité de fréquence). C'était avant l'orchestrateur et AudioBands.
- ✅ **Identifiants des orchestrateurs** : chacun envoie un nom tiré de son Numero (« 2D Modifier 3 »…), OscSoftware leur donne un onglet chacun.
- **Deux fichiers audio** qui ont divergé : ✅ depuis le 22/12, MainReferenceProject et Subkultur chargent tous les deux `AubioReactifSystem.compo` (fe01452). `AudioReactifSystem.compo` ne sert plus.
- **OscSoftware** : ✅ depuis le 22/12, un onglet porte le nom exact de l'identifiant reçu (onglets dynamiques). Subkultur envoie `/Smode/ReportGeneral` avec la clé `Menu` : l'onglet suit le menu de la brique MIDI.
- **Ordonnanceur** : son README dit que l'entrée est simulée et qu'il envoie `/audio/*` (faux : il envoie `/cmd`) ; executor par défaut 201 dans l'interface, 101 dans `grandma3_command_preview.py` ; faders 209/210 dans le code, 103/104 dans les tests et un commentaire.
- **Type** : `BPMParameterBankBridge.bpmPhase` attend un Percentage, `AubioAnalyzerDevice.beatPhase` est un PositiveReal, alors que le README d'AubioAnalyzer dit de les relier ❔ (`AubioBands.beatPhase` est bien un Percentage).
- **Docs périmées** : README d'EtherDreamLaser (décrit Line Field et effets, passés dans VideoFX), CLAUDE.md d'OscSoftware (un seul onglet RS, threads…).
- Subkultur est enregistré avec le **SDK 14.1015**.

### 💤 Pas utilisé

- `2026/Utils/RandomSystemMidiLinkTemplate.compo` : référencé par aucun fichier. Il a été **copié-collé** dans 2DModifierOrchestrator et Led_160_400_Vertical_Orchestrator, et les copies ont divergé. Ses cibles « Link To Real RS Trigger » sont vides et son identifiant « Ui RS Report » est rejeté par OscSoftware.
- Cartes « Dummy » et « Laser » de Subkultur.
- Sorties d'AubioColor (Hue, Exposure…) : exposées, non reliées.
- AubioBands, AubioEnergy, BandsParameterBankBridge : seulement dans un test.
- `AubioAnalyser.compo` : référencé par rien.
- Onglets HighFrequency et RS Laser / 2D-3D / Mask Binaire d'OscSoftware : rien ne les alimente avec Subkultur.

---

## 7. Ce qui reste à faire

> 📍 **Où on en est (22/12 au soir).**
> - Étapes 1 à 3 : faites pour l'essentiel. Subkultur s'ouvre avec 4 lignes d'erreur au lieu de 70, et un seul fichier audio sert partout.
> - Il reste le **template MIDI**, qui sera remplacé par une brique partagée, et les gestes à faire dans Smode : device « LEDs », Laser Output, réenregistrement en R15.
> - Étape 4 : découpée en 5 chantiers, dans cet ordre : brique MIDI, bus audio, laser, rapports OSC, projet modèle. Les règles et l'ordre sont dans [A_valider.md](A_valider.md), section 4.
> - (22/12, fin d'après-midi) Les 5 chantiers sont faits. Le **projet modèle** existe : `ProjetModele.project`, à copier pour chaque spectacle (conception : [ProjetModele_Conception.md](ProjetModele_Conception.md)). Il reste les tests à la main : [TestsAFaireALaMain.md](TestsAFaireALaMain.md).
> - Le texte ci-dessous est le plan d'origine.

Dans l'ordre que tu as donné :

1. **Tests niveau 1** — chaque plugin a un projet de test qui s'ouvre sans erreur avec les bonnes classes. Ajouter Subkultur lui-même à la liste : il révélera les classes et variables disparues (comme `beatPhaseSlow`).
2. **Références** — mettre `Laser2DModifier.2dm` au format R15 (pointeurs « Laser Output » et « Line Field »), créer Laser Output et Line Field dans Subkultur, tester le show avec ses références.
3. **Assainir** :
   - template MIDI : un seul fichier référencé au lieu de copies, étiquettes = vrais CC, liens morts supprimés, choisir quels Random Systems chaque potard pilote ;
   - audio : réparer `beatPhaseSlow` et la source disparue de la vitesse, choisir un seul fichier audio ;
   - OSC : un identifiant par instance de 2DModifierOrchestrator, décider de `/audio/energy`, aligner les identifiants et les onglets d'OscSoftware. ⚠️ Règle : tout changement d'adresse OSC, de clé de rapport JSON ou d'échelle de valeur dans un projet du show se reporte aussi dans les logiciels qui reçoivent : OscSoftware (`OscController.py`, tables de correspondance par rapport) et OrdonnanceurBridge (`osc_receiver.py`). Les projets de test ne sont pas concernés ;
   - DMX : renommer les devices pour qu'on comprenne à quoi ils servent. « Led » devient « LEDs ». « Control 2 », c'est le GrandMA en Art-Net : il pointera sur « GrandMaArtNet » (décidé le 22/12) ;
   - 24 images/s partout, y compris Subkultur, qui est à 25 aujourd'hui (décidé le 22/12) ;
   - adresse du PC : on **garde 192.168.1.200** pour le show (décidé le 22/12). Seule la Topology de Subkultur est à remettre sur cette adresse. La config Engine (devices « OscGrandMa » et « GrandMaArtNet ») est déjà sur .200 ;
   - audio : **AudioBands va dans `AubioReactifSystem.compo`**, avec AubioEnergy. Tout l'audio est à un seul endroit, exposé en paramètres aux parents, qui le relient par des liens (décidé le 22/12) ;
   - OscSoftware : chaque 2DModifierOrchestrator envoie son propre nom et a son propre onglet (décidé le 22/12). Pour l'instant, OscSoftware reste organisé par modes, avec des noms écrits dans son code : ce lien avec Smode n'est pas grave. On le rendra plus libre plus tard. Puis une passe de design, en **page web servie par OscSoftware**, pour la voir sur un téléphone ou une tablette, ce que PyQt ne permet pas (décidé le 22/12) ;
   - un seul fichier audio, `AubioReactifSystem.compo`, avec AubioEnergy partout (décidé le 22/12). MainReferenceProject le chargera à la place de l'ancien `AudioReactifSystem.compo` ;
   - docs : README d'EtherDreamLaser, README de l'Ordonnanceur, CLAUDE.md d'OscSoftware ;
   - réenregistrer Subkultur en R15 une fois les tests passés.
4. **Nouveau projet de référence : le système à jour** (à la fin). On repart de MainReferenceProject ou de Subkultur (❔ à choisir) pour faire un projet propre qui représente le système actuel :
   - l'audio : AubioEnergy (bande 30–5000 Hz), AudioBands ;
   - le laser actuel : Line Field, effets Line, Laser Output, détection de pose ;
   - à repenser à ce moment-là : les émetteurs OSC, les extracteurs, et la gestion des paramètres (banques, expositions, liens).

   Ce projet aura sa propre fiche, à côté de cette carte. Cette carte reste la description de l'existant.

### Questions — réponses du 21/12

- ✅ 192.168.1.199 fait tourner l'Ordonnanceur et GrandMA3, pour l'instant ; ça peut changer.
- ✅ Le potard qui pilote 4 Random Systems est voulu. ❔ **À repenser** : à quoi doit-il servir depuis l'orchestrateur et AudioBands ?
- ✅ Les Mute du Fixture Mapper et de l'Art-Net étaient des tests : ils sont réactivés. `/audio/energy` coupé : pas grave.
- ✅ Les Cubes LED étaient envoyés par un node Art-Net branché aux LED. Rien n'est branché en ce moment, donc le device « Led » manquant n'est pas un problème pour l'instant.
- ✅ Énergie en R15 : `AudioEnergyExtractor` n'existe plus. On le remplace par **AubioEnergy**, qui a les modes smooth, uv meter, pulse, ultra pulse et ultra pulse + decrease (`energyMode`). Il faudra repointer les sources des liens.
- ❔ Les 34 « UID Conflict » : origine inconnue, à chercher.
- ✅ Les mp4 qui bloquaient le moteur : la bibliothèque SmodeVideo est passée en **lecture seule**, et les vignettes sont coupées (21/12). Aucun fichier n'a été déplacé (voir section 8).

---

## 8. Les tests : ce qui est décidé, ce qui reste à décider

> 📍 **Où on en est (22/12, nuit).** Le niveau 1 est fait.
> - Les **8 projets de plugin réussissent** : 0 erreur à l'ouverture dans Smode R15. Ils sont dans `<Plugin>\tests\smode\`, et le script commun est `tests\SmodeProjectTest.ps1`.
> - **Subkultur échoue, comme prévu** : on retrouve la liste de la section 6, plus deux nouveautés (la Topology au format R14, et une compo « 30th movie look » sans résolution).
> - Commité le 22/12 sur la branche `feature/e2e-tests` (partie de la branche StreamDiffusion, pas poussée). Pour chaque essai, le projet de test est copié dans la bibliothèque temporaire `PluginTests` (`AppData\Local\SmodeProjectTest\PluginTests`). Les choix sont dans `A_valider.md`, à côté de ce document.

### ✅ Décidé le 21/12

- **Où** : dans le dépôt des plugins, un dossier `tests/` par plugin, à côté de ses sources.
- **Niveau 1, pour les 8 plugins** : le projet de test s'ouvre sans erreur, avec les bonnes classes. C'est de la qualité de livraison, pas un test de fonction. C'est le seul niveau pour Aubio, AudioReactive et LiveControl : leur entrée audio n'est pas reproductible.
- **Niveau 2, seulement là où la sortie est stable** : un scénario figé. Une image d'entrée fixe donne un rendu, qu'on capture et qu'on compare à une image de référence.
- **Pilote** : le laser.
- **CMake** : CTest (`add_test`) lance une commande, et un code de sortie 0 veut dire réussi. Il ne sert qu'à lancer le script commun. Smode n'utilise pas CTest pour ses propres tests : il a son propre programme, `SmodeUnitTesting.exe`.

### Comment un test tournerait (proposé)

Smode R15 n'a pas de télécommande utilisable : pas d'API HTTP ni JSON-RPC. Un script commun fait donc, projet par projet :

1. écrire le projet dans `currentProject` de la config Engine ;
2. lancer `Smode.exe` et attendre ;
3. lire le nouveau log dans `%APPDATA%\Smode SDK\logs` ;
4. capturer la fenêtre de Smode (PrintWindow), au niveau 2 seulement ;
5. fermer Smode et remettre la config.

Contraintes :
- Smode doit être fermé pendant les tests, et on teste un projet à la fois.
- La capture dépend de l'affichage. La piste pour s'en passer est à la question 4 ci-dessous.

### 🔦 Le pilote laser, précisément (proposé)

Projet de test : une image fixe → Line Field → effets Line → Laser Output.

| Ce qu'on vérifie | Comment | Sans matériel ? |
|---|---|---|
| Le projet s'ouvre, les classes Laser Output, Line Field et effets Line sont trouvées | log sans erreur | ✅ |
| Le rendu de la Line Field est le bon | capture comparée à une référence | ✅ |
| Laser Output envoie des points | « Projected Points » > 0 | ❌ sans DAC, reste à 0 (`LaserOutput.h` s'arrête avant). Possible plus tard avec l'émulateur qui existe déjà (point 5 plus bas) |

Le pilote se fait **sans** référence `Laser2DModifier` R15, puisque les fichiers ne sont pas encore au format R15. Les références viennent à l'étape 2.

### Décisions du 21/12 (soir)

1. **Ce que veut dire « sans erreur »**, d'après le log de Subkultur. Toute ligne `Error:` ou `Warning:` des catégories `asset` et `engine` après la ligne `Open <projet>` fait échouer le test, sauf les messages qui dépendent de la machine : MIDI ou DAC non branchés, licence `CmAccess`, `FFmpegProxyArtefactGenerator`, adresse préférée de la Topology, timeout du mp4 SmodeVideo. Les signaux qui comptent :

   | Dans le log | Veut dire |
   |---|---|
   | `Could not find class "X"` | classe disparue |
   | `Unknown variable X in Y` | variable disparue |
   | `Could not find device X` | device absent de la config. **Ignoré** : la config des devices change selon le spectacle (Cubes, barres LED pas toujours là) |
   | `Source doesn't have a type`, `Target "<Disconnected>" has no value`, `Missing …` | lien ou pointeur cassé |
   | `UID Conflict`, `loading failure` | objet en double, objet qui ne se charge pas |

   Limite : un lien qui vise une variable disparue, comme `beatPhaseSlow`, n'apparaît pas forcément.
2. **Subkultur dans le niveau 1** veut dire qu'il passe le même contrôle que les projets de test : on l'ouvre, on lit le log. C'est ce qui a été fait ce soir. Aujourd'hui il échoue, et la liste de la section 6 « Vu en ouvrant Subkultur » sert de liste d'assainissement.
3. **Pilote laser** : sans la référence R15 (voir plus haut).
4. **`SmodeUnitTesting.exe`** : plus tard. Le but immédiat est d'avoir des projets de base qui s'ouvrent. Tester l'entrée vidéo viendra ensuite.
5. **Faux Ether Dream** : il existe déjà. C'est l'émulateur de nannou, dans `EtherDreamLaser/ether-dream/dac-emulator`. Ce dossier est un clone local, ignoré par git. Son exemple `dac_emulator_default` se fait passer pour un DAC sur le réseau et compte les points colorés reçus. Il servira pour un niveau 2 laser, plus tard.

### ⚠️ Avant de lancer les tests

✅ **Réglé le 21/12.** Les mp4 de `V:\SmodeVideo\Cube_LaMachine_1` (34 fichiers, ceux qui partent sur le serveur) bloquaient le moteur environ 15 s après chaque ouverture. Smode fabriquait leur vignette (`assetVisualizer.makeThumbnail`) et restait bloqué, un fichier après l'autre : d'abord `echoing_void_cubes.mp4`, puis `eternal_prison_cubes.mp4`.

- Smode R15 n'a pas de réglage par extension.
- Couper les vignettes en global (`artefacts.thumbnail.enable = false` dans `Asset_15_1618.configuration`) **ne suffit pas** : Smode les demande quand même. C'est resté coupé, comme tu le voulais.
- Ce qui marche : **la bibliothèque SmodeVideo en lecture seule** (`readOnly = true`). Smode ne génère rien dans une bibliothèque en lecture seule. Vérifié sur Subkultur : 0 timeout, 0 vignette demandée, et le moteur rend le Stage.
- Conséquence : depuis Smode, on ne peut plus écrire dans SmodeVideo (import, copie, enregistrement). La lecture des vidéos dans les projets ne change pas.
- Aucun fichier n'a bougé. `V:\SmodeVideo` reste synchronisé avec le serveur FTP par FreeFileSync, dans les deux sens (`Documents\CompanyLTD\filesyncsettings\MSI_Online_SyncSettings.ffs_gui`).

### En attente, hors du show

- **StreamDiffusionBridge** : la branche `feature/streamdiffusion-bridge` est poussée (7dae343) mais pas fusionnée. Tes 10 tests manuels ne sont pas encore faits.
- **Push** : le message « credential-manager-core is not a git command » vient de la config git. Je t'ai proposé de la corriger, sans réponse pour l'instant.
- **Dépôt des plugins** : une modification du `.gitignore` n'est pas commitée. Elle ignore désormais `*.md`, `*.natvis` et `graphify-out/`. ⚠️ Avec cette règle, un README placé dans `tests/` serait ignoré. `.graphifyrc` n'est pas suivi non plus.
