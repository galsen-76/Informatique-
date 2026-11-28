---

kanban-plugin: board

---

## À faire

- [ ] Créer le projet sur mon GitLab perso et le cloner #setup
- [ ] Créer la solution .NET (Api, Core, Infrastructure) #setup
- [ ] Créer le projet Vue (Vite + TypeScript) #setup
- [ ] Lancer PostgreSQL avec un compose #setup
- [ ] Vérifier qu'une route GET /health répond #setup
- [ ] Créer ma clé API sur themoviedb.org #tmdb
- [ ] Ranger la clé dans les user-secrets #tmdb
- [ ] Appeler la recherche TMDB depuis un service #tmdb
- [ ] Créer le DTO film (id, titre, année, affiche) #tmdb
- [ ] Route GET /api/films/search?query=… #tmdb
- [ ] Page Vue de recherche, réponse validée par Zod #tmdb
- [ ] Entité User et sa migration #compte
- [ ] Route POST /api/auth/register (mot de passe haché) #compte
- [ ] Route POST /api/auth/login qui renvoie un JWT #compte
- [ ] Configurer l'authentification JWT dans Program.cs #liste
- [ ] Entité MovieEntry (film, statut, note, UserId) et migration #liste
- [ ] Routes de ma liste avec [Authorize] #liste
- [ ] Lire l'id de l'utilisateur dans le token #liste
- [ ] Vérifier qu'un autre compte ne voit pas ma liste #liste
- [ ] Pages connexion et inscription #front-auth
- [ ] Garder le token et l'envoyer à chaque appel (axios) #front-auth
- [ ] Bloquer les pages privées si je ne suis pas connecté #front-auth
- [ ] Autoriser le front dans CORS #front-auth
- [ ] Refresh token : route, stockage, renouvellement #refresh
- [ ] Bouton de déconnexion #refresh
- [ ] Dockerfile de l'API #docker
- [ ] Dockerfile du front (nginx) #docker
- [ ] Compose : API + front + PostgreSQL #docker
- [ ] Tests xUnit du service d'auth #ci
- [ ] Pipeline : build et tests à chaque push #ci
- [ ] Pipeline : construire les images #ci


## En cours



## En attente



## Fait

**Complete**




%% kanban:settings
```
{"kanban-plugin":"board","lane-width":280,"show-checkboxes":false,"move-tags":true,"move-dates":true,"date-format":"YYYY-MM-DD","new-card-insertion-method":"append","tag-colors":[{"tagKey":"#setup","color":"rgba(160, 170, 185, 1)","backgroundColor":"rgba(160, 170, 185, 0.15)"},{"tagKey":"#tmdb","color":"rgba(90, 200, 210, 1)","backgroundColor":"rgba(90, 200, 210, 0.15)"},{"tagKey":"#compte","color":"rgba(245, 165, 80, 1)","backgroundColor":"rgba(245, 165, 80, 0.15)"},{"tagKey":"#liste","color":"rgba(84, 150, 255, 1)","backgroundColor":"rgba(84, 150, 255, 0.15)"},{"tagKey":"#front-auth","color":"rgba(190, 130, 245, 1)","backgroundColor":"rgba(190, 130, 245, 0.15)"},{"tagKey":"#refresh","color":"rgba(240, 110, 170, 1)","backgroundColor":"rgba(240, 110, 170, 0.15)"},{"tagKey":"#docker","color":"rgba(120, 200, 140, 1)","backgroundColor":"rgba(120, 200, 140, 0.15)"},{"tagKey":"#ci","color":"rgba(230, 210, 90, 1)","backgroundColor":"rgba(230, 210, 90, 0.15)"},{"tagKey":"#bug","color":"rgba(245, 100, 110, 1)","backgroundColor":"rgba(245, 100, 110, 0.15)"}]}
```
%%
