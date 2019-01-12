---
documentclass: "report"
papersize: "a4"
title: "Rapport - SVGCompiler - Projet Compilateur"
institute: "Haute École Arc"
author: "Sergiy Goloviatinski / Raphaël Margueron"
date: "Haute École Arc, le 13 janvier 2019"
geometry: margin=2cm
linestretch: 1.0
output: pdf_document
toc: toc
---

# Introduction
Le but de notre projet a été de développer un compilateur qui permet de générer des images vectorielles SVG à partir d'un code source semblable au PHP.

Pour cela nous avons utilisé le langage Python. Avec le module PLY.


# Analyse Lexicale - Langage source: personnalisé



# Analyse Semantique

Pour l'analyse lexicale nous avons discerné quatre types de lexèmes : les mots réservés (Keyword), les symboles du langage, les noms de variables et les nombres.

## Fin d'instruction

Pour chaque fin d'instruction nous avons ajouté le caractère point-virgule pour pouvoir avoir la possibilité de mettre deux instructions sur la même ligne.

```
instruction;
instruction1; instruction2;
```

## Caractères ignorés

Etant donné que nous n'utilisons pas le retour de chariot ni le saut de ligne pour différencier les instructions (comme fait python par exemple), nous avons donc pu les ignorés. Les espaces sont aussi ignoré étant donnée qu'ils sont le caractère qui séppare chaques lexèmes.


### Commentaires

Les commentaires font également partie des caractères ignorés. Si un double slash est détecté le contenu jusque à la fin de la ligne sera ignoré.

```c
// comment
instruction;
instruciton_execute; // comment2
// comment3 instruction_ignored;
```

## Variables

Pour les variables nous avons différencier deux types d'instructions. Leur déclaration et leur affectation.

### Nom des variables

Nous avons choisi pour plus facilement différencier les variables des autres constantes d'ajouter un dollar ($) qui doit être préfixé pour chaque nom  de varriables.


### Déclaration Boolean / Entier / Shape

Il est possible de déclarer une variable de type boolean en précisant le type de la variable suivi de son nom. Pour le type entier et le type shape, ils sont déclarés selon le même principe.

```c
//{type de variable} {nom de variable};
boolean $foo_bool;
integer $foo_int;
shape $foo_shape;
```

### Affectation

Il est possible d'affecter ces variables. Avec l'opérateur d'affectation *égal* (=). Les variables doivent évidement être déclaré au préalable.

```c
// en reprenant les affectations ci-dessus
$foo_bool = true;
$foo_int = 10;
$foo_shape = [rectangle: width=10, height=20, positionX=10 positionY=10, color=#FF00FF;];
```

### Constantes

Nous pouvons utilisé trois types de contantes. Les nombre entier, les boolean (true/false), les couleurs par nom et les couleurs par code hexadécimale.

Pour les nombres il sont automatiquement converti en entier python lors de l'analyse lexicale. Les couleur par code hexadécimale sont détecté dans l'analyse lexicale mais gardé tel quel. Mais pour les couleurs par nom et les booleans, dans l'analyse sementique nous avons fait une règle par couleur/bool.

Les couleurs détecté et leur code correspondant sont les suivantes :
- red : #ff0000;
- green : #00ff00;
- blue : #0000ff;
- yellow : #ffff00;
- black : #000000;
- white : #ffffff;

Et pous les boolean :
- true : True (true python)
- false : False (false python)

## Shapes

Pour déclarer une forme il suffi de mettre sa déclaration entre crochets ([/]).
Le premier mot designe le type de forme parmis :
- cercle : circle
- triangle : triangle
- rectrangle : retangle
Suivit du caractère deux-points (:) suivit d'une liste d'attributs.

```
//[{shapetype}: attributs]
[circle: radius=10, positionX=10 positionY=10, color=red;]
[triangle: width=10, height=20, positionX=10 positionY=10, color=blue;]
[rectangle: width=10, height=20, positionX=10 positionY=10, color=#FF00FF;]
```

Si des attributs ne sont pas précisé les suivants seront utilisés :

- positionX=0
- positionY=0
- color=black
- radius=1 (utile uniquement pour le cercle)
- width=1 (utile uniquement pour le triangle et le rectangle)
- height=1 (utile uniquement pour le triangle et le rectangle)


### Shorthand

Nous avons également développer la possibilité d'utiliser un shorthand, pour la déclaration et affectation en une ligne.

```
boolean $my_bool = true;
integer $your_int = 42;
shape $their_circle = [circle: radius=10, positionX=3, positionY=4, color=red];
```

## Draw

Pour dessiner une forme dans l'image courante, il est possible d'utiliser l'opérateur *@* suivit d'une forme.

```
@ $shape
@ [circle: radius=10, positionX=10 positionY=10, color=red;]
```

## Structures

Afin de pouvoir générer des images avec des critères plus poussé nous avons implémenté le *if* et la *while*

### If
```
if (cond)
{
	content;
}
else
{
    content3;
}
```

### While
```
init;
while (cond)
{
	content;
	incr;
}
```

# Analyse Syntaxique

## Génération de l'arbre (AST)

Quand nous créeons un noeud pour l'arbre nous lui passons ces enfants. Ceci va nous permettre de s'assurer du sens.

## Vérification du sens

Il nous possible de vérifier si les enfants passé au constructeur de chaque ont un sens à avoir ce parent.



# Partie Arriere - Langage objet: SVG (un document entier est généré)

Dans cette partie nous nous chargeons de généré le code SVG.

Le code source de cette partie est présent dans le fichier *synthese*.

Nous n'effectuons pas :
- Optimisation de l’AST, car nous n'avons pas le compétence nécessaire ni le temps à disposition pour faire ce genre d'opération
- Optimisation du code généré, car il n'y a pas d'optimisation facile à faire avec le format SVG

## Parcours de l'arbre
<!-- todo -->


## Balises utilisé
Pour les cercles la balise *circle* est utilisé.

Pour les rectangles la balise *rect* est utilisé

Pour les triangles nous utilisons la balise *polygon*, se seront uniquement des triangles isocele qui pointe vers le haut.

## Exemple de code généré
Voici un exemple de formes générée.
```html
<svg xmlns="http://www.w3.org/2000/svg">
    <circle cx="30" cy="30" r="10" fill="#ff0000" />
    <rect width="10" height="10" x="30" y="30" fill="#00ff00" />
    <polygon points="15 20, 20 20, 17.5 15" fill="#0000ff"/>
</svg>
```

# Analyse d'exemples
## Exemples fonctionnels
## Exemples non-fonctionnels


# Problèmes rencontré
Nous avons eu pas mal de difficulté avec
[](https://stackoverflow.com/a/29595453/9263555)

# Amélioration possibles

# Conclusion
