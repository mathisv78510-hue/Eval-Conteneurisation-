# TP1 — Rapport d'analyse : Réparer une image Docker cassée

## Niveau 1 — Analyse du Dockerfile

### Dockerfile original

```dockerfile
FROM node:18

WORKDIR /app

ENV API_KEY=sk-prod-abc123xyz456
ENV DB_PASSWORD=supersecret123
ENV DB_HOST=prod-db.monapp.com

COPY . .

RUN npm install

RUN npm run build

RUN apt-get update && apt-get install -y \
    curl \
    wget \
    vim \
    git \
    htop \
    net-tools

EXPOSE 3000

CMD ["node", "dist/index.js"]
```

---

### Problèmes identifiés — 7 au total

---

#### Problème 1 — Image de base trop lourde (ligne 1)

| Champ | Détail |
|-------|--------|
| Ligne | `FROM node:18` |
| Problème | Image complète Debian utilisée au lieu d'une variante alpine |
| Conséquence | Image de ~900 MB, bien au-delà de la limite de 200 MB. Surface d'attaque élargie avec des centaines de paquets système inutiles. |
| Correction | Remplacer par `FROM node:18-alpine` (~130 MB) |

---

#### Problème 2 — Secrets codés en dur (lignes 6–8)

| Champ | Détail |
|-------|--------|
| Lignes | `ENV API_KEY=...`, `ENV DB_PASSWORD=...`, `ENV DB_HOST=...` |
| Problème| Secrets et informations sensibles inscrits directement dans le Dockerfile |
| Conséquence | Les secrets sont gravés dans les layers de l'image. N'importe qui ayant accès à l'image peut les lire avec `docker inspect` ou `docker history`. Risque de fuite de credentials de production. |
| Correction| Supprimer ces trois lignes `ENV`. Les secrets doivent être passés au runtime via `docker run -e` ou un fichier `.env` (non versionné). |

---

#### Problème 3 — Mauvais ordre des instructions COPY (ligne 11)

| Champ | Détail |
|-------|--------|
| Ligne | `COPY . .` |
| Problème | Tout le projet est copié avant l'installation des dépendances |
| Conséquence | Le cache Docker est invalidé à chaque modification de n'importe quel fichier source, forçant une réinstallation complète des dépendances même si `package.json` n'a pas changé. Builds lents. |
| Correction| Copier d'abord `package*.json`, exécuter `npm install`, puis copier le reste du code. |

---

#### Problème 4 — Dépendances de développement en production (ligne 15)

| Champ | Détail |
|-------|--------|
| Ligne | `RUN npm install` |
| Problème | Installation sans exclusion des devDependencies |
| Conséquence | Les outils de développement (ex. `nodemon`) sont inclus dans l'image de production, l'alourdissant inutilement. |
| Correction | Utiliser `RUN npm install --omit=dev` pour n'installer que les dépendances de production. |

---

#### Problème 5 — Outils système inutiles (lignes 19–25)

| Champ | Détail |
|-------|--------|
| Lignes | `RUN apt-get install -y curl wget vim git htop net-tools` |
| Problème | Installation d'outils système non nécessaires à l'application |
| Conséquence | Image considérablement alourdie. Surface d'attaque élargie : chaque outil supplémentaire est un vecteur potentiel d'exploitation. |
| Correction | Supprimer entièrement ce bloc `RUN apt-get`. Pour un debug ponctuel, utiliser `docker exec` sur un container temporaire. |

---

#### Problème 6 — Absence de fichier `.dockerignore`

| Champ | Détail |
|-------|--------|
| Ligne | fichier absent |
| Problème | Aucun `.dockerignore` dans le projet |
| Conséquence | Les dossiers `node_modules/`, `.env`, `.git/` et les logs sont envoyés dans le contexte de build Docker. Build ralenti, image alourdie, risque d'inclure des fichiers sensibles. |
| Correction | Créer un fichier `.dockerignore` excluant : `node_modules/`, `.env`, `.git/`, `*.log`, `dist/`, `*.docx` |

---

#### Problème 7 — Exécution en tant que root

| Champ | Détail |
|-------|--------|
| Ligne | instruction `USER` absente|
| Problème | Le container tourne avec les droits root |
| Conséquence | Si un attaquant exploite une vulnérabilité de l'application, il obtient les droits root dans le container, ce qui peut permettre une escalade vers le système hôte. |
| Correction | Ajouter `USER node` avant l'instruction `CMD`. L'utilisateur `node` existe déjà dans les images Node officielles. |

---

## Niveau 2 — Réparation

### Dockerfile corrigé

```dockerfile
FROM node:18-alpine

WORKDIR /app

COPY package*.json ./

RUN npm install --omit=dev

COPY . .

RUN mkdir -p /app/data && chown node:node /app/data

USER node

EXPOSE 3000

CMD ["node", "index.js"]
```

### Récapitulatif des corrections appliquées

| # | Correction |
|---|-----------|
| 1 | `FROM node:18-alpine` — image légère (~130 MB au lieu de ~900 MB) |
| 2 | Suppression des trois `ENV` contenant des secrets (`API_KEY`, `DB_PASSWORD`, `DB_HOST`) |
| 3 | `COPY package*.json ./` avant `RUN npm install` — cache Docker exploité correctement |
| 4 | `npm install --omit=dev` — seules les dépendances de production sont installées |
| 5 | Suppression du bloc `apt-get install` — aucun outil inutile dans l'image |
| 6 | Suppression de `RUN npm run build` — l'application fonctionne directement avec `index.js` |
| 7 | `USER node` — le container ne tourne plus en root |
| 8 | `RUN mkdir -p /app/data && chown node:node /app/data` — dossier de données avec les bonnes permissions |

### Fichier `.dockerignore` créé

```
node_modules/
.env
*.log
.git/
dist/
*.docx
```

---

## Niveau 3 — Vérification

### 1. Build de l'image

```powershell
docker build -t tp1:corrige .
```

> Résultat attendu : le build se termine sans erreur avec le message  exporting to image.

---

### 2. Taille de l'image

```powershell
docker images tp1:corrige
```

> Résultat attendu :

```
REPOSITORY   TAG       IMAGE ID       CREATED          SIZE
tp1          corrige   xxxxxxxxxxxx   xx seconds ago   <200 MB
```

L'image fait moins de 200 MB (environ 130 MB).

---

### 3. Lancement de l'application

```powershell
docker run --rm -p 3000:3000 tp1:corrige
```

> Résultat attendu :

```
Serveur démarré sur le port 3000
```

Ouvrir `http://localhost:3000` dans le navigateur : la page s'affiche avec le formulaire de messages.

---

### 4. Vérification de l'utilisateur non-root

```powershell
docker run --rm tp1:corrige whoami
```

> Résultat attendu :

```
node
```

---

### 5. Vérification de l'absence de secrets

```powershell
docker inspect tp1:corrige --format "{{range .Config.Env}}{{println .}}{{end}}"
```

> Résultat attendu : seules les variables système Node.js apparaissent (`PATH`, `NODE_VERSION`, etc.). Aucune ligne contenant `API_KEY`, `DB_PASSWORD` ou `DB_HOST`.
