# Programs design

## Organizing project

Comme pour tous les langages, il existe au moins 2 écoles :
1. organisation par context e.g. customer context / contract context / ...
2. organisation par couche/layer e.g. archi hexagonale, onion ou 3-layered...

Plus spécifiquement pour Go, on va retrouver un dossier `cmd/` qui va contenir le(s) points d'accès à notre program. 
Dans certains framework e.g. cobra on déclare un main.go à la racine du projet qui va rien faire d'autre  que lancer la bonne commande lui même.

Une autre convention très répendue consiste à regrouper tout ce qui n'est pas exposer dans un répertoire `internal/`

Ainsi, dans un projet web p ex il est courant de retrouver la structure suivante :

```
project-root-directory/
  go.mod
  internal/
    auth/
      ...
    metrics/
      ...
    model/
      ...
  cmd/
    api-server/
      main.go
    metrics-analyzer/
      main.go
    ...
  ... the project's other directories with non-Go code
```

Une autre convention très répandue consiste à initialiser toute l'application au même endroit et dès le début avant de commencer à éxecuter de la logique : il s'agit du principe de l'injection de dépendance.

## Dependency injection in Go:

```go
package foo

type Server struct {
    db Database
}

type Database interface {
    GetUserById(ctx context.Context, id string) (User, error)
}

func NewServer(db Database) Server {
    return Server {
        db: db,
    }
}
```

Now for db

```go
package db

type Client struct {
    // whatever fields needed
}

func NewClient(/*whatever paramters needed for client*/) Client {
    return Client {
        // put parameters into their fields
    }
}

func (client *Client) GetUserById(ctx context.Context, id string) (foo.User, error) {
    // code to get user by id from database
    return user, nil
}
```

Now for main

```go
package main

func main() {
    // get configs and things
    dbClient := db.NewClient(/*whatever*/)
    fooServer := foo.NewServer(dbClient)
    // do the thing, probably run the server
}
```

## Init function

Each source file can define its own niladic init function to set up whatever state is required. init() is called after all the variable declarations in the package have evaluated their initializers, and those are evaluated only after all the imported packages have been initialized.

Besides initializations that cannot be expressed as declarations, a common use of init functions is to verify or repair correctness of the program state before real execution begins.

```go
func init() {
    if user == "" {
        log.Fatal("$USER not set")
    }
    if home == "" {
        home = "/home/" + user
    }
    if gopath == "" {
        gopath = home + "/go"
    }
    // gopath may be overridden by --gopath flag on command line.
    flag.StringVar(&gopath, "gopath", gopath, "override default GOPATH")
}
```

Keep in mind that init() is always called, regardless if there's main or not, so if you import a package that has an init function, it will be executed.

Considering the code below:
```go
var WhatIsThe = AnswerToLife()

func AnswerToLife() int { // 1
    return 42
}

func init() { // 2
    WhatIsThe = 0
}

func main() { // 3
    if WhatIsThe == 0 {
        fmt.Println("It's all a lie.")
    }
}
```
`AnswerToLife()` is guaranteed to run before `init()` is called, and `init()` is guaranteed to run before `main()` is called.
