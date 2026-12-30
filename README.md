# MediRDV — Prise de rendez-vous médicaux

Application web de rendez-vous médicaux réalisée en **HTML, CSS et JavaScript**
(projet d'apprentissage, front-end uniquement, sans back-end ni base de données).

## Pages

- `index.html` — page d'accueil : présentation du service, fonctionnalités,
  « Comment ça marche ? » et accès connexion / inscription (patient ou médecin).
- `login.html` — page de connexion (formulaire e-mail / mot de passe,
  affichage/masquage du mot de passe).
- `patient/dashboard.html` — espace patient : prochains rendez-vous, actions
  rapides par spécialité (généraliste, dentiste, cardiologue, dermatologue…),
  activité récente et conseils santé.
- `css/style.css` — feuille de style principale.
- `js/main.js` — interactions de la page d'accueil : menu mobile, défilement
  fluide vers les ancres et effets au scroll.

## Lancer le projet

Ouvrir `index.html` dans un navigateur, ou servir le dossier avec un serveur
statique, par exemple :

```bash
python -m http.server 8000
# puis ouvrir http://localhost:8000
```

## État actuel / limites connues

Prototype front-end en cours de développement :

- certaines pages liées depuis l'interface ne sont pas encore présentes
  (`register.html`, `patient/recherche.html`, `patient/rendez-vous.html`,
  `patient/profil.html`) ;
- l'arborescence a été alignée sur les chemins référencés par les pages
  (`css/style.css`, `js/main.js`) lors de la préparation du dépôt ;
- aucune authentification réelle ni persistance des rendez-vous pour le moment.

## Technologies

HTML5, CSS3, JavaScript, Font Awesome (CDN).
