<!--<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/icone-travaux.png?raw=true"></br>
</div>-->

You can create materials and apply them to your objects. They are simple but allow you to rough out your work if you want to create more advanced shders in another 3D software program after exporting. All you have to do is modify them without wasting time assigning them.<br/><br/>

The <i>Material</i> object takes only one parameter when it is created: its name.<br/>
You can change its base color using the <i>baseColor</i> method. Colors are defined by tables of 3 floating point numbers ranging in value from 0.0 (black) to 1.0 (white). The first number corresponds to red, the second to green, and the third to blue.<br/>
The <i>specular</i> method allows you to specify the intensity of reflections. (0.0 for a matte object, up to 400.0 or 500.0 for shiny objects. There isn't really a limit, but beyond that point, the reflection is so small that it can no longer be seen.)<br/>
The <i>specularColor</i> method allows you to define the color of the specular reflection.<br/>

Example of a red matte object.<br/>

```javascript
var material = new Material('material-name');
material.baseColor([1.0, 0.0, 0.0]);
material.specularColor([1.0, 1.0, 1.0]);
material.specular(0.0);

var sphere = new Sphere(1.0);

sphere.material(material);

Doc.add(sphere);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/Materials/materials-01.png?raw=true"></br>
</div>

<br/>
Example of a shiny red object with a white reflection.<br/><br/>

```javascript
var material = new Material('material-name');
material.baseColor([1.0, 0.0, 0.0]);
material.specularColor([1.0, 1.0, 1.0]);
material.specular(10.0);

var sphere = new Sphere(1.0);

sphere.material(material);

Doc.add(sphere);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/Materials/materials-02.png?raw=true"></br>
</div>

<br/>
Example of a shiny red object with a yellow reflection.<br/><br/>

```javascript
var material = new Material('material-name');
material.baseColor([1.0, 0.0, 0.0]);
material.specularColor([1.0, 1.0, 0.0]);
material.specular(10.0);

var sphere = new Sphere(1.0);

sphere.material(material);

Doc.add(sphere);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/Materials/materials-03.png?raw=true"></br>
</div>