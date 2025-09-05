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

### Simple way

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

### With tangent and normal information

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

## Points patterns

Concept<br/>

### Grid

Base.<br/>

```javascript
var sphere = new Sphere(0.25);

var pointsList = new GridPattern(10.0, 10.0, 10.0, 5, 5, 5, false);

var instances = sphere.instancesToPoints(pointsList);
Doc.add(instances);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/Points/points-04.png?raw=true"></br>
</div>

Quinconce.<br/>

```javascript
var sphere = new Sphere(0.25);

var pointsList = new GridPattern(10.0, 10.0, 10.0, 5, 5, 5, true);

var instances = sphere.instancesToPoints(pointsList);
Doc.add(instances);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/Points/points-05.png?raw=true"></br>
</div>

Random.<br/>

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

Seed.<br/>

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

2D<br/>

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

**On 2D disc**

Mode cercle.<br/>

```javascript
var sphere = new Sphere(0.125);

var pointsList = new FibonacciPattern(5.0, 100);

var instances = sphere.instancesToPoints(pointsList);
Doc.add(instances);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/Points/points-09.png?raw=true"></br>
</div>

Mode ellipse.<br/>

```javascript
var sphere = new Sphere(0.125);

var pointsList = new FibonacciPattern([5.0, 2.5], 100);

var instances = sphere.instancesToPoints(pointsList);
Doc.add(instances);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/Points/points-10.png?raw=true"></br>
</div>

Random.<br/>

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

Seed.<br/>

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

Align.<br/>

```javascript
var cone = new Cone(0.125, 0.5);

var pointsList = new FibonacciPattern(5.0, 100);

var instances = cone.instancesToPoints(pointsList, true);
Doc.add(instances);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/Points/points-13.png?raw=true"></br>
</div>

**On 3D sphere**

Mode sphere.<br/>

```javascript
var sphere = new Sphere(0.125);

var pointsList = new FibonacciPattern([5.0, 5.0, 5.0], 100);

var instances = sphere.instancesToPoints(pointsList);
Doc.add(instances);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/Points/points-14.png?raw=true"></br>
</div>

Mode ellipsoïde.<br/>

```javascript
var sphere = new Sphere(0.125);

var pointsList = new FibonacciPattern([5.0, 3.0, 2.5], 100);

var instances = sphere.instancesToPoints(pointsList);
Doc.add(instances);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/Points/points-15.png?raw=true"></br>
</div>

Random.<br/>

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

Seed.<br/>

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

Align.<br/>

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