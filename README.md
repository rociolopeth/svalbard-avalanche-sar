# SAR-based avalanche activity mapping — Longyearbyen, Svalbard

Exploratory detection of avalanche-related backscatter changes after the **November 2016 rain-on-snow event** in Longyearbyen (Svalbard), using Sentinel-1 SAR imagery processed with ESA SNAP from Python.

> Academic project · *Advanced Remote Sensing — Application of SAR for hazards mapping*, Copernicus Master in Digital Earth (Paris Lodron University of Salzburg).
> This is a learning exercise, not an operational avalanche warning system or a validated detection service.

![Temporal RGB composite](figures/08_rgb_temporal_composite.jpg)

---

## Background

Between 7 and 8 November 2016, abnormally high temperatures over Svalbard brought rain instead of snow. Rain penetrating the snowpack increases its liquid water content and weakens layers and interfaces — a phenomenon known as **rain on snow (ROS)** — and more than 50 avalanches were triggered around Longyearbyen. ESA documented the event with Sentinel-1 imagery [3]. With a warming climate, ROS events are expected to become more frequent [1], [2].

The aim of this project is to learn how to carry out a SAR-based analysis of a ROS avalanche event so that the workflow can be applied to future events.

![Study area](figures/01_study_area.jpg)

## Data

| | |
| --- | --- |
| Sensor | Sentinel-1A / Sentinel-1B, C-band SAR |
| Product | Ground Range Detected (GRD), Interferometric Wide (IW) swath |
| Polarisation | HH |
| Orbit | Ascending, relative orbit 14 |
| Pre-event | 6 November 2016 |
| Post-event | 12 November 2016 |
| Incidence angle | 30.25° – 45.45° |
| Elevation | Copernicus DEM GLO-30 (tiles N77–N78, E013–E016) |
| Source | [Copernicus Browser](https://browser.dataspace.copernicus.eu/) |

The raw Sentinel-1 products and the DEM are not stored in this repository because of their size.

## Workflow

| Step | Method | Tool | Notebook |
| --- | --- | --- | --- |
| 1. Environment | SNAP 14.0.0 installed in Colab; Python bridge configured with `snappy-conf` | SNAP, esa_snappy / jpy | 01 |
| 2. Ingestion & AOI | Metadata and footprint checks; AOI subset over Longyearbyen and surrounding valleys | SNAP *Subset* | 01 |
| 3. Orbit correction | Precise orbit determination | SNAP *Apply-Orbit-File* | 01 |
| 4. Thermal noise removal | | SNAP *ThermalNoiseRemoval* | 01 |
| 5. Radiometric calibration | Calibration to σ⁰ | SNAP *Calibration* | 01 |
| 6. Speckle filtering | Refined Lee | SNAP *Speckle-Filter* | 01 |
| 7. Coregistration | Orbit- and DEM-assisted coregistration | SNAP *DEM-Assisted-Coregistration* | 01 |
| 8. Backscatter ratio | Pixel-wise post/pre ratio, NoData excluded, block-wise processing; histogram-based thresholds (≤ 0.67 decrease, ≥ 1.5 increase) | NumPy, SNAP | 01 |
| 9. Temporal RGB composite | R = pre, G = post, B = pre | SNAP | 01 |
| 10. Terrain correction | Range-Doppler terrain correction with Copernicus 30 m DEM, EPSG:32633 (UTM 33N), 10 m pixel spacing; GeoTIFF export | SNAP *Terrain-Correction*, Rasterio | 01 |
| 11. DEM & slope | Copernicus DEM GLO-30 tiles (N77–N78, E013–E016) from the Copernicus DEM STAC, mosaicked, aligned to the SAR raster; slope computed block-wise | Rasterio, SciPy | 02 |
| 12. Candidate mapping | Green-dominant pixels, connected components ≥ 50 pixels with elongation ≥ 2, slope ≥ 3° | NumPy, SciPy, scikit-image | 02 |

All products were processed at full resolution; lower resolution levels were only used for display in the notebook.

### Pre-processing

| Raw (pre / post) | Calibrated σ⁰ (dB) | Refined Lee |
| --- | --- | --- |
| ![](figures/03_raw_pre_post.jpg) | ![](figures/04_calibrated_sigma0_db.jpg) | ![](figures/05_refined_lee.jpg) |

### Backscatter change

The post/pre backscatter ratio is shown with a diverging colour scheme centred on 1: strong decreases (ratio ≤ 0.67) in blue and strong increases (ratio ≥ 1.5) in red.

| Backscatter ratio | Strong changes (3 × 3 spatial filter) |
| --- | --- |
| ![](figures/06_backscatter_ratio.jpg) | ![](figures/07_strong_changes_filtered.jpg) |

### Multi-temporal RGB composite

Following the literature [1], the composite uses **R = pre-event, G = post-event, B = pre-event**. Green tones show higher backscatter after the event; magenta tones show higher backscatter before it. Elongated green features along the slopes may be associated with avalanche debris.

![RGB zoom](figures/09_rgb_zoom_candidates.jpg)

### Candidate areas

Candidate avalanche areas were extracted from the terrain-corrected RGB composite:

1. **Green detection** — pixels where the post-event response dominates (`G > 1.3·R`, `G > 1.2·B` and `G − R > 0.08`).
2. **Geometric filtering** — connected components with a minimum size of 50 pixels (10 and 50 pixels were tested) and an elongated shape (major/minor axis ratio ≥ 2).
3. **Terrain filtering** — the Copernicus DEM GLO-30 was reprojected to EPSG:32633 and aligned with the 10 m SAR raster; only candidates on slopes ≥ 3° were kept, to remove noise in flat areas without restricting the search too much (thresholds between 2° and 20° were compared).

![Change candidates](figures/10_change_candidates.jpg)

## Interpretation

The pre-processing produced two comparable images in which changes in backscatter — in both shape and intensity — are consistent with the avalanches reported by ESA. The candidate areas obtained with spatial filters and DEM-based slope filtering appear to correlate spatially with the regions identified by ESA, and the shape of the structures matches the phenomenon studied.

However, the analysis is still **preliminary**: the results contain a significant amount of noise from areas not associated with avalanches, and the identification step needs further refinement (e.g. validation against a reference inventory, layover/shadow masking, aspect and terrain constraints).

## Repository structure

```
├── notebooks/
│   ├── 01_sar_preprocessing.ipynb     # SNAP setup, pre-processing, ratio, RGB composite, terrain correction
│   └── 02_change_candidates.ipynb     # DEM, slope and avalanche candidate mapping
├── figures/                           # figures used in this README
├── requirements.txt
└── README.md
```

## Reproducing the analysis

The notebooks were developed in **Google Colab** with **ESA SNAP 14.0.0** accessed from Python through `esa_snappy` / `jpy`.

1. Download the two Sentinel-1 GRD products from the Copernicus Browser:
   - `S1B_IW_GRDH_1SSH_20161106…` (pre-event)
   - `S1A_IW_GRDH_1SSH_20161112…` (post-event)
2. Store them in your Google Drive and update the paths at the top of the notebooks.
3. Run `notebooks/01_sar_preprocessing.ipynb`, then `notebooks/02_change_candidates.ipynb` (the second notebook downloads the DEM tiles automatically).

## Tools

Python · Google Colab · ESA SNAP 14.0.0 · esa_snappy / jpy · NumPy · SciPy · scikit-image · Rasterio · GeoPandas · Matplotlib · QGIS · Copernicus DEM

## References

[1] D. S. Wesselink, E. Malnes, M. Eckerstorfer and R. C. Lindenbergh, "Automatic detection of snow avalanche debris in central Svalbard using C-band SAR data", *Polar Research*, vol. 36, no. 1, 1333236, 2017. doi: [10.1080/17518369.2017.1333236](https://doi.org/10.1080/17518369.2017.1333236)

[2] H. Vickers, T. Saloranta, M. Køltzow, W. J. J. Van Pelt and E. Malnes, "An analysis of winter rain-on-snow climatology in Svalbard", *Frontiers in Earth Science*, vol. 12, 1342731, 2024. doi: [10.3389/feart.2024.1342731](https://doi.org/10.3389/feart.2024.1342731)

[3] European Space Agency, "Sentinel-1 spots avalanches in Svalbard", 1 December 2016. [Online](https://sentinels.copernicus.eu/web/success-stories/-/sentinel-1-spots-avalanches-in-svalbard)

## Author

Rocío López Peco — [rociolopeth.github.io](https://rociolopeth.github.io)
