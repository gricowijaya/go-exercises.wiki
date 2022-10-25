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

// we should impor the testing package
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
             "expected", pair.results, 
             "got", resultValue, 
            )
         } 
    }
}
```

This method of test driven development can be great if you have a complex function. There are many way to handle the error from the testing you can use `Fatal` or `fmt.Errorf` it's up to you to choice.     




