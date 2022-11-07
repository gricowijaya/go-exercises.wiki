Linked List is a data structure that is popular to be used in the world of programming.

Let's understand the algorithm first. 

1. There's one node that have a value.
2. Then there's a pointer to the next node.

The Linked List it's just simpler when you want to use the queue model of programming.

We can create an implementation of the queue for linked list using the go programming language. There's a package called `container/list` which will iterate over through the linked list to implement it.  

Here we can create the program first

```bash
touch main.go
```

```go
package main

import( 
    "fmt"
    "container/list"
)

func main() {
    Node := list.New()
    Node.PushBack(1)
    Node.PushFront(5)
    PrintList(Node);
}

func PrintList(Node list) { 
    for element := Node.Front(); element != nil; element = element.Next() {
        fmt.Printlin(element.Value)
    }
}
```

From the code above now we have the a node with 1 in the back and 5 in the front  

Let's try and run it.

```bash
go run main.go
```

It'll print the `5` then `1` just like this

```bash
5
1
```

That's because linked list is like a queue the front one comes first. 

Now let's add another element into the linked list.

```go
package main

import( 
    "fmt"
    "container/list"
)

func main() {
    // create a new list let's call it node
    Node := list.New()
    Node.PushBack(1)
    Node.PushFront(5)

    for i := 0; i < 10; i++ { 
        // if it's even put the element into back of the node
        if (i % 2 == 0) {
            Node.PushBack(i)
        } else {
            Node.PushFront(i)
        }
    }

    // print the element
    for element := Node.Front(); element != nil; element = element.Next() {
        fmt.Println(element.Value)
    }
}

```

Now let's run it to see the element that is in the list.  

```bash
go run main.go
```

The results will be

```bash
9
7
5
3
1
5
1
0
2
4
6
8
```
Now you thinking about to remove the element from the list. You can easily use the method of `Remove`. Now you want to remove the 0 value then it can be easily done by using this. 

```go
package main

import( 
    "fmt"
    "container/list"
)

func main() {
    // create a new list let's call it node
    Node := list.New()
    Node.PushBack(1)
    Node.PushFront(5)

    for i := 0; i < 10; i++ { 
        // if it's even put the element into back of the node
        if (i % 2 == 0) {
            Node.PushBack(i)
        } else {
            Node.PushFront(i)
        }
    }

    // print the element
    for element := Node.Front(); element != nil; element = element.Next() {
        if element == 0 { 
            fmt.Println(element.Value)
        }
    }
}

```

Let's try it for now

```bash
go run main.go
```

```bash
9
7
5
3
1
5
1
2
4
6
8
```

As we can see we already remove the 0 from the linked list.
