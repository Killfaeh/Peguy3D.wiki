<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/icone-travaux.png?raw=true"></br>
</div>

## Table of Contents

1. [Create points manually](#create-points-manually)
2. [Sample points on curves](#sample-points-on-curves)
3. [Points patterns](#points-patterns)
3. 1. [Grid](#grid)
3. 2. [Fibonnacci](#fibonnacci)
3. 3. [Fibonacci Lattice](#fibonacci-lattice)

Les points ne sont pas des objets affichables mais sont utiles pour diverses opérations : tracer des polygones, tracer des courbes, dupliquer des objets...<br/>

Un point peut être décrit sous 2 formes : <br/>

Sous forme de tableau de nombres flottants pour simplement définir une position.<br/>
Ce tableau peut être de taille 2 (pour la 2D) ou de taille 3 (pour la 3D).<br/>

```javascript
var x = 1.0;
var y = 0.5;
var z = 2.0;

var point = [x, y, z];
```

Sous forme de dictionnaire.<br/>
Cette forme est généralement extraite des courbes avec la méthode "samplePointsWithProperties" et permet d'accompagner le point d'informations utiles pour l'alignement, le lissage ou encore le mapping de textures.<br/>

**point** : Position du point<br/>
**tangent** : Tangente à cette position<br/>
**normal** : Normale à cette position<br/>
**angle** : Angle formé avec le point précédent et le point suivant<br/>
**smooth** : Indique si on doit lisser les normales de l'objet que l'on génère<br/>
**t** : Position le long de la courbe dont le point est extrait.

```javascript
var point = {
    point: [0.0, 0.0, 0.0], 
    tangent: [1.0, 0.0, 0.0],
    normal: [0.0, 0.0, 1.0],
    angle: Math.PI,
    smooth: false,
    t: 0.5
};
```

## Create points manually

Vous pouvez créer vos listes de points manuellement dans des tableaux.<br/>

```javascript
var sphere = new Sphere(0.5);

var points = [[-1.0, -1.0, -1.0], [1.0, -1.0, -1.0], [1.0, 1.0, -1.0], [-1.0, 1.0, -1.0],
				[-1.0, -1.0, 1.0], [1.0, -1.0, 1.0], [1.0, 1.0, 1.0], [-1.0, 1.0, 1.0]];

var spheres = sphere.instancesToPoints(points);

Doc.add(spheres);
```

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/icone-travaux.png?raw=true"></br>
</div>

## Sample points on curves

### Simple way

### With tangent and normal information

## Points patterns

Concept<br/>

### Grid

Base.<br/>

Quinconce.<br/>

Random.<br/>

Seed.<br/>

2D<br/>

### Fibonnacci

**On 2D disc**

Mode cercle.<br/>

Mode ellipse.<br/>

Random.<br/>

Seed.<br/>

Align.<br/>

**On 3D sphere**

Mode sphere.<br/>

Mode ellipsoïde.<br/>

Random.<br/>

Seed.<br/>

Align.<br/>

<!--### Fibonacci Lattice

Base.<br/>

Random.<br/>

Seed.<br/>

Align.<br/>-->