Welcome to the `compyled` wiki!

This wiki serves as a guide for some of the examples in this repository.

Some helpful links:
1. Main `f2py` Users Guide - https://docs.scipy.org/doc/numpy-1.13.0/f2py/index.html
    1. Quick start - https://docs.scipy.org/doc/numpy-1.13.0/f2py/getting-started.html

# Basic f2py compilation
Say you have some fortran lying around in `mod.f90`, and you want to use various elements in python. Using `f2py`, you can compile a python-ready module from which you can import. The easiest way to do this is:
```
$ f2py -c mod.f90 -m mod
```
This will likely produce a lot of content printed to your screen, regardless of the success of the compilation. If `f2py` succeeded, then you should have a compiled `mod.cpython-[stuff].so` file, where the content of `[stuff]` depends on your python version and computer architecture. 