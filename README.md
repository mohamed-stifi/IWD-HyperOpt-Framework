# Adaptive and Hybridized Intelligent Water Drops for Hyperparameter Optimization

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Python 3.8+](https://img.shields.io/badge/python-3.8+-blue.svg)](https://www.python.org/downloads/)
[![Framework](https://img.shields.io/badge/Framework-Scikit--Learn-orange.svg)](https://scikit-learn.org/)

This repository contains the source code, experimental data, and supplementary materials for the paper **"Adaptive and Hybridized Intelligent Water Drops Algorithms for Efficient Hyperparameter Optimization."**

## 📄 Abstract

Hyperparameter Optimization (HPO) is a critical step in the machine learning pipeline. This project introduces a graph-based formulation of the **Intelligent Water Drops (IWD)** meta-heuristic tailored for HPO. We propose four novel variants to address the stagnation and computational cost issues of traditional methods:
1.  **Fuzzy Adaptive IWD:** Dynamically adjusts soil erosion based on diversity.
2.  **Requisimule IWD:** Incorporates local search and restart mechanisms.
3.  **Swarm-Enhanced IWD:** Hybridizes Particle Swarm Optimization (PSO) logic.
4.  **HMM Adaptive IWD:** Uses Hidden Markov Models to estimate optimization states.

## 📂 Repository Structure

```text
├── docs/               # The full research paper (PDF)
├── notebooks/          # Jupyter notebooks for reproduction
│   ├── 01_baseline...  # Comparison of standard methods
│   ├── 02_iwd_impl...  # Core IWD algorithms and experiment runner
│   └── 03_results...   # Code to generate the paper figures
└── results/  
│   ├── figures/        # Generated plots and figures
│   └── logs/           # Execution logs and WandB export CSVs
```

## 🚀 Getting Started

### Prerequisites
*   Python 3.8+
*   Jupyter Notebook
*   Scikit-Learn, Pandas, NumPy, Matplotlib, Seaborn
*   Weights & Biases (optional, for tracking)

### Installation
```bash
git clone https://github.com/YourUsername/IWD-HyperOpt-Framework.git
cd IWD-HyperOpt-Framework
pip install -r requirements.txt
```

### Reproducing Experiments
1.  Navigate to the `notebooks/` directory.
2.  Run `02_iwd_implementation.ipynb` to execute the full experimental suite on the Breast Cancer and Wine datasets.
3.  Run `03_results_visualization.ipynb` to process the logs and generate the figures found in the paper.

## 📊 Key Results

Our experiments demonstrate that **Swarm-Enhanced IWD** offers the best trade-off between accuracy and computational cost.

*   **Efficiency:** Swarm IWD reduced runtime by **94.6%** compared to Grid Search on the Wine-GradientBoosting task.
*   **Accuracy:** Achieved a Weighted F1 score of **>0.97**, comparable to exhaustive search methods.

### Visualizations
| Performance | Efficiency |
|:---:|:---:|
| ![Performance](results/figures/fig1_performance_comparison.png) | ![Runtime](results/figures/fig2_runtime_analysis.png) |
| *Figure 1: Weighted F1 Comparison* | *Figure 2: Computational Cost* |

## 📚 Citation

If you use this code or methodology in your research, please cite our paper:

```bibtex
@article{stifi2025adaptive,
  title={Adaptive and Hybridized Intelligent Water Drops Algorithms for Efficient Hyperparameter Optimization},
  author={Stifi, Mohamed and Bounia, Hafssa},
  journal={IEEE Transactions on Emerging Topics in Computing (Submitted)},
  year={2025}
}
```

## 📜 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 👥 Authors

*   **Mohamed Stifi** - *National School of Computer Science and Systems Analysis (ENSIAS), Mohammed V University in Rabat*
*   **Hafssa Bounia** - *National School of Computer Science and Systems Analysis (ENSIAS), Mohammed V University in Rabat*
