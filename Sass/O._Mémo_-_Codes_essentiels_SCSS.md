# Mémo SCSS — Codes essentiels

---

## Variables

```scss
$color-primary: #15dea5;
$font-base: 1rem;
$shadow: 0 4px 6px rgba(0, 0, 0, 0.1);

.btn {
  color: $color-primary;
  font-size: $font-base;
}
```

| Flag       | Rôle                                          |
| ---------- | --------------------------------------------- |
| `!default` | Valeur appliquée seulement si non déjà définie |
| `!global`  | Rend une variable locale accessible globalement |

---

## Imbrication — Nesting

```scss
.card {
  padding: 1rem;

  .card__title {
    font-size: 1.5rem;
  }

  &:hover {
    box-shadow: 0 4px 12px rgba(0, 0, 0, 0.15);
  }

  &--featured {
    border: 2px solid $color-primary;
  }
}
```

> ⚠️ Ne pas dépasser 3 niveaux d'imbrication — sélecteurs trop spécifiques.

---

## BEM + `&`

```scss
// .block__element--modifier
.btn {
  background: #15dea5;

  &__icon {          // .btn__icon
    margin-right: .5em;
  }

  &--outline {       // .btn--outline
    background: transparent;
    border: 2px solid #15dea5;
  }

  &--disabled {      // .btn--disabled
    opacity: .5;
    cursor: not-allowed;
  }
}
```

---

## Partials & modules

```plaintext
scss/
├── abstracts/
│   ├── _index.scss      ← @forward "variables"; @forward "mixins";
│   ├── _variables.scss
│   └── _mixins.scss
├── base/
│   └── _reset.scss
├── components/
│   └── _btn.scss
└── main.scss            ← @use "abstracts"; @use "base"; @use "components";
```

```scss
// abstracts/_index.scss
@forward "variables";
@forward "mixins";

// main.scss
@use "abstracts";

.btn {
  color: abstracts.$color-primary;
}
```

| Règle       | Rôle                                              |
| ----------- | ------------------------------------------------- |
| `@use`      | Importe avec namespace — charge une seule fois    |
| `@forward`  | Ré-exporte vers un point d'entrée `_index.scss`   |
| `@import`   | ⚠️ Déprécié — ne plus utiliser                   |

---

## Mixin

```scss
// Déclaration
@mixin flex-center {
  display: flex;
  align-items: center;
  justify-content: center;
}

// Avec arguments et valeur par défaut
@mixin button($bg: #15dea5, $radius: 8px) {
  background: $bg;
  border-radius: $radius;
  padding: .625em 1em;
  cursor: pointer;
}

// Avec @content (media queries)
$breakpoints: (sm: 40rem, md: 48rem, lg: 64rem);

@mixin media($bp) {
  @media (min-width: map.get($breakpoints, $bp)) {
    @content;
  }
}

// Utilisation
.hero {
  @include flex-center;
  @include button(#7aa7ff);

  @include media(md) {
    font-size: 1.5rem;
  }
}
```

---

## Function

```scss
@use "sass:math";
@use "sass:map";

// Convertir px → rem
@function toRem($px) {
  @return math.div($px, 16) * 1rem;
}

// Espacement scalable
@function space($n) {
  @return .25rem * $n;
}

// Accès à une map
$theme: (primary: #7aa7ff, danger: #ef4444);

@function color($key) {
  @return map.get($theme, $key);
}

// Utilisation
.card {
  width: toRem(320);           // 20rem
  padding: space(4);           // 1rem
  background: color(primary);  // #7aa7ff
}
```

---

## Listes & Maps

```scss
// Liste
$sizes: 7rem 5rem 4rem 2rem;
font-size: nth($sizes, 2); // 5rem

// Map
@use "sass:map";

$colors: (
  primary: #7aa7ff,
  success: #10b981,
  danger:  #ef4444,
);

background: map.get($colors, primary);  // #7aa7ff
```

| Fonction                   | Rôle                          |
| -------------------------- | ----------------------------- |
| `map.get($map, $key)`      | Récupérer une valeur          |
| `map.has-key($map, $key)`  | Vérifier si une clé existe    |
| `map.merge($m1, $m2)`      | Fusionner deux maps           |
| `map.keys($map)`           | Liste des clés                |
| `map.values($map)`         | Liste des valeurs             |

---

## Boucles

```scss
// @for — plage numérique (through = inclus, to = exclu)
@for $i from 1 through 5 {
  .col-#{$i} { width: 20% * $i; }
}

// @each — liste
$states: success, warning, danger;

@each $state in $states {
  .badge--#{$state} { font-weight: 700; }
}

// @each — map
$colors: (primary: #7aa7ff, danger: #ef4444);

@each $name, $hex in $colors {
  .btn--#{$name} { background: $hex; }
}

// @while — conditionnel (rare)
$i: 1;
@while $i <= 3 {
  .p-#{$i} { padding: .25rem * $i; }
  $i: $i + 1;
}
```

---

## Conditions

```scss
// Dans une mixin
@mixin alert($type: info) {
  padding: 1em;
  border-radius: 8px;

  @if $type == success {
    background: #d1fae5;
    color: #065f46;
  } @else if $type == danger {
    background: #fee2e2;
    color: #991b1b;
  } @else {
    background: #e0f2fe;
    color: #075985;
  }
}

// Dans une fonction
@function radius($size: md) {
  @if    $size == sm   { @return 4px; }
  @else if $size == md { @return 8px; }
  @else if $size == lg { @return 16px; }
  @else                { @return 8px; }
}
```

| Opérateur | Signification     |
| --------- | ----------------- |
| `==`      | égal à            |
| `!=`      | différent de      |
| `>` `>=`  | supérieur (ou =)  |
| `<` `<=`  | inférieur (ou =)  |
| `and`     | ET logique        |
| `or`      | OU logique        |
| `not`     | négation          |

---

## Héritage & Placeholders

```scss
// Placeholder — ne génère pas de CSS seul
%flex-base {
  display: flex;
  gap: 1rem;
}

.nav    { @extend %flex-base; align-items: center; }
.toolbar { @extend %flex-base; flex-wrap: wrap; }
```

CSS généré :
```css
.nav, .toolbar { display: flex; gap: 1rem; }
.nav           { align-items: center; }
.toolbar       { flex-wrap: wrap; }
```

> Utiliser `%placeholder` plutôt que `.classe` avec `@extend`.  
> Préférer les mixins pour tout ce qui est conditionnel ou paramétrable.

---

## Media Queries

```scss
@use "sass:map";

$breakpoints: (
  sm: 40rem,   // 640px
  md: 48rem,   // 768px
  lg: 64rem,   // 1024px
  xl: 80rem,   // 1280px
);

@mixin mq($bp) {
  @media (min-width: map.get($breakpoints, $bp)) {
    @content;
  }
}

// Utilisation
.grid {
  grid-template-columns: 1fr;

  @include mq(md) { grid-template-columns: repeat(2, 1fr); }
  @include mq(lg) { grid-template-columns: repeat(3, 1fr); }
}
```

---

## Modules natifs utiles

```scss
@use "sass:math";
@use "sass:color";
@use "sass:map";
@use "sass:meta";
```

| Expression                               | Résultat                          |
| ---------------------------------------- | --------------------------------- |
| `math.div(10, 3)`                        | `3.333...` (division sans `/`)    |
| `color.adjust($c, $lightness: -10%)`     | Assombrit de 10% (absolu)         |
| `color.scale($c, $lightness: -15%)`      | Assombrit de 15% (proportionnel)  |
| `map.get($map, $key)`                    | Valeur de la clé                  |
| `meta.type-of($value)`                   | Type : `color`, `number`, `map`…  |
