# Système 7-1

Pour ordonner tous vos nouveaux fichiers, vous allez utiliser ce qui s’appelle le système de fichiers 7-1.
Les sept dossiers thématiques, qui sont regroupés dans le “1” : un fichier .scss unique se compilant sous forme de feuilles de style CSS pour votre site.

```plaintext
sass/
    L abstracts/
        - _index.scss
        - _typo.scss
    L base/
    L layout/
    L components/
    L pages/
    L themes/
    L vendors/
    – main.scss
```

--

## Abstracts/

Les variables, fonctions, mixins... (rien qui ne génère du CSS directement)

--

## Base/

Les fondations de votre site, reset...

--

## Layout/

Les blocs BEM : header, footer...

--

## Components/

Les blocs BEM qui sont plus indépendants, comme les boutons.

Alors que les layouts peuvent utiliser d’autres composants pour générer leurs contenus, les composants, eux, sont plus élémentaires. Par exemple, un formulaire doit être considéré comme un layout : la mise en page est une fonction vitale du bloc et il utilise d’autres blocs pour fonctionner, comme des boutons. En revanche, le bouton lui-même est un composant car il n’a besoin d’aucun autre composant pour remplir sa fonction.

--

## Pages/

contient les blocs de code qui ne s’appliquent qu’à une seule page et ne seront pas réutilisées ailleurs.

--

## Themes/

Template.

--

## Vendors/

Les feuilles de style externes comme des frameworks (Bootstrap, jQuery UI).

--

```plaintext
sass/
    L abstracts/
        - _index.scss
        - _typo.scss
        - _variables.scss
    L base/
        - _index.scss
        - _reset.scss
        - _root.scss
    L components/
        - _index.scss
        - _btn.scss
        - _header.scss
    – main.scss
```

--

## Assembler le tout : `main.scss`

Chaque dossier a son propre `_index.scss` qui `@forward` ses partials, et `main.scss` n'a plus qu'à faire un `@use` par dossier :

```scss
// abstracts/_index.scss
@forward "variables";
@forward "typo";
```

```scss
// components/_index.scss
@forward "btn";
@forward "header";
```

```scss
// main.scss
@use "abstracts";
@use "base";
@use "components";

.btn {
  color: abstracts.$color-primary;
}
```

--

## Design tokens :

Les **Design Tokens** sont des éléments de base utilisés pour définir les propriétés visuelles et fonctionnelles d'un Design System. C'est une manière de référencer des variables d'interface comme les couleurs, les tailles de police, les espacements, les bordures, les ombres, les radius, etc.

Exemple sous forme de map Sass, réutilisable ensuite via `map-get()` ou une boucle `@each` :

```scss
$tokens: (
  color-primary: #15dea5,
  color-alert: #fb2904,
  space-sm: 0.5rem,
  space-md: 1rem,
  space-lg: 2rem,
  radius-base: 0.5rem,
);
```

Outils qui exploitent ce principe : [gorko](https://github.com/hankchizljaw/gorko), [Style Dictionary](https://amzn.github.io/style-dictionary/).

--

## Sass vs CSS natif aujourd'hui

Le CSS a beaucoup évolué et couvre désormais nativement certaines choses pour lesquelles on utilisait Sass historiquement :

| Fonctionnalité                 | CSS natif                                                | Sass                                          |
| ------------------------------ | -------------------------------------------------------- | --------------------------------------------- |
| Variables                      | ✅ `--ma-var` + `var()`, modifiables en JS/media queries | ✅ `$ma-var`, valeurs figées à la compilation |
| Nesting                        | ✅ supporté par les navigateurs récents                  | ✅ supporté depuis toujours                   |
| Calculs                        | ✅ `calc()` (à l'exécution)                              | ✅ opérateurs (à la compilation)              |
| Mixins/fonctions réutilisables | ❌                                                       | ✅ `@mixin`, `@function`                      |
| Boucles / conditions           | ❌                                                       | ✅ `@each`, `@for`, `@if`                     |
| Maps / listes                  | ❌                                                       | ✅                                            |
| Partials / modules (`@use`)    | ⚠️ `@import` existe mais bloquant en perf                | ✅                                            |

**À retenir** : pour du CSS simple, le natif suffit souvent désormais. Sass garde son intérêt pour la **logique** (boucles, conditions, fonctions), l'**architecture** de gros projets (7-1, partials) et la génération de code répétitif (grilles, variantes de composants).
