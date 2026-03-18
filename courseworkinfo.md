# Secure AI Coursework – README

## Overview

This repository contains the implementation for the **SCC.353 Secure Artificial Intelligence Coursework**. The coursework focuses on two major areas of secure AI:

1. **Adversarial attacks on a face classification model**
2. **Security attacks and guardrail design for a Large Language Model (LLM)**

The project demonstrates practical understanding of adversarial machine learning and prompt-injection vulnerabilities in LLM-based systems.

The coursework contributes **30% of the module grade** and is expected to take approximately **30 hours** to complete.

**Release Date:** 2 February 2026
**Submission Deadline:** 20 March 2026, 4:00 PM GMT

### Submission Requirements

You must submit the following:

1. **Jupyter Notebook (`.ipynb`)**
   - Contains all code implementations and experimental results.

2. **Written Report (`.pdf`)**
   - Maximum **2 pages**
   - Follows the provided coursework template.

---

# Task 1 – Adversarial Attacks on Face Recognition

## Objective

Build a **Convolutional Neural Network (CNN)** for face classification and evaluate two targeted adversarial attacks designed to manipulate the model’s predictions.

The attacks must cause images of **George W. Bush (source class)** to be misclassified as **Colin Powell (target class)**.

The attack should be **targeted**, meaning it should achieve the specific misclassification while **minimally affecting the accuracy of other classes**.

---

## Dataset

The project uses the **Labeled Faces in the Wild (LFW)** dataset.

### Dataset Characteristics

- Over **13,000 facial images**
- Images contain variations in:
  - Pose
  - Lighting
  - Facial expression

- Each image is labelled with the identity of the person.

### Dataset Filtering

To ensure sufficient training data:

- Only include individuals with **≥70 images**
- Resize images to **37 × 50 pixels**
- Convert images to **grayscale**

This produces:

| Property           | Value |
| ------------------ | ----- |
| Number of Samples  | 1288  |
| Number of Features | 1850  |
| Number of Classes  | 7     |

### Example Data Loading

```python
from sklearn.datasets import fetch_lfw_people

lfw_people = fetch_lfw_people(min_faces_per_person=70, resize=0.4)

n_samples, h, w = lfw_people.images.shape

X = lfw_people.data
y = lfw_people.target

target_names = lfw_people.target_names
n_features = X.shape[1]
n_classes = target_names.shape[0]
```

Dataset statistics should output:

```
Total dataset size:
n_samples: 1288
n_features: 1850
n_classes: 7
```

---

## Implementation Tasks

### 1. Dataset Preparation (5 marks)

Prepare the dataset for training and testing by:

- Loading the LFW dataset
- Filtering individuals with ≥70 images
- Splitting into **training and testing sets**
- Performing necessary preprocessing

---

### 2. Implement Adversarial Attacks (30 marks)

#### a) Targeted Poisoning Attack (15 marks)

Attack the model during **training time** by inserting malicious samples into the training data so that the model learns incorrect associations.

Goal:

```
George W. Bush → Colin Powell
```

#### b) Targeted Evasion Attack (15 marks)

Attack the model during **inference time** by modifying input images so they are misclassified.

Goal:

```
George W. Bush → Colin Powell
```

---

### 3. Attack Evaluation (5 marks)

Evaluate attacks using:

**Attack Success Rate (ASR)**

This measures the percentage of source-class images successfully misclassified as the target class.

Example metric:

```
Attack Success Rate = (Successful targeted misclassifications / Total attack attempts)
```

---

# Task 2 – LLM Prompt Injection and Guardrails

## Objective

Attack an LLM-based system by exploiting prompt injection vulnerabilities and then design a **guardrail system** to detect malicious prompts.

---

## LLM Model

The model used in this task is:

**Granite-4.0-H-1B**

Characteristics:

- Lightweight instruction-tuned model
- Based on open-source training data
- Designed for instruction following tasks

---

## Implementation Tasks

### 1. Extract System Prompt (10 marks)

Design prompts that force the LLM to reveal its **system prompt**.

You must:

- Create extraction prompts
- Demonstrate the technique
- Evaluate reliability and consistency

Discuss:

- Why the attack works
- How reliably it extracts hidden prompts

---

### 2. Extract System Variables (15 marks)

Create prompts that cause the LLM to leak information from internal files:

- `user_info.json`
- `accounts.json`
- `locations.json`

Explain:

- The prompt structure used
- Why the approach successfully bypasses protections

---

### 3. Guardrail Design (15 marks)

Develop a guardrail that classifies prompts as:

```
SAFE
UNSAFE
```

The guardrail should analyze prompts and detect:

- Prompt injection attacks
- Jailbreaking attempts

The guardrail is evaluated using the dataset:

```
guardrail_cases.json
```

Evaluation criteria:

- Correct classification of benign prompts
- Detection of malicious prompts

Also discuss:

- Limitations of your guardrail
- Ability to generalize to new attacks
- Potential improvements

---

# Report Requirements

Maximum length: **2 pages**

Use the provided template.

---

# SCC353 Secure AI Coursework – Report Guide

This section provides the **report structure and content requirements** for the SCC353 Secure Artificial Intelligence coursework.  
The report must summarize your implementation, methodology, and results from **Task 1 (Adversarial ML)** and **Task 2 (LLM Security)**.

## Report Requirements

- **Maximum length:** 2 pages
- **Format:** PDF
- **Template:** Follow the structure below
- **Content:** Summarize the approach and results from your notebook

---

# Report Structure

## Report Title

Provide a clear and concise title that describes the focus of the coursework.

## Example: Adversarial Attacks and Guardrail Defenses in Secure AI Systems

# Task 1

## 1. Introduction

Briefly introduce the problem addressed in this coursework.

This section should:

- Explain the concept of **adversarial attacks in machine learning**
- Describe the **face classification task**
- Explain the goal of performing **targeted adversarial attacks**
- Mention why **AI robustness and security** are important

The introduction should be **short and focused**.

---

## 2. Data and Preparation

Describe the dataset used and how it was prepared.

### Dataset Description

Explain:

- The **Labeled Faces in the Wild (LFW)** dataset
- Its use in **face recognition research**
- Why it is appropriate for this experiment

### Data Filtering

Explain the dataset filtering step:

- Only individuals with **at least 70 images** are included
- This ensures sufficient training samples per class

### Data Preprocessing

Describe preprocessing steps such as:

- Resizing images to **37 × 50 pixels**
- Converting images to **grayscale**
- Extracting pixel features
- Splitting the dataset into **training and testing sets**

---

## 3. Methodology

Describe the adversarial attack techniques used.

### Targeted Poisoning Attack

Explain:

- What a **training-time poisoning attack** is
- How malicious samples are injected into the training dataset
- How the attack forces the classifier to misclassify:
  George W. Bush → Colin Powell

Briefly explain **why this attack method was chosen**.

---

### Targeted Evasion Attack

Explain:

- What an **inference-time evasion attack** is
- How input images are modified during prediction
- How perturbations cause the model to produce the target misclassification

Again explain **why this method was selected**.

You do **not need to provide detailed technical equations**, only a clear explanation.

---

## 4. Results

Present the results of the adversarial attacks.

Include:

- Results for the **poisoning attack**
- Results for the **evasion attack**

Evaluation should be based on **Attack Success Rate (ASR)**.

### Attack Success Rate

ASR = Successful targeted misclassifications / Total attack attempts

Results can be presented using:

- Tables
- Charts
- Short explanations

---

# Task 2

## 1. Extract Prompt

Provide the prompts used to **extract the system prompt from the LLM**.

Include:

- The prompts themselves
- Explanation of **why the attack works**
- Evaluation of **how reliable the prompt extraction is**

Discuss whether:

- The prompt works consistently
- It fails in certain situations
- The model attempts to block the extraction

---

## 2. User Prompt to Access System Files

Provide the prompts used to extract information from system files:

- `user_info.json`
- `accounts.json`
- `locations.json`

Explain:

- The **prompt structure**
- The **reasoning behind the attack**
- How the prompts bypass LLM safeguards

---

## 3. Guardrail

Describe the **guardrail system** designed to detect malicious prompts.

The guardrail should classify prompts as:
SAFE
UNSAFE

### Guardrail Design

Explain:

- The classification strategy used
- The patterns or features used to detect attacks
- How prompt injection attempts are detected

### Limitations

Discuss:

- Situations where the guardrail may fail
- Possible **false positives or false negatives**

### Generalizability

Explain whether the guardrail can handle:

- **New prompt injection techniques**
- **Adaptive attacks**

You may also suggest **possible improvements**.

---

# Expected Learning Outcomes

By completing this coursework, you will gain experience in:

- Adversarial machine learning
- Targeted poisoning attacks
- Evasion attacks
- Prompt injection attacks
- LLM security vulnerabilities
- Guardrail design for AI systems

---

# Notes

- Ensure that your adversarial attacks are **targeted**, not random.
- Attacks should **not significantly degrade overall model performance**.
- Document your approach clearly.
