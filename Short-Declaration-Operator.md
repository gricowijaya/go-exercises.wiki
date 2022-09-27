# Short Declaration operator

example in the `short-declaration-operator/` directory

The Short Declaration Variables is allowing to write code and  

example 


```go
x := 42 // declare and assign

fmt.Println(x)

y := 100 + 24 // making the expression for a statement

fmt.Println(y)

```

## Identifiers

Identifiers --> is the program entities such as variables and types.
An identifiers is a sequence of one or more letters and digits.
It must be a letter;

There predeclared identifiers

## The var Keyword

The var keyword for var is just to get the value for shortage for variabels. 
There's also a zero value. 

```go
package main

import ("fmt")

// declare and assign
var y = 49

func main() {
  x := 42
  fmt.printLn
}

```

## Data Type

To get the type we can use the 

```go 
fmt.Printf("%T", y);
```

The Data type in Go is static not dynamic like Javascript. 

It Has Primitive and Composite Data types (Array, Strings etc).

## Zero Value

Declare a variable to be a certain type.


```go
package main 

import ("fmt")

var y string

func main() {
  fmt.Println("start", y, "ending"); // output : start y ending
}

// assign into zero value
y = "Chaca"
```

## Fmt Package

The Format package or `fmt` has many methods such as `Print`, `Println`, `Printf`, `Scanf`

To take input:

```go
package main

import ("fmt)

var y int;

func main() { 
  fmt.Scanf("%y"); // stdin
  fmt.Println(y); // stdout
}
```

## Converting type

In the go programming language is kinda like the casting feature in C but 
in Go it's called converting which used for changing data types to Type  

```go
type Integer int

import ("fmt")


func main() { 
  var i int;
  i = 1;
  fmt.Printf("%T",i); // output :int
  i = Integer(i)
  fmt.Printf("%T",i); // output :string
}
```

## Details on The Numeric Types

In the Numeric Types we can try to create  such as uint8 (unsigned integer 8-bit) int8 etc

https://www.geeksforgeeks.org/data-types-in-go/

## String

In Go Programming Language String is just a set of empty seqeunces of bytes. 
The predeclared string type is called `string` there are a slice of bytes.

```go
package main

import("fmt")

func main() { 
  s := "Hello World"
  fmt.Println(s);
  fmt.Println("%T\n", s);

  bytesString := []byte(s); // print the slice of bytes
  fmt.Println(bytesString);
  fmt.Println("%T\n", bytesString); 
}
```

## Constants

Which is the keyword `const` we can try to implement the const in this snippets 

```go
package main

import("fmt")

const a = 1;
const b = 2;
const c = 3;

func main() {
  fmt.Println(a);
  fmt.Println(b);
  fmt.Println(c);
}
```

Another way to declare this is just like below.

```go
package main

import("fmt")

const (
  a int = 1
  b float64 = 2
  c string = 3
)
```

## Iota

Is a special character that can be used sas an auto
it can be writtensuch as using the code below

```go
package main 
import("fmt")

const (
  a = iota
  b
  c
)

const (
  d
  c
  e
)

func main() {
  fmt.Println("a\n"); // output : 0
  fmt.Println("b\n"); // output : 1
  fmt.Println("c\n"); // output : 2
  fmt.Printf("%T\n", a); // output : int 
  fmt.Printf("%T\n", b); // output : int 
  fmt.Printf("%T\n", c); // output : int 
}
```

## Bit Shifting

We can transform the bit number into int with some of this technique. 
Using Iota let's try to create it !


```go
package main 

import (
  "fmt"
)

const 

func main() {
  x := 2
  fmt.Printf("[x] == %d\t\t%b\n", x, x); // output : %d is short for decimal and %b is for binary 

  y := x << 1 //  assign shited x by 1 into y
  fmt.Printf("[x] == %d\t\t%b\n", y, y); // output : %d is short for decimal and %b is for binary 
}

```

Why we should learn about the bit shifting ? Let's take an example here:


```go
package main 

import (
  "fmt"
)

func main() {

  kb := 1024
  mb := 1024 * kb
  gb := 1024 * mb

  fmt.Println("\t[decimal]\t\t[binary]");
  fmt.Printf("[kb] == %d\t\t%b\n", kb, kb); // output : 
  fmt.Printf("[mb] == %d\t\t%b\n", mb, mb); // output : 
  fmt.Printf("[gb] == %d\t\t%b\n", gb, gb); // output : 
}


```

The output from the program above is like the below snippets

```txt
[decimal]		        [binary]
[kb] == 1024		    10000000000
[mb] == 1048576		  100000000000000000000
[gb] == 1073741824	1000000000000000000000000000000
```

that is with a declarable variable with iota we can manipulate the program 
so it'll be more automated declaration by the go compiler, because the kb mb gb
is incremented by default with iota declaration for example of code we can 
write just like the below code.

```go
package main 

import (
  "fmt"
)

// built with iota
const ( 
  _ = iota;
  kb = 1 << ( iota * 10  )
  mb = 1 << ( iota * 10 )
  gb = 1 << ( iota * 10 )
) 

func main() {
  fmt.Println("\t[decimal]\t\t[binary]");
  fmt.Printf("[kb] == %d\t\t%b\n", kb, kb);  
  fmt.Printf("[mb] == %d\t\t%b\n", mb, mb);  
  fmt.Printf("[gb] == %d\t%b\n", gb, gb);    
}
```

it will create the same output from the program before but as we can see it is
a good practice by using iota in shifting an incremental values rather 
than declare a variables, but it is a personal preferences.

For more Bit Hacking we can also reference to this article : 

https://medium.com/learning-the-go-programming-language/bit-hacking-with-go-e0acee258827

## Exercises

In Go we can write the assign a comparation between a value such as <= >= etc.
The code is just like below. 

```go
package main 

import("fmt")

func main() {
  a := ( 42 == 42) // output : true
  b := ( 42 <= 43) // output : true
  c := ( 42 >= 43) // output : false
  d := ( 42 != 43) // output : true
  e := ( 42 <  43) // output : true
  f := ( 42 >  43) // output : false

  fmt.Println(a, b, c, d, e, f);
}
```
In the code above we can assign the value of `a b c d e f` for getting the 
boolean value of the condition is true or false 

## TYPED and UNTYPED Constants

We can expand the program above using the TYPED and UNTYPED values.
the Procedure we need to create is just like this.

1. We need to set the constant variable first.
2. Assign the variable into using the typed and untyped variabels

```go
package main 

import("fmt")

const (
  a = 42 // UNTYPED constant -- flexibility for the compiler beware they can read this as a string.
  b int = 43 // TYPED constant -- more precise type for the compiler.
)

func main() {
  fmt.Println(a, b);
  fmt.Printf("%T, %T", a, b); // if we want to see the data type of the variables
}
```
