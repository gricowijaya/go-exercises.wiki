Coverage in Programming is just to cover as much as possible your code with tests. 

First of all let's type `go help test` and `go help testflag` to get more information.

We can have so many coverage from the previously created code in the benchmarking etc here we can try to run the test with the command below. 

```bash
go test -cover
```

We can also use to write the cover profile into a file for logging.

```bash
go test -coverprofile cover.out
```

If you want to use the html version just run 

```bash
go tool cover -html=c.out
```

To learn more

```bash
go tool cover -h 
```


