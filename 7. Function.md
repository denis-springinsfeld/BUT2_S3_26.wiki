Les **fonctions SCSS** permettent d'effectuer des calculs et de retourner une valeur utilisable dans tes styles. Contrairement aux mixins, elles ne génèrent pas directement de CSS : elles produisent une valeur.

```scss
@function nom($param1, $param2) {
  // calcul ou logique
  @return valeur;
}
```

> [!NOTE]
> Les `mixins` servent à réutiliser des blocs de styles complets.
> Les `fonctions`, elles, servent à calculer ou transformer des valeurs qui seront ensuite utilisées dans des propriétés CSS.

## Opérateurs mathématiques

Sass permet de faire des calculs directement dans les valeurs : addition `+`, soustraction `-`, multiplication `*`, modulo `%`. Pour la division, on utilise depuis Dart Sass le module `sass:math` (l'opérateur `/` seul est déprécié en division).

```scss
@use "sass:math";

$container-width: 120rem;
$columns: 12;

.col {
  width: math.div($container-width, $columns); // 10rem
  margin-right: 1rem * 2; // 2rem
}
.scss
```

---

## Fonctions natives utiles

Quelques fonctions des modules `sass:color`, `sass:map` et `sass:string` très fréquemment utilisées en projet :

```scss
@use "sass:color";
@use "sass:map";

$theme: (
  primary: #15dea5,
  alert: #fb2904,
);

.btn {
  background: map.get($theme, primary);
}
.btn:hover {
  background: color.adjust(map.get($theme, primary), $lightness: -10%);
}
.overlay {
  background: rgba(#000, 0.6);
}
```

- `map.get($map, $key)` : récupère une valeur dans une map.
- `map.merge($map1, $map2)` : fusionne deux maps (utile pour des thèmes par défaut + surcharge).
- `color.adjust($color, $lightness: ...)`, `color.scale(...)` : éclaircir/assombrir une couleur.
- `rgba($color, $alpha)` : ajouter de la transparence.
- `if($condition, $if-true, $if-false)` : valeur conditionnelle en une ligne.

---

Il existe différentes fonctions prédéfinies (modules) dans sass
[Lien doc Sass](https://sass-lang.com/documentation/modules/)

```scss
@use "sass:color";

 color.adjust($color, $lightness: -$amount)

.scss
```

---

## Créer ses propres fonctions

Mais vous pouvez aussi créer vos propres **fonctions**

```scss
@use "sass:math";

@function toRem($value) {
    @return math.div($value, 16) * 1rem;
}

div {
    width: toRem(400); // 400px
    height: toRem(400); // 400px
}
.scss
```

---

```css
    div {
        width: 25rem;
        height: 25rem;
    }
.css
```

---

## Améliorer notre mixin

```scss
@use "sass:color";

$color-primary: #15dea5;
$shadow-size: 0.55rem;

@mixin heading-shadow($color: $color-primary, $size: $shadow-size) {
    text-shadow: $size $size color.adjust($color, $lightness: -10%);
}

h1 { @include heading-shadow; }
h2 { @include heading-shadow(#fb2904, 0.3rem); }
.scss
```

## Exemple d'utilisation

```scss
@function radius($size: md) {
  @if $size == sm {
    @return 6px;
  } @else if $size == md {
    @return 12px;
  } @else if $size == lg {
    @return 20px;
  } @else {
    @return 12px;
  }
}

.box {
  border-radius: radius(lg);
}

.small-box {
  border-radius: radius(sm);
}
.scss
```

> [!NOTE]
> Les fonctions peuvent contenir des conditions et une vraie logique, ce qui les rend très puissantes pour créer des systèmes de design cohérents.

### Gestion des espacements

```scss
@function space($level) {
  $base: .5em;
  @return $base * $level;
}

.section {
  margin-bottom: space(4); // 2em
  padding: space(3); // 1.5em
}

.button {
  padding: space(2) space(3); // 1em 1.5em
}
.scss
```

> [!NOTE]
> Cette approche permet de maintenir une échelle d'espacement cohérente dans tout le projet. Si l'on décide de changer l'unité de base (de 8px à 10px), tout s'ajuste automatiquement.
