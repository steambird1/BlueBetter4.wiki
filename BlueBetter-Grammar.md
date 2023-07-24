# BlueBetter Grammar
**Note: Although text in the code uses spaces, you must use tab instead.**
**You can use [NorthernLights Web IDE](https://github.com/steambird1/NorthernLights) to finish this task.**
## Variable
There are 2 kinds of variables in BlueBetter: number and string.
(As for object, It's a set of variables. You can see 'Objects' and 'Serialization' to learn more.)
### Create and modify
Use `set [variable name]=[value]` to do so.
For example:
```
# After this, a is an integer 5.
set a=5
# After this, b is a string "3".
set b="3"
```
The number can be typed directly, while the string must be included inside `"` like `"a"`. For `"` inside a string, use `\"` to replace it.
For example:
```
print "a\"b"
# Result: a"b
```

You can also use `global` to declare global variables. The differences will be shown later.
It has the same usage as `set`.
```
global c=4
```
### Constants
Use `const` after `=` to create a constant. For example:
```
set cs=const 9
# set cs=10
# This statement will throw an error!
print cs
# Result: 9
```
**A const object can be modified but can't be deleted. For example:**
```
set s=const new list
s.append 9
s.append 10
s.append 11
print s.1+LF
# These are all OK. Result: 10
# set s=null
# This statement will throw an error.
```
### Calculations
There are many kinds of calculations in BlueBetter, like:
```
# The result is "53" (string):
print a+b
# The result is "33333" (repeat "3" by 5 times):
print b*a
set c=6
# 11
print a+b
# -1
print a-b
# 30
print a*b
```
BlueBetter also supports `/`, `%`, `|` (**Bitwise** or), `&` (**Bitwise** and), `||` and `&&` (Logical), and comparer like `>`, `<`, `>=`, `<=`, `<>` (Judge if two values aren't equal), and `=` (Judge if two values are equal; **`==` doesn't exist!**).
See 'Internal functions' to learn more about how to use bitwise operations between "boolean" variables.

Besides, BlueBetter supports `:` operator to get a member of an object dynamically. See 'Objects' below to learn more.

## Structures
BlueBetter supports these structures:
### If-else statement
Just like other languages like Python, it is like:
```
if [expression]:
    #...
elif [expression]:
    #...
elif [expression]:
    #...
else:
    #...
```
The `expression` is the same as *Calculations* that is mentioned before. If the value is not `0` (or null or empty string), it will be `true` (therefore it'll be executed). Otherwise it'll be `false`.
### While statement
```
while [expression]:
    #...
```
The code will keep being executed until the `expression` is `false`.

### For statement
```
for [var]=[begin]~[end]~[step]:
    #...
```
The `var` will be every value that like
```
for (auto var = begin; var != end; var += step)
```
in C/C++.
**As you can see, the for loop won't exit until `var=end` is true. So make sure there can be `var=end`!**
a bad example:
```
for i=0~4~3:
    print i+LF
```
It'll keep on executing, outputing things like
```
0
3
6
9
12
15
18
...
```
The for-loop can also be:
```
for [var]=[begin]~[end]:
    #...
```
At this time the `step` is `1`.

### Break and Continue
Inside the `for` loop or `while` loop, `break` or `continue` statements can be used to stop current loop from being executed or directly jump to the nearest `for` or `while` loop, just like normal languages. For example:
```
set a=0
while 1:
	set a=a+1
	if a%6=0:
		print "Six: "
		for i=0~a:
			if i=3:				
				continue
			print i+" "
		break 
	print a+LF	
input

```
The result is:
```
1
2
3
4
5
Six: 0 1 2 4 5
```

### Declaration inside statements
Inside these statements you can use `declare` instead of `set`. Here shows their difference:
**Code 1:**
```
set a=6
if 1:
    set a=8
    print a+LF
print a+LF
```
*Result*: `88` (Outer `a` is changed as well)
**Code 2:**
```
set a=6
if 1:
    declare a=8
    print a+LF
print a+LF
```
*Result*: `86` (Outer `a` is not changed)

## Functions
BlueBetter allows you to create and call functions like other languages. For example:
```
function foo x y:
   return x*y+x+y
# Parameters here (while declaring) MUSTN'T include ','.
print foo 3,4
# Parameters here (while calling) MUST include ','.
# Result: 19
```
Please notices that functions have the least priority while calculating.
To elevate the permission of the expressions as parameters, use `(` and `)`. For example:
```
function foo x y:
   return x*y+x+y
print foo 3,4+3
# = (foo 3,4)+3
# Result: 22
print LF
print foo 3,(4+3)
# = foo 3,7
# Result: 31
```
### Internal functions
Here are plenty of internal functions which implements different methods.
For example (Not all functions are listed):
| Function | Parameters | Usage |
| :---: | :---: | :---: |
| random | (None) | Return a random number |
| boolean | `x` | Convert `x` to boolean value (0 (`false`) for 0, null, and empty string; 1 for other things))
| isnull | `x` | Return if `x` is null, or is an object (Before Version 1.31) |
| len | `x` | Return the length of **string** `x` |
| input | (None) | Read a **line** from command line |
| ord | `x` | Get the ASCII code of char `x` |
| chr | `x` | Get the character from ASCII code `x` |
| time | (None) | Get current timestamp |
| clock | (None) | Get current program clock (Use `CLOCKS_PER_SEC` with it, like C/C++) |
| sin, cos, tan, asin, acos, atan, sqrt | `x` | Mathematical calculations |
| trim | `x` | Remove EOF, LF, CR of string `x` |
| find | `origin,finder` | Find `finder` in string `origin` |
| find_last | `origin,finder` | Find last `finder` in string `origin` |

See "Intelligence Analyzer" in NorthernLights to learn more.
You can also look for a full reference table in this Wiki.

## Properties
Properties are special variables, which can be "normally" read or written.
However, the reading or writting operation can call a function. For example,
```
property get a:
	return 5
	
property set a:
	print "Setting a!"
	
# Printing 5:
print a
# Making no result besides outputting "Setting a".
set a=6
```

Besides, you can stop users from reading or writing properties, by using `noget`
or `noset`:
```
property noget a
property noset a
	
# Both of the following statements will raise an error:
print a
set a=6
```
This will probably output:
```
On a, Line 1
Bad use of property a (this might be because the method is disallowed)

On Property Set:a, Line 1
Bad use of property a (this might be because the method is disallowed)
```

## Objects (Classes)
### Basic Use: Members and Functions
Objects in BlueBetter are a set of variables with type information. For example,
```
set a=new object
set a.b=5
```
Works the same as:
```
# This is because the variable should exist
set a=undefined
# This is the type information
set a.__type__="object"
# This is the member we hoped
set a.b=5
```
Objects support the operations of their classes (if available). To call a member function or properties,
simply use `.` to connect object with the function. For example, as for a list, `append` will add a list into the end of the list (like `push_back` in C++):
```
set a=new list
a.append 5
```
To get values of members of certain objects, you should use `.` as well. For example, after executing the code above, the `a` list will have an element which has value `5`. To read this:
```
# This is because the name of the member is '0'.
print a.0
# However,
set b=0
# The following code will not work, because this will consider 'b'
# as a name:
# print a.b
# You should use the operator ':' instead:
print a:b
```
**Please notice that:** When two or more `:` operator combines, it will work like
```
set a=new object
set a.w=new object
set a.w.q=6
set r="w"
set s="q"
print a:r:s
# This will return 6, because ':' actually takes the place of '.' dynamicly.
# To get the expected result through member named (r:s) (getting element s
# from the object r), use:
# print a:(r:s)
```
### Inheritances, Abstraction And Sharing Classes
#### Inheritances
Like most of languages, classes in BlueBetter can inherit other classes.
For example, from the Intelligent Analyzer, you can see that `array` is inherited
from `list`. This means that features, including functions and properties, in `list`,
can all be used as usual.

#### Abstraction (Must-inherit Classes)
Must-inherit classes are like interfaces, which users must inherit them and implement them to use. Directly creating must-inherit objects will raise errors.

#### Shared Member or Shared Classes
Shared members and classes become static things. They can't be accessed through object. Instead, directly use class name to access them.
Shared classes can't create any object. For example,
```
class a:
	shared class
	function t:
		print "Hello world!"+LF
		
class b:
	shared r
	shared u
	function r x y:
		print x+y+LF
	function s:
		print "Normal member function"+LF

set q=new b
b.r 6,7
b.s
q.r 3,5
q.s
b.aaa
set w=new a
set b.u=12345
print b.u+LF
a.t
input
```
This will output (error display is included):
```
13
8
Normal member function
On Main function, Line 19
Warning: class a is not allowed to create object.

12345
Hello world!
```

### Internal classes
## Serialization