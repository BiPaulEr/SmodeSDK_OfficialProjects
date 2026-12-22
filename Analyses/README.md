# Analyses

Rapports d'analyse et de tests faits pendant la préparation du nouveau projet de référence. Ils sont copiés tels quels depuis le dossier de travail temporaire de Claude.

Les chemins vers ce dossier temporaire (captures, scripts, projets de test générés), cités dans les rapports, ne sont pas conservés. Chaque rapport donne ses abréviations de chemins au début.

| Fichier | Sujet | Conclusion en une ligne |
|---|---|---|
| `2026-12-22_CopiesMaitres.md` | Ce que fait la copie que Smode lance pour chaque fichier référencé | Elle envoie de l'OSC, écrit ses erreurs dans le journal et n'est rendue qu'une fois : tout ce qui agit seul s'enregistre éteint dans le fichier et s'allume depuis l'instance. |
| `2026-12-22_ContratBriqueMidi.md` | Inventaire des contrôles MIDI de chaque orchestrateur | La base de `OrchestratorMidi_Conception.md` : chaque contrôle, sa cible et ses identifiants. |
| `2026-12-22_EssaiPorteMenuNumero.md` | Essai dans Smode de la porte « Menu = Numéro » | La porte marche dans une brique référencée, et le nom du rapport se construit à partir du Numéro. |
| `2026-12-22_BusAudio.md` | Comment les briques reçoivent l'audio | Énergie et BPM par « link from » ; pour les bandes, l'analyseur et AubioBands passent dans le projet. |
| `2026-12-22_LaserProjetReference.md` | Le laser dans le projet de référence | Une brique par laser ; Laser Output et Line Field restent dans le projet et passent par pointeurs. |
| `2026-12-22_LaserLineFieldDansBrique.md` | Le Line Field passe-t-il dans une brique référencée ? | Oui : le pointeur passe et la brique alimente le Line Field du projet. |
| `2026-12-22_RapportsOsc.md` | Les rapports `/Smode/Report*` et OscSoftware | D'où venaient les rapports en double, et le contrat Identifier / Numero / Menu. |
| `2026-12-22_GrandMA_BoucleDeTest.md` | Piloter et observer grandMA3 onPC depuis un script, et ce que fait l'énergie aujourd'hui | Faisable : commandes en OSC `/cmd`, relecture par un plugin Lua, grandMA3 verrouillé sur 127.0.0.1 car ce PC est sur le réseau du show. Les orchestrateurs ne retirent jamais d'élément, et l'énergie se recale en 3 à 7 s. |
| `2026-12-22_LumiereEtSon_Recherche.md` | Recherche : comment associer la lumière à la musique, et ce que grandMA3 sait recevoir | Le pic se mérite, on change de look à la phrase, le battement fait bouger sans flasher, on divise le tempo ; Smode décide couleur et direction, grandMA3 intensité, mouvement et strobe. |
| `2026-12-22_GrandMA_PlanV1.md` | Ce que contiennent les cues du show grandMA, et ce qu'il faut y changer pour la V1 | La Sequence 1 n'a aucun dimmer : les washes et les lyres suivent ensemble le fader d'énergie 209, sans plancher. Mettre les planchers dans les cues, et envoyer ½ et ¼ du tempo à Speed2 et Speed3. |
| `2026-12-22_BusAudio_et_HubLaser.md` | Les questions 13 (bus audio) et 15 (hub laser) de `A_valider.md`, expliquées pour y répondre vite | Audio : garder B, les liens d'AudioLinks, déjà en place dans Subkultur, sans code. Laser : le hub existe déjà, c'est `2026/Laser/LaserBrique.compo` ; il reste à choisir entre Main (conseillé) et une content map « Laser » à part. |

Les décisions qui en sortent sont dans `A_valider.md` et `OrchestratorMidi_Conception.md`.
