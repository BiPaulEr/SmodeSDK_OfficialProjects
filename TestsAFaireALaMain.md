# Tests à faire à la main — en suspens au 22/12/2026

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
- [ ] **Dimmer master manuel = Grand Master (Master 2.1) sur le fader 208.** Assign, touche de l'exécuteur 208, Object, Master, groupe Grand, « Master ». (En ligne de commande, `Assign Master 2.1 At Page 1.208` devrait marcher, mais le manuel ne donne pas cet exemple.) Vérifie : Grand Master à 0 = noir total, plancher compris ; à 100 % = rien ne change.
- [ ] **Bouton « Speed by state »** (barre du haut de l'Ordonnanceur, éteint par défaut). Allumé, Speed1 (1.210) reçoit le tempo de l'état : ×1 au pic, ×½ en AMBIANCE, BUILD et BREAK, ×¼ en INTRO et SILENCE. Va sur AMBIANCE puis PEAK dans l'onglet Direct : le cercle doit doubler de vitesse.
- [ ] (Plus tard, si un effet doit avoir sa propre vitesse) Les effets suivent la bonne vitesse : Speed3 (¼) en calme, Speed2 (½) en ambiance, Speed1 (tempo entier) au pic. La Sequence 1 entière suit Speed1 (réglage de la séquence), mais chaque effet peut aussi être lié à un autre speed master, cue par cue : dans le programmeur, page de layers « Phaser », layer « SpeedMaster ». Essai sur une seule cue d'abord (2.1 → Speed2), puis bouge le fader 211 : le cercle de la cue 2.1 doit changer de vitesse.

### 3. StreamDiffusionBridge dans Smode

- [ ] Le générateur StreamDiffusion démarre le serveur Python (port 4191), l'image sort et suit l'entrée.
- [ ] Après ça, on fusionne les branches `feature/streamdiffusion-bridge` et `feature/e2e-tests` du dépôt des plugins.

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

- [ ] Subkultur : le laser passe par `2026/Laser/LaserBrique.compo`, « Laser Output 1 » sur le DAC « LAser ».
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

## Les tests automatiques, et où ils sont

| Dépôt | Où | Comment les lancer |
|---|---|---|
| OrdonnanceurBridge | `tests/` (branche main) | `python -m pytest` |
| OscSoftware | `test_orchestrator_reports.py`, `e2e_udp.py`, `startup_check.py` | voir le README du dépôt |
| Plugins Smode | `tests/SmodeProjectTest.ps1`, et `<plugin>/tests/` pour chaque plugin (branche `feature/e2e-tests`) | `tests/SmodeProjectTest.ps1` ; un seul Smode à la fois |
| GrandMa3Project | `tests/` (branche main) | `tests/README.md` : pilote grandMA3 onPC sur ce PC, sans session réseau |
