# Architecture & Plugins

RAPIO is structured into modular components to decouple algorithm logic from data ingestion and output mechanisms.

## Watchers and Indexes
RAPIO monitors incoming data through various `WatcherType` implementations in the event loop:
* **FAMWatcher:** Uses Linux inotify to monitor directories for new files without continuous polling.
* **DirWatcher:** Utilizes standard time-based IO polling for directory updates.
* **WebIndexWatcher:** Polls a remote web server for new metadata records.
* **EXEWatcher** Monitors external executables for real-time data streams.
* **RedisWatcher** Monitors Redis channels for real-time data streams.

## Command Line Plugins
The `base/plugin` directory contains modules that integrate directly into the `RAPIOProgram` lifecycle to handle automated tasks:
* **PluginIngestor:** Manages connections to multiple data sources via configured index protocols.
* **PluginNotifier:** Triggers downstream notifications via `.fml` files, external executables, or AWS when new products are generated.
* **PluginHeartbeat:** Provides cron-formatted synchronization and timing pulses to keep algorithms running on strict schedules.

## IO Modules
RAPIO manages incoming and outgoing data formats through optionally compiled dynamic libraries:
* **IONetcdf:** Reads and writes general non-grouped NetCDF files as well as NSSL-formatted NetCDF files.
* **IOHMRG:** Reads and writes NSSL HMET MRMS binary files, utilizing division scaling to store floats into two bytes for speed and memory reduction.
* **IOTEXT:** Outputs NSSL format data to text formats, functioning similarly to the NetCDF `ncdump` tool for basic data dumping.
* **IOWgrib:** Reads GRIB2 format files that utilizes the `wgrib2` library and NCEPLIBS-g2c for catalog matching and projection.
* **IOImage:** Generates PNGs and other image formats for single-shot files or REST webserver tiles using GraphicsMagick or ImageMagick.
* **IOPython:** Facilitates sending multiple arrays and attributes to Python for filtering, processing, or data generation.
* **IORaw:** Reads and writes the specialized MRMS `.raw` binary format used between stage 1 and stage 2 mergers.
* **IOGDAL:** Writes geospatial formats such as geoTIFFs using the Geospatial Data Abstraction Library (GDAL).
* **IOHDF5:** Handles reading and parsing of HDF5 groups, datasets, attributes, and ODIM product information.

## Data Types
Spatial and grid data types are managed via dedicated factory modules:
* **Internal Grids:** `LatLonGrid`, `TimeHeightGrid`, `LatLonHeightGrid`, and `RadialSet`.
* **External Formats:** Modules for GDAL, GRIB2, HDF5, NetCDF, and generic Text outputs are loaded dynamically.
