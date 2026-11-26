# Fusion Processing Algorithms

The **Fusion** suite (`programs/fusion/`) is RAPIO's tiered, multi-radar multi-sensor (MRMS) processing system that transforms raw polar radar sweeps into high-resolution, composited 3D Cartesian grids and derived severe-weather products. Unlike legacy monolithic `w2merger`, Fusion distributes processing across three decoupled stages to manage memory, I/O, and multi-core scaling efficiently.

```mermaid
flowchart LR
    Radars["Polar Radars<br/>(RadialSet Sweeps)"] --> F1["Stage 1: rFusion1<br/>(Local Cartesian Subgrid +<br/>Terrain Blockage + RLE Sparse)"]
    Roster["rFusionRoster<br/>(N-Nearest .mask Files)"] -.-> F1
    F1 --> F2["Stage 2: rFusion2<br/>(FusionDatabase +<br/>Merger Strategies + Partitioning)"]
    F2 --> TJ["rTileJoin<br/>(Optional Tile Reassembly)"]
    TJ --> F3["Stage 3: rFusionAlgs<br/>(Loop-Fused 3D Volume Plugins:<br/>VIL, HDA, ColumnStats, LayerAverage, SCIT)"]
    NSE["2D NSE Grids<br/>(Heightof0C, -10C, -20C, -40C)"] --> F3
    DEM["Terrain DEM<br/>(Cached NetCDF)"] -.-> F3
```

---

## Pipeline Architecture

### Stage 1: Single-Radar Focus (`rFusion1`)
The workhorse of the pipeline. Each `rFusion1` instance ingests native polar `RadialSet` sweeps from a single radar and projects them onto a local Cartesian subgrid:
* **Coordinate Transformation**: Projects `(Lat, Lon, Ht)` to `(Az, Ran, Elev)` using a 4/3 Earth's radius beam-propagation model with cached sine/cosine lookups.
* **Terrain Awareness**: Integrates with `PluginTerrainBlockage` to mask gates occluded by topography.
* **Sparse Intermediate Output**: Exports only valid observations with RLE-compressed missing masks (`FusionBinaryTable` `.raw` or `Stage2Ingest` NetCDF) to minimize disk and network traffic.
* **Subgridding & Masking**: Automatically clips output to the radar's effective range and optionally reads `.mask` files from `rFusionRoster` to skip voxels where the radar is not among the N-nearest contributors.

### Stage 2: Multi-Radar Merger (`rFusion2`)
Consolidates the sparse Stage-1 intermediate outputs from all participating radars into finalized 3D `LatLonHeightGrid` volumes:
* **Time Synchronization**: Uses `FusionDatabase` to synchronize observations across radars within configurable time windows.
* **Composition**: Combines overlapping radar observations per voxel using a pluggable `MergerStrategy`.
* **Parallel Partitioning**: Pairs with `PluginPartition` to divide CONUS-scale 3D domains into independent geographic tiles processed in parallel.

### Stage 3: Derived Volume Products (`rFusionAlgs`)
The modular post-merge orchestrator that replaces legacy `w2merger` volume algorithms:
* **Loop Fusion (`MultiHeightGridCallback`)**: Spatially threads rows across `GridChunkTask` workers and runs all loaded `VolumeAlgorithm` plugins (`librapioalg<Name>.so`) in a **single** top-down `ColumnsDown` pass over the 3D cube.
* **Shared Environmental & Terrain Context**: Intercepts incoming 2D `LatLonGrid` NSE fields into a single shared 60-minute `DataTypeGroup` (`myNSEGroup`) injected into all child plugins, and statically caches the `--terrain` DEM once across all plugins.
* **Available Plugins**: `VIL`, `HDA`, `ColumnStats`, `LayerAverage`, and `SCIT` (each also ships as a standalone `r3D*` CLI binary).
* **Unified Configuration**: Configured via `fusionalgs.xml` (`<w2algxml>`), with automatic migration support for legacy `w2merger.xml` files.

> For a complete Stage-3 configuration guide and legacy `w2merger` mapping, see **[Migrating `w2merger` to `rFusionAlgs`](Migrating-w2merger-to-rFusionAlgs)**.

---

## Stage-1 Value Resolvers

Value resolvers define how polar radar gates are interpolated into Cartesian voxel coordinates during Stage 1:

| Resolver | Source File | Description |
|---|---|---|
| `LakResolver1` | `rLakResolver1.cc` | Primary resolver for standard reflectivity/moment variables. Uses an S-shaped vertical interpolation curve ported from legacy `w2merger`. |
| `Lak2DResolver` | `rLak2DResolver.cc` | 2D variant of the Lak resolver for single-level/surface products. |
| `LakRadialSmoother` | `rLakRadialSmoother.cc` | Applies radial smoothing prior to/during projection. |
| `RobertLinear1Resolver` | `rRobertLinear1Resolver.cc` | Lightweight proof-of-concept resolver performing linear interpolation between adjacent radar tilts. |
| `VelResolver` | `rVelResolver.cc` | Specialized gatherer that exports raw velocity observations into a custom binary table for external offline analysis. |
| `WindResolver` | `rWindResolver.cc` | Experimental multi-Doppler weighted least-squares (WLS) resolver gathering geometric and radial velocity components for 3D wind synthesis. |

---

## Stage-2 Merger Strategies

Merger strategies (`rMergerStrategy.cc`) dictate how overlapping spatial observations from multiple radars are combined into each finalized 3D voxel:

* **`WeightedAverageStrategy`**: Computes a distance/beam-weighted average of all overlapping observations at a voxel.
* **`MaximumValueStrategy`**: Assigns the highest observed value among overlapping radars to the voxel.
* **`WindSynthesisStrategy`**: Consolidates the geometric and velocity components collected by `WindResolver` into finalized U and V wind vectors.

---

## Supporting Fusion Utilities

* **`rFusionRoster`**: Monitors radar network coverage and health, calculating the N-nearest contributing radars for every spatial grid point and generating `.mask` files consumed by `rFusion1` to eliminate redundant computation.
* **`rTileJoin`**: Recombines tiled outputs from a partitioned `rFusion2` run back into a single seamless `LatLonGrid` or `LatLonHeightGrid`.
* **`rPointCloud1`**: Modified Stage-1 executable (`rPointCloud.cc`) that exports raw projected radar gate coordinates and values as a point cloud rather than a binned 3D grid.

---

## Related Pages
* **[Migrating `w2merger` to `rFusionAlgs`](Migrating-w2merger-to-rFusionAlgs)** — Full Stage-3 plugin reference, `fusionalgs.xml` template, and retired `rMaxAGL` → `r3DColumnStats` migration.
* **[Algorithms](Algorithms)** — Overview of all Fusion, Volume, Polar, and NSE algorithms.
* **[Sparse Data FAQ](Sparse)** — How RLE sparsification reduces I/O across RAPIO grids.
