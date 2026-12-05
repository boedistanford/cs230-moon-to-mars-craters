# From the Moon to Mars: Crater Detection with Synthetic Erosion

CS230 (Deep Learning, Stanford, Fall 2026) final project by Blake Boedigheimer.

A U-Net crater detector trained on the Moon (DeepMoon, Silburt et al. 2019) misses many degraded craters on Mars.
This project degrades lunar craters with a simple physical erosion model (topographic diffusion, depth reduction,
floor infill), fine-tunes the detector on them, and measures Mars crater detection with 0, 1, 5, 25 and 100% of the
Mars training data, against a no-erosion control, the original DeepMoon model, and training from scratch.

## Files
- `CS230_final_experiments.ipynb`: all final-report experiments (Colab, T4 GPU, ~2.5 h). Run all; results save to Google Drive.
- `CS230_milestone_experiments_v3.ipynb`: milestone evaluation (pretrained model on Moon, eroded Moon and Mars).

## Data (downloaded automatically by the notebooks)
- DeepMoon model and lunar dataset: https://zenodo.org/records/1133969 (Silburt et al. 2018)
- Mars MGS MOLA DEM 463 m: USGS Astrogeology
- Robbins & Hynek (2012) Mars crater database: USGS pygeoapi

## Credits
Builds on https://github.com/silburt/DeepMoon (U-Net architecture, template matching).
