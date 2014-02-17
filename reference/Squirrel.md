###  Introduction 

Squirrel is a nice scripting language. It's sort of a mix between Lua, Java and JavaScript and ends up being easy to learn for most programmers. It has more language features than GDScript but it's also slower, more limited and not as well integrated. This guide will explain how Squirrel is integrated to Godot and all the quirks that are needed to know in order to use it properly.

###  Enabling Squirrel 

Squirrel may not be enabled by default in a Godot build. To enable it, execute SCons with the following parameters:

```
shell$ scons squirrel=yes `<target_binary>
```

###  Documentation 

Godot utilizes Squirrel 2.2. Documentation can be found at: [http://squirrel-lang.org/#{](http://squirrel-lang.org/%5C#documentation)documentation}

### Class Files 

Unless writing a library, Godot expects a class for scripting an object. Since a Squirrel source file can contain many classes, the main class must be returned. The following is an example of extending a button:

```
class MyButton extends Button {


    constructor() {
        // ALWAYS call parent constructor
        Button.constructor() 
    }
}

return MyButton // main class returned
```

Additionally, classes are all copied to the root table, so all class names in scripts must be different if they are attempted to be loaded simultaneously. The same can be said for any other globals declared in the script.

Finally, squirrel scripts must be saved with the .nut or .sq extensions (both are recognized).

###  Including Other Scripts 

Other scripts can be included with the include() directive. Full and relative paths are supported. When included, the classes and globals are moved to the root table, so they become immediately available. Constants, however, are only inlined in the current class on load, so Squirrel does not make them available. Example of including scripts:

`<``
include("my_button.nut") # // relative to current script, expected to be in the same path
include("res://buttons/my_button.nut") // using resource path
```

###  Built-In Types 

There are some small differences between the Built-In types in Godot and the ones in Squirrel, so the documentation will not match. The differences are documented here.

An attempt will be made to document everything here,but if in doubt about bindings on built-in types, you can always take a loot at the bindings source file in script/squirrel/sq_bind_types.cpp.

Built-In Types in Squirrel are passed by reference (unlike by value like in GD). They also don��t need to be freed.

####  AABB 

"pos", "size" and "end" are not available Use get_pos()/set_pos and get_size()/set_size().

####  InputEvent 

InputEvent is a single datatype and contains everything. Use only the fields meant for the event type:

`<code>`//for mouse motion and button
int mouse_x
int mouse_y
int mouse_button_mask
int mouse_global_x
int mouse_global_y

//for mouse button

int mouse_button_index
bool mouse_button_pressed
bool mouse_button_doubleclick

//for mouse motion

int mouse_motion_x
int mouse_motion_y

//for keyboard

int key_scancode
int key_unicode
bool key_pressed
bool key_echo

//for keyboard and mouse

bool mod_alt
bool mod_shift
bool mod_meta
bool mod_control

//joy button

int joy_button_index
bool joy_button_pressed

//joy axis

int joy_axis
float joy_axis_value

//screen drag and touch

int screen_index
int screen_x
int screen_y

//screen touch

int screen_index

//action

int action_id
bool action_pressed`</code>`
####  Matrix3 

x,y,z member vectors are not available. Use get_row() and set_row() instead. Individual float values of the matrix are available as swizzle masks such as xxy, xyz, zzx, etc.

Additional in-place versions of some functions are available: transpose(), invert(), rotate(), scale(), orthonormalize().

####  Transform 

��basis�� and ��origin�� members are not available. Use get_basis()/set_basis() and get_origin()/set_origin() instead. Additional in-place versions of some functions are available: invert(), affine_invert(), orthonormalize(), rotate(), translate(), scale().

Vector2

####  Plane 

��normal�� member vector is not available. Use get_normal(), set_normal() instead.

####  Rect2 

��pos��, ��size�� and ��end�� are not available Use get_pos()/set_pos and get_size()/set_size().

####  Native Arrays 

Native arrays such as RawArray, IntArray,StringArray, etc are not supported. Use regular squirrel arrays instead, since conversion to/from them will happen automatically.

####  Math Functions 

Math functions are inside the Math namespace in Squirrel. For example Math.sin , Math.PI, Math.atan2().

####  Native Types 

Array, Dictionary and NodePath are not available. Use a native array, table and string respectively.

####  _get , _set 

_get and _set are reserved in Squirrel, for overriding Godot Object property getter/setter, use _get_property and _set_property.

###  Member Export 

Simple exporting of members (so far only integer, floating point and string are supported) is supported by the @export extension. It is used like this:

`<code>`class MyButton extends Button {

    aprop=1 // @export
    bprop=2.0 // @export
    cprop="3" // @export

    //these will be available to the property editor, and will be loaded/saved with the scene.
}`</code>`
###  Always Enabled Scripts 

Scripts are not enabled in the editor by default. To enable a script always, add an @always_enabled comment. Example:

`<code>`//@always_enabled

class MyButton extends Button {

...`</code>`
###  Threads 

Thread support in Squirrel is very poor. This is because of the stack-based nature of the language implementation. Since godot can run in multiple threads, it will forcibily lock the whole VM when accessed from multiple threads, which will result in degraded performance. Creating user threads in Squirrel is definitely not recomended, as it may completely lock the main thread.

###  References 

Godot has a built-in reference counted type used in conjunction with a template (objects that inherit the ��Reference�� class). Since Squirrel also uses reference counting, it becomes impossible for such types in godot to contain a script, because it would result in an un-breakable reference cycle. To avoid this, a Ref() class was created in Squirrel.

When calling Godot API functions, returned references are wrapped inside Ref() transparently, but the problem arises when creating a Reference-derived object from the code. In such cases, the reference must be wrapped manually like this:

`<code>`local f = Ref( File() )
local err = f.open("hello.txt",File.READ)`</code>`
Anything not a reference that inherits from Object can be freed manually by calling .free(), just like in GDScript.

###  Unicode 

Squirrel source code is supposed to support Unicode, but the implementation is very broken (Squirrel attempts to use 16 bit chars no matter what, making it incompatible when the host OS is 32 bit, like Linux). Squirrel source code is parsed as UTF-8, and strings also contain UTF-8. Wide char access in strings is not supported.

###  Debugging 

Squirrel is well integrated into the Godot debugger. To run the project in debug mode, execute the godot binary with the -debug argument. Godot will break on squirrel errors and allow the programmer to debug.

###  Utility Functions 

There are a few squirrel-only utility functions available:

####  print(value[, value...]) 

Print stuff to stdout.

####  dofile(path) 

Execute a squirrel script file and return whatever the file returns. Not recommended to use in production because it can��t be optimized.

####  nativeref(var) 

Convert any squirrel type to an engine type. When this type returns to squirrel, it��s converted back. This is useful to add to Godot callbacks to ensure that the datatype is not converted.

####  unicode_split(string) 

Split an unicode string (utf8) into an array of widechars. Useful since there is no wide char access from Squirrel.

####  breakpoint() 

Stop the debugger when reaches here (when run inside the debugger).

####  backtrace() 

Print a backtrace of the call stack.

####  tr(text) 

Translate text (use string lookup in Godot translation system).

####  printerr(text) 

Print a string to stderr.

