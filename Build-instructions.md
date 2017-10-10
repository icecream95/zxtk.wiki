1. Clone the repo with `git clone https://github.com/icecream95/zxtk.git` (you obviously need git installed: get it using you package manager on Linux or visit the git download page at [git-scm.org/downloads](https://git-scm.org/downloads)). You also need [CMake](https://cmake.org/download/), and [SDL2](https://www.libsdl.org/download-2.0.php) (unless you are a programmer who wants to do everything through the command line)
2. Enter the directory with `cd zxtk`
3. If there is a specific branch you want (which isn't very likely at the moment) get it with `git checkout <branch>`
4. `git submodule update --init --recursive`. This clones Google Test (and any other future sub-repositories).
5. `mkdir build && cd build` (or `mkdir build64 && cd build64` if that's the way you like doing it)
6. For Linux, `cmake .. -DCMAKE_CXX_FLAGS='-std=c++1x -Wall'` The `-Wall` is optional and makes gcc (or clang) display more warnings. If you want to try out c++17 file-system support (to be added some time in the future) you need to replace `-std=c++1x` with `-std=c++1z` or `-std=c++17`. Compile zxtk with `make`, use `./tests` to make sure everything is working and `./zxtk` should run zxtk.

    On Windows, do something like `cmake -G "Visual Studio 15 2017 Win64" ..` depending on your compiler version (MSYS or Cygwin users follow Linux instructions) and open build\zxtk.sln

Check the build status for the latest commit at [travis-ci.org/icecream95/zxtk](https://travis-ci.org/icecream95/zxtk) for Linux and [ci.appveyor.com/project/icecream95/zxtk](https://ci.appveyor.com/project/icecream95/zxtk) for Windows