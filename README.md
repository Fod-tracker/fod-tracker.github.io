# Mon Ventre Tranquille

Une petite app web pour repérer les FODMAP dans son alimentation, à ouvrir dans le navigateur du téléphone.

- **Scanner** : on vise le code-barres d'un produit, l'app cherche ses ingrédients dans [Open Food Facts](https://fr.openfoodfacts.org) et donne un verdict vert, orange ou rouge, avec une explication pour chaque ingrédient en cause.
- **Aliment** : on tape un aliment (ex. « céleri ») et on obtient le verdict et la portion tolérée, d'après les données publiques de l'université Monash.
- **Recettes** : des idées de repas pauvres en FODMAP.

Cette app aide à repérer les FODMAP mais ne remplace pas l'avis d'un médecin ou d'un diététicien.

## Fichiers

- `index.html` : l'app complète (un seul fichier).
- `manifest.json` et les icônes : pour l'ajouter à l'écran d'accueil du téléphone.
- `source/app.html` : la même app, au format utilisé pour la version Claude.
