# Connaissances du système — état au 02/01/2027

Ce que le code ne dit pas : les raisons, les pièges, les décisions, et comment tester. Pour toi, et pour qui travaillera sur le système après toi, une personne ou une IA.

Chaque entrée donne le fait, pourquoi il compte, et quoi faire. Les détails sont dans les documents cités : ce fichier ne les recopie pas.

Sources : les notes de mémoire de l'assistant, les fiches de cette bibliothèque, les specs et plans de `C:\ProgramData\Smode SDK\src\Plugins\docs\superpowers`, les README des plugins et des outils Python, et la session du 29-30/12. Quand une note et un fichier ne disaient pas la même chose, j'ai suivi le fichier. Les doutes sont listés à la fin, dans « À vérifier » (section 2.9).

## Sommaire

**Partie 1 — Comment le système fonctionne** (ce qui est vrai aujourd'hui)
- 1.1 Le show et ses machines
- 1.2 Smode : le moteur et ses pièges
- 1.3 Références, briques, copies maîtres et projet modèle
- 1.4 Les plugins
- 1.5 L'analyse audio
- 1.6 Le laser
- 1.7 grandMA3 et l'Ordonnanceur
- 1.8 OscSoftware
- 1.9 Le réseau (OSC / UDP)
- 1.10 Construire les plugins
- 1.11 Tester
- 1.12 Les décisions et leurs raisons
- 1.13 Travailler sur ce système

**Partie 2 — Le travail à faire** (ce qui reste ouvert)
- 2.1 Tests à la main
- 2.2 Projet modèle
- 2.3 Plugins
- 2.4 Laser
- 2.5 grandMA3 et Ordonnanceur
- 2.6 OscSoftware, Ordonnanceur et réseau
- 2.7 Tests automatiques
- 2.8 Documents à remettre à jour
- 2.9 À vérifier

---

# Partie 1 — Comment le système fonctionne

## 1.1 Le show et ses machines

La carte complète (machines, ports, flux OSC, MIDI, DMX, audit) est dans [CarteDuSysteme.md](CarteDuSysteme.md). Elle décrit Subkultur au 21-22/12 : pour le présent, les fichiers font foi.

- **Le projet de travail est `2027/ProjetModele.project`.** Subkultur, Festival et MainReferenceProject sont d'anciennes versions, abandonnées : n'y passe plus de temps. Ils pointent quand même vers les briques de `2027/`, donc ils s'ouvrent encore. Le modèle est décrit dans [2027/README.md](2027/README.md) et [ProjetModele_Conception.md](ProjetModele_Conception.md).
- **Les deux PC.** Le PC Smode « MSI » est en 192.168.1.200. Le PC du show, en 192.168.1.199, fait tourner l'Ordonnanceur et grandMA3. Les rôles peuvent changer de PC : seules les adresses changent alors. À la maison, le MSI est en Wi-Fi 192.168.1.96, pas en .200 (voir 1.9).
- **Le sens des flux.** Smode ne reçoit aucun OSC, il ne fait qu'envoyer : des rapports JSON à OscSoftware (127.0.0.1:13000), six valeurs `/audio/*` à l'Ordonnanceur (192.168.1.199:9000), les couleurs en Art-Net à grandMA3 (192.168.1.199:6454), et les points au DAC laser Ether Dream. L'Ordonnanceur envoie des commandes `/cmd` à grandMA3 (port 8000).
- **Les devices vivent dans la config Engine du PC** (`%APPDATA%\Smode SDK\configurations\Engine_15_1618.configuration`), pas dans les projets : MIDI, OSC, Art-Net, DAC, caméra, sorties. Un même projet se comporte donc différemment sur un autre PC.
- **La configuration matérielle change à chaque spectacle.** Nodes Art-Net, Cubes, barres LED : ils ne sont pas toujours là, donc un device absent n'est pas une panne (voir 1.11).
- **Les tests à la main, par lieu**, sont dans [TestsAFaireALaMain.md](TestsAFaireALaMain.md).

## 1.2 Smode : le moteur et ses pièges

**Rendu**
- **Smode ne calcule une content map que si elle est affichée, ou utilisée par une sortie vidéo active.** Tout ce qui n'est pas rendu ne tourne pas : laser, Fixture Mapper, renderers de géométrie. Branche la content map sur une sortie active (une petite résolution suffit). C'est la solution native que tu préfères à un « keep-alive » codé.
- **Une instance jamais affichée est rendue une fois, au chargement, puis plus jamais.** Ses outils, liens, animations et envois OSC tournent quand même à chaque image. C'est aussi vrai des copies maîtres (1.3).
- **Un Group layer vide sert de « dossier » pour des outils** (banques, émetteurs OSC, rapports) : il ne rend rien et ne compose rien dans la sortie. Une compo, elle, est rastérisée à chaque image. Tu l'as validé dans ProjetModele le 28/12. Éteindre le groupe éteint ses outils.

**Vidéos et vignettes**
- **Les mp4 de `V:\SmodeVideo\Cube_LaMachine_1` bloquent le moteur.** Environ 15 s après l'ouverture de n'importe quel projet, Smode demande leur vignette, puis le moteur reste bloqué sur un timeout toutes les 3 s. Correctif en place : la bibliothèque SmodeVideo est en `readOnly = true` dans `Asset_15_1618.configuration`. Couper les vignettes (`artefacts.thumbnail.enable = false`) ne suffit pas.
  - Conséquence : depuis Smode, on ne peut plus écrire dans SmodeVideo. La lecture des vidéos ne change pas.
  - Symptôme à reconnaître : « Smode rend quelques secondes puis s'arrête ». Cherche `makeThumbnail` et `WithTimeout` dans le dernier log avant de soupçonner un plugin.
  - Smode dit lui-même que le mp4 est expérimental. Les formats officiels sont HAP et MOV.
- **`V:\SmodeVideo` est synchronisé avec un serveur, dans les deux sens.** Un fichier déplacé hors du dossier serait supprimé sur le serveur à la synchronisation suivante. Ne déplace rien sans y penser.

**Projets et fichiers**
- **Un projet Smode est du texte UTF-8** (`.content` dans le dossier `.project`). Pour lire les vrais liens, activations et valeurs, cherche un nom de classe dans le fichier. Une variable absente du fichier vaut son défaut XML. `.versions\AutoSave*` contient les sauvegardes automatiques de Smode.
- **Un fichier enregistré ne garde pas toujours le nom de sa classe.** Les membres d'un type concret sont écrits sans étiquette de classe. Une recherche de texte prouve qu'une classe sert, jamais qu'elle ne sert pas.
- **Les classes sont enregistrées par leur nom seul, sans le nom du plugin.** Une classe déplacée d'une DLL à une autre sous le même nom est retrouvée (vérifié le 20/12). Mais deux DLL qui déclarent la même classe, ou le même fichier `.sglsl`, entrent en conflit au chargement. `python -I tools/check_plugin_classes.py .` vérifie ces doublons.
- **Un lien vers une variable disparue ne produit pas toujours d'erreur dans le log.** Exemple : `beatPhaseSlow`. Le log ne suffit pas à prouver qu'un vieux projet est sain.
- **Les chemins des briques partent de la racine de la bibliothèque** (`2027/...`) ou commencent par son nom (`OfficialSmodeBackUpSDK/2027/...`). Un nom de fichier seul est relatif au dossier du fichier qui le cite. `Standard Pack/...` vise la bibliothèque du pack Smode.
  - Avant de déplacer un fichier, cherche aussi son nom seul dans tous les `.content`, `.compo` et `.2dm`, suivis par git ou non. Le déplacement du 23/12 a cassé `2026/GrandMa/TEST2.project`, qui citait les fichiers de fixtures par leur nom seul.
- **Passage R14 → R15.** Ce qui a cassé, pour reconnaître les mêmes symptômes :
  - `AudioEnergyExtractor` n'existe plus en R15. Il est remplacé par AubioEnergy.
  - Un champ `tempo` vide écrit par R14 faisait remplacer des lecteurs par des lecteurs par défaut (`Wrong type: expected string, found weakPointer`). Supprimer la ligne a suffi.
  - Les lignes de Topology au format R14 partent quand on réenregistre le projet dans Smode 15.
- **24 images/s partout.** Un projet dont la cadence diffère de celle du moteur produit un avertissement.
- **Smode ignore un projet donné sur sa ligne de commande.** Il ouvre le `currentProject` de la config Engine, sous la forme `<Bibliothèque>/<chemin relatif>`. Un chemin absolu ne marche pas.
  - Tu préfères qu'il n'y ait **aucune ligne `currentProject`** : Smode démarre alors sans projet. Un projet qui fait planter Smode au démarrage t'obligerait sinon à éditer la config à la main.

**Logs, shaders, débogage**
- **Les logs de Smode** sont dans `%APPDATA%\Smode SDK\logs`, un fichier `Smode SDK master Program <date>.txt` par lancement. Les erreurs de shader y figurent avec leurs numéros de ligne.
  - Pour écrire dans ce log depuis un plugin, il faut `oil::ExecutionContext::get().information/warning/error`. `DBG()` disparaît en RelWithDebInfo, et `juce::Logger` n'arrive pas dans le log.
- **Le cache des shaders compilés** est dans `%APPDATA%\Smode SDK\shaders\<GPU>_<driver>...\<hash>.shdr`. C'est de l'assembleur NVIDIA lisible. Le hash est donné par la ligne « Save cache file » du log.
- **Un `Boolean` de shader est un paramètre de compilation.** Chaque changement recompile le shader. Une valeur qui change souvent doit être un `Integer`.
- **Dans un `.sglsl`, pas de `#include` dans le corps d'une struct.** Les membres deviennent « undefined variable » dans Smode. Partage le code par héritage de struct, ou par un include au niveau global. Le banc Python des shaders ne détecte pas ce cas : un changement de dialecte se vérifie dans Smode.
- **Un shader `ModifiedTexture` a besoin de `getInputTexture()` et de `getMaskTexture()`.** Sinon : « Missing pointer value for X::maskTexture ». Les textures doivent aussi être des membres directs du shader racine : Smode ne résout jamais celles d'un sous-objet.
- **Mettre à jour une texture depuis le CPU** se fait avec `getPixelBuffer().copyFrom(...)`. `writeLock` / `memcpy` / `unlockWrite` ne signale pas le changement, et la texture reste figée sur sa première image. Ce piège a déjà frappé trois fois : LaserField, StreamDiffusionGenerator, DepthTextureGenerator.
- **Un travail GPU lancé pendant la composition ou le rendu provoque des TDR** (le GPU se coupe quelques secondes). Fais-le dans `update()`, une fois par image (voir 1.6).
- **Après une coupure du GPU, redémarre Smode.** Les plantages qui suivent, à la fermeture par exemple, n'en sont que la conséquence.
- **Ne jamais décompiler ni désassembler les DLL de Smode.** C'est la règle actuelle, même si des conventions ont été trouvées ainsi en novembre.

**Le PC**
- **Le mode « performance » de MSI Center surcadence la VRAM** (6201 MHz pour 6001 de maximum). Résultat : tout calcul IA sur le GPU plante, avec « illegal memory access » et l'événement nvlddmkm 13 « Out Of Range Address ». Le mode « Balanced » corrige.
  - Avant de déboguer un plantage CUDA ou DirectML, compare `nvidia-smi --query-gpu=clocks.mem,clocks.max.mem --format=csv`, et regarde les événements nvlddmkm dans le journal Système.
- **Le pilote NVIDIA 546.65 était le point commun des premières pannes GPU.** Studio 621.40 a tenu 30 min sans erreur. Note le pilote minimum de chaque machine de show.
- **Pour lire la vraie version du pilote, passe par WMI** (`Win32_VideoController`). `pynvml` lit une vieille `nvml.dll`.

## 1.3 Références, briques, copies maîtres et projet modèle

Détails et preuves : [MainReferenceProject_README.md](MainReferenceProject_README.md) et `Analyses/2026-12-22_CopiesMaitres.md`.

- **Ce que le parent voit d'une brique :** les paramètres des banques à la racine, les ExposableTools exposés, et les `SharedElement` exposés à la racine (une entrée de texture). Le nom « MainParameters » n'a pas d'importance : c'est la banque qui compte.
- **Copies maîtres.** Pour chaque fichier référencé, Smode fait tourner une copie de plus, avec les valeurs du fichier.
  - Elle envoie son OSC, écrit ses erreurs dans le log (le chemin part de la racine de la brique, sans nom de projet) et refait ses calculs : deux analyses audio, deux Human Pose possibles.
  - Elle n'est rendue qu'une fois.
  - D'où la règle : **tout ce qui agit seul est enregistré éteint dans le fichier de la brique** (« Actif » éteint, Numero 99, pointeurs vides, émetteurs éteints), et c'est l'instance qui l'allume.
  - Depuis le 02/01, les rapports (ListObjectStateUi) des 5 briques sont enregistrés éteints aussi, et s'allument avec leur émetteur OSC. Un rapport ajouté à une brique doit faire pareil. Le plugin les limite à 24 par seconde (le moteur tourne jusqu'à 60). Mesuré sur une copie de ProjetModele, sans musique : de 69 à 9 ms de moteur par seconde.
  - En 2026, Subkultur envoyait des rapports fantômes : un BPM qui alternait Aubio / Manual, 97 % de ReportSpeed venant de la copie maître.
- **`AubioReactifSystem.compo` a un interrupteur « Actif », éteint dans le fichier.** Un projet qui l'utilise doit l'allumer, sinon son audio reste éteint.
- **Vidéos d'une timeline (`2027/VideoReader/*.compo`) : toutes enregistrées éteintes ET non chargées.** Chaque vidéo porte `loading = "inactive"` et `activation = "inactive"`, même la première ; `activation = {preload = …, unload = …}` sur son bloc la charge 8 s avant et la ferme après.
  - « Éteinte » seul ne suffit pas : Smode ouvre quand même le fichier, une fois pour le projet et une fois pour la copie maître. À l'ouverture de ProjetModele : 430 ouvertures sur près d'une minute avant, 7 en 4 secondes depuis le 02/01.
  - Une vidéo ajoutée à la main doit avoir les deux réglages : ses deux états sur « inactive », et le preload / unload de son bloc.
- **Un Parameter String relié au `label` d'un rapport ne s'applique pas dans la copie maître.** Celui qui part d'un entier passé par ToString s'applique. Écris donc aussi le nom par défaut dans le label lui-même (« 2D Modifier 99 »).
- **Un pointeur ne peut pas viser un objet qui vit dans une autre instance de référence.** L'UUID est perdu sans message, et un pointeur exposé plus un lien échoue aussi. Seul un objet à la racine du projet se passe à une brique. C'est pourquoi « Aubio Analyzer », « Aubio Bands », « Aubio Color » et « Aubio Structure » sont dans le groupe Audio du projet, pas dans la compo audio.
- **Règle de passage, décidée le 22/12 :**
  - une valeur calculée remonte par un paramètre exposé, relié par le parent (« link from ») ;
  - un pointeur exposé sert seulement pour un objet : Laser Output, Line Field, AubioBands ;
  - ce qui est obligatoire est un pointeur, et son erreur quand il est vide est voulue ;
  - ce qui est facultatif, avec un défaut qui marche, est une valeur sans erreur.
- **Une cible vide dans une brique est souvent voulue : c'est le parent qui la remplit.** Exemple : « Speed Target ». Vérifie si elle est exposée avant de la déclarer cassée ou de la supprimer.
- **Une référence en mode Instance utilisée deux fois crée deux copies complètes.** Deux StreamDiffusion = deux serveurs Python sur le GPU. Pour ce qui lance un processus, utilise une seule instance partagée.
- **Pour transformer une compo en Group layer sans casser les liens,** édite le texte du projet Smode fermé, en gardant les outils avec leurs UUID. Les recréer à la main dans Smode change les UUID.
- **Le Menu et les Numeros.** Chaque orchestrateur a un Numero de 1 à 5. Le potard Menu (Pocket CC 11, 5 zones) choisit celui qui écoute la Pocket et le MidiMix ; les autres gardent leurs valeurs. 99 = sourd et pas d'onglet dans OscSoftware ; 0 = suit tout.
  - La porte est faite avec des modificateurs de lien natifs, sans code : `|Numero - Menu| x Numero < 0,5`.
  - Le contrôle du Menu se règle à **un seul endroit**, la banque de liens « Menu MIDI » du projet.
  - Un bouton ne donne que Menu 1 et Menu 5 : il faut un potard ou un fader. Fiche : [OrchestratorMidi_Conception.md](OrchestratorMidi_Conception.md).
- **Le device MIDI s'appelle « Pocket Control » en R15** (avec un espace), et non plus « PocketControl » comme en 2025. Avec l'ancien nom, Smode ne trouve pas le device.
- **Projet modèle : un nouveau spectacle = copier, élaguer, régler.** Les réglages d'un spectacle vivent dans sa copie, jamais dans les briques. Quand tu supprimes un orchestrateur, retire aussi ses 3 cibles dans « AudioLinks » et sa cible du Menu : un oubli se voit, avec des lignes « Disconnected ». Marche à suivre : [2027/README.md](2027/README.md), §5.
- **Les émetteurs `/audio/*` sont dans le projet, jamais dans une brique.** Sinon la copie maître doublerait les messages.
- **`2027/Audio/AudioSystem.project` est une copie du groupe « Audio » de ProjetModele, avec de nouveaux UUID,** à coller dans un nouveau projet. Il contient Aubio Analyzer, Bands, Color, Structure, Report Audio, Report Structure, les émetteurs grandMA, la référence AubioReactifSystem et un dégradé avec l'Aubio Color Modifier. Depuis le 02/01, il a aussi sa banque « AudioLinks » : Track level vers `/audio/energy`, BPM, changement vidéo et source de « Speed Energy ». À relier dans le nouveau projet : Speed vers la timeline principale, le changement vidéo et Bar Phase vers les orchestrateurs. Il est à refaire chaque fois que ce groupe change dans ProjetModele.

## 1.4 Les plugins

Seulement ce qui ne se voit pas dans le code. Règles du dépôt : [C:\ProgramData\Smode SDK\src\Plugins\CLAUDE.md](C:/ProgramData/Smode%20SDK/src/Plugins/CLAUDE.md). Le guide du SDK : `C:\ProgramData\Smode SDK\CLAUDE.md`.

**Tous**
- **Depuis le 28/12, tout est fusionné dans `master`** (5627b62). Avant, les trois DLL laser et vidéo (EtherDreamLaser, VideoFX, VideoToGeometry) devaient venir de la même branche, sinon des classes existaient deux fois. Après tout changement de branche, relance `check_plugin_classes.py`.
- **Ne jamais lire ni éditer les `*Library.cpp` / `*Library.h`.** Ils sont générés depuis `*Library.xml` à chaque build. Pour une nouvelle classe : la déclarer dans le XML, l'écrire dans un `.h`, puis ajouter le `.h` au `CMakeLists.txt`.

**AubioAnalyzer** (voir aussi 1.5)
- `AubioAnalyzerDevice` est un Tool, pas un device du panneau Devices, malgré son nom. S'il est inactif, toutes ses sorties restent figées.
- **Les noms des sorties d'AubioBands sont un contrat.** `BandsParameterBankBridge` (AudioReactiveStructureTool) les lit par leur nom, pour éviter une dépendance de code entre plugins. Les renommer casse le pont.
- `AubioAnalyzerDevice` → Beat phase est un PositiveReal. Le pointeur BPM Phase du pont n'en veut pas : prends `AubioBands` → Beat phase ou Bar phase (Percentage).

**AudioReactiveStructureTool**
- **Le contrat : l'orchestrateur décide, le pont joue.** Chaque valeur a un seul sens : `selected` = dans la rotation, `intensity` = énergie × rang, `period` = multiple du BPM. Dans les anciennes banques, `_max = 0` voulait dire trois choses différentes.
- Les variables XML de l'orchestrateur (`bankSelected`, `bankStateSelected`, `stateParameters`) sont des cibles de liens dans des fichiers MIDI et des widgets. Ne les renomme pas.
- **Supprimer une banque source pendant que le pont tourne faisait planter Smode** (le pont gardait des pointeurs bruts). Le pont se reconstruit maintenant tout seul.
- **CDP, CS, CBT** = Change Duo Parameter, Change State, Change Bank Trigger. Les déclenchements par probabilité et les boutons manuels restent tous utiles.
- **« Manual Mode » est une case à cocher exposée** sur les 4 orchestrateurs. Elle coupe les deux entrées des déclenchements automatiques (Energy Chgt Detector et Bar Phase) sans toucher aux probabilités ; les boutons MIDI marchent toujours.
- Pas de framework de test pour ce plugin : un build propre, des tests C++ sur les calculs, puis une vérification à la main dans Smode. Pas la veille d'un show.

**LiveControlTools**
- **`MidiToActionModifier` coupe 0-127 en zones** avec `max(ceil(v/127 × n), 1)`. Le potard ne peut jamais revenir à la zone 0.
- Dans un `variableChangedCallback`, vérifie `hasBeenPreloaded()`.

**VideoToGeometry**
- **Human Pose tourne en Auto par défaut** (GPU, CPU s'il plante ; ea3b2e3, 30/12). Le 20/12, DirectML bloquait le GPU dans Smode dès qu'une personne était détectée (reproduit 5 fois) ; la cause était très probablement la VRAM surcadencée par MSI Center en mode performance (même signature Xid 13). Le 30/12, en mode Balanced, Human Pose et Depth Estimation tournent ensemble sur le GPU sans problème. **Garde MSI Center en Balanced.** Le CPU reste un dépannage : environ 30 ms et 20 résultats par seconde pour une personne.
- **Le NMS de YOLOX est sorti du modèle et refait en C++.** Avec lui, DirectML produisait des boîtes infinies, puis `DXGI_ERROR_DEVICE_HUNG`.
- **ONNX Runtime et les modèles sont chargés depuis `Plugins\VideoToGeometry\`**, par un chemin calculé à partir de la DLL. Ça évite de prendre une autre copie présente sur la machine, et Smode démarre même si ce dossier manque.
- **Depth Estimation tourne sur le GPU** (DirectML, environ 25 ms par image). Le CPU met plus d'une seconde par image : un dépannage, pas un mode de show.
  - Le repli vers le CPU après une panne de DirectML n'existe qu'avec **Engine = Auto**, le défaut depuis le 30/12 (1f16958, réponse K4). Réglé sur GPU, le plugin s'arrête avec une erreur visible. Il ne réessaie jamais le GPU tout seul, parce qu'un nouvel essai peut faire retomber le GPU.
- **Une seule inférence pour plusieurs masques Depth Zones :** la Depth Estimation dans un `SharedElement`, et dans chaque masque une `ReferenceTextureGenerator` avec Shared = true. Montage prêt : `Tests/DepthZonesTest.project`.
- **Depth Zones est tout en 0-100 %** depuis le 28/12. Flash, Decay et Sweep Duration sont retirés, Sweep Position est ajouté. À 0 % et 100 %, la bande est hors de la profondeur : une rampe qui boucle ne montre jamais de saut.
- **La profondeur arrive avec environ une inférence de retard.** Pas de compensation, par choix (« on s'en fout pour l'instant »).
- **Une image presque uniforme** (objectif caché, lumière éteinte) peut être découpée en zones au hasard. C'est connu, pas corrigé.

**VideoFX**
- **Les effets Line ont tous les mêmes réglages :** Strength de 0 à 2, jamais négatif, et un interrupteur Invert pour le sens ou la zone. Une seule automation musicale (une enveloppe 0..1) pilote ainsi n'importe quel effet.
- Un Line Field calcule au plus 4 résolutions d'image à la fois, une par taille d'image modifiée.
- **Avant de supprimer un effet « invisible », dis ce qu'il lui faut pour se voir.** Motion Blur a besoin d'un laser qui bouge, les déplacements d'une image détaillée, Color Mix d'un laser multicolore. Motion Blur a été supprimé puis remis.
- Les classes déplacées depuis EtherDreamLaser ont gardé leur nom C++ ; seuls les noms affichés sont devenus « Line … ». Un ancien projet doit rebrancher son Field une fois.

**GrandmaFixtureMapper**
- Tout est expliqué dans [Tests/GrandMa/README.md](Tests/GrandMa/README.md) (la chaîne, le CSV, le JSON, les messages d'erreur, les tests). À retenir :
  - **« Send Through DMX » doit rester décoché sur la Fixture Type Bank.** Coché, Smode envoie en plus du RVB sur 3 canaux depuis la plus petite adresse de chaque fixture. Ça ressemble à un bug d'adressage ou de mode du plugin. Le plugin le décoche à chaque Reload.
  - Le plugin lit **un seul pixel** par fixture, au point UV. Bouger une fixture à la souris dans la 3D ne change rien : seule l'UV compte.
  - **Le device « GrandMaFixtureMapper » vise l'outil GrandmaFixtureConfig d'un projet précis** (celui de ProjetModele et Subkultur, qui ont le même identifiant). C'est un réglage du PC : un autre projet n'enverra rien tant qu'on ne change pas ce réglage.
- Les sous-classes de `FixtureType` faites dans un plugin ne sont pas sûres : Smode fait en interne un cast vers une classe non publique.
- Piège d'ordre des arguments : `getDmxAddress().getValue().set(universe, channel)`, mais le constructeur de `UniverseComponentSelector` prend `(channel, universe)`.

**StreamDiffusionBridge**
- **StreamDiffusion n'est pas dans l'édition SDK de Smode** (il est dans Smode Live). Notre plugin joue le rôle de Smode face au serveur Python officiel, sans le modifier. Le serveur est dans `C:\ProgramData\SmodeTech\Smode SDK\Packages\StreamDiffusion-R15`, port 4191 (4190 est celui de Smode Community).
- **L'accélération TensorRT de sd-turbo est cassée** : image floue, prompt ignoré. Reproduit hors de Smode, avec le serveur officiel seul. **Acceleration = None par défaut**, plus net et plus rapide (30 à 60 ms par image). Inutile de soupçonner les images ou la config du plugin pour le flou : c'est prouvé.
- **Un changement de taille, de mode, de cfgType ou d'accélération relance le processus Python,** parce que Community plante sur ces changements. Le reste est envoyé en direct.
- `preset` est déjà une variable d'`Element` : notre réglage s'appelle `stylePreset`.

## 1.5 L'analyse audio

- **Sur le MSI, Smode écoute « System Virtual Line (MSI Sound Tune) ».** Sans musique routée là, l'entrée est silencieuse (environ -96,7 dBFS). Cette entrée reçoit tout le son que joue le PC. « Microphone (MSI Sound Tune) », lui, entend la pièce : avec lui, un test de musique compare deux sons différents (28 % d'accord entre Smode et le banc le 02/01, contre 94 % une fois l'entrée corrigée).
  - AubioEnergy ignore tout ce qui est sous -50 dB.
  - **aubio annonce quand même un tempo stable vers 121-124 BPM sur du silence.** Un BPM qui bouge ne prouve donc pas que le son arrive.
  - Tout test d'énergie ou d'audio demande de la vraie musique sur cette entrée. Changer le routage est un réglage de la machine : demande avant.
  - **Ce que joue la sortie Windows par défaut, « Speaker (MSI Sound Tune) », arrive sur cette entrée,** copié tel quel, 11,8 dB plus bas (mesuré le 31/12). Le même son part aussi dans le casque (« Realtek HD Audio 2nd output ») : il n'y a pas de chemin silencieux sur ce PC.
- **L'entrée audio de Smode doit être en « Windows Audio », pas en « DirectSound »** (mesuré le 31/12 sur le MSI, tampon de 480). En DirectSound, le son arrive haché : 16 % des morceaux de 10 ms sont en double, d'autres manquent. Rien ne le montre dans Smode, et un morceau chargé n'y change presque rien, mais une techno minimale passe en pic 15 s trop tôt. En « Windows Audio », même carte et même tampon : aucun morceau en double. Le BPM et les coups lisent le même son. C'est un réglage de chaque PC (configuration Engine), pas du projet : à vérifier au show, avec la carte du show.
- **Ne baisse pas le seuil bas (-50 dB) d'AubioEnergy dans la compo.** À -120 dB, l'énergie balaie 0 à 0,99 sur du simple bruit, et l'Ordonnanceur ne verrait plus jamais le silence.
- **AubioEnergy publie sa valeur dès son activation** (31f78c4). Avant, une énergie enregistrée dans le fichier restait figée, parce qu'un lien ne part que sur un changement.
- **AubioEnergy est la seule énergie globale.** AubioBands n'en calcule pas.
  - 5 de ses modes (smooth, uv meter, pulse, ultra pulse, ultra pulse + decrease) reprennent ceux de l'ancien `AudioEnergyExtractor`, convertis en temps pour ne plus dépendre de la cadence. Le 6e est « track ».
  - **Le mode « track » (02/01) : l'énergie qui prend le temps de savoir au lieu de réagir.** De 0 à 10 % du choix, avant smooth ; les 5 autres modes n'ont pas bougé. C'est le « Track level » : le niveau des 3 dernières secondes, comparé aux passages forts du morceau.
    - Pour la vidéo (AubioEnergy), c'est le niveau de tout le morceau. Pour les bandes (AubioBands), chaque bande a le sien : grave, medium, aigu.
    - Mesuré sur 36 morceaux électro annotés. « Le refrain est plus haut que la pause » (50 % = hasard) : 77 % avec track, 48 à 76 % avec les autres modes (76 = smooth). L'énergie bouge 16 fois moins qu'en ultra pulse + decrease. Par bande, contre pulse : grave 58 → 87 %, aigu 61 → 71 %, **medium 47 → 49 %, aucun gain**.
    - Les coups et la présence des bandes ne changent pas : ils lisent toujours l'énergie rapide.
    - Le Track level global est calculé une seule fois par analyseur (`SharedTrackLevel`) : AubioEnergy et Aubio Structure lisent le même. Un nouvel outil qui en a besoin le lit aussi, il ne le recalcule pas.
  - Le CC28 du MidiMix choisit le mode (Remap 0..127 → 0..1).
  - Level max est à 0 dB parce que l'ancien -17,5 dB collait l'énergie à 1 sur 83 % du temps des 16 morceaux du banc.
  - La bande de l'énergie de la compo audio est 30-5000 Hz : tu voulais garder l'ancienne bande, et le spectre de l'analyseur commence à 30 Hz.
  - AubioEnergy lit tous les blocs d'analyse depuis l'image précédente, pas seulement le dernier : un pic bref entre deux images n'est jamais perdu.
- **Aubio Structure dit ce que fait la musique** (31/12) : silence, intro, ambiance, montée, pic. Il donne aussi le début d'une nouvelle partie et les changements pour la vidéo. Le détail des réglages est dans le README d'AubioAnalyzer.
  - Tes définitions : intro = début du morceau, très calme ; ambiance = musique calme ; montée = ça grimpe vraiment ; pic = kick **et** basse à fond (un kick seul n'est pas un pic).
  - **« Pic, c'est le max » : deux réglages, éteints par défaut, allumés dans ProjetModele (31/12).** Ils se lisent sur « Track level ».
    - **Peak from (90 %)** : kick et basse à fond, mais Track level sous 90 % = montée. Un morceau à 100 % qui retombe puis revient à 80 % passe donc en montée. Le choix se fait au début du passage, puis 3 s après chaque nouvelle section : un creux ne coupe pas le pic, il finit quand le niveau reste sous 85 % pendant 8 s.
    - **Build from (65 %)** : fort mais sans kick et basse à fond = montée, pas ambiance. Trop de montées dans les moments calmes : monte-le vers 80 %.
    - Avec Peak from, « Energy » (Track Energy dans OscSoftware) est le vrai niveau, gardé dans la plage de l'état : 90 % ou plus = pic.
    - Mesuré : en rock, le temps en pic passe de 75 à 62 %, et une montée sur deux est vue au lieu d'une sur trois. En échange, 46 % des passages calmes restent calmes au lieu de 65 %. En techno presque rien ne change (73 à 71 %), le kick et la basse ne s'arrêtent pas : c'est la limite de 16 mesures de l'Ordonnanceur qui coupe.
  - **Il ne dit jamais « break ».** Pour toi, le break est la pause après un pic trop long : c'est une règle de lumière, elle est dans l'Ordonnanceur (1.7).
  - Tout est mesuré par rapport aux passages forts du morceau lui-même. **Le gain d'entrée est appris pendant la première minute de musique après le lancement de Smode :** avant, une entrée basse est lue plus calme qu'elle n'est. Après, 98 % des états sont les mêmes à 0 et à -12 dB.
  - Un arrêt de moins de 7 s environ fait partie du morceau. Après un arrêt plus long, le nouveau morceau est d'abord comparé au précédent (8 dB plus bas), pour qu'un début calme mais rythmé ne soit pas un pic. Un morceau moins fort que le précédent a donc ses premiers pics plus tard, au bout de 2 minutes au plus.
  - **Une entrée beaucoup trop basse (sous -42 dBFS environ) reste en silence.** Le moniteur d'Aubio Structure l'écrit : « the sound is too low to be music » : monte le gain.
  - **Un lien Smode ne part que sur un changement de valeur.** Pour répéter l'état toutes les secondes, « Send state » déclenche l'envoi (`send.trig`) du sender `/audio/state`.
  - Réglé sur 84 vrais morceaux (électro, techno, rock), vérifié sur 46 autres. Point faible : les montées, une sur trois environ est vue.
  - Le changement qui compte pour la vidéo est maintenant le sien (force, rythme, notes), plus celui de l'ancien détecteur d'énergie. Dans ProjetModele, la vidéo suit ses changements (31/12) : tu as allumé le lien « Video change of Aubio Structure » d'AudioLinks, et enlevé celui de l'ancien détecteur (EnergyChgtDetector). Ailleurs, n'allume pas les deux à la fois.
- **Quatre énergies coexistent :** celle des visuels, celle de l'Ordonnanceur (envoyée sur `/audio/energy` : « Energy Ordonnanceur », plus lente, ou « Track level » dans ProjetModele depuis le 31/12), celle d'Aubio Structure (elle suit l'état, envoyée sur `/audio/track_energy`), et celles des 3 bandes. Le fader DIMMER de grandMA doit être plus calme que les visuels.
- **AubioBands a une horloge commune par analyseur.** Elle tourne sur un second chemin d'analyse, toujours en 2048/512, quels que soient les réglages du device (les projets sont en 1024/256).
  - L'horloge ignore 30 s les erreurs typiques d'aubio (×½, ×2, ×⅔…), suit un vrai changement de tempo après 4 s, et met le temps du côté où la basse est la plus forte.
  - Mesuré sur 16 morceaux techno et house : tempo à moins de 1 % sur 15 morceaux sur 16, 62 % des temps sur un vrai kick (aubio seul : 55 %).
  - Le « 1 » de la mesure est arbitraire. 4/4 seulement.
  - Une phase ne doit jamais atteindre 1,0 : l'ancien pont détecte la fin d'un cycle quand la valeur redescend.
  - **Advance** décale tout ce qui vient de l'horloge, mais pas les coups détectés : ils arrivent environ 21 ms après le son, plus le retard de la vidéo.
  - Changer un mode ou une bande relance l'analyse des bandes : les rythmes appris sont perdus.
- **« Onset detected » rate des coups** (environ un tiers). Il ne regarde que le dernier bloc de l'image : à utiliser pour « ça frappe », pas pour compter.
- **Le biais chroma vers fa dièse.** À 48 kHz avec une FFT de 2048, les bins tombent sur une grille de fa dièse : l'ancien calcul lisait tout morceau en fa dièse majeur (59 % des secondes, 0 % de tonalités justes).
  - Corrigé par un banc de filtres et une porte tonale (bff2d1d) : chroma plate sur du bruit, 34 % de tonalités justes.
  - Toute nouvelle fonction de hauteur sur la FFT du device ne doit pas arrondir les bins à des notes. Teste-la sur du bruit (le résultat doit être plat) et sur des stems. Banc : `AubioAnalyzer/tests/bench/`.
- **AubioColor donne une humeur chaude ou froide :** majeur = chaud, mineur = froid, un tempo rapide un peu plus chaud (d'après Palmer et al., 2013). L'humeur se forme sur plusieurs secondes, puis est lissée par « Color Smoothing ».
  - Tu préfères un affichage de tonalité lent et doux, sans marqueur de note rapide.
  - Les défauts sont tes valeurs de ProjetModele : amount 100 %, smoothing 1 s, temperature 100 %, saturation 30 %, exposure 0,5, contrast 0 %.
  - Pourquoi l'ancienne version a été abandonnée : la teinte suivait la note des 21 dernières millisecondes, pas la tonalité. Et son exposition était centrée sur 1 alors que le modificateur Exposure de Smode est neutre à 0 : tout ce qui y était relié était éclairci en permanence.
- **L'Aubio Color Modifier** (plugin AubioAnalyzer) est un seul ColorTextureModifier.
  - Il lit l'Aubio Color de son pointeur. Pointeur vide : il prend l'unique AubioColor du projet.
  - Il remplace 4 modificateurs Smode (Temperature, HSL, Exposure, BCG) et 5 liens.
  - La formule, dans l'ordre :
    1. chaud/froid avec la luminance gardée, gains bornés à 0 au minimum, remise à la luminance plafonnée à ×4 ;
    2. saturation ;
    3. exposition ;
    4. contraste.

    Aucun écrêtage (HDR).
  - Conséquence acceptée : un bleu pur sous chaud maximum s'éteint vers le noir.
  - Il avertit s'il n'y a pas d'Aubio Color, ou s'il y en a plusieurs et qu'aucune n'est choisie.
  - La formule C++ (`AubioColorGrade.h`) et le shader (`AubioColorShader.sglsl`) se suivent ligne à ligne : change les deux ensemble.
  - Règle le look sur l'Aubio Color, pas sur le modificateur. Un modificateur de texture ne vit que sur le calque qu'il change ; l'Aubio Color reste dans le groupe Audio.
- **HighFrequency est gardé** (l'onglet d'OscSoftware et les objets Smode), même si rien ne l'alimente aujourd'hui.

## 1.6 Le laser

Fiche : [LaserBrique_Conception.md](LaserBrique_Conception.md). Projets de test : `Tests/LaserTest.project`, `Tests/LaserPoseTest.project`.

- **Sans sortie vidéo active sur sa content map, le laser reste noir.** Il marchait seulement tant que sa content map était affichée ; passer sur « main » ou On Air l'éteignait. Vérifie ça avant de soupçonner le plugin.
- **Un laser = une instance de `2027/Laser/LaserBrique.compo`.** Laser Output (un par DAC) et Line Field restent dans le Stage du projet et passent à la brique par pointeur : le Laser Output a besoin du Laser Projector et de la Surface, qui n'existent que dans le Stage. Pas de laser dans les orchestrateurs : ils fabriquent l'image LED, la brique la lit.
- **L'image qui entre dans la brique doit être en plein cadre de la content map.** Sinon le laser dessine au mauvais endroit, sans aucune erreur.
- **« Masque alpha » coché :** Texture Lines cherche les bords dans l'alpha. Sur une image opaque, il trouve 0 ligne. Décoché par défaut ; ProjetModele et Subkultur le cochent parce que la forme des LED est dans l'alpha.
- **Le Laser Renderer est en Points par défaut,** le premier élément de l'énum. On ne peut pas changer ce défaut sans changer les vieux projets. Les points sont maintenant une grille « LED dots » (Dot Rows, Max Dots). En cas de points qui scintillent, vérifie Geometry Type avant de toucher au code.
- **Les TDR (coupures du GPU) des effets laser avaient deux causes, corrigées :**
  - Smode intègre une entrée procédurale (dégradé, autre modificateur) directement dans le shader de l'effet. Un mode qui lit son entrée dans une boucle faisait alors une boucle dans une boucle. Ces modes rastérisent maintenant leur entrée d'abord (da6ce35), et le test `run_shader_tests.py::test_input_loops` vérifie que chaque mode qui lit son entrée en boucle est marqué Loop.
  - Le calcul GPU du Line Field se faisait pendant la composition de la content map. Il se fait maintenant dans `LaserField::update()`, une fois par image et par résolution (151500f).
  - Règle qui en découle : le calque LED → Laser ne rend pas dans la content map que les effets laser modifient.
- **Un seul DAC aujourd'hui.** Deux instances de la brique sur le même Laser Output : le DAC dessine la somme, avec plus de points, donc plus de scintillement.
- **Budget du DAC :** environ 30 000 points/s. Chaque saut coûte environ 15 points, et un long saut demande environ 30 points de Blank Delay. Le rafraîchissement doit rester au-dessus de 50 Hz environ, sinon l'image scintille.
- **Réseau du DAC :**
  - avec le Wi-Fi sur le même sous-réseau, Windows envoie le TCP vers le DAC par le Wi-Fi : mets une IP Ethernet fixe et une route persistante ;
  - le DAC n'accepte **qu'une connexion TCP** : un autre programme connecté empêche Smode de s'y connecter.
- **Sans DAC, aucun point ne part.** « Waiting for DAC » n'est pas un échec, et « Projected Points » reste à 0. Un faux DAC existe : l'émulateur nannou dans `EtherDreamLaser/ether-dream/dac-emulator` (clone local, ignoré par git).
- **Conventions du Stage de Smode, pour qui code :**
  - la matrice d'un vidéoprojecteur donne des coordonnées d'image [0,1] avec l'origine en haut à gauche, pas des NDC OpenGL ;
  - `lockPositions()` est obligatoire avant de lire les positions UV ;
  - lis la carte UV à au moins un texel du bord.

## 1.7 grandMA3 et l'Ordonnanceur

**Tes règles de lumière (22/12)**
- **Calme ne veut pas dire noir.** Il reste toujours au moins un élément allumé. Les washes ne descendent jamais sous 30 % : le fader d'énergie les fait respirer au-dessus. Le noir total est seulement un geste manuel (Grand Master, fader 208).
- **Les effets intenses** (strobe, blinders, mouvements rapides) seulement dans les pics. Un effet de basse à 120 BPM en continu épuise le public. Tu veux un effet « waouh » sans fatigue des yeux.
- **C'est l'audio qui choisit les états grandMA, à travers l'Ordonnanceur** (confirmé). V1 : une seule séquence, des divisions de vitesse par état, un plancher pour les washes.
- **Tu modifies les cues toi-même.** Le rôle de l'assistant : te livrer un tableau par état, lu dans le show avec la boucle de test. Jamais d'édition des cues, même sur une copie, sauf si tu le demandes.
- Le master commun à tous les logiciels (un interrupteur qui éteint laser, LED et vidéo) est reporté. En attendant, chaque sortie gère son look.

**La console** (`C:\Users\PaulE\Documents\CompanyLTD\GrandMa3Project\CUE_RULES.md`)

| Fader | Rôle |
|---|---|
| 1.202 | Sequence 1, toujours à 100 % (Auto Stop : à 0, la séquence s'éteint) |
| 1.208 | Grand Master, le seul moyen de faire le noir |
| 1.209 | énergie (Sequence 12 « DIMMER », HTP) |
| 1.210 | Speed1 (tempo entier) |
| Master 3.2 / 3.3 | Speed2 (½ tempo), Speed3 (¼ tempo) |

- **Smode décide la couleur, grandMA3 l'intensité, le mouvement et le strobe.** Les couleurs arrivent en Art-Net et sont fusionnées en HTP : la plus haute valeur gagne. La console doit donc laisser la couleur à 0 dans ses cues. La 3D de grandMA ne montre pas les couleurs de Smode.
- **L'exécuteur de cue est 202** : dans le show Version1, la Sequence 1 est sur 1.202, et 1.201 n'existe pas.

**L'Ordonnanceur** (`C:\Users\PaulE\Documents\CompanyLTD\OrdonnanceurBridge`)
- **Il n'utilise les `/audio/*` que si sa source est sur « Input » et qu'un message est arrivé dans la dernière seconde.** Sinon il joue un scénario JSON ou ses curseurs.
- **Il ne décide plus l'état : il suit celui de Smode** (`/audio/state`, 31/12). Les anciens seuils d'énergie n'existent plus. Smode dit ce que fait la musique, l'Ordonnanceur dit combien de temps les lumières y restent :
  - **2 mesures au minimum pour chaque état, break compris.** Tu l'as dit : pas négociable, il faut éviter de changer trop souvent. Seul le silence est immédiat. À 120 BPM, 2 mesures = 4 s.
  - **Pic : 16 mesures au plus, puis BREAK.** C'est le seul chemin vers BREAK.
  - **Break : 16 mesures au plus.** Il finit plus tôt si une nouvelle partie commence ou si la musique a quitté le pic. Ensuite, les lumières reprennent l'état de la musique, pic compris.
  - Ces durées se règlent dans l'onglet Config, carte « States ».
  - Smode s'arrête : le dernier état reste, et la carte State l'écrit après 3 s. Rien ne passe au noir tout seul.
  - Les durées sont figées à l'entrée de l'état, pas recalculées sur un BPM qui tremble.
- **Lissage de l'énergie (τ 1,75 s)**, appliqué seulement au fader. Sans lui, dimmer et phasers tremblaient à chaque image.
- **Filtre d'envoi du fader :** 25 commandes par seconde remplissaient l'historique de la console. Une valeur ne part maintenant que pour un mouvement d'au moins 2 points, 5 fois par seconde au plus, et jamais deux fois la même.
- **« Speed by state »** (éteint par défaut) : Speed1 reçoit le BPM × 1 en PEAK, × ½ en AMBIANCE, BUILD et BREAK, × ¼ en INTRO et SILENCE.
- **`run_console.bat`** envoie à 192.168.1.199:8000. Sur la ligne de commande, `--osc-ip` / `--osc-port` gagnent toujours sur les réglages enregistrés : un test existe pour que ce lanceur continue de marcher.

**Les tests sur grandMA3 onPC** (`GrandMa3Project\tests\README.md`)
- **Jamais de session MA-Net, jamais de contact avec 192.168.1.199, jamais ton `.show` modifié.** Le show est chargé en copie avec /NoSave, et la configuration onPC (`TextScreen.dat` compris) est sauvegardée puis restaurée. L'annonce mDNS et les vérifications de certificat sont acceptées : onPC ne peut rien rejoindre ni piloter.
- **Dans la boucle de test, l'entrée OSC de grandMA ne s'ouvre pas** (sans doute parce que `EnableNetwork=No`). Seule la ligne de commande marche : le chemin OSC n'est pas vérifié sur ce PC.
- **Le nom d'un show est coupé à 31 caractères.** Un nom source de plus de 25 caractères échoue à cause du préfixe `_TEST_`.
- **Le show règle l'OSC sur 10.0.0.0/8 (PreferredIP).** Sur un autre réseau, l'interface OSC affiche 0.0 : choisis la bonne carte.
- `NONETWORK` fait planter `app_gma3.exe` : la boucle utilise `HOSTTYPE=onPC`.
- Master 3.16 « BPM » bouge tout seul (entrée son). `FaderRangeLow` et `FaderRangeHigh` changent d'un export à l'autre du même show : ignore-les quand tu compares deux états.
- **Le travail grandMA est en pause depuis le 23/12.** Tu le reprends toi-même sur le PC du show, avec la vraie console. Ne le relance pas sans toi.

## 1.8 OscSoftware

Dépôt : `C:\Users\PaulE\Documents\CompanyLTD\OscSoftware`. Il reçoit les rapports `/Smode/Report*` sur 127.0.0.1:13000.

- **Le format :** OscSoftware attend une **chaîne JSON** et ignore les nombres. L'Ordonnanceur, lui, attend des nombres OSC.
- **`/Smode/ReportEnergy` arrive en deux rapports** depuis le 31/12 : « Report Energy » (la brique audio) et « Report Structure » (le groupe Audio du projet), avec les clés `Track State`, `Track Energy`, `Section Change Count` et `Section Change Kind` (`confirmed` ou `fast`). La carte Energies les réunit.
- **Les 3 courbes « Video changes »** (31/12) montrent ce qui change dans la musique : `Force Change`, `Rhythm Change`, `Notes Change`. 1 (la ligne à 100 %) est le seuil d'un changement vidéo. `Video Change Count` compte les changements et `Video Change Reason` dit la cause (`force`, `rhythm`, `notes`, ou `energy` pour un saut d'énergie) : c'est la couleur de l'épingle.
- **Chaque courbe de la carte Energies s'éteint d'un clic sur son nom** (02/01) : Visual, Ordonnanceur, Track, Low, Mid, High, et Force, Rhythm, Notes. Le bouton « In chart » de chaque carte de bande fait le même choix. Les choix sont retenus (réglages « Penombre / OscSoftware », groupe `curves`). Au premier lancement, seule Ordonnanceur est éteinte. Une courbe éteinte continue d'être enregistrée : son passé est là quand tu la rallumes.
- **Qt dessine très lentement une longue ligne de 2 px pleine de pics** (5 courbes d'une minute : 250 ms). Règle dans `paintLine` : des morceaux de 4 points, ou deux lignes de 1 px côte à côte au-delà de 400 points.
- **Une énergie en mode « track » a une pastille crème pleine** (02/01), la couleur de la courbe Track, pour la vidéo, l'Ordonnanceur et les 3 bandes. Les autres modes gardent la pastille orange. Le nom du mode arrivait déjà dans les rapports : rien n'a changé dans les messages.
- **Le gel à l'ouverture d'un projet (corrigé le 31/12).** Smode envoie une vitesse de 1e-16, puis 1. Qt calculait les graduations de la nouvelle échelle avec l'intervalle de l'ancienne : des milliards. Règle : sur un axe à graduations dynamiques, change l'intervalle avant d'agrandir l'échelle (`setYRange`).
- **Les onglets se créent au premier rapport reçu.** Un rapport avec `Numero == 99` ne crée pas d'onglet. `/Smode/ReportGeneral` porte `Menu`, qui fait passer devant l'onglet de ce Numero. Toute clé inconnue s'affiche toute seule dans la zone spécifique de l'onglet.
- **Le gel du 29/12 et sa correction.** Smode envoie Report Audio, Energy et Speed à environ 36 Hz chacun, soit environ 110 messages/s en tout. Le ruban de température et la trace de tonalité gardaient un échantillon par message et redessinaient tout à chaque message : la fenêtre gelait au bout d'environ 30 s sur l'onglet Energy. Correctifs :
  - un échantillon toutes les 0,25 s ;
  - un limiteur de rafraîchissement, 20 images/s au plus, et aucun rafraîchissement quand rien de visible ne change ;
  - les courbes gardent un point par ligne toutes les 0,25 s. Au plus 1500 points, ramenés à 1000 quand on dépasse : environ 4 min d'historique garanties à 4 points/s (jusqu'à environ 6 min avant la coupe).
- **Coût mesuré après :** environ 26 % d'un cœur sur l'onglet Energy (87 % avant), 16 % sur Speed, 7 % sur BPM. Sur l'i7 à 16 threads, ça fait environ 1,6 % dans le Gestionnaire des tâches.
  - Mesure avec un flux réel, hors écran, **sans cProfile** : cProfile gonfle le Python.
  - Tu as choisi d'arrêter là. Options écartées, à ne pas reproposer sans demande : Smode qui envoie à 20 Hz (toucherait ProjetModele et l'Ordonnanceur), 10-15 images/s, un cache d'image pour les anneaux.
- **Le style que tu valides :**
  - une couleur par famille de valeurs (état bleu #338ced, énergie orange #e76624, tempo turquoise #00a888) ;
  - des cartes avec un en-tête teinté et une ligne d'explication, des légendes complètes, de vrais boutons ;
  - des anneaux et des jauges plutôt que des barres plates ;
  - tout le texte en anglais.

  Tu préfères plus d'informations à l'écran plutôt qu'une lisibilité de loin. Méthode : un écran en 2 variantes, tu choisis, puis on généralise.
- **Les `*Ui.py` sont générés** par `auto_pyuic5.bat` et ignorés par git : modifie les `.ui`.
- **Le miroir web** (`run_web.bat`, port 8765) envoie des captures JPEG de la fenêtre, sans authentification. Il ne tourne pas en même temps que `run.bat`, qui prend le port 13000. Tu trouves ce flux d'images lourd : à terme, ce sera plutôt une page de valeurs.
- **Aucun test ne doit écouter sur le port 13000 :** un Smode ou un OscSoftware en marche peut l'occuper. Les tests prennent des ports libres et un fichier de réglages temporaire.

## 1.9 Le réseau (OSC / UDP)

- **Ce que Smode envoie à l'Ordonnanceur** (adresses `/audio/...`, port 9000) :

  | Adresse | Valeur | Ce que l'Ordonnanceur en fait |
  |---|---|---|
  | `state` | 0 silence, 1 intro, 2 ambiance, 3 montée, 4 pic (5 break : réservé). Au changement, et répété chaque seconde | l'état des lumières |
  | `section` | 1 = la musique change, 2 = elle monte d'un coup, 0 = fin de l'impulsion (ignoré) | fondu court, ou nouvelle variante du même état |
  | `energy` | 0 à 1 | fader d'énergie |
  | `bpm` | entier | vitesses |
  | `track_energy` | 0 à 1 | journal seulement |
  | `section_change` | ancien détecteur vidéo | journal seulement |
- **Celui qui envoie en UDP ne sait jamais si quelqu'un reçoit.** « Ça reçoit » se lit toujours du côté de celui qui écoute (le bouton « (receiving) » de l'Ordonnanceur, les onglets d'OscSoftware).
- **Celui qui écoute accepte tous les expéditeurs et les mélange.** Un deuxième Smode qui envoie vers le même port fausse l'énergie sans aucun message. Une copie maître fait la même chose (1.3).
- **Un seul programme par PC peut écouter sur un port.** Le deuxième reçoit « Bind failed ».
- **0.0.0.0 = écouter sur toutes les cartes réseau ; 127.0.0.1 = ce PC seulement.** OscSoftware écoute sur 127.0.0.1:13000 : il ne reçoit que d'un Smode du même PC.
- **Le device Smode « OscGrandMa »** envoie vers 192.168.1.199:9000, mais son entrée locale est 192.168.1.200:13001. Si le PC n'a pas l'adresse .200 à ce moment (à la maison, en Wi-Fi .96), le device ne peut sans doute pas s'ouvrir. Pour tester l'Ordonnanceur sur ce seul PC : sortie vers 127.0.0.1:9000, entrée locale 0.0.0.0.
- **Le PC Smode garde 192.168.1.200 pour le show** (décidé le 22/12). L'ancienne adresse 172.25.0.1 de la Topology était une carte virtuelle Hyper-V / WSL. Le message « Preferred address not found » reste tant que le PC n'a pas cette adresse.
- **L'OSC est un contrat entre Smode et les outils.** Changer une adresse, une clé de rapport JSON ou une échelle de valeur dans un projet du show oblige à changer aussi OscSoftware (`OscController.py`) et l'Ordonnanceur (`osc_receiver.py`). Les projets de test ne sont pas concernés.
- **Les réglages réseau d'OscSoftware et de l'Ordonnanceur passent derrière une roue dentée,** en haut à droite, avec une fenêtre qui s'ouvre au clic (livré le 30/12 : OscSoftware a6c1505, Ordonnanceur e91c893). Ce qu'elle fait :
  - une pastille de couleur sur la roue : ambre = 2 expéditeurs, rouge = erreur de port ;
  - un résumé dans l'infobulle ;
  - les réglages retenus pour le démarrage suivant (QSettings) ;
  - dans l'Ordonnanceur, une liste d'envoi : Ce PC, le PC du show .199, le PC Smode MSI .200, des destinations nommées enregistrées, et les 5 dernières adresses tapées.

  Pourquoi : une barre réseau toujours visible a été refusée, jugée laide et prenant de la place sur les données en direct. Une config qu'on touche rarement va derrière une icône, et seuls les problèmes se montrent.

## 1.10 Construire les plugins

- **Visual Studio 2026 avec le CMake et le MSBuild de Visual Studio.** `build_all.bat` construit les 8 plugins en RelWithDebInfo ; `<Plugin>\build.bat` en construit un, en RelWithDebInfo et Debug. Les deux passent par `tools\use_visual_studio_tools.bat`.
  - Ne configure jamais un dossier de build avec le CMake du PATH (4.5.2), alors que le MSBuild du PATH est celui de VS 2019 : mélanger les versions sur un même dossier échoue.
  - Les vieux dossiers de build VS 2022 sont périmés.
- **Les DLL vont directement dans `C:\ProgramData\Smode SDK\Plugins` : ferme Smode avant de construire,** la DLL est verrouillée. Chaque essai dans Smode demande un redémarrage.
- **Ne mets jamais de fichier dans `C:\ProgramData\Smode SDK\include`.** Le CMake du SDK ajoute tout ce dossier à chaque solution de plugin, et échoue sur un fichier posé à sa racine. Ça a cassé tous les builds quand le graphe du SDK y vivait.
- **Changements d'API du SDK 15 déjà rencontrés :**
  - `preload` / `activate` ne renvoient plus rien ;
  - `FileReference` est devenu `AssetReference` ;
  - `getEngine()` renvoie un `EngineService&` ;
  - `OwnedPointer` n'a plus de conversion implicite (utilise `.get()`) ;
  - MSVC 14.52 refuse `std::array<StructImbriquée,N> m = {};` dans la classe englobante.
- **Le test `dotsCostIsSmall`** (`VideoToGeometry/tests/LedLineExtractionTests.cpp`) échoue quand le portable est chargé. C'est la charge, pas une régression : relance-le.
- **Dépendances de VideoToGeometry,** une fois : `python -I tools/fetch_dependencies.py .` puis `tools/.venv/Scripts/python.exe -I tools/prepare_models.py .`.

## 1.11 Tester

**Ce qui existe**

| Quoi | Où | Comment le lancer |
|---|---|---|
| Tests C++ hors de Smode | `<Plugin>\tests\*.cpp` | `<Plugin>\tests\build_and_run.bat` |
| Modèles ONNX, GPU et CPU | VideoToGeometry | `VideoToGeometry\tests\smoke_test.bat` |
| Banc des shaders laser (Python, moderngl) | `VideoFX\tests\shaders\` | `run_shader_tests.py` (imite la traduction de Smode, sans la remplacer) |
| Banc Aubio (stems, biais chroma) | `AubioAnalyzer\tests\bench\` | voir son README |
| Doublons de classes entre plugins | `tools\check_plugin_classes.py` | `python -I tools/check_plugin_classes.py .` |
| Niveau 1 : le projet s'ouvre sans erreur | un projet par plugin dans `<Plugin>\tests\smode\`, plus les projets de la bibliothèque | `pwsh -File tests\SmodeProjectTest.ps1 -Project <projet>` depuis `C:\ProgramData\Smode SDK\src\Plugins` (code 0 = réussi) |
| Projets faits à la main, à ouvrir dans Smode | `Tests/` de cette bibliothèque | à la main, voir [TestsAFaireALaMain.md](TestsAFaireALaMain.md) |
| OscSoftware | `tests\` | `localenv\Scripts\python.exe tests\test_audio_monitoring.py`, `tests\test_orchestrator_reports.py`, `-m unittest tests.test_network_bar` ; `tests\e2e_udp.py` (mets `E2E_PORT` si 13000 est pris) ; hors écran avec `QT_QPA_PLATFORM=offscreen` |
| OrdonnanceurBridge | `tests\` | `.venv\Scripts\python.exe -m pytest` |
| grandMA3 onPC | `GrandMa3Project\tests\` | `pwsh -File tests\GrandMAShowTest.ps1 -Show <show> -Commands tests\commands.bridge.txt` ; lis `tests\README.md` d'abord |

**Tester l'analyse de musique (états, énergie), sur tes morceaux**

L'outil est `AubioAnalyzer\tests\bench\check_states.py` (dépôt des plugins). Il compare jusqu'à trois réponses : tes étiquettes, le banc (le même code que le plugin, hors de Smode) et ce que Smode envoie vraiment.

1. **Pose le morceau dans `tests\bench\data\perso\`** (mp3, wav, flac…) : il est dans la base. Ce dossier n'est jamais commité (musique protégée). `data\venv\Scripts\python.exe check_states.py --list` montre toute la base, par groupe : `perso` (les tiens), `techno` (16 morceaux, sans étiquettes), `edm` et `rock` (publics, annotés).
2. **Annote-le dans Audacity :** une étiquette au début de chaque partie (Ctrl+B), puis Fichier > Exporter > Exporter les étiquettes, sous le même nom : `morceau.txt`. Les mots : silence, intro, ambiance, montée, pic. Pas de break : c'est une règle de l'Ordonnanceur. Note ce que tu veux voir aux lumières, pas la structure théorique.
3. **Sur le banc, quelques secondes :** `data\venv\Scripts\python.exe check_states.py out\perso perso`. À la place de `perso`, choisis ce que tu veux : un groupe, un bout de nom (`Yezz`, `Polyhymnia`), un fichier, ou plusieurs à la suite. La fin donne, pour chaque étiquette, la part du temps vue dans chaque état.
4. **Dans Smode, en temps réel :** la même commande avec `--smode`. Ferme Smode avant. Il ouvre `2027/ProjetModele.project`, joue la musique (tu l'entends dans le casque), enregistre l'entrée et l'OSC, puis compare Smode et le banc. Rien ne part vers OscSoftware, l'Ordonnanceur, la console ou le laser, et la configuration Engine est remise à l'octet près.

- **La première minute après l'ouverture du projet sert à apprendre le niveau de l'entrée.** Le test joue donc une minute de techno avant tes morceaux. En vrai, c'est pareil : ne juge pas les états avant une minute de musique.
- **Attendu entre Smode et le banc :** 94 % du temps en techno et 98 % en électro sur des morceaux entiers (97 % et 100 % à une seconde près), mesuré le 31/12 avec l'entrée en « Windows Audio ». Moins que cela : regarde d'abord si l'entrée de Smode est en « DirectSound » (1.5) ; la même techno y tombait à 76 %.
- **Après un changement de l'analyse :** les tests C++ d'AubioAnalyzer, puis le corpus public (`tests\bench\structure\README.md`, électro et rock annotés), puis tes morceaux. Ne règle jamais sur les morceaux gardés pour vérifier (`heldout`) : garde aussi un tiers des tiens de côté.

Les projets de test faits à la main vont dans `Tests/` de la bibliothèque (LaserTest, LaserPoseTest, LedTest, AudioTest, DepthZonesTest, GrandmaTest, SDBridgeTest). Les projets automatiques des plugins restent dans le dépôt des plugins.

**Les règles**
- **Un seul Smode à la fois.** Avant de le lancer, prends le verrou : `mkdir /c/Users/PaulE/AppData/Local/SmodeProjectTest/smode.lock`, et `rmdir` à la fin. Un verrou de plus de 20 minutes sans Smode en marche est périmé. Le script ne prend pas ce verrou lui-même.
- **Laisse la configuration Engine exactement comme tu l'as trouvée.** Garde une copie octet par octet et compare à la fin.
  - Le script exige une ligne `currentProject` et la remplace pendant le test. Comme tu préfères ne pas avoir cette ligne, ajoute-la juste pour le test (après le bloc `timing`), retire-la ensuite, puis vérifie que le fichier est identique à l'octet près.
  - On a déjà vu la restauration abîmer les espaces autour de cette ligne.
- **« Could not find device X » n'est jamais un échec :** les devices changent selon la machine et le spectacle. Le script l'ignore, comme les autres messages qui dépendent de la machine : MIDI ou DAC débranché, licence `CmAccess`, `FFmpegProxyArtefactGenerator`, adresse de la Topology, cadence du projet, Topology « Server does not have project loaded ».
- **Le critère du niveau 1 :** toute ligne `Error:` ou `Warning:` des catégories asset et engine après « Open <projet> ». Les signaux qui comptent :
  - `Could not find class` ;
  - `Unknown variable` ;
  - `Source doesn't have a type`, `Target "<Disconnected>"`, `Missing …` ;
  - `UID Conflict`, `loading failure` ;
  - `Could not find file`.
- **Les limites du niveau 1 :**
  - un lien vers une variable disparue n'est pas toujours écrit dans le log ;
  - un chemin cassé ne se voit que par `Could not find file`, et le log ne nomme jamais les briques bien chargées ;
  - un chemin de fichier de fixtures cassé ne donne que `JSON error: File not found:` ;
  - c'est de la qualité de livraison, pas un test de fonction.
- **Un projet de la bibliothèque est ouvert sur place.** Un projet du dépôt des plugins est copié dans la bibliothèque temporaire `PluginTests` (`%LOCALAPPDATA%\SmodeProjectTest\PluginTests`, en lecture seule dans la config Asset), que chaque essai écrase.
- **Capture la fenêtre de Smode avec PrintWindow, jamais l'écran entier :** l'écran montre tes autres fenêtres.
- **R15 n'a pas de télécommande utilisable.** Plus d'API HTTP. Le port 5186 est ouvert mais JSON-RPC ne répond pas. `SmodeUnitTesting` ne dit rien sur nos plugins. Ce qui marche : le log, des fichiers de trace écrits par le plugin dans `%TEMP%`, et PrintWindow.
- **Les tests audio demandent de la vraie musique** (1.5). Les tests laser sans DAC ne vérifient que le chargement.
- **Après un changement de `main_window.py` de l'Ordonnanceur, ouvre la fenêtre hors écran.** pytest ne charge jamais la fenêtre : un import manquant a déjà été livré une fois (exit 0xC0000409, sans traceback). Utilise le `.venv` du dépôt depuis PowerShell, avec `QT_QPA_PLATFORM=offscreen`. `tests/test_main_window_imports.py` vérifie maintenant les imports par l'AST.
- **Pour grandMA3 :** la boucle refuse de démarrer si grandMA3 tourne déjà. Elle surveille les sockets et tue grandMA3 en cas de connexion vers .199, ou de MA-Net hors de la boucle locale.

## 1.12 Les décisions et leurs raisons

| Décision | Pourquoi |
|---|---|
| Le travail nouveau va dans `2027/`, et seul ProjetModele compte | Un seul projet à jour ; les autres sont des archives. Commite ton état de ProjetModele avant de l'éditer, et ne supprime jamais ce que tu y as fait. |
| Un projet modèle complet, avec tout en références, copié et élagué pour chaque spectacle | Une correction de brique arrive dans tous les spectacles ; les réglages restent dans la copie. |
| Le projet possède l'infrastructure (sorties, Stage, analyseur, Laser Output, Line Field, émetteurs `/audio/*`) | Une brique ne voit pas le Stage, et un pointeur ne vise pas l'intérieur d'une autre référence. |
| Briques enregistrées éteintes (Actif éteint, Numero 99) | Les copies maîtres envoient de l'OSC et écrivent des erreurs. |
| Une seule brique MIDI référencée, avec Menu et Numero (remplace 9 copies d'un gabarit) | Avant, un potard Pocket réglait 4 orchestrateurs à la fois, et les copies avaient divergé. |
| Le rapport OSC reste dans chaque orchestrateur (option B) | Une brique ne lit pas les valeurs de son parent. |
| Bus audio par les liens d'AudioLinks, sans outil `AudioBusReceiver` | « Si ça fonctionne pour l'instant, c'est OK » : zéro code. |
| AubioEnergy remplace `AudioEnergyExtractor` | La classe Smode n'existe plus en R15. |
| Bar Phase lit `AubioBands.barPhase` (une mesure de 4 temps) | `beatPhaseSlow` n'existe plus. |
| « BPMx5 » s'appelle « Bar Phase » depuis le 30/12, et le mode Manuel boucle aussi sur 4 temps (avant : 5) | C'est la phase d'une mesure. Les autosaves, les snapshots et `Analyses/` gardent l'ancien nom. |
| Couleur : une humeur chaud/froid, un seul modificateur | Les changements de couleur brusques étaient laids ; un seul endroit à régler. |
| Human Pose en Auto par défaut (30/12, avant : CPU) | Le GPU marche depuis la fin du surcadençage de la VRAM. CUDA seulement si DirectML échoue partout (tu le trouves trop compliqué). |
| Human Pose et StreamDiffusion séparés | « On pollue pas l'un avec l'autre. » |
| StreamDiffusion : notre plugin face au serveur officiel non modifié, Acceleration None | Pas dans l'édition SDK ; TensorRT donne du flou. |
| Tests : niveau 1 seulement ; niveau 2 (comparaison d'images), pilote laser et faux DAC abandonnés pour l'instant | « Ça s'ouvre, pas d'erreur, c'est déjà vraiment pas mal », et la capture est pénible. |
| Les projets de test des plugins dans leur dépôt (`<Plugin>\tests\smode\`) ; les projets faits à la main dans `Tests/` | Ils servent aussi d'exemples minimaux pour comprendre comment les objets se branchent. |
| On garde le nom `Tests/LaserTest.project` | Réponse K3 du 30/12. |
| « Manual Mode » reste une case à cocher, pas une liste Parameters / Manual | Réponse K1 du 30/12 : plus simple, et une liste demanderait un plugin à recompiler. |
| L'Activation peut arriver une image en retard (environ 30 ms) après un changement de Menu | Réponse K2 du 30/12 : imperceptible, plus rapide qu'un geste. |
| Depth Zones : repli sur le CPU si le GPU tombe | Réponse K4 du 30/12 : Engine = Auto par défaut (1f16958). |
| Depth Zones : un nouveau masque sans Depth Source par défaut | Réponse K5 du 30/12 : obliger à pointer vers la Depth Estimation partagée, une seule inférence (1f16958). |
| PC Smode en 192.168.1.200 pour le show | Changer d'adresse demandait trop de travail. |
| 24 images/s partout | Une seule cadence, pas d'avertissement. |
| OscSoftware reste un logiciel à part, organisé par modes | Qu'il dépende des noms envoyés par Smode n'est pas grave pour l'instant ; plus tard, une page web pour téléphone et tablette (PyQt ne sait pas le faire). |
| Config réseau derrière une roue dentée | L'écran est réservé aux données en direct. |
| OscSoftware : on s'arrête à 26 % d'un cœur | Suffisant, sur ton choix du 29/12. |
| Section I de `TestsAFaireALaMain.md` (LED, autres PC) mise de côté | Trop lourde pour l'instant (30/12). |

## 1.13 Travailler sur ce système

Pour une personne ou une IA qui reprend le travail.

- **Les choix de conception sont les tiens :** découpage des plugins, code partagé, noms, organisation des projets. Montre les options et laisse-toi choisir, une question à la fois. Explique ce qu'un changement fait à tes fichiers avant de le planifier.
- **Code des plugins, débogage :** explique la cause et montre le diff avant de modifier, sans code de diagnostic « pour voir ». Propose d'abord un test que tu peux faire dans Smode. Pour un plan déjà approuvé, on avance sans redemander à chaque étape.
- **Tests, essais, mesures :** autonomes, puis compte rendu.
- **Commits :** chaque étape finie est commitée sans demander ; les push sont groupés à la fin. Jamais de fusion, de force-push ni de suppression sans ton accord. Fais un fetch avant de pousser : tu commites aussi depuis l'autre PC.
- **Ne commite jamais tes notes personnelles :** les `CLAUDE.md` des dossiers de plugins, `GRANDMA3_FIXTURE_CREATION.md`, `plugins.md`, `test bands/`, `test laser/`, `*.natvis`, `.graphifyrc`, ni le `CLAUDE.md` et la modification du `.gitignore` d'OscSoftware.
- **Dans les documents pour toi, n'abrège jamais un nom de fichier.** Écris `2DModifierOrchestrator`, pas « 2DMO ».
- **Dans cette bibliothèque (git, avertissements `core.autocrlf`), ne fais jamais de checkout ni de switch.**
- **Ne décris jamais une interface comme « belle » :** montre-la, et c'est toi qui juges.

---

# Partie 2 — Le travail à faire

Chaque point dit quoi faire et pourquoi. Les pièges correspondants sont dans la partie 1.

## 2.1 Tests à la main

La liste complète, avec les gestes, est dans [TestsAFaireALaMain.md](TestsAFaireALaMain.md). Ce qui n'est pas encore coché au 30/12 :

- **B5 :** la sortie vidéo du modèle sur un vrai écran ou projecteur (4096 × 2160, « Main » en haut à gauche). Ce traitement de sortie n'a jamais été vérifié sur une vraie sortie.
- **C1 à C5 :** l'Ordonnanceur pilote la vraie console. Déjà vu marcher avant ; reste à confirmer l'adresse de la console et la carte de l'interface OSC.
- **D1 à D6 :** tes cues grandMA3, sur la console (2.5).
- **F1 à F5 :** l'Ordonnanceur avec la vraie musique, au show. Les états doivent suivre le morceau, et le fader DIMMER doit être plus calme que les visuels.
- **G1 à G6 :** le laser avec le vrai DAC. Le hub laser n'a jamais été essayé avec le DAC.
- **H1 à H8 :** la Pocket et le MidiMix sur ProjetModele. La porte Menu/Numero a seulement été testée avec du MIDI simulé. Vérifie aussi que la Pocket envoie bien le CC 11 (son réglage est gardé dans la Pocket elle-même).
- **I1 à I5 :** les LED et les autres PC. Mis de côté le 30/12. Il faudra créer le device Art-Net « LEDs » pour allumer les Cubes.
- **J1 à J4 :** Depth Zones au show, avec la caméra sur le public.

## 2.2 Projet modèle

- **Faire tenir tout le système dans ProjetModele** (ta demande du 30/12) : les LED qui marchent, la vidéo, des modifications pilotées par la détection de pose, et le laser nourri tantôt par les LED, tantôt par la position des personnes. Le but : toutes les combinaisons disponibles dans le modèle. Commence par là quand tu reprends ProjetModele, et demande avant de restructurer ton projet.
- **Mettre tout ton matériel en 3D dans le modèle :** LED, vidéoprojecteurs, lasers, fixtures grandMA. Pour un spectacle, on copie, on supprime et on ajuste les positions. Les vidéoprojecteurs ne sont pas encore dans le modèle.
- **Tester le collage de `2027/Audio/AudioSystem.project` dans un projet neuf,** puis vérifier que les liens internes survivent au copier-coller. Pas encore testé. Ensuite, le refaire à chaque changement du groupe Audio.
- **Effets Line et StreamDiffusion dans le modèle :** pas encore placés. Les effets Line iraient dans le projet ou dans une future brique d'effets, jamais dans la brique laser.
- **« LedVertical » :** pour s'en servir, allumer le groupe et cocher Send Through DMX sur « BarresLeds » (pas vérifié).
- **La note « Lis-moi » du modèle** dit encore de copier le modèle à la racine de la bibliothèque. C'est dans `2027/` depuis le 23/12 : à corriger.
- **Il manque un projet de test grandMA dans `Tests/`** (tu l'as signalé). `Tests/GrandmaTest.project` en est une copie de TEST2 ; dis si ça te suffit.

## 2.3 Plugins

- **Human Pose en Auto par défaut (ea3b2e3, 30/12) : fait.** DLL construite et test niveau 1 du projet de test de VideoToGeometry passé le 30/12 (0 signal, aucune erreur Human Pose dans le log). Le GPU marche depuis la fin du surcadençage (1.4) : la piste CUDA n'est plus nécessaire pour l'instant.

  D'autres essais Smode de Human Pose restent ouverts (endurance), dont deux blocages au chargement en mode CPU jamais expliqués.
- **Human Pose, détails reportés :** des membres sautent quand les mains sont cachées ; Thick Lines affiche « No Lines Adjacency ».
- **Depth Zones, plus tard :** les zones comme source 2D (pour les LED, le laser, les masques natifs), des limites de zones réglables, une compensation du retard de la profondeur, des réglages de cadrage. Image uniforme découpée au hasard : pas corrigé.
- **StreamDiffusionBridge :** pas encore testés, les changements de réglages en direct depuis l'interface, le redémarrage sur un changement de taille, et la webcam comme source.
- **Licences :** vérifier les licences des données d'entraînement des poids de Human Pose (body7) avant toute vente. DirectML est en maintenance chez Microsoft ; Windows ML est son successeur.
- **AudioReactiveStructureTool :** vérifier qu'écrire un Percentage source à chaque image ne relance pas une reconstruction du pont à chaque image.
- **GrandmaFixtureMapper :** les canaux « fine » 16 bits ne sont plus gérés. Une fixture avec des canaux grossier et fin entrelacés aurait ses canaux G et B mal adressés : vérifier qu'aucune fixture réelle n'a cette disposition.
- **AubioAnalyzer :** « Onset detected » rate environ un tiers des coups. Pas corrigé.
- **Force, rythme, notes : trois sorties au lieu d'une, plus tard (ton idée du 02/01).** Aujourd'hui les trois causes déclenchent le même changement vidéo. Chacune pourrait piloter autre chose (par exemple force = effet, rythme = vitesse, notes = couleur). Les valeurs existent déjà, il manque le choix de ce que chacune pilote.
- **Un bouton pour le mode des bandes :** dans ProjetModele, « Energy mode » d'Aubio Bands n'est relié à aucun bouton MIDI (le CC28 ne règle que l'énergie vidéo).
- **Aubio Structure sur tes morceaux techno :** annote 5 à 10 morceaux de ta vraie utilisation, et passe-les dans le test de 1.11.
- **Un petit modèle appris pour choisir l'état, plus tard.** Essai du 31/12, sur 52 morceaux (jamais testé sur un morceau vu à l'apprentissage), note de séparation sur 100 (50 = hasard) :

  | Question | Les 2 mesures de la règle | 14 mesures | 30 mesures (tout aubio) |
  |---|---|---|---|
  | À fond ou non, techno | 88 | 84 | 86 |
  | À fond ou non, électro | 79 | 82 | 82 |
  | Montée ou pause, électro | 80 | 81 | 81 |

  En techno, plus de mesures n'apporte rien ; en électro, 3 points. La limite, c'est le nombre de morceaux annotés, pas le calcul (un tel modèle coûte presque rien à Smode, 2 décisions par seconde). À reprendre avec 30 morceaux à toi au moins, d'abord pour les **montées** (le point faible), avec l'évolution sur 8 à 16 mesures. En choix de plus dans Smode, à côté de la règle, jamais à sa place.

## 2.4 Laser

- **Essayer le hub laser avec le vrai DAC**, puis calibrer le « Laser Projector » sur « MainSurface » (tests G1 à G6). Pourquoi : rien n'a encore été projeté avec la brique.
- **Deux DAC (plus tard) :** déclarer le second DAC dans la config Engine, ajouter « Laser Output 2 » avec son propre Laser Projector, et une seconde instance de la brique qui vise le même Line Field.
- **Le Line Field aux effets Line sur la vidéo :** aucun effet Line n'est encore branché dans le modèle.
- **Spikes de calibration du laser jamais faits** (sens V de la carte de la surface, `contentArea`). À reprendre si la calibration réelle tombe mal.

## 2.5 grandMA3 et Ordonnanceur

- **Finir le show grandMA3 sur la console** (section D de `TestsAFaireALaMain.md`, éventuellement ensemble) :
  - priorité HTP sur les Sequences 1 et 12 ;
  - fader 202 à 100 % ;
  - un plancher de 30 % pour les WASH et les LYRE dans chaque cue ;
  - Grand Master sur le fader 208 ;
  - plus tard, une vitesse par effet (Speed1, Speed2, Speed3 selon l'état).

  Pourquoi : appliquer tes règles de lumière (calme ≠ noir). Le plan détaillé est dans `Analyses/2026-12-22_GrandMA_PlanV1.md`.
- **Couleurs dans les cues :** le plan V1 dit que la Sequence 1 porte des couleurs et que la Cue 1 de la Sequence 12 contient un preset Color. En HTP, elles se mélangeraient avec celles de Smode. À vérifier sur la console, puis mettre à 0.
- **Points ouverts de la console** (`CUE_RULES.md`) :
  - le Fade d'un Goto remplace-t-il les fades des cues ?
  - la correspondance de fréquence du ShutterStrobe ;
  - le sens de « Face » ;
  - ce qui se passe quand une cue appelée n'existe pas.
- **Les lyres prennent des couleurs bizarres** quand le fader 209 est entre 0 et 1 %. L'idée d'une zone morte (envoyer 0 sous 2 %) n'a jamais été approuvée.
- **V2 de l'Ordonnanceur et des cues :**
  - un noir d'une mesure avant le drop ;
  - garder le nombre de variantes par état après un redémarrage ;
  - un maintien minimum de 8 mesures ;
  - la dérive d'horloge, notée pour plus tard.
- **Splitter washes et lyres en séquences séparées, et des effets par bande audio :** plus tard, après la V1.
- **Master commun à tous les logiciels** (une commande MIDI qui éteint laser, LED et vidéo) : reporté.

## 2.6 OscSoftware, Ordonnanceur et réseau

- **La roue dentée réseau est livrée et poussée le 30/12** (1.9).
  - OscSoftware (a6c1505) : `Widget/NetworkBar.py` et `OscController.py`, tests dans `tests/test_network_bar.py`. Réglages dans la clé QSettings « Penombre / OscSoftware ».
  - Ordonnanceur (e91c893) : `network_endpoints.py`, `network_settings.py` et `network_panel.py`. Réglages dans « Penombre / OrdonnanceurBridge » ; `--osc-ip` / `--osc-port` gagnent sur eux.
  - Piège : une destination donnée par nom de machine est résolue à l'enregistrement, ce qui peut figer la fenêtre quelques secondes si le nom est inconnu.
  - Reste : mettre à jour les README des deux logiciels.
- **OscSoftware sur les autres PC** (test I4) : mettre à jour, lancer `auto_pyuic5.bat`, puis `run.bat`.
- **La page web pour téléphone :** à faire plus tard, à la place du miroir d'images.
- **Optimisations d'OscSoftware écartées** (Smode à 20 Hz, 10-15 images/s, cache des anneaux) : seulement si tu le redemandes.

## 2.7 Tests automatiques

- **Le script de niveau 1 devrait gérer l'absence de ligne `currentProject`,** puisque tu préfères ne pas l'avoir : aujourd'hui il faut l'ajouter et la retirer à la main.
- **Le niveau 2** (comparer une image rendue à une référence) et le faux DAC : seulement si on trouve un moyen simple de récupérer l'image du rendu sans dépendre de l'écran.
- **Mesurer si un orchestrateur éteint envoie encore son rapport OSC** (question restée ouverte dans la fiche du modèle).
- **Tests prévus dans la fiche du modèle, non faits** (N2 à N4 de [ProjetModele_Conception.md](ProjetModele_Conception.md), §5) :
  - écouter 127.0.0.1:13000 pendant l'ouverture : un seul flux par adresse, aucun nom en « 99 » ;
  - ouvrir une copie du modèle : pointeurs toujours remplis ;
  - supprimer un orchestrateur sans toucher AudioLinks : le test doit échouer.

## 2.8 Documents à remettre à jour

- `C:\ProgramData\Smode SDK\src\Plugins\EtherDreamLaser\README.md` : il décrit encore le Line Field et les effets, passés dans VideoFX.
- `C:\Users\PaulE\Documents\CompanyLTD\OrdonnanceurBridge\README.md` : il parle encore de l'exécuteur 1.101 et d'un envoi de `/audio/energy`.
- Le `CLAUDE.md` d'OscSoftware (ta note, non suivie) : pas de `/Smode/ReportAudio`, pas de roue dentée.
- `C:\ProgramData\Smode SDK\src\Plugins\AudioReactiveStructureTool\CLAUDE.md` (ta note) : il dit d'ajouter des déclarations dans `AudioReactiveStructureToolLibrary.h`, alors que ce fichier est généré, et il cite des Detection Filters retirés.
- [CarteDuSysteme.md](CarteDuSysteme.md) : elle décrit Subkultur au 22/12. [ProjetModele_Conception.md](ProjetModele_Conception.md), §4, liste ses retards.

## 2.9 À vérifier

Les doutes trouvés en recoupant les sources. Chacun est à trancher par un test ou par toi.

1. **Le repli de Depth Zones sur le CPU (réponse K4, réglé) :** il n'existe qu'avec Engine = Auto ; c'est le défaut depuis 1f16958 (30/12). Les deux projets de test Depth Zones passent le niveau 1 avec ce défaut. Pas encore vu : une vraie panne de DirectML qui bascule sur le CPU.
2. **La cause des blocages DirectML de Human Pose (réglé le 30/12) :** la VRAM surcadencée, très probablement. Ton essai du 30/12 (Human Pose + Depth Estimation sur le GPU dans Smode) passe. Reste à confirmer que MSI Center était bien en Balanced pendant l'essai.
3. **Le coût CPU d'OscSoftware (réglé) :** le commit ca22351 dit 32 % parce que la mesure tournait sous le profileur (cProfile), qui gonfle le Python ; sans profileur, c'est 26 % d'un cœur sur l'onglet Energy.
4. **L'adresse de la console grandMA3 (réglé) :** c'est bien 192.168.1.199, confirmé le 30/12 ; le « 192.168.1.104 ? » était une erreur de dictée.
5. **« OscGrandMa » quand le PC n'a pas l'adresse .200 :** que le device ne s'ouvre pas est déduit, pas observé.
6. **Une référence Shared = false vers la Depth Estimation** lancerait une seconde inférence : pas vérifié.
7. **Le compteur Invert du rapport OSC** ne bougeait pas quand Invert était déclenché depuis le projet (test H8). Un outil interne porte aussi ce nom.
8. **L'univers donné par le script d'export grandMA** commence-t-il à 0 ou à 1 ? Non confirmé (`2026/GrandMa/Fixtures_Grandma/README.md`).
9. **Les fixtures MS60 sur une image noire** passent en rouge (premier élément de la palette) : normal d'après le code, pas vu sur la console.
10. **La sortie « GrandMaFixtureMapper »** sans résolution réglée (1280 × 720 par défaut, « pixelPerfect ») recadre peut-être au lieu de réduire. En cas de doute, mets la résolution de la content map.
11. **Les liens internes de `2027/Audio/AudioSystem.project`** après un copier-coller : pas testé.
12. **GrandMa3Project n'a pas de README à la racine,** seulement `tests/README.md`. Le `CLAUDE.md` du dépôt des plugins dit de lire « son README.md ».

---

*Document écrit le 30/12/2026, à partir des fichiers, des notes et de la session des 29-30/12. Quand le système change, corrige l'entrée concernée plutôt que d'en ajouter une nouvelle.*
