<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/icone-travaux.png?raw=true"></br>
</div>

## Table of Contents

1. [Create points manually](#create-points-manually)
2. [Sample points on curves](#sample-points-on-curves)
3. [Points patterns](#points-patterns)
3. 1. [Grid](#grid)
3. 2. [Fibonnacci](#fibonnacci)
3. 3. [Fibonacci Lattice](#fibonacci-lattice)

Les points ne sont pas des objets affichables mais sont utiles pour diverses opérations : tracer des polygones, tracer des courbes, dupliquer des objets...<br/>

Un point peut être décrit sous 2 formes : <br/>

Sous forme de tableau de nombres flottants pour simplement définir une position.<br/>
Ce tableau peut être de taille 2 (pour la 2D) ou de taille 3 (pour la 3D).<br/>

```javascript
var x = 1.0;
var y = 0.5;
var z = 2.0;

var point = [x, y, z];
```

Sous forme de dictionnaire.<br/>
Cette forme est généralement extraite des courbes avec la méthode "samplePointsWithProperties" et permet d'accompagner le point d'informations utiles pour l'alignement, le lissage ou encore le mapping de textures.<br/>

**point** : Position du point<br/>
**tangent** : Tangente à cette position<br/>
**normal** : Normale à cette position<br/>
**angle** : Angle formé avec le point précédent et le point suivant<br/>
**smooth** : Indique si on doit lisser les normales de l'objet que l'on génère<br/>
**t** : Position le long de la courbe dont le point est extrait.

```javascript
var point = {
    point: [0.0, 0.0, 0.0], 
    tangent: [1.0, 0.0, 0.0],
    normal: [0.0, 0.0, 1.0],
    angle: Math.PI,
    smooth: false,
    t: 0.5
};
```

## Create points manually

Vous pouvez créer vos listes de points manuellement dans des tableaux.<br/>

```javascript
var sphere = new Sphere(0.5);

var points = [[-1.0, -1.0, -1.0], [1.0, -1.0, -1.0], [1.0, 1.0, -1.0], [-1.0, 1.0, -1.0],
				[-1.0, -1.0, 1.0], [1.0, -1.0, 1.0], [1.0, 1.0, 1.0], [-1.0, 1.0, 1.0]];

var spheres = sphere.instancesToPoints(points);

Doc.add(spheres);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/Points/points-01.png?raw=true"></br>
</div>

## Sample points on curves

Vous pouvez générer une liste de points à partir d'une courbe.<br/>
La méthode samplePoints permet d'extraire des points sous la forme tableau.<br/>
La méthode samplePointsWithProperties permet d'extraire des points sous la forme dictionnaire.

### Array mode

La méthode samplePoints prend un seul paramètre. Il est facultatif. Il s'agit d'un entier.<br/>
Si vous le renseignez le nombre de points générés correspondra au nombre entré.<br/>
Si vous ne le renseignez pas, le nombre de points générés s'appuiera sur la valeur de Doc.resolution. Si la courbe est composée de n portions alors vous obtiendrez n*Doc.resolution points.<br/>

```javascript
var cone = new Cone(0.5, 1.0);

var circle = new Circle(5.0);

var points = circle.samplePoints(10);

var instances = cone.instancesToPoints(points);

Doc.add(instances);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/Points/points-02.png?raw=true"></br>
</div>

### Dictionary mode

La méthode samplePointsWithProperties prend un seul paramètre. Il est facultatif. Il s'agit d'un entier.<br/>
Si vous le renseignez le nombre de points générés correspondra au nombre entré.<br/>
Si vous ne le renseignez pas, le nombre de points générés s'appuiera sur la valeur de Doc.resolution. Si la courbe est composée de n portions alors vous obtiendrez n*Doc.resolution points.<br/>

```javascript
var cone = new Cone(0.5, 1.0);

var circle = new Circle(5.0);

var points = circle.samplePointsWithProperties(10);

var instances = cone.instancesToPoints(points, true);

Doc.add(instances);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/Points/points-03.png?raw=true"></br>
</div>

<!--
### Get one point

### Get one tangent

### Get one normal

### Get total length
-->

## Points patterns

Péguy 3D propose des objets qui génèrent des motifs de points. Ces objets peuvent être passés en paramètre à la méthode "instancesToPoints" des objets affichables et des collections.<br/>

### Grid

L'objet "GridPattern" prend 7 paramètres lors de sa création.<br/>
Les 3 premiers paramètres renseignent les dimensions de la grille.<br/>
Les paramètres 4 à 6 renseignent le nombre de points le de l'axe x, de l'axe y et de l'axe z.<br/>
Le dernier paramètre permet d'indiquer si les points doivent être positionnés en quinconce ou non.<br/>

```javascript
var sphere = new Sphere(0.25);

var pointsList = new GridPattern(10.0, 10.0, 10.0, 5, 5, 5, false);

var instances = sphere.instancesToPoints(pointsList);
Doc.add(instances);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/Points/points-04.png?raw=true"></br>
</div>

<br/>
Exemple de positionnement en quinconce.<br/><br/>

```javascript
var sphere = new Sphere(0.25);

var pointsList = new GridPattern(10.0, 10.0, 10.0, 5, 5, 5, true);

var instances = sphere.instancesToPoints(pointsList);
Doc.add(instances);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/Points/points-05.png?raw=true"></br>
</div>

<br/><br/>
La méthode "random" la composante aléatoire de la position des points. Elle prend un seul paramètre : l'amplitude de la composante aléatoire. Si elle vaut 0.0, il n'y aura pas de composante aléatoire dans la position des points. Plus cette valeur sera élevée plus la position des points sera aléatoire.<br/><br/>

```javascript
var sphere = new Sphere(0.25);

var pointsList = new GridPattern(10.0, 10.0, 10.0, 5, 5, 5, false);
pointsList.random(1.0);

var instances = sphere.instancesToPoints(pointsList);
Doc.add(instances);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/Points/points-06.png?raw=true"></br>
</div>

<br/>
La méthode "seed" permet de figer le schéma aléatoire pour pouvoir le reproduire à volonté. Elle prend un entier en paramètre. Elle doit être utilisée conjointement avec la méthode "random".<br/><br/>

```javascript
var sphere = new Sphere(0.25);

var pointsList = new GridPattern(10.0, 10.0, 10.0, 5, 5, 5, false);
pointsList.random(1.0);
pointsList.seed(35);

var instances = sphere.instancesToPoints(pointsList);
Doc.add(instances);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/Points/points-07.png?raw=true"></br>
</div>

<br/>
Si vous voulez générer une grille en 2D il suffit de mettre le nombre de points le long de l'un des axes à 1.<br/><br/>

```javascript
var sphere = new Sphere(0.25);

var pointsList = new GridPattern(10.0, 10.0, 10.0, 5, 5, 1, false);

var instances = sphere.instancesToPoints(pointsList);
Doc.add(instances);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/Points/points-08.png?raw=true"></br>
</div>

### Fibonnacci

L'objet "FibonacciPattern" permet de générer des points répartis sur la base d'une suite de Fibonacci.<br/>
Cet objet propose un mode 2D et un mode 3D.<br/>
Il prend 2 paramètres lors de sa création : <br/>
-Le ou les rayons du motif : s'il s'agit d'un tableau 3D, le motif sera réparti sur un ellipsoïde dont les rayons sont les valeur du tableau.<br/>
-Le nombre de points.<br/><br/>

**On 2D disc**

Si le paramètre rayon est un nombre flottant, le motif sera inscrit dans un cercle de rayon indiqué<br/><br/>

```javascript
var sphere = new Sphere(0.125);

var pointsList = new FibonacciPattern(5.0, 100);

var instances = sphere.instancesToPoints(pointsList);
Doc.add(instances);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/Points/points-09.png?raw=true"></br>
</div>

<br/>
Si le paramètre rayon est un tableau 2D, le motif sera inscrit dans une ellipse dont les rayons sont les valeur du tableau<br/><br/>

```javascript
var sphere = new Sphere(0.125);

var pointsList = new FibonacciPattern([5.0, 2.5], 100);

var instances = sphere.instancesToPoints(pointsList);
Doc.add(instances);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/Points/points-10.png?raw=true"></br>
</div>

<br/>
La méthode "random" la composante aléatoire de la position des points. Elle prend un seul paramètre : l'amplitude de la composante aléatoire. Si elle vaut 0.0, il n'y aura pas de composante aléatoire dans la position des points. Plus cette valeur sera élevée plus la position des points sera aléatoire.<br/><br/>

```javascript
var sphere = new Sphere(0.125);

var pointsList = new FibonacciPattern(5.0, 100);
pointsList.random(0.5);

var instances = sphere.instancesToPoints(pointsList);
Doc.add(instances);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/Points/points-11.png?raw=true"></br>
</div>

<br/>
La méthode "seed" permet de figer le schéma aléatoire pour pouvoir le reproduire à volonté. Elle prend un entier en paramètre. Elle doit être utilisée conjointement avec la méthode "random".<br/><br/>

```javascript
var sphere = new Sphere(0.125);

var pointsList = new FibonacciPattern(5.0, 100);
pointsList.random(0.5);
pointsList.seed(52);

var instances = sphere.instancesToPoints(pointsList);
Doc.add(instances);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/Points/points-12.png?raw=true"></br>
</div>

<br/>
Orienter les instances vers l'extérieur du cercle.<br/><br/>

```javascript
var cone = new Cone(0.125, 0.5);

var pointsList = new FibonacciPattern(5.0, 100);

var instances = cone.instancesToPoints(pointsList, true);
Doc.add(instances);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/Points/points-13.png?raw=true"></br>
</div><br/><br/>

**On 3D sphere**

Si le paramètre rayon est un tableau 3D, le motif sera réparti sur un ellipsoïde dont les rayons sont les valeur du tableau.<br/>
Si tous les nombres ont la même valeur, l'ellipsoïde sera une sphère.<br/><br/>

```javascript
var sphere = new Sphere(0.125);

var pointsList = new FibonacciPattern([5.0, 5.0, 5.0], 100);

var instances = sphere.instancesToPoints(pointsList);
Doc.add(instances);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/Points/points-14.png?raw=true"></br>
</div>

<br/>
Exemple d'ellipsoïde.<br/><br/>

```javascript
var sphere = new Sphere(0.125);

var pointsList = new FibonacciPattern([5.0, 3.0, 2.5], 100);

var instances = sphere.instancesToPoints(pointsList);
Doc.add(instances);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/Points/points-15.png?raw=true"></br>
</div>

<br/>
La méthode "random" la composante aléatoire de la position des points. Elle prend un seul paramètre : l'amplitude de la composante aléatoire. Si elle vaut 0.0, il n'y aura pas de composante aléatoire dans la position des points. Plus cette valeur sera élevée plus la position des points sera aléatoire.<br/><br/>

```javascript
var sphere = new Sphere(0.125);

var pointsList = new FibonacciPattern([5.0, 5.0, 5.0], 100);
pointsList.random(0.2);

var instances = sphere.instancesToPoints(pointsList);
Doc.add(instances);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/Points/points-16.png?raw=true"></br>
</div>

<br/>
La méthode "seed" permet de figer le schéma aléatoire pour pouvoir le reproduire à volonté. Elle prend un entier en paramètre. Elle doit être utilisée conjointement avec la méthode "random".<br/><br/>

```javascript
var sphere = new Sphere(0.125);

var pointsList = new FibonacciPattern([5.0, 5.0, 5.0], 100);
pointsList.random(0.2);
pointsList.seed(52);

var instances = sphere.instancesToPoints(pointsList);
Doc.add(instances);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/Points/points-17.png?raw=true"></br>
</div>

<br/>
Orienter les instances vers l'extérieur de la sphère.<br/><br/>

```javascript
var cone = new Cone(0.125, 0.5);

var pointsList = new FibonacciPattern([5.0, 5.0, 5.0], 100);

var instances = cone.instancesToPoints(pointsList, true);
Doc.add(instances);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/Points/points-18.png?raw=true"></br>
</div>

<!--### Fibonacci Lattice

Base.<br/>

Random.<br/>

Seed.<br/>

Align.<br/>-->