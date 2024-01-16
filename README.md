# GO

* [Program design](./Design.md)

Values of the language:
* implicit interfaces
* functions are first class values
* concurrency in language level & channels

## Type conversions

The expression T(v) converts the value v to the type T.

```go
i := 42
f := float64(i)
u := uint(f)
```

Le langage étant assez stricte, la conversion de certains types (p ex "_from string to int_" et réciproquement) sont impossibles nativement. Dans ce cas, utiliser la lib [strconv](https://pkg.go.dev/strconv)

## Stacking defers

Deferred function calls are pushed onto a stack. When a function returns, its deferred calls are executed in last-in-first-out order

## Arrays, slices and maps

* The type `[n]T` is an array of n values of type T.
* The type `[]T` is a slice with elements of type T. 
* The type `map[T]T'` is a map mapping keys of type T to values of type T'

This is an array literal:

```go
[3]bool{true, true, false}
```

And this creates the same array as above, then builds a slice that references it:

```go
[]bool{true, true, false}
```

The length `len(s)` of a slice is the number of elements it contains.
The capacity `cap(s)` of a slice is the number of elements in the underlying array, counting from the first element in the slice.
Length cannot be bigger than the underlying array's capacity: it panics.

`make(T, n, ?m)` permet de créer des **slices** ou des **maps** uniquement (et donc pas d'array). à noter également que la fonction built-in `append()` n'accepte elle aussi que des slices.
If the backing array of s is too small to fit all the given values a bigger array will be allocated.

### Operations on maps

Delete an element:
```go
delete(m, key)
```

Test that a key is present with a two-value assignment:
```go
elem, ok = m[key]
```

### Range loop

When ranging over a slice, two values are returned for each iteration. The first is the index, and the second is a **copy** of the element at that index. 

Particularity of go strings:
```
Iterating on a string with the range operator iterates on the runes BUT with the index corresponding to the starting index of the rune’s byte sequence.
```

Du coup si on boucle sur une chaîne `for index, value := range string` et disons que l'itération courante tombe sur un caractère / une rune encodé sur plusieurs bytes et que l'on print le byte à cette position i.e. `string[index]` alors on obtiendra un rune/caractère différent car on print en fait une portion de la séquence de byte de cette rune. Il faut en fait prendre la value `value` de la boucle, copiée par go, qui sera alors la bonne rune. À noter aussi que la prochaine itération sautera des indexes, en l'occurrence il sautera aurait d'index que le nombre de bytes nécessaire pour encoder la rune -1. 

`len(string)` retourne le nombre de bytes de la chaîne. Ainsi si l'encodage de l' une des runes compte plusieurs bytes alors on obtiendra une longueur supérieure au nombre de caractères de la chaîne.


### Array functions

No built-in functions like map() or array_map() but it's easy to build one

```go
func sliceMapFn[T, U any](data []T, f func(T) U) []U {

    res := make([]U, 0, len(data))

    for _, el := range data {
        res = append(res, f(el))
    }

    return res
}

func main() {

    words := []string{"war", "cup", "water", "tree", "storm"}

    result := sliceMapFn(words, func(s string) string {

        return strings.ToUpper(s)
    })

    fmt.Println(result)

    fmt.Println("-------------------")
    numbers := []int{1, 2, 3, 4, 5, 6, 7, 8, 9, 10}

    squares := sliceMapFn(numbers, func(n int) int {
        return n * n
    })

    fmt.Println(squares)
    fmt.Println("-------------------")

    asStrings := sliceMapFn(numbers, func(n int) string {
        return strconv.Itoa(n)
    })

    fmt.Printf("%q", asStrings)
}
```

## Pointers

Ca se resume en 3 points :
* `&` pour créer un pointeur
* `*T` pour le typage
* `*v` pour retrouver la valeur derrière le pointeur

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

A type implements an interface by implementing its methods. There is **no explicit declaration of intent, no "implements" keyword**.

but not only methods, it can also be defined by a set of types variables

### Generics: Type parameters and Constraints

Basic generics begin with `type parameters` defined for the function with `[]` 
f ex `func myFunc[K comparable, T any](m map[K]T) T` in which case our func will take a map mapping comparable types (meaning types which can be used with `==` ou `!=`). `comparable` and `any` are both something called `Constraints`

A constraint is an interface type that can contain:
* A set of behaviors (methods)
* But also arbitrary type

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

Leaving Channels Open:
* In some cases, leaving a channel open might be intentional and appropriate.
* It can be useful when the lifetime of the channel extends beyond the scope of a single function or goroutine.
* Leaving a channel open means it can be used to send more values in the future.

### Select

A `select` **blocks** until one of its cases can run, then it executes that case.
`Select` run only one time. It has to be put in for loop in order to run multiple times

### Sync package

an alternative to channels is sync pkg. F ex `Mutex` or `WaitGroups`
In order of complexity i would say `Waitgroup > Mutex > Channels`

Basically:
* waitgroup if you only need to know if goroutines have finished before closing or exiting your program f ex
* mutex is the most simple tool if you need multiple goroutines to edit the same data (lock pattern)
* channels if you need to share data between goroutines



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

### Mocking techniques

#### Mock object using GO's implicit interface possibility

Using  with go's structural typing (~ kind like c#/TS/Python duck typing but for a static language therefore "type inference during compilation time")

Go's implicit interfaces allows clients (i.e. local packages) to declare/create the interfaces that would be missing inside a non-local library (side-note: in fact it is a good practice to [let clients define their needs by creating their interfaces](https://100go.co/#interface-on-the-producer-side-6) - Dependency Inversion principle of SOLID). Considering a required module exporting class without interface:
```go
package module

type ExternalClass struct {
	prop string
}

// Go does not have classes. However, you can define methods on types
func (ec *ExternalClass) ExternalSetProp(v string) {
	ec.prop = v
}

func (ec ExternalClass) ExternalGetProp() string {
	return ec.prop
}
```
Your codebase could create an interface declaring non-local methods in which case the non-local class would implicitly implement:
```go
package main

import (
	"fmt"
	"moduleprint"
)

type iExternalClass interface {
	ExternalGetProp() string
}

func main() {
	str := moduleprint.ExternalClass{}
	str.ExternalSetProp("coucou")
	mainPrint(str)

	mockStr := myMock{}
	mainPrint(mockStr)
}

func mainPrint(ec iExternalClass) {
	fmt.Println(ec.ExternalGetProp())
}
```
Then, you can easily mock the non-local class inside you test:
```go
package main_test

type myMock struct {}

func (m myMock) ExternalGetProp() string {
	return "hello"
}

// func Test_<whatever>...
// mockStr := myMock{}
// mainPrint(mockStr)
```

In other words, if you want to mock something, then you sould have an interface for it either provided by the non-local package or provided by you

NB: Fortunately it is not possible to add new methods to a non-local type (e.g. class from an "external" library) as you could break everything in that library by overriding its behavior. If you do, compiler returns `cannot define new methods on non-local type <non-local package>.<class>`.

#### Mock behavior's object passing func as arguments

A similar approach consist of decorating/wrapping the behavior interface's methods with methods defined by our mock. In this case sharing the same mock object is sometimes easier since each test scenario can declare the behavior it needs by passing a callback func:
```go
type myMockString struct {
	mockExternalGetProp func()
}

func (s myMockString) ExternalGetProp() string {
	return s.mockExternalGetProp()
}
```

#### Using Mocking frameworks (e.g. [GoMock](https://github.com/uber-go/mock) or [Testify](https://github.com/stretchr/testify) et pegomock)
There adds features such as expected calls and argument matching but they need to be required in the project. In general there are used in more complexe projects. 


## Useful libraries

### encode/json

pour auto-gen les struct, on peut utilise la fonction json-to-go de vsc ou sur internet n'importe où

les tags `json:something` sont utilisés pour renommer le nom de la propriété très utile car en général on a besoin d'exposer les propriétés en mettant des majuscules

pour sérialiser :
```go
// option 1
mapD := map[string]int{"apple": 5, "lettuce": 7}
mapB, _ := json.Marshal(mapD)
fmt.Println(string(mapB))	

// option 2
res1D := &myObj{
		Page:   1,
		Fruits: []string{"apple", "peach", "pear"}}
res1B, _ := json.Marshal(res1D)
fmt.Println(string(res1B))

// option 3
enc := json.NewEncoder(os.Stdout)
d := map[string]int{"apple": 5, "lettuce": 7}
enc.Encode(d)
```

pour deserialiser :
```go
//
str := `{"page": 1, "fruits": ["apple", "peach"]}`
res := myObj{}
json.Unmarshal([]byte(str), &res)
fmt.Println(res)
```

pour load depuis un io.Reader p ex un fichier :
```go
	file, _ := os.Open("le/path/du/fichier")
	jsonData := json.NewDecoder(r)
	var obj []myObject //myObject étant le struct avec les éventuels tags etc
	err := jsonData.Decode(&obj)
```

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

`goimports`, `gofmt`, and `vet` are built-in but i like golangci/golangci-lint project (wrapping others) which even has a official Docker image
```Makefile
lint:
	@docker run -t --rm -v .:/app -w /app golangci/golangci-lint:v1.55.2 golangci-lint run -v
```

[go-cleanarch](https://github.com/roblaszczak/go-cleanarch) pour avoir des règles sur une archi en couche (e.g. Onion, Hexa ou 3-layered architectures)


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

for which module name should be `gotestproject`

### dependencies go cli commands

go mod init <ex.com/username/module-path> : creates go.mod file for the directory

Les commandes `go get ...` c'est un peu l'eq de npm ou composer :

```
To add a dependency for a package or upgrade it to its latest version:

	go get example.com/pkg

To upgrade or downgrade a package to a specific version:

	go get example.com/pkg@v1.2.3

To remove a dependency on a module and downgrade modules that require it:

	go get example.com/mod@none

To upgrade the minimum required Go version to the latest released Go version:

	go get go@latest

To upgrade the Go toolchain to the latest patch release of the current Go toolchain:

	go get toolchain@patch
```

Le fichier go.mod de votre module enregistre les versions des dépendances dont il a besoin. Le code source de ces dépendances est stocké dans un cache local.

La commande `go get` met à jour les exigences répertoriées dans votre fichier `go.mod`. Elle s'assure également que ces exigences sont auto-cohérentes et ajoute de nouvelles exigences au besoin, de sorte que chaque package importé par les packages que vous avez nommés en ligne de commande soit fourni par un module dans vos exigences.

En conséquence de la mise à jour et de l'ajout d'exigences, `go get` télécharge également les modules contenant les packages nommés (et leurs dépendances) dans le cache local du module.

En revanche, la commande go mod download n'ajoute pas de nouvelles exigences ni ne met à jour les exigences existantes. (Au maximum, elle veillera à ce que les exigences existantes soient auto-cohérentes, ce qui peut se produire si vous avez édité manuellement le fichier `go.mod`.) Elle télécharge uniquement les versions spécifiques des modules que vous avez demandées (si vous avez demandé des versions spécifiques) ou les versions des modules qui apparaissent dans vos exigences.



### import local module

```sh
go mod edit -replace example.com/greetings=../go-greetings # indique où trouver le package "example.com/greetings" lorsqu'il est importer
go get example.com/greetings # va effectivement ajouter la dépendance
```

NB: `go mod edit` will be looking for `../go-greetings/go.mod` file wich means that a module have to be initiated on the module side

### list of Go tooling

https://www.alexedwards.net/blog/an-overview-of-go-tooling


## Digging deeper into Go

"gc" stands for "Go compiler", and "GC" stands for garbage collection.
gc is written in Go and the [README](https://github.com/golang/go/tree/master/src/cmd/compile) is great

[uber-go style guide](https://github.com/uber-go/guide/blob/master/style.md) is a gold mine of cool practices to learn and understand

[100 go mistakes and how to avoid them](https://100go.co/)


## Hackathon tips or quick exercices

Usefull libs not to be forgotten:
*	os
	* don't forget about the `ReadFile()` func very usefull if you don't mind loading in memory the whole file instead of the Reader interface streaming data (which you can use with `Open()`)
	* func `Args()` and `GetEnv()` are also in that package
* regexp
	* Obviously the lib is a must have
	* some funcs are in facts methods of the struct `regexp.Regexp` which is provided by the func `MustCompile(<your regex>)`
* strings
	* func `Fields()` to split strings given a seperator
	* func `Replace()` to replace chars into string
* strconv
	* to handle conversions to and from string when impossible in language level because of strict typing
* testing
	* `func TestFoo(t *testing.T) {...` with `t.Run("A=1", func(t *testing.T) { ...` for subtests
	* [Doc for fuzz testing](https://go.dev/doc/security/fuzz/) with `*testing.F`
