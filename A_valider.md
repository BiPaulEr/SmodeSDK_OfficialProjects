# À valider — 22/12/2026

Sections 1 à 3 : l'énergie Aubio, les tests niveau 1 et tes réponses sur la carte (tout est réglé). **Section 4 : les décisions de la fin du 22/12** (brique MIDI, règles de passage des valeurs, nettoyage de Subkultur). **Section 5 : ce que les tests ont montré, et les 17 choix à faire.**

---

## 1. Énergie : remplacer `AudioEnergyExtractor` par `AubioEnergy`

✅ **Appliqué le 22/12** (commit 059eeac), puis complété : bande 30–5000 Hz, CC28 sur les 5 modes, Bar Phase lu sur `AubioBands.barPhase`. Ce qui suit est la proposition d'origine.

Fichiers de la proposition :
- Rapport détaillé : `C:\Users\PaulE\AppData\Local\Temp\claude\3b3c463b21280e40\39d4fb2a-563b-4121-b897-609ffe9da8af\scratchpad\energie_aubio\rapport.md`
- Diff : `C:\Users\PaulE\AppData\Local\Temp\claude\3b3c463b21280e40\39d4fb2a-563b-4121-b897-609ffe9da8af\scratchpad\energie_aubio\AubioReactifSystem.compo.diff`

### Ce qui change (4 endroits du fichier)

| Où | Avant | Après |
|---|---|---|
| L'objet du calque « Energy » | `AudioEnergyExtractor` | `AubioEnergy`, même UUID, lit l'AubioAnalyzerDevice déjà présent dans la compo |
| Lien « EnergyOutputToEnergyExtractor » (vers Energy, Energy For Video Speed, StandardDeviation → EnergyChgtDetector) | source `outputEnergyPercentage` | source `energy` |
| Lien MIDI Mix CC28 | `stateFromPercentage` | `energyMode` |
| Rapport OSC `/Smode/ReportEnergy`, entrée « Energy State » | `state` | `energyModeName` (mêmes textes) |
| Lien « MusicMeanExtractor » (spectre 22–5069 Hz vers l'ancien objet) | présent | **supprimé** : AubioEnergy lit lui-même l'analyseur |

**Subkultur ne change pas.** Il se branche sur « Energy » et « EnergyChgtDetector » par leur nom, et ces deux paramètres restent.

**Les logiciels qui reçoivent l'OSC ne changent pas non plus** (vérifié dans leur code le 22/12) :
- OscSoftware lit `/Smode/ReportEnergy` par clé. « Energy State » reste un texte, avec les mêmes noms de mode. « Energy » reste entre 0 et 1.
- OrdonnanceurBridge reçoit `/audio/section_change`, `/audio/bpm` et `/audio/energy` (coupé). Les adresses, les paramètres d'origine et les échelles sont les mêmes. Seul le rythme des changements de section peut bouger, et il reste limité à moins d'un par seconde.

### Réglages repris de l'ancien objet

- Mode « ultra pulse + decrease » : c'est celui qui était réglé.
- Attack 33 ms, release 75 ms, 6,7 s et 3,3 s : ce sont les anciens réglages, convertis en temps.
- Fenêtre de niveau -50 à 0 dB. Recopier le -17,5 dB de l'ancien spectre collerait l'énergie à 1, et le détecteur de changement ne se déclencherait plus.

### Ce qui sera différent

- AubioEnergy mesure **toute la bande**, pas 22–5069 Hz. En principe l'écart est faible (l'énergie d'un morceau vient surtout du grave et du médium), mais il faut l'écouter.
- Le réglage `sensitivity = 3` disparaît, il n'a pas d'équivalent.
- Le rythme des EnergyChgtDetector peut changer. Si besoin, on retouche le facteur d'écart-type (3 dans Subkultur).
- Festival.project charge la même compo : il change de la même façon.

### Tes réponses

> **22/12 : d'accord pour tous les changements, mais on garde la bande 22–5000 Hz.** AubioEnergy ne sait pas le faire aujourd'hui, il faut modifier le plugin. Voir Q6 et Q7 ci-dessous. Le diff sera refait en conséquence avant d'être appliqué.

- **Q6. Comment garder la bande ?** ✅ **22/12 : a).** AubioEnergy mesure lui-même la bande, et le lien MusicMeanExtractor est supprimé.
  - a) **(recommandé)** Ajouter une bande de fréquences, bas/haut, à AubioEnergy. Elle est calculée sur le spectre en 32 bandes que l'analyseur calcule déjà pour AubioBands. L'énergie de la bande garde la même échelle en dB et les mêmes modes. Limite : ce spectre commence à 30 Hz, donc la bande serait 30–5000 Hz (sous 30 Hz, il n'y a presque rien). Par défaut, toute la bande, pour ne rien changer ailleurs.
  - b) Garder le lien Smode « MusicMeanExtractor » (22–5069 Hz, qui marche toujours en R15) et ajouter une entrée de valeur à AubioEnergy. C'est exactement l'ancienne mesure, sur la même entrée audio qu'avant. Mais AubioEnergy aurait deux façons de recevoir le son, et dépendrait d'un lien Smode.
- **Q7. `sensitivity` :** ✅ **22/12 : abandonné.** C'était un ancien réglage, oublié là. Pas de réglage « punch ».

- **Q1. J'applique ce diff ?** (oui / non)
- **Q2. Le lien MusicMeanExtractor :** a) le supprimer (proposé) · b) le garder désactivé, pour mémoire
- **Q3. Le fader CC28 du MIDI Mix :** ✅ **22/12 : b), avec un Remap.** a) comme avant, sans Remap : toute valeur ≥ 1 donne « ultra pulse + decrease » · b) ajouter un Remap 0..127 → 0..1 pour choisir les 5 modes au fader
- **Q4. Toute la bande au lieu de 22–5069 Hz,** ça te va ? (oui / non → on regarde AubioBands)
- **Q5. `AudioReactifSystem.compo`** (l'ancienne compo, chargée par MainReferenceProject) a le même objet mort. Il faudrait y ajouter un AubioAnalyzerDevice. a) on le fait ensuite · b) on laisse
- ❔ **À vérifier par toi :** l'AubioAnalyzerDevice écoute bien la même entrée audio que l'ancien objet. Je n'ai pas pu le vérifier depuis les fichiers.

Après application, je relance Subkultur. Les 6 lignes du log liées à l'énergie (`Could not find class "AudioEnergyExtractor"`, `Compo loading failure`, etc.) doivent disparaître. `beatPhaseSlow`, `restartWithActivation` et le MIDI Mix resteront : ce sont d'autres problèmes.

---

## 2. Tests niveau 1 (nuit du 21 au 22/12)

Rapport détaillé : `C:\Users\PaulE\AppData\Local\Temp\claude\3b3c463b21280e40\39d4fb2a-563b-4121-b897-609ffe9da8af\scratchpad\tests_niveau1\rapport.md`

### Résultats

| Projet | Résultat | Remarque |
|---|---|---|
| EtherDreamLaser (pilote : image → Line Field → effets Line → Laser Output) | ✅ réussi | La capture de référence est faite. Sans DAC, aucun point projeté : c'est normal. |
| VideoFX | ✅ réussi | |
| VideoToGeometry | ✅ réussi | |
| AubioAnalyzer | ✅ réussi | |
| AudioReactiveStructureTool | ✅ réussi | |
| LiveControlTools | ✅ réussi | |
| GrandmaFixtureMapper | ✅ réussi | ⚠️ Ses erreurs de CSV et de JSON ne vont pas dans le log (seulement dans `mapperStatus`) : le niveau 1 ne les voit pas. |
| StreamDiffusionBridge | ✅ réussi | Le serveur Python n'a pas démarré. |
| **Subkultur** | ❌ échoue, comme prévu | 55 lignes, voir ci-dessous. |

**Subkultur** : on retrouve la liste de la section 6 de la carte, avec 1 classe introuvable (`AudioEnergyExtractor`), 5 variables inconnues, 5 liens sans source, 15 cibles déconnectées et 4 « loading failure ».
- **Nouveau** : des erreurs dans la partie Topology de Subkultur, restée au format R14. Elles devraient disparaître quand on réenregistrera en R15.
- **Nouveau** : « 30th movie look : Rasterizer Empty resolution », une compo sans résolution. Il faut trouver où elle est.
- **Disparu** : le blocage du mp4 (SmodeVideo en lecture seule).
- **À expliquer** : 18 « UID Conflict » cette fois, contre 34 au premier comptage.

Aucun fichier de projet n'a été modifié par les tests (vérifié par hash, Subkultur compris). Aucun fichier suivi par git n'a changé.

### Ce qui a été construit (non commité)

- Le script commun `tests\SmodeProjectTest.ps1`, à la racine du dépôt des plugins. Exemple : `pwsh -NoProfile -File tests\SmodeProjectTest.ps1 -Project VideoFX\tests\smode\VideoFXTest.project`. Il renvoie 0 si le test réussit, 1 sinon.
- Un projet par plugin dans `<Plugin>\tests\smode\`, avec ses données (images, CSV et JSON de test).

### Tes réponses

- **T1. Emplacement et noms** : `<Plugin>\tests\smode\<Plugin>Test.project`. Le sous-dossier `smode` existe parce que `<Plugin>\tests\` contient déjà des tests C++. (ok / autre)
- **T2. La bibliothèque `PluginTests`** dans la config Asset reste en place ? Smode n'ouvre un projet que depuis une bibliothèque : un chemin absolu ne marche pas. Le script copie le projet du dépôt dans `C:\Users\PaulE\AppData\Local\SmodeProjectTest\PluginTests`, puis Smode l'ouvre de là. (oui / non)
- **T3. 24 images/s** : les projets de test sont réglés à 24 images/s, comme le moteur. Sinon Smode avertit, et le test échoue. a) on garde ça · b) le script ignore cet avertissement
- **T4. GrandmaFixtureConfig** : on fait écrire ses erreurs de CSV et de JSON dans le log ? C'est une modification du plugin. (oui / plus tard)
- **T5. Niveau 2** : la capture actuelle prend toute la fenêtre, interface comprise. Ce n'est pas assez stable pour comparer deux images. a) capturer seulement le rendu (à trouver comment) · b) plus tard
- **T6. Le générateur de projets** (`make_project.py` et ses modèles) est dans un dossier temporaire. On le range dans le dépôt, sous `tests\` ? (oui / non)
- **T7. Commit** : je te propose une branche `feature/e2e-tests` depuis master, avec le script et les 8 projets. (oui / non)

> **Réponses du 22/12 :**
> - **T3** : 24 images/s partout. **En plus**, le script ignore l'avertissement de fréquence : son travail est de vérifier les plugins, pas la config. ✅ fait dans le script.
> - **T4** : oui. GrandmaFixtureConfig écrira ses erreurs de CSV et de JSON dans le log de Smode. C'est une modification du plugin, je te montre le code avant.
> - **T5** : plus tard, et seulement si on trouve un moyen simple de récupérer l'image qui sort du rendu, sans dépendre de l'écran.
> - **T6** : oui. ✅ Le générateur est rangé dans le dossier `tools\` du dépôt, qui contenait déjà `check_plugin_classes.py` : `tools\make_smode_project.py`. Chaque modèle est à côté de son projet, dans `<Plugin>\tests\smode\`.
> - **T7** : oui, une branche `feature/e2e-tests`, partie de la branche StreamDiffusion (on fusionnera quand tout sera prêt). Commitée le 22/12, pas poussée.
> - **Bibliothèque PluginTests** : elle reste dans `AppData\Local\SmodeProjectTest\PluginTests`. C'est une copie temporaire, que chaque essai écrase (décidé le 22/12).
> - **Projets** : un projet de test par plugin, plusieurs si un plugin a des choses vraiment différentes à tester.
> - **T1 et T2** : ✅ réglés (voir « Projets » et « Bibliothèque PluginTests » ci-dessus).

---

## 3. Tes réponses du 22/12 sur les questions de la carte

| Sujet | Décision |
|---|---|
| `/audio/energy` vers l'Ordonnanceur | ✅ Ce n'est pas une question : ça dépend de ta config de test. On n'y touche pas. |
| Fichiers audio | ✅ Tout passe à AubioEnergy. MainReferenceProject chargera `AubioReactifSystem.compo` à la place de l'ancien `AudioReactifSystem.compo` (décidé le 22/12). |
| Fréquence d'images | ✅ 24 images/s, y compris Subkultur, qui est à 25 aujourd'hui. |
| Adresse du PC | ✅ On **garde 192.168.1.200** pour le show. Seule la Topology de Subkultur est à remettre sur cette adresse. |
| AudioBands | ✅ Va dans `AubioReactifSystem.compo` : tout l'audio à un seul endroit, exposé en paramètres aux parents, puis relié par des liens. |
| Les 3 2DModifierOrchestrator (Q8) | 🔁 Revu le 22/12 au soir : pas de nom réglé à la main (« on garde le défaut »). Le nom viendra du **Numéro** de la brique MIDI (section 4), par exemple « 2D Modifier 2 ». |
| OscSoftware | ✅ On garde un logiciel à part, organisé par modes. Qu'il dépende des noms envoyés par Smode n'est pas grave pour l'instant. Plus tard : une passe de design en page web servie par OscSoftware, visible sur téléphone et tablette. |
| Devices DMX | ✅ « Led » devient **« LEDs »**. « Control 2 » est le GrandMA en Art-Net : il pointera sur le device existant **« GrandMaArtNet »**, pas sur un nouveau device. Changement dans Subkultur, que je te montre avant de l'écrire. |
| Fader CC28 | ✅ Remap 0..127 → 0..1 pour choisir les 5 modes au fader. Le nom du mode s'affiche déjà dans OscSoftware (« Energy State »). |
| CDP, CS, CBT | ✅ Change Duo Parameter, Change State, Change Bank Trigger. **Toujours utiles** (22/12 au soir) : les déclenchements par probabilité, et les boutons manuels pour changer en direct. |
| Entrée audio d'AubioAnalyzerDevice | ✅ C'est la même que celle de l'ancien extracteur. |
| `.gitignore` | ✅ On garde « tous les `*.md` ignorés », plus une exception pour les README des dossiers `tests`. |
| StreamDiffusionBridge | ⏳ Tes tests manuels, puis la fusion de la branche. |

Il ne reste aucune question ouverte dans cette section.

---

## 4. Décisions de la fin du 22/12

### Règles pour relier les fichiers entre eux

| Règle | Décision |
|---|---|
| Une valeur calculée par un fichier référencé (vitesse, énergie, BPM…) | ✅ Le fichier la **publie** comme paramètre exposé, et le parent la relie dans ses liens. Les pointeurs exposés servent **seulement pour les objets** : Laser Output, Line Field, AubioBands. |
| Une erreur quand il manque quelque chose | ✅ **Obligatoire** (un objet sans lequel la brique ne marche pas) = pointeur, et l'erreur s'il est vide est voulue. **Facultatif**, avec une valeur par défaut qui marche (Numéro, probas) = valeur, sans erreur. |
| Les liens « morts » | ⚠️ Certains sont voulus, quand c'est le parent qui doit les remplir. On vérifie avant de supprimer. |

### Brique MIDI partagée (remplace les 9 copies du template MIDI)

- ✅ **Un seul fichier, `OrchestratorMidi.compo`**, référencé (et non copié) dans chaque orchestrateur : 2DModifierOrchestrator, Led_160_400_Vertical_Orchestrator…
- ✅ Chaque instance a un **Numéro**, tapé dans le projet. Le paramètre « Numéro » de l'orchestrateur le transmet à la brique : ce lien est fait une seule fois, dans le fichier de l'orchestrateur.
- ✅ Un potard **Menu** : la brique ne laisse passer le MIDI que si Menu = Numéro. Les autres instances gardent leurs valeurs. **Numéro 0 = suit toujours tout le MIDI** (réglage par défaut, comme aujourd'hui).
- ✅ **Essai réussi dans Smode (22/12), sans code de plugin.** On a testé 3 instances, avec les Numéros 1, 2 et 0, dont deux sur une content map jamais affichée :
  - la brique imbriquée dans le .2dm tourne ;
  - chaque instance garde son Numéro ;
  - seule l'instance choisie par le Menu bouge, la 0 bouge toujours, et les autres gardent leur dernière valeur ;
  - aucune ligne d'erreur dans le log.
  - Le MIDI était simulé, faute de contrôleur. Un test avec le vrai Pocket reste à faire.
- ⚠️ **Découverte : les « copies maîtres » tournent aussi.** Pour chaque fichier référencé, Smode fait tourner une copie de plus, avec les valeurs par défaut du fichier, et elle envoie aussi son OSC. Si le Numéro par défaut du fichier vaut 0, cette copie suit tout le MIDI et envoie des rapports en double. Le défaut à enregistrer dans les fichiers est à décider, voir la fiche de conception.
- ⏳ Fiche de conception courte à valider, avant de construire.

### Ordre des chantiers du nouveau projet de référence

1. Brique MIDI partagée.
2. Bus audio : AudioBands dans `AubioReactifSystem.compo`, liens audio qu'on ne refait plus à la main.
3. Laser : Laser Output et Line Field dans le projet, avec des pointeurs vers les briques.
4. Rapports OSC : un nom par instance (tiré du Numéro), l'onglet d'OscSoftware qui suit le menu.
5. Le projet modèle : **un modèle complet** que tu copies pour chaque spectacle, puis tu supprimes ce qui ne sert pas. **À l'intérieur, tout est en références**, pour que les mises à jour arrivent partout. Les réglages propres à un spectacle vivent dans le projet copié, jamais dans les briques.

### Autres décisions

| Sujet | Décision |
|---|---|
| MainReferenceProject | ✅ Charge `AubioReactifSystem.compo` (commit fe01452) : vitesse « Energy -> Speed », BPM en Manual. Le tempo est à retaper (156 au lieu de 94). Ses vieilles briques (`Led_16_40_Vertical.compo`, `VideoModifier.2dm`) ne se chargent plus en R15 : on ne les répare pas, le nouveau projet de référence les remplace. |
| Rapport « Report Speed » | ✅ « Speed Manual » lit maintenant la vraie vitesse manuelle. « BPM  Speed Factor » était juste. OscSoftware ne change pas. |
| Lecteurs de Bad TV et Glitch Shifter | ✅ Ligne `tempo` vide de R14 supprimée : ils rechargent tes réglages. Tu règles Glitch Shifter toi-même. |
| Tests niveau 2 (capture d'image), pilote laser, faux DAC | ⏸️ Abandonnés pour l'instant : « ça s'ouvre sans erreur », c'est suffisant. |
| Commits | ✅ Dès qu'un travail en vaut la peine : commit **et** push, sans demander. Jamais de fusion de branches sans te demander. |
| OscSoftware | ✅ Onglets dynamiques (un onglet apparaît au premier rapport reçu), commités et poussés. Le miroir web aussi. |

### À faire de ton côté, quand tu as le PC

- Créer le device Art-Net **« LEDs »** (node des Cubes).
- Réenregistrer Subkultur en R15 : efface les 3 lignes de Topology au format R14.
- ~~Créer un Laser Output dans Subkultur~~ : fait le 22/12, Subkultur passe par `2027/Laser/LaserBrique.compo` (voir section 6).
- Retaper le tempo dans MainReferenceProject.
- Tester StreamDiffusionBridge à la main, puis on fusionne les branches.
- Ouvrir le port 8765 du pare-feu, si tu utilises le miroir web.
- Essayer la brique MIDI avec le vrai Pocket, une fois construite.

## 5. Ce que les tests du 22/12 ont montré, et les choix à faire

### Tests dans Smode (copies maîtres, laser)

- ❌ **Subkultur envoie des rapports en double, aujourd'hui.** La copie maître de chaque fichier référencé envoie son OSC avec **le même nom** que l'instance, mais avec les valeurs du fichier :
  - le rapport BPM alterne entre « Aubio » (le vrai) et « Manual » à 156 (le fantôme) ;
  - l'onglet Speed d'OscSoftware affiche à 97 % le fantôme ;
  - deux analyses aubio tournent en même temps ;
  - il y a un 4ᵉ « 2D Modifier » et un 2ᵉ « Led 16x40 », avec les probas du fichier.
- ✅ **Une copie maître n'est dessinée qu'une fois**, au chargement : pas de coût GPU continu. Ses outils, liens et OSC tournent quand même à chaque image.
- ✅ **Laser : le pointeur Laser Output passe** du projet dans une brique référencée (« Missing Laser Output » disparaît).
- ⚠️ **Une copie maître écrit aussi ses erreurs.** Tout ce qui signale un pointeur vide (Laser Renderer, futur récepteur audio) doit donc être **éteint dans le fichier**, et allumé par l'instance.

6 lancements de Smode (Subkultur, une sonde de rendu, le laser), aucun fichier suivi modifié.

### Choix à faire (ma recommandation entre parenthèses)

**Général**
1. Les briques sont **enregistrées éteintes** : Numéro 99 par défaut dans les fichiers (= n'écoute pas le MIDI, n'envoie pas de rapport), au lieu de 0. Tu tapes le Numéro à chaque import ; 0 garde son sens « suit tout », tapé à la main. *(Oui. Sinon chaque fichier suit tout le MIDI en fantôme.)*
2. Corriger Subkultur tout de suite : un interrupteur « Actif » dans `AubioReactifSystem.compo`, éteint dans le fichier, allumé dans Subkultur et MainReferenceProject. *(Oui : plus de BPM qui alterne, plus de 2ᵉ analyse.)*

**Brique MIDI**
3. Portée : A = seulement le MIDI ; B = aussi la rampe Bar Phase, Inter, Rep. *(A.)*
4. Le potard Menu : lu une seule fois, dans le projet, puis passé à chaque brique. Quel contrôle ? *(MidiMix CC61, comme en 2025, en 5 zones : Menu 1 à 5. Menu 0 = aucune instance numérotée ne bouge.)*
5. Les contrôles MidiMix des LED passent aussi par le Menu. *(Oui.)*
6. CC22 (Bank Selector) devient une sortie 0..1 pour tous les orchestrateurs. *(Oui.)*
7. Renommer les paramètres croisés : CC9 « Invert » pilote Shape, CC10 « Modificator » pilote Invert, CC27 « CDP » pilote CS. *(Oui. Si un nom sert de clé OSC, OscSoftware suit dans le même commit.)*
8. Le noteOff 22 sans cible : à quoi servait-il ? *(Sinon je le supprime.)*

**Rapports OSC**
9. Nom fabriqué dans Smode (« 2D Modifier 2 »), clé `Numero` dans le JSON, et le projet envoie Menu sur `/Smode/ReportGeneral`. *(Oui.)*
10. Numéro unique dans tout le show, tous types confondus. *(Oui : un seul potard Menu vise un seul orchestrateur.)*
11. « Tab Automatic » coché au démarrage d'OscSoftware. *(Oui.)*
12. Fusionner `feature/dynamic-tabs` dans le master d'OscSoftware. *(Oui, au moment de construire.)*

**Bus audio**
13. AubioBands et l'analyseur sortent de la compo et vont dans le projet (un pointeur ne peut pas viser l'intérieur d'une autre référence). Ensuite : C1 = un nouvel outil `AudioBusReceiver` dans le plugin AubioAnalyzer, un seul pointeur par brique pour tout l'audio ; B = zéro code, un pointeur vers AubioBands et les liens Energy/BPM faits par le parent. *(C1.)*
14. Subkultur passe au bus tout de suite. *(Non : il garde ses liens ; on le migre après un test complet du nouveau projet de référence.)*

**Laser**
15. Montage : un « LaserHub » sur une content map « Laser » avec une petite sortie vidéo active, et les effets Line dans des briques séparées qui pointent vers le Line Field du projet. *(Oui. Pas de laser dans les orchestrateurs.)*
16. Combien de DAC au maximum ? Une source à la fois ou plusieurs mélangées ? Effets Line hors du cadre Main ? RS Laser revient-il ? *(Je suppose : 1 DAC, une source à la fois, cadre Main, pas de RS Laser.)*
17. Ajouter à git `2026/Laser/TESTLASER_R15.project` et `people.jpg` (2,5 Mo, ton seul montage laser complet qui marche). *(Oui. Pas le `TESTLASER.project` R14 de 7,9 Mo à la racine.)*

### Tes réponses

| N° | Réponse |
|---|---|
| 1 | ✅ Numéro 99 par défaut dans les fichiers. |
| 2 | ✅ Fait (220e552). L'interrupteur « Actif » éteint la copie maître de la compo audio, qui envoyait le BPM « Manual » et faisait la 2ᵉ analyse. Il est allumé dans Subkultur, MainReferenceProject et Festival (Festival n'est pas suivi par git). Mesuré sur Subkultur : le BPM ne vient plus que d'« Aubio », Speed passe de 24,7 à 0,7 message/s, et il n'y a plus qu'un seul émetteur Energy. **Un projet qui utilise `AubioReactifSystem.compo` doit avoir Actif allumé, sinon son audio reste éteint.** |
| 3, 5, 7, 9, 10, 11 | ✅ Comme recommandé. |
| 4 | ✅ Le Menu est lu une seule fois, dans le projet. ✅ (22/12 au soir) Potard : **Pocket CC 11** pour l'instant, ce n'est pas important. Ce qui compte : le contrôle du Menu (device et CC) se règle **à un seul endroit du projet**, pour que tu le changes facilement plus tard. |
| 6 | ✅ Le CC22 reste Bank Selector, dans la brique (soumis au Menu), de 0 à 1 pour tous les orchestrateurs. |
| 8 | ✅ Le noteOff 22 est supprimé, il ne vise plus rien. |
| 12 | ✅ Fusionné : le master d'OscSoftware est à 7cd7b8b (onglets dynamiques et miroir web). |
| 13 | ✅ (22/12 au soir, après `Analyses/2026-12-22_BusAudio_et_HubLaser.md`) On garde **B** : les liens d'AudioLinks, zéro code. L'outil `AudioBusReceiver` est mis de côté : « si ça fonctionne pour l'instant, c'est OK ». |
| 15 | ✅ Pas de laser dans les orchestrateurs : ils gèrent le flux ; le laser prend sa source dans la LED aujourd'hui, dans Human Pose plus tard. ✅ (22/12 au soir) Le hub, c'est `2027/Laser/LaserBrique.compo` : on le garde, et le laser reste dans Main. Dans le projet modèle, le hub est à sa place dès le départ. |
| 16 | ✅ Un seul DAC pour l'instant. |
| 17 | ✅ Au bon endroit, avec un nom cohérent avec les autres projets de test. Le nom reste à valider. |

## 6. Fin du 22/12 : laser de Subkultur, rapports Mode, lumière grandMA

### Ce qui est fait (commité, pas encore poussé)

| Sujet | État |
|---|---|
| Laser de Subkultur | ✅ Passe par `2027/Laser/LaserBrique.compo`, avec « Laser Output 1 », « Line Field » et « Laser Projector » dans le projet (79a37ed). Plus d'erreur « Missing Laser Output ». Pas encore testé avec le vrai DAC. |
| Énergie au chargement | ✅ AubioEnergy publie sa valeur dès son activation : l'énergie sauvée dans le fichier ne reste plus figée (plugin, 31f78c4). |
| OscSoftware | ✅ Passe 3 (en-têtes teintés) fusionnée dans le master (e2e8206). Le sélecteur Parameters / Manual lit la clé `Mode`. |
| Rapports des orchestrateurs | ✅ Clés `Mode` et `Activation` dans les 4 orchestrateurs (8ff7cb9, d575a61). Subkultur n'a pas eu besoin d'être modifié. |
| Ordonnanceur | ✅ Exécuteur 202, 2 variantes pour AMBIANCE et BREAK, Speed2 = BPM÷2 et Speed3 = BPM÷4. Fusionné dans le main (voir le point 3). |
| Show grandMA | ✅ État des cues et ce qu'il faut y changer : `Analyses/2026-12-22_GrandMA_PlanV1.md`. **Tu modifies les cues toi-même.** |
| Projet modèle | ✅ `ProjetModele.project` (96b75bc), construit selon `ProjetModele_Conception.md`. Il contient l'audio, le menu MIDI (Pocket CC 11), les 4 orchestrateurs (2 allumés, les 2 « Bands » éteints), le hub laser, la Stage, la config de fixtures de Subkultur et les sorties. Il s'ouvre sans erreur dans Smode. Sa config de fixtures a le même identifiant que celle de Subkultur, donc la sortie grandMA du PC marche dans les deux. Pour un spectacle : tu copies le dossier, puis tu supprimes ce qui ne sert pas. |

### À valider

1. **Mode « Manual »** : aucun interrupteur ne coupe aujourd'hui les déclenchements automatiques. La règle choisie : Mode vaut « Manual » quand les 5 probabilités (CDP, CS, CBT, Invert, Shape) sont à 0, « Parameters » sinon. Avec les valeurs des fichiers, Mode vaut « Parameters ». *(Ça te va, ou tu veux un vrai interrupteur ?)*
2. **Activation** : « active » quand Menu = Numero, ou quand Numero = 0. Un orchestrateur au Numero 0 envoie donc toujours « active ». Au chargement et à chaque changement de Menu, la valeur peut arriver une image en retard (environ 30 ms).
3. ✅ Fusionné et poussé : le main de l'Ordonnanceur contient `feature/energy-fader-filter` et ton onglet Direct, plus le correctif d'un import manquant (406048b).
4. ✅ Branche `feature/grandma-show-v1` supprimée. `feature/test-loop` est fusionnée dans le main de GrandMa3Project (a633217).
5. ✅ Le Mode est un vrai interrupteur (87b3f76). C'est une case à cocher exposée, « Manual Mode », dans les paramètres principaux des 4 orchestrateurs. Décochée par défaut, elle donne Parameters, comme avant. Cochée, elle coupe les 2 entrées des déclenchements automatiques (Energy Chgt Detector et Bar Phase), sans toucher aux probabilités ; les boutons MIDI marchent toujours. Le rapport OSC envoie « Parameters » ou « Manual ». Testé dans Smode : 0 déclenchement automatique en Manual, ils repartent au retour. À valider par toi :
   - Une case à cocher te va ? Une vraie liste « Parameters | Manual » demanderait un plugin à recompiler.
   - ❔ Non vérifié : quand « Invert » est déclenché depuis le projet, le compteur Invert du rapport n'a pas bougé (un outil interne porte aussi ce nom). Les boutons MIDI ne sont pas concernés.
6. **Projet modèle** : à regarder une fois dans Smode.
   - ❔ Non vérifié sur une vraie sortie : le traitement de la sortie vidéo (4096×2160, Main en haut à gauche).
   - Le Numéro, le Menu et le CC du Pocket se règlent chacun à un seul endroit, dans le projet copié.

### À faire de ton côté

- Dans les cues : un plancher de dimmer WASH (30 % minimum) et LYRE dans chaque cue, et les effets liés à Speed1, Speed2 ou Speed3 selon l'état.
- Sur la machine .199 : vérifier l'adresse de l'interface OSC (Menu → In & Out → OSC). Ici, elle était à 0.0 parce que la préférence vise 10.0.0.0/8.
- Essayer la brique MIDI et Activation avec le vrai Pocket.
