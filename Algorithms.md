# Algorithms

RAPIO includes a suite of operational and research algorithms organized under `programs/`. Each algorithm inherits from `RAPIOAlgorithm`, `PolarAlgorithm`, or `VolumeAlgorithm`, providing consistent CLI flags, index ingestion, and output notification across the entire system.

---

## 1. Multi-Radar Fusion Suite (`programs/fusion/`)

The Fusion suite replaces legacy WDSS-II `w2merger` with a scalable, three-stage distributed pipeline for building CONUS-scale 3D radar mosaics and derived products.

* **`rFusion1`** — Stage-1 single-radar processor projecting polar `RadialSet` sweeps onto a local Cartesian subgrid with terrain blockage awareness and sparse RLE output.
* **`rFusion2`** — Stage-2 multi-radar merger consolidating Stage-1 intermediate outputs across time into finalized 3D `LatLonHeightGrid` volumes, with optional geographic tile partitioning.
* **`rFusionAlgs`** — Stage-3 loop-fused volume algorithm orchestrator dynamically loading `librapioalg*.so` plugins over completed 3D cubes.
* **`rFusionRoster`** — Network coverage manager that computes N-nearest radar `.mask` files to eliminate redundant Stage-1 work.
* **`rTileJoin`** — Recombines partitioned Stage-2 tiles into a seamless global grid.
* **`rPointCloud1`** — Specialized Stage-1 variant exporting raw projected radar gate coordinates as a point cloud.

> See **[Fusion Processing](Fusion)** for full pipeline details and **[Migrating `w2merger` to `rFusionAlgs`](Migrating-w2merger-to-rFusionAlgs)** for Stage-3 migration instructions.

---

## 2. 3D Volume Algorithms (`programs/volume/`)

Every 3D volume algorithm inherits from `rapio::VolumeAlgorithm` and compiles as **both**:
1. A **dynamically loadable plugin** (`librapioalg<Name>.so`) executed in-memory by `rFusionAlgs` in a single multi-threaded `ColumnsDown` pass.
2. A **standalone CLI binary** (`r3D*`) for offline archive replays, debugging, or appending to an existing pipeline without modifying `rFusionAlgs`.

| Standalone Binary | Plugin Library | `program="..."` | Legacy `w2merger` Equivalent | Primary Output Products |
|---|---|---|---|---|
| `r3DVil` | `librapioalgVIL.so` | `VIL` | `vol_VIL` | `VIL`, `VIL_Density`, `VII`, `MaxGustEstimate` |
| `r3DHDA` | `librapioalgHDA.so` | `HDA` | `vol_HDA` | `SHI`, `POSH`, `MESH` (plus `*_tilted` when `tilt=true`) |
| `r3DColumnStats` | `librapioalgColumnStats.so` | `ColumnStats` | `vol_VerticalMaximum`, `Minimum`, `AbsMax`, `Average`, `Depth`, `LowHtRefl` (and retired `rMaxAGL`) | `<Type>Composite`, `CompositeMin`, `CompositeAbsMax`, `Average`, `Depth`, `LowHtRefl`; or `MaxAGL`, `MinAGL`, `AbsMaxAGL`, `AvgAGL`, `DepthAGL`, `LowHtAGL` when `--topaglkm > 0` |
| `r3DLayerAverage` | `librapioalgLayerAverage.so` | `LayerAverage` | `vol_LayerAverage` | Isotherms (`Reflectivity_0C`, `-10C`, `-20C`), `LayerAverageReflectivity_*`, `ReflectivityAtLowestAltitude`, `CompositeReflectivity`, `H50_Above_0C`, `EchoTop_*`, `SimpleCloudTop` |
| `r3DSCIT` | `librapioalgSCIT.so` | `SCIT` | `vol_SCIT` | `Scit2D` (`DataTable` of 2D/3D storm cell features) |

> See **[Migrating `w2merger` to `rFusionAlgs`](Migrating-w2merger-to-rFusionAlgs)** for complete CLI flags, XML configuration examples, and NSE/terrain handling.

---

## 3. Polar Radar Algorithms (`programs/polar/`)

Polar algorithms operate directly in native radar spherical coordinates `(Azimuth, Range, Elevation)` on `RadialSet` sweeps. Most inherit from `rapio::PolarAlgorithm`, which manages virtual `ElevationVolume` assembly, `RadialSetIterator` traversal, and `RadialSetPointerCache` direct-pointer access.

### Core Polar Algorithms
* **`rEchoTop`** — Computes maximum MSL altitude exceeding a reflectivity threshold (default `18 dBZ`). Supports linear tilt interpolation, Vertical Column Coverage (VCC), and traditional top-gate methods.
* **`rLLSDPolar`** — Computes Linear Least Squares Derivatives of polar velocity fields, outputting `AzShear`, `DivShear`, `TotalShear`, and a percentile-filtered `Median` velocity with radial spike removal and adaptive kernels.
* **`rPolarVMax`** — Computes the Vertical Maximum Intensity across all elevation tilts for each `(Azimuth, Range)` bin, outputting a 2D composite `RadialSet`.
* **`rPolarVIL`** — Computes Vertically Integrated Liquid (VIL) directly from polar tilts and projects onto a CONUS-aligned `LatLonGrid` subgrid.

### Dual-Pol Preprocessing, QC & Object Identification
* **`rPreProAI`** — Dual-pol preprocessor computing horizontal attenuation-corrected `PreProReflectivity` and `PreProZdr`, 3×3 median-filtered `PreProRhoHV`, circular Depolarization Ratio (`DR`), and triple-median Specific Differential Phase (`Kdp`).
* **`rPreProQC`** — Dual-pol quality control suite combining Depolarization Ratio (`computeDRmask`), Long-Term Average Reflectivity clutter (`computeLTARmask`), $\Phi_{DP}$ standard deviation (`computeStdPhiDPmask`), Correlation Coefficient (`computeCCmask`), and Non-Biological Feature detection (`NBFdetection`).
* **`rDRradial`** — Standalone circular Depolarization Ratio (`DR`) calculator on polar radials.
* **`rObjectID`** — Polar storm/feature object identification suite (`rRadialObjectIdentifier`) with three driver executables:
  * `rObj_SingleThresholdDriver` — Single-threshold polar object segmentation.
  * `rObj_MultiThresholdDriver` — Multi-threshold object segmentation (`-thresholds "50,40,30"`).
  * `rObj_HysDriver` — Hysteresis-based object segmentation combining thresholds and minimum cell sizes (`-thresholds "50,40,30" -sizes "10,20,40"`).

### Common `PolarAlgorithm` Options
| Flag | Description | Default |
|---|---|---|
| `-topDegs` | Maximum elevation angle to include | `1000` |
| `-bottomDegs` | Minimum elevation angle to include | `-1000` |
| `-gates` | Force a specific output gate count (`-1` = max available) | `-1` |
| `-azimuths` | Force a specific output azimuth count (`-1` = max available) | `-1` |
| `-terrain` | Terrain blockage algorithm (e.g., `lak`, `2me`) | `lak` |

---

## 4. Numerical Weather Model & Environmental Algorithms

* **`rNSE`** (`programs/nse/`) — Near-Storm Environment processor that ingests NWP model grids, converts grid-relative U/V winds to earth-relative coordinates, computes atmospheric profiles (`nsePoint`, `nseProfile`), and outputs 2D environmental `LatLonGrid` products (such as `Heightof0C`, `Heightof-10C`, `Heightof-20C`, `Heightof-40C`) consumed by `rFusionAlgs` and `3DVIL`/`3DHDA`/`3DLayerAverage`.
* **`rGrib2Reader`** (`programs/rGrib2Reader.cc`) — Reads GRIB2 model files (HRRR, RAP, RRFS) using `RAPIOConfig/misc/modelProjections.xml` and model-specific field tables (`modelRAP.xml`, `modelRAP13.xml`, `modelRRFS.xml`) and writes out NetCDF `LatLonGrid` products.

---

## 5. Visualization & Web Services

* **`rWebGUI`** (`programs/RESTserver/`, built when `RAPIO_BUILD_WEB_MODULE=ON`) — Developer-oriented HTTP/HTTPS REST API tile server and experimental ImGui/Emscripten web display for interactively inspecting RAPIO/MRMS polar and gridded products in a browser.
