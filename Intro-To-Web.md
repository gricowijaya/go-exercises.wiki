In Golang most of the Web Programming is using the two core pacakge such as`net/http` and `mutex`. the first package or `net/http` is the package on using the hyptertext transfer protocol to send a REST API and `mutex` package is used to handle the racing condition of a function. Let's first try to use the `net/http` package first. 

```go
package main

import(
    "fmt"
    "html"
    "net/http"
    "log"
)

func main() { 
    const port = ":3333"
    // home endpoint
    http.HandleFunc("/", func(w http.ResponseWriter, r *http.Request) {
        fmt.Fprintf(w, "Hello World from endpoint %q", html.EscapeString(r.URL.Path))
    })

    // create the listener in here
    fmt.Printf("Listening in %s", port);
    log.Fatal(http.ListenAndServe(port, nil))
}
```

The thing we need to note in this code is there's an endpoint which we create in the `HandleFunc` function. That endpoint happens to be "/" so it's just a "home endpoint". Why you may ask... that's because when we try to serve the code into a server it'll return the word of `Hello World From endpoint "/"` let's run and run it with the command of .

```bash
go run main.go
```

If it success then it should return the string of `Listening in :3333` just like the screenshot below.

![listening3333](./images/listening3333.png)

After that let's open our browser to see the home directory by going to http://localhost:3333, and we should see just like the result below.

![listening3333web](./images/listening3333web.png)

and congrats now you are success by creating an hello world endpoint for intro to backend Web Programming in go.

In the Next Step we can try to create a returned value from the endpoint and thus we created a simple REST API with Go.


