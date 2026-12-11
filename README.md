# Bolivia Test Set (Santa Cruz)

Independent bi-temporal Landsat test set over Santa Cruz, Bolivia, for deforestation segmentation.

## Data

| Item | Value |
|---|---|
| Area | Santa Cruz, Bolivia, mostly Chiquitano dry forest with some tiles in the Chaco [1]. Bounding box 62.5°W–59.9°W, 18.9°S–15.5°S (WGS 84, EPSG:4326) |
| Imagery | Landsat-8/9 Collection 2 Level-2 surface reflectance [2], via Google Earth Engine [3] |
| Dates | T1: June–July 2021, T2: June–July 2022 |
| Scenes | Single scene per date (no mosaicking): for each tile, the pair from the same WRS-2 path with the fewest cloud pixels, according to the `QA_PIXEL` band |
| Format | 25 tiles of 640 × 640 pixels (30 m), 8-bit RGB, after applying the Collection 2 scale factors |

## Dataset structure

```
bolivia_test_set/
├── bol_<x>_<y>/
│   ├── pair2/
│   │   ├── img1.png      # T1 image
│   │   └── img2.png      # T2 image
│   └── cm/
│       └── cm_gt.png     # label (255 = deforestation, 0 = negative)
└── test.txt              # comma-separated list of tile names
```

Each tile folder is named `bol_<x>_<y>`, where `<x>` and `<y>` are the UTM coordinates (EPSG:32720, in metres) of its lower-left corner.

## Labels

Deforestation labels (value 255) were derived from Global Forest Change tree cover loss, version 1.12, years 2021–2022 [4], keeping only losses that:

1. were not caused by fire, according to the forest loss due to fire map [5].
2. correspond to conversion from forest to anthropic use in MapBiomas Bolivia [6].
3. occurred between T1 and T2 (NDVI decrease of at least 0.15 between the two dates).

All other pixels are negatives (value 0), including loss pixels failing any criterion and areas already deforested at T1. The 25 tiles were selected by their number of deforestation pixels, to ensure sufficient positive samples.

## License

This dataset is released under the Creative Commons Attribution 4.0 International License (CC BY 4.0).

## References

[1] E. Dinerstein et al., "An ecoregion-based approach to protecting half the terrestrial realm," *BioScience*, vol. 67, no. 6, pp. 534–545, 2017.

[2] EROS Center, "Landsat 8-9 OLI/TIRS Level-2, Collection 2," U.S. Geological Survey, 2020, doi: 10.5066/P9OGBGM6.

[3] N. Gorelick et al., "Google Earth Engine: Planetary-scale geospatial analysis for everyone," *Remote Sensing of Environment*, vol. 202, pp. 18–27, 2017.

[4] M. C. Hansen et al., "High-resolution global maps of 21st-century forest cover change," *Science*, vol. 342, no. 6160, pp. 850–853, 2013.

[5] A. Tyukavina et al., "Global trends of forest loss due to fire from 2001 to 2019," *Frontiers in Remote Sensing*, vol. 3, 2022, doi: 10.3389/frsen.2022.825190. Data updated to 2025, available at https://glad.umd.edu/dataset/Fire_GFL

[6] MapBiomas Bolivia Project, Collection 3 (version 2) of the Annual Series of Land Cover and Use Maps of Bolivia, acquired on December 8, 2026 through https://bolivia.mapbiomas.org
