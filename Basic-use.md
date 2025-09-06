Here is how looks the interface.</br>

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/Start/BasicUse/interface-01.png?raw=true">
</div></br>

A Péguy 3D project is a directory containing a file named project.json and a file named main.js. 
If you add new scripts to the project, they will be saved in this directory.</br>

To open an existing project, you have to open the project.json file of the project.</br>
To test your program, you just need to click on the left top double arrow.</br>
You can export the result in a Wavefront (.obj) or Collada (.dae) file.</br>
The quick code panel at right help you to write your code faster. 
Double click on the label or simple click on the copy/paste icon of the row which interests you and a code block will be pasted in your code.</br>

To add a script in your project, you have to click on the add file icon on the left top, near the double arrow. </br>

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/Start/BasicUse/interface-03.png?raw=true">
</div></br>

Then, enter a name and click on the Ok button.</br>

A common use of the multiscript approach is to create all materials used in the project and store them appart.</br>

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/Start/BasicUse/interface-02.png?raw=true">
</div>

<br/>
Les scripts autres que main.js pouvant être exécutés dans un ordre aléatoire, il est recommandé de n'y lancer aucune exécution de fonction et de n'y écrire que des déclarations de variables et de fonctions. L'exécution des fonctions doit être lancée dans main.js qui s'exécute après tous les autres scripts.

<!-- Then, to use others scripts in the project call them with the instruction loadScript('name-of-the-script'); for each additional script in the main script.</br> -->

<!-- Plus besoin de l'instruction loadScript -->

<!-- <div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/raw/main/doc/05-includeScript.png">
</div></br> -->
