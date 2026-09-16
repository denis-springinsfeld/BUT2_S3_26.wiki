# Notions CSS abordées

## 1 Variables CSS et tokens de couleur

On déclare les variables CSS dans `:root` afin de centraliser les valeurs et de rendre le thème facile à faire évoluer. Dans un design system, on distingue deux niveaux de tokens.

### Tokens primitifs

Les tokens primitifs contiennent les valeurs brutes de la palette. Leur nom décrit la couleur et, si nécessaire, son intensité, mais pas l'endroit où elle sera utilisée.

> ```css
> :root {
>   /* Tokens primitifs */
>   --clr-teal-400: hsl(157 74% 62%);
>   --clr-neutral-0: hsl(0 0% 100%);
>   --clr-neutral-900: hsl(220 20% 12%);
> }
> ```

### Tokens sémantiques

Les tokens sémantiques associent une intention d'interface à un token primitif. Les composants utilisent ces tokens plutôt que les valeurs brutes. On peut ainsi changer la palette ou le thème sans modifier chaque composant.

> ```css
> :root {
>   /* Tokens primitifs */
>   --clr-teal-400: hsl(157 74% 62%);
>   --clr-neutral-0: hsl(0 0% 100%);
>   --clr-neutral-900: hsl(220 20% 12%);
>   /* Tokens sémantiques */
>   --color-action: var(--clr-teal-400);
>   --color-surface: var(--clr-neutral-0);
>   --color-text: var(--clr-neutral-900);
>   --hero-overlay-opacity: 0.8;
> }
> ```

Par exemple, un bouton utilise `var(--color-action)` et non directement `var(--clr-teal-400)`. Le **token primitif définit la couleur**, tandis que le **token sémantique définit son rôle**.

## 2 Couleur HSL avec alpha

Tu peux intégrer l'opacité directement dans HSL :

> ```css
> hsl(157 74% 62% / 0.8)
> ```

## 3 Réutiliser une couleur avec une autre opacité

Avec la **syntaxe relative color**:

> ```css
> hsl(from var(--clr-teal-400) h s l / 10%)
> ```

> Cela garde teinte/saturation/luminosité et change seulement l'alpha.

## 4 Variables dans un gradient

Dans notre thème :

> ```css
> linear-gradient(
> to right,
> hsl(from var(--clr-teal-400) h s l / var(--hero-overlay-opacity)) 0%,
> hsl(from var(--clr-teal-400) h s l / var(--hero-overlay-opacity)) 100%
> )
> ```

Note : avec la même opacité à 0 % et 100 %, le voile est uniforme.

## 5 Modifier une variable avec calc()

On peut calculer l'opacité à partir d'une variable :

> ```css
> calc(var(--hero-overlay-opacity) \* 0.6)
> ```

Pour sécuriser entre 0 et 1 :

> ```css
> clamp(0, calc(var(--hero-overlay-opacity) \* 1.2), 1)
> ```
