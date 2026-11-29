RECETTIO — prototype PWA

Cette première version permet de tester l'interface et les fonctions principales :
- création, modification et suppression de recettes ;
- ingrédients avec quantités et unités ;
- instructions ;
- planning daté avec midi/soir/autre et portions ;
- liste de courses calculée à partir du planning.

IMPORTANT : cette version est un prototype local. Les données sont enregistrées dans le navigateur de l'appareil (localStorage). Elles ne sont PAS synchronisées entre deux téléphones. Le code d'accès partagé et la base cloud ne sont pas encore configurés. Ne saisissez pas de données sensibles.

Pour publier : héberger le dossier sur un hébergeur statique HTTPS (par ex. Cloudflare Pages). Pour le partage réel, connecter ensuite une base Supabase et mettre en place une vérification serveur du code d'accès.
