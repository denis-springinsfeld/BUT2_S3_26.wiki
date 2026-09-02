# Exemple : tokens de couleurs, custom properties CSS et bouton SCSS

Exemple complet avec uniquement des tokens de couleurs : définition des tokens, génération automatique des variables CSS custom properties, fonction d'accès direct aux tokens SCSS, et utilisation dans un composant bouton.

## 1. `_tokens.scss` — les tokens SCSS

```scss
$tokens: (
  colors: (
    bg: #0b1020,
    text: #ffffff,
    surface: rgba(255, 255, 255, 0.08),
    border: rgba(255, 255, 255, 0.14),
    primary: #7aa7ff,
    success: #22c55e,
    warning: #f59e0b,
    danger: #ef4444,
  ),
);
```

## 2. `_functions.scss` — accès direct aux tokens SCSS

Utile pour les calculs qui doivent se faire à la compilation (ex: `color.scale`), impossibles à réaliser sur des `var()` CSS.

```scss
@use "sass:map";
@use "tokens" as *;

@function token($map, $keys...) {
  @each $key in $keys {
    $map: map.get($map, $key);
  }
  @return $map;
}

@function color($key) {
  @return token($tokens, colors, $key);
}
```

## 3. `_mixins.scss` — génération des custom properties CSS

```scss
@use "sass:map";

@mixin generate-css-vars($map, $prefix: "") {
  @each $key, $value in $map {
    @if type-of($value) == map {
      @include generate-css-vars($value, "#{$prefix}#{$key}-");
    } @else {
      --#{$prefix}#{$key}: #{$value};
    }
  }
}
```

## 4. `_root.scss` — injection dans `:root`

```scss
@use "sass:map";
@use "mixins" as *;
@use "tokens" as *;

:root {
  @include generate-css-vars(map.get($tokens, colors), "color-");
}
```

CSS généré :

```css
:root {
  --color-bg: #0b1020;
  --color-text: #ffffff;
  --color-surface: rgba(255, 255, 255, 0.08);
  --color-border: rgba(255, 255, 255, 0.14);
  --color-primary: #7aa7ff;
  --color-success: #22c55e;
  --color-warning: #f59e0b;
  --color-danger: #ef4444;
}
```

## 5. `_button.scss` — utilisation dans un composant

```scss
@use "sass:color";
@use "functions" as *;

.btn {
  background-color: var(--color-primary);
  color: var(--color-text);
  border: 1px solid var(--color-border);
  border-radius: 8px;
  padding: 8px 16px;
  font-weight: 600;
  cursor: pointer;
  transition: background-color 0.2s ease;

  // color.scale() calcule à la compilation sur la valeur SCSS brute
  &:hover {
    background-color: color.scale(color(primary), $lightness: -15%);
  }

  &--danger {
    background-color: var(--color-danger);

    &:hover {
      background-color: color.scale(color(danger), $lightness: -15%);
    }
  }
}
```

## Pourquoi ce pattern

- **`:root` + `var()`** : les vraies variables CSS runtime, modifiables sans recompiler (dark mode via `[data-theme="dark"] { --color-bg: ...; }`, ou en JS via `setProperty`).
- **Fonction `color()` / `token()`** : accès aux valeurs SCSS brutes, nécessaire pour les calculs de couleur à la compilation (`color.scale`, `color.adjust`) qui ne fonctionnent pas sur des `var()`.
- **Découplage** : les fichiers de composants (`_button.scss`) n'ont pas besoin de connaître directement `$tokens` pour les propriétés simples — ils consomment `var(--color-xxx)`.

### Alternative 100% runtime pour le hover

Si on veut que le hover s'adapte aussi à un thème modifié dynamiquement (JS, `data-theme`), on peut utiliser `color-mix()` en CSS natif directement sur les `var()`, au prix d'un support navigateur un peu plus récent :

```scss
&:hover {
  background-color: color-mix(in srgb, var(--color-primary) 85%, black);
}
```

### Différence `color.scale` vs `color.adjust`

- `color.scale($color, $lightness: -15%)` → assombrit **proportionnellement** à la valeur actuelle (équivalent recommandé de l'ancien `darken()`, comportement relatif).
- `color.adjust($color, $lightness: -15%)` → ajoute/soustrait une valeur **absolue** de lightness (comportement identique à l'ancien `darken()`/`lighten()`, dépréciés depuis Dart Sass 1.79+).

# Explication : `generate-css-vars`

```scss
@use "sass:map";

@mixin generate-css-vars($map, $prefix: "") {
  @each $key, $value in $map {
    @if type-of($value) == map {
      @include generate-css-vars($value, "#{$prefix}#{$key}-");
    } @else {
      --#{$prefix}#{$key}: #{$value};
    }
  }
}
```

Décortiquons ce mixin ligne par ligne.

## `@use 'sass:map';`

Import du module natif Sass `map`, qui fournit des fonctions pour manipuler les maps (`map.get`, `map.merge`, etc.). Ici il n'est même pas utilisé directement dans ce mixin précis (on utilise juste `@each`), donc cette ligne n'est utile que si tu appelles `map.get()` ailleurs dans le même fichier. Tu peux la retirer si ce fichier ne fait que ce mixin.

## `@mixin generate-css-vars($map, $prefix: '') {`

Déclaration d'un mixin nommé `generate-css-vars`, qui prend :

- `$map` → la map SCSS à parcourir (obligatoire)
- `$prefix` → une chaîne de caractères optionnelle, vide par défaut, utilisée pour préfixer les noms de variables générées

## `@each $key, $value in $map {`

Boucle sur chaque paire clé/valeur de la map. Pour `colors: (primary: #7aa7ff, ...)`, à chaque itération `$key` vaut par exemple `primary` et `$value` vaut `#7aa7ff`.

## `@if type-of($value) == map {`

Vérifie si la valeur associée à la clé est elle-même une map imbriquée (cas de `typography: (base: (size: 16px, ...))` par exemple). C'est le test qui permet de gérer des structures de tokens imbriquées à plusieurs niveaux.

## `@include generate-css-vars($value, '#{$prefix}#{$key}-');`

**Appel récursif** : si la valeur est une map, on rappelle le mixin sur cette sous-map, en concaténant la clé actuelle au préfixe existant, suivie d'un tiret.

Exemple concret : si on appelle `generate-css-vars($tokens, '')` sur `typography: (base: (size: 16px))` :

1. **1er appel** : `$key = typography`, `$value = (base: (size: 16px))` → c'est une map → appel récursif avec `$prefix = 'typography-'`
2. **2e appel (récursif)** : `$key = base`, `$value = (size: 16px)` → c'est encore une map → appel récursif avec `$prefix = 'typography-base-'`
3. **3e appel (récursif)** : `$key = size`, `$value = 16px` → ce n'est plus une map → on génère `--typography-base-size: 16px;`

C'est cette récursion qui permet de "aplatir" (flatten) n'importe quelle map imbriquée en variables CSS à plat, quelle que soit sa profondeur.

## `} @else { --#{$prefix}#{$key}: #{$value}; }`

Sinon (la valeur est une valeur simple : couleur, taille, nombre...), on génère directement la déclaration de variable CSS custom property :

- `--` → syntaxe obligatoire pour une custom property CSS
- `#{$prefix}` → interpolation du préfixe accumulé (ex: `color-` ou `typography-base-`)
- `#{$key}` → interpolation du nom de la clé (ex: `primary`, `size`)
- `#{$value}` → interpolation de la valeur (ex: `#7aa7ff`, `16px`)

Le `#{}` est nécessaire ici car on est en dehors d'un contexte SCSS pur — on construit une chaîne de texte (le nom et la valeur de la propriété CSS), donc il faut explicitement dire à Sass "insère la valeur de cette variable dans le texte".

## `} }`

Fermeture de la boucle `@each` puis du mixin.

## Résumé visuel avec la map couleurs

Appel : `@include generate-css-vars(map.get($tokens, colors), 'color-');`

| Étape | `$key`    | `$value`  | Type   | Résultat                    |
| ----- | --------- | --------- | ------ | --------------------------- |
| 1     | `bg`      | `#0b1020` | simple | `--color-bg: #0b1020;`      |
| 2     | `text`    | `#ffffff` | simple | `--color-text: #ffffff;`    |
| 3     | `primary` | `#7aa7ff` | simple | `--color-primary: #7aa7ff;` |
| ...   |           |           |        |                             |

Aucune récursion ici car la map `colors` ne contient que des valeurs simples (pas de sous-maps). La récursion ne se déclencherait que si on appelait le mixin sur `$tokens` en entier, à cause de `typography` qui contient des maps imbriquées.

**Point important** : le nom `$map` local au mixin masque le module `sass:map` importé en haut — ce n'est pas un conflit d'un point de vue Sass (les paramètres de mixin sont dans un scope différent des noms de modules), mais ça peut prêter à confusion à la lecture. Rien à corriger, juste à avoir en tête.
