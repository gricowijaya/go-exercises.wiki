Javascript Object Notation marshalling a JSON which is a data that transferred into other application.
go into golang.org and read the package documentation or godoc.org which is /encoding/json 

There's a marshal and unmarshalling using the package json we can create the encoding.

Marshalling is turning our define struct into json.

## Marshalling

```go
package main
import("fmt")

type person struct {
    first string
    last string
    age int
}


func main() {
    p1 := person {
        first :"Testing",
        last: "1", 
        age: 32
    }

    p2 := person {
        first :"Testing",
        last: "2", 
        age: 33
    }

    people := []person{p1, p2}

    fmt.Println("people")
}

```

this'll print the value of person slice but if we want to serve it as 
json we need to use the json.Marshal(slice) and to be noted that the person struct
should be have the Capital the struct just like 

```go
type person struct {
    first string
}
```
should be 

```go
type person struct {
    First string
}
```

According to the documentation we can try to create the person struct json with the code below


```go
byteOfString, err := json.Marshal(<<struct>>)

// if there's an error print out the error  
if err != nil {
    fmt.Println(err)
}

// if there's no error print the string literal as json
fmt.Println(string(byteOfString))
```

then after that we can see the results just like below

```json
[
{"First":"Testing","Last":"1","Age":32},
{"First":"Testing","Last":"2","Age":33}
]
```

## Unmarshal

```go
package main

import(
    "fmt"
    "encoding/json"
    "os"
)

type person struct {
    First string
    Last string
    Age int
}


func main() {
    data := `[{"First":"Testing","Last":"1","Age":32},{"First":"Testing","Last":"2","Age":33}]`
    byteOfString := []byte(data) 

    var people []person

    fmt.Println("this is the content of string literal json data :", data)

    // unmarshal the data and save into the people memory address
    err := json.Unmarshal(byteOfString, &people)
    if err != nil {
        fmt.Println(err)
    }

    fmt.Println("this is the content of unmarshaled data in the people struct:", people)

    // get the value of the people slice value
    for i, value := range people {
        fmt.Println("The Index ", i, " value of ", value)
    }  
}
```
