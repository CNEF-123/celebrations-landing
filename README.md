# Célébrations 2028 – page vitrine

Site statique d'une seule page : HTML, CSS et JavaScript, sans framework ni étape de compilation.

## Contenu du dossier

- `index.html` : la page entière, avec ses styles (écrits directement sur chaque élément) et son script en bas de fichier.
- `assets/` : le logo, les illustrations et les petites illustrations décoratives (format WebP).

## Mettre en ligne

Il suffit de copier le dossier tel quel sur n'importe quel hébergement de fichiers statiques : le serveur de lecnef.org, un sous-domaine comme celebrations.lecnef.org, Netlify, GitHub Pages, etc. Il n'y a rien à installer.

Pour tester sur un ordinateur, ouvrez `index.html` dans un navigateur.

## Ce que fait le script

- **Compte à rebours** : le nombre de jours avant le 12 novembre 2028 (« Plus que N jours »).
- **Carte 2028** (partie « Trouver une célébration ») : les départements ayant répondu « oui », la recherche par numéro ou par nom, et la fiche qui s'affiche au clic.
- **Carte 2025** : les lieux des célébrations 2025, avec la fiche affichée au clic.

Les données des deux cartes sont dans la variable `DATA`, en bas de `index.html`. La position des épingles est écrite directement dans les deux SVG de la page.

## Avant la mise en ligne

- **Polices** : la police Urbanist est chargée depuis Google Fonts. Pour éviter tout appel à Google (question RGPD), téléchargez-la (par exemple avec le paquet npm `@fontsource/urbanist`), hébergez-la avec le site et remplacez la ligne `fonts.googleapis.com` par une règle `@font-face` locale.
- **Contenus à valider** :
  - chiffres 2025 (« 90 cultes en commun », « +70 000 protestants évangéliques ») ;
  - réponses de la FAQ ;
  - liste des départements 2028, arrêtée au 20 novembre 2026.
- **Carte 2028** : c'est un aperçu statique. Dans le vrai site, elle devra être alimentée par la base de données des célébrations (voir le cahier des charges, interface 3).
- **Position des épingles** : elle est approximative (coordonnées des communes saisies à la main). La carte définitive devra utiliser un service de géolocalisation.
