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
Sous la forme tableau, le premier élément indique le type d'opération.

[2 exemples complets]

### Move to

### Line to

### Quadratic Bézier curve

### Cubic Bézier curve

### Arc

L'arc est une portion d'ellipse. C'est le type d'opération le plus complexe.<br/>
Il prend 5 paramètres : le premier est un tableau 2D qui renseigne le rayon en x et le rayon en y de l'ellipse, le second est un angle entrée en degrés qui renseigne le décale des axes de l'ellipse par rapport aux axes x et y, le troisième vaut 0 ou 1 et renseigne si on dessine la portion dont l'angle est inférieur à 180° (0) ou la portion dont l'angle est supérieur à 180°, le quatrième vaut 0 ou 1 et renseigne si on trace l'arc dans le sens anti-horaire (0) ou dans le sens horaire (1), et enfin, le cinquième paramètre est un point 2D ou 3D qui renseigne le point d'arrivé de l'arc.<br/>

[Exemple de code]

<br/>
Exemple sans décalage des axes de l'ellipse.<br/><br/>

[Exemple]

<br/>
Exemple avec décalage des axes de l'ellipse. Le paramètre 2 applique une rotation autour de l'axe z.<br/><br/>

[Exemple]

<br/>
Le paramètre 2 peut aussi être un tableau à 2 nombres : le premier renseigne la rotation de l'ellipse autour de l'axe z, le second renseigne la rotation autour de l'axe constitué par le point de départ et le point d'arrivée.<br/><br/>

[Exemple]

<br/>
Exemple de portion dont l'angle est inférieur à 180°.<br/><br/>

[Exemple]

<br/>
Exemple de portion dont l'angle est supérieur à 180°.<br/><br/>

[Exemple]

<br/>
Exemple de portion dessinée dans le sens anti-horaire<br/><br/>

[Exemple]

<br/>
Exemple de portion dessinée dans le sens horaire<br/><br/>

[Exemple]

### Close

Si le dernier point d'arrivé du chemin ne coïncide pas avec le point de départ entré avec la commande move to, vous pouvez le fermer avec la commande close qui tracera automatiquement une ligne droite entre les deux.<br/>

[Exemple de code]