Modules are in NIL almost the same as classes, but where classes are initially just meant as a datatype, modules are more meant to be exported/imported as kind of libraries.

MyMod.nil
~~~VB
module MyMod

   void Hello()
        print("Hello World!")
   end

end
~~~

main.lua
~~~lua
NIL = require "NIL"
MyMod = NIL.Use("MyMod.nil")
M = MyMod.NEW()
M.Hello()
~~~
Or in pure NIL:
main.nil
~~~
#use MyMod
var M
M = MyMod.NEW()
M.Hello()
~~~

Now I must note that multiple modules are possible, however they are declared locally and returned in the same order as they are declared, also meaning that when you use #use you'll only get the first module declared. Of course both in Lua as in NIL you can do "mod1,mod2,mod3=NIL.Use("MyModules")"
It's overall best to only create one module per file.
