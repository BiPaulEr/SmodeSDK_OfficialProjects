# Fiche de conception : la brique MIDI partagée `OrchestratorMidi.compo`

22/12/2026. Validée le 22/12 avec l'option B pour le rapport OSC (§9). Construction en cours.
Sources : les analyses du 22/12 (contrat MIDI avec les UUID par orchestrateur, essai de la porte dans Smode, rapports OSC, copies maîtres), et `A_valider.md` §5 (tes réponses).

## 1. L'idée, en image

- Aujourd'hui, chaque orchestrateur a sa propre copie des liens MIDI, toujours branchée : un mouvement de potard de la Pocket règle les 4 orchestrateurs de Subkultur à la fois.
- Demain : **un seul boîtier MIDI**, le fichier `2027/Utility/OrchestratorMidi.compo`, glissé en référence dans chaque orchestrateur.
- Chaque orchestrateur porte un **Numéro** (1, 2, 3…), tapé dans le projet.
- **Le potard Menu choisit qui écoute** : seul l'orchestrateur dont le Numéro = Menu reçoit la Pocket et le MidiMix. Les autres gardent leurs réglages.
- Ce que tu verras :
  - dans les paramètres de chaque orchestrateur : « Numéro » (99 tant que tu ne l'as pas tapé) et « Menu » ;
  - dans le projet : un panneau « Menu » avec le Menu (1 à 5) et la valeur brute du potard (0 à 127) ;
  - dans OscSoftware : un onglet par orchestrateur (« 2D Modifier 3 », « Led 16x40 2 »…), qui passe devant quand tu tournes le Menu.

## 2. Le Menu : lu une fois, dans le projet, comme en 2025

**La source est celle du projet 2025** (`OfficialSmodeBackUp\2025\NewSimpleShow_ReferenceState.project\.content:13104-13130`, lien « MenuRs ») :

```
source = => 'SinglePrecisionDeviceLinkSource
{
  modifiers = {=> 'MidiToActionModifier {label = "Current RS", midiAction = => 'SelectStateBankMidiAction {bank = <banque Menu>}, maxMidi = 127}},
  device = {factory = "Remote Control", deviceName = "Pocket Control"},
  controllerIdentifier = => 'MidiControllerIdentifier {kind = "programChange", channel = 1}
}
```

- ⚠️ **Une seule différence, le nom du device.** En 2025, il s'appelait « PocketControl ». En R15, la même Pocket (USB vid_0218 pid_0402) s'appelle « **Pocket Control** », avec un espace (`Engine_15_1618.configuration:100`). Les 156 liens MIDI Pocket de la bibliothèque R15 utilisent ce nom, et « PocketControl » n'y apparaît nulle part. Avec l'ancien nom, Smode ne trouverait pas le device.
- Tout le reste est identique : program change, canal 1, `MidiToActionModifier` avec `maxMidi = 127`. C'est le plugin LiveControlTools, déjà utilisé en R15 par le CC60 de la Led.
- **Les 5 zones.** Le plugin calcule `max(ceil(v/127 × 5), 1)` (`LiveControlTools\src\MidiModifier.h:68-69`, `:81-93`) :

| Valeur du potard | 0 à 25 | 26 à 50 | 51 à 76 | 77 à 101 | 102 à 127 |
|---|---|---|---|---|---|
| Menu | 1 | 2 | 3 | 4 | 5 |

  Ce sont les mêmes positions qu'en 2025 : 68 donnait 3, « RS Video ». Potard tout à gauche = Menu 1, comme en 2025.
- **Ce qu'on met dans le projet** : un ParameterBank « Menu », sur le modèle de « State For Link MIDI to RS » (`:13132-13310`).
  - « Menu » (Real, 0 au départ) vise le DV « Menu » de chaque orchestrateur.
  - 5 états, « Menu 1 » à « Menu 5 », mettent Menu à 1… 5. Le `SelectStateBankMidiAction` applique l'état de la zone.
  - « Menu MIDI brut » (PositiveInteger) est la cible du lien. Il reçoit la valeur 0-127, comme « Midi Input for RS Menu » en 2025 (`:13317`).
- **Menu 0** = aucune instance numérotée n'écoute. Le potard ne peut pas y revenir (zone 1 au minimum, comme en 2025). C'est seulement l'état à l'ouverture, avant le premier mouvement, si le projet est enregistré à 0.
- **Le rapport `/Smode/ReportGeneral`** est dans le projet, comme en 2025 (`:13065-13089`). Un ListObjectStateUi « General » et un OscPacketSender (device « Osc sender ») envoient `{"Identifier": "General", "Menu": 3}`.
  - Plus de « Current RS » : OscSoftware le lisait comme un titre d'onglet.
  - Le projet n'a pas de copie maître, donc pas de doublon.
- **À chaque orchestrateur importé, 2 gestes à la main** : taper son Numéro, et ajouter son DV « Menu » aux cibles du Menu du projet. Si tu l'oublies, il reste à 99 : sourd et sans onglet, ça se voit tout de suite.

## 3. La brique `2027/Utility/OrchestratorMidi.compo`

Elle ne fait **que le MIDI** (choix 3 = A). La rampe Bar Phase, Inter, Rep et l'énergie restent dans chaque orchestrateur.

**Entrées** (paramètres exposés) : « Numéro » (PositiveInteger, **99** dans le fichier) et « Menu » (Real, 0).

**La porte**, testée dans l'essai (`spike.md:127-198`) : `MenuGate = |Numéro − Menu| × Numéro`. Sous 0,5, la LinkBank MIDI est ouverte ; sinon, elle est fermée. Donc : Numéro = Menu, ouverte ; Numéro 0, toujours ouverte (« suit tout ») ; Numéro 99, toujours fermée (copies maîtres, instances pas encore numérotées).

**Sorties** : paramètres exposés, que l'orchestrateur lit avec des liens « link from ».

| Sortie | Type | Contrôle | Modificateur dans la brique |
|---|---|---|---|
| Energy -> CDP Proba / CS Proba / CBT Proba | Percentage | Pocket CC6 / 7 / 8 | ToPercentage 127 |
| Bar Phase -> Shape Proba | Percentage | Pocket CC9 | ToPercentage 127 |
| Bar Phase -> Invert Proba | Percentage | Pocket CC10 | ToPercentage 127 |
| CDP / CS / CBT / Invert / Shape / Rep | Trigger | Pocket CC26 / 27 / 28 / 29 / 30 / 31 = 127 | IfEqual 127 + Trig |
| Bank Selector | Percentage | Pocket CC22 | ToPercentage 127 (choix 6 : de 0 à 1, pour tous) |
| Aux 1 | Percentage | MidiMix CC56 | ToPercentage 127 |
| Aux 2 / Aux 3 / Aux 4 | PositiveInteger | MidiMix CC58 / 59 / 60 | aucun (valeur brute 0-127) |

- Tous ces liens sont dans **une seule** LinkBank, fermée par la porte : le MidiMix passe aussi par le Menu (choix 5).
- Les noms sont justes dès le départ : CC9 → Shape, CC10 → Invert, CC27 → CS (choix 7).
- Ces noms sont un contrat : l'orchestrateur retrouve chaque sortie par son nom.
- **Aucun émetteur OSC dans la brique**, sinon il y aurait une copie maître de plus.
- Plus de noteOff 22 (choix 8).

## 4. Dans chaque orchestrateur (3 fichiers)

Les fichiers : `2027/2DModifier/2DModifierOrchestrator.2dm`, `2027/2DModifier/2DModifierBandsOrchestrator.2dm`, `2027/Led/Led_160_400_Vertical_Orchestrator.compo`, et la future LED version bandes `2027/Led/Led_160_400_Vertical_BandsOrchestrator.compo` (en construction le 22/12).

**On ajoute :**
- dans « MainParameters » : « Numéro » (PositiveInteger, 99) et « Menu » (Real, 0), exposés, qui visent les DV de la brique ;
- un calque avec la référence vers la brique, en mode Instance, comme dans l'essai (`spike.md:89-111`) ;
- une LinkBank sans porte. Elle recopie chaque sortie de la brique sur le paramètre que le MIDI vise aujourd'hui (tables des UUID : `contrat.md` §4.4).
  - Pour la Led, Aux 3 garde son Remap 0..127 → 0..500.
  - Aux 4 garde son `MidiToActionModifier` « Led16x40 Color Effect State » : la banque de couleurs reste dans la Led.

**Le rapport OSC** reste dans chaque fichier d'orchestrateur (option B, choisie le 22/12) :
- Il garde sa place actuelle, dans la compo embarquée (« RandomSystemMidiLinkTemplate », « OrchestratorMidiLinkTemplate » dans la Led). Cette compo reste : elle porte la rampe Bar Phase, les Inter et Rep (choix 3). On n'en retire que le MIDI.
- Une copie par type d'orchestrateur (4 fichiers), pas par instance : les instances d'un même fichier la partagent et se distinguent par leur Numéro.
- **Les 13 clés communes sont le contrat**, mêmes noms partout : `Bank Selected`, `Bank State Selected`, `State Parameters`, `CDP`, `CBS`, `CBT`, `Invert`, `Shape`, `Energy -> CDP Proba`, `Energy -> CS Proba`, `Energy -> CBT Proba`, `Bar Phase -> Invert Proba`, `Bar Phase -> Shape Proba`. Plus `Numero`.
- **Clés custom** : toute entrée en plus dans la liste part dans le même message (la Led : ses 4 clés StackBuffer et couleur). OscSoftware les affiche tout seul (§6).
- Envoi « si changement » (`send = {condition = "onChange"}`) : un message seulement quand une valeur bouge.
- « Numéro » écrit le nom : ToString, puis AppendString(« 2D Modifier » ou « Led 16x40 », devant), vers le `label` du ListObjectStateUi.
- Le fichier enregistre « 2D Modifier 99 » comme nom par défaut, car une copie maître n'applique pas ce lien (`copies_maitres\rapport.md`).
- Nouvelle clé `"Numero"` (entier).
- L'OscPacketSender est **enregistré éteint**. « Numéro » l'allume s'il est différent de 99 (IfNotEqual 99 → Enable, IfEqual 99 → Disable).
- Les clés sont renommées comme les paramètres :
  - `"Bar Phase -> Modificator Proba"` devient `"Bar Phase -> Invert Proba"` ;
  - `"Bar Phase -> Invert Proba"` devient `"Bar Phase -> Shape Proba"`.
- Son lien `state → stringValue` sort de la LinkBank MIDI, qui disparaît (`2DModifierOrchestrator.2dm:2128-2142`, Bands L2195, Led L4074).

**On retire :**
- les liens MIDI de « Pocket To RS », et le paramètre « MidiPocket To RS Activation » (l'ancienne porte) ;
- dans la Led :
  - les 4 liens MidiMix de « SpecificLinks », qui passent dans la brique ;
  - le noteOff 22 ;
  - les 11 liens morts de la banque racine, **en gardant** ses 3 liens de rapport (`Led_160_400_Vertical_Orchestrator.compo:181-225`).

**Les autres fichiers :** les bancs de test (`VideoModifierOrchestrator.compo`, `VideoModifierBandsOrchestrator.compo`) héritent de la brique, on leur met Numéro 0. On ne touche pas aux anciens gabarits (`2026/Utility/OrchestratorMidiLinkTemplate.compo`, `2026/Utils/RandomSystemMidiLinkTemplate.compo`) : on les supprimera si tu le demandes.

## 5. Subkultur passe à la brique en même temps

⚠️ C'est obligatoire : avec 99 dans les fichiers, ses 4 orchestrateurs deviendraient sourds au MIDI et muets en OSC.
- Un Numéro par instance (question 1).
- Le panneau Menu, son lien program change et le rapport General (§2).
- Nettoyage des DV devenus orphelins, dont les valeurs sont à 0 (rien de perdu, `contrat.md` Q6) : les 4 « MidiPocket To RS Activation » et « Bar Phase -> Modificator Proba ».
- Sauvegarde du `.content` avant d'écrire.

## 6. OscSoftware (master, dans la même passe : c'est un contrat OSC)

1. Rapports RS (`OscController.py:112-121`) : ignorer `Numero == 99` avant de créer un onglet, et retenir Numero → Identifier.
2. Clés custom (`:182-188`) : plus aucun test sur le nom. Toute clé reçue qui n'a pas de case s'en voit créer une dans la zone spécifique de l'onglet (un nombre dans un afficheur, un texte dans une étiquette). Les 4 clés de la Led, et celles de « Laser RS » ou « Mask Binaire RS », passent par là.
3. ReportGeneral (`:134-140`, `:294-296`) : `"Menu"` → arrondi → l'onglet de ce Numéro. `"Current RS"` passe par `str()`, pour ne pas planter si un nombre arrive.
4. « Tab Automatic » coché au démarrage (choix 11).
5. `Widget\RandomSystemWidgetController.py:14-15` : la nouvelle clé « Bar Phase -> Shape Proba », et les étiquettes des deux afficheurs.

OrdonnanceurBridge : rien ne change, aucune adresse `/audio/*` ne bouge.

## 7. Tests dans Smode avant de construire

Dans un projet de test généré dans le scratchpad, lancé par le runner, comme pour l'essai.

| # | Ce qu'on vérifie | Attendu, ou ce qu'on fait sinon |
|---|---|---|
| T1 | Quel chemin charge `2027/Utility/OrchestratorMidi.compo` depuis `2026/2DModifier/` ? Aujourd'hui, aucune référence entre briques ne change de dossier | Si aucun chemin ne marche, on t'en reparle (déplacer des fichiers) |
| T2 | À l'ouverture, un « link from » de la brique écrase-t-il la proba réglée par instance (0,8 dans le projet, 0 dans la brique) ? (`contrat.md` §4.5, point 5) | Pas d'écrasement. Sinon, on revoit la structure avant de construire |
| T3 | Le Menu : `MidiToActionModifier` + 5 états qui règlent un Real, avec les valeurs simulées 0, 25, 26, 68 et 127 | Menu 1, 1, 2, 3, 5 |
| T4 | Un `MidiToActionModifier` sur un « link from » (Aux 4, couleurs de la Led) | L'état couleur s'applique. Sinon, le CC60 reste un lien direct dans la Led, hors Menu |
| T5 | Les copies maîtres | Aucun « 2D Modifier 99 » en OSC. Une instance au Numéro 2 envoie « 2D Modifier 2 », avec `"Numero": 2` |
| T6 | **Avec toi, la vraie Pocket.** Son potard envoie-t-il encore un program change ? (ce réglage est gardé dans la Pocket elle-même). Le Menu suit-il ? Le CC6 ne bouge-t-il que l'orchestrateur choisi ? | Oui aux trois |

## 8. Ordre de construction, après ton accord

1. Tests T1 à T5.
2. La brique, puis `2DModifierOrchestrator.2dm`, et un test. Ensuite Bands et la Led, et un test.
3. Subkultur (sauvegarde d'abord), puis OscSoftware.
4. Test final sur Subkultur, en écoutant l'OSC : un flux par Numéro, aucun 99, Menu dans ReportGeneral, aucune erreur nouvelle.
5. Commit et push (bibliothèque, OscSoftware), puis `A_valider.md` mis à jour.
6. T6 avec toi.

## 9. Décisions du 22/12

- **Rapport OSC : option B** (§4). Option A, le rapport dans la brique, écartée : la brique ne voit pas les valeurs de l'orchestrateur, il aurait fallu 13 liens par orchestrateur et une 2e liste pour le custom.
- **LED version bandes** : `2027/Led/Led_160_400_Vertical_BandsOrchestrator.compo`, label « Led_16_40_Vertical_Bands », pont « Bands Bridge ». Elle passe à la brique comme les autres.
- **2D Modifier bandes** : on en profite pour corriger ses 2 défauts (Invert et Shape visent le pont BPM éteint ; le pointeur « Audio Bands » n'a pas de label), comme dans la LED bandes.
- Feu vert pour tout construire jusqu'au bout (§8), sans revue de plan intermédiaire.

## 10. Numéros dans Subkultur

1. **Décidé le 22/12 : les positions de 2025.** Avec Menu 1 à 5, on a 5 orchestrateurs au maximum. Au-delà, on ajoute des zones.
   - **Recommandé : les positions de 2025.** 2 = Led, 3 = MainSurfaceOutput (la vidéo), 4 = Mannequin1Output, 5 = Mannequin2Output. La zone 1 reste libre. Le potard tombe au même endroit qu'en 2025 pour la Led et la vidéo.
   - Ou simplement : 1 = Led, 2 = MainSurfaceOutput, 3 = Mannequin1Output, 4 = Mannequin2Output.
