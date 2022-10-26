Writing a test in programming is to check are the function you make are go exactly just like what you want. This can be called a Test Driven Development. It's just more programming.  

We use the testing package and we use that test to do check into the functions we created. The test should be using `_test.go`. If you wnat to create the test then you should put the test in the same package as the one being tested.   

Run test which using a `go test`

We can try to use this [reference](https://www.golang-book.com/books/intro/12) for our testing. 

Let's create a test driven development.

1. You'll need to create a directory let's call it `basicmath`. 

```bash
mkdir basicmath
```

2. Then create a file inside the `basicmath` let's create a function called `sum.go`, inside of it just put this 

```go
// this is the package of basic mathematical operations 
package basicmath

// function sum takes two parameters a and b to be summarizes
func Sum(a int, b int) int { 
    return a + b
}
```

3. Let's create a new file called `sum_test.go`

```go
// use the same package as the function we want to test
package basicmath

// we should import the testing package
import "testing"

func TestSum(t *testing.T) { 
    // here we create the result variable
    var result int 
    // let's put the return value of sum(a, b) into result
    result = Sum(1, 3)
    // if 1 + 3 is not equal to 4 then print error
    if result != 4 { 
        t.Error("Expected 4, got ", result)
    }
}
```

4. Let's `go mod init` before we run the test. 

```bash 
go mod init github.com/<username>/basicmath
```

5. Let's try to run the test 

```bash
go test
```

6. We should get the result just like below image.

![gotestresult](./images/gotestresult.png)


As you can see in the step 4 we create a function called `TestSum` that's because the function we want to test called `Sum`. But that is one case, how we will know if the test is cleared or not by using another value. we can change the program of `sum_test.go` using a few steps of algorithm below.

1. Create a struct of test pair.

```go

type testpair struct { 
    // need to be a slice of int because we will assign a value for parameter a and b
    values []int
    // the returned result of Sum()
    results int
}

```

2. Create the tests

```go
// Let's create an array of testpair.
var tests = []testpair { 
    {[]int{1, 3}, 4},
    {[]int{2, 4}, 6},
    {[]int{10, 4}, 14},
    {[]int{10, 134}, 234},
}
```

3. Refactor the code of the `TestSum`. 

```go
// refactor
func TestSum(t *testing.T) { 
    // loop through the tests value
    for _, pair := range tests { 
        // in the function of Sum we pass two parameters then we will get the value of index [0] and index[1] of the slice of values
        resultValue := Sum(pair.values[0], pair.values[1])
         // check the result
         if resultValue != pair.results { 
            // If there's an error give the error 
            t.Error(
             "For ", pair.values, 
             "expected", pair.results, 
             "got", resultValue, 
            )
         } 
    }
}

```

4. Let's put the code together

```go

type testpair struct { 
    // need to be a slice of int because we will assign a value for parameter a and b
    values []int
    // the returned result of Sum()
    results int
}

// Let's create an array of testpair.
var tests = []testpair { 
    // values , results
    {[]int{1,3}, 4},
    {[]int{2, 4}, 6},
    {[]int{10, 4}, 14},
    {[]int{10, 134}, 144},
}

// refactor
func TestSum(t *testing.T) { 
    // loop through the tests value
    for _, pair := range tests { 
        // in the function of Sum we pass two parameters then we will get the value of index [0] and index[1] of the slice of values
        resultValue := Sum(pair.values[0], pair.values[1])
         // check the result
         if resultValue != pair.results { 
            // If there's an error give the error 
            t.Error(
             "For ", pair.values, 
             "expected", pair.results,  // the value we expected
             "got", resultValue,        // what the value is really resulting from the test.
            )
         } 
    }
}
```

This method of test driven development can be great if you have a complex function. There are many way to handle the error from the testing you can use `Fatal` or `fmt.Errorf` it's up to you to choice.     

### Test Examples

We can create an Test Examples in the Go Documentation is also good for your documentation it's preview how your function should behave when people are using your code. remember the package of `basicmath` we created earlier? we can use that for to create the test examples.    

we can create a new file in the directory of `basicmath` which is we can create by creating a `Example` function. That file can be called `math_test.go`.

1. Create the file

`cd basicmath`
`touch math_test.go`

2. Fill the code with the below examples 

```go
package basicmath

import("fmt")

// create the example function
func ExampleSum() { 
    fmt.Println(Sum(3,4))
    // the below Code for output should be provided for the Example output
    // Output:  
    // 7
}
```

3. See the Document

```bash
godoc --http :3032
```

4. You should see the package in the basicmath is now having some examples init

![examplesum](./images/examplesum.png)

### Golint

Go lint is to report the poor coding style, it helps you to create a clean code in the go programming. 

To Install just do this 

```
go get -u github.com/golang/lint/golint
```

But don't always trust go lint sometimes it gives you false positive and false negative.

### Benchmarking

To measures the performance of your code. Let's try to create a benchmarking code.


```bash
touch main.go
mkdir benchmarking
```

in `benchmarking/main.go`

```go
package benchmarking

import "fmt"

func Greet(s string) string { 
    return fmt.Sprint("Welcome ", s);
}

```

in `main.go`

```go
package main

import (
    "fmt"
    "github.com/gricowijaya/benchmarking"
)

func main() {
    fmt.Println(benchmarking.Greet("GeRico"))
}

```

Let's run it.

```bash
go run main.go
```

Let's create the benchmarking

```
touch benchmarking/main_test.go
```

in the `benchmarking/main_test.go` 

```go
package benchmarking

import (
    "testing"
    "fmt"
)

func TestGreet(t *testing.T) { 
    s := Greet("James")
       if s != "Welcome James" { 
            t.Error("got", s, "expected", "Welcome James")
       }
}

func ExampleGreet() { 
    fmt.Println(Greet("James"))
    // Output:
    // Welcome James
}

func BenchmarkGreet(b *testing.B) { 
    // benchmarking will run your code a lot of times that's why you should use the loop, so it'll determine how many time it runs.
    for i:= 0; i< b.N; i++ { 
        Greet("James")
    }
}

```

Now let's test it first.

```
go test
```

If it's fine that we can benchmark it using this command

```
go test -bench .
```

My results is just like this.

![benchmarktest](./images/benchmarktest.png)

For more info just type `go help testflag`


