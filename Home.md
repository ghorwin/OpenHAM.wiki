# OpenHAM Wiki

## Introduction ##
OpenHAM is an open-source Heat, Air and Moisture transport model. It is meant as an open source reference implementation of the governing equations that are standardized, for example, in the HAMSTAD modeling document and the EN 15026 standard. It is specialized for 1D geometries and includes an automated grid generation algorithm.

Also, it is a testing development to try out and demonstrate various solution methods for solving the coupled balance equations. 

OpenHAM is distributed under an open source license, so that the engine can be freely used and HAM solvers do not need to be black-boxes anylonger.

The code base is based on the PhD thesis of Andreas Nicolai and uses data and output file formats of the commercial [[DELPHIN simulation software](http://bauklimatik-dresden.de)].

## Developing ##

* [[Coding-Guidelines|CodingGuidelines]]

Suggested is the use of Qt Creator as development environment, with gcc compiler on Linux/Mac and gcc/VC on Windows.

### Building ###

Building the solver is automated via command line scripts:

```
# on Linux/Mac
cd build/cmake
# build with 4 CPUs in release mode
./build.sh 4 release
```

```
# on Windows
cd build/cmake
# build with 4 CPUs in release mode
build.bat 4 release
```

-----
Editing: This Wiki uses the MarkDown wiki syntax.
