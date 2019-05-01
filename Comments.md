# Commenting in NIL

NIL uses (unlike Lua) the "//" prefix for that, just like C and most of its variants. 
I did chose to use "//" in stead of "--" as I plan to make NIL support instructions like "i++" and "i--" and the latter would then be taken as an "i" with a comment, and not as an "i=i-1".

The current version of NIL does NOT support multi-line comments, nor are they planned on the short term.


~~~
// Hello World function
void Hello()
    print("Hello World") // Put it on screen!
end
// End the function
~~~
That is the idea!
