# grandMA3 V1 : ce que contient le show, et ce qu'il faut changer dans les cues (22/12/2026)

Source : la boucle de test de `GrandMa3Project` (branche `feature/test-loop`, commit `a633217`). Elle a lu une copie de `AlgamLigthing_Version1.show`, chargée sans sauvegarde. Le show d'origine n'a pas été modifié.

Décisions de départ (22/12/2026) :
- On garde la structure actuelle : une seule séquence de cues, et l'état est choisi par l'audio via l'Ordonnanceur.
- Les washes restent toujours allumés, avec un plancher de 30 %. L'énergie les fait respirer au-dessus.
- Dans un état calme, une famille peut être à 100 % et l'autre à 20 %.
- Les effets intenses sont réservés aux pics.
- Les cues sont modifiées par toi dans grandMA. Ce document dit seulement quoi changer.

Légende : ✅ vérifié dans le show · ❌ règle non respectée · ❔ non vérifié.

## 1. Ce que l'Ordonnanceur pilote

| Cible | Dans le show | Envoyé par l'Ordonnanceur | État |
|---|---|---|---|
| Cues | Sequence 1 sur l'exécuteur **1.202** | `Goto Cue x.y Fade f Page 1 Executor 202` | ✅ corrigé (le bridge visait 201, qui n'existe pas) |
| Énergie | Sequence 12 « DIMMER » sur **1.209** (le même master est aussi sur 1.212) | `FaderMaster Page 1.209 At 0-100`, filtré | ✅ |
| Tempo | speed master Speed1 sur **1.210** (= `Master 3.1`) | `FaderMaster Page 1.210 At BPM x` | ✅ |
| Variantes | AMBIANCE et BREAK n'ont que 2 cues (2.1, 2.2, 5.1, 5.2) | 2 variantes au lieu de 3 | ✅ corrigé |

Ces commandes ont été testées par la ligne de commande grandMA. Leur envoi par OSC n'a pas pu être testé sur ce PC, parce que le réseau de grandMA y est coupé.

À vérifier sur la machine du show : ton show limite l'OSC aux adresses 10.x.x.x. Ouvre Menu → In & Out → OSC et regarde si l'interface a bien une adresse IP.

## 2. Ce que fait le show aujourd'hui

- **La Sequence 1 ne contient aucun dimmer.** Elle porte seulement la couleur, la position et les phasers.
- **Tout le dimmer vient de la Sequence 12 « DIMMER ».** Sa cue en cours met les 10 projecteurs à 100 % en blanc. Le fader 1.209, piloté par l'énergie, règle donc l'intensité des washes et des lyres, ensemble.
- **Groupes :**
  - WASH : 4 MW710 (100, 101, 200, 201) ;
  - LYRE : 6 MS60 (400 à 405).

| État | Cues | Washes | Lyres | Couleur | Position (lyres / washes) | Effet | Vitesse | Règles |
|---|---|---|---|---|---|---|---|---|
| SILENCE | 0.1 | = fader 209 | = fader 209 | — | Up / WUP | aucun | — | ❌ pas de plancher : énergie à 0 = scène noire |
| INTRO | 1.1 | = fader 209 | = fader 209 | H_216 | Down / CENTER | petit cercle (CIRCEL2) | Speed1 ×1 ❔ | ❌ pas de plancher · ❌ pas de contraste wash/lyre · ❌ tempo entier dans un état calme |
| AMBIANCE | 2.1, 2.2 | = fader 209 | = fader 209 | H_144 | Face Papillon, puis Up Papillon | petit cercle | Speed1 ×1 ❔ | ❌ pas de plancher · ❌ pas de contraste |
| BUILD | 3.1, 3.2 | = fader 209 | = fader 209 | H_72 | Face / Face | grand cercle (CIRCLE3, tilt ±86°) | Speed1 ×1 ❔ | ❌ pas de plancher |
| PEAK | 4.1, 4.2 | = fader 209 | = fader 209 | H_0 | CENTER, puis Face | grand cercle | Speed1 ×1 ❔ | ✅ (le pic peut être plein) |
| BREAK | 5.1, 5.2 | = fader 209 | = fader 209 | H_288 | Down (la position des washes n'est pas stockée en 5.1 : elle vient de la cue d'avant), puis CENTER | petit cercle | Speed1 ×1 ❔ | ❌ pas de plancher · ❌ pas de contraste |

Notes :
- **Cues hors Ordonnanceur :**
  - 0, 7, 8 et 9 sont vides ;
  - 6 remet à zéro, sur les lyres seulement : focus, gobo, prisme, strobe et vitesse de position.
- **Vitesse ❔ :**
  - les phasers ne sont liés à aucun speed master ;
  - c'est la Sequence 1 entière qui est liée à Speed1 (×1) ;
  - on n'a pas vérifié en sortie que les phasers suivent bien Speed1 par ce lien.
- **Master 16 « BPM » :** il a bougé tout seul, de 225 à 202 BPM. C'est le master qui suit l'entrée son de grandMA. La Sequence 1 ne l'utilise pas.

## 3. Ce qu'il faut changer dans les cues

### 3.1 Plancher des washes et équilibre par état

⚠️ Correction (23/12) : les Sequences 1 et 12 sont en priorité **LTP**, pas HTP (lu dans l'export du show). En LTP, le fader DIMMER à 0 éteint tout, plancher compris : c'est ce que le test sur la console a montré. Il faut les mettre toutes les deux en **HTP**.

Le dimmer en 3 couches :

| Couche | Où | Exécuteur | Rôle |
|---|---|---|---|
| Plancher | Dimmer des WASH à 30 % dans chaque cue de la Sequence 1 | 202, **fader à 100 %** (à 0 % dans le show du 22/12 : le plancher n'existe pas) | Toujours là |
| Énergie | Sequence 12 « DIMMER », **dimmer seul** (aujourd'hui sa Cue 1 contient aussi le preset Color 1, à retirer), pilotée par l'Ordonnanceur | 209 (et 212) | Monte au-dessus du plancher, ne descend jamais en dessous |
| Manuel | Grand Master (Master 2.1) | 208 | Multiplie tout : seul moyen de descendre sous le plancher, jusqu'au noir |

Sortie = Grand Master × max(plancher, énergie). Aucune séquence en priorité Super.

Le niveau mis dans une cue est un **plancher**, pas une cible. Une famille mise à 100 % dans une cue ne respire plus avec l'énergie.

Proposition de départ, à ajuster à l'œil :

| État | Washes (dans la cue) | Lyres (dans la cue) | Effet | Vitesse |
|---|---|---|---|---|
| SILENCE | 30 % | 0 % | aucun | — |
| INTRO | 60 % | 20 % | petit cercle | ¼ |
| AMBIANCE | 40 % | 20 % | petit cercle | ½ |
| BUILD | 30 % | 40 % | grand cercle | ½, puis tempo entier |
| PEAK | 30 % (l'énergie fait le reste) | 30 % | grand cercle, effets intenses | tempo entier |
| BREAK | 30 % | 60 % | petit cercle | ½ |

La seule règle fixe est le plancher des washes à 30 % dans chaque cue. Les autres valeurs sont des suggestions.

Limite de la V1 : au-dessus des planchers, l'énergie fait monter les washes et les lyres ensemble, car la Sequence 12 les pilote toutes les deux. Pour qu'une seule famille respire, il faudra séparer les dimmers (V2).

### 3.2 Vitesse par état (½ et ¼)

Testé par la ligne de commande :
- `Master 3.2 At BPM 64` règle Speed2, et rien d'autre ;
- `Master 3.3 At BPM 32` règle Speed3, et rien d'autre.

L'échelle `SpeedScale` vaut ×1 sur tous les speed masters.

Pour avoir ½ et ¼, il faut deux choses :
1. **Côté bridge :** envoyer le tempo à Speed2 et Speed3. Deux façons de faire, à choisir :
   - **A.** Le bridge envoie BPM ÷ 2 à Speed2 et BPM ÷ 4 à Speed3. Le show n'a pas de réglage d'échelle, et la valeur affichée est le vrai tempo.
   - **B.** Le bridge envoie le même BPM aux trois masters. Dans le show, Speed2 est mis en `SpeedScale` ÷2 et Speed3 en ÷4.
2. **Côté show (toi) :** dans chaque cue, lier les phasers au speed master de l'état : Speed3 pour ¼, Speed2 pour ½, Speed1 pour le tempo entier.

### 3.3 Variantes

AMBIANCE et BREAK tirent maintenant 2 variantes. Si tu crées 2.3 ou 5.3 plus tard, remonte le nombre de variantes dans l'onglet Config de l'Ordonnanceur.

## 4. Fichiers

- Boucle de test : `GrandMa3Project\tests\` (`GrandMAShowTest.ps1`, `ShowStateDump.lua`, `ShowExport.lua`, `commands.bridge.txt`, `commands.tempo_cues.txt`, `README.md`).
- Correctifs de l'Ordonnanceur :
  - `0ba0e02` : exécuteur 202 et 2 variantes ;
  - `cb2ec2a` : filtre du fader d'énergie.

  Les deux sont sur la branche `feature/energy-fader-filter`, pas encore fusionnés.
