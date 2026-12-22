# Contrat de la brique `OrchestratorMidi.compo`

Analyse en lecture seule, faite le 22/12/2026.

## État lu et conventions

**Les bibliothèques lues :**
- Bibliothèque R15 : `C:\Users\PaulE\Documents\Smode\OfficialSmodeBackUpSDK`, au commit **323cc81** (22/12, 02:18, « fix: UID Conflict in VideoModifierOrchestrator.compo »). Les fichiers analysés n'ont aucune modification locale. Seul `A_valider.md` est modifié, et il n'est pas analysé ici.
- Ancienne bibliothèque R13/R14, pour l'ancien menu seulement : `C:\Users\PaulE\Documents\Smode\OfficialSmodeBackUp`.

**Chemins :** ils partent de la racine de la bibliothèque R15, sauf indication contraire.

**Lignes :**
- Les preuves s'écrivent `fichier:ligne`.
- Dans une table placée sous un fichier, `Lnnnn` veut dire `ce fichier:nnnn`.
- « lien / id » donne deux lignes : celle du lien, puis celle de son `MidiControllerIdentifier`.

**Fiabilité :**
- **V** = vérifié dans les fichiers.
- **D** = déduit, pas vérifié dans Smode.

**Abréviations :**
- CDP = Change Duo Parameter.
- CS = Change State.
- CBT = Change Bank Trigger.

### Les devices MIDI

Source : `C:\Users\PaulE\AppData\Roaming\Smode SDK\configurations\Engine_15_1618.configuration:98-125` (V).

| Nom exact dans les fichiers | Matériel | Canal utilisé |
|---|---|---|
| `Pocket Control` (factory « Remote Control ») | Pocket Control, USB vid_0218 pid_0402 | 1 |
| `MidiMix` (factory « Remote Control ») | « MIDI Mix », USB vid_09e8 | 1 |

### Les sortes d'orchestrateur

| Sorte | Fichier | Usage |
|---|---|---|
| **2D Modifier** | `2026/2DModifier/2DModifierOrchestrator.2dm` | 3 instances dans Subkultur : `Subkultur.project/.content:10601`, `:10742`, `:10880` (V) |
| **2D Modifier Bands** | `2026/2DModifier/2DModifierBandsOrchestrator.2dm` | Pas dans Subkultur. Référencé par `2026/2DModifier/VideoModifierBandsOrchestrator.compo:128-132`, un fichier non suivi par git (V) |
| **Led** | `2026/Led/Led_160_400_Vertical_Orchestrator.compo` | 1 instance dans Subkultur : `Subkultur.project/.content:10012` (V) |

Fichiers qui portent aussi le gabarit MIDI, mais qui ne sont pas des sortes à câbler :

| Fichier | Statut |
|---|---|
| `2026/2DModifier/VideoModifierOrchestrator.compo` | Banc de test. Il référence `2DModifierOrchestrator.2dm` (`:5112-5116`). Sa copie intégrée est inactive (`:37`) (V) |
| `2026/Led/Led_16_40_Vertical_Orchestator.compo` | Copie non référencée de la Led : même MIDI, UUID différents (V) |
| `2026/Utility/OrchestratorMidiLinkTemplate.compo` | Gabarit v2. Ses cibles sont ABSENT (V) |
| `2026/Utils/RandomSystemMidiLinkTemplate.compo` | Gabarit v1 |
| `2026/2DModifier/VideoModifier.2dm`, `2026/2DModifier/VideoModifier 2.compo`, `2026/Led/Led_16_40_Vertical.compo`, `2026/Laser/LaserCompo.compo` | Ancienne génération. Ces fichiers ne se chargent plus en R15 (`A_valider.md:175`). Je ne m'en sers que comme historique |

---

## 1. Les contrôles MIDI réellement utilisés

### 1.1 Une ligne par contrôle

Le comportement est identique dans les 3 sortes, sauf pour les lignes marquées « Led seulement » (V : `out/miditable.tsv`, produit par `tools/miditable.py`).

| Device | Can. | Type | N° | Étiquette actuelle | Étiquette juste | Modificateur de source | Effet réel |
|---|---|---|---|---|---|---|---|
| Pocket Control | 1 | CC | 6 | « Energy -> CDP Proba C1C17 » | Energy -> CDP Proba (CC6) | ToPercentage (max 127) | Probabilité qu'un changement d'énergie déclenche CDP |
| Pocket Control | 1 | CC | 7 | « Energy -> CS Proba C1C18 » | Energy -> CS Proba (CC7) | ToPercentage (max 127) | Idem pour CS |
| Pocket Control | 1 | CC | 8 | « Energy -> CBT Proba C1C19 » | Energy -> CBT Proba (CC8) | ToPercentage (max 127) | Idem pour CBT |
| Pocket Control | 1 | CC | 9 | « BPMx5 -> Invert Proba  C1C9 » | **BPMx5 -> Shape Proba** | ToPercentage (max 127) | Probabilité des tirages BPMx5 sur **Shape** (voir plus bas) |
| Pocket Control | 1 | CC | 10 | « BPMx5 -> Modificator  C1C10 » | **BPMx5 -> Invert Proba** | ToPercentage (max 127) | Probabilité des tirages BPMx5 sur **Invert** |
| Pocket Control | 1 | CC | 26 | « CDP C1C26 » | CDP | IfEqual(127) + Trig | Déclenche CDP |
| Pocket Control | 1 | CC | 27 | « CDP C1C27 » | **CS** | IfEqual(127) + Trig | Déclenche CS |
| Pocket Control | 1 | CC | 28 | « CBT C1C28 » | CBT | IfEqual(127) + Trig | Déclenche CBT |
| Pocket Control | 1 | CC | 29 | « Invert C1C29 » | Invert | IfEqual(127) + Trig | Déclenche Invert |
| Pocket Control | 1 | CC | 30 | « Modificator C1C30 » | **Shape** (« Modificator » est l'ancien nom de Shape) | IfEqual(127) + Trig | Déclenche Shape |
| Pocket Control | 1 | CC | 31 | « Rep C1C31 » | BPMx5 Repetitions (1 à 5) | IfEqual(127) + Trig | +1 sur les répétitions de la rampe BPMx5, qui revient à 1 après 5 (départ à 3) |
| Pocket Control | 1 | CC | 22 | « SetBankIndexFromPercentage » | Bank Selector | **aucun** (0..127 brut) | Choix de la banque de l'orchestrateur. **Led seulement** |
| MidiMix | 1 | CC | 56 | « Channel 1 - Control Change 56 ->ColorChgtProba » | Color Effect Proba | **aucun** (0..127 brut) | Probabilité d'un changement aléatoire d'effet couleur. **Led seulement** |
| MidiMix | 1 | CC | 58 | « StackBuffer Exp Size C1-C58 » | StackBuffer Exp Window Size | aucun (brut) | `StackMemoryBufferFunctionShape.expWindowSize`. **Led seulement** |
| MidiMix | 1 | CC | 59 | « StackBuffer Size C1-C59 » | StackBuffer Size | Remap 0..127 -> 0..500 | `StackMemoryBufferFunctionShape.float32bufferSize`. **Led seulement** |
| MidiMix | 1 | CC | 60 | « Led16x40 Color Effect Selection C1-C60 » | Color Effect Selection | MidiToAction -> SelectStateBankMidiAction (4 zones) | Applique l'un des 4 états de « Led 16x40 Color State Bank ». **Led seulement** |
| MidiMix | 1 | noteOff | 22 | « Led16_40 Act C1-C22 » | (sans cible) | IfEqual(127) + Toggle | **Rien**. Le lien n'a pas de cible. **Led seulement** |

**Les étiquettes des liens sont fausses partout** (V) : le suffixe `C1C17/18/19` sur les CC 6/7/8, « CDP » sur le CC27, et le croisement BPMx5 Invert / Shape. Preuve dans `2026/2DModifier/2DModifierOrchestrator.2dm` :
- CC9 vise le paramètre « BPMx5 -> Invert Proba » (`:190`). Ce paramètre règle le `TriggerProbabilityModifier` de « Invert Inter » (`:1765`, `:1768`). La cible de « Invert Inter » est le déclencheur **Shape** `@f0199cf9-2877…` (`:1775`, puis `:94`).
- CC10 vise « BPMx5 -> Modificator Proba » (`:178`). Ce paramètre règle « Modifier Inter » (`:1783`, `:1786`), dont la cible est **Invert** `@f0199cf9-c3f9…` (`:1793`, puis `:83`).
- Le croisement existe déjà dans le gabarit v1 : `2026/Utils/RandomSystemMidiLinkTemplate.compo:107-140` (V).

**La chaîne complète de Rep** (`2026/2DModifier/2DModifierOrchestrator.2dm`) (V) :
1. Le déclencheur « Rep » `:1747` est dans la banque « RandomSystem Inter Trigger » (`:1714`).
2. Il passe par un `IncrementalModifier {currentValue = 3}` (`:1752`). Max vaut 5 et Min vaut 1 par défaut (`src/Plugins/LiveControlTools/src/LiveControlToolsLibrary.xml:24-28`, dans le dépôt des plugins).
3. Il arrive sur `.parameters.repetitions` de la rampe « BPMx5 -> Inter » (`:1717-1745`).

**Contrôles morts** : ils ont un lien, mais aucune cible (V).
- Ils sont dans la banque racine « Led16x40 Pocket To RS » : `2026/Led/Led_160_400_Vertical_Orchestrator.compo:9-178`. Les mêmes se trouvent dans `2026/Led/Led_16_40_Vertical_Orchestator.compo:11-178`.
- Pocket Control CC6, 7 et 8, avec les étiquettes « BPMx5 -> CDP Proba C1C6 », « BPMx5 -> CS C1C7 » et « BPMx5 -> CBT Proba C1C8 » (`:14`, `:27`, `:40`).
- CC20 « Energy -> Invert C1C20 » (`:53`) et CC21 « Energy -> Modificator C1C21 » (`:66`).
- CC31 et CC26 à CC30 (`:79` à `:164`).
- Plus le noteOff 22 du MidiMix cité plus haut.

### 1.2 Cibles par sorte d'orchestrateur

Toutes les cibles sont des paramètres de la ParameterBank racine « MainParameters ». Seul Rep fait exception : il vit dans « RandomSystem Inter Trigger », dans la Compo intégrée du gabarit.

#### `2026/2DModifier/2DModifierOrchestrator.2dm`

- MainParameters `@c7bf160a` est à L9.
- La Compo intégrée « RandomSystemMidiLinkTemplate » `@f0199cf9-906b…` est à L1689, dans la TextureLayer `@f72d6de9…` (L1687).
- La LinkBank « Pocket To RS » `@f0199cf9-ab4f…` est à L1835.

| Contrôle | lien / id | Modificateur | Paramètre cible : nom, UUID (ligne) |
|---|---|---|---|
| Pocket CC6 | L1888 / L1898 | ToPercentage 127 | Energy -> CDP Proba `@f0199cf9-2395-448b-94d9-b2b5e748f934` (L140) |
| Pocket CC7 | L1912 / L1922 | ToPercentage 127 | Energy -> CS Proba `@f0199cf9-6940-448b-94d9-444216c097b2` (L153) |
| Pocket CC8 | L1936 / L1946 | ToPercentage 127 | Energy -> CBT Proba `@f0199cf9-9735-448b-94d9-1f11673751c0` (L165) |
| Pocket CC9 | L1840 / L1850 | ToPercentage 127 | « BPMx5 -> Invert Proba » `@f0199cf9-b738-448b-94d9-13b36cbd362a` (L190), qui règle Shape |
| Pocket CC10 | L1864 / L1874 | ToPercentage 127 | « BPMx5 -> Modificator Proba » `@f0199cf9-57e2-448b-94d9-61e55bacaacb` (L178), qui règle Invert |
| Pocket CC26 | L1988 / L2002 | IfEqual 127 + Trig | CDP `@f0199cf9-86f5-448b-94d9-1e1e85b84228` (L50) |
| Pocket CC27 | L2016 / L2030 | IfEqual 127 + Trig | CS `@f0199cf9-74c7-448b-94d9-beb81dd22fc2` (L61) |
| Pocket CC28 | L2044 / L2058 | IfEqual 127 + Trig | CBT `@f0199cf9-a936-448b-94d9-510ef8e57e10` (L72) |
| Pocket CC29 | L2072 / L2086 | IfEqual 127 + Trig | Invert `@f0199cf9-c3f9-448b-94d9-1ea97946f5de` (L83) |
| Pocket CC30 | L2100 / L2114 | IfEqual 127 + Trig | Shape `@f0199cf9-2877-448b-94d9-be621a7416a9` (L94) |
| Pocket CC31 | L1960 / L1974 | IfEqual 127 + Trig | RandomSystem Inter Trigger / Rep `@f0199cf9-99af-448b-94d9-44df852cb7f2` (L1747) |
| (aucun) | | | BankSelector `@25951fb6-be38-4d67-85f6-2c80f7929f0d` (L14) : existe et est exposé, mais **aucun MIDI** ne le pilote |

#### `2026/2DModifier/2DModifierBandsOrchestrator.2dm`

- MainParameters `@d30b2d01` est à L9.
- La LinkBank « Pocket To RS » `@e4ada7f2-e63e…` est à L1900.

| Contrôle | lien / id | Modificateur | Paramètre cible : nom, UUID (ligne) |
|---|---|---|---|
| Pocket CC6 | L1953 / L1963 | ToPercentage 127 | Energy -> CDP Proba `@e4ada7f2-6ee4-483e-a5da-c3390fc9e19b` (L140) |
| Pocket CC7 | L1977 / L1987 | ToPercentage 127 | Energy -> CS Proba `@e4ada7f2-2431-483e-a5da-35cefe418f1d` (L153) |
| Pocket CC8 | L2001 / L2011 | ToPercentage 127 | Energy -> CBT Proba `@e4ada7f2-da44-483e-a5da-6e9d8fb6496f` (L165) |
| Pocket CC9 | L1905 / L1915 | ToPercentage 127 | « BPMx5 -> Invert Proba » `@e4ada7f2-fa49-483e-a5da-623f843c2e85` (L190), qui règle Shape |
| Pocket CC10 | L1929 / L1939 | ToPercentage 127 | « BPMx5 -> Modificator Proba » `@e4ada7f2-1a93-483e-a5da-1069b32db264` (L178), qui règle Invert |
| Pocket CC26 | L2053 / L2067 | IfEqual 127 + Trig | CDP `@e4ada7f2-cb84-483e-a5da-6f926d395a87` (L50) |
| Pocket CC27 | L2081 / L2095 | IfEqual 127 + Trig | CS `@e4ada7f2-39b6-483e-a5da-cf34f553376d` (L61) |
| Pocket CC28 | L2109 / L2123 | IfEqual 127 + Trig | CBT `@e4ada7f2-e447-483e-a5da-2082106466bf` (L72) |
| Pocket CC29 | L2137 / L2151 | IfEqual 127 + Trig | Invert `@e4ada7f2-8e88-483e-a5da-6f2591c7ed71` (L83) |
| Pocket CC30 | L2165 / L2179 | IfEqual 127 + Trig | Shape `@e4ada7f2-6506-483e-a5da-cfeef2f50e06` (L94) |
| Pocket CC31 | L2025 / L2039 | IfEqual 127 + Trig | RandomSystem Inter Trigger / Rep `@e4ada7f2-d4de-483e-a5da-35536dadaf5d` (L1812) |
| (aucun) | | | BankSelector `@312124bd-f349-41d2-b4f5-5d0c1f1387a2` (L14), sans MIDI |

#### `2026/Led/Led_160_400_Vertical_Orchestrator.compo`

- MainParameters `@7f037d77` est à L228.
- Le gabarit est dans la TextureLayer « OrchestratorMidiLinkTemplate » (L3646), dans la Compo `@48a5f784…` (L3649).
- La LinkBank « Pocket To RS » `@48a5f784-860d…` est à L3795.
- La LinkBank « SpecificLinks » `@0357a82d-3760…` est à L593. Elle n'est soumise à aucune activation.

| Contrôle | lien / id | Modificateur | Paramètre cible : nom, UUID (ligne) |
|---|---|---|---|
| Pocket CC6 | L3844 / L3854 | ToPercentage 127 | Energy -> CDP Proba `@48a5f784-0ed7-4228-a04a-affbc400983c` (L458) |
| Pocket CC7 | L3864 / L3874 | ToPercentage 127 | Energy -> CS Proba `@48a5f784-4402-4228-a04a-590c3588f6ba` (L471) |
| Pocket CC8 | L3884 / L3894 | ToPercentage 127 | Energy -> CBT Proba `@48a5f784-ba77-4228-a04a-025f447f30c8` (L483) |
| Pocket CC9 | L3800 / L3810 | ToPercentage 127 | « BPMx5 -> Invert Proba » `@48a5f784-9a7a-4228-a04a-0efd4ff55722` (L508), qui règle Shape |
| Pocket CC10 | L3820 / L3830 | ToPercentage 127 | « BPMx5 -> Modificator Proba » `@48a5f784-7aa0-4228-a04a-7cab78e4cbc3` (L496), qui règle Invert |
| Pocket CC26 | L3932 / L3946 | IfEqual 127 + Trig | CDP `@48a5f784-abb7-4228-a04a-0350a6f02320` (L309) |
| Pocket CC27 | L3960 / L3974 | IfEqual 127 + Trig | CS `@48a5f784-5985-4228-a04a-a3f63e9a4eca` (L320) |
| Pocket CC28 | L3988 / L4002 | IfEqual 127 + Trig | CBT `@48a5f784-8474-4228-a04a-4c40dbad1f18` (L331) |
| Pocket CC29 | L4016 / L4030 | IfEqual 127 + Trig | Invert `@48a5f784-eebb-4228-a04a-03e75a0e94d6` (L342) |
| Pocket CC30 | L4044 / L4058 | IfEqual 127 + Trig | Shape `@48a5f784-0535-4228-a04a-a32c393c77a1` (L353) |
| Pocket CC31 | L3904 / L3918 | IfEqual 127 + Trig | RandomSystem Inter Trigger / Rep `@48a5f784-b4ed-4228-a04a-5991a664d6fa` (L3707) |
| Pocket CC22 | L4087 / L4093 | aucun | BankSelector `@9d2974cb-937a-4bc4-b165-31ced4dafe05` (L272). Une keyframe mène ensuite à `Orchestrator.bankSelectionPercentage` |
| MidiMix CC56 | L638 / L644 | aucun | ColorEffectProbaChgt `@0357a82d-67ea-4b0a-aebb-9cd2311a4275` (L543), puis « LedColorProbability » (L559), puis l'applyRandom de « Led 16x40 Color State Bank » (L575) |
| MidiMix CC58 | L622 / L628 | aucun | (sans nom) PositiveInteger `@0357a82d-492c-4b0a-aebb-263c790cd5b1` (L520), vers `expWindowSize` |
| MidiMix CC59 | L598 / L612 | Remap 0..127 -> 0..500 | (sans nom) PositiveInteger `@0357a82d-a69c-4b0a-aebb-3fce0e1c647f` (L531), vers `float32bufferSize` |
| MidiMix CC60 | L654 / L674 | MidiToAction « Led16x40 Color Effect State » (L661-671), dont la banque est `@0357a82d-2e2c…` (L858) | MidiInputForLedColorEffectState `@0357a82d-ff0b-4b0a-aebb-ab8a19c3970a` (L579, expose=false) |
| MidiMix noteOff 22 | L684 / L698 | IfEqual 127 + Toggle | **aucune** |

---

## 2. Les écarts entre les copies

| # | Écart | Preuve | Voulu ou accidentel |
|---|---|---|---|
| E1 | Le CC22 de la Pocket pilote BankSelector **dans la Led seulement**. Les deux 2D Modifier ont un BankSelector exposé, mais sans MIDI | `2026/Led/Led_160_400_Vertical_Orchestrator.compo:4087` ; `2026/2DModifier/2DModifierOrchestrator.2dm:14` (V) | **Voulu** pour la Led, et hérité : il existait déjà dans `2026/Led/Led_16_40_Vertical.compo:284-298`, qui pilotait `setIndexBankFromPercentage` (`:799`). Il est absent de `2026/2DModifier/VideoModifier.2dm` (V). Pour les 2D Modifier, voir Q5 |
| E2 | Le CC22 n'a **pas** de ToPercentage : une valeur 0..127 brute entre dans un Percentage. Même chose pour le CC56 du MidiMix | `2026/Led/Led_160_400_Vertical_Orchestrator.compo:4087-4100` et `:638-650` ; c'était déjà le cas dans `2026/Led/Led_16_40_Vertical.compo:284-298` (V) | **Accident probable** (D) : le Percentage sature sans doute à 1 dès CC ≥ 1. À vérifier |
| E3 | Les 5 liens MidiMix (CC 56, 58, 59, 60 et noteOff 22) n'existent que dans la Led, et hors de la LinkBank soumise à « MidiPocket To RS Activation » | `2026/Led/Led_160_400_Vertical_Orchestrator.compo:593-703` (V) | **Voulu** : ils pilotent des objets propres à la Led, le StackMemoryBuffer et la banque de couleurs (V pour les cibles, D pour l'intention) |
| E4 | Le noteOff 22 du MidiMix n'a plus de cible | `2026/Led/Led_160_400_Vertical_Orchestrator.compo:684-703` (V) | **Accidentel**. Dans `2026/Led/Led_16_40_Vertical.compo:1085-1099`, il basculait l'activation de toute la Compo (paramètre `:757`, Compo `:4`). Cette cible s'est perdue (V) |
| E5 | Une banque morte « Led16x40 Pocket To RS » contient 11 liens MIDI sans cible | `2026/Led/Led_160_400_Vertical_Orchestrator.compo:9-178` (V) | **Accidentel** : c'est un reste de l'ancienne génération (`2026/Led/Led_16_40_Vertical.compo:14-64`). Ces liens ne peuvent pas être remplis par un parent, car ils n'ont aucune cible. **Attention :** la même banque contient 3 liens de rapport String **qui marchent** (Orchestrator `bankSelected`, `bankStateSelected` et `stateParameters`, vers les paramètres String L233-235). Ils sont aux lignes `:181-225`. Il faut les garder |
| E6 | Le CC 6/7/8 de la Pocket n'a pas le même sens partout. Dans les copies v2, c'est « Energy -> … Proba ». Dans `2026/Led/Led_16_40_Vertical.compo:14-64` et dans la banque morte, c'est « BPMx5 -> … Proba » | voir E5 (V) | **Accidentel** (héritage). Le sens vivant est Energy (V) |
| E7 | Les mêmes étiquettes fausses partout : C1C17/18/19, « CDP C1C27 », et le croisement BPMx5 Invert / Shape | §1.1 (V) | **Accidentel**, recopié depuis le gabarit v1 |
| E8 | La copie intégrée de `2026/2DModifier/VideoModifierOrchestrator.compo` est inactive | `:37`. Le banc passe par la référence (`:5112-5116`) (V) | **Accidentel ou obsolète**. Son MIDI est mort. Ses `TrigLinkModifier` portent `activation = "activationRequested"` (`:2752` et suivants), sans effet |
| E9 | Les cibles du gabarit v2 sont ABSENT : `@4591350d`, `@96891c61` et `@13202a81` | `2026/Utility/OrchestratorMidiLinkTemplate.compo:474-584` (V) | **Accidentel** : le gabarit a été extrait de `2026/2DModifier/VideoModifierOrchestrator.compo`, qui contient ces 3 outils (`:289`, `:281`, `:273`). Le gabarit n'est pas utilisable tel quel |
| E10 | `2026/Led/Led_16_40_Vertical_Orchestator.compo` est une copie complète de la Led, avec le même MIDI et d'autres UUID | `:11-178`, `:455-555`, `:4557-4850`. Le fichier n'est référencé nulle part (V) | **Accidentel** (fichier en double) |
| E11 | Les 3 instances de Subkultur envoient le même Identifier, « 2D Modifier » | `2026/2DModifier/2DModifierOrchestrator.2dm:2167` (V) | **Accidentel**. A_valider.md:126 prévoit un nom tiré du Numéro |
| E12 | Valeurs par défaut | Elles sont identiques partout : ProbabilityTriggerLinkModifier 0.014 / 0 / 0.033, TriggerProbabilityModifier 0, IncrementalModifier 3 (`2026/2DModifier/2DModifierOrchestrator.2dm:1752-1827`, `2026/2DModifier/2DModifierBandsOrchestrator.2dm:1817-1892`, `2026/Led/Led_160_400_Vertical_Orchestrator.compo:3712-3787`) (V) | Pas d'écart |
| E13 | Les probas réglées par instance dans Subkultur sont différentes | Led 0.5 / 0.2 / 0.1 (`Subkultur.project/.content:10084-10094`). MainSurfaceOutput **0.8 / 0.5 / 0.1** (`:10652-10662`). Mannequin1Output et Mannequin2Output 0.5 / 0.2 / 0.1 (`:10793-10803`, `:10931-10941`). Les probas BPMx5 valent 0 partout (V) | **Voulu**. Mais aujourd'hui, un seul mouvement de potard écrase les 4 instances à la fois, parce que la porte est ouverte partout (§3.1). C'est la raison d'être du Menu |

`2026/2DModifier/2DModifierBandsOrchestrator.2dm` n'a **aucun écart MIDI** avec `2026/2DModifier/2DModifierOrchestrator.2dm` (V). Ses différences ne touchent pas le MIDI : un pointeur `audioBands` (`:202`) et un Bridge BPM inactif (`:318`).

---

## 3. Le Menu

### 3.1 Aujourd'hui (R15)

**Aucun contrôle ne règle un menu** (V). J'ai scanné tous les `.compo`, `.2dm`, `.3dm`, `.3dr`, `.layer`, `.scene` et `.content` de la bibliothèque :
- aucun lien MIDI ne vise un paramètre de menu ;
- le CC61 du MidiMix (l'ancien menu) n'est utilisé nulle part ;
- aucun program change n'est utilisé nulle part.

**La porte actuelle** est le paramètre ActivationState « MidiPocket To RS Activation ». Il vise `.activation` de la LinkBank « Pocket To RS » du même fichier, par exemple `2026/2DModifier/2DModifierOrchestrator.2dm:129`, puis `:1835`. Personne ne le pilote : il vaut **active** dans les 4 instances de Subkultur (`Subkultur.project/.content:10079`, `:10647`, `:10788`, `:10926`) (V). Le Pocket Control commande donc les 4 orchestrateurs à la fois.

**Les valeurs de menu qui restent** sont toutes sans lien (V) :

| Paramètre | Fichier | Valeur |
|---|---|---|
| « Menu Input » `@03e9bf99-52c0-45d0-bc58-f13ba3204e89` | `2026/Audio/AubioReactifSystem.compo:36` | expose=false, 99 |
| « Menu Input » `@00000000-644d-4000-8000-3ceec47e9a2a` | `2026/Audio/AudioReactifSystem.compo:135` (fichier plus référencé) | 99 |
| « Menu MAsk Laser Midi Input » `@00000000-e254-4000-8000-3c90f8b05747` | `2026/Laser/LaserCompo.compo:499` | PositiveReal, 48 |
| DV « Menu Input » `@00000000-e7de-4000-8000-78190e619570` | `Festival.project/.content:411-414`, dans la référence à AubioReactifSystem (`:361`) | 99. Le paramètre n'est plus exposé, donc ce DV est sans doute orphelin (D) |

### 3.2 L'ancien système (R13/R14)

Les preuves viennent de la bibliothèque `C:\Users\PaulE\Documents\Smode\OfficialSmodeBackUp` (V).

**`2025/MenuCompo.compo`** contenait le menu :
1. **Le lien « MenuRS »** (`:84-107`) lit le CC61 du MidiMix, sur le canal 1 (`:101`). Il passe par un `MidiToActionModifier` « Current RS » (`:91-98`), dont le `SelectStateBankMidiAction` vise la banque `@db7af102` (`:94`). La valeur MIDI brute est recopiée dans « Midi Input for RS Menu » `@d324d9b6660dd07c` (`:106`, puis `:306`).
2. **La banque d'états « State For Link MIDI to RS »** (`:110-300`) a 5 paramètres ActivationState (`:115-158`) : Laser, Led 16 x 40, Video, 2D / 3D et MaskBinaire. Chacun vise une `.activation`.
3. **Les 5 états sont exclusifs** : « RS Laser », « RS Led 16x40 », « RS Video », « RS 2D/3D » et « RS Mask Binaire ». Chacun n'active qu'un seul des 5 paramètres.
4. **Le choix de l'état** : `index = ceil(v/127 × 5)`. Le potard est donc découpé en 5 zones. Vérification : 89 donne 4, soit « RS 2D/3D », cohérent avec `currentStateIndex = 4` (`:95`).
5. **Le rapport** : « General Report » (`:59-71`) envoie le nom de l'état choisi, `{"Identifier": " General Report", "Current RS": "RS 2D/3D"}`, sur `/Smode/ReportGeneral` (`:47-58`).

**`2025/NewSimpleShow_ReferenceState.project/.content`** montre le menu branché dans un projet :
- Le calque MenuCompo est à `:13029`.
- Le lien « MenuRs » (`:13104-13130`) lit le device « **PocketControl** » (sans espace), en **`kind = "programChange"`**, canal 1 (`:13123`).
- Les paramètres de la banque (`:13134`) visent les DV des références :
  - « Led 16 x 40 RS Activation » (`:13153-13156`) vise le DV « Led16x40 Pocket To RS » `@a29d8fd45ebe5607` (`:11798-11801`), dans la référence à `Led_16_40_Vertical.compo` (`:11750`) ;
  - « Video RS Activation » (`:13162-13165`) vise le DV « **MidiPocket To RS Activation** » `@576762e0721b30c5` (`:7136-7139`), dans la référence à `VideoModifier.2dm` (`:7118`).
- La valeur stockée est 68 (`:13317`). ceil(68/127 × 5) = 3, soit « RS Video » (`:13114`) : c'est cohérent.

**`2023/Projet_Screen2d_LedVertical_withRandom_Report.project/.content`** reprend la même idée : la LinkBank « Menu Button For RS Links » (environ `:2477-2500`), un program change de la PocketControl, et une valeur de 5 (`:2290`).

**En résumé**, l'ancien menu était **central**. Le projet tenait une banque d'états avec une ActivationState par enfant, et chacune ouvrait ou fermait la LinkBank MIDI de son enfant à travers le DV « MidiPocket To RS Activation ». La nouvelle porte, Menu == Numéro, est **répartie** dans chaque brique : le projet n'a plus à connaître la liste des instances.

### 3.3 Ce qui en reste

**Le paramètre « MidiPocket To RS Activation »** est encore dans chaque orchestrateur (V) :

| Fichier | Ligne | UUID |
|---|---|---|
| `2026/2DModifier/2DModifierOrchestrator.2dm` | 129 | `@f0199cf9-e7ca-448b-94d9-fae3eab99127` |
| `2026/2DModifier/2DModifierBandsOrchestrator.2dm` | 129 | `@e4ada7f2-aabb-483e-a5da-8b6f02388988` |
| `2026/2DModifier/VideoModifierOrchestrator.compo` | 186 | `@5323c1ac-4cba-4acb-85ef-4dd6bcd7b265` |
| `2026/Led/Led_160_400_Vertical_Orchestrator.compo` | 447 | `@48a5f784-ca88-4228-a04a-e7adc9f1f02f` |
| `2026/Led/Led_16_40_Vertical_Orchestator.compo` | 304 | `@e320049a-bce1-4ae1-a8fa-7b23793384d8` |
| `2026/Utility/OrchestratorMidiLinkTemplate.compo` | 129 | `@5fdde1c1-519e-42af-b2a8-25a691ba908e` |
| `2026/Utils/RandomSystemMidiLinkTemplate.compo` (« N-> Bank ») | 13 | |

**Les DV de ce paramètre dans les projets** : 4 dans Subkultur (§3.1), tous actifs, et 1 dans `Festival.project/.content:525-528`, pour `VideoModifier.2dm`.

**Aucun lien ne vise ces DV.** J'ai vérifié tous les fichiers texte, les `.versions` et tout l'historique git : seules des références d'interface (uiState) apparaissent (V).
- MainReferenceProject avait un bouton sur ce DV, dans le WidgetTool « VideoRS », jusqu'au commit 7391287. Une copie est dans `midi_contrat/hist/MainReferenceProject_7391287.content:36-39`.

**Côté OscSoftware, tout est prêt pour recevoir un menu, mais personne ne l'envoie :**
- la clé « Current RS » de `/Smode/ReportGeneral` change d'onglet si le mode automatique est coché (`C:\Users\PaulE\Documents\CompanyLTD\OscSoftware\OscController.py:127-140`, `:157-169`, `:294-296`) ;
- personne n'envoie `/Smode/ReportGeneral` en R15 (`CarteDuSysteme.md:319`) (V) ;
- un onglet porte le nom exact de l'Identifier reçu (`OscController.py:171-190`).

**Conséquence pour la brique :**
- « MidiPocket To RS Activation » devient inutile. Il faut le retirer des orchestrateurs.
- Ses 4 DV dans Subkultur deviendront orphelins, sans doute sans danger (D), et seront à nettoyer.

---

## 4. Proposition : les sorties de la brique

### 4.1 Principes proposés

1. **Périmètre A : la brique ne fait que le MIDI.** C'est la version des tableaux ci-dessous. La mécanique audio reste dans l'orchestrateur : rampe BPMx5, Invert Inter et Modifier Inter, InputEnergy, Rep et son compteur. L'autre option est la question Q1.
2. **Les valeurs continues sortent normalisées (0..1)**, comme aujourd'hui pour les CC 6 à 10. Il y a une exception : les sorties qu'un `MidiToActionModifier` doit consommer. Ses bornes `minMidi` et `maxMidi` sont des `Integer` (`LiveControlTools/src/LiveControlToolsLibrary.xml:46-53`), donc ces sorties restent en valeur MIDI brute.
3. **Les déclenchements sortent en Trigger.** C'est prouvé : un parent lit bien un Trigger publié par un fichier référencé. Dans Subkultur, la LinkBank « AudioLinks » lit le DV(Trigger) « EnergyChgtDetector » d'AubioReactifSystem : `ParameterLinkSource` à `Subkultur.project/.content:2079-2082`, `numChanges = 5927`, DV à `:10346` (V).
4. **Les noms des sorties sont un contrat.** Un DV n'est identifié que par sa signature, c'est-à-dire son `friendlyName` (`C:\ProgramData\Smode SDK\include\Api\Oil\Standard\DynamicVariable.h:23-26`). Renommer une sortie plus tard casse donc les liens de chaque orchestrateur (D, fondé sur le format des DV, où seul le `friendlyName` est enregistré).
5. **La porte ne ferme que la LinkBank MIDI de la brique.** Le lien de rapport OSC (ListObjectStateUi -> OSC_Sender) est aujourd'hui **dans** « Pocket To RS » (`2026/2DModifier/2DModifierOrchestrator.2dm:2130`, `2026/Led/Led_160_400_Vertical_Orchestrator.compo:4074`). Il doit en sortir et rester dans l'orchestrateur, sinon fermer la porte couperait le rapport.

### 4.2 Entrées de la brique

| Entrée | Type OIL | Plage | Source |
|---|---|---|---|
| Numéro | PositiveInteger | 0..n. 0 = suit tout le MIDI. Le défaut est à fixer (Q3) | Paramètre « Numéro » de l'orchestrateur (nouveau, exposé), qui vise le DV « Numéro » de la brique |
| Menu | Real (comme dans le spike, `scratchpad\midi_spike\spike.md:22`) | 0..n | Q2. Soit un lien MIDI **dans** la brique, hors de la LinkBank fermée par la porte, soit un paramètre du projet relié à chaque instance |

### 4.3 Sorties

Toutes les sorties sont des paramètres exposés de la ParameterBank racine de la brique.

| Sortie (nom générique) | Type OIL | Plage | Contrôle MIDI source | Modificateur dans la brique |
|---|---|---|---|---|
| Energy -> CDP Proba | Percentage | 0..1 | Pocket Control CC6 | ToPercentage 127 |
| Energy -> CS Proba | Percentage | 0..1 | Pocket Control CC7 | ToPercentage 127 |
| Energy -> CBT Proba | Percentage | 0..1 | Pocket Control CC8 | ToPercentage 127 |
| BPMx5 -> Shape Proba | Percentage | 0..1 | Pocket Control CC9 | ToPercentage 127 |
| BPMx5 -> Invert Proba | Percentage | 0..1 | Pocket Control CC10 | ToPercentage 127 |
| CDP | **Trigger** | | Pocket Control CC26 = 127 | IfEqual 127 + Trig |
| CS | **Trigger** | | Pocket Control CC27 = 127 | IfEqual 127 + Trig |
| CBT | **Trigger** | | Pocket Control CC28 = 127 | IfEqual 127 + Trig |
| Invert | **Trigger** | | Pocket Control CC29 = 127 | IfEqual 127 + Trig |
| Shape | **Trigger** | | Pocket Control CC30 = 127 | IfEqual 127 + Trig |
| Rep | **Trigger** | | Pocket Control CC31 = 127 | IfEqual 127 + Trig |
| Bank Selector | Percentage | 0..1 | Pocket Control CC22 | ToPercentage 127 (**nouveau** : aujourd'hui la valeur arrive brute, voir E2 et Q5) |
| Aux 1 (Led : Color Effect Proba) | Percentage | 0..1 | MidiMix CC56 | ToPercentage 127 (**nouveau**, voir E2). Option selon Q4 |
| Aux 2 (Led : StackBuffer Exp Window Size) | PositiveInteger | 0..127 | MidiMix CC58 | aucun (brut, comme aujourd'hui). Option selon Q4 |
| Aux 3 (Led : StackBuffer Size) | PositiveInteger | 0..127 | MidiMix CC59 | aucun. Le Remap vers 0..500 reste dans la Led. Option selon Q4 |
| Aux 4 (Led : Color Effect Selection) | PositiveInteger | 0..127 | MidiMix CC60 | aucun. Le MidiToAction reste dans la Led. Option selon Q4 |

**Les sorties qui doivent rester des Trigger** sont CDP, CS, CBT, Invert, Shape et Rep. Leurs cibles sont des déclencheurs :
- `changeDuoParameter`, `changeState` et `changeBankTrigger` de VirtualParameterBankOrchestrator ;
- `inputTrigger` de BPMSlotFunctionInvertModificator et de BPMSlotFunctionShapeModificator ;
- l'`IncrementalModifier` de Rep, qui compte les impulsions.

Une valeur ne transmettrait que des changements d'état, pas des impulsions répétées. Porte fermée, un Trigger ne compte plus (`scratchpad\midi_spike\spike.md:75`).

### 4.4 Sortie de la brique vers paramètre de l'orchestrateur, par sorte

Chaque orchestrateur reçoit trois choses :
- un ReferenceTextureGenerator vers `OrchestratorMidi.compo` ;
- un paramètre « Numéro » exposé ;
- une LinkBank (non fermée par la porte) qui lit les DV de la brique avec `ParameterLinkSource` et écrit les paramètres ci-dessous.

Les paramètres cibles sont exactement ceux que vise le MIDI aujourd'hui (§1.2). Le comportement en aval ne change donc pas.

#### `2026/2DModifier/2DModifierOrchestrator.2dm`

| Sortie de la brique | Paramètre de l'orchestrateur | UUID |
|---|---|---|
| Energy -> CDP Proba | Energy -> CDP Proba | `@f0199cf9-2395-448b-94d9-b2b5e748f934` |
| Energy -> CS Proba | Energy -> CS Proba | `@f0199cf9-6940-448b-94d9-444216c097b2` |
| Energy -> CBT Proba | Energy -> CBT Proba | `@f0199cf9-9735-448b-94d9-1f11673751c0` |
| BPMx5 -> Shape Proba | « BPMx5 -> Invert Proba » (nom faux, Q6) | `@f0199cf9-b738-448b-94d9-13b36cbd362a` |
| BPMx5 -> Invert Proba | « BPMx5 -> Modificator Proba » (nom faux, Q6) | `@f0199cf9-57e2-448b-94d9-61e55bacaacb` |
| CDP | CDP | `@f0199cf9-86f5-448b-94d9-1e1e85b84228` |
| CS | CS | `@f0199cf9-74c7-448b-94d9-beb81dd22fc2` |
| CBT | CBT | `@f0199cf9-a936-448b-94d9-510ef8e57e10` |
| Invert | Invert | `@f0199cf9-c3f9-448b-94d9-1ea97946f5de` |
| Shape | Shape | `@f0199cf9-2877-448b-94d9-be621a7416a9` |
| Rep | RandomSystem Inter Trigger / Rep | `@f0199cf9-99af-448b-94d9-44df852cb7f2` |
| Bank Selector | BankSelector (selon Q5) | `@25951fb6-be38-4d67-85f6-2c80f7929f0d` |

**À retirer de ce fichier :**
- les 11 liens MIDI de « Pocket To RS » (L1840-2120) ;
- « MidiPocket To RS Activation » (L129).

**À déplacer :** le lien de rapport (L2130), vers une LinkBank sans porte.

#### `2026/2DModifier/2DModifierBandsOrchestrator.2dm`

| Sortie de la brique | Paramètre de l'orchestrateur | UUID |
|---|---|---|
| Energy -> CDP Proba | Energy -> CDP Proba | `@e4ada7f2-6ee4-483e-a5da-c3390fc9e19b` |
| Energy -> CS Proba | Energy -> CS Proba | `@e4ada7f2-2431-483e-a5da-35cefe418f1d` |
| Energy -> CBT Proba | Energy -> CBT Proba | `@e4ada7f2-da44-483e-a5da-6e9d8fb6496f` |
| BPMx5 -> Shape Proba | « BPMx5 -> Invert Proba » | `@e4ada7f2-fa49-483e-a5da-623f843c2e85` |
| BPMx5 -> Invert Proba | « BPMx5 -> Modificator Proba » | `@e4ada7f2-1a93-483e-a5da-1069b32db264` |
| CDP | CDP | `@e4ada7f2-cb84-483e-a5da-6f926d395a87` |
| CS | CS | `@e4ada7f2-39b6-483e-a5da-cf34f553376d` |
| CBT | CBT | `@e4ada7f2-e447-483e-a5da-2082106466bf` |
| Invert | Invert | `@e4ada7f2-8e88-483e-a5da-6f2591c7ed71` |
| Shape | Shape | `@e4ada7f2-6506-483e-a5da-cfeef2f50e06` |
| Rep | RandomSystem Inter Trigger / Rep | `@e4ada7f2-d4de-483e-a5da-35536dadaf5d` |
| Bank Selector | BankSelector (selon Q5) | `@312124bd-f349-41d2-b4f5-5d0c1f1387a2` |

**À retirer :** les liens MIDI L1905-2179 et « MidiPocket To RS Activation » (L129).

**À déplacer :** le lien de rapport (L2195).

#### `2026/Led/Led_160_400_Vertical_Orchestrator.compo`

| Sortie de la brique | Paramètre de l'orchestrateur | UUID | Modificateur à garder dans la Led |
|---|---|---|---|
| Energy -> CDP Proba | Energy -> CDP Proba | `@48a5f784-0ed7-4228-a04a-affbc400983c` | |
| Energy -> CS Proba | Energy -> CS Proba | `@48a5f784-4402-4228-a04a-590c3588f6ba` | |
| Energy -> CBT Proba | Energy -> CBT Proba | `@48a5f784-ba77-4228-a04a-025f447f30c8` | |
| BPMx5 -> Shape Proba | « BPMx5 -> Invert Proba » | `@48a5f784-9a7a-4228-a04a-0efd4ff55722` | |
| BPMx5 -> Invert Proba | « BPMx5 -> Modificator Proba » | `@48a5f784-7aa0-4228-a04a-7cab78e4cbc3` | |
| CDP | CDP | `@48a5f784-abb7-4228-a04a-0350a6f02320` | |
| CS | CS | `@48a5f784-5985-4228-a04a-a3f63e9a4eca` | |
| CBT | CBT | `@48a5f784-8474-4228-a04a-4c40dbad1f18` | |
| Invert | Invert | `@48a5f784-eebb-4228-a04a-03e75a0e94d6` | |
| Shape | Shape | `@48a5f784-0535-4228-a04a-a32c393c77a1` | |
| Rep | RandomSystem Inter Trigger / Rep | `@48a5f784-b4ed-4228-a04a-5991a664d6fa` | |
| Bank Selector | BankSelector | `@9d2974cb-937a-4bc4-b165-31ced4dafe05` | |
| Aux 1 | ColorEffectProbaChgt | `@0357a82d-67ea-4b0a-aebb-9cd2311a4275` | |
| Aux 2 | (sans nom), vers expWindowSize | `@0357a82d-492c-4b0a-aebb-263c790cd5b1` | |
| Aux 3 | (sans nom), vers float32bufferSize | `@0357a82d-a69c-4b0a-aebb-3fce0e1c647f` | Remap 0..127 -> 0..500 (aujourd'hui L598-611) |
| Aux 4 | MidiInputForLedColorEffectState | `@0357a82d-ff0b-4b0a-aebb-ab8a19c3970a` | MidiToAction « Led16x40 Color Effect State », banque `@0357a82d-2e2c…` (aujourd'hui L661-671) |

**À retirer de ce fichier :**
- les liens MIDI de « Pocket To RS » (L3800-4100) ;
- les 11 liens MIDI morts de la banque racine (L14-178), en **gardant** ses 3 liens de rapport (L181-225) ;
- le noteOff 22 (Q8) ;
- « MidiPocket To RS Activation » (L447) ;
- selon Q4, les 4 liens MidiMix de « SpecificLinks ».

**À déplacer :** le lien de rapport (L4074).

**Les autres fichiers :**
- `2026/2DModifier/VideoModifierOrchestrator.compo` hérite de la brique par sa référence à `2026/2DModifier/2DModifierOrchestrator.2dm`. Sa copie intégrée inactive est à supprimer à part.
- `2026/Led/Led_16_40_Vertical_Orchestator.compo` et les deux gabarits ne sont pas à câbler.

### 4.5 Quand une valeur publiée et un lien du parent ne suffisent pas

1. **Le choix de l'effet couleur de la Led (MidiMix CC60).**
   - Le `SelectStateBankMidiAction` a besoin d'un **pointeur vers une banque**, `bank = WeakPointer(ParameterBank)` (`LiveControlTools/src/LiveControlToolsLibrary.xml:42-44`). Ce pointeur vise « Led 16x40 Color State Bank » (`2026/Led/Led_160_400_Vertical_Orchestrator.compo:858`).
   - **Proposition, sans pointeur à travers la frontière :** la brique publie la valeur brute (Aux 4), et le `MidiToActionModifier` reste dans la Led, sur le lien qui lit le DV. C'est un `LinkModifier` générique (`LiveControlTools/src/LiveControlToolsLibrary.xml:46`), il devrait donc marcher sur un `ParameterLinkSource` (D, pas testé).
   - Cette solution garde aussi la clé de rapport « Color Effect State ». Elle lit `SelectStateBankMidiAction.state` (`2026/Led/Led_160_400_Vertical_Orchestrator.compo:4206`, qui pointe vers `:665`), c'est-à-dire un **objet** du lien actuel.
   - **Autre voie :** une valeur Percentage vers `currentStateIndex` de la banque, avec `FunctionLinkModifier(Percentage, BoundedPositiveInteger)`, sur le modèle de `2026/Audio/AubioReactifSystem.compo:44-67`. Mais il faut alors vérifier que l'état est bien appliqué, et donner une autre source à la clé de rapport.
2. **Le compteur Rep.** Son état vit dans l'`IncrementalModifier` placé sur la cible de « Rep », côté orchestrateur (`2026/2DModifier/2DModifierOrchestrator.2dm:1752`). Un Trigger publié suffit tant que ce modificateur reste dans l'orchestrateur. Avec le périmètre B (Q1), il passerait dans la brique.
3. **Le rapport OSC.** Le ListObjectStateUi pointe vers des **objets** de l'orchestrateur : `Orchestrator.bankSelected`, `bankStateSelected` et `stateParameters` (`2026/Led/Led_160_400_Vertical_Orchestrator.compo:4136` et les entrées suivantes). Il doit donc rester dans l'orchestrateur, hors de la porte (§4.1, point 5). Les clés du rapport, par exemple `"CBS"` (`2026/2DModifier/2DModifierOrchestrator.2dm:2186`), sont un contrat avec OscSoftware : il ne faut pas y toucher sans mettre OscSoftware à jour.
4. **« Current RS »** (le changement d'onglet d'OscSoftware). Il faut un **nom** (String) pour l'instance choisie. Or une brique ne connaît que son propre Numéro. Si chaque brique ouverte l'envoyait, il y aurait plusieurs émetteurs à la fois. Cela relève du chantier 4 (`A_valider.md:168`).
5. **Valeur par instance contre valeur publiée** (à tester avant de construire).
   - Les probas par instance sont posées par le projet sur les DV de l'orchestrateur (§2, E13).
   - La brique publie aussi ses propres valeurs, celles par défaut de son fichier.
   - Si le lien qui lit le DV se déclenche **au chargement**, il écrase les réglages par instance (0.8 / 0.5 / 0.1…). Aujourd'hui, un lien MIDI n'écrit rien tant qu'aucun message n'arrive.
   - Le spike ne répond pas à ce point (D).
   - Si l'écrasement a lieu, les valeurs initiales doivent vivre dans la brique, et la structure change.
6. **Le saut à la réouverture de la porte.** La valeur saute à la position du potard au premier mouvement (`scratchpad\midi_spike\spike.md:226`). Une valeur publiée ne permet pas de « reprendre » le potard en douceur.
7. **Les copies maîtres.** Smode fait aussi tourner une copie de chaque fichier référencé, avec ses valeurs par défaut (`scratchpad\midi_spike\spike.md:219-225`, `A_valider.md:160`). Avec un Numéro par défaut à 0, la copie maître de la brique suit tout le MIDI, et celle de l'orchestrateur envoie déjà aujourd'hui son rapport « 2D Modifier » (D).

---

## 5. Les paramètres « Numéro » et « Menu » existent-ils déjà ?

**Il n'existe aucun paramètre « Numéro », « Numero » ou « Number »** dans la bibliothèque R15 (V : scan des labels et des friendlyName de tous les fichiers Smode, `.ffs_gui` exclus). La seule correspondance est un label sans rapport, « Random System Number of Moving Parameter » (`2026/Laser/LaserCompo.compo:145`).

**Il n'existe aucun paramètre « Menu » dans un orchestrateur.** Seuls existent les 3 paramètres et le DV sans lien listés au §3.1 (V).

Dans l'ancienne bibliothèque `C:\Users\PaulE\Documents\Smode\OfficialSmodeBackUp`, on trouve « Midi Input for RS Menu » :

| UUID | Fichier | Valeur |
|---|---|---|
| `@d324d9b6660dd07c` | `2025/MenuCompo.compo:306` | 89 |
| `@c836012a3295e096` | `2025/NewSimpleShow_ReferenceState.project/.content:13317` | 68 |
| `@5abc5aff21deb49c` | `2023/Projet_Screen2d_LedVertical_withRandom_Report.project/.content:2290` | 5 |

**Le spike a créé « Numéro » (PositiveInteger) et « Menu » (Real)**, mais seulement dans `scratchpad\midi_spike\templates\`, avec des UUID neufs à chaque lancement (`spike.md:19-22`, `:116-154`). Il n'y a rien dans la bibliothèque.

**Recommandation :** créer « Numéro » et « Menu » neufs. Il ne faut pas réutiliser « Menu Input » d'`AubioReactifSystem.compo` :
- il n'est pas exposé ;
- il est dans le fichier audio ;
- sa valeur, 99, ne sert à rien.

---

## 6. Questions ouvertes (seulement celles qui changent ce qu'on construit)

- **Q1. Périmètre de la brique.**
  - **A : le MIDI seul** (ce document). La mécanique audio et Rep restent dupliquées dans les 3 orchestrateurs.
  - **B : tout le gabarit.** La brique prend la rampe BPMx5, Invert Inter et Modifier Inter, InputEnergy et Rep. Elle reçoit alors en entrée « Energy Chgt Detector » (Trigger) et « BPMx5 » (Percentage), et publie les 5 déclenchements finaux, MIDI et audio mêlés. Les probas vivent alors dans la brique.
  - B supprime plus de doublons. En revanche, la porte ne doit fermer que le MIDI, pas l'audio.
- **Q2. Le potard Menu.**
  - **Quel contrôle ?** Le CC61 du MidiMix (l'ancien menu, libre en R15), un program change de la Pocket (comme en 2023 et 2025), ou un autre CC libre : Pocket 11-13, 17-19, 24, 25 (V : aucun usage dans les fichiers R15).
  - **Où est-il lu ?** Dans la brique, hors de la porte : aucun câblage, mais toutes les copies le lisent. Ou dans le projet, avec un paramètre relié à chaque instance, comme dans le spike.
  - **Quel découpage ?** Des zones, comme MidiToAction (ceil(v/127 × N)) : il faut alors fixer N. Ou une valeur directe, ce qui va bien avec un program change.
  - **Que veut dire Menu = 0 ?** Toutes les instances numérotées fermées, ou « tout le monde » ?
- **Q3. Le Numéro par défaut enregistré dans `OrchestratorMidi.compo` et dans les orchestrateurs.**
  - 0 = suit tout. C'est la décision de `A_valider.md:153`, mais les copies maîtres réagissent alors au MIDI.
  - Une valeur ≠ 0 ferme les copies maîtres. C'est le conseil de `spike.md:225`, et la question est déjà ouverte à `A_valider.md:160`. Mais une instance non réglée devient alors sourde.
- **Q4. Les 4 contrôles MidiMix de la Led (CC 56, 58, 59, 60).** Faut-il les mettre dans la brique, soumis au Menu, sous les noms Aux 1 à 4 ? Ou les laisser en liens directs dans `2026/Led/Led_160_400_Vertical_Orchestrator.compo`, toujours actifs comme aujourd'hui ?
- **Q5. Le CC22 de la Pocket (Bank Selector).**
  - Doit-il servir à toutes les sortes ? Les deux 2D Modifier ont un BankSelector exposé, sans MIDI. Ou seulement à la Led ?
  - Faut-il le normaliser (ToPercentage) ? Si la saturation est réelle, cela change son comportement.
  - Même question pour le CC56 du MidiMix.
- **Q6. Le croisement BPMx5 Invert / Shape.** La brique publie les noms justes. Mais faut-il aussi renommer les paramètres des orchestrateurs, « BPMx5 -> Invert Proba » et « BPMx5 -> Modificator Proba » ?
  - Les DV de Subkultur sont retrouvés par leur nom. Leurs valeurs sont toutes à 0 (`Subkultur.project/.content:10099-10104`, `:10667-10672`, `:10808-10813`, `:10946-10951`), donc rien ne serait perdu aujourd'hui.
  - Les clés du rapport OSC sont un contrat avec OscSoftware.
  - L'autre choix est de garder les anciens noms côté orchestrateur.
- **Q8. Le noteOff 22 du MidiMix.** Faut-il le supprimer, ou lui rendre sa cible d'origine, la bascule d'activation de la Led (`2026/Led/Led_16_40_Vertical.compo:1085-1099`) ?

Il n'y a pas de Q7 : le rapport OSC doit sortir de la porte, ce n'est pas un choix.

**Tests à faire avant de construire.** Ce ne sont pas des questions pour toi, ce sont des points à vérifier dans Smode :
1. un vrai Pocket Control dans une copie imbriquée (`spike.md:228`) ;
2. l'écrasement des valeurs par instance au chargement (§4.5, point 5) ;
3. un `MidiToActionModifier` posé sur un `ParameterLinkSource` ;
4. la saturation d'un CC brut dans un Percentage (E2).

---

## Annexe : les fichiers de travail

Tous les fichiers sont dans `C:\Users\PaulE\AppData\Local\Temp\claude\3b3c463b21280e40\39d4fb2a-563b-4121-b897-609ffe9da8af\scratchpad\midi_contrat\`.

**Outils (`tools\`) :**
- `smodeparse.py` : le parseur OIL de l'inventaire.
- `mididump.py` : les liens MIDI, avec la chaîne jusqu'à l'effet final.
- `dvdump.py` : les DV par référence.
- `miditable.py` : une ligne par contrôle et par fichier.

**Sorties (`out\`) :**
- `miditable.tsv` : la table vérifiée.
- `*.txt` : un dump par fichier.
- `dv_subkultur.txt` : les DV de Subkultur.

**Historique (`hist\`) :** `MainReferenceProject_7391287.content`, tiré de git show.

Aucun fichier de la bibliothèque n'a été modifié. Git n'a servi qu'en lecture.
