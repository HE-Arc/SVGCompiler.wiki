---
documentclass: "report"
papersize: "a4"
title: "Rapport - SVGCompiler - Projet Compilateur"
institute: "Haute École Arc"
author: "Sergiy Goloviatinski / Raphaël Margueron, inf3dlm-b"
date: "Haute École Arc, le 13 janvier 2019"
geometry: margin=2cm
linestretch: 1.0
output: pdf_document
toc: toc
---

# Introduction

Le but de notre projet a été de développer un compilateur qui permet de générer des images vectorielles SVG à partir d'un code source inventé par nos soins semblable au PHP.

Grâce aux structures de contrôle de notre langage et l'utilisation de variables pour les attributs des formes, il est possible de générer des documents SVG complexes avec beaucoup d'éléments en peu de lignes de code.

Pour coder notre compilateur nous avons utilisé le langage Python, avec le module PLY et classe AST fourni dans le cours.

# Description de notre langage

## Fin d'instruction

Pour chaque fin d'instruction nous avons ajouté le caractère point-virgule pour avoir la possibilité de mettre deux instructions sur la même ligne.
```
    instruction;
    instruction1; instruction2;
```

## Caractères ignorés

Étant donné que nous n'utilisons pas le retour de chariot ni le saut de ligne pour différencier les instructions (comme fait python par exemple), nous avons donc pu les ignorer. Les espaces sont aussi ignorés étant donné qu'ils sont le caractère qui sépare chaque lexème.

### Commentaires

Les commentaires font également partie des caractères ignorés. Si un double slash est détecté le contenu jusqu'à la fin de la ligne sera ignoré.

```c
// comment
instruction;
instruciton_execute; // comment2
// comment3 instruction_ignored;
```

## Variables

Pour les variables nous avons différencié deux types d'instructions: leur déclaration et leur affectation, mais les deux en même temps est possible (p. ex `integer $i=0;`).

### Nom des variables

Nous avons choisi pour plus facilement différencier les variables des autres constantes d'ajouter un dollar (`$`) qui doit être préfixé pour chaque nom de variable.

Le nom d'une variable n'a le droit de contenir que des caractères alphanumériques.

### Déclaration Boolean / Integer / Shape

Il est possible de déclarer une variable de type boolean en précisant le type de la variable suivi de son nom. Pour le type entier et le type shape, ils sont déclarés selon le même principe.

```c
//{type de variable} {nom de variable};
boolean $foo_bool;
integer $foo_int;
shape $foo_shape;
```

### Affectation

Il est possible d'affecter ces variables. Avec l'opérateur d'affectation _égal_ (`=`). Les variables doivent évidement être déclarés au préalable.

**A noter que les affectations de variable se font par références.**

```c
// en reprenant les affectations ci-dessus
$foo_bool = true;
$foo_int = 10;
// ici uniquement le premier signe égal est considérer comme une affectation de variable
$foo_shape = [rectangle: width=10, height=20, positionX=10 positionY=10, color=#FF00FF];
```

### Constantes

Nous pouvons utilisé trois types de constantes. Les nombres entiers, les booléens (`true`/`false`), les couleurs par nom et les couleurs par code hexadécimal.

Pour les constantes, ils sont automatiquement convertis en types python lors de l'analyse lexicale.

Les couleurs détectés et leur code correspondant sont les suivants :

-   red : #ff0000;
-   green : #00ff00;
-   blue : #0000ff;
-   yellow : #ffff00;
-   black : #000000;
-   white : #ffffff;

Et pour les boolean :

-   true : True (true python)
-   false : False (false python)

## Shapes

Pour déclarer une forme il suffit de mettre sa déclaration entre crochets (`[ ]`).
Le premier mot désigne le type de forme parmi :

-   cercle : circle
-   triangle : triangle
-   rectangle : rectangle

Suivi du caractère deux-points (:) suivi d'une liste d'attributs.

    //[shapetype: attributs]
    [circle: radius=10, positionX=10, positionY=10, color=red];
    [triangle: width=10, height=20, positionX=10, positionY=10, color=blue];
    [rectangle: width=10, height=20, positionX=10, positionY=10, color=#FF00FF];

Si des attributs ne sont pas précisés les valeurs suivantes seront utilisés :

-   positionX=0
-   positionY=0
-   color=black
-   radius=1 (utile uniquement pour le cercle)
-   width=1 (utile uniquement pour le triangle et le rectangle)
-   height=1 (utile uniquement pour le triangle et le rectangle)

Une fois la forme crée si un attribut a été affecté à un nom de variable. La shape peut être change en modifant la valeur de cette variable. (Passage de toutes les variables par références.)

### Shorthand

Nous avons également développé la possibilité d'utiliser un shorthand, pour la déclaration et affectation en une ligne.

    boolean $my_bool = true;
    integer $your_int = 42;
    shape $their_circle = [circle: radius=10, positionX=3, positionY=4, color=red];

## Draw

Pour dessiner une forme dans l'image courante, il est possible d'utiliser l'opérateur _@_ suivi d'une forme.

    @ $shape;
    @ [circle: radius=10, positionX=10, positionY=10, color=red];

## Opérations

Nous avons séparé les deux types d'opération pour notre compilatuer, les opérations unaires et binaires. Cela pour un contrôle pour poussé de notre gestion d'erreurs.

### Opérations unaires

Les opérations unaires, comme leur nom l'indique prennent une opérande. Nous en avons deux :

- Opposition de boolean, applique le *not* Python
```c
!false     // equivalent à true
!(!false) // equivalent à false
```
- Opposition d'entier, applique le *-* Python
```c
-42    // equivalent à -42
-(-42) // equivalent à 42
```

### Opération binaires

Nous avons 3 set d'opérations binaires : Entier/Entier vers Entier, Entier/Entier vers Boolean et Boolean/Boolean vers Boolean.

|Nom de l'opération|Opération SVG Compiler|Opération Python|Type opérande 1| Type opérande 2| Type de sortie|
|--|:--:|:--:|--|--|--|
|Addition|+|+|integer|integer|integer|
|Soustraction|-|-|integer|integer|integer|
|Multiplication|*|*|integer|integer|integer|
|Division|/|//|integer|integer|integer|
|Modulo|%|%|integer|integer|integer|
|Aléatoire|~|random.randomint|integer|integer|integer|
|||||||
|Plus grand que|>|>|integer|integer|boolean|
|Plus petit que|<|<|integer|integer|boolean|
|||||||
|Egalitée|==|==|integer ou boolean|même que opérande 1|boolean|
|Non egalitée|!=|!=|integer ou boolean|même que opérande 1|boolean|
|||||||
|Et logique|&&|and|boolean|boolean|boolean|
|Ou logique|\|\||or|boolean|boolean|boolean|

## Structures de contrôle

Afin de pouvoir générer beaucoup d'images avec peu d'instructions nous avons implémenté le *if* et le *while*.

### If

    if (cond)
    {
    	//block if
    }
    else
    {
        //block else
    }

### While

    //init var for cond
    while (cond)
    {
    	//content
    	//change var in cond ?
    }


# Analyse Lexicale

L'analyse lexicale nous permet d'identifier tous les lexèmes qui nous serrons nécessaire à création de l'arbre syntaxique, cette partie se fait dans le fichier `lexemes.py`.

Pour l'analyse lexicale nous avons discerné quatre types de lexèmes : les mots réservés (Keyword), les symboles du langage, les noms de variables et les constantes.

Les mots réservés sont sous la forme d'un tuple qui sont détecté avec la règle KEYWORD et pour chacun de ces mots

Les symboles du langage sont sous la forme d'une simple expression régulière. Ils correspondent aux opérateurs (unaire ou binaire), affectations, séparateur etc...

Les nom des variables sont tous les mots alphanumérique préfixé d'un dollar ($), cela nous permet de les différencier des mot réservés.

Les chaîne de caractère de constantes numériques sont converti en entier avec une fonction de lex.

Nous utilisons également une fonction de lex pour compter les numéros de ligne, (utilisé lors de l'affichage d'erreurs)

A la sortie de cette étape, s'il n'y a pas eu d'erreurs dans le code nous disposons de lexèmes




# Analyse syntaxique

L'analyse syntaxique s'assure que les lexemes sont mis dans le bon ordre et respectent une certaine structure, cette partie se fait dans le fichier `parser_.py`  à noter l'underscore dans le nom du fichier. Cela est du à un bug lors de l'import Python avec le nom _parser.py_..

Pour passer l'analyse syntaxique chaque portion de code code doit entrer au moins dans une des règles définies dans `parser_.py`.

Quelques exemples de syntaxe non valide:

- Pas de point virgule à la fin d'une instruction

- Pas de virgule entre attributs d'une shape

Chaque noeud de l'arbre syntaxique est décrit dans le fichier _./nodes.py_

A la sortie de cette étape, s'il n'y a pas eu d'erreurs dans le code nous disposons d'un arbre syntaxique abstrait

## Génération de l'arbre (AST)

Quand nous créons un noeud pour l'arbre nous lui passons ses enfants. Ceci va nous permettre de s'assurer du sens.

## Vérification du sens

Il nous est possible de vérifier si les enfants passés au constructeur de chaque noeud ont un sens à avoir ce parent. Si le parant ne devrait pas contenir ces enfants, une erreur de compilation est signalé à l'utilisateur et le programme de compilation s'arrête.

# Analyse sémantique

L'analyse sémantique permet de s'assurer que les instructions ont un sens, cette partie se fait dans le fichier `nodes.py` lors de la construction des noeuds de l'AST.

Tous les cas d'erreurs sémantique qu'on gère sont répertoriés dans le fichier `exemples/errors.phvg`

Règles sémantiques qu'on vérifie et exceptions associés:

- `UndeclaredVariableException` : quand on essaye d'affecter une valeur à une variable non déclarée auparavant

- `InvalidTypeException` : 


    - quand on essaye d'affecter un autre type que le type déclaré d'une variable

    - si on essaye d'appeler l'instruction de dessin sur une variable d'un type autre que `shape`

    - si on essaye d'affecter un attribut à une shape dont le type attendu est différent

- `InvalidOperandeException` : 

    - quand on essaye d'appliquer une opérande binaire sur deux types différents

    - quand on essaye d'appliquer une opérande unaire sur un autre type que celui prévu

- `NotBooleanException` : quand le résultat d'une expression de condition dans un if/while n'est pas un booléen

A la sortie de cette étape, s'il n'y a pas eu d'erreurs dans le code nous avons un arbre syntaxique abstrait cousu


# Partie Arrière (synthèse)

Le langage objet est SVG (un document entier est généré).

Dans cette partie nous nous chargeons de générer le code SVG.

Le code source de cette partie est présent dans le fichier _./synthese.py_.

Nous n'effectuons pas :

-   Optimisation de l’AST, car nous n'avons pas les compétences nécessaires ni le temps à disposition pour faire ce genre d'opération
-   Optimisation du code généré, car il n'y a pas d'optimisation facile à faire avec le format SVG, vu que c'est un code qui sert à décrire un type de documents

## Parcours de l'arbre

Nous parcourons l'arbre de manière itérative, en fonction du type du noeud on effectue un traitement python pour pouvoir générer une liste de formes.

## Balises utilisés

Pour les cercles la balise _circle_ est utilisée

Pour les rectangles la balise _rect_ est utilisée

Pour les triangles nous utilisons la balise _polygon_, ce seront uniquement des triangles isocèles qui pointent vers le haut.

## Exemple de code généré

Voici un exemple de formes générées.

```html
<svg xmlns="http://www.w3.org/2000/svg">
    <circle cx="30" cy="30" r="10" fill="#ff0000" />
    <rect width="10" height="10" x="30" y="30" fill="#00ff00" />
    <polygon points="15 20, 20 20, 17.5 15" fill="#0000ff"/>
</svg>
```

# Analyse d'exemples

## Exemples fonctionnels

Voir fichier `exemples/all_instructions.phvg`

On y montre les possibilités offertes par notre langage et 3 exemples de documents pouvant être généré.

## Exemples non-fonctionnels

Voir fichier `exemples/errors.phvg`

On y montre les erreurs qui ne passent pas l'analyse sémantique, essayer de compiler ce fichier affiche une exception pour chaque erreur et la ligne du fichier source où se trouve l'erreur.

# Problèmes rencontrés
Nous avons eu pas mal de difficultés le fait d'ignorer plusieurs expressions régulières différentes, ce post sur StackOverflow nous a bien aidé : [https://stackoverflow.com/a/29595453/9263555](https://stackoverflow.com/a/29595453/9263555)

# Amélioration possibles

Comme amélioration possible on pourrait implémenter les raccourcis du style "`$x_=y;`" (avec "`_`" remplacé par n'importe quel opérateur binaire comme p. ex "`+`"), pour cela on devrait ajouter un lexeme par opérateur binaire (`+=`, `-=` etc.) et une règle dans le parseur par opérateur. Ensuite on pourrait réutiliser les nodes déjà existants dans notre AST.

Des formes SVG supplémentaires peuvent aussi être facilement ajoutés pour être pris en compte par notre compilateur.

De plus, deux structures seraient facilement ajoutable en modifiant uniquement le parseur pour représenter les noeuds actuels de l'AST.

## Else If

Il serait assez facile d'ajouter le _else if_, car avec notre structure actuelle. Il suffirai de considérer le _else if_ comme un _if_ qui serait situé dans le _else_ de la première condition.

Et effectuer ceci de manière récursive, permettrais d'avoir plusieurs else if à la suite.

```c
//Detecté comme ceci
if(cond1)
{
    //instruction1
}
else if(cond2)
{
    //instruction2
}
else if(cond3)
{
    //instruction3
}
else
{
    //instruction4
}
```

```c
// Représenté dans l'arbre comme ceci
if(cond1)
{
    //instruction1
}
else
{
    if(cond2)
    {
        //instruction2
    }
    else
    {
       if(cond3)
       {
           //instruction3
       }
       else
       {
           //instruction4
       }
    }
}
```

## For

Pour la boucle _for_ il suffirai de considérer la première partie comme étant l'instruction d'initialisation donc avant d'entrer dans la boucle. La seconde partie étant la condition d'arrêt et la dernière l'instruction à effectuer à la fin de chaque boucle.

```c
for(integer $i = 0; i < 10; $i = $i + 1)
{
    //instruction1
}
```

```c
{ // la création d'un bloc spécial comme pour le shorthand déclaration-affectation sera nécessaire.
    integer $i = 0;
    while($i < 10)
    {
        //instruction1
        $i = $i + 1;
    }
}
```

# Conclusion

Nous sommes parvenus à implémenter toutes les fonctionnalités importantes qu'on avait prévu au début du projet, et si on avait plus de temps à disposition on aurait pu facilement implémenter les fonctionnalités décrites dans le chapitre "Améliorations possibles".

Ce projet nous a permis d'apprendre et comprendre par la pratique les différents éléments vu en cours.

De plus, ce projet nous a sensibilisé aux difficultés que représente la conception et implémentation d'un compilateur et on se rends maintenant compte à quel point cette tâche n'est pas triviale.