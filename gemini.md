# Workflow & Règles — Tableau de Bord The Dingle Way 2027

## Architecture & Déploiement
- **Dépôt GitHub :** `yanicktanefo/dingle-way-2027` (branche `main` déployée automatiquement sur GitHub Pages : `https://yanicktanefo.github.io/dingle-way-2027/`).
- **Intégration Google Sites :** Le site est intégré **Par URL** dans Google Sites. Ne jamais demander de copier-coller le HTML dans Google Sites ; toute modification poussée sur `main` met automatiquement le site à jour.
- **Versioning :** Incrémenter le numéro de version affiché dans le pied de page de `index.html` (`v1.1`, `v1.2`, etc.) à chaque mise à jour et utiliser des messages de commit clairs.
- **Séparation des données :** Les données d'itinéraire (`data/itinerary.json`) et de vols (`data/flights.json`) sont séparées de `index.html`. Pour tout changement d'étape, de date ou de pub, ne jamais modifier `index.html` : éditer uniquement le fichier JSON concerné. Ne jamais stocker de données privées en clair dans le dépôt public.

## Règles de Contenu & Confidentialité (STRICT)
- **Zéro donnée personnelle publique :** Ne jamais afficher de noms de participants, numéros de réservation (PNR), numéros de billets, numéros de sièges ou coordonnées privées dans `index.html`.
- **Écusson officiel :** Toujours utiliser `./logo%20compostelle%202027%20irelande.jpg` (hébergé à la racine du dépôt) avec secours automatique.
- **PackFlow v2 :** Garder le module **PackFlow v2** en statut **« À VENIR »** (aucun formulaire ni synchronisation active) tant que l'application n'est pas finalisée.
- **Langue :** Tout le contenu visible par les utilisateurs doit être rédigé en français.