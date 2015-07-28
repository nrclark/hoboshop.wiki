## Prerequisites for DPKG
* ncurses, ncurses-devel
* gettext, gettext-devel
* automake
* autoconf
* autotools
* autogen
* flex, bison

## Prerequisites for APT
* [Google Test](Google Test)
* config.guess and config.sub need to be copied or symlinked into ./buildlib
* `curl, libcurl4, libcurl-devel
* `gettextize` needs to be run in the source tree to create ./buildlib/config.rpath
* `/usr/local/stow/dpkg/etc/dpkg/origins/default` needs to be created with the text:
  ```Vendor: Hoboshop   
  Vendor-URL: http://www.hoboshop.org/   
  Bugs: http://www.hoboshop.org/tracker```