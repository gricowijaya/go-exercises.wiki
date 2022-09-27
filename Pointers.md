Pointers are just a some thing that will point into the address of some variable of a value.   

For example:

```go
package main

import("fmt")

func main() {
  a := 42
  fmt.Println(a)
  fmt.Println(&a) // get the memory address
  fmt.Printf("%T\n", a)
  fmt.Printf("%T\n", &a)
  // var b *int = &a
  b := &a
  fmt.Println(*b) // dereference of the address ( which will get the value of a) we declare before
  fmt.Println(a) 
  fmt.Printf("%T\n", &b)
}
```

it'll output just like below

```sh
42
0xc000018120
int
*int
```
The important thing about pointers is that in Go, everything is a pass by value.  

## Using the pointer for set method

In creating the type struct we can try to create the set method using the 
pointer feature.

What method attach to it.

For example:

```go 
package main

import(
    "fmt" 
    "math"
)

type circle struct {
    radius float64
}

// method area is attached to shape type
type shape interface {
    area() float64
    area_with_no_pointer_receiver() float64
}


// without pointer receiver
func ( c circle ) area_with_no_pointer_receiver() float64 {
    return math.Pi * c.radius * c.radius
}

// with pointer receiver
func ( c *circle ) area() float64 {
    return math.Pi * c.radius * c.radius
}

// getting the info
func info ( s shape ) {
    fmt.Println("area info", s.area());
}

// create the info_ function to implement a function without receiving the parameter  
func info_ ( s shape ) {
    fmt.Println("area info_", s.area_with_no_pointer_receiver());
}

func main() { 
    c := circle { 
        radius: 5,
    }

    // a pointer receiver will run the function, 
    // pointer to from the circle
    info(&c);

    // a function without the pointer receiver  will run the address 
    info_(&c);

    // this will not run 
    // info(c);
}

```
