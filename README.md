# Documentation SCSS

## Informations

### Pourquoi utiliser SCSS?

SCSS permet d'organiser un code HTML/CSS, de rendre les choses plus lisibles et plus logique, il n'apporte rien de nouveau techniquement mais permet de mieux s'y retrouver dans un code (surtout quand ce n'est pas le notre)

---

## Méthode BEM

BEM est une méthodologie (une manière d'organisée les feuilles de styles (fichiers CSS)) qui permet notamment de faire en sorte que les styles de chaque bloc ne dépendant jamais d'autres éléments d'une page, ce qui empèche les problèmes liés à la cascade

![alt text](image.png)

ici, le fichier part1.scss correspond au bloc visible sur le site à droite, tandis que part2.scss correspond au bloc ci-dessous, situé à la suite du premier. 

![alt text](image-1.png)

---

## Préprocesseur, c'est quoi ?

Un préprocesseur est un outil qui permet d'afficher dynamiquement le code

---

## Installation : NPM & package manager

Pour l'installation, il faut aller dans le terminal et écrire :

<pre>
```bash
npm install
</pre>

puis dans le fichier 'package.json', rajouter le texte suivant : 


  <pre>

```package.json
"scripts": {
    "build": "sass --watch assets/scss:assets/css"
  },
```

```bash
npm install sass
```
</pre>

et enfin de nouveau dans le terminal :

<pre>

```bash
npm run build
</pre>

---
## Syntaxe SCSS

Pour le scss, l'extension .css ne suffit pas, il faut l'extension .scss .

De plus le nom du fichier doit être précédé d'un underscore (_) dans le cas où ils serait un fichier à importer dans d'autres (comme par exemple le fichier _Variables.scss sur la photo de la prochaine partie) 

La syntaxe des noms de classe doit correspondre à cette exemple : 


>div class=part1

>div class=part1__bloc1 /div

>div class=part1__bloc2 /div

>/div

et le scss doit ressembler à l'image ci dessous, avec les esperluettes correspondant à ce qui à déjà était cité dans le bloc, permettant de rendre le code plus lisible grâce à un effet cascade.

![alt text](image-3.png)

---
## Les variables

Les variables fonctionnent comme dans n'importe quel language, c'est à dire qu'elles permettent de définir une couleur ou une valeur pour être sûr de garder la même DA partout sur le site

Les variables s'écrivent comme ceci :

![alt text](image-2.png)

et s'utilisent comme cela :

<pre>
'''scss
background-color: $background
</pre>
---
## Mixins

Les mixins sont le raccourci des media queries, elles s'écrivent de la sorte dans un fichier _mixins.scss : 

<pre>
```scss
@mixin lg {
  @media screen and (max-width: 1300px) {
    @content;
  }
}
</pre>

et s'utilisent dans un fichier de la sorte :

<pre>
```scss
@include lg() {
     contenu du media;
    }
</pre>
---
## Fonctions

Les fonctions fonctionnent comme dans tout les languages et permettent de garder une ligne directrice sur le design

```scss
@function rem($px) {
  @return $px / 16px * 1rem;
}
```

quand la fonction est appellée, cette dernière va renvoyer une valeur (ici une taille) 

---
## Collections

### List
Les list servent à définir un panel de valeurs, la déclaration se fait comme ceci :

```scss
$tailles: 8px, 16px, 24px, 32px;
```

et l'accès comme cela :

```scss
$premiere: nth($tailles, 1);
```

On appelle d'abord la variable, en l'occurence $tailles, puis l'index de la valeur qu'on souhaite, ici 1 donc 8px;


il y a également la possibilité de connaitre la longueur d'une liste :

```scss
$longueur: length($tailles);
```

ici $longueur serait donc égale à 4.

### Map
Les maps servent à définir un panel de valeurs, la déclaration se fait comme ceci :

```scss
$couleurs: (
  'primaire': #3498db,
  'secondaire': #2ecc71,
  'danger': #e74c3c,
);
```

et l'accès comme cela :

```scss
$c: map-get($couleurs, 'primaire');
```

on appelle d'abord la variable, en l'occurence $couleurs, puis la valeur souhaitée, ici 'primaire' ;

---
## Boucles

### @for

La boucle @for fonctionne comme le for en Python, on y définit une variable (i) qui ira d'une valeur jusqu'à une autre (ici 1 à 4) pour modifier le scss à chaque boucle (ici la largeur de la colonne correspondante, définie à 25% de la page, sera multipliée par i ) :

```scss
@for $i from 1 through 4 {
  .col-#{$i} {
    width: 25% * $i;
  }
}
```


### @each

le @each peut être utilisé dans 2 cas de figure, le premier, sur une liste, va permettre en quelques lignes d'affilier des valeurs à plusieurs éléments :

```scss
$couleurs: rouge, bleu, vert;

@each $couleur in $couleurs {
  .texte-#{$couleur} {
    color: $couleur;
  }
}
```
Dans le cas de figure ci-dessus, la boucle parcourt la liste et affilie chaques couleurs à la class correspondante.


le second cas de figure est pour les maps :

```scss
$icones: (
  'home': '🏠',
  'user': '👤',
);

@each $nom, $icone in $icones {
  .icon-#{$nom}::before {
    content: $icone;
  }
}
```
Dans ce cas de figure, la boucle va affilié la bonne icone à chaque class contenant les noms 'home' ou 'user'


### @while

tant que la condition est égale à true, la boucle recommence, comme dans n'importe quel language

---
## Multi-fichiers

### @use

@use charge des feuilles externes

```scss
@use "../modules/part1";
@use "../modules/part2";
```

ici, @use charge les fichiers des part1 et part2 vu plus tôt et permet d'afficher ces 2 blocs mais @use sert aussi pour importer des fichiers de variables, les mixins, etc.

### @forward

@forward rend disponible les fichiers, pour permettre de regrouper plusieurs fichiers en un seul et ne pas avoir à importer des gros groupes sur plusieurs lignes

![alt text](image-4.png)

ici, @forward importe les fichiers variables et mixins pour permettre de n'importer en dehors, que index.scss au lieu des deux fichiers (utile pour des gros projets) 

---
## Architecture 7-1

L'architecture 7-1 correspond au fichiers utilisés dans le projet, il y en a 4:
![alt text](image-10.png)

- abstract, qui contient les mixins et les variables
![alt text](image-6.png)

- base, qui contient les valeurs de base du projet (comme le body)
![alt text](image-5.png)

- modules, qui contient chaque partie d'une page    
![alt text](image-7.png)

- pages, qui contient chaque page du projet, chaque page réunissant les modules
abstract base modules pages  
![alt text](image-8.png)