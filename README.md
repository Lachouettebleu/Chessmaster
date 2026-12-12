# ChessMasters — refonte visuelle

Cette première base de refonte conserve le catalogue, les règles et les mécaniques du fichier HTML d’origine, tout en remplaçant son habillage par une interface noire, moderne et responsive.

## Lancer le jeu

Ouvrir `index.html` dans un navigateur récent. Le jeu reste autonome et utilise le stockage local du navigateur pour la progression.

## Publier sur GitHub Pages

1. Créer un dépôt GitHub nommé `chessmasters` (ou un autre nom).
2. Ajouter `index.html` et ce `README.md` à la racine du dépôt.
3. Dans **Settings → Pages**, choisir **Deploy from a branch**, puis `main` et `/ (root)`.
4. Enregistrer : GitHub Pages publiera le jeu.

## Sauvegarde cloud

La version d’origine s’appuyait sur une API `window.claude` propre à son environnement. Cette dépendance a été désactivée dans cette base pour éviter une fausse promesse de synchronisation hors de cet environnement. La sauvegarde cloud multi-appareils devra être raccordée à un service dédié (par exemple Supabase) avec authentification et règles de sécurité configurées. La progression locale reste disponible en attendant.

## À savoir

- Le jeu garde les fonctionnalités existantes : boosters, collection, recherche, quiz, duel, boutique, succès, carte personnalisée, paramètres, mises à jour et mode développeur.
- Les illustrations de cartes dépendent des photos présentes dans la sauvegarde ou importées par le joueur ; les cartes sans photo gardent un visuel de remplacement sobre.
- Le fichier est une première étape de refonte : la prochaine étape est de séparer les données, l’interface et le système de sauvegarde pour faciliter l’évolution du jeu.
