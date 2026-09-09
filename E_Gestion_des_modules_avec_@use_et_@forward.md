SCSS propose une **gestion moderne des modules** grâce à `@use` et `@forward`, qui remplacent `@import`.

> [!WARNING]
> `@import` est **déprécié** en Sass : il charge tout dans un espace de noms global (risque de collisions) et sera retiré prochainement. Utiliser `@use` / `@forward` à la place.

---

## `@use`

`@use` importe un partiel dans le fichier courant avec un **espace de noms** (namespace) — par défaut, le nom du fichier. Il charge le module **une seule fois**, ce qui rend le code plus prévisible et plus sûr.

```scss
// _variables.scss
$color-primary: #15dea5;
$space-md: 1rem;
```

```scss
// _btn.scss
@use "variables";

.btn {
  background: variables.$color-primary;
  padding: variables.$space-md;
}
```

Pour éviter le préfixe, on peut utiliser `as *` — pratique dans un fichier principal qui regroupe tout :

```scss
@use "variables" as *;

.btn {
  background: $color-primary; // pas de préfixe
}
```

---

## `@forward`

`@forward` ré-exporte le contenu d'un partiel vers un fichier **point d'entrée** (souvent `_index.scss`), pour que les autres fichiers n'aient qu'un seul `@use` à écrire.

```scss
// abstracts/_index.scss
@forward "variables";
@forward "mixins";
```

```scss
// main.scss
@use "abstracts"; // charge variables + mixins en une ligne

.card {
  color: abstracts.$color-primary;
}
```

---

## Résumé

| Règle      | Rôle                                                                  |
| ---------- | --------------------------------------------------------------------- |
| `@use`     | Importe un module dans le fichier courant, avec namespace             |
| `@forward` | Ré-exporte un module pour qu'il soit accessible via un point d'entrée |
| `@import`  | ⚠️ Déprécié — à ne plus utiliser                                      |
