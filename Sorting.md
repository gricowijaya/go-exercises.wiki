## Built in sort

Let's say we have a slice of int and string just like the code below.  

```go
package main

import("fmt")

func main() {
    sliceOfInt := []int{4, 7, 3, 42, 18, 16, 56, 12}
    sliceOfString := []string{"B", "S", "A", "E", "U", "N", "C", "O", "R"}

    fmt.Println(sliceOfInt)      // output : [4 7 3 42 18 16 56 12] 
    fmt.Println(sliceOfString)   // output : [B S A E U N C O R]
}
```
according to [sort](https://pkg.go.dev/sort) we can use the `sort.Ints(<element>)`
After we read the documentation how to sort the int we can try to sort it 
let's transform the code above to print the sorted slice 


```go
package main

import(
    "fmt"
    "sort"
)

func main() {
    sliceOfInt := []int{4, 7, 3, 42, 18, 16, 56, 12}
    sliceOfString := []string{"B", "S", "A", "E", "U", "N", "C", "O", "R"}

    fmt.Println("before", sliceOfInt)          // output : [4 7 3 42 18 16 56 12] 
    fmt.Println("before", sliceOfString)       // output : [4 7 3 42 18 16 56 12] 

    // call the function according the data type of the slice
    // this function below will sort the slice in increasing order
    sort.Ints(sliceOfInt)
    sort.Strings(sliceOfString)

    fmt.Println("after", sliceOfInt)           // output : [4 7 3 42 18 16 56 12] 
    fmt.Println("after", sliceOfString)        // output : [4 7 3 42 18 16 56 12] 
}
```
And the output is just like below:

```go
before [4 7 3 42 18 16 56 12]
before [B S A E U N C O R]
after [3 4 7 12 16 18 42 56]
after [A B C E N O R S U]
```

So if you want to sort the slice first see what data type is the slice and then we use that datatype for the `sort` function 

What if i want to do custom sort? Well Keep Reading..

## Custom Sort

What if we have a struct to sort or anything else? now let's see the code below.

```go
package main

import("fmt")

type person struct {
    first string
    age int
}

func main() {
    // define the person
    p1 := person{"Ajeng", 20}
    p2 := person{"Wahyu", 25}
    p3 := person{"Dimas", 32}
    p4 := person{"Zul", 40}

    // create a slice of person which resulting in people 
    people := []person{p1, p2, p3, p4}

}
```

From the code above we can see that there are four person But we want to 
sort by the age of the person then how? we can also implement the [Sort](https://pkg.go.dev/sort#Sort) 
function Sort just like the code below

```go
package main

import(
    "fmt"
    "sort"
)

type person struct {
    first string
    age int
}

// to do custom sort we can 
// 1. create a type call byAge which is a person type. 
type ByAge []person

// 2. then create a function that'll accepting ByAge type 
//    type for the implementation of ByAge sorting
// each function to get the length, swapping the value, 
// and checking either the value is lesser or greater 
// then the next value  
// and the function below is implementing the Sort method
func (a ByAge) Len() int           { return len(a) }
func (a ByAge) Swap(i, j int)      { a[i], a[j] = a[j], a[i] }
func (a ByAge) Less(i, j int) bool { return a[i].age < a[j].age }

func main() {
    // define the person
    p1 := person{"Ajeng", 20}
    p2 := person{"Dimas", 32}
    p3 := person{"Zul", 40}
    p4 := person{"Wahyu", 25}

    // create a slice of person which resulting in people 
    people := []person{p1, p2, p3, p4}

    fmt.Println("before sort by age ", people)

    sort.Sort(ByAge(people));

    fmt.Println("after sort by age", people)
}
```

Now the Output of the program above is just like below.

```txt
before sort by age  [{Ajeng 20} {Dimas 32} {Zul 40} {Wahyu 25}]
after sort by age [{Ajeng 20} {Wahyu 25} {Dimas 32} {Zul 40}]
```

Now For Practice we can try to create sorting based on the name  

To do that we can do the same thing with implementing the Sort() function.

```go
package main

import(
    "fmt"
    "sort"
)

type person struct {
    first string
    age int
}

// create the ByName Struct 
type ByName []person

func (a ByName) Len() int           { return len(a) }
func (a ByName) Swap(i, j int)      { a[i], a[j] = a[j], a[i] }

// here we can create the sorting function by comparing the `first` key rather then the `age` key 
func (a ByName) Less(i, j int) bool { return a[i].first < a[j].first } 

func main() {
    // define the person
    p1 := person{"Ajeng", 20}
    p2 := person{"Dimas", 32}
    p3 := person{"Zul", 40}
    p4 := person{"Wahyu", 25}

    // create a slice of person which resulting in people 
    people := []person{p1, p2, p3, p4}

    fmt.Println("before sort by name ", people)

    sort.Sort(ByName(people));

    fmt.Println("after sort by name", people)
}
```

And the output will be :

```txt
before sort by name  [{Ajeng 20} {Dimas 32} {Zul 40} {Wahyu 25}]
after sort by name [{Ajeng 20} {Dimas 32} {Wahyu 25} {Zul 40}]
```
