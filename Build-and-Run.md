A, hopefully, short guide to getting, building, and running the ice concentration analysis system.

* Acquire codes:
  * git clone --recursive https://github.com/NOAA-EMC/seaice-concentration
  * cd seaice-concentration
  * git checkout develop
  * git submodule update --init --recursive 

* Acquire fixed files:
  * Best just to use this by reference -- $RGHOMEDIR/rgref/fix/
    * where RGHOMEDIR is my home directory on whatever system you're using (that I'm also on). e.g. on WCOSS2, home directories are /u/first.last while on hera they are /home/First.Last (where first and last refer to first name and last name, all lower case, while First.Last means first and last name, with first letters capitalized, so robert.grumbine and Robert.Grumbine for me) rgref is a link from my home directory to whatever the actual path is to the fixed files.

* Build Executables:
  At this point, you have all source codes and makefiles and CMake files. But you'll need to edit some files for your specific system if it isn't WCOSS2 (dogwood/cactus) to build.  Once edited, cd sorc and execute makeall.sh (In the future, it will be a cmake build, but this is only partly working for now)
  * Hera
  * Gaea

* Run (preparation):
  You'll need a 'yesterday' analysis for a full, clean run. If 'yesterday' is not available, you can run without it. The difference being that the L4 outputs will have gaps where there weren't observations today.
  You'll also want 
  * satellite data tanks ... (dcom management)
  * ims analysis
  * sst analysis

