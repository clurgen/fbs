# FBS — site de ma chaîne YouTube (front)

> Site web en React pour présenter les vidéos et les « Fatmen » de ma chaîne YouTube Fatblack Sekai, avec espace d'administration des contenus.

![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-5-7952B3?logo=bootstrap&logoColor=white)
![SuperTokens](https://img.shields.io/badge/Auth-SuperTokens-FF9933)

## Contexte

Mini-projet personnel (août 2022) : un site pour ma chaîne YouTube, mon premier projet complet front + back en autonomie. Le serveur est dans [`fbs-back`](https://github.com/clurgen/fbs-back).

## Fonctionnalités

- Accueil avec carrousel des dernières vidéos.
- Liste des vidéos par catégorie (`/videos`, `/videos/fbs`, `/videos/opening`, `/videos/rewiew`) avec pagination.
- Fiche vidéo ; création, modification et suppression d'une vidéo (formulaires avec React Hook Form, envoi d'image).
- Section « Fatmen » (fiches de personnages/éléments de la chaîne) avec le même cycle création / lecture / modification.
- Authentification (inscription, connexion) via SuperTokens ; routes d'édition protégées.
- Notifications (React-Toastify), troncature de texte, rendu HTML des descriptions.

## Stack technique

| Domaine | Outils |
|---|---|
| Front | React 18 (Create React App), React Router 6, React-Bootstrap |
| Formulaires | React Hook Form |
| Auth | `supertokens-auth-react` |
| Réseau | Axios, services par ressource (`article`, `fatman`, `user`) |

## Architecture

```
src/
├── App.js                         routes + configuration SuperTokens
└── components/
    ├── services/                  appels API (article, fatman, user)
    └── views/                     Home, Article, Fatman, User, Navbar, Header, Footer
```

## Installation et lancement

```bash
npm install
npm start          # http://localhost:3000
npm run build
```

Variable lue dans le code : `REACT_APP_HOST_API` (URL du back). Le back doit être démarré. [À COMPLÉTER : état de la mise en ligne actuelle du site]

## Captures d'écran

[À COMPLÉTER : capture de l'accueil]

## Ce que ce projet m'a appris

- Découper une application React en vues et services, et gérer le CRUD complet d'une ressource.
- Mettre en place l'authentification avec un fournisseur dédié.
- Travailler avec un back maison, l'envoi d'images et un déploiement.

## Pistes d'amélioration

- Retirer le fichier `.env.production` du dépôt (le suivi de ce type de fichier doit être évité) et fournir un `.env.example`.
- Migrer de Create React App (non maintenu) vers Vite, passer en TypeScript, ajouter des tests.
- Rendre le site responsive/accessible de façon vérifiée ; remplacer l'injection de HTML des descriptions par un rendu assaini.
