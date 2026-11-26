# System Tools & Utilities

RAPIO ships a suite of command-line utility programs under `programs/util/` for inspecting, converting, remapping, indexing, visualizing, and monitoring meteorological data across all supported IO formats.

> **Tip:** Every RAPIO utility supports `--help` to display its complete option list, defaults, and examples.

---

## Data Inspection & Manipulation

### `rdump` (`rDump.cc`)
Converts any supported binary `DataType` (NetCDF, HMRG, GRIB2, NEXRAD, TDWR, NIDS, HDF5, Raw, etc.) into human-readable text output, similar to NetCDF's `ncdump`. Useful for inspecting headers, attributes, dimensions, and numerical values during debugging.
```bash
rdump -i file=/path/to/product.nc.gz
```

### `rcopy` (`rCopy.cc`)
Reads data records from any supported input index or stream and writes them to a target destination. Supports:
* Format conversion (e.g., NetCDF → HMRG, GRIB2 → NetCDF, Grid → PNG/GeoTIFF/CSV/JSON).
* Applying RAPIO data filters and sparse/unsparse settings.
* Updating data timestamps to the current clock (useful for replaying archive data in simulated real-time).
```bash
rcopy -i /path/to/code_index.xml -o /path/to/output_dir
```

### `rwatch` (`rWatch.cc`)
Real-time monitoring utility (analogous to `ldmwatch`) that subscribes to any RAPIO index/watcher (FAM, Dir, Web, Redis, Stream) and prints incoming record metadata as products arrive, verifying operational data flow.

### `rRemap` (`rRemap.cc`)
Geographic re-gridding and projection utility. Resamples `LatLonArea` / `LatLonGrid` datasets onto new domain bounds, resolutions, or map projections using RAPIO's `ArrayPipeline` interpolators (**Nearest Neighbor**, **Bilinear**, **Cressman**). Also supports remapping polar `RadialSet` sweeps with optional ground projection.

---

## Indexing, Terrain & Clutter Utilities

### `rMakeIndex` (`rMakeIndex.cc`) and `makeindex` (`makeindex.py`)
Scans a data directory and generates a WDSS-II / RAPIO-compatible `code_index.xml` catalog file. Automatically identifies the `IODataType` builder from file suffixes (configured in `rapiosettings.xml`) and parses timestamps from filenames.
```bash
rMakeIndex /path/to/data_dir /path/to/data_dir/code_index.xml
```

### `rMakeTerrain` (`rMakeTerrain.cc`)
Fetches SRTM Digital Elevation Model (DEM) tiles (e.g., from AWS S3) for a user-specified geographic grid and produces a NetCDF `LatLonGrid` DEM file suitable for terrain blockage calculations (`rFusion1`) and AGL vertical reductions (`r3DColumnStats`, `r3DHDA`).

### `makeLTAR` (`programs/util/makeLTAR/`)
Generates Long-Term Average Reflectivity (LTAR) clutter maps from historical radar archives for use in dual-pol quality control (`rPreProQC`). Also installs companion Python driver scripts into `bin/`:
* `makeLTAR_driver.py`
* `drive_getRadarData.py`
* `getRadarData.py`
* `cleanUpFiles.py`

---

## Visualization & GIS Support

### `rGetTile` (`rGetTile.cc`)
Generates WMS/TMS-style geographic image tiles from any supported `DataType`. Supports multi-source compositing and zoom-level resampling.

### `rGetColorMap` (`rGetColorMap.cc`)
Extracts the colormap definition associated with a product or data file and outputs it as JSON for web/client-side rendering (such as `rWebGUI`).

### `rGetLegend` (`rGetLegend.cc`)
Generates an SVG color-bar legend from a data file's internal colormap, units, and value range.

---

## Notifications & Supervision

### `rNotify` (`programs/util/notify/`)
Optional RAPIO supervisor wrapper integrating with the **Remote Data Manager (RDM)** (`rdmcore`, `rdmnetsunrpc`, `rdmstorepq`). Built only when `RAPIO_BUILD_RDM=ON` is enabled in CMake.

---

## Simulation & Testing

### `rMakeFakeRadarData` (`rMakeFakeRadarData.cc`)
Generates synthetic radar `RadialSet` sweeps for a specified radar site, simulating beam geometry and terrain blockage for offline testing of Fusion and Polar algorithms. *(Note: gradually being superseded by the built-in `-i fake` `FakeIndex` generator.)*
