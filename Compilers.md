This page details the two compilers that VScript is built on. 

## Vramen
The original, Vramen works simply by taking all your source files and placing them in one file along with some metadata and the vsruntime.base file, which contains all the libraries your compiled into it, optionaly you can include modules, which are like libraries but more plugable.

## VSC
The new compiler for VScript, VScript Compiler or VSC for short works very differently, it can still operate in a manner similar to Vramen but it is intended to use what are called flags to change and shape your program, and should make the finished program file much smaller on account of not including the entire VScript runtime.