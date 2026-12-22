# À valider — 22/12/2026

Deux sujets : **1.** l'énergie Aubio dans `AubioReactifSystem.compo`, **2.** les tests niveau 1. Réponds sous chaque question (une lettre ou un mot suffit).

---

## 1. Énergie : remplacer `AudioEnergyExtractor` par `AubioEnergy`

**Rien n'est appliqué.** Le fichier `2026\Audio\AubioReactifSystem.compo` n'a pas bougé.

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
| Les 3 2DModifierOrchestrator (Q8) | ✅ Chacun envoie son propre nom, avec un onglet par orchestrateur dans OscSoftware. |
| OscSoftware | ✅ On garde un logiciel à part, organisé par modes. Qu'il dépende des noms envoyés par Smode n'est pas grave pour l'instant. Plus tard : une passe de design en page web servie par OscSoftware, visible sur téléphone et tablette. |
| Devices DMX | ✅ « Led » devient **« LEDs »**. « Control 2 » est le GrandMA en Art-Net : il pointera sur le device existant **« GrandMaArtNet »**, pas sur un nouveau device. Changement dans Subkultur, que je te montre avant de l'écrire. |
| Fader CC28 | ✅ Remap 0..127 → 0..1 pour choisir les 5 modes au fader. Le nom du mode s'affiche déjà dans OscSoftware (« Energy State »). |
| CDP, CS, CBT | ✅ Change Duo Parameter, Change State, Change Bank Trigger. On verra à l'étape 4 s'ils servent encore avec l'orchestrateur AudioBands. |
| Entrée audio d'AubioAnalyzerDevice | ✅ C'est la même que celle de l'ancien extracteur. |
| `.gitignore` | ✅ On garde « tous les `*.md` ignorés », plus une exception pour les README des dossiers `tests`. |
| StreamDiffusionBridge | ⏳ Tes tests manuels, puis la fusion de la branche. |

Il ne reste aucune question ouverte dans cette section.
