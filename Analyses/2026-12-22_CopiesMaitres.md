# Copies maîtres : tests courts dans Smode R15 (22/12/2026)

Smode R15 (15.1618), lancé 6 fois avec `tests\SmodeProjectTest.ps1`. Aucun code de plugin. Aucun fichier suivi de la bibliothèque n'a changé (vérifié, voir la fin).

Abréviations :
- `CM\` = `C:\Users\PaulE\AppData\Local\Temp\claude\3b3c463b21280e40\39d4fb2a-563b-4121-b897-609ffe9da8af\scratchpad\copies_maitres\`
- `Lib\` = `C:\Users\PaulE\Documents\Smode\OfficialSmodeBackUpSDK\`
- `Logs\` = `%APPDATA%\Smode SDK\logs\`, fichiers `Smode SDK master Program <date>.txt`

## Réponses

| # | Question | Réponse |
|---|---|---|
| 1 | Le vrai show a-t-il des rapports fantômes ? | **Oui.** Chaque rapport OSC du show existe aussi dans la copie maître de son fichier, avec le **même Identifier** et les valeurs du fichier. Le rapport BPM **alterne** entre « Aubio » (l'instance) et « Manual » (la copie maître). Il y a bien **4** « 2D Modifier » et **2** analyses aubio. |
| 2 | Une copie maître est-elle rendue ? | **Pas en continu.** Elle est rendue **au chargement** (au moins une passe), puis **plus jamais** : ensuite elle est seulement mise à jour (tools, liens, animations). C'est exactement le sort d'une instance non affichée. |
| 3 | Laser T1 : le pointeur `WeakPointer(LaserOutput)` passe-t-il dans une brique référencée ? | **Oui.** Avec la variable dynamique « Laser Output » remplie, « Missing Laser Output » disparaît. Le témoin à pointeur vide l'affiche. |
| 4 | Laser T11 : une copie maître signale-t-elle ses erreurs ? | **Oui.** Une ligne `Laser2DModifier -> … -> Laser Renderer Missing Laser Output` sort, sans le nom du projet devant. |

---

## 1. Subkultur : les rapports fantômes

### Le montage

- `Subkultur.project` ouvert sur place par le runner, 140 s.
- Avant le run : copie de `.content` dans `CM\q1\Subkultur.content.avant`, SHA256 `D8CD8732…21D1`.
- Écouteur de l'essai MIDI (`midi_spike\tools\osc_listener.py`) sur 127.0.0.1:13000, lancé avant Smode, 175 s.
- Capture : `CM\q1\subkultur_osc.jsonl`, 2937 messages sur 109 s. Résumé : `CM\q1\subkultur_analysis.txt`, fait par `CM\tools\analyze_streams.py`.
- Log : `Logs\…2026-12-22_02-33-15.txt`. Le runner donne « FAILED » à cause des 4 erreurs connues de Subkultur :
  - l.1098-1100 : `EngineStatus` / `SmodeServerHardware` ;
  - l.1922 : `Subkultur -> Show -> Laser -> [Laser2DModifier.2dm] -> … -> Laser Renderer Missing Laser Output`.
- `.content unchanged` après le run.

**Comment je sépare les copies.** Les rapports partent « on change ». Dans une image, les messages arrivent à moins de 2 ms d'écart, et les images sont à environ 40 ms. Plusieurs messages de la même adresse et du même Identifier dans une image sont donc plusieurs objets émetteurs. Ensuite, le contenu dit lequel est l'instance : la copie maître porte les valeurs du fichier, l'instance celles que Subkultur lui donne.

### Les flux

| Adresse | Identifier | Messages | Débit | Instance(s) du show | Copie maître |
|---|---|---|---|---|---|
| `/Smode/ReportBPM` | Report BPM | 230 | 2,1/s | 153 messages, « Current State » = **Aubio** (1,4/s) | 77 messages, « Current State » = **Manual** (0,7/s) |
| `/Smode/ReportSpeed` | Report Speed | 2699 | 24,7/s | 78 messages (0,7/s), Speed From BPM ≈ 1,027 | **2621 messages (24,0/s)**, Speed From BPM = 1,3 |
| `/Smode/ReportEnergy` | Report Energy | 2 | une fois (1ʳᵉ image) | Standard Deviation Factor 3,0, Energy 0,1108 | Standard Deviation Factor 0,925, Energy 0,1413 |
| `/Smode/ReportRandomSystem` | 2D Modifier | 4 | une fois (1ʳᵉ image) | 3 messages : probas 0,8/0,5/0,1, puis 0,5/0,2/0,1 deux fois | 1 message : probas **0,014/0/0,033** |
| `/Smode/ReportRandomSystem` | Led 16x40 | 2 | une fois (1ʳᵉ image) | probas 0,5/0,2/0,1 | probas **0,014/0/0,033** |

D'où viennent ces valeurs :
- **Instances** : les variables dynamiques de Subkultur.
  - Audio : Standard Deviation Factor = 3 et Energy = 0,1108 (`Lib\Subkultur.project\.content:10331-10358`).
  - 2D Modifier n°1, n°2, n°3 : `:10654-10665`, `:10795-10806`, `:10933-10944`.
  - LED : `:10086-10097`.
- **Copies maîtres** : les valeurs des fichiers.
  - Audio : `2026\Audio\AubioReactifSystem.compo:439-441`.
  - 2D Modifier : `2026\2DModifier\2DModifierOrchestrator.2dm:151` (0,014), `:176` (0,033) ; « CS » n'a pas de valeur, donc 0.
  - LED : `2026\Led\Led_160_400_Vertical_Orchestrator.compo:469`, `:494`.

**La première image** (extrait de la capture, temps depuis le premier message). Les instances partent d'abord, puis les copies maîtres, 8 ms plus tard :

```
0.0000 Led 16x40      "Energy -> CDP Proba": 0.5   ...           (instance)
0.0011 Report Energy  "Standard Deviation Factor": 3.0,   "Energy": 0.110781771025   (instance)
0.0033 2D Modifier    "Energy -> CDP Proba": 0.8, "CS": 0.5, "CBT": 0.1   (instance n°1)
0.0043 2D Modifier    0.5 / 0.2 / 0.1                                      (instance)
0.0062 2D Modifier    0.5 / 0.2 / 0.1                                      (instance)
0.0082 Led 16x40      0.014 / 0.0 / 0.033                                  (copie maître)
0.0082 Report Energy  "Standard Deviation Factor": 0.925196850394, "Energy": 0.141313107522   (copie maître)
0.0102 2D Modifier    0.014 / 0.0 / 0.033                                  (copie maître = 4e Random System)
```

### Les réponses

**Les rapports sont-ils doublés ? Oui.**
- Energy, Led 16x40 et BPM : 2 émetteurs.
- 2D Modifier : 4 émetteurs, soit 3 instances et 1 copie maître.
- Energy et Random Systems n'ont envoyé qu'à la première image, parce que rien n'a changé ensuite :
  - pas de MIDI (Pocket et MIDI Mix débranchés) ;
  - Energy est resté fixe pendant tout le run, dans les deux copies.

  En spectacle, chaque changement produira donc 2 messages (4 pour « 2D Modifier »).

**Des identifiants sans instance ? Non, c'est pire.** Les copies maîtres envoient **le même Identifier** que les instances : les labels sont écrits en dur dans les fichiers. OscSoftware ne peut pas les trier par identifiant. Seul le contenu les distingue : ce sont les valeurs par défaut des fichiers.

**Le rapport BPM alterne-t-il ? Oui.**
- Sur 229 transitions entre messages BPM consécutifs, « Current State » change **153 fois**.
- Extrait :

```
 1.238 Aubio   BPM Output 120.78   BPM Aubio 235.50
 1.256 Aubio   BPM Output 235.50   BPM Aubio 235.50
 1.293 Manual  BPM Output 156.0    BPM Aubio 235.59
 2.638 Aubio   BPM Output 235.50   BPM Aubio 153.51
 2.655 Aubio   BPM Output 153.51   BPM Aubio 153.51
 2.726 Manual  BPM Output 156.0    BPM Aubio 154.42
```

**Deux analyses aubio : confirmé.**
- Le « BPM Aubio » de la copie maître bouge tout seul : 77 valeurs, de 0 à 235,59.
- Il est proche de celui de l'instance, mais jamais égal : 235,59 contre 235,50, ou 154,42 contre 153,51.
- Ce sont donc deux AubioAnalyzerDevice qui analysent chacun l'entrée audio. L'analyse du bus audio le déduisait (section 1.5), c'est maintenant observé.

**L'onglet Speed montre surtout la copie maître.**
- 97 % des messages Speed (2621 sur 2699) viennent d'elle.
- Elle a « Speed From BPM » = 1,3 = 156/120 : le BPM manuel du fichier.
- Son « Main Timeline Speed » change à chaque image : 2422 valeurs, de 0 à 1.
- Chez l'instance, Speed From BPM vaut environ 123/120 ≈ 1,027, et « Main Timeline Speed » n'a que 2 valeurs (0,994 et 1,0).

### Les autres destinations OSC configurées

- Config Engine (`%APPDATA%\Smode SDK\configurations\Engine_15_1618.configuration`) :
  - « Osc sender » → 127.0.0.1:13000 (l.81-88). C'est le port écouté.
  - « OscGrandMa » → **192.168.1.199:9000**, depuis 192.168.1.200:13001 (l.134-141).
  - (Pas de l'OSC : « GrandMaArtNet », Art-Net → 192.168.1.199:6454, l.153-160.)
- Le log les crée : `Creating device 127.0.0.1:13000` (l.530) et `Creating device 192.168.1.199:9000` (l.538).
- Dans Subkultur, trois émetteurs visent OscGrandMa (`Subkultur.project\.content:10147-10172`) :
  - `/audio/energy` (inactif) ;
  - `/audio/bpm` ;
  - `/audio/section_change`.
- **Le 9000 est sur la machine de l'Ordonnanceur : je n'ai pas pu l'écouter.**
- Lecture des fichiers (non mesuré) : aucun émetteur des 4 fichiers référencés ne vise OscGrandMa. Les copies maîtres ne devraient donc pas doubler les messages vers l'Ordonnanceur.

---

## 2. Une copie maître est-elle rendue ?

### La brique de test

`CM\templates\RenderProbe.compo.tmpl`, générée par `CM\tools\make_probe.py`.

- **Contenu.** Une compo 256×256 avec une caméra orthographique et un GeometryLayer :
  - le générateur est un `TextureLinesGeometryGenerator` qui lit une **mire interne** (`TestPatternTextureGenerator`) ;
  - le rendu se fait en Thick Lines.
- **Les valeurs écrites seulement pendant le rendu.** Elles sont écrites dans `updateAndGetGeometry()`, que seul le rendu appelle (`C:\ProgramData\Smode SDK\src\Plugins\VideoToGeometry\src\TextureLinesGeometryGenerator.h:95-165`) :
  - `processingTimeMs` (Processing Time) : un chronomètre, donc **une valeur différente à chaque passe** ;
  - `gridWidth` : vaut 0 tant que rien n'est rendu, puis 126 ;
  - `numLines` et `numPoints`.
- **La preuve de mise à jour.** Un `Tick` : une rampe de 6 s jouée par une AnimationBank.
- **Le rapport.** Un `ListObjectStateUi` lit ces 5 valeurs, puis un `OscPacketSender` les envoie sur `/Probe/Render`.
- **L'identifiant.** Un `Parameter(String)` « Name », qui vaut « Master » dans le fichier ; le projet donne autre chose.

Le projet a deux content maps :
- « Shown » 640×360, la cible par défaut, donc affichée dans la vue ;
- « Hidden » 16×16, jamais affichée et sur aucune sortie.

| Run | Calques du projet | Log | Capture OSC |
|---|---|---|---|
| Q2a | « Shown » sur Shown (**affichée**) ; « Hidden » sur Hidden | `Logs\…2026-12-22_02-39-27.txt`, PASSED, 0 signal | `CM\captures\q2a_osc.jsonl`, résumé `q2a_analysis.txt`, vue `q2a.png` |
| Q2b | « Inactive » sur Shown, **calque inactif** ; « Hidden » sur Hidden | `Logs\…2026-12-22_08-18-09.txt`, PASSED, 0 signal | `CM\captures\q2b_osc.jsonl`, `q2b_analysis.txt`, `q2b.png` |

### Les résultats (60 s de capture par run)

| Run | Flux | Messages | Débit | Tick | ProcessingMs | GridWidth / Lines / Points |
|---|---|---|---|---|---|---|
| Q2a | Shown (instance affichée) | 3552 | 58,5/s | 349 valeurs | **2177 valeurs** (0,39 à 1,21 ms) | 126 / 12 / 120 |
| Q2a | Hidden (instance non affichée) | 1455 | 24,0/s | 349 valeurs | **1 seule valeur** (0,7911) | 126 / 12 / 120 |
| Q2a | « Probe ? » = **copie maître** | 1455 | 24,0/s | 349 valeurs | **1 seule valeur** (0,7595) | 126 / 12 / 120 |
| Q2b | Hidden | 227 | 3,8/s | 133 valeurs | **1 seule valeur** (0,6949) | 126 / 12 / 120 |
| Q2b | **Master** (copie maître) | 227 | 3,8/s | 133 valeurs | **1 seule valeur** (0,7967) | 126 / 12 / 120 |
| Q2b | Inactive (calque inactif) | 0 | — | — | — | — |

Dès le premier message, la copie maître a déjà `GridWidth` = 126 et 12 lignes. Extrait de Q2b :

```
0.000 Hidden Tick 0.0417 Ms 0.694899916648865 Grid 126 Lines 12
0.000 Master Tick 0.0417 Ms 0.796700000762939 Grid 126 Lines 12
0.250 Hidden Tick 0.0833 Ms 0.694899916648865 Grid 126 Lines 12
0.252 Master Tick 0.0833 Ms 0.796700000762939 Grid 126 Lines 12
```

### Réponse : rendue au chargement, puis seulement mise à jour

1. **La copie maître est rendue au chargement.** `GridWidth` = 126 et 12 lignes dès le premier rapport : au moins une analyse complète a tourné, donc au moins une passe de rendu du GeometryLayer.
2. **Elle n'est plus jamais rendue ensuite.** `ProcessingMs` est un chronomètre : il change à chaque passe (2177 valeurs pour l'instance affichée). Chez la copie maître, il reste identique à 16 chiffres près pendant 60 s, dans les deux runs. Même chose pour l'instance cachée.
3. **Elle est mise à jour à chaque image**, au même rythme que les instances : son `Tick` prend autant de valeurs.
4. **Avoir ou non une instance affichée ne change rien** pour la copie maître (Q2a contre Q2b).

Ce que ça veut dire pour le coût, en partie déduit :
- **GPU.** Chaque fichier référencé coûte un rendu au chargement, puis rien. Une compo lourde le paye une fois, à l'ouverture.
- **CPU.** Les tools, liens, animations et rapports OSC de chaque copie maître tournent à chaque image. C'est ce que montre la question 1.
- **Human Pose (T12)** : non mesuré. Son worker ONNX naît au premier rendu (`HumanPoseGeometryGenerator.h:130-138`, d'après l'analyse laser). Une brique avec Human Pose **actif par défaut** créerait donc probablement son worker au chargement, dans la copie maître, et le garderait. La règle « inactif par défaut » vaut aussi pour Human Pose.

### À savoir

- **L'Identifier « Master » ne s'est pas appliqué tout seul.**
  - Au run Q2a, la copie maître a gardé le label propre du `ListObjectStateUi` (« Probe ? »).
  - Le lien « Name → label » ne s'est pas déclenché, puisque Name garde sa valeur de fichier. Les instances, elles, ont bien reçu « Shown » et « Hidden » par leur variable dynamique.
  - Au run Q2b, j'ai mis « Master » directement comme label dans le fichier.
  - Dans l'essai MIDI, un `PositiveInteger` passé par `ToStringLinkModifier` s'était appliqué dans les copies maîtres (« Slot 7 »). La différence vient peut-être du type String ; non vérifié.
  - **Conseil :** écrire l'identifiant par défaut **aussi** dans le label du `ListObjectStateUi`.
- **Le moteur est tombé à ~4 mises à jour/s au run Q2b**, quand rien d'affiché n'était à rendre : le Tick avance de 0,25 s par message. Au run Q2a, il tournait à 24/s. Je n'ai pas cherché pourquoi ; ça ne change pas la conclusion.
- L'instance affichée envoie environ 2,4 rapports par image (58,5/s) : `Tick` change à la mise à jour, `ProcessingMs` au rendu de la vue.

### La syntaxe qui a chargé (0 erreur)

Dans la brique (`.compo`, espace `"data"`) :

```
=> 'Parameter(String) @{RP_Name}
{
  label = "Name",
  targets = {=> 'ParameterLinkTarget @{} {target = {"data", -> @{RP_Report}, "label"}}},
  value = "Master"
},
...
=> 'ListObjectStateUi @{RP_Report}
{
  label = "Master",
  expose = false,
  entries =
  {
    => @{} {target = {"data", -> @{RP_Tick}, "value"}, key = "Tick"},
    => @{} {target = {"data", -> @{RP_Lines}, "processingTimeMs"}, key = "ProcessingMs"},
    => @{} {target = {"data", -> @{RP_Lines}, "gridWidth"}, key = "GridWidth"},
    ...
  },
  autoUpdate = true
},
...
layers =
{
  => 'GeometryLayer @{}
  {
    generator = => 'TextureLinesGeometryGenerator @{RP_Lines}
    {
      generator = => 'TestPatternTextureGenerator @{} #1 {resolution = #1 {width = 256, height = 256}},
      size = {width = 9.5, height = 9.5, linked = true, ratio = 1.}
    },
    placement = => 'PositionOrientationSize3dPlacement @{} void,
    renderer = => 'ThickLinesGeometryRenderer @{} #1 {placement = ..., map = => 'UniformTextureGenerator @{} {...}, thickness = 3.}
  }
}
```

Dans le projet, une compo référencée comme générateur, avec une variable dynamique String :

```
generator = => 'ReferenceTextureGenerator @{}
{
  extractor = => 'Parametric2dPlacement @{} {scale = => 'SizePlacement2dScale @{} {size = {width = 1., height = 1., ratio = 1.}}},
  referencer =
  {
    address = {location = "external", file = {path = "RenderProbe.compo"}},
    dynamicVariables =
    {
      => 'DynamicVariable(String) @{} {dynamicVariableSignature = {friendlyName = "Name"}, value = "Shown"}
    }
  }
},
```

Les fichiers chargés sont dans `CM\q2a_affichee\` et `CM\q2b_non_affichee\`.

---

## 3. Laser T1 : le pointeur Laser Output passe-t-il dans la brique référencée ?

### Le montage

Il est fait par `CM\tools\make_laser.py`, qui lit les fichiers de la bibliothèque sans jamais les écrire.

- **Le projet.** Une copie de `Lib\2026\Laser\TESTLASER_R15.project\.content`. Sa copie locale de Laser2DModifier est remplacée par une référence :
  - la copie locale est le `CompoBasedTextureModifier @2322ab28…`, 383 lignes ;
  - elle devient un `ReferenceTextureModifier` vers `Laser2DModifier.2dm`.
- **La brique.** Une copie de `Lib\2026\Laser\Laser2DModifier.2dm`, posée à côté et **identique** au fichier de la bibliothèque (vérifié par `cmp`).
- **Les variables dynamiques de l'instance :**
  - « Laser Renderer » = active ;
  - « Laser Output » = le LaserOutput du Stage (`@b735b41e…`, `TESTLASER_R15.project\.content:180`).
- **Le Line Field.** Celui qui vivait dans la copie locale (`@d35533b4…`) disparaît avec elle. Les 5 effets Line visent donc maintenant le Line Field déjà présent dans `stage.tools` (`@96fa4696…`). Le script vérifie qu'aucun autre objet supprimé n'est encore visé : « ids still referenced outside: none ».

| Run | Dossier | « Laser Output » | Log | Lignes « Missing Laser Output » |
|---|---|---|---|---|
| Témoin | `CM\q3_vide\` | vide | `Logs\…2026-12-22_08-38-14.txt` | **1** (l.1287) |
| T1 | `CM\q3_rempli\` | rempli | `Logs\…2026-12-22_08-39-44.txt` | **0** |
| (Q4) | `CM\q4_maitre_active\` | rempli pour l'instance visible | `Logs\…2026-12-22_08-41-28.txt` | 0 pour cette instance |

La ligne du témoin (l.1287) :

```
2026/12/22 08:38:31.959 engine      Error: TESTLASER_R15 -> Show -> Compo -> Compo -> Group Renderer -> Parametric -> [Laser2DModifier.2dm] -> Laser2DModifier -> Compo Texture Lines -> Texture Lines -> Group -> Laser Renderer Missing Laser Output
```

**Réponse : oui.**
- Remplir la variable dynamique suffit : l'erreur disparaît, et il n'y a aucune erreur de type ni de chargement.
- Cette erreur ne teste que le pointeur (`if (!laserOutput.get())`, `C:\ProgramData\Smode SDK\src\Plugins\EtherDreamLaser\src\LaserGeometryRenderer.h:70-73`). Sa disparition prouve donc que le pointeur arrive résolu dans la brique.

**Les autres lignes, présentes dans les trois runs**, viennent de la Topology et de la base de temps du fichier TESTLASER. Elles ne sont pas des échecs du test :
- `TESTLASER_R15 -> Topology -> MSI (192.168.1.96) Server does not have project loaded` ;
- `Project Timebase 50/1 does not match requested frame rate 24/1` (ignorée par le runner).

Aucune ligne de DAC n'apparaît après l'ouverture.

**Limites :**
- Le fichier a été écrit à la main, puis chargé par Smode. Smode ne l'a pas réenregistré (`.content unchanged`). Le passage par « Enregistrer » dans l'interface et « Reload Instance » n'est pas testé.
- Sans DAC et sans On Air, aucun point n'est parti vers le laser. Le test prouve le pointeur, pas la chaîne jusqu'au DAC.

**La syntaxe qui a chargé** (dans un projet, espace `"@space"`) :

```
=> 'ReferenceTextureModifier @3afbf145-2e42-413d-933a-9413b798f44f
{
  referencer =
  {
    address = {location = "external", file = {path = "Laser2DModifier.2dm"}},
    dynamicVariables =
    {
      => 'DynamicVariable(ActivationState) @…
      {
        dynamicVariableSignature = {friendlyName = "Laser Renderer"},
        value = "active"
      },
      => 'DynamicVariable(WeakPointer(LaserOutput)) @…
      {
        dynamicVariableSignature = {friendlyName = "Laser Output"},
        value = {"@space", -> @b735b41e-1b4f-447f-839d-02a15054ffe6}
      }
    }
  }
}
```

---

## 4. Laser T11 : une copie maître signale-t-elle ses erreurs ?

### Le montage

Dossier `CM\q4_maitre_active\`, même projet que T1 (pointeur rempli), avec deux différences.

1. **Dans la copie de la brique, le Laser Renderer est actif par défaut**, et son pointeur reste vide. Diff contre la bibliothèque :

```
@@ -43,3 +43,3 @@
-            value = "inactive"
+            value = "active"
@@ -171,3 +171,2 @@
-                activation = "inactive", 
                 placement = => 'PositionOrientationSize3dPlacement @7eec672e-…
```

2. **Un témoin « non affiché »** : une content map « Hidden » 16×16 que rien n'affiche, et sur elle un calque « Hidden control ». Ce calque porte une 2ᵉ instance de la brique, Laser Renderer actif, pointeur vide.

### Le log

`Logs\…2026-12-22_08-41-28.txt`, l.1332-1333 :

```
2026/12/22 08:41:46.957 engine      Error: TESTLASER_R15 -> Show -> Hidden control -> [Laser2DModifier.2dm] -> Laser2DModifier -> Compo Texture Lines -> Texture Lines -> Group -> Laser Renderer Missing Laser Output
2026/12/22 08:41:46.958 engine      Error: Laser2DModifier -> Compo Texture Lines -> Texture Lines -> Group -> Laser Renderer Missing Laser Output
```

### Réponse : oui

- **La 2ᵉ ligne vient de la copie maître.** Son chemin commence par `Laser2DModifier`, le label racine de la brique, sans `TESTLASER_R15 -> Show ->` et sans `[Laser2DModifier.2dm]`.
- **L'instance visible, au pointeur rempli, ne signale rien.** Ça confirme encore T1.
- **Le témoin montre qu'une instance non affichée signale aussi ses erreurs.** L'état est calculé à la mise à jour, pas seulement quand on dessine.
- **Chaque erreur ne sort qu'une fois**, au chargement.

Le cas de Subkultur est cohérent avec ce résultat. Dans `Laser2DModifier.2dm`, le renderer est inactif par défaut. Sa copie maître n'a donc rien à signaler, et seule la ligne de l'instance sort.

---

## Ce que ça change dans les analyses

1. **Bus audio, section 1.5.** Les points marqués « déduit » sont maintenant **observés** :
   - rapports doublés ;
   - BPM qui alterne Manual / Aubio ;
   - 2 analyses aubio ;
   - 4ᵉ Random System sur les probas du fichier.

   En plus : **l'onglet Speed d'OscSoftware reçoit surtout la copie maître** (97 % des messages).
2. **La phrase « une copie maître semble ne pas écrire ses erreurs » est fausse** (Q4). Elle les écrit, une fois. Dans Subkultur, on ne voit rien seulement parce que les valeurs des fichiers ne produisent aucune erreur.
3. **Conséquence pour la règle « obligatoire = pointeur, erreur si vide ».** Dans une copie maître, tous les pointeurs exposés sont vides. Un tool qui signale « pointeur vide » produira donc **une erreur par fichier référencé, venue de sa copie maître**, sauf s'il est **inactif par défaut dans le fichier** et activé par l'instance. C'est vrai pour :
   - le Laser Renderer ;
   - le futur récepteur du bus audio (option C de l'analyse) ;
   - le pointeur « Analyzer » proposé pour AubioReactifSystem.

   Le test niveau 1 verra ces lignes. Elles se reconnaissent à leur chemin sans nom de projet.
4. **Laser, section 2.3.**
   - **T11 passe.** La règle « Laser Renderer et Line Field Renderer inactifs par défaut » devient **obligatoire**, et pas seulement une double sécurité.
   - **T12, généralisé.** Une copie maître est rendue une fois au chargement, puis plus jamais. Elle ne charge pas le GPU en continu. Mais tout ce qui naît au premier rendu (worker Human Pose) naîtra aussi dans la copie maître, si c'est actif par défaut.
5. **Laser, T1 passe.** L'option C sur un niveau et l'option B n'ont pas besoin de la variante « plugin ». Le relais sur 2 niveaux (T3) reste à tester.

---

## Fichiers

Dans `CM\` :
- `rapport.md` : ce rapport.
- `tools\` :
  - `analyze_streams.py` : résumé d'une capture OSC par adresse et Identifier, avec le nombre de messages par image et les valeurs par clé ;
  - `make_probe.py` : génère les dossiers de la question 2 ;
  - `make_laser.py` : génère les dossiers des questions 3 et 4.

  L'écouteur réutilisé est `midi_spike\tools\osc_listener.py`.
- `templates\` : `RenderProbe.compo.tmpl`, `RenderProbeTest.project.tmpl`, `ProbeLayer.tmpl`.
- `q1\` :
  - `Subkultur.content.avant` (copie d'avant le run) ;
  - `subkultur_osc.jsonl` ;
  - `subkultur_analysis.txt` ;
  - `subkultur.png`.
- `q2a_affichee\`, `q2b_non_affichee\`, `q3_vide\`, `q3_rempli\`, `q4_maitre_active\` : les fichiers chargés par Smode.
- `captures\` : `q2a_osc.jsonl`, `q2a_analysis.txt`, `q2a.png`, `q2b_osc.jsonl`, `q2b_analysis.txt`, `q2b.png`, `q3_vide.png`, `q3_rempli.png`, `q4_maitre_active.png`.

## Nettoyage et vérifications

- Plus aucun Smode lancé. Les 3 écouteurs se sont arrêtés seuls, et le port UDP 13000 est libre.
- Config Engine remise en place par le runner après chaque run :
  - `currentProject = {path = "OfficialSmodeBackUpSDK/2026/Laser/TESTLASER_R15.project"}`, comme avant ;
  - SHA256 du fichier identique à celui d'avant le premier run (`DDF46004…DF28`) ;
  - `runner.state` = « restored ».
- Mes 5 copies sont retirées de `%LOCALAPPDATA%\SmodeProjectTest\PluginTests`. Il reste les 8 dossiers de plugins qui y étaient déjà.
- Bibliothèque, après tous les runs :
  - `git status --short` : aucun fichier suivi modifié ;
  - `git diff --stat` : vide ;
  - les mêmes 32 fichiers non suivis qu'avant ;
  - `Subkultur.project\.content` identique : SHA256 `D8CD8732D512D45BF35E6478F6D8AD33EBECC8416EBBBAF1C634C4D3779721D1`, avant comme après.
