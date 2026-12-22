# Lumière et musique : principes, réglages et entrées de grandMA3 (22/12/2026)

Recherche documentaire seulement. Aucun logiciel n'a été lancé, rien n'a été envoyé sur le réseau.

Comment lire ce document :
- **[S12]** renvoie à la source n° 12 de la section 10 (avec son lien) ;
- **[P]** = proposition de ma part, des valeurs de départ à essayer, pas un fait tiré d'une source ;
- **[?]** = pas confirmé, à tester.

Hypothèse musicale : DJ, musique électronique en 4/4, entre 120 et 130 BPM, avec des phrases de 8 ou 16 mesures [S37]. Les règles de tempo et de fréquence de flash ci-dessous en dépendent. Pour de la drum'n'bass (170 BPM) ou de l'ambient, il faudrait refaire les calculs.

| Tempo | 1 temps (noire) | Flash à la noire | Flash à la croche | 1 mesure | 8 mesures | 16 mesures | 32 mesures |
|---|---|---|---|---|---|---|---|
| 120 BPM | 0,50 s | 2,0 / s | 4,0 / s | 2,0 s | 16 s | 32 s | 64 s |
| 128 BPM | 0,47 s | 2,1 / s | 4,3 / s | 1,9 s | 15 s | 30 s | 60 s |

---

## 1. En bref

1. **Le pic se mérite.** Strobes, blinders, mouvements rapides et laser à fond : seulement dans les pics, et peu de temps [S31][S34].
2. **Le contraste fait l'impact.** Le calme et le noir avant le drop le rendent plus fort [S30][S31][S39].
3. **On change de look à la phrase (8, 16 ou 32 mesures), pas à chaque coup de grosse caisse** [S37][S38].
4. **Le battement fait bouger et respirer, il ne fait pas flasher.** Flash au plus à la noire (≈ 2 par seconde). Jamais à la croche à 128 BPM : 4,3 / s dépasse les 4 / s recommandés [S50].
5. **On divise le tempo.** ½ ou ¼ en ambiance, 1× seulement au pic [P].
6. **Quand l'énergie baisse, on retire d'abord ce qui fatigue** (strobe, blinder, vitesse), puis des couches. La base reste [P].
7. **Décider vite, changer lentement** : deux seuils (hystérésis), une tenue minimale de 8 mesures, sauf au drop et au breakdown [P].
8. **Un seul maître par paramètre** : Smode décide la couleur et la direction, grandMA3 l'intensité, le mouvement et le strobe, l'Ordonnanceur décide quand [P].
9. **grandMA3 sait tout recevoir** : OSC (faders et ligne de commande), BPM, 22 canaux son, Art-Net/sACN, un flux NDI vers un Bitmap [S1][S2][S4][S10][S11][S12].
10. **Le laser reste à plus de 3 m au-dessus du public** (arrêté français du 18 juin 2026) [S56].

### Vos 7 questions, réponses courtes

| # | Question | Réponse courte | Détail |
|---|---|---|---|
| 1 | Tout au max seulement dans le pic ? | Oui, mais un pic ne dure pas : tout entre au drop, et les flashs repartent après 8 à 16 mesures. Le noir et le calme font partie du spectacle. | §2.1, §2.2 |
| 2 | Le tempo, à quoi l'appliquer ? | Le mouvement et la respiration suivent le temps, divisé par 2 ou 4 hors pic. Les flashs suivent le temps seulement au pic. La couleur et les positions suivent la phrase. | §2.4 |
| 3 | Retirer quand l'énergie baisse ? | Ordre fixe, deux seuils, tenue minimale, changements calés sur la mesure. Valeurs de départ dans le tableau. | §5 |
| 4 | Quelle donnée pilote quoi ? | Tableau de correspondance complet. | §4 |
| 5 | Cohérence vidéo / lumière ? | Smode reste maître de la couleur et de la direction (Art-Net, ou NDI vers un Bitmap MA). MA garde l'intensité et le mouvement. | §8 C |
| 6 | Fatigue, sécurité ? | 4 flashs / s au maximum (HSE), 3 / s pour les écrans. Rafales courtes, blinders de 1 à 2 s, laser hors de la zone du public. | §6 |
| 7 | Un « MIDI master » ? | L'humain fixe des limites et des interdits, l'automate choisit dans ce cadre. Les coupures de sécurité agissent à la source. | §8.4 |

---

## 2. Principes d'un bon show lumière piloté par la musique

### 2.1 Un set, c'est une suite de vagues (question 1)

- Côté DJ, l'énergie monte et descend (« ebb and flow »). Le public doit pouvoir souffler (« Your audience needs a chance to rest ») [S38]. Un morceau suit en général : intro, intensité normale, intensité haute, breakdown, intensité haute, outro [S38].
- Le drop est le moment le plus fort du morceau. Certaines montées finissent par **une mesure de silence**, qui renforce le drop [S39].
- Côté éclairagistes :
  - ne pas strober ni faire bouger tous les projecteurs en continu, cela fatigue et affaiblit les vrais moments forts [S31] ;
  - garder une partie du parc comme base (l'exemple cité : 50 lyres sur 200) [S31] ;
  - « Do not abuse the audience with blinders » [S34] ;
  - « Darkness is such a powerful tool » [S30] ;
  - après un drop lourd, un moment de respiration : lavage fixe, mouvements lents [S31].
- **Conséquence [P]** : « le pic, c'est quand tout est actif », oui. Mais **un pic qui dure n'est plus un pic**. Au drop, tout entre sur le premier temps. Après 8 à 16 mesures, on retire les flashs et on garde le mouvement et la couleur. Il faut **plus de moments calmes que de moments forts**.

### 2.2 La lumière suit la structure du morceau

| Section | Ce que fait la musique | Ce que fait la lumière [P sauf mention] |
|---|---|---|
| Intro | rythme simple, peu d'éléments | base calme : 1 ou 2 familles, couleur unie, mouvements lents ou fixes |
| Montée (build-up) | roulements, volume qui grimpe [S39] | on resserre (zoom plus fin) et on accélère par paliers toutes les 4 ou 8 mesures (¼, puis ½, puis 1×). L'intensité monte, les couleurs se rapprochent. |
| Dernière mesure avant le drop | parfois un silence [S39] | noir ou quasi-noir pendant 1 mesure. Une coupure brève puis un flash unique au drop marquent plus qu'un déluge continu [S31]. |
| Drop | grosse caisse et basse reviennent, le plus fort [S39] | tout entre sur le premier temps : hit de strobe ou de blinder, laser, mouvements à 1× |
| Après 8 à 16 mesures de drop | la musique tourne | on retire les flashs, on garde le mouvement et la couleur |
| Breakdown | on retire des éléments, on respire [S38] | retrait rapide en 1 ou 2 mesures : une seule couleur, mouvement lent ou figé, laser lent ou éteint |
| Transition du DJ | deux morceaux se mélangent | look neutre de secours, le « punt look » : rien ne bouge [S36] |

### 2.3 Penser en phrases

- La musique de danse est en 4/4, avec des phrases de 8 à 16 mesures [S37]. On la produit par groupes de 32 temps [S38].
- Les outils sérieux raisonnent aussi en phrases :
  - SoundSwitch enchaîne des boucles de 8, 16, 32, 64 ou 128 mesures calées sur la grille de temps [S41] ;
  - rekordbox découpe chaque morceau en phrases (Intro, Up, Down, Chorus…) et associe une scène à chacune [S42] ;
  - les chasers se programment par séries de 4 ou 8 [S35].
- **Règle [P]** : un look tient au moins une phrase de 8 mesures (15 s à 128 BPM). Les gros changements tombent sur le premier temps d'une phrase.

### 2.4 Le tempo : ce qui suit le battement, ce qui ne le suit pas (question 2)

| Suit… | Quoi [P] | Pourquoi |
|---|---|---|
| **le temps (noire)**, au pic seulement | flash ou strobe synchronisé, pas-à-pas de positions de lyres, « bump » d'intensité | au-delà, cela devient du bruit visuel, et la croche dépasse 4 flashs / s [S50] |
| **le temps divisé par 2 ou 4** | respiration des washes (amplitude faible), chasers de pixels LED, balancements de lyres | on garde le lien avec la musique sans épuiser |
| **la mesure ou les 2 mesures** | balayages amples, ballyhoo, ouvertures et fermetures d'éventail | une lyre met du temps à traverser la scène, un mouvement ample a besoin de temps [?] |
| **la phrase (8 à 32 mesures)** | couleur de fond, palette, positions de base, familles actives, gobo | c'est le niveau où la musique change vraiment [S37] |
| **rien (libre)** | haze, fonds lents, laser en ambiance, fondus de transition | les textures lentes conviennent quand le temps n'est pas clair [S35] |

- grandMA3 a les outils pour cela : 16 « speed masters », une échelle multiplicateur ou diviseur par master [S2], et depuis la 2.5, des boutons « vitesse double » et « demi-vitesse » [S3].
- À noter : un speed master monte à 225 BPM au plus [S2]. Doubler 128 BPM directement est donc impossible : il faut passer par l'échelle (Mul2).

---

## 3. Rôle de chaque famille de projecteurs

| Famille | Rôle [P sauf mention] | Quand | À éviter |
|---|---|---|---|
| **Washes** | la base : couleur de fond, « respiration » douce avec la basse | tout le temps, c'est ce qui part en dernier | des pulsations de 0 à 100 % à chaque temps |
| **Pixels LED** (barres, matrices) | la texture et le détail, le lien avec la vidéo (même image, même direction) | ambiance et pic. Les aigus en scintillement doux. | des flashs pleine puissance sur toute la surface. Un grand mur LED qui remplit le champ de vision augmente le risque [S50]. |
| **Lyres beam/spot** | l'architecture dans l'air : positions, éventails, mouvement | ambiance en mouvement lent. Pic à 1×. | tout faire bouger tout le temps [S31] |
| **Strobes** | la ponctuation : drop, accents | au pic, en rafales courtes, tous synchronisés [S53] | strobe continu. Plus de 4 flashs / s [S50]. Une rafale de 30 s sans arrêt est « une mauvaise idée » [S32]. |
| **Blinders** | le coup de poing vers le public | quelques coups au drop, 1 à 2 s [S32] | s'en servir comme grosse caisse : « Do not abuse the audience with blinders » [S34] |
| **Lasers** | le spectaculaire, au-dessus des têtes | au pic. En ambiance, des nappes lentes. | tout tir vers le public. La zone du public s'étend jusqu'à 3 m au-dessus du sol, plus 2,5 m sur les côtés [S56][S55]. |
| **Haze** | rend les faisceaux visibles | en continu. La fumée est réservée aux grands moments [S34]. | — |

---

## 4. Tableau de correspondance (question 4)

Base perceptive :
- on associe spontanément **son fort ↔ lumière forte** ;
- et **son aigu ↔ petit, clair, haut** (correspondances intermodales, revue de Spence) [S40].

D'où le principe : les basses vont aux grandes surfaces (washes), les aigus aux petits éléments (pixels, détails).

| Donnée musicale (Smode) | Paramètre lumière | Familles | Quand | Vitesse de réaction [P] |
|---|---|---|---|---|
| **Énergie globale lissée** | densité : combien de familles et de projecteurs sont actifs, intensité générale | toutes | toujours, via les états | décision sur ≈ 1 mesure, deux seuils (§5) |
| **Niveau des basses** (lissé) | intensité et zoom des washes (plus de basse = plus large) | washes | ambiance, pic | lissage sur ½ à 1 temps |
| **Coups de basse** (kick) | petite pulsation d'intensité, 20 à 30 % de profondeur, pas 0 à 100 % | washes, pixels LED | ambiance à ½ temps, pic à la noire | attaque immédiate, retombée 150 à 300 ms |
| **Niveau des médiums** (synthés, voix) | saturation de la couleur, amplitude des mouvements | lyres, pixels LED | ambiance, montée | lissage sur 1 à 2 mesures. Couleur changée à la phrase. |
| **Niveau des aigus** | scintillement fin, iris ou zoom plus serré | pixels LED, quelques beams | montée, pic | lissage court (¼ de temps) |
| **Coups d'aigus** (charleston, clap) | petites étincelles de pixels à intensité modérée, pas de vrais flashs | pixels LED | pic seulement | retombée 80 à 150 ms, au plus à la noire si c'est un vrai flash |
| **BPM** | vitesse des phasers via les speed masters (1×, ½, ¼) | lyres, pixels, chasers | toujours | mis à jour seulement s'il reste stable 4 mesures (§5) |
| **Changement de section / drop** | changement de cue : grand changement de look, hit de strobe ou de blinder, laser | toutes | drop | au premier temps suivant |
| **Montée** (énergie qui grimpe, aigus plus denses) [?] | paliers de vitesse, zoom qui se resserre, intensité qui monte, noir 1 mesure avant le drop | lyres, washes | montée | paliers de 4 ou 8 mesures |
| **Chute d'énergie / breakdown** | retrait dans l'ordre du §5.1 | toutes | breakdown | 1 à 2 mesures |
| **Silence** (> 2 s quasi nul) | look de secours ou noir doux. Les sorties restent visibles [S32]. | — | silence | retour au premier temps qui revient |

---

## 5. Règles d'énergie (question 3)

### 5.1 Ce qui part en premier quand l'énergie baisse [P]

| Ordre | Ce qu'on retire | Quand on le retire | En combien de temps |
|---|---|---|---|
| 1 | strobes et blinders | dès que l'on sort du pic, ou au plus tard 16 mesures après le drop | tout de suite, au temps suivant |
| 2 | mouvements rapides (1× vers ½, puis ¼) | énergie sous le seuil « haut » pendant 2 mesures | à la mesure suivante |
| 3 | laser rapide (vers des nappes lentes, ou éteint) | sous le seuil « haut » pendant 4 mesures | fondu de 1 mesure |
| 4 | une partie des lyres (moitié du parc) | sous le seuil « moyen » pendant 4 mesures | fondu de 1 à 2 mesures |
| 5 | effets de pixels LED (on garde la couleur) | sous le seuil « moyen » pendant 8 mesures | fondu de 2 mesures |
| 6 | intensité des washes (on descend, on n'éteint pas) | sous le seuil « bas » | fondu de 2 à 4 mesures |
| — | **la base ne part jamais**, sauf noir voulu (avant un drop) ou silence | — | — |

Le breakdown est une exception : il est franc et le signal « changement de section » le détecte. On peut alors appliquer les étapes 1 à 4 d'un seul coup, en 1 ou 2 mesures.

### 5.2 Attaque, retombée, hystérésis, tenue : valeurs de départ [P]

| Réglage | Valeur de départ | Pourquoi |
|---|---|---|
| Énergie de référence | normalisée sur les 3 à 5 dernières minutes (percentiles), pas en valeur absolue | le niveau de la table de mixage change d'une soirée et d'un DJ à l'autre |
| Lissage pour décider d'un état | ≈ 1 mesure (2 s) | ignore les coups isolés |
| Seuils avec hystérésis (énergie de 0 à 100) | Pic : on entre au-dessus de 80, on sort sous 65. Moyen : on entre au-dessus de 50, on sort sous 40. | deux seuils évitent les allers-retours autour d'une limite |
| Tenue minimale d'un état | 8 mesures (≈ 15 s) | on ne change pas de look au milieu d'une phrase |
| Exceptions à la tenue | drop et breakdown (signal de changement de section) | ce sont les moments que le public attend |
| Moment des changements | sur le premier temps d'une mesure, idéalement d'une phrase. Smode calcule déjà la position dans la mesure (`barPhase`). | le look tombe « en rythme » |
| Hits (basse, aigus) | attaque immédiate. Retombée 150 à 300 ms pour la basse, 80 à 150 ms pour les aigus. | grandMA3 a le même genre de réglage : son « Sound Fade master » règle la vitesse de retombée [S4] |
| BPM vers la console | n'envoyer que si l'écart dépasse 1,5 BPM et reste stable 4 mesures. Ramener dans 110–140 en doublant ou en divisant par 2. | les détecteurs se trompent souvent du simple au double |

### 5.3 À quelle fréquence changer [P]

| Élément | Fréquence de changement |
|---|---|
| Couleur ou palette de fond | toutes les 16 à 32 mesures (30 à 60 s) |
| Motif de mouvement, positions | toutes les 8 à 16 mesures |
| Gobo, forme des faisceaux | toutes les 16 à 32 mesures |
| État global (intro, ambiance, pic, break) | selon la musique, au moins 8 mesures |
| Rafale de strobe | 2 mesures au plus (≈ 4 s), puis au moins 4 mesures sans |
| Blinder | 1 coup de 1 à 2 s par drop au plus |
| Budget de pic | les pics ≤ 25 % du temps, les strobes ≤ 5 % |

Tout cela est réglable. Il faut écouter un set enregistré et compter combien de fois le système change d'état par minute. Plus de 2 ou 3 changements par minute en dehors des drops, c'est probablement trop [P].

---

## 6. Ce qu'il faut éviter (question 6)

### 6.1 Fréquence des flashs

| Repère | Valeur | Source |
|---|---|---|
| Strobes en club ou en spectacle (recommandation du HSE britannique) | **4 flashs / s au maximum** | [S50] |
| Fréquences les plus risquées | 16 à 25 / s. 3 à 30 / s sont les plus courantes à déclencher des crises, parfois jusqu'à 60. Rare en dessous de 3. | [S50] |
| Écrans : TV au Royaume-Uni, web, recommandation UIT | **pas plus de 3 flashs dans une même seconde** (avec des seuils de surface et de luminance) | [S50][S51][S52] |
| Facteurs aggravants | effet qui remplit le champ de vision, fond sombre, motifs contrastés qui changent de sens | [S50] |
| Plusieurs strobes | flashs synchronisés, pas d'utilisation continue longue | [S53] |
| Rafales longues | une suite de flashs de plus de 5 s peut rester risquée même sous la limite (recommandation pour la TV) | [S52] |

**À 128 BPM** :
- strobe à la noire = 2,1 / s : sous les 3 et 4 / s ;
- strobe à la croche = 4,3 / s : **au-dessus** ;
- à la double croche = 8,5 / s : **interdit** [P, d'après S50].

Attention au canal « strobe » des projecteurs : il monte souvent bien au-delà de 4 Hz. Il faut le plafonner dans les presets.

Les **LED et la vidéo** sont concernées aussi. Un grand écran LED dans une salle sombre réunit deux facteurs aggravants [S50]. Les flashs plein écran de Smode doivent donc suivre la même règle de 3 / s [S51].

### 6.2 Éblouissement et fatigue

- Blinders : des coups de 1 à 2 s qui se coupent, pas un plein feu prolongé. Si le public se cache les yeux, c'est trop [S32].
- Garder des moments calmes entre les morceaux forts, pour reposer les yeux [S31].
- Afficher un avertissement « stroboscopes » à l'entrée et sur la billetterie [S53][S32].

### 6.3 Laser

- France : **arrêté du 18 juin 2026**, publié au JO du 24 juin, en vigueur le 25 juin [S56]. D'après deux résumés de juristes (je n'ai pas pu lire Légifrance directement) :
  - classes 3B et 4 interdites en direction du public ;
  - tir hors de la « zone réservée au public » : 3 m de hauteur, bande de 2,5 m sur les côtés ;
  - coupure automatique du faisceau sur perte de signal pour les lasers à balayage ;
  - verrouillage à distance obligatoire pour les classes 3B et 4 ;
  - un opérateur qui peut tout arrêter à tout moment ;
  - avis conforme de la commission de sécurité pour les classes 3B et 4.
- L'ILDA (association internationale des professionnels du laser) donne les mêmes distances (3 m, 2,5 m) et demande un arrêt d'urgence accessible en permanence [S55].
- **Conséquence pour l'automate** : il peut choisir *quand* le laser joue, jamais *où* il tire. Les zones de tir se règlent dans le logiciel laser, et l'arrêt d'urgence est physique.

### 6.4 Les outils automatiques : ce qui marche, ce qui lasse

| Outil | Ce qu'il fait bien | Limite |
|---|---|---|
| Son-lumière intégré aux projecteurs | facile, « vaguement en rythme » | « boring, predictable, and usually uncoordinated » [S48] |
| SoundSwitch | boucles de 8 à 128 mesures calées sur la grille du DJ [S41] | il faut préparer les morceaux ou les boucles |
| rekordbox, mode Lighting | une scène par phrase analysée (Intro, Up, Down, Chorus…), ambiances High, Mid, Low [S42] | seulement les morceaux déjà analysés, fonctions limitées (dimmer, strobe, couleur, pan/tilt) [S42] |
| MaestroDMX (« IA ») | analyse la structure et l'énergie, palettes réglables [S43] | des avis d'utilisateurs le jugent « surtout un meilleur son-lumière », pas vraiment autonome [S43] |
| MADRIX, Lightjams, ChamSys | bandes de fréquence, seuils, BPM, audio qui pilote des faders [S44][S45][S46] | ils réagissent au son, pas à la forme du morceau |
| grandMA3 (entrée son) | 22 canaux son, BPM automatique, cue déclenchée par le son [S4][S6] | même limite : il réagit au son, pas à la structure |

**La leçon :**
- les systèmes qui marchent raisonnent **en phrases et en états** (SoundSwitch, rekordbox) ;
- ceux qui lassent réagissent **à chaque coup** ;
- votre chaîne a déjà le bon squelette : états et probabilités dans Smode, machine à états dans l'Ordonnanceur. Il faut le garder.

---

## 7. grandMA3 : ce qu'il peut recevoir et comment

Version : manuel grandMA3 **2.5** (la version publiée). La 2.6 est en test [S25]. Certaines pages « 2.5 » du manuel portent encore l'étiquette 2.4.

| Entrée | Comment | Ce que ça pilote | À savoir | Source |
|---|---|---|---|---|
| **OSC entrant** | UDP ou TCP, un port, un préfixe facultatif. `/Page1/Fader201,f,50` pour un fader (0 à 100 %). `/cmd,s,"…"` pour la ligne de commande. | faders et touches des exécuteurs, toute commande | « Receive Command » doit être activé pour `/cmd`. Les paquets OSC groupés (« bundles ») ne sont pas acceptés. Les adresses numérotées peuvent changer d'une version à l'autre. | [S1] |
| **OSC sortant** | mot-clé `SendOSC` | retours vers l'Ordonnanceur | — | [S1] |
| **Ligne de commande** | `Master 3.1 At BPM 128`, `Go+ Exec 402`, `FaderMaster Page 1.201 At 50` | speed masters (3.x), grand masters (2.x), exécuteurs | la numérotation des masters est déduite des exemples du manuel | [S7][S8][S1] |
| **Speed masters** | 16 masters, de 0 à 225 BPM, échelle ×/÷, Learn (tap). Le n° 16 est le **BPM master** qui suit le son. | phasers, séquences, cues, Bitmaps | 2.5 : boutons vitesse double et demi-vitesse par master | [S2][S3] |
| **Phasers** | vitesse, speed master, phase, largeur, mesure | mouvements et effets au tempo | la phase décale les projecteurs, pour un effet gauche-droite | [S9] |
| **Entrée son** | entrée audio de la console, ou n'importe quelle carte son de Windows sur onPC | 22 canaux : global, basses, médiums, aigus, 7 bandes, et leurs inverses. `SoundChannel` sur un attribut ou un phaser. Cue déclenchée par le son. BPM master. Sound Fade master. | doublon de l'analyse de Smode, et ne connaît pas la forme du morceau | [S4][S5][S6] |
| **Art-Net / sACN entrant** | univers en mode Input. Fusion HTP, LTP ou priorité. 128 univers en entrée au plus. | fusion **à la sortie** | les couleurs envoyées par Smode n'apparaissent pas dans la vue 3D de MA, et ne passent pas par le programmeur | [S12][S26] |
| **Commandes à distance** (DMX, MIDI) | un canal DMX ou une note ou un CC MIDI déclenche une touche ou pilote un fader, avec seuils et plages | exécuteurs, masters, vues | DMX en 8, 16 ou 24 bits. Les surfaces onPC ne font que allumer et éteindre, pas de fondu. | [S13][S14][S15] |
| **Bitmap** | image, vidéo ou **flux NDI** du pool vidéo, projeté sur une sélection de projecteurs | couleur, intensité… valeurs qui passent dans le programmeur | 1920 × 1080 au plus. 30 Hz recommandés (le DMX ne va pas plus vite). Le flux NDI doit être visible sur le réseau. | [S10][S11] |
| **Timecode** | LTC, MTC, ArtTimeCode | shows calés sur un temps | utile pour un show écrit, pas pour un DJ libre | [S16] |
| **Plugins Lua** | Lua 5.4, `Cmd()` | logique sur mesure dans la console | le support MA ne couvre pas les plugins | [S17] |
| **Générateurs** | « Random » | valeurs aléatoires sur des attributs | — | [S18] |
| **onPC seul** | 4 096 paramètres au plus | — | **pas de sortie sans matériel MA, même en Art-Net ou sACN** | [S19][S20] |
| **3D** | fenêtre 3D intégrée (faisceaux, haze) | prévisualisation | « MA 3D » est le visualiseur de grandMA2 | [S21][S22][S23] |

---

## 8. Trois architectures possibles

Rappel de l'existant [S27] :
- l'Ordonnanceur envoie déjà à MA `Goto Cue` à chaque changement d'état ;
- il envoie `FaderMaster Page 1.209 At <énergie>` 25 fois par seconde ;
- il envoie `FaderMaster Page 1.210 At BPM <bpm>` quand le BPM change.

D'après la carte du système, l'envoi `/audio/energy` de Smode est actuellement coupé.

### A. États + phasers MA au tempo divisé

- L'Ordonnanceur décide des états à la phrase, avec hystérésis et tenue (§5). Il déclenche les cues sur le premier temps.
- Il envoie trois tempos à trois speed masters : BPM, BPM ÷ 2, BPM ÷ 4 (`Master 3.1 At BPM 128`, `3.2 At BPM 64`, `3.3 At BPM 32`) [S7][S8].
- Chaque cue choisit son master : ambiance sur ¼ ou ½, pic sur 1× [S2][S9].
- **Pour** :
  - stable, on voit tout dans la 3D de MA ;
  - MA continue seul si Smode tombe (son BPM master en secours [S2]) ;
  - aucun clignotement parasite.
- **Contre** :
  - pas de réaction aux coups isolés ;
  - les phasers suivent le BPM mais pas forcément le premier temps de la mesure. Déclencher les cues sur le premier temps les recale à chaque changement [?].

### B. Bandes audio vers des faders MA (OSC)

- L'Ordonnanceur met en forme 2 ou 3 enveloppes (pulsation de basse, scintillement d'aigus) : attaque, retombée, profondeur plafonnée, 4 / s au plus.
- Il les envoie à 25–30 Hz sur des faders d'exécuteurs (`/Page1/Fader2xx,f,<0-100>` [S1]). Chaque fader porte une petite séquence : « pulsation washes 30 % », « étincelles pixels ».
- **L'état ouvre ou ferme la porte** : hors pic, l'Ordonnanceur envoie 0 ou une profondeur réduite [P].
- Variante B' : faire l'analyse dans MA avec `SoundChannel` [S5]. Plus simple, mais deux analyses différentes, et la porte est plus dure à tenir.
- **Pour** : réaction musicale fine, MA garde la main (masters, 3D).
- **Contre** :
  - plus de messages ;
  - risque de retrouver le « clignotement permanent » si la mise en forme est mal réglée ;
  - tenue de la ligne de commande à 25 Hz × 3 faders : à mesurer. Les adresses directes de fader sont peut-être plus légères que `/cmd` [?].

### C. L'image ou le masque vidéo vers les projecteurs (question 5)

- **C1, l'existant** : le GrandmaFixtureMapper échantillonne la vidéo et envoie en Art-Net. MA fusionne en HTP **à la sortie** [S26].
  - C'est le principe du « pixel mapping » vers Art-Net de Resolume Arena [S47].
  - Pour : même image que les LED, donc même direction et mêmes couleurs, au pixel près.
  - Contre : invisible dans la 3D de MA [S26]. Le grand master et le noir de MA ne coupent probablement pas cette partie [?].
- **C2, Bitmap NDI** : Smode envoie un flux NDI (le masque ou une version basse résolution de l'image) [S58]. MA l'utilise comme source de Bitmap [S10][S11].
  - Pour : les valeurs passent par MA (masters, cues, 3D) [S10].
  - Contre : 1080p et 30 Hz au plus, charge sur MA, NDI sur le réseau, paramètres onPC à débloquer [S10][S19].
- **Garder une seule langue visuelle [P]** :
  - la direction vient de Smode. Une chasse gauche-droite sur les LED donne la même chasse sur les lyres, via C1 ou C2 ;
  - sinon, l'Ordonnanceur transmet un indicateur « direction » qui choisit un phaser de MA avec la phase correspondante [S9].

### Recommandation

**A comme colonne vertébrale, un peu de B, et C1 pour la couleur et la direction. C2 à essayer ensuite** [P].

| Qui | Décide quoi |
|---|---|
| Smode | **couleur et direction** (C1), analyse audio |
| OrdonnanceurBridge | **quand** : états, hystérésis, tenues, portes des enveloppes, BPM (1×, ½, ¼) |
| grandMA3 | **intensité, mouvement, strobe, blinders, permission du laser**, et les presets plafonnés (strobe à 4 Hz au plus) |

On n'ajoute que **deux** enveloppes de B : la pulsation de basse sur les washes et la densité. Les aigus attendent que A et la première enveloppe soient validés.

### 8.4 Le « MIDI master » : partage manuel / automatique (question 7)

- Pratique des pros [S33] :
  - une base automatique ou écrite, et des reprises en main manuelles ;
  - un look de secours prêt ;
  - des cues d'urgence : pleine lumière, noir.
- Ailleurs : un « punt look » neutre, où rien ne bouge [S36] ; une macro qui vide les effets en cours [S34].
- **Principe [P]** : l'humain règle **des limites et des permissions**, l'automate choisit **dans ce cadre**. Le manuel gagne toujours.

| Commande MIDI [P] | Effet |
|---|---|
| Auto / Calme / Pic autorisé | plafond d'état : en « Calme », jamais de strobe, de blinder ni de laser rapide |
| Laser oui / non | permission du laser (l'arrêt d'urgence physique reste à part [S55][S56]) |
| Coupure strobes et blinders | interdit ces deux familles, quel que soit l'état |
| Noir (bascule) | grand master de MA **et** coupure de l'Art-Net de Smode, à cause de la fusion HTP [?] |
| Look de secours | look neutre, l'automate en pause |
| Figer | garde le look actuel, l'automate attend |
| « La phrase commence maintenant » | recale le compteur de phrases de l'Ordonnanceur |
| Fader plafond d'énergie | limite haute de l'énergie utilisée par l'automate |
| Fader intensité générale | grand master |

Le chemin : MIDI vers l'Ordonnanceur, qui connaît les états. Les coupures critiques (noir, laser) sont doublées par une commande MIDI directe dans MA [S13][S15].

**À décider avec vous** : liste des questions en fin de compte rendu.

---

## 9. Tester sur ce seul PC

En show, il y a deux machines [S27] :
- Smode sur 192.168.1.200 ;
- l'Ordonnanceur et grandMA3 sur 192.168.1.199, où l'OSC vers MA passe déjà en local (127.0.0.1:8000).

| Flux | De → vers | Adresse et port sur un seul PC | Remarque |
|---|---|---|---|
| OSC audio | Smode → Ordonnanceur | 127.0.0.1:9000 | en show : 192.168.1.199:9000 [S27] |
| OSC commandes | Ordonnanceur → grandMA3 | 127.0.0.1:8000 | déjà local en show [S27] |
| OSC retours | grandMA3 → Ordonnanceur | 127.0.0.1:9001 | [S27] |
| Art-Net | Smode → grandMA3 | IP réelle de la carte réseau, port 6454 | un seul logiciel peut *écouter* le 6454 sur une adresse [S59] |
| NDI (C2) | Smode → grandMA3 | découverte NDI automatique | [S58][S11] |

Étapes :
1. **Carte réseau.**
   - grandMA3 onPC ne règle pas l'IP dans son menu : cela se fait dans Windows [S24].
   - Le choix d'interface Art-Net de MA vaut pour tout l'Art-Net entrant et sortant [S12].
   - Il faut fixer une IP stable et l'utiliser partout. MA ne documente pas l'Art-Net sur 127.0.0.1 : préférer l'IP de la carte, ou un adaptateur de bouclage virtuel avec une IP fixe [?].
2. **Port 6454.**
   - Seul grandMA3 écoute. Smode ne fait qu'envoyer, en unicast vers cette IP.
   - Si un autre logiciel écoute aussi le 6454 (moniteur Art-Net…), il faut le fermer [S59].
3. **onPC sans matériel.**
   - Aucune sortie, même en Art-Net [S19].
   - La programmation et la vue 3D intégrée suffisent pour régler la logique [S21][S22]. Leur fonctionnement sans matériel est probable mais à confirmer [?].
   - MA 3D n'est pas nécessaire : c'est l'outil de grandMA2 [S23].
4. **Couleurs de Smode.**
   - Fusionnées à la sortie, elles n'apparaissent pas dans la 3D de MA [S26].
   - Pour les voir dans la 3D, il faut tester C2 (Bitmap NDI). Sinon, il faut regarder la prévisualisation de Smode.
5. **Audio.**
   - MA onPC peut écouter n'importe quelle entrée son de Windows (Sound Viewer, BPM master) [S4].
   - Partager la même entrée avec Smode marche en général en mode partagé de Windows, pas en ASIO exclusif [?].
6. **Carte graphique.**
   - grandMA3 2.5 est passé à Vulkan [S3], et la 3D demande un bon GPU [S21].
   - Avec Smode sur la même carte, il faut réduire la taille et la qualité de la fenêtre 3D [P].
7. **NDI capricieux** : désactiver les cartes réseau inutilisées [S60].
8. **Scénario de test [P].**
   - Un morceau à 128 BPM avec montée, drop et breakdown, en boucle.
   - Vérifier les points suivants :
     - les changements tombent sur les premiers temps ;
     - aucun strobe au-dessus de 2,1 / s ;
     - l'état tient au moins 8 mesures ;
     - le breakdown retire les couches en 1 ou 2 mesures ;
     - le « Noir » MIDI coupe aussi la partie Smode.

---

## 10. Sources

**grandMA3, MA Lighting (manuel 2.5 sauf mention)**
- [S1] OSC : https://help.malighting.com/grandMA3/2.5/HTML/remote_inputs_osc.html
- [S2] Speed Masters : https://help.malighting.com/grandMA3/2.5/HTML/masters_speed.html
- [S3] Nouveautés 2.5 : https://help.malighting.com/grandMA3/2.5/HTML/rn_features-2-5.html
- [S4] Sound Viewer : https://help.malighting.com/grandMA3/2.5/HTML/sound_viewer.html
- [S5] Mot-clé SoundChannel : https://help.malighting.com/grandMA3/2.5/HTML/keyword_soundchannel.html
- [S6] Sound : https://help.malighting.com/grandMA3/2.5/HTML/sound.html
- [S7] Mot-clé BPM : https://help.malighting.com/grandMA3/2.5/HTML/keyword_bpm.html
- [S8] Mot-clé Master : https://help.malighting.com/grandMA3/2.5/HTML/keyword_master.html
- [S9] Phasers : https://help.malighting.com/grandMA3/2.5/HTML/phaser.html
- [S10] Bitmap : https://help.malighting.com/grandMA3/2.5/HTML/bitmap.html
- [S11] Videos (source NDI) : https://help.malighting.com/grandMA3/2.5/HTML/videos.html
- [S12] Art-Net : https://help.malighting.com/grandMA3/2.5/HTML/dmx_ethernet_artnet.html
- [S13] Remote Inputs : https://help.malighting.com/grandMA3/2.5/HTML/remote_inputs.html
- [S14] DMX Remotes (2.4) : https://help.malighting.com/grandMA3/2.4/HTML/remote_inputs_dmx.html
- [S15] Mot-clé Remote : https://help.malighting.com/grandMA3/2.5/HTML/keyword_remote.html
- [S16] Timecode, connexions externes : https://help.malighting.com/grandMA3/2.5/HTML/timecode_external_connections.html
- [S17] Plugins : https://help.malighting.com/grandMA3/2.5/HTML/plugins.html ; mot-clé Lua : https://help.malighting.com/grandMA3/2.5/HTML/keyword_lua.html ; Cmd() (2.4) : https://help.malighting.com/grandMA3/2.4/HTML/lua_objectfree_cmd.html
- [S18] Générateurs (2.3) : https://help.malighting.com/grandMA3/2.3/HTML/generator.html
- [S19] Sortie DMX et onPC : https://help.malighting.com/grandMA3/2.5/HTML/qsg_output_dmx.html
- [S20] Nombre de paramètres : https://help.malighting.com/grandMA3/2.5/HTML/system_parameter_expand.html
- [S21] Fenêtre 3D (2.4) : https://help.malighting.com/grandMA3/2.4/HTML/patch_3d_viewer.html
- [S22] Page produit grandMA3 (visualiseur 3D intégré) : https://malighting.com/grandma3/
- [S23] FAQ MA 3D (grandMA2) : https://help.malighting.com/grandMA2/en/help/ma_3d/key_ma3dfaq.html
- [S24] Interface réseau (2.4) : https://help.malighting.com/grandMA3/2.4/HTML/network_interface.html
- [S25] Sortie de la 2.5 : https://www.malighting.com/news/article/grandma3-software-release-version-25-is-out-now-1521/ ; 2.6 en test (LDI 2026) : https://www.fullcompass.com/gearcast/ma-lighting-talks-grandma-and-more-ldi-2026

**Fichiers du projet**
- [S26] `2026/GrandMa/merge_artnet_couleur_grandma3.md`, qui cite le forum MA : https://forum.malighting.com/forum/thread/7996-turn-artnet-input-into-dimmer-values/
- [S27] `CarteDuSysteme.md` (flux, ports, machines)

**Pratique de l'éclairage et structure musicale**
- [S30] Joe Beardsmore, Chauvet (2024) : https://chauvetprofessional.com/news/joe-beardsmore-organic-light/
- [S31] Mouvement sans chaos, drops (Ticket Fairy) : https://www.ticketfairy.com/blog/kinetic-festival-lighting-without-chaos-movement-cues-for-drops
- [S32] Sécurité et euphorie (Ticket Fairy) : https://www.ticketfairy.com/blog/lighting-the-festival-crowd-for-safety-and-euphoria
- [S33] Timecode ou busking (Ticket Fairy) : https://www.ticketfairy.com/blog/lighting-for-bpm-festivals-timecode-vs-busking
- [S34] PLSN, « Ten Top Priorities when Building a Punt Show » (2016) : https://plsn.com/?p=270999
- [S35] Onstage Lighting, techniques de concert : https://onstagelighting.co.uk/band-lighting/concert-lighting-techniques/
- [S36] Chauvet, l'art du busking : https://chauvetprofessional.com/tech-talk-how-to-master-the-art-of-busking/
- [S37] Phrasing (DJ), Wikipédia : https://en.wikipedia.org/wiki/Phrasing_(DJ)
- [S38] Mixed In Key, énergie d'un set : https://mixedinkey.com/Book/Control-The-Energy-Level-Of-Your-DJ-Sets
- [S39] Drop (music), Wikipédia : https://en.wikipedia.org/wiki/Drop_(music)
- [S40] Spence 2011, correspondances intermodales : https://doi.org/10.3758/s13414-010-0073-7

**Outils automatiques**
- [S41] SoundSwitch Autoloops : https://inmusicsupport.freshdesk.com/en/support/solutions/articles/69000847100-autoloops-explained
- [S42] rekordbox Lighting, FAQ : https://rekordbox.com/en/support/faq/lighting-7/
- [S43] MaestroDMX, fiche et avis d'utilisateurs : https://www.thomann.co.uk/limbicmedia_maestrodmx.htm
- [S44] MADRIX S2L Frequency Flash : https://help.madrix.com/m5/html/madrix/hidd_effect_s2l_frequenzflash.html
- [S45] Lightjams, bandes de fréquence (forum) : https://groups.google.com/g/lightjams/c/eZxiBcPrTps
- [S46] ChamSys MagicQ, entrée audio : https://manualsdir.com/manuals/760818/chamsys-magicq-user-manual.html?page=276
- [S47] Resolume, sortie DMX : https://resolume.com/article/27
- [S48] Digital DJ Tips, éclairage pour DJ : https://www.digitaldjtips.com/beginners-guide-to-dj-lighting/

**Sécurité**
- [S50] Epilepsy Society, fiche avril 2025 (HSE 4 Hz, Ofcom 3 / s, fréquences à risque) : https://epilepsysociety.org.uk/sites/default/files/2025-04/PhotosensitiveepilepsyApril2025.pdf
- [S51] WCAG 2.2, critère 2.3.1 : https://www.w3.org/WAI/WCAG22/Understanding/three-flashes-or-below-threshold.html
- [S52] UIT-R BT.1702 (version 0 de 2005 ; la version 3 de 2023 n'a pas pu être lue) : https://www.itu.int/dms_pubrec/itu-r/rec/bt/R-REC-BT.1702-0-200502-I!!PDF-E.pdf
- [S53] Consignes de sécurité BBC sur les stroboscopes (copie en ligne, le site BBC n'a pas pu être lu) : https://bbcinsight.pages.dev/safety/resources/aztopics/strobe-lighting
- [S55] ILDA, fiche de sécurité des shows laser : https://www.ilda.com/resources/Safety/Laser_Light_Show_Safety_Overview_One_Page-v7-ILDA-logo.pdf
- [S56] Arrêté du 18 juin 2026 (lasers, ERP et plein air) :
  - Légifrance (illisible pour moi, erreur 403) : https://www.legifrance.gouv.fr/loda/article_lc/LEGIARTI000054303546
  - résumés : https://jurismetiers.fr/lasers-de-spectacle-et-erp-nouvelles-regles-de-securite/ et https://www.weblex.fr/weblex-actualite/salle-de-spectacle-un-usage-des-lasers-sous-controle

**Réseau et Smode**
- [S58] Smode, sortie NDI : https://doc.smode.io/reference/preferences/engine/devices/videoOutput/ndi-output/
- [S59] Deux logiciels Art-Net sur un PC (forum Resolume) : https://resolume.com/forum/viewtopic.php?p=52163
- [S60] Smode, problèmes de sortie NDI : https://www.smode.io/doc/ref/animation/device/how-to/fix-ndi-outputs-issues.htm
