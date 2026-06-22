# TP2 — Rapport : Docker Compose — Stack multi-services

## Contexte

L'objectif est d'écrire un `docker-compose.yml` qui fait fonctionner ensemble 3 services (API Node.js, PostgreSQL, frontend Nginx), persiste les données, externalise les secrets dans un fichier `.env`, et ajoute Adminer comme interface d'administration de la base.

---

## Étape 1 — Docker Compose

### Services définis

| Service | Image / Build | Port publié | Rôle |
|---------|--------------|-------------|------|
| `database` | `postgres:15-alpine` | Aucun (non exposé) | Base de données PostgreSQL |
| `api` | Build depuis `./api` | `3000:3000` | API Node.js, lit/écrit dans PostgreSQL |
| `frontend` | Build depuis `./frontend` | `8080:80` | Interface web servie par Nginx |

---

### Variables d'environnement de l'API

L'API reçoit ses variables via le `docker-compose.yml` :

| Variable | Valeur |
|----------|--------|
| `DB_HOST` | `database` (nom du service Compose) |
| `DB_PORT` | `5432` |
| `DB_NAME` | `${DB_NAME}` (depuis `.env`) |
| `DB_USER` | `${DB_USER}` (depuis `.env`) |
| `DB_PASSWORD` | `${DB_PASSWORD}` (depuis `.env`) |
| `PORT` | `3000` |

---

### Stabilisation du démarrage

- `depends_on: database` — Docker démarre le container `database` avant `api`.
- `restart: on-failure` — si PostgreSQL n'est pas encore prêt quand l'API démarre, elle redémarrera automatiquement jusqu'à ce que la connexion réussisse.

---

### Sécurité réseau

Le service `database` n'a aucun `ports:` déclaré. Il n'est donc pas accessible depuis la machine hôte (`localhost:5432` ne répond pas). Seuls les autres services du réseau Docker interne (`api`, `adminer`) peuvent le joindre via le nom `database`.

---

## Étape 2a — Volume pour la persistance

Un volume nommé `pg_data` est déclaré et monté sur `/var/lib/postgresql/data` dans le service `database` :

```yaml
volumes:
  - pg_data:/var/lib/postgresql/data
```

Cela permet aux données PostgreSQL de survivre à un `docker compose down` classique (sans le flag `-v`).

---

## Étape 2b — Fichier `.env` pour les secrets

Les valeurs sensibles sont externalisées dans un fichier `.env` local (non versionné) :

```env
DB_USER=tp2user
DB_PASSWORD=changeme123
DB_NAME=tp2db
```

Dans le `docker-compose.yml`, seules des références `${DB_PASSWORD}` apparaissent, jamais la vraie valeur.

---

## Étape 3 — Service Adminer

Adminer est ajouté comme 4e service :

| Paramètre | Valeur |
|-----------|--------|
| Image | `adminer` (officielle Docker Hub) |
| Port | `8081:8080` |
| Variable | `ADMINER_DEFAULT_SERVER=database` (pré-remplit le champ serveur) |

Adminer se connecte à `database` via le réseau Docker interne. La base reste non exposée sur l'hôte.

---

## `docker-compose.yml` final

```yaml
services:
  database:
    image: postgres:15-alpine
    environment:
      POSTGRES_USER: ${DB_USER}
      POSTGRES_PASSWORD: ${DB_PASSWORD}
      POSTGRES_DB: ${DB_NAME}
    volumes:
      - pg_data:/var/lib/postgresql/data

  api:
    build: ./api
    ports:
      - "3000:3000"
    environment:
      DB_HOST: database
      DB_PORT: 5432
      DB_NAME: ${DB_NAME}
      DB_USER: ${DB_USER}
      DB_PASSWORD: ${DB_PASSWORD}
      PORT: 3000
    depends_on:
      - database
    restart: on-failure

  frontend:
    build: ./frontend
    ports:
      - "8080:80"

  adminer:
    image: adminer
    ports:
      - "8081:8080"
    environment:
      ADMINER_DEFAULT_SERVER: database

volumes:
  pg_data:
```

---

## Guide de vérification

### 1. Lancer la stack

```powershell
cd SujetTP2
docker compose up --build
```

> Résultat attendu : les 4 services démarrent. Les logs affichent `database system is ready to accept connections` pour PostgreSQL et `API démarrée sur le port 3000` pour l'API.

---

### 2. Tester le frontend

Ouvrir `http://localhost:8080` dans le navigateur.

> Résultat attendu : la page s'affiche avec le titre "TP2 — Docker Compose" et un formulaire pour envoyer des messages.

---

### 3. Tester l'API

Ouvrir `http://localhost:3000/health` dans le navigateur.

> Résultat attendu :

```json
{"status":"ok"}
```

---

### 4. Tester la communication API — BDD

Depuis le frontend (`http://localhost:8080`), taper un message dans le formulaire et cliquer "Envoyer".

> Résultat attendu : le message apparaît dans la liste sous le formulaire avec sa date.

---

### 5. Vérifier que la BDD n'est pas exposée

```powershell
Test-NetConnection -ComputerName localhost -Port 5432
```

> Résultat attendu : `TcpTestSucceeded : False`. Le port 5432 n'est pas accessible depuis la machine hôte.

---

### 6. Tester Adminer

Ouvrir `http://localhost:8081` dans le navigateur.

> Résultat attendu : l'interface de connexion Adminer s'affiche.

Se connecter avec :

| Champ | Valeur |
|-------|--------|
| Système | PostgreSQL |
| Serveur | `database` (pré-rempli) |
| Utilisateur | `tp2user` |
| Mot de passe | `changeme123` |
| Base de données | `tp2db` |

> Résultat attendu : la table `messages` est visible et contient les messages envoyés depuis le frontend.

---

### 7. Tester la persistance des données

```powershell
docker compose down
docker compose up -d
```

Ouvrir `http://localhost:8080`.

> Résultat attendu : les messages envoyés précédemment sont toujours affichés. Les données ont survécu au redémarrage grâce au volume `pg_data`.

---

### 8. Vérifier l'absence de secrets en dur

```powershell
Select-String -Path docker-compose.yml -Pattern "password" -CaseSensitive:$false
```

> Résultat attendu : seules des références `${DB_PASSWORD}` apparaissent, jamais la valeur réelle du mot de passe.

---

## Critères de réussite

| Critère | Résultat attendu |
|---------|-----------------|
| Frontend accessible | `http://localhost:8080` affiche la page |
| API accessible | `http://localhost:3000/health` répond `{"status":"ok"}` |
| Communication API — BDD | Un message envoyé depuis le frontend s'affiche dans la liste |
| BDD non exposée | `localhost:5432` ne répond pas |
| Adminer accessible | `http://localhost:8081` affiche l'interface |
| Adminer connecté à la BDD | La table `messages` est visible dans Adminer |
| Données persistantes | Les messages survivent à `docker compose down` puis `docker compose up -d` |
| Pas de secrets en dur | `grep password docker-compose.yml` ne montre pas le vrai mot de passe |
