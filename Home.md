# f2py MANIC demonstration wiki

## Introduction

This repository is aimed at testing the building of python modules from a complex, multi module, fortran program. This wiki will (hopefully) provide some guidance on how to use the code in this repository, as well as insights into why I made certain development choices along the way.

## OS Environment Information

These developments have been tested on an OSX 10.10.5 computer, with MacPorts 2.4.1 providing the gFortran 4.9 compiler that we use for building the model libraries, and Anaconda for organising the python 2.7 libraries used for f2py and python itself. If you are trying this on other systems you will have to modify the Makefile's to use the compilers, etc, specific to your system.

