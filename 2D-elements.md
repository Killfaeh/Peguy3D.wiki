<!--<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/icone-travaux.png?raw=true">
</div>-->

## Table of Contents

1. [Circle](#circle)
2. [Ellipse](#ellipse)
3. [Ring](#ring)
4. [Square](#square)
5. [Rectangle](#rectangle)
6. [Polygon](#polygon)
7. [Regular polygon](#regular-polygon)
8. [Ribbon from curve](#ribbon-from-curve)

## Circle

The _Circle_ object takes only one parameter when it is created: its radius.

```javascript
var circle = new Circle(1.0);

Doc.add(circle);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/2Delements/circle-01.png?raw=true">
</div>

<br/>
You can draw a portion of a circle by defining an angle in a second step using the <i>angle</i> method. The value must be entered in degrees.<br/><br/>

```javascript
var circle = new Circle(1.0);
circle.angle(200.0);

Doc.add(circle);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/2Delements/circle-02.png?raw=true">
</div>

## Ellipse

The <i>Ellipse</i> object takes 2 parameter when it is created: the radius on the x axis and the radius on the y axis.<br/>

```javascript
var ellipse = new Ellipse(2.0, 1.0);

Doc.add(ellipse);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/2Delements/ellipse-01.png?raw=true">
</div>

<br/>
You can draw a portion of an ellipse by defining an angle in a second step using the <i>angle</i> method. The value must be entered in degrees.<br/><br/>

```javascript
var ellipse = new Ellipse(2.0, 1.0);
ellipse.angle(200.0);

Doc.add(ellipse);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/2Delements/ellipse-02.png?raw=true">
</div>

## Ring

The <i>Ring</i> object takes 2 parameter when it is created: the inner radius and the outer radius. The order of the two parameters does not matter.<br/>

```javascript
var ring = new Ring(0.5, 1.0);

Doc.add(ring);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/2Delements/ring-01.png?raw=true">
</div>

<br/>
You can draw a portion of a ring by defining an angle in a second step using the <i>angle</i> method. The value must be entered in degrees.<br/><br/>

```javascript
var ring = new Ring(0.5, 1.0);
ring.angle(200.0);

Doc.add(ring);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/2Delements/ring-02.png?raw=true">
</div>

## Square

The <i>Square</i> object takes only one parameter when it is created: its size.<br/>

```javascript
var square = new Square(1.0);

Doc.add(square);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/2Delements/square-01.png?raw=true">
</div>

## Rectangle

The <i>Rect</i> object takes 2 parameters when it is created: its size on the x axis and its size on the y axis.<br/>

```javascript
var rect = new Rect(1.0, 0.5);

Doc.add(rect);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/2Delements/rect-01.png?raw=true">
</div>

## Polygon

The <i>Polygon</i> object takes 2 parameters when it is created: the list of 2D points of the polygon and the axis perpendicular to the polygon.<br/>

```javascript
var points = [[-0.75, -0.75], [0.75, -0.75], [0.0, 0.75]];

var polygon = new Polygon(points, 'z');

Doc.add(polygon);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/2Delements/polygon-01.png?raw=true">
</div>

<br/>
Example with y axis.<br/><br/>

```javascript
var points = [[-0.75, -0.75], [0.75, -0.75], [0.0, 0.75]];

var polygon = new Polygon(points, 'y');

Doc.add(polygon);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/2Delements/polygon-02.png?raw=true">
</div>

<br/>
Example with x axis.<br/><br/>


```javascript
var points = [[-0.75, -0.75], [0.75, -0.75], [0.0, 0.75]];

var polygon = new Polygon(points, 'x');

Doc.add(polygon);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/2Delements/polygon-03.png?raw=true">
</div>

## Regular polygon

The <i>RegularPolygon</i> object takes 2 parameters when it is created: its radius and its number of sides.<br/>

```javascript
var polygon = new RegularPolygon(1.0, 5);

Doc.add(polygon);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/2Delements/regularPolygon.png?raw=true">
</div>

## Ribbon from curve

The <i>RibbonFromCurve</i> object takes 5 parameters when it is created: the path along which the ribbon is traced, the width of the ribbon, the perpendicular axis, the smoothing corner mode, the threshold angle to smooth corner.<br/>
When the smoothing corner mode is 0 the corner retains its natural shape.

```javascript
var path = new Path([]);
path.moveTo([-1.0, 0.0]);
path.bezierQ([-0.3, 0.3], [0.0, 2.0]);
path.bezierQ([0.3, 0.3], [1.0, 0.0]);

var ribbon = new RibbonFromCurve(path, 0.1, 'z', 0, 0);

Doc.add(ribbon);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/2Delements/ribbonFromCurve-01.png?raw=true">
</div>

<br/>
When the smoothing corner mode is 1 the corner is beveled.<br/><br/>

```javascript
var path = new Path([]);
path.moveTo([-1.0, 0.0]);
path.bezierQ([-0.3, 0.3], [0.0, 2.0]);
path.bezierQ([0.3, 0.3], [1.0, 0.0]);

var ribbon = new RibbonFromCurve(path, 0.1, 'z', 1, 30.0);

Doc.add(ribbon);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/2Delements/ribbonFromCurve-02.png?raw=true">
</div>

<br/>
When the smoothing corner mode is 2 the corner is rounded.<br/><br/>

```javascript
var path = new Path([]);
path.moveTo([-1.0, 0.0]);
path.bezierQ([-0.3, 0.3], [0.0, 2.0]);
path.bezierQ([0.3, 0.3], [1.0, 0.0]);

var ribbon = new RibbonFromCurve(path, 0.1, 'z', 2, 30.0);

Doc.add(ribbon);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/2Delements/ribbonFromCurve-03.png?raw=true">
</div>

<br />
The width of the ribbon can be replaced by a curve to vary the width of the ribbon.<br/><br/>

```javascript
var path = new Path([]);
path.moveTo([-1.0, 0.0]);
path.bezierQ([-0.3, 0.3], [0.0, 2.0]);
path.bezierQ([0.3, 0.3], [1.0, 0.0]);

var width = new Path([]);
width.moveTo([0.0, 0.01]);
width.bezierC([0.33, 0.2], [0.66, 0.2], [1.0, 0.01]);

var ribbon = new RibbonFromCurve(path, width, 'z', 0, 0);

Doc.add(ribbon);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/2Delements/ribbonFromCurve-04.png?raw=true">
</div>