If you have a CPU for one core only,  which is not gonna run multiple process at 
the same time is a concept of parrarelism. Meanwhile concurrency is a design 
pattern which will run a code will concurrent code in parralel, For more just watch 
[Rob Pike](https://www.youtube.com/watch?v=oV9rvDllKEgj)

## Wait Group

For the first example we can modify the code below to learn about the concurrency  

```go
package main

import("fmt")

func main() {
    foo()
    bar()
}

func foo() {
    for i = 0; i < 10; i++{ 
        fmt.Println("foo:", i)
    }
}

func bar() { 
    for i = 0; i < 10; i++{ 
        fmt.Println("bar:", i)
    }
}

```

Go the package of [Runtime](https://pkg.go.dev/runtime) then head to the section 
of [HeadCPU](https://pkg.go.dev/runtime#NumCPU) which will return a number of CPU  
where the program and returning the go routines

From the package of Runtime we can get the  
    1. Operating System (OS)
    2. Architechture (Arch)
    3. CPUs (CPU)
    4. Go Routines (Go)

Now for analysis we can learn more about the process for the routines of the 
compiled program Let's test the package from the code below.    

```go
package main

import(
    "fmt"
    "runtime"
)

func main() {
    // getting the os of your create
    fmt.Println("OS", runtime.GOOS);
    // getting the create 
    fmt.Println("ARCH", runtime.GOARCH);
    // getting the core of your computer cpu
    fmt.Println("Number of CPU", runtime.NumCPU()); 
    // getting the goroutines
    fmt.Println("Number of Go Routines", runtime.NumGoroutine()); 

    // call the function
    // foo()
    // bar()
}

func foo() {
    for i := 0; i < 10; i++{ 
        fmt.Println("foo:", i)
    }
}

func bar() { 
    for i := 0; i < 10; i++{ 
        fmt.Println("bar:", i)
    }
}
```

If you want to create the go run using the go routine then we can start to use the `WaitGroup` function A `WaitGroup()` function basically a concurrent code we can try to create the concurrent code using the `go` keyword in the front of it.     

For example

```go
package main

import (
	"fmt"
	"runtime"
	"sync"
)

// run before the main function program usually using at the web dev.
// func init() {

// }

// wait for the go routines to finish
var wg sync.WaitGroup

// the sequential we will lanunc the go routines.
func main() {
    // getting the os of your create
    fmt.Println("OS", runtime.GOOS);
    // getting the create 
    fmt.Println("ARCH", runtime.GOARCH);
    // getting the core of your computer cpu
    fmt.Println("Number of CPU", runtime.NumCPU()); 
    // getting the goroutines
    // our control flow won't need to have to wait the go routines.
    fmt.Println("Number of Go Routines", runtime.NumGoroutine()); // output : 1

    // call the function using the go routines keyword
    wg.Add(1) // here we add the wait group which after we one go routines is done then we can do the function that has the wait group 
    go foo()  // add the keyword of go
    bar() // this'll be executed first
    fmt.Println("Number of Go Routines", runtime.NumGoroutine()); // output : 2
    wg.Wait()
}

func foo() {
    for i := 0; i < 10; i++{ 
        fmt.Println("foo:", i)
    }
    wg.Done() // remove that one thing we call the WaitGroup
}

func bar() { 
    for i := 0; i < 10; i++{ 
        fmt.Println("bar:", i)
    }
}

```

It'll output just like this

```txt
OS linux
ARCH amd64
Number of CPU 8
Number of Go Routines 1
bar: 0
bar: 1
bar: 2
bar: 3
bar: 4
bar: 5
bar: 6
bar: 7
bar: 8
bar: 9
Number of Go Routines 2
foo: 0
foo: 1
foo: 2
foo: 3
foo: 4
foo: 5
foo: 6
foo: 7
foo: 8
foo: 9
```

## Method Sets

A type may have a method all method is declared with the receiver of Type *T 
is consist of all method declared. The method set with the pointer which 
have the value of pointers. 

If you have the receiver of regular type then the values is the value of T and *T
which the value has to be a pointer.

Further rules of structs can have the method fields. The method set of a type 
determines the interfaces that the type implements and the methods 
that can be called using a receiver of that type.

which is a non pointer value.

this codes does run - notice the difference method set determines 
in the interface that the type implements.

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
## What is Exactly the `go` statement

A `go` statement starts the execution of a function call as an independent 
concurrent thread control, or goroutines, within the same address space 

Is a difficulties to create an acces of sharing access of variable required 
to implement the correct access for the variables. 

Concurrent programming is a large topic and there is space only for some 
Go-specific highlights there 

Using the Concurrent programming in Go you should refer in using the 
concurrent programming documentation in [here](https://programming.guide/go/go-concurrency-tutorial.html).

Do not communicate by sharing memory; instead share memory by comunicating

Putting a mutex around an integer variable for instance. 
It has no need for synchronization.

## Goroutines

a function that execute concurrently with other goroutines in the same address 
space which will lower the cost of memory allocation therefore it's better.

### Multiplexer

Server Mux which takes request an Go routines are multiplexed onto multiple OS 
thread s os if one should block, such as while waiting for I/0, other

Goroutines are multiplexed onto multiple OS threads so if one should block, 
such as while waiting for I/O, other continues to run.

A function literal can be handy in a go routine invocation.

```go
func Announce(message string, delay time.Duration) { 
    go func() { 
        time

    }
}
```

### Go statements

A go statement starts the execution of a function call as an independent 
concurrent thread of control, or goroutine, within the same address space

for example

```go
package main

import("fmt")

func doSoemthing(x int) int { 
    return x * 5
}

func main() { 
    ch := make(chan int)
    go func() { 
        ch <- doSomething(5)
    }()
    fmt.Println(<-ch)
}
```

if the function has any return values just wrap up into another function 
and write into the channel.

## Race Condition

We want to launch the go routines which will set into the counter.

```go
package main

import(
    "fmt"
    "runtime"
    "wg"
)

func main() {
    // the go max procs is set according to the core you have 
    fmt.Println("$CPU", runtime.NumCPU())
    fmt.Println("$GoRoutines", runtime.NumGoroutine())

    counter := 0
    const gs = 100

    var wg sync.WaitGroup

    wg.Add(gs)

    // use the GoSched
    for i:= 0; i < gs; i++ { 
        go func() { 
            v := counter
            // time.Sleep(time.Second) // put the sleep the 
            runtime.GoSched()
            v++
            counter = v
            wg.Done()
        }()
        fmt.Println("$GoRoutines", runtime.NumGoroutine()) // we can see there's so many go routines goin ong
    }

    wg.Wait()
    fmt.Println("$CPU", runtime.NumCPU())
    fmt.Println("$GoRoutines", runtime.NumGoroutine())
    fmt.Println("$count", counter)
}

```

To lock the process just like above we can create a thing like using `mutex` 

## Mutex

we have a code using the mutex to check it first using mu just like below. 
Just run the command below from the previous program.

```bash
go run --race racecondition.go
```

if you found the program to be returning a race condition then we can 
create the program using the `sync.Mutex` to you can check by using the `Mutex.RWMutex` is for reading and writing.

the output of the race codition program just like the below screenshot.

![race condition](./images/race_condition.png)

To avoid that we can change the code by adding the `Mutex` just like this.

```go
package main

import(
    "fmt"
    "runtime"
    "wg"
)

func main() {
    // the go max procs is set according to the core you have 
    fmt.Println("$CPU", runtime.NumCPU())
    fmt.Println("$GoRoutines", runtime.NumGoroutine())

    counter := 0
    const gs = 100

    var wg sync.WaitGroup
    var mu sync.Mutex

    wg.Add(gs)

    // use the GoSched
    for i:= 0; i < gs; i++ { 
        go func() { 
            mu.Lock() // lock the variable
            v := counter
            // time.Sleep(time.Second) // put the sleep the 
            runtime.GoSched()
            v++
            counter = v
            mu.Unlock() // unlock the variable
            wg.Done()
        }()
        fmt.Println("$GoRoutines", runtime.NumGoroutine()) // we can see there's so many go routines goin ong
    }

    wg.Wait()
    fmt.Println("$CPU", runtime.NumCPU())
    fmt.Println("$GoRoutines", runtime.NumGoroutine())
    fmt.Println("$count", counter)
}

```

From the code above we just like the variable assignment before the process is cleared.

The results will be like below

![race condition gone](./images/race_condition_gone.png)

## Atomic

Atomic is a sub package from package sync. Package atomic is to proviceds 
memory primitives useful for implementing synchronization  which is gonna be 
Add the value of Int64. We will only increment our variables.

```go
package main

import (
	"fmt"
	"runtime"
	"sync"
	"sync/atomic"
)

func main() {
	// the go max procs is set according to the core you have
	fmt.Println("$CPU", runtime.NumCPU())
	fmt.Println("$GoRoutines", runtime.NumGoroutine())

    // create the variable to run the int 64 and countering the int 64
    var counter int64

	// counter := 0
	const gs = 100

	var wg sync.WaitGroup
	wg.Add(gs)

	// use the GoSched
	for i := 0; i < gs; i++ {
		go func() {
            // we can write and read in the safe environment
            atomic.AddInt64(&counter, 1)
            runtime.Gosched()
            fmt.Println("Counter", atomic.LoadInt64(&counter))
			wg.Done()
		}()
		fmt.Println("$GoRoutines", runtime.NumGoroutine()) // we can see there's so many go routines goin ong
	}

	wg.Wait()
	fmt.Println("$CPU", runtime.NumCPU())
	fmt.Println("$GoRoutines", runtime.NumGoroutine())
	fmt.Println("$count", counter)
}

```

From the output of the program above is to create the counting number but without swapping getting any race condition using the sync/atomic package. 

To test the source code just go to [here](https://github.com/gricowijaya/go-exercises/tree/main/concurrency)

## Practice

### 1 

In Addition to the main goroutine, launch two additional go routines
    - each additional goroutine should print something out
Use waitgroups to make use each goroutine finishes before your program exists

[Solution](https://raw.githubusercontent.com/gricowijaya/go-exercises/main/practice/concurrency-practice/first.go)  

### 2 

This exercise will reinforce our understanding of method sets:
    1. create a type person struct
    2. attach a method speak to type pointer to a person 
        2.1 `* person`
    3. create a type human interface 
        3.1 to implicitly implement the interface, a human must have the speak method
    4. create func "Say Something"
        4.1 have it take in a human as a parameter
        4.2 have it call the speak method
    5. show the following in your code
        5.1 you Can pass type `* person` into saySomething        
        5.2 you Cannot pass type `person` into saySomething        
    6. here's a hint
        6.1 https://play.golang.org/p/FAwcQbNtMG

[Solution](https://raw.githubusercontent.com/gricowijaya/go-exercises/main/practice/concurrency-practice/second.go)  


### 3 

Using goroutines, create an incrementer program:
    1. have a variable to hold the incrementer value
    2. launch a bunch of goroutines  
        2.1 each go routines should
            2.1.1  read the incrementer value
                2.1.1.1 store it in a new variable 
            2.1.2  yield the processor with runtime.Gosched()
            2.1.3  increment the new variable
            2.1.4  write the value in the new variable back to incrementer variable
    3. user waitgroups to wait for all of your goroutines to finish 
    4. the above will create a race condition
    5. Prove that it is a race condition by using the -race flag
    6. here's a hint
        6.1 https://play.golang.org/p/FYGoflKQej

[Solution](https://raw.githubusercontent.com/gricowijaya/go-exercises/main/practice/concurrency-practice/third.go)  

### 4 

fix the race condition before that we've created in the previous exercise by using package mutex:
    1. here's a hint
        1.1 https://github.com/GoesToEleven/go-programming
        1.2 read the documentation https://pkg.go.dev/sync

[Solution](https://raw.githubusercontent.com/gricowijaya/go-exercises/main/practice/concurrency-practice/fourth.go)  

### 5 

fix the race condition before that we've created in the previous exercise by using package atomic:
    1. here's a hint
        1.1 https://github.com/GoesToEleven/go-programming
        1.2 read the documentation https://pkg.go.dev/sync
[Solution](https://raw.githubusercontent.com/gricowijaya/go-exercises/main/practice/concurrency-practice/fifth.go)  

