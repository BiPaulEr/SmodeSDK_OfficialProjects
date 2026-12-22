# Spike : OrchestratorMidi.compo référencé dans un .2dm, porte « Menu == Numéro » (22/12/2026)

Smode R15 (15.1618), lancé 4 fois avec `tests\SmodeProjectTest.ps1`, 90 s par run. Aucun code de plugin. Aucun fichier de la bibliothèque n'a été touché.

## Réponses

| # | Question | Réponse |
|---|---|---|
| 1 | La LinkBank de la référence imbriquée tourne-t-elle, affichée et cachée ? | **Oui**, dans les deux cas |
| 2 | Chaque instance garde-t-elle son Numéro (instances indépendantes) ? | **Oui** |
| 3 | La porte A marche-t-elle ? | **Oui** : seule l'instance choisie bouge, Numéro 0 bouge toujours, les autres gardent leur dernière valeur |
| 4 | Des lignes Error ou Warning dans le log Smode ? | **Non** : 0 ligne après « Open MidiSpike.project », dans les 4 runs, toutes catégories |
| 5 | La syntaxe qui marche | Voir plus bas : référence imbriquée, cible Numéro, liens de la porte |

Option C (plugin `SlotGateLinkModifier`) : **inutile**, l'option A marche.

## Le montage testé

Trois fichiers, générés depuis `templates\` par `tools\make_spike.py` (UUID neufs à chaque run) :

- `OrchestratorMidi.compo` : la brique partagée.
  - MainParameters : `Numéro` (PositiveInteger), `Menu` (Real), `Proba` (Percentage, publiée), `CDP` (Trigger).
  - Une AnimationBank « Fake MIDI » remplace le MIDI : une rampe 0→1 en 6 s écrit `Source`.
  - LinkBank « Pocket » : `Source` → `Proba` (comme un CC), et `Source ≥ 0,9` → Trig → `CDP` (comme un bouton).
  - La porte A : `MenuGate = |Numéro − Menu| × Numéro`, puis `< 0,5` → Enable et `≥ 0,5` → Disable sur `activation` de « Pocket ».
  - Un `ListObjectStateUi` et un `OscPacketSender` envoient `/Spike/Gate` sur le device « Osc sender ». L'Identifier vient du Numéro (« Slot 1 »…).
- `OrchestratorMidiHost.2dm` : un CompoBasedTextureModifier.
  - Le calque 1 est une `ReferenceTextureGenerator` vers `OrchestratorMidi.compo`, en mode Instance (pas de `shared`).
  - MainParameters : `Numéro` et `Menu` visent les DynamicVariables de la référence imbriquée. `Seen Proba` est remplie par une LinkBank qui lit la `Proba` de la référence.
- `MidiSpike.project` : 3 calques (couleur unie + `ReferenceTextureModifier` → `OrchestratorMidiHost.2dm`).
  - L1 : Numéro 1, sur la content map « Shown » (affichée dans le viewport, voir `captures\run1_menu2.png`).
  - L2 : Numéro 2, et L3 : Numéro 0, sur la content map « Hidden » (16×16, jamais affichée, sur aucune sortie).
  - Un paramètre projet `Menu` vise les 3 DynamicVariables « Menu ». Un second rapport `/Spike/Project` lit les 3 « Seen Proba » depuis le projet.

Un petit écouteur Python (`tools\osc_listener.py`) enregistre l'OSC sur 127.0.0.1:13000. `tools\analyze.py` fait les résumés.

| Run | Menu | Défaut du Numéro dans les fichiers | Capture OSC | Résumé |
|---|---|---|---|---|
| 1 | 2, fixe | 0 et 0 | `captures\run1_menu2_osc.jsonl` | `captures\run1_menu2_analysis.txt` |
| 2 | 1, fixe | 7 (compo) et 8 (.2dm) | `captures\run2_menu1_osc.jsonl` | `captures\run2_menu1_analysis.txt` |
| 3 | prévu 1↔2 ; **n'a pas bougé** (voir « À savoir ») | 7 et 8 | `captures\run3_menu_steps_osc.jsonl` | `captures\run3_menu_steps_analysis.txt` |
| 4 | 1↔2 toutes les 8 s (onde carrée) | 7 et 8 | `captures\run4_menu_square_osc.jsonl` | `captures\run4_menu_square_analysis.txt` |

## Preuves

**Q1 et Q2.** Chaque instance envoie un rapport par image (24 par seconde), cachée ou pas. Chacune garde son Numéro du début à la fin.

Run 1 (Menu = 2) :

| Identifier | Calque | Rapports/s | Pocket | Proba | Proba = Source | CDP |
|---|---|---|---|---|---|---|
| Slot 1 | L1, affiché | 24,0 | inactive | figée à 0,5 | non | 0 |
| Slot 2 | L2, **caché** | 24,0 | active | 0 → 1 | 100 % | 163 |
| Slot 0 | L3, **caché** | 24,0 | active | 0 → 1 | 100 % | 163 |

Côté projet, « L2 Seen Proba » prend 349 valeurs différentes. La valeur remonte donc aussi de la compo cachée vers le .2dm, puis vers le projet.

**Q3.** Run 2 (Menu = 1) : Slot 1 et Slot 0 bougent. Slot 2 (caché) reste à 0,5 avec CDP = 0.

Run 4 (Menu change toutes les 8 s), extrait de `captures\run4_menu_square_analysis.txt` :

```
Slot 1 (Numero 1)
   0.1..  7.6s Menu=1.0 Pocket=['active']   Proba 0.007 -> 0.257 (moves)  CDP 0 -> 15
   7.6.. 15.6s Menu=2.0 Pocket=['inactive'] Proba 0.257 -> 0.257 (frozen) CDP 15 -> 15
  15.6.. 23.6s Menu=1.0 Pocket=['active']   Proba 0.597 -> 0.924 (moves)  CDP 15 -> 34
Slot 2 (Numero 2), caché
   0.1..  7.6s Menu=1.0 Pocket=['inactive'] Proba 0.500 -> 0.500 (frozen) CDP 0 -> 0
   7.6.. 15.6s Menu=2.0 Pocket=['active']   Proba 0.500 -> 0.597 (moves)  CDP 0 -> 15
  15.6.. 23.6s Menu=1.0 Pocket=['inactive'] Proba 0.597 -> 0.597 (frozen) CDP 15 -> 15
Slot 0 : moves dans tous les segments, CDP 0 -> 160
```

- La porte bascule à la même image que Menu.
- Fermée, l'instance garde exactement sa dernière valeur, et le Trigger ne compte plus.
- À la réouverture, la valeur saute à celle de la source (0,257 → 0,597). C'était prévu par la recherche.

**Numéro arrive au chargement, sans qu'on le touche.** Dès le premier rapport, l'instance fermée a déjà `Pocket = inactive` et le bon `MenuGate`. Sa Proba n'a jamais bougé (une seule valeur sur tout le run). L'Identifier vaut déjà « Slot N ». Avec un Menu fixe, la porte est donc juste dès le départ.

**Q4.** Les 4 runs passent le niveau 1 (« RESULT: PASSED », 0 signal). Hors du runner, j'ai aussi cherché toutes les lignes `Error:` ou `Warning:` après « Open MidiSpike.project », toutes catégories : 0 dans chaque log.

- Logs : `%APPDATA%\Smode SDK\logs\Smode SDK master Program 2026-12-22_02-08-22.txt`, `…_02-11-39.txt`, `…_02-14-35.txt`, `…_02-17-20.txt`.
- Les 8 lignes d'avant l'ouverture sont le bruit habituel de la machine : FFmpegProxyArtefactGenerator, MIDI Mix, DAC, caméra, Pocket Control débranché.

## Q5. La syntaxe qui a marché

Texte écrit à la main, chargé par Smode sans erreur. Smode ne l'a pas réenregistré (`.content unchanged`). Les modèles complets sont dans `templates\`. Le générateur remplace `@{Nom}` par un UUID. En `.compo` et `.2dm`, l'espace s'appelle `"data"` ; dans un projet, `"@space"` marche.

**Référence imbriquée, dans `OrchestratorMidiHost.2dm`** (mode Instance = pas de `shared = true`, chemin relatif au dossier du .2dm) :

```
=> 'TextureLayer @{}
{
  label = "OrchestratorMidi",
  generator = => 'ReferenceTextureGenerator @{H_NestedReference}
  {
    extractor = => 'Parametric2dPlacement @{} {scale = => 'SizePlacement2dScale @{} {size = {width = 1., height = 1., ratio = 1.}}},
    referencer =
    {
      address = {location = "external", file = {path = "OrchestratorMidi.compo"}},
      dynamicVariables =
      {
        => 'DynamicVariable(PositiveInteger) @{H_NestedNumeroDV} {dynamicVariableSignature = {friendlyName = "Numéro"}, value = 8},
        => 'DynamicVariable(Real) @{H_NestedMenuDV} {dynamicVariableSignature = {friendlyName = "Menu"}, value = 0.},
        => 'DynamicVariable(Percentage) @{H_NestedProbaDV} {dynamicVariableSignature = {friendlyName = "Proba"}, value = 0.5}
      }
    }
  },
  renderer = => 'SingleTextureRenderer @{} {placement = => 'Parametric2dPlacement @{} {scale = => 'ScaleFactorPlacement2dScale @{} void}}
}
```

**Le paramètre Numéro du .2dm qui vise le Numéro de la référence** (dans le ParameterBank « MainParameters » à la racine du .2dm) :

```
=> 'Parameter(PositiveInteger) @{H_Numero}
{
  label = "Numéro",
  targets = {=> 'ParameterLinkTarget @{} {target = {"data", -> @{H_NestedNumeroDV}, "value"}}},
  value = 8
}
```

Dans le sens inverse, pour remonter une sortie de la compo vers le .2dm, on utilise un lien dont la source est la DynamicVariable :
`source = => 'ParameterLinkSource @{} {target = {"data", -> @{H_NestedProbaDV}, "value"}}`.

**La porte, dans `OrchestratorMidi.compo`.**

`Numéro` règle deux variables des modificateurs, et donne aussi l'Identifier du rapport :

```
=> 'Parameter(PositiveInteger) @{OM_Numero}
{
  label = "Numéro",
  targets =
  {
    => 'ParameterLinkTarget @{} {target = {"data", -> @{OM_GateOffset}, "offset"}},
    => 'ParameterLinkTarget @{} {target = {"data", -> @{OM_GateFactor}, "factor"}},
    => 'ParameterLinkTarget @{}
    {
      modifiers = {=> 'ToStringLinkModifier @{} void, => 'AppendStringLinkModifier @{} {string = "Slot ", appendBefore = true}},
      target = {"data", -> @{OM_Report}, "label"}
    }
  },
  value = 0
},
```

`Menu` calcule `MenuGate = |Numéro − Menu| × Numéro` :

```
=> 'Parameter(Real) @{OM_Menu}
{
  label = "Menu",
  targets =
  {
    => 'ParameterLinkTarget @{}
    {
      modifiers =
      {
        => 'MultiplyLinkModifier @{} {factor = -1.},
        => 'OffsetLinkModifier @{OM_GateOffset} {offset = 0.},
        => 'AbsoluteLinkModifier @{} void,
        => 'MultiplyLinkModifier @{OM_GateFactor} {factor = 0.}
      },
      target = {"data", -> @{OM_MenuGate}, "value"}
    }
  },
  value = 0.
},
```

`MenuGate` ouvre ou ferme la LinkBank « Pocket » :

```
=> 'Parameter(Real) @{OM_MenuGate}
{
  label = "MenuGate",
  targets =
  {
    => 'ParameterLinkTarget @{}
    {
      modifiers = {=> 'IfLessThanLinkCondition @{} {value = => 'Real @{} 0.5}, => 'EnableLinkModifier @{} void},
      target = {"data", -> @{OM_Pocket}, "activation"}
    },
    => 'ParameterLinkTarget @{}
    {
      modifiers = {=> 'IfGreaterThanOrEqualLinkCondition @{} {value = => 'Real @{} 0.5}, => 'DisableLinkModifier @{} void},
      target = {"data", -> @{OM_Pocket}, "activation"}
    }
  },
  expose = false,
  value = 0.
}
```

- `Numéro` vise l'offset tel quel : c'est `Menu` qu'on multiplie par −1. Ainsi un entier positif ne porte jamais de valeur négative.
- `Menu` et `MenuGate` sont des `Real`.

**Dans le projet**, chaque calque porte son Numéro et son Menu :

```
=> 'ReferenceTextureModifier @{P_L1Reference}
{
  referencer =
  {
    address = {location = "external", file = {path = "OrchestratorMidiHost.2dm"}},
    dynamicVariables =
    {
      => 'DynamicVariable(PositiveInteger) @{P_L1NumeroDV} {dynamicVariableSignature = {friendlyName = "Numéro"}, value = 1},
      => 'DynamicVariable(Real) @{P_L1MenuDV} {dynamicVariableSignature = {friendlyName = "Menu"}, value = 2.},
      ...
```

Le « é » de « Numéro » marche : les fichiers sont en UTF-8 sans BOM.

## À savoir pour la suite

- **Deux copies en plus tournent, avec les valeurs par défaut des fichiers.**
  - Le run 1 montre 5 flux, pas 3. Les 2 de trop ont Numéro 0 et Menu 0.
  - Au run 2, j'ai mis des défauts différents dans les fichiers. Les deux copies sont alors devenues « Slot 7 » (défaut de `OrchestratorMidi.compo`) et « Slot 8 » (défaut de `OrchestratorMidiHost.2dm`), à 24 rapports/s chacune.
  - C'est très probablement la copie maître que Smode charge pour chaque fichier référencé. Celle du .2dm contient sa propre copie de la compo.
  - Elles exécutent leurs tools et envoient leur OSC, comme une vraie instance.
  - Avec un Numéro par défaut à 0, elles sont toujours ouvertes : en vrai, elles réagiraient au MIDI et enverraient des rapports en double.
  - **Conseil :** enregistrer un Numéro par défaut ≠ 0 dans les deux fichiers (par exemple 99). Les copies maîtres restent alors fermées (au run 2, MenuGate valait 49 et 64). Filtrer aussi les rapports OSC par Identifier.
- **Saut à la réouverture** : l'instance repart de la valeur actuelle de la source dès le prochain mouvement. Avec un vrai potard, c'est au premier mouvement après le changement de menu.
- **Run 3** : un `FunctionCue(Real)` avec une `KeyframeFunction(Seconds, Real)` au niveau du projet n'a jamais écrit Menu. Rien n'est apparu dans le log. Ça ne touche pas la conception, c'était juste mon outil de test. Ce qui a marché (run 4) : `FunctionCue(Percentage)` + `ParametricScalarFunction(Seconds, Percentage)` avec `SquareFunctionShape`, puis `ToRealLinkModifier` + `OffsetLinkModifier {offset = 1.}` sur la cible.
- **MIDI réel non testé** (pas de contrôleur). Les liens MIDI (`SinglePrecisionDeviceLinkSource`) sont des liens ordinaires dans la même LinkBank « Pocket » que mes liens `ParameterLinkSource`. Le spike montre que cette LinkBank tourne, et qu'elle s'ouvre et se ferme comme prévu, même cachée. Il reste à vérifier avec un vrai contrôleur qu'une source MIDI reçoit bien ses événements dans une copie imbriquée. Test simple : remplacer `Source` par un CC dans « Pocket ».

## Fichiers

Tout est dans `C:\Users\PaulE\AppData\Local\Temp\claude\3b3c463b21280e40\39d4fb2a-563b-4121-b897-609ffe9da8af\scratchpad\midi_spike\` :

- `templates\` : `OrchestratorMidi.compo.tmpl`, `OrchestratorMidiHost.2dm.tmpl`, `MidiSpike.project.tmpl`, `Layer.tmpl`, `MenuAnimation.tmpl` (run 3), `MenuAnimationSquare.tmpl` (run 4).
- `runs\run1_menu2\`, `runs\run2_menu1\`, `runs\run3_menu_steps\`, `runs\run4_menu_square\` : les fichiers chargés par Smode.
- `captures\` : OSC brut (`*_osc.jsonl`), résumés (`*_analysis.txt`), captures d'écran (`*.png`).
- `tools\` : `make_spike.py`, `osc_listener.py`, `analyze.py`.

Nettoyage fait :

- plus de Smode lancé ;
- écouteurs arrêtés et port 13000 libre ;
- configuration Engine restaurée par le runner (`currentProject` revenu sur `TESTLASER_R15.project`) ;
- les 4 copies de staging supprimées de `%LOCALAPPDATA%\SmodeProjectTest\PluginTests`.
