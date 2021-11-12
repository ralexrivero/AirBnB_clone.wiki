# Packages

A Python package is a folder containing a collection of modules that are related to each other.

## Organize the code

Python code is organized in files, in fact, write the entire code in a single file is a way of organizing the code.

Other way to organize the code is create functions for that code that will be repeated along the program. When write a function that can be used anywhere, naming properly to give sense to the code and finally calling that function over and over.

Classes are a way to organize the code in a way that is more readable and easy to understand. From classes we can create objects, from where we can instantiate new data.

Modules are files containing Python definitions and statements. Modules are imported into other modules,  files or the main module to use their definitions and statements.

The file name is the module name with the suffix .py appended. Within a module, the module’s name (as a string) is available as the value of the global variable __name__.

To import a module, use the import statement:

```
import module_name
```

This does not enter the names of the functions defined in module_name directly in the current symbol table; it only enters the module name fibo there. Using the module name you can access the functions:

When a Python package is a folder, it is called a Python package.
