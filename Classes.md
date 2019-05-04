Lua has no support for classes at all, but since Lua has been set up in a way that allows programmers to "cheat" their way around things Lua doesn't support, I could make NIL support classes, which is pretty cool, I think... 😉

Now I'm not fully going into the deep about how classes work under the hood, what I can say is that even in the prototype version of NIL, classes have a bit of a stricter approach than non-class stuff. Cool, huh?

# Basic approach:
~~~VB
class MyClass
   int age
   string name
   string gender
end

MyClass kid1
MyClass kid2
MyClass kid3

kid = MyClass.NEW()
kid1.name="John"
kid1.age=4
kid1.gender="boy"

kid2 = MyClass.NEW()
kid2.name="Cynthia"
kid2.age=5
kid2.gender="girl"

kid3 = MyClass.NEW()
kid3.name="William"
kid3.age=6
kid3.gender="boy"
~~~

Like most class-based languages, classes are reference based and not value based. Please note they are not just tables. Any kind of field can be added to a table, but classes are a lot more restrictive
~~~
kid3.mother = "Joyce"
~~~
That will result into an error, since there is no field named "mother" in this class. I need to note that the parser and translator will allow that syntax, and the error is thrown during runtime. Also this will also throw an error.
~~~
kid3.age="six"
~~~
Since 'age' may only contain a number.

# Methods

Now classes also can contain methods. They can just be declared in the same manner as regular functions

~~~VB
class MyClass
 
    int a = 0
    void add(int addwith)
       self.a = self.a + addwith
    end

end

MyClass n
n = MyClass.NEW()
for i = 1,10 do
    n.add(1)
    print(n.a)
end
~~~

What should be noted is that "self" is always required inside a method (unlike much other languages). What you also may see is that (unlike what is usual in Lua) that you need a period "." and not a colon ":" to call methods. This only works for classes, if you just use a normal table the regular notation still applies.

# Static fields

Static fields share their value with all variables of the same class. 
~~~VB
class Test
    int a 
    static int b
end

Test T1 = Test.NEW()
Test T2 = Test.NEW()
t1.a=1
t2.b=2
t2.a=3
t2.b=4
print(t1.a,t1.b) // output: 1 4
~~~

Now in the example above you can also do this
~~~Lua
print(Test.b) // output: 4
~~~

# Static functions/methods

Yes, this works too! Contrary to normal methods, they will not have the variable 'self' at their disposal and they can be called from both class variables as from the classes themselves.

~~~VB
class StFunc
    static void MyFunc(string hello)
        print(self) // does work, but will output 'nil'
        print(hello)
    end
 
    void MyMethod(string hello)
        print(self) // does work, now outputs the class var's reference
        print(hello)
    end
end

StFunc.MyFunc("Yo!")
StFunc F
F = StFunc.NEW()
F.MyFunc("Hi")
F.MyMethod("Hello")
~~~
Output:
~~~
nil
Yo!
nil
Hi
<whatever Lua uses for reference data>
Hello
~~~

# Constructors

Yes, NIL has support for constructors. Please note, NIL is not as sophisticated as C++ or C# on this one, so overloading is not supported (Lua simply won't allow that), but it's dead easy. Just declare a non-static void method called "CONSTRUCTOR", and the best part is, it does allow parameters too.

~~~VB
class Demo

     string myvar

     void CONSTRUCTOR(string something)
            self.myvar = something
            print("Hey you created a class! Cool!")
     end
end

Demo D
D = Demo.NEW("Jeroen")
print(D.myvar)
~~~
Output:
~~~
Hey you created a class! Cool!
Jeroen
~~~

# Read-Only field variables

These can be declared by putting the keyword 'readonly' prior to the variable declaration, and then a field variable can only be defined in the class declaration itself, or during while the CONSTRUCTOR is running during class creation (please note, although it's technically possible to call a constructor method after creation too, readonly fields are then not assignable anymore).

~~~Pascal
class TestReadOnly
     int a
     readonly int b

     void CONSTRUCTOR(a,b)
        self.a = a
        self.b = b // legal now, since we are in the constructor stage.
     end
end

TestReadOnly TRO
TRO = TestReadOnly.NEW(1,2)
print(TRO.a,TRO.b) // outputs: 1  2
TRO.a = 3 // all fine!
TRO.b = 4 // causes an error!
~~~

# Private and public elements of classes

By default all elements of a class are public, and thus freely accessible, however you may not always want that.
Private elements are only accessible from within methods, but not by the scope outside the class.

There are two ways to define a private. Either by prefixing the element's name with an underscore, or with the keyword private

~~~pascal

class ClassWithPrivates
  
      int publicint = 10
      int _privateint1 = 20
      private int privateint2 = 39

      void expose()
        // Called from within a method, so no issues here!
        print(self.publicint,self._privateint1,self.privateint2)
      end

end

var CWP
CWP = ClassWithPrivates()
CWP.expose() // Works, privates only accessed by the method

print(CWP.publicint) // Works, this one is public
print(CWP._privateint1) // Error! Underscore, thus private!
print(CWP.privateint2) // Error! Explicitly declared as private, this private!
~~~



