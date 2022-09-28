Using encryption to protect our data is really important because we don't always 
want the program is not encrypting our own password when travels through the internet. 

That's why in this section we will discuss about encryption. Keep reading to try using encryption

## Bcrypt

[Bcrypt](https://en.wikipedia.org/wiki/Bcrypt) is based on the blowfish cipher,
it is incorporating against the salt to protect against attack. 
hence from the definition it is good for your application to store a password  
There is one of the packages available in go programming language called `golang.org/x/crypto/bcrypt`. 

well x is a prototype packages you can see the official documentation in [here](https://pkg.go.dev/golang.org/x/crypto/bcrypt).

From the documentation we can try to use the function of [GenerateFromPassword](https://pkg.go.dev/golang.org/x/crypto/bcrypt#GenerateFromPassword)

Now let's try to create the Password from the Function we need to pass the slice of byte or(`[]byte`) and the min max value

1. import the package using the `go install` to import the package of x we need to 
   import the package of x because it is should be downloaded it's not the core system package of golang

```
go install golang.org/x/crypto/bcrypt@latest 
```

if successs it should be just like this image

![installbcrypt](../images/installbcryptlatest.png)

But another way to install outside of the module is to do this command below. 

```bash
go mod init
```

then just go through the process of go mod after that we can just create the 
first code in the file `bcrypt.go` just like the below code.

```go
package main

import(
    "fmt"
    "golang.org/x/crypto/bcrypt"
)

func main() {
    fmt.Println("Hello World");
}

```

then do this which will tidy up the modules  

```bash
go mod tidy

```

```txt
.
├── bcrypt.go
├── go.mod
├── go.sum

0 directories, 3 files

```

now we can proceeed to the next step.

2. Create a string of plain text, let's say for example a variable "password"

```go
package main

import(
    "fmt"
    "golang.org/x/crypto/bcrypt"
)

func main() { 
    password := "really secret password"
}
```

3. Get the byte of string in the value and create the error handling

```go
package main

import(
    "fmt"
    "golang.org/x/crypto/bcrypt"
)

func main() {
    password := "really secret password"

    // import the package of bcrypt in here
    byteOfString, err := bcrypt.GeneratePassword([]byte, cost); // this is still error
}
```

4. You may be wandering why we should use the function of [GeneratePassword](https://pkg.go.dev/golang.org/x/crypto/bcrypt#GenerateFromPassword)
   to be more clear just read the documentation by click it to be more clear just read the documentation by click it.
   The function takes two arguments which is a slice of byte (which we have to typecast into []byte), and an int for the cost of the bcrypt encryption. 
   note: if you are using duckduckgo.com in extension just disable it to see the source code example.

```go
package main

import(
    "fmt"
    "golang.org/x/crypto/bcrypt"
)

func main() {
    password := "really secret password"

    // import the package of bcrypt in here
    byteOfString, err := bcrypt.GenerateFromPassword([]byte(password), 10)

    if err != nil {
        fmt.Println(err);
    }

    fmt.Println("plaintext: ", password)
    fmt.Println("encrypted: ", byteOfString)
}
```

From the code above we can create the generated of encryptyed byte of plaintext of the password just like the below snippets

```txt
plaintext:  really secret password
encrypted:  [36 50 97 36 49 48 36 117 66 74 107 83 47 67 109 66 47 80 122 72 73 67 97 88 48 119 101 102 46 47 54 74 116 54 108 48 68 105 114 67 117 67 68 108 67 99 79 54 106 75 47 101 49 97 97 110 48 104 72 87]
```

5. Now we want to create the a possible logic for login password, 
   basically authentication is just comparing to values 
   if they're the same value then return true if it's not then return false  
   if we have the result of true then we can authenticate the user to login 
   if it's not then the otherwise. 
   The function we will use is [CompareHashAndPassword](https://pkg.go.dev/golang.org/x/crypto/bcrypt#CompareHashAndPassword)

```go
package main

import(
    "fmt"
    "golang.org/x/crypto/bcrypt"
)

func main() {
    password := "really secret password"

    byteOfPassword := []byte(password)

    // import the package of bcrypt in here
    byteOfHashed, err := bcrypt.GenerateFromPassword(byteOfPassword, 10)

    if err != nil {
        fmt.Println(err);
    }

    fmt.Println("plaintext: ", password)
    fmt.Println("encrypted: ", byteOfHashed)

    stringToAttack := "really secret password"

    byteOfStringToAttack := []byte(stringToAttack)

    // reassign ( = ) err not declare (:=)
    // compare the byteOfString with the byte ofString to attack 
    err = bcrypt.CompareHashAndPassword(byteOfHashed, byteOfStringToAttack)

    if err != nil {
        fmt.Println(err)
        return 
    }

    fmt.Println("You are authenticated")
}
```

If we follow the code above we should get the output just like below. 

```txt
plaintext:  really secret password
encrypted:  [36 50 97 36 49 48 36 104 56 120 67 46 53 119 120 69 51 79 53 98 90 107 47 122 111 80 69 87 46 108 113 81 122 54 111 65 82 110 55 67 65 52 118 90 103 54 46 87 47 103 77 67 65 118 115 68 66 85 57 67]
You are authenticated
```

We Can Also Use the Min Max Value that bcrypt module has been provide refer [this](https://pkg.go.dev/golang.org/x/crypto/bcrypt#pkg-constants). 

TODO CREATE FOR ANOTHER ENCRYPTION TYPE
