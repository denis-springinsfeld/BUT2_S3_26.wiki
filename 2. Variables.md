## Variables

Les **variables** stockent des valeurs que vous pouvez réutiliser dans tout votre code.
Les variables se définissent avec le symbole **`$`**.
Contrairement aux variables CSS natives (`--variable`), les variables SCSS sont compilées et n'existent **pas** dans le CSS final.

---

## Déclaration et utilisation

```scss
$color-main: #333;
$color-light: #999;
$color-accent: #ea4c89;

$font-sans: "Helvetica Neue", Helvetica, Arial, sans-serif;
$font-serif: Georgia, serif;

body {
  padding: 0 8%;
  font-family: $font-sans;
  font-size: 100%;
  color: $color-main;
  background: #fff url(../img/bg.jpg) repeat-x -80% 0;
}
```

---

## Types de valeurs

| Type                 | Exemple                                    |
| -------------------- | ------------------------------------------ |
| Nombre (avec unité)  | `$size: 16px`                              |
| Chaîne de caractères | `$font: "Arial"`                           |
| Booléen              | `$debug: true`                             |
| Couleur              | `$color: #ea4c89`                          |
| Liste                | `$margins: 10px 20px 30px`                 |
| Map                  | `$theme: (primary: #333, secondary: #999)` |

Les variables peuvent être concaténées et les nombres conservent leur unité — utile pour les espacements, tailles de police et rayons de bordure.

---

## Portée des variables

### Variable locale

Les variables déclarées dans un bloc `{}` sont locales et inaccessibles en dehors.

### Variable globale

Les variables déclarées hors de tout bloc, ou avec le drapeau `!global`, sont accessibles partout après leur déclaration.

```scss
.composant {
  $green: #0f0 !global; // accessible globalement après cette ligne
}
```

### Valeur par défaut : `!default`

`!default` affecte une valeur uniquement si la variable n'est pas déjà définie — utile pour les bibliothèques configurables.

```scss
$color-primary: #333 !default;
```

---

## Fonctions sur les couleurs

La fonction `color.adjust` permet de modifier une couleur de façon précise :

```scss
@use 'sass:color';

color.adjust($color-dark, $lightness: 50%);
```

| Paramètre    | Effet                                            |
| ------------ | ------------------------------------------------ |
| `$lightness` | Modifie la luminosité (plus clair ou plus foncé) |
| `$whiteness` | Ajoute ou retire du blanc                        |
| `$blackness` | Ajoute ou retire du noir                         |

> [sass:color — documentation officielle](https://sass-lang.com/documentation/modules/color/)

---

## Interpolation `#{}`

L'interpolation permet d'insérer une variable SCSS à l'intérieur d'une valeur — utile notamment pour définir des variables CSS natives.

```scss
$accent-color: #fbbc04;

:root {
  --accent-color: #{$accent-color};
}
```

Résultat compilé :

```css
:root {
  --accent-color: #fbbc04;
}
```

> Référence : [Sass et interpolation — la-cascade.io](https://la-cascade.io/articles/sass-et-interpolation)

---

> [!TIP]
> **Bonnes pratiques**
>
> - **Nommage explicite** : préférer `$color-primary` à `$blue` ou `$color1`.
> - **Organisation logique** : regrouper les variables par catégorie (couleurs, espacements, typographie).
> - **Consistance** : utiliser le même préfixe pour les variables liées (`$color-`, `$font-`, `$spacing-`).
> - **Portée appropriée** : variables globales pour les valeurs de design, locales pour les besoins spécifiques.

## Exemple pratique

```scss
// ====================================
// VARIABLES DE DESIGN
// ====================================

// --- Couleurs ---
$color-primary: #7aa7ff;
$color-primary-dark: #5a8fff;
$color-secondary: #ffb703;
$color-success: #10b981;
$color-danger: #ef4444;

// Palette de gris
$color-gray-50: #f9fafb;
$color-gray-100: #f3f4f6;
$color-gray-200: #e5e7eb;
$color-gray-900: #111827;

// Couleurs sémantiques
$color-text: $color-gray-900;
$color-background: $color-gray-50;
$color-border: $color-gray-200;

// --- Espacements ---
$space-unit: 4px;
$space-1: $space-unit; // 4px
$space-2: $space-unit * 2; // 8px
$space-3: $space-unit * 3; // 12px
$space-4: $space-unit * 4; // 16px
$space-6: $space-unit * 6; // 24px

// --- Typographie ---
$font-family-base:
  "Inter",
  system-ui,
  -apple-system,
  sans-serif;
$font-size-base: 16px;
$font-size-sm: 14px;
$font-size-lg: 18px;
$line-height-base: 1.6;

// --- Bordures ---
$border-radius-sm: 4px;
$border-radius-md: 8px;
$border-radius-lg: 12px;
$border-width: 1px;

// --- Ombres ---
$shadow-sm: 0 1px 2px rgba(0, 0, 0, 0.05);
$shadow-md: 0 4px 6px rgba(0, 0, 0, 0.07);
$shadow-lg: 0 10px 15px rgba(0, 0, 0, 0.1);
```
