<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/icone-travaux.png?raw=true"></br>
</div>

Les transformations permettent de déplacer, faire pivoter ou même redimensionner des objets ou des groupes d'objets.<br/>
Il existe 3 types de transformations : la translation, la rotation et le changement d'échelle.<br/>
Les transformation se présentent sous forme d'objets que l'on peut ajouter au objets ou groupes via la méthode add.<br/>
Vous pouvez cumuler autant de transformations que vous voulez sur un même objet ou un même groupe.

## Table of Contents

1. [Translation](#translation)
2. [Rotation](#rotation)
3. [Scale](#scale)
4. [Appliquer les transformations à un groupe ou au document](#appliquer-les-transformations-à-un-groupe-ou-au-document)

## Translation

L'objet Translation prend 3 paramètres : le déplacement le long de l'axe x, le déplacement le long de l'axe y et le déplacement le long de l'axe z.<br/>

[Exemple]

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/Transformations/transformations-01.png?raw=true"></br>
</div>

## Rotation

L'objet rotation prend 2 paramètres : l'angle de rotation (en degrés) et l'axe autour duquel effectuer la rotation.<br/>

[Exemple]

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/Transformations/transformations-02.png?raw=true"></br>
</div>

<br/>
Rotation autour de l'axe y.<br/><br/>

[Exemple]

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/Transformations/transformations-03.png?raw=true"></br>
</div>

<br/>
Rotation autour de l'axe x.<br/><br/>

[Exemple]

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/Transformations/transformations-04.png?raw=true"></br>
</div>

## Scale

L'objet Scale peut prendre un ou 3 paramètres.<br/><br/>

Si vous n'entrer qu'un seul paramètre, le même redimensionnement sera appliqué sur les trois axes (x, y et z).<br/>

[Exemple]

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/Transformations/transformations-05.png?raw=true"></br>
</div>

<br/>
Si vous entrez 3 paramètres, le première renseigne la mise à l'échelle selon l'axe x, le second renseigne la mise à l'échelle selon l'axe y et le troisième renseigne la mise à l'échelle selon l'axe z.<br/><br/>

[Exemple]

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/Transformations/transformations-06.png?raw=true"></br>
</div>

## Appliquer les transformations à un groupe ou au document

Les transformations ne sont pas applicable uniquement aux objets. Elles peuvent être appliquées à un groupe ou au document entier.<br/><br/>

Cas d'un groupe.<br/>

[Exemple]

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/Transformations/transformations-07.png?raw=true"></br>
</div>

<br/>
Cas du document entier.<br/><br/>

[Exemple]

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/Transformations/transformations-08.png?raw=true"></br>
</div>
