## Conditions en SCSS — `@if` / `@else`

Les conditions permettent d'adapter dynamiquement les styles selon une valeur passée en argument à une mixin ou une fonction.

> [!NOTE]
> Les directives conditionnelles de SCSS :
>
> - `@if` — exécute un bloc si la condition est vraie.
> - `@else if` — teste une condition supplémentaire.
> - `@else` — bloc exécuté si aucune condition précédente n'est vraie.

---

## Syntaxe de base

```scss
@if <condition> {
  // bloc si vrai
} @else if <autre-condition> {
  // bloc si autre-condition vraie
} @else {
  // bloc par défaut
}
.scss
```

---

## Exemple : variante de couleur

```scss
$theme: dark;

body {
  @if $theme == dark {
    background: #0b1020;
    color: #ffffff;
  } @else if $theme == light {
    background: #ffffff;
    color: #111827;
  } @else {
    background: #f3f4f6;
    color: #374151;
  }
}
.scss
```

```css
body {
  background: #0b1020;
  color: #ffffff;
}
.css
```

---

## Conditions dans les mixins

Le cas d'usage le plus courant : adapter le comportement d'une mixin selon un argument.

```scss
@mixin alert($type: info) {
  padding: 1em 1.5em;
  border-radius: 8px;
  font-weight: 500;

  @if $type == success {
    background: #d1fae5;
    color: #065f46;
    border-left: 4px solid #10b981;
  } @else if $type == warning {
    background: #fef3c7;
    color: #92400e;
    border-left: 4px solid #f59e0b;
  } @else if $type == danger {
    background: #fee2e2;
    color: #991b1b;
    border-left: 4px solid #ef4444;
  } @else {
    background: #e0f2fe;
    color: #075985;
    border-left: 4px solid #0ea5e9;
  }
}

.alert--success { @include alert(success); }
.alert--warning { @include alert(warning); }
.alert--danger  { @include alert(danger); }
.alert--info    { @include alert(info); }
.scss
```

```css
.alert--success {
  padding: 1em 1.5em;
  border-radius: 8px;
  font-weight: 500;
  background: #d1fae5;
  color: #065f46;
  border-left: 4px solid #10b981;
}
.alert--warning {
  padding: 1em 1.5em;
  border-radius: 8px;
  font-weight: 500;
  background: #fef3c7;
  color: #92400e;
  border-left: 4px solid #f59e0b;
}
/* ... */
.css
```

---

## Conditions dans les fonctions

Les fonctions utilisent `@if` pour retourner des valeurs différentes selon les paramètres — cf. fichier 7.

```scss
@function radius($size: md) {
  @if $size == sm  { @return 4px; }
  @else if $size == md  { @return 8px; }
  @else if $size == lg  { @return 16px; }
  @else if $size == full { @return 9999px; }
  @else { @return 8px; }
}

.card   { border-radius: radius(lg); }
.badge  { border-radius: radius(full); }
.input  { border-radius: radius(sm); }
.scss
```

---

## Opérateurs de comparaison

| Opérateur | Signification     |
| --------- | ----------------- |
| `==`      | égal à            |
| `!=`      | différent de      |
| `>`       | supérieur strict  |
| `>=`      | supérieur ou égal |
| `<`       | inférieur strict  |
| `<=`      | inférieur ou égal |
| `and`     | ET logique        |
| `or`      | OU logique        |
| `not`     | négation          |

```scss
@mixin font-size($size) {
  @if $size >= 2rem {
    font-size: $size;
    line-height: 1.2;
  } @else {
    font-size: $size;
    line-height: 1.6;
  }
}
.scss
```

---

## Vérifier le type d'une valeur

La fonction `meta.type-of()` permet de sécuriser une condition en vérifiant le type d'un argument avant de l'utiliser.

```scss
@use "sass:meta";

@mixin box-shadow($value) {
  @if meta.type-of($value) == color {
    box-shadow: 0 4px 12px $value;
  } @else {
    box-shadow: $value;
  }
}

.card { @include box-shadow(rgba(0, 0, 0, 0.15)); }
.hero { @include box-shadow(0 8px 32px rgba(0, 0, 0, 0.3)); }
.scss
```

---

## À retenir

- `@if` / `@else if` / `@else` s'utilisent principalement dans les **mixins** et les **fonctions**.
- Toujours prévoir un `@else` pour gérer les valeurs inattendues.
- Les conditions rendent les mixins flexibles sans avoir à en créer plusieurs variantes.
