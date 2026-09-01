# Fusion Processing Algorithms

The Fusion algorithm is a tiered, multi-radar multi-sensor (MRMS) data processing system designed to transform raw polar radar sweeps into high-resolution, composited 3D Cartesian grids. The architecture distributes processing across three distinct stages to manage memory overhead and computation efficiently.

## Pipeline Architecture

*   **Stage 1: Single Radar Focus (`rFusion1`)**: Serving as the system's primary workhorse, this stage ingests native polar `RadialSets` and projects them onto a local Cartesian subgrid. It utilizes value resolvers for interpolation, applies terrain awareness to mask topologically blocked gates, and exports sparse data utilizing RLE-compression to minimize I/O overhead.
*   **Stage 2: Multi-Radar Merger (`rFusion2`)**: This stage consolidates the sparse intermediate outputs from all participating Stage 1 processes. Using a `FusionDatabase` to synchronize observations across time, it finalizes the 3D voxel space by applying weighted average or maximum value calculations. It pairs with a partitioning plugin to handle massive, CONUS-scale grids in parallel.
*   **Stage 3: Derived Products (`rFusionAlgs`)**: Operating as a container for downstream processing, this stage executes specialized algorithms—such as 3D Vertical Integrated Liquid (VIL), VIL Density, and Max Gust—directly on the completed 3D composite cubes.

## Resolvers and Merger Strategies

During projection and consolidation, the system delegates math operations to specific strategy classes to handle coordinate transformation and overlapping data points.

### Stage 1: Value Resolvers
Value resolvers define the interpolation method for transforming polar radar data into the Cartesian coordinate space.

*   **LakResolver1**: The primary resolver for standard variables. It utilizes an S-shaped curve for vertical interpolation, ported directly from the legacy `w2merger` application.
*   **RobertLinear1Resolver**: A simple proof-of-concept resolver that performs basic linear interpolation between radar tilts.
*   **VelResolver**: A specialized gatherer that exports raw velocity data into a custom table format for external, offline analysis.
*   **WindResolver**: An experimental multi-Doppler least squares resolver designed to extract the U and V components of the 3D wind field.

### Stage 2: Merger Strategies
Merger strategies dictate how overlapping spatial observations from multiple radars are combined into a finalized grid voxel.

*   **WeightedAverageStrategy**: Computes a weighted average of all overlapping observations for a given point.
*   **MaximumValueStrategy**: Assigns the highest observed value among overlapping radars to the voxel.
*   **WindSynthesisStrategy**: Consolidates the geometric and velocity components gathered by the `WindResolver` into final U and V wind vectors.

## System Utilities

*   **Fusion Roster (`rFusionRoster`)**: A management utility that tracks network coverage to calculate the N-Nearest contributors for any spatial point. It generates `.mask` files instructing `rFusion1` on which specific points to calculate, preventing redundant processing.
*   **Tile Join (`rTileJoin`)**: Recombines the segmented tile outputs generated during a partitioned Stage 2 run into a seamless global grid.
*   **Point Cloud (`rPointCloud`)**: A modified Stage 1 generator that exports raw, projected radar gate coordinates as a point cloud rather than a binned volumetric grid.
