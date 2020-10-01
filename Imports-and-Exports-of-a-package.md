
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


