# Wine Clustering — ML Final Project (CS 677)

This project performs **unsupervised learning** on a wine dataset using:
- **K-Means**
- **DBSCAN**
- **Gaussian Mixture Models (GMM)**
with preprocessing via **StandardScaler** and cluster evaluation using **silhouette score**.

## Files
- `ML_FinalProject_Group9.ipynb` — main Jupyter notebook (Google Colab–compatible).
- `data/wine-clustering.csv` — input dataset (create this path locally or update the path in the notebook).
- `requirements.txt` — Python dependencies.
- `.gitignore` — ignores temporary and large files.

## Environment Setup
```bash
# (optional) create a virtual environment
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate

# install deps
pip install -r requirements.txt
```

## Running
Place the dataset at `data/wine-clustering.csv` **or** update the path inside the notebook to point to your file, then open:
```bash
jupyter lab  # or: jupyter notebook
```
Run all cells.

## Notes
- If you're using Google Colab, upload the CSV or mount Drive and update the path accordingly.
- Consider **clearing notebook outputs** before committing to keep the repo small:
```bash
jupyter nbconvert --ClearOutputPreprocessor.enabled=True --inplace ML_FinalProject_Group9.ipynb
```

## Citation / Acknowledgments
- Scikit-learn clustering algorithms (`KMeans`, `DBSCAN`, `GaussianMixture`), `StandardScaler`, and `silhouette_score`.
- Visualization with `matplotlib` and `seaborn`.