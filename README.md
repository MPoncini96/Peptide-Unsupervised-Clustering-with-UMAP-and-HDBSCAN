# Peptide Unsupervised Clustering with UMAP and HDBSCAN

This repository contains an **unsupervised clustering workflow** for peptide (and other sequence) data using **dimensionality reduction** and **density-based clustering**.

The core idea is to:
1. Reduce high-dimensional sequence representations into a **low-dimensional embedding** space using **UMAP** (Uniform Manifold Approximation and Projection).
2. Perform **clustering** on the embedded data with **HDBSCAN** (Hierarchical Density-Based Spatial Clustering of Applications with Noise), which identifies dense groups and labels noise robustly. 

---

## Repository Contents

- **Main.ipynb** — Jupyter notebook with the full clustering pipeline  
- **Cancer.fasta**, **Viral.fasta**, **human.fasta**, **UP000005640_9606.fasta** — Example peptide/protein sequence datasets  
- **Paper.pdf** — (Optional) associated project documentation

---

## How It Works

1. **Input sequences** are loaded from FASTA files.
2. Each sequence is converted into numerical features suitable for downstream analysis.
3. **UMAP** reduces the feature space to 2D or 3D for visualization and improved cluster separation. :contentReference[oaicite:1]{index=1}
4. **HDBSCAN** assigns cluster labels based on data density, automatically finding meaningful groups and noise. :contentReference[oaicite:2]{index=2}

This combination is effective for finding latent structure in unlabeled peptide data without requiring predefined cluster counts.

---

