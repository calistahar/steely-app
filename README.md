# Nom du projet

Serveur web statique basé sur l'image Docker `nginx:alpine`. Il sert les fichiers du dossier local `public/`.

## Prérequis

- [Docker](https://docs.docker.com/get-docker/) avec le plugin Compose (`docker compose version` doit répondre)
- Git

Sous Windows, il est recommandé d'utiliser WSL 2 et de placer le projet dans le système de fichiers Linux (par exemple `~/projet`), plutôt que dans `/mnt/c/...`.

## Ressources du projet

| Ressources et Liens |
|---|---|---|
| Pages Figma | [https://www.figma.com/design/tRI4vvDcYqMYHQ0VfZySci/STEELY_UI-UX_Harvel-Calista?node-id=1-4&t=Q02pckp1y32bvaVm-1]
| Tableau Trello | [(https://trello.com/invite/b/6b23e749fa60654055af81e1/ATTIeb43dc00ae152f1e452d78aa676415ad6557240F/ux-ui-design-steely)]

## Structure du projet

```
.
├── compose.yaml      # Définition du service nginx
├── public/           # Fichiers servis par le serveur (HTML, CSS, JS, images)
│   └── index.html
├── .env.example      # Modèle des variables d'environnement (versionné)
├── .env              # Variables locales (non versionné, créé par vous)
├── .gitignore
└── README.md
```

## Installation

1. Cloner le dépôt :

   ```bash
   git clone [https://github.com/calistahar/steely-app]
   cd <steely>
   ```

2. Créer votre fichier d'environnement à partir du modèle, puis renseigner les valeurs :

   ```bash
   cp .env.example .env          # Linux, macOS, WSL
   Copy-Item .env.example .env   # PowerShell
   ```

   Le fichier `.env` est ignoré par Git : ne le commitez jamais, il peut contenir des secrets.

3. Vérifier que le dossier `public/` contient au moins un `index.html`.

## Utilisation

Démarrer le serveur en arrière-plan :

```bash
docker compose up -d
```

Le site est alors accessible sur [http://localhost:8080](http://localhost:8080).

Commandes utiles :

| Commande | Action |
|---|---|
| `docker compose ps` | Afficher l'état du conteneur |
| `docker compose logs -f` | Suivre les logs en direct |
| `docker compose restart` | Redémarrer le service |
| `docker compose down` | Arrêter et supprimer le conteneur |

Les modifications des fichiers de `public/` sont visibles immédiatement : il suffit de recharger la page, sans redémarrer le conteneur.

## Configuration

Le service est défini dans `compose.yaml` :

```yaml
services:
  web:
    image: nginx:alpine
    ports:
      - "8080:80"
    volumes:
      - ./public:/usr/share/nginx/html:ro
```

- **Port** : pour changer le port d'accès, modifiez la partie gauche de `8080:80` (par exemple `8081:80`).
- **Volume** : `public/` est monté en lecture seule (`:ro`) sur le dossier servi par nginx.

## Dépannage

| Problème | Solution |
|---|---|
| `port is already allocated` | Le port est déjà utilisé : changez-le dans `compose.yaml` |
| Page `403 Forbidden` ou `404` | Vérifiez que `public/index.html` existe et est lisible (`chmod -R a+rX public`) |
| `Cannot connect to the Docker daemon` | Démarrez Docker (Docker Desktop, ou `sudo systemctl start docker`) |
| `'docker run' requires at least 1 argument` | Utilisez `docker compose up -d` et non `docker run` pour lancer le fichier `compose.yaml` |
| Erreur sur un `.env` introuvable | Créez-le avec `cp .env.example .env` |

## Contribuer

1. Créer une branche : `git checkout -b ma-fonctionnalite`
2. Committer vos changements : `git commit -m "Description du changement"`
3. Pousser la branche et ouvrir une demande de fusion (pull request)

## Licence

À compléter (par exemple MIT).
