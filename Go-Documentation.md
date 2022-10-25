First before you want to write documentation we can read the documentation first from [golang](golang.org) and [godoc](godoc.org). In the godoc.org we can get the third party documentation such as [uuid](https://pkg.go.dev/github.com/google/uuid), and many more, if you are confused what some syntax or code do just go to the documentation, it'll help you out. 


# Command Line Interface.

In Go Programming we have several command line interface that writes 
 
There's a command called `godoc` which extracts and generate the documentation to get the documentation in the terminal. 

NOTE it is different with the command `go doc` which print the documentation for a package, const, func, type, var, or method, etc.


## Go Doc (With Space)

Now type the `go` command which will get the command of go compiler.

now just type `go help doc`

If you give zero argument than it'll just open the documentation what ever the code is in your directory for example:

create a directory called `mymath` then create a file called main.go 

```bash
mkdir mymath

touch mymath/main.go

cd mymath/
```
Then put the code below into the `mymath/main.go`

```go
// package mymath providers ACME inc math solutions
package mymath


func Sum(xi ...int) int { 
    sum := 0 
    for _, v := range xi { 
       sum +=v
    }
    return sum
}

```

then do 


```bash
go doc mymath
```

If you want to do another just type what package you want it 


```bash 
go doc fmt.Println
```

Then read the results.

## Godoc (Without the space) 

Before use this command we need to install the godoc first using the `go install` command

To install just run this

```bash
go install golang.org/x/tools/cmd/godoc@latest
```

After installed just use this `godoc` command which can run a local server and you can have internet just use this. 

To use godoc you should use an open port of your computer 
for example:

```bash
godoc -http=:3030
```

after run the above command then we can go tho the link of `localhost:3030`  


without that we can use a 

```bash
godoc fmt Printf
```

And we can also use the `-src` flag to see the implementation code 

```bash
godoc -src fmt Printf
```

### Godoc.org (How to Publish The Code)

You've wondering, "How to i publish my code documentation". Well first of all your code is your documentation, so write a readable code with some comments init, but here let's try to implement publishing the documentation to godoc.org. 

Let's create some code first 

Steps: 

1. First we need to create a directory called `personstruct`

```bash
mkdir personstruct
```

2. Then go into `personstruct` directory and `git init` .

```bash
cd personstruct 
git init
```

3. Create two files  called `person.go` and `main.go` 

Using bash just `touch` command 

```bash
touch person.go main.go
```

4. Create the code just like below.   

In the `person.go`


```go
package personstruct

type person struct {
  first string
  last string
  age int
}

```
In the `main.go`

```go
package personstruct

import("fmt")

func main() {
    // example of creation
    firstPerson := person {
      first: "James",
      last: "Bond",
    }
    
    fmt.Println("This is the First Person", firstPerson.first)
}
```

5. After that we can commit the file in the local direc

```bash
git add --all
git commit -m "Add Person Structure"
```
6. If you already commit the code in the local computer now you can sign in into your [github](github.com) and create a new repository Just like the image below. 

![create repo](./images/createpersonstructrepo.png)

7. Then just copy the command into your directory Just like the image below.

![copy push existing directory command](./images/copypushexistingdirectorycommand.png)

8. Paste into the `personstruct` directory

![paste into terminal](./images/pasteintoterminal.png)

9. Click enter and check the github repo.

![success push](./images/successpush.png)

![github personstruct](./images/githubpersonstruct.png)

10. create the `go mod init` and use the github link into your `personstruct library`

![url](./images/url.png)

![gomodinitpersonstruct](./images/gomodinitpersonstruct.png)

If the `go mod` command is success it's should be just like below

![success](./images/successgomodinit.png)

11. Just commit and push again into the github. 

```bash
git add . 
git commit -m "Update Code"
git push origin main
```
12. Then we can see use the `go doc` command and it should output the github directory just like below.

![godoc](./images/godoc.png)

From the steps above we can use documentation to publish our code and create the documentation, but again we are not done yet. 

### Commenting on Code

Remember your code is your own documentation, but what does that mean? Clean and readable code is always helpful for the other programmer that want/will user your code. Hence in the old days people use comments to do documentation. But in the nowadays many programmers like to use website to use the documentation to read. Therefore we will need the `godoc` program.   

Let's comment the code before and do some refactoring in the `person.go` file.


```go 
// This package is creating struct for person class
//
// This package is to create a person model with first name, last name, 
package personstruct

import("fmt")

// create the person struct 
type person struct {
  // first name of the person
  first string 
  // last name of the person
  last string
  // age of the person
  age int
}

// print the first name of the person struct
func PrintFirstName(p person) { 
    // how to print the value first name of firstPerson
    fmt.Println("This is the First Name ", p.first)
}

// print the last name of the person struct
func PrintLastName(p person) { 
    // how to print the value last name of firstPerson
    fmt.Println("This is the Last Name", p.last)
}
```

After we comment the code just like above the package we can use the command of `godoc -http :3030`  and let's see the results. Then go to the localhost:3030.

![localhost3030](./images/localhost3030.png)

As you can see there's a hyperlink to the "Third Party" just like the image below.

![Third Party Images](./images/thirdpartyimages.png)

After that click the images and see the page there's our package that we created.

![third party landing](./images/thirdpartylanding.png)

Now click into the personstruct package in the site. 

![Documentation Results](./images/documentationresults.png)

As you can see the function we commented is putted into index and the package files there's main.go and person.go and we can see the function list. 

And the first 3 lines of comment in our code is considered as an overview by godoc. 

___ 

Source : https://www.youtube.com/watch?v=80VT3xexcWs

