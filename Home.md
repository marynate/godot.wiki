Welcome to the Godot Engine documentation center. The aim of these pages is to provide centralized access to all documentation-related materials.

_At the moment documentation for Godot is been migrated from http://www.godotengine.org/wiki/_

## Quick Jumps

| [_FAQ_](#faq)| [Download](#download) | [Tutorials](#tutorials) | [Scripts](#scripts) | [Reference](#reference) | [Asset Pipeline](#asset_pipeline) | [Advanced](#advanced) |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |

***

<a name="download" />
## Downloads


`<embed :latest_build/>` 

#### Executables:


*  [Mac OSX 32 bits.](http://www.godotengine.org/builds/release/GodotOSX32.zip)
*  [Windows 32 bits.](http://www.godotengine.org/builds/release/godot_win32.exe)
*  [Windows 64 bits.](http://www.godotengine.org/builds/release/godot_win64.exe) 
*  [Linux X11, 64 bits.](http://www.godotengine.org/builds/release/godot_x11.64)
*  [Linux Server (Headless), 64 bits.](http://www.godotengine.org/builds/release/godot_server.64)

**NOTICE:** iOS deployment target will be available the coming weeks.

**NOTICE:** Godot requires at least OpenGL 2.1 support to run the editor; older Intel GPUs might not work.

**NOTICE:** if opening demos from the project manager does not work under Linux, decompress the binary with the command: `upx -d godot_x11.64`

#### Demos:

* [Demos & Examples](http://www.godotengine.org/builds/demos/godot_demos.zip)

#### Export Templates:

* [Export Templates](http://www.godotengine.org/builds/templates/export_templates.zip) (needed to export to all platforms)

<a name="tutorials" />
## Tutorials

####  Basic (Step by Step)

 1.  [ Scenes and Nodes](tutorial_scene)
 2.  [Scripting](tutorial_scripting)
 3.  [Scripting (Continued)](tutorial_scripting_2)
 4.  [Creating a 2D Game](tutorial_2d)
 5.  [GUI Introduction](tutorial_gui)
 6.  [Creating a Splash Screen](tutorial_splash)
 7.  [Animation](tutorial_animation)
 8.  [Resources](tutorial_resources)
 9.  [File System](tutorial_fs)
 10.  [SceneMainLoop](tutorial_scene_main_loop)
 11.  [Singletons (Autoload)](tutorial_singletons)

#### Intermediate

 * [GUI Control Repositioning](tutorial_gui_repositioning)
 * [_GUI Skinning_](tutorial_gui_skinning)
 * [ _Physics Engine (2D)_](tutorial_physics_2d)
 * [_Cut-Out Animation_](tutorial_cutout)
 * [ _Creating a 3D game_](tutorial_3d) 
 * [_Using the AnimationTreePlayer_](tutorial_animation_tree)
 * [_Supporting Multiple Languages_](tutorial_localization)
 * [_Creating Resizable GUIs Efficiently_](tutorial_resizable_gui)

#### Advanced

 * [_Servers (Low Levl API)_](tutorial_servers)
 * [_Paths_](paths)
 * [_Thread Safety_](thread_safety) - Using Multiple Threads.
 * [_Memory_](memory) - Memory model and administration.

#### Editor Plug-Ins

 * [_Editor Plugin_](editor_plugin) - Writing an editor extension.
 * [_Editor Plugin_](editor_res_node) - Writing a Resource or Node editor extension.
 * [_Editor Import-Export_](editor_import) - Writing an editor import-export extension.
 * [_Editor Scene Loader_](editor_scene_loader) - Writing a scene format loader.
 * [_Editor 3D Import_](editor_import_3d) - Writing a script for customizing imported 3D scenes.

<a name="scripts" />
## Scripts

Collection of scripts used in Godot engine. All scripts/codes posted here should follow [_script template_](script_template_v1), and all scripts/codes are assumed released under same MIT license of Godot Engine.

<a name="reference" />
## Reference

#### Class List

 * [_Alphabetical Class List_](class_list/class_list) - List of classes in alphabetical order.
 * [_Categorized Class List_](class_list/category) - List of classes organized by category.
 * [_Inheritance Class Tree_](class_list/inheritance) - List of classes organized by inheritance.
 * [_Relevant Classes_](relevant_classes) - List of the most relevant classes to learn first.

#### Languages

 * [GDScript](gdscript) - Built-in, simple, flexible and efficient scripting language.
 * [Squirrel](squirrel) - Optional, more complex scripting language. **[DEPRECATED]**
 * [Shader](shader) - Built-in, portable, shader language.
 * [Locales](locales) - List of supported locale strings.

<a name="asset_pipeline" />
## Asset Pipeline

#### Import

 * [Import Process](import_process) - The import process described.
 * [Importing Textures](import_textures) - Importing textures.
 * [_Importing 3D_](import_3d) - Importing 3D scenes.
 * [Importing Fonts](import_fonts) - Importing fonts.
 * [Importing Audio Samples](import_samples) - Importing audio samples.
 * [Importing Translations](import_translation) - Importing translations.

#### Export

 * [Export](export) - Exporting Projects.
 * [One Click Deploy](one_click_deploy) - One Click Deploy.
 * [PC](export_pc) - Exporting for PC (Mac, Windows, Linux).
 * [Android](export_android) - Exporting for Android.
 * [_BlackBerry 10_](export_bb10) - Exporting for BlackBerry 10.
 * [iOS](export_ios) - Exporting for iOS.
 * [_NaCL_](export_nacl) - Exporting for Google Native Client.
 * [_HTML5_](export_html5) - Exporting for HTML5 (using asm.js).
 * [_Consoles_](export_consoles) - Exporting for consoles (PS3, PSVita, etc).

####  Basic (Step by Step)
<a name="advanced" />
## Advanced

[Advanced Topics](advanced) - (C++ Programming, File Formats, Porting, etc).