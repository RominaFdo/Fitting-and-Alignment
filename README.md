# Fitting and Alignment

Jupyter Notebook implementation for **IN4640 Assignment 2**, exploring geometric model fitting, pinhole camera metrology, and planar homography alignment in Python using NumPy, OpenCV, Pandas, and Matplotlib. The notebook pairs from-scratch implementations (Total Least Squares via SVD and sequential RANSAC multi-line fitting) with real-world physical size estimation and perspective image warping.

## Topics Covered

All 3 questions are implemented and documented in [`Fitting and Alignment.ipynb`](Fitting%20and%20Alignment.ipynb):

| # | Topic | Input Data / Image(s) | Key Techniques & Analysis |
| :-: | :--- | :--- | :--- |
| **1(a)** | **Single-Line Fitting via Total Least Squares (TLS)** | `data/lines.csv` | Centering `(x1, y1)` coordinates and applying SVD to minimize perpendicular distances, reporting both normal (`ax + by = d`) and slope-intercept (`y = mx + c`) line parameters. |
| **1(b)** | **Multi-Line Fitting via Sequential RANSAC** | `data/lines.csv` | Flattening all 300 points from the three lines and running RANSAC (`threshold = 0.5`, 2,000 iterations) with TLS refinement and sequential inlier masking to recover all three lines and separate outliers. |
| **2** | **Physical Measurement via Pinhole Camera Model** | `images/earrings.jpg` | Computing the pixel-to-mm scale (`0.198 mm/px` from $f = 8\text{ mm}$, $2.2\ \mu\text{m}$ pixel size, $Z = 720\text{ mm}$), segmenting the earrings with Gaussian blur, Otsu thresholding, and morphological open/close, and measuring bounding boxes (`73.9 mm × 77.6 mm`) via connected components. |
| **3** | **Superimposing a Flag on a Cricket Turf (Homography)** | `images/turf.jpg`, `images/flag.png` | Interactive 4-corner selection via OpenCV mouse callback, computing the $3 \times 3$ homography matrix (`cv.getPerspectiveTransform`), perspective warping the flag and a matching binary mask (`cv.warpPerspective`), and alpha blending (`alpha = 0.7`) onto the pitch. |

## Getting Started

### Prerequisites

- Python 3.8+

### Installation

1. **Clone the repository**

   ```bash
   git clone https://github.com/RominaFdo/Fitting-and-Alignment.git
   cd Fitting-and-Alignment
   ```

2. **Create and activate a virtual environment**

   - **Windows (PowerShell):**
     ```powershell
     python -m venv venv
     .\venv\Scripts\Activate.ps1
     ```
   - **macOS / Linux:**
     ```bash
     python3 -m venv venv
     source venv/bin/activate
     ```

3. **Install dependencies**

   ```bash
   pip install -r requirements.txt
   ```

### Running the Notebook

Launch Jupyter Notebook from the repository root so relative paths (`data/...` and `images/...`) resolve properly:

```bash
jupyter notebook "Fitting and Alignment.ipynb"
```

## Dependencies

- `notebook`
- `numpy`
- `pandas`
- `opencv-python`
- `matplotlib`
