# Puissance 4 augmenté — bonus

Rédigé le **08/12/2026**. Au 08/12/2026, aucun des deux bonus n'est codé dans `jeu.py` : les attendus ci-dessous sont écrits avant le code. Les colonnes Observé et ✓/✗ restent vides tant que les cas n'ont pas été vérifiés.

Notation : colonnes 0 à 6, ligne 0 en haut, ligne 5 en bas ; retirer en colonne `c` se note `-(c+1)`. « Menu 1 » désigne l'option « Deux joueurs » du menu de `jeu.py`.

## Bonus 1 — Annuler

La saisie `u` annule le dernier coup joué, retrait compris, et redonne la main au joueur qui l'avait joué. Ce bonus n'existe qu'en mode deux joueurs.

**Déclenchement :** pendant une partie lancée par le menu 1, saisir `u` à la place d'un coup.

| N° | Situation de départ | Saisies | Attendu | Observé | ✓/✗ | Écrit le |
|---|---|---|---|---|---|---|
| B1-1 | Menu 1, partie vide | `3`, `4`, `u` | X seul en `[5][3]`, au joueur O, historique `[3]`. | | | 08/12/2026 |
| B1-2 | Menu 1, partie vide | `u` | Message de refus, grille vide, au joueur X, pas de plantage. | | | 08/12/2026 |
| B1-3 | Menu 1, partie vide | `0`, `0`, `-1`, `u` | X en `[5][0]`, O en `[4][0]`, au joueur X, historique `[0, 0]`. | | | 08/12/2026 |

## Bonus 2 — Sauvegarder puis reprendre

La saisie `s` enregistre la partie en cours dans le fichier `partie.json`, dans le dossier du jeu. L'option 4 du menu recharge ce fichier et reprend la partie là où elle s'était arrêtée.

**Déclenchement :** pendant une partie, saisir `s` à la place d'un coup pour sauvegarder ; au menu, choisir `4` pour reprendre.

| N° | Situation de départ | Saisies | Attendu | Observé | ✓/✗ | Écrit le |
|---|---|---|---|---|---|---|
| B2-1 | Menu 1, partie vide | `0`, `0`, `-1`, `s`, puis fin d'entrée ; relancer `python jeu.py`, puis menu `4` | O seul en `[5][0]`, au joueur O, historique `[0, 0, -1]`, la partie continue. | | | 08/12/2026 |
| B2-2 | Aucun `partie.json` dans le dossier du jeu | Menu `4` | Message d'erreur, retour au menu, pas de plantage. | | | 08/12/2026 |
| B2-3 | Un `partie.json` illisible (contenu : `pas du json`) | Menu `4` | Message d'erreur, retour au menu, pas de plantage. | | | 08/12/2026 |
