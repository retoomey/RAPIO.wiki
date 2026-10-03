# RAPIO Sparse Grid Read/Write Capabilities

The sparse read/write capabilities in RAPIO optimize the storage and processing of multi-dimensional grid data. The core sparse functionality is implemented within `DataGrid` (via `rDataGridSparse.cc`) and supports runtime configuration, dynamic evaluation thresholds, and safe utility copying.

## Sparse Modes

RAPIO supports four distinct sparsification modes, defined in `IOConfig`, to balance performance and compression ratios:

*   **`none`**: Completely disables sparsification.
*   **`guess`** (Default): Performs a quick sampling estimate of the data runs before committing to a full sparse operation. If the estimated compression ratio exceeds the defined threshold, sparsification is aborted early to save CPU cycles.
*   **`hard`**: Evaluates the entire grid, applying sparsification only if the final compression ratio is at or below the acceptable threshold.
*   **`force`**: Forces sparsification regardless of the resulting compression ratio or threshold.

## Configuration (`rapiosettings.xml`)

Global defaults for the sparse modes and thresholds are defined inside your global `rapiosettings.xml` file. These are loaded by `ConfigIODataType` during initialization.

```xml
<settings>
    <datatype>
        <sparse mode="guess" threshold="0.75" />
    </datatype>
</settings>
```
*   **`mode`**: Accepts `none`, `guess`, `hard`, or `force`.
*   **`threshold`**: A float value between `0.0` and `1.0` representing the maximum acceptable ratio of sparse data size to original data size. 

## Overriding Sparse Settings in Code

While `rapiosettings.xml` defines the global default behavior, you can override the sparse mode and threshold on a per-write basis within your algorithm. This is useful if specific products require stricter compression thresholds or need to bypass sparsification entirely.

To do this, configure an `IOConfig` object and pass it into `writeOutputProduct`. 

```cpp
#include <rIOConfig.h>
#include <rRAPIOAlgorithm.h>

void MyAlgorithm::processVolume(std::shared_ptr<LatLonHeightGrid> myGrid) 
{
    // Create an IOConfig object for this specific write operation
    IOConfig outputConfig;

    // Override the global sparse mode (Options: None, Guess, Hard, Force)
    outputConfig.setSparseMode(IOConfig::SparseMode::Hard);

    // Set a custom threshold (e.g., 0.50 means the sparse data must be 
    // 50% or less of the original size, otherwise it remains uncompressed)
    outputConfig.setSparseThreshold(0.50f);

    // Write the product using the custom configuration
    writeOutputProduct("MyGridProduct", myGrid, outputConfig);
}
```

## Developer API

The sparse operations are accessible via the `DataGrid` API and are typically invoked during pre-write or post-read phases.

### Sparsing Data
When writing data, you can trigger sparsification by passing your `IOConfig` keys into the sparse functions. These functions will automatically convert the `PrimaryDataName` arrays into their run-length encoded sparse equivalents if the criteria are met:
*   `bool sparse2D(IOConfig& keys)`
*   `bool sparse3D(IOConfig& keys)`

If sparsification is successful, the data type is automatically prefixed with "Sparse" (e.g., `SparseLatLonHeightGrid`).

### Unsparsing Data
When reading sparse data, you must provide the expected dimensions of the unsparsed grid:
*   `void unsparse2D(size_t num_x, size_t num_y, IOConfig& keys, ...)`
*   `void unsparse3D(size_t num_x, size_t num_y, size_t num_z, IOConfig& keys, ...)`

If you need to temporarily sparse data for an I/O operation but retain the original full grid in memory, use:
*   `void unsparseRestore()`: Reverts the sparse arrays back to the original primary array structure and restores the original data type name.

## Global "No Sparse" Flag for Utilities

For utilities that simply need to copy or route data without incurring the overhead of unsparsing and re-sparsing, a global bypass flag is available in `IOConfig`.

*   **`IOConfig::setGlobalDoUnsparse(bool flag)`**: When set to `false`, the `unsparseT` functions will immediately exit, leaving the data in its compressed sparse format.
*   **`IOConfig::getGlobalDoUnsparse()`**: Checks the current state of this global flag. 

This ensures that routing algorithms or file-copying tools handle sparse payloads safely and efficiently without triggering unnecessary memory allocations.
