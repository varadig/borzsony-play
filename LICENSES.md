# Third-party asset licences

## Ground detail textures

`res/ground/detail.png` packs four tonal patterns (downscaled to 256 px, desaturated and contrast-reduced) derived from CC0 materials by ambientCG (https://ambientcg.com, license CC0 1.0):

- channel R, grass: [Grass001](https://ambientcg.com/view?id=Grass001)
- channel G, forest litter: [Ground037](https://ambientcg.com/view?id=Ground037)
- channel B, dirt / gravel: [Ground048](https://ambientcg.com/view?id=Ground048)
- channel A, rock: [Rock030](https://ambientcg.com/view?id=Rock030)

No attribution is required by CC0; it is listed here for provenance.

## Top-down map: satellite look

`res/terrain/map/sat_*.jpg` (index `res/terrain/borzsony_sat.json`) is a median mosaic of three cloud-free Copernicus Sentinel-2 L2A true-colour (TCI, 10 m) passes of summer 2025 (scene ids in the index JSON), read from the AWS Open Data bucket `sentinel-cogs` (Element 84 Earth Search STAC) by `tools/fetch_satellite.py`, reprojected from UTM 34N into the region frame and tone-corrected.

- Licence: Copernicus Sentinel data are free, full and open (Commission Delegated Regulation (EU) No 1159/2013 and the Copernicus Sentinel data legal notice): reproduction, distribution and modification are allowed, with attribution.
- Attribution (shown in the corner of the map in satellite mode): **"Contains modified Copernicus Sentinel data 2025"**.
- Not used: EOX Sentinel-2 cloudless. Its 2016 WMTS layer is labelled CC BY 4.0, but the EOxCloudless licence page restricts redistribution ("You may not distribute EOxCloudless under your own license or allow others to re-use it independently without EOX's written permission"), and 2018+ editions are CC BY-NC-SA. Google / Bing / Esri imagery is not allowed by their terms. No Hungarian orthophoto with an open licence was found (the national ones are sold or licensed for viewing only).

## Top-down map: map look

`res/terrain/map/map_*.jpg` (index `res/terrain/borzsony_map.json`) is rendered by `tools/build_map.py` from the region bake: © OpenStreetMap contributors (ODbL 1.0, roads, paths, trails, water, buildings, land use), ESA WorldCover 2021 v200 (CC BY 4.0, land cover) and the AWS Terrain Tiles elevation already used by the terrain. The attribution is shown in the corner of the map.

## Buildings and landmark models

- `res/terrain/borzsony_buildings.json` / `.bin`: building footprints and tags from © OpenStreetMap contributors (ODbL 1.0), baked by `tools/build_buildings.py`. Walls, roofs and colours where OSM has no tags come from the rules table in `src/world/buildings/BuildingStyle.hx`.
- The building atlas (`src/world/buildings/BuildingAtlas.hx`) is painted in code at start-up: no third-party texture.
- Landmark models (`res/terrain/borzsony_landmark_models.json`): all 17 are parametric builders written for this project (`src/world/landmarks/LandmarkModels.hx`), sized from public descriptions (Wikipedia / OSM tags / the OSM footprints of the churches); no third-party model, no Google / Bing / Apple 3D data. Sizes are approximate.
