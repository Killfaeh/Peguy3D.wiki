<!--<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/icone-travaux.png?raw=true"></br>
</div>-->

Transformations allow you to move, rotate, or even resize objects or groups of objects.<br/>
There are three types of transformations: translation, rotation, and scaling.<br/>
Transformations are represented as objects that can be added to objects or groups using the <i>add</i> method.<br/>
You can apply as many transformations as you want to the same object or group.

## Table of Contents

1. [Translation](#translation)
2. [Rotation](#rotation)
3. [Scale](#scale)
4. [Apply transformations to a group or to the scene](#apply-transformations-to-a-group-or-to-the-scene)

## Translation

The Translation object takes three parameters: the displacement along the x-axis, the displacement along the y-axis, and the displacement along the z-axis.<br/>

```javascript
var cube = new Cube(1.0);

cube.add(new Translation(0.5, 0.75, 1.5));

Doc.add(cube);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/Transformations/transformations-01.png?raw=true"></br>
</div>

## Rotation

The rotation object takes two parameters: the rotation angle (in degrees) and the axis around which to rotate.<br/>

```javascript
var cube = new Cube(1.0);

cube.add(new Rotation(45.0, 'z'));

Doc.add(cube);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/Transformations/transformations-02.png?raw=true"></br>
</div>

<br/>
Rotation around the y-axis.<br/><br/>

```javascript
var cube = new Cube(1.0);

cube.add(new Rotation(45.0, 'y'));

Doc.add(cube);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/Transformations/transformations-03.png?raw=true"></br>
</div>

<br/>
Rotation around the x-axis.<br/><br/>

```javascript
var cube = new Cube(1.0);

cube.add(new Rotation(45.0, 'x'));

Doc.add(cube);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/Transformations/transformations-04.png?raw=true"></br>
</div>

## Scale

The Scale object can take one or three parameters.<br/><br/>

If you enter only one parameter, the same resizing will be applied to all three axes (x, y, and z).<br/>

```javascript
var cube = new Cube(1.0);

cube.add(new Scale(2.0));

Doc.add(cube);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/Transformations/transformations-05.png?raw=true"></br>
</div>

<br/>
If you enter three parameters, the first specifies the scaling along the x-axis, the second specifies the scaling along the y-axis, and the third specifies the scaling along the z-axis.<br/><br/>

```javascript
var cube = new Cube(1.0);

cube.add(new Scale(0.5, 2.0, 0.75));

Doc.add(cube);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/Transformations/transformations-06.png?raw=true"></br>
</div>

## Apply transformations to a group or to the scene

Transformations are not only applicable to objects. They can be applied to a group or to the entire scene.<br/><br/>

Case of a group.<br/>

```javascript
var cube = new Cube(1.0);
cube.add(new Translation(2.0, 2.0, 0.0));

var sphere = new Sphere(1.0);
sphere.add(new Translation(2.0, -2.0, 0.0));

var cylinder = new Cylinder(1.0, 0.75, 2.0);
cylinder.add(new Translation(-2.0, -2.0, 0.0));

var cone = new Cone(1.0, 2.0);
cone.add(new Translation(-2.0, 2.0, 0.0));

var group = new Group([cube, sphere, cylinder, cone]);

group.add(new Translation(0.0, 0.0, 1.0));
group.add(new Scale(0.5, 0.25, 0.75));

Doc.add(group);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/Transformations/transformations-07.png?raw=true"></br>
</div>

<br/>
Case of the entire scene.<br/><br/>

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
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/Transformations/transformations-08.png?raw=true"></br>
</div>
