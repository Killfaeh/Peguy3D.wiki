<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/icone-travaux.png?raw=true"></br>
</div>

Vous pouvez créer des matériaux et les appliquer à vos objets. Ils sont simples mais vous permettent de dégrossir le travail si vous voulez en créer de plus évolués dans un autre logiciel de 3D après export. Il ne vous restera qu'à les modifier sans avoir à perdre du temps à les attribuer.<br/>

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