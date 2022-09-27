# Packages <a name="packages"></a>

To Use the standard library you can use this link to read the documentation

https://pkg.go.dev/std


`_` (throwing null error)

every program have package main and func main();

for example:

```go
package main 

import ( "fmt" )

func main() {
  n, _ := fmt.Println("Hello, world", 42, true)
  fmt.Println(n)

  // the _ is returning null error (if there's an error);
}
```
