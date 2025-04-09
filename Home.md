This repository contains datasets, scripts, and results for the analyses published in the manuscript _Adaptation to changing climate and functional constraints as drivers of pollen evolution: insights from Apiales_. 

The manuscript is available here: to be added

## 📂 Data
- **Folder:** [`data`](https://github.com/JaJeBacz/Apiales_pollen/tree/main/data)
- Contains key datasets:
  - `bioclim`: aggregated bioclimatic dataset
  - `morpho`: pollen morphological traits
  - `measurements`: raw measurements

---

## 📊 Plots
- **Folder:** [`plots`](https://github.com/JaJeBacz/Apiales_pollen/tree/main/plots)
- Contains visualizations generated while executing the main scripts.

---

## 🧬 RDS Files
- **Folder:** [`RDS`](https://github.com/JaJeBacz/Apiales_pollen/tree/main/RDS)
- Stores RDS files. Some of the analyses take a while to run and were parallelized, so just read them if you want to skip the calculations.

---

## 🌳 Tree Data
- **Folder:** [`tree`](https://github.com/JaJeBacz/Apiales_pollen/tree/main/tree)
- Contains raw sequence files, alignments and results of phylogenetic analyses conducted with MrBayes

---

## 🔧 Scripts
- **Pollen outline analyses:** [`outlines.R`](https://github.com/JaJeBacz/Apiales_pollen/blob/main/outlines.R)
- **Bioclimatic data fetching script:** [`bioclim.R`](https://github.com/JaJeBacz/Apiales_pollen/blob/main/bioclim.R)
- **Running various selections analyses, such as l1ou/PhylogeneticEM and mvMORPH:** [`selection.R`](https://github.com/JaJeBacz/Apiales_pollen/blob/main/selection.R)
- **Various mildly-useful functions:** [`functions.R`](https://github.com/JaJeBacz/Apiales_pollen/blob/main/functions.R)

---

## 📖 How to Use
To get started, clone the repository:
git clone https://github.com/JaJeBacz/Apiales_pollen.git
