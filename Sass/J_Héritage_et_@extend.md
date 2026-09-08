Parfois une classe CSS possède les mêmes styles qu'une autre classe mais avec quelques règles en plus.
Nous allons pouvoir ainsi définir un ensemble de propriétés CSS liées à un sélecteur puis utiliser `@extend` pour partager cet ensemble de propriétés avec d’autres sélecteurs.

L'instruction `@extend` permet de partager des styles entre sélecteurs en utilisant le principe d'héritage. Bien utilisée, elle peut réduire la taille du CSS final.

Avec `@extend`, un sélecteur **"hérite"** des règles d'un autre sélecteur. SCSS va alors regrouper les sélecteurs dans le CSS généré.

```scss
    .typography {
        font-size: 2rem;
        font-weight: 100;
    }

    h1 {
        @extend .typography;
    }
    textarea {
        @extend .typography;
    }
.scss
```

---

```css
    .typography, h1, textarea {
        font-size: 2rem;
        font-weight: 100;
    }
.css
```

---

```scss
    $color-positive: #4afb04;
    $color-alert: #fb2904;

    .button {
        padding: 2em;
        font-size: 1.2em;
        font-weight: normal;
        text-align: center;
        color: white;

        &-succes {
            @extend .button;
            background: $color-positive;
        }
        &-alert {
            @extend .button;
            background: $color-alert;
        }
    }
.scss
```

---

```css
    .button, .button-alert, .button-succes {
        padding: 2em;
        font-size: 1.2em;
        font-weight: normal;
        text-align: center;
        color: white;
    }
    .button-succes {
        background: #4afb04;
    }
    .button-alert {
        background: #fb2904;
    }
.css
```

---

⚠️ `@mixin` duplique un ensemble de règles alors que `@extend` duplique le sélecteur.

> [!NOTE]
> Différence fondamentale avec une mixin
>
> - `@mixin` : copie les styles à chaque utilisation - duplication contrôlée.
> - `@extend` : fusionne les sélecteurs partageant les mêmes styles - mutualisation structurelle des sélecteurs.

--

## Placeholders

C'est un sélecteur qui débute par `%selecteur` et qui ne sera pas compilé s'il n'est pas utilisé par la directive `@extend`.
On va pouvoir utiliser ce faux sélecteur plutôt qu'un sélecteur de classe, afin de faire en sorte qu'il ne soit pas inclus dans la feuille de style finale.

```scss
    $color-primary: #4afb04;

    %typography {
        color: $color-primary;
        font-size: 2rem;
        font-weight: 100;
        line-height: 1.7;
    }
    h1 {
        @extend %typography;
    }
    textarea {
        @extend %typography;
    }
    button {
        @extend %typography;
    }
    input {
        @extend %typography;
    }
.scss
```

--

```css
    input, button, textarea, h1 {
        color: #4afb04;
        font-size: 2rem;
        font-weight: 100;
        line-height: 1.7;
    }
.css
```

```scss
%interactive {
  transition: background .2s ease;

  &:hover {
    filter: brightness(1.05);
  }
}

.btn {
  @extend %interactive;
  background: #7aa7ff;
}

.link {
  @extend %interactive;
  color: #7aa7ff;
}
.scss
```

---

```css
.btn, .link {
  transition: background .2s ease;
}

.btn:hover, .link:hover {
  filter: brightness(1.05);
}

.btn {
  background: #7aa7ff;
}

.link {
  color: #7aa7ff;
}
.css
```

## Mixins vs extensions

Sur le principe, les mixins et les extensions sont très proches dans leur fonctionnement.
Mis à part les paramètres/arguments, la différence principale entre les mixins et les extensions :

- avec les mixins vous obtenez des **règles dupliquées**,
- alors qu’avec les extensions, vous obtenez des **sélecteurs dupliqués**, ce qui modifie la structure de votre code.

> **⚠️ Pour conserver l'architecture de votre CSS, préférez les mixins aux extensions.**

## Bonnes pratiques

- Privilégier les placeholders (`%`) plutôt que les classes concrètes.
- Limiter `@extend` à des styles structurels simples (padding, margin, radius).
- Éviter `@extend` sur des sélecteurs imbriqués ou très spécifiques.
- Relire le CSS généré pour comprendre l'impact réel sur la sortie.
- Préférer les mixins pour les styles conditionnels ou paramétrables.

## À retenir

> **`@extend` est puissant mais délicat** : utilise-le rarement, mais consciemment. Quand tu doutes, une mixin est souvent une alternative plus sûre.
