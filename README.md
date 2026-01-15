# Bachelor Thesis

This repository contains the Jupyter notebooks used to train and evaluate

> The `venv/` folder is  not included (too large). Please create your own environment using the steps below.

---

## Repository contents

**Notebooks**
- `01_dataset_exploration.ipynb`
- `02_building_first_baseline_cnn.ipynb`
- `03_optimized_baseline_cnn.ipynb`
- `04_frequency_enhanced_cnn.ipynb`
- `05_two_stream_model_cnn.ipynb`
- `06_results_analysis_plotting.ipynb`

**Folders**
- `data/` *(not included — must be downloaded separately)*
- `results/` *(created/filled by notebooks)*

---

## 1) Quick start

### 1.1 Clone the repository

### 1.2 Create a virtual environment

#### Windows

```
python -m venv venv
.\venv\Scripts\activate
```

### 1.3 Install dependencies
```
pip install jupyter
pip install torch torchvision
pip install numpy pandas matplotlib scikit-learn pillow
```

### 1.4 Start Jupyter
```bash
jupyter notebook
```
If you only wish to see the code, and not be able to run it, you can ignore the following steps.

## 2) Datasets (Download Links)

This project uses one main dataset (train/test split) and three external datasets for cross-dataset evaluation. Due to the datasets size they can't be uploaded to github. Therefore I will provide the download links below.

### 2.1 Main dataset: DeepDetect-2025
- Download: https://www.kaggle.com/datasets/ayushmandatta1/deepdetect-2025  

### 2.2 Cross-dataset (fake sources)

#### (A) GFW — Generated Faces in the Wild (DALL·E + Stable Diffusion)
- Project page: https://github.com/aliborji/GFW  
- Direct download (Google Drive): https://drive.google.com/file/d/16BXO1fgN08UGLLeA5ZNU9bhwAkcAOdci/view

In this thesis, the GFW images are used as two separate fake sets:
- `GFW_DALLE`
- `GFW_StableDiffusion`

So after downloading/unzipping, please sort the corresponding images into the folder structure shown below.

#### (B) iFakeFaceDB (StyleGAN-based synthetic faces)
- Download: http://socia-lab.di.ubi.pt/~jcneves/iFakeFaceDB.zip  
- Repository: https://github.com/socialabubi/iFakeFaceDB

### 2.3 Cross-dataset (real source): LFW — Labeled Faces in the Wild
In the notebooks, LFW is fetched automatically using:
`sklearn.datasets.fetch_lfw_people`  

---

## 3) Expected folder structure

Create the following structure in the repository root:

```
data/
  train/
    fake/
    real/
  test/
    fake/
    real/
  cross_data/
    GFW_DALLE/
      fake/
    GFW_StableDiffusion/
      fake/
    iFakeFaceDB/
      fake/
```

### Notes on the structure
- The main dataset must be placed into:
  - `data/train/fake`, `data/train/real`
  - `data/test/fake`, `data/test/real`
- For cross-dataset evaluation:
  - only fake images are stored in `cross_data/.../fake`
  - real images come from LFW via `fetch_lfw_people`

---
