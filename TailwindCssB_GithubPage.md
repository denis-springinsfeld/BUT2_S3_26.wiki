## Déployer votre projet sur Github Pages

[cf doc](https://vite.dev/guide/static-deploy.html)

1. Créez un **dépôt GitHub** et poussez votre code.

2. Créer un répertoire `.github/workflows/deploy.yml` à la racine de votre projet.

3. Ajoutez le contenu suivant à `deploy.yml` :

```yaml
# Simple workflow for deploying static content to GitHub Pages
name: Deploy static content to Pages

on:
  # Runs on pushes targeting the default branch
  push:
    branches: ["main"]

  # Allows you to run this workflow manually from the Actions tab
  workflow_dispatch:

# Sets the GITHUB_TOKEN permissions to allow deployment to GitHub Pages
permissions:
  contents: read
  pages: write
  id-token: write

# Allow one concurrent deployment
concurrency:
  group: "pages"
  cancel-in-progress: true

jobs:
  # Single deploy job since we're just deploying
  deploy:
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7
      - name: Set up Node
        uses: actions/setup-node@820762786026740c76f36085b0efc47a31fe5020 # v7
        with:
          node-version: lts/*
          cache: "npm"
      - name: Install dependencies
        run: npm ci
      - name: Build
        run: npm run build
      - name: Setup Pages
        uses: actions/configure-pages@45bfe0192ca1faeb007ade9deae92b16b8254a0d # v6
      - name: Upload artifact
        uses: actions/upload-pages-artifact@fc324d3547104276b827a68afc52ff2a11cc49c9 # v5
        with:
          # Upload dist folder
          path: "./dist"
      - name: Deploy to GitHub Pages
        id: deployment
        uses: actions/deploy-pages@368f82528645a54fb793d4d04e342629a3f51346 # v5
```

4. Modifier le fichier `vite.config.ts` pour ajouter la base de votre projet (le nom du dépôt) :

```ts
import { defineConfig } from "vite";
import tailwindcss from "@tailwindcss/vite";
export default defineConfig({
  plugins: [tailwindcss()],
  base: "/<Nom du dépôt>/",
});
```

5. Dans Github aller dans **Setting > Pages > Source > sélectionner `GitHub Actions`** et sauvegarder.

6. Pousser vos modifications sur la branche `main`. Le **workflow GitHub Actions** va se déclencher automatiquement et déployer votre site sur GitHub Pages à l'adresse :`https://<votre-nom-utilisateur>.github.io/<nom-du-depot>/`

Vous pouvez vérifier le statut du déploiement dans l'onglet **Actions** de votre dépôt GitHub.
