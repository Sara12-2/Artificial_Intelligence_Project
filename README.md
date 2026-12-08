# Artificial Intelligence Project: Learning from Data

**Course:** Artificial Intelligence, BSCS Semester 5
**Instructor:** Engr. Ghulam Qadir
**Student:** Sara Manzoor | **Roll No:** UL-BSCSM-A-24-01 | **Section:** A
**Track:** A, Breast Cancer Cells (Wisconsin Diagnostic dataset)
**Random seed:** `01`

---

## About the project

This project implements three machine-learning methods **from scratch** with NumPy, compares each one with its scikit-learn counterpart, and uses them to answer questions about a single dataset: the breast cancer dataset built into scikit-learn (569 tumour samples, 30 cell-nucleus measurements, labelled malignant or benign).

| Method | Task on this dataset | Question answered in the report |
|---|---|---|
| Linear regression (least squares and gradient descent) | Predict `mean area` from `mean radius`, then add `radius²` as a second feature | Why does the squared term help so much? |
| k-Nearest Neighbours | Classify malignant vs benign; precision and recall of the malignant class; choose k | Which mistake is worse, a missed malignant tumour or a false alarm? |
| k-Means | Cluster the scaled data into 2 groups (also k = 3 and 4) and compare with the diagnosis | Do the clusters match the diagnosis? |

## Repository structure

```
Artificial_Intelligence_Project/
├── Days Checkpoints/          # Daily checkpoint notebooks
│   ├── Day1.ipynb             # Python basics, data loading and exploration
│   ├── Day2_3.ipynb           # Linear regression I
│   ├── Day4_5.ipynb
│   ├── Day6_7.ipynb
│   ├── Day8_9.ipynb
│   ├── Day10_11.ipynb
│   ├── Day12_13.ipynb
│   └── Day14.ipynb            # Final evaluation
├── Practice_Exercises.ipynb   # Starter notebook: exercises 1, 2 and 4.1 to 4.4
├── Final_Project.ipynb        # Clean, end-to-end project notebook
├── Report.pdf                 # Final report (6 to 8 pages)
└── README.md
```

> Adjust the tree above so it matches your actual files.

## What was built from scratch

- `simple_linear_regression`: least-squares slope and intercept
- `gradient_descent_step`: gradient descent for the same line (with loss curve)
- `knn_predict`: k-NN voting using Euclidean distance
- `assign_clusters`, `update_centroids`, `kmeans`: k-means with restarts

Each function passes the self-checks in `Practice_Exercises.ipynb` and is compared against scikit-learn's `LinearRegression`, `KNeighborsClassifier` and `KMeans`.

## Evaluation protocol

- Data is split into train / validation / test **before** any fitting (`random_state = SEED`).
- Scalers are fitted on the **training data only**.
- Choices such as k are made on the **validation** set (and cross-validation).
- The **test set is used once**, at the end.

## Results

*(Fill in after the final evaluation.)*

| Method | Setting | Validation | Test |
|---|---|---|---|
| Linear regression (radius only) | | MSE = , R² = | |
| Linear regression (radius + radius²) | | MSE = , R² = | |
| k-NN | k = | Precision = , Recall = | |
| k-Means | k = | Silhouette = | |

## How to run

1. Install Python 3 and the libraries: `pip install numpy pandas matplotlib scikit-learn jupyter`
2. Clone the repository: `git clone https://github.com/Sara12-2/Artificial_Intelligence_Project.git`
3. Open `Final_Project.ipynb` in Jupyter, VS Code or Google Colab.
4. Run all cells from top to bottom (Restart and run all). The dataset loads automatically from scikit-learn, so no download is needed.

## Use of AI tools

AI assistants were used for explanations and guidance while learning the methods. Every use is recorded in the report's AI-tool statement (which tool, what was asked, and what was changed). All submitted code was understood and can be explained in the viva.

## Limitations and disclaimer

This is a learning project. The models are not medical tools and must not be used for diagnosis. The dataset covers a limited set of cases, and it does not represent every patient population.

## License

For educational use only.
