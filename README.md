# Skills : préparer son projet avant de le confier à l'IA

Six skills pour Claude. Ils aident à préparer un projet avant de demander à l'IA d'y travailler, puis à l'avancer une tâche à la fois.

| Skill | À dire à Claude | Ce qu'il laisse |
|---|---|---|
| Où j'en suis | « Où j'en suis ? » | rien : il lit `suivi.md` et dit ce qui vient ensuite |
| Brainstorming | « J'ai une idée de projet : ... » | `brainstorming.md` |
| Brief | « Fais le brief. » | `brief.md` |
| Planifier | « Planifie mon projet. » | `plan.md` et `suivi.md` |
| Feu vert | « Feu vert : est-ce que tout se tient ? » | le résultat, dans `suivi.md` |
| Faire une tâche | « Tâche suivante. » | le résultat de la tâche, cochée dans `suivi.md` |

Un dossier par projet : tous ses fichiers y vivent. Au retour sur un projet, commencez par « Où j'en suis ? ».

## Installer

**Claude Code** (dont l'onglet Code de Claude Desktop) : dites à Claude

> Installe dans mes skills personnels les skills de https://github.com/fakossa-c/skills

**claude.ai** : dans Settings > Capabilities, activez « Code execution and file creation ». Compressez chaque dossier de skill dans son propre zip, puis importez-le par Customize > Skills > « + » > Create skill > Upload a skill.
