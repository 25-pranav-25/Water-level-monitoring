## **README.md**

### **Project Title**

Video-Based Water Level Estimation using Deep Learning

---

### **Overview**

This project implements a deep learning pipeline for estimating water levels from images, based on the paper:

* Jung et al., *“Video-Based Deep Learning Approach for Water Level Monitoring in Reservoirs”* 

The system uses:

* **U-Net** for water segmentation
* **CNN, ResNet, EfficientNet** for water level classification

---

### **Dataset**

Since the original dataset is not publicly available, we used Kaggle datasets:

* Flood Image Segmentation Dataset:
  [https://www.kaggle.com/datasets/saiharshitjami/flood-images-mask-segmentation](https://www.kaggle.com/datasets/saiharshitjami/flood-images-mask-segmentation)

---

### **Paper Reference**

* [https://doi.org/10.3390/w17172525](https://doi.org/10.3390/w17172525)

---

### **Requirements**

Install the following dependencies:

```bash
pip install torch torchvision
pip install segmentation-models-pytorch
pip install timm
pip install albumentations
pip install opencv-python
pip install matplotlib seaborn
pip install scikit-learn tqdm
```

---

### **How to Run**

* The entire implementation is provided in a single **`.ipynb` notebook file**
* You can run it in two ways:

#### **1. Kaggle (Recommended)**

* Upload datasets to Kaggle as dataset is from kaggle
* Attach them to the notebook
* Run all cells

#### **2. Local System**

* Download datasets from the links above
* Update dataset paths in the notebook:

```python
IMAGE_DIR = "your/local/path/images"
MASK_DIR  = "your/local/path/masks"
```

* Run the notebook using Jupyter

---

### **Notes**

* All code (segmentation + classification pipeline) is included in the notebook
* Water levels are approximated using **water area ratio** due to lack of real labels
* EfficientNet achieves the best performance among models tested

---

### **Summary**

```text
Image → U-Net → Water Mask → Area Ratio → Classification → Water Level
```
