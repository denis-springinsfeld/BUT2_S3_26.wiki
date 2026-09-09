# Installation

## Installation deTailwind CSS 4

[installation](https://tailwindcss.com/docs/installation/using-vite)

- Créer un dossier `TD2-TailwindCSS` sur le bureau et l'ouvrir dans VSCode

- Initialiser un projet Vite avec React JS et installer TailwindCSS

> [!NOTE]
>
> ```shell
> # Installation du projet Vite dans le dossier courant - choisir React JS
> npm create vite@latest . -- --template vanilla
> ```

> [!NOTE]
>
> ```shell
> # Installation de TailwindCSS
> npm install tailwindcss @tailwindcss/vite
> ```

- Modifier votre structure de projet

```Plaintext
TD2-TailwindCSS/
  L public/
    - vite.svg ❌
  L src/
    L asssets/
      - hero.png ❌
      - javascript.svg ❌
      - vite.svg ❌
    - counter.js ❌
    - main.js ❌
    - style.css
  index.html
  package.json
```

- Configure the Vite plugin en créant un fichier `vite.config.js` :

> [!NOTE]
>
> ```js
> // vite.config.js
> import { defineConfig } from "vite";
> import tailwindcss from "@tailwindcss/vite";
> export default defineConfig({
>   plugins: [tailwindcss()],
> });
> ```

- Ajouter Prettier :
  [doc](https://tailwindcss.com/docs/editor-setup#class-sorting-with-prettier)

> [!NOTE]
>
> ```shell
> npm install -D prettier prettier-plugin-tailwindcss
> ```

- Ajouter la configuration Prettier :

> [!NOTE]
>
> ```js
> // .prettierrc
> {
>   "plugins": ["prettier-plugin-tailwindcss"]
> }
> ```

- Installation de l'**extension Tailwind CSS IntelliSense** dans VSCode

- Modifier le fichier `index.html` :

> [!NOTE]
>
> ```html
> <!DOCTYPE html>
> <html>
>   <head>
>     <meta charset="UTF-8" />
>     <meta name="viewport" content="width=device-width, initial-scale=1.0" />
>     <title>Document</title>
>     <link href="/src/style.css" rel="stylesheet" />
>   </head>
>   <body>
>     <h1 class="text-3xl font-bold underline">Hello world!</h1>
>   </body>
> </html>
> ```

- Modifier le fichier `style.css` :

> [!NOTE]
>
> ```css
> @import "tailwindcss";
> ```
