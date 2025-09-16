# Monorepo Stack NestJS React PostgreSQL Docker

## Description

Ce projet est une application full-stack organisée en monorepo, utilisant :

- **Backend** : [NestJS](https://nestjs.com/) – Framework Node.js modulaire et scalable.
- **Frontend Web** : [React](https://reactjs.org/) – Interface utilisateur dynamique.
- **Frontend Mobile** : [React Native](https://reactnative.dev/) – (à venir)
- **Database** : [PostgreSQL](https://www.postgresql.org/) – Base de données relationnelle robuste.
- **Containerisation** : [Docker](https://www.docker.com/) – Orchestration via `docker-compose.yml`.

## Features

- **Authentification utilisateur** :
    - Inscription et connexion.
    - Stockage sécurisé des mots de passe (hash).
    - Authentification JWT pour l’API.

- **Frontend** :
    - React pour le web.
    - Communication avec l’API backend pour l’authentification et la gestion des données.

- **Backend** :
    - NestJS pour une architecture modulaire.
    - Endpoints RESTful pour la gestion des utilisateurs et l’authentification.

- **Database** :
    - PostgreSQL pour stocker les données utilisateurs et applicatives.

- **Monorepo & partage de code** :
    - Packages partagés : composants UI, types, helpers, configuration.

- **Dockerized Environment** :
    - Dockerfile pour chaque app.
    - `docker-compose.yml` pour lancer toute la stack.

## Prérequis

- [Docker](https://www.docker.com/get-started) installé sur votre machine.

## Getting Started

1. Clonez le repo :
    ```bash
    git clone git@github.com:monkeyDkz/Monorepo-stack-NestReact.git
    cd Monorepo-stack-NestReact
    ```

2. Lancez l’application avec Docker Compose :
    ```bash
    docker compose up --build
    ```

3. Accédez à l’application :
    - Frontend web : [http://localhost:5173](http://localhost:5173)
    - Backend API : [http://localhost:3000](http://localhost:3000)

## Structure du projet

```
monorepo/
├── apps/
│   ├── web/           # React frontend
│   ├── mobile/        # React Native app (à venir)
│   └── api/           # NestJS backend
├── packages/
│   ├── ui/            # Composants React partagés
│   ├── config/        # Fichiers de configuration
│   ├── types/         # Types/DTO partagés
│   └── utils/         # Helpers
├── docker-compose.yml
├── .env
└── README.md
```

## License

Ce projet est sous licence [MIT](LICENSE).