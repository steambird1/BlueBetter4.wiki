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

*To be implemented:*
### For statement

### Break and Continue

## Functions
### Internal functions
## Objects (Classes)
### Internal classes
## Serialization