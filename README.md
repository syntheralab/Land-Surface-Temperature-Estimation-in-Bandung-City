# Land Surface Temperature Estimation in Bandung City

Comparison of Linear Regression and Random Forest for estimating land surface temperature (LST) from Landsat 8/9, using NDVI and NDBI as the only inputs. Independent mini research (applied science).

## Tools
- **Google Earth Engine** for Landsat processing: cloud masking, median composite, NDVI, NDBI, LST, and 90 m aggregation
- **Python (Jupyter Notebook)** with scikit-learn for modeling and residual analysis

The Earth Engine script is in [`gee/export_samples.js`](gee/export_samples.js).

## Data
- Landsat 8/9 Collection 2 Level 2, 1 June to 31 October 2026 (38 images, median composite)
- 20,753 samples at 90 m resolution
- LST is surface temperature, not air temperature

## Results (5-fold spatial block cross-validation)

| Model | RMSE (°C) | MAE (°C) | R² |
|---|---|---|---|
| Linear Regression | 1.682 | 1.265 | 0.586 |
| Random Forest | 1.624 | 1.218 | 0.614 |

Random Forest is only slightly better. Both models underestimate very hot surfaces.

## Structure
- `gee/` Google Earth Engine export script
- `data/` sample dataset
- `report/` full report (PDF)
- `*.ipynb` modeling and residual analysis in Jupyter

## Author
Mega Sya'bani Agustina
