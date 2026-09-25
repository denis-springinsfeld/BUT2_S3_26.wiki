# Importer une Google Font (exemple : Space Grotesk)

Il existe 3 façons d'utiliser une police **Google Fonts** dans un projet : via une balise `<link>` en HTML, via `@import` en CSS, ou en auto-hébergeant le fichier avec `@font-face`. On utilise ici **Space Grotesk**, disponible en version **variable** (une seule fichier de police qui couvre toutes les graisses, de 300 à 700).

## 1. Import HTML (`<link>`)

On ajoute les balises directement dans le `<head>` du document HTML, avant le CSS du projet.

> ```html
> <head>
>   <link rel="preconnect" href="https://fonts.googleapis.com" />
>   <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
>   <link
>     href="https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@300..700&display=swap"
>     rel="stylesheet"
>   />
> </head>
> ```

Puis dans le CSS :

> ```css
> @theme inline {
>   --font-sans: "Space Grotesk", sans-serif;
> ...
> }
> ```

### Avantages

- Mise en place la plus rapide, copier/coller depuis Google Fonts.
- Les `preconnect` accélèrent la résolution DNS/TLS vers les serveurs Google.
- Le navigateur peut **mettre en cache** le fichier de police entre plusieurs sites qui utilisent la même police et le même CDN (selon la politique de cache du navigateur).
- `display=swap` évite le texte invisible (FOIT) pendant le chargement.

### Inconvénients

- Dépendance à un serveur externe (Google) → problème si le CDN est bloqué ou lent.
- Requête réseau supplémentaire, donc légère latence.
- Question de **confidentialité (RGPD)** : la requête envoie l'IP du visiteur à Google avant même le consentement cookies.

## 2. Import CSS (`@import`)

Même principe, mais l'import se fait directement dans un fichier `.css` (ou `.scss`), tout en haut du fichier.

> ```css
> @import url("https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@300..700&display=swap");
>
> @import "tailwindcss";
>
> @theme inline {
>   --font-sans: "Space Grotesk", sans-serif;
> ...
> }
> ```

### Avantages

- Tout est centralisé dans le CSS, pas besoin de toucher au HTML.
- Pratique quand on ne maîtrise pas le `<head>` (CMS, composant partagé...).

### Inconvénients

- **Bloque le rendu** : le navigateur doit télécharger le CSS avant de savoir qu'il doit télécharger la police, ce qui retarde l'affichage (un `<link>` dans le HTML est découvert plus tôt par le préchargeur du navigateur).
- Pas de `preconnect` possible avec cette méthode, donc temps de connexion au CDN non anticipé.
- Mêmes problèmes de dépendance externe et de confidentialité que la méthode HTML.

## 3. Auto-hébergement avec `@font-face`

On télécharge le fichier de police (ex. depuis [Google Fonts](https://fonts.google.com/specimen/Space+Grotesk) ou [google-webfonts-helper](https://gwfh.mranftl.com/fonts)) et on le sert soi-même, sans dépendre de Google.

1. Télécharger le fichier variable `SpaceGrotesk-VariableFont_wght.ttf` (ou `.woff2` si converti) et le placer dans `public/fonts/`.
2. Déclarer la police avec `@font-face` en précisant la **plage de graisses** couverte par le fichier variable :

> ```css
> @import "tailwindcss";
>
> @font-face {
>   font-family: "Space Grotesk";
>   src: url("/fonts/SpaceGrotesk-VariableFont_wght.ttf") format("truetype");
>   font-weight: 300 700; /* plage de graisses disponibles dans le fichier variable */
>   font-style: normal;
>   font-display: swap;
> }
> @theme inline {
>   --font-sans: "Space Grotesk", sans-serif;
> ...
> }
>
> ```

3. Utiliser la police normalement, en choisissant n'importe quelle graisse dans la plage déclarée.

### Avantages

- **Aucune dépendance externe** : pas de requête vers Google, meilleur respect du RGPD.
- **Un seul fichier** pour toutes les graisses (300 à 700) grâce au format variable, au lieu de charger un fichier par graisse.
- Contrôle total du cache, du `Cache-Control`, et de la stratégie de chargement (`font-display`, préchargement avec `<link rel="preload">`).
- Fonctionne aussi hors ligne / sur intranet.

### Inconvénients

- Mise en place plus longue (télécharger, convertir, héberger le fichier).
- Poids du fichier de police à gérer soi-même (bande passante du serveur).
- Pas de mutualisation de cache entre sites (contrairement au CDN Google, dans les navigateurs qui le permettent encore).

## 4. Tableau récapitulatif

| Méthode            | Dépendance externe | Bloque le rendu | RGPD-friendly |           Poids réseau            |
| ------------------ | :----------------: | :-------------: | :-----------: | :-------------------------------: |
| `<link>` HTML      |         ✅         |       ❌        |      ❌       |        1 fichier variable         |
| `@import` CSS      |         ✅         |       ✅        |      ❌       |        1 fichier variable         |
| `@font-face` local |         ❌         |       ❌        |      ✅       | 1 fichier variable (auto-hébergé) |

## 5. Quelle méthode choisir ?

- **Prototype / projet rapide** → `<link>` HTML avec `preconnect`, le plus simple.
- **Site en production, soucieux de perf et de RGPD** → auto-hébergement avec `@font-face` + fichier variable, éventuellement combiné à `<link rel="preload">` pour précharger la police critique.
- **Éviter `@import` CSS** dans la mesure du possible : c'est la méthode la plus lente des trois.
