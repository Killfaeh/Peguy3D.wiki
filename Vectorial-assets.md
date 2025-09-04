<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/icone-travaux.png?raw=true">
</div>

## Old

In the Assets menu, you can open and manage the vectors assets library.</br>
You can drag and drop SVG files to add assets in the library.</br>

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/raw/main/doc/06-vectorialAssetsLibrary.png">
</div></br>

Then, you can access your vectors assets in the "Vectors assets" tab in the right panel.</br>

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/raw/main/doc/07-vectorialAssetsLibraryQuickAccess.png">
</div></br>

Double click on the asset that interests you.</br>
Then, select one object inside the asset and the type of 3D transformation you want to apply on it.</br>

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/raw/main/doc/08-insertVectorialAsset.png">
</div></br>

Click on the Ok button and the instruction which builds a 3D object from your vectors asset will be pasted in your code.

## New

Certaines courbes sont trop difficiles à tracer en entrant des chiffres à la main et il peut s'avérer plus confortable de les dessiner à la main dans son logiciel de dessin vectoriel préféré. Péguy 3D propose donc une bibliothèque d'assets vectoriels que vous pouvez personnaliser avec vos propres fichiers SVG que vous pourrez réutiliser dans tous vos projets.<br/>

<b>/!\ Notez que l'axe y en 2D est inversé par rapport à la 3D. Vos éléments vectoriels se retrouveront donc la tête en bas une fois importés dans votre projet 3D. Prenez le bien en compte en dessinant vos éléments vectoriels. /!\ </b> <br/>

## Manage assets

In the Assets menu, you can open and manage the vectors assets library.</br>

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/VectorialAssets/vertorial-assets-00.png?raw=true">
</div>

<br/>
You can drag and drop SVG files to add assets in the library.</br><br/><br/>

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/VectorialAssets/vertorial-assets-01.png?raw=true">
</div>

<br/>
Vous pouvez ajouter des métadonnées à chacun de vos assets pour faciliter leur recherche.<br/>
Pour cela, sélectionnez l'asset de votre choix, puis cliquez sur l'icône de crayon en bas à droite.<br/><br/><br/>

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/VectorialAssets/vertorial-assets-02.png?raw=true">
</div>

<br/>
Vous pouvez saisir des mots clé (à séparer avec une virgule) et une description. Cliquez sur Ok pour enregistrer les modifications.<br/><br/><br/>

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/VectorialAssets/vertorial-assets-03.png?raw=true">
</div>

## Insert code

Lorsque votre bibliothèque d'assets vectoriels est alimentée, vous pouvez y accéder dans l'onglet vectorial assets du panneau de droite.<br/>

[image]

<br/>
Recherchez et double cliquez sur l'asset qui vous intéresse et une popup d'options s'affiche.<br/><br/>

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/VectorialAssets/vertorial-assets-13.png?raw=true">
</div>

<br/>
Dans la partie de gauche est affiché un aperçu de l'asset original.<br/>
Dans la partie de droite s'affiche une liste des sous objets de l'asset. Vous devez en sélectionner un en cliquant dessus.<br/>
La liste déroulante "Insert as" vous permet de sélectionner les type d'objet que vous voulez générer à partir de l'objet vectoriel.<br/>
L'option "Convert to code" indique sous quelle forme vous voulez écrire le code. Si l'option est décochée, le code se présentera sous forme d'appel à l'identifiant de l'asset, ce qui rendra votre projet dépendant de votre bibliothèque d'assets, vous ne pourrez donc pas le partager. Si l'option est cochée, l'objet vectoriel sera converti en objet Path, ce qui rendra votre code plus lourd, mais votre projet sera indépendant de votre bibliothèques d'assets et sera partageable.<br/><br/>

Cliquez sur ok et un block de code sera automatiquement collé dans votre projet.<br/><br/>

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/VectorialAssets/vertorial-assets-04.png?raw=true">
</div>

### Polygon

Exemple de polygon généré via un appel d'identifiant.<br/>

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/VectorialAssets/vertorial-assets-05.png?raw=true">
</div>

<br/>
Inserted code.<br/><br/>

```javascript
var polygon = new Polygon();

polygon.loadFromAsset("1703159553020", "17031595530264");
```

<br/>
Exemple de polygon généré via un path autonome.<br/><br/>

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/VectorialAssets/vertorial-assets-06.png?raw=true">
</div>

<br/>
Inserted code.<br/><br/>

```javascript
var wire = new Path([]);

wire.moveTo([430.04740000000004, 74.598]);
wire.bezierC([492.83040000000005, 142.541], [595.9964, 167.90000000000003], [700.7924, 136.166]);
wire.bezierC([781.0034, 111.87599999999999], [730.3594, 297.325], [635.0014, 345.58000000000004]);
wire.bezierC([567.2464, 379.86600000000004], [382.8044, 454.96100000000007], [410.0394, 364.064]);
wire.bezierC([426.92639999999994, 307.70300000000003], [409.9594, 246.613], [376.4934, 200.00800000000004]);
wire.bezierC([308.2164, 104.925], [393.4054, 34.94500000000001], [430.04740000000004, 74.598]);
```

### Path

Exemple de path généré via un appel d'identifiant.<br/>

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/VectorialAssets/vertorial-assets-07.png?raw=true">
</div>

<br/>
Inserted code.<br/><br/>

```javascript
var path = new Path();

path.loadFromAsset("1703159553020", "17031595530264");

path.close();
```

<br/>
Exemple de path généré via un path autonome.<br/><br/>

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/VectorialAssets/vertorial-assets-08.png?raw=true">
</div>

<br/>
Inserted code.<br/><br/>

```javascript
var wire = new Path([]);

wire.moveTo([430.04740000000004, 74.598]);
wire.bezierC([492.83040000000005, 142.541], [595.9964, 167.90000000000003], [700.7924, 136.166]);
wire.bezierC([781.0034, 111.87599999999999], [730.3594, 297.325], [635.0014, 345.58000000000004]);
wire.bezierC([567.2464, 379.86600000000004], [382.8044, 454.96100000000007], [410.0394, 364.064]);
wire.bezierC([426.92639999999994, 307.70300000000003], [409.9594, 246.613], [376.4934, 200.00800000000004]);
wire.bezierC([308.2164, 104.925], [393.4054, 34.94500000000001], [430.04740000000004, 74.598]);
```

### Extrusion

Exemple d'extrusion générée via un appel d'identifiant.<br/>

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/VectorialAssets/vertorial-assets-09.png?raw=true">
</div>

<br/>
Inserted code.<br/><br/>

```javascript
var extrusion = new Extrusion([], 2.0, "z");

extrusion.loadFromAsset("1703159553020", "17031595530264");
```

<br/>
Exemple d'extrusion générée via un path autonome.<br/><br/>

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/VectorialAssets/vertorial-assets-10.png?raw=true">
</div>

<br/>
Inserted code.<br/><br/>

```javascript
var wire = new Path([]);

wire.moveTo([430.04740000000004, 74.598]);
wire.bezierC([492.83040000000005, 142.541], [595.9964, 167.90000000000003], [700.7924, 136.166]);
wire.bezierC([781.0034, 111.87599999999999], [730.3594, 297.325], [635.0014, 345.58000000000004]);
wire.bezierC([567.2464, 379.86600000000004], [382.8044, 454.96100000000007], [410.0394, 364.064]);
wire.bezierC([426.92639999999994, 307.70300000000003], [409.9594, 246.613], [376.4934, 200.00800000000004]);
wire.bezierC([308.2164, 104.925], [393.4054, 34.94500000000001], [430.04740000000004, 74.598]);

var extrusion = new Extrusion(wire.samplePoints(), 2.0, "z");
```

### Revolution

Exemple de revolution générée via un appel d'identifiant.<br/>

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/VectorialAssets/vertorial-assets-11.png?raw=true">
</div>

<br/>
Inserted code.<br/><br/>

```javascript
var revolution = new Revolution([], 32, 30.0);

revolution.loadFromAsset("1703159553020", "17031595530264");
```

<br/>
Exemple de revolution générée via un path autonome.<br/><br/>

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/VectorialAssets/vertorial-assets-12.png?raw=true">
</div>

<br/>
Inserted code.<br/><br/>

```javascript
var wire = new Path([]);

wire.moveTo([430.04740000000004, 74.598]);
wire.bezierC([492.83040000000005, 142.541], [595.9964, 167.90000000000003], [700.7924, 136.166]);
wire.bezierC([781.0034, 111.87599999999999], [730.3594, 297.325], [635.0014, 345.58000000000004]);
wire.bezierC([567.2464, 379.86600000000004], [382.8044, 454.96100000000007], [410.0394, 364.064]);
wire.bezierC([426.92639999999994, 307.70300000000003], [409.9594, 246.613], [376.4934, 200.00800000000004]);
wire.bezierC([308.2164, 104.925], [393.4054, 34.94500000000001], [430.04740000000004, 74.598]);

var revolution = new Revolution(wire.samplePoints(), 32, 30.0);
```
