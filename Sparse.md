# RAPIO Sparse Grid Read/Write Capabilities

The sparse read/write capabilities in RAPIO optimize the storage, network transfer, and processing of multi-dimensional grid data (especially radar reflectivity grids with large regions of missing/clear-air values). Core sparse functionality is implemented in `DataGrid` (`rDataGridSparse.cc` / `rSparseEncoder.cc`) and supports runtime configuration, dynamic compression-ratio thresholds, and zero-copy passthrough for utilities.

---

## Sparse Modes

RAPIO supports four sparsification modes defined in `IOConfig` to balance CPU cost against compression ratios:

| Mode | Behavior |
|---|---|
| **`none`** | Completely disables sparsification; grids remain dense. |
| **`guess`** *(Default)* | Performs a fast row-sampling estimate before committing to full sparsification. Aborts early if the estimated ratio exceeds `threshold`, saving CPU cycles on dense grids. |
| **`hard`** | Evaluates the entire grid and applies sparsification only if the exact final compression ratio is at or below `threshold`. |
| **`force`** | Forces sparsification regardless of the resulting compression ratio (primarily for testing/debugging). |

---

## Global Configuration (`rapiosettings.xml`)

Global defaults for sparse mode and threshold are configured in `RAPIOConfig/rapiosettings.xml` and loaded by `ConfigIODataType` at startup:

```xml
<settings>
    <datatype>
        <sparse mode="guess" threshold="0.75" />
    </datatype>
</settings>
```

* **`mode`**: `none`, `guess`, `hard`, or `force`.
* **`threshold`**: Float in `[0.0, 1.0]` representing the maximum acceptable ratio of sparse size to dense size (e.g., `0.75` requires the sparse representation to be 75% or less of the dense grid size).

---

## Overriding Sparse Settings in Code

Algorithms can override global defaults on a per-write basis by passing a custom `IOConfig` into `writeOutputProduct()`:

```cpp
#include <rIOConfig.h>
#include <rRAPIOAlgorithm.h>

void MyAlgorithm::processVolume(std::shared_ptr<LatLonHeightGrid> myGrid)
{
    IOConfig outputConfig;

    // Override the global sparse mode (None, Guess, Hard, Force)
    outputConfig.setSparseMode(IOConfig::SparseMode::Hard);

    // Require sparse representation to be <= 50% of dense size
    outputConfig.setSparseThreshold(0.50f);

    writeOutputProduct("MyGridProduct", myGrid, outputConfig);
}
```

---

## Developer API (`DataGrid`)

Sparse operations are exposed on `DataGrid` and are normally invoked automatically during pre-write and post-read phases:

### Sparsing Data
Converts `PrimaryDataName` arrays into run-length encoded sparse arrays if the `IOConfig` criteria are met:
* `bool sparse2D(IOConfig& keys)`
* `bool sparse3D(IOConfig& keys)`

When sparsification succeeds, the data type name is prefixed with `Sparse` (e.g., `SparseLatLonHeightGrid`, `SparseLatLonGrid`).

### Unsparsing Data
Restores sparse arrays back to dense grids using the expected dimensions:
* `void unsparse2D(size_t num_x, size_t num_y, IOConfig& keys, ...)`
* `void unsparse3D(size_t num_x, size_t num_y, size_t num_z, IOConfig& keys, ...)`

If an algorithm needs to write a sparse copy while retaining the original dense grid in memory:
* `void unsparseRestore()` — Reverts the sparse arrays back to the original primary array structure and restores the original data type name.

---

## Global "No Unsparse" Flag for Routing Utilities

Utilities that copy, route, or inspect data without needing dense pixel access can bypass unsparsing globally via `IOConfig`:

* **`IOConfig::setGlobalDoUnsparse(bool flag)`** — When set to `false`, `unsparseT` returns immediately, preserving the compressed sparse payload.
* **`IOConfig::getGlobalDoUnsparse()`** — Queries the current state of the global flag.

This prevents unnecessary memory allocations and CPU overhead in forwarding tools such as `rcopy`.

---

## Related Pages
* **[Configuration Guide](Configuration-Guide)** — Full `rapiosettings.xml` reference.
* **[Data Types & Formats](Data-Types-and-Formats)** — Supported grid types and IO modules.
