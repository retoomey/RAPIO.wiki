# Data Types & Formats

RAPIO separates **in-memory scientific data structures** (`base/datatype/`) from **on-disk / wire format serializers** (`modules/io*`). Algorithms operate on uniform C++ `DataType` objects regardless of whether the underlying files are NetCDF, HMRG, GRIB2, NEXRAD Level II, HDF5, or GeoTIFF.

---

## 1. Core In-Memory Data Types (`base/datatype/`)

### Gridded & Spatial Types
| Class | Description |
|---|---|
| `DataGrid` | Base class for multi-dimensional gridded arrays, providing sparse RLE encoding/decoding (`sparse2D`, `sparse3D`, `unsparse2D`, `unsparse3D`). |
| `LatLonArea` | Base geographic bounding-box and spacing metadata for latitude/longitude grids. |
| `LatLonGrid` | 2D geographic latitude/longitude grid with `LatLonGridIterator` and `LatLonGridProjection`. |
| `LatLonHeightGrid` | 3D Cartesian radar/model volume (`[Height][Lat][Lon]`) with `LatLonHeightGridIterator` (supporting `Voxels`, `ColumnsUp`, `ColumnsDown`, and spatial row chunking) and `LatLonHeightGridProjection`. |
| `LLHGridN2D` | Multi-layer 3D representation backed by N independent 2D layers. |
| `RadialSet` | Native polar radar sweep `(Azimuth, Range)` at a given elevation tilt, with `RadialSetIterator`, `RadialSetProjection`, and cached trig values (`myElevCos`, `myElevTan`). |
| `TimeHeightGrid` | 2D time-by-altitude cross-section grid. |

### Tabular, Binary & Specialized Types
| Class | Description |
|---|---|
| `DataTable` | Generic row/column tabular dataset (used by `3DSCIT` for `Scit2D`, CSV/JSON outputs, etc.). |
| `BinaryTable` | Compact binary record table supporting hierarchical block levels. |
| `FusionBinaryTable` | Specialized binary table for Stage-1 → Stage-2 Fusion intermediate data exchange. |
| `MergerBinaryTable` | Legacy MRMS `w2merger` Stage-1 binary observation table. |
| `WindBinaryTable` | Velocity/geometry observation table used by `WindResolver` / `WindSynthesisStrategy`. |
| `GribDataType` | Wrapper for GRIB2 messages and fields, supporting direct 2D (`getFloat2D`) and 3D (`getFloat3D`) extraction. |
| `ProbSevere` | Specialized data type for NOAA/CIMSS ProbSevere storm objects. |
| `PTreeData` | Hierarchical property-tree data type (XML / JSON / YAML). |
| `MultiDataType` | Container bundling multiple heterogeneous `DataType` objects in a single record. |
| `AttributeDataType`, `VectorDataType`, `ImageDataType`, `GDALDataType`, `NetcdfDataType` | Format-specific or lightweight metadata/vector/raster containers. |

---

## 2. Dynamically Loaded IO Modules (`modules/`)

IO modules compile as independent shared libraries (`librapio<name>.so`) and are dynamically loaded at runtime based on `RAPIOConfig/rapiosettings.xml`. This allows optional dependencies (e.g., GDAL, NetCDF, OpenCV) to be toggled per build.

### Primary Operational Modules
| Module | Library | `io` Aliases | Capabilities & Notes |
|---|---|---|---|
| **IONetcdf** | `librapionetcdf.so` | `netcdf`, `netcdf3` | Reads/writes general non-grouped NetCDF and NSSL/WDSS-II NetCDF files (supports `NC_CLASSIC_MODEL` / `NC_NETCDF4`, deflate, and `.gz`). |
| **IOHMRG** | `librapiohmrg.so` | `hmrg` | Reads/writes NSSL HMET MRMS binary grids using division scaling to pack floats into 2 bytes for high speed and low memory. |
| **IOWgrib** | `librapiowgrib.so` | `wgrib`, `grib` | Reads GRIB2 files via NCEPLIBS-g2c (with OpenJPEG2 or Jasper) for NWP model ingest (HRRR, RAP, RRFS). |
| **IONEXRAD** | `librapionexrad.so` | `nexrad`, `ar2v` | Reads and streams NEXRAD Level II (`.ar2v` / LDM) polar radar data. |
| **IOTDWR** | `librapiotdwr.so` | `tdwr` | Reads and streams FAA Terminal Doppler Weather Radar (TDWR Base Data / LDM) feeds. |
| **IONIDS** | `librapionids.so` | `nids` | Reads NEXRAD Level III (NIDS) products using `RAPIOConfig/misc/NIDSProdInfo.xml`. |
| **IOHDF5** | `librapiohdf5.so` | `hdf5` | Parses HDF5 groups, datasets, attributes, and ODIM radar product conventions (`odimProdInfo.xml`). |
| **IOImage** | `librapioimage.so` | `image` | Writes PNG, JPEG, TIFF, and `mrmstile` raster images using GraphicsMagick or ImageMagick (`full` or `degrees` extent). |

### Export, Geospatial & Scripting Modules
| Module | Library | `io` Aliases | Capabilities & Notes |
|---|---|---|---|
| **IOTEXT** | `librapiotext.so` | `text` | Writes `DataType` objects as human-readable text (powers `rdump`). |
| **IOCSV** | `librapiocsv.so` | `csv` | Reads/writes CSV tables with overloaded column metadata and leading timestamps for Python/LDM compatibility. |
| **IOYAML** | `librapioyaml.so` | `yaml`, `json`, `geojson` | Reads/writes YAML, JSON, and GeoJSON (`indent="true"`). |
| **IOGDAL** | `librapiogdal.so` | `gdal` | Writes geospatial rasters/vectors (e.g., `GTiff`, Shapefiles) via GDAL drivers. |
| **IORaw** | `librapioraw.so` | `raw`, `w2merger` | Reads/writes MRMS Stage-1 `.raw` binary observation tables. |
| **IOPython** | `librapiopython.so` | `python` | Bridges RAPIO arrays and JSON metadata directly to external Python scripts. |
| **Built-in XML** | *(in `librapio`)* | `xml`, `W2ALGS` | Native XML reader/writer for configuration and WDSS-II XML products. |

---

## 3. File Suffix Mapping & Compression

When reading files directly via `FileIndex` (`-i file=...`) or scanning directories with `rMakeIndex`, RAPIO maps file extensions to IO modules via `<suffixes>` in `rapiosettings.xml`. Compression suffixes such as `.gz` are automatically detected and stripped transparently before matching.

| File Extension(s) | Mapped IO Module |
|---|---|
| `.nc`, `.netcdf` | `netcdf` |
| `.hd5`, `.hdf5` | `hdf5` |
| `.grib2`, `.gb2`, `.grb2` | `wgrib` |
| `.ar2v` | `ar2v` (`nexrad`) |
| `.nids` | `nids` |
| `.raw` | `raw` |
| `.png`, `.jpg`, `.mrmstile` | `image` |
| `.shp` | `gdal` |
| `.txt` | `text` |
| `.csv` | `csv` |
| `.xml` | `xml` |
| `.yaml`, `.yml`, `.json` | `yaml` |
| `.pal` | `file` |

---

## Related Pages
* **[Sparse Data FAQ](Sparse)** — Run-length encoded sparse compression for `DataGrid` types.
* **[Configuration Guide](Configuration-Guide)** — Customizing per-module `<io>` and `<output>` settings in `rapiosettings.xml`.
* **[Architecture & Plugins](Architecture-and-Plugins)** — How indexes, watchers, and notifiers transport `DataType` records.
