<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/icone-travaux.png?raw=true"></br>
</div>

## Table of Contents

1. [Instance](#Instance)
2. [Group](#Group)
3. [Stack](#stack)
4. [Create instances on each point of a list](#create-instances-on-each-point-of-a-list)

## Instance

Les instances permettent d'afficher un même objet plusieurs fois à des positions et tailles différentes au lieu de créer plusieurs objets différents. Cela permet d'économiser de la mémoire.<br/>

[Exemples]

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/GroupsAndInstances/groups-instances-01.png?raw=true"></br>
</div>

## Group

Les groupes permettent de regrouper un ensemble objets (ou groupes) et de leur appliquer des transformations en une seules fois.<br/><br/>

Vous pouvez ajouter des objets à un groupe lors de sa création.<br/>

[Exemple]

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/GroupsAndInstances/groups-instances-02.png?raw=true"></br>
</div>

<br/>
Ou les ajouter après coup.<br/><br/>

[Exemple]

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/GroupsAndInstances/groups-instances-03.png?raw=true"></br>
</div>

## Stack

L'objet Stack est une sorte de groupe qui a la particularité d'empiler automatiquement les objets que vous lui passez en paramètre.<br/>
Il prend 3 paramètres : la liste des objets à empiler, l'axe le long duquel effectuer l'empilement et un drapeau qui indique comment ferrer l'empilement (-1 : côté négatif, 0 centré, 1: côté positif).<br/><br/>

[Exemple]

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/GroupsAndInstances/groups-instances-04.png?raw=true"></br>
</div>

<br/>
Il est possible d'ajouter les éléments après la création de l'objet Stack.<br/><br/>

[Exemple]

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/GroupsAndInstances/groups-instances-05.png?raw=true"></br>
</div>

<br/>
Vous pouvez appliquer des transformations sur un objet Stack comme sur n'importe quel groupe.<br/><br/>

[Exemple]

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/GroupsAndInstances/groups-instances-06.png?raw=true"></br>
</div>

<br/>
Ferrer du côté négatif.<br/><br/>

[exemple]

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/GroupsAndInstances/groups-instances-07.png?raw=true"></br>
</div>

<br/>
Centrer.<br/><br/>

[Exemple]

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/GroupsAndInstances/groups-instances-08.png?raw=true"></br>
</div>

<br/>
Aligner le long de l'axe x.<br/><br/>

[Exemple]

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/GroupsAndInstances/groups-instances-09.png?raw=true"></br>
</div>

<br/>
Aligner le long de l'axe y.<br/><br/>

[Exemple]

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/GroupsAndInstances/groups-instances-10.png?raw=true"></br>
</div>

<br/>
Il est possible d'ajouter des groupes à l'objet Stack. Chaque groupe sera traiter comme un objet à part entière.<br/><br/>

[Exemple]

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/GroupsAndInstances/groups-instances-11.png?raw=true"></br>
</div>

<br/>
L'idée de base lorsque j'ai créé cet objet, c'était de pouvoir empiler les étages d'une tour rapidement.

## Create instances on each point of a list

Vous pouvez créer automatiquement des instances sur la base d'une liste de points avec la méthode instancesToPoints que possèdent tous les objets affichables.<br/>

[Exemple]

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/CodingWithPeguy3D/GroupsAndInstances/groups-instances-12.png?raw=true"></br>
</div>
