# Network Anomaly Detection Using Gaussian Probability

## Overview

An unsupervised machine learning project that identifies potentially malicious network traffic by learning the statistical characteristics of normal network activity.

The system uses a Gaussian probability model to estimate how likely a network observation is under the learned normal traffic distribution. Observations with sufficiently low log probability are classified as anomalies.

## Objectives

- Detect anomalous network traffic using normal traffic for model training.
- Apply numerical scaling and categorical feature encoding.
- Estimate feature-wise Gaussian distributions.
- Select an anomaly detection threshold using validation data.
- Evaluate detection performance on a separate test dataset.

## Methodology

The project follows these steps:

1. **Data preparation:** Separate normal and attack traffic.
2. **Validation split:** Reserve normal and attack observations for threshold selection.
3. **Preprocessing:** Apply one-hot encoding to categorical features and standardization to numerical features.
4. **Feature selection:** Remove zero-variance features.
5. **Model estimation:** Calculate the mean and variance of each feature using normal training traffic.
6. **Anomaly scoring:** Calculate Gaussian log probabilities and combine feature scores.
7. **Threshold optimization:** Select the threshold that maximizes validation F1-score.
8. **Evaluation:** Evaluate predictions on the separate test dataset.

## Gaussian Anomaly Detection

For each feature, the model estimates its mean and variance:

\[
p(x_i)=\frac{1}{\sqrt{2\pi\sigma_i^2}}
\exp\left(-\frac{(x_i-\mu_i)^2}{2\sigma_i^2}\right)
\]

Assuming feature independence, the joint log probability is:

\[
\log p(x)=\sum_i \log p(x_i)
\]

Observations with log probabilities below the selected threshold are classified as anomalies.

## Technologies

- Python
- NumPy
- Pandas
- Scikit-learn
- Jupyter Notebook

## Repository Structure

```text
network-anomaly-detection/
├── data/
│   └── README.md
├── network_anomaly_detection.ipynb
├── requirements.txt
├── .gitignore
└── README.md
```

## Setup and Usage

Clone the repository:

```bash
git clone https://github.com/Muhammad4241888/machine-learning-projects.git
cd machine-learning-projects/machine-learning/network-anomaly-detection
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Obtain the required KDD dataset files and place them in the `data/` directory:

- `kdd_train.csv`
- `kdd_test.csv`

Run the notebook:

```bash
jupyter notebook network_anomaly_detection.ipynb
```

## Evaluation

The model is evaluated using:

- Accuracy
- Precision
- Recall
- F1-score
- Confusion matrix
- Classification report

## Results

The model was evaluated on the held-out test dataset.

| Metric | Score |
|---|---:|
| Accuracy | 90.90% |
| Precision | 92.49% |
| Recall | 89.07% |
| F1 Score | 90.75% |

The results show that the model can identify anomalous network
traffic while maintaining a balance between precision and recall.

## Limitations

- The model assumes statistical independence between features.
- The validation dataset contains equal numbers of normal and attack observations, which does not necessarily represent real-world traffic distributions.
- The threshold is optimized using labeled validation observations.
- A single global threshold is used for anomaly classification.
- Gaussian assumptions may not adequately represent complex network traffic distributions.

## Future Improvements

- Compare performance with Isolation Forest and One-Class SVM.
- Evaluate using a validation set with a more realistic attack distribution.
- Investigate dimensionality reduction techniques such as PCA.
- Analyze detection performance across individual attack categories.

## Author

Muhammad Danish  
Cyber Security Undergraduate  
Ghulam Ishaq Khan Institute of Engineering Sciences and Technology (GIKI)
