# ChessMasters

Jeu de collection de cartes de joueurs d’échecs (édition Halloween). Une seule page HTML, sans dépendance ni étape de build.

## Mettre en ligne avec GitHub Pages

1. Crée un dépôt sur GitHub (par ex. `chessmasters`) et envoie-y ces fichiers à la racine.
2. Dans le dépôt : **Settings → Pages**.
3. Sous **Build and deployment**, choisis **Deploy from a branch**, branche `main`, dossier `/ (root)`, puis **Save**.
4. Après une minute environ, le jeu est disponible sur `https://<ton-pseudo>.github.io/chessmasters/`.

## Tester en local

Ouvre simplement `index.html` dans un navigateur, ou lance `python3 -m http.server` puis va sur http://localhost:8000.

## À savoir

- La progression (pièces, cartes, succès, réglages) est enregistrée dans le `localStorage` du navigateur : elle est propre à chaque appareil et navigateur, et disparaît si on vide les données du site.
- La police du thème Halloween est chargée depuis Google Fonts ; sans connexion, le jeu utilise une police de secours.
