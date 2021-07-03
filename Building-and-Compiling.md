To create a compiled project, we must be able to build the project. This repo will use the `cmake` software to handle building and the `g++` compiler for C++ code.

## Overview of CMake
CMake requires a `CMakeLists.txt` within each directory that contains source code. When we invoke `cmake`, it generates a `Makefile` which tells the compiler where all of our files are located. Essentially, we could manually create this Makefile, but that is extremely annoying and difficult.


