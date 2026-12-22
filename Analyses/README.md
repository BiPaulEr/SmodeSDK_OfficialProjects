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

Les décisions qui en sortent sont dans `A_valider.md` et `OrchestratorMidi_Conception.md`.
