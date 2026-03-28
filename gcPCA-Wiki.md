# gcPCA Wiki

Welcome to the **Generalized Contrastive PCA (gcPCA)** documentation.

Generalized contrastive PCA (gcPCA) is a dimensionality reduction method designed to compare high-dimensional datasets collected under different experimental conditions. Unlike traditional PCA, which analyzes a single dataset, gcPCA directly contrasts two conditions to identify patterns that are enriched in one condition relative to the other.

gcPCA is particularly useful when the goal is to isolate condition-specific structure while suppressing shared or background variation.

---

# Key Features

### Hyperparameter-Free
gcPCA does not require manual hyperparameter tuning. The method automatically determines contrast directions from the data.

### Symmetric Comparison
Both datasets are treated equally. Neither condition is assumed to be primary or secondary.

### Sparse Solutions
Optional sparsity improves interpretability by identifying a smaller subset of contributing features.

### Multi-Language Support
- Python implementation  
- MATLAB implementation  
- R implementation (coming soon)

---

# When to Use gcPCA

gcPCA is useful for:

- Treatment vs. control comparisons  
- Neural population analysis across conditions  
- Gene expression comparisons  
- Behavioral or experimental condition contrasts  
- Model representation comparisons  
- Any multi-condition high-dimensional dataset

---

# Paper

For full methodological details, see:

**Generalized Contrastive PCA**  
*PLOS Computational Biology*

---

# Quick Links

- [Quickstart Guide](Quickstart-Guide)
- [Installation](Installation)
- [Conceptual Overview](Conceptual-Overview)
- [Mathematical Formulation](Mathematical-Formulation)
- [Code Reference](Code-Reference)
- [Input Data Guidelines](Input-Data-Guidelines)
- [Interpreting Results](Interpreting-Results)

---

# Installation
## Python Installation (via Conda)
1. Install [Conda](https://docs.conda.io/projects/conda/en/stable/user-guide/install/download.html).
2. Download this repository.
3. Open a **conda terminal** and navigate to your copy of the repository.
4. Run the following command:
   ```bash
   conda env create -f environment.yml
