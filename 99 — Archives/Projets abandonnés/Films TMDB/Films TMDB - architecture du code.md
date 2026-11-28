---
type: architecture
projet: "[[Films TMDB]]"
tags:
  - projet
---
# Films TMDB - architecture du code

> [!info] En deux phrases
> La même architecture en couches que DeepCompliance : **Controller → Service → Repository → base**, avec des DTO entre le front et le back. En plus, une règle qui rend le code maintenable : **le cœur (Core) ne dépend de rien**, ce sont les autres projets qui dépendent de lui.

Inspiré de DeepCompliance (Api / Core, AbstractService, BaseRepository) et du guide Microsoft « Architecture Clean » (Core, Infrastructure, Web), en version simple.

## Vue d'ensemble

```mermaid
flowchart TB
  V[Vue] --> C[Controller]
  C --> S[Service]
  S --> R[Repository]
  S --> T[Client TMDB]
  R --> B[(PostgreSQL)]
```

## Le back : 4 projets dans une solution

```
MesFilms.sln
├── MesFilms.Api              la porte d'entrée HTTP
│   ├── Controllers/          AuthController, MoviesController, WatchlistController
│   ├── Middleware/           ErrorHandlingMiddleware : exception → réponse HTTP propre
│   ├── Extensions/           AddCore(), AddInfrastructure() : les enregistrements d'injection
│   └── Program.cs            branche tout, dans le bon ordre
│
├── MesFilms.Core             le cœur : les règles, sans base ni HTTP
│   ├── Entities/             User, WatchlistItem
│   ├── Dtos/                 ce qui voyage (requêtes et réponses)
│   ├── Interfaces/           IAuthService, IWatchlistRepository, ITmdbClient…
│   ├── Services/             AuthService, MovieService, WatchlistService
│   ├── Mappers/              entité ↔ DTO
│   └── Exceptions/           NotFoundException, ConflictException…
│
├── MesFilms.Infrastructure   tout ce qui parle à l'extérieur
│   ├── Data/                 AppDbContext, Configurations/, Migrations/
│   ├── Repositories/         BaseRepository<T>, UserRepository, WatchlistRepository
│   ├── Tmdb/                 TmdbClient, TmdbOptions, les classes du JSON de TMDB
│   └── Auth/                 JwtTokenGenerator, PasswordHasher
│
└── MesFilms.Tests            xUnit : les services, avec de faux repositories
```

### Infrastructure, en clair

Pense à un **restaurant** :

| Projet | Au restaurant | Dans l'appli |
| --- | --- | --- |
| **Api** | le serveur : prend la commande, apporte l'assiette | les controllers |
| **Core** | le chef et ses recettes : **ce qu'il faut faire** | les services, les règles, les interfaces |
| **Infrastructure** | les fournisseurs et le frigo : **d'où viennent les choses** | la base (EF Core), TMDB (HttpClient), le hash, le JWT |

Le chef dit « il me faut des tomates » (une **interface** : `IWatchlistRepository`). Il ne sait pas quel fournisseur les livre. Infrastructure, c'est le fournisseur (`WatchlistRepository`, qui utilise `AppDbContext`). On change de fournisseur sans changer la recette.

**Comment savoir si un fichier va dans Infrastructure ?** Il parle à quelque chose **hors de ton code** : une base, une API externe, un fichier, une librairie de sécurité. Sinon, il va dans Core.

### Qui a le droit d'utiliser qui

| Projet | Connaît | Ne connaît pas |
| --- | --- | --- |
| **Core** | rien (seulement .NET) | EF Core, HTTP, TMDB |
| **Infrastructure** | Core | Api |
| **Api** | Core, Infrastructure (seulement pour l'injection) | — |
| **Tests** | Core | la vraie base, le vrai TMDB |

> [!tip] Le truc qui rend ça maintenable
> Core déclare `ITmdbClient` (« je veux chercher des films »). Infrastructure écrit `TmdbClient` (« voilà comment, avec HttpClient »). Si demain tu changes TMDB pour une autre API, **seul Infrastructure change**. C'est la même idée que `IBuService` / `BuService` au travail.

### Qui fait quoi

| Couche | Fait | Ne fait jamais |
| --- | --- | --- |
| **Controller** | lit la requête, appelle **un** service, choisit le code HTTP | de logique métier, d'accès à la base |
| **Service** | les règles : « un film n'est qu'une fois dans ma liste », « la note va de 1 à 5 », « seulement mes films » | de SQL, de `HttpContext` |
| **Repository** | lire et écrire en base avec EF Core | de règle métier |
| **Client TMDB** | appeler TMDB, transformer son JSON en DTO à nous | de décision |
| **Mapper** | entité ↔ DTO | autre chose |

## Les routes de l'API

| Route | Protégée | Couche appelée |
| --- | --- | --- |
| `POST /api/auth/register` | non | AuthService |
| `POST /api/auth/login` | non | AuthService |
| `POST /api/auth/refresh` | non (refresh token) | AuthService |
| `GET /api/movies/search?query=` | oui | MovieService → TmdbClient |
| `GET /api/movies/{tmdbId}` | oui | MovieService → TmdbClient |
| `GET /api/watchlist?status=` | oui | WatchlistService |
| `POST /api/watchlist` | oui | WatchlistService |
| `PUT /api/watchlist/{id}` | oui | WatchlistService |
| `DELETE /api/watchlist/{id}` | oui | WatchlistService |

## Les DTO : un par usage

| DTO | Sens | Contient |
| --- | --- | --- |
| `RegisterRequest`, `LoginRequest` | front → back | e-mail, mot de passe (pseudo pour l'inscription) |
| `AuthResponse` | back → front | accessToken, refreshToken, expiration |
| `MovieDto` | back → front | tmdbId, title, year, posterUrl |
| `MovieDetailsDto` | back → front | + overview, runtime, genres |
| `AddToWatchlistRequest` | front → back | tmdbId |
| `UpdateWatchlistItemRequest` | front → back | status, rating |
| `WatchlistItemDto` | back → front | id, movie, status, rating, addedAt |

Le même nom des deux côtés : `WatchlistItemDto` en C#, `watchlistItemSchema` en Zod. **Jamais** l'entité `User` dans une réponse (elle contient le hash du mot de passe).

## Le front : Vue 3 + TypeScript

```
src/
├── api/http.ts          l'instance axios : adresse de l'API, ajoute le token, gère le 401
├── services/            AbstractService<T>, AuthService, MovieService, WatchlistService
├── schemas/             les schémas Zod (un par DTO) et leurs types (z.infer)
├── stores/auth.ts       Pinia : l'utilisateur connecté et ses tokens
├── router/index.ts      les routes + la garde « connecté obligatoire »
├── views/               une page = un écran des maquettes
│                        LoginView, RegisterView, SearchView, MyListView, MovieView
└── components/          les morceaux réutilisés : AppHeader, MovieCard, StarRating
```

### Les outils du front (repris de DeepCompliance)

| Outil | À quoi il sert | Ici |
| --- | --- | --- |
| **Vue 3** + **TypeScript** | le framework, avec des types | oui |
| **Vite** | lance le site en dev, construit la version finale | oui |
| **Vue Router** | une adresse = une page, et la garde « connecté » | oui |
| **Pinia** | l'état partagé : qui est connecté | oui |
| **Axios** | les appels HTTP vers l'API | oui |
| **Zod** | vérifie les réponses de l'API | oui |
| **PrimeVue** + **PrimeIcons** | boutons, onglets, menus tout faits | non : Tailwind seul, plus simple |
| **Tailwind CSS** | le style avec des classes (`p-4`, `rounded-xl`) | oui |
| **Nginx** | sert le site dans Docker | oui, étape 7 |
| Vue I18n, SignalR, WebAssembly | traductions, direct, C# dans le navigateur | non, pas besoin |

| Couche front | Fait | Ne fait jamais |
| --- | --- | --- |
| **View** | affiche une page, appelle un service ou le store | d'appel axios direct |
| **Component** | affiche un morceau, reçoit des props, émet des événements | d'appel API |
| **Service** | appelle l'API, valide la **réponse** avec Zod | de l'affichage |
| **Store** | garde l'état partagé (qui est connecté) | de HTTP lui-même : il passe par AuthService |
| **http.ts** | met le token dans chaque requête | de logique métier |

## Une requête, de bout en bout

« Je cherche dune » :

1. `SearchView` appelle `MovieService.search("dune")`.
2. `http.ts` ajoute `Authorization: Bearer <token>`.
3. `MoviesController` reçoit `query`, appelle `IMovieService.SearchAsync`.
4. `MovieService` appelle `ITmdbClient.SearchAsync`.
5. `TmdbClient` appelle TMDB **avec la clé**, garde 4 champs, renvoie des `MovieDto`.
6. Le controller renvoie `Ok(liste)` : **200** + JSON.
7. `MovieService` (front) valide avec `movieSchema.array()` : la page affiche les cartes.

## Les règles

| Règle | Sinon… |
| --- | --- |
| Une interface pour chaque service, repository et client | tu ne peux pas tester sans la vraie base ni TMDB |
| Injection par le constructeur, jamais `new MonService()` | tu ne peux plus remplacer une pièce |
| Les erreurs remontent en exceptions, le middleware les traduit (404, 409…) | un `try/catch` dans chaque controller, partout différent |
| Les secrets (clé TMDB, clé JWT) dans les user-secrets, puis variables d'environnement dans Docker | ta clé part sur GitLab |
| Une migration par changement de base, avec un nom clair | la base et le code ne sont plus d'accord |
| L'id de l'utilisateur vient **du token**, jamais du front | n'importe qui modifie la liste d'un autre |
| Les logs avec `ILogger`, en anglais, sans mot de passe ni token | des secrets dans les logs |
| Noms en anglais dans le code, commentaires en français | mélange illisible |

## Ce que j'ai compris
%% Avec mes mots : pourquoi Core ne dépend de rien, et où je range un nouveau fichier. %%
- 

## Ressources
- Microsoft, architectures d'applications web courantes : https://learn.microsoft.com/fr-fr/dotnet/architecture/modern-web-apps-azure/common-web-application-architectures
- Guide de style Vue : https://vuejs.org/style-guide/
- Retour au projet : [[Films TMDB]]
