# Visualizing swissBATHY3D Data

swissBATHY3D is a highly accurate digital terrain model of Swiss lakes. It consists of bathymetric data describing the topography of Swiss lakebeds.

The [online renderer](https://map.geo.admin.ch/#/map?lang=de&center=2626925,1215375&z=2&topic=ech&layers=ch.swisstopo.swissbathy3d-reliefschattierung&bgLayer=ch.swisstopo.pixelkarte-grau) is not optimal for diving purposes as you cannot simply click a point of interest to determine the specific depth (or at least altitude) for the bathymetric  data. Furthermore, the default rendering style is not optimal for finding wrecks or other anomalies.

## Goal

**Identify Anomalies**: Spot lakebed anomalies easily by displaying height changes in grayscale.

<img width="2175" height="1246" alt="zurich_detailed" src="https://github.com/user-attachments/assets/ee70b935-d208-4972-8d04-0431d8b9e7cd" />



**Real-time Depth**: Display the lake depth at the mouse pointer's location on the sidebar.

<img width="1704" height="718" alt="Screenshot_2" src="https://github.com/user-attachments/assets/9a650106-65b9-47a1-afc5-0c3f7e9b4ae1" />

## Instructions

These instructions were created for QGIS 4.0.1 for Windows; steps may vary slightly on other versions or operating systems.

### Downloads & Preparation

- Download the data from [swisstopo](https://www.swisstopo.admin.ch/en/height-model-swissbathy3d):
  - Use selection mode `Selection by Click` and select your desired lake.
  - Select `XYZ (ZIP)` as the file format.
  - Click `Search`, then `Download` the dataset.
  - Unzip the downloaded data.

- Prepare QGIS to render the data:
  - [Download QGIS](https://qgis.org/download/).
  - Set the language to English (`Settings` -> `Options` -> `General` -> `Override System Locale` -> Set `User interface translation` to `American English`.
  - Install the Value Tool via `Plugins` -> `Manage and Install Plugins` -> search for `value tool` -> `Install Plugin`. 
  - Create a new project.

### Importing the data

- Select `Raster` -> `Miscellaneous` -> `Build Virtual Raster...`.
- Click `...` and then select the unzipped xyz data with `Add Directory...`.
- Click on the blue back arrow next to `Input Layers`.
- Set the `Override projection for the output file [optional]` to `EPSG:2056 - CH1903+ / LV95`.
- Instead of saving to a temporary file, select `Save to File...` under `Virtual` (`...`) and choose a file to store the transformed xyz data.
- Click `Run` and then `Close` once it finished.

### Normalizing the data

The raw data uses height above sea level (elevation) for the Z coordinate. To convert this into depth (where the surface is 0m), you must subtract the lake's specific elevation (e.g., 406m for Lake Zurich).

- Open `Raster` -> `Raster Calculator...`.
- Select your layer from `Raster Bands`.
- Go to the `Raster Calculator Expression` and subtract your lake's height above sea level. You should get an expression like `"zurich@1" - 413`.
- Select an ouput file (`...`) under `Output layer`. Give your layer a reasonable name, e.g. `Depth`.
- Then click `OK` and wait until the calculation finished.

The value tool plugin that you installed before should be on the left side.
- Go to `Options` -> `Show layers` and select `Selected layers`.
- Click on the checkbox next to your normalized data layer and enable it.
- Go back to `Table` in the value tool.
- The depth data at your mouse cursor is now displayed in this window.

### Highlighting anomalies

- Go to `Type to locate (Ctrl + K)` at the bottom left and type `a slope` and then select `Slope`.
- Adjust the `Z factor`. `2.0` is a reasonable default.
- Scroll down and select `...` -> `Save to File...` under `Slope` to store the result in a local file.
- Click `Run` and then `Close`.
- Make sure other layers are disabled or this layer is above the other layers in `Layers`.

Tip: You can also try other tools such as `Hillshade` or combine different layer types using Blending Modes (e.g., Multiply) to make structures stand out.

### Caveats
- **Redaction**: Some data has been heavily redacted in official swisstopo datasets to protect sensitive sites.
- **Data Variation**: The quality and resolution of the data vary significantly depending on the lake.
