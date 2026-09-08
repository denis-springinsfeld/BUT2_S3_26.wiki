# Règle d'Imbrication — Nesting

Sass vous permet d’imbriquer les éléments pour définir une **hiérarchie**.
Le **nesting** est le fait d’imbriquer les sélecteurs l’un dans l’autre en créant une hiérarchie, exactement comme en HTML !

> [!WARNING]
> Attention à l'utilisation abusive de l'imbrication — un nesting trop profond génère des sélecteurs trop spécifiques. Respectez les bonnes pratiques (cf. BEM).

Les sélecteurs CSS doivent essentiellement ne cibler que des **classes** et les sélecteurs CSS composés sont à éviter, car ce sont des sélecteurs trop spécifiques.

[Nesting css](https://caniuse.com/css-nesting)

## Hiérarchie visuelle dans votre code

```scss
header[role="banner"] {
  margin: 2em 0 3em 0;
  border-bottom: 4px solid #333;

  .logo {
    float: left;
    margin: 0 2em 0 0;

    img {
      display: block;
      opacity: 0.95;
    }
  }

  h1 {
    padding: 1.5em 0;
    font-size: 5rem;
    line-height: 1;
    font-family: Jubilat, Georgia, serif;
    font-weight: bold;
  }
}
```

<small>Nesting</small>

---

> ✅ CSS acceptable — sélecteurs peu profonds

```css
header[role="banner"] {
  margin: 2em 0 3em 0;
  border-bottom: 4px solid #333;
}

header[role="banner"] .logo {
  float: left;
  margin: 0 2em 0 0;
}
```

> ❌ CSS trop spécifique — généré par un nesting trop profond (`img` imbriqué dans `.logo`)

```css
header[role="banner"] .logo img {
  display: block;
  opacity: 0.95;
}
```

<small>Nesting</small>

---

## Référencer les Sélecteurs Parents avec `&`

Au sein des imbrications, nous pouvons également référencer le sélecteur parent en utilisant l'esperluette **`&`** comme caractère de remplacement. Il est essentiel pour écrire des variantes, des pseudo-classes, des pseudo-éléments et des états sans répéter le sélecteur de base.

---

```scss
.main-nav {
  color: green;
  &:hover {
    color: blue;
  }
  &--alert {
    color: red;
  }
  &.isOpen {
    color: blue;
  }
}
```

<small>Référencer le sélecteur parent</small>

---

```css
.main-nav {
  color: green;
}
.main-nav:hover {
  color: blue;
}
.main-nav--alert {
  color: red;
}
.main-nav.isOpen {
  color: blue;
}
```

<small>Référencer le sélecteur parent</small>

---

## Remarque : BEM et SASS

**BEM** (Block Element Modifier) est une méthodologie de nommage des classes CSS qui structure le code autour de trois notions :

- **Block** : un composant autonome et réutilisable (`.card`, `.btn`, `.main-nav`).
- **Element** (`__`) : une partie du bloc qui n'a pas de sens seule (`.card__title`, `.btn__icon`).
- **Modifier** (`--`) : une variante d'état ou d'apparence du bloc ou de l'élément (`.btn--disabled`, `.card--featured`).

Convention : `.block__element--modifier`. L'intérêt : des sélecteurs plats (pas de cascade fragile), un nommage explicite, et une correspondance directe avec le nesting Sass via `&__` et `&--`.

```scss
.block {
  background-color: #15dea5;
  &__element {
    color: #fff;
    &--modifier {
      background-color: #001534;
    }
  }
}
```

---

```css
.block {
  background-color: #15dea5;
}

.block__element {
  color: #fff;
}

.block__element--modifier {
  background-color: #001534;
}
```

<small>Référencer le sélecteur parent & BEM</small>

---

Exemple

```scss
.btn {
  display: inline-flex;
  background: #15dea5;
  padding: 1em;
  &--disabled {
    background: grey;
  }

  &--outline {
    background: transparent;
    border: 2px solid #15dea5;
    &.btn--disabled {
      border: 2px solid grey;
    }
  }
}
```

---

```css
.btn {
  display: inline-block;
  margin: 0 auto;
  background: #15dea5;
  padding: 1rem;
}

.btn--disabled {
  background: grey;
}

.btn--outline {
  background: transparent;
  border: 2px solid #15dea5;
}

.btn--outline.btn--disabled {
  border: 2px solid grey;
}
```
