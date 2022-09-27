# Go <a name="why"></a>

Why Use Go ? There's Node JS

It is a compiled driven language, progress in the directory according to the https://www.openmymind.net/assets/go/go.pdf 
we can develop the application we want using this dir

```bash
mkdir {{parent_dir}}/go/src
```

Using the go programming language we can try to create the main function. 
Using the main package example code  

```go
package main 
 
func main() {
  println("Helo World")
}

```

---

After we write the code we can compile with  

```bash
go run main.go
```

or if you want to create the executable files you can create the go build main.go.

```bash
go build main.go
```

then we can have the executable of the source code of hello world program.  

That's basically the process so we can try to write the Makefile.

---

## Running every Section <a name="practice"><a/>

To run every section of this writing excercices you can try to type this.

```bash
make build run
```

Generally I write the make file just like below snippets

```Makefile
build:
	cd ./bin/; go build ../src/main.go;

run: 
	cd ./bin; ./main; cd ..
```

so the directory of every exercices should be 

```bash
.
└── {{Exercices Name}}
    └── go
        ├── bin
        │   └── main
        ├── Makefile
        └── src
            └── main.go
```

That way we can try to run the compiled program using Makefile.

## Running local documentation <a name="localdocumentation"> </a>

documentation at 

```bash
godoc -http=:6060
```

---

## Go Modules <a name="gomod"></a>   

It's an additional features into which to simplify the package for Go Workspace Program.    

## Go Workspace <a name="goworkspace"></a>

Go Workspace is opinionated for efficiency and organized project with the team. There's certain convention in the go workspace. Example for using the Folder

```bash
.
├── bin -------------------> for binary files
│   └── main --------------> the binary files
├── Makefile --------------> where to create the makefile  
├── pkg -------------------> using the package (archived files)
└── src -------------------> source code
    └── github.com --------> the control integration provider maybe github or gitlab
      └── <username> ------> the username in that provider
        └── <folder with the code for project or repo> ----> the username in that provider
```

The `pkg` folder is to put the file of compiled archived library so we don't need to recompile.  

## Go Help Command <a name="gohelp"></a>


```bash
go help
```
---

## Environment Variables <a name="environment"></a>

Two Important Environment Variables

```env
GOPATH = workspace
GOROOT = binary installation of Go
```

Just Type

```bash
go env 
```

## Create the module.  <a name="createmodule"></a>

First of all we need to create the module in the project directory with this command 

```bash
go mod init <name of the module>
```

## Auto Formatting the Files <a name="autoformatting"></a>

So Go have this features with the command `fmt` so all code will look the same. Just run 

```bash
go fmt <dir/files you want to format> 
```

So for examples if we create the files `src/main.go` like this

```go
package main

import ( "fmt" )

func main() {
fmt.Println("Hello World") --> this is bad
}
```

It can get some troubles if we work we a team so we can go 

```
go fmt src/main.go
```

It will automatically format the code for us just like below snippets.    

```go
package main

import ( "fmt" )

func main() {
  fmt.Println("Hello World") --> this is better
}
```

## Go Modules <a name="gomodules"></a>


Go Modules is to managing the packages we install, so if our software is dependant about a software we should just configure it with the go modules.

ref: https://go.dev/blog/using-go-modules

OCT 15th WISUDA KA OKA.

## Initialize <a name="initialize"></a>

creates a new module

```bash
go mod init
```

We can create the file dir for the module:

```bash
mkdir new-exercises
```

then after creating the directory we go into that directory. 

```bash
cd new-exercises
```

then launch into programming code editor

```bash
touch hello.go && nvim hello.go

```

and after that module we can put the code in the `hello.go`  


```go
package hello

func Hello() string {
  return "Hello, World"
}
```

and create more such as `hello_test.go`

```go
package hello

import "testing"

func TestHello(t *testing.T) {
  want := "Hello, World"
          if got := Hello(); got != want {
            t.Error
          }
}
```

when creating the go-modules we should create the namespacing such as bin/ src/ 

such as this below.

```bash
go mod init new-exercises.com/gricowijaya/new-exercises
```

after that we can get the go.mod file. 

we can try to cat the `go.mod` file

## Adding the dependency <a name="adddependency"></a>

```bash
go get github.com/rsc/quote
```

then do testing the module is running or not

```go
go test
```

then after it's all good we can modify the file `hello.go` file 

in the hello file is we can create the import file and after that we can do go mod init 

```go
package hello

import "rsc.io/quote"

func Hello() string {
  return "Hello, World"
}
```

There are direct dependencies and indirect dependencies. --> search more about this.

If we want to get all package list then we can create 

```bash
go list -m all
```

To get all the packages 

NOTES : both `go.mod` and `go.sum` must be checked in the version control 

## Upgrading the dependency <a name="upgradedependency"></a>

We should list the file first such as using this command:

```bash
go list -m all
```

after that we can also get the try to get the content of the `go.mod` file : 

```bash
cat go.mod
```

for example we want to upgrade the `rsc.io/sampler`

just type 

to get the latest

```bash
go get rsc.io/sampler
```

to specify the version

```bash
go get rsc.io/sampler@v0.3.0
```

