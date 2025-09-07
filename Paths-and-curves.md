<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/icone-travaux.png?raw=true"></br>
</div>

Les chemins et autres éléments de type courbe ne sont pas des éléments affichables mais servent de guide pour dessiner d'autres formes (comme des extrusions, des révolutions ou des tuyaux...).

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/Path/path-curve-01.jpg?raw=true"></br>
</div>

<br/>
La plupart des éléments 2D héritent de l'objet Path et peuvent donc aussi servir de guide pour dessiner des éléments 3D (comme le cercle, l'ellipse ou le carré...).<br/><br/>

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/Path/path-curve-02.jpg?raw=true"></br>
</div>

## Table of Contents

1. [Line](#line)
2. [Polyline](#polyline)
3. [Path](#path)

## Line

L'objet <i>Line</i> prend 2 paramètres à sa création : le point de départ et le point d'arrivé.<br/>
C'est points peuvent aussi bien être des points 2D que des points 3D. Si vous entrez des points 2D, la ligne sera dessinée dans le plan xy.<br/>

```javascript
var line = new Line([-1.0, -1.0, 0.0], [1.0, 1.0, 1.0]);

var profile = new Circle(0.1);

var pipe = new PipeFromCurve(line, profile);

Doc.add(pipe);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/Path/path-curve-03.png?raw=true"></br>
</div>

## Polyline

L'objet <i>Polyline</i> prend un seul paramètre à sa création : une liste de points.<br/>
Le polyline dessine des lignes droites entre chaque points passé en paramètre.<br/>
Les points peuvent aussi bien être des points 2D que des points 3D. Si vous entrez des points 2D, la figure sera dessinée dans le plan xy.<br/>

```javascript
var polyline = new Polyline([[-1.0, -1.0, 0.5], [1.0, -1.0, 1.0], [0.0, 1.0, 1.5], [-1.0, -1.0, 2.0]]);

var profile = new Circle(0.1);

var pipe = new PipeFromCurve(polyline, profile);

Doc.add(pipe);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/Path/path-curve-04.png?raw=true"></br>
</div>

## Path

L'objet <i>Path</i> est une courbe composite qui peut comporter une suite de ligne droite, d'arc d'ellipse et de courbes de Bézier.<br/>
Il prend un seul paramètre : la liste de portions du chemin qui sont nommées "commandes".<br/>
Ces commandes peuvent être écrites sous 2 formes : sous forme de tableaux ou sous forme de fonctions.<br/>

```javascript
var path = new Path([]);
path.moveTo([0.0, 0.0, 0.0]);
path.lineTo([0.5, 0.5, 1.0]);
path.bezierQ([-1.0, 1.0, 2.5], [1.0, -1.2, 5.0]);
path.bezierQ([1.5, -0.5, 6.0], [1.5, 0.0, 8.0]);

var profile = new Circle(0.1);

var pipe = new PipeFromCurve(path, profile);

Doc.add(pipe);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/Path/path-curve-05.png?raw=true"></br>
</div>

<br/>
Sous la forme tableau, le premier élément indique le type de commande.<br/><br/>

```javascript
var path = new Path([['M', [0.0, 0.0, 0.0]], 
                     ['L', [0.5, 0.5, 1.0]], 
                     ['Q', [-1.0, 1.0, 2.5], [1.0, -1.2, 5.0]], 
                     ['Q', [1.5, -0.5, 6.0], [1.5, 0.0, 8.0]]]);

var profile = new Circle(0.1);

var pipe = new PipeFromCurve(path, profile);

Doc.add(pipe);

```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/Path/path-curve-06.png?raw=true"></br>
</div>

### Move to

La commande move to sert à renseigner le point de départ d'un chemin. La première commande du chemin doit toujours être un "move to".<br/>
La commande move to prend un seul paramètre : le point de départ du chemin.<br/>

```javascript
var path = new Path([]);
path.moveTo([-0.5, -0.75, 0.0]);
```
```javascript
var path = new Path([['M', [-0.5, -0.75, 0.0]]]);
```

### Line to

La commande line to sert à tracer une ligne droite entre le point d'arrivée de la commande précédente et le point d'arrivée renseigné avec cette commande. Elle prend un seul paramètre : le point d'arrivée.<br/>

```javascript
var path = new Path([]);
path.moveTo([-0.5, -0.75, 0.0]);
path.lineTo([0.5, 0.75, 2.0]);

var profile = new Circle(0.1);

var pipe = new PipeFromCurve(path, profile);

Doc.add(pipe);
```
```javascript
var path = new Path([['M', [-0.5, -0.75, 0.0]], 
                     ['L', [0.5, 0.75, 2.0]]]);

var profile = new Circle(0.1);

var pipe = new PipeFromCurve(path, profile);

Doc.add(pipe);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/Path/path-curve-07.png?raw=true"></br>
</div>

### Quadratic Bézier curve

La commande courbe de Bézier quadratique prend 2 paramètres : le point de contrôle qui agit sur la courbure et le point d'arrivée. Le point de départ est le point d'arrivée de la commande précédente.<br/>

```javascript
var path = new Path([]);
path.moveTo([-0.5, -0.75, 0.0]);
path.bezierQ([1.0, -1.0, 1.0], [0.5, 0.75, 2.0]);

var profile = new Circle(0.1);

var pipe = new PipeFromCurve(path, profile);

Doc.add(pipe);
```
```javascript
var path = new Path([['M', [-0.5, -0.75, 0.0]], 
                     ['Q', [1.0, -1.0, 1.0], [0.5, 0.75, 2.0]]]);

var profile = new Circle(0.1);

var pipe = new PipeFromCurve(path, profile);

Doc.add(pipe);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/Path/path-curve-08.png?raw=true"></br>
</div>

### Cubic Bézier curve

La commande courbe de Bézier cubique prend 3 paramètres : les 2 points de contrôle qui agissent sur la courbure et le point d'arrivée. Le point de départ est le point d'arrivée de la commande précédente.<br/>

```javascript
var path = new Path([]);
path.moveTo([-0.5, -0.75, 0.0]);
path.bezierC([1.0, -1.0, 0.75], [-1.0, 1.0, 1.25], [0.5, 0.75, 2.0]);

var profile = new Circle(0.1);

var pipe = new PipeFromCurve(path, profile);

Doc.add(pipe);
```
```javascript
var path = new Path([['M', [-0.5, -0.75, 0.0]], 
                     ['C', [1.0, -1.0, 0.75], [-1.0, 1.0, 1.25], [0.5, 0.75, 2.0]]]);

var profile = new Circle(0.1);

var pipe = new PipeFromCurve(path, profile);

Doc.add(pipe);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/Path/path-curve-09.png?raw=true"></br>
</div>

### Arc

L'arc est une portion d'ellipse. C'est le type de commande le plus complexe.<br/>
Il prend 5 paramètres : le premier est un tableau 2D qui renseigne le rayon en x et le rayon en y de l'ellipse, le second est un angle entrée en degrés qui renseigne le décale des axes de l'ellipse par rapport aux axes x et y, le troisième vaut 0 ou 1 et renseigne si on dessine la portion dont l'angle est inférieur à 180° (0) ou la portion dont l'angle est supérieur à 180°, le quatrième vaut 0 ou 1 et renseigne si on trace l'arc dans le sens anti-horaire (0) ou dans le sens horaire (1), et enfin, le cinquième paramètre est un point 2D ou 3D qui renseigne le point d'arrivé de l'arc.<br/>

<br/>
Exemple sans décalage des axes de l'ellipse, portion d'ellipse dont l'angle est inférieur à 180° et sens anti-horaire.<br/><br/>

```javascript
var path = new Path([]);
path.moveTo([-0.5, -0.75, 0.0]);
path.arc([2.0, 1.0], 0, 0, 0, [0.5, 0.75, 0.0]);

var profile = new Circle(0.1);

var pipe = new PipeFromCurve(path, profile);

Doc.add(pipe);
```
```javascript
var path = new Path([['M', [-0.5, -0.75, 0.0]], 
                     ['A', [2.0, 1.0], 0, 0, 0, [0.5, 0.75, 0.0]]]);

var profile = new Circle(0.1);

var pipe = new PipeFromCurve(path, profile);

Doc.add(pipe);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/Path/path-curve-10.png?raw=true"></br>
</div>

<br/>
Exemple avec décalage des axes de l'ellipse. Le paramètre 2 applique une rotation autour de l'axe z.<br/><br/>

```javascript
var path = new Path([]);
path.moveTo([-0.5, -0.75, 0.0]);
path.arc([2.0, 1.0], 20.0, 0, 0, [0.5, 0.75, 0.0]);

var profile = new Circle(0.1);

var pipe = new PipeFromCurve(path, profile);

Doc.add(pipe);
```
```javascript
var path = new Path([['M', [-0.5, -0.75, 0.0]], 
                     ['A', [2.0, 1.0], 20.0, 0, 0, [0.5, 0.75, 0.0]]]);

var profile = new Circle(0.1);

var pipe = new PipeFromCurve(path, profile);

Doc.add(pipe);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/Path/path-curve-11.png?raw=true"></br>
</div>

<!--<br/>
Le paramètre 2 peut aussi être un tableau à 2 nombres : le premier renseigne la rotation de l'ellipse autour de l'axe z, le second renseigne la rotation autour de l'axe constitué par le point de départ et le point d'arrivée.<br/><br/>

[Exemple]-->

<br/>
Exemple de portion dont l'angle est supérieur à 180°.<br/><br/>

```javascript
var path = new Path([]);
path.moveTo([-0.5, -0.75, 0.0]);
path.arc([2.0, 1.0], 0, 1, 0, [0.5, 0.75, 0.0]);

var profile = new Circle(0.1);

var pipe = new PipeFromCurve(path, profile);

Doc.add(pipe);
```
```javascript
var path = new Path([['M', [-0.5, -0.75, 0.0]], 
                     ['A', [2.0, 1.0], 0, 1, 0, [0.5, 0.75, 0.0]]]);

var profile = new Circle(0.1);

var pipe = new PipeFromCurve(path, profile);

Doc.add(pipe);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/Path/path-curve-12.png?raw=true"></br>
</div>

<br/>
Exemple de portion dessinée dans le sens horaire<br/><br/>

```javascript
var path = new Path([]);
path.moveTo([-0.5, -0.75, 0.0]);
path.arc([2.0, 1.0], 0, 0, 1, [0.5, 0.75, 0.0]);

var profile = new Circle(0.1);

var pipe = new PipeFromCurve(path, profile);

Doc.add(pipe);
```
```javascript
var path = new Path([['M', [-0.5, -0.75, 0.0]], 
                     ['A', [2.0, 1.0], 0, 0, 1, [0.5, 0.75, 0.0]]]);

var profile = new Circle(0.1);

var pipe = new PipeFromCurve(path, profile);

Doc.add(pipe);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/Path/path-curve-13.png?raw=true"></br>
</div>

### Close

Si le dernier point d'arrivé du chemin ne coïncide pas avec le point de départ entré avec la commande move to, vous pouvez le fermer avec la commande close qui tracera automatiquement une ligne droite entre les deux.<br/>

```javascript
var path = new Path([]);
path.moveTo([-0.5, -0.75, 0.0]);
path.bezierQ([1.0, -1.0, 1.0], [0.5, 0.75, 2.0]);
path.close();

var profile = new Circle(0.1);

var pipe = new PipeFromCurve(path, profile);

Doc.add(pipe);
```
```javascript
var path = new Path([['M', [-0.5, -0.75, 0.0]], 
                     ['Q', [1.0, -1.0, 1.0], [0.5, 0.75, 2.0]], 
                     ['Z']]);

var profile = new Circle(0.1);

var pipe = new PipeFromCurve(path, profile);

Doc.add(pipe);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/Path/path-curve-14.png?raw=true"></br>
</div>

### Symetry

La méthode symetry prend un seul paramètre : le plan par rapport auquel on crée la version symétrique de l'objet path.

```javascript
var path = new Path();
path.moveTo([0.0, 0.0, 0.0]);
path.bezierQ([-1.9, 1.0, 0.125], [-2.0, 0.0, 0.25]);
path.bezierQ([-0.2, -1.0, 0.125], [1.0, 0.0, -0.25]);

var symetricPath = path.symetry('yz');

var profile = new Circle(0.1);

var pipe1 = new PipeFromCurve(path, profile);
Doc.add(pipe1);

var pipe2 = new PipeFromCurve(symetricPath, profile);
Doc.add(pipe2);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/Path/path-curve-15.png?raw=true"></br>
</div>

### Reverse

Les paths ont un sens de tracé. Parfois le sens de tracé d'un objet path ne convient pas. Pour ne pas devoir le réécrire en sens inverse, l'objet path propose la méthode reverse.<br/>

```javascript
var path = new Path();
path.moveTo([0.0, 0.0, 0.0]);
path.bezierQ([-1.9, 1.0, 0.125], [-2.0, 0.0, 0.25]);
path.bezierQ([-0.2, -1.0, 0.125], [1.0, 0.0, -0.25]);

var reversePath = path.reverse();

var profile = new Circle(0.1);

var pipe = new PipeFromCurve(reversePath, profile);

Doc.add(pipe);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/Path/path-curve-16.png?raw=true"></br>
</div>

### Repeat

La méthode repeat permet de créer un motif répétitif. Le seul paramètre renseigne le nombre de fois que le motif est répété.

```javascript
var path = new Path();
path.moveTo([0.0, 0.0, 0.0]);
path.arc([1.0, 3.0], 0, 0, 0, [1.0, 0.0, 1.0]);
path.arc([1.0, 2.0], 0, 0, 1, [-1.0, 0.0, 2.0]);
path.arc([1.0, 2.0], 0, 0, 0, [2.0, 0.0, 3.0]);

var repeatPath = path.repeat(3);

var profile = new Circle(0.1);

var pipe = new PipeFromCurve(repeatPath, profile);
Doc.add(pipe);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/Path/path-curve-17.png?raw=true"></br>
</div>

### Concatenation

Vous pouvez concaténer plusieurs objets Path en passant une liste de path en paramètre à la création d'un nouvel objet Path.<br/>
Si le point d'arrivée du path précédent ne coïncide par avec le point de départ du path suivant, une ligne droite est créée entre les 2.

```javascript
var part1 = new Path([]);
part1.moveTo([0.066, 0.27, 0.0]);
part1.bezierC([-0.06, 0.06, 0.0], [0.13, -0.06, 0.0], [0.27, 0.09, 0.0]);

var part2 = new Path([]);
part2.moveTo([0.45, 0.134, 0.0]);
part2.bezierC([0.67, 0.016, 0.0], [0.8, 0.12, 0.0], [0.59, 0.35, 0.0]);

var part3 = new Path([]);
part3.moveTo([0.43, 0.51]);
part3.bezierC([0.37, 0.76, 0.0], [0.11, 0.71, 0.0], [0.15, 0.45, 0.0]);

var path = new Path([part1, part2, part3]);

var profile = new Circle(0.01);

var pipe = new PipeFromCurve(path, profile);
Doc.add(pipe);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/Path/path-curve-18.png?raw=true"></br>
</div>
