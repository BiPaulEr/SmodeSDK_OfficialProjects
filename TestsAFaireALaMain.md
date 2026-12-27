# Tests à faire à la main — en suspens au 24/12/2026

Ces tests demandent du matériel, de la vraie musique ou la vraie console. Ils ne peuvent pas tourner sur ce PC aujourd'hui. Quand un test est fait, coche-le et note la date. Si quelque chose ne va pas, note ce que tu as vu : on corrige à partir de ça.

Les tests automatiques, eux, sont dans chaque dépôt (voir en bas).

## Ce soir

### 1. grandMA sur la machine 192.168.1.199 : l'Ordonnanceur pilote la console

- [ ] **Adresse OSC de la console.** Menu → In & Out → OSC : la ligne OSC (port 8000, Receive et Receive Command à Yes) doit écouter sur la carte réseau qui reçoit l'Ordonnanceur. Sur le PC de test, l'interface affichait 0.0, parce que la préférence vise 10.0.0.0/8.
- [ ] **Les commandes arrivent.** Lance l'Ordonnanceur (son main à jour : exécuteur 202 par défaut, Speed2 et Speed3) par un double-clic, puis regarde la ligne de commande de grandMA :
  - `run_console.bat` pour la console 192.168.1.199:8000 ;
  - `run.bat` pour grandMA3 onPC sur ton PC (127.0.0.1:8000).

| L'Ordonnanceur envoie | Ce que tu dois voir |
|---|---|
| `Goto Cue x.y Fade f Page 1 Executor 202` à chaque changement d'état | La Sequence 1 change de cue |
| `FaderMaster Page 1.209 At <énergie>` | Le fader DIMMER (1.209) bouge avec l'énergie |
| `FaderMaster Page 1.210 At BPM <bpm>` | Speed1 prend le tempo |
| `Master 3.2 At BPM <bpm÷2>` et `Master 3.3 At BPM <bpm÷4>` | Speed2 à la moitié, Speed3 au quart |

- [ ] **L'onglet Direct** (ton onglet du 26/09) marche toujours après la fusion avec mes changements.

### 2. Tes cues, après modification

- [ ] Énergie à 0 : les WASH restent visibles, à 30 % minimum, dans chaque état.
- [ ] Le niveau de dimmer d'une cue de la Sequence 1 et le fader DIMMER (Sequence 12 sur 1.209) se combinent : la valeur la plus haute gagne. ⚠️ Dans le show, les 2 séquences sont en priorité **LTP** (lu dans l'export du 22/12). Pour que la plus haute gagne, mets **Priority = HTP** sur les Sequences 1 et 12 (réglages de la séquence), puis vérifie : énergie à 0, les WASH restent à 30 %.
- [ ] **Le fader 202 (Séquence 1) est à 100 %.** Dans le show sauvegardé le 22/12, il est à 0 % : la Séquence 1 envoie bien ses couleurs et ses mouvements, mais son dimmer est multiplié par 0. Toute la lumière vient alors du fader DIMMER, et l'énergie à 0 donne le noir, même en HTP. Monte 202 à 100 %, laisse-le là (Auto Stop est actif : 202 ramené à 0 éteint la Séquence 1), puis sauvegarde le show.
- [ ] **Dimmer master manuel = Grand Master (Master 2.1) sur le fader 208.** Assign, touche de l'exécuteur 208, Object, Master, groupe Grand, « Master ». (En ligne de commande : `Assign Master 2.1 At Page 1.208`, la forme du manuel grandMA3.) Vérifie : Grand Master à 0 = noir total, plancher compris ; à 100 % = rien ne change.
- [ ] **Bouton « Speed by state »** (barre du haut de l'Ordonnanceur, éteint par défaut). Allumé, Speed1 (1.210) reçoit le tempo de l'état : ×1 au pic, ×½ en AMBIANCE, BUILD et BREAK, ×¼ en INTRO et SILENCE. Va sur AMBIANCE puis PEAK dans l'onglet Direct : le cercle doit doubler de vitesse.
- [ ] (Plus tard, si un effet doit avoir sa propre vitesse) Les effets suivent la bonne vitesse : Speed3 (¼) en calme, Speed2 (½) en ambiance, Speed1 (tempo entier) au pic. La Sequence 1 entière suit Speed1 (réglage de la séquence), mais chaque effet peut aussi être lié à un autre speed master, cue par cue : dans le programmeur, page de layers « Phaser », layer « SpeedMaster ». Essai sur une seule cue d'abord (2.1 → Speed2), puis bouge le fader 211 : le cercle de la cue 2.1 doit changer de vitesse.

### 3. StreamDiffusionBridge dans Smode

- [x] Le générateur StreamDiffusion démarre le serveur Python (port 4191), l'image sort et suit l'entrée (27/12, avec Acceleration = None : TensorRT donne une image floue qui ignore le prompt).
- [x] **Format** (sous Seed) : Landscape 16:9, Portrait 9:16, Like the Video Source. L'image garde le nombre de pixels de 512 × 512 (16:9 = 680 × 384), elle reste nette et suit le prompt. Changer de format relance le serveur (20 à 30 s). (28/12)
- [x] **Framing** : Fill recadre le centre de la webcam, Whole la montre entière avec des bandes noires. (28/12)
- [x] **Flip Input / Flip Output** agissent tout de suite, sans relancer le serveur. (28/12)
- [x] `SDBridgeTest.project` s'ouvre en Acceleration = None (28/12) : le fichier n'écrit pas l'accélération, il prend donc la nouvelle valeur par défaut.
- [x] Fusion dans `master` du dépôt des plugins (28/12, commit 5627b62 : StreamDiffusionBridge, Depth Zones, tests e2e, builds uniformes).

## Plus tard : il faut du matériel

### 4. Vraie musique

L'entrée audio de Smode est muette sur ce PC : l'énergie reste à 0, et aubio invente un tempo vers 123 BPM.

- [ ] Envoie une vraie musique dans l'entrée audio de Smode. L'énergie (AubioEnergy) bouge, et le BPM suit la musique.
- [ ] `/audio/energy`, `/audio/bpm` et `/audio/section_change` arrivent dans l'Ordonnanceur, et ses états changent avec la musique.
- [ ] `/audio/energy` vient maintenant du 2e AubioEnergy, « Energy Ordonnanceur », en mode smooth. Les visuels gardent l'énergie rapide (ultra pulse). Le fader DIMMER (1.209) doit bouger plus calmement que les visuels. Pour régler, 2 endroits :
  - dans Smode, le paramètre exposé « Energy Ordonnanceur Mode » (0 à 0,25 = smooth, 0,25 à 0,5 = uv meter) ;
  - dans l'Ordonnanceur, le champ « ENERGY SMOOTHING τ (S) », pour un lissage en plus.
- [ ] Plus tard, avec un morceau de référence plus simple : est-ce qu'on voit le bon état au bon moment ?

### 5. Laser avec le vrai DAC

- [ ] Subkultur : le laser passe par `2027/Laser/LaserBrique.compo`, « Laser Output 1 » sur le DAC « LAser ».
- [ ] Une sortie vidéo active est nécessaire, sinon la content map du laser n'est pas rendue et le laser reste noir.
- [ ] On Air, calibration, et les effets Line sur le vrai faisceau.

### 6. Contrôleurs MIDI (Pocket, MidiMix)

- [ ] Brique MIDI : le potard Menu choisit l'orchestrateur, et seul celui dont le Numéro correspond bouge.
- [ ] OscSoftware : `Activation` passe à « active » sur l'orchestrateur sélectionné.
- [ ] CC22 (Bank Selector), et les boutons CDP / CS / CBT en manuel.
- [ ] L'interrupteur Parameters / Manual (en construction) : en Manual, plus aucun déclenchement automatique, mais les boutons marchent.

### 7. LED et autres PC

- [ ] Après la création du device Art-Net « LEDs » : les Cubes s'allument.
- [ ] OscSoftware sur les autres PC : régénérer les fichiers `*Ui.py`, puis vérifier les onglets.
- [ ] Le miroir web d'OscSoftware sur téléphone, si tu t'en sers : il faut ouvrir le port 8765 du pare-feu.

### 8. Depth Zones (plugin VideoToGeometry, branche `feature/energy-band-grandma-log`)

Projet prêt : `Tests/DepthZonesTest.project`. Une seule **Depth Estimation**, dans un `SharedElement` à la racine, lit la caméra. Quatre quarts d'écran la référencent : la profondeur, puis la caméra inversée sur le fond, sur le milieu et sur le devant (un masque **Depth Zones** par zone, son niveau à 100 %). Un masque = un effet : pour trois effets, trois masques, qui référencent tous la même Depth Estimation. Mode d'emploi : `VideoToGeometry/README.md` du dépôt des plugins.

- [x] Les zones marchent avec la caméra chez toi (27/12, DirectML, 16 profondeurs/s, 55 ms par image).

- [ ] **Caméra en direct sur le public, le DJ et la scène.** Dans la profondeur, ce qui est près de la caméra est blanc, le fond est noir. Avec **Front Level** à 100 %, seul ce qui est proche est modifié ; avec **Middle Level**, le milieu ; avec **Back Level**, le fond. Quand quelqu'un s'approche de la caméra, les zones glissent doucement, sans sauter d'un coup.
- [ ] **Flashs sur la vraie musique.** Relie `AubioBands` : **Grave detected** → **Back Flash**, **Medium detected** → **Middle Flash**, **Aigu detected** → **Front Flash**. Chaque coup allume sa zone, qui retombe en **Decay** (300 ms par défaut). Aucune zone ne reste allumée entre les coups.
- [ ] **Balayages dans les deux sens.** **Mode** = Sweep, relie un trigger à **Sweep**. En **Back to front**, la bande part du fond, traverse et sort par l'avant en **Sweep Duration** (1 s par défaut), puis le masque est vide. En **Front to back**, l'inverse. Un nouveau coup pendant un passage le relance depuis le début.
- [ ] **Le contenu de l'écran comme source.** **Video Source** = une Reference vers le contenu des LED. La profondeur suit l'image affichée : pas de noir, pas de plantage.
- [ ] **Changement de caméra 16:9 → 4:3 en direct.** Pendant que ça tourne, change de caméra (ou de résolution). L'image de profondeur prend les nouvelles proportions, Smode ne plante pas, et les zones se recalent en une ou deux secondes.
- [ ] **10 minutes d'endurance sur DirectML.** **Engine** = GPU, **Active Engine** affiche DirectML. Laisse tourner 10 minutes avec la caméra et la musique. Smode ne gèle pas, l'écran ne passe pas au noir, **Depth / s** reste stable (environ 40 sur le PC de test) et **Inference Time** ne monte pas ; les zones ne sautent pas. En cas de gel, note l'heure et garde les logs (`%APPDATA%\Smode SDK\logs`).
- [ ] **Sans source.** Dans l'arbre, supprime la **Depth Source** d'un masque : il affiche « Missing depth source », le modificateur n'a plus d'effet, et Smode ne plante pas.
- [ ] **Objectif masqué ou noir complet.** Cache l'objectif de la caméra (ou passe la salle au noir). Note ce que deviennent les zones : une image presque uniforme peut être étirée en zones arbitraires (point connu, pas encore corrigé).
- [ ] (Si tu utilises plusieurs masques) **Une seule inférence.** Le Depth Estimation dans un `SharedElement`, et dans chaque masque une `ReferenceTextureGenerator` vers lui avec **Shared** = true. **Depth / s** et **Inference Time** ne changent pas quand tu ajoutes un masque. Avec **Shared** = false, note si **Inference Time** monte : ce serait une deuxième inférence qui partage le GPU.

## Les tests automatiques, et où ils sont

| Dépôt | Où | Comment les lancer |
|---|---|---|
| OrdonnanceurBridge | `tests/` (branche main) | `python -m pytest` |
| OscSoftware | `test_orchestrator_reports.py`, `e2e_udp.py`, `startup_check.py` | voir le README du dépôt |
| Plugins Smode | `tests/SmodeProjectTest.ps1`, et `<plugin>/tests/` pour chaque plugin (branche `feature/e2e-tests`) | `tests/SmodeProjectTest.ps1` ; un seul Smode à la fois |
| GrandMa3Project | `tests/` (branche main) | `tests/README.md` : pilote grandMA3 onPC sur ce PC, sans session réseau |
