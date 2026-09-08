# Installation Sass avec ViteJS

Il existe deux syntaxes `.sass` et `.scss`, nous utiliserons `.scss` car plus proche du CSS.

[Playground](https://www.sassmeister.com)
Il existe différentes méthodes pour installer sass cf. https://sass-lang.com/install

---

# Node.js

> [!NOTE]
> Pour installer `sass` avec `ViteJS`, il est nécessaire d'avoir installé `Node.js` sur votre **machine personnelle uniquement**.
> Rendez-vous sur le site officiel de Node.js pour télécharger la version LTS (Long Term Support) : [https://nodejs.org](https://nodejs.org).
> Cette installation est nécessaire pour exécuter les commandes `npm` (Node Package Manager) qui permettent de gérer les dépendances de votre projet.
> Pour vérifier que Node.js est correctement installé, ouvrez un terminal et tapez les commandes suivantes :
>
> ```shell
> # Vérifier la version de Node.js
> node -v
> # Vérifier la version de npm
> npm -v
> ```

> [!TIP]
> Quelques commandes utiles pour Node.js et npm :
>
> ```shell
> # Installer un package localement dans le projet
> npm install <nom_du_package>
>
> # Installer un package en tant que dépendance de développement
> npm install -D <nom_du_package>
>
> # Mettre à jour un package
> npm update <nom_du_package>
>
> # Désinstaller un package
> npm uninstall <nom_du_package>
>
> ```

---

# Vite.JS

`Vite` est un **outil front-end JavaScript** qui vise à améliorer la rapidité de développement en offrant un serveur de développement rapide et une compilation optimisée pour la production. Il prend la suite d'une grande famille dans laquelle on peut évoquer `Grunt`, `Gulp` et `Webpack`.

Vite a été développé par **Evan You**, le créateur de `Vue.js`.

---

## Initialisez votre projet Vite :

- Créer un dossier pour votre projet, par exemple `Projet-sass` et ouvrez un terminal dans ce dossier.

- Ouvrir le terminal et initialiser un projet [`Vite js`](https://vitejs.dev/guide/)

```shell
# Initialiser le projet
npm create vite@latest

# Répondre aux questions
◇  Project name:
│  . # le dossier dans lequel vous travaillez
◇  Package name:
│  td1_sass # le nom de votre package identique au dossier
◇  Select a framework:
│  Vanilla # le framework que vous utilisez
◇  Select a variant:
│  Javascript # Javascript simplement

# Installer les dépendances
npm install

```

---

## Restructurez votre projet Vite :

```shell
/Projet-sass
  L node_modules
  L public
    L vite.svg  ❌
  L src
    L counter.js ❌
    L javascript.js ❌
    L main.js ❌
    L style.css
  L index.html
  L package.json
  L package-lock.json

# ❌ fichiers à supprimer
```

---

## run dev :

Lancer le serveur de développement

```shell
# Lancer le serveur de développement
npm run dev
```

Un serveur de développement Vite devrait maintenant être en cours d'exécution.

Pour vérifier le fonctionnement, ouvrez votre navigateur et accédez à `http://localhost:5173`.

Pour suspendre le serveur, utilisez `Ctrl + C` dans le terminal.

> [!WARNING]
> Attention vous travaillez sur **un projet en développement**.
> Le dossier `dist` n'existe pas encore — voir la section **run build** ci-dessous.

---

## run build

```shell
# Suspendre le serveur [Ctrl + C]
# Construire le projet
npm run build
```

Un dossier `dist` devrait être créé à la racine de votre projet. Celui-ci contiendra les **fichiers optimisés pour la production**.

---

## dossier /dist

Voici le contenu de ce dossier pour voir les fichiers générés.

```shell
/dist
    / assets
        L style.[hash].css
    L index.html

```

Rem :

- le fichier `style.[hash].css` est le fichier CSS compilé à partir de `style.scss`.
- le contenu du répertoire `/public` est intégralement recopié dans le dossier `dist`.

---

## Vite.config.js

Votre CSS devrait être compilé en **CSS standard** et **minifié**.
Pour les TD nous allons modifier la **configuration de Vite** pour obtenir un fichier **CSS non minifié**.

Créer à la racine du projet un fichier `vite.config.js` avec le contenu suivant :

```javascript
import { defineConfig } from "vite";

export default defineConfig({
  build: {
    minify: false, // Désactive la minification CSS/JS
    cssCodeSplit: false, // Un seul fichier CSS
  },
});
```

---

## Migration vers Sass

- Renommer le fichier `style.css` en `style.scss`
- Dans `index.html`, remplacer la référence au fichier CSS par le fichier SCSS :

```html
<link rel="stylesheet" href="/src/style.scss" />
```

- Lancer le serveur de développement, une erreur devrait apparaître dans la console, indiquant que `sass` n'est pas installé.

- Installer Sass en tant que dépendance de développement :

```shell
# Installer sass
npm install -D sass
```

---

## Vérifier le bon fonctionnement

Remplacer le contenu de `style.scss` par cet exemple minimaliste pour confirmer que Sass est bien actif :

```scss
@use "sass:color";

// Variables
$couleur-principale: #3498db;
$taille-base: 16px;

// Imbrication (nesting)
body {
  font-family: sans-serif;
  font-size: $taille-base;
  background-color: #f5f5f5;

  h1 {
    color: $couleur-principale;
    font-size: $taille-base * 2;
  }

  p {
    // color.adjust() remplace darken() déprécié depuis Sass 1.79
    color: color.adjust($couleur-principale, $lightness: -20%);
  }
}
```

Dans `index.html`, ajouter le contenu HTML minimal pour tester :

```html
<body>
  <h1>Hello Sass</h1>
  <p>Mon premier projet Sass avec Vite !</p>
</body>
```

> [!NOTE]
> Si le titre apparaît en bleu et le paragraphe en bleu foncé, Sass est correctement installé et compilé.

---

## Outils supplémentaires : Linter et formateur de code

### Stylelint

`Stylelint` est un **linter CSS/SCSS** : il détecte les erreurs, impose des conventions d'écriture et connaît la syntaxe Sass (contrairement à Prettier qui ne fait que formater).

```shell
# Installer stylelint et sa configuration standard pour SCSS
npm install -D stylelint stylelint-config-standard-scss
```

Créer un fichier `.stylelintrc.json` à la racine du projet :

```json
{
  "extends": "stylelint-config-standard-scss"
}
```

Ajouter un script dans `package.json` pour lancer l'analyse :

```json
{
  "scripts": {
    "lint:css": "stylelint \"src/**/*.scss\""
  }
}
```

```shell
# Analyser les fichiers SCSS
npm run lint:css
```

> [!NOTE]
> Stylelint signale par exemple : une propriété inconnue, une imbrication trop profonde, une variable non utilisée ou un ordre de propriétés non conventionnel.

### Prettier

Vous pouvez aussi ajouter `prettier` pour formater votre code.

```shell
# Installer prettier
npm install -D prettier
```

Créer un fichier `.prettierrc` à la racine du projet :

```json
{
  "singleQuote": false,
  "semi": true,
  "tabWidth": 2,
  "printWidth": 80
}
```

---
