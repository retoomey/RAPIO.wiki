# RAPIO (Real-Time Algorithm Parameter and IO) Wiki

Welcome to the official documentation for RAPIO, a versatile data input/output system designed to simplify the development and deployment of real-time algorithms in Linux environments using C++ and Python. 

Use the directory below to navigate the system's documentation.

## 📖 Administrator Guide
Tools and configurations for deployment in operational workflows like the Multi-Radar Multi-Sensor System (MRMS) and WDSS-II.

*   **[System Tools](System-Tools):** Learn about core binaries including `rcopy` (format conversion), `rdump` (data inspection), and `rwatch` (real-time ingestion monitoring).
*   **[Algorithms](Algorithms):** Explore main algorithms like the Fusion dynamic volume merger and the WebGUI REST API tile server.

## 🏗️ Architecture & Plugins
Deep dives into RAPIO's modular design utilizing modern C++11 memory management.

*   **[Architecture & Plugins](Architecture-and-Plugins):** Understand the `base/` directory, which manages configurations, indexes (File, Web, Stream, Redis), and Watchers (FAM, IO polling).
*   **[Data Types & Formats](Data-Types-and-Formats):** Explore supported data types in the `modules/` directory, including GRIB2, NetCDF, HDF5, HMRG, and NIDS.

## 💻 Developer Guide
Resources for compiling, testing, and extending the RAPIO codebase.

*   **[Sparse Data FAQ](Sparse):** How custom sparse/unsparse special MRMS data works.
*   **[Build System](Developer-Guide-Build-System):** Instructions for compiling RAPIO using CMake or the standard `autogen.sh` workflow.
*   **[Examples & Tests](Examples-and-Tests):** Guides on using the `rexample` targets (`rsimplealg`, `rsimpleprogram`, `rgribexample`) and executing the BOOST-based unit test suite.
