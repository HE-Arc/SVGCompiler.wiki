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

## Caractères ignorés


## Line break
```
instruction;
```

## Mot réservés
Les mots réservés sont tous les

## Variables

### Type entier
- boolean
- integer
- shape
```
boolean $my_bool = true;
integer $your_int = 42;
shape $their_circle = [circle: radius=10, positionX=3, positionY=4, color=red];
```

### Type Boolean

### Nom des variables


### Constantes
Nous utilisé une règle simple qui permet d’identifié tous les nombres entiers, pour simplifier le traitement en python, nous avons casté la valeur

## Shapes
```
[circle: radius=10, positionX=10 positionY=10, color=red;]
[triangle: width=10, height=20, positionX=10 positionY=10, color=blue;]
[rectangle: width=10, height=20, positionX=10 positionY=10, color=#FF00FF;]
```
- Implicit positionX : 0
- Implicit positionY : 0
- Implicit color : black
- Implicit radius : 1
- Implicit width : 1
- Implicit height : 1

## Draw
```
@ $shape
@ [circle: radius=10, positionX=10 positionY=10, color=red;]
```

## Structures
### If
```
if (cond)
{
	content;
}
elseif (cond2)
{
    content2;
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

## Comments
```
// comment
```

# Analyse Syntaxique

## Génération de l'arbre (AST)

## Vérification du sens

### Création des noeuds

### Vérification sémantique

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