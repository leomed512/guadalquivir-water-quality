# Guadalquivir Water Quality

**Multitemporal Monitoring of River Water Quality Using Sentinel-2 and Landsat 8/9: Turbidity and Surface Water Temperature along the Guadalquivir River and Estuary, Spain.**

> 🚧 **Status: Phase 0 — design and feasibility.** No definitive satellite processing has been done yet. Nothing in this repository should be read as a validated result.

## Overview

This project explores the spatial and temporal variability of two satellite-derived water indicators along the Guadalquivir River (Andalusia, Spain), from its upper course (Jaén) to the estuary and river mouth (Sanlúcar de Barrameda / Doñana):

| Variable | Sensor | Product (Google Earth Engine) |
|---|---|---|
| Turbidity-related spectral indices (NDTI and others under evaluation) | Sentinel-2 MSI | `COPERNICUS/S2_SR_HARMONIZED` (Level-2A) |
| Land/water surface temperature | Landsat 8/9 TIRS | `LANDSAT/LC08/C02/T1_L2`, `LANDSAT/LC09/C02/T1_L2` (ST_B10) |

Key caveats, stated up front:

- **NDTI is a relative spectral index, not turbidity in NTU.** No conversion to NTU or mg/L is made without calibration against independent field data.
- **Satellite surface temperature is skin temperature**, not the mean temperature of the water column.
- **TIRS native thermal resolution is 100 m**; the 30 m pixel size of the distributed product is a resampling, not the effective resolution. Narrow river reaches are strongly affected by mixed land/water pixels.
- Where field data are insufficient, results are reported as **exploratory and not quantitatively validated**.

## Phases

0. Design & feasibility → 1. Study area & water mask → 2. Sentinel-2 processing → 3. Landsat thermal processing → 4. Integration & temporal analysis → 5. Validation → 6. Results → 7. Portfolio documentation.

## Workflow

Local folder (Ubuntu) ⇄ GitHub (source of truth) ⇄ Google Colab + Earth Engine Python API → Google Drive exports → QGIS.

Open the setup test notebook in Colab:
[`notebooks/00_setup_test.ipynb`](https://colab.research.google.com/github/leomed512/guadalquivir-water-quality/blob/main/notebooks/00_setup_test.ipynb)

## Repository structure

```
config/       shared parameters (no secrets)
docs/         technical documentation, decision log, Mermaid diagrams
notebooks/    Colab notebooks, numbered by phase
scripts/      reusable Python functions
data/         raw (not versioned), vector, processed, reference
outputs/      maps, figures, tables
references/   bibliography
```

## Environment

```bash
conda env create -f environment.yml
conda activate guadalquivir-wq
```

In Colab, `earthengine-api` is preinstalled; a Google Cloud project registered for Earth Engine is required.

## Data & licensing

Heavy rasters and raw data are not stored in this repository. Provenance and licence of every dataset are documented in `docs/` (Copernicus Sentinel data: free and open; Landsat: USGS, public domain).

---

## Resumen en español

Proyecto de investigación aplicada en SIG y teledetección para analizar la **variabilidad espacial y temporal de indicadores satelitales de turbidez (Sentinel-2) y de temperatura superficial del agua (Landsat 8/9)** a lo largo del río Guadalquivir, desde el curso alto (Jaén) hasta el estuario y la desembocadura.

Actualmente está en la **Fase 0 (diseño y viabilidad)**: revisión bibliográfica, caracterización del área, inventario de datos, auditoría de observaciones satelitales y matriz de viabilidad por sector y variable.

Principios clave: el NDTI no equivale a turbidez en NTU; la temperatura satelital es de superficie (piel), no de la columna de agua; la resolución térmica efectiva de TIRS es de 100 m; y sin datos de campo suficientes los resultados se presentan como análisis exploratorio no validado. Las decisiones metodológicas se registran en [`docs/decisions_log.md`](docs/decisions_log.md).
