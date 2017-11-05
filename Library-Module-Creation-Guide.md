The folder `MANIC_SourceCode` contains the source code for MANIC, and two make configuration files: `Makefile` and `Makefile_Original`. `Makefile_Original` is the original configuration file for compiling the model, while `Makefile` contains the configuration information for creating the library files (as well as compiling the model using these files).

To check the options available for these make files you can run these commands
* `make -f Makefile help` (or, just `make help`, as `Makefile` is the default configuration file name used by `make`)
* `make -f Makefile_Original help`

To create the library module, enter either of these commands:
* `make lib` (to create an optimised library)
* `make debug_lib` (to create an unoptimised library suitable for running with a debugger)

These commands create the archive file `libmapmanic.a` and the folder `modules`. `modules` contains the `*.mod` header files for the `*.o` module files archived within `libmapmanic.a` by the `ar` archiving tool.