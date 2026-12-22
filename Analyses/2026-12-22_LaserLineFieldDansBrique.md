# Laser T2 : le Line Field passe-t-il dans une brique référencée ?

Smode R15 (15.1618), 5 lancements avec `tests\SmodeProjectTest.ps1 -WaitSeconds 80`, un seul Smode à la fois. Aucun code de plugin. Aucun fichier suivi de la bibliothèque n'a changé (vérifié, voir la fin).

`T2\` = `C:\Users\PaulE\AppData\Local\Temp\claude\3b3c463b21280e40\39d4fb2a-563b-4121-b897-609ffe9da8af\scratchpad\laser_t2\`.

## Réponse : oui, sur les deux points

1. **Le pointeur passe.** La variable dynamique `WeakPointer(LaserField)` « Line Field », remplie par le projet, arrive dans la brique :
   - dans l'instance, le Line Field Renderer pointe sur « Line Field », le Line Field du Stage (lu par OSC dans la brique) ;
   - dans la copie maître, il est vide ;
   - l'erreur « Missing Line Field » de l'instance disparaît quand la variable est remplie. Le témoin à variable vide l'affiche.
2. **Le Line Field Renderer de la brique alimente le Line Field du projet.** Dès que la brique a des lignes, le Line Field du Stage reçoit les mêmes : 0 à 40 points et 1 à 3 polylignes, avec la même suite de valeurs que la géométrie de la brique.

**Mais attention, dans LaserTest tel quel, la brique ne voit aucune ligne.** Avec « UserColorAndMask » = vrai, la valeur du fichier, son Texture Lines donne 0 ligne. Le Line Field reste donc à 0 point, avec ou sans pointeur, et même en copie locale. Ça vient de la géométrie, pas de la référence. Avec « UserColorAndMask » = faux (variable dynamique), les lignes apparaissent et le champ se remplit.

## Le montage

Il est fait par `T2\tools\make_t2.py`, adapté de `copies_maitres\tools\make_laser.py`. Le script lit les fichiers de la bibliothèque sans les écrire.

**Le projet** est une copie de `Tests\LaserTest.project\.content`.
- La copie locale de Laser2DModifier (`CompoBasedTextureModifier @2322ab28…`, 383 lignes) devient une référence vers `Laser2DModifier.2dm`.
- Variables dynamiques : « Laser Renderer » = active, « Laser Output » = `@b735b41e…` (comme T1), et « Line Field » = `@96fa4696…`, le Line Field de `stage.tools`.
- Les 5 effets Line visent ce même Line Field (redirigés depuis `@d35533b4…`, qui disparaît avec la copie locale). LaserStylize est actif : c'est lui qui demande le champ à 1920×1080. Sans demandeur, le Line Field ne calcule rien (`LaserField.h:73-119`).
- **Une sonde OSC dans `masterScene.tools`.** Un `ListObjectStateUi` « LineFieldProbe » envoie, via un `OscPacketSender` sur « Osc sender » (127.0.0.1:13000), l'adresse `/Probe/LineField`. Ses clés :
  - `Tick`, une rampe de 6 s qui prouve que la sonde vit ;
  - `numPoints`, `numPolylines`, `fieldWidth`, `fieldHeight` du Line Field `@96fa4696…`.

**La brique** est une copie de `2026\Laser\Laser2DModifier.2dm`, posée à côté du projet.
- Un `LineFieldRenderer`, actif, est ajouté dans le Group renderer, après le Laser Renderer.
- Un `Parameter(WeakPointer(LaserField))` « Line Field » est ajouté dans MainParameters. Il vise le `lineField` de ce renderer et il est vide dans le fichier.

**L'instance est rendue.** Elle est sur la content map affichée dans la vue (captures `T2\captures\*.png`). La sonde dans la brique, au run diag, le confirme : `ProcessingMs` change à chaque image dans l'instance, avec 189 valeurs.

## Les 5 runs

| Run | Dossier | « Line Field » | Autre changement | Log (`%APPDATA%\Smode SDK\logs\Smode SDK master Program …`) |
|---|---|---|---|---|
| T2 | `T2\t2_rempli\` | rempli | – | `2026-12-22_09-49-38.txt` |
| Témoin | `T2\t2_vide\` | absent | – | `2026-12-22_09-53-05.txt` |
| Contrôle local | `T2\t2_local\` | rempli dans une copie locale | pas de référence : la brique modifiée est collée dans le projet | `2026-12-22_09-55-40.txt` |
| Diag | `T2\t2_diag\` | rempli | sondes OSC dans la brique + témoin positif | `2026-12-22_09-59-43.txt` |
| Diag sans alpha | `T2\t2_diag_noalpha\` | rempli | idem + « UserColorAndMask » = faux | `2026-12-22_10-02-18.txt` |

Ce que les runs diag ajoutent :
- **Deux sondes dans la brique** :
  - `/Probe/Brick` lit `numLines`, `numPoints`, `gridWidth` et `processingTimeMs` du Texture Lines ;
  - `/Probe/BrickPointer` lit le `lineField` du Line Field Renderer.
  - Leur nom vient d'un paramètre « Probe Name », « Master » par défaut et « Instance » par variable dynamique.
- **Un témoin positif dans le projet** : un 2ᵉ Line Field (« B ») alimenté par un Segment, et un 6ᵉ effet LaserStylize qui le demande.

## Les mesures (OSC, environ 60 s par run)

| Run | Lignes vues par la brique (instance) | `lineField` de la brique | Line Field du Stage : Points / Polylignes | Témoin positif B : Points / Polylignes | Field Width |
|---|---|---|---|---|---|
| T2 rempli | non mesuré | non mesuré | **0** ×239 / 0 | – | 960 (sauf les 12 premiers messages) |
| Témoin vide | non mesuré | non mesuré | **0** ×233 / 0 | – | 960 |
| Contrôle local | non mesuré | non mesuré | **0** ×242 / 0 | – | 960 |
| Diag | **0 ligne, 0 point** ×234 | Instance : « Line Field », Master : « » | **0** ×241 / 0 | **2 / 1** ×228 | 960 |
| Diag sans alpha | **1 à 3 lignes, 0 à 40 points** | Instance : « Line Field », Master : « » | **0 à 40 / 1 à 3** | 2 / 1 ×218 | 960 |

Comment lire ce tableau :
- **Le Line Field calcule bien**, dans tous les runs : Field Width = 960 = 1920 × 0,5. Il reste à 0 les ~12 premiers messages, avant la première demande de LaserStylize.
- **Le témoin positif prouve la chaîne** Line Field Renderer → Line Field → sonde, dans ce projet : 2 points et 1 polyligne, c'est le segment.
- **Au run sans alpha, les deux distributions coïncident** :
  - lignes de la brique : 2 ×116, 1 ×75, 3 ×30 ;
  - polylignes du champ : 2 ×113, 1 ×75, 3 ×30 (+ 13 zéros de démarrage).
- **Les points suivent la même suite.** Brique : `7, 13, 8, 7, 14, 8, 7, 11, 5, 4, 3, 5, 7…` ; champ : la même chose aux mêmes rangs.
- **Le moteur tourne à environ 4 mises à jour par seconde dans les 5 runs** : 3,6 à 3,9 messages par seconde, et `Tick` avance de 0,25 s par message. Je n'ai pas cherché pourquoi. Ça ne change pas les conclusions.

Captures : `T2\captures\t2_*_osc.jsonl` (et `t2_*.png`). Résumés faits avec `copies_maitres\tools\analyze_streams.py --keys`.

## Les lignes de log

En plus, tous les runs ont la ligne de Topology du fichier : `LaserTest -> Topology -> MSI (192.168.1.96) Server does not have project loaded`. Ils ont aussi la ligne de base de temps, que le runner ignore.

- **T2 rempli**, l.1259 : seule la copie maître signale (chemin sans `LaserTest -> Show`).
  ```
  2026/12/22 09:49:57.012 engine      Error: Laser2DModifier -> Compo Texture Lines -> Texture Lines -> Group -> Line Field Renderer Missing Line Field
  ```
- **Témoin vide**, l.1274-1275 : l'instance **et** la copie maître.
  ```
  2026/12/22 09:53:24.161 engine      Error: LaserTest -> Show -> Compo -> Compo -> Group Renderer -> Parametric -> [Laser2DModifier.2dm] -> Laser2DModifier -> Compo Texture Lines -> Texture Lines -> Group -> Line Field Renderer Missing Line Field
  2026/12/22 09:53:24.161 engine      Error: Laser2DModifier -> Compo Texture Lines -> Texture Lines -> Group -> Line Field Renderer Missing Line Field
  ```
- **Diag**, l.1314, et **diag sans alpha**, l.1335 : la copie maître seule, comme T2 rempli.
- **Contrôle local**, l.1270 : `LaserTest -> Show -> Compo -> Compo -> Group Renderer -> Parametric -> Laser2DModifier -> … -> Line Field Renderer Missing Line Field`.
  - La copie locale signale l'erreur alors que son paramètre « Line Field » est rempli dans le fichier.
  - Ce n'est pas élucidé : je pense à l'ordre d'évaluation au chargement, mais sans preuve.
  - C'est sans effet sur T2, qui porte sur la référence.

Aucune erreur de type, de classe ou de chargement : 0 « Could not find class », 0 « Unknown variable », 0 « Source doesn't have a type », 0 « Target <Disconnected> », 0 « UID Conflict ».

## La syntaxe qui a chargé

**Dans le projet** (espace `"@space"`), parmi les `dynamicVariables` de la référence :

```
=> 'DynamicVariable(WeakPointer(LaserField)) @0b29d546-eee4-43e4-a80b-3b92d3804ac7
{
  dynamicVariableSignature = {friendlyName = "Line Field"},
  value = {"@space", -> @96fa4696-eb9e-435a-945d-866254647159}
}
```

**Dans la brique** (espace `"data"`), dans MainParameters :

```
=> 'Parameter(WeakPointer(LaserField)) @430e6e37-7c3b-492e-9534-6e94ac89d5c7
{
  label = "Line Field",
  targets =
  {
    => 'ParameterLinkTarget @9c36d20a-80db-41d1-b929-7538d6653e98
    {
      target = {"data", -> @fb02e429-4071-4250-a4d8-471903b2b022, "lineField"}
    }
  }
}
```

**Le renderer**, dans `renderers` du `GroupGeometryLayerUser` :

```
=> 'LineFieldRenderer @fb02e429-4071-4250-a4d8-471903b2b022
{
  placement = => 'PositionOrientationSize3dPlacement @33258d96-d810-417a-a00b-b656ee5b599a void
}
```

(Les uuid sont ceux de `T2\t2_rempli\`. Chaque dossier a les siens.)

## Ce que ça change pour la façon 1 / façon 2

- **Une brique laser peut recevoir le Line Field du projet par pointeur**, exactement comme Laser Output en T1. Elle peut aussi l'alimenter depuis l'intérieur de la référence. Plusieurs briques peuvent viser le même Line Field (« several renderers can feed the same field », `LineFieldRenderer.h:17-19`).
- **Comme en T11, la copie maître signale « Missing Line Field »**, une fois par fichier référencé, si le Line Field Renderer est actif par défaut. La règle « Line Field Renderer inactif par défaut dans le fichier, activé par l'instance » s'applique donc aussi. Ici il était actif, comme demandé.
- **À régler dans la brique avant usage : Texture Lines avec « UserColorAndMask » = vrai ne trouve aucune ligne** sur l'entrée de LaserTest (rectangle blanc sur fond noir). Ça touche aussi le Laser Renderer, qui reçoit la même géométrie.

## Limites

- **Le fichier a été écrit à la main, puis chargé par Smode.** Smode ne l'a pas réenregistré (`.content unchanged` dans les 5 runs). Le passage par l'interface (« Enregistrer », « Reload Instance ») n'est pas testé.
- **Je n'ai pas cherché pourquoi « UserColorAndMask » = vrai donne 0 ligne.** Une piste : l'alpha de l'entrée. Je n'ai pas vérifié si c'est pareil en copie locale, car le contrôle local n'avait pas de sonde dans la brique.
- **Sans DAC et sans On Air**, rien n'est parti vers le laser. Ça n'était pas le sujet.

## Fichiers

Dans `T2\` :
- `rapport.md` : ce rapport ;
- `tools\make_t2.py` : génère les dossiers. Options `--line-field filled|empty|local|diag` et `--no-alpha` ;
- `t2_rempli\`, `t2_vide\`, `t2_local\`, `t2_diag\`, `t2_diag_noalpha\` : les fichiers chargés par Smode ;
- `captures\` : `t2_*_osc.jsonl` (écouteur `midi_spike\tools\osc_listener.py`) et `t2_*.png` (fenêtre Smode).

## Nettoyage et vérifications

- **Plus aucun Smode lancé.** Les 5 écouteurs se sont arrêtés seuls, et le port UDP 13000 est libre.
- **Config Engine** : `currentProject = {path = "OfficialSmodeBackUpSDK/Tests/LaserTest.project"}`, et `runner.state` = « restored 2026-12-22T10:03:38 ».
- **Mes 5 copies sont retirées** de `%LOCALAPPDATA%\SmodeProjectTest\PluginTests`. Il reste les 8 dossiers de plugins qui y étaient déjà.
- **Bibliothèque :**
  - `git status --short --untracked-files=no` : rien ;
  - `git diff --stat` : vide ;
  - `Tests/LaserTest.project/.content` et `2026/Laser/Laser2DModifier.2dm` sont suivis et inchangés.
