<!--<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/icone-travaux.png?raw=true"></br>
</div>-->

Several operations can be applied to the entire scene.<br/>

The most common is to add objects or groups of objects to the scene using the add method in order to display them.<br/>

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
The second is the application of transformations applied to the entire scene.<br/><br/>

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
Finally, it is important to note that for the calculation of objects and curves that are not straight lines, a resolution is selected by default. The higher it is, the smoother the curves will be; the lower it is, the more visible the points will be.<br/>
This resolution default value is 32. You can change it by modifying the value of <i>Doc.resolution</i>.<br/><br/>

Default resolution (32).<br/><br/>

```javascript
var sphere = new Sphere(1.0);

Doc.add(sphere);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/Document/document-03.png?raw=true"></br>
</div>

<br/>
Custom resolution of 6.<br/><br/>

```javascript
Doc.resolution = 6;

var sphere = new Sphere(1.0);

Doc.add(sphere);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/Document/document-04.png?raw=true"></br>
</div>
