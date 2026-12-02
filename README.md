# Random Pointcaster Plugin for QField

This is a QField app-wide plugin written in QML/JavaScript. Version 0.4.8
stores points from multiple sampling runs in one `Sample Points` layer, with
run metadata on each point.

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

All run-level values are shared by every point from the same operation. Use
`RunID` to group points from a run; `RunName` is a readable label rather than a
unique identifier. Point names do not include a timestamp, and the **layer**
name is always `Sample Points`.
`RunSamplingPct` describes each point's source feature and may differ between
features in the same run. Existing percentages are not changed.
Long feature names are shortened as needed to fit the `Name` and `RunName`
fields while preserving the sample number and run timestamp, respectively.
Sample numbers restart for each feature and use at least two digits. Their width
is based on the total number of points actually generated across the run:
for example, `01` for 99 points, `001` for 100, and `0001` for 1,000.
Existing point names are not changed.
Existing `RunName` values are not changed.
Existing `RunNumber`, `RunCreated`, and `Requested` fields are ignored and
may be retained when upgrading. Existing values are not removed; new points
leave these legacy fields unset. Existing GeoPackages are not altered.

The feature name is read from the first non-empty field called `Name`, `Label`
or `Title` (case-insensitive, in that order). If none exists, `Polygon <FID>`
or `Line <FID>` is used. Without a selection, the name is `Map extent`.

## Where the points go, and syncing back to QGIS Desktop

QField persists edits to existing project layers. A plugin-created layer is not automatically added to the saved .qgs/.qgz project definition. Random Pointcaster therefore writes to an existing Sample Points layer when available; otherwise it saves a persistent random_pointcaster.gpkg beside the project and reloads it when the plugin reopens the project.

1. **Project layer (recommended, syncs).** If the project contains a point
   layer named exactly `Sample Points`, the plugin adds the points directly to
   it. 
2. **Project-folder file (does not automatically sync).** If there is no such
   layer, the plugin creates `random_pointcaster.gpkg` alongside the current
   project file and appends to it on later runs. It adds the file as
   `Sample Points` for the current session and reloads it when the project is
   reopened while the plugin is enabled. An open, saved project and a writable
   project folder are required; the plugin does not fall back to the app
   directory. The local fallback warning appears each time until you select
   **I understand** and press **OK**. This choice is saved in QField's settings
   on the device and applies across projects.

The project-folder file uses the CRS of the first sampled target when it is
created. Later points are reprojected to the existing layer's CRS when needed.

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
