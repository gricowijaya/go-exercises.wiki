Now we will create a benchmarking example from the below code for string manipulation let's create the package called `stringmanipulation`. 

```bash
mkdir stringmanipulation
```

create the main.go file for the source code.

```bash 
touch stringmanipulation/main.go
```

In the `stringmanipulation/main.go` we provide the code below.

```go
package stringmanipulation

import "strings"

// this is the function to concatinate the string
func Cat(xs []string)  string { 
    // create a value of type string
    s := ""
    for _, v := range xs { 
        s += v // takes what ever in s into v
        s += " " // add " " into s
    }
    return s 
}

// this is the function to join the string that has been concatinate
func Join(xs []string) string { 
    return strings.Join(xs, " ") // using the Join() function from the package strings
}

```

After that create a repository on your github to import the package to be used in our example program.   

![create-repo](./images/create-repo.png)

In the above image we can see that i have an error but in yours should be not like that, it's because i already create the repo in github.

After that we can commit and push the repo it should be turn like this.

![repo-results](./images/repo-results.png)

So now we can try to create another directory to import the package

```bash 
mkdir testingstringmanipulation 
```

Now let's create the `main_test.go` for creating the benchmarking

```bash
touch main_test.go
```

inside the main_test.go we create the code just like below for benchmarking.  

```go
package stringmanipulation

import (
    "testing"
    "strings"
)

// example string for test the benchmarking   
const s = "We ask ourselves, Who am I to be briliant, gorgeous, talented, fabulous? Actualy, who are you not to be> Your playing small does not serve the world, There is nothing englightened about shrinking so that other people won't feel insecure around you. We are all meant to shine, as children do, We were born to make manifest the glory that is withing us. It's not just in some of us; it's in everyone. And as we let our own fear, our presence automatically liberates others. - Mariiane Williamson "

// create a slice of string for the function 
var xs []string

// benchmark for Cat
func BenchmarkCat(b *testing.B) { 
    // assign the string into slice of xs string 
    xs = strings.Split(s, " ")
    // benchmark the Cat function
    for i := 0; i < b.N; i++ {
        // call the cat function
        Cat(xs)
    }
}


// benchmark for Join
func BenchmarkJoin(b *testing.B) { 
    // assign the string into slice of xs string 
    xs = strings.Split(s, " ")
    // benchmark the Join function
    for i := 0; i < b.N; i++ {
        // call the join function
        Join(xs)
    }
}
```

Now let's test  

```bash
go test -bench -json . >> bench.json
```

### Reviews

From all the commands we do we can do this

```bash
go test
go test -bench.
go test -cover
go test -coverprofiles c.out
```


