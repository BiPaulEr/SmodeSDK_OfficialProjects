# Fiche de conception : le projet modèle

22/12/2026. ✅ **Validée le 22/12 au soir**, avec les 4 recommandations du §4 : `ProjetModele.project` à la racine, construit de zéro, les 4 orchestrateurs, les fichiers de fixtures de Subkultur.

**23/12 : le modèle et ses briques sont dans `2027/`.** Le dossier `2027/` reçoit le travail nouveau : `2027/ProjetModele.project` à sa racine, les briques dans `2027/Audio`, `2027/2DModifier`, `2027/Laser`, `2027/Led`, `2027/Utility` et `2027/GrandMa`. Subkultur, Festival et MainReferenceProject sont d'anciennes versions, qui ne serviront plus à terme. Ils pointent eux aussi vers les briques de `2027/`. Les projets de test restent dans `Tests/`, à la racine.
Sources : `A_valider.md` §4 à §6 et tes réponses, `OrchestratorMidi_Conception.md`, `LaserBrique_Conception.md`, `MainReferenceProject_README.md`, `CarteDuSysteme.md`, `Analyses/` (bus audio et hub laser, rapports OSC, plan grandMA V1, laser), et les fichiers `Subkultur.project`, `Tests/AudioTest.project`, les briques de `2026/`.

## 1. But

- Un modèle complet du show, déjà branché : audio, MIDI, orchestrateurs, laser, lumière, OSC.
- Toutes les briques y sont **en référence** : une correction de brique arrive dans tous les spectacles.
- Les réglages d'un spectacle vivent dans **sa copie** du modèle, jamais dans les briques.

**Réussi si** un nouveau spectacle se résume à : copier, supprimer, régler quelques valeurs, jouer. Le test niveau 1 passe sur la copie.

**Ta cible (23/12) :** le modèle contiendra, en 3D, tout ton matériel : les LED, les vidéoprojecteurs, les lasers et les fixtures grandMA. Pour un spectacle, tu copies le modèle, tu supprimes ce qui ne sert pas et tu ajustes les positions 3D.

Règles reprises telles quelles (décidées) :
- le projet possède l'infrastructure : sorties, Stage, analyseur, Laser Output, Line Field, émetteurs `/audio/*`. Les briques reçoivent des pointeurs et renvoient des images et des valeurs ;
- une valeur calculée passe par un paramètre exposé et un lien du parent. Un pointeur sert seulement pour un objet, et ne vise jamais l'intérieur d'une autre référence ;
- tout ce qui agit seul est enregistré éteint dans le fichier de la brique (Numero 99, Actif éteint), à cause des copies maîtres. L'instance l'allume ;
- 24 images/s.

## 2. Ce qu'il contient

| Élément | Où | Relié à | Par défaut dans le modèle |
|---|---|---|---|
| « Aubio Analyzer » (AubioAnalyzerDevice) et « Aubio Bands » | projet, outils de « Show » | Aubio Bands lit l'analyseur | frame 1024, hop 256 (Subkultur) |
| `2027/Audio/AubioReactifSystem.compo` | brique, calque « Audio » sur Main | pointeurs Analyzer, Analyzer BPM (bpm de l'analyseur), Audio Bands Bar Phase (barPhase d'Aubio Bands) | **Actif allumé**. BPM = Aubio, vitesse = Bar Phase -> Speed, Standard Deviation Factor 3 |
| Banque de liens « AudioLinks » (option B, pas d'AudioBusReceiver) | projet | Energy, Bar Phase, EnergyChgtDetector → les 3 entrées de chaque orchestrateur. Energy, BPM, EnergyChgtDetector → les 3 émetteurs `/audio/*`. Speed → vitesse de la timeline | tout allumé, sauf Speed → timeline (éteint, comme Subkultur) |
| Devices « Pocket Control » et « MidiMix » | config Engine de la machine | — | — |
| Le Menu : banque « Menu » (Menu, Menu MIDI brut, états Menu 1 à 5) et banque de liens « Menu MIDI » | projet, outils de « Show » | **un seul lien** : Pocket CC 11 → 5 zones → Menu. Menu → « Menu » de chaque orchestrateur | Menu enregistré à 0 : personne n'écoute avant le 1er mouvement du potard |
| `2027/Utility/OrchestratorMidi.compo` | brique, **dans** chaque orchestrateur, jamais dans le projet | reçoit Numero et Menu de son orchestrateur | Numero 99 dans le fichier |
| `2027/Led/Led_160_400_Vertical_Orchestrator.compo` | brique, dans l'élément partagé « LED16x400 » | 3 liens d'AudioLinks, cible du Menu | **Numero 2**, Manual Mode décoché, probas 0,5 / 0,2 / 0,1 |
| `2027/2DModifier/2DModifierOrchestrator.2dm` | brique, modificateur du calque « MainSurfaceOutput » sur Main | 3 liens d'AudioLinks, cible du Menu | **Numero 3**, Manual Mode décoché, probas 0,5 / 0,2 / 0,1 |
| Les versions Bands des deux orchestrateurs | à décider, §4 choix 3 | en plus : pointeur « Audio Bands » = Aubio Bands | — |
| Hub laser `2027/Laser/LaserBrique.compo` | brique, calque « Laser » sur Main (Q15) | Laser Output = « Laser Output 1 », Line Field = « Line Field », Image LED = élément partagé « Image Laser » | Actif et Source LED allumés. Source Pose et Voir les lignes éteints. Lignes. Masque alpha coché |
| « Laser Output 1 » (device « LAser »), « Line Field », « Laser Projector » | projet, Stage | Laser Output lit le Laser Projector | calibration de Subkultur, à refaire par lieu. Un seul DAC |
| GrandmaFixtureConfig, banque « GrandMaFixturesBank », groupe « GrandMaFixturesGroup », sortie « GrandMaFixtureMapper » | projet (outil, Stage, sorties). Device Art-Net « GrandMaArtNet » dans la config Engine | lit les couleurs de Main | fichiers : §4 choix 4. Sortie allumée. Send Through DMX de la banque éteint |
| Groupes LED « Cubes » (device « LEDs ») et « LedVertical » (device « GrandMaArtNet », ex « Control 2 ») | projet, Stage | content maps « Cube » et « LedV » (16×40) | Cubes allumé, LedVertical éteint (Subkultur) |
| Devices OSC « Osc sender » (→ OscSoftware 127.0.0.1:13000) et « OscGrandMa » (→ pont 192.168.1.199:9000) | config Engine | — | — |
| Émetteurs `/audio/energy`, `/audio/bpm`, `/audio/section_change` | **projet, jamais une brique** (sinon la copie maître double les messages) | AudioLinks, device « OscGrandMa » | allumés |
| Rapport `/Smode/ReportGeneral` : ListObjectStateUi « General » et son émetteur | projet | clé `Menu` = le Menu, device « Osc sender » | envoi sur changement |
| Rapports des briques : `/Smode/ReportEnergy`, `/Smode/ReportBPM`, `/Smode/ReportSpeed` (audio), `/Smode/ReportRandomSystem` (« 2D Modifier n », « Led 16x40 n ») | briques | « Osc sender » | rien à régler : muets si Actif est éteint ou si Numero = 99 |
| Élément partagé « MainSurfaceShared » | projet | → « MainSurfaceOutput » ; → « LedVertical » et « Image Laser », masqués par « LED16x400 » | compo vide : tes vidéos et ta timeline y vont |
| Content maps et sorties | projet | Main (2048×1080) → « MainVideoOutput » **active** (sans elle, le laser reste noir) et « GrandMaFixtureMapper » | pas de « Dummy », pas de content map « Laser », pas de mannequins |
| Réglages du projet | projet | — | 24 images/s, format R15, Topology : §4 choix 2. Une note « Lis-moi » (DescriptionTool) reprend le §3 |

Pas dans le modèle : effets Line (pas construits), StreamDiffusion (branche pas fusionnée), RS Laser, les 2D Modifier des mannequins (propres à Subkultur).

## 3. Ce que tu fais pour un nouveau spectacle

1. Copie le dossier `2027/ProjetModele.project` dans `2027/`, sous le nom du spectacle. Les chemins des briques partent de la racine de la bibliothèque : la copie les retrouve sans rien changer.
2. Supprime ce qui ne sert pas. Pour un orchestrateur supprimé, retire aussi ses 3 cibles dans « AudioLinks » et sa cible dans le Menu.
3. Mets tes vidéos dans « MainSurfaceShared ».
4. Règle la résolution de Main, les fichiers de fixtures du lieu et la calibration du laser.
5. Règle les probas de chaque orchestrateur dans le projet, jamais dans la brique.
6. Vérifie : Numeros uniques de 1 à 5, jamais 99 ; « Actif » allumé sur l'audio et le laser.
7. Lance le test niveau 1 sur la copie (§5). Joue.

**Changer le contrôle du Menu.** Un seul endroit : projet → outils de « Show » → banque de liens « Menu MIDI » → son unique lien → Source.
1. Device : « Pocket Control » ou « MidiMix ».
2. Contrôleur : type (CC ou program change), canal, numéro. Prends un contrôle libre (liste du 22/12) : Pocket CC 11 à 13, 17 à 19, 24, 25, ou MidiMix CC61. Un contrôle déjà pris piloterait aussi sa brique.
3. Tourne-le : « Menu MIDI brut » suit de 0 à 127, et « Menu » passe de 1 à 5.

Vérifié dans les fichiers : aucune brique ne lit ce contrôle, elles reçoivent seulement la valeur « Menu ». Il faut un potard ou un fader : un bouton ne donne que Menu 1 et Menu 5.

## 4. Ce qui restait à décider

✅ Décidé le 22/12 au soir : 1 A, 2 A, 3 B, 4 A (les recommandations).

**1. Nom et dossier.**
- A) `ProjetModele.project` à la racine, à côté de `Subkultur.project`. `MainReferenceProject.project` reste tel quel, en archive.
- B) On réécrit `MainReferenceProject.project`.
- *Recommandé : A.* Les spectacles vivent à la racine, et le runner ouvre le modèle sur place. On ne mélange pas avec un fichier dont les vieilles briques ne se chargent plus en R15. Le dossier ne casse aucune référence : les chemins partent de la racine de la bibliothèque (`2026/...`), même depuis `Tests/`.

**2. Base.**
- A) De zéro, en texte. On recopie les blocs prouvés de Subkultur : Menu, ReportGeneral, AudioLinks, `/audio/*`, Stage laser, fixtures, LED. Pas de Topology : un seul PC fait tourner Smode, et `Tests/AudioTest.project` s'en passe sans erreur.
- B) Une copie de Subkultur, élaguée.
- *Recommandé : A.* Subkultur est encore au format R14 (14.1015, 3 lignes de Topology R14). Il fait près de 40 000 lignes, dont la timeline, ses vidéos et les mannequins. Un modèle court se relit et se compare, comme `Tests/AudioTest.project`. Contre : un lancement de plus pour valider les blocs recopiés.

**3. Orchestrateurs du modèle.**
- A) Les deux versions de Subkultur : `Led_160_400_Vertical_Orchestrator.compo` n°2 et `2DModifierOrchestrator.2dm` n°3.
- B) Les 4 fichiers. `Led_160_400_Vertical_BandsOrchestrator.compo` n°1 et `2DModifierBandsOrchestrator.2dm` n°4 sont posés à côté de leur version classique, éteints et déjà reliés (audio, Menu, Audio Bands). Tu gardes une version de chaque.
- *Recommandé : B.*
  - Supprimer se voit : des lignes « Disconnected » que le test attrape. Ajouter peut s'oublier sans bruit : 3 liens et 1 pointeur (`Analyses/2026-12-22_BusAudio_et_HubLaser.md`).
  - La carte veut AudioBands dans le système à jour.
  - Les positions 2 et 3 sont celles de 2025, et le Menu 5 reste libre.
  - ❔ À mesurer : un orchestrateur éteint envoie-t-il encore son rapport OSC ?

**4. Fichiers de fixtures du modèle.**
- A) Ceux de Subkultur, `2027/GrandMa/Subkulture_fixtures.csv` et `2027/GrandMa/Subkulture_types_fixtures.json`, ajoutés à git (ils ne sont pas suivis aujourd'hui).
- B) Aucun fichier : GrandmaFixtureConfig vide, sortie éteinte.
- *Recommandé : A.* C'est le seul jeu essayé avec la vraie console. Un modèle qui vise des fichiers non suivis casse sur une autre machine. Tu les remplaces à l'étape 4 du §3.

**Contradictions entre les documents, et ce que je prends**

- **Contrôle du Menu.** `A_valider.md` Q4 : Pocket CC 11, provisoire. `OrchestratorMidi_Conception.md` §2 et `Subkultur.project` lisent le program change de la Pocket, canal 1 (comme en 2025). Je prends CC 11 dans le modèle. Subkultur garde son program change jusqu'à l'essai avec la Pocket : un seul lien à changer (§3).
- **Où vit Aubio Bands.** `A_valider.md` §3 et `CarteDuSysteme.md` §7 disent « dans `AubioReactifSystem.compo` ». Q13, l'analyse bus audio et les fichiers (e2b1e07) le mettent dans le projet. Je prends le projet.
- **Numero par défaut.** `A_valider.md` §4 dit encore « 0 par défaut » ; §5 Q1 a tranché 99. Je prends 99. `OrchestratorMidi_Conception.md` écrit « Numéro », les fichiers « Numero » : c'est « Numero » qui compte.
- **Sortie « GrandMaFixtureMapper ».** `CarteDuSysteme.md` §1 la dit réactivée, alors qu'elle est éteinte dans Subkultur (§6 de la carte). Je la mets allumée : c'est Smode qui décide la couleur (`Analyses/2026-12-22_LumiereEtSon_Recherche.md`).
- **`CarteDuSysteme.md` en retard.** §2 : GrandMaArtNet et GrandMaFixtureMapper en mute (réactivés le 21/12). §4 : personne n'envoie `/Smode/ReportGeneral` (Subkultur l'envoie). §3 et §4 : le laser passe encore par `Laser2DModifier.2dm`. Je suis les fichiers.

## 5. Comment on le teste

**Niveau 1, automatique** (dépôt des plugins `C:\ProgramData\Smode SDK\src\Plugins`) :

```
pwsh -NoProfile -File tests\SmodeProjectTest.ps1 -Project C:\Users\PaulE\Documents\Smode\OfficialSmodeBackUpSDK\2027\ProjetModele.project
```

| # | Ce qu'on vérifie | Réussi si |
|---|---|---|
| N1 | Le modèle s'ouvre (sur place, le runner vérifie que le fichier ne change pas) | 0 ligne `Error:` ou `Warning:` (asset, engine). Ignorés : MIDI et DAC débranchés, device « LEDs » absent, fréquence d'images |
| N2 | Les copies maîtres, en écoutant 127.0.0.1:13000 pendant N1 (OscSoftware fermé) | un seul flux par adresse ; aucun nom en « 99 » ; ReportGeneral porte `Menu` |
| N3 | Une copie du dossier sous un nom d'essai, ouverte par le runner puis supprimée (T8 de l'analyse laser) | Laser Output, Line Field, Analyzer et Aubio Bands toujours remplis : aucune ligne « Missing » |
| N4 | Dans une copie d'essai, un orchestrateur supprimé sans toucher AudioLinks | le test échoue avec des lignes « Disconnected » : un oubli se voit |

**À la main, par toi** (les sections de `TestsAFaireALaMain.md`, refaites sur le modèle) :
- §6, Pocket : le Menu (CC 11 pour l'instant) choisit l'orchestrateur, seul celui-là bouge, et `Activation` passe à « active » dans OscSoftware. Ensuite, change le contrôle avec les 3 gestes du §3 et refais l'essai.
- §4, vraie musique : Energy et BPM bougent, et `/audio/*` arrive à l'Ordonnanceur.
- §5, DAC : le laser dessine, avec « MainVideoOutput » active.
- §7 : les Cubes s'allument, une fois le device « LEDs » créé.
- §1 et §2, grandMA : les couleurs de Main arrivent en Art-Net, et les cues suivent l'Ordonnanceur.
