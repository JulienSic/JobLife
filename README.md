# JobLife Platform

JobLife est une application web complète pensée pour matcher rapidement candidats et recruteurs.

## Fonctionnalités clés

- **Accueil soigné** : présentation des offres phares, recherche filtrée multi-critères et catégories mises en avant.
- **Catalogue d'offres** : filtrage par ville, catégorie, entreprise, mode de travail et recherche plein texte.
- **Espace Admin** : validation des offres, gestion des entreprises, catégories, utilisateurs et candidatures.
- **Portails dédiés** : parcours candidat pour suivre ses candidatures, interface recruteur pour publier et gérer ses annonces.
- **Expérience responsive** : UI moderne optimisée pour desktop et mobile.

## Stack

- Frontend : Angular standalone + Tailwind CSS
- Backend : Node.js / Express, Sequelize, JWT pour l'authentification
- Base de données : PostgreSQL

## Démarrage rapide

```bash
# Installer les dépendances
npm install --prefix front/job-teaser
npm install --prefix back

# Lancer le front (http://localhost:4200)
ng serve

# Lancer l'API (http://localhost:3000)
node server.js
```

Pense à configurer ton fichier `.env` côté back (JWT_SECRET, DATABASE_URL, etc.) avant de démarrer.

Bon build !
