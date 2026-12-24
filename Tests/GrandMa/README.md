# La chaîne couleur grandMA : comment ça marche

`Tests/GrandmaTest.project` sert à apprendre et à vérifier la chaîne couleur grandMA : Smode lit la couleur de l'image à la place de chaque projecteur et l'envoie en Art-Net à la grandMA3.
C'est une copie de ton TEST2 : les 5 fixtures de Subkultur, 3 types, une mire et une couleur unie. Ses fichiers sont ici : `GrandmaTest_fixtures.csv` et `GrandmaTest_types_fixtures.json` (copies identiques de `2027/GrandMa/Subkulture_*`).

Tout ce qui suit est lu dans les fichiers le 24/12/2026 : le code du plugin GrandmaFixtureMapper, le projet de test, la config Engine de ce PC, tes notes. ❔ = déduit, pas vérifié dans Smode ni sur la console.

## 1. La chaîne

```
Calques du Show (mire, couleur unie, tes vidéos)
   ▼ dessinent dans
Content map (1920 x 1080 dans le test ; "Main" dans le modèle)
   │                                    │ "Color Content" des types : l'aperçu 3D, rien d'autre
   │ sortie du pipeline (active)        ▼
   │                          Stage : un SingleFixture par fixture, qui garde son point UV
   ▼                                    │ (le plugin relit les UV au Reload et au Refresh Positions)
device « GrandMaFixtureMapper » ◄───────┘
   │ à chaque image : 1 pixel lu au point UV de chaque fixture
   │ -> valeurs DMX selon le mode du type (RGB, RGBW, roue...), dans un univers de 512 canaux
   ▼
device « GrandMaArtNet » (Art-Net) ──► grandMA3 (192.168.1.199:6454)
   ▼ l'entrée Art-Net y est fusionnée en HTP, canal par canal, avec ses cues ──► projecteurs
```

- Chaque univers utilisé part en entier (512 canaux) à chaque image. Les canaux que le plugin ne pilote pas partent à 0, les canaux « fine » aussi (couleur en 8 bits). Les fixtures du Stage, elles, n'envoient jamais de DMX : 3D, aperçu et UV seulement.

**Qui décide quoi sur la console**

| Canaux | Qui les pilote | Source |
|---|---|---|
| Couleur : R, G, B, W, A, roue | Smode | `2026/GrandMa/merge_artnet_couleur_grandma3.md` |
| Dimmer | La console, en 3 couches : plancher dans la Sequence 1, énergie dans la Sequence 12 « DIMMER » (exécuteur 209), Grand Master. Smode seulement si « Drive Dimmer Channel » est coché. | `Analyses/2026-12-22_GrandMA_PlanV1.md` |
| Pan, tilt, gobo, strobe... | La console (Smode y envoie 0) | `2026/GrandMa/merge_artnet_couleur_grandma3.md` |

- **HTP** : sur chaque canal, la valeur la plus haute gagne. La console doit donc laisser la couleur à 0 : valeur de repos à 0, aucune cue ni preset avec de la couleur. ⚠️ `Analyses/2026-12-22_GrandMA_PlanV1.md` dit que la Sequence 1 porte des couleurs (H_216, H_144...) et que la Cue 1 de la Sequence 12 contient le preset Color 1 : en HTP, elles se mélangeraient avec celles de Smode ❔.
- **Dimmer** : dans Subkultur et le modèle, « Drive Dimmer Channel » est décoché. En HTP, un dimmer envoyé par Smode empêcherait la console de descendre en dessous ❔.
- **La 3D de grandMA** ne montre pas les couleurs de Smode : la fusion se fait à la sortie, pas dans le show (`2026/GrandMa/merge_artnet_couleur_grandma3.md`).

## 2. Les deux fichiers

### Le CSV : une ligne par fixture

La 1re ligne est toujours sautée (l'en-tête). Les lignes vides sont sautées. Il faut au moins 18 colonnes ; les colonnes en plus sont ignorées.

| N° | Colonne | Ce que c'est |
|---|---|---|
| 1 | `name` | Le nom de la fixture. Le plugin retrouve la fixture du Stage **par ce nom**. |
| 2 | `typeName` | Son type : une clé du JSON, à l'identique. |
| 3 | `universe` | L'univers, envoyé tel quel au device Art-Net. Son numéro Art-Net (Net, Sub-Net, Universe) côté console ❔ : règle la ligne Art-Net Input de la grandMA, puis vérifie son voyant. |
| 4-9 | `R`, `Rfine`, `G`, `Gfine`, `B`, `Bfine` | Rouge, vert, bleu (en CMY : cyan, magenta, jaune) |
| 10-13 | `W`, `Wfine`, `A`, `Afine` | Blanc (RGBW, RGBWA), ambre (RGBWA) |
| 14 | `Dimmer` | Dimmer (écrit seulement si « Drive Dimmer Channel » est coché) |
| 15 | `Wheel` | Roue de couleurs (ColorWheel) |
| 16-18 | `x`, `y`, `z` | Position réelle, en mètres |

- Les canaux sont des **adresses DMX absolues, comptées à partir de 1** dans l'univers, comme dans le patch de la console. `-1` ou `0` = pas utilisé. Un texte à la place d'un nombre vaut 0 : pas utilisé, sans message.
- La plus petite adresse de la ligne devient la « DMX address » affichée sur la fixture dans Smode. Elle ne sert qu'à l'affichage.
- Deux lignes avec le même nom donnent une seule fixture : la dernière ligne gagne ❔.

Le fichier du test :

```
name,typeName,universe,R,Rfine,G,Gfine,B,Bfine,W,Wfine,A,Afine,Dimmer,Wheel,x,y,z
LMW710 1,MINIWASH710,1,7,-1,8,-1,9,-1,10,-1,-1,-1,6,-1,-2.000,-1.000,0.000
RMW710 3,MINIWASH710,1,21,-1,22,-1,23,-1,24,-1,-1,-1,20,-1,2.000,-1.000,0.000
MS60 1,MS60,1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,34,36,-2.000,1.000,2.000
MS60 6,MS60,1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,47,49,2.000,1.000,2.000
BLZStrobe 1,BLZSTROBE,1,57,-1,58,-1,59,-1,-1,-1,-1,-1,55,-1,0.000,0.000,0.000
```

**De la position à l'UV.** « Scene Plane » choisit les deux coordonnées qui deviennent U (axe A) et V (axe B) : 0 = XY (U = x, V = y) ; 1 = XZ (U = x, V = z), le défaut et le test ; 2 = YZ (U = y, V = z).

- u = (A − « Axis A min ») / (« Axis A max » − « Axis A min »), bloqué entre 0 et 0,999. Pareil pour v avec l'axe B. Si max = min, le plugin divise par 1.
- Avec « Auto Normalize from CSV » coché, les min et max sont ceux du CSV : les fixtures extrêmes tombent sur les bords de l'image.
- Le plugin lit **un seul pixel** par fixture : colonne u × (largeur − 1), ligne v × (hauteur − 1). Pas de moyenne. V = 0 en haut ou en bas de l'image ❔.
- Dans le test (x de −2 à 2, z de 0 à 2) : LMW710 1 = (0 ; 0), RMW710 3 = (0,999 ; 0), MS60 1 = (0 ; 0,999), MS60 6 = (0,999 ; 0,999), BLZStrobe 1 = (0,5 ; 0). Ce sont les valeurs enregistrées dans le projet.

### Le JSON : une entrée par type de projecteur

| `mode` | Canaux du CSV utilisés | Ce qui part, pour un pixel (r, g, b) |
|---|---|---|
| `RGB` | R, G, B | r, g, b |
| `RGBW` | R, G, B, W | r, g, b, et W = le plus petit des trois |
| `RGBWA` | R, G, B, W, A | comme RGBW, et A = r − g (0 au minimum) |
| `CMY` | R, G, B | 255 − r, 255 − g, 255 − b |
| `ColorWheel` | Wheel | la valeur `dmx` de la couleur de `palette` la plus proche du pixel |
| `Dimmer` | Dimmer seulement | rien d'autre que le dimmer |

- **Dimmer** (tous les modes, si « Drive Dimmer Channel » est coché et la colonne Dimmer remplie) : le plus grand de r, g, b. Avec `"dimmerRange": [min, max]`, 0 reste 0 et le reste est ramené dans [min, max] : pour la MiniWash, [8, 134] évite la zone strobe.
- Le plugin ne lit que `mode`, `palette` (`rgb` et `dmx` de chaque couleur) et `dimmerRange`. `name`, `range` et `channel` sont ignorés : le canal de la roue vient de la colonne `Wheel` du CSV.
- Les noms de mode sont à écrire exactement ainsi, majuscules comprises.

Le fichier du test :

```json
{
  "MINIWASH710": { "mode": "RGBW", "dimmerRange": [8, 134] },
  "MS60": {
    "mode": "ColorWheel",
    "channel": 6,
    "palette": [
      {"name": "White",          "rgb": [255, 255, 255], "dmx": 5,   "range": [0,   9] },
      {"name": "Red",           "rgb": [255,   0,   0], "dmx": 15,  "range": [10,  19]  },
      {"name": "Yellow",        "rgb": [255, 255,   0], "dmx": 25,  "range": [20,  29]  },
      {"name": "Blue",          "rgb": [  0,   0, 255], "dmx": 35,  "range": [30,  39]},
      {"name": "Green",         "rgb": [  0, 255,   0], "dmx": 45,  "range": [40,  49]},
      {"name": "Orange",        "rgb": [255, 128,   0], "dmx": 55,  "range": [50,  59]},
      {"name": "Magenta",       "rgb": [255,   0, 255], "dmx": 65,  "range": [60,  69]},
      {"name": "Cyan",          "rgb": [  0, 255, 255], "dmx": 75,  "range": [70,  79]}
    ]
  },
  "BLZSTROBE": {"mode":"RGB"}
}
```

### Les fabriquer depuis grandMA

| | |
|---|---|
| Le script | `2026/GrandMa/Fixtures_Grandma/grandma3_export.lua`. Ce dossier est la copie de travail : grandMA ne le lit pas. |
| L'installer | Copie-le dans `C:\ProgramData\MALightingTechnology\gma3_library\datapools\plugins\<sous-dossier>\`. Dans le Plugin Pool, crée un Plugin avec un ComponentLua : Installed = Yes, FilePath = le sous-dossier, FileName = `grandma3_export.lua`. |
| Le lancer | Exécute le Plugin. Après une modification du fichier : commande `ReloadAllPlugins`. |
| Ce qu'il écrit | **Seulement `fixtures.csv`**, dans `OUTPUT_DIR` (en tête du script ; par défaut `C:/Users/<toi>/Desktop/grandma-export/`). Une ligne par fixture patchée ; les entrées sans patch sont ignorées. Il affiche une ligne par fixture (`uni=`, `addr=`, `pos=`). |
| Ce qu'il lit | Le nom et le type de chaque fixture, son patch (« univers.adresse »), les canaux de ses attributs couleur, Dimmer et roue (`ColorRGB_R`, `ColorAdd_R`, `Color1`...), sa position posx, posy, posz. |
| Attention | L'univers donné par le patch commence-t-il à 0 ou à 1 ? Non confirmé (`2026/GrandMa/Fixtures_Grandma/README.md`). Compare `uni=` avec la colonne « Univ » du patch. |

Le JSON, le script ne l'écrit jamais. Tu l'écris une fois par type, depuis la fiche technique : c'est la Step 1c de `2026/GrandMa/Fixtures_Grandma/GRANDMA3_FIXTURE_CREATION.md`. La même note crée le type dans grandMA (fichier XML natif, pas de GDTF) et donne la règle de la palette : `dmx` = le centre de chaque position de la roue. Puis renomme le CSV et range les deux fichiers dans la bibliothèque, comme `2027/GrandMa/Subkulture_*`.

## 3. Dans Smode

### L'outil GrandmaFixtureConfig (dans les outils du projet)

| Nom à l'écran | Code | Défaut | Ce qu'il fait, quand y toucher |
|---|---|---|---|
| Fixtures CSV | `fixturesCsv` | — | Le CSV. Le changer recharge tout. |
| Fixture Types JSON | `fixtureTypesJson` | — | Le JSON. Le changer recharge tout. |
| Scene Plane (0=XY 1=XZ 2=YZ) | `scenePlane` | 1 | Les deux axes de l'UV (§2). Le changer recharge tout et recalcule toutes les UV. |
| Axis A min (m), Axis A max (m), Axis B min (m), Axis B max (m) | `posMinA`, `posMaxA`, `posMinB`, `posMaxB` | −5, 5, 0, 6 | Les bornes de U et de V. Utiles seulement si Auto Normalize est décoché : sinon le Reload les écrase. |
| Auto Normalize from CSV | `autoNormalize` | coché | Bornes = min et max du CSV, recalculées et écrites à chaque Reload, et **toutes les UV recalculées** : une UV changée à la main est perdue. Décoché : seules les fixtures nouvelles reçoivent une UV. |
| Reload | `reload` | — | Relit tout (ci-dessous). À presser après une modification des fichiers sur le disque. |
| Status | `mapperStatus` | lecture seule | Le résultat du dernier Reload, ou l'erreur. |
| Fixture Type Bank | `fixtureTypeBank` | — | La banque de types du Stage. Puis Reload. |
| Fixtures Group | `fixturesGroup` | — | Le groupe du Stage qui reçoit les fixtures. Puis Reload. |
| Content Map | `contentMap` | — | Le content map de l'aperçu 3D. Ne choisit pas l'image envoyée : c'est la sortie du pipeline qui la choisit. Mets le même. Puis Reload. |
| Refresh Positions | `refreshPositions` | — | Relit seulement les UV (ci-dessous). |
| Drive Dimmer Channel | `driveDimmerChannel` | coché | Écrit aussi le dimmer. Effet immédiat. **Décoché dans le show.** |

**Reload** (et l'ouverture du projet, qui fait un Reload tout seul) :
1. Lit le JSON puis le CSV. Si l'un des deux est illisible : le message dans Status et le journal, et **rien d'autre ne change** (le Stage, et ce que Smode envoie déjà).
2. Calcule les bornes si Auto Normalize est coché, et décoche « Send Through DMX » sur la banque.
3. Banque : un LedFixtureType par clé du JSON, créé s'il manque, retrouvé par son nom sinon. Son « Color Content » = le content map de l'outil (vide si l'outil n'en a pas).
4. Groupe : un SingleFixture par ligne du CSV, retrouvé par son nom, créé s'il manque. À chaque fois : son type, sa DMX address (univers + plus petite adresse), sa position 3D = x, y, z du CSV. L'UV seulement à la création, ou si Auto Normalize est coché, ou si Scene Plane a changé.
5. Ne supprime jamais rien : une fixture du groupe absente du CSV est « orphaned », et ne reçoit plus de DMX.
6. Reconstruit la liste lue à chaque image : l'UV vient du Stage, les canaux du CSV, le mode et la palette du JSON. Une fixture dont le type n'est pas dans le JSON n'en fait pas partie.
7. Status : `<n> types created, <n> created, <n> updated, <n> orphaned`, avec les noms des orphelines entre parenthèses.

**Refresh Positions** relit l'UV de chaque fixture du Stage, sans relire les fichiers. Les canaux restent ceux du CSV du dernier Reload ; la position 3D n'est pas lue. Status : `<n> fixtures refreshed`.

**Le Stage du test** : le groupe « GrandMA3 Fixtures » (5 fixtures) et une Fixture Type Bank sans nom (MINIWASH710, MS60, BLZSTROBE). Dans le modèle : « GrandMaFixturesGroup » et « GrandMaFixturesBank ».

### Les devices (config Engine de ce PC, pas le projet)

| Device | Réglage | Valeur sur ce PC |
|---|---|---|
| « GrandMaFixtureMapper » (sortie vidéo du plugin, « GrandMA Fixture Mapper ») | Fixture Config (`config`) | L'outil de **ProjetModele et Subkultur** (`@2ecdb9fd…`), pas celui du test (`@de70b0df…`) |
| | ArtNet Device (`artnetDevice`) | « GrandMaArtNet » |
| | `resolution` | Non réglée : 1280 x 720 par défaut. Garde le rapport du content map pour que les UV tombent juste. |
| | `fitMode` | Non réglé : « pixelPerfect » par défaut. Peut-être un recadrage au lieu d'une réduction si le content map est plus grand ❔ : en cas de doute, mets la résolution du content map. |
| « GrandMaArtNet » (Art-Net) | sortie | 192.168.1.199:6454, réception coupée |

Dans le pipeline, une sortie doit avoir le content map pour source et « GrandMaFixtureMapper » pour device, et être active. Sans sortie active, Smode ne calcule pas l'image et rien ne part.

**Pourquoi « Send Through DMX » est décoché.** C'est l'envoi DMX de Smode lui-même, sur la banque. D'après le README du plugin, il n'envoie que du RVB sur 3 canaux, à partir de la plus petite adresse de la fixture : pour LMW710 1, ce serait les canaux 6, 7, 8, dimmer compris. C'est faux pour RGBW, CMY, les roues et les dimmers. Le plugin le décoche à chaque Reload. Si tu le recoches à la main, Smode envoie ce RVB en plus.

## 4. Pas à pas

**Ajouter une fixture**
1. Dans grandMA, patche-la. Pour un modèle nouveau, crée d'abord son type avec `GRANDMA3_FIXTURE_CREATION.md`.
2. Réexporte le CSV avec le script, ou ajoute la ligne à la main (18 valeurs, 17 virgules).
3. Modèle nouveau : ajoute son type au JSON (Step 1c de la note).
4. Remplace le fichier au même chemin, puis « Reload ». Status : `1 created` (et `1 types created` pour un type nouveau).
5. Regarde son `uvCoordinates`. Avec Auto Normalize, une fixture plus loin que les autres change les bornes : toutes les UV bougent.
6. Dans grandMA : son univers doit être dans une ligne Art-Net Input en HTP, et sa couleur à 0 dans les cues.

**Changer de lieu**
1. Exporte le CSV du show du lieu. Garde le JSON si les modèles sont les mêmes, sinon complète-le.
2. Range les deux fichiers dans la bibliothèque, par exemple `2027/GrandMa/<Lieu>_fixtures.csv` et `2027/GrandMa/<Lieu>_types_fixtures.json`.
3. Sur l'outil, change « Fixtures CSV » et « Fixture Types JSON » : chaque changement recharge tout seul.
4. Lis le Status : les fixtures de l'ancien lieu sont « orphaned ». Supprime-les du groupe à la main. Les anciens types restent aussi dans la banque.
5. Vérifie Scene Plane, les UV, et les univers face aux lignes Art-Net Input de la console. Puis le test niveau 1 (§6).

**Déplacer une fixture**

| Tu veux | Fais |
|---|---|
| La déplacer pour de vrai | Change x, y, z dans le CSV (ou dans grandMA, puis réexporte) et « Reload ». La position 3D suit toujours. L'UV ne suit que si Auto Normalize est coché ; sinon coche-le, ou change l'UV à la main. |
| Changer seulement le point lu dans l'image | Change son `uvCoordinates` dans le Stage, puis « Refresh Positions ». Le prochain Reload l'écrase si Auto Normalize est coché. |
| La bouger à la souris dans la 3D | Inutile : sa couleur ne change pas (seule l'UV compte), et le prochain Reload la remet à la position du CSV. |

## 5. Quand ça ne marche pas

Le journal de Smode est dans `%APPDATA%\Smode SDK\logs` (un fichier `Smode SDK master Program <date>.txt` par lancement). Un problème n'y est écrit qu'une fois, tant qu'il reste. Les erreurs de fichier y commencent par `GrandmaFixtureConfig: `, et sans ce préfixe dans Status.

| Message (Status ou journal) | Cause | Que faire |
|---|---|---|
| `JSON error: File not found: ` (rien après) | Le chemin ne mène plus à rien : fichier déplacé ou renommé ❔. Les chemins partent de la racine de la bibliothèque (`Tests/GrandMa/...`). | Choisis de nouveau le fichier dans « Fixture Types JSON ». |
| `JSON error: File not found: <chemin>`, `CSV error: File not found: ...` | Pas de fichier à ce chemin. Le JSON est lu en premier : l'erreur du CSV n'apparaît que si le JSON est bon. | Remets le fichier, ou choisis-le de nouveau. |
| `JSON error: Invalid JSON in <fichier>` | Une virgule, un guillemet ou une accolade, ou le fichier n'est pas un `{ ... }`. | Corrige la syntaxe, puis Reload. |
| `JSON error: Unknown mode '<mode>' for <type>` | Mode hors liste : RGB, RGBW, RGBWA, CMY, ColorWheel, Dimmer. | Corrige l'orthographe. |
| `JSON error: Missing palette for <type>` | ColorWheel sans liste `palette`. | Ajoute la palette. |
| `JSON error: Empty palette for <type>` | `palette` vide, ou ses entrées ne sont pas des `{ ... }`. | Remplis-la. |
| `CSV error: Line <n>: <m> columns (18 expected)` | La ligne n du fichier (l'en-tête = ligne 1) a moins de 18 valeurs. | Complète-la avec des `-1`. |
| `syncFixtureTypes: Fixture Type Bank not configured - assign it in the GrandmaFixtureConfig tool` | « Fixture Type Bank » vide, ou l'élément choisi n'a pas de liste de types. | Choisis la banque, puis Reload. |
| `syncFixtureInstances: Fixtures Group not configured - assign it in the GrandmaFixtureConfig tool` | « Fixtures Group » vide : aucune fixture, rien ne part. | Choisis le groupe, puis Reload. |
| `syncFixtureInstances: no FixtureType named '<type>' found for fixture '<nom>'` (avertissement) | Le type de la ligne n'existe pas dans la banque. | Corrige `typeName` ou ajoute le type au JSON. Cette fixture ne reçoit rien. |
| `syncFixtureTypes: failed to instantiate native class 'LedFixtureType' for '<type>'`, `syncFixtureInstances: failed to instantiate class 'SingleFixture' for '<nom>'` | Smode n'a pas pu créer l'objet ❔ | Rare. Vérifie la version de Smode et du plugin ❔. |
| `Refresh Positions: no prior Reload to refresh from - run Reload first` | Pas encore de Reload réussi avec au moins une fixture connue. | Reload. |
| Status `... <n> orphaned (<noms>)` | Fixtures du groupe absentes du CSV. | Supprime-les, ou remets leur ligne. |
| Aucun message, fixtures sans couleur dans la 3D ❔ | « Content Map » vide sur l'outil. Le DMX n'en dépend pas. | Choisis le content map, puis Reload. |
| Aucun message, rien n'arrive sur grandMA | Dans l'ordre : sortie inactive ou sans le content map ; « Fixture Config » vide ou qui vise l'outil d'un autre projet ; « ArtNet Device » vide ; univers différent de la ligne Art-Net Input de la console. | Vérifie dans cet ordre. Côté console : le voyant vert du menu Art-Net. |
| RVB sur les mauvais canaux | « Send Through DMX » recoché sur la banque. | Décoche-le, ou Reload. |
| MS60 en rouge alors que l'image est noire | Le noir est aussi loin de Red, Blue et Green : la première des trois dans la palette gagne, Red (15). | Normal. Le dimmer de la console l'éteint. |
| Le dimmer reste allumé après avoir décoché « Drive Dimmer Channel » | La dernière valeur reste dans l'univers jusqu'au prochain Reload ou Refresh Positions. | Reload. |
| Couleurs mélangées sur les projecteurs | La console sort aussi de la couleur sur ces canaux : en HTP, la plus haute gagne. | Couleur à 0 dans les cues (§1). |

## 6. Le test

**À la main**
1. Ferme Smode : un seul Smode à la fois. Ouvre `Tests/GrandmaTest.project`.
2. À l'ouverture, l'outil fait un Reload. Status : `0 types created, 0 created, 5 updated, 0 orphaned` ❔ (déduit du code).
3. Stage : les 5 fixtures du groupe « GrandMA3 Fixtures », aux positions du CSV. Leurs UV : le tableau du §2.
4. Les couleurs : la mire « Content Test Pattern » est enregistrée **éteinte**. Le content map montre la couleur unie du calque sans nom (un bleu, parti du preset « Cyan »), donc 5 fixtures bleues ❔. Allume la mire et éteins le calque uni : chaque fixture prend la couleur de son coin de mire ❔.
5. La sortie qui envoie est celle sans nom, branchée sur « GrandMaFixtureMapper ». Celle nommée « GrandmaFixtureMapper » est éteinte et branchée sur « Video Output 1 » : ignore-la. « MainVideoOutput » et « LaserOuputDummy » n'ont pas de source.

**Vérifier ce qui part**
- Le device vise l'outil du modèle, pas celui du test (§3) : dans le test, il ne trouve sans doute pas son outil et n'envoie rien, sans message ❔. Pour envoyer, choisis l'outil du test dans « Fixture Config ». Ce réglage est celui du PC : remets ensuite l'outil du modèle, sinon ProjetModele n'enverra plus rien ❔. Si la console est branchée, ses projecteurs reçoivent ces couleurs.
- Mets la couleur unie en rouge pur. Avec « Drive Dimmer Channel » coché (le test garde le défaut), le code donne, sur l'univers 1 (pixel exactement 255, 0, 0 ❔) :

| Fixture | Canaux |
|---|---|
| LMW710 1 | 7 = 255, 8 = 0, 9 = 0, 10 (W) = 0, 6 (dimmer) = 134 |
| RMW710 3 | 21 = 255, 22 = 0, 23 = 0, 24 = 0, 20 = 134 |
| MS60 1 | 36 (roue) = 15 (Red), 34 = 255 |
| MS60 6 | 49 = 15, 47 = 255 |
| BLZStrobe 1 | 57 = 255, 58 = 0, 59 = 0, 55 = 255 |

Tous les autres canaux de l'univers 1 sont à 0. Décoche « Drive Dimmer Channel » puis Reload : les dimmers restent à 0, comme dans le show.

**Test automatique (niveau 1)** : Smode doit ouvrir le projet sans erreur. Ferme Smode avant. Dans PowerShell, depuis `C:\ProgramData\Smode SDK\src\Plugins` :

```
pwsh -NoProfile -File tests\SmodeProjectTest.ps1 -Project C:\Users\PaulE\Documents\Smode\OfficialSmodeBackUpSDK\Tests\GrandmaTest.project
```

- Le script ouvre le projet (80 s environ), le referme et lit le journal. Code de sortie 0 = réussi. Les messages qui dépendent de la machine (device absent, MIDI débranché, cadence du projet) ne comptent pas. Une erreur de fichier ou de banque (§5) fait échouer le test.
- Le journal du 23/12 à 17 h 17 a 3 lignes de l'ancien format (projet enregistré par Smode 14) : `Wrong type: expected string, found variables`, `Unknown variable currentProjectFile in EngineStatus`, `SmodeServerHardware loading failure`. Elles sont avant la ligne « Open » : le script ne les compte pas. Elles disparaîtront une fois le projet ouvert et enregistré dans Smode 15 ❔.
- `Topology -> ... Server does not have project loaded` : bruit connu, sans rapport avec les fixtures. Mais le script ne l'ignore pas : quand elle apparaît, il la compte en « Other » et sort en 1. Si c'est la seule ligne en échec, le projet est bon.

## 7. Pour aller plus loin

- Le README du plugin (en anglais, avec le schéma) : `C:\ProgramData\Smode SDK\src\Plugins\GrandmaFixtureMapper\README.md`. [La fusion Art-Net dans grandMA3](../../2026/GrandMa/merge_artnet_couleur_grandma3.md), [le plan V1 des cues](../../Analyses/2026-12-22_GrandMA_PlanV1.md).
- [Créer un type de fixture grandMA3](../../2026/GrandMa/Fixtures_Grandma/GRANDMA3_FIXTURE_CREATION.md), [installer le script d'export](../../2026/GrandMa/Fixtures_Grandma/README.md), [le modèle](../../2027/README.md), [la carte du système](../../CarteDuSysteme.md).
