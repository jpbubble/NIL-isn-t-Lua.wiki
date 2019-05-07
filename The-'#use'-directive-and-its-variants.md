These can help you to import NIL scripts from NIL itself.

- #use imports a NIL script, stores it in a global, but copies it also into a local. This to make the program able to globally benefit from the imported script, but make the module calling it faster as locals are faster than globals.
- #localuse imports a NIL script only to be used in the chunk calling it.
- #globaluse imports a NIL script as a global no matter what.

Notes:
- I will add some functions to allow you where NIL should find and load it files from. This can allow you to load files from resources Lua cannot read files from by itself without the help from underlying APIs.
- All "use" files should be loaded only once, even if called multiple times. Especially when NIL files contain globals this can prevent needless errors. If a file must really be reused a '#flush' directive can be put in place. 
- The reading once will work case insensively (even on Linux). So this will only cause a module to be loaded once, even on a Linux system where they may be two different files.
~~~
#use MyMod
#use mymod
~~~
- Extensions should not be needed, Unless with a "#use mymod" call both mymod.lua and mymod.nil can be found. As the idea is to make them both usable. 
- One should NEVER use "require" calls in a NIL script. "require" won't be able to recognize NIL scripts even when used from NIL, and if the important module contains globals, NIL may not know and throw errors if you call them. If the called module has been written in Lua and all its identifiers are set up in a 'module' style which is returned, "require" can be safely used, and that's why I don't wish to block it. When you call a .lua script with NIL though a quick run will be performed during the translation to make sure _G is updated before resuming the translation after the #use call, making that the safer option if you are not sure about the way the required file is.

# NIL.Use() function

The '#use' directive and its variants will be converted to calls to this function. This function is also what you need when quickly importing a NIL script into a "pure Lua" project. From NIL one can always better rely on #use and its variants otherwise your code looks like this:
~~~
var mymod
mymod = NIL.Use("mymod")
// versus
#use mymod
~~~
The "#use" directive and its variants are set to 'reserve' this variable for this module.

When calling from Lua (which is basically when you make the first call always the case, even if your entire project was written in NIL) you can of course only rely on the NIL.Use feature

# NIL.UseStuff

This can be either a table or a class in which two elements must be present as functions. "Exists" and "Load". Lua has its own filesystem functions, true, true, but in most cases one can assume that the underlying engine has its own filesystem, which is likely more properly set up for the file loading task given the workings of your engine. Especially when your project uses resources Lua otherwise can't read, it would be a wise thing to create these.

"Exists" only needs a string for a parameter, and NIL will send the full filename (with path names and everything in it) and Exists will have to return true if the file exists and false if it doesn't.
"Load" also needs a string for a parameter, used in the same manner as with "Exists", and Load has to return the entire content of the file as a string.

Setting this up properly will enable NIL to work properly in the settings of your engine.
When you plan to use the BUBBLE engine, you don't have to worry about this, as in BUBBLE this will have been set by default to work the way BUBBLE wishes it.