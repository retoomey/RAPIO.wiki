# Configuration Guide (`RAPIOConfig/`)

RAPIO centralizes runtime settings, IO module mappings, colormap definitions, radar metadata, model projections, and unit tables inside the `RAPIOConfig/` directory.

---

## 1. Environment Variables

Point RAPIO to your configuration directory using either (or both) environment variables:

```bash
export RAPIO_CONFIG_LOCATION=/path/to/RAPIO/RAPIOConfig
# Optional: legacy WDSS-II compatibility fallback
export W2_CONFIG_LOCATION=/path/to/W2Config
```

The layout intentionally mirrors `W2Config` where practical so teams running both WDSS-II and RAPIO can share directories and transition smoothly.

---

## 2. Global Settings (`rapiosettings.xml`)

`RAPIOConfig/rapiosettings.xml` is loaded once at startup and controls logging, global sparse compression, file-extension mapping, and per-IO-module output options.

### Logging (`<logging>`)
```xml
<logging use="cout"
         flush="900"
         color="true"
         helpcolor="true"
         pattern="%TIMEC%%ECOLOR% %LEVEL%:%OFF% %MESSAGE%" />
```

* **`use`**: Logging backend — `"cout"` (recommended, direct `std::cout`) or `"boost"`.
* **`flush`**: Milliseconds between hard log flushes (larger values improve throughput).
* **`color` / `helpcolor`**: Toggle ANSI colors for log lines and `--help` output (set `color="false"` if piping to log aggregators that strip or break on ANSI escapes).
* **`pattern` Tokens**:
  * Timestamps: `%TIME%` (UTC), `%TIMEMS%` (UTC + ms), `%TIMEC%` (clock + ms)
  * Metadata: `%LEVEL%`, `%MESSAGE%`, `%THREADID%`, `%FILE%`, `%LINE%`, `%FUNCTION%`
  * Colors: `%ECOLOR%` (green info / cyan debug / red error), `%RED%`, `%GREEN%`, `%BLUE%`, `%YELLOW%`, `%OFF%`

> **Recommended Operational Pattern (MRMS `w2algrun`):**
> `pattern="%TIMEC%%LEVEL%:%FILE%:%LINE%: %MESSAGE%"`
>
> **Recommended Developer Pattern:**
> `pattern="%GREEN%[%TIMEMS%]%ECOLOR% %LEVEL%:%YELLOW%%FILE%:%GREEN%%LINE%:%OFF% %MESSAGE%"`

### Data Types & Sparse Compression (`<datatype>`)
```xml
<datatype subdirs="true">
    <sparse mode="guess" threshold="0.75" />
    ...
</datatype>
```
* **`subdirs="true"`**: Organizes written products into standard subdirectories (e.g., `<Product>/<SubType>/<Timestamp>.nc.gz`).
* **`<sparse>`**: Sets global sparse compression mode (`none`, `guess`, `hard`, `force`) and ratio threshold. See **[Sparse Data FAQ](Sparse)**.

### IO Module Configuration (`<io>`)
Each `<io>` block maps builder aliases (`names="..."`) to a shared library (`module="librapio*.so"`) and one or more `<output>` configurations (allowing a single write to emit multiple formats, e.g., both PNG and JPEG):

```xml
<!-- NetCDF: ncflags=256 (NC_CLASSIC_MODEL) or 4096 (NC_NETCDF4), deflate_level=0..9 -->
<io names="netcdf netcdf3" module="librapionetcdf.so">
    <output ncflags="256" deflate_level="0" compression="gz" />
</io>

<!-- GraphicsMagick / ImageMagick: mode="full" or mode="degrees" -->
<io names="image" module="librapioimage.so">
    <output mode="full" suffix="png" />
</io>

<!-- GDAL raster output -->
<io names="gdal" module="librapiogdal.so">
    <output driver="GTiff" suffix="tif" cols="1000" rows="1000" degrees="10" />
</io>

<!-- YAML / JSON / GeoJSON -->
<io names="yaml json geojson" module="librapioyaml.so">
    <output indent="true" />
</io>
```

---

## 3. Algorithm XML Configurations (`-iconfig`)

RAPIO algorithms accept structured XML configuration files via `-iconfig <file.xml>` (`base/rAlgConfigFile.cc`):
* **`<w2algxml>`**: Native RAPIO format supporting top-level `<option letter="..." value="..." />` entries, nested `<w2algxml program="Name">` plugin blocks (used by `rFusionAlgs`), and embedded plugin-specific XML subtrees (such as `<layeraverage>`). Command-line flags always override XML options.
* **`<w2merger>`**: Legacy WDSS-II `w2merger.xml` files are automatically translated by `AlgConfigFile` into `rFusionAlgs` / `r3DLayerAverage` plugin configurations during migration.

See `RAPIOConfig/fusionalgs.xml` and **[Migrating `w2merger` to `rFusionAlgs`](Migrating-w2merger-to-rFusionAlgs)** for a complete production template.

---

## 4. Supporting Metadata & Reference Files

| File in `RAPIOConfig/` | Purpose |
|---|---|
| `fusionalgs.xml` | Master Stage-3 `rFusionAlgs` configuration template (`VIL`, `HDA`, `ColumnStats`, `LayerAverage`, `SCIT`). |
| `misc/directoryMapping.xml` | Path substitution rules for index file resolution across environments. |
| `misc/radarinfo.xml` | Radar site coordinates, altitudes, and metadata (loaded thread-safely via `ConfigRadarInfo`). |
| `misc/modelProjections.xml` | Output grid projection definitions for `rNSE` and `rGrib2Reader`. |
| `misc/modelRAP.xml`, `modelRAP13.xml`, `modelRRFS.xml` | GRIB2 field mappings, units, layers, and wind-rotation flags for NWP models. |
| `misc/NIDSProdInfo.xml` | Product lookup metadata for NEXRAD Level III (`IONIDS`). |
| `misc/odimProdInfo.xml` | ODIM HDF5 radar product mapping (`IOHDF5`). |
| `misc/udunits2*.xml` | UCAR UDUNITS-2 unit conversion tables. |
| `misc/webguicapabilities.xml` | Capabilities configuration for `rWebGUI` WMS/tile server. |
| `gribtab.dat` | GRIB parameter table definitions. |
| `W2_TO_MRMS_PRODUCTS.dat` | Product name mapping between legacy WDSS-II and MRMS naming conventions. |
| `misc/dataformat` | Legacy NetCDF writer settings (kept extensionless for `W2Config` compatibility). |

---

## Related Pages
* **[Sparse Data FAQ](Sparse)** — Detailed sparse mode behavior and C++ `IOConfig` overrides.
* **[Data Types & Formats](Data-Types-and-Formats)** — Complete IO module and file suffix reference.
* **[Migrating `w2merger` to `rFusionAlgs`](Migrating-w2merger-to-rFusionAlgs)** — `fusionalgs.xml` and legacy `w2merger.xml` translation.
