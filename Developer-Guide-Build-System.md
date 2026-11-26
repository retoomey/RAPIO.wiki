# Build System & Developer Guide

RAPIO uses **CMake (3.10+)** to configure and build `librapio`, optional dynamic IO modules, algorithms, utilities, examples, and unit tests across Linux platforms.

---

## Prerequisites & Dependencies

### Core Required Dependencies
* **C++ Compiler**: GCC or Clang supporting C++11–C++17 (CMake automatically selects the highest supported standard among C++17, C++14, C++11).
* **CMake** ≥ 3.10 and standard build tools (`make` / `ninja`).
* **Boost** (≥ 1.66, including `unit_test_framework` if building tests).
* **libcurl** (HTTP/HTTPS web index ingestion).
* **UCAR UDUNITS-2** (unit conversions).
* **PROJ** (cartographic projections).
* **zlib** (`.gz` transparent compression).
* **fmt** (automatically fetched header-only via CMake `FetchContent`; pinned in `cmake/dependencies.cmake`).

### Optional Module Dependencies
* **NetCDF & HDF5**: `IONetcdf`, `IOHDF5`
* **PNG + OpenJPEG2 (preferred) or Jasper**: `IOWgrib` (uses NCEPLIBS-g2c)
* **GraphicsMagick or ImageMagick**: `IOImage`
* **OpenCV**: `OpenCVFilter` (`RAPIO_BUILD_OPENCV`)
* **GDAL**: `IOGDAL` (GeoTIFF, Shapefiles, etc.)
* **hiredis**: `RedisWatcher`, `RedisIndex`, `RedisRecordNotifier`
* **Emscripten (`em++`)**: Experimental `RAPIO_BUILD_WEB_MODULE` (`rWebGUI`)

---

## Building RAPIO

### 1. Standard Operational Build (Recommended for MRMS / Multi-Repo Workspaces)
Operational NSSL/MRMS layouts place related repositories (`RAPIO`, `MRMS-WDSSII`, `HMET`, etc.) inside a single dated build root (e.g., `MRMS_BUILD_FOLDER`). By default, `RAPIO_RPATH_MODE` is set to **`ABSOLUTE`**, locking binaries to that build folder's `lib64/` so multiple operational builds never bleed libraries into one another.

```bash
mkdir -p MRMS_BUILD_FOLDER && cd MRMS_BUILD_FOLDER
git clone https://github.com/retoomey/RAPIO.git RAPIO
# Or via SSH if committing code:
# git clone git@github.com:retoomey/RAPIO.git RAPIO

cd RAPIO
./autogen.sh          # Generates BUILD/ and configures install prefix to ../
cd BUILD
ccmake .              # (Optional) Toggle RAPIO_* options interactively
make -j$(nproc) install
```

This installs `bin/`, `lib64/` (or `lib/`), and `include/rapio/` into `MRMS_BUILD_FOLDER/`.

### 2. Standard CMake Build (Containers or System-Wide Installs)
When installing into `/usr/local` or a container image, set `RAPIO_RPATH_MODE=OFF` (or `RELATIVE` to use `$ORIGIN`):

```bash
cd RAPIO
mkdir -p BUILD && cd BUILD
cmake .. \
  -DCMAKE_INSTALL_PREFIX=/usr/local \
  -DRAPIO_RPATH_MODE=OFF \
  -DCMAKE_BUILD_TYPE=RelWithDebInfo
make -j$(nproc) install
```

> **Build Types:** If `CMAKE_BUILD_TYPE` is not specified, RAPIO defaults to `RelWithDebInfo` (optimized binaries with debug symbols for production stack traces).

---

## Key CMake Configuration Options

All RAPIO-specific options use the `RAPIO_` prefix to avoid collisions in multi-repo builds:

| Option | Default | Description |
|---|---|---|
| `RAPIO_RPATH_MODE` | `ABSOLUTE` | RPATH strategy: `ABSOLUTE` (locked to build root), `RELATIVE` (`$ORIGIN`), or `OFF` (standard CMake). |
| `RAPIO_BUILD_MRMS` | `ON` | Enforce stricter library requirements for NSSL MRMS environments (e.g., NetCDF, `.gz`). |
| `RAPIO_USE_PCH` | `ON` | Enable Precompiled Headers (`rapio_pch.h`) for faster compilation. |
| `RAPIO_STRICT_WARNINGS` | `ON` | Enable `-Wall -Wextra -pedantic -Wshadow` on GCC/Clang. |
| `RAPIO_STRICT_SYMBOL_CHECK` | `OFF` | Link dynamic modules with `-Wl,--no-undefined` against `librapio` to catch missing symbols during development. |
| `RAPIO_BUILD_EXAMPLES` | `ON` | Build example binaries in `rexample/` (`rsimplealg`, `rsimpleprogram`, `rgribexample`). |
| `RAPIO_BUILD_TESTS` | `OFF` | Build Boost.Test unit test suite under `tests/` and enable `ctest`. |
| `RAPIO_BUILD_NETCDF_MODULE` | `ON` | Build `librapionetcdf.so` (`modules/ionetcdf`). |
| `RAPIO_BUILD_HMRG_MODULE` | `ON` | Build `librapiohmrg.so` (`modules/iohmrg`). |
| `RAPIO_BUILD_GRIB2_MODULE` | `ON` | Build `librapiowgrib.so` (`modules/iowgrib`). |
| `RAPIO_USE_NCEPLIBS_GRIB2` | `ON` | Use NCEPLIBS-g2c for GRIB2 decoding. |
| `RAPIO_BUILD_NEXRAD_MODULE` | `ON` | Build `librapionexrad.so` (NEXRAD Level II). |
| `RAPIO_BUILD_TDWR_MODULE` | `ON` | Build `librapiotdwr.so` (FAA TDWR Base Data). |
| `RAPIO_BUILD_NIDS_MODULE` | `ON` | Build `librapionids.so` (NIDS Level III). |
| `RAPIO_BUILD_HDF5_MODULE` | `ON` | Build `librapiohdf5.so` (HDF5 / ODIM). |
| `RAPIO_BUILD_IMAGE_MODULE` | `ON` | Build `librapioimage.so` (GraphicsMagick / ImageMagick). |
| `RAPIO_BUILD_GDAL_MODULE` | `ON` | Build `librapiogdal.so` (GeoTIFF / GDAL rasters). |
| `RAPIO_BUILD_OPENCV` | `ON` | Enable OpenCV filters/samplers (`rOpenCVFilter`). |
| `RAPIO_BUILD_TEXT_MODULE` | `ON` | Build `librapiotext.so`. |
| `RAPIO_BUILD_CSV_MODULE` | `ON` | Build `librapiocsv.so`. |
| `RAPIO_BUILD_YAML_MODULE` | `ON` | Build `librapioyaml.so` (YAML / JSON / GeoJSON). |
| `RAPIO_BUILD_RDM` | `OFF` | Fetch RDM and build `rNotify` supervisor wrapper. |
| `RAPIO_BUILD_WEB_MODULE` | `OFF` | Build experimental ImGui/Emscripten `rWebGUI` REST display. |

---

## Linking Against RAPIO from External Projects

RAPIO installs CMake package config files (`rapioConfig.cmake`, `rapioTargets.cmake`) under `${CMAKE_INSTALL_LIBDIR}/cmake/rapio` and a unified umbrella header `rapio/RAPIO.h`:

```cmake
find_package(rapio REQUIRED)

add_executable(my_alg main.cc)
target_link_libraries(my_alg PRIVATE rapio::rapio)
```

In your C++ source:
```cpp
#include <RAPIO.h>
```

---

## API Documentation (Doxygen)

Generate local HTML API documentation from the repository root:
```bash
doxygen rapio.dox
```

---

## Related Pages
* **[Examples & Tests](Examples-and-Tests)** — Walkthroughs of `rexample/` targets, Python bindings (`RAPIOPY`), and running `ctest`.
* **[Architecture & Plugins](Architecture-and-Plugins)** — Core base classes and plugin system.
* **[Configuration Guide](Configuration-Guide)** — Setting `RAPIO_CONFIG_LOCATION` and customizing `rapiosettings.xml`.
