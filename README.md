<p align="center">
    <img src="https://raw.githubusercontent.com/jagenjo/webglstudio.js/master/press/images/logo.png" alt="WebGLStudio">
</p>

WebGLStudio is an open-source, browser-based 3D graphics suite. You can edit scenes and materials, design effects and shaders, code behaviours, and share your work - all within a browser using standard web technologies.

Some important WebGLStudio features:

 * A full 3D graphics engine ([LiteScene.js](https://github.com/jagenjo/litescene.js)) that supports multiple lights, shadowmaps, realtime reflections, custom materials, postFX, skinning, animation, and much more.
 * An easily extended, component-based system for controlling the rendering pipeline and interaction event hooks 
 * An easy to use, what you see is what you get (WYSIWYG) editor that provides a single interface for all coding, graph compositing and timeline features.
 * A graph editor for controlling behaviours, shaders and post-processing effects, using [LiteGraph.js](https://github.com/jagenjo/litegraph.js).
 * Supports the [LiteFileSystem.js](https://github.com/jagenjo/litefilesystem.js), a virtual file system that allows drag-and-drop storage of resources on the web, with configurable quotas, users and shared folders.
 * Export and share your work by sending a single link.

For more information, visit http://webglstudio.org

![Interface](press/images/interface.jpg "Interface")

Features missing:
* Mesh editing, you cannot select faces and move them
* Support for FBX, it has some sort of support but not fully functional
* Physics


Installing
----------

First you need to have xampp installed for easiest way to set up. Then go to phpmyadmin at  `http://localhost/phpmyadmin/`  (make sure to have Apache and MySQL in the xampp control panel started)and create a new db by clicking at new on left side in panel and the name of the db will be `webglstudio_db`.
Then clone the repo:

```
git clone https://github.com/XKFS/webglstudio.git

```
After that, go to the editor,
```
cd webglstudio/editor
```
Now run the php server

```
php -S localhost:8080
```
Login to admin:
Username: `admin`
Password: `admin`
Now you are ready to go...