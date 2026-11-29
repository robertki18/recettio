# Recettio V3

PWA en français pour gérer les aliments, recettes, besoins de repas, planning, restes et liste de courses.

## Installation / publication
1. Décompresser l'archive.
2. Remplacer les fichiers de l'ancienne version dans le dépôt GitHub par ceux de ce dossier (racine du dépôt).
3. Publier le dépôt avec GitHub Pages ou Cloudflare Pages.
4. Ouvrir l'URL publiée dans Safari sur iPhone, puis Partager > Sur l'écran d'accueil.

Le service worker et le manifeste nécessitent une origine HTTPS (ou localhost).

## Fonctionnalités
- Aliments définis librement par leur nom, sans macros ni nutrition.
- Recettes avec ingrédients, quantités, unités, instructions et rendement en portions.
- Configuration de la période, des personnes, des types de repas et des besoins par date/personne/type.
- Planification d'une recette ou d'un reste pour un nombre de repas individuels.
- Stock de restes avec quantité, date de préparation et date limite. Les portions affectées à des repas sont déduites du disponible. Supprimer un repas restitue automatiquement la disponibilité, car le stock de base n'est pas détruit.
- Liste de courses générée depuis les recettes planifiées ; les repas provenant de restes ne génèrent pas d'ingrédients à acheter.
- Export/import JSON.

## Limites connues
- Données enregistrées dans localStorage : elles restent sur ce navigateur/appareil. Il n'y a pas de synchronisation entre deux iPhone, pas de compte et pas de code commun.
- Le planning est une liste triée par date, pas encore un calendrier visuel avancé.
- La liste de courses agrège les mêmes aliments uniquement si leur unité est identique. Aucune conversion g/ml/pièce n'est effectuée.
- Les besoins sont éditables par date, personne et type. Le total de couverture est un indicateur global ; l'application ne bloque pas automatiquement les repas au-delà des besoins.
- Les portions de reste sont saisies manuellement. La création d'un reste à partir d'une recette cuisinée n'est pas automatisée.
- Aucune donnée nutritionnelle n'est stockée ou calculée.
- La publication et la configuration du domaine/hébergement restent à effectuer.

## Fichiers
- `index.html` : interface
- `style.css` : styles
- `app.js` : logique et stockage local
- `manifest.json` : configuration PWA
- `sw.js` : cache hors ligne de base
