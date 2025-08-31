<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/icone-travaux.png?raw=true">
</div>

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
10. [Prism revolution](#prism-revolution)
11. [Extrude curve](#extrude-curve)
12. [Revolution](#revolution)
13. [Pipe from curve](#pipe-from-curve)

## Sphere

```javascript
var sphere = new Sphere(1.0);

Doc.add(sphere);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/3Delements/sphere-01.png?raw=true">
</div>

```javascript
var sphere = new Sphere(1.0);
sphere.theta(200.0);

Doc.add(sphere);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/3Delements/sphere-02.png?raw=true">
</div>

```javascript
var sphere = new Sphere(1.0);
sphere.phi(135.0);

Doc.add(sphere);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/3Delements/sphere-03.png?raw=true">
</div>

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

```javascript
var ellipsoid = new Ellipsoid(2.0, 1.0, 0.5);

Doc.add(ellipsoid);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/3Delements/ellipsoid-01.png?raw=true">
</div>

## Cube

```javascript
var cube = new Cube(1.0);

Doc.add(cube);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/3Delements/cube-01.png?raw=true">
</div>

## Cuboid

```javascript
var cuboid = new Cuboid(2.0, 1.0, 0.5);

Doc.add(cuboid);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/3Delements/cuboid-01.png?raw=true">
</div>

## Cylinder

```javascript
var cylinder = new Cylinder(1.0, 0.75, 2.0);

Doc.add(cylinder);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/3Delements/cylinder-01.png?raw=true">
</div>

```javascript
var cylinder = new Cylinder(1.0, 0.75, 2.0);
cylinder.angle(200.0);

Doc.add(cylinder);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/3Delements/cylinder-02.png?raw=true">
</div>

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

```javascript
var cone = new Cone(1.0, 2.0);

Doc.add(cone);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/3Delements/cone-01.png?raw=true">
</div>

```javascript
var cone = new Cone(1.0, 2.0);
cone.angle(200.0);

Doc.add(cone);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/3Delements/cone-02.png?raw=true">
</div>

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

```javascript
var pipe = new Pipe(1.0, 1.5, 1.0, 0.5, 2.0);

Doc.add(pipe);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/3Delements/pipe-01.png?raw=true">
</div>

```javascript
var pipe = new Pipe(1.0, 1.5, 1.0, 0.5, 2.0);
pipe.angle(200.0);

Doc.add(pipe);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/3Delements/pipe-02.png?raw=true">
</div>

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

```javascript
var pyramid = new Pyramid(1.0, 2.0, 5);

Doc.add(pyramid);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/3Delements/pyramid-01.png?raw=true">
</div>

```javascript
var pyramid = new Pyramid(1.0, 2.0, 5);
pyramid.angle(200.0);

Doc.add(pyramid);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/3Delements/pyramid-02.png?raw=true">
</div>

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

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/3Delements/pyramidFromPolygon-01.png?raw=true">
</div>

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/3Delements/pyramidFromPolygon-02.png?raw=true">
</div>

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/3Delements/pyramidFromPolygon-03.png?raw=true">
</div>

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/3Delements/pyramidFromPolygon-04.png?raw=true">
</div>

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/3Delements/pyramidFromPolygon-05.png?raw=true">
</div>

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/3Delements/pyramidFromPolygon-06.png?raw=true">
</div>

## Prism revolution

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/3Delements/prismRevolution-01.png?raw=true">
</div>

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/3Delements/prismRevolution-02.png?raw=true">
</div>

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/3Delements/prismRevolution-03.png?raw=true">
</div>

## Extrude curve

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/3Delements/extrudCurve-01.png?raw=true">
</div>

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/3Delements/extrudCurve-02.png?raw=true">
</div>

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/3Delements/extrudCurve-03.png?raw=true">
</div>

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/3Delements/extrudCurve-04.png?raw=true">
</div>

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/3Delements/extrudCurve-05.png?raw=true">
</div>

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/3Delements/extrudCurve-06.png?raw=true">
</div>

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/3Delements/extrudCurve-07.png?raw=true">
</div>

## Revolution

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/3Delements/revolution-01.png?raw=true">
</div>

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/3Delements/revolution-02.png?raw=true">
</div>

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/3Delements/revolution-03.png?raw=true">
</div>

## Pipe from curve

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/3Delements/pipe-01.png?raw=true">
</div>

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/3Delements/pipe-02.png?raw=true">
</div>

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/3Delements/pipe-03.png?raw=true">
</div>

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/3Delements/pipe-04.png?raw=true">
</div>

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/3Delements/pipe-05.png?raw=true">
</div>