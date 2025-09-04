<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/icone-travaux.png?raw=true"></br>
</div>

Au fur et à mesure que vous utiliserez Péguy 3D, vous créerez des fonctionnalités personnalisées que vous voudrez réutiliser dans plusieurs projets.<br/>
Copier coller vos fonctions d'un projet à l'autre n'est pas pratique. C'est pourquoi Péguy 3D propose un système de plugins pour vous permettre de les stocker dans un seul endroit et les réutiliser autant de fois que vous le souhaitez facilement.<br/>

Tous vos plugins doivent être enregistrés dans le dossier <i>~/Documents/Peguy/3D/PlugIns/</i>, ainsi, ils seront chargés automatiquement à chaque lancement de Péguy 3D.<br/>

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/Plugins/CreatePlugins/plugins-01.png?raw=true"></br>
</div>

<br/>
Vous pouvez créer 2 types de plugins :<br/>
-Les plugins simples qui se composent d'un unique script que vous pouvez écrire depuis n'importe quel éditeur de code (comme <i>simple-script-plugin.js</i> ici).<br/>
-Les plugins complexes, qui sont structurés comme un projet Péguy 3D : un dossier, un fichier project.json, un script main.js et vos autres scripts (comme <i>multi-scripts-plugin</i> ici).<br/><br/>

Dans le cas des plugins complexes, le script main.js n'est pas chargé lorsque le plugin est chargé dans Péguy 3D. N'y écrivez donc pas vos fonctionnalités. Le script main.js des plugins complexes sert à faire des tests lorsque vous êtes en train de les développer. Vous pouvez les exécutez en cliquant sur l'icône en double flèche comme pour un projet classique.<br/><br/>

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/Plugins/CreatePlugins/plugins-02.png?raw=true"></br>
</div>

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/Plugins/CreatePlugins/plugins-03.png?raw=true"></br>
</div>
