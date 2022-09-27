# Control Flow in Go

In Go Programming Language we can use the control flow to create the such loop

A Loop contain a init, condition, and post. You may ask, what are those ?

init stands for initialization variables, condition is for conditioning the 
variables in the looping section such as how to do want control this looping 
(because of course we don't want a infinite looping program) and post is control 
is to update the condition so the init also will be updated.   

## For Loop

```go
package main

import("fmt")

func main() {
  for i := 1; i < 4; i++ {
    fmt.Printf("loop iteration of %d\n", i );
  }
}
```

The output for the program above is will be like 

```txt
loop iteration of 1
loop iteration of 2
loop iteration of 3
```

Well the above program is a simple program which will run just word of 
'loop iteration of {number of iteration}'

Meanwhile go there are so many ways to write iteration. 
In the go environment we can use many keyword for using iteration  

## Switch Case

Create the switch case in the go programming language there's a feature of it
which is called `fallthrough`. 

fallthrough is just like  when the condition is true then told the program to continue.  

The value of switch expression

```go
package main

import("fmt");

func main(){ 
  n := 2;
  switch nx {
    case 1: 
      fmt.Println("Case 1");
      fallthrough
    case 2: 
      fmt.Println("Case 2");
      fallthrough
    default:
      
  }
}
```

## Usage of break and continue 

The usage of break and continue in the go programming is that they can be used as a control condition for loops

For example

```go
package main

import("fmt")

func main() {
  for i := 1; i < 3 ; i++ {
    if i == 3 {
      break;
    }

    fmt.Println("it's already broken in ", i);
  }
}
```
