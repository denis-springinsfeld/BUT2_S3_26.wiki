## Partials et organisation des fichiers SCSS

En SCSS (comme en CSS), un seul fichier devient vite ingérable, surtout si l'on souhaite réutiliser des styles dans plusieurs projets. Il est donc préférable de séparer les styles en plusieurs fichiers SCSS et de les importer dans un fichier principal.

---

## Partial

Lorsque vous séparez votre code, les fichiers individuels — **partiels** — font tous partie d'une codebase globale. Pour indiquer à Sass qu'un fichier est un partiel, ajoutez le préfixe `_` (underscore). Cette convention indique à Sass que ce fichier **ne doit pas être compilé seul** en CSS.

```plaintext
scss/
├── _variables.scss
├── _buttons.scss
├── _layout.scss
├── _forms.scss
└── _typography.scss
```

Ces fichiers sont ensuite **importés dans un fichier principal** (souvent `main.scss`).

> Le compilateur Sass fusionne tous ces partiels en un seul fichier CSS à la compilation.

---

## Pourquoi organiser son SCSS en plusieurs fichiers ?

- **Meilleure lisibilité** : chaque fichier a une responsabilité claire.
- **Code plus facile à maintenir** : modifier un composant sans toucher au reste.
- **Travail en équipe plus fluide** : plusieurs personnes peuvent travailler sur des fichiers différents sans conflits.
- **Réutilisation simplifiée** : récupérer des partiels dans d'autres projets.
- **Chargement optimisé** : le navigateur ne télécharge qu'un seul fichier CSS final.

---

## Exemple

Par exemple, `_variables.scss` centralise toutes les valeurs de couleurs, typographie et espacements, pour les réutiliser facilement dans tous les autres fichiers SCSS.

```scss
// _variables.scss
$primary: #3b82f6;
$secondary: #8b5cf6;
$success: #10b981;
$warning: #f59e0b;
$danger: #ef4444;
```

Dans `main.scss`, on importe ce partiel avec `@use` :

```scss
// main.scss
@use "variables";
@use "buttons";
@use "layout";
```

> [!NOTE]
> `@use` est la méthode moderne recommandée. `@import` est **déprécié** depuis Sass 1.23.
