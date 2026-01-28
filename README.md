# 🧠 Seizure Detection in High-Frequency LFP Data

**Authors:** Iraida Abad & Naroa Iparraguirre  
**Domain:** Computational Neuroscience | Time Series Classification | Bio-Signal Processing

## 📌 Project Overview
This project implements a **Time Series Classification (TSC)** pipeline to detect epileptic seizures in high-frequency Local Field Potential (LFP) recordings. Using raw intracranial electrophysiology data from the **DANDI Archive**, we address the challenge of classifying "spiking" vs. "non-spiking" neuronal activity in the absence of manual ground-truth labels.

The core innovation lies in our **Weak Supervision** strategy to generate labels and the benchmarking of State-of-the-Art (SOTA) algorithms like **MultiROCKET** and **QUANT** on 20kHz biological data.

## 🔬 Dataset
* **Source:** [DANDI Archive Set 000223](https://dandiarchive.org/dandiset/000223) (Subject 3112)
* **Modality:** Intracranial Electrophysiology (High-Density Microelectrode Arrays).
* **Sampling Rate:** 20 kHz (High-frequency resolution).
* **Challenge:** The dataset contains raw voltage traces without event annotations.

## ⚙️ Methodology

### 1. Preprocessing & Weak Supervision
Since the data lacked labels, we engineered a heuristic labeling pipeline:
* **Windowing:** Sliced continuous LFP streams into 20,000-point windows.
* **Variance Thresholding:** Calculated signal variance for each window. Windows exceeding the 98th percentile were labeled as **"Seizure/Spike"**, while low-variance windows were labeled as **"Control"**.
* **Class Balancing:** Applied undersampling to handle the extreme rarity of seizure events vs. baseline activity.

### 2. Models Benchmarked
We evaluated three distinct TSC architectures to capture different signal characteristics:
* **QUANT (Quantised Feature Extraction):** Best for capturing global structural patterns.
* **MultiROCKET:** A convolution-based SOTA model excellent for detecting short, shape-based anomalies (like spikes).
* **RDST (Random Dilated Shapelet Transform):** Focuses on "shapelets" (discriminative subsequences) to identify the specific morphology of a spike.

## 📊 Key Results
| Model | Accuracy | Inference Time | Key Finding |
| :--- | :--- | :--- | :--- |
| **QUANT** | **99.3%** | Fast | Excellent at distinguishing high-energy seizure states. |
| **MultiROCKET**| 98.7% | Moderate | Highly effective at capturing short-duration spike morphology. |
| **RDST** | 97.2% | Slow | Useful for interpretability (finding the "shape" of a seizure). |

## 🛠️ Tech Stack
* **Python:** `aeon` (Time Series Machine Learning), `numpy`, `pandas`
* **Data Handling:** `pynwb` (Neurodata Without Borders format)
* **Visualization:** `matplotlib`, `seaborn`

## 🚀 How to Run
1.  Clone the repository.
2.  Install dependencies: `pip install aeon pynwb matplotlib`
3.  Run the notebook to download the DANDI snippet and train the classifiers.
