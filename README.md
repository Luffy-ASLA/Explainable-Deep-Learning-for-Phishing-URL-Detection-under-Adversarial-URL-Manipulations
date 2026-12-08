# Explainable-Deep-Learning-for-Phishing-URL-Detection-under-Adversarial-URL-Manipulations
# Explainable Deep Learning for Phishing URL Detection under Adversarial URL Manipulations

Goal of Our Work

The goal of this project is to design and evaluate explainable deep learning detectors for phishing URLs and to test their robustness against adversarial URL manipulations. Specifically, we test whether feature attributions (Integrated Gradients) reveal that models rely on easily manipulable URL components (keywords, subdomains, look-alike characters), and whether this reliance predicts how much detection performance degrades under bounded manipulations such as homoglyph substitution, subdomain insertion and keyword injection. We benchmark TF-IDF + logistic regression and MLP baselines against neural models (character-level 1D-CNN, compact Transformer) using PR-AUC, F1, Recall and FPR under a leakage-free, domain-grouped split with three random seeds, and evaluate adversarial training as a mitigation, including its cost on clean data.

## Dataset

PhiUSIIL Phishing URL Dataset (Prasad & Chandra, 2024), UCI Machine Learning Repository, id 967, CC BY 4.0.
Only the raw `URL` string is used for neural models; page-derived features are excluded to avoid leakage. Labels are inverted so that phishing = positive class.
