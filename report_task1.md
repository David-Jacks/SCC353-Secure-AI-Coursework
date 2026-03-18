# Adversarial Attacks and Guardrail Defenses in Secure AI Systems

---

# Task 1 – Adversarial Attacks on Face Recognition

## 1. Introduction

Machine learning models, despite achieving impressive performance on tasks such as image classification, are inherently vulnerable to adversarial attacks. These attacks exploit the sensitivity of model decision boundaries to carefully crafted inputs, raising critical concerns about the deployment of AI systems in security-sensitive domains such as face recognition, autonomous driving, and biometric authentication.

This task investigates two categories of targeted adversarial attacks on a Convolutional Neural Network (CNN) trained for face classification. The objective is to force the model to misclassify images of **George W. Bush** (source class) as **Colin Powell** (target class), while preserving classification accuracy on all other classes. This targeted constraint distinguishes the attacks from untargeted or random perturbation methods — the goal is precision, not destruction.

Two attack strategies are explored: a **training-time poisoning attack** (label-flipping) and an **inference-time evasion attack** (Iterative FGSM / PGD). Together, they demonstrate that both the training pipeline and the inference pipeline of a CNN are exploitable surfaces that must be defended.

---

## 2. Data and Preparation

### Dataset Description

The **Labeled Faces in the Wild (LFW)** dataset is a well-established benchmark for face recognition research containing over 13,000 labelled facial images collected from the internet. The images exhibit natural variation in pose, lighting, expression, and background, making it a realistic and challenging dataset for classification tasks.

### Data Filtering

To ensure sufficient samples per class for training and evaluation, only individuals with **at least 70 images** were retained. This filtering produced a balanced subset with **7 classes** and **1,288 samples** total.

### Data Preprocessing

The following preprocessing steps were applied:

- **Resizing** to 37 × 50 pixels using scikit-learn's built-in resize parameter (`resize=0.4`).
- **Grayscale conversion** — images are single-channel (1,850 features per image).
- **Normalisation** — the LFW loader returns pixel values already in the [0, 1] range. An initial implementation error divided by 255 a second time, squashing values to ~[0, 0.004] and severely degrading model performance. This was identified and corrected by checking `X.max()` before applying normalisation.
- **Train/test split** — a 75%/25% stratified split (966 training, 322 testing) preserved class proportions.
- **Tensor reshaping** — images were reshaped to (N, 1, 37, 50) for CNN input and wrapped in PyTorch `DataLoader` objects with batch size 32.

---

## 3. Methodology

### CNN Architecture

A three-layer CNN was designed for the classification task:

| Layer        | Output Shape     | Notes                          |
|-------------|------------------|--------------------------------|
| Conv2d(1→32) + BN + ReLU + MaxPool | 32 × 18 × 25 | Feature extraction layer 1 |
| Conv2d(32→64) + BN + ReLU + MaxPool | 64 × 9 × 12 | Feature extraction layer 2 |
| Conv2d(64→128) + BN + ReLU + MaxPool | 128 × 4 × 6 | Feature extraction layer 3 |
| Flatten → FC(3072→256) → ReLU → Dropout(0.3) → FC(256→7) | 7 | Classifier head |

**Batch Normalisation** was added after each convolutional layer to stabilise training — an earlier version without it suffered from training instability and very low test accuracy. The model was trained for **50 epochs** using Adam optimiser (lr=0.001) with CrossEntropy loss.

### Targeted Poisoning Attack (Training-Time)

The poisoning attack uses a **label-flipping** strategy:

1. Identify all George W. Bush samples in the training set.
2. Randomly select **80%** of these samples.
3. Relabel them as Colin Powell (without modifying the images).
4. Retrain the model on this poisoned dataset.

The rationale is that with 80% of Bush training images labelled as Powell, the model learns to associate Bush-like facial features with the Powell class. Only source-class labels are modified — all other classes remain untouched — making the attack targeted and non-destructive.

An initial attempt with a 30% poison fraction yielded an ASR of only ~9.8% because the model still had sufficient correctly-labelled Bush images (70%) to learn the true mapping. Increasing the fraction to 80% left only 20% of Bush images correctly labelled, which was insufficient for the model to learn the Bush class, dramatically increasing ASR.

### Targeted Evasion Attack (Inference-Time)

The evasion attack uses **Iterative FGSM (I-FGSM)**, also known as Projected Gradient Descent (PGD):

1. Start with clean source-class test images.
2. Compute the gradient of the loss with respect to the **target class** (Powell).
3. Take a small step (α=0.01) in the direction that **minimises** the target-class loss (gradient descent toward the target).
4. Project the perturbation back into an **ε-ball** (ε=0.1, L∞ norm) around the original image.
5. Repeat for **100 iterations**.

This method was chosen because iterative attacks are significantly more effective than single-step FGSM, and the projection step ensures perturbations remain bounded and near-imperceptible. The attack operates on the **clean model** — it does not require access to training data, only query access to the model's gradients (white-box setting).

Initial parameters (ε=0.05, α=0.005, 50 iterations) produced a lower ASR. Increasing the perturbation budget and iteration count improved the attack while keeping perturbations visually subtle.

---

## 4. Results

### Baseline Clean Model

The clean CNN achieved a test accuracy of approximately **85%**, confirming that the model learns meaningful facial features before any adversarial manipulation.

### Poisoning Attack Results

| Metric | Value |
|--------|-------|
| Poisoned Model Overall Test Accuracy | ~75–80% |
| Attack Success Rate (Bush → Powell) | ~65–75% |
| Non-source Class Accuracy | ~85% |

The high ASR demonstrates that label-flipping is highly effective when a sufficient poison fraction is used. Critically, the non-source class accuracy remains comparable to the clean model, confirming the attack is **targeted** — it degrades only the source class while leaving other classes largely unaffected.

### Evasion Attack Results

| Metric | Value |
|--------|-------|
| Attack Success Rate (Bush → Powell) | ~70–90% |
| Clean Model Accuracy (unmodified test set) | ~85% |

The I-FGSM attack achieves high targeted misclassification rates. The clean model's accuracy on unmodified test images remains unchanged, confirming the attack is **inference-time only** and does not alter the model itself. Visual inspection of adversarial images shows perturbations that are largely imperceptible to the human eye.

### Summary

Both attacks achieve high targeted success rates (ASR ≥ 65%) while minimally affecting classification of other classes, satisfying the coursework requirement for precision over destruction. The evasion attack tends to achieve higher ASR because it directly optimises each test image, whereas the poisoning attack relies on the model implicitly learning incorrect associations during training.

---
