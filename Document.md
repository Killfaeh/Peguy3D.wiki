<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/icone-travaux.png?raw=true"></br>
</div>

Plusieurs opérations peuvent être appliquée au document entier.<br/><br/>

La plus courante est l'ajout d'objets ou de groupes d'objets à la scène avec la méthode add pour pouvoir les afficher.<br/>

```javascript
var cube = new Cube(1.0);
cube.add(new Translation(2.0, 2.0, 0.0));

var sphere = new Sphere(1.0);
sphere.add(new Translation(2.0, -2.0, 0.0));

var cylinder = new Cylinder(1.0, 0.75, 2.0);
cylinder.add(new Translation(-2.0, -2.0, 0.0));

var cone = new Cone(1.0, 2.0);
cone.add(new Translation(-2.0, 2.0, 0.0));

Doc.add([cube, sphere, cylinder, cone]);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/Document/document-01.png?raw=true"></br>
</div>

<br/>
La seconde est l'application de transformations appliquées à la scène entière.<br/><br/>

```javascript
var cube = new Cube(1.0);
cube.add(new Translation(2.0, 2.0, 0.0));

var sphere = new Sphere(1.0);
sphere.add(new Translation(2.0, -2.0, 0.0));

var cylinder = new Cylinder(1.0, 0.75, 2.0);
cylinder.add(new Translation(-2.0, -2.0, 0.0));

var cone = new Cone(1.0, 2.0);
cone.add(new Translation(-2.0, 2.0, 0.0));

Doc.add([cube, sphere, cylinder, cone]);

Doc.add(new Translation(0.0, 0.0, 1.0));
Doc.add(new Scale(0.5, 0.25, 0.75));
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/Document/document-02.png?raw=true"></br>
</div>

<br/>
Et enfin, il faut savoir que pour le calcul d'objets et de courbes qui ne sont pas rectiligne une résolution est sélectionnée par défaut. Plus elle est élevée, plus les courbes seront lisses, plus elle est faible, plus les points seront visibles.<br/>
Cette résolution vaut 32 par défaut. Vous pouvez la modifier en changeant la valeur de Doc.resolution.<br/><br/>

Résolution par défaut (32).<br/><br/>

```javascript
var sphere = new Sphere(1.0);

Doc.add(sphere);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/Document/document-03.png?raw=true"></br>
</div>

<br/>
Résolution personnalisée de 6.<br/><br/>

```javascript
Doc.resolution = 6;

var sphere = new Sphere(1.0);

Doc.add(sphere);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/Document/document-04.png?raw=true"></br>
</div>
