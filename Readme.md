# 📁 University Project Reports

A collection of academic project reports completed during my studies at Aalto University, covering machine learning, Bayesian statistics, and deep learning for signal processing.

---

## 📄 Projects

### 🔊 Audio Watermarking Using Deep Learning
**Course:** Bachelor's Thesis — Electronics and Electrical Engineering (Information Technology)

A literature study comparing five state-of-the-art deep learning-based audio watermarking systems: **RobustDNN**, **WavMark**, **MaskMark**, **AudioSeal**, and **SilentCipher**. The study evaluates each method across imperceptibility, robustness, capacity, and real-time feasibility.

**Key findings:**
- SilentCipher achieves near-perfect robustness (~99.59% accuracy) and supports real-time processing
- MaskMark offers the highest capacity (256 bps) with excellent perceptual quality (PESQ 4.59)
- AudioSeal is best suited for localized detection of AI-generated content
- No single method dominates all metrics — trade-offs exist between imperceptibility, robustness, and capacity

**Topics:** Deep Learning, Neural Networks, Audio Signal Processing, Digital Watermarking, U-Net, Invertible Neural Networks

---

### 🦠 Bayesian Analysis of SARS-CoV-2 PCR Test Outcomes Across Clinics
**Course:** Bayesian Data Analysis

A Bayesian modeling project analyzing 15,223 SARS-CoV-2 PCR test records from the Children's Hospital of Philadelphia (CHOP), collected during the first 100 days of the pandemic. Two Bayesian logistic regression models were compared: a non-hierarchical baseline and a hierarchical model with clinic-level random intercepts across 88 clinics.

**Key findings:**
- PCR cycle threshold (Ct value) is by far the strongest predictor of a positive result
- Pandemic day shows a negative time trend — positivity decreased as the early pandemic progressed
- Substantial between-clinic variability justified the hierarchical approach
- The hierarchical model provided better calibration and uncertainty estimates

**Tools:** R, brms, Stan, LOO cross-validation, posterior predictive checks

**Topics:** Bayesian Statistics, Hierarchical Modeling, Logistic Regression, Epidemiology

---

### 🔤 Classification of Handwritten Greek Letters
**Course:** Machine Learning

A machine learning classification project on the GCDB (Greek Character Database) dataset of 240 handwritten Greek letter images (24 classes, 10 images/class). Logistic Regression was applied both on the raw pixel data and on PCA-reduced features.

**Key findings:**
- Baseline Logistic Regression on raw features achieved 48.61% accuracy
- PCA reduction to 35 components significantly degraded performance (6.94%), likely due to the very small dataset and high visual similarity between certain Greek letters
- Dataset size (only 10 images/class) was the primary limiting factor

**Tools:** Python, scikit-learn, NumPy, PIL, Matplotlib, Seaborn

**Topics:** PCA, Logistic Regression, Multiclass Classification, Dimensionality Reduction, Computer Vision

---

## 🛠️ Skills Demonstrated

| Area | Technologies |
|---|---|
| Deep Learning | PyTorch, Neural Networks, Audio Processing |
| Bayesian Statistics | R, brms, Stan, MCMC |
| Machine Learning | Python, scikit-learn, PCA, Logistic Regression |
| Data Analysis | Exploratory analysis, model evaluation, diagnostics |

---

## 👤 Author

**Matti Samuel Mikkola**  