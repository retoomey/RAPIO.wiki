# Build System & Developer Guide

RAPIO utilizes CMake for configuration and building across Linux platforms, ensuring compatibility with other operational repositories. 

## Building using CMake

### Standard Operational Compilation (Recommended for developers)
Standard operation layouts typically use a custom top level folder, such as MRMS_$DATE. They also use a RAPIO_RPATH_MODE setting of ABSOLUTE in the build, freezing the build and libraries to that particular folder.  This is because in operations we may have many folders and this helps prevent bleeding from one build into another.  For example, if we have to have a particular version of netcdf we can install in this directory for just a particular build.
1. Create a folder for all of your MRMS builds, say MRMS_BUILD_FOLDER
2. Navigate to your operational build directory: `cd MRMS_BUILD_FOLDER`.
3. Clone the repo: `git clone https://github.com/retoomey/RAPIO.git RAPIO`. Or if you have ssh github keys and want to commit code, you would use ssh `git clone git@github.com:retoomey/RAPIO.git`
4. cd RAPIO
5. Run the CMake helper generator script: `./autogen.sh`.
6. (Optional) cd into the BUILD folder and run 'ccmake .' to change RAPIO_ custom settings.
7. Build and install the targets: `make install`.
This will install your lib, bin, include in MRMS_BUILD_FOLDER/lib64, etc. 
Typically we might have MRMS_BUILD_FOLDER/WDSS2, MRMS_BUILD_FOLDER/HMET and other repos that contribute to MRMS and/or link to RAPIO.
```bash
cd MRMS_BUILD_FOLDER/RAPIO
./autogen.sh
cd BUILD
make install
```
However, if you are comfortable with CMake you can also just treat as any other standard CMake project.  If you are installing on a container or actually in /usr/bin you would probably modify the RAPIO_RPATH_MODE to OFF:
```bash
cd rapio
mkdir MYBUILD
cd MYBUILD
cmake ./. -DCMAKE_INSTALL_PREFIX=Your install location -DCRAPIO_RPATH_MODE=OFF
make install
```

## Examples and Executables
The `rexample` directory provides baseline executables that link against the `rapio` library to demonstrate core functionality:
* `rsimplealg`: Demonstrates how to create a basic algorithm loop by subclassing `RAPIOAlgorithm`.
* `rsimpleprogram`: Shows the creation of a standalone tool by subclassing `RAPIOProgram`.
* `rgribexample`: Illustrates the implementation and usage of the GRIB2 data ingestor module.
