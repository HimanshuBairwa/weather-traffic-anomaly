# Weather-Aware Traffic Anomaly Detection System

https://github.com/user-attachments/assets/56e94808-5c9f-4b7d-b211-04d644230c7b

A multi-modal computer-vision pipeline that detects traffic anomalies in highway surveillance video and adjusts the risk assessment based on automatically-classified weather conditions (fog, rain, snow, sandstorm, haze, clear).

## Features
- **Weather Classification**: EfficientNet-B0 trained on DAWN + BDD100K datasets.
- **Traffic Anomaly Detection**: Optical flow & vehicle trajectory tracking (YOLOv8 + CentroidTracker) fed into a self-supervised Temporal Transformer Autoencoder.
- **Risk Assessment**: A gradient-boosted ensemble (LightGBM, CatBoost, MC-Dropout MLP) calibrated via Logistic Regression.
- **Explainability**: SHAP (feature importance) and GradCAM++ (visualizing weather focus areas).
- **Dashboard**: Integrated presentation of anomaly scores, vehicle density, risk attribution, and visual explanations.

## Quickstart

This project is contained entirely within a single Jupyter/Colab notebook for easy execution.

1. **Clone the repository:**
   ```bash
   git clone <repository_url>
   cd weather-traffic-anomaly
   ```

2. **Download the Datasets:**
   The dataset contains traffic images and videos (including adverse weather conditions) necessary for training and testing the anomaly models.
   👉 **[Download Dataset Here](https://drive.google.com/drive/folders/18OUhpzdWs8-Cp22xGHZvHixKP74cNtcv?usp=sharing)**
   
   *Note: Place the downloaded files inside a `data/` folder before running the notebook if you are running it locally.*

3. **Install Dependencies (if running locally):**
   ```bash
   pip install -r requirements.txt
   ```

4. **Run the Code:**
   Open `Copy_of_Fixed_Weather_Anomaly_Traffic__1_.ipynb` in Jupyter Notebook, JupyterLab, or Google Colab and run the cells sequentially. 
   *(Note: A GPU runtime is strongly recommended for optimal performance).*

## Reported Headline Metrics
- Temporal (self-supervised) AUC: **~0.964** (highway)
- Weather classifier F1: **~0.882**
- Cross-domain (CUHK Avenue, zero-shot) AUC: **~0.807**
- Weather-fusion risk F1 improvement: **+0.065**
