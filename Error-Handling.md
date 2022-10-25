Understanding the Error Handling should be using the [exceptions](https://golang.org/doc/faq#exceptions)

In go it is better to use the exception handling rather then using the try catch finally. 
Using a multi return value makes it easy to return rather than multiple return syntax. The recovery mechanism is executed only part of a function state of being torn down after an error.

Using the error handling in go is to create the Defer, Panic, Recover.

For example here below

```go 
if, err
```

We can use the custom Error type.

```go
type error interface { 
    Error() string
}
```

using the `errors` package. 

usage : 

```
errors.New("<text>")
```

## Checking Error

Always check your errors, because we will check the error from the fmt.Println("")   

let's try to create implementation.

```go
package main

import ("fmt")

func main() { 
    n, err := fmt.Println("Hello")
    
        // nil == nothing
        // which there's an error
        if err != nil { 
            fmt.Println(err)
            

        }
    fmt.Println(n)
}

```

## Create your scan input code below

```
package main

```

## Printing and Logging

There are a few option for logging. using the 
`fmt.Println()`,
`log.Println()`, 
`log.Fatalin()`, 
`log.Panicln()`, 
    deffered function run
    use recover

`panic()`, 

Let's try to write the code with implementation of printing error and logging error

don't try to create the `file.txt`

```go
package main

import (
	"fmt"
	"log"
	"os"
)

// read data
func main() {
    _, err := os.Open("file.txt")

    if err != nil { 
        fmt.Println("there's been some error -> ", err) 
        log.Println("err, happened", err)
        log.Fatal(err)
        panic(err)
    }
}

```

From the code above just try to run it and see the logging and tracing for the errors by yourself because once you've ran it, it's just started to make sense for using the error. 

## Recovery

Reference for Recover is from [here](https://docs.studygolang.com/blog/defer-panic-and-recover)

Recover function just use this, deferring the function just like this.
Simplify the function to use the function for the source. 

Using the Defer statement allow us to think about closing each file right after opening it.

```go
package main

import "fmt"

func main() {
    var x int
    x++
    fmt.Println(x)
    y = c()
    fmt.Println(y)
}

func c(i int) {
    defer func() { i++ }()
    return 1
}
```

Deferred functions are executed in last in first out order after the surrounding functions. 

```go
package main

import ("fmt")

func deferred() { 
    fmt.Println("\nDeferred")
    for i := 0; i < 4; i++ {
        defer fmt.Print(i)
    }
}

func not_deferred(){ 
    fmt.Println("\nNot Deferred")
    for i := 0; i < 4; i++ {
        fmt.Print(i)
    }
}

func main() { 
    deferred();
    not_deferred();
}
```

### Panic
Panic is a built-in function that stops the ordinary flow of control and begins panicking 


### Panic
Recover is  built-in function that regain control of panicking in goroutine which will resume the normal execution.

Recover is only useful inside the deferred function.

[example of recover](https://play.golang.org/p/ZocncqtwaK)

```go
package main

import "fmt"

func main() {
	f()
	fmt.Println("Returned normally from f.")
}

func f() {
	defer func() {
		if r := recover(); r != nil {
			fmt.Println("Recovered in f", r) // print whatever the value of recover function.
		}
	}()
	fmt.Println("Calling g.")
	g(0)
	fmt.Println("Returned normally from g.")
}

func g(i int) {
	if i > 3 {
		fmt.Println("Panicking!") // this will panic and then will throw the error handling trough  the f function
		panic(fmt.Sprintf("%v", i))
	}
	defer fmt.Println("Defer in g", i)
	fmt.Println("Printing in g", i)
	g(i + 1)
}
```

## Errors With Info

Adding information to our errors, to get where that occur and what happen

Using the erros.New() and fmt.Errorf()
Using the type builtin.error

New is getting a text and returns that error formats from the given text.

Source of error code implementation. 

```go 
package errors

func New(text string) error {
    return &errorString{text}
}

type errorString struct {
    s string
}

func (e * errorString) Error() string { 
    return e.s
}
```

For usage example

```go
package main

import ... 

func main() {
    _, err := sqrt(-10.23)
        if err != nil { 
            log.Fatalln(err)
        }
}

func sqrt( f float64 ) ( float64, error ) { 
    if f < 0 { 
        return 0, errors.New("norgate math: square root of negative")
    }
    return 42, nil
}

```

using fmt.Errorf


```go
package main

import ... 

func main() {
    _, err := sqrt(-10)
        if err != nil { 
            log.Fatalln(err)
        }
}

func sqrt( f float64 ) ( float64, error ) { 
    if f < 0 { 
        return 0, fmt.Errorf("norgate math: square root of negative : %v", f) // format somjz
    }
    return 42, nil
}

```

### Using package builtin

Implicitly implement the error interface. Implements this interface. Which is convinient  


```go
package main

import ...

type norgateMathError struct {
    lat string 
    long string
    err error // using the builtin package
} 

func (n norgateMathError) Error() string {
    // create the custom error
    return fmt.Sprintf("a norgate math error occured: %v %v %v", n.lat, n.long, n.err)
}

func main() {
    _,err := sqrt(-10.23)
    if err != nil {
        log.Println(err)
    }
}

func sqrt(f float64) (float64. error) { 
    if f < 0 { 
        nme := fmt.Errorf("norgate math redux: square root of negative %w", f) 
        return 0, norgateMathError("50.2209 N", "99.4656 W", nme)
    }
     return 42, nil
}

```

Exercise


1. Instead of using a blank identifier. Use a catch error and do something. 

Hint: use log

```go
package main

import (
	"encoding/json"
	"fmt"
)

type person struct {
	First   string
	Last    string
	Sayings []string
}

func main() {
	p1 := person{
		First:   "James",
		Last:    "Bond",
		Sayings: []string{"Shaken, not stirred", "Any last wishes?", "Never say never"},
	}

    // fix the code below how to catch the error
	bs, _ := json.Marshal(p1)
	fmt.Println(string(bs))
}

```

[First Solution](https://play.golang.org/p/tn8oiuL1Yn)

2. Create a custom error message using "fmt.Errorf"

```go
package main

import (
	"encoding/json"
	"fmt"
)

type person struct {
	First   string
	Last    string
	Sayings []string
}

func main() {
	p1 := person{
		First:   "James",
		Last:    "Bond",
		Sayings: []string{"Shaken, not stirred", "Any last wishes?", "Never say never"},
	}

    // add the function of toJSON(person)
	bs, err := toJSON(p1)


	fmt.Println(string(bs))

}

// add a return value
func toJSON(a interface{}) []byte {
    bs, _ := json.Marhsal(a)
}
```

[Second Solution](https://play.golang.org/p/NII-lmGasj)


