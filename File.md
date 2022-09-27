## Writer Interface

Encoder is to write and Decoder is to read

type Writer is an interface so every type that has method of writer is also a Writer
we need to have the package os

We can use the File Print method such as Fprintln() because it's implement the Writer interface.

the example code is just like below.

```go
package main

import(
    "fmt"
    "encoding/json"
    "os"
    "io"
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
    for _, value := range people {
        // print the Println of value.
        fmt.Println(value)                                                        
        // print the value using the package os. 
        fmt.Fprintln(os.Stdout, value, " using the Fprintln")                    
        // print the string with io.WriteString.  https://cs.opensource.google/go/go/+/go1.19.1:src/io/io.go;l=311
        io.WriteString(os.Stdout, " Write using the io.WriteString method")
    }  
}

```

From the code above we can create a file writer function implemented with using the 
godoc.org using the `os` package. For Example just like below.

```go
package main

import (
	"encoding/json"
	"fmt"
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

    // trace the content
    fmt.Println("this is the content of unmarshaled data in the people struct:", people)

    // get the value of the people slice value
    for _, value := range people {

        // here we write a file using the os.WriteFile method which will
        // generate the file of with 644 permission
        os.WriteFile(value.First, byteOfString, 0644 ); 
    }  
}
```

But the code above will create the an auto generated file called Testing 
because it named after the first string that the compiler find the `First` 
key of the string. 

If we want to create a specific name of file then we will 
need to use another method and using another package called `os`  

The flow of creatin the file in go is just like this:
1. Create the file 
2. Open the file in write mode
3. Close the file.
4. Get the buffer to be written in the file 
5. Flush the buffer 

From the algorithm above we can create the code just like below using the `os` package. 

```go
package main

import (
	"bufio"
	"fmt"
	"log"
	"os"
)

type person struct {
    First string
    Last string
    Age int
}


func main() {
    // the data
    data := `[{"First":"Testing34","Last":"1","Age":32},{"First":"Testing","Last":"2","Age":33}]`

    // create the file path
    file := "./json/file.json"

    // create the file in here.
    f, err := os.Create(file)
    if err != nil {
        log.Fatal(err)
    }

    // create the buffer pass the file into the buffer for writing the data
    buffer := bufio.NewWriter(f)

    // get the value of the people slice value
    _, err = buffer.WriteString(data)
    if err != nil {
        log.Fatal(err)
    }

    fmt.Println("this is the content of string literal json data :", file)

    // flush the buffer data to get cleaner buffer if we want to write again
    if err := buffer.Flush(); err != nil {
        log.Fatal(err)
    }
}

```

From the code above we will create the file inside the json directory within a name of `file.json`  

which resulting like the image belo if we do `cat ./json/file.json` 

![FILE](./images/catjsonfile.png)

