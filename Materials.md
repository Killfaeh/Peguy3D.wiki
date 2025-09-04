<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/icone-travaux.png?raw=true"></br>
</div>

Vous pouvez créer des matériaux et les appliquer à vos objets. Ils sont simples mais vous permettent de dégrossir le travail si vous voulez en créer de plus évolués dans un autre logiciel de 3D après export. Il ne vous restera qu'à les modifier sans avoir à perdre du temps à les attribuer.<br/><br/>

L'objet Material ne prend qu'un seul paramètre à sa création : son nom.<br/>
Vous pouvez changer sa couleur de base avec la méthode baseColor. Les couleurs sont définies par des tableau de 3 nombres flottant dont la valeur va de 0.0 (noir) à 1.0 (blanc). Le premier nombre correspond au rouge, le second au vert et le troisième au bleu.<br/>
La méthode specular permet de renseigner l'intensité des reflets. (0.0 pour un objet matte, jusqu'à 400.0 ou 500.0 pour les objets brillants. Il n'y a pas vraiment de limite, mais au-delà le reflet ne se voit plus tellement il est petit).<br/>
La méthode specularColor permet de définir la couleur du reflet spéculaire.<br/>

Exemple d'objet matte rouge.<br/>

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
Exemple d'objet rouge brillant avec reflet blanc.<br/><br/>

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
Exemple d'objet rouge brillant avec reflet jaune.<br/><br/>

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