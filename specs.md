# Line break
```
instruction;
```

# Shapes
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

# Sementic

## Type de variables
- boolean
- integer
- string
- shape
```
boolean $my_bool = true;
integer $your_int = 42;
string $our_string = "asdasdaa";
shape $their_circle = [circle: radius=10, positionX=3, positionY=4, color=red];
```

# Draw
```
@ $shape
@ [circle: radius=10, positionX=10 positionY=10, color=red;]
```

# Structures
## If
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

## While
```
init;
while (cond)
{
	content;
	incr;
}
```

## For
```
for (init; cond; incr)
{
	content;
}
```

# Comments
```
// comment
```

# Morphing animation (if we have time)
```
$shape1 = 10 ms => $shape2
```
