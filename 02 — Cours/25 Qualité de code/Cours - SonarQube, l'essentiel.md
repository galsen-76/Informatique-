---
type: course
order: 1
module: "[[Parcours]]"
tags:
  - cours
  - sonarqube
  - ci
---
# Cours - SonarQube, l'essentiel

Hors étapes du [[Parcours]], lié à l'étape 7 (CI). But : comprendre ce que fait SonarQube et comment on le branche sur n'importe quel projet dans une CI GitLab.

## Les mots du cours

| Mot | En une phrase |
| --- | --- |
| SonarQube | un serveur qui analyse le code et garde l'historique de sa qualité |
| Analyse statique | lire le code SANS le lancer pour trouver des problèmes |
| Scanner | le petit programme, lancé dans la CI, qui lit le code et envoie le résultat au serveur |
| Projet Sonar | la fiche d'un dépôt (ou d'un microservice) sur le serveur, repérée par sa `projectKey` |
| Bug | du code qui va probablement mal se comporter |
| Vulnérabilité | une faille de sécurité certaine (ex. mot de passe en dur) |
| Security hotspot | un endroit sensible qu'un humain doit relire (pas forcément une faille) |
| Code smell | du code qui marche mais sera dur à maintenir |
| Dette technique | le temps estimé pour corriger tous les code smells |
| Couverture | le % de lignes exécutées par les tests (Sonar la lit, il ne lance pas les tests) |
| Duplication | le % de code copié-collé |
| Quality profile | la liste des règles appliquées, par langage |
| Quality gate | les conditions pour dire « OK » ou « KO » à une analyse |
| Nouveau code | ce qui a changé depuis une référence (version, date, branche) : la gate juge surtout lui |
| Token | la clé secrète qui autorise le scanner à envoyer au serveur |

## 1. L'idée

SonarQube = un **contrôle technique du code**, à chaque push.

- Le **scanner** tourne dans un job de CI, à côté du code.
- Il envoie un rapport au **serveur SonarQube**.
- Le serveur applique les **règles** (quality profile), calcule les mesures, puis rend un verdict (**quality gate**).
- Le job de CI peut attendre ce verdict : gate KO → pipeline rouge.

```mermaid
flowchart TD
  P[Push GitLab] --> J[Job CI]
  J --> T[Tests + couverture]
  T --> S[Scanner]
  S --> Q[(Serveur Sonar)]
  Q --> G{Quality gate}
  G -->|OK| V[Pipeline vert]
  G -->|KO| R[Pipeline rouge]
```

**À quoi ça sert :** voir les problèmes AVANT la revue de code et la mise en prod, et avoir les mêmes règles pour tous les services.

## 2. Les deux réglages côté serveur

| | Quality profile | Quality gate |
| --- | --- | --- |
| Question | « Quelles règles je vérifie ? » | « Est-ce que c'est assez bon ? » |
| Par | langage (C#, TS, Python…) | projet (un seul par projet) |
| Exemple | « pas de `catch` vide » | « 0 nouveau bug, couverture du nouveau code ≥ 80 % » |

Par défaut : profil « Sonar way » et gate « Sonar way ». Pour des **critères communs**, on crée UN profil par langage et UNE gate, et on les met **par défaut** : tout nouveau projet les reçoit.

## 3. Un scanner par famille de projet

| Projet | Scanner | Où il trouve sa config |
| --- | --- | --- |
| JS / TS / Vue, Python, autre | `sonar-scanner` (CLI) | fichier `sonar-project.properties` à la racine |
| .NET (C#) | `dotnet-sonarscanner` | options sur la ligne de commande (begin / build / end) |
| Java (Maven, Gradle) | plugin Maven ou Gradle | `pom.xml` / `build.gradle` |

### Le fichier `sonar-project.properties` (CLI)
```properties
# Identité du projet sur le serveur (unique par microservice)
sonar.projectKey=mon-service
sonar.projectName=Mon service

# Où est le code, où sont les tests
sonar.sources=src
sonar.tests=tests

# Ce qu'on n'analyse pas (dépendances, build)
sonar.exclusions=**/node_modules/**,**/dist/**

# Rapport de couverture produit AVANT par les tests
sonar.javascript.lcov.reportPaths=coverage/lcov.info
# sonar.python.coverage.reportPaths=coverage.xml   (pour Python)
```
**À quoi ça sert :** le scanner sait QUI est le projet et QUOI lire. L'URL du serveur et le token ne vont PAS ici : ce sont des variables de CI.

### .NET : en trois temps
```bash
# 1. begin : le scanner se prépare (il s'accroche au build)
dotnet sonarscanner begin /k:"mon-service-dotnet" \
  /d:sonar.host.url="$SONAR_HOST_URL" \
  /d:sonar.token="$SONAR_TOKEN" \
  /d:sonar.cs.opencover.reportsPaths="**/coverage.opencover.xml"

# 2. build + tests : il observe la compilation
dotnet build
dotnet test --collect:"XPlat Code Coverage;Format=opencover"

# 3. end : il envoie le rapport au serveur
dotnet sonarscanner end /d:sonar.token="$SONAR_TOKEN"
```
**À quoi ça sert :** en C#, Sonar a besoin de VOIR la compilation, d'où le « sandwich » begin → build → end.

## 4. Le job GitLab, en général

```yaml
sonarqube:
  stage: test
  image: sonarsource/sonar-scanner-cli:latest   # image qui contient le scanner
  variables:
    # dossier de cache de Sonar (accélère les analyses suivantes)
    SONAR_USER_HOME: "${CI_PROJECT_DIR}/.sonar"
    # tout l'historique git : Sonar en a besoin pour savoir ce qui est « nouveau code »
    GIT_DEPTH: "0"
  cache:
    key: "${CI_JOB_NAME}"
    paths:
      - .sonar/cache
  script:
    # SONAR_HOST_URL et SONAR_TOKEN viennent des variables CI/CD (masquées)
    # qualitygate.wait : le job attend le verdict et échoue si la gate est KO
    - sonar-scanner -Dsonar.qualitygate.wait=true
```

Trois idées à retenir :
- **Les secrets** (`SONAR_TOKEN`) vont dans *Settings → CI/CD → Variables*, masqués, jamais dans le dépôt. Si on les met au niveau du **groupe** GitLab, tous les projets du groupe les reçoivent.
- **Ne pas répéter** : un job écrit une seule fois dans un dépôt commun, et chaque projet l'importe avec `include:` puis change seulement ce qui diffère.
- **Ordre** : les tests (qui produisent la couverture) passent AVANT le scanner.

```yaml
# Dans le .gitlab-ci.yml d'un projet : importer un modèle partagé
include:
  - project: "mon-groupe/modeles-ci"   # dépôt qui contient les modèles
    ref: main
    file: "/sonar.yml"
```

## 5. Plusieurs microservices

Deux cas :

| Organisation | Comment faire |
| --- | --- |
| Un dépôt par service | un projet Sonar par dépôt, le même modèle CI importé partout |
| Plusieurs services dans un dépôt (monorepo) | un projet Sonar par service : un job par dossier, chacun avec sa `projectKey` et ses `sonar.sources` |

```mermaid
flowchart TD
  M[Modèle CI commun] --> A[Service .NET]
  M --> B[Service Python]
  M --> C[Front Vue]
  A --> S[(Serveur Sonar)]
  B --> S
  C --> S
  S --> G[Même quality gate]
```

## 6. Dans un réseau d'entreprise

Le runner n'a pas Internet direct :
- l'**image du scanner** doit venir du registre interne (miroir), pas de Docker Hub ;
- le scanner télécharge parfois un **JRE** et des **plugins** depuis le serveur Sonar : il faut que le serveur soit joignable depuis le runner ;
- si le serveur est en HTTPS avec un **certificat d'entreprise**, Java (dans le scanner) doit le connaître, sinon erreur `PKIX path building failed`.

## Pièges

> [!warning] Erreurs fréquentes
> - Pas de couverture affichée (0 %) : les tests n'ont pas produit le rapport, ou le chemin dans `reportPaths` est faux. Sonar ne lance PAS les tests.
> - `GIT_DEPTH` laissé par défaut (clone partiel) : le « nouveau code » est faux, avertissement « shallow clone ».
> - Même `projectKey` pour deux services : ils s'écrasent sur le serveur.
> - Token dans le dépôt : il est compromis, il faut le révoquer.
> - Branches et merge requests : la version Community n'analyse que la branche principale (les autres branches demandent une édition payante ou un plugin).
> - Erreur `401` / `Not authorized` : token absent, expiré, ou sans droit d'analyse sur ce projet.

## Mon dessin

> [!todo] Mon schéma (à dessiner au stylet, sans regarder le cours)
> 1. Le trajet : push → job CI → tests → scanner → serveur → quality gate → pipeline vert ou rouge.
> 2. Sur le serveur, dessine deux boîtes : quality profile (les règles) et quality gate (le verdict), et ce qui va dans chacune.
> 3. Dans un coin : le modèle CI commun relié à 3 services de langages différents, chacun avec son scanner.
>
> Ensuite, envoie la photo à Claude : il te dit ce qui est juste et ce qui manque.

## Mes mots
> [!quote] Ce que j'ai compris, avec mes mots
>

## Pour aller plus loin
Doc officielle : [SonarQube et GitLab CI/CD](https://docs.sonarsource.com/sonarqube-server/analyzing-source-code/ci-integration/gitlab-ci-cd) · [[Cours - Docker, les bases solides]]
