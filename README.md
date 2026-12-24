# StreamPulse-app

StreamPulse est une plateforme de streaming vidéo pensée pour le confort visuel, sur ordinateur comme sur mobile.

Ce dépôt contient l'environnement de développement du projet : un serveur web Nginx qui affiche la page d'attente, et une base de données PostgreSQL. Les deux tournent dans Docker.

## Liens du projet

- Tableau Trello : [Voir le tableau](https://trello.com/b/MP5UGQr4/streampulse)
- Maquettes Figma : [Voir les maquettes](https://www.figma.com/design/sHpovGuCMqrMlisQbRaqYT/Maquettage-StreamPulse?node-id=0-1)


## Prérequis

- [Git](https://git-scm.com/)
- [Docker Desktop](https://www.docker.com/products/docker-desktop/) (ou Docker Engine avec Docker Compose)
- Sous Windows : WSL2 activé

## Installation

1. Cloner le dépôt :

   ```bash
   git clone https://github.com/Manel1906/StreamPulse-app.git
   cd StreamPulse-app
   ```

2. Créer le fichier `.env` à partir du modèle :

   ```bash
   cp .env.example .env
   ```

   Modifiez ensuite les valeurs dans `.env`, en particulier `POSTGRES_PASSWORD`. Ce fichier ne doit jamais être versionné : il est exclu par `.gitignore`.

3. Lancer les conteneurs :

   ```bash
   docker compose up -d
   ```

4. Ouvrir le site dans le navigateur : <http://localhost:8080>

## Commandes utiles

| Action | Commande |
|---|---|
| Voir l'état des conteneurs | `docker compose ps` |
| Voir les logs | `docker compose logs -f` |
| Arrêter les conteneurs | `docker compose down` |
| Arrêter et supprimer les données de la base | `docker compose down -v` |

## Architecture Docker

| Service | Image | Rôle | Port |
|---|---|---|---|
| `web` | `nginx:alpine` | Sert le dossier `./public` (monté en bind mount) | `8080:80` |
| `db` | `postgres:16-alpine` | Base de données, configurée par `.env` | non exposé |

- **Réseau `streampulse-net`** : réseau interne. La base de données n'est pas accessible depuis l'extérieur.
- **Réseau `front`** : permet au service `web` d'être joignable sur le port 8080.
- **Volume `pg_streampulse_data`** : conserve les données de la base même quand les conteneurs sont supprimés.

## Structure du projet

```
StreamPulse-app/
├── public/              # Fichiers servis par Nginx
│   ├── index.html       # Page d'attente
│   └── css/
│       └── style.css
├── docker-compose.yml   # Services web et db
├── .env.example         # Modèle des variables d'environnement
├── .gitignore           # Exclut .env
├── CLAUDE.md            # Règles du projet
└── README.md
```

## Organisation Git

- `main` : version stable
- `dev` : branche d'intégration
- `feat/*` : une branche par fonctionnalité, fusionnée dans `dev`

Les messages de commit suivent la norme [Conventional Commits](https://www.conventionalcommits.org/fr/) : `feat:`, `fix:`, `docs:`, `chore:`.

