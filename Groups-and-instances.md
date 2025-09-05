<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/icone-travaux.png?raw=true"></br>
</div>

## Table of Contents

1. [Instance](#Instance)
2. [Group](#Group)
3. [Stack](#stack)
4. [Create instances on each point of a list](#create-instances-on-each-point-of-a-list)
5. [Collections](#collections)

## Instance

Les instances permettent d'afficher un même objet plusieurs fois à des positions et tailles différentes au lieu de créer plusieurs objets différents. Cela permet d'économiser de la mémoire.<br/>

```javascript
var sphere = Sphere(0.5);

var instance1 = new Instance(sphere);
instance1.add(new Translation(-1.0, -1.0, 0.0));
Doc.add(instance1);

var instance2 = new Instance(sphere);
instance2.add(new Translation(1.0, 1.0, 0.0));
Doc.add(instance2);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/GroupsAndInstances/groups-instances-01.png?raw=true"></br>
</div>

## Group

Les groupes permettent de regrouper un ensemble objets (ou groupes) et de leur appliquer des transformations en une seules fois.<br/><br/>

Vous pouvez ajouter des objets à un groupe lors de sa création.<br/>

```javascript
var sphere = Sphere(0.5);

var instance1 = new Instance(sphere);
instance1.add(new Translation(-1.0, -1.0, 0.0));

var instance2 = new Instance(sphere);
instance2.add(new Translation(1.0, 1.0, 0.0));

var group = new Group([instance1, instance2]);

group.add(new Translation(0.0, 0.0, 2.0));
Doc.add(group);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/GroupsAndInstances/groups-instances-02.png?raw=true"></br>
</div>

<br/>
Ou les ajouter dans un second temps.<br/><br/>

```javascript
var sphere = Sphere(0.5);

var instance1 = new Instance(sphere);
instance1.add(new Translation(-1.0, -1.0, 0.0));

var instance2 = new Instance(sphere);
instance2.add(new Translation(1.0, 1.0, 0.0));

var group = new Group();
group.add(instance1);
group.add(instance2);
group.add(new Translation(0.0, 0.0, 2.0));
Doc.add(group);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/GroupsAndInstances/groups-instances-03.png?raw=true"></br>
</div>

## Stack

L'objet Stack est une sorte de groupe qui a la particularité d'empiler automatiquement les objets que vous lui passez en paramètre.<br/>
Il prend 3 paramètres : la liste des objets à empiler, l'axe le long duquel effectuer l'empilement et un drapeau qui indique comment ferrer l'empilement (-1 : côté négatif, 0 centré, 1: côté positif).<br/><br/>

```javascript
var cube = new Cube(1.0);
var sphere = new Sphere(0.5);
var cone = new Cone(1.0, 1.0);

var stack = new Stack([cube, sphere, cone], "z", 1);

Doc.add(stack);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/GroupsAndInstances/groups-instances-04.png?raw=true"></br>
</div>

<br/>
Il est possible d'ajouter les éléments après la création de l'objet Stack.<br/><br/>

```javascript
var cube = new Cube(1.0);
var sphere = new Sphere(0.5);
var cone = new Cone(1.0, 1.0);

var stack = new Stack([], "z", 1);
stack.add(cube);
stack.add(sphere);
stack.add(cone);

Doc.add(stack);
```
```javascript
var cube = new Cube(1.0);
var sphere = new Sphere(0.5);
var cone = new Cone(1.0, 1.0);

var stack = new Stack([], "z", 1);
stack.add([cube, sphere, cone]);

Doc.add(stack);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/GroupsAndInstances/groups-instances-05.png?raw=true"></br>
</div>

<br/>
Vous pouvez appliquer des transformations sur un objet Stack comme sur n'importe quel groupe.<br/><br/>

```javascript
var cube = new Cube(1.0);
var sphere = new Sphere(0.5);
var cone = new Cone(1.0, 1.0);

var stack = new Stack([cube, sphere, cone], "z", 1);

stack.add(new Translation(0.0, 0.0, 1.0));

Doc.add(stack);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/GroupsAndInstances/groups-instances-06.png?raw=true"></br>
</div>

<br/>
Ferrer du côté négatif.<br/><br/>

```javascript
var cube = new Cube(1.0);
var sphere = new Sphere(0.5);
var cone = new Cone(1.0, 1.0);

var stack = new Stack([cube, sphere, cone], "z", -1);

Doc.add(stack);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/GroupsAndInstances/groups-instances-07.png?raw=true"></br>
</div>

<br/>
Centrer.<br/><br/>

```javascript
var cube = new Cube(1.0);
var sphere = new Sphere(0.5);
var cone = new Cone(1.0, 1.0);

var stack = new Stack([cube, sphere, cone], "z", 0);

Doc.add(stack);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/GroupsAndInstances/groups-instances-08.png?raw=true"></br>
</div>

<br/>
Aligner le long de l'axe x.<br/><br/>

```javascript
var cube = new Cube(1.0);
var sphere = new Sphere(0.5);
var cone = new Cone(1.0, 1.0);

var stack = new Stack([cube, sphere, cone], "x", 1);

Doc.add(stack);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/GroupsAndInstances/groups-instances-09.png?raw=true"></br>
</div>

<br/>
Aligner le long de l'axe y.<br/><br/>

```javascript
var cube = new Cube(1.0);
var sphere = new Sphere(0.5);
var cone = new Cone(1.0, 1.0);

var stack = new Stack([cube, sphere, cone], "y", 1);

Doc.add(stack);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/GroupsAndInstances/groups-instances-10.png?raw=true"></br>
</div>

<br/>
Vous pouvez aussi faire apparaître plusieurs fois le même objet en l'appelant autant de fois que vous le souhaitez dans la liste.<br/><br/>

```javascript
var cube = new Cube(1.0);
var sphere = new Sphere(0.5);
var cone = new Cone(1.0, 1.0);

var stack = new Stack([cube, sphere, cube], "z", 1);

Doc.add(stack);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/GroupsAndInstances/groups-instances-13.png?raw=true"></br>
</div>

<br/>
Il est possible d'ajouter des groupes à l'objet Stack. Chaque groupe sera traiter comme un objet à part entière.<br/><br/>

```javascript
var objectsList = [];

var outerRadius = 3.0;

// Stairs

var n = 5;

for (var i = 0; i < n; i++)
{
	var radius = outerRadius - i*0.05;
	var cylinder = new Cylinder(radius, radius, 0.05);
	objectsList.push(cylinder);
}

// Columns

var columnsGroup = new Group();

var nbColumns = 20;
var height = 2.0
var columnRadius = 0.15;

var circle = new Circle(outerRadius - n*0.05 - columnRadius);
var points = circle.samplePoints(nbColumns);
var column = new Cylinder(columnRadius, columnRadius, height);
var columns = column.instancesToPoints(points);
columnsGroup.add(columns);
objectsList.push(columnsGroup);

// Roof

var radius = outerRadius - (n-2)*0.05;
var cylinder = new Cylinder(radius, radius, 0.05);
objectsList.push(cylinder);

radius = outerRadius - n*0.05;

var path = new Path([]);
path.moveTo([radius, 0.0]);
path.arc([radius, radius], 0, 0, 0, [0.0, radius]);
path.lineTo([0.0, 0.0]);
path.close();

var revolution = new Revolution(path, 64, 30.0);

objectsList.push(revolution);

var stack = new Stack(objectsList, 'z', 1);

Doc.add(stack);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/GroupsAndInstances/groups-instances-11.png?raw=true"></br>
</div>

<br/>
L'idée de base lorsque j'ai créé cet objet, c'était de pouvoir empiler les étages d'une tour rapidement.

## Create instances on each point of a list

Vous pouvez créer automatiquement des instances sur la base d'une liste de points avec la méthode instancesToPoints que possèdent tous les objets affichables.<br/>

```javascript
var sphere = new Sphere(0.5);

var points = [[-1.0, -1.0, -1.0], [1.0, -1.0, -1.0], [1.0, 1.0, -1.0], [-1.0, 1.0, -1.0],
				[-1.0, -1.0, 1.0], [1.0, -1.0, 1.0], [1.0, 1.0, 1.0], [-1.0, 1.0, 1.0]];

var spheres = sphere.instancesToPoints(points);

Doc.add(spheres);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/GroupsAndInstances/groups-instances-12.png?raw=true"></br>
</div>

<br/>
Les instances peuvent être créées le long d'une courbe. Le nombre d'instances correspond à la résolution de calcul des portions de courbe "Doc.resolution".<br/><br/>

```javascript
var cone = new Cone(0.5, 1.0);

var circle = new Circle(5.0);

var instances = cone.instancesToPoints(circle);

Doc.add(instances);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/GroupsAndInstances/groups-instances-22.png?raw=true"></br>
</div>

<br/>
Pour maîtriser le nombre de points sur la courbe, il faut utiliser la méthode samplePoints de la courbe.<br/><br/>

```javascript
var cone = new Cone(0.5, 1.0);

var circle = new Circle(5.0);

var instances = cone.instancesToPoints(circle.samplePoints(10));

Doc.add(instances);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/GroupsAndInstances/groups-instances-23.png?raw=true"></br>
</div>

<br/>
Ou avec la méthode samplePointsWithProperties combinée au paramètre d'alignement de la méthode instancesToPoints.<br/><br/>

```javascript
var cone = new Cone(0.5, 1.0);

var circle = new Circle(5.0);

var instances = cone.instancesToPoints(circle.samplePointsWithProperties(10), true);

Doc.add(instances);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/GroupsAndInstances/groups-instances-24.png?raw=true"></br>
</div>

<br/>
Vous pouvez appliquer une rotation à votre objet avant de créer ses instances. Cela permet de modifier leur manière de s'aligner avec la courbe.<br/><br/>

```javascript
var cone = new Cone(0.5, 1.0);
cone.add(new Rotation(-90.0, 'y'));

var circle = new Circle(5.0);

var instances = cone.instancesToPoints(circle.samplePointsWithProperties(10), true);

Doc.add(instances);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/GroupsAndInstances/groups-instances-25.png?raw=true"></br>
</div>

## Collections

L'objet Collection permet de créer une liste d'instances sur une liste de points qui duplique plusieurs objets au lieu d'un seul.<br/>
Il prend un seul paramètre à sa création : la liste des objets originaux.<br/>
L'objet collection propose la méthode instancesToPoints comme les objets affichables.<br/>

```javascript
var sphere = new Sphere(0.5);
var cube = new Cube(0.75);

var collection = new Collection([sphere, cube]);

var points = [[-1.0, -1.0, -1.0], [1.0, -1.0, -1.0], [1.0, 1.0, -1.0], [-1.0, 1.0, -1.0],
				[-1.0, -1.0, 1.0], [1.0, -1.0, 1.0], [1.0, 1.0, 1.0], [-1.0, 1.0, 1.0]];

var instances = collection.instancesToPoints(points);

Doc.add(instances);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/GroupsAndInstances/groups-instances-14.png?raw=true"></br>
</div>

<br/>
Duplication des instances sur une courbe.<br/><br/>

```javascript
var sphere = new Sphere(0.5);
var cube = new Cube(0.75);

var collection = new Collection([sphere, cube]);

var circle = new Circle(5.0);

var instances = collection.instancesToPoints(circle);

Doc.add(instances);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/GroupsAndInstances/groups-instances-15.png?raw=true"></br>
</div>

<br/>
Duplication des instances sur des points extraits d'une courbe.<br/><br/>

```javascript
var sphere = new Sphere(0.5);
var cube = new Cube(0.75);

var collection = new Collection([sphere, cube]);

var circle = new Circle(5.0);

var instances = collection.instancesToPoints(circle.samplePoints(10));

Doc.add(instances);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/GroupsAndInstances/groups-instances-16.png?raw=true"></br>
</div>

<br/>
On peut demander à la collection de sélectionner un objet de façon aléatoire pour chaque instance avec la méthode random.<br/><br/>

```javascript
var sphere = new Sphere(0.5);
var cube = new Cube(0.75);

var collection = new Collection([sphere, cube]);
collection.random(true);

var circle = new Circle(5.0);

var instances = collection.instancesToPoints(circle.samplePoints(10));

Doc.add(instances);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/GroupsAndInstances/groups-instances-17.png?raw=true"></br>
</div>

<br/>
La sélection aléatoire des objets pour chaque instance peut être figée en fixant une graine avec la méthode seed.<br/><br/>

```javascript
var sphere = new Sphere(0.5);
var cube = new Cube(0.75);

var collection = new Collection([sphere, cube]);
collection.random(true);
collection.seed(84);

var circle = new Circle(5.0);

var instances = collection.instancesToPoints(circle.samplePoints(10));

Doc.add(instances);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/GroupsAndInstances/groups-instances-18.png?raw=true"></br>
</div>

<br/>
On peut définir des poids pour chaque objet pour modifier leur taux d'apparition avec la méthode weights.<br/><br/>

Sans sélection aléatoire.<br/><br/>

```javascript
var sphere = new Sphere(0.5);
var cube = new Cube(0.75);

var collection = new Collection([sphere, cube]);
collection.weights([2, 1]);

var circle = new Circle(5.0);

var instances = collection.instancesToPoints(circle.samplePoints(9));

Doc.add(instances);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/GroupsAndInstances/groups-instances-19.png?raw=true"></br>
</div>

<br/>
Avec sélection aléatoire.<br/><br/>

```javascript
var sphere = new Sphere(0.5);
var cube = new Cube(0.75);

var collection = new Collection([sphere, cube]);
collection.weights([2, 1]);
collection.random(true);

var circle = new Circle(5.0);

var instances = collection.instancesToPoints(circle.samplePoints(9));

Doc.add(instances);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/GroupsAndInstances/groups-instances-20.png?raw=true"></br>
</div>

<br/>
Sélection aléatoire figée.<br/><br/>

```javascript
var sphere = new Sphere(0.5);
var cube = new Cube(0.75);

var collection = new Collection([sphere, cube]);
collection.weights([2, 1]);
collection.random(true);
collection.seed(84);

var circle = new Circle(5.0);

var instances = collection.instancesToPoints(circle.samplePoints(9));

Doc.add(instances);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/GroupsAndInstances/groups-instances-21.png?raw=true"></br>
</div>