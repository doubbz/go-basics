# GO

## Type conversions

The expression T(v) converts the value v to the type T.

```go
i := 42
f := float64(i)
u := uint(f)
```

## Pointers

The type \*T is a pointer to a T value. Its zero value is nil.

```go
var p *int
```

The & operator generates a pointer to its operand.

```go
i := 42
p = &i
```

examples:

```go
i, j := 42, 2701

p := &i         // point to i
fmt.Println(*p) // read i through the pointer
*p = 21         // set i through the pointer
fmt.Println(i)  // see the new value of i

p = &j         // point to j
*p = *p / 37   // divide j through the pointer
fmt.Println(j) // see the new value of j
```

## Function closures

The `adder` function returns a closure. Each closure is **bound** to its own sum variable

```go
func adder() func(int) int {
	sum := 0
	return func(x int) int {
		sum += x
		return sum
	}
}

func main() {
	pos, neg := adder(), adder()
	for i := 0; i < 10; i++ {
		fmt.Println(
			pos(i),
			neg(-2*i),
		)
	}
}
```

## Pointer receivers

Methods with pointer receivers can modify the value to which the receiver points. Since methods often need to modify their receiver, pointer receivers are more common than value receivers.

With a value receiver, the method operates on a copy of the original Type value. This is the same behavior as for any other function argument. The method must have a pointer receiver to change the Type value declared in the main function.

There are two reasons to use a pointer receiver.
The first is so that the method can modify the value that its receiver points to.
The second is to avoid copying the value on each method call. This can be more efficient if the receiver is a large struct, for example.
In general, **all methods on a given type should have either value or pointer receivers**, but not a mixture of both.

### Passing a pointer or by value

All is pass by value unless you pass a pointer. But passing by value for a **map or slice** means **copying the reference**. So **passing map or slice by value is same as passing their pointers**, when you modify them inside a function the original ones are modified as well. While **passing int, string, array, struct copies all content**. So modifying them inside a function will not modify the original (unless you pass a pointer)

interesting cases:

```go
func main() {
    a := []int{1,2,3}
    change(a)
    fmt.Println(a)
}
func change(a []int) {
    a[0] = 4 // this will modify original
    a = append(a, 5) // this won't modify the original
}
```

will print [4 2 3]

```go
func main() {
    a := []int{1,2,3}
    change(&a)
    fmt.Println(a)
}
func change(a *[]int) {
    (*a)[0] = 4 // this will modify original
    *a = append(*a, 5) // this will modify the original as well
}
```

will print: [4 2 3 5]

I think passing the map as a pointer or value doesn't make a difference. Can someone confirm this?

## Interfaces

An interface type is defined as a set of **method signatures**

```go
type Abser interface {
	Abs() float64
}
```

but not only methods, it can also be defined by a set of types variables

```go
type Number interface {
    int64 | float64
}

func SumNumbers[K comparable, V Number](m map[K]V) V {
// from GO generics tutorial https://go.dev/doc/tutorial/generics
// ...
}
```

Interfaces are implemented **implicitly** (by implementing its methods)

If the concrete value inside the interface itself is nil, the method will be called with a nil receiver.
In some languages this would trigger a null pointer exception, but in Go it is common to write methods that gracefully handle being called with a nil receiver (as with the method M in this example.)

```go
func (t *T) M() {
	if t == nil {
		fmt.Println("<nil>")
		return
	}
	fmt.Println(t.S)
}
```

### The empty interface

```go
interface{}
```

Empty interfaces are used by code that handles values of unknown type. For example, fmt.Print takes any number of arguments of type interface{}.

## Type assertions

To test whether an interface value holds a specific type, a type assertion can return two values: the underlying value and a boolean value that reports whether the assertion succeeded.

```go
t, ok := i.(T)
```

If i holds a T, then t will be the underlying value and ok will be true.
If not, ok will be false and t will be the zero value of type T, and **no panic occurs**.
Note the similarity between this syntax and that of reading from a map.

This principle is used with the empty interface in order to manage **Type switches**

```go
func do(i interface{}) {
	switch v := i.(type) {
	case int:
		fmt.Printf("Twice %v is %v\n", v, v*2)
	case string:
		fmt.Printf("%q is %v bytes long\n", v, len(v))
	default:
		fmt.Printf("I don't know about type %T!\n", v)
	}
}

func main() {
	do(21)
	do("hello")
	do(true)
}
```

## Concurrency (Go routines)

### Channels

```go
ch <- v    // Send v to channel ch.
v := <-ch  // Receive from ch, and
           // assign value to v.
```

When the channel is on the **left side** of the `<-` operator then data is being **sent**
When the channel is on the **right side** of the `<-` operator then data is being **received**

### Closing a channel

Only the **sender should close a channel**, never the receiver
Channels aren't like files; you don't usually need to close them. Closing is only necessary when the receiver must be told there are no more values coming, such as to terminate a range loop

### Select

A `select` **blocks** until one of its cases can run, then it executes that case.
`Select` run only one time. It has to be put in for loop in order to run multiple times

### Sync package

an alternative to channels is sync pkg. F ex `Mutex`

## Testing library

### basic

```go
import (
    "testing"
)
```

```bash
go test -run=<name of testing function you wanna run>
```

### fuzzing

```go
func FuzzReverse(f *testing.F) {
    testcases := []string{"Hello, world", " ", "!12345"}
    for _, tc := range testcases {
        f.Add(tc)  // Use f.Add to provide a seed corpus
    }
    f.Fuzz(func(t *testing.T, orig string) {
        rev := Reverse(orig)
        doubleRev := Reverse(rev)
        if orig != doubleRev {
            t.Errorf("Before: %q, after: %q", orig, doubleRev)
        }
        if utf8.ValidString(orig) && !utf8.ValidString(rev) {
            t.Errorf("Reverse produced invalid UTF-8 string %q", rev)
        }
    })
}
```

Syntax differences between unit test and fuzz test:

- The function begins with `FuzzXxx` instead of `TestXxx`, and takes `*testing.F` instead of `*testing.T`
- Where you would expect to see a t.Run execution, you instead see f.Fuzz which takes a fuzz target function whose parameters are `*testing.T` and the types to be fuzzed

The fuzz test will run until it encounters a failing input unless you pass the `-fuzztime` flag. **The default is to run forever if no failures occur**.

## Useful libraries

### net/http

Very basic tool for exposing web applications.
It uses default Mux for routing which is global thus someone could add a malicious handler to run anything he want (in production you must declare a mux for routing which will be scoped and configurable)

```go
mux := http.NewServeMux()
mux.HandleFunc("/path", func(w http.ResponseWriter, r *http.Request){
	fmt.Fprintln(w, "Hello, world!")
	})
http.ListenAndServe(":80", mux)
```

### gin

Gin is a cool lib i order to expose REST API

```go
type album struct {
	ID     string  `json:"id"`
	Title  string  `json:"title"`
	Artist string  `json:"artist"`
	Price  float64 `json:"price"`
}

var albums = []album{
	{ID: "1", Title: "Blue Train", Artist: "John Coltrane", Price: 56.99},
	{ID: "2", Title: "Jeru", Artist: "Gerry Mulligan", Price: 17.99},
	{ID: "3", Title: "Sarah Vaughan and Clifford Brown", Artist: "Sarah Vaughan", Price: 39.99},
}

func main() {
	router := gin.Default()
	router.GET("/albums", getAlbums)
	router.GET("/albums/:id", getAlbumByID)
	router.POST("/albums", postAlbums)
	router.Run("localhost:8080")
}

func getAlbums(c *gin.Context) {
	c.IndentedJSON(http.StatusOK, albums)
}

func postAlbums(c *gin.Context) {
	//...
}

func getAlbumByID(c *gin.Context) {
	//...
}
```

Another way is to implement http.Handler interface instead along with http Handle func:

```go
type Handler interface {
	ServeHTTP(ResponseWriter, *Request)
}

func Handle(pattern string, handler Handler)
```

```go
type GivenPathHandler struct

func (h GivenPathHandler) ServeHTTP(w ResponseWriter, r *Request) {
	fmt.Fprint(w, "Hello World!")
}

func main() {
	// ...
	http.Handle("/given-path", GivenPathHandler)
}
```

Note that the HandlerFunc type itself implements the ServeHTTP function:

```go
type HandlerFunc func(ResponseWriter, *Request)

func (f HandlerFunc) ServeHTTP(w ResponseWriter, r *Request) {
	f(w,r)
}
```

So we can say that the HandlerFunc function itself implements the http.Handler interface

## static/CI tools

`goimports`, `gofmt`, and `vet`. `gofumpt` is more strict than `gofmt`.




## Useful tips

good documentation >> https://github.com/golang/go/wiki/codereviewcomments

### Print a struct

```go
fmt.Printf("%+v\n", struct)
```
The "+" sign will print field names as well

### Naming convention: exported names

In Go, a name is exported if it begins with a capital letter.
All names with capital letter are exported out of package. Thus only when you want to export out of package should you declare a func, type or interface with a capital letter!

### Naming convention: modules

Seems like module names use url slugified convention

```sh
go mod init github.com/doubbz/go-test-project
```

### import local module

```sh
go mod edit -replace example.com/greetings=../go-greetings
go mod tidy
```

NB: `go mod edit` will be looking for `../go-greetings/go.mod` file wich means that a module have to be initiated on the module side

### list of Go tooling

https://www.alexedwards.net/blog/an-overview-of-go-tooling


## Digging deeper into Go

"gc" stands for "Go compiler", and "GC" stands for garbage collection.
gc is written in Go and the [README](https://github.com/golang/go/tree/master/src/cmd/compile) is great
