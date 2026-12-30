# MainReferenceProject : architecture et références

Analyse du fichier `MainReferenceProject.project`, enregistré pour la dernière fois le 30/03/2026. Elle a été faite le 21/12/2026 en lisant le texte des projets et les headers du Smode SDK R15.

Légende :
- ✅ vu dans tes fichiers ;
- 📘 lu dans les headers du SDK ;
- ❔ à tester dans Smode.

## 1. Principe

Le projet est un **orchestrateur**. Chaque sous-système (audio, LED, modificateurs vidéo) vit dans son propre fichier : `.compo` ou `.2dm`. Le projet les **référence** au lieu de les copier. Une correction faite dans la compo LED profite donc à tous les projets qui la référencent.

Ce projet date d'avant les modules laser, VideoFX, HumanPose et StreamDiffusion. Le projet le plus récent construit sur le même principe est `Subkultur.project` (26/09/2026). Il référence :
- `2DModifierOrchestrator.2dm` (3 fois) ;
- `AubioReactifSystem.compo` ;
- `Laser2DModifier.2dm` ;
- `Led_160_400_Vertical_Orchestrator.compo`.

## 2. Schéma du projet

```
MainReferenceProject.project
│
├─ Tools du projet
│   ├─ WidgetTool "VideoRS"   (8 widgets)
│   └─ WidgetTool "LedRS"     (15 widgets)
│
├─ Stage
│   ├─ Surface "MainSurface"            plan 2,70 x 1,52 m   <- content map "Main"
│   └─ Groupe "LedVertical"             envoi DMX par "Remote Control"
│       ├─ FixtureTypeBank "BarresLeds"   8 bandes L1..L8, 40 LED verticales chacune
│       │                                 couleur <- zones L1..L8 du content map "Led"
│       ├─ "LedVerticalLeft"    L1..L4   univers 0, canaux 0 / 120 / 240 / 360
│       └─ "LedVerticalRight"   L5..L8   univers 1, canaux 0 / 120 / 240 / 360
│
├─ Content maps
│   ├─ "Main"          1920x1080, affichée sur la surface MainSurface
│   ├─ "Dummy"         sert seulement à faire tourner la référence audio
│   ├─ "Led"           zones L1..L8
│   └─ "MainVertical"  -> sortie "Remote Video Output / Video Output 1"
├─ Processor "Processor 1"   reprend "Main"
│
└─ Master scene
    ├─ LinkBank "AudioLinks"             le bus audio (voir section 3)
    ├─ SharedElement "MainSurface"       Compo 1920x1080 rendue UNE fois, partagée
    │     └─ Compo "Live_V2_Ignare_album_1" (copie intégrée, pas une référence de fichier)
    │          avec "30th movie look.2dm" (Standard Pack)
    ├─ Timeline cue
    └─ Layers
        ├─ [actif]    Référence 2026/Audio/AudioReactifSystem.compo        -> "Dummy"
        ├─ [inactif]  "LedVertical"   Compo 16x40                          -> "Led"
        │               ├─ Référence partagée -> SharedElement MainSurface
        │               └─ Référence 2026/Led/Led_16_40_Vertical.compo
        ├─ [inactif]  "MainSurface"   Référence partagée -> MainSurface    -> "Main"
        └─ [actif]    "MainVerticale" Compo + 2 Transform 2D              -> "MainVertical"
                        ├─ Référence partagée -> MainSurface
                        │     + modificateur référencé 2026/2DModifier/VideoModifier.2dm
                        ├─ "VideoWithoutModification"
                        │     └─ "Cri" : Colorize + 2 ISF + "30th movie look.2dm"
                        │                + vidéos "Introlive2" et couleur unie
                        └─ "Introlive" (vidéo)
```

## 3. Le bus audio

```
AudioReactifSystem.compo
  sa ParameterBank "MainParameters" publie :
  Energy, EnergyUi, Bar Phase, BPM, Speed, EnergyChgtDetector, List Report...
        │
        │  ces valeurs remontent dans le parent sous forme de Dynamic Variables
        ▼
LinkBank "AudioLinks" (dans le parent)
  EnergyChgtDetector ─┬─> Led_16_40_Vertical.compo   "Energy Chgt Detector"
                      └─> VideoModifier.2dm          "Energy Chgt Detector"
  Energy ─────────────┬─> Led_16_40_Vertical.compo   "Energy"
                      └─> VideoModifier.2dm          "Energy"
  Bar Phase ──────────────┬─> Led_16_40_Vertical.compo   "Bar Phase"
                      └─> VideoModifier.2dm          "Bar Phase"
  Speed ──────────────>  (lien inactif, sans cible)
```

✅ Ce câblage a vraiment tourné : le lien Bar Phase compte 125 740 changements.

À noter : l'entrée `High Frequency -> ColorBank` (un pointeur vers une ParameterBank) de la référence audio est **vide**. Le rapport du système audio affiche d'ailleurs `"Error": "No Color Bank Link"`.

## 4. Les fichiers référençables

📘 Chaque type d'élément a son extension de fichier :

| Extension | Contenu | Référencé par |
|---|---|---|
| `.compo` | générateur de texture (Compo) | `ReferenceTextureGenerator` ✅ |
| `.2dm` | modificateur de texture 2D | `ReferenceTextureModifier` ✅ |
| `.3dg` | générateur de géométrie | ❔ |
| `.3dm` | modificateur de géométrie 3D | ❔ |
| `.3dr` | renderer de géométrie (Laser Renderer, Line Field Renderer...) | `ReferenceGeometryLayerUser` 📘 |
| `.layer` / `.scene` | layer / scène | `ReferenceLayer` / `ReferenceScene` 📘 |
| `.project` | projet | (pas de référence) |

Une référence a trois modes d'adresse 📘 :
- **external** : un fichier (`2026/Led/...compo`) ;
- **internalIndirect** : un élément du projet, par exemple le `SharedElement "MainSurface"` ;
- **internalDirect** : un élément du projet, désigné par un pointeur direct.

Une référence a aussi une option **Shared** 📘 ✅ :
- **Shared** : une seule instance est rendue, et tout le monde la lit. C'est le cas de MainSurface, référencée trois fois.
- **Instance** (option décochée) : chaque référence a sa propre copie et ses propres valeurs.

## 5. Ce qui passe entre une référence et son parent

### Comment un élément de l'enfant devient visible dans le parent

📘 `findExposedVariable` : le parent voit « les variables exposées par un **tool** ou par une **bank** » qui se trouvent **à la racine** de l'élément référencé. Concrètement :
- **chaque Parameter d'une ParameterBank à la racine** ; tu nommes toujours la tienne `MainParameters`, mais c'est la bank qui compte, pas son nom. Le parameter doit avoir `Expose` coché, ce qui est le cas par défaut ;
- **chaque tool de type ExposableTool** dont `Expose` est coché, par exemple `DefaultValueForParameterBank`, `VirtualParameterBankOrchestrator`, `ManualBPMDetector` ou `ListObjectStateUi`. C'est pour ça que « Default Value For Parameter Bank » apparaît dans le parent ;
- **chaque `SharedElement` à la racine** dont `Expose` est coché, ce qui donne une **entrée de texture** (voir plus bas).

Dans le parent, chacun de ces éléments devient une **Dynamic Variable** de la référence : on peut la régler, l'animer ou la lier comme n'importe quel paramètre.

### Le tableau des échanges

| Quoi | Sens | Comment | Statut |
|---|---|---|---|
| Valeurs simples : Percentage, Real, Boolean, Trigger, ActivationState, Position3d, String, enums (même `LaserGeometryType`) | parent -> enfant | Parameter dans la bank racine de l'enfant | ✅ courant |
| Valeurs calculées par l'enfant (Energy, BPM...) | enfant -> parent | l'enfant écrit dans son propre Parameter ; le parent lit la Dynamic Variable avec une `LinkBank` | ✅ (AudioLinks) |
| **Texture en entrée** | parent -> enfant | `SharedElement(TextureGenerator)` à la racine de l'enfant avec `Expose` coché : le parent y branche **n'importe quel générateur** (fichier vidéo, Video Input, référence partagée, StreamDiffusion...) | ✅ (entrée « Alt Image » de VideoModifier) |
| **Texture en sortie** | enfant -> parent | le rendu de la Compo est la texture de la référence. **Une seule texture par référence.** | ✅ |
| Plusieurs textures en sortie | enfant -> parent | les placer côte à côte dans une texture (un atlas), puis plusieurs références **partagées** qui découpent chacune sa zone avec l'**Extractor** de la référence | ❔ (l'Extractor existe ✅, ce montage n'est pas encore utilisé) |
| **Pointeur vers un objet du parent** (tool, bank, paramètre) | parent -> enfant | `Parameter(WeakPointer(...))` ou `Parameter(ObjectWeakPointer)` dans la bank de l'enfant | ✅ (`AubioBands` passé à VideoModifierBandsOrchestrator ; « Speed Target » dans Subkultur, que l'enfant pilote) |
| Pointeur vers un objet de l'**enfant** | enfant -> parent | aucun exemple. L'instance d'une référence est une copie locale, rechargée à chaque « Reload Instance » ; un pointeur du parent vers l'intérieur n'a pas d'adresse stable | ❔ à éviter |
| Stage, Video Projector, Display, fixtures, devices, sorties vidéo | — | n'existent que dans le **projet** : une Compo n'a pas de Stage | restent dans le parent |

### La règle qui en découle

> **Le parent possède l'infrastructure. Les enfants reçoivent des pointeurs et renvoient des textures et des valeurs.**

L'infrastructure, ce sont les sorties, le stage, le laser, le Line Field, l'analyse audio, les banks partagées. C'est déjà ce que tu fais avec `AubioBands`.

### Pièges connus

- Un contenu n'est rendu que s'il est **affiché**, ou utilisé par une **sortie active**. Une compo qui ne produit que de la géométrie laser doit donc être rendue quelque part. L'astuce du content map « Dummy » marche pour l'audio, qui tourne dans les tools ; pour de la géométrie, il faut vérifier qu'un content map sans sortie active suffit ❔.
- Une compo ouverte **seule** a ses pointeurs vides, puisque c'est le parent qui les remplit. Pour la tester seule, il faut prévoir une valeur de repli, ou un projet de test qui la référence.
- Une référence en mode **Instance**, utilisée deux fois, crée deux copies complètes. C'est grave pour tout ce qui lance un processus : **deux StreamDiffusion = deux serveurs Python** sur le GPU, et le même port par défaut. Il faut une seule instance partagée.

## 6. Placer les nouveaux modules

Ce qui suit est une proposition, pas encore décidée.

| Module (plugin) | Nature | Où le placer | Comment le relier |
|---|---|---|---|
| **LaserOutput** (EtherDreamLaser) | Tool qui a besoin du Video Projector et du Display du Stage | **parent** (le Stage n'existe que là) | les Laser Renderers des enfants reçoivent un `Parameter(WeakPointer(LaserOutput))` ❔ |
| **Laser Renderer** | renderer de géométrie | dans la compo laser (enfant), ou en `.3dr` référencé | pointeur vers le LaserOutput du parent |
| **Line Field** (`LaserField`, VideoFX) | Tool, calculé une fois par image | **parent**, s'il sert aux effets sur la vidéo du parent ; sinon dans l'enfant qui contient à la fois la géométrie et les effets | les `Line Field Renderer` et les effets Line des enfants reçoivent un `Parameter(WeakPointer(LaserField))` ❔ |
| **Effets Line** (Distort, Color, Light, Stylize, Trail, Multi) | modificateurs de texture | là où se trouve la texture à modifier ; possible en `.2dm` réutilisable | pointeur vers le Line Field du parent ❔ |
| **HumanPose / Texture Lines** (VideoToGeometry) | générateurs de géométrie, avec une Video Source | dans la compo laser | la Video Source vient de l'entrée de texture de la compo (`SharedElement` exposé) |
| **StreamDiffusion** (StreamDiffusionBridge) | générateur de texture, avec une Video Source | une compo `StreamDiffusion.compo` avec une entrée de texture et Prompt / Preset dans `MainParameters` ; **une seule instance partagée** | sa sortie est une texture : on la branche dans l'entrée de texture d'une autre compo (LED, laser, MainSurface) |
| **AubioAnalyzer** (AubioBands, AubioEnergy...) | Tools | dans `AubioReactifSystem.compo`, ou dans le parent s'il faut les passer par pointeur | valeurs en sortie (LinkBank) ou pointeur `AubioBands` vers les enfants ✅ |
| **AudioReactiveStructureTool**, **LiveControlTools** | ExposableTools | dans la compo qu'ils pilotent | exposés automatiquement dans le parent ✅ |
| **GrandmaFixtureMapper** | sortie vidéo (device) | **parent** | lit un content map du parent |

**Cas concret : `2026/Laser/Laser2DModifier.2dm`** (référencé par Subkultur).
- C'est un `CompoBasedTextureModifier` : sa texture d'entrée arrive toute seule, c'est le layer qu'il modifie (`ParentInputTextureGenerator`).
- Il contient une `MainParameters` et une compo avec un `GeometryLayer` : Texture Lines, puis Thick Lines, Points et **Laser Renderer**.
- Il a été enregistré avec **R14**. Son Laser Renderer utilise l'ancienne interface (`device = Remote Laser`, `point1..4`, `uvwrap`).
- Le plugin actuel attend un pointeur `laserOutput` vers un `LaserOutput` qui vit dans le projet, avec le Stage.
- Résultat : les paramètres BottomRight / BottomLeft / LeftUp / LeftRight / Unwrap visent des variables qui n'existent plus. Il faut les remplacer par un paramètre « Laser Output » (pointeur) rempli par le parent.

Points à décider ou à tester avant de réorganiser :

1. Un `Parameter(WeakPointer(LaserField))` créé dans une compo, puis rempli depuis le parent, est-il accepté et sauvegardé ? Le cas `WeakPointer(Tool)` est prouvé ; il faut tester les types précis de nos plugins.
2. Un Line Field Renderer **à l'intérieur** d'une référence alimente-t-il bien un Line Field du **parent** ? Il faut vérifier l'ordre de calcul ; le Line Field a déjà 2 images de retard par défaut.
3. Faut-il plutôt rendre `LaserField` et `LaserOutput` « exposables » (modification de nos plugins), ou garder la règle « le parent possède » ?
