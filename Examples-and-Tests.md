# Examples & Unit Tests

RAPIO provides minimal, well-commented reference targets in `rexample/`, Python bindings in `PYTHON/`, and a Boost.Test unit test suite in `tests/` to help developers get started quickly and verify changes safely.

---

## 1. C++ Example Targets (`rexample/`)

Built automatically when `RAPIO_BUILD_EXAMPLES=ON` (the default) and installed to `bin/`:

### `rsimpleprogram` (`rSimpleProgram.cc`)
Demonstrates building a standalone CLI utility by subclassing `rapio::RAPIOProgram`:
* `declareOptions(RAPIOOptions& o)` — Declares `optional`, `boolean`, and `require` flags, program description, and author metadata.
* `processOptions(RAPIOOptions& o)` — Parses typed values (`getString`, `getFloat`, `getInteger`, `getBoolean`) into member fields.
* `execute()` — Runs the program's main logic after option validation.
* `main()` — Calls `program.executeFromArgs(argc, argv)`.

### `rsimplealg` (`rSimpleAlg.cc`)
Demonstrates building an event-driven real-time/archive algorithm by subclassing `rapio::RAPIOAlgorithm`:
* Inherits standard operational flags automatically (`-i` ingest, `-I` input filter, `-o` output, `-O` output filter, `-l`/`-n` notifier, `-r` realtime).
* Implements `processNewData(RAPIOData& d)` to inspect incoming `d.record()` metadata and cast `d.datatype<T>()` (e.g., `RadialSet`, `LatLonGrid`, `GribDataType`).
* Demonstrates multi-moment synchronization using `DataTypeHistory::updateVolume()`, `getFullSubtypeGroup()`, and `deleteSubtypeGroup()` (e.g., waiting until both `Reflectivity` and `Velocity` arrive at the same elevation tilt before processing).

### `rgribexample` (`rGribExample.cc`)
Demonstrates reading GRIB2 numerical weather model data via `GribDataType`:
* `getFloat2D("TMP", "100 mb")` — Direct 2D field extraction.
* `getFloat3D("TMP", {"100 mb", "125 mb", "150 mb"})` — Multi-level 3D array extraction.
* `getMessage("TMP", "surface")` — Higher-level message/field metadata access.

Example invocations:
```bash
rgribexample -i file=hrrr.t00z.wrfnatf29.grib2 -o test
rgribexample -i file=rrfs.t23z.prslev.f000.conus_3km.grib2 -o test
```

---

## 2. Python Integration (`PYTHON/`)

RAPIO supports bridging C++ I/O and notifications to Python algorithms via the `IOPython` module (`librapiopython.so`) and the `PYTHON/RAPIOPY` package:
* Copy `PYTHON/RAPIOPY` into your Python `site-packages` (or add `PYTHON/` to `PYTHONPATH`).
* The C++ side handles all real-time watching, decoding, and downstream notification; Python scripts receive JSON metadata and NumPy arrays.
* Reference scripts in `PYTHON/`: `example.py`, `write.py`, and `terrainChart.py`.

---

## 3. Unit Test Suite (`tests/`)

RAPIO uses **Boost.Test** (`Boost::unit_test_framework`) orchestrated via CMake **CTest**.

### Enabling & Running Tests
Tests are disabled by default (`RAPIO_BUILD_TESTS=OFF`). Enable them with CMake or `ccmake`:

```bash
cd BUILD
cmake .. -DRAPIO_BUILD_TESTS=ON
make -j$(nproc)
ctest -V
```

To run a single test binary directly with verbose Boost.Test output:
```bash
ctest -V -R rTestSparse
# or:
./bin/rTestSparse --log_level=test_suite
```

> **Automatic Library Path:** `CMakeLists.txt` provides `addRAPIOTest()`, which automatically sets `LD_LIBRARY_PATH` (or `DYLD_LIBRARY_PATH` on macOS) to `${CMAKE_BINARY_DIR}/lib` so dynamic IO modules load cleanly during `ctest`.

### Included Test Targets
| Test Binary | Coverage Area |
|---|---|
| `rTestArray` | Multi-dimensional `Array` indexing and bounds |
| `rTestBimap` | Bidirectional map container (`rBimap`) |
| `rTestBinaryIO` | Binary stream reading/writing and `MemoryStreamBuffer` |
| `rTestBinaryTable` | `BinaryTable` NetCDF round-trip (built when NetCDF is available) |
| `rTestBitset` | Compact `Bitset` operations |
| `rTestColorMap` | Colormap parsing and value-to-color mapping |
| `rTestFactory` | Dynamic factory registration and instantiation |
| `rTestGrid` | `LatLonGrid` / `LatLonHeightGrid` geometry and accessors |
| `rTestHeartbeat` | Cron-based `PluginHeartbeat` scheduling and archive firing order |
| `rTestIODataType` | IO module serialization/deserialization across formats |
| `rTestIOPostProcessor` | Post-processing hooks after IO operations |
| `rTestNetwork` | Network/HTTP connection helpers |
| `rTestOptions` | `RAPIOOptions` parsing, defaults, and XML config merging |
| `rTestPipeline` | `ArrayPipeline` filters and resampling stages |
| `rTestRandomForest` | `RandomForest` inference and probability evaluation |
| `rTestSparse` | 2D/3D grid sparsification (`none`, `guess`, `hard`, `force`) |
| `rTestSparseVector` | Sparse vector compression |
| `rTestStage2Data` | `FusionBinaryTable` Stage-2 stream reading |
| `rTestStrings` | String splitting, wrapping, and formatting utilities |
| `rTestTileJoin` | Partitioned tile recombination (`rTileJoin`) |
| `rTestTime` | `Time` and `TimeDuration` parsing and arithmetic |
| `rTestURL` | URL parsing and protocol resolution |
| `rTestValueCompressor` | Multi-byte integer/value bit-packing compression |

### Adding a New Unit Test
1. Create `tests/rTestMyFeature.cc` following an existing test such as `tests/rTestArray.cc` (including `rBOOSTTest.h`).
2. Add `rTestMyFeature` to the `RAPIO_TESTS` list in `tests/CMakeLists.txt`.
3. Rebuild and run `ctest -V -R rTestMyFeature`.

---

## Related Pages
* **[Build System & Developer Guide](Developer-Guide-Build-System)** — CMake build instructions and `RAPIO_*` options.
* **[Architecture & Plugins](Architecture-and-Plugins)** — Lifecycle of `RAPIOProgram` and `RAPIOAlgorithm`.
