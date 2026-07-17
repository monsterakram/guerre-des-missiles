# Guerre des Missiles — IA évolutives

Simulation multi-agents où des bases s'affrontent avec des missiles pilotés par des réseaux de neurones évolués (neuroévolution, sans rétropropagation). Aucune dépendance, aucun serveur : un seul fichier HTML autonome à ouvrir dans un navigateur.

## Utilisation

Ouvrez `guerre-des-missiles.html` directement dans un navigateur (Chrome/Firefox/Safari récents). Aucune installation nécessaire.

## Contenu

- `guerre-des-missiles.html` — le jeu / la simulation.
- `cours-ia-evolutives.pdf` — un manuel d'introduction aux concepts d'IA évolutive utilisés (neurones artificiels, neuroévolution, perception, mémoire et communication émergente), suivi d'une explication des mécaniques de jeu et des comportements observés.

## Fonctionnalités principales

- Deux réseaux de neurones évolués par base : un pour la stratégie (IA-Base), un pour le pilotage en vol (IA-Missile), à cadences d'évolution découplées.
- Trois configurations de population : 4 bases indépendantes, 8 bases indépendantes, ou 4 équipes de 3 bases apparentées (lignées génétiques partageant un canal de communication émergent).
- Cinq types de missiles aux rôles tactiques distincts (standard, intercepteur, leurre, bélier anti-bouclier, porteur de sous-munitions).
- Auto-adaptation du taux de mutation, partage de fitness, archive de champions par spécialité, benchmark contre un champion gelé pour mesurer le progrès réel.
- Personnalité individuelle par missile, système d'ordres et de désobéissance, export/import complet des génomes.

Voir le PDF fourni pour une explication détaillée de chaque mécanisme.
