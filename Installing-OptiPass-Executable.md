# Getting the file
The file is not yet included in the code base. If that continues to be the case, get it from Ecotrust developer staff.

# Install missing dependencies:
* libCbc.so.3
   * ~~sudo apt-get install coinor-libcbc3~~
   * Running the build process below misses a Fortran Compiler while compiling
      * `sudo apt-get install gfortran`
      * `sudo apt-get install subversion`
   * Go to the [Cbc site](https://projects.coin-or.org/Cbc) and follow instructions for downloading from source
      * OptiPass was built with v2.9.9
      ```
      mkdir /usr/local/apps/marineplanner-core/apps/FishPass/build
      cd /usr/local/apps/marineplanner-core/apps/FishPass/build
      svn checkout https://projects.coin-or.org/svn/Cbc/releases/2.9.9 Cbc-2.9.9
      cd Cbc-2.9.9
      ./configure
      make
      make install
      ```
      * This does not permanently add the library to your path, to do that:
      ```
      sudo vim ~/.bashrc
      ```
      * add the following line to the bottom of the file and save:
      ```
      export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/usr/local/apps/marineplanner-core/apps/FishPass/build/Cbc-2.9.9/lib
      ```

## Load the library:
Every time you log in to the machine with your current user in the future the libraries will load as expected.

However if you don't want to log out and back in again, you can run:
`source ~/.bashrc`

You will deactivate your virtaulenv if activated (you can reactivate it)


      