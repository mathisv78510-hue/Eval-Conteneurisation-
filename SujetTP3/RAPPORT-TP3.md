# TP3 — Rapport : Conteneurisation de TaskFlow
## Contexte

TaskFlow est une application de gestion de tâches composée de 3 services :

- frontend : interface web statique servie par Nginx
- backend : API REST Node.js (gestion des tâches)
- cache : Redis pour le stockage et la persistance des tâches

L'objectif est de conteneuriser l'application pour qu'une personne qui clone le repo puisse lancer toute la stack avec `docker compose up --build`.

---

## Structure du projet

SujetTP3/
├── backend/
│   ├── Dockerfile        # Image Docker du backend Node.js
│   ├── server.js         # API REST TaskFlow
│   └── package.json      # Dépendances Node.js
├── frontend/
│   ├── Dockerfile        # Image Nginx du frontend
│   └── index.html        # Interface web TaskFlow
├── docker-compose.yml    # Services frontend, backend, cache
├── .env.example          # Template des variables d'environnement
├── .dockerignore         # Fichiers exclus du contexte Docker
└── RAPPORT-TP3.md        # Ce rapport
```

---

## Étape 1 — Dockerfile backend

```dockerfile
FROM node:20-alpine

WORKDIR /app

COPY package*.json ./

RUN npm install

COPY . .

EXPOSE 3001

CMD ["npm", "start"]
```

### Choix techniques

| Choix | Justification |
|-------|--------------|
| `node:20-alpine` | Image légère (~130 MB) comme demandé dans le sujet |
| `COPY package*.json` avant `COPY . .` | Exploite le cache Docker — les dépendances ne sont réinstallées que si `package.json` change |
| `EXPOSE 3001` | Le backend écoute sur le port 3001 |
| `CMD ["npm", "start"]` | Lance `node server.js` tel que défini dans `package.json` |
| Aucun secret, aucun outil inutile | Bonne pratique de sécurité et de taille d'image |

---

## Étape 2 — Dockerfile frontend

```dockerfile
FROM nginx:alpine

COPY index.html /usr/share/nginx/html/index.html

EXPOSE 80
```

### Choix techniques

| Choix | Justification |
|-------|--------------|
| `nginx:alpine` | Image légère pour servir des fichiers statiques |
| `COPY index.html ...` | Copie dans le dossier par défaut de Nginx |
| Pas de config Nginx custom | Le projet n'en fournit pas, la config par défaut suffit |

---

## Étape 3 — `docker-compose.yml`

```yaml
services:
  frontend:
    build: ./frontend
    ports:
      - "${FRONTEND_PORT:-8080}:80"
    depends_on:
      - backend
    networks:
      - taskflow-net

  backend:
    build: ./backend
    ports:
      - "${BACKEND_PORT:-3001}:3001"
    environment:
      BACKEND_PORT: 3001
      REDIS_HOST: cache
      REDIS_PORT: 6379
      REDIS_PASSWORD: ${REDIS_PASSWORD:-}
    depends_on:
      - cache
    restart: on-failure
    networks:
      - taskflow-net

  cache:
    image: redis:7-alpine
    volumes:
      - redis_data:/data
    networks:
      - taskflow-net

volumes:
  redis_data:

networks:
  taskflow-net:
```

### Choix techniques

| Choix | Justification |
|-------|--------------|
| 3 services (`frontend`, `backend`, `cache`) | Architecture demandée dans le sujet |
| `cache` sans `ports:` | Redis n'est accessible que par le backend via le réseau Docker interne |
| `REDIS_HOST=cache` | Le backend joint Redis par nom de service |
| `restart: on-failure` sur `backend` | Stabilise le démarrage si Redis n'est pas encore prêt |
| Volume nommé `redis_data` | Les données Redis persistent après `docker compose down` |
| Réseau `taskflow-net` | Tous les services partagent un réseau Docker commun isolé |
| Ports configurables via `.env` | Valeurs par défaut incluses (`:-8080`, `:-3001`) |

---

## Étape 4 — `.env.example` et `.dockerignore`

### `.env.example`

```env
APP_ENV=local
BACKEND_PORT=3001
FRONTEND_PORT=8080
REDIS_HOST=cache
REDIS_PORT=6379
REDIS_PASSWORD=change-me-if-needed
```

Aucune vraie valeur sensible. Sert de modèle pour créer un fichier `.env` local.

### `.dockerignore`

```
node_modules/
.env
*.log
.git/
dist/
build/
```

Empêche l'envoi de fichiers inutiles ou sensibles dans le contexte de build Docker.

---

## Guide de vérification

### 1. Lancer la stack

```powershell
cd SujetTP3
docker compose up --build
```

> Résultat attendu : les 3 services démarrent. Les logs affichent `TaskFlow API démarrée sur le port 3001` et `Connecté à Redis`.

---

### 2. Vérifier que les 3 services tournent

```powershell
docker compose ps
```

> Résultat attendu : les 3 services (`frontend`, `backend`, `cache`) sont en statut `Up`.

---

### 3. Tester le frontend

Ouvrir `http://localhost:8080` dans le navigateur.

> Résultat attendu : la page TaskFlow s'affiche avec le formulaire d'ajout de tâches et les compteurs (Total, Terminées, En cours).

---

### 4. Tester le backend

Ouvrir `http://localhost:3001/health` dans le navigateur.

> Résultat attendu :

```json
{"status":"ok","redis":"connected"}
```

---

### 5. Tester l'application

Depuis le frontend (`http://localhost:8080`) :

1. Taper "Ma première tâche" et cliquer "Ajouter" → la tâche apparaît dans la liste
2. Cliquer "Terminer" sur la tâche → elle est barrée
3. Cliquer "Supprimer" → elle disparaît

> Résultat attendu : les compteurs Total / Terminées / En cours se mettent à jour automatiquement.

---

### 6. Vérifier que Redis n'est pas exposé

Le service `cache` n'a aucun `ports:` dans le `docker-compose.yml`. Redis n'est pas accessible depuis `localhost`.

```powershell
Test-NetConnection -ComputerName localhost -Port 6379
```

> Résultat attendu :`TcpTestSucceeded : False`.

---

### 7. Tester la persistance des données

```powershell
docker compose down
docker compose up -d
```

Ouvrir `http://localhost:8080`.

> Résultat attendu : les tâches ajoutées précédemment sont toujours affichées. Les données ont survécu au redémarrage grâce au volume `redis_data`.

Note : l'image `redis:7-alpine` active les RDB snapshots par défaut, ce qui assure la persistance sur disque.

---

### 8. Vérifier l'absence de secrets en dur

```powershell
Select-String -Path docker-compose.yml -Pattern "password" -CaseSensitive:$false
```

> Résultat attendu : seule la référence `${REDIS_PASSWORD:-}` apparaît, jamais de vraie valeur.

---

## Critères de réussite

| Critère | Résultat attendu |
|---------|-----------------|
| Commande unique | `docker compose up --build` lance la stack depuis la racine |
| Frontend | `http://localhost:8080` affiche l'interface TaskFlow |
| Backend | `http://localhost:3001/health` répond `{"status":"ok","redis":"connected"}` |
| Cache interne | Redis n'est pas exposé sur `localhost`, seul le backend l'utilise |
| Persistance | Un volume nommé `redis_data` est déclaré pour Redis |
| Configuration | `.env.example` présent, pas de secret en dur dans `docker-compose.yml` |
| Contexte Docker | `.dockerignore` présent et cohérent |
