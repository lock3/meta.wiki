The build process for our compiler fork is more complicated than the current
documentation for the upstream clang compiler. For those more familiar
with the llvm build historically, our build process more closely
follows the old llvm build instructions.

## Scripts (Recommended: Windows)

We currently have scripts for the following platforms with their
own instructions to get you up and running faster:

- [Windows](https://gist.github.com/DarkArc/c0ce7cdec1d293488ee755974f5813da)

  Note: Unlike the manual instructions for Windows below, this creates a release
  build, and is only supported for the `feature/metaprogramming` branch. It is
  however, still recommended as this is the easiest way to experiment with the
  complete reflection and metaprogramming compiler.

## Manual Instructions (Recommended: Unix)

If you prefer manual instructions, or we do not have a script
for your platform, please use one of the following guides.

Regardless of your platform, you'll need to reference
[Upstream Tracking](Upstream-Tracking) to find the matching revisions
for the branch you want to build.

For instance, if you're interested in building `feature/reflect` you'll
reference [this table](Upstream-Tracking#featurereflect). Similarly,
if you're interested in building `feature/metaprogramming` you'll
reference [this table](Upstream-Tracking#featuremetaprogramming).

### Unix

Initial build instructions:

1. Get the required tools.
   - See [Getting Started with the LLVM System - Requirements](http://llvm.org/docs/GettingStarted.html#requirements).
   - Standard build process uses CMake. Get it at: http://www.cmake.org/download
   - Note also that Python is needed for running the test suite. Get it at: http://www.python.org/download
2. Clone llvm
   - Change directory to where you want the llvm directory placed.
   - `git clone https://github.com/llvm-mirror/llvm.git`
      - `cd llvm`
      - Using the before mentioned table as refernce, `git reset --hard <llvm core commit>`.
      - `cd ..`
3. Clone clang
   - `cd llvm/tools`
   - `git clone https://gitlab.com/lock3/clang.git`
   - If interested in a branch other than `feature/reflect`:
      - `cd clang`
      - `git checkout <branch name>`
      - `cd ..`
   - `cd ../..`
4. Clone libcxx and its abi
   - `cd llvm/projects`
   - `git clone https://github.com/llvm-mirror/libcxx.git`
      - `cd libcxx`
      - `git reset --hard <libcxx commit>`
      - `cd ..`
   - `git clone https://github.com/llvm-mirror/libcxxabi.git`
      - `cd libcxxabi`
      - `git reset --hard <libcxxabi commit>`
      - `cd ..`
   - `cd ../..`
5. Build llvm and clang
   - `mkdir build` (in-tree build is not supported)
   - `cd build`
   - `cmake -G "Unix Makefiles" ../llvm`
   - `make -j`
   - This builds both LLVM and Clang for debug mode.
   - Note: For subsequent Clang development, you can just run make clang.

Update instructions:

1. Update llvm
   - Change directory to where you placed llvm.
   - `cd llvm`
   - `get fetch`
   - `get reset --hard <llvm core commit>`
   - `cd ..`
2. Update clang
   - `cd llvm/tools/clang`
   - `git pull`
   - `cd ../../..`
3. Update libcxx and its abi
   - `cd llvm/projects`
   - `cd libcxx`
      - `git fetch`
      - `git reset --hard <libcxx commit>`
      - `cd ..`
   - `cd libcxxabi`
      - `git fetch`
      - `git reset --hard <libcxxabi commit>`
      - `cd ..`
   - `cd ../..`
4. Build llvm and clang
   - `cd build`
   - `make -j`

### Windows

Initial build instructions:

1. Make sure you have installed
   - Visual Studio 2015 or higher
   - Git. Get it at: https://git-scm.com/downloads
   - CMake 3.12 or higher. Get it at: https://cmake.org/download/
   - Note also that Python is needed for running the test suite. Get it at: http://www.python.org/download
   - GnuWin32 tools The Clang and LLVM test suite use various GNU core utilities, such as grep, sed, and find.
     The gnuwin32 packages are the oldest and most well-tested way to get these tools.
     However, the MSys utilities provided by git for Windows have been known to work.
     Cygwin has worked in the past, but is not well tested. If you don't already have the
     core utilies from some other source, get gnuwin32 at http://getgnuwin32.sourceforge.net/.
2. Clone llvm
   - Change directory to where you want the llvm directory placed.
   - `git clone https://github.com/llvm-mirror/llvm.git`
      - `cd llvm`
      - Using the before mentioned table as refernce, `git reset --hard <llvm core commit>`.
      - `cd ..`
3. Clone clang
   - `cd llvm\tools`
   - `git clone https://gitlab.com/lock3/clang.git`
   - If interested in a branch other than `feature/reflect`:
      - `cd clang`
      - `git checkout <branch name>`
      - `cd ..`
   - `cd ..\..`
4. Clone libcxx and its abi
   - `cd llvm\projects`
   - `git clone https://github.com/llvm-mirror/libcxx.git`
      - `cd libcxx`
      - `git reset --hard <libcxx commit>`
      - `cd ..`
   - `git clone https://github.com/llvm-mirror/libcxxabi.git`
      - `cd libcxxabi`
      - `git reset --hard <libcxxabi commit>`
      - `cd ..`
   - `cd ..\..`
5. Build llvm and clang
   - `md build` (in-tree build is not supported)
   - `cd build`
   - `cmake -G "Visual Studio 15 2017" -A x64 -Thost=x64 -DLLVM_TARGETS_TO_BUILD="X86" ..\llvm`
   - `cmake --build . --target ALL_BUILD --config Debug`
   - This builds both LLVM and Clang for debug mode.

Update instructions:

1. Update llvm
   - Change directory to where you placed llvm.
   - `cd llvm`
   - `get fetch`
   - `get reset --hard <llvm core commit>`
   - `cd ..`
2. Update clang
   - `cd llvm\tools\clang`
   - `git pull`
   - `cd ..\..\..`
3. Update libcxx and its abi
   - `cd llvm\projects`
   - `cd libcxx`
      - `git fetch`
      - `git reset --hard <libcxx commit>`
      - `cd ..`
   - `cd libcxxabi`
      - `git fetch`
      - `git reset --hard <libcxxabi commit>`
      - `cd ..`
   - `cd ..\..`
4. Build llvm and clang
   - `cd build`
   - `cmake --build . --target ALL_BUILD --config Debug`

## Troubleshooting

### C Headers not found - Mac OS

Due to a recent update, even with everything correctly installed, finding
the system's C headers can be problematic. To resolve this we recommend
adding the following to your `.bash_profile` or `.zprofile` depending
on your shell:

```
export CFLAGS="-I/usr/local/include -I$(xcrun --show-sdk-path)/usr/include"
```

This will allow the C header path to be found "dynamically" based off
information provided by `xcrun`, and it is the most stable solution we've found.

Additionally, if using the built compiler you may benefit from a wrapper script
in your build directory to run the compiler (`run_clang.sh`):

```
#!/bin/sh
./bin/clang++ -I/usr/local/include -I$(xcrun --show-sdk-path)/usr/include $@
```

You can then use `./run_clang.sh scratch.cpp` in place of the usual
`./bin/clang++ scratch.cpp`. This allows the built compiler to find the C headers
in the same way the CFLAGS environment variable works.
