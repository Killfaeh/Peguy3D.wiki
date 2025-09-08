<!--<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/icone-travaux.png?raw=true">
</div>-->

Some curves are too difficult to draw by entering numbers manually, and it may be easier to draw them by hand in your favorite vector drawing software. Péguy 3D offers a library of vector assets that you can customize with your own SVG files, which you can reuse in all your projects.<br/>

<b>/!\ Note that the y-axis in 2D is reversed compared to 3D. Your vector elements will therefore be upside down once imported into your 3D project. Take this into account when drawing your vector elements. /!\ </b> <br/>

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
You can add metadata to each of your assets to make them easier to find.<br/>
To do this, select the asset of your choice, then click on the pencil icon at the bottom right.<br/><br/><br/>

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/VectorialAssets/vertorial-assets-02.png?raw=true">
</div>

<br/>
You can enter keywords (separated by commas) and a description. Click OK to save your changes.<br/><br/><br/>

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/VectorialAssets/vertorial-assets-03.png?raw=true">
</div>

## Insert code

Once your vector assets library is populated, you can access it in the vector assets tab of the right-hand panel.<br/>

[image]

<br/>
Search for and double-click on the asset you are interested in, and a pop-up window with options will appear.<br/><br/>

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/VectorialAssets/vertorial-assets-13.png?raw=true">
</div>

<br/>
The left side shows a preview of the original asset.<br/>
The right-hand side displays a list of the asset's sub-objects. Select one by clicking on it.<br/>
The <i>Insert as</i> drop-down list allows you to select the type of object you want to generate from the vector object.<br/>
The <i>Convert to code</i> option indicates the format in which you want to write the code. If the option is unchecked, the code will be presented as a call to the asset identifier, which will make your project dependent on your asset library, meaning you will not be able to share it. If the option is checked, the vector object will be converted to a <i>Path</i> object, which will make your code heavier, but your project will be independent of your asset libraries and will be shareable.<br/><br/>

Click OK and a block of code will be automatically pasted into your project.<br/><br/>

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/VectorialAssets/vertorial-assets-04.png?raw=true">
</div>

### Polygon

Example of a polygon generated via an identifier call.<br/>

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
Example of a polygon generated via an autonomous path.<br/><br/>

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

Example of a path generated via an identifier call.<br/>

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
Example of a path generated via a standalone path.<br/><br/>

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

Example of extrusion generated via an identifier call.<br/>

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
Example of extrusion generated via an autonomous path.<br/><br/>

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

Example of a revolution generated via an identifier call.<br/>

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
Example of a revolution generated via an autonomous path.<br/><br/>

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
