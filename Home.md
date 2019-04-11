### A Java wrapper around [SuiteSparse](http://suitesparse.com/) libraries ###

This project is a thin wrapper using the [Java Native Runtime](https://github.com/jnr/) to access [SuiteSparse](http://suitesparse.com/) libraries dynamically loaded within a Java virtual machine.

This has all been developed using Linux.  As long as shared libraries are available for SuiteSparse, there is no reason that it couldn't also work in Windows-based operating systems.  However, this has not been tested and certainly will require some level if integration effort by whomever is interested.