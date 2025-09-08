<!--<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/icone-travaux.png?raw=true">
</div>-->

## Table of Contents

1. [Sphere](#sphere)
2. [Ellipsoid](#ellipsoid)
3. [Cube](#cube)
4. [Cuboid](#cuboid)
5. [Cylinder](#cylinder)
6. [Cone](#cone)
7. [Pipe](#pipe)
8. [Pyramid](#pyramid)
9. [Pyramid from polygon](#pyramid-from-polygon)
10. [Prism](#prism)
11. [Prism from polygon](#prism-from-polygon)
12. [Prism revolution](#prism-revolution)
13. [Revolution](#revolution)
14. [Extrude curve](#extrude-curve)
15. [Pipe from curve](#pipe-from-curve)

## Sphere

The <i>Sphere</i> object takes only one parameter when it is created: its radius.<br/>

```javascript
var sphere = new Sphere(1.0);

Doc.add(sphere);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/3Delements/sphere-01.png?raw=true">
</div>

<br/>
It is possible to display a portion of a sphere around the z-axis using the <i>theta</i> method. The angle value must be entered in degrees.<br/><br/>

```javascript
var sphere = new Sphere(1.0);
sphere.theta(200.0);

Doc.add(sphere);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/3Delements/sphere-02.png?raw=true">
</div>

<br/>
It is also possible to open the sphere at the top using the <i>phi</i> method. The angle value must be entered in degrees. Its max value is 180.0<br/><br/>

```javascript
var sphere = new Sphere(1.0);
sphere.phi(135.0);

Doc.add(sphere);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/3Delements/sphere-03.png?raw=true">
</div>

<br/>
It is also possible to open the sphere from the bottom by combining the <i>phi</i> method with the <i>offsetPhi</i> method. The angle value must be entered in degrees.<br/><br/>

```javascript
var sphere = new Sphere(1.0);
sphere.phi(90.0);
sphere.offsetPhi(45.0);

Doc.add(sphere);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/3Delements/sphere-04.png?raw=true">
</div>

## Ellipsoid

The <i>Ellipsoid</i> object takes 3 parameters when it is created: its radius along the x-axis, its radius along the y-axis, and its radius along the z-axis.<br/>

```javascript
var ellipsoid = new Ellipsoid(2.0, 1.0, 0.5);

Doc.add(ellipsoid);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/3Delements/ellipsoid-01.png?raw=true">
</div>

## Cube

The <i>Cube</i> object takes only one parameter when it is created: its size.<br/>

```javascript
var cube = new Cube(1.0);

Doc.add(cube);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/3Delements/cube-01.png?raw=true">
</div>

## Cuboid

The <i>Cuboid</i> object takes 3 parameters when it is created: its size along the x-axis, its size along the y-axis, and its size along the z-axis.<br/>

```javascript
var cuboid = new Cuboid(2.0, 1.0, 0.5);

Doc.add(cuboid);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/3Delements/cuboid-01.png?raw=true">
</div>

## Cylinder

The <i>Cylinder</i> object takes 3 parameters when it is created: its bottom radius, its top radius and its height.<br/>

```javascript
var cylinder = new Cylinder(1.0, 0.75, 2.0);

Doc.add(cylinder);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/3Delements/cylinder-01.png?raw=true">
</div>

<br/>
It is possible to display a portion of a cylinder using the <i>angle</i> method. The angle value must be entered in degrees.<br/><br/>

```javascript
var cylinder = new Cylinder(1.0, 0.75, 2.0);
cylinder.angle(200.0);

Doc.add(cylinder);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/3Delements/cylinder-02.png?raw=true">
</div>

<br/>
It is possible to deform a cylinder using the <i>deltaX</i> and <i>deltaY</i> methods.<br/><br/>

```javascript
var cylinder = new Cylinder(1.0, 0.75, 2.0);
cylinder.angle(200.0);
cylinder.deltaX(0.5);
cylinder.deltaY(0.25);

Doc.add(cylinder);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/3Delements/cylinder-03.png?raw=true">
</div>

<br/>
You can delete internal fill plans using the <i>fill</i> method by passing it the value <i>false</i> as a parameter.<br/><br/>

```javascript
var cylinder = new Cylinder(1.0, 0.75, 2.0);
cylinder.angle(200.0);
cylinder.deltaX(0.5);
cylinder.deltaY(0.25);
cylinder.fill(false);

Doc.add(cylinder);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/3Delements/cylinder-04.png?raw=true">
</div>

<br/>
You can also remove the bottom and top covers using the <i>bottomClosed</i> and <i>topClosed</i> methods by passing them the value <i>false</i> as a parameter.<br/><br/>

```javascript
var cylinder = new Cylinder(1.0, 0.75, 2.0);
cylinder.angle(200.0);
cylinder.deltaX(0.5);
cylinder.deltaY(0.25);
cylinder.fill(false);
cylinder.bottomClosed(false);
cylinder.topClosed(false);

Doc.add(cylinder);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/3Delements/cylinder-05.png?raw=true">
</div>

## Cone

The <i>Cone</i> object takes 2 parameters when it is created: its bottom radius and its height.<br/>

```javascript
var cone = new Cone(1.0, 2.0);

Doc.add(cone);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/3Delements/cone-01.png?raw=true">
</div>

<br/>
It is possible to display a portion of a cone using the <i>angle</i> method. The angle value must be entered in degrees.<br/><br/>

```javascript
var cone = new Cone(1.0, 2.0);
cone.angle(200.0);

Doc.add(cone);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/3Delements/cone-02.png?raw=true">
</div>

<br/>
It is possible to deform a cone using the <i>deltaX</i> and <i>deltaY</i> methods.<br/><br/>

```javascript
var cone = new Cone(1.0, 2.0);
cone.angle(200.0);
cone.deltaX(0.5);
cone.deltaY(0.25);

Doc.add(cone);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/3Delements/cone-03.png?raw=true">
</div>

<br/>
You can delete internal fill plans using the <i>fill</i> method by passing it the value <i>false</i> as a parameter.<br/><br/>

```javascript
var cone = new Cone(1.0, 2.0);
cone.angle(200.0);
cone.deltaX(0.5);
cone.deltaY(0.25);
cone.fill(false);

Doc.add(cone);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/3Delements/cone-04.png?raw=true">
</div>

<br/>
You can also remove the bottom cover using the <i>bottomClosed</i> method by passing it the value <i>false</i> as a parameter.<br/><br/>

```javascript
var cone = new Cone(1.0, 2.0);
cone.angle(200.0);
cone.deltaX(0.5);
cone.deltaY(0.25);
cone.fill(false);
cone.bottomClosed(false);

Doc.add(cone);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/3Delements/cone-05.png?raw=true">
</div>

## Pipe

The <i>Cone</i> object takes 5 parameters when it is created: The first two parameters specify the inner and outer radii of the bottom (they are interchangeable) and the next two specify the inner and outer radii of the top (also interchangeable), while the fifth parameter specifies the height.<br/>

```javascript
var pipe = new Pipe(1.0, 1.5, 1.0, 0.5, 2.0);

Doc.add(pipe);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/3Delements/pipe-01.png?raw=true">
</div>

<br/>
It is possible to display a portion of a pipe using the <i>angle</i> method. The angle value must be entered in degrees.<br/><br/>

```javascript
var pipe = new Pipe(1.0, 1.5, 1.0, 0.5, 2.0);
pipe.angle(200.0);

Doc.add(pipe);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/3Delements/pipe-02.png?raw=true">
</div>

<br/>
It is possible to deform a pipe using the <i>deltaX</i> and <i>deltaY</i> methods.<br/><br/>

```javascript
var pipe = new Pipe(1.0, 1.5, 1.0, 0.5, 2.0);
pipe.angle(200.0);
pipe.deltaX(0.5);
pipe.deltaY(0.25);

Doc.add(pipe);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/3Delements/pipe-03.png?raw=true">
</div>

<br/>
You can delete internal fill plans using the <i>fill</i> method by passing it the value <i>false</i> as a parameter.<br/><br/>

```javascript
var pipe = new Pipe(1.0, 1.5, 1.0, 0.5, 2.0);
pipe.angle(200.0);
pipe.deltaX(0.5);
pipe.deltaY(0.25);
pipe.fill(false);

Doc.add(pipe);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/3Delements/pipe-04.png?raw=true">
</div>

<br/>
You can also remove the bottom and top covers using the <i>bottomClosed</i> and <i>topClosed</i> methods by passing them the value <i>false</i> as a parameter.<br/><br/>

```javascript
var pipe = new Pipe(1.0, 1.5, 1.0, 0.5, 2.0);
pipe.angle(200.0);
pipe.deltaX(0.5);
pipe.deltaY(0.25);
pipe.fill(false);
pipe.bottomClosed(false);
pipe.topClosed(false);

Doc.add(pipe);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/3Delements/pipe-05.png?raw=true">
</div>

## Pyramid

The <i>Pyramid</i> object takes 3 parameters when it is created: its bottom radius, its height and its number of sides.<br/>

```javascript
var pyramid = new Pyramid(1.0, 2.0, 5);

Doc.add(pyramid);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/3Delements/pyramid-01.png?raw=true">
</div>

<br/>
It is possible to display a portion of a pyramid using the <i>angle</i> method. The angle value must be entered in degrees.<br/><br/>

```javascript
var pyramid = new Pyramid(1.0, 2.0, 5);
pyramid.angle(200.0);

Doc.add(pyramid);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/3Delements/pyramid-02.png?raw=true">
</div>

<br/>
It is possible to deform a pyramid using the <i>deltaX</i> and <i>deltaY</i> methods.<br/><br/>

```javascript
var pyramid = new Pyramid(1.0, 2.0, 5);
pyramid.angle(200.0);
pyramid.deltaX(0.5);
pyramid.deltaY(-0.25);

Doc.add(pyramid);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/3Delements/pyramid-03.png?raw=true">
</div>

<br/>
You can delete internal fill plans using the <i>fill</i> method by passing it the value <i>false</i> as a parameter.<br/><br/>

```javascript
var pyramid = new Pyramid(1.0, 2.0, 5);
pyramid.angle(200.0);
pyramid.deltaX(0.5);
pyramid.deltaY(-0.25);
pyramid.fill(false);

Doc.add(pyramid);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/3Delements/pyramid-04.png?raw=true">
</div>

<br/>
You can also remove the bottom cover using the <i>bottomClosed</i> method by passing it the value <i>false</i> as a parameter.<br/><br/>

```javascript
var pyramid = new Pyramid(1.0, 2.0, 5);
pyramid.angle(200.0);
pyramid.deltaX(0.5);
pyramid.deltaY(-0.25);
pyramid.fill(false);
pyramid.bottomClosed(false);

Doc.add(pyramid);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/3Delements/pyramid-05.png?raw=true">
</div>

## Pyramid from polygon

The <i>PyramidFromPolygon</i> object takes 3 parameters when it is created: the list of points of the base polygon, the height and the axis.<br/>

```javascript
var points = [[-0.75, -0.75], [0.75, -0.75], [0.0, 0.75]];

var pyramid = new PyramidFromPolygon(points, 2.0, 'z');

Doc.add(pyramid);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/3Delements/pyramidFromPolygon-01.png?raw=true">
</div>

<br/>
The list of points can be replaced by a path.<br/><br/>

```javascript
var path = new Path([]);
path.moveTo([-1.0, 0.0]);
path.bezierQ([-0.3, 0.3], [0.0, 2.0]);
path.bezierQ([0.3, 0.3], [1.0, 0.0]);

var pyramid = new PyramidFromPolygon(path, 2.0, 'z');

Doc.add(pyramid);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/3Delements/pyramidFromPolygon-02.png?raw=true">
</div>

<br/>
Example around y-axis.<br/><br/>

```javascript
var path = new Path([]);
path.moveTo([-1.0, 0.0]);
path.bezierQ([-0.3, 0.3], [0.0, 2.0]);
path.bezierQ([0.3, 0.3], [1.0, 0.0]);

var pyramid = new PyramidFromPolygon(path, 2.0, 'y');

Doc.add(pyramid);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/3Delements/pyramidFromPolygon-03.png?raw=true">
</div>

<br/>
Example around x-axis.<br/><br/>

```javascript
var path = new Path([]);
path.moveTo([-1.0, 0.0]);
path.bezierQ([-0.3, 0.3], [0.0, 2.0]);
path.bezierQ([0.3, 0.3], [1.0, 0.0]);

var pyramid = new PyramidFromPolygon(path, 2.0, 'x');

Doc.add(pyramid);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/3Delements/pyramidFromPolygon-04.png?raw=true">
</div>

<br/>
It is possible to deform a pyramid extruded from polygon using the <i>deltaX</i> and <i>deltaY</i> methods.<br/><br/>

```javascript
var path = new Path([]);
path.moveTo([-1.0, 0.0]);
path.bezierQ([-0.3, 0.3], [0.0, 2.0]);
path.bezierQ([0.3, 0.3], [1.0, 0.0]);

var pyramid = new PyramidFromPolygon(path, 2.0, 'z');
pyramid.deltaX(0.5);
pyramid.deltaY(0.25);

Doc.add(pyramid);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/3Delements/pyramidFromPolygon-05.png?raw=true">
</div>

<br/>
You can also remove the bottom and top covers using the <i>bottomClosed</i> method by passing it the value <i>false</i> as a parameter.<br/><br/>

```javascript
var path = new Path([]);
path.moveTo([-1.0, 0.0]);
path.bezierQ([-0.3, 0.3], [0.0, 2.0]);
path.bezierQ([0.3, 0.3], [1.0, 0.0]);

var pyramid = new PyramidFromPolygon(path, 2.0, 'z');
pyramid.deltaX(0.5);
pyramid.deltaY(0.25);
pyramid.bottomClosed(false);

Doc.add(pyramid);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/3Delements/pyramidFromPolygon-06.png?raw=true">
</div>

## Prism

The <i>Prism</i> object takes 4 parameters when it is created: its bottom radius, its top radius, its height and its number of sides.<br/>

```javascript
var prism = new Prism(1.0, 0.75, 2.0, 5);

Doc.add(prism);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/3Delements/prism-01.png?raw=true">
</div>

<br/>
It is possible to display a portion of a prism using the <i>angle</i> method. The angle value must be entered in degrees.<br/><br/>

```javascript
var prism = new Prism(1.0, 0.75, 2.0, 5);
prism.angle(200.0);

Doc.add(prism);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/3Delements/prism-02.png?raw=true">
</div>

<br/>
It is possible to deform a prism using the <i>deltaX</i> and <i>deltaY</i> methods.<br/><br/>

```javascript
var prism = new Prism(1.0, 0.75, 2.0, 5);
prism.angle(200.0);
prism.deltaX(0.5);
prism.deltaY(0.25);

Doc.add(prism);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/3Delements/prism-03.png?raw=true">
</div>

<br/>
You can delete internal fill plans using the <i>fill</i> method by passing it the value <i>false</i> as a parameter.<br/><br/>

```javascript
var prism = new Prism(1.0, 0.75, 2.0, 5);
prism.angle(200.0);
prism.deltaX(0.5);
prism.deltaY(0.25);
prism.fill(false);

Doc.add(prism);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/3Delements/prism-04.png?raw=true">
</div>

<br/>
You can also remove the bottom cover using the <i>bottomClosed</i> method by passing it the value <i>false</i> as a parameter.<br/><br/>

```javascript
var prism = new Prism(1.0, 0.75, 2.0, 5);
prism.angle(200.0);
prism.deltaX(0.5);
prism.deltaY(0.25);
prism.fill(false);
prism.bottomClosed(false);
prism.topClosed(false);

Doc.add(prism);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/3Delements/prism-05.png?raw=true">
</div>

## Prism from polygon

The <i>PrismFromPolygon</i> object takes 3 parameters when it is created: the list of points of the base polygon, the height and the axis.<br/>

```javascript
var points = [[-0.75, -0.75], [0.75, -0.75], [0.0, 0.75]];

var prism = new PrismFromPolygon(points, 2.0, 'z');

Doc.add(prism);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/3Delements/prismFromPolygon-01.png?raw=true">
</div>

<br/>
Example extruded along y-axis.<br/><br/>

```javascript
var points = [[-0.75, -0.75], [0.75, -0.75], [0.0, 0.75]];

var prism = new PrismFromPolygon(points, 2.0, 'y');

Doc.add(prism);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/3Delements/prismFromPolygon-02.png?raw=true">
</div>

<br/>
Example around x-axis.<br/><br/>

```javascript
var points = [[-0.75, -0.75], [0.75, -0.75], [0.0, 0.75]];

var prism = new PrismFromPolygon(path, 2.0, 'x');

Doc.add(prism);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/3Delements/prismFromPolygon-03.png?raw=true">
</div>

<br/>
The list of points can be replaced by a path.<br/><br/>

```javascript
var path = new Path([]);
path.moveTo([-1.0, 0.0]);
path.bezierQ([-0.3, 0.3], [0.0, 2.0]);
path.bezierQ([0.3, 0.3], [1.0, 0.0]);

var prism = new PrismFromPolygon(path, 2.0, 'z');

Doc.add(prism);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/3Delements/prismFromPolygon-04.png?raw=true">
</div>

<br/>
It is possible to change the size of the bottom and top covers using the <i>radius1</i> (bottom) and <i>radius2</i> (top) methods. The value indicates how far away the furthest point will be from the center of gravity.<br/><br/>

```javascript
var path = new Path([]);
path.moveTo([-1.0, 0.0]);
path.bezierQ([-0.3, 0.3], [0.0, 2.0]);
path.bezierQ([0.3, 0.3], [1.0, 0.0]);

var prism = new PrismFromPolygon(path, 2.0, 'z');
prism.radius1(1.5);
prism.radius2(0.75);

Doc.add(prism);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/3Delements/prismFromPolygon-07.png?raw=true">
</div>

<br/>
It is possible to deform a prism extruded from polygon using the <i>deltaX</i> and <i>deltaY</i> methods.<br/><br/>

```javascript
var path = new Path([]);
path.moveTo([-1.0, 0.0]);
path.bezierQ([-0.3, 0.3], [0.0, 2.0]);
path.bezierQ([0.3, 0.3], [1.0, 0.0]);

var prism = new PrismFromPolygon(path, 2.0, 'z');
prism.radius1(1.5);
prism.radius2(0.75);
prism.deltaX(0.5);
prism.deltaY(-0.25);

Doc.add(prism);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/3Delements/prismFromPolygon-08.png?raw=true">
</div>

<br/>
You can also remove the bottom and top covers using the <i>bottomClosed</i> and <i>topClosed</i> methods by passing them the value <i>false</i> as a parameter.<br/><br/>

```javascript
var path = new Path([]);
path.moveTo([-1.0, 0.0]);
path.bezierQ([-0.3, 0.3], [0.0, 2.0]);
path.bezierQ([0.3, 0.3], [1.0, 0.0]);

var prism = new PrismFromPolygon(path, 2.0, 'z');
prism.radius1(1.5);
prism.radius2(0.75);
prism.deltaX(0.5);
prism.deltaY(-0.25);
prism.bottomClosed(false);
prism.topClosed(false);

Doc.add(prism);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/3Delements/prismFromPolygon-09.png?raw=true">
</div>

## Prism revolution

The <i>PrismRevolution</i> object takes 3 parameters when it is created: the list of points of the base polygon, the number of sides and the smoothing angle (degrees).<br/>

```javascript
var points = [[0.5, 0.0], [0.75, 0.75], [1.0, 0.0]];

var revolution = new PrismRevolution(points, 5, 30.0);

Doc.add(revolution);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/3Delements/prismRevolution-01.png?raw=true">
</div>

<br/>
The list of points can be replaced by a path.<br/><br/>

```javascript
var path = new Path([]);
path.moveTo([0, 0.572]);
path.lineTo([0, 0]);
path.lineTo([0.051, 0]);
path.bezierC([0.051, 0.063], [0.056, 0.118], [0.077, 0.148]);
path.bezierC([0.102, 0.182], [0.11, 0.22], [0.088, 0.253]);
path.bezierC([0.099, 0.263], [0.104, 0.27], [0.104, 0.286]);
path.bezierC([0.104, 0.303], [0.099, 0.31], [0.088, 0.32]);
path.bezierC([0.11, 0.352], [0.102, 0.39], [0.077, 0.424]);
path.bezierC([0.056, 0.454], [0.051, 0.509], [0.051, 0.572]);
path.lineTo([0, 0.572]);

var revolution = new PrismRevolution(path, 5, 30.0);

Doc.add(revolution);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/3Delements/prismRevolution-02.png?raw=true">
</div>

<br/>
It is possible to display a portion of a prism revolution using the <i>angle</i> method. The angle value must be entered in degrees.<br/><br/>

```javascript
var path = new Path([]);
path.moveTo([0, 0.572]);
path.lineTo([0, 0]);
path.lineTo([0.051, 0]);
path.bezierC([0.051, 0.063], [0.056, 0.118], [0.077, 0.148]);
path.bezierC([0.102, 0.182], [0.11, 0.22], [0.088, 0.253]);
path.bezierC([0.099, 0.263], [0.104, 0.27], [0.104, 0.286]);
path.bezierC([0.104, 0.303], [0.099, 0.31], [0.088, 0.32]);
path.bezierC([0.11, 0.352], [0.102, 0.39], [0.077, 0.424]);
path.bezierC([0.056, 0.454], [0.051, 0.509], [0.051, 0.572]);
path.lineTo([0, 0.572]);

var revolution = new PrismRevolution(path, 5, 30.0);
revolution.angle(200.0);

Doc.add(revolution);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/3Delements/prismRevolution-03.png?raw=true">
</div>

## Revolution

The <i>Revolution</i> object takes 3 parameters when it is created: the list of points of the base polygon, the resolution and the smoothing angle (degrees).<br/>

```javascript
var points = [[0.5, 0.0], [0.75, 0.75], [1.0, 0.0]];

var revolution = new Revolution(points, 32, 30.0);

Doc.add(revolution);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/3Delements/revolution-01.png?raw=true">
</div>

<br/>
The list of points can be replaced by a path.<br/><br/>

```javascript
var path = new Path([]);
path.moveTo([0, 0.572]);
path.lineTo([0, 0]);
path.lineTo([0.051, 0]);
path.bezierC([0.051, 0.063], [0.056, 0.118], [0.077, 0.148]);
path.bezierC([0.102, 0.182], [0.11, 0.22], [0.088, 0.253]);
path.bezierC([0.099, 0.263], [0.104, 0.27], [0.104, 0.286]);
path.bezierC([0.104, 0.303], [0.099, 0.31], [0.088, 0.32]);
path.bezierC([0.11, 0.352], [0.102, 0.39], [0.077, 0.424]);
path.bezierC([0.056, 0.454], [0.051, 0.509], [0.051, 0.572]);
path.lineTo([0, 0.572]);

var revolution = new Revolution(path, 32, 30.0);

Doc.add(revolution);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/3Delements/revolution-02.png?raw=true">
</div>

<br/>
It is possible to display a portion of a prism revolution using the <i>angle</i> method. The angle value must be entered in degrees.<br/><br/>

```javascript
var path = new Path([]);
path.moveTo([0, 0.572]);
path.lineTo([0, 0]);
path.lineTo([0.051, 0]);
path.bezierC([0.051, 0.063], [0.056, 0.118], [0.077, 0.148]);
path.bezierC([0.102, 0.182], [0.11, 0.22], [0.088, 0.253]);
path.bezierC([0.099, 0.263], [0.104, 0.27], [0.104, 0.286]);
path.bezierC([0.104, 0.303], [0.099, 0.31], [0.088, 0.32]);
path.bezierC([0.11, 0.352], [0.102, 0.39], [0.077, 0.424]);
path.bezierC([0.056, 0.454], [0.051, 0.509], [0.051, 0.572]);
path.lineTo([0, 0.572]);

var revolution = new Revolution(path, 32, 30.0);
revolution.angle(200.0);

Doc.add(revolution);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/3Delements/revolution-03.png?raw=true">
</div>

## Extrude curve

The <i>ExtrudeCurve</i> object takes 6 parameters when it is created: the path along which the ribbon is traced, the width of the ribbon, the height of the extrusion, the extrusion axis, the smoothing corner mode, the threshold angle to smooth corner.
When the smoothing corner mode is 0 the corner retains its natural shape.<br/>

```javascript
var path = new Path([]);
path.moveTo([-1.0, 0.0]);
path.bezierQ([-0.3, 0.3], [0.0, 2.0]);
path.bezierQ([0.3, 0.3], [1.0, 0.0]);

var extrusion = new ExtrudeCurve(path, 2.0, 0.1, 'z', 0, 0);

Doc.add(extrusion);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/3Delements/extrudCurve-02.png?raw=true">
</div>

<br/>
A polygon list of points can be used instead of a path.<br/><br/>

```javascript
var points = [[-0.5, 0.0], [0.0, 0.5], [0.5, 0.0]];

var extrusion = new ExtrudeCurve(points, 2.0, 0.1, 'z', 0, 0);

Doc.add(extrusion);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/3Delements/extrudCurve-01.png?raw=true">
</div>

<br/>
Example extruted along the y-axis.<br/><br/>

```javascript
var path = new Path([]);
path.moveTo([-1.0, 0.0]);
path.bezierQ([-0.3, 0.3], [0.0, 2.0]);
path.bezierQ([0.3, 0.3], [1.0, 0.0]);

var extrusion = new ExtrudeCurve(path, 2.0, 0.1, 'y', 0, 0);

Doc.add(extrusion);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/3Delements/extrudCurve-03.png?raw=true">
</div>

<br/>
Example extruted along the x-axis.<br/><br/>

```javascript
var path = new Path([]);
path.moveTo([-1.0, 0.0]);
path.bezierQ([-0.3, 0.3], [0.0, 2.0]);
path.bezierQ([0.3, 0.3], [1.0, 0.0]);

var extrusion = new ExtrudeCurve(path, 2.0, 0.1, 'x', 0, 0);

Doc.add(extrusion);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/3Delements/extrudCurve-04.png?raw=true">
</div>

<br/>
When the smoothing corner mode is 1 the corner is beveled.<br/><br/>

```javascript
var path = new Path([]);
path.moveTo([-1.0, 0.0]);
path.bezierQ([-0.3, 0.3], [0.0, 2.0]);
path.bezierQ([0.3, 0.3], [1.0, 0.0]);

var extrusion = new ExtrudeCurve(path, 2.0, 0.1, 'z', 1, 30.0);

Doc.add(extrusion);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/3Delements/extrudCurve-05.png?raw=true">
</div>

<br/>
When the smoothing corner mode is 2 the corner is rounded.<br/><br/>

```javascript
var path = new Path([]);
path.moveTo([-1.0, 0.0]);
path.bezierQ([-0.3, 0.3], [0.0, 2.0]);
path.bezierQ([0.3, 0.3], [1.0, 0.0]);

var extrusion = new ExtrudeCurve(path, 2.0, 0.1, 'z', 2, 30.0);

Doc.add(extrusion);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/3Delements/extrudCurve-06.png?raw=true">
</div>

<br/>
The width of the ribbon can be replaced by a curve to vary the width of the ribbon.<br/><br/>

```javascript
var path = new Path([]);
path.moveTo([-1.0, 0.0]);
path.bezierQ([-0.3, 0.3], [0.0, 2.0]);
path.bezierQ([0.3, 0.3], [1.0, 0.0]);

var width = new Path([]);
width.moveTo([0.0, 0.01]);
width.bezierC([0.33, 0.2], [0.66, 0.2], [1.0, 0.01]);

var extrusion = new ExtrudeCurve(path, 2.0, width, 'z', 0, 0);

Doc.add(extrusion);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/3Delements/extrudCurve-07.png?raw=true">
</div>

## Pipe from curve

The <i>PipeFromCurve</i> object takes at least 3 parameters when it is created: the path that the pipe will follow and the base shape of the pipe.<br/>

```javascript
var path = new Path([]);
path.moveTo([0.0, 0.0, 0.0]);
path.arc([1.0, 3.0], 0, 0, 0, [1.0, 0.0, 1.0]);
path.arc([1.0, 2.0], 0, 0, 1, [-1.0, 0.0, 2.0]);
path.arc([1.0, 2.0], 0, 0, 0, [2.0, 0.0, 3.0]);

var profile = new Path([]);
profile.moveTo([-0.175, -0.13]);
profile.bezierC([-0.12, -0.195, [-0.05, -0.21], [-0.02, -0.193]);
profile.bezierC([0.06, -0.18], [0.1, -0.15], [0.12, -0.11]);
profile.bezierC([0.25, 0.07], [0.07, -0.04], [0.04, 0.07]);
profile.bezierC([0.003, 0.16], [-0.17, 0.07], [-0.19, 0.01]);
profile.bezierC([-0.2, -0.05], [-0.2, -0.1], [-0.18, -0.14]);

var pipe = new PipeFromCurve(path, profile);

Doc.add(pipe);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/3Delements/pipeFromCurve-01.png?raw=true">
</div>

<br/>
It is possible to add another path as a third parameter to vary the thickness of the pipe.<br/><br/>

```javascript
var path = new Path([]);
path.moveTo([0.0, 0.0, 0.0]);
path.arc([1.0, 3.0], 0, 0, 0, [1.0, 0.0, 1.0]);
path.arc([1.0, 2.0], 0, 0, 1, [-1.0, 0.0, 2.0]);
path.arc([1.0, 2.0], 0, 0, 0, [2.0, 0.0, 3.0]);

var profile = new Path([]);
profile.moveTo([-0.175, -0.13]);
profile.bezierC([-0.12, -0.195, [-0.05, -0.21], [-0.02, -0.193]);
profile.bezierC([0.06, -0.18], [0.1, -0.15], [0.12, -0.11]);
profile.bezierC([0.25, 0.07], [0.07, -0.04], [0.04, 0.07]);
profile.bezierC([0.003, 0.16], [-0.17, 0.07], [-0.19, 0.01]);
profile.bezierC([-0.2, -0.05], [-0.2, -0.1], [-0.18, -0.14]);

var width = new Path([]);
width.moveTo([0.0, 0.01]);
width.bezierC([0.33, 1.0], [0.66, 1.0], [1.0, 0.01]);

var pipe = new PipeFromCurve(path, profile, width);

Doc.add(pipe);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/3Delements/pipeFromCurve-02.png?raw=true">
</div>