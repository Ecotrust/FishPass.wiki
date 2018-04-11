# Getting the file
The file is not yet included in the code base. If that continues to be the case, get it from Ecotrust developer staff.

# Install missing dependencies:
* libCbc.so.3
   * ~~sudo apt-get install coinor-libcbc3~~
   * Running the Git process below misses a Fortran Compiler while compiling
      * `sudo apt-get install gfortran`
   * Go to the [Cbc site](https://projects.coin-or.org/Cbc) and follow instructions for downloading from source
      * OptiPass was built with v2.9.9

