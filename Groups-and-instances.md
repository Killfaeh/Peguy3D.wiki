<!--<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/icone-travaux.png?raw=true"></br>
</div>-->

## Table of Contents

1. [Instance](#Instance)
2. [Group](#Group)
3. [Stack](#stack)
4. [Create instances on each point of a list](#create-instances-on-each-point-of-a-list)
5. [Collections](#collections)

## Instance

Instances allow you to display the same object multiple times in different positions and sizes instead of creating several different objects. This saves memory.<br/>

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

Groups allow you to group together a set of objects (or groups) and apply transformations to them all at once.<br/><br/>

You can add items to a group when you create it.<br/>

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
Or add them later.<br/><br/>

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

The <i>Stack</i> object is a kind of group that has the particularity of automatically stacking the objects that you pass to it as parameters.<br/>
It takes three parameters: the list of objects to stack, the axis along which to stack, and a flag that indicates how to stack (-1: negative side, 0: centered, 1: positive side).<br/><br/>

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
It is possible to add elements after creating the <i>Stack</i> object.<br/><br/>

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
You can apply transformations to a Stack object just like you would to any group.<br/><br/>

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
Negative side.<br/><br/>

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
Center.<br/><br/>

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
Align along the x-axis.<br/><br/>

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
Align along the y-axis.<br/><br/>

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
You can also display the same object multiple times by calling it as many times as you want in the list.<br/><br/>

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
It is possible to add groups to the Stack object. Each group will be treated as an object.<br/><br/>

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
The basic idea when I created this object was to be able to stack the floors of a tower quickly.

## Create instances on each point of a list

You can automatically create instances based on a list of points using the <i>instancesToPoints</i> method, which is available for all displayable objects.<br/>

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
Instances can be created along a curve. The number of instances corresponds to the calculation resolution of the curve segments <i>Doc.resolution.</i><br/><br/>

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
To control the number of points on the curve, use the curve's <i>samplePoints</i> method.<br/><br/>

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
Or with the <i>samplePointsWithProperties</i> method combined with the alignment parameter of the <i>instancesToPoints</i> method.<br/><br/>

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
You can rotate your object before creating its instances. This allows you to change the way they align with the curve.<br/><br/>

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

The <i>Collection</i> object allows you to create a list of instances on a list of points that duplicates multiple objects instead of just one.<br/>
It takes a single parameter when created: the list of original objects.<br/>
The <i>Collection</i> object offers the <i>instancesToPoints</i> method, just like displayable objects.<br/>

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
Duplication of instances on a curve.<br/><br/>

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
Duplication of instances on points extracted from a curve.<br/><br/>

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
You can make the collection to select an object randomly for each instance using the <i>random</i> method.<br/><br/>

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
The random selection of objects for each instance can be fixed using the <i>seed</i> method.<br/><br/>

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
Weights can be defined for each object to modify their appearance rate using the <i>weights</i> method.<br/><br/>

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
With random selection.<br/><br/>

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
Random selection frozen.<br/><br/>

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