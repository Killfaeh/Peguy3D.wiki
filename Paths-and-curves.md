<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/icone-travaux.png?raw=true"></br>
</div>

Les chemins et autres éléments de type courbe ne sont pas des éléments affichable à proprement parler mais servent de guide pour dessiner d'autres formes (comme des extrusions, des révolutions ou des tuyaux...).

[Captures d'exemples]

La plupart des éléments 2D héritent de l'objet Path et peuvent donc aussi servir de guide pour dessiner des éléments 3D (comme le cercle, l'ellipse ou le carré...).

[Captures d'exemples]

## Table of Contents

1. [Line](#line)
2. [Polyline](#polyline)
3. [Path](#path)

## Line

L'objet <i>Line</i> prend 2 paramètres à sa création : le point de départ et le point d'arrivé.<br/>
C'est points peuvent aussi bien être des points 2D que des points 3D. Si vous entrez des points 2D, la ligne sera dessinée dans le plan xy.<br/>

[Code]

[Capture]

## Polyline

L'objet <i>Polyline</i> prend un seul paramètre à sa création : une liste de points.<br/>
Le polyline dessine des lignes droites entre chaque points passé en paramètre.<br/>
Les points peuvent aussi bien être des points 2D que des points 3D. Si vous entrez des points 2D, la figure sera dessinée dans le plan xy.<br/>

[Code]

[Capture]

## Path

L'objet <i>Path</i> est une courbe composite qui peut comporter une suite de ligne droite, d'arc d'ellipse et de courbes de Bézier.<br/>
Il prend un seul paramètre : la liste de portions du chemin qui sont nommées "operations".<br/>
Ces opérations peuvent être écrites sous 2 formes : sous forme de tableaux ou sous forme de fonctions.<br/>

[2 exemples complets]

### Move to

### Line to

### Quadratic Bézier curve

### Cubic Bézier curve

### Arc

L'arc est une portion d'ellipse. C'est le type d'opération le plus complexe.<br/>

### Close