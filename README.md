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
- Configuration de la période, des personnes, des types de repas et des besoins par date/personne/type (portions décimales possibles : 0,25, 0,5…).
- Jauge globale de la période : objectif = somme des portions de chaque personne, pour chaque jour et type de repas de la période. Elle s'affiche sur l'Accueil et dans le Planning.
- Ajouter une recette au planning compte toutes ses portions dans la jauge (un plat de 4 portions ajoute 4). Supprimer le repas les retire.
- Les repas hors période sont signalés et ne comptent pas dans la jauge. Un dépassement de l'objectif s'affiche en surplus.
- Stock de restes avec quantité, date de préparation et date limite. Le nombre de portions utilisées est saisi manuellement et déduit du disponible.
- Liste de courses générée depuis les recettes planifiées (recette entière à chaque ajout) ; les repas provenant de restes ne génèrent pas d'ingrédients à acheter.
- Export/import JSON.

## Limites connues
- Données enregistrées dans localStorage : elles restent sur ce navigateur/appareil. Il n'y a pas de synchronisation entre deux iPhone, pas de compte et pas de code commun.
- Le planning est une liste triée par date, pas encore un calendrier visuel avancé.
- La liste de courses agrège les mêmes aliments uniquement si leur unité est identique. Aucune conversion g/ml/pièce n'est effectuée.
- La jauge est un indicateur : l'application ne bloque pas les ajouts au-delà de l'objectif.
- Les repas déjà planifiés gardent leur nombre de portions d'origine si la recette est modifiée ensuite.
- La création d'un reste à partir d'une recette cuisinée n'est pas automatisée.
- Aucune donnée nutritionnelle n'est stockée ou calculée.

## Fichiers
- `index.html` : interface
- `style.css` : styles
- `app.js` : logique, jauge et stockage local
- `manifest.json` : configuration PWA
- `sw.js` : cache hors ligne de base
