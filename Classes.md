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





