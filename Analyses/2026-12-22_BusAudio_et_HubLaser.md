# Bus audio et hub laser : les questions 13 et 15 expliquées (22/12/2026)

Pour répondre aux questions 13 et 15 de `A_valider.md` (section 5). Elles ont été écrites ce matin ; depuis, une partie a été construite. Tout ce qui suit part de l'état actuel des fichiers.

Deux mots :
- **lien** : une ligne d'une banque de liens, qui recopie une valeur (Energy…) dans un paramètre d'une brique ;
- **pointeur** : une case de la brique où l'on choisit un objet du projet (« Laser Output 1 », « Aubio Bands »…).

## Question 13 : le bus audio

**Le problème.** Chaque orchestrateur a besoin de 3 valeurs audio : Energy, BPMx5 et Energy Chgt Detector. Dans `Subkultur.project`, la banque « AudioLinks » les envoie par 12 liens faits à la main : 3 pour chacun des trois `2DModifierOrchestrator.2dm`, 3 pour `Led_160_400_Vertical_Orchestrator.compo`. Ajouter un orchestrateur, c'est refaire 3 liens, et en oublier un ne donne aucune erreur.

**Déjà fait vers midi** ✅ (e2b1e07, f914c94) : l'analyseur « Aubio Analyzer » et « Aubio Bands » ont quitté `2026/Audio/AubioReactifSystem.compo`. Ils vivent dans le projet (Subkultur, MainReferenceProject, Festival, `Tests/AudioTest.project`), et la compo les reçoit par pointeur. Une brique « bandes » reçoit Aubio Bands par un pointeur : ça marche dans `Tests/AudioTest.project` avec `Led_160_400_Vertical_BandsOrchestrator.compo`.

```
AUJOURD'HUI = option B, déjà en place dans Subkultur
  Projet : Aubio Analyzer + Aubio Bands
  AubioReactifSystem.compo ── AudioLinks : 3 liens par orchestrateur ──► Energy, BPMx5, Energy Chgt Detector
  Aubio Bands ── 1 pointeur ──► seulement les briques « bandes »

APRÈS, option C1
  Projet : un panneau « Audio Bus », rempli une seule fois dans le modèle
  Chaque orchestrateur : 1 pointeur « Audio Bus » ──► AudioBusReceiver (nouvel outil) ──► tout l'audio
```

| | B : zéro code | C1 : `AudioBusReceiver` |
|---|---|---|
| Nouveau projet copié du modèle | ✅ rien : les liens sont déjà dans le modèle | ✅ rien |
| Orchestrateur ajouté | ⚠️ 3 liens, plus 1 pointeur si c'est une brique « bandes » | ✅ 1 pointeur |
| Orchestrateur supprimé | ⚠️ retirer ses 3 cibles dans AudioLinks, sinon probablement des lignes « Disconnected » dans le journal | ✅ rien |
| Un oubli | ❌ silencieux : l'orchestrateur croit l'énergie au maximum, CDP/CS/CBT ne partent plus seuls, BPMx5 reste figé | ✅ une erreur dans le journal (prévue dans l'outil) |
| Coût | ✅ aucun, ça tourne déjà | ❌ un outil de plugin à écrire et à tester, les 4 orchestrateurs à modifier, Subkultur à migrer |

**Ma recommandation : B.**
- C'est ce que Subkultur fait déjà, sans une ligne de code.
- Ce matin je conseillais C1 : un seul geste par orchestrateur, et un oubli qui se voit. C'est toujours vrai, mais ça ne sert que quand on ajoute ou supprime un orchestrateur. Une fois le modèle fait, c'est rare.
- Rien n'est perdu : si les oublis deviennent pénibles, on passe à C1 plus tard. L'analyseur et Aubio Bands restent dans le projet dans les deux cas.

**Ta réponse :** Q13, on garde B (les liens d'AudioLinks, zéro code), ou tu veux l'outil `AudioBusReceiver` (C1) ?

## Question 15 : le hub laser

**Le problème.** Il n'y a qu'un DAC laser (« LAser »), et il additionne tout ce qu'il reçoit : deux briques laser allumées donnent deux dessins mélangés, et plus de scintillement. Le « hub », c'est **un seul endroit qui dessine le laser**, où l'on choisit la source : l'image LED aujourd'hui, Human Pose plus tard.

**Ce qui est déjà fait** (Subkultur, 79a37ed) :

| Idée du hub | État |
|---|---|
| Une seule brique qui dessine, avec le choix de la source | ✅ `2026/Laser/LaserBrique.compo` : une instance par DAC, interrupteurs « Source LED » et « Source Pose » |
| Laser Output, Line Field et Laser Projector dans le projet | ✅ « Laser Output 1 » (device « LAser »), « Line Field », « Laser Projector » |
| L'image branchée depuis le projet | ✅ l'élément partagé « Image Laser » (l'image masquée par la LED) entre dans « Image LED » |
| Pas de laser dans les orchestrateurs | ✅ décidé par toi |
| Une content map « Laser » à part, avec une petite sortie vidéo | ❌ non : le calque « Laser » est dans Main, qui part déjà sur MainVideoOutput. La content map « Laser » 256×256 existe dans Subkultur, inutilisée |
| Les effets Line (Distort, Color…) dans des briques à part | ⏳ pas construit : aucun effet Line dans Subkultur ni dans les briques |

**Il ne reste qu'une vraie question : où le laser est calculé.** (Rappel : une content map qui n'est ni affichée ni envoyée sur une sortie active n'est pas calculée, et le laser reste noir.)

```
AUJOURD'HUI
  content map Main ──► MainVideoOutput (active)
    └─ calque « Laser » = LaserBrique.compo ──► « Laser Output 1 » ──► DAC « LAser »
VARIANTE
  content map « Laser » 256×256 ──► nouvelle petite sortie vidéo (active)
    └─ calque « Laser » = LaserBrique.compo (le reste ne change pas)
```

| | Rester dans Main | Content map « Laser » + petite sortie |
|---|---|---|
| À la main, par projet | ✅ rien | ⚠️ une sortie vidéo de plus, et son device dans la config Smode de chaque PC |
| Ce qui peut casser | ⚠️ seulement le jour où des effets Line modifient Main : laser et effets seraient calculés dans la même image, ce qu'une règle de prudence évite depuis les plantages de la carte graphique (corrigés) | ❌ sortie oubliée, ou device absent sur un autre PC : laser noir |
| Coût | ✅ aucun | ✅ pas de code, mais un réglage par machine |

**Ma recommandation : rester dans Main.**
- Le hub existe déjà : c'est `2026/Laser/LaserBrique.compo`.
- Aucun effet Line ne touche Main aujourd'hui : la règle de prudence ne joue pas.
- Le jour où tu veux des effets Line sur Main, on déplace le calque sur la content map « Laser » de Subkultur, et on construit la brique d'effets Line à ce moment-là.

**Ta réponse :** Q15, le laser reste dans Main (rien à faire), ou tu veux sa propre content map « Laser » avec une petite sortie vidéo ?
