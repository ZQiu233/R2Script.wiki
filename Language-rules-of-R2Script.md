* [Structure Of Program](https://github.com/ZQiu233/R2Script/wiki/Language-rules-of-R2Script/_edit#structure)
* [Pre-Compilation](https://github.com/ZQiu233/R2Script/wiki/Language-rules-of-R2Script/_edit#pre-compilation)
* [Statement](https://github.com/ZQiu233/R2Script/wiki/Language-rules-of-R2Script/_edit#statement)
* [Function](https://github.com/ZQiu233/R2Script/wiki/Language-rules-of-R2Script/_edit#function)
* [Operations](https://github.com/ZQiu233/R2Script/wiki/Language-rules-of-R2Script/_edit#operations)
## Structure Of Program
A R2Script program should be composed with functions and var-statements.  
The 'main' function will be the entry point of the program.So make sure that function 'main' exists.

## Pre-Compilation
`#include "file"` and `#import "file"` is supported.  
The former is to combine with a file that contains r2script code while the latter is to combine with a raw asm file.  
Once `#include` was put inside your program, you should not put the file in compilation args.

## Statement
One statement should be ended with semicolon ';'.
#### Declaration and assignment
```javascript
var a,b=20;
var c[5];//should be in function
var d=[1,2,3];//the array would be initialized as a constant then its address be assigned to d
```
#### if-else if-else structure
Just like C:
```javascript
if(...){}
else if(...){}
else if(...){}
......
else{}
```

#### while structure
Just like C:
```javascript
while(...){}
```

#### return statement
Just like C:
```javascript
return ...;
```

#### call statement
Just like C:
```javascript
func(...);
```

#### break and continue statement
Just like C:
```javascript
break;
continue;
```

#### do-while and for structure
Not supported,not in plan.

## Function
```javascript
function foo(arg...)
{
    body...
}
```
example:
```javascript
function add(a,b)
{
    return a+b;
}
```

## Operations
Except constants combining,these operations are supported:  

|operator|type|operator|type|operator|type|operator|type|
|:------:|------|:------:|------|:------:|------|:------:|------|
|+|add|-|sub|
|&|bitwise and|\||bitwise or|^|bitwise xor|
|&&|logical and|\|\||logical or|
|==|equal|!=|not equal|
|>|greater|>=|greater or equal|<|lower|<=|lower or equal|