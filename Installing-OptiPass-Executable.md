# Getting the file
The file is not yet included in the code base. If that continues to be the case, get it from Ecotrust developer staff.

# Install missing dependencies:
* libCbc.so.3
   * ~~sudo apt-get install coinor-libcbc3~~
   * Running the build process below misses a Fortran Compiler while compiling
      * `sudo apt-get install gfortran`
      * `sudo apt-get install subversion`
   * Go to the [Cbc site](https://projects.coin-or.org/Cbc) and follow instructions for [downloading from source](https://projects.coin-or.org/Cbc#DownloadandInstall)
      * OptiPass was built with v2.9.9  
         * it is recommended you use subversion to get the files, but zipped downloads are available as well:
            * [.tgz](https://www.coin-or.org/download/source/Cbc/Cbc-2.9.9.tgz)
            * [.zip](https://www.coin-or.org/download/source/Cbc/Cbc-2.9.9.zip)
         * git can also be used, but the installation is more streamlined with subversion. If you prefer to use git, please refer to the [directions in the site above](https://projects.coin-or.org/Cbc#DownloadandInstall)
      ```
      mkdir /usr/local/apps/marineplanner-core/apps/FishPass/build
      cd /usr/local/apps/marineplanner-core/apps/FishPass/build
      svn checkout https://projects.coin-or.org/svn/Cbc/releases/2.9.9 Cbc-2.9.9
      cd Cbc-2.9.9/
      ./configure
      make
      make install
      ```
      * svn checkout takes ~ 1 min
      * ./configure takes ~ 1 min
      * make takes ~ 12 mins
      * make install takes ~ 30 secs

      * This does not permanently add the library to your path, to do that:
      ```
      sudo vim /etc/environment
      ```
      * edit the PATH line to have this at the end and save:
      ```
      :/usr/local/apps/marineplanner-core/apps/FishPass/build/Cbc-2.9.9/lib
      ```

      * Add the library where www-data can use it (I'm not sure why editing PATH didn't do this, but www-data is special and needs to be pampered like this):
      ```
      sudo vim /etc/ld.so.conf.d/libc.conf
      ```
      * add the line:
      ```
      /usr/local/apps/marineplanner-core/apps/FishPass/build/Cbc-2.9.9/lib
      ```

## Load the library:
You should reboot the server:
```
sudo reboot
```