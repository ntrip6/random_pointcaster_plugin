# Random Pointcaster Plugin for QField

This is a QField app-wide plugin written in QML/JavaScript.

## Install
In QField **Settings > Plugins > Install plugin from URL** (using a URL to the ZIP)
https://github.com/ntrip6/random_pointcaster_plugin/raw/refs/heads/main/random_pointcaster_plugin-1.0.zip

Look for the Random Pointcaster button.

## Use

Install in QField, zoom to study area, and tap the Random Pointcaster plugin toolbar button. The dialog lists the selected features with their size (m² for polygons, m for lines) and asks how many points to create **in each** feature.
To generate points inside polygons or along lines begin by selecting one or more polygons or lines (open the feature form, or multi-select features in the identify list), then click the toolbar button.

- Polygons: points are sampled randomly inside each polygon. Overlapping polygons are sampled independently.
- Lines: points are placed at random distances along each line.
- Curved geometries are not supported. 
- Nothing selected: points are sampled inside the visible map extent. No sampling rate is reported; density mode is not available.
- **Number or density:** choose a fixed number of points per feature, or a density (points per 1,000 m² for polygons, per 100 m for lines). For a positive density and known feature size, the requested count is `max(1, round(size / unit × density))`, where `unit` is 1,000 m² or 100 m.
- **Minimum distance (m):** optional. Points generated in the same run are checked against earlier points from that run in the same CRS, including points from other selected features. 

For map-extent sampling in a geographic CRS, minimum distance is disabled and
recorded as 0.

How to select multiple lines or polygons in QField: multi-selection mode is available by long-pressing on a layer name or an attribute form. 
Polygons and lines should be in a projected CRS with meter units (not degrees).
Use the same CRS for all selected features if the minimum distance must apply
between them.

## Output attributes

| Field | Type | Content |
|-------|------|---------|
| `RunID` | Text (36) | UTC start timestamp and random suffix, shared by all points in a run (e.g. `20261108T143200Z-ab12`) |
| `RunName` | Text (50) | `<feature name> - <YYYY-MM-DD HH:mm>` in the device's local time zone, or `Multiple features - <YYYY-MM-DD HH:mm>` |
| `Name` | Text (100) | `<feature name> Sample <zero-padded n>` |
| `InFeature` | Integer (64 bit) | Source feature ID (empty for map extent) |
| `Created` | Date/time | Creation time of the point |
| `RunSamplingPct` | Decimal | Percent of the source feature sampled, assuming 1 m² (polygons) or 1 m (lines) per point: generated points ÷ area or length × 100, truncated to five significant digits; empty for map extent or unknown size |
| `Generated` | Integer (64 bit) | Total points generated across all features in the run |
| `MinDistance` | Decimal | Minimum-distance setting in metres |
| `Mode` | Text (10) | `count` or `density` |


## Where the points go, and syncing back to QGIS Desktop
Random Pointcaster writes to an existing Sample Points layer when available; otherwise it saves a persistent random_pointcaster.gpkg beside the project and reloads it when the plugin reopens the project.

1. **Project layer.** If the project contains a point layer named exactly `Sample Points` with fields 
   as described above the plugin adds the points directly to it. 
2. **Project-folder file (does not automatically sync).** If there is no such
   layer, the plugin creates `random_pointcaster.gpkg` alongside the current
   project file and appends to it on later runs.
   
### Exporting project-folder points

QField's **Compress project and send to...** action archives the project folder,
including `random_pointcaster.gpkg`. Check the resulting ZIP before removing
the device copy. 

### Set up in QGIS Desktop
1. Create a GeoPackage in the project folder, e.g. `sample_points.gpkg`
   (**Layer > Create Layer > New GeoPackage Layer**).
2. Table/layer name `Sample Points`, geometry type **Point**, CRS EPSG:4326
   (other CRSs are reprojected).
3. Add the fields in the **Output attributes** table above (names are
   case-sensitive). Leave them nullable.
4. Add the layer to the project, name it `Sample Points`, and make sure it is
   editable (do not set it read-only).
5. Package for QField with QFieldSync or push to QFieldCloud as usual. Set the
   layer to be available for editing/offline editing as you do for other
   data layers.
6. After fieldwork, synchronise as usual; the sample points appear in the
   `Sample Points` layer on Desktop.
