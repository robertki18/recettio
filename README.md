# Recettio V2 – première base fonctionnelle

## Inclus
- PWA installable (manifest + service worker).
- Référentiel d'aliments modifiable avec énergie, protéines, glucides, sucres, lipides, fibres et sel.
- Recettes avec ingrédients, quantités et calcul nutritionnel par portion.
- Besoins individuels exprimés en **nombre d'occasions de manger par jour**.
- Planning de repas individuels et jauge de couverture.
- Export JSON de sauvegarde.

## Limites à ce stade
- Les données sont stockées localement dans le navigateur (localStorage) : pas encore de synchronisation entre deux iPhone.
- La liste de courses est une base cochable, mais l'agrégation automatique complète des ingrédients du planning reste à développer.
- Le planning est une première vue fonctionnelle, pas encore un calendrier jour/semaine/mois.
- Le catalogue alimentaire est un petit jeu de démonstration, pas l'import officiel CIQUAL.
- Les conversions d'unités et les densités ne sont pas encore implémentées : les quantités de recette sont pour l'instant saisies en g/ml.
- Les valeurs nutritionnelles saisies sont indicatives ; vérifier les données avant usage.

## Lancer
Déployer les fichiers sur un hébergement HTTPS statique (par exemple Cloudflare Pages). Ouvrir l'URL dans Safari sur iPhone, puis Partager > Sur l'écran d'accueil.

## Prochain développement
1. Import officiel CIQUAL avec attribution et champs nutritionnels disponibles.
2. Unités et conversions fiables (avec densités spécifiques).
3. Calendrier jour/semaine/mois et besoins configurables par jour et type de repas.
4. Génération/agrégation de la liste de courses depuis les recettes planifiées.
5. Backend sécurisé, code d'accès commun, authentification serveur et synchronisation multi-appareils.
6. Règles d'accès et sauvegardes côté serveur.
