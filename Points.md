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

Points are not displayable objects but are useful for various operations: drawing polygons, drawing curves, duplicating objects, etc.<br/>

A point can be described in two ways: <br/>

In the form of a table of floating point numbers to simply define a position.<br/>
This table can be size 2 (for 2D) or size 3 (for 3D).<br/>

```javascript
var x = 1.0;
var y = 0.5;
var z = 2.0;

var point = [x, y, z];
```

In dictionary form.<br/>
This way is generally extracted from curves using the <i>samplePointsWithProperties</i> method and provides useful information for alignment, smoothing, or texture mapping.<br/>

**point** : Point position<br/>
**tangent** : Tangent to this position<br/>
**normal** : Normal in this position<br/>
**angle** : Angle formed with the previous point and the next point<br/>
**smooth** : Indicates whether to smooth the normals of the object being generated.<br/>
**t** : Position along the curve from which the point is extracted. Varies between 0.0 and 1.0.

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

You can create your point lists manually in tables.<br/>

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

You can generate a list of points from a curve.<br/>
The <i>samplePoints</i> method allows you to extract points in the form of an array.<br/>
The <i>samplePointsWithProperties</i> method allows you to extract points in dictionary form.

### Array mode

The <i>samplePoints</i> method takes a single parameter. It is optional. It is an integer.<br/>
If you enter it, the number of points generated will correspond to the number entered.<br/>
If you do not use this parameter, the number of points generated will be based on the value of <i>Doc.resolution</i>. If the curve consists of n parts, then you will obtain <i>n*Doc.resolution</i> points.<br/>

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

The <i>samplePointsWithProperties</i> method takes a single parameter. It is optional. It is an integer.<br/>
If you enter it, the number of points generated will correspond to the number entered.<br/>
If you do not use this parameter, the number of points generated will be based on the value of <i>Doc.resolution</i>. If the curve consists of n parts, then you will obtain <i>n*Doc.resolution</i> points.<br/>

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

Péguy 3D offers objects that generate dot patterns. These objects can be passed as parameters to the <i>instancesToPoints</i> method of displayable objects and collections.<br/>

### Grid

The <i>GridPattern</i> object takes 7 parameters when it is created.<br/>
The first three parameters specify the dimensions of the grid.<br/>
Parameters 4 to 6 specify the number of points along the x-axis, y-axis, and z-axis.<br/>
The last parameter allows you to specify whether the points should be staggered or not.<br/>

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
Example of staggered positioning.<br/><br/>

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
The <i>random</i> method determines the random component of the position of the points. It takes a single parameter: the amplitude of the random component. If it is 0.0, there will be no random component in the position of the points. The higher this value, the more random the position of the points will be.<br/><br/>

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
The <i>seed</i> method allows the random pattern to be frozen so that it can be reproduced at will. It takes an integer as a parameter. It must be used in conjunction with the <i>random</i> method.<br/><br/>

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
If you want to generate a 2D grid, simply set the number of points along one of the axes to 1.<br/><br/>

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

The <i>FibonacciPattern</i> object allows you to generate points distributed based on the Fibonacci sequence.<br/>
This object offers a 2D mode and a 3D mode.<br/>
It takes two parameters when it is created: <br/>
-The radius or radii of the pattern: if it is a 3D table, the pattern will be distributed over an ellipsoid whose radii are the values in the table.<br/>
-The number of points.<br/><br/>

**On 2D disc**

If the radius parameter is a floating point number, the pattern will be drawn in a circle with the specified radius.<br/><br/>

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
If the radius parameter is a 2D array, the pattern will be inscribed in an ellipse whose radii are the values in the array.<br/><br/>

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
The <i>random</i> method determines the random component of the position of the points. It takes a single parameter: the amplitude of the random component. If it is 0.0, there will be no random component in the position of the points. The higher this value, the more random the position of the points will be.<br/><br/>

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
The <i>seed</i> method allows the random pattern to be frozen so that it can be reproduced at will. It takes an integer as a parameter. It must be used in conjunction with the <i>random</i> method.<br/><br/>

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

If the radius parameter is a 3D array, the pattern will be distributed over an ellipsoid whose radii are the values in the array.<br/>
If all numbers have the same value, the ellipsoid will be a sphere.<br/><br/>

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
Example of an ellipsoid.<br/><br/>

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
The <i>random</i> method determines the random component of the position of the points. It takes a single parameter: the amplitude of the random component. If it is 0.0, there will be no random component in the position of the points. The higher this value, the more random the position of the points will be.<br/><br/>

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
The <i>seed</i> method allows the random pattern to be frozen so that it can be reproduced at will. It takes an integer as a parameter. It must be used in conjunction with the <i>random</i> method.<br/><br/>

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