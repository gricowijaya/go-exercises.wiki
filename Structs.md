## Structs

Struct is a data structure that consists of different Data Type 
which can be aggrogated 

```go
package main
import("fmt")

type person struct {
  first string
  last string
}

func main() {
    p1 := person {
      first: "James",
      last: "Bond",
    }
    
    p2 := person {
      first: "Miss"
      first: "Moneypenny"
    }

    fmt.Println(p1)
    fmt.Println(p2)
}

```

## Embedding Type

To approaching the OOP in Go we can try to create just like this.

```go
package main
import("fmt")

type person struct {
  first string
  last string
}

type secretAgent struct {
  person
  ltk bool // license to kill
}

func main() {

    sa1 := secretAgent{
      person: person {
        first: "James",
        last: "Bond",
      },
      ltk: true,
    }
    
    p2 := person {
      first: "Miss"
      first: "Moneypenny"
    }

    fmt.Println(p1)
    fmt.Println(p2)
}

```

## Anonymous Structs

If We need a struct in little area.

```go
import("fmt")

type person struct {
}

func main() {

    p1 := struct {
      first string
      last string
      age int
    }{
      first: "James",
      last: "Name",
      age: 32 ,
    }

    fmt.Println(p1)
}

```
