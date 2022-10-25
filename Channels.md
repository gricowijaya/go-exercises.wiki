Channels are a higher lever order way to write a concurrent code. 
Which we can use the differences for concurrency the better concurrent code 
Let's review what is concurrent code. Concurrent code is a goroutines which 
run at the same time and will proccess a function at the same time.

The Control of the program is not just one thread in now we have multiple processes.

Think the process just like football team which need to be coordinate and teamwork. 

## Channels Block

Let's try to write it using the code below. 

```go 
package main

import "fmt"

func main() { 
    c := make(chan int)

    c <- 42

    fmt.Println(<-c)
}

```

The code above is will sleep because the transaction cannot occur because the 
send and receive is blocked because the func main and create a channel of int and   
put the 42 value. To Fix it just like below by using a go routine which will 
go concurrent. 

```go
package main

import "fmt"

// main go routine will fire the other routine 
func main() { 
    c := make(chan int)

    // this routine wil be fired by main
    go func() { 
        c <- 42
    }()

    fmt.Println(<-c)
}

```

There's another way tho. Which will be a successfull buffers channels.


```go
package main

import "fmt"

func main() { 
    // create a buffered channels which will allow certain value which allow 
    //  one value to sit into the channel
    c := make(chan int, 1) // 1 buffer

    c <- 42

    fmt.Println(<-c)
}
```

Meanwhile an unsuccessful buffer is just like below

```go
package main

import "fmt"

func main() { 
    // create a buffered channels which will allow certain value which allow 
    //  one value to sit into the channel
    c := make(chan int, 1) // 1 buffer

    c <- 42
    c <- 43 // cannot be ran because the channel is just for one buffer which will occur a deadlock

    fmt.Println(<-c)
}

```

So now you might be thinking that if i want a big buffer than just increase the buffer,
Well now we can try to implement the idea just like below. 

```go
package main

import "fmt"

func main() { 
    c := make(chan int, 2) // 2 buffer

    c <- 42
    c <- 43 // cannot be ran because the channel is just for one buffer which will occur a deadlock

    fmt.Println(<-c)
    fmt.Println(<-c)
}
```

The code above will sometimes crash the system because you'll never know the threshold
Will it's an important concept but try to stay away from the buffered channel.

## Channels Documentation

We already covered all the Types from the Go. Click to learn more about [Channels](https://go.dev/doc/effective_go#channels)    
from the Documentation

Click this too https://go-proverbs.github.io/

## Directional Channels

The before section is a bidirectional channel. Here which going to be using 
one directional channels. To read the channel type is to read from left to right.

```go
package main

import "fmt"

func main() { 
    // i can only send into the channels  
    c := make(chan <- int, 2) // 2 buffer notice the arrow

    c <- 42
    c <- 43 // cannot be ran because the channel is just for one buffer which will occur a deadlock

    fmt.Println(<-c) // error:  receive from send only type channels
    fmt.Println(<-c) // error:  receive from send only type channels
    fmt.Println("------")
    fmt.Prinf("%T\n", c) // let's check the type of the channels, output : chan int
```

To see more clear we can try just like below

```go
package main

import "fmt"

func main() { 
    // i can only send into the channels  
    c := make(chan int) // 2 buffer notice the arrow
    cr : = make(<- chan int) // receive
    cs : = make(chan <- int) // send

    fmt.Println("------")
    fmt.Printf("%T\n",c)   // bidirectional 
    fmt.Printf("%T\n",cr)  // receive channels 
    fmt.Printf("%T\n",cs)  // send channels   

    // we can convert the channels
    fmt.Printf("%T\n",(chan int)cr)
    fmt.Printf("%T\n",(chan int)cs)
```

## Implementation

How to implement the send and receive channels. 
This is to learn what happening into our channels. 


```go 
package main

import("fmt")

// create the control flow channels which will take the go off.
func main() { 

    c := make(chan int)

    go foo()
    go bar() 
    
    fmt.Println("About to exit")
}

// send  only an int
func foo(c chan<- int) { 
    // we're only going to be abel to put a value 
    c <- 42
}

// receive only an int
func bar(c <- chan int) { 
    fmt.Println(<-c)
}

```

The code above will output the About to Exit\m42 so we need to delete 
the go routine of the `go bar()` why? because it's just a receiving channels and 
to use that we don't need to use the `go` keyword. Which going to hold for it 
does what it does. 

So the output will be 42\mAbput To Exit

## Range of Channels

```go
package main

import("fmt")

// create the control flow channels which will take the go off.
func main() { 

    c := make(chan int)


    // send 
    go func() { 
        for i := 0; i < 1000; i++ { 
            c <- i  
        }
        close(c) // close that channels when it's closed it'll leaves the range loop and continue the flow
    }()
    // will loop through the channels
    for v := range c { 
        fmt.Println(v)
    }
    
    fmt.Println("About to exit")
}

```

## Select  

Channels Block and Channels Buffers will. Range loop will continue to hang out 
in there until it close. There's another concept is the `select` statement

```go
package main

import("fmt")

func main() { 
    eve:= make(chan int)
    odd:= make(chan int)
    quit:= make(chan int)


    // send
    go send(eve, odd, quit)

    // receive, we want to pull the value of the channels
    receive(eve, odd, quit)
    fmt.Println("About to exit")

}

func receive(e, o, q <- chan int) { 
    // loop until the condition of the select statement is satisfied
    for { 
        // select statement just like the switch case
        select { 
            // if the value is even then print
            case v := <- e:
                fmt.Println("From the eve channel ", v);
            case v := <- o:
                fmt.Println("From the odd channel ", v);
            case v := <- q:
                fmt.Println("From the quit channel ", v);
            return 
        }
    }

}

func send(e, o, q chan <- int) { 
    for i := 0; i < 100; i++ {
        if i % 2 == 0 {
            e <- i
        } else {
            o <- i
        }
        close(e)
        close(o)
        q <- 0
    }  
}
```

## Comma Ok Idiom 

We can try to create the comma ok idiom to learn the select statement even more.


```go
package main

import("fmt")

func main() { 
    eve:= make(chan int)
    odd:= make(chan int)
    quit:= make(chan bool)


    // send
    go send(eve, odd, quit)

    // receive, we want to pull the value of the channels
    receive(eve, odd, quit)
    fmt.Println("About to exit")

}

func receive(e, o,  <- chan int, q <- chan bool) { 
    // loop until the condition of the select statement is satisfied
    for { 
        // select statement just like the switch case
        select { 
            // if the value is even then print
            case v := <- e:
                fmt.Println("From the eve channel ", v);
            case v := <- o:
                fmt.Println("From the odd channel ", v);
            case i, ok := <- q:
                if (!ok) {
                    fmt.Println("From the quit channel ", i, ok);
                    return
                } else { 
                    fmt.Println("From comma ok", i)
                }
        }
    }

}

func send(e, o chan <- int, q <- chan bool) { 
    for i := 0; i < 100; i++ {
        if i % 2 == 0 {
            e <- i
        } else {
            o <- i
        }
        close(q)
    }  
}
```

The above code is to check if the channels is closed or not. 

another example

```go
package main

import("fmt")

func main(){
    c := make(chan int)
    go func() { 
        c <= 42
        close(c)
    }()

    v, ok = <-c

    // to check the values
    fmt.Println(v, ok)
    fmt.Println(c)
}

```

another example is just using these link:

[select receive](https://play.golang.org/p/62vRH3jeQ6)
[select send](https://play.golang.org/p/bv_vCcJ6zs)
[doesn't run](https://play.golang.org/p/o7Quy6wc6r)
[runs](https://play.golang.org/p/8ZMDPBqHwt)
[different way](https://play.golang.org/p/_CyyXQBCHe)

# Fan in 

Another Design Pattern is using the fan out and fan in. 
For example if we have many works to do then we can do a fan in the go routines 
into it  

```go
package main

import (
	"fmt"
	"sync"
)

func main() {
	even := make(chan int)
	odd := make(chan int)
	fanin := make(chan int)

	go send(even, odd)

	go receive(even, odd, fanin)

	for v := range fanin {
		fmt.Println(v)
	}

	fmt.Println("about to exit")
}

// send channel
func send(even, odd chan<- int) {
	for i := 0; i < 100; i++ {
		if i%2 == 0 {
			even <- i
		} else {
			odd <- i
		}
	}
    // close the channel after being looped
	close(even)
	close(odd)
}

// receive channel
// we are gonna send an int into fanin 
func receive(even, odd <-chan int, fanin chan<- int) {
	var wg sync.WaitGroup
	wg.Add(2)

	go func() {
		for v := range even {
			fanin <- v
		}
		wg.Done()
	}()

	go func() {
		for v := range odd {
			fanin <- v
		}
		wg.Done()
	}()

	wg.Wait()
	close(fanin) // ranging over fanin then we close
}

```

Click here to see the code from [Rob Pike](https://play.golang.org/p/buy30qw5MM).

## Fan out

Fan out pattern taking some work and putting chunks of work onto many go 
routines such as launch a thousand go routines to go code one then code 
the next then the serial. We can also do it parallel.

some example is just like this

[fan out in](https://play.golang.org/p/iU7Oee2nm7)
[throttle throughput](https://play.golang.org/p/RzR3Kjrx7q)


## Context

Tool to use in the concurrent pattern when you decide to cancel one process 
another process is killed to prevent leak go routines.

to read more just read [this](https://go.dev/blog/context)

Which each request is launching the go routines who working on a requests 
and the requests deadline to cross the API boundaries.
such as auth token, end user, request deadline.
Request is canceled will exit quickly which going to handle the request

readmore by 
[peter bourgon](https://peter.bourgon.org/blog/2016/07/11/context.html)

and read the library of [context](https://pkg.go.dev/context)

the context is need to be request data such as in the web programming we need 
to create such as body etc. 

There are a couple of function such [WithDeadline](https://pkg.go.dev/context#example-WithDeadline), [WithTimeout](https://pkg.go.dev/context#example-WithTimeout)

## Exercices

1. From the code below resolve the deadlock program.
    * create the solution using an anonymous function 
    * create the solution using a bufferred channel 

Deadlock caused by a 

```go
package main

import (
    "fmt"
)

// deadlock program channel is just for one buffer
func main() { 
    c := make(chan int)
    fmt.Println(<-c)
}
```

here are the [solution](https://raw.githubusercontent.com/gricowijaya/go-exercises/main/practice/channels/1/main.go)

2. Get the below code to run

[first code](https://go.dev/play/p/oB-p3KMiH6)

```go
package main

import (
	"fmt"
)

func main() {
	cs := make(chan<- int)

	go func() {
		cs <- 42
	}()
	fmt.Println(<-cs)

	fmt.Printf("------\n")
	fmt.Printf("cs\t%T\n", cs)
}
```

[solution](https://raw.githubusercontent.com/gricowijaya/go-exercises/main/practice/channels/2/first.go)

```txt
create receive the send-only channel cs
```
[second code](https://go.dev/play/p/_DBRueImEq)

```go
package main

import (
	"fmt"
)

func main() {
	cr := make(<-chan int)

	go func() {
		cr <- 42
	}()
	fmt.Println(<-cr)

	fmt.Printf("------\n")
	fmt.Printf("cr\t%T\n", cr)
}
```

Let's get these above code to run just like in the below the solution is just
like in this [solution](https://raw.githubusercontent.com/gricowijaya/go-exercises/main/practice/channels/2/second.go).

3. From the code below pull off the channels using a for range loop. 

```go
package main

import (
	"fmt"
)

func main() {
	c := gen()
	receive(c)

	fmt.Println("about to exit")
}

func gen() <-chan int {
	c := make(chan int)
for i := 0; i < 100; i++ {
		c <- i
	}

	return c
}
```

