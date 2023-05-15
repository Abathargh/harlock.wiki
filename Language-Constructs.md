- [Introducing new identifiers](#introducing-new-identifiers)
- [Control statements](#control-statements)
- [Functions](#functions)
- [Managing errors (experimental)](#managing-errors-experimental)
  - [The ```try``` keyword](#the-try-keyword)


## Introducing new identifiers

In order to introduce a new identifier, you can use the ```var``` keyword:

```harlock
var num = 12
var str = "hi!"
```

You cannot modify a variable, but only define it. This means that once you have introduced a symbol, you cannot re-assign it with another value, but only create it anew:

```harlock
var a = "test"
a = "test2"     // this is invalid

var a = "test2" // this is ok
```

## Control statements

Harlock supports simple if/else control statements in the following form (the else bit is optional):

if ```bool condition``` { ```statements``` } else { ```statements``` }.

This is an example of actual valid control blocks:

```harlock
if x < y { ret x } else { ret y }

if a * (2 - b) > c {
    ret "ok"
}
```

## Functions

The harlock language does not offer a way to create custom datatypes. The only way for user to implement blocks that describe  custom behaviour is to define functions.

A function is an object in and of itself -- harlock has functions as first-class citizens. This means that function can be passed as parameters to other functions or they can be returned from another function.

In order to create a function, you can use the ```fun``` keyword in the following way: 

fun(```comma-separated untyped arguments```) { ```body``` }

To tie a function literal to an identifier, the ```var``` keyword can be used in the same way as for other data types:


```harlock
var f = fun(x) {
   ret x
}
```

Notice tha you can use the ```ret``` keyword to return from the function. Using the keyword followed by a value (e.g., ```ret 1```) returns that value to the caller. If not ```ret``` statement is found at the end of a function body, the last value gets returned:

```harlock
var inc = func(x) {
  // This is equivalent to ret x+1
  x+1
}
```

Since functions are first-class citizens, they can be used within other language structures, both through an identifier if they have one, or anonymously as literals:


```harlock
// Simple function tied to the 'f' identifier
var f = fun(x) {
   ret x
}

// We can put the function into an array through its identifier, alongside function literals
var arr = [f, fun(){}]

// Simple sum function
var sum = fun(x, y) {
  ret x + y
}

// Passing a function literal as a function input parameter:
var sum1 = [1, 2, 3].reduce(fun(x, y) {
  ret x + y
})

// Passing a function literal as a function input parameter, chaining calls:
var sum_doubles = [1, 2, 3].map(fun(x) {
  ret x * 2
}).reduce(fun(x, y) {
  ret x + y
})

// Passing a function through its identifier:
var sum2 = [1, 2, 3].reduce(sum)
```

## Managing errors (experimental)

Some builtin functions and methods may return error values.
Error values are experimentally considered as normal values, and support for them is work in progress.

### The ```try``` keyword

The ```try``` keyword can be used before a function/method call, and it changes the way the return values is processed.

- If ```try``` is used within a function block, then the function/method call gets evaluated and, in case an error value gets returned, the function exits and that error gets returned.
  ```harlock
  var get_header = fun(file, offset, size) {
    // The two following calls may return an error
    // If they do so, the function return that error instead of 
    // continuing in its execution
    var h = try open(file, "hex")
    var contents = try h.read_at(offset, size)
    ret contents
  }

  print(get_header(0, 20))
  ```

  This is syntactic sugar for the following notation:

  ```harlock
  var get_header = fun(file, offset, size) {
    var h = open(file, "hex")
    if type(h) == "Error" {
      ret h
    }
    var contents = h.read_at(offset, size)
    if type(h) == "Error" {
      ret h
    }
    ret contents
  }

  print(get_header(0, 20))
  ```

- If ```try``` is used in the non-block scope free area, then the function/method call gets evaluated and, in case an error value gets returned, it gets printed to the stderr, and the program exits.
  ```harlock
  // If either no argument is passed to the script or a file with 
  // that name does not exist, the program will exit
  var filename = try args[1]
  var e = try open(filename, "elf")
  print(e.sections())
  ```
