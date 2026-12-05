# 🪙 Coin Segmentation with HDBSCAN

### Density-Based Clustering for Image Segmentation

This project explores **HDBSCAN (Hierarchical Density-Based Spatial Clustering of Applications with Noise)** for segmenting coins in a grayscale image.

The objective is to identify groups of pixels corresponding to individual coins without specifying the number of clusters in advance.

The project follows a step-by-step machine learning workflow, from image preprocessing to clustering, prediction, evaluation, and interpretation.

---

## 🎯 Project Objectives

- Understand how HDBSCAN discovers clusters based on data density.
- Apply density-based clustering to image segmentation.
- Transform image pixels into 2D spatial coordinates.
- Identify noise and distinguish it from meaningful clusters.
- Explore the influence of HDBSCAN hyperparameters.
- Compare HDBSCAN with K-Means.
- Understand the strengths and limitations of density-based clustering.

## 📊 Dataset

The project uses the `coins` grayscale image provided by the **scikit-image** library.

```python
from skimage import data

image = data.coins()
```

Each pixel retained during preprocessing is represented by its spatial coordinates:

- Row (Y coordinate)
- Column (X coordinate)

This transforms the image into a 2D point cloud that can be processed by HDBSCAN.

## ⚙️ Methodology

The notebook is organized into the following stages:

### 1. Data Loading
- Load the grayscale coins image using scikit-image.
- Examine its dimensions, pixel type, and intensity range.
- Visualize the original image.

### 2. Data Preprocessing
- Apply **Otsu's thresholding method** to separate foreground pixels from the background.
- Remove small connected regions to reduce noise.
- Convert the remaining pixels into 2D spatial coordinates.

### 3. HDBSCAN Training

Apply HDBSCAN to the extracted point cloud.

Initial configuration:

| Parameter | Value |
|---|---|
| `min_cluster_size` | 100 |
| `min_samples` | 10 |
| `metric` | Euclidean |
| `cluster_selection_method` | EOM |

HDBSCAN identifies dense regions as clusters and assigns the label `-1` to points considered noise.

### 4. Prediction
Two prediction approaches are explored:

- **K-Nearest Neighbors (KNN):** an educational approximation that assigns labels to new points based on nearby labeled points, with a distance threshold to identify isolated points.
- **HDBSCAN approximate prediction:** uses the library's native `approximate_predict()` functionality.

### 5. Evaluation and Comparison

The notebook investigates:

- Cluster visualization and cluster sizes.
- Comparison between HDBSCAN and K-Means.
- The influence of `min_cluster_size` and `min_samples`.
- The stability of the number of clusters across different parameter values.
- The impact of the `eom` and `leaf` cluster selection methods.
- Visualization of artificially generated points.

## 📈 Key Results and Observations

The initial experiment produced the following observations:

| Experiment | Observation |
|---|---|
| Initial HDBSCAN configuration | 24 clusters detected |
| `min_cluster_size=20`, `min_samples=5` | 25 clusters |
| `min_samples=50` | Noise points increased significantly |
| `min_cluster_size=1500` | Approximately 13 clusters |
| `min_cluster_size=2000` | Approximately 9 clusters |
| `leaf` selection method | 54 clusters and nearly 15,000 noise points |

**Main findings:**

- HDBSCAN successfully discovers spatial groups without requiring the number of clusters beforehand.
- The initial configuration detects 24 clusters, broadly corresponding to the visible coins.
- A very large cluster reveals a limitation of preprocessing: a bright background region becomes connected with a coin.
- Increasing `min_cluster_size` too much can prevent smaller objects from forming independent clusters.
- The `eom` selection method produces more suitable groups for this experiment than `leaf`.
- K-Means provides a useful comparison, but unlike HDBSCAN, it assigns every point to a cluster.

*Note: Numerical results are based on the notebook's initial experiment and may vary slightly with library versions or preprocessing changes.*

## 🛠️ Technologies and Libraries

The project is implemented in Python using:

- **Python** – Main programming language.
- **NumPy** – Numerical operations and coordinate manipulation.
- **Matplotlib** – Data visualization.
- **scikit-image** – Image loading, thresholding, and preprocessing.
- **scikit-learn** – K-Means and KNN implementations.
- **HDBSCAN** – Density-based hierarchical clustering.
- **SciPy** – Scientific computing utilities.

## 🚀 Installation and Execution

### Option 1: Google Colab (Recommended)

1. Download or clone this repository.
2. Open the notebook `Notebook_HDBSCAN_Raoua.ipynb`.
3. Upload it to [Google Colab](https://colab.research.google.com/).
4. Install the required dependencies if necessary:

```python
%pip install hdbscan scikit-image scikit-learn scipy matplotlib
```

5. Run the notebook cells sequentially.

### Option 2: Local Environment

Clone the repository:

```bash
git clone https://github.com/YOUR_USERNAME/HDBSCAN-Clustering-Project.git
```

Navigate to the project directory:

```bash
cd HDBSCAN-Clustering-Project
```

Install dependencies:

```bash
pip install numpy matplotlib scikit-image scikit-learn scipy hdbscan
```

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open `Notebook_HDBSCAN_Raoua.ipynb` and execute the cells.

## 📁 Repository Structure

```text
HDBSCAN-Clustering-Project/
│
├── README.md
│
└── notebooks/
    └── Notebook_HDBSCAN_Raoua.ipynb
```

## ⚠️ Limitations

- The quality of clustering depends heavily on image preprocessing.
- Background artifacts can be included in clusters.
- HDBSCAN's results are sensitive to hyperparameter choices.
- Processing large numbers of pixels can be computationally expensive.
- The KNN prediction approach is an educational approximation, not a replacement for HDBSCAN's native prediction mechanism.

## 🎓 Conclusion

This project demonstrates how HDBSCAN can be applied to image segmentation by transforming pixels into spatial data points.

The experiment highlights the advantages of density-based clustering, particularly its ability to discover an unknown number of clusters and identify noise.

It also demonstrates that successful clustering depends not only on the algorithm itself but also on preprocessing, parameter selection, and careful interpretation of results.

---

**Project type:** Academic / Machine Learning  
**Main algorithm:** HDBSCAN  
**Application:** Image Segmentation  
**Environment:** Python / Google Colab

