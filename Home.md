# RAPIO (Real-Time Algorithm Parameter and IO) Wiki

Welcome to the official documentation for **RAPIO**, a modern C++ and Python data input/output and algorithm execution framework developed at the [National Severe Storms Laboratory (NSSL)](https://www.nssl.noaa.gov). RAPIO simplifies building, testing, and deploying real-time meteorological and hydrological algorithms in Linux environments while maintaining operational compatibility with the [Multi-Radar Multi-Sensor System (MRMS)](https://www.nssl.noaa.gov/projects/mrms/) and [WDSS-II](http://www.wdssii.org).

```mermaid
flowchart LR
    Ingest["Data Sources<br/>(NEXRAD, TDWR, NetCDF,<br/>GRIB2, HMRG, Redis, Web)"] --> Watchers["Watchers & Indexes<br/>(FAM, Dir, Web, EXE, Redis)"]
    Watchers --> Core["RAPIO Algorithm / Program<br/>(Polar, Volume, Fusion, NSE)"]
    Core --> Output["IO Modules<br/>(NetCDF, HMRG, PNG,<br/>GeoTIFF, CSV, JSON, Raw)"]
    Core --> Notify["Notifiers<br/>(.fml, EXE, Redis, RDM)"]
```

---

## Documentation Directory

### Operational & Administrator Guides
* **[System Tools](System-Tools)** — Core CLI utilities for data inspection, format conversion, remapping, indexing, terrain generation, and tile/legend rendering (`rdump`, `rcopy`, `rwatch`, `rRemap`, `rMakeIndex`, `rMakeTerrain`, `makeLTAR`, `rNotify`, and more).
* **[Algorithms](Algorithms)** — Complete catalog of RAPIO algorithms spanning Multi-Radar Fusion, 3D Volume products, Polar radar processing, Numerical Weather Models (`rNSE`, `rGrib2Reader`), and the `rWebGUI` REST tile server.
* **[Fusion Processing](Fusion)** — Deep dive into the three-stage multi-radar mosaic pipeline (`rFusion1`, `rFusion2`, `rFusionAlgs`) and supporting utilities (`rFusionRoster`, `rTileJoin`, `rPointCloud1`).
* **[Migrating `w2merger` to `rFusionAlgs`](Migrating-w2merger-to-rFusionAlgs)** — Step-by-step migration guide from legacy WDSS-II `w2merger` volume algorithms to the modular, loop-fused `rFusionAlgs` Stage-3 plugin orchestrator and standalone `r3D*` binaries.
* **[Configuration Guide](Configuration-Guide)** — Reference for `RAPIOConfig/`, `rapiosettings.xml`, `fusionalgs.xml`, logging patterns, environment variables, and model/radar metadata files.

### Architecture & Data
* **[Architecture & Plugins](Architecture-and-Plugins)** — Inside `base/`: program/algorithm lifecycles, watchers, index protocols, command-line plugins, notifiers, data history caches, and image/grid filter pipelines.
* **[Data Types & Formats](Data-Types-and-Formats)** — In-memory spatial/tabular data types (`LatLonGrid`, `LatLonHeightGrid`, `RadialSet`, `DataTable`, etc.) and dynamically loaded IO modules (NetCDF, HMRG, GRIB2, NEXRAD, TDWR, NIDS, HDF5, GDAL, Image, CSV, YAML/JSON, Python).
* **[Sparse Data FAQ](Sparse)** — How run-length encoded sparse grid compression (`none`, `guess`, `hard`, `force`) works in `rapiosettings.xml` and the C++ `DataGrid` API.

### Developer Guides
* **[Build System & Developer Guide](Developer-Guide-Build-System)** — Compiling RAPIO with `autogen.sh` or standard CMake, `RAPIO_RPATH_MODE`, CMake feature flags, dependencies, and downstream `find_package(rapio)` integration.
* **[Examples & Tests](Examples-and-Tests)** — Walkthroughs of `rexample/` (`rsimpleprogram`, `rsimplealg`, `rgribexample`), Python bindings (`RAPIOPY`), and running/writing Boost.Test unit tests with `ctest`.

---

## Quick Links
* **Source Repository:** [github.com/retoomey/RAPIO](https://github.com/retoomey/RAPIO)
* **Presentations & Tutorials:** [RAPIO YouTube Playlist](https://www.youtube.com/playlist?list=PLtFp1JgyWc4kj5A-I12LM0gCo40JorfPe)
* **License:** Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International (CC BY-NC-SA 4.0)
