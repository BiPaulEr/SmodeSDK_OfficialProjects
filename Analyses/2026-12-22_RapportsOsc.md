# Chantier 4 « Rapports OSC » : constat, faisabilité, options (22/12/2026)

Analyse en lecture seule. Aucun fichier de la bibliothèque, d'OscSoftware, d'OrdonnanceurBridge ou des plugins n'a été modifié. Smode n'a pas été lancé.

**Abréviations des chemins**

| Abréviation | Chemin | État lu |
|---|---|---|
| `BIB\` | `C:\Users\PaulE\Documents\Smode\OfficialSmodeBackUpSDK\` | master, 85c8891 |
| `OSCS\` | `C:\Users\PaulE\Documents\CompanyLTD\OscSoftware\` | feature/dynamic-tabs, 7cd7b8b |
| `ORD\` | `C:\Users\PaulE\Documents\CompanyLTD\OrdonnanceurBridge\` | main, a152c3f |
| `PLG\` | `C:\ProgramData\Smode SDK\src\Plugins\` | feature/energy-band-grandma-log |
| `DOC\` | `C:\ProgramData\SmodeTech\Smode SDK\Packages\Smode Doc-master-15.48.ae3a6269-win64\` | doc officielle R15 |
| `SPIKE\` | `C:\Users\PaulE\AppData\Local\Temp\claude\3b3c463b21280e40\39d4fb2a-563b-4121-b897-609ffe9da8af\scratchpad\midi_spike\` | essai MIDI du 22/12 |
| `CFG` | `C:\Users\PaulE\AppData\Roaming\Smode SDK\configurations\Engine_15_1618.configuration` | |

Légende : ✅ prouvé (fichier ou essai), ❔ déduit, à vérifier dans Smode.

---

## 1. Le constat

### 1.1 La mécanique commune des rapports `/Smode/Report*`

Tous les rapports vers OscSoftware sont fabriqués de la même façon :

1. Un **`ListObjectStateUi`** (plugin LiveControlTools) a une liste d'entrées. Chaque entrée vise une variable et peut porter une clé JSON.
   - Description de la classe : `PLG\LiveControlTools\src\LiveControlToolsLibrary.xml:63-72`.
2. À chaque image (`autoUpdate = true`), il reconstruit un objet JSON dans sa variable `state` : `PLG\LiveControlTools\src\ListObjectStateUi.h:73-92`.
   - La clé **`"Identifier"`** vaut `getFriendlyName()`, c'est-à-dire le **`label` du ListObjectStateUi** : `ListObjectStateUi.h:75`.
   - Les autres clés viennent des entrées : la clé tapée, sinon le nom de la variable visée (`ListObjectStateUi.h:79`).
   - Conversion des valeurs (`ListObjectStateUi.h:57-70`) : nombre → nombre JSON, Trigger → son compteur (entier qui grandit), pointeur → nom de la cible, texte → texte.
3. Un **lien** copie `state` dans `stringValue` d'un **`OscPacketSender`** (type `oscString`, `send = {condition = "onChange"}`), sur le device **« Osc sender »**.
4. Le device « Osc sender » envoie vers **127.0.0.1:13000** (`CFG:81-87`).

⚠️ La clé lue par OscSoftware s'appelle **`"Identifier"`**, pas « Random System Identifier » (`OSCS\OscController.py:113`). « Random System Identifier » n'est que le titre du commit 7cd7b8b.

**L'identifiant est tapé une seule fois, dans le fichier de la brique** (le `label` du ListObjectStateUi). Toutes les copies d'une brique envoient donc le même. Le show ne le surcharge nulle part : les instances de Subkultur n'ont de DynamicVariable que pour les paramètres exposés (`BIB\Subkultur.project\.content:10023-10117`).

### 1.2 Tous les envois OSC de la bibliothèque

Inventaire fait par script : tous les `OscPacketSender` des `.compo`, `.2dm` et `.content`, sans `.versions` ni `.bak`.

**a) Chargés par le show Subkultur**

Instances dans Subkultur :
- 2DModifierOrchestrator.2dm ×3 : `Subkultur.project\.content:10605`, `:10746`, `:10884` ;
- Led_160_400_Vertical_Orchestrator.compo ×1 : `:10020` ;
- AubioReactifSystem.compo ×1 : `:10310`.

| # | Fichier : émetteur | Objet, device | Adresse | Contenu (clés, échelle) | Fabrication | Identifiant |
|---|---|---|---|---|---|---|
| 1 | `BIB\2026\Audio\AubioReactifSystem.compo:429-446` | OscPacketSender « Energy OSC Sender », Osc sender | `/Smode/ReportEnergy` (`:433`) | `StandardDeviationFilter HZ Output Trig`, `… HZ Input Detector`, `… Maximum Hz Target` (Hz, réels positifs) ; `Standard Deviation Factor` (nom de variable, pas de clé) ; `StandardDeviationChgtDetector` (compteur de Trigger) ; `Energy` (Percentage 0..1) ; `Energy State` (texte, `AubioEnergy.energyModeName`) | ListObjectStateUi « Report Energy » `:447-498`, lien `:113-128` (`state` `:118` → `stringValue` `:125`) | « Report Energy », label `:449`, tapé dans le fichier |
| 2 | `AubioReactifSystem.compo:998-1012` | « BPM OSC Sender », Osc sender | `/Smode/ReportBPM` (`:1002`) | `Current State` (texte, nom de variable de la banque « BPM State ») ; `BPM Manual`, `BPM Output`, `BPM Aubio` (BPM) | « Report BPM » `:776-810`, lien `:129-144` | « Report BPM », `:778` |
| 3 | `AubioReactifSystem.compo:1631-1649` | « Speed OSC Sender », Osc sender | `/Smode/ReportSpeed` (`:1635`) | `Video Speed State` (texte) ; `Main Timeline Speed` (SpeedFactor) ; `Speed From BPM`, `Speed Energy`, `Speed Manual`, `BPM  Speed Factor` (2 espaces), `Energy Speed Factor` (réels) ; `BPMx5 -> Repetitions` | « Report Speed » `:1572-1630`, lien `:145-160` | « Report Speed », `:1574` |
| 4 | `BIB\2026\2DModifier\2DModifierOrchestrator.2dm:2247-2270` | « OSC_Sender », Osc sender (`:2250`) | `/Smode/ReportRandomSystem` (`:2251`) | `Bank Selected`, `Bank State Selected`, `State Parameters` (texte, de l'orchestrateur) ; `CDP`, `CBS`, `CBT`, `Invert`, `Shape` (compteurs de Trigger) ; `Energy -> CDP/CS/CBT Proba`, `BPMx5 -> Modificator/Invert Proba` (Percentage 0..1) | ListObjectStateUi `:2167-2245`, entrées `:2170-2227`, lien `:2128-2142` | **« 2D Modifier »**, label `:2169`, **le même pour les 3 instances** |
| 5 | `BIB\2026\Led\Led_160_400_Vertical_Orchestrator.compo:4232-4259` | « OSC_Sender », Osc sender | `/Smode/ReportRandomSystem` (`:4236`) | les clés du n° 4, plus `StackBuffer Exp Window Size`, `StackBuffer Float Buffer Size` (entiers), `ColorEffectProbaChgt` (0..1), `Color Effect State` (texte) | ListObjectStateUi `:4131-4231`, lien vers `:4083` | **« Led 16x40 »**, label `:4133` |
| 6 | `BIB\Subkultur.project\.content:10147-10156` | « GrandMaOSCSenderEnergy », **OscGrandMa**, `activation = "inactive"` | `/audio/energy` | un réel, `oscReal`, 0..1 | lien AudioLinks : DV « Energy » (Percentage, `:10331`) → `realValue` | aucun |
| 7 | `Subkultur.project\.content:10157-10165` | « GrandMaOSCSenderBPM », OscGrandMa | `/audio/bpm` | un entier, `oscInteger`, en BPM | DV « BPM » (Real, `:10350`) → `integerValue` | aucun |
| 8 | `Subkultur.project\.content:10166-10173` | « GrandMaOSCSenderSectioChange », OscGrandMa, sans `send` | `/audio/section_change` | entier 1 | lien AudioLinks `:2077-2104` : le détecteur d'énergie déclenche `send.trig` | aucun |

- Le device OscGrandMa envoie de 192.168.1.200:13001 vers **192.168.1.199:9000** (`CFG:134-140`).
- Les émetteurs `/audio/*` sont **dans le projet**, pas dans une brique. On verra en 1.3 pourquoi c'est important.

**b) Pas chargés par Subkultur**

Ces émetteurs se réveilleraient si leur fichier était chargé.

| Fichier : ListObjectStateUi / émetteur | Adresse | Identifiant | Qui le charge |
|---|---|---|---|
| `2026\2DModifier\2DModifierBandsOrchestrator.2dm:2233 / :2313` | ReportRandomSystem | « 2D Modifier » (`:2234`) | `VideoModifierBandsOrchestrator.compo` (test) |
| `2026\2DModifier\VideoModifierOrchestrator.compo:2974 / :3061` (activationRequested) | ReportRandomSystem | « 2D Modifier » (`:2975`) | personne. Il référence en plus `2DModifierOrchestrator.2dm` : 2 flux « 2D Modifier » de plus |
| `2026\Utility\OrchestratorMidiLinkTemplate.compo:634 / :691` | ReportRandomSystem | « 2D Modifier » (`:635`) | personne (recopié dans le Led, `Led_160_400…:3646-3649`) |
| `2026\Led\Led_16_40_Vertical_Orchestator.compo:4888 / :4989` | ReportRandomSystem | « Led 16x40 » (`:4890`) | personne |
| `2026\Laser\NewLaserFromLed.compo` | (référence `Led_160_400_Vertical_Orchestrator.compo`) | « Led 16x40 » | personne |
| `2026\2DModifier\VideoModifier.2dm:5006 / :5041` | ReportRandomSystem | « Ui RS Report » (`:5007`) | MainReference, Festival. Ne se charge plus en R15 (`A_valider.md:168`) |
| `2026\Led\Led_16_40_Vertical.compo:1534 / :1587` | ReportRandomSystem | « Led 16x40 RS Report » | MainReference, même remarque |
| `2026\Utils\RandomSystemMidiLinkTemplate.compo:619 / :641` | ReportRandomSystem | « Ui RS Report » | personne |
| `2026\2DModifier\VideoModifier 2.compo:5701 / :5716` (non suivi par git) | ReportRandomSystem | « VideoReport » | personne |
| `2026\Audio\AudioReactifSystem.compo:386, :1570, :2714, :3126` | ReportEnergy, ReportBPM, ReportSpeed, **ReportHighFrequencySystem** | « Report … » | plus personne depuis fe01452 |

- Personne n'envoie `/Smode/ReportGeneral` : grep sans résultat dans tous les `.compo`, `.2dm` et `.content`.
- Avec les onglets dynamiques, « Ui RS Report » ne serait plus rejeté : il créerait un onglet. `CarteDuSysteme.md:327` est donc périmée sur ce point.

### 1.3 Les doublons d'identifiants, copies maîtres comprises

**Fait prouvé par l'essai MIDI** (`SPIKE\spike.md:219-225`). Pour chaque fichier référencé, Smode charge une **copie maître** avec les valeurs par défaut du fichier. Elle exécute ses tools et envoie son OSC comme une vraie instance.

Recompté sur les captures :
- run 1 (`SPIKE\captures\run1_menu2_osc.jsonl`) : « Slot 0 » arrive à **71,7 messages/s**, soit 3 flux de 24/s confondus (l'instance L3 et les 2 copies maîtres) ;
- run 2 (`run2_menu1_osc.jsonl`) : les deux copies apparaissent à part, « Slot 7 » et « Slot 8 », à 24,0/s chacune.

**Appliqué à Subkultur** (❔ mécanisme prouvé par l'essai, pas encore mesuré sur Subkultur) :

| Identifier | Instances | + copie maître | Flux sous ce nom | Effet attendu dans OscSoftware |
|---|---|---|---|---|
| « 2D Modifier » | 3 | 1 (`2DModifierOrchestrator.2dm`) | **4** | Un seul onglet. Les valeurs de 4 orchestrateurs s'y écrasent à tour de rôle : le bug connu « les 3 partagent l'onglet », en pire. |
| « Led 16x40 » | 1 | 1 | **2** | L'onglet alterne entre l'instance (probas 0,5 / 0,2 / 0,1, `Subkultur…:10084-10098`) et la copie maître (défauts du fichier 0,014 / 0 / 0,033, `Led_160_400…:469`, `:494`). |
| « Report Energy », « Report BPM », « Report Speed » | 1 | 1 (`AubioReactifSystem.compo`) | **2 chacun** | OscSoftware range ces rapports par adresse, pas par Identifier. Les courbes Energy, BPM et Speed mélangent donc deux calculs. Le tempo de la copie maître est celui du fichier. |
| `/audio/*` | — | — | 1 | ✅ Pas de doublon : les émetteurs sont dans le projet, qui n'a pas de copie maître. |

- Les copies maîtres des orchestrateurs ont aussi les liens MIDI Pocket du fichier : elles réagissent au MIDI (❔ pas testé avec un vrai contrôleur, `spike.md:228`).
- Ces doublons chargent aussi le récepteur d'OscSoftware : sa file d'attente fait 10 messages, et au-delà il jette les messages (`OSCS\OSCReceiverFromScratch.py:22`).
- **Aujourd'hui on ne voit pas ces fantômes comme des onglets à part, puisqu'ils portent le même nom.** Dès que le nom viendra du Numéro, ils deviendront des onglets en plus, par exemple « 2D Modifier 0 » ou « 2D Modifier 99 ». Il faut donc les traiter dans ce chantier (voir 4).

### 1.4 `/Smode/ReportGeneral` et la clé « Current RS »

- OscSoftware associe l'adresse au `GeneralUpdater` (`OSCS\OscController.py:305`).
- Une seule clé est connue, **« Current RS »** (`OscController.py:294-296`, `:134-140`) :
  - elle écrit sa valeur dans l'étiquette « Current RS link to MIDI : » (`OSCUi.py:336-338`, `:396`). Le nom dit déjà le concept du Menu : « l'RS relié au MIDI » ;
  - elle émet `currentStateChangedSignal(str)` → `makeCurrentTabSlot` (`:158`, `:164-169`), qui passe sur l'onglet dont **le titre est exactement cette valeur**.
- **Le changement d'onglet ne marche que si le bouton « Tab Automatic » est coché.** Il ne l'est pas au démarrage : aucune propriété `checked` dans `OSCUi.ui:696-700`, ni `setChecked` dans le code.
- ReportGeneral n'a pas d'onglet à lui : `showReportTab` l'ignore (`:194-196`, `:310-315`).
- ⚠️ **Risque de plantage.** Le signal est déclaré `pyqtSignal(str)` (`:128`), et `emit(value)` (`:140`) ne convertit rien. Si Smode envoyait « Current RS » sous forme de nombre (par exemple la valeur du Menu), PyQt lèverait une TypeError dans le slot. Or OscSoftware utilise PyQt5 5.15.11 (`OSCS\requirements.txt`) sans `sys.excepthook`, et une exception non attrapée dans un slot y appelle `qFatal`, ce qui **ferme OscSoftware** (❔ comportement documenté de PyQt ≥ 5.5, pas testé ici).
- Aucun émetteur dans la bibliothèque (1.2).

---

## 2. Les consommateurs

### 2.1 OscSoftware (`OSCS\`, branche feature/dynamic-tabs)

**Réception** (`OSCReceiverFromScratch.py`)
- UDP sur 127.0.0.1:13000 (`:13`).
- Il prend tout ce qui suit le premier `{` comme JSON et ce qui précède comme adresse (`:63-74`). Un message sans `{` (un nombre OSC) est **ignoré**.

**Routage par adresse exacte** (`OscController.py:299-306`, `:343`)
- Une autre adresse, par exemple `/Smode/ReportRandomSystem/2`, est ignorée sans message.

**Ce qui est lu, par adresse**

| Adresse | Clés lues | Où |
|---|---|---|
| `/Smode/ReportEnergy` | Energy State, Energy (courbe −0,1..1,1), Standard Deviation Factor, StandardDeviationFilter HZ Input Detector / HZ Output Trig / Maximum Hz Target, StandardDeviationChgtDetector (courbe de différences de compteur) | `:277-289` |
| `/Smode/ReportBPM` | BPM Output, Current State, BPM Manual, BPM Aubio (courbes 0..300) | `:252-259` |
| `/Smode/ReportSpeed` | Video Speed State, Speed Manual, BPMx5 -> Repetitions, `BPM  Speed Factor` (2 espaces), Speed From BPM, Energy Speed Factor, Speed Energy, Main Timeline Speed (courbe −20..20) | `:262-274` |
| `/Smode/ReportHighFrequencySystem` | Filter 1..5, Standard Deviation Factor 1..5, ColorEffect…, MaximumForAllFunction | `:230-249` |
| `/Smode/ReportRandomSystem` | **Identifier**, puis Bank Selected, Bank State Selected, State Parameters, les 5 probas, CDP, CBS, CBT, Invert, Shape | `:112-125`, `Widget\RandomSystemWidgetController.py:10-24` |
| idem, si l'Identifier est l'un de ceux écrits dans le code | « Laser RS », « Mask Binaire RS », « Led 16x40 » → + StackBuffer Float Buffer Size, StackBuffer Exp Window Size ; seulement « Led 16x40 » → + Color Effect State, ColorEffectProbaChgt | `OscController.py:183-188`, `RandomSystemWidgetController.py:30-32` |
| `/Smode/ReportGeneral` | Current RS (texte = titre d'onglet) | `:294-296`, `:134-140` |

**Ce qui casse si une clé change**

| Changement côté show | Effet dans OscSoftware |
|---|---|
| Clé de valeur renommée ou supprimée | L'afficheur correspondant se fige, **sans erreur** : `widget_mapping.get` renvoie None. |
| Identifier renommé (par exemple « Led 16x40 » → « Led 16x40 4 ») | Un nouvel onglet est créé (onglets dynamiques), mais **les widgets propres au LED disparaissent** : le test est fait sur le nom exact (`:183-188`). |
| Identifier qui n'est pas un texte | Rapport rejeté (`:115`, `:119-121`). |
| Adresse changée | Rapport ignoré, sans message. |
| « Current RS » envoyé en nombre | Plantage probable (1.4). |
| Deux sources avec le même Identifier | Même onglet, valeurs mélangées. |

⚠️ **Branche.** La branche `master` d'OscSoftware n'a pas les onglets dynamiques. Ses noms sont écrits dans le code (`git show master:OscController.py`, lignes 244-248 : « Laser RS », « Mask Binaire RS », « Led 16x40 », « 2D Modifier »). Avec master, tout nom tiré du Numéro serait **rejeté** (« Identifier : … does not exist »). Il faut donc fusionner feature/dynamic-tabs avant le spectacle.

### 2.2 OrdonnanceurBridge (`ORD\`, branche main)

- **Écoute** sur `0.0.0.0:9000` (`osc_receiver.py:21`, `main_window.py:57`), et sur 9001 pour les retours GrandMA3 (`main_window.py:63`).
- **Lit trois adresses, sans identifiant** (`osc_receiver.py:59-61`) :
  - `/audio/energy` → `float(value)` (`:33-36`) : échelle **0..1**, comparée aux seuils 0,05 / 0,10 / 0,45 (`state_machine.py:35`, `:138-140`) et 0,75 pour PEAK (`:160`) ;
  - `/audio/bpm` → `float(value)` (`:38-41`), arrondi pour le curseur BPM (`main_window.py:1002`) ;
  - `/audio/section_change` → n'importe quel message lève un drapeau à usage unique (`:43-46`, `:73-79`). La valeur est ignorée.
- **Toute autre adresse** va dans `_on_unmapped` (`:48-55`, `:62`). Elle est affichée, et elle **compte comme « on reçoit »** (`last_received_at`). Un `/Smode/*` envoyé par erreur sur 9000 ferait croire que l'entrée est vivante.
- **Ce qui casse.**
  - Adresse renommée : la valeur n'arrive plus. L'Ordonnanceur garde la dernière valeur (`main_window.py:1006-1009`).
  - Échelle de l'énergie changée (0..100 par exemple) : les états basculent faux, PEAK en permanence.
  - **Deux émetteurs du même `/audio/*`** : le receveur prend la dernière valeur, l'énergie et le BPM sautent entre les deux, et `section_change` arrive deux fois.
  - Il ne peut pas filtrer : un nombre OSC nu ne porte pas d'identifiant.
- **Rien de ce chantier ne touche ses adresses.** La seule règle à tenir : ne jamais mettre un émetteur `/audio/*` dans une brique référencée sans le couper dans sa copie maître (voir 4).

---

## 3. Faisabilité dans Smode

### 3.1 Fabriquer un texte (nom ou adresse) à partir d'un entier : ✅ oui

**Prouvé par l'essai MIDI** (`SPIKE\spike.md:129-146`, run 1 à 4).
- Un `Parameter(PositiveInteger)` « Numéro » vise le **`label`** d'un ListObjectStateUi, avec la chaîne de modificateurs `ToStringLinkModifier` puis `AppendStringLinkModifier {string = "Slot ", appendBefore = true}`.
- Le rapport sort avec `"Identifier": "Slot 1"`, `"Slot 2"`… dès la première image, sans erreur dans le log (`spike.md:78-80`).
- Ça marche parce que l'Identifier **est** le label (`ListObjectStateUi.h:75`).

Autres briques vues, qui confirment ou remplacent :

| Brique | Preuve | Usage possible |
|---|---|---|
| `ToStringLinkModifier`, « Change the Input number into character strings » | `DOC\reference\elements\animation\links\modifier\converter\to-string.html`, `DOC\skins\ToStringLinkModifier.png` | entier → texte |
| `AppendStringLinkModifier` | absent de la doc 15.48, marche en 15.1618 (essai) | préfixe ou suffixe |
| Liens texte → texte | `Led_160_400_Vertical_Orchestrator.compo:183-194` (`bankSelected` → `Parameter(String)`) | copier un nom |
| `Parameter(String)` exposé, une valeur par instance | `Subkultur.project\.content:10023-10036` (DynamicVariable(String)) | nom tapé à la main (repli) |
| `SetLinkModifier` (« la constante peut être n'importe quoi ») + `IfEqualLinkCondition` | `DOC\…\modifier\operator\set.html`, `condition\if-equal.html` | table Numéro → nom, lourde : à éviter |
| Entrée de ListObjectStateUi avec la clé `"Identifier"` | `ListObjectStateUi.h:75-80` : la clé est réécrite par l'entrée (❔ pas testé) | surcharger le nom sans toucher au label |
| Python / Lua (`PythonScriptTool`, `LuaScript` dans `DOC\skins`) | doc seulement | inutile ici |

- **Adresse par instance** (`/Smode/ReportRandomSystem/2`, avec AppendString sur `address` du sender) : faisable en principe, mais **déconseillé**. OscSoftware route sur l'adresse exacte (2.1), et l'Identifier fait déjà ce travail.
- **Plugin** : un champ « numéro » dans ListObjectStateUi n'est plus utile, puisque l'essai l'a fait avec les modificateurs intégrés.

**Où doit vivre le rapport.** Aujourd'hui, le ListObjectStateUi et son sender sont **dans la copie embarquée du template MIDI** :
- `2DModifierOrchestrator.2dm:1689-1691` (compo « RandomSystemMidiLinkTemplate »), rapport en `:2167` ;
- `Led_160_400…:3646-3649` (« OrchestratorMidiLinkTemplate »), rapport en `:4131`.

Ses entrées visent des objets de l'orchestrateur (paramètres de `MainParameters`, VirtualParameterBankOrchestrator). Dans `OrchestratorMidi.compo`, fichier séparé et partagé, elles ne pourraient plus les viser (❔ un pointeur ne traverse pas une référence). Le préfixe de nom (« 2D Modifier », « Led 16x40 ») dépend aussi du type d'orchestrateur.

➡️ **Le rapport doit rester dans le fichier de chaque orchestrateur**, et `OrchestratorMidi.compo` ne doit contenir **aucun** OscPacketSender (sinon une copie maître de plus). ⚠️ Au chantier 1, si l'on supprime la compo embarquée en bloc, les rapports partent avec elle : il faut d'abord déplacer ListObjectStateUi, OscPacketSender et le lien `state → stringValue` à la racine de l'orchestrateur.

### 3.2 Si c'était impossible : alternatives

C'est possible, mais deux alternatives restent utiles comme options ou comme replis :
- **Le Numéro comme valeur dans le JSON** (`"Numero": 2`) : une entrée de ListObjectStateUi vers `Numéro.value`. Smode le sait déjà faire : l'essai envoyait `"Numero": 1` (`SPIKE\captures\run1_menu2_osc.jsonl`, premières lignes). OscSoftware compose alors le nom.
- **Un nom tapé par instance** : un `Parameter(String)` exposé, relié au label. C'est contraire à la décision Q8 (« pas de nom réglé à la main », `A_valider.md:126`).

### 3.3 Rendre visible la valeur du Menu en OSC

| Voie | Comment | Pour | Contre |
|---|---|---|---|
| **M1. ReportGeneral au niveau du projet** | Un ListObjectStateUi « General » + OscPacketSender `/Smode/ReportGeneral` **dans le projet**, entrée `"Menu"` → paramètre Menu du projet (ou directement le CC). Précédent : le rapport `/Spike/Project` de l'essai sortait `"Menu": 2.0` depuis un paramètre de projet. | Un seul émetteur, pas de copie maître (le projet n'est pas référencé). | OscSoftware doit relier Menu → onglet par le Numéro. Il lui faut donc `"Numero"` dans chaque rapport RS. |
| M2. `"Menu"` dans chaque rapport RS | Entrée en plus dans chaque orchestrateur. | Pas d'émetteur en plus. | N copies du même nombre ; la copie maître envoie un Menu par défaut à filtrer. |
| M3. `"Current RS"` en texte, fabriqué depuis Menu | Menu → ToString → AppendString(« RS ») au niveau du projet. OscSoftware fonctionne déjà avec ça. | Aucun changement de code pour le changement d'onglet. | Ne marche que si **tous** les onglets s'appellent « RS n », sans type. Menu est un `Real` dans l'essai : ToString donnerait peut-être « 2.0 » ❔ et l'onglet ne serait pas trouvé, sans bruit. |

**À éviter dans tous les cas** : envoyer `"Current RS"` sous forme de nombre (plantage, 1.4).

---

## 4. Options concrètes

Base commune aux trois options :
- **Couper les copies maîtres à la source.** Le Numéro par défaut du fichier vaut **99**, comme le conseille l'essai (`spike.md:225`). Deux cibles en plus sur Numéro, avec le motif Enable/Disable de l'essai (`spike.md:181-190`) : `IfEqualLinkCondition 99 → DisableLinkModifier` et `IfNotEqualLinkCondition 99 → EnableLinkModifier`, sur `activation` de l'OscPacketSender. La copie maître est alors muette, et sa porte MIDI reste fermée (MenuGate ≥ 0,5).
- **Audio** (`AubioReactifSystem.compo`) : un paramètre exposé « Rapports OSC » (ActivationState) **inactif par défaut dans le fichier**, qui pilote l'`activation` des 3 senders. Subkultur le met à actif. Les clés ne changent pas : ce n'est pas un changement de contrat.
- **OrdonnanceurBridge : aucun changement.** Règle à écrire dans la fiche du projet modèle : les émetteurs `/audio/*` restent dans le projet. Si le chantier « bus audio » les met un jour dans `AubioReactifSystem.compo`, ils prennent le même interrupteur.
- **OscSoftware** : fusionner feature/dynamic-tabs, et filtrer en plus `Numero == 99` (ceinture et bretelles).

### Option A : nom complet fabriqué dans Smode, plus Numero dans le JSON (recommandée)

| Côté | Ce qu'on construit |
|---|---|
| Show (orchestrateurs) | Numéro (`PositiveInteger`, exposé, défaut 99) vise : (1) le `label` du ListObjectStateUi via `ToString` + `AppendString("2D Modifier ", appendBefore)`, ou `"Led 16x40 "` dans le LED ; (2) l'`activation` du sender (base commune) ; (3) la porte MIDI de la brique. Nouvelle entrée `"Numero"` → `Numéro.value`, la clé ASCII de l'essai. |
| Show (projet) | Un rapport `/Smode/ReportGeneral` : `{"Identifier": "General", "Menu": <Menu>}` (M1). |
| Contrat `/Smode/ReportRandomSystem` | `Identifier` devient « 2D Modifier n » ou « Led 16x40 n ». Nouvelle clé `Numero` (entier). **99 réservé** aux copies maîtres. |
| Contrat `/Smode/ReportGeneral` | Nouvelle clé `Menu` (nombre, éventuellement réel). `Current RS` n'est plus envoyé, mais reste accepté. |
| OscSoftware | (1) `RandomSystemUpdater.update` : ignorer `Numero == 99` **avant** de créer l'onglet, retenir Numero → Identifier. (2) `addRandomSystemTabSlot` : tester le type par préfixe (nom sans le « n » final) au lieu du nom exact (`:183-188`). (3) `GeneralUpdater` : `"Menu"` → `round(Menu)` → Identifier → `makeCurrentTabSlot`. `"Current RS"` passe par `str()`. (4) Fusionner feature/dynamic-tabs. |
| OrdonnanceurBridge | rien |

- **À la main, à l'import d'une brique** : taper le Numéro de l'instance dans le show (unique, de 1 à N ; 0 = « suit tout » ; jamais 99). Si le Menu est distribué par le projet, ajouter aussi la DV « Menu » de l'instance aux cibles du Menu du projet (comme dans `MidiSpike.project`).
- **Si on oublie le Numéro** : l'instance reste à 99, **muette en OSC et sourde au MIDI**. L'échec se voit tout de suite (pas d'onglet, rien ne bouge).
- **Deux instances avec le même Numéro** : même onglet, valeurs mélangées (le bug d'aujourd'hui).
- **Si on oublie OscSoftware** : avec master, plus aucun onglet RS. Avec dynamic-tabs non modifié, les onglets apparaissent mais l'onglet LED perd ses widgets StackBuffer et couleur, et le Menu est ignoré (clé inconnue, sans plantage).

### Option B : Numero dans le JSON, nom composé par OscSoftware

| Côté | Ce qu'on construit |
|---|---|
| Show | Le label reste le type (« 2D Modifier »). Entrée `"Numero"` → Numéro. Base commune (99, gate). ReportGeneral `"Menu"` comme dans A. |
| Contrat | `Identifier` **ne change pas**. Nouvelle clé `Numero`. Nom d'onglet = `f"{Identifier} {Numero}"`. |
| OscSoftware | Composer la clé d'onglet, filtrer 99, Menu → onglet. Le test LED par nom exact (`:183-188`) reste valable. |
| OrdonnanceurBridge | rien |

- À l'import : la même chose que A.
- Si on oublie OscSoftware : tout retombe **sans bruit** dans un seul onglet par type, comme aujourd'hui.
- Autres contre :
  - le nom n'existe que dans OscSoftware ; dans Smode, toutes les instances gardent le même label ;
  - l'Identifier seul n'est plus unique : tout futur consommateur, comme la page web prévue, doit combiner deux clés ;
  - c'est moins fidèle à la décision « un nom par instance, tiré du Numéro ».

### Option C : tout par le texte, OscSoftware presque inchangé

| Côté | Ce qu'on construit |
|---|---|
| Show | Le nom de chaque orchestrateur est « RS n » : AppendString(« RS ») dans tous les types. Au projet, `"Current RS"` = Menu → (arrondi) → ToString → AppendString(« RS »), envoyé en texte sur ReportGeneral (M3). Base commune. |
| Contrat | `Identifier` = « RS n ». ReportGeneral `Current RS` (texte, déjà connu). |
| OscSoftware | Le changement d'onglet marche déjà, il suffit de cocher « Tab Automatic ». Il faut quand même un moyen de reconnaître le LED : une clé `Type` ou un préfixe. Sans filtre numérique, les fantômes se reconnaissent au texte « RS 99 ». |
| OrdonnanceurBridge | rien |

- À l'import : la même chose que A. Le Numéro doit en plus être **unique pour tous les types**.
- Si une conversion donne « RS 2.0 » au lieu de « RS 2 » ❔, l'onglet ne change pas, **sans aucun message**.
- Les onglets perdent le type (« RS 2 » ne dit pas que c'est un 2D Modifier).

---

## 5. Recommandation : option A

1. **Elle applique la décision à la lettre** : un nom par instance, tiré du Numéro, visible à la fois dans Smode (label) et dans OscSoftware (onglet). La technique est prouvée par l'essai.
2. **Le Numéro en clé numérique donne à OscSoftware une prise robuste.** Il sert pour le Menu et pour filtrer les fantômes, sans analyser de texte, et évite le piège « Current RS en nombre ».
3. **Les copies maîtres sont coupées à la source** (99 + gate, interrupteur pour l'audio). Les doublons d'aujourd'hui disparaissent aussi (1.3), et OrdonnanceurBridge n'a rien à faire.
4. **Oublier le Numéro fait un échec visible**, pas un mélange silencieux. Comme le projet modèle (chantier 5) aura ses instances déjà numérotées, l'import d'une brique brute restera rare.

⚠️ **Un point contredit une décision du 22/12.** Le défaut 99 dans les fichiers remplace « Numéro 0 par défaut = suit tout le MIDI » (`A_valider.md:146`, `:153`). Une instance fraîchement importée serait sourde au MIDI jusqu'à ce qu'on tape son Numéro. C'est la question 1.

---

## 6. Tests à faire dans Smode

Dans un projet de test, qui n'est pas soumis au contrat OSC. Écouter 127.0.0.1:13000 avec `SPIKE\tools\osc_listener.py`, OscSoftware fermé (il prend le port).

| # | Test | Attendu |
|---|---|---|
| T1 | **Mesurer les fantômes actuels** : ouvrir Subkultur tel quel, compter les messages/s par adresse et par Identifier. | « 2D Modifier » ≈ 4 flux, « Led 16x40 » ≈ 2, chaque Report audio ≈ 2. Côté LED, les probas 0,014 / 0 / 0,033 de la copie maître. Ça confirme 1.3. |
| T2 | Label par le Numéro **dans un vrai orchestrateur** (rapport à la racine du .2dm, pas dans la compo embarquée), avec le préfixe « 2D Modifier ». | `"Identifier": "2D Modifier 2"` dès la 1re image, 0 erreur. |
| T3 | Gate du sender : Numéro 99, puis 2, puis 99. | Aucun paquet à 99, des paquets à 2. Vérifie aussi qu'un OscPacketSender `inactive` n'envoie rien, ce qui valide le « 🔇 » de GrandMaOSCSenderEnergy. |
| T4 | Importer l'orchestrateur dans un projet vierge. | La DynamicVariable Numéro de la nouvelle instance prend-elle le défaut du fichier (99) ? Ça décide de l'expérience à l'import (Q1). |
| T5 | Entrée `"Numero"` → PositiveInteger, et `"Menu"` → Real. | `2` (entier) et `2.0` (réel) dans le JSON. |
| T6 | ReportGeneral au niveau du projet : faire varier Menu. Avec un OscSoftware **non modifié**, puis une branche de test modifiée. | Non modifié : la clé `Menu` est ignorée, pas de plantage. Modifié : l'onglet suit, « Tab Automatic » coché. |
| T7 | Réenregistrer l'orchestrateur dans Smode, puis le recharger. | Le lien vers `label` survit. Le label enregistré (« 2D Modifier 99 ») ne gêne pas. |
| T8 | Interrupteur « Rapports OSC » d'`AubioReactifSystem.compo` inactif dans le fichier, actif dans le show. | Un seul flux par Report audio. |

---

## 7. Questions ouvertes

Seulement celles dont la réponse change ce qu'on construit.

1. **Numéro par défaut dans les fichiers : 99 ou 0 ?**
   - 99 : les copies maîtres sont muettes et fermées au MIDI. Une instance importée est sourde au MIDI et muette en OSC tant que tu n'as pas tapé son Numéro.
   - 0 : la décision du 22/12 tient. En revanche, les copies maîtres suivent tout le MIDI et envoient « … 0 ». OscSoftware doit alors cacher tout rapport `Numero == 0`, et une vraie instance laissée à 0 n'aurait plus d'onglet.
2. **Le Numéro est-il unique pour tout le show** (2D Modifier et LED dans la même numérotation, le Menu en choisit un), **ou propre à chaque type ?** Ça change la règle Menu → onglet dans OscSoftware, et exclut l'option C dans le second cas.
3. **Le Menu existe-t-il comme paramètre du projet** (le CC lu une fois, puis distribué aux instances, comme dans l'essai), **ou chaque brique lit-elle le CC elle-même ?** Ça dit où le rapport `/Smode/ReportGeneral` lit sa valeur, et s'il y a une cible « Menu » à ajouter à chaque import.
4. **« Tab Automatic » coché par défaut au démarrage d'OscSoftware ?** Une ligne de code. Sinon, le suivi du Menu reste éteint tant qu'on n'a pas cliqué.
