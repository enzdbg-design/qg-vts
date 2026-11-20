# QG VTS Rallye Passion

Le Quartier Général animé des agents IA de VTS Rallye Passion : un open space en pixel art où 32 agents, répartis en 9 pôles, travaillent en direct.

- `index.html` : la page complète (moteur pixel art, agents, fiches, barre d'outils).
- Polices : Anton, Bebas Neue, Montserrat, Silkscreen (licence SIL Open Font).
- Hébergement : Vercel, site statique, sans étape de build.

Mode nuit : ajouter `#nuit` à l'adresse, ou cliquer sur ☾.

## Missions

Le bouton LANCER confie une mission à un agent. Elle devient une issue GitHub (étiquette `mission`).
Une tâche Claude programmée la réalise (voir `missions/INSTRUCTIONS.md`) et publie le résultat dans l'onglet **Missions** du QG.

Pour que le QG enregistre les missions lui-même, ajoute sur Vercel (Settings → Environment Variables) :
- `GITHUB_TOKEN` : jeton GitHub à accès limité à ce dépôt, permission « Issues : Read and write ».
- `QG_CODE` : un code de ton choix, demandé une fois par appareil pour voir et confier les missions.

Sans ces variables, LANCER ouvre la mission pré-remplie sur GitHub (il suffit de cliquer « Create »).
