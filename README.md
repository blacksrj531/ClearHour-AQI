# ClearHour AQI

**ClearHour AQI** is an offline-first Android application for **hourly Air Quality Index (AQI) missing-data prediction, interactive visualization, and `.xlsx` export**—built for CPCB (Central Pollution Control Board) station datasets.

## Download
Download the latest signed release APK from the **[Releases](https://github.com/blacksrj531/ClearHour-AQI/releases)** section:
- **Package**: `clearhouraqi.blacksrj.apps`
- **Version**: `1.0.0`
- **Min Android**: Android 7.0 (API 24)+

---

## Key Features

### 1. Import, Rules & Accuracy-First Prediction
- **Multi-File Import**: Select 1 month, 12 months, or multi-year `.xlsx` / `.csv` files. Files are automatically ordered chronologically (`January` → `December`) by filename.
- **Configurable Missing-Data Rules**: Treat `-`, `NA` / `N/A`, and blank cells as missing.
- **Accuracy-First Imputation Engine**:
  - **Month-Specific 24h Diurnal-Trend Decomposition**: Learns each month's unique 24-hour cycle.
  - **Catmull-Rom Cubic Spline Residual Interpolation**: Smoothly reconstructs short and multi-day gaps while **keeping all original cells 100% untouched**.
  - **Built-in Accuracy Self-Test**: Masks known hours and reports `1h`, `6h`, and `24h` MAE.

### 2. Interactive Data Visualization
- **Clean Light Theme** with CPCB color-coded AQI categories.
- **Animated AQI Gauge** + `AVG` / `MIN` / `MAX` summary pills.
- **Interactive 24-Hour Bar Chart**: Tap any hour bar to inspect its exact AQI value and whether it is **Original** or **Predicted**.
- **AQI Category & Health Impact Table**: `0–50 Good` through `401–500 Severe`.

### 3. `.xlsx` Export
- Export each predicted month as a clean `.xlsx` file (`AQI` sheet) with `Date` and `00:00`–`23:00` headers intact.
