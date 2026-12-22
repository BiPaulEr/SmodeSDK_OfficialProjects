# Fiche de conception : la brique laser `LaserBrique.compo`

22/12/2026. Façon 1, choisie : **une brique par laser**. Laser Output et Line Field restent dans le projet.
Sources : `Analyses/2026-12-22_LaserProjetReference.md` (l'analyse), `Analyses/2026-12-22_LaserLineFieldDansBrique.md` (le Line Field passe dans une brique), `Analyses/2026-12-22_CopiesMaitres.md` (copies maîtres).

## 1. L'idée, en image

- **Un laser = une instance** du fichier `2026/Laser/LaserBrique.compo`, posée comme un calque dans le projet.
- La brique transforme une image en lignes laser. Elle a deux sources, qu'on allume ou qu'on éteint :
  - **LED** : les bords clairs/sombres de l'image LED deviennent des lignes (Texture Lines) ;
  - **Pose** : le squelette des personnes vues par une caméra ou une vidéo (Human Pose).
  - Les deux ensemble, c'est possible : le laser dessine alors le squelette **et** les lignes LED.
- La brique envoie ses lignes à deux objets **du projet**, qu'elle reçoit par pointeur :
  - le **Laser Output** de son DAC, qui les projette ;
  - le **Line Field**, qui les donne aux effets Line (Distort, Color, Light, Stylize…).
- Ce que tu verras sur chaque instance : « Actif », « Source LED », « Source Pose », « Laser Output », « Line Field », « Voir les lignes », « Points ou lignes », « Masque alpha », et deux entrées d'image, « Image LED » et « Video Pose ».

## 2. Ce qui vit où

| Objet | Où | Pourquoi |
|---|---|---|
| Device Ether Dream (« LAser ») | config Engine de la machine | C'est le matériel. Le Laser Output le trouve par son nom. |
| **Laser Output**, un par DAC | **projet**, outils du Stage | Il a besoin du Laser Projector et de la Surface, qui n'existent que dans le Stage du projet. |
| **Line Field** | **projet**, outils du Stage | Il est partagé par toutes les briques et par tous les effets Line. |
| Laser Projector et Surface | projet, Stage | Le modèle optique du laser et son cadre. |
| Image LED, vidéo de la Pose | projet, en **élément partagé** | Rendue une seule fois, puis branchée dans la brique. |
| Une **sortie vidéo active** sur la content map de la brique | projet | Sans elle, la brique n'est pas calculée et le laser reste noir. |
| Texture Lines, Human Pose, Laser Renderer, Line Field Renderer, aperçu | **brique** | Ce sont les générateurs et les renderers. |
| Effets Line | projet (ou une future brique d'effets) | Pas dans la brique laser. |

**Pas de laser dans les orchestrateurs.** Ils fabriquent l'image LED ; la brique laser la lit.

## 3. La brique `2026/Laser/LaserBrique.compo`

### Ses entrées (banque « MainParameters »)

| Nom | Sorte | Dans le fichier | Ce que ça fait |
|---|---|---|---|
| **Actif** | interrupteur | **éteint** | Allume toute la brique. Éteint dans le fichier à cause de la copie maître (§5). Chaque instance l'allume. |
| Source LED | interrupteur | allumé | Les lignes de l'image LED. |
| Source Pose | interrupteur | éteint | Les squelettes (Human Pose, sur le CPU). |
| Laser Output | pointeur | vide | Le Laser Output du DAC de ce laser. Vide : erreur « Missing Laser Output » (voulue). |
| Line Field | pointeur | vide | Le Line Field du projet. Vide : erreur « Missing Line Field » (voulue). |
| Voir les lignes | interrupteur | éteint | Dessine les lignes en blanc dans l'image de la brique (aperçu). Éteint, la brique ne dessine rien sur l'écran : c'est ce qu'on veut en spectacle. |
| Points ou lignes | liste | lignes | Ce que le laser trace : des lignes, ou des points (la grille « LED dots », réglée par Dot Rows et Max Dots dans Texture Lines). |
| Masque alpha | case | non | Voir §6. |

**Ses entrées d'image** : « Image LED » et « Video Pose ». Elles sont noires dans le fichier. Le projet y branche n'importe quelle image : un élément partagé (la LED, une caméra), un fichier vidéo…

### Dedans

```
LaserBrique (compo 256 x 256)
 └─ calque « Laser »  ← Actif
     └─ « Compo Laser » : caméra orthographique de 9,5 et plans de 9,5 → l'image entière = le cadre du laser
         ├─ « LED »  ← Source LED : Texture Lines lit Image LED
         │    ├─ Lignes LED (aperçu)     ← Voir les lignes
         │    ├─ Laser LED               → Laser Output
         │    └─ Line Field LED          → Line Field
         └─ « Pose » ← Source Pose : Human Pose lit Video Pose (CPU, plan non déformé : Keep Source Aspect éteint)
              ├─ Lignes Pose (aperçu)    ← Voir les lignes
              ├─ Laser Pose              → Laser Output
              └─ Line Field Pose         → Line Field
```

- Ce que la brique renvoie au projet : son image, c'est-à-dire l'aperçu. Elle est vide si « Voir les lignes » est éteint.
- Aucun outil laser dans la brique : ni Laser Output, ni Line Field, ni OSC, ni MIDI.

## 4. Les montages

### 4.1 Un laser LED (projet de test `Tests/LaserTest.project`)

1. Dans le Stage : un Laser Output « Laser Output 1 » (device « LAser ») et un Line Field « Line Field ».
2. L'image LED est un élément partagé « LED » du projet.
3. Un calque « Laser 1 », sur une content map qui part sur une sortie vidéo active, avec la brique. Sur l'instance :
   - Actif = allumé ;
   - Image LED = l'élément partagé « LED » ;
   - Laser Output = « Laser Output 1 », Line Field = « Line Field » ;
   - Voir les lignes = allumé (c'est un test, on veut voir).
4. Les effets Line du projet visent ce même Line Field.

### 4.2 Deux lasers

- **Avec deux DAC (plus tard)** : on déclare le 2ᵉ DAC dans la config Engine (un 2ᵉ nom de device), on ajoute « Laser Output 2 » dans le Stage, avec son propre Laser Projector. On pose un calque « Laser 2 » avec une 2ᵉ instance de la brique. Laser 1 vise Laser Output 1, Laser 2 vise Laser Output 2. **Les deux visent le même Line Field.**
- **Avec un seul DAC (aujourd'hui)** : deux instances qui visent le même Laser Output, le DAC dessine **la somme** des deux. Plus de points, donc plus de scintillement. Pour passer de l'un à l'autre, on éteint « Actif » sur l'un.

### 4.3 Un laser Human Pose (projet de test `Tests/LaserPoseTest.project`)

1. La vidéo (ici l'image `Tests/people.jpg`, en spectacle une caméra) est un élément partagé « Pose ».
2. Un calque « Image Pose » montre cette image, avec un effet Line Color qui lit le Line Field.
3. Un calque « Laser 1 » (le seul laser de ce projet) avec la brique. Sur l'instance : Actif = allumé, **Source Pose = allumé, Source LED = éteint**, Video Pose = l'élément partagé « Pose », Laser Output et Line Field remplis.
4. **Pose et LED sur le même laser** : on branche aussi « Image LED » et on allume « Source LED ».

## 5. Les règles à respecter

- **Copie maître.** Pour chaque fichier référencé, Smode fait tourner une copie de plus, avec les valeurs du fichier. Elle signale ses erreurs, et Human Pose y lancerait son calcul. D'où :
  - « Actif » éteint dans le fichier, et « Source Pose » aussi ;
  - Laser LED, Laser Pose, Line Field LED et Line Field Pose sont aussi éteints dans le fichier : « Actif » les allume ;
  - pointeurs vides dans le fichier.
- **Le cadre.** Le laser lit les lignes dans le cadre de l'image qui entre dans la brique, et le Laser Output les pose sur la content map de sa Surface. L'image d'entrée doit donc être **en plein cadre** de cette content map. Sinon, le laser dessine au mauvais endroit, sans erreur.
- **La sortie vidéo.** Le calque de la brique doit être sur une content map rendue : affichée, ou envoyée sur une **sortie vidéo active**.
- **Human Pose tourne sur le CPU** (sur le GPU, DirectML bloque la carte). Une seule Human Pose par vidéo, si possible.
- Un Line Field calcule au plus 4 résolutions d'images à la fois (une par taille d'image modifiée par les effets Line).

## 6. « Masque alpha » (ancien « UserColorAndMask »)

- **La cause des 0 ligne dans LaserTest.** Quand la case est cochée, Texture Lines cherche les bords **dans le canal alpha** (la transparence) de l'image, et prend seulement la couleur dans le RVB (`VideoToGeometry/src/TextureLinesGeometryGenerator.h:114-134`). L'image de LaserTest (un rectangle blanc sur fond noir) est **opaque partout** : son alpha vaut 1 sur toute l'image, il n'y a aucun bord, donc 0 ligne (`LedLineExtraction.h:232-258`). Case décochée, Texture Lines lit la luminosité, et le rectangle donne ses lignes.
- **À quoi sert la case** : dans Subkultur, l'image du laser est la vidéo Main recadrée, passée par le masque LED16x400. La forme de la LED est dans l'alpha, la couleur dans la vidéo. Le laser dessine alors la forme de la LED, aux couleurs de la vidéo.
- **Défaut : décochée**, dans la nouvelle brique et dans `Laser2DModifier.2dm`. C'est le défaut du plugin, et ça marche sur n'importe quelle image. Subkultur la coche déjà lui-même sur son instance : rien ne change pour lui.

## 7. `Laser2DModifier.2dm` corrigé (celui de Subkultur)

- En-tête R15.
- Plan de Texture Lines à 9,5, comme la caméra (il était à 10 : les lignes étaient grossies de 5 % et rognées au bord).
- Un Line Field Renderer, avec deux nouvelles entrées : « Line Field » (pointeur, vide) et « Line Field Renderer » (éteint).
- Éteints dans le fichier : l'aperçu Thick Lines, le Laser Renderer (déjà), le Line Field Renderer.
- « UserColorAndMask » décochée dans le fichier (§6).
- Subkultur n'a rien à changer : il règle déjà Thick Lines, Laser Renderer et UserColorAndMask lui-même.

## 8. Tests dans Smode

| # | Test | Réussi si |
|---|---|---|
| T1 | LaserTest avant tout changement | Référence : les erreurs déjà connues. |
| T2 | LaserTest avec la brique (LED) | Aucune erreur nouvelle ; aucune ligne « Missing … » de la copie maître. |
| T3 | Même chose, avec des sondes OSC (copie de test) | Dans l'instance, les pointeurs Laser Output et Line Field sont remplis ; la brique voit des lignes ; le Line Field du projet reçoit autant de polylignes. Dans la copie maître, pointeurs vides et aucune erreur. |
| T4 | LaserPoseTest (Pose) | Aucune erreur ; Human Pose trouve des personnes sur `people.jpg` ; le Line Field reçoit le squelette. Lancement court (CPU). |
| T5 | Pose + LED sur la même instance (copie de test) | Les deux sources arrivent dans le Line Field. |
| T6 | `Laser2DModifier.2dm` corrigé (copie de test) | Se charge sans erreur ; son Line Field Renderer remplit un Line Field ; sa copie maître ne signale rien. |

Sans DAC branché, aucun point ne part vers le laser : « Waiting for DAC » n'est pas un échec.

**Résultats du 22/12/2026** (journaux Smode du 22/12, de 11-47 à 11-59) :

- T1 : 5 erreurs « Target "<Disconnected>" » (l'ancienne copie de Laser2DModifier) et 1 erreur de topologie « MSI (192.168.1.96) Server does not have project loaded », qui vient de la machine.
- T2 : il ne reste que l'erreur de topologie. Aucune ligne « Missing … ».
- T3 : dans l'instance « Laser 1 », Laser Output = « Laser Output 1 » et Line Field = « Line Field ». La brique voit 1 à 3 lignes LED (le rectangle tourne), le Line Field du projet reçoit 1 à 3 polylignes. Copie maître : pointeurs vides, 0 ligne, aucune erreur.
- T4 : aucune erreur.
- T5 : Human Pose (CPU) trouve 3 personnes, environ 18 détections par seconde, 52 ms en médiane. Le Line Field reçoit 16 polylignes : 1 de la LED, 15 des squelettes.
- T6 : aucune erreur. Le Line Field reçoit la ligne du rectangle (1 polyligne, 9 points), « UserColorAndMask » décochée.
- Laser Output : 0 point projeté partout, normal sans DAC.

## 9. Les noms (mes propositions, tu peux tout renommer)

| Quoi | Nom proposé |
|---|---|
| Le fichier de la brique | `2026/Laser/LaserBrique.compo` (calque racine « LaserBrique ») |
| Les entrées | Actif, Source LED, Source Pose, Laser Output, Line Field, Voir les lignes, Points ou lignes, Masque alpha |
| Les entrées d'image | Image LED, Video Pose |
| Dans la brique | calque « Laser », « Compo Laser », sources « LED » et « Pose », renderers « Lignes LED / Laser LED / Line Field LED » et « Lignes Pose / Laser Pose / Line Field Pose » |
| Dans le projet | « Laser Output 1 », « Laser Output 2 »… (un par DAC), « Line Field », calques « Laser 1 », « Laser 2 »… (un par laser), éléments partagés « LED » et « Pose » |
| Le 2ᵉ projet de test | `Tests/LaserPoseTest.project` |

Les noms des entrées sont sans accent (« Video Pose »), comme « Numero » dans la brique MIDI : ce sont des noms que le projet retrouve tels quels.
