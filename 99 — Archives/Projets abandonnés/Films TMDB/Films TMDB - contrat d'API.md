---
type: reference
projet: Films TMDB
date: 2026-11-28
tags:
  - projet
  - dotnet
---
# Films TMDB - contrat d'API

Ce que le front attend de mon backend .NET. Copie de `CONTRAT-API.md` du dépôt du front. Retour au projet : [[Films TMDB]].

Le front appelle **`/api/...`**. Toutes les réponses sont en **JSON camelCase** (le défaut d'ASP.NET Core).
Chaque réponse est vérifiée par un schéma Zod (`src/schemas/`) : si un champ manque ou n'a pas le bon type, le front affiche « Le serveur a renvoyé une réponse inattendue » et l'erreur Zod exacte est dans la console du navigateur.

**Protégée** = il faut l'en-tête `Authorization: Bearer <accessToken>`, sinon **401**. L'utilisateur vient **du token**, jamais du corps de la requête.

Les erreurs suivent le format **ProblemDetails** d'ASP.NET Core : `{ "title", "status", "detail", "errors" }`. Le front affiche `errors` (le premier message) ou `detail`.

## Ordre conseillé (V1 d'abord)

| Étape | Routes |
| --- | --- |
| 3. Créer un compte | `auth/register`, `auth/login`, `me` |
| 2. Chercher un film | `movies/trending`, `movies/search`, `movies/{mediaType}/{id}`, `movies/discover`, `movies/genres` |
| 4. Ma liste | `watchlist` (les 5 routes) |
| 6. Rester connecté | `auth/refresh`, `auth/logout` |
| Après la V1 | `people`, `favorites`, `collections`, `history` |

Pour avancer page par page, garde `VITE_API_MOCK=true` tant qu'une partie n'existe pas côté back : tout le front fonctionne avec de fausses données.

---

## Authentification

### `POST /api/auth/register`
```json
{ "username": "oumar", "email": "toi@exemple.fr", "password": "motdepasse" }
```
**201** → `AuthResponse` · **409** si l'e-mail existe déjà · **400** si invalide (mot de passe < 8 caractères).

### `POST /api/auth/login`
```json
{ "email": "toi@exemple.fr", "password": "motdepasse" }
```
**200** → `AuthResponse` · **401** si e-mail ou mot de passe faux (même message dans les deux cas).

### `POST /api/auth/refresh`
```json
{ "refreshToken": "..." }
```
**200** → `AuthResponse` avec un **nouveau** refresh token (l'ancien ne doit plus marcher : rotation) · **401** si invalide ou expiré.

### `POST /api/auth/logout`
```json
{ "refreshToken": "..." }
```
**204**. Le serveur supprime ce refresh token.

### `AuthResponse`
```json
{
  "accessToken": "eyJhbGciOi...",
  "refreshToken": "un-texte-aléatoire-long",
  "expiresAt": "2026-11-28T17:00:00Z",
  "user": { "id": "3f2c...", "username": "oumar", "email": "toi@exemple.fr" }
}
```
`id` est une **chaîne** (un Guid, par exemple). L'access token dure peu (15 min) ; le refresh token plus longtemps (7 jours).

### `GET /api/me` (protégée)
```json
{
  "id": "3f2c...", "username": "oumar", "email": "toi@exemple.fr",
  "createdAt": "2026-11-28T15:00:00Z",
  "stats": { "watched": 34, "toWatch": 12, "favorites": 4 }
}
```

---

## Catalogue (mon API appelle TMDB, avec la clé côté serveur)

`mediaType` vaut `movie` (film) ou `tv` (série).

### `MovieDto` : un film dans une liste
```json
{ "tmdbId": 693134, "mediaType": "movie", "title": "Dune : Deuxième partie", "year": 2024,
  "posterUrl": "https://image.tmdb.org/t/p/w500/xxx.jpg", "voteAverage": 8.5 }
```
`year` et `posterUrl` peuvent être `null`. **Le back construit l'URL complète de l'image** (TMDB ne renvoie que la fin : `/xxx.jpg`).

### `PagedResult<T>`
```json
{ "page": 1, "totalPages": 12, "totalResults": 231, "results": [ ... ] }
```

| Route (toutes protégées) | Paramètres | Réponse |
| --- | --- | --- |
| `GET /api/movies/trending` | | `MovieDto[]` |
| `GET /api/movies/search` | `query`, `mediaType`, `page` | `PagedResult<MovieDto>` |
| `GET /api/movies/discover` | `mediaType`, `sort` (`popular`, `top_rated`, `recent`), `genreId`?, `year`?, `minRating`?, `page` | `PagedResult<MovieDto>` |
| `GET /api/movies/genres` | `mediaType` | `[{ "id": 878, "name": "Science-fiction" }]` |
| `GET /api/movies/{mediaType}/{tmdbId}` | | `MovieDetailsDto` ou **404** |

### `MovieDetailsDto` = `MovieDto` +
```json
{
  "originalTitle": "Dune: Part Two",
  "overview": "Le résumé…",
  "backdropUrl": "https://image.tmdb.org/t/p/w1280/yyy.jpg",
  "runtime": 166,
  "genres": ["Science-fiction", "Aventure"],
  "status": "Sorti",
  "releaseDate": "2024-02-28",
  "trailerUrl": "https://www.youtube.com/watch?v=...",
  "directors": [{ "tmdbId": 137427, "name": "Denis Villeneuve", "job": "Director" }],
  "cast": [{ "tmdbId": 1190668, "name": "Timothée Chalamet", "character": "Paul Atréides", "profileUrl": "https://..." }],
  "similar": [ /* MovieDto */ ]
}
```
`backdropUrl`, `runtime` (null pour une série), `releaseDate`, `trailerUrl` peuvent être `null`. Demande les infos à TMDB en français : `language=fr-FR`.

---

## Ma liste (protégée)

### `WatchlistItemDto`
```json
{
  "id": "a1b2...", "movie": { /* MovieDto */ },
  "status": "ToWatch", "rating": null,
  "addedAt": "2026-11-28T15:00:00Z", "watchedAt": null
}
```
`status` : `ToWatch` ou `Watched`. `rating` : entier de 1 à 5, ou `null`.

| Route | Corps | Réponse |
| --- | --- | --- |
| `GET /api/watchlist?status=ToWatch` | | `WatchlistItemDto[]` (sans `status` : tout), du plus récent au plus ancien |
| `GET /api/watchlist/{mediaType}/{tmdbId}` | | `WatchlistItemDto` ou **404** si pas dans ma liste |
| `POST /api/watchlist` | `{ "mediaType": "movie", "tmdbId": 693134 }` | **201** `WatchlistItemDto` (statut `ToWatch`) · **409** si déjà dedans |
| `PUT /api/watchlist/{id}` | `{ "status": "Watched", "rating": 4 }` | `WatchlistItemDto` · **404** si pas à moi |
| `DELETE /api/watchlist/{id}` | | **204** |

Règles : un film une seule fois par utilisateur ; `rating` seulement si `Watched` ; repasser en `ToWatch` efface la note et `watchedAt`.

---

## Après la V1 (protégées)

### Personnalités
| Route | Réponse |
| --- | --- |
| `GET /api/people/popular?page=1` | `PagedResult<PersonDto>` |
| `GET /api/people/search?query=…&page=1` | `PagedResult<PersonDto>` |
| `GET /api/people/{tmdbId}` | `PersonDetailsDto` |

```json
// PersonDto
{ "tmdbId": 1190668, "name": "Timothée Chalamet", "knownFor": "Acteur", "profileUrl": "https://..." }
// PersonDetailsDto = PersonDto +
{ "biography": "…", "birthday": "1995-12-27", "placeOfBirth": "New York", "credits": [ /* MovieDto + "character" */ ] }
```

### Favoris
`kind` : `movie`, `tv` ou `person`.

| Route | Corps | Réponse |
| --- | --- | --- |
| `GET /api/favorites` | | `FavoriteDto[]` |
| `POST /api/favorites` | `{ "kind": "movie", "tmdbId": 693134 }` | **201** `FavoriteDto` · **409** si déjà |
| `DELETE /api/favorites/{id}` | | **204** |

```json
{ "id": "…", "kind": "movie", "tmdbId": 693134, "title": "Dune : Deuxième partie", "imageUrl": "https://...", "addedAt": "…" }
```

### Collections
| Route | Corps | Réponse |
| --- | --- | --- |
| `GET /api/collections` | | `CollectionDto[]` |
| `POST /api/collections` | `{ "name": "SF et fantasy" }` | **201** `CollectionDto` |
| `GET /api/collections/{id}` | | `{ "id", "name", "items": MovieDto[] }` |
| `PUT /api/collections/{id}` | `{ "name": "…" }` | `CollectionDto` |
| `DELETE /api/collections/{id}` | | **204** |
| `POST /api/collections/{id}/items` | `{ "mediaType": "movie", "tmdbId": 693134 }` | **204** |
| `DELETE /api/collections/{id}/items/{mediaType}/{tmdbId}` | | **204** |

```json
// CollectionDto
{ "id": "…", "name": "SF et fantasy", "itemCount": 24,
  "previews": [{ "title": "Dune", "posterUrl": "https://..." }] }   // 3 premiers titres au plus
```

### Historique
| Route | Corps | Réponse |
| --- | --- | --- |
| `GET /api/history` | | `HistoryEntryDto[]`, du plus récent au plus ancien |
| `POST /api/history` | `{ "kind": "movie", "tmdbId": 693134 }` | **204** (une seule ligne par fiche : on met à jour la date) |
| `DELETE /api/history` | | **204** (tout effacer) |

```json
{ "id": "…", "kind": "person", "tmdbId": 1190668, "title": "Timothée Chalamet", "imageUrl": "https://...", "viewedAt": "…" }
```
