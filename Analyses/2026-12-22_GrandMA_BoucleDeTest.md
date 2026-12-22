# grandMA3 : boucle de test sur ce PC, contenu du show, énergie — 22/12/2026

Audit en lecture seule. Rien n'a été modifié, ni grandMA3, ni Smode, ni OrdonnanceurBridge. **grandMA3 n'a pas été lancé** (section 2). Aucun paquet OSC ou Art-Net n'a été envoyé.

Légende : **[CONSTATÉ]** = lu dans un fichier ou un journal (référence donnée) · **[DÉDUIT]** = raisonnement à partir du code ou de la doc, à vérifier.

---

## 1. Ce qui est installé

| Élément | Où | Statut |
|---|---|---|
| grandMA3 onPC **2.3.2.0** | programmes : `C:\Program Files\MALightingTechnology\gma3_2.3.2\bin\` (`app_system.exe`, `app_gma3.exe`, `app_terminal.exe`, `web_daemon\`) | [CONSTATÉ] désinstallation Windows « grandMA3 onPC 2.3.2.0 » |
| Données de la version | `C:\ProgramData\MALightingTechnology\gma3_2.3.2\` | [CONSTATÉ] |
| Shows | `…\gma3_2.3.2\shared\shows\` (9 shows, dont `AlgamLigthing_Version1.show`) | [CONSTATÉ], conforme à la doc MA [1] |
| Sauvegardes auto | `…\gma3_2.3.2\shared\backups\` (une par sauvegarde) | [CONSTATÉ] |
| Réglages de la station | `…\gma3_2.3.2\onpc\config\` : `interfaces.xml`, `manet_socket.xml`, `station_settings.dat`, `message_center.dat` (+ anciens `config.prev`, `config2`, `config3`) | [CONSTATÉ] |
| Bibliothèque | `C:\ProgramData\MALightingTechnology\gma3_library\` : fixtures (MINIWASH710, MS60, ROXX-FC…), plugin `datapools\plugins\grandma3_export.lua`, liste de l'API Lua `grandMA3_lua_functions.txt` | [CONSTATÉ] |
| MA 3D | **pas installé** (aucun programme ni entrée de désinstallation) | [CONSTATÉ] |
| Lancement | raccourcis : `conhost.exe app_system.exe HOSTTYPE=onPC`, et une variante « Clean Start » avec `CleanStart` en plus | [CONSTATÉ] `Start Menu\Programs\MA Lighting\…` |
| Aucun grandMA3 en cours | pas de processus `app_*`, aucun port 6454/8000/9000/9001 ouvert | [CONSTATÉ] 22/12 |

Le show du dépôt `CompanyLTD\GrandMa3Project\AlgamLigthing_Version1.show` est **identique octet pour octet** à celui de `shared\shows` (SHA-256 `122AA6BF…4307C`). L'en-tête `GMA3 … 02 03 02` correspond bien à la 2.3.2 installée. [CONSTATÉ]

## 2. Pourquoi le spike n'a pas été lancé

Les conditions posées n'étaient pas réunies. Les lancer aurait fait courir un risque réel au show :

1. **Ce PC est sur le réseau 192.168.1.x** : Wi-Fi `192.168.1.96/24`, profil Public. C'est le sous-réseau de l'ordonnanceur `192.168.1.199`. [CONSTATÉ] `Get-NetIPAddress`
2. **La station n'est pas réglée sur le bouclage 127.0.0.1.** `onpc\config\manet_socket.xml` contient `Interface 5.1`, `EnableNetwork Yes`, `EnableInvite Yes`, `EnableRemotes Yes`, session « MSI ». [CONSTATÉ] Le numéro 5.1 ne désigne pas le bouclage : c'est sans doute la 5ᵉ carte de la liste, « Ethernet 2 » (VirtualBox) [DÉDUIT]. De plus, les journaux montrent que grandMA3 suit les changements de carte principale (« detected change in primary interface ») [CONSTATÉ]. Il peut donc retomber sur le Wi-Fi.
3. **Au démarrage, grandMA3 recharge le dernier show**, c'est-à-dire le vrai (`Showfile AlgamLigthing_Version1` dans `manet_socket.xml`) [CONSTATÉ]. Démarrer sur un show vide demande une action après le lancement. D'ici là, les sorties du vrai show seraient déjà actives.
4. **Forcer le bouclage obligerait à modifier la configuration de la station.** On peut éditer `manet_socket.xml`, dont le format n'est pas documenté, ou utiliser « Clean Start », qui remet la station à zéro. Ces deux gestes sont exclus. Désactiver le Wi-Fi est un réglage Windows, exclu aussi.
5. La doc MA dit que onPC doit tourner **en administrateur** [2]. Un lancement par script risque donc d'afficher une fenêtre UAC.

Ce qui suit vient donc des fichiers, des **journaux déjà présents** et de la doc MA, sans spike.

## 3. Boucle de test : ce qui marche, ce qui manque

### 3.1 Lancer

| Question | Réponse |
|---|---|
| Ligne de commande | `app_system.exe HOSTTYPE=onPC` (via `conhost.exe`), avec `CleanStart` en option. [CONSTATÉ] raccourcis. Aucune option documentée pour choisir un show ou une carte réseau : la recherche dans l'aide MA n'a rien donné. |
| Choix du show | La station rouvre le show de `manet_socket.xml` → `<Showfile>`. Ensuite, `LoadShow "nom"` le change [3]. [DÉDUIT] Écrire `<Showfile>` avant le lancement choisirait le show, mais c'est une modification de la configuration, à sauvegarder puis restaurer. |
| Sans fenêtre de dialogue | Non vérifié. Risques connus : l'UAC (administrateur) et la réouverture du show. |
| Fermer proprement | `ShutDown /NoConfirmation /NoSave` (doc MA [4]). Envoyable en OSC `/cmd` si la station accepte les commandes. |

### 3.2 Journaux

- **Pas de journal texte en marche normale.** Le System Monitor est une fenêtre de l'application [5]. `Printf` écrit dans la Command Line History et le System Monitor, pas dans un fichier [6].
- **Les journaux de crash contiennent le System Monitor complet** : `…\onpc\temp\crashlogs\processed\2.3.2.0_<date>.txt` (9 fichiers, de juillet). [CONSTATÉ] On y lit chaque commande exécutée (`MainTask : OK:<commande>`, `Not allowed:…`), chaque OSC reçu (`OSCReceiver : OSCInput: /cmd ,s Goto Cue 5.3 …`), l'état MA-Net et les cartes réseau. Ils ne sont écrits **qu'en cas de plantage**. Le dernier vient d'un plantage du pilote OpenGL NVIDIA à la fermeture.
- `SaveShow` réécrit aussi `onpc\config\interfaces.xml` (« Exported file … interfaces.xml » à chaque sauvegarde). [CONSTATÉ]

### 3.3 Piloter et relire

| Moyen | Pour quoi | État |
|---|---|---|
| OSC `/cmd` (chaîne) en UDP | envoyer n'importe quelle commande (`Goto…`, `FaderMaster…`, `LoadShow…`, `ShutDown…`) | ✅ **Déjà vu fonctionner sur ce PC** le 26/07. grandMA3 a reçu `/cmd "Goto Cue 5.3 Fade 2.0 Page 1 Executor 101"` et l'a exécuté : `OK:Goto Page 1 Executor 101 Cue 5.3 Fade "2.0"`. [CONSTATÉ] `crashlogs\processed\2.3.2.0_26-07-26T22.07.txt:252`. La ligne OSC doit avoir **Receive Command = Yes** et **Enable Input** [5]. |
| OSC en sortie, Echo Output | relire en direct ce que la console reçoit et fait, sur un port d'écoute local (OrdonnanceurBridge écoute déjà sur `9001`, `main_window.py:63`) | ❔ à régler dans le show de test (Send, EchoOutput [5]) |
| Plugin Lua de vidage | écrire dans un fichier l'état du show : séquences, cues, exécuteurs, lignes OSC, protocoles DMX, patch | ✅ possible : `Export(handle, chemin, fichier)` écrit un objet en XML, `ObjectList`, `GetPath`, `io.open` (`grandMA3_lua_functions.txt:103,250,95,112`). `grandma3_export.lua:213` écrit déjà un CSV avec `io.open`. Aussi la commande `Export Macro 1 "x"` [7]. |
| Capture Art-Net locale | vérifier ce que la console sort (canaux, univers) | [DÉDUIT] possible si la sortie Art-Net de la station vise 127.0.0.1. Un script écoute alors en UDP 6454 sur 127.0.0.1. |
| `app_terminal.exe` | console de commandes et System Monitor d'une station | ❔ installé, mode de connexion non documenté (passe sans doute par MA-Net, donc par le réseau) |

### 3.4 Remettre en état après un test

À sauvegarder avant, puis à restaurer : `onpc\config\*` (interfaces, MA-Net, réglages de station), le contenu de `shared\shows` et de `shared\backups` (supprimer les fichiers `_TEST_*` créés), et le dossier de plugin de test dans `gma3_library\datapools\plugins\`. Il faut aussi vérifier qu'aucun processus `app_system`, `app_gma3`, `web_daemon` ou `ma_shell_launcher` ne reste.

### 3.5 Script proposé : `GrandMAShowTest.ps1` (à écrire plus tard)

Calqué sur `src\Plugins\tests\SmodeProjectTest.ps1` (paramètres `-Project`, `-WaitSeconds`, code de sortie 0/1, configuration restaurée même après une erreur).

```
GrandMAShowTest.ps1 -Show <chemin .show> [-Commands <fichier .txt, une commande par ligne>]
                    [-WaitSeconds 60] [-OscPort 8000] [-EchoPort 9001] [-Dump <dossier>]
                    [-Gma3Version 2.3.2]
```

1. **Refuser de tourner** si un grandMA3 est déjà lancé, si une carte réseau active est en 192.168.1.x, ou si la station n'est pas sur le bouclage. Refuser aussi si la version de l'en-tête du show diffère de la version installée.
2. **Sauvegarder** `onpc\config` et la liste de `shared\shows` et `shared\backups`.
3. **Copier** le show sous `shared\shows\_TEST_<nom>.show`. Le fichier de l'utilisateur n'est jamais ouvert en écriture. Copier aussi le plugin de vidage Lua.
4. **Lancer** `app_system.exe HOSTTYPE=onPC` et noter le PID et l'heure de départ, comme pour Smode.
5. **Envoyer** les commandes en OSC `/cmd` vers `127.0.0.1:<OscPort>`, par exemple les trois commandes de l'ordonnanceur. **Écouter** l'écho sur `<EchoPort>`.
6. **Vider** l'état du show avec le plugin Lua : XML ou JSON dans `<Dump>`.
7. **Fermer** avec `ShutDown /NoConfirmation /NoSave`, puis tuer seulement les PID lancés s'il en reste.
8. **Restaurer** la configuration, supprimer `_TEST_*`, vérifier qu'il ne reste aucun processus.
9. **Verdict** : chaque commande doit avoir son écho et son `OK:` ; aucune ligne `Not allowed`, `Illegal`, `Syntax Error`.

Prérequis à régler **une fois, à la main, par toi** dans grandMA3 : station sur le bouclage (Menu → Network), MA-Net isolé, et une ligne OSC de test (port 8000, Receive Command, Echo Output vers 9001).

## 4. Le show `AlgamLigthing_Version1`

### 4.1 Ce qu'on peut lire sans le charger

Le fichier est binaire et compressé (proche du LZ4). Après décompression, on lit les noms d'objets, mais **pas les valeurs** : ports, IP, préfixes, numéros d'exécuteurs. [CONSTATÉ] décompression dans un dossier temporaire, sur une copie.

| Contenu | Ce qu'on voit |
|---|---|
| Provenance | « This show file contains data from "EventLightingTuto": Local Settings / Output Stations / DMX Protocols ». Les **réglages locaux, stations de sortie et protocoles DMX (Art-Net)** viennent donc d'un show de **tutoriel**, pas du rig. [CONSTATÉ] en-tête du fichier |
| Groupes | WASH, LYRE, LWASH, RWASH, ALL [CONSTATÉ] |
| Macros | « Import Predefined Phaser » (`Import Library "Predefined_Phaser.xml" At Preset 21.1`), « CLEAR » (Macro 2 d'après le journal du 26/07) [CONSTATÉ] |
| Fixtures | types « Algam Lighting » maison (MINIWASH710, notes en français qui citent les CSV/JSON de Smode), éléments de ROXX-FC [CONSTATÉ] |
| OSC | des lignes OSC existent (objets `OSCData` avec Receive, Send, Port, Prefix, Page, EchoOutput), valeurs illisibles [CONSTATÉ / ❔] |
| Art-Net / sACN | objets présents, destinations illisibles ❔ |
| « Outside command » | aucun texte de ce nom dans le show. [DÉDUIT] Le titre du commit désigne sans doute l'acceptation des commandes venues de l'extérieur (OSC `/cmd`, Receive Command), ce qu'on voit marcher le 26/07. |

Il faudra **grandMA3 lancé (plugin Lua ou `Export`)** pour lister séquences, cues, exécuteurs, speed masters, phasers, lignes OSC et sorties Art-Net.

### 4.2 Ce que l'ordonnanceur envoie, comparé à ce que le show a reçu

| Point | Ordonnanceur aujourd'hui | Show ou console | Écart |
|---|---|---|---|
| Exécuteur des cues | **201** (`main_window.py:178`, commit 953966e du 29/07, « matches console patch ») | journal du 26/07 : `Executor 101` exécuté OK | ⚠️ 101 encore par défaut dans `grandma3_command_preview.py:22` ; 201 sur la console à vérifier |
| Syntaxe Goto | `Goto Cue x.y Fade f Page 1 Executor E` (`grandma3_command_preview.py:34`) | la console l'a acceptée : `OK:Goto Page 1 Executor 101 Cue 4.2 Fade "1.0"` | ✅ |
| Cues | 0.1 · 1.1 · 2.1–2.3 · 3.1–3.2 · 4.1–4.2 · 5.1–5.3 (`state_machine.py:18-25`) | 2.x, 4.x, 5.x vus « OK » le 26/07 ; 0.1, 1.1, 3.x jamais vus | ❔ existence de 0.1, 1.1, 3.1, 3.2 |
| Énergie, BPM | `/cmd "FaderMaster Page 1.209 At <0-100>"` **25 fois/s**, `"… 1.210 At BPM <bpm>"` (`main_window.py:209,219,1019-1022`) | le 26/07, la console recevait encore `/audio/energy` en brut (8 000 messages) ; aucune trace de FaderMaster (contrat changé le 27/07, 4e00afa) | ❔ faders 209/210 non vérifiés ; 25 commandes par seconde vont remplir l'historique |
| Faders dans la doc | 1.103 / 1.104 (README, tests) | — | ⚠️ déjà signalé dans `CarteDuSysteme.md:320` |
| Dimmer Smode | Fixture Mapper : `driveDimmerChannel = false` (`Subkultur.project/.content:18`) | fusion HTP prévue (`2026/GrandMa/merge_artnet_couleur_grandma3.md`) | ✅ Smode n'écrit pas les dimmers ; les CSV listent pourtant des canaux Dimmer |

### 4.3 Écarts entre ce PC et le rig du show (à changer plus tard pour tester toute la chaîne)

| Point | Rig du show | Ce PC aujourd'hui | Pour tester ici |
|---|---|---|---|
| Machine console + ordonnanceur | 192.168.1.199 | grandMA3 sur ce PC, station « MSI » | tout en 127.0.0.1 |
| Carte grandMA3 | carte du réseau show | `Interface 5.1`, réseau MA-Net activé, invitations ouvertes | bouclage, MA-Net isolé |
| Ethernet de Smode | 192.168.1.200 | Ethernet débranché ; Wi-Fi 192.168.1.96 sur le même réseau (grandMA3 l'a signalé : « IP addresses from different interfaces are using the same network ») | sortir le PC du 192.168.1.x pendant les tests |
| OSC Smode → ordonnanceur | `OscGrandMa` 192.168.1.200:13001 → **192.168.1.199:9000** (`Engine_15_1618.configuration:134-140`) | idem | 127.0.0.1:9000 |
| Art-Net Smode → console | `GrandMaArtNet` écoute 192.168.1.200:6454 → **192.168.1.199:6454** (`…configuration:153-164`) | idem | Smode vers 127.0.0.1:6454. ⚠️ [DÉDUIT] Smode et grandMA3 ne doivent pas lier tous les deux 6454 sur la même adresse : garder des adresses différentes, ou couper l'écoute Art-Net de Smode |
| Ordonnanceur → console | `127.0.0.1:8000`, valeur par défaut codée en dur (`main_window.py:51`), modifiable dans l'onglet Config, non enregistrée | idem | rien à changer : **192.168.1.199 n'est pas dans l'ordonnanceur**, il tourne sur la même machine que la console |
| Protocoles DMX du show | importés d'« EventLightingTuto » | — | vérifier les destinations Art-Net avant tout chargement |

## 5. Énergie : est-ce qu'on retire assez d'éléments ?

### 5.1 La chaîne, avec les valeurs du show

| Étape | Réglage | Source |
|---|---|---|
| AubioEnergy, 30–5000 Hz | mode **1.0 = « ultra pulse + decrease »** : montée 33 ms, descente 75 ms, maximum oublié en **6,7 s**, minimum qui suit en **3,3 s** | `AubioReactifSystem.compo:443-452`, `AubioEnergyMeter.h:103-109` |
| Normalisation | énergie = (niveau − min auto) / (max auto − min auto), puis lissage montée/descente | `AubioEnergyMeter.h:22-28,55-71` |
| Détecteur de changement | front **montant** au-dessus de moyenne + 0,925 × écart-type, sur 20 valeurs | `AubioReactifSystem.compo:682-687`, `StandardDeviationDetector.h:10-19` |
| Filtre | moins de 0,93 déclenchement/s | `AubioReactifSystem.compo:704-710`, `DetectionFilter.h:97-100` |
| Orchestrateurs (×4) | détecteur → CDP / CS / CBT avec une probabilité : n°1 **0,8 / 0,5 / 0,1**, les autres **0,5 / 0,2 / 0,1** | `Subkultur.project/.content:10086-10097,10659-10670`, `2DModifierOrchestrator.2dm:2132-2162` |
| Intensité des slots | énergie × max par rang (1 / 0,8 / 0,6 pour les 3 slots actifs) : rampe linéaire (2D), sigmoïde (LED) | `2DModifierOrchestrator.2dm:470-499`, `Led_160_400_Vertical_Orchestrator.compo:1036-1063` |
| Vitesse des slots | sélecteur aléatoire par défaut ; **EnergyRepetitionSelector n'est utilisé dans aucun orchestrateur du show** (seulement dans le projet de test du plugin) | `VirtualParameterBankOrchestrator.h:24`, `AudioReactiveStructureToolTest.project` |

### 5.2 Ce que le code fait vraiment quand la musique se calme

1. **L'énergie ne retire aucun élément.** Il y a toujours **3 slots actifs** (`Active Slots`, valeur par défaut 3 : `AudioReactiveStructureToolLibrary.xml:50`). Un CDP en fait sortir un et en fait entrer un autre (`VirtualParameterBankOrchestrator.h:271-290`). L'énergie ne fait que **baisser l'amplitude** (`ParameterBankBridge.h:340-345`). [CONSTATÉ]
2. **Les éléments allumés restent allumés.** Pour un slot ActivationState ou Boolean, l'intensité est la probabilité de **basculer** à chaque cycle (`ParameterBankBridge.h:355-368`). Énergie basse veut dire bascules rares : un élément allumé **reste figé allumé** jusqu'à ce qu'un CDP ou un CBT le sorte. [CONSTATÉ]
3. **L'énergie basse ne dure que quelques secondes.** En « ultra pulse + decrease », le minimum remonte vers le nouveau niveau en 3,3 s et le maximum oublie le passage fort en 6,7 s. Après un passage plus calme, l'énergie retrouve donc toute sa plage en **5 à 10 s environ**. [DÉDUIT de la formule] Seul un vrai silence, sous −50 dB, donne 0 durablement.
4. **Le calme ne ralentit pas les changements.** Le détecteur ne voit que les montées *relatives* à la moyenne récente. Il continue de déclencher dans un passage calme. [DÉDUIT]
5. **Ordre de grandeur.** Les compteurs de Subkultur donnent 5 927 détections pour 387 671 mises à jour d'énergie, soit 1,5 % (`.content:2082,2113`, mesurés avec l'ancien extracteur R14). À 24 images/s, cela fait environ **1 détection toutes les 2,7 s**. On en tire : un changement de slot toutes les **~5 s** (CDP 0,5) ou ~3,4 s (0,8), un changement de projet toutes les **~27 s** (CBT 0,1). Le nombre d'éléments ne baisse jamais. [DÉDUIT, ordre de grandeur]
6. **Ordonnanceur** : pas d'hystérésis à proprement parler, mais des **tenues strictes**. Il faut rester 2 s de suite dans la nouvelle bande, et un seul échantillon contraire remet le compteur à zéro (`state_machine.py:99-106,221-233`). PEAK finit en 2 s sous 0,35, en 4 s sous 0,50, ou au bout de 8 mesures (`:172-179`). BREAK tient au moins **16 mesures** dans l'interface (`main_window.py:162-165`). Le lissage τ = 1,75 s ne touche que le fader envoyé, pas les décisions (`energy_smoother.py`, `main_window.py:1017-1027`).
   - [DÉDUIT] Avec une énergie « pulse » qui retombe à chaque temps, une tenue de 2 s sous un seuil n'aboutit presque jamais. Les changements viennent surtout des `section_change`, qui arrivent toutes les quelques secondes et font sauter l'état vers la bande de l'**instant**.
   - [DÉDUIT] **Aujourd'hui `/audio/energy` est coupé** (`Subkultur.project/.content:10147-10155`, `activation = "inactive"`). En mode Input, l'énergie de l'ordonnanceur reste donc à **0** : état SILENCE en permanence, `Goto Cue 0.1` à chaque `section_change`, fader énergie à 0.

**Verdict.** Ton doute est fondé. Dans le code et les réglages actuels, l'énergie **module** l'intensité mais ne **retire** jamais d'élément. Les éléments discrets allumés restent allumés quand la musique se calme. La normalisation automatique très courte efface le calme en quelques secondes. Les leviers sont : le mode d'énergie (« smooth » garde le maximum 333 s), un nombre de slots actifs qui suit l'énergie (n'existe pas, à concevoir), et l'extinction des slots discrets sous un seuil d'énergie.

### 5.3 Mesure proposée (non lancée)

Rejouer un morceau connu avec une vraie montée et une vraie retombée, dans l'entrée audio de Smode, deux fois : mode « ultra pulse + decrease », puis « smooth » (CC28 du MIDI Mix). Enregistrer à 25 Hz :
- l'énergie et le mode, depuis le rapport `/Smode/ReportEnergy` déjà envoyé à `127.0.0.1:13000` ;
- les détections ;
- `stateParameters` et `bankSelected` de chaque orchestrateur, via `/Smode/ReportRandomSystem` ;
- l'état de l'ordonnanceur, en le faisant viser un écouteur local au lieu de grandMA3.

Compter par fenêtre de 10 s : nombre de slots d'intensité supérieure à 0,2, éléments ActivationState allumés, changements de slot et de projet. Comparer le passage calme et le drop.

## 6. Ce qu'il faut de tes dossiers de show

| À fournir | À mettre où | Ce qu'on vérifie d'abord |
|---|---|---|
| Le show à jour (déjà fait) | rester dans `CompanyLTD\GrandMa3Project` ; le test en fait une **copie** `_TEST_*` dans `…\gma3_2.3.2\shared\shows\` | destinations Art-Net et sACN, lignes OSC (port, Receive Command, préfixe), session MA-Net |
| Les fixtures maison utilisées par le show (`.xml`/`.gdtf`) | `C:\ProgramData\MALightingTechnology\gma3_library\fixturetypes\` | même version que celles du rig |
| Les plugins et macros exportés, s'il y en a | `gma3_library\datapools\plugins\`, `…\macros\` | rien d'actif au chargement |
| Une capture de **Menu → In & Out → OSC** et **Art-Net** de la vraie console | `2026\GrandMa\` | exécuteur 201, faders 209/210, cues 0.1–5.3, mode de fusion HTP |
| La version du logiciel de la console | — | 2.3.2, sinon le show ne se charge pas tel quel |

**Avant tout lancement ici, il te faut** : sortir ce PC du réseau 192.168.1.x, ou régler une fois la station sur le bouclage dans grandMA3. Puis on fera le spike : lancement, journal, une commande `/cmd` en local, vidage Lua du show.

---

Sources MA Lighting (aide grandMA3 2.3) :
[1] https://help.malighting.com/grandMA3/2.3/HTML/fm_folder_structure.html ·
[2] https://help.malighting.com/grandMA3/2.3/HTML/onpc_windows_installation.html ·
[3] https://help.malighting.com/grandMA3/2.3/HTML/keyword_loadshow.html (et `ok_outputstations.html` : `/OutputStations` remplace les stations de sortie de la station par celles du show) ·
[4] https://help.malighting.com/grandMA3/2.3/HTML/ok_nosave.html ·
[5] https://help.malighting.com/grandMA3/2.3/HTML/remote_inputs_osc.html ·
[6] https://help.malighting.com/grandMA3/2.3/HTML/lua_objectfree_printf.html ·
[7] https://help.malighting.com/grandMA3/2.3/HTML/keyword_export.html ·
réseau : https://help.malighting.com/grandMA3/2.3/HTML/network_interface.html
