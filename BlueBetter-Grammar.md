# BlueBetter Grammar
**Note: Although text in the code uses spaces, you must use tab instead.**

## Variable
There are 2 kinds of variables in BlueBetter (no constants currently): number and string.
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
BlueBetter also supports `/`, `%`, `|` (**Bitwise** or), `&` (**Bitwise** and), and comparer like `>`, `<`, `=` (Here **isn't** anything like `>=`.)
See 'Internal functions' to learn more about how to use bitwise operations between "boolean" variables.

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
```.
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
Please notices that `declare` may not be able to be used for objects.

## Functions
### Internal functions
## Objects (Classes)
### Internal classes
## Serialization