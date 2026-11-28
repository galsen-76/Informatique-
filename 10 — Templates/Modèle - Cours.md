<%*
const safeName = (s) => s.replace(/[\\/:*?"<>|#^\[\]]/g, "-").replace(/\s+/g, " ").trim().slice(0, 90);
const title = safeName((await tp.system.prompt("Titre du cours (ex. Les promesses en JavaScript)")) || tp.file.title);
const moduleFiles = app.vault.getMarkdownFiles()
  .filter(f => f.path.startsWith("99 — Archives/Modules/"))
  .map(f => f.basename).sort();
const mod = (await tp.system.suggester(["— Aucun module —", ...moduleFiles], ["", ...moduleFiles], false, "Module du parcours")) || "";const folder = mod ? mod.replace(/^Module (\d+) - /, "$1 ") : "Divers";
await tp.file.move("02 — Cours/" + folder + "/Cours - " + title);
-%>
---
type: course
order:
module: <% mod ? `"[[${mod}]]"` : "" %>
tags:
  - cours
---
# Cours - <% title %>

## Les mots du cours

| Mot | En une phrase |
| --- | --- |
|  |  |

> [!abstract] Objectifs
> - À la fin, je saurai…
> -

**Prérequis :**

## 1.
Explication progressive : du plus simple au plus complet.

## 2. Schéma
```mermaid
flowchart LR
  A --> B
```

## 3. Exemples
```js

```

## Mise en pratique
-

> [!warning] Erreurs fréquentes
> -

## Résumé
Pas de résumé à écrire : si tu veux, fais un dessin Excalidraw qui relie les notions ci-dessous.
