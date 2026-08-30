## Définir les points de rupture

Vous pouvez **imbriquer** des media queries à l'intérieur de la déclaration d'origine et celles-ci éclateront dans des déclarations séparées lorsque votre feuille de styles sera compilée.

```scss
    .proj-grid {
        display: grid;
        grid-template-columns: repeat(3, 1fr);
        @media (min-width: 60em) {
            grid-template-columns: 1fr;
        }
    }
.scss
```

---

```css
    .proj-grid {
        display: grid;
        grid-template-columns: repeat(3, 1fr);
    }
    @media (min-width: 60em) {
        .proj-grid {
            grid-template-columns: 1fr;
        }
    }
.css
```

---

## Définir les points de rupture avec des variables SASS (map) et directive `@content`

Lorsque vous utilisez la directive `@content`, vous pouvez ajouter une paire d’accolades aux instances de la mixin pour y mettre votre contenu. Quand Sass compile les instances de la mixin, il remplace `@content` par le code que vous aurez placé à l’intérieur de l’instance de la `mixin`.

---

```scss
    $breakpoints: (
        S: 45rem,
        M: 60rem
    );

    @mixin mediaQ($taille) {
        @media screen and (min-width: map-get($breakpoints, $taille)){
            @content;
        }
    }

    .proj-grid {
        display: grid;
        grid-template-columns: 1fr;
        @include mediaQ('S'){
            grid-template-columns: repeat(4, 1fr);
        }
        @include mediaQ('M'){
            grid-template-columns: repeat(6, 1fr);
        }
    }
.scss
```

---

```css
    .proj-grid {
        display: grid;
        grid-template-columns: 1fr;
    }
    @media screen and (min-width: 45rem) {
        .proj-grid {
            grid-template-columns: repeat(4, 1fr);
        }
    }
    @media screen and (min-width: 60rem) {
        .proj-grid {
            grid-template-columns: repeat(6, 1fr);
        }
    }
.css
```

## Exemples :

```scss
$breakpoints: (
  md: 768px,
  lg: 1024px
);

@mixin mq($key) {
  @media (min-width: map-get($breakpoints, $key)) {
    @content;
  }
}

.grid {
  display: grid;
  grid-template-columns: 1fr;
  gap: 1rem;

  @include mq(md) {
    grid-template-columns: repeat(2, 1fr);
  }

  @include mq(lg) {
    grid-template-columns: repeat(3, 1fr);
  }
}
.scss
```

```scss
$breakpoints: (
  md: 768px,
  lg: 1024px
);

@mixin mq($key) {
  @media (min-width: map-get($breakpoints, $key)) { @content; }
}

.card {
  display: grid;
  gap: 1rem;
  padding: 1em;

  .card__media {
    aspect-ratio: 16 / 9;
    border-radius: 12px;
    background: rgba(255,255,255,.08);
  }

  .card__content {
    display: grid;
    gap: .5rem;
  }

  @include mq(md) {
    grid-template-columns: 15rem 1fr;
    align-items: center;
  }

  @include mq(lg) {
    grid-template-columns: 20rem 1fr;
  }
}
.scss
```
