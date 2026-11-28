---
type: projet
statut: abandonné
fin: 2026-11-28
debut: 2026-11-28
depot: https://gitlab.com/exploration-project/tmdb
tags:
  - projet
---
# Films TMDB

> [!info] En une phrase
> Ma liste de films : je cherche un film (TMDB), je l'ajoute à « à voir », puis je le marque « vu » avec ma note. Chaque compte ne voit que sa liste.

Projet perso pour apprendre, pas pour être industrialisé. **Le front Vue est fait par Claude** (2026-11-28). Je code moi-même le backend .NET, le Dockerfile et la CI ; Claude m'aide par des indices.

- Mes tickets : [[Tickets Films TMDB]]
- Mes tâches : [[Tâches Films TMDB]]
- L'architecture du code : [[Films TMDB - architecture du code]]
- Ce que mon API doit renvoyer au front : [[Films TMDB - contrat d'API]]

## Les maquettes

[Ouvrir toutes les maquettes](https://claude.ai/artifact/WWPjvdwbt7icn1PN8Jy8m9) (bouton Play pour cliquer d'une page à l'autre)

| Page | Lien |
| --- | --- |
| Connexion | [ouvrir](https://claude.ai/artifact/WWPjvdwbt7icn1PN8Jy8m9#artboard-Main) |
| Inscription | [ouvrir](https://claude.ai/artifact/WWPjvdwbt7icn1PN8Jy8m9#artboard-Inscription) |
| Accueil | [ouvrir](https://claude.ai/artifact/WWPjvdwbt7icn1PN8Jy8m9#artboard-Accueil) |
| Explorer et recherche | [ouvrir](https://claude.ai/artifact/WWPjvdwbt7icn1PN8Jy8m9#artboard-Explorer) |
| Fiche film | [ouvrir](https://claude.ai/artifact/WWPjvdwbt7icn1PN8Jy8m9#artboard-Film) |
| Personnalité | [ouvrir](https://claude.ai/artifact/WWPjvdwbt7icn1PN8Jy8m9#artboard-Personne) |
| Collections | [ouvrir](https://claude.ai/artifact/WWPjvdwbt7icn1PN8Jy8m9#artboard-Collections) |
| Favoris | [ouvrir](https://claude.ai/artifact/WWPjvdwbt7icn1PN8Jy8m9#artboard-Favoris) |
| Historique | [ouvrir](https://claude.ai/artifact/WWPjvdwbt7icn1PN8Jy8m9#artboard-Historique) |
| Profil | [ouvrir](https://claude.ai/artifact/WWPjvdwbt7icn1PN8Jy8m9#artboard-Profil) |

## Comment ça marche

```mermaid
flowchart TB
  V[Front Vue] --> A[API .NET]
  A --> T[TMDB]
  A --> B[(PostgreSQL)]
```

La clé TMDB reste dans l'API : le front ne la voit jamais.

## Les étapes et leurs notions

Une étape = un ticket. **Nouveau** = Claude explique (un cours par étape dans 02 — Cours). **Déjà vu** = je retrouve seul dans mes notes.

| Étape | Nouveau | Déjà vu |
| --- | --- | --- |
| 1. Poser le projet | solution .NET en 4 projets (voir l'architecture), dépôt GitLab perso | dotnet new, projet Vue, compose PostgreSQL |
| 2. Chercher un film | HttpClient, appeler une API externe, garder une clé secrète (user-secrets) | controller, DTO de réponse, Zod |
| 3. Créer un compte | hacher un mot de passe, inscription et connexion, JWT | entité, DbContext, migration, couches |
| 4. Ma liste protégée | [Authorize], lire l'utilisateur dans le token (claims), « seulement mes films » | repository, clé étrangère, DTO |
| 5. Connexion côté Vue | ✅ fait par Claude (token, intercepteur axios, garde de route ; proxy au lieu de CORS) | services front, Zod |
| 6. Rester connecté | refresh token, expiration, déconnexion | |
| 7. Tout dans Docker | Dockerfile .NET multi-étapes, front servi par nginx | compose, image, volume |
| 8. CI GitLab | .gitlab-ci.yml : build, tests, images | tests xUnit |

## Questions
- [ ] 

## Ce que j'ai compris
%% À remplir avec mes mots, étape par étape. %%
- 

## Liens
- Groupe GitLab : https://gitlab.com/exploration-project/tmdb
- Dépôt du front : https://gitlab.com/exploration-project/tmdb/frontend
- Documentation TMDB : https://developer.themoviedb.org/docs
