# Documentation du Projet Encyclopédie de l'Univers de Harry Potter

## Page d'Accueil
Lorsque vous accédez à l'application, vous êtes dirigé vers la page d'accueil qui présente une introduction à l'encyclopédie de l'univers de Harry Potter. Vous y trouverez des liens vers les différentes sections : Potions, Sorts, Livres, et Personnages.

## Navigation
Utilisez les liens dans la barre de navigation pour accéder aux différentes sections de l'encyclopédie.

## Page des Potions
Consultez la liste des potions de l'univers de Harry Potter. Vous pouvez également utiliser la fonction de recherche pour trouver une potion spécifique. La pagination est également disponible pour naviguer entre les différentes pages de potions.

## Page des Sorts
Explorez les sorts utilisés dans l'univers de Harry Potter. Vous pouvez rechercher des sorts spécifiques et naviguer entre les différentes pages de sorts grâce à la pagination.

## Page des Livres
Découvrez les différents livres de la saga Harry Potter. Utilisez la fonction de recherche pour trouver un livre particulier.

## Page des Personnages
Consultez la liste des personnages clés de l'univers de Harry Potter. Vous pouvez rechercher des personnages spécifiques et naviguer entre les différentes pages de personnages grâce à la pagination.

## Technologie utilisé pour le projet

- `Axios` : Nous avons utilisé axios afin de récupérer des données depuis l'API PotterDB.
- `Vue router` : Nous avons utilisé Vue router pour la navigation entre les différentes pages de l'application.

## Structure du Projet
Le projet est structuré de la manière suivante :

- `src` : Ce répertoire contient tout le code source de l'application Vue.js.

  - `components` : Contient les composants Vue utilisés pour construire les différentes pages de l'application.

  - `router.js` : Fichier de configuration du routeur Vue Router, qui définit les différentes routes de l'application.

  - `App.vue` : Composant racine de l'application, qui contient le point d'entrée pour l'affichage des différentes pages.

  - `main.js` : Fichier principal de l'application Vue.js, qui initialise l'application et configure les plugins nécessaires.

  - `style.css` : Feuille de style globale de l'application.

  - `layout.vue` : Composant de mise en page qui définit la structure de base de toutes les pages de l'application.

- `public` : Ce répertoire contient les ressources statiques de l'application, telles que les images.

- `README.md` : Fichier de documentation du projet, qui contient des informations sur l'installation, l'utilisation et la structure du projet.

- `package.json` : Fichier de configuration de npm qui répertorie les dépendances du projet et définit les scripts npm.

- `vite.config.js` : Fichier de configuration de Vite, le bundler utilisé pour construire l'application Vue.js.

A savoir que tout est en anglais.

Cette structure permet une organisation claire du code source de l'application, facilitant ainsi le développement et la maintenance du projet.
