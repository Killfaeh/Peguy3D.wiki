<!--<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/icone-travaux.png?raw=true"></br>
</div>-->

Paths and other curve-type elements are not displayable elements but serve as guides for drawing other shapes (such as extrusions, revolutions, or pipes, etc.).

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/Path/path-curve-01.jpg?raw=true"></br>
</div>

<br/>
Most 2D elements inherit from the Path object and can therefore also be used as guides for drawing 3D elements (such as circles, ellipses, squares, etc.).<br/><br/>

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/Path/path-curve-02.jpg?raw=true"></br>
</div>

## Table of Contents

1. [Line](#line)
2. [Polyline](#polyline)
3. [Path](#path)

## Line

The <i>Line</i> object takes two parameters when it is created: the starting point and the ending point.<br/>
These points can be either 2D or 3D points. If you enter 2D points, the line will be drawn in the xy plane.<br/>

```javascript
var line = new Line([-1.0, -1.0, 0.0], [1.0, 1.0, 1.0]);

var profile = new Circle(0.1);

var pipe = new PipeFromCurve(line, profile);

Doc.add(pipe);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/Path/path-curve-03.png?raw=true"></br>
</div>

## Polyline

The <i>Polyline</i> object takes a single parameter when it is created: a list of points.<br/>
The <i>Polyline</i> draws straight lines between each point passed as a parameter.<br/>
Points can be either 2D points or 3D points. If you enter 2D points, the figure will be drawn in the <i>xy</i> plane.<br/>

```javascript
var polyline = new Polyline([[-1.0, -1.0, 0.5], [1.0, -1.0, 1.0], [0.0, 1.0, 1.5], [-1.0, -1.0, 2.0]]);

var profile = new Circle(0.1);

var pipe = new PipeFromCurve(polyline, profile);

Doc.add(pipe);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/Path/path-curve-04.png?raw=true"></br>
</div>

## Path

The <i>Path</i> object is a composite curve that can include a sequence of straight lines, elliptical arcs, and Bézier curves.<br/>
It takes a single parameter: the list of portions of the path that are named <i>commands</i>.<br/>
These commands can be written in two forms: as tables or as functions.<br/>

```javascript
var path = new Path([]);
path.moveTo([0.0, 0.0, 0.0]);
path.lineTo([0.5, 0.5, 1.0]);
path.bezierQ([-1.0, 1.0, 2.5], [1.0, -1.2, 5.0]);
path.bezierQ([1.5, -0.5, 6.0], [1.5, 0.0, 8.0]);

var profile = new Circle(0.1);

var pipe = new PipeFromCurve(path, profile);

Doc.add(pipe);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/Path/path-curve-05.png?raw=true"></br>
</div>

<br/>
In table form, the first element indicates the type of command.<br/><br/>

```javascript
var path = new Path([['M', [0.0, 0.0, 0.0]], 
                     ['L', [0.5, 0.5, 1.0]], 
                     ['Q', [-1.0, 1.0, 2.5], [1.0, -1.2, 5.0]], 
                     ['Q', [1.5, -0.5, 6.0], [1.5, 0.0, 8.0]]]);

var profile = new Circle(0.1);

var pipe = new PipeFromCurve(path, profile);

Doc.add(pipe);

```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/Path/path-curve-06.png?raw=true"></br>
</div>

### Move to

The <i>move to</i> command is used to specify the starting point of a path. The first command in the path must always be a <i>move to</i>.<br/>
The <i>move to</i> command takes a single parameter: the starting point of the path.<br/>

```javascript
var path = new Path([]);
path.moveTo([-0.5, -0.75, 0.0]);
```
```javascript
var path = new Path([['M', [-0.5, -0.75, 0.0]]]);
```

### Line to

The <i>line to</i> command is used to draw a straight line between the end point of the previous command and the end point specified with this command. It takes a single parameter: the arrival point.<br/>

```javascript
var path = new Path([]);
path.moveTo([-0.5, -0.75, 0.0]);
path.lineTo([0.5, 0.75, 2.0]);

var profile = new Circle(0.1);

var pipe = new PipeFromCurve(path, profile);

Doc.add(pipe);
```
```javascript
var path = new Path([['M', [-0.5, -0.75, 0.0]], 
                     ['L', [0.5, 0.75, 2.0]]]);

var profile = new Circle(0.1);

var pipe = new PipeFromCurve(path, profile);

Doc.add(pipe);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/Path/path-curve-07.png?raw=true"></br>
</div>

### Quadratic Bézier curve

The quadratic Bézier curve command takes two parameters: the control point that affects the curvature and the end point. The starting point is the end point of the previous command.<br/>

```javascript
var path = new Path([]);
path.moveTo([-0.5, -0.75, 0.0]);
path.bezierQ([1.0, -1.0, 1.0], [0.5, 0.75, 2.0]);

var profile = new Circle(0.1);

var pipe = new PipeFromCurve(path, profile);

Doc.add(pipe);
```
```javascript
var path = new Path([['M', [-0.5, -0.75, 0.0]], 
                     ['Q', [1.0, -1.0, 1.0], [0.5, 0.75, 2.0]]]);

var profile = new Circle(0.1);

var pipe = new PipeFromCurve(path, profile);

Doc.add(pipe);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/Path/path-curve-08.png?raw=true"></br>
</div>

### Cubic Bézier curve

The cubic Bézier curve command takes three parameters: the two control points that affect the curvature and the end point. The starting point is the end point of the previous command.<br/>

```javascript
var path = new Path([]);
path.moveTo([-0.5, -0.75, 0.0]);
path.bezierC([1.0, -1.0, 0.75], [-1.0, 1.0, 1.25], [0.5, 0.75, 2.0]);

var profile = new Circle(0.1);

var pipe = new PipeFromCurve(path, profile);

Doc.add(pipe);
```
```javascript
var path = new Path([['M', [-0.5, -0.75, 0.0]], 
                     ['C', [1.0, -1.0, 0.75], [-1.0, 1.0, 1.25], [0.5, 0.75, 2.0]]]);

var profile = new Circle(0.1);

var pipe = new PipeFromCurve(path, profile);

Doc.add(pipe);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/Path/path-curve-09.png?raw=true"></br>
</div>

### Arc

The arc is a portion of an ellipse. It is the most complex type of command.<br/>
It takes five parameters: the first is a 2D array that specifies the x-radius and y-radius of the ellipse; the second is an angle entered in degrees that specifies the offset of the ellipse's axes relative to the x and y axes; the third is 0 or 1 and specifies whether to draw the portion whose angle is less than 180° (0) or the portion whose angle is greater than 180°, the fourth is 0 or 1 and specifies whether to draw the arc counterclockwise (0) or clockwise (1), and finally, the fifth parameter is a 2D or 3D point that specifies the end point of the arc.<br/>

<br/>
Example without offset of the ellipse axes, portion of an ellipse with an angle less than 180° and counterclockwise direction.<br/><br/>

```javascript
var path = new Path([]);
path.moveTo([-0.5, -0.75, 0.0]);
path.arc([2.0, 1.0], 0, 0, 0, [0.5, 0.75, 0.0]);

var profile = new Circle(0.1);

var pipe = new PipeFromCurve(path, profile);

Doc.add(pipe);
```
```javascript
var path = new Path([['M', [-0.5, -0.75, 0.0]], 
                     ['A', [2.0, 1.0], 0, 0, 0, [0.5, 0.75, 0.0]]]);

var profile = new Circle(0.1);

var pipe = new PipeFromCurve(path, profile);

Doc.add(pipe);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/Path/path-curve-10.png?raw=true"></br>
</div>

<br/>
Example with offset ellipse axes. Parameter 2 applies a rotation around the z-axis.<br/><br/>

```javascript
var path = new Path([]);
path.moveTo([-0.5, -0.75, 0.0]);
path.arc([2.0, 1.0], 20.0, 0, 0, [0.5, 0.75, 0.0]);

var profile = new Circle(0.1);

var pipe = new PipeFromCurve(path, profile);

Doc.add(pipe);
```
```javascript
var path = new Path([['M', [-0.5, -0.75, 0.0]], 
                     ['A', [2.0, 1.0], 20.0, 0, 0, [0.5, 0.75, 0.0]]]);

var profile = new Circle(0.1);

var pipe = new PipeFromCurve(path, profile);

Doc.add(pipe);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/Path/path-curve-11.png?raw=true"></br>
</div>

<!--<br/>
Parameter 2 can also be a table with two numbers: the first indicates the rotation of the ellipse around the z-axis, and the second indicates the rotation around the axis formed by the starting point and the ending point.<br/><br/>

[Exemple]-->

<br/>
Example of a portion with an angle greater than 180°.<br/><br/>

```javascript
var path = new Path([]);
path.moveTo([-0.5, -0.75, 0.0]);
path.arc([2.0, 1.0], 0, 1, 0, [0.5, 0.75, 0.0]);

var profile = new Circle(0.1);

var pipe = new PipeFromCurve(path, profile);

Doc.add(pipe);
```
```javascript
var path = new Path([['M', [-0.5, -0.75, 0.0]], 
                     ['A', [2.0, 1.0], 0, 1, 0, [0.5, 0.75, 0.0]]]);

var profile = new Circle(0.1);

var pipe = new PipeFromCurve(path, profile);

Doc.add(pipe);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/Path/path-curve-12.png?raw=true"></br>
</div>

<br/>
Example of a portion drawn clockwise.<br/><br/>

```javascript
var path = new Path([]);
path.moveTo([-0.5, -0.75, 0.0]);
path.arc([2.0, 1.0], 0, 0, 1, [0.5, 0.75, 0.0]);

var profile = new Circle(0.1);

var pipe = new PipeFromCurve(path, profile);

Doc.add(pipe);
```
```javascript
var path = new Path([['M', [-0.5, -0.75, 0.0]], 
                     ['A', [2.0, 1.0], 0, 0, 1, [0.5, 0.75, 0.0]]]);

var profile = new Circle(0.1);

var pipe = new PipeFromCurve(path, profile);

Doc.add(pipe);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/Path/path-curve-13.png?raw=true"></br>
</div>

### Close

If the last point on the path does not coincide with the starting point entered with the move to command, you can close it with the close command, which will automatically draw a straight line between the two.<br/>

```javascript
var path = new Path([]);
path.moveTo([-0.5, -0.75, 0.0]);
path.bezierQ([1.0, -1.0, 1.0], [0.5, 0.75, 2.0]);
path.close();

var profile = new Circle(0.1);

var pipe = new PipeFromCurve(path, profile);

Doc.add(pipe);
```
```javascript
var path = new Path([['M', [-0.5, -0.75, 0.0]], 
                     ['Q', [1.0, -1.0, 1.0], [0.5, 0.75, 2.0]], 
                     ['Z']]);

var profile = new Circle(0.1);

var pipe = new PipeFromCurve(path, profile);

Doc.add(pipe);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/Path/path-curve-14.png?raw=true"></br>
</div>

### Symetry

The <i>symetry</i> method takes a single parameter: the plane relative to which the symmetrical version of the path object is created.

```javascript
var path = new Path();
path.moveTo([0.0, 0.0, 0.0]);
path.bezierQ([-1.9, 1.0, 0.125], [-2.0, 0.0, 0.25]);
path.bezierQ([-0.2, -1.0, 0.125], [1.0, 0.0, -0.25]);

var symetricPath = path.symetry('yz');

var profile = new Circle(0.1);

var pipe1 = new PipeFromCurve(path, profile);
Doc.add(pipe1);

var pipe2 = new PipeFromCurve(symetricPath, profile);
Doc.add(pipe2);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/Path/path-curve-15.png?raw=true"></br>
</div>

### Reverse

Paths have a direction of travel. Sometimes the direction of travel of a path object is not appropriate. To avoid having to rewrite it in reverse, the path object offers the reverse method.<br/>

```javascript
var path = new Path();
path.moveTo([0.0, 0.0, 0.0]);
path.bezierQ([-1.9, 1.0, 0.125], [-2.0, 0.0, 0.25]);
path.bezierQ([-0.2, -1.0, 0.125], [1.0, 0.0, -0.25]);

var reversePath = path.reverse();

var profile = new Circle(0.1);

var pipe = new PipeFromCurve(reversePath, profile);

Doc.add(pipe);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/Path/path-curve-16.png?raw=true"></br>
</div>

### Repeat

The repeat method allows you to create a repeating pattern. The only parameter specifies the number of times the pattern is repeated.

```javascript
var path = new Path();
path.moveTo([0.0, 0.0, 0.0]);
path.arc([1.0, 3.0], 0, 0, 0, [1.0, 0.0, 1.0]);
path.arc([1.0, 2.0], 0, 0, 1, [-1.0, 0.0, 2.0]);
path.arc([1.0, 2.0], 0, 0, 0, [2.0, 0.0, 3.0]);

var repeatPath = path.repeat(3);

var profile = new Circle(0.1);

var pipe = new PipeFromCurve(repeatPath, profile);
Doc.add(pipe);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/Path/path-curve-17.png?raw=true"></br>
</div>

### Concatenation

You can concatenate multiple <i>Path</i> objects by passing a list of paths as a parameter when creating a new <i>Path</i> object.<br/>
If the end point of the previous path does not coincide with the starting point of the next path, a straight line is created between the two.

```javascript
var part1 = new Path([]);
part1.moveTo([0.066, 0.27, 0.0]);
part1.bezierC([-0.06, 0.06, 0.0], [0.13, -0.06, 0.0], [0.27, 0.09, 0.0]);

var part2 = new Path([]);
part2.moveTo([0.45, 0.134, 0.0]);
part2.bezierC([0.67, 0.016, 0.0], [0.8, 0.12, 0.0], [0.59, 0.35, 0.0]);

var part3 = new Path([]);
part3.moveTo([0.43, 0.51]);
part3.bezierC([0.37, 0.76, 0.0], [0.11, 0.71, 0.0], [0.15, 0.45, 0.0]);

var path = new Path([part1, part2, part3]);

var profile = new Circle(0.01);

var pipe = new PipeFromCurve(path, profile);
Doc.add(pipe);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/Path/path-curve-18.png?raw=true"></br>
</div>
