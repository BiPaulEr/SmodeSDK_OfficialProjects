# Tests à faire à la main — liste complète au 31/12/2026

Tout ce qui reste à tester ou à faire de ta main, regroupé par endroit. Coche chaque ligne et note la date. Si quelque chose ne va pas, note ce que tu vois et l'heure : les logs de Smode sont dans `%APPDATA%\Smode SDK\logs`.

À savoir partout :
- « Could not find device X » dans Smode n'est jamais une panne : les devices changent selon la machine et le spectacle.
- Une seule instance de Smode à la fois.
- Une sortie vidéo active est nécessaire pour qu'une content map soit rendue (le laser en dépend).

Résumé par lieu :

| Où | Sections |
|---|---|
| Chez toi, PC Smode seul | A (Depth Zones), B (projets à réenregistrer), K (réponses) |
| Machine 192.168.1.199 (Ordonnanceur + grandMA3) | C (console), D (cues) |
| Show complet, avec la musique | E (musique), F (Ordonnanceur en vrai), J (Depth Zones au show) |
| Avec le matériel | G (laser), H (MIDI), I (LED et autres PC) |

---

## A. Depth Zones, chez toi (caméra du PC)

A1 à A12 validés le 28/12, avant le changement du jour : les Flash et Decay sont retirés, et le Sweep est maintenant une position 0-100 % (A13 à A15, à tester après la nouvelle DLL).

Projet : `Tests/DepthZonesTest.project` (positions corrigées par toi le 28/12). En haut à gauche, la profondeur. En haut à droite, la caméra inversée sur le devant. En bas à gauche, sur le fond. En bas à droite, sur le milieu. Une seule **Depth Estimation**, dans l'outil « Depth Estimation (shared) » à la racine, sert aux trois masques.

- [x] **A1. Le projet s'affiche.** Les 4 quarts sont visibles. Le quart « profondeur » est gris : proche = blanc, loin = noir. (28/12)
- [x] **A2. Une seule inférence.** Sélectionne « Depth Estimation (shared) » : **Depth / s** et **Inference Time** ont les mêmes valeurs qu'avec un seul masque (environ 16/s et 55 ms chez toi le 27/12). (28/12)
- [x] **A3. Chaque zone au bon endroit.** Approche ta main de la caméra : elle s'inverse dans le quart « devant », pas dans les autres. Recule : tu passes dans « milieu », puis le mur est dans « fond ». (28/12)
- [x] **A4. Pas de saut.** Quand tu avances ou recules lentement, les zones glissent doucement, sans clignoter. (28/12)
- [x] **A5. Flash (retiré depuis).** Dans un masque, remets son Level à 0, puis clique sur son **Flash** (Back, Middle ou Front Flash) : la zone s'allume à 100 % et s'éteint en **Decay** (300 ms par défaut). (28/12)
- [x] **A6. Balayage fond → avant (ancien trigger).** Dans un masque : **Mode** = Sweep, **Direction** = Back to front, puis clique sur **Sweep**. Une bande part du fond, traverse et sort par l'avant en **Sweep Duration** (1 s), puis le masque est vide. (28/12)
- [x] **A7. Balayage avant → fond (ancien trigger).** Pareil avec **Direction** = Front to back. Un nouveau clic pendant un passage le relance depuis le début. (28/12)
- [x] **A8. Sans source.** Supprime la **Depth Source** d'un masque dans l'arbre : il affiche « Missing depth source », son quart n'est plus inversé, Smode ne plante pas. (Annule ensuite avec Ctrl+Z, ou ne sauvegarde pas.) (28/12)
- [x] **A9. Changement de caméra en direct.** Pendant que ça tourne, change la résolution ou les proportions de la caméra (16:9 → 4:3). La profondeur prend les nouvelles proportions, Smode ne plante pas, les zones se recalent en une ou deux secondes. (28/12)
- [x] **A10. Objectif caché.** Mets la main sur l'objectif, ou éteins la lumière. Note ce que font les zones : une image presque uniforme peut être découpée en zones au hasard (point connu, pas encore corrigé). (28/12)
- [x] **A11. 10 minutes d'endurance.** Laisse tourner 10 minutes (**Engine** = GPU, **Active Engine** = DirectML). Pas de gel, pas d'écran noir, **Depth / s** stable, **Inference Time** qui ne monte pas. En cas de gel : note l'heure, garde les logs. (28/12)
- [x] **A12. L'écran comme source.** Dans « Depth Estimation (shared) », remplace la **Video Source** par une Reference vers une vidéo ou une compo. La profondeur suit l'image : pas de noir, pas de plantage. (Ne sauvegarde pas ce changement.) (28/12)
- [x] **A13. Sweep Position à la main.** Dans un masque : **Mode** = Sweep, puis fais glisser **Sweep Position** de 0 à 100 %. À 0 % et à 100 %, rien n'est inversé ; entre les deux, la bande traverse du fond vers l'avant (**Direction** = Back to front), ou l'inverse. (30/12)
- [x] **A14. Sweep calé sur le tempo.** Relie **Sweep Position** à **Grave phase** (ou **Beat phase**) d'`AubioBands` : la bande traverse une fois par cycle, sans saut visible quand la rampe repart de 0. (30/12)
- [x] **A15. Plus de Flash.** Les masques n'ont plus Back/Middle/Front Flash ni Decay, ni Sweep Duration ; ton projet de test s'ouvre sans « Unknown variable ». (30/12)

## B. Projets à ouvrir et réenregistrer dans Smode (chez toi)

- [x] **B1. Subkultur en R15.** Ouvre `Subkultur.project`, sauvegarde-le une fois. Ça efface les 3 lignes de Topology au format R14 (la seule erreur qui reste dans son test). (28/12)
- [x] **B2. Tempo de MainReferenceProject.** Ouvre `MainReferenceProject`, retape le tempo manuel à **94** (il est à 156), sauvegarde. (28/12)
- [x] **B3. GrandmaTest et TEST2 en R15.** Ouvre `Tests/GrandmaTest.project` puis `2026/GrandMa/TEST2.project`, sauvegarde chacun une fois. (28/12)
- [x] **B4. Regarder le projet modèle une fois.** Ouvre `2027/ProjetModele.project`. Les 2 orchestrateurs allumés (« Led 16x40 - Numero 2 » et « 2D Modifier - Numero 3 ») tournent, l'audio est allumé (« Actif » coché), aucune erreur sauf les devices absents. (28/12)
- [ ] **B5. La sortie vidéo du projet modèle sur une vraie sortie.** Avec un écran ou un projecteur branché, la sortie fait 4096 × 2160 et « Main » est en haut à gauche.

## C. Console grandMA3 (machine 192.168.1.199) : l'Ordonnanceur pilote la console

30/12 : déjà vu marcher sur la console avant (l'Ordonnanceur envoie ses commandes, Master BPM ÷ 2 compris). Adresse de la console : 192.168.1.199 (confirmé le 30/12, le « .104 » était une erreur de dictée).

Sur la machine 192.168.1.199 tournent l'Ordonnanceur et grandMA3. L'Ordonnanceur écoute Smode sur le port 9000 et envoie ses commandes à grandMA3 sur le port 8000.

- [ ] **C1. Adresse OSC de grandMA3.** Menu → In & Out → OSC : la ligne OSC (port 8000, Receive et Receive Command à Yes) écoute sur la carte réseau 192.168.1.x. Si l'interface affiche 0.0, choisis la bonne carte (la préférence visait 10.0.0.0/8 sur le PC de test).
- [ ] **C2. Lancer l'Ordonnanceur.** Double-clic sur `OrdonnanceurBridge\run_console.bat` (il envoie à 192.168.1.199:8000). La fenêtre s'ouvre sans erreur.
- [ ] **C3. Les commandes arrivent.** Dans l'onglet Direct, change d'état, puis regarde la ligne de commande de grandMA3 :

| L'Ordonnanceur envoie | Ce que tu dois voir |
|---|---|
| `Goto Cue x.y Fade f Page 1 Executor 202` à chaque changement d'état | La Sequence 1 change de cue |
| `FaderMaster Page 1.209 At <énergie>` | Le fader DIMMER (1.209) bouge avec l'énergie |
| `FaderMaster Page 1.210 At BPM <bpm>` | Speed1 prend le tempo |
| `Master 3.2 At BPM <bpm÷2>` et `Master 3.3 At BPM <bpm÷4>` | Speed2 à la moitié, Speed3 au quart |

- [ ] **C4. L'onglet Direct** (ton onglet du 26/09) marche toujours : chaque bouton d'état envoie sa cue.
- [ ] **C5. « Speed by state ».** Allume le bouton dans la barre du haut. Speed1 (1.210) reçoit le tempo de l'état : ×1 en PEAK, ×½ en AMBIANCE, BUILD et BREAK, ×¼ en INTRO et SILENCE. Passe d'AMBIANCE à PEAK dans l'onglet Direct : le cercle double de vitesse.

## D. Tes cues grandMA3 (sur la console, c'est toi qui les modifies)

30/12 : à finir côté grandMA3 quand tu as la console, éventuellement ensemble.

- [ ] **D1. Priorité HTP.** Dans les réglages des Sequences 1 et 12, mets **Priority = HTP** (elles sont en LTP dans l'export du 22/12).
- [ ] **D2. Fader 202 à 100 %.** Monte l'exécuteur 202 (Sequence 1) à 100 % et laisse-le là (Auto Stop : 202 à 0 éteint la Sequence 1). Sauvegarde le show.
- [ ] **D3. Plancher des WASH.** Dans chaque cue de la Sequence 1, un dimmer WASH et LYRE à 30 % minimum.
- [ ] **D4. Énergie à 0.** Dans l'onglet Direct, mets l'énergie à 0 : les WASH restent visibles à 30 % dans chaque état, la plus haute valeur gagne entre la cue et le fader DIMMER (1.209).
- [ ] **D5. Grand Master sur le fader 208.** `Assign Master 2.1 At Page 1.208`. Grand Master à 0 = noir total, plancher compris ; à 100 % = rien ne change.
- [ ] **D6. (Plus tard) Une vitesse par effet.** Dans le programmeur, page de layers « Phaser », layer « SpeedMaster » : lie la cue 2.1 à Speed2, puis bouge le fader 211 : le cercle de la cue 2.1 change de vitesse. Si ça marche : Speed3 en calme, Speed2 en ambiance, Speed1 au pic.

## E. Vraie musique dans Smode (show, `Subkultur.project`)

L'entrée audio de Smode est « System Virtual Line (MSI Sound Tune) » sur ce PC. Au show, choisis la carte son qui reçoit la table du DJ. Smode envoie `/audio/energy`, `/audio/bpm` et `/audio/section_change` par le device « OscGrandMa » vers 192.168.1.199:9000.

- [x] **E1. Le son arrive.** Lance un vrai morceau. Dans l'arbre, le device **« Aubio Analyzer »** bouge au rythme. S'il reste à 0, le son n'arrive pas : vérifie l'entrée audio de Smode avant la suite. (30/12)
- [ ] **E1b. L'entrée est en « Windows Audio », pas en « DirectSound ».** Dans les préférences de Smode, entrée audio, choisis la même carte dans la liste « Windows Audio ». Mesuré le 31/12 sur ce PC : en DirectSound, 16 % des morceaux de 10 ms arrivent en double et d'autres sont perdus, ce qui fausse les états. À refaire sur chaque PC et chaque carte son.
- [ ] **E1c. L'entrée audio n'est pas coupée (mute).** Coupée, Smode reste en « silence » et l'énergie ne bouge plus, même si le reste est bon. Trouvée coupée sur ce PC le 31/12.
- [x] **E2. L'énergie suit le morceau.** Les valeurs Energy montent sur les passages forts, descendent sur les calmes. (30/12)
- [x] **E3. Le BPM est juste.** Compare avec le BPM du DJ. Bloqué vers 123 = aubio n'entend rien (retour à E1). (30/12)
- [x] **E4. L'OSC part.** « GrandMaOSCSenderEnergy » change en continu ; « GrandMaOSCSenderBPM » suit le BPM. (30/12)
- [x] **E5. Les bandes.** Dans « Aubio Bands », **Grave / Medium / Aigu detected** clignotent sur les coups de grosse caisse, de caisse claire et de charleston. (30/12)
- [x] **E6. Les visuels réagissent.** Les orchestrateurs (2D Modifier, Led 16x40) changent d'effet au rythme ; la vitesse suit le BPM. (30/12)

## F. L'Ordonnanceur en vrai, avec la musique (show)

31/12 : la nouvelle analyse est dans Smode. L'Ordonnanceur ne calcule plus l'état, il suit celui d'« Aubio Structure ». Pour ces tests : `2027/ProjetModele.project`, le plugin AubioAnalyzer reconstruit sur ce PC, et la nouvelle version de l'Ordonnanceur. Chez toi, tout tient sur un seul PC : le projet envoie vers 127.0.0.1:9000. La première minute de musique après le lancement de Smode, le programme apprend le niveau de l'entrée : juge les états après.

- [ ] **F1. Réception.** Sur 192.168.1.199, dans l'Ordonnanceur, passe la source sur **« Source: Input »** : le bouton affiche **« (receiving) »**, en vert. En rouge « (no OSC in) » : vérifie le réseau 192.168.1.x et que le pare-feu de .199 laisse entrer l'UDP 9000.
- [ ] **F2. Courbe et BPM.** La courbe d'énergie suit la musique, le BPM affiché est celui du morceau.
- [ ] **F3. Les états suivent la musique.** Dans le groupe Audio, clique sur « Aubio Structure » : **State name** dit intro au début du morceau, ambiance au calme, build quand ça grimpe, peak quand le kick et la basse sont à fond. L'Ordonnanceur affiche le même état, 2 mesures au minimum. Il manquera des montées : note lesquelles.
- [ ] **F3a. Le pic, c'est le max.** Dans « Aubio Structure », **Peak from** est à 90 % et **Build from** à 65 %. Sur un morceau qui retombe puis revient moins fort (Track level vers 80 %), l'état dit build ; au vrai maximum, peak. Trop peu de pics : descends Peak from vers 85 %. Trop de montées dans les moments calmes : monte Build from vers 80 %. À 0, chaque réglage est éteint : comme avant.
- [ ] **F3b. Le pic trop long.** Sur un pic de plus de 16 mesures (32 s à 120 BPM), les lumières passent en BREAK, puis reprennent. C'est l'Ordonnanceur qui le décide : Smode affiche toujours peak.
- [ ] **F3c. La vidéo sur les nouveaux changements.** Dans ProjetModele, c'est branché (lien « Video change of Aubio Structure -> 4 orchestrators », **Video sensitivity** sur High). Trop de changements : Normal ou Low.
- [ ] **F3d. Entre deux morceaux.** Laisse 10 s de silence, puis lance un morceau très différent : silence, puis intro, et les pics du nouveau morceau sont vus même s'il a moins de basse.
- [ ] **F3e. Les 3 courbes dans OscSoftware.** Onglet Energy, ligne « Video changes » : **Force**, **Rhythm** et **Notes** montent quand la musique change. Au-dessus de 100 %, un changement vidéo part, avec une épingle de la couleur de la cause. La ligne n'apparaît que si le projet les envoie (ProjetModele).
- [ ] **F3f. L'énergie « track » pour la vidéo.** Il faut le plugin AubioAnalyzer du 02/01. Tourne le **CC 28** du MidiMix tout en bas (0 à 10 %) : OscSoftware, onglet Energy, affiche **track** dans une pastille crème à côté de Visual energy. L'énergie monte et descend avec le morceau, sans battre à chaque coup. Un peu plus haut : smooth, comme avant.
- [ ] **F3g. L'énergie « track » par bande.** Dans « Aubio Bands », mets **Energy mode** sous 10 % (à la main, aucun bouton MIDI n'y est relié) : les 3 cartes Low, Mid, High affichent **track**. Coupe les basses sur la table : seule Low descend, en 3 s environ. Les coups (hits) ne changent pas.
- [ ] **F3h. Choisir les courbes dans OscSoftware.** Onglet Energy : clique sur un nom à gauche du graphique (Track, Low, Force…), la courbe s'éteint ; reclique, elle revient avec son passé. Le bouton « In chart » d'une bande fait la même chose. Ferme et relance : tes choix sont gardés.
- [ ] **F4. Le fader DIMMER est plus calme que les visuels.** Sinon, deux réglages : dans Smode, le paramètre exposé **« Energy Ordonnanceur Mode »** (0 à 0,10 = track, 0,10 à 0,25 = lissé, 0,25 à 0,5 = vu-mètre) ; dans l'Ordonnanceur, **« ENERGY SMOOTHING τ (S) »** (plus grand = plus lent).
- [ ] **F5. (Plus tard)** Sur un morceau de référence que tu connais, note quand arrive chaque état et compare avec sa structure.

## G. Laser avec le vrai DAC (`Subkultur.project`)

- [ ] **G1. Le DAC est trouvé.** DAC Ether Dream allumé sur le réseau. Dans la Stage, l'outil **« Laser Output 1 »** vise le device **« LAser »** : son statut est OK, pas d'erreur.
- [ ] **G2. La sortie vidéo est active.** « MainVideoOutput » est allumée. Sans elle, la content map du laser n'est pas rendue et le laser reste noir.
- [ ] **G3. On Air.** Passe le laser On Air : le faisceau dessine le contenu de « Main » (aujourd'hui les LED).
- [ ] **G4. Calibration.** Avec « Laser Projector » (le modèle optique du laser), cale l'image du laser sur la surface « MainSurface » (2,70 × 1,52 m).
- [ ] **G5. Les effets Line.** Sur le vrai faisceau, essaie Line Color, Line Distort, Line Light, Line Stylize, Line Trail : **Strength** de 0 à 2, **Invert** change le sens. Pas de coupure du GPU (écran noir de quelques secondes).
- [ ] **G6. Coupure propre.** Quitte On Air : le laser s'éteint tout de suite.

## H. Contrôleurs MIDI : Pocket et MidiMix (`2027/ProjetModele.project`)

Le potard Menu est le **CC 11 de la Pocket** (device « Pocket Control ») : 5 zones, Menu 1 à 5. Seul l'orchestrateur dont le Numero = Menu écoute la Pocket et le MidiMix. Dans le projet modèle : « Led 16x40 » = Numero 2, « 2D Modifier » = Numero 3 (allumés) ; les versions « Bands » (1 et 4) sont éteintes.

- [ ] **H1. Les devices sont là.** « Pocket Control » et le MidiMix apparaissent dans les devices de Smode, sans erreur.
- [ ] **H2. Le Menu choisit.** Tourne le CC 11 jusqu'à Menu 2, puis bouge les CC 6 / 7 / 8 (probas CDP / CS / CBT) : seule la Led bouge. Menu 3 : seul le 2D Modifier bouge. Les autres gardent leurs valeurs.
- [ ] **H3. OscSoftware suit.** Lance OscSoftware : l'onglet de l'orchestrateur choisi affiche **Activation = « active »**, les autres non.
- [ ] **H4. Les boutons.** Sur l'orchestrateur choisi : CC 26 CDP, 27 CS, 28 CBT, 29 Invert, 30 Shape, 31 Rep déclenchent chacun leur effet.
- [ ] **H5. Bank Selector.** Le CC 22 change de banque, de 0 à 1, sur l'orchestrateur choisi.
- [ ] **H6. Le MidiMix passe aussi par le Menu.** CC 56 (Aux 1), 58, 59, 60 (Aux 2 à 4) n'agissent que sur l'orchestrateur choisi.
- [ ] **H7. Manual Mode.** Coche **« Manual Mode »** dans les paramètres d'un orchestrateur : plus aucun déclenchement automatique avec la musique, mais les boutons H4 marchent. OscSoftware affiche « Manual ». Décoche : tout repart.
- [ ] **H8. Compteur Invert (non vérifié).** Déclenche Invert avec le bouton CC 29 : le compteur Invert du rapport dans OscSoftware augmente.

## I. LED et autres PC

30/12 : mis de côté pour l'instant (trop lourd à faire maintenant).

- [ ] **I1. Créer le device « LEDs ».** Dans les devices de Smode, crée un device Art-Net nommé exactement **« LEDs »**, vers le node Art-Net des Cubes.
- [ ] **I2. Les Cubes s'allument.** Dans la Stage, groupe « Cubes » : « Send Through DMX » sur « LEDs », coché. Cube1 (univers 0) et Cube2 (univers 5) s'allument et suivent l'image « Cube ».
- [ ] **I3. L'erreur disparaît.** « Could not find device LEDs » n'apparaît plus dans le log.
- [ ] **I4. OscSoftware sur les autres PC.** Mets à jour le dépôt, lance `auto_pyuic5.bat` (régénère les `*Ui.py`), puis `run.bat`. Les onglets apparaissent au premier rapport reçu, avec leurs couleurs par famille de valeurs.
- [ ] **I5. (Si tu t'en sers) Le miroir web sur téléphone.** Lance `run_web.bat`, ouvre le port **8765** dans le pare-feu de ce PC, puis ouvre la page depuis le téléphone.

## J. Depth Zones au show

- [ ] **J1. Caméra sur le public, le DJ et la scène.** Avec **Front Level** à 100 %, seul ce qui est proche de la caméra change ; **Middle Level**, le milieu ; **Back Level**, le fond.
- [ ] **J2. Les zones sur la musique.** Relie `AubioBands` : **Grave pulse** → **Back Level**, **Medium pulse** → **Middle Level**, **Aigu pulse** → **Front Level**. Chaque zone respire avec sa bande ; aucune ne reste allumée dans les silences.
- [ ] **J3. Balayages calés sur la musique.** Un masque par effet, chacun avec sa **Sweep Position** reliée à sa propre rampe (**Grave phase**, **Aigu phase**, **Beat phase** ou **Bar phase**) : chaque bande traverse la salle à son rythme.
- [ ] **J4. L'écran LED comme source.** **Video Source** = une Reference vers le contenu des LED : la profondeur suit l'image affichée.

## K. Réponses que j'attends de toi

- [x] **K1. Manual Mode** : une case à cocher te va ? (Une vraie liste « Parameters | Manual » demande de recompiler un plugin.) **Réponse : on garde la case, plus simple.** (30/12)
- [x] **K2. Activation** : elle peut arriver une image en retard (environ 30 ms) après un changement de Menu. Ça te va ? **Réponse : oui, 30 ms ce n'est rien.** (30/12)
- [x] **K3. Nom du projet de test laser** (`TESTLASER_R15`, aujourd'hui `Tests/LaserTest.project`) : on le garde ? **Réponse : on garde `Tests/LaserTest.project`.** (30/12)
- [x] **K4. Depth Zones, si le GPU tombe** pendant le show : repasser tout seul sur le CPU (plus lent), ou s'arrêter avec une erreur visible ? **Réponse : repasser tout seul sur le CPU.** (30/12) Correction du 30/12 : le repli DirectML -> CPU n'existe qu'avec Engine = Auto, et la Depth Estimation est en GPU par défaut. Fait le 30/12 : Engine = Auto par défaut (plugin VideoToGeometry, 1f16958) ; les projets qui n'avaient pas changé ce réglage passent en Auto.
- [x] **K5. Depth Zones, source par défaut d'un nouveau masque** : une Depth Estimation neuve (aujourd'hui), ou rien, pour obliger à pointer vers la Depth Estimation partagée ? **Réponse : rien.** Un nouveau masque arrive sans Depth Source, à pointer vers la Depth Estimation partagée Fait le 30/12 (plugin VideoToGeometry, 1f16958), test de niveau 1 de Depth Zones passé.

---

## Déjà fait

- 27/12 : StreamDiffusion démarre, l'image sort et suit le prompt (Acceleration = None ; TensorRT donne une image floue).
- 28/12 : StreamDiffusion, Format (16:9, 9:16, comme la source), Framing (Fill, Whole), Flip en direct. `SDBridgeTest.project` s'ouvre en None.
- 27/12 : Depth Zones marche avec la caméra du PC (DirectML, 16 profondeurs/s, 55 ms par image).
- 28/12 : toutes les branches du dépôt des plugins sont fusionnées dans `master` (5627b62).

## Les tests automatiques, et où ils sont

| Dépôt | Où | Comment les lancer |
|---|---|---|
| OrdonnanceurBridge | `tests/` (branche main) | `python -m pytest` |
| OscSoftware | `test_orchestrator_reports.py`, `e2e_udp.py`, `startup_check.py` | voir le README du dépôt |
| Plugins Smode | `tests/SmodeProjectTest.ps1`, et `<plugin>/tests/` pour chaque plugin (branche `master`) | `tests/SmodeProjectTest.ps1` ; un seul Smode à la fois |
| GrandMa3Project | `tests/` (branche main) | `tests/README.md` : pilote grandMA3 onPC sur ce PC, sans session réseau |
