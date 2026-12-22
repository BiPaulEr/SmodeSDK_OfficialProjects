# Chantier 3 : le laser dans le projet de référence (analyse, 22/12/2026)

Analyse en lecture seule. Aucun fichier de la bibliothèque, des plugins ou des projets n'a été modifié. Smode n'a pas été lancé.

Conventions des preuves :
- `BIB/` = `C:\Users\PaulE\Documents\Smode\OfficialSmodeBackUpSDK\`
- `PLG/` = `C:\ProgramData\Smode SDK\src\Plugins\` (branche `feature/energy-band-grandma-log`, qui contient VideoFX et VideoToGeometry)
- `CFG/` = `C:\Users\PaulE\AppData\Roaming\Smode SDK\configurations\`
- `fichier:ligne`, ou `fichier:début-fin`.

Script de relevé utilisé (lecture seule) : `scratchpad\laser\scan.py`.

---

## 1. Le constat

### 1.1 Les fichiers qui contiennent du laser

Recherche des classes `LaserOutput`, `LaserGeometryRenderer`, `LaserField`, `LineFieldRenderer`, `TextureLinesGeometryGenerator`, `HumanPoseGeometryGenerator`, des effets `Laser*TextureModifier` et de `Remote Laser`, dans toute la bibliothèque. Les dossiers `.versions` et `graphify-out` ne sont pas comptés.

Il n'y a **que 6 fichiers vivants**, plus des copies (snapshots, `.bak`). Aucun orchestrateur (`2026/Led/*`, `2026/2DModifier/*`) ne contient d'objet laser. MainReferenceProject, Festival et 1Minute2026 n'en contiennent pas non plus.

| Fichier | Suivi par git ? | Version | Ce qu'il contient | Référencé par |
|---|---|---|---|---|
| `2026/Laser/Laser2DModifier.2dm` | oui | contenu R15 (14fb0d3), en-tête encore R14 (`:3`) | la brique LED → Laser | Subkultur seulement (`Subkultur.project/.content:11070`) |
| `2026/Laser/NewLaserFromLed.compo` | oui | R14 (`:3`) | une **copie locale** de Laser2DModifier au format R14 | personne |
| `2026/Laser/TESTLASER_R15.project` | **non** (`git status` : `??`) | R15 (`.content:3`) | le seul montage complet : Laser Output, Line Field, Texture Lines, Human Pose, effets Line | projet ouvert par Smode (`CFG/Engine_15_1618.configuration:208`) |
| `TESTLASER.project` (racine) | **non** | R14 (`.content:3`) | le même montage, mêmes UUID, avant passage en R15 | — |
| `2026/Laser/LaserCompo.compo` | **non** | R14 patch 949 (`:3`) | ancien orchestrateur « RS Laser », sans aucune classe laser actuelle | personne |
| `2026/Laser/LaserCompo 2.compo` | **non** | R14 (`:3`) | test de géométrie (Segment, HeightTexture…) : **aucun objet laser** malgré le nom | personne |
| `Subkultur.project/.content` | oui | R14/R15 en cours | une instance de `Laser2DModifier.2dm` | — |

Copies sans intérêt propre : `TESTLASER.content.bak-2026-12-20` (sauvegarde du 20/12), `TESTLASER*.project/snapshots/*`.

Résidu : `2026/GrandMa/TEST2.project/.content:145` déclare un device de sortie vidéo « LaserOuputDummy », et `:274` une sortie vers ce device **sans source**. C'est la trace de l'astuce « sortie vidéo active pour que le laser soit rendu ». Ce device n'existe plus dans la config R15 (`CFG/Engine_15_1618.configuration:3-57` : MainVideoOutput, GrandMaFixtureMapper, Video Output 1).

**Point d'attention :** le seul montage qui marche (TESTLASER_R15), son image `people.jpg` et LaserCompo ne sont pas commités (`git status -- 2026/Laser TESTLASER.project`).

### 1.2 Détail par fichier : contenu et pointeurs

#### `2026/Laser/Laser2DModifier.2dm` (la brique)

- `CompoBasedTextureModifier` « Laser2DModifier » (`:4-6`). Son image d'entrée est la couche qu'il modifie : `ParentInputTextureGenerator` (`:121`).
- Dans la compo (256×256, `:85`), avec une caméra orthographique de 9,5 × 9,5 (`:94-98`), un GeometryLayer contient :
  - `TextureLinesGeometryGenerator` (`:119-130`), avec `size = 10 × 10` (`:128`) ;
  - un groupe de renderers : Thick Lines (aperçu, actif par défaut, `:137`), Simple Points (inactif, `:156-158`), `LaserGeometryRenderer` (inactif, `:170-178`, `geometryType = "lines"`).
- Banque `MainParameters` à la racine (`:9-81`) :
  - 3 activations (Thick Lines, Simple Points, Laser Renderer) (`:14-45`) ;
  - Geometry Type (`:46-56`) ;
  - **`Parameter(WeakPointer(LaserOutput))` « Laser Output »** (`:57-67`), qui vise `laserOutput` du Laser Renderer ;
  - UserColorAndMask (`:68-79`).
- Pointeurs : un seul, « Laser Output ». Il est **vide** dans la brique, ce qui est normal : c'est le parent qui le remplit.
- Ce qui manque : pas de `LineFieldRenderer`, pas de pointeur « Line Field ». La carte prévoyait les deux (`BIB/CarteDuSysteme.md:347`).

#### `Subkultur.project/.content` (l'instance)

- Le calque « Laser » (`:10989-10991`) cible la content map **Main** (`:11157` → `:167-170`, 2048×1080). Il compose MainSurfaceShared (saturation, `:11120-11148`), le masque LED16x400 (`:10996-11064`), puis la référence `Laser2DModifier.2dm` (`:11066-11070`).
- Les variables dynamiques remplies (`:11073-11097`) : Thick Lines inactif, Simple Points inactif, **Laser Renderer actif**, Geometry Type = lines, UserColorAndMask = true.
- Pas de variable « Laser Output » : un pointeur vide n'est pas enregistré. D'où « Missing Laser Output » (`PLG/EtherDreamLaser/src/LaserGeometryRenderer.h:70-75`).
- Subkultur n'a ni Laser Output, ni Line Field, ni outils dans son Stage (`:1075-1079`).
- La content map « Laser » 256×256 (`:955-978`) n'est utilisée par rien.
- Rendu : Main → MainSurface (`:1079-1087`) → VP 1 M1 et VP 2 → processeur VideoOutput1 (`:982-1060`) → sortie **MainVideoOutput, active** (`:2061-2065`). Le calque laser est donc rendu dès que la sortie principale tourne.

#### `2026/Laser/TESTLASER_R15.project/.content` (le montage qui marche)

| Objet | Où | Pointeurs | Rempli ? |
|---|---|---|---|
| `LaserOutput` | **Stage → tools** (`:180-185`) | device `{factory = "Remote Laser", deviceName = "LAser"}` (`:182`), Laser Projector → « VP 1 » (`:183` → `:254-256`), Surface → plane (`:184` → `:190-198`) | oui, les 3 |
| `LaserField` vide | Stage → tools (`:186`) | — | **doublon : personne ne le vise** |
| `LaserField` « LineField » | **dans la compo de la copie locale de Laser2DModifier** (`:654-657`) | — | visé par les 2 Line Field Renderers et les 5 effets |
| Laser2DModifier | **copie locale** (`CompoBasedTextureModifier`, `:518-520`), pas une référence | — | — |
| Texture Lines | GeometryLayer `:690-709` (**inactif**, `:692`), size 9,5 (`:708`) | entrée = ParentInput | — |
| `LaserGeometryRenderer` ×2 | `:769-777` (Texture Lines) et `:877-885` (Human Pose), **inactifs** (`:771`, `:879`) | `laserOutput` → `@b735b41e` (`:776`, `:884`) | oui |
| `LineFieldRenderer` ×2 | `:778-786` et `:886-894` | `lineField` → `@d35533b4` (`:785`, `:893`) | oui |
| Human Pose | GeometryLayer `:790-816` (**inactif**, `:792`), entrée = image `people.jpg` (`:815`) | — | — |
| Effets Multi, Color, Stylize, Distort, Light | modificateurs d'une autre compo (`:936-987`) ; seul Stylize est actif | `laserField` → `@d35533b4` (`:940`, `:949`, `:957`, `:969`, `:978`) | oui |

Autres points :
- Une content map 1920×1080 (`:152-155`), qui alimente la Surface (`:198`), le Mapper de VP 1 (`:288-304`) et la **sortie MainVideoOutput** (`:333-340`), active.
- Dans la copie locale de la brique, il reste **5 paramètres morts** : Unwrap, BottomRight, BottomLeft, LeftUp, LeftRight. Ils visent `uvwrap` et `point1..4` (`:578-636`), et Smode R15 les a réenregistrés tels quels.
- Le calque des effets est à l'échelle 0,94 dans la content map (`:1145`), alors que les lignes sont dans le cadre de la compo laser. Il y a donc un décalage de 6 % entre lignes et effets.
- À l'enregistrement, toute la partie géométrie est éteinte : les deux GeometryLayers et les deux Laser Renderers. Le fichier montre la structure, pas un laser allumé.

`TESTLASER.project/.content` (R14) est identique à UUID près (LaserOutput `:189-194`, etc.). Seule différence : les pointeurs y sont écrits `{"data", …}` au lieu de `{"@space", …}`.

#### `2026/Laser/NewLaserFromLed.compo`

- Une copie locale R14 de Laser2DModifier (`:416-418`) :
  - Laser Renderer à l'ancien format : `device = {factory = "Remote Laser", deviceName = "Laser"}` (`:640`), `generator` (`:642`), `uvwrap` (`:648`) ;
  - les 5 paramètres morts (`:469-527`).
- Elle référence `"Led/Led_160_400_Vertical_Orchestrator.compo"` (`:78`). Ce chemin est relatif au dossier du fichier, comme les autres de la bibliothèque (`2026/2DModifier/VideoModifierBandsOrchestrator.compo:132`). Il pointe donc vers `2026/Laser/Led/…`, qui n'existe pas : **probablement cassé**.
- Pointeurs laser : aucun.

#### `2026/Laser/LaserCompo.compo`

- Ancien orchestrateur « RS Laser » (MidiLinkRSLaser `:1403`, rapports `:827`, `:854`).
- La banque « Calibration Laser 1 » (`:1001-1200`) vise des objets **absents du fichier** : `@00000000-2794…` et `@00000000-de60…` (`:1013`, `:1036`, `:1059`, `:1063`, aucune définition). Ses variables (`colorizeBlackFromTexture`, `keypointsDetection`, `transform3D`, `point…`) viennent d'un ancien plugin.
- **Mort en R15.**

### 1.3 Où vivent les Laser Output, et comment ils sont reliés

| Lien | Où c'est défini | Preuve |
|---|---|---|
| **Device Ether Dream** « LAser » | config **Engine de la machine**, pas le projet : `factory = "EtherDream"`, MAC 66:e6:37:a5:d8:6a | `CFG/Engine_15_1618.configuration:171-186` |
| Laser Output → device | par **nom** : `device = {factory = "Remote Laser", deviceName = "LAser"}` | `TESTLASER_R15.project/.content:182` ; `PLG/EtherDreamLaser/src/EtherDreamLaserLibrary.xml:113` |
| Laser Output → Stage | pointeurs `videoProjector` (modèle optique du laser) et `surface` (StageDisplay). Le Laser Output est un Tool **dans `stage.tools`** | `TESTLASER_R15.project/.content:180-185` ; `PLG/EtherDreamLaser/tests/smode/LaserPilotTest.project/.content:25-35` |
| Laser Renderer → Laser Output | `WeakPointer(LaserOutput)` ; les points sont envoyés en UV de la compo du renderer | `LaserGeometryRenderer.h:32-36`, `:63` |
| Laser Output → content map | aucun pointeur. Il lit la carte UV → 3D **de la Surface**, à la résolution de la content map qu'elle affiche | `LaserOutput.h:62-66` |
| Content map → sortie vidéo | le Laser Renderer ne tourne que si sa compo est rendue, donc si une vue l'affiche ou si une **sortie vidéo active** l'utilise | mémoire `project_laser_needs_video_output` ; message du Laser Output : « No laser points received for 1 s (does the laser content map feed an active video output?) » (`LaserOutput.h:161-162`) |
| Envoi au DAC | seulement si le Laser Output est actif **et** si les sorties de Smode sont actives (On Air) | `LaserOutput.h:204-207` |

Aujourd'hui, **il n'existe aucun Laser Output** dans un fichier suivi par git. Les seuls sont dans TESTLASER (non suivi), et le projet de test du plugin en a un (`LaserPilotTest.project/.content:29`).

---

## 2. Le montage qui marche

Sources : TESTLASER_R15 (structure), le code des plugins, et les mémoires (validations dans Smode les 4-5/11, le 8/11 et le 11/11).

### 2.1 La chaîne, de la texture au DAC

```
Texture d'entrée (image de la couche modifiée : ParentInput ; ou vidéo/caméra pour Human Pose)
  │
  ▼  [brique] GeometryLayer dans une compo à caméra orthographique (plan = cadre de la caméra : 9,5)
TextureLinesGeometryGenerator (VideoToGeometry)
  │  GPU : rastérise une petite grille ; lecture de l'image précédente (sans attente, 1 image de retard) ;
  │  CPU : extrait les bords clair/sombre → polylignes + points « LED dots »
  │  (TextureLinesGeometryGenerator.h:106-124)
  ▼
GroupGeometryLayerUser
  ├─ Thick Lines (aperçu visible)
  ├─ LaserGeometryRenderer ── pointeur laserOutput ──┐   GPU → lecture synchrone des points (LaserInputGeometry.h:85-112)
  └─ LineFieldRenderer ────── pointeur lineField ────┼─┐ même lecture (LineFieldRenderer.h:42-48)
                                                     │ │
  ▼  [projet]                                        │ │
LaserOutput (Stage → tools) ◄────────────────────────┘ │
  │  UV compo → carte UV→3D de la Surface → vue du Laser Projector → modèle galvo → flips
  │  → Fine Correction (4 coins) → découpe (LaserOutput.h:55-144)
  ▼
EtherDreamLaserDevice « LAser » (config Engine de la machine)
  │  additionne toutes les séquences reçues dans l'image, avec des sauts éteints (EtherDreamLaserDevice.h:131-136)
  ▼  envoi au flux du DAC à chaque update (EtherDreamLaserDevice.h:89-128) → UDP 7654 / TCP 7765

LaserField « Line Field » (outil du projet) ◄──────────┘
  │  update() : 2 images de retard ; un calcul plein écran par résolution demandée (4 au plus) (LaserField.h:48-55, 141, 177-215)
  ▼
Effets Line (Distort, Color, Light, Stylize, Trail, Multi) : requestState(résolution), sans travail GPU dans modify()
```

### 2.2 Ce qui doit être dans le projet, et pourquoi

| Objet | Où | Pourquoi |
|---|---|---|
| Device Ether Dream | **config Engine** (ni projet, ni brique) | C'est un device de la machine, choisi par son nom. Nom différent ou autre PC : « No laser device » (`LaserOutput.h:157-158`). |
| Laser Output | **projet**, `stage.tools` | Il pointe vers un VideoProjector et une StageDisplay, et le Stage n'existe que dans le projet (`MainReferenceProject_README.md:133`). Un pointeur d'une brique vers son parent n'existe pas. |
| Laser Projector (VideoProjector) | **projet**, Stage | C'est le modèle optique du laser (position, ouverture). Dans TESTLASER, c'est « VP 1 » (`:254`) ; dans le test du plugin, un projecteur dédié (`LaserPilotTest.project/.content:50-58`). |
| Surface | **projet**, Stage | Elle donne la correspondance UV → 3D. Sa content map définit le **cadre UV** dans lequel toutes les briques qui visent ce Laser Output doivent dessiner. |
| Content map + **sortie vidéo active** | **projet** (pipeline) | Sans elle, la compo laser n'est pas rendue : pas de points, laser noir (mémoire `project_laser_needs_video_output`). Une petite résolution suffit. |
| Line Field | **projet** (`masterScene.tools`, comme `LaserPilotTest.project/.content:64-67`, ou `stage.tools`) | Il est partagé par des briques différentes. Un pointeur du parent vers l'intérieur d'une instance n'a pas d'adresse stable (`MainReferenceProject_README.md:132`). |
| Texture Lines, Human Pose, Laser Renderer, Line Field Renderer, effets | **briques** | Ce sont des générateurs, des renderers et des modificateurs. Ils reçoivent le Laser Output et le Line Field par pointeur. |

Le passage d'un pointeur du parent vers un enfant est **prouvé**, avec `AubioBands` :
- `Parameter(WeakPointer(Tool))` dans la brique (`2026/2DModifier/2DModifierBandsOrchestrator.2dm:202`) ;
- `DynamicVariable(WeakPointer(Tool))` remplie dans le parent (`2026/2DModifier/VideoModifierBandsOrchestrator.compo:189-193` → `:25`).

Les pointeurs d'un calque de la scène vers un outil du Stage, dans le même projet, sont prouvés aussi : `TESTLASER_R15.project/.content:776` → `:180`.

**Une contrainte que le code impose et que le constat de départ ne montrait pas : le cadre UV.**
- Le Laser Renderer envoie des UV **de sa propre compo** (`LaserGeometryRenderer.h:58-63`), et le Laser Output les lit comme des UV **de la content map de sa Surface** (`LaserOutput.h:65-66`, `:91-95`). Le Line Field fait de même avec les UV de l'image modifiée par chaque effet.
- Une brique ne tombe donc juste que si son image est **en plein cadre** dans la content map affichée par la Surface. Pour Subkultur, c'est Main.
- Une brique posée sur une autre content map (LED, petite zone) dessine au mauvais endroit, sans erreur.
- Il faut donc **un Laser Output par couple (DAC, cadre)**, et pas seulement un par DAC. Il en va de même pour le Line Field : un par cadre.

Écart à corriger : dans `Laser2DModifier.2dm`, le plan des Texture Lines fait 10 m (`:128`) pour une caméra de 9,5 (`:97`), alors que TESTLASER est à 9,5 (`:708`). Les points sont donc grossis d'environ 5 % autour du centre, et rognés au bord.

### 2.3 Les copies maîtres des briques

**Fait prouvé** par l'essai MIDI du 22/12 (`scratchpad\midi_spike\spike.md`, section « À savoir », l. 217-225) :
- pour chaque fichier référencé, Smode charge une **copie maître** avec les valeurs par défaut du fichier ;
- cette copie exécute ses tools et ses liens comme une vraie instance ;
- il y a une copie maître par fichier référencé, pas par instance. Une référence imbriquée en ajoute une : « celle du .2dm contient sa propre copie de la compo ».

**Le « Missing Laser Output » de Subkultur vient-il de la copie maître ?** Non, il vient de l'instance du show.
- Observé : le log du test R15 de Subkultur donne le chemin complet, sur une seule ligne : `Subkultur -> Show -> Laser -> [Laser2DModifier.2dm] -> Laser2DModifier -> Compo Texture Lines -> Texture Lines -> Group -> Laser Renderer Missing Laser Output` (`%APPDATA%\Smode SDK\logs\Smode SDK master Program 2026-12-22_01-49-32.txt:1914`). « Show » est la scène du projet ; « Laser » est le calque `Subkultur.project/.content:10989-10991`.
- Déduit : la copie maître ne signale rien parce que, dans le fichier, le Laser Renderer est **inactif par défaut** (`Laser2DModifier.2dm:170-172`). C'est l'instance qui l'active (`Subkultur.project/.content:11083-11087`).
- Conséquences :
  - remplir le pointeur dans Subkultur fera bien disparaître l'erreur ;
  - une brique dont le Laser Renderer serait actif par défaut donnerait probablement une deuxième erreur, celle de sa copie maître. Non vérifié : test T11.

**Une copie maître rend-elle quelque chose, ou envoie-t-elle au DAC ?** Il faut séparer ce qui travaille dans `update()` (les tools, qui tournent dans la copie maître comme dans le spike) de ce qui ne travaille que pendant le rendu d'une compo :

| Objet | Quand il travaille | Dans une copie maître |
|---|---|---|
| Texture Lines | pendant le rendu du calque (`TextureLinesGeometryGenerator.h:95-124`) | rien, si la compo n'est pas rendue |
| Human Pose | son worker ONNX naît au premier rendu (`HumanPoseGeometryGenerator.h:130-138`, `:187-216`) | pas de worker, si non rendue |
| Laser Renderer | pendant le rendu ; il sort tout de suite si le pointeur est vide (`LaserGeometryRenderer.h:32-36`) | inerte : pointeur vide, et inactif par défaut |
| Line Field Renderer | pendant le rendu ; il sort si le pointeur est vide (`LineFieldRenderer.h:35-39`) | inerte |
| Effets Line | dans `modify()`, pendant le rendu ; rien sans Line Field (`LaserEffectTextureModifier.h:76`) | inertes |
| **Line Field** (Tool) | `update()` à chaque image (`LaserField.h:98-119`) | **tourne** s'il est dans la brique, mais ne calcule que les résolutions demandées par des effets : presque rien |
| **Laser Output** (Tool) | `update()` à chaque image. En mode Calibration, il **envoie lui-même un cadre au device, sans aucun rendu** (`LaserOutput.h:147-153`, `:229-242`) | tournerait s'il était dans une brique. Il n'enverrait rien, faute de Laser Projector et de Surface : une brique ne peut pas pointer vers le Stage (`LaserOutput.h:59-63`) |
| Device Ether Dream | config Engine | jamais dans une brique en R15. En R14, la brique nommait le device elle-même (`NewLaserFromLed.compo:640`) : le format R15 a supprimé ce chemin direct vers le DAC |

Ce que cela donne :
- **Rendu : non vérifié.** Le spike prouve que les tools et les liens tournent. Il ne prouve pas que la compo d'une copie maître est rendue. Rien ne demande son image : elle n'est dans aucun calque, aucune content map, aucune sortie. Sans rendu, il n'y a ni lecture GPU, ni worker Human Pose, ni point. Même si elle était rendue (brique ouverte dans un éditeur, par exemple), son entrée ParentInput est vide et ses renderers sont inactifs.
- **DAC : impossible.** Le seul chemin vers le DAC passe par un Laser Output, qui a besoin du Stage, et le Stage n'existe que dans le projet. Un pointeur par défaut ne peut viser qu'un objet du fichier lui-même. La brique ne contient pas de Laser Output, donc son défaut est forcément vide.
- **GPU et TDR : pas de risque ajouté**, tant qu'il n'y a pas de Line Field dans les briques. Les deux causes de TDR connues sont du travail GPU *pendant un rendu* (effets sur une entrée procédurale, Line Field calculé dans la composition), et une copie maître non rendue n'en fait pas. Le seul travail GPU hors rendu est le `update()` du Line Field, qui ne calcule que ce que des effets ont demandé à l'image précédente.
- **Le vrai risque est ailleurs** : les **liens et tools** d'une brique laser tourneraient en double avec les valeurs par défaut du fichier, exactement comme dans le spike. Cela concerne les rapports OSC « RS Laser », les AnimationBank et les LinkBank MIDI.

**Ce qui évite ces effets**, pour toutes les options, sous forme de règles pour les briques laser (reprises en section 5) :
1. Aucun Tool laser dans une brique : ni Laser Output, ni Line Field. Aujourd'hui, TESTLASER en a un dans sa copie locale de Laser2DModifier (`:654-657`).
2. Les pointeurs exposés « Laser Output » et « Line Field » sont vides par défaut. C'est forcé pour le Laser Output.
3. Laser Renderer et Line Field Renderer sont **inactifs par défaut** dans le fichier, et l'instance les active. C'est déjà le cas pour le Laser Renderer de Laser2DModifier. Double sécurité, et pas d'erreur en double.
4. Pas de rapport OSC ni de lien MIDI dans une brique laser sans une porte fermée par défaut. C'est le même conseil que le spike : un Numéro par défaut différent de 0.

---

## 3. Options pour câbler le laser dans le projet modèle

Pour les trois options :
- un Laser Output par DAC dans `stage.tools`, et un Line Field dans le projet ;
- les pointeurs sont **remplis une fois dans le modèle**. La copie d'un projet garde les UUID, donc les pointeurs (à vérifier, test T8). Pour chaque show, il ne reste à faire que les gestes listés dans le tableau de chaque option.

Rappels sur le GPU :
- Les deux causes de TDR connues sont corrigées : les boucles d'échantillonnage sur une entrée procédurale (pré-rastérisation, da6ce35) et le calcul du Line Field pendant la composition de la content map (calcul dans `update()`, 151500f).
- La règle de prudence reste en place : **« LED → Laser ne rend pas dans la content map que les effets Line modifient »** (mémoire `laser-effect-activation-tdr`).
- Coûts de référence :
  - chaque Laser Renderer et chaque Line Field Renderer actif fait **une lecture GPU → CPU synchrone par image** ;
  - chaque Texture Lines ajoute une analyse CPU ;
  - chaque Human Pose ajoute un worker ONNX (`HumanPoseGeometryGenerator.h:144`, `:216`), sur le CPU par défaut ;
  - le Line Field fait une passe par résolution d'effet, 4 au plus (`LaserField.h:141`) : **une 5e résolution n'a pas de champ, sans erreur**.
- Copies maîtres (section 2.3) : avec Laser Output et Line Field dans le projet, aucune copie maître n'a de chemin vers le DAC, dans aucune option. Ce qui change d'une option à l'autre, c'est **le nombre de copies maîtres** : une par fichier référencé, plus une par niveau d'imbrication.

### Option A : des prises dans chaque brique

Chaque brique laser (Laser2DModifier, une brique Pose, une brique d'effets Line) expose « Laser Output » et/ou « Line Field ». Elle est posée **directement dans le projet**, sur un calque en plein cadre de Main, comme dans Subkultur aujourd'hui.

| | |
|---|---|
| À la main, par show | Calibrer le Laser Output (position du Laser Projector, Fine Correction), vérifier le nom du device, supprimer les instances inutiles. Pour une brique ajoutée dans le show : choisir les 2 pointeurs. |
| Ce qui casse si on oublie | Pointeur vide : « Missing Laser Output » ou « Missing Line Field » (voulu). **Deux briques actives en même temps : le DAC dessine la somme** (`EtherDreamLaserDevice.h:131-136`), ce qui fait plus de points et plus de scintillement. Une brique hors plein cadre de Main dessine au mauvais endroit, sans erreur. |
| GPU | N lectures synchrones par image (une par renderer actif), N analyses Texture Lines. Les briques rendent **dans Main**, la content map que les effets Line modifieront : c'est contraire à la règle de prudence anti-TDR. |
| Copies maîtres | Une par brique laser (LED → Laser, Pose, effets) : inertes si les règles de la section 2.3 sont suivies. |
| Pour | C'est la suite directe de 14fb0d3 et le schéma déjà prouvé avec AubioBands. Pas de sortie vidéo à ajouter, puisque Main sort déjà. |

### Option B : un hub laser, un seul endroit qui dessine

- Une seule instance d'une brique `LaserHub.compo` (référence), en calque d'une content map « Laser » dédiée. Elle est petite : Subkultur en a déjà une, inutilisée (`:955-978`). Une **petite sortie vidéo active** la fait rendre.
- Le hub a des entrées de texture exposées (Image Main, LED, Caméra), un paramètre « Source » et les pointeurs « Laser Output » et « Line Field ». Il contient Texture Lines, Human Pose, Laser Renderer et Line Field Renderer.
- Le Laser Output vise MainSurface : les UV du hub sont lus comme ceux de Main. Le code ne vérifie pas d'où viennent les UV, donc la content map dédiée ne change pas le cadre, tant que les textures d'entrée sont en plein cadre de Main.
- Ailleurs dans le modèle, les effets Line (une brique `.2dm`) visent le Line Field du projet.

| | |
|---|---|
| À la main, par show | Calibrer. Brancher les entrées de texture du hub si les sources changent. Le device de la **sortie vidéo « laser »** doit exister dans la config Engine de chaque machine (comme « LaserOuputDummy » autrefois). Pour retirer le laser : supprimer le hub, sa content map et sa sortie. |
| Ce qui casse si on oublie | Sortie laser inactive : laser noir, et le message « No laser points received for 1 s » sur le Laser Output. Hub supprimé : les effets n'ont plus de lignes, sans erreur. Pointeurs vides : erreurs voulues, en un seul endroit. |
| GPU | Un seul jeu de calculs par image (1 Texture Lines, 1 lecture laser, 1 lecture Line Field, **1 seule Human Pose**). Le laser n'est **jamais** calculé dans la content map que les effets modifient : la règle anti-TDR est respectée par construction. Le budget de points du DAC se règle à un seul endroit. |
| Copies maîtres | Deux seulement (le hub et la brique d'effets). Le hub contient Human Pose : sa copie maître n'a pas de worker tant qu'elle n'est pas rendue (section 2.3, test T12). |
| Contre | « Le laser à plusieurs endroits » devient « plusieurs sources, un seul endroit qui dessine ». Il faut une sortie vidéo de plus par machine. Un seul cadre UV (Main) pour le laser et pour les effets. |

### Option C : des briques laser dans les orchestrateurs, avec des pointeurs relayés

Les renderers laser vivent dans les orchestrateurs (2DModifierOrchestrator, Led_160_400_Vertical_Orchestrator…). Chaque orchestrateur expose à sa racine son propre `Parameter(WeakPointer(LaserOutput))` / `(LaserField)`, relié à la variable dynamique de la brique qu'il contient. Le projet remplit le pointeur de l'orchestrateur.

| | |
|---|---|
| À la main, par show | Rien de plus que A si le relais marche. Dans le modèle, il faut remplir 1 ou 2 pointeurs par instance d'orchestrateur. |
| Ce qui casse si on oublie | Le relais sur 2 niveaux **n'est pas prouvé**. La seule trace d'un lien du parent vers une variable dynamique d'une référence imbriquée porte sur une **valeur** (`NewLaserFromLed.compo:12-20` → `:135-138`, BPMx5), pas sur un pointeur. Les systèmes aléatoires peuvent allumer plusieurs lasers à la fois : la somme arrive sur le DAC. Les orchestrateurs LED ne sont pas en plein cadre de Main : mauvais UV. |
| GPU | Comme A, multiplié par le nombre d'orchestrateurs. C'est le pire cas pour les lectures synchrones. |
| Copies maîtres | Le plus grand nombre : chaque orchestrateur porte, dans sa copie maître, une copie de la brique laser imbriquée. Les liens MIDI et OSC des orchestrateurs tournent déjà en double (spike). |
| Variante | Une modification des plugins : le renderer trouve le Laser Output par le nom du device, ou Laser Output et Line Field deviennent des outils exposables (`MainReferenceProject_README.md:174`). Elle contredit la règle « obligatoire = pointeur, erreur voulue » (`A_valider.md:146`). À ne garder que si les tests T1 et T3 échouent. |

---

## 4. Recommandation

**Option B (hub laser), avec les effets Line en briques séparées qui visent le Line Field du projet.**

Pourquoi :
1. **Un seul DAC, un seul endroit qui décide de ce qu'il dessine.** Le device additionne tout ce qu'il reçoit (`EtherDreamLaserDevice.h:131-136`). Avec A ou C, deux briques actives donnent une somme non voulue et du scintillement. Avec B, le mélange est un choix explicite (paramètre « Source »).
2. **La règle anti-TDR est respectée par construction.** Le laser est calculé dans sa propre content map, jamais dans celle que les effets Line modifient. Avec A, la brique rend dans Main, précisément là où les effets iront.
3. **Le coût GPU et CPU est minimal et prévisible :** une lecture synchrone par renderer, une seule Human Pose (un worker ONNX par instance), un seul Line Field alimenté.
4. **Élaguer le modèle est simple :** on garde ou on supprime un bloc (hub, content map « Laser », sortie). On ne chasse pas des briques laser dans tout l'arbre.
5. Il reste conforme aux décisions : Laser Output et Line Field dans le projet, pointeurs vers les briques, erreur voulue si un pointeur est vide.
6. **Il a le moins de copies maîtres** (section 2.3). Avec les règles de la section 2.3 (aucun Tool laser dans une brique, pointeurs vides et renderers inactifs par défaut), ces copies ne peuvent ni dessiner sur le DAC, ni charger le GPU.

Repli :
- si la sortie vidéo dédiée est refusée (question Q4), le calque du hub va dans Main, comme Subkultur aujourd'hui. Il faut alors appliquer les effets Line ailleurs que dans Main, ou valider le test T7 ;
- si le pointeur ne passe pas la frontière d'une référence (test T1), la variante « plugin » de l'option C devient nécessaire.

`Laser2DModifier.2dm` reste utile, pour Subkultur et comme cœur du hub. Il faut lui ajouter un Line Field Renderer et le pointeur « Line Field », et corriger la taille (9,5).

---

## 5. Briques laser à mettre au format R15 ou à nettoyer

Règles communes à toutes les briques laser, à cause des copies maîtres (section 2.3) :
- aucun Laser Output ni Line Field dans une brique ;
- pointeurs exposés vides par défaut ;
- Laser Renderer et Line Field Renderer inactifs par défaut ;
- pas de lien OSC ou MIDI ouvert par défaut.

| Fichier | Ce qui cloche | À faire |
|---|---|---|
| `2026/Laser/Laser2DModifier.2dm` | En-tête encore `majorVersion = 14` (`:3`). Plan Texture Lines à 10 pour une caméra de 9,5 (`:97`, `:128`). Pas de Line Field Renderer ni de pointeur « Line Field ». Aperçu Thick Lines actif par défaut (`:137`) : une nouvelle instance dessine des traits blancs sur l'image. | Réenregistrer en R15. Mettre la taille à 9,5. Ajouter un Line Field Renderer et `Parameter(WeakPointer(LaserField))` « Line Field ». Mettre l'aperçu inactif par défaut (à décider). |
| `2026/Laser/NewLaserFromLed.compo` (suivi) | R14 (`:3`). **Doublon** : copie locale de la brique au lieu d'une référence (`:416`). Variables inconnues en R15 : `device` (`:640`), `generator` (`:642`), `uvwrap` (`:648`). 5 paramètres morts vers `uvwrap` et `point1..4` (`:469-527`). Chemin `Led/…` probablement cassé (`:78`). Référencé par personne. | Archiver ou supprimer. S'il doit rester : remplacer la copie par une référence à `Laser2DModifier.2dm` et corriger le chemin. |
| `2026/Laser/TESTLASER_R15.project` (non suivi) | 5 paramètres morts dans la copie locale (`:578-636`). **LaserField en double** dans `stage.tools`, visé par personne (`:186`). Line Field placé *dans* la brique (`:656`) : contraire à la règle 1 dès que cette brique devient une référence. Calque des effets à 0,94 (`:1145`) : décalage avec les lignes. | **Le commiter** : c'est le seul montage complet. Supprimer les 5 paramètres. Garder un seul Line Field, au niveau du projet. S'en servir comme base du hub. |
| `TESTLASER.project` (racine, non suivi) | Doublon R14 de TESTLASER_R15 (mêmes UUID), en-tête R14 (`:3`). | Archiver ou supprimer une fois le R15 validé, avec `TESTLASER.content.bak-2026-12-20`. |
| `2026/Laser/LaserCompo.compo` (non suivi) | R14 patch 949. « Calibration Laser 1 » vise des objets absents (`:1013`, `:1036`, `:1059`, `:1063`). Variables d'un ancien plugin. Aucune classe laser actuelle. | Archiver. Ne garder que l'idée « RS Laser » si elle revient (question Q6). |
| `2026/Laser/LaserCompo 2.compo` (non suivi) | Aucun objet laser : nom trompeur. | Archiver ou renommer. |
| `Subkultur.project/.content` | Pointeur « Laser Output » non rempli (`:11073-11097`), ce qui est accepté. Content map « Laser » inutilisée (`:955-978`). | Selon l'option : créer le Laser Output dans le Stage et remplir le pointeur, ou réutiliser la content map « Laser » pour le hub. |
| `2026/GrandMa/TEST2.project/.content` | Sortie « LaserOuputDummy » sans source (`:274`), device absent de la config R15. | Résidu à nettoyer (hors chantier laser). |

À créer, et qui n'existe pas encore : une brique d'effets Line (`.2dm`) avec un pointeur « Line Field », et le hub (option B) ou une brique Human Pose (option A).

---

## 6. À vérifier dans Smode (tests courts)

Sans DAC, « Projected Points » reste à 0 (`LaserOutput.h:57-62`). Pour T4 et T5, il faut le DAC ou l'émulateur nannou (`CarteDuSysteme.md:436`).

| # | Test | Réussi si |
|---|---|---|
| T1 | Dans une copie de Subkultur : créer un Laser Output dans le Stage, remplir « Laser Output » sur l'instance de Laser2DModifier, enregistrer, rouvrir. | Le fichier contient une `DynamicVariable(WeakPointer(LaserOutput))` avec une valeur, et « Missing Laser Output » a disparu du log. |
| T2 | Même chose avec un `Parameter(WeakPointer(LaserField))` ajouté à la brique, et un Line Field dans le projet. | Le compteur « Points » du Line Field est > 0 quand la brique voit des lignes. |
| T3 | (option C seulement) Relais sur 2 niveaux : un paramètre pointeur à la racine d'un orchestrateur, qui vise la variable dynamique « value » de la brique imbriquée. | Le pointeur arrive dans la brique après rechargement. |
| T4 | Déclenchement du rendu : afficher une autre vue que la content map du laser, passer On Air. Option A : calque dans Main. Option B : content map « Laser » avec une petite sortie active (essayer aussi « Video Output 1 », un device sans identifiant, `CFG/Engine_15_1618.configuration:56`). | Le compteur « Lines » de Texture Lines est > 0 et « Projected Points » est > 0. Pas de message « No laser points received for 1 s ». |
| T5 | Deux sources actives sur le même DAC. | Comportement de la somme et scintillement acceptables, ou non. |
| T6 | Compter les résolutions des images que les effets Line modifient dans le modèle. | 4 au plus par Line Field (`LaserField.h:141`). |
| T7 | Anti-TDR : laser rendu dans Main, effet Line Distort « Gravity Perspective » sur un dégradé procédural, en faisant varier Radius (le scénario qui plantait). | Pas de TDR pendant 5 minutes. |
| T8 | Copier le dossier du projet modèle, puis ouvrir la copie. | Les pointeurs Laser Output et Line Field sont toujours résolus. |
| T9 | Calibration (`calibration = true`) : comparer le cadre rouge avec les lignes de la brique en taille 10, puis en 9,5. | En 9,5, les lignes tombent dans le cadre. |
| T10 | Supprimer le Laser Output. | Chaque brique affiche « Missing Laser Output », sans plantage. |
| T11 | Copies maîtres et erreurs : dans une copie de test de la brique, mettre le Laser Renderer actif par défaut ; garder l'instance du projet remplie. | S'il apparaît une ligne « Missing Laser Output » avec un autre chemin que `<Projet> -> Show -> …`, les copies maîtres signalent leurs erreurs. La règle « inactif par défaut » devient alors obligatoire. |
| T12 | Copies maîtres et rendu : brique de test avec Human Pose actif par défaut sur une image, et la **seule instance désactivée**. | Le CPU de Smode ne monte pas (pas de worker ONNX) : la copie maître n'est pas rendue. S'il monte, elle l'est, et il faut revoir le coût GPU et CPU de chaque brique. |

---

## 7. Questions ouvertes (celles qui changent ce qu'on construit)

1. **Combien de DAC au maximum** dans un show ? Aujourd'hui il y en a un, « LAser ». Si c'est plus : un Laser Output et un hub par DAC.
2. **Plusieurs sources en même temps** (LED + pose + image) sur le même laser, ou **une seule à la fois** ? Cela décide entre un sélecteur et un mélange dans le hub. Avec l'option A, cela décide s'il faut un verrou entre les briques.
3. **Où le laser doit-il vivre** : seulement au niveau du projet (options A et B), ou **dans les orchestrateurs** (option C, relais non prouvé) ?
4. **Une sortie vidéo dédiée au laser** dans la config Engine de chaque machine, acceptée ? C'est la condition de l'option B sous sa forme propre.
5. **Les effets Line** s'appliquent-ils seulement à des images au cadre de Main, ou aussi à la LED et à d'autres content maps ? Il faut un Line Field, et un Laser Output, par cadre.
6. **Le RS Laser** (système aléatoire pour le laser, onglet « RS Laser » d'OscSoftware, ancien `LaserCompo.compo`) revient-il dans le modèle ? Si oui, il faut une brique de plus, et des rapports OSC (chantier 4).
