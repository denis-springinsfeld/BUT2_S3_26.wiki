# Les SVG dans une page web

Le format **SVG** (_Scalable Vector Graphics_) est un format d'image vectoriel basé sur du XML. Contrairement aux images bitmap (PNG, JPG), il reste net à n'importe quelle taille et peut être stylé/animé avec du CSS et du JavaScript.

Il existe trois grandes façons d'utiliser un SVG dans une page web : **en tant qu'image** (`<img>` ou `background-image`), **en inline** (directement dans le HTML), et **en sprite** (un seul fichier regroupant plusieurs icônes).

## 1. SVG en tant qu'image (`src`)

C'est la méthode la plus simple : on référence le fichier `.svg` comme n'importe quelle image.

> ```html
> <img src="icones/etoile.svg" alt="Étoile" width="32" height="32" />
> ```

On peut aussi l'utiliser en CSS :

> ```css
> .hero {
>   background-image: url("icones/etoile.svg");
>   background-size: contain;
>   background-repeat: no-repeat;
> }
> ```

### Avantages

- Très simple à mettre en place, syntaxe identique à une image classique.
- Le fichier est **mis en cache** par le navigateur comme une image normale.
- Peut être utilisé en `background-image` (utile pour des motifs, icônes décoratives).

### Inconvénients

- **Impossible de styler le SVG avec le CSS de la page** (pas d'accès à `fill`, `stroke`, etc. depuis l'extérieur).
- Impossible d'animer ou de manipuler le SVG avec du JavaScript.
- Une requête HTTP par image (sauf si mise en cache).

## 2. SVG inline (directement dans le HTML)

Le code SVG est copié/collé directement dans le document HTML, à l'endroit où l'icône doit apparaître.

> ```html
> <button class="btn-like">
>   <svg viewBox="0 0 24 24" width="24" height="24" aria-hidden="true">
>     <path
>       d="M12 21s-6.7-4.35-9.3-8.1C.6 9.9 1.7 6.3 5 5.1
>          c2-.7 4 .1 5 1.9 1-1.8 3-2.6 5-1.9
>          3.3 1.2 4.4 4.8 2.3 7.8C18.7 16.65 12 21 12 21z"
>       fill="currentColor"
>     />
>   </svg>
>   J'aime
> </button>
> ```

### Avantages

- **Stylable en CSS** : `fill`, `stroke`, `width`, transitions, animations `:hover`...
- Le `fill="currentColor"` permet de **hériter la couleur du texte** parent.
- Manipulable en JavaScript (changer un `path`, ajouter une classe, animer...).
- Aucune requête HTTP supplémentaire (le code est dans la page).
- Accessible : on peut ajouter `aria-hidden="true"` si l'icône est décorative, ou `role="img"` + `<title>` si elle porte du sens.

### Inconvénients

- Alourdit le HTML si le SVG est complexe ou répété plusieurs fois.
- Pas de mise en cache "image" par le navigateur (le code est dupliqué à chaque usage, sauf si on utilise un sprite, voir plus bas).

### Exemple : styliser une icône inline en CSS

> ```css
> .btn-like {
>   fill: none;
>   stroke: currentColor;
>   stroke-width: 2;
>   transition: fill 0.2s ease;
> }
>
> .btn-like:hover,
> .btn-like.is-active {
>   fill: crimson;
>   stroke: crimson;
> }
> ```

## 3. Les sprites SVG

Un **sprite SVG** regroupe plusieurs icônes dans un seul fichier, chacune définie une fois dans un `<symbol>`, puis réutilisée avec `<use>`. Cela combine les avantages du inline (stylable en CSS) et évite la duplication de code.

### Étape 1 — Créer le sprite

On définit chaque icône dans un `<symbol>` avec un `id` unique. Le sprite lui-même n'est jamais affiché directement (`display: none` ou `hidden`).

> ```html
> <!-- sprite.svg (ou injecté en haut du body) -->
> <svg xmlns="http://www.w3.org/2000/svg" style="display: none">
>   <symbol id="icon-star" viewBox="0 0 24 24">
>     <path d="M12 2l3 7h7l-5.5 4.5L18 21l-6-4-6 4 1.5-7.5L2 9h7z" />
>   </symbol>
>
>   <symbol id="icon-heart" viewBox="0 0 24 24">
>     <path
>       d="M12 21s-6.7-4.35-9.3-8.1C.6 9.9 1.7 6.3 5 5.1c2-.7 4 .1 5 1.9 1-1.8 3-2.6 5-1.9 3.3 1.2 4.4 4.8 2.3 7.8C18.7 16.65 12 21 12 21z"
>     />
>   </symbol>
> </svg>
> ```

### Étape 2 — Utiliser une icône avec `<use>`

> ```html
> <svg class="icon" aria-hidden="true">
>   <use href="#icon-star"></use>
> </svg>
>
> <svg class="icon" aria-hidden="true">
>   <use href="#icon-heart"></use>
> </svg>
> ```

Si le sprite est dans un **fichier externe** (`sprite.svg`), on préfixe l'`href` avec le chemin du fichier - avce Vite utiliser le dossier `public`.

> ```html
> <svg class="icon">
>   <use href="/sprite.svg#icon-star"></use>
> </svg>
> ```

### Étape 3 — Styliser en CSS

> ```css
> .icon {
>   width: 1.5rem;
>   height: 1.5rem;
>   fill: currentColor;
> }
>
> .icon:hover {
>   fill: var(--color-action);
> }
> ```

### Avantages

- **Une seule définition, plusieurs usages** : pas de duplication du code SVG.
- Toujours **stylable en CSS** via `currentColor`, `fill`, `stroke`.
- Fichier de sprite **mis en cache** par le navigateur (si externe).
- Facile à générer automatiquement avec des outils de build (Vite, Webpack, Gulp...).

### Inconvénients

- Si le sprite est **externe**, il faut une requête HTTP en plus (mais mise en cache ensuite).
- Un peu plus de mise en place qu'un simple `<img>`.
- Chaque `<symbol>` doit avoir son propre `viewBox` cohérent.

## 4. Tableau récapitulatif

| Méthode           | Stylable en CSS | Animable en JS | Cache navigateur | Duplication de code |
| ----------------- | :-------------: | :------------: | :--------------: | :-----------------: |
| `<img src="...">` |       ❌        |       ❌       |        ✅        |         ❌          |
| Inline SVG        |       ✅        |       ✅       |        ❌        |   ✅ (si répété)    |
| Sprite (`<use>`)  |       ✅        |       ✅       |   ✅ (externe)   |         ❌          |

## 5. Quelle méthode choisir ?

- **Logo, illustration, image de contenu** → `<img src="...svg">` (simple, autonome).
- **Une icône unique et ponctuelle à styliser** → SVG inline.
- **Une bibliothèque d'icônes réutilisées partout dans le site** (boutons, nav, listes) → **sprite SVG** avec `<use>`, c'est la solution la plus scalable.
