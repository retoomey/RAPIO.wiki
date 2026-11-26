# Migrating from Legacy `w2merger` Volume Algorithms to RAPIO `rFusionAlgs`

This guide explains how to run the RAPIO Stage-3 volume algorithm orchestrator (`rFusionAlgs`) and standalone 3D volume plugins as a replacement for the post-merge algorithm stage in legacy WDSS-II `w2merger` (`MRMS-WDSSII/w2algs/w2merger`).

---

## 1. Architecture Overview: `w2merger` vs. `rFusionAlgs`

| Aspect | Legacy `w2merger` | RAPIO `rFusionAlgs` |
|---|---|---|
| **Execution model** | Monolithic binary running merging + volume algorithms together (`vol_VolumeGridAlgorithm`) | Modular Stage-3 orchestrator (`rFusionAlgs`) dynamically loading `librapioalg<Name>.so` plugins |
| **3D cube traversal** | Each algorithm scans the 3D volume independently | **Loop-fused** (`MultiHeightGridCallback`): `rFusionAlgs` threads spatial rows (`GridChunkTask`) and runs all loaded plugins in a **single** top-down column pass (`ColumnsDown`) |
| **Standalone debugging** | Not possible without running `w2merger` | Every plugin also ships as a standalone CLI binary (`r3DVil`, `r3DHDA`, `r3DLayerAverage`, `r3DColumnStats`, `r3DSCIT`) |
| **NSE 2D grids** | Shared `code::NSEGrid` | Shared `DataTypeGroup` (`myNSEGroup`, 60-min purging window) managed once by `rFusionAlgs` and injected into all child plugins |
| **Terrain (DEM)** | Per-algorithm / NSE grid | Statically cached once in `VolumeAlgorithm` across all loaded plugins via `--terrain` |
| **Configuration** | `w2merger.xml` (`<w2merger>`) | Unified `fusionalgs.xml` (`<w2algxml>`) with flat `<option>` tags **and** embedded plugin XML blocks (e.g., `<layeraverage>`). Legacy `w2merger.xml` is also auto-translated during transition. |

---

## 2. Algorithm & Plugin Mapping

In `fusionalgs.xml`, `<w2algxml program="Name">` dynamically loads `librapioalg<Name>.so`.

| Legacy `w2merger` Algorithm | RAPIO Plugin (`program="..."`) | Standalone Binary | Outputs | Key Options |
|---|---|---|---|---|
| `VIL` (`vol_VIL`) | `VIL` (`librapioalgVIL.so`) | `r3DVil` | `VIL`, `VIL_Density`, `VII`, `MaxGustEstimate` | `--h263name` (`Heightof-10C`), `--def263` (`5000`), `--h233name` (`Heightof-40C`), `--def233` (`8600`) |
| `HDA` (`vol_HDA`) | `HDA` (`librapioalgHDA.so`) | `r3DHDA` | `SHI`, `POSH`, `MESH` (plus `*_tilted` when `tilt=true`) | `--h273name` (`Heightof0C`), `--def273` (`4000`), `--h253name` (`Heightof-20C`), `--def253` (`7000`), `--terrainname` (`HeightTerrain`), `--tilt` (`false`) |
| `LayerAverage` (`vol_LayerAverage`) | `LayerAverage` (`librapioalgLayerAverage.so`) | `r3DLayerAverage` | Isotherms (`at`), layer averages (`avg`), `max`, `min`, `lowestalt`, `depth`, `echotop`, `cloudtop` | Embedded `<layeraverage>` blocks in `-iconfig` (or `--config <file.xml>`) |
| `SCIT` (`vol_SCIT`) | `SCIT` (`librapioalgSCIT.so`) | `r3DSCIT` | `Scit2D` (`DataTable` of 2D/3D storm cell features) | `--minarea` (`15.0` km²) |
| `VerticalMaximum`, `VerticalMinimum`, `VerticalAbsMax`, `VerticalAverage`, `VerticalDepth`, `LowHtRefl` | `ColumnStats` (`librapioalgColumnStats.so`) | `r3DColumnStats` | Full-column composites or terrain-relative AGL slabs | `--ops max,min,absmax,avg,depth,lowht,all`, `--threshold` (`55.0`), `--bottomaglkm` (`0.0`), `--topaglkm` (`-1.0` uncapped), `--terrain` |

> **Note on `vol_Age` and `vol_BeamWidth`:** Legacy `vol_Age` and `vol_BeamWidth` depend on per-observation radar metadata during merging (`VolumeCreator::notify()`), not just the completed 3D cube, so they are not Stage-3 `rFusionAlgs` plugins.

---

## 3. Important Migration Note: Retired `rMaxAGL` → `r3DColumnStats`

The older standalone/plugin targets **`3DMaxAGL` (`rMaxAGL` / `librapioalgMaxAGL.so`)**, **`MinAGL`**, and **`AbsMaxAGL`** have been retired and consolidated into **`3DColumnStats` (`r3DColumnStats` / `librapioalgColumnStats.so`)**.

### Command-Line Equivalent
* **Old:**
  ```bash
  rMaxAGL --terrain /data/dem_highres.nc --topaglkm 4.0 ...
  ```
* **New:**
  ```bash
  r3DColumnStats --ops max --terrain /data/dem_highres.nc --topaglkm 4.0 ...
  ```

### `fusionalgs.xml` Equivalent
* **Old:**
  ```xml
  <w2algxml program="MaxAGL">
      <option letter="topaglkm" value="4.0" />
      <option letter="terrain" value="/data/dem_highres.nc" />
  </w2algxml>
  ```
* **New:**
  ```xml
  <w2algxml program="ColumnStats">
      <option letter="ops" value="max" />
      <option letter="topaglkm" value="4.0" />
      <option letter="terrain" value="/data/dem_highres.nc" />
  </w2algxml>
  ```

### Output Parity Guarantee
* **`--topaglkm` must be specified explicitly** — it defaults to `-1.0` (uncapped full-column) in `ColumnStats`, whereas retired `rMaxAGL` defaulted to `4.0`.
* When `--topaglkm > 0` and `--bottomaglkm` is `0.0` (the default), `ColumnStats` produces **bit-for-bit identical** output to `rMaxAGL`:
  * `TypeName`: `MaxAGL`
  * `SubType`: `0-4.0km`
  * `Units` & `ColorMap`: copied from the input 3D cube
  * Pixel values, `MissingData`, and `DataUnavailable`: identical
* You can also set `--bottomaglkm` (e.g., `--bottomaglkm 1.0 --topaglkm 4.0`) for elevated AGL slabs (`SubType = "1.0-4.0km"`), and apply the same AGL window to `min`, `absmax`, `avg`, `depth`, and `lowht` (producing `MinAGL`, `AbsMaxAGL`, `AvgAGL`, `DepthAGL`, `LowHtAGL`).
* When `--topaglkm <= 0` (uncapped), `ColumnStats` outputs legacy `w2merger` product names: `<TypeName>Composite`, `<TypeName>CompositeMin`, `<TypeName>CompositeAbsMax`, `<TypeName>Average`, `<TypeName>Depth`, and `LowHtRefl`.

---

## 4. Running `rFusionAlgs` (Recommended Production Setup)

Create a unified `fusionalgs.xml` (see `RAPIOConfig/fusionalgs.xml` in the repository for the checked-in master template):

```xml
<w2algxml>
    <!-- Global rFusionAlgs options (CLI flags override these) -->
    <option letter="threads" value="8" />
    <option letter="verbose" value="info" />

    <!-- 3D VIL (VIL, VIL_Density, VII, MaxGustEstimate) -->
    <w2algxml program="VIL">
        <option letter="h263name" value="Heightof-10C" />
        <option letter="def263" value="5000.0" />
        <option letter="h233name" value="Heightof-40C" />
        <option letter="def233" value="8600.0" />
    </w2algxml>

    <!-- 3D HDA (SHI, POSH, MESH) -->
    <w2algxml program="HDA">
        <option letter="h273name" value="Heightof0C" />
        <option letter="def273" value="3920.0" />
        <option letter="h253name" value="Heightof-20C" />
        <option letter="def253" value="6200.0" />
        <option letter="terrainname" value="TerrainElevation" />
        <option letter="tilt" value="false" />
    </w2algxml>

    <!-- Full-column vertical reductions (replaces VerticalMaximum/Minimum/Average/Depth/LowHtRefl) -->
    <w2algxml program="ColumnStats">
        <option letter="ops" value="max,min,absmax,avg,depth,lowht" />
        <option letter="threshold" value="55.0" />
    </w2algxml>

    <!-- Optional second ColumnStats instance for 0-4 km AGL MaxAGL -->
    <w2algxml program="ColumnStats">
        <option letter="ops" value="max" />
        <option letter="bottomaglkm" value="0.0" />
        <option letter="topaglkm" value="4.0" />
        <option letter="terrain" value="/data/dem_highres.nc" />
    </w2algxml>

    <!-- 3D LayerAverage / Isotherms / EchoTops (embedded <layeraverage> blocks) -->
    <w2algxml program="LayerAverage">
        <layeraverage nameof3dgrid="*refl*" unit="dBZ" colormap="Reflectivity">
            <product name="Reflectivity_-20C" operation="at">
                <height product="Heightof-20C" default="6200" />
            </product>
            <product name="Reflectivity_-10C" operation="at">
                <height product="Heightof-10C" default="5000" />
            </product>
            <product name="Reflectivity_0C" operation="at">
                <height product="Heightof0C" default="3920" />
            </product>
            <product name="LayerAverageReflectivity_-20_0" operation="avg">
                <height product="Heightof0C" default="3920" />
                <height product="Heightof-20C" default="6200" />
            </product>
            <product name="ReflectivityAtLowestAltitude" operation="lowestalt" outputheight="HeightReflectivityAtLowestAltitude">
                <height product="NoSuchProduct" default="-0.5" />
                <height product="NoSuchProduct" default="25000" />
            </product>
            <product name="CompositeReflectivity" operation="max" outputheight="HeightCompositeReflectivity">
                <height product="NoSuchProduct" default="-0.5" />
                <height product="NoSuchProduct" default="50000.5" />
            </product>
        </layeraverage>

        <layeraverage nameof3dgrid="*refl*" unit="km" colormap="H50_Above_H273">
            <product name="H50_Above_0C" operation="depth" threshold="50">
                <height product="Heightof0C" default="3920" />
            </product>
        </layeraverage>

        <layeraverage nameof3dgrid="*refl*" unit="km" colormap="EchoTop">
            <product name="EchoTop_18" operation="echotop" threshold="18" />
            <product name="EchoTop_30" operation="echotop" threshold="30" />
            <product name="EchoTop_50" operation="echotop" threshold="50" />
            <product name="SimpleCloudTop" operation="cloudtop" />
        </layeraverage>
    </w2algxml>

    <!-- 3D SCIT (Scit2D DataTable) -->
    <w2algxml program="SCIT">
        <option letter="minarea" value="15.0" />
    </w2algxml>
</w2algxml>
```

Run `rFusionAlgs` with standard RAPIO input/output options plus `-iconfig`:

```bash
rFusionAlgs -iconfig /path/to/fusionalgs.xml -i <input_index_or_stream> -o <output_dir>
```

### Feeding NSE Grids
Subscribe `rFusionAlgs` to both the 3D cubes (`LatLonHeightGrid`, e.g., `MergedReflectivityQC`) and the 2D NSE grids (`LatLonGrid`, e.g., `Heightof0C`, `Heightof-10C`, `Heightof-20C`, `Heightof-40C`). `rFusionAlgs` intercepts incoming 2D `LatLonGrid` products into a single shared NSE `DataTypeGroup` (60-minute expiration) used by `VIL`, `HDA`, and `LayerAverage`. If an NSE grid has not arrived or has expired, each plugin falls back to its configured `default` height in meters.

---

## 5. Running Standalone Plugins (Testing & Archive Replays)

Any Stage-3 plugin can be executed standalone without `rFusionAlgs` using the exact same `<w2algxml>` format (or CLI flags):

```bash
# Standalone LayerAverage with a single-algorithm XML containing <option> + <layeraverage>
r3DLayerAverage -iconfig /path/to/layeraverage.xml -i <archive_index> -o <output_dir>

# Standalone LayerAverage using a legacy w2merger.xml directly
r3DLayerAverage -iconfig /path/to/w2merger.xml -i <archive_index> -o <output_dir>

# Standalone ColumnStats (0-4 km AGL max + avg)
r3DColumnStats --ops max,avg --topaglkm 4.0 --terrain /data/dem_highres.nc -i <archive_index> -o <output_dir>

# Standalone VIL / HDA / SCIT
r3DVil -i <archive_index> -o <output_dir>
r3DHDA --h273name Heightof0C --def273 3920 -i <archive_index> -o <output_dir>
r3DSCIT --minarea 15.0 -i <archive_index> -o <output_dir>
```

> **Startup Guard:** If `r3DLayerAverage` is started without any `<layeraverage>` blocks (neither in `-iconfig` nor via `--config`), it exits immediately with a startup error rather than silently producing no products.

---

## 6. Transitioning Existing `w2merger.xml` Files

During migration, `rFusionAlgs` accepts a legacy `<w2merger>` XML file directly via `-iconfig`:

```bash
rFusionAlgs -iconfig /path/to/w2merger.xml -i <input> -o <output>
```

When the root element is `<w2merger>`, `AlgConfigFile` (`base/rAlgConfigFile.cc`) automatically translates:
* `<layeraverage>` blocks → `LayerAverage` (`librapioalgLayerAverage.so`)
* `<hda>` (`height273`, `height253`, `heightTerrain`) → `HDA` (`librapioalgHDA.so`)
* `<hda>` (`height263`, `height233`) → `VIL` (`librapioalgVIL.so`)
* `<heightlevels>` and `<partitions>` → ignored (handled upstream by RAPIO Fusion Stages 1 & 2)

For production deployments, migrating to `fusionalgs.xml` (`<w2algxml>`) is strongly recommended so operators have explicit control over loaded plugins, thread counts, terrain DEM paths, and `ColumnStats` / `SCIT` parameters.

---

## Related Pages
* **[Fusion Processing](Fusion)** — Full 3-stage Fusion architecture (`rFusion1`, `rFusion2`, `rFusionAlgs`).
* **[Algorithms](Algorithms)** — Complete catalog of RAPIO algorithms.
* **[Configuration Guide](Configuration-Guide)** — `RAPIOConfig/` reference.
