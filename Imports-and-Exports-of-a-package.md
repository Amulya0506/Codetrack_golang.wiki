
**Import a Package**

Whenever a Go program encounters an import statement, it looks for the package in the Go’s standard library ($GOROOT/src). If the package is not available there, then Go refers to the system's environment variable GOPATH which is the path to Go workspace directory and looks for packages in $GOPATH/src directory.

A Go workspace directory must have three sub-directories  src, pkg and bin

**Src**
The src directory contains Go packages created by us. A package in nutshell is a project directory containing Go source code (.go files). Any packages installed using go get command will reside here as well.

**Pkg**
The pkg directory contains default packages like fmt. Any go program without package main declaration will get stored in pkg with .a extension.

**bin**
The bin directory contains binary executable files. These files are created by go install commands. go install command runs go build command internally and then outputs these files to the bin directory.

**Package naming convention**

Go community recommends to use plain and simple names for packages. A package names with under_scores, hy-phens or mixedCaps should be avoided.

**Export a package**

Like export syntax in JavaScript, Go exports a variable if a variable name starts with Uppercase. All other variables not starting with an uppercase letter is private to the package.

**Key point:**
Export members can be of any type like constant, map, function, struct, array, slice etc but they only need to be capitalized if they are exported from another package. If we want to access a variable in x.go file from y.go which belongs to same package that variable need not to be capitalized.

**Nested package**

Go supports nested packages. Lets assume we have hello package inside a greet package. If we want to access something from hello package import statement must be like "greet/hello" 

**Package compilation**

go run -compiles a go program

go install -compiles a package and create an archive file. The package archive file is created to avoid compilation of the package every single time it is imported in a program