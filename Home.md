Download & Install
------------------

https://golang.org/dl/

(1) Open CMD

(2) Issue "go version" to verify if the install is successful 

```
> go version
```

(1) Comment: same to C/C++/Java
We can use "//" for sigle line comment or "/* */" for multi-line comment

(2) there is no ';' in the end of line

(3) 'func' keyword before the method


```go
// Print a friendly greeting
package main

import (
  "fmt"
)

func main() {

    fmt.Println("Welcome Gophers")
}
```

__The Go tools__

```
> go run welcome.go
Welcome Gophers

> go build welcom.go
> welcome
Welcome Gophers

> go help

...

The commands are:

* fmt: gofmt (reformat) package sources
* get: download and install packages and dependencies
* test: test packages
  * a built-in test suite, performance testing
```

