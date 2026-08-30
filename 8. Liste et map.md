Une `liste` est une liste de valeurs que vous pouvez regrouper dans une seule variable.
Pour créer une liste, il vous suffit de définir une variable et de la remplir avec des valeurs. La syntaxe pour les écrire est extrêmement flexible. Vous pouvez les séparer par des espaces ou utiliser des virgules, avec ou sans parenthèse :

```scss
    $syntax-01: 1em 2em 3em 4em;
    $syntax-02: 1em, 2em, 3em, 4em;
    $syntax-03: (1em 2em 3em 4em);
    $syntax-04: (1em, 2em, 3em, 4em);

.scss
```

Ce n’est pas parce que vous avez décidé de stocker un groupe de valeurs dans une liste que vous devez forcément toutes les utiliser dans la même instance.

---

Pour accéder aux valeurs individuelles d’une liste, utilisez la fonction `nth()` suivie du nom de la liste et l’index de l’élément au sein de la liste.

```scss
    $font-size: 7rem 5rem 4rem 2rem;
    .header{
        font-size: nth($font-size, 4);
    }
.scss
```

```css
    .header{
        font-size: 2rem;
    }
.css
```

---

## Les maps

Les `maps` sont très semblables aux listes, sauf qu’elles assignent à chaque valeur un nom sous forme d’une paire **clé/valeur**

```scss
    $font-size: (logo:7rem, heading:5rem, project-heading:4rem, label:2rem);

    .header{
        font-size: map-get($font-size, label);
    }
.scss
```

```css
    .header{
        font-size: 2rem;
    }
.css
```

---

Les fonctions clés à connaître

SCSS fournit plusieurs fonctions pour travailler avec les maps (module `sass:map`) :

- `map.get($map, $key)` : récupérer une valeur à partir de sa clé.
- `map.has-key($map, $key)` : vérifier si une clé existe dans la map.
- `map.merge($map1, $map2)` : fusionner deux maps en une seule.
- `map.keys($map)` : obtenir la liste de toutes les clés.
- `map.values($map)` : obtenir la liste de toutes les valeurs.

> [!NOTE]
> Ces fonctions font partie du module `sass:map`. Ajouter `@use "sass:map";` en tête de fichier pour les utiliser. Les fonctions globales `map-get()`, `map-has-key()`... restent disponibles mais sont considérées comme dépréciées.

```scss
@use "sass:map";

$colors: (
  primary: #7aa7ff,
  danger: #ef4444,
);

.button {
  background: map.get($colors, primary);
  color: white;

}

.button--danger {
  background: map.get($colors, danger);
}
.scss
```
