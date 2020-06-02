The source code for Jedi Knight Galaxies, can be downloaded from the git repository `https://github.com/JKGDevs/JediKnightGalaxies.git`. Alternatively, you can fork our project if you would like to contribute back! Either way, you **must** adhere to the GNU GPLv2 license, under which the original Jedi Outcast/Jedi Academy source was licensed. This means any changes to the code must be publicly available.  We also really appreciate it when you make mention of Jedi Knight Galaxies in your own projects readme/credits/etc.

# Generating project files
We use CMake as our cross-platform makefile generator. This allows us to maintain a single set of project files, and have CMake generate the Visual Studio solution, Makefile, or Xcode project files for us. The following instructions explain how to use CMake.

1. Get [CMake](http://www.cmake.org/) for your platform.
2. Get the dependencies. In Windows, they're included (although external version of the libraries can be used.) Otherwise, consult the Readme for a list of required libraries, like zlib and OpenAL.
3. Go to the folder where the JKG source code is located, and create a `build` folder.
4. In the `build` folder, run `cmake ..`. The project/make files will now be generated for you for your platform's primary build tool. If you wish to use a different generator to generate different project/makefiles (e.g., generating mingw32 makefiles on Windows), you can specify a generator using the `-G` flag: `cmake .. -G <generator-name>`. A list of generators can be found by typing `cmake -h`.
5. The generated project/makefile can be found in the `build` directory.

## Linux/Mac OS X CMake notes

* Building on Linux or Mac OS X requires SDL2.
* If you wish to build on 64-bit Linux, you should force it to build 32-bit for now, by adding the CMake flags `-DCMAKE_CXX_FLAGS=-m32 -DCMAKE_C_FLAGS=-m32 -DCMAKE_SHARED_LINKER_FLAGS=-m32 -DCMAKE_SIZEOF_VOID_P=4`
* If you wish to build on Mac OS X, you should force it to build 32-bit, by adding to the CMake commands `-DCMAKE_OSX_ARCHITECTURES=i386`

# Compiling
Compiling the source code depends on the project/makefile generated. Instructions for the main build tool on each supported platform are supplied below.

## Windows
* Open the `Jedi Knight Galaxies.sln` file in the `build` folder.
* Select the build configuration to use (Debug/Release/RelWithDebInfo/MinSizeRel).
* Build the solution.
* Built files can be found in `build/<project name>/<build configuration>/`.

## Linux/Mac OS X
* Run `make` from the `build` folder.
* Built files can be found in the same folder?

# Ubuntu and Debian 64-bit notes
You will need the following packages to be installed in addition to those mentioned in the guide below. Please note that X.Org -dev packages are not multiarch compatible at this moment. (http://bugs.debian.org/cgi-bin/bugreport.cgi?bug=689088)
```bash
sudo apt-get install libc6:i386 libgcc1:i386 gcc-4.8-base:i386 libstdc++5:i386 libstdc++6:i386 gcc-multilib g++-multilib libopenal-dev:i386 libsdl2-dev libsdl2-2.0-0:i386 ia32-libs
```

# Step-by-Step Guide 
Need a step by step guide? 
Go [here](https://github.com/JKGDevs/JediKnightGalaxies/wiki/Flate's-Debian-Ubuntu-Compiling-Guide) to read Flate's step-by-step Debian/Ubuntu compiling guide!