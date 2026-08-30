Les **mixins** permettent de définir, stocker et réutiliser des blocs de style entiers (principe DRY — _Don't Repeat Yourself_).
Contrairement aux variables qui stockent des valeurs, les mixins stockent des **blocs de code entiers**.

- `@mixin` — déclare le mixin
- `@include` — insère une instance du mixin dans le code

---

## Définition et utilisation

```scss
// Syntaxe de base
@mixin nom-du-mixin {
  propriete: valeur;
}

.selecteur {
  @include nom-du-mixin;
}
.scss
```

Exemple concret :

```scss
$color-primary: #15dea5;

@mixin border {
  border: 2px solid $color-primary;
}

.btn {
  padding: 1.5em;
  background: $color-primary;
  cursor: pointer;
  border-radius: 100px;
  font-size: 1.5rem;
  color: #fff;

  &--outline {
    background: transparent;
    @include border;
    color: $color-primary;
  }
}
.scss
```

Résultat compilé :

```css
.btn {
  padding: 1.5em;
  background: #15dea5;
  cursor: pointer;
  border-radius: 100px;
  font-size: 1.5rem;
  color: #fff;
}

.btn--outline {
  background: transparent;
  border: 2px solid #15dea5;
  color: #15dea5;
}
.css
```

---

## Mixins avec arguments

Les **arguments** rendent les `mixins` adaptables et réutilisables.

```scss
@mixin ombre($x, $y, $flou, $couleur) {
  box-shadow: $x $y $flou $couleur;
}

.module {
  padding: 2em;
  @include ombre(0, 2px, 5px, rgba(0, 0, 0, 0.5));
}
```

### Valeur par défaut

Un argument peut avoir une **valeur par défaut**, utilisée si aucune valeur n'est passée.

```scss
@mixin heading-shadow($colour: $color-primary) {
  text-shadow: 0.55rem 0.55rem $colour;
}

.heading__header {
  @include heading-shadow; // utilise $color-primary par défaut
}

.heading__sub {
  @include heading-shadow(#999); // valeur personnalisée
}
```

---

## `@content` — blocs dynamiques

`@content` permet de passer un bloc de styles au moment de l'`@include`. C'est particulièrement utile pour les **media queries**.

```scss
@use "sass:map";

$breakpoints: (
  sm: 40rem,
  // 640px
  md: 48rem,
  // 768px
  lg: 64rem,
  // 1024px
  xl: 80rem, // 1280px
);

@mixin media($breakpoint) {
  @if map.has-key($breakpoints, $breakpoint) {
    @media (min-width: map.get($breakpoints, $breakpoint)) {
      @content; // le bloc passé à @include est injecté ici
    }
  }
}
.scss
```

Utilisation :

```scss
.hero {
  font-size: 1rem;

  @include media(md) {
    font-size: 1.5rem; // ce bloc remplace @content
  }
}
.scss
```

---

## Limites : duplication du CSS

Les mixins copient leur contenu à chaque `@include`. Pour un style simple réutilisé sur de nombreux sélecteurs, le CSS généré devient répétitif — préférer `@extend` dans ce cas.

```scss
@mixin box-shadow {
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
}

.card-1 {
  @include box-shadow;
}
.card-2 {
  @include box-shadow;
}
.card-3 {
  @include box-shadow;
}
.card-4 {
  @include box-shadow;
}
.scss
```

❌ Résultat compilé (la déclaration est dupliquée 4 fois) :

```css
.card-1 {
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
}
.card-2 {
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
}
.card-3 {
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
}
.card-4 {
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
}
.css
```

---

## Exemples pratiques

### Mise en page : `flex-center`

```scss
@mixin flex-center {
  display: flex;
  align-items: center;
  justify-content: center;
}

.hero {
  @include flex-center;
  min-height: 20rem;
  background: linear-gradient(135deg, #3b82f6, #8b5cf6);
}

.modal {
  @include flex-center;
  position: fixed;
  inset: 0;
  background: rgba(0, 0, 0, 0.5);
}
.scss
```

### Composants : `box` avec paramètres

```scss
@mixin box($padding, $radius) {
  padding: $padding;
  border-radius: $radius;
  border: 1px solid rgba(0, 0, 0, 0.1);
}

.card {
  @include box(16px, 12px);
  background: white;
}
.badge {
  @include box(6px 10px, 999px);
  background: #3b82f6;
  color: white;
}
.alert {
  @include box(12px 16px, 8px);
  background: #fef3c7;
}
.scss
```

### Composants : `button` avec valeurs par défaut

```scss
@use "sass:color";

@mixin button($bg: #3b82f6, $text: white, $radius: 12px) {
  background: $bg;
  color: $text;
  padding: 0.5em 1em;
  border-radius: $radius;
  border: none;
  cursor: pointer;
  font-weight: 600;
  transition: background-color 0.2s ease;

  &:hover {
    background: color.adjust($bg, $lightness: -10%);
  }
}

.btn {
  @include button();

  &--danger {
    @include button(#ef4444);
  }
  &--success {
    @include button(#10b981);
  }

  &--outline {
    @include button(transparent, #3b82f6, 8px);
    border: 2px solid #3b82f6;

    &:hover {
      background: rgba(59, 130, 246, 0.1);
    }
  }
}

.scss
```

### Logique conditionnelle : `shadow`

`@if` / `@else if` permet d'adapter la sortie selon la valeur d'un argument.

```scss
@mixin shadow($level: "md") {
  @if $level == "sm" {
    box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
  } @else if $level == "md" {
    box-shadow: 0 4px 8px rgba(0, 0, 0, 0.12);
  } @else if $level == "lg" {
    box-shadow: 0 8px 24px rgba(0, 0, 0, 0.15);
  } @else if $level == "xl" {
    box-shadow: 0 16px 48px rgba(0, 0, 0, 0.2);
  }
}

.card {
  @include shadow("md");
  &:hover {
    @include shadow("lg");
  }
}
.modal {
  @include shadow("xl");
}
.scss
```

---

> [!TIP]
> Regrouper ses mixins dans un partiel dédié `_mixins.scss` et l'exporter via `@forward` dans `abstracts/_index.scss`.

> [!WARNING]
> Utiliser les mixins pour les styles **paramétrables ou complexes**. Pour des propriétés statiques partagées, préférer `@extend` afin d'éviter la duplication du CSS généré.
