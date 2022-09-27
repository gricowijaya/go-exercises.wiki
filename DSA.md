## Array

Declaring an array in go programming language can be written in different method such as

in programming is an 0 based index

```go
package main

import("fmt")

func main() {
  array := [3]string{"one", "two", "three"}
  fmt.Print(array); // output [one two three]
}

```

We also can use the var keyword just like the below snippets

```go
package main

import("fmt")

func main() {
  var number_of_array = [3]int{1, 2, 3}
  fmt.Println(number_of_array[1]) // output = 2
}
```

for accessing the array we can use the loops such as for in range or regular for loops just like the snippets below:

```go
package main

import("fmt")

func main() {
  var number_of_array = [10]one{1, 2, 3, 4, 5, 6, 7, 8, 9, 10}
  for i := 1; i <=10 ; i++ {
    fmt.Println(`using the for loop`, array[i]);
  }

  for _, value := range number_of_array {       // use a blank identifiers 
    fmt.Println(`using the for in range loop `, value);
  }
}

```

you can choose however you like to loops the array either with the regular for loops or the for in range loop

Arrays are useful but use slices instead. 

one more example

```go
package main 

import("fmt")

func main() {
  var x[3]int
  var y[10]int
  fmt.Printf("%t", x)
  fmt.Printf("%t", y.len)
}
```

To get a length of an array we can use the `len` function. 

## Slices

Slices is one of the Aggrogate data types which sometime called structure types which is composite data types which called structure.
Which is a composite literal.

```go
package main 

import("fmt")

func main() {
  // x := []type{values} COMPOSITE literal
  x := []int{1 , 2, 3, 4, 5, 6} // x is a slice ([]) of int
  fmt.Println(x);
}

```

To loop over a value in a slice we can try to create just like the below functions 


```go
package main

import("fmt")

func main() { 
  //
  x := []int{1 , 2, 3, 4, 5, 6} // x is a slice ([]) of int
  fmt.Println(x);

  for index, value := range x {
    fmt.Printf("This is the element of %d is %d", index, value)
  }
}
```
After we try to create the slices of slice using the `:` (colon operator) 

```go
package main

import("fmt")

func main() { 
  //
  x := []int{10, 20, 30, 40, 50, 60} // x is a slice ([]) of int
  fmt.Println(x[1:2]); // output will be 20 because will get the element that start from index 1 up to element that before index 2 which is 20  
}
```

In Slice we also can append to a slice which we can add the value into it. 


```go
package main

import("fmt")

func main() { 
  x := []int{10, 20, 30, 40, 50, 60} // x is a slice ([]) of int
  fmt.Println("before append", x)
  x = append(x, 80, 70, 90 )         // append 80, 70, 90 into x
  fmt.Println("after append", x)

  y := []int{1,45,433,432,678}
  x  = append(x, y...)

  fmt.Println("After appended with y ", y)

  x = append(x[:5], x[6:]...) // remove the element between the 5th and 6th index 
  fmt.Println("After remove the element ", x)
  
}
```
## Multi Dimensional Slice

We can declare the multi dimensional slice just like the main slice declaration for the go programming language except with a slices in side the slices for example:

```go
package main

import("fmt")

func main() { 
  x := []int{10, 20, 30, 40, 50, 60} // x is a slice ([]) of int
  y := []int{1,45,433,432,678}

  z := [][]int{x, y}
  fmt.Println("multi dimensional slices ", z) // output will be [[10, 20, 30, 40, 50, 60] [1, 45, 433, 432, 678]] 
}
```

think of it just like a spreadsheet to better visualization

```
[
  [10, 20, 30, 40, 50, 60], 
  [1, 45, 433, 432, 678]
]
```

## Map

What is maps is a key value store which is store some value based on the key.

Language specification

```go
package main

import("fmt")

func main() { 
  m := map[string]int{
    "James" : 32,
    "Miss Money": 28,
  }

  fmt.Println(n);
  fmt.Println(m["James"]) // output : 32
  fmt.Println(m["Barnabas"]) // output : 0 -> because the value is not stored in the maps

  v, ok := m["Barnabas"]     // use the comma ok idiom
  fmt.Println(m["Barnabas"]) // output : 0
  fmt.Println(v)             // output : 0
  fmt.Println(ok)            // output : false

  // we can combine it with an if statme just like this 
  if v, ok := m["Barnabas"]; ok {
    fmt.Println("It's in there")
  }
}
```

Hold references to an underlying data structure it can be distinguish a missing 
entry of value. 

```go
package main

import("fmt")

funct main() { 
  m := map[string]int{
    "James":32,
    "Miss Moneypenny":27,
  }
  fmt.Println(m)
  fmt.Println(m["James"])
  fmt.Println(m["Barnabas"])

  v, ok := m["Barnabas"]
  fmt.Println(v)
  fmt.Println(ok)

  if v, ok := m["Barnabas"]; ok { fmt.Println(v) }
```

### Adding Element & Range


```go
package main

import("fmt")

func main() { 
  m := map[string]int{
    "James":32,
    "Miss Moneypenny":27,
  }
  fmt.Println(m)
  fmt.Println(m["James"])
  fmt.Println(m["Barnabas"])

  v, ok := m["Barnabas"]
  fmt.Println(v)
  fmt.Println(ok)

  m["Todd"] = 44
  if v, ok := m["Barnabas"]; ok { fmt.Println(v) }

  for k, v := range m {
    fmt.Println("Print the ", k, v);
  }

  xi := []int{4,2,3,4,1,54}

  for i, v := range xi {
    fmt.Println(i, v);
  }
}
```

### Delete from a Map

``` go 
package main

import("fmt")

func main() { 
  m := map[string]int{
    "James":32,
    "Miss Moneypenny":27,
  }
  fmt.Println(m)
   delete(m, "James")

   delete(m, "Ian Fleming")

  fmt.Println(m["Miss Moneypenny"])
  fmt.Println(m["Ian Fleming"])

  if v, ok := m["Miss Moneypenny"]; ok {
    fmt.Println("value", v);
    delete(m, "Miss moneypennny")
  }
}
```

