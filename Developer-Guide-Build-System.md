# Build System & Developer Guide

RAPIO utilizes CMake for configuration and building across Linux platforms, ensuring compatibility with other operational repositories. 

## Standard Operational Compilation
For integration with standard operational layouts (e.g., placing binaries and libraries inside an MRMS build folder), use the provided autogen script:
1. Navigate to your operational build directory: `cd MRMS_BUILD_FOLDER/RAPIO`.
2. Run the generator script: `./autogen.sh`.
3. Build and install the targets: `cd BUILD && make install`.

## Standalone CMake Compilation
To build RAPIO independently for development or testing:
1. Create a dedicated build directory: `mkdir MYBUILD && cd MYBUILD`.
2. Configure the environment: `cmake ./. -DCMAKE_INSTALL_PREFIX=/your/install/location`.
3. Compile and install: `make install`.

## Examples and Executables
The `rexample` directory provides baseline executables that link against the `rapio` library to demonstrate core functionality:
* `rsimplealg`: Demonstrates how to create a basic algorithm loop by subclassing `RAPIOAlgorithm`.
* `rsimpleprogram`: Shows the creation of a standalone tool by subclassing `RAPIOProgram`.
* `rgribexample`: Illustrates the implementation and usage of the GRIB2 data ingestor module.
