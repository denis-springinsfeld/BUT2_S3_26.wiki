## Boucles en SCSS

Les boucles SCSS permettent de générer automatiquement du CSS répétitif (espacements, tailles, grilles, variantes…). L'objectif n'est pas de "faire compliqué", mais de rendre le CSS final plus cohérent et maintenable.

> [!NOTE]
> Les 3 boucles principales de SCSS :
> - `@for` — itération sur une plage de nombres (séquences numériques).
> - `@each` — itération sur une liste ou une map (valeurs nommées).
> - `@while` — boucle conditionnelle (rare, à utiliser avec parcimonie).

---

## `@for` : générer des classes numérotées

```scss
@for $i from 1 through 5 {
  .col-#{$i} {
    width: 20% * $i;
  }
}
```

```css
.col-1 { width: 20%; }
.col-2 { width: 40%; }
.col-3 { width: 60%; }
.col-4 { width: 80%; }
.col-5 { width: 100%; }
```

### `to` vs `through`

```scss
// 1, 2, 3, 4 — 5 exclu
@for $i from 1 to 5 {
  .item-#{$i} { /* ... */ }
}

// 1, 2, 3, 4, 5 — 5 inclus
@for $i from 1 through 5 {
  .item-#{$i} { /* ... */ }
}
```

---

## `@each` : générer des classes à partir d'une liste ou d'une map

### Boucle sur une liste

```scss
$colors: primary, success, warning, danger;

@each $name in $colors {
  .badge--#{$name} {
    font-weight: 700;
  }
}
```

```css
.badge--primary { font-weight: 700; }
.badge--success { font-weight: 700; }
.badge--warning { font-weight: 700; }
.badge--danger  { font-weight: 700; }
```

### Boucle sur une map

```scss
$colours: (
  mint:    #15DEA5,
  navy:    #001534,
  seafoam: #D6FFF5,
  white:   #fff,
  rust:    #DB464B,
);

@each $colour, $hex in $colours {
  .btn--#{$colour} {
    background-color: $hex;
  }
}
```

```css
.btn--mint    { background-color: #15DEA5; }
.btn--navy    { background-color: #001534; }
.btn--seafoam { background-color: #D6FFF5; }
.btn--white   { background-color: #fff;    }
.btn--rust    { background-color: #DB464B; }
```

---

## `@while` : boucle conditionnelle

À utiliser rarement — `@for` ou `@each` couvrent la quasi-totalité des cas.

```scss
$i: 1;

@while $i <= 3 {
  .p-#{$i} {
    padding: 0.5rem * $i;
  }
  $i: $i + 1;
}
```

```css
.p-1 { padding: 0.5rem; }
.p-2 { padding: 1rem; }
.p-3 { padding: 1.5rem; }
```

---

## Exemples pratiques

### Classes d'espacement

```scss
$space-unit: 0.25rem;

@for $i from 1 through 5 {
  .m-#{$i} { margin: $space-unit * $i; }
  .p-#{$i} { padding: $space-unit * $i; }
}
```

```css
.m-1 { margin: 0.25rem; }  .p-1 { padding: 0.25rem; }
.m-2 { margin: 0.5rem; }   .p-2 { padding: 0.5rem; }
.m-3 { margin: 0.75rem; }  .p-3 { padding: 0.75rem; }
.m-4 { margin: 1rem; }     .p-4 { padding: 1rem; }
.m-5 { margin: 1.25rem; }  .p-5 { padding: 1.25rem; }
```

### Grille 12 colonnes

```scss
.grid {
  display: grid;
  grid-template-columns: repeat(12, 1fr);
  gap: 1rem;
}

@for $i from 1 through 12 {
  .col-#{$i} {
    grid-column: span $i;
  }
}
```

```css
.col-1  { grid-column: span 1; }
.col-2  { grid-column: span 2; }
/* ... */
.col-12 { grid-column: span 12; }
```

> [!NOTE]
> Ce type de génération est idéal pour construire un mini framework (cf. SAé S2).

### BEM : variantes de taille (S / M / L)

```scss
$sizes: sm, md, lg;

@each $size in $sizes {
  .btn--#{$size} {
    @if $size == sm {
      padding: 0.375em 0.625em;
      font-size: 0.875rem;
    } @else if $size == md {
      padding: 0.625em 1em;
      font-size: 1rem;
    } @else if $size == lg {
      padding: 0.875em 1.25em;
      font-size: 1.125rem;
    }
  }
}
```

```css
.btn--sm { padding: 0.375em 0.625em; font-size: 0.875rem; }
.btn--md { padding: 0.625em 1em;     font-size: 1rem;     }
.btn--lg { padding: 0.875em 1.25em;  font-size: 1.125rem; }
```

> [!NOTE]
> `rem` — relatif à la taille de police de l'élément racine (`html`). Idéal pour les **tailles de police**.
> `em` — relatif à la taille de police de l'**élément parent**. Idéal pour les **espacements internes** (padding, gap).
