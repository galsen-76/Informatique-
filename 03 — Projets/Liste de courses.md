---
type: projet
statut: en-cours
debut: 2026-11-28
tags:
  - projet
  - docker
  - ci
---
# Liste de courses

> [!info] En une phrase
> Claude a écrit une petite appli qui marche (API FastAPI + page web + PostgreSQL). **Moi, j'écris le Dockerfile, le docker-compose et la CI GitLab.**

- Le code : `liste-courses.zip` (dans les fichiers du projet Claude), à dézipper dans WSL (`~/Projet/...`, pas dans `/mnt/c`).
- La même mission est dans le zip : `MISSION.md`.


L'appli marche déjà (lance les tests pour le vérifier). Toi, tu écris **3 fichiers** :
`Dockerfile`, `docker-compose.yml`, `.gitlab-ci.yml`. Une étape à la fois.
Les indices sont repliés : n'ouvre-les que si tu bloques 15 à 20 minutes.

---

## Étape 1 : le Dockerfile (l'appli seule, avec SQLite)

**But :** `docker build -t liste-courses .` puis `docker run -p 8000:8000 liste-courses`,
et la page s'ouvre sur http://localhost:8000.

- [ ] Partir d'une image Python 3.12 légère
- [ ] Installer les dépendances (lesquelles : `requirements.txt` ou `-dev` ?)
- [ ] Copier le code
- [ ] Lancer uvicorn

> [!tip]- Indice 1 : l'ordre des lignes
> Copie `requirements.txt` et fais le `pip install` AVANT de copier le code.
> Pourquoi ? Pense au cache des couches : quel fichier change le plus souvent ?

> [!tip]- Indice 2 : la page ne s'ouvre pas alors que le conteneur tourne
> Par défaut uvicorn écoute sur `127.0.0.1`, c'est-à-dire « l'intérieur du conteneur seulement ».
> Quelle adresse veut dire « toutes les interfaces » ?

> [!tip]- Indice 3 : CMD
> Regarde la commande du README (`uvicorn app.main:app ...`) et écris-la en forme JSON : `CMD ["...", "..."]`.

**Bonus :** un `.dockerignore` (que ne faut-il PAS copier dans l'image ?), et ne pas tourner en root (`USER`).

**Au bureau :** Docker Hub est bloqué. Ton image de base vient de Nexus (`vortex-nexus.assystem.com:5000/library/...`).
Peux-tu faire un seul Dockerfile qui marche chez toi ET au bureau ? (mot-clé : `ARG` avant `FROM`)

> [!note] Ce que j'ai compris (avec mes mots)
> 

---

## Étape 2 : docker-compose (l'appli + PostgreSQL)

**But :** `docker compose up --build`, la page marche, et la liste **survit** à un `docker compose down` puis `up`.

- [ ] Un service `db` (image postgres)
- [ ] Un service `api` construit depuis ton Dockerfile
- [ ] L'api reçoit `DATABASE_URL` qui pointe vers la base
- [ ] Les mots de passe viennent d'un fichier `.env` (copie `.env.example`), pas écrits en dur
- [ ] Les données sont gardées dans un volume

> [!tip]- Indice 1 : l'adresse de la base
> Le format est dans le README. Dans un compose, le « hote » n'est pas `localhost` :
> c'est le **nom du service**. Et quel est le port par défaut de PostgreSQL ?

> [!tip]- Indice 2 : les variables de l'image postgres
> La doc de l'image postgres parle de `POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_DB`.
> Compose lit le `.env` tout seul et remplace `${POSTGRES_USER}`.

> [!tip]- Indice 3 : l'api plante au démarrage « connection refused »
> L'api démarre avant que PostgreSQL soit prêt. `depends_on` seul ne suffit pas :
> cherche `healthcheck` + `pg_isready`, et `condition: service_healthy`.

> [!tip]- Indice 4 : où PostgreSQL range ses données
> `/var/lib/postgresql/data`. Un volume nommé déclaré en bas du fichier (`volumes:`).

**Vérifie :** `curl http://localhost:8000/api/health` répond `{"status":"ok"}`.
Dans les logs de l'api, la ligne `API ready (database: postgresql...)` doit dire **postgresql**, pas sqlite.

> [!note] Ce que j'ai compris (avec mes mots)
> 

---

## Étape 3 : la CI GitLab (sur ton GitLab.com perso)

**But :** à chaque push, GitLab lance les tests, puis construit l'image et la pousse dans le
Container Registry du projet.

- [ ] Deux stages : `test` puis `build`
- [ ] Job `test` : une image Python, installer `requirements-dev.txt`, lancer `python -m unittest -v`
- [ ] Job `build` : construire l'image et la pousser dans le registry du projet
- [ ] Si un test casse, l'image ne doit PAS être construite (essaie : casse un test exprès)

> [!tip]- Indice 1 : construire une image dans un job
> Sur gitlab.com, le plus courant : `image: docker:27` avec le service `docker:27-dind` (« Docker in Docker »).

> [!tip]- Indice 2 : se connecter au registry
> GitLab donne des variables toutes prêtes : `CI_REGISTRY`, `CI_REGISTRY_USER`, `CI_REGISTRY_PASSWORD`, `CI_REGISTRY_IMAGE`.
> Cherche « GitLab predefined variables ». Le mot de passe se passe avec `--password-stdin`.

> [!tip]- Indice 3 : le nom (tag) de l'image
> `latest` à chaque fois, on ne sait plus quelle version est laquelle.
> Il existe une variable avec le hash court du commit.

**Vérifie :** le pipeline est vert, et l'image apparaît dans *Deploy → Container Registry* du projet.

**Bonus :** ne mettre `latest` que sur la branche principale (`rules` ou `CI_DEFAULT_BRANCH`).

> [!note] Ce que j'ai compris (avec mes mots)
> 

---

## Si tu bloques

Dis-moi ce que tu as essayé et colle **la première ligne qui contient « error »**. Je te donne un indice.
J'ai une solution de côté : je ne la montre que si tu me la demandes.
