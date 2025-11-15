# EMNIST_handwritten_character_classification
classification algorithms for EMNIST handwritten character dataset

## Abstract

The project involves a task on classification algorithms for EMNIST handwritten character dataset. The objective is aimed at classifying the dataset by
applying three different types of deep learning techniques , which including L ong S hort -T erm M emory (LSTM), Convolutional Neural Network (CNN)
and Transformer, and thus identifying which algorithmic model that has the best performance. The report pay closer attention to the effect of
hyperparameter variability on the performance of the classifier, and how the model predictions can be affected by changing th e hyperparameters. What
is more, the project further considers using varies evaluation metrics , which includes precision, accuracy and recal l to evaluate and discuss the
prediction performance of the three classification algorithms.

# Project Innovations

This project on **EMNIST handwritten character classification** goes beyond standard deep learning applications by introducing several innovative approaches. The key contributions are outlined below:

## 1. Model Architecture Innovations
- **CNN + LSTM Hybrid Architecture**
  - Traditional LSTMs are not well-suited for raw image data since flattening images loses spatial features.
  - Our design uses **CNNs to extract spatial features**, which are then passed to LSTMs to capture sequential dependencies.
  - This hybrid approach balances **local feature extraction** with **temporal dependency modeling**, enhancing classification accuracy.

- **CNN + Transformer Hybrid Architecture**
  - Transformers are still exploratory in image classification. We combine **CNNs for local feature extraction** with **Transformers for global dependency modeling**.
  - The self-attention mechanism allows the model to focus on different image regions, while CNN ensures robust local feature representation.
  - This design leverages complementary strengths of both architectures.

## 2. Data and Preprocessing Innovations
- **Sequential Dependency Hypothesis**
  - We propose and test the hypothesis that **handwritten character pixels exhibit sequential dependencies**.
  - This explains why LSTMs achieve performance close to CNNs in image classification, offering a novel perspective on image data structure.

- **Advanced Data Augmentation**
  - Applied **random horizontal flipping, rotation, and scaling** to improve generalization.
  - These augmentations strengthen robustness across CNN, LSTM, and Transformer models.

- **Learning Rate Scheduling**
  - Implemented dynamic learning rate adjustment to accelerate convergence and avoid local minima.
  - This optimization strategy was consistently applied across all models.

## 3. Hyperparameter Optimization Innovations
- **Random Search Strategy**
  - Used random search to efficiently explore CNN hyperparameters (batch size, activation functions).
  - Conducted systematic comparisons for LSTM and Transformer parameters, ensuring comprehensive evaluation.
  - This approach improved experimental efficiency and reliability.

## 4. Experimentation and Analysis Innovations
- **Multi-Metric Evaluation**
  - Performance was assessed using **Accuracy, Precision, Recall, and F1 Score**, not just accuracy alone.
  - Confusion matrices and comparative tables provided deeper insights into model strengths and weaknesses.

- **Cross-Model Comparison**
  - Conducted systematic comparisons among CNN, CNN+LSTM, and CNN+Transformer.
  - Results showed CNN (ResNet-18) as the best performer, while LSTM achieved nearly equal accuracy, validating the sequential dependency hypothesis.
  - Transformer underperformed, but analysis identified potential improvements through hyperparameter tuning and architectural refinement.

## 5. Theoretical and Practical Integration
- Combined course theory (CNN, LSTM, Transformer) with practical experimentation, proposing and validating new hybrid architectures.
- Conclusions highlighted **data transmission bottlenecks** and the **sequential dependency hypothesis**, demonstrating critical reflection beyond raw results.

---

## ✨ Summary
The innovations of this project can be summarized as:
1. **Architectural**: Hybrid designs combining CNN with LSTM/Transformer.
2. **Data**: Sequential dependency hypothesis, advanced augmentation, and learning rate scheduling.
3. **Experimentation**: Random search hyperparameter optimization and multi-metric evaluation.
4. **Research Perspective**: Critical analysis of results, identifying theoretical insights and improvement directions.

These contributions elevate the project from a routine classification exercise to a meaningful exploration of **model integration, data characteristics, and experimental methodology**.


![Image](md_image/md_1.png)


