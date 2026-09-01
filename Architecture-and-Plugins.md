# Architecture & Plugins

RAPIO is structured into modular components to decouple algorithm logic from data ingestion and output mechanisms.

## Watchers and Indexes
RAPIO monitors incoming data through various `WatcherType` implementations in the event loop:
* **FAMWatcher:** Uses Linux inotify to monitor directories for new files without continuous polling.
* **DirWatcher:** Utilizes standard time-based IO polling for directory updates.
* **WebIndexWatcher:** Polls a remote web server for new metadata records.
* **EXEWatcher & RedisWatcher:** Monitors external executables and Redis channels for real-time data streams.

## Plugins
The `base/plugin` directory contains modules that integrate directly into the `RAPIOProgram` lifecycle to handle automated tasks:
* **PluginIngestor:** Manages connections to multiple data sources via configured index protocols.
* **PluginNotifier:** Triggers downstream notifications via `.fml` files, external executables, or AWS when new products are generated.
* **PluginHeartbeat:** Provides cron-formatted synchronization and timing pulses to keep algorithms running on strict schedules.

## Data Types
Spatial and grid data types are managed via dedicated factory modules:
* **Internal Grids:** `LatLonGrid`, `TimeHeightGrid`, `LatLonHeightGrid`, and `RadialSet`.
* **External Formats:** Modules for GDAL, GRIB2, HDF5, NetCDF, and generic Text outputs are loaded dynamically.
