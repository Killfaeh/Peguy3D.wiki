<!--<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/icone-travaux.png?raw=true"></br>
</div>-->

As you use Péguy 3D, you will create custom features that you will want to reuse in multiple projects.<br/>
Copying and pasting your functions from one project to another is not practical. That's why Péguy 3D offers a plugin system that allows you to store them in one place and reuse them as many times as you want with ease.<br/>

All your plugins must be saved in the folder <i>~/Documents/Peguy/3D/PlugIns/</i>, so that they will be loaded automatically each time Péguy 3D is launched.<br/>

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/Plugins/CreatePlugins/plugins-01.png?raw=true"></br>
</div>

<br/>
You can create two types of plugins:<br/>
-Simple plugins that consist of a single script that you can write from any code editor (such as <i>simple-script-plugin.js</i> here).<br/>
-Complex plugins, which are structured like a Péguy 3D project: a folder, a project.json file, a main.js script, and your other scripts (such as <i>multi-scripts-plugin</i> here).<br/><br/>

In the case of complex plugins, the main.js script is not loaded when the plugin is loaded into Péguy 3D. Therefore, do not write your features there.<br/>
The main.js script for complex plugins is used to run tests while you are developing them. You can run them by clicking on the double arrow icon, just like for a standard project.<br/>

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/Plugins/CreatePlugins/plugins-02.png?raw=true"></br>
</div>

<div align="center">
<img src="https://github.com/Killfaeh/Peguy3D/blob/main/Wiki/Plugins/CreatePlugins/plugins-03.png?raw=true"></br>
</div>
