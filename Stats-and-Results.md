# Performance and Statistics Overview

This document provides a comprehensive overview of the performance and statistical analysis related to the hyperparameter tuning, training, and testing of our deepfake detection model. The goal is to offer insights into the methodology, performance metrics, and outcomes of our model development process.

## General Hyperparameter Dataset Statistics

- **Total Models Trained:** 270
- **Total Fake Images:** 3,000
- **Total Real Images:** 2,000
- **Data Size Before Augmentation:** 5,000 images
- **Data Size After Augmentation:** 7,500 images

## Hyperparameter Tuning Statistics

The hyperparameter tuning focused on exploring various configurations of EfficientNet architectures. A summary of the key statistics from this process is outlined below:

### EfficientNet Performance Summary

| EfficientNet | Min. Test Loss | Mean Test Loss | Std Test Loss | Max Test Acc. | Mean Test Acc. | Std Test Acc. |
|--------------|----------------|----------------|---------------|---------------|----------------|---------------|
| b0           | 0.385          | 0.959          | 1.535         | 83.60%        | 69.10%         | 8.60%         |
| b4           | 0.39           | 1.086          | 1.806         | 82.70%        | 68.10%         | 7.90%         |
| b5           | 0.391          | 0.98           | 1.585         | 83.50%        | 69.00%         | 8.60%         |
| b7           | 0.36           | 0.977          | 1.606         | 83.90%        | 69.60%         | 8.40%         |

### Overall Performance Data

| Metric          | Mean Values | Minimum Values | Maximum Values |
|-----------------|-------------|----------------|----------------|
| Train Loss      | 0.976       | 0.279          | 12.522         |
| Test Loss       | 0.995       | 0.36           | 12.5           |
| Train Accuracy  | 70.50%      | 59.80%         | 88.20%         |
| Test Accuracy   | 69.00%      | 56.30%         | 83.90%         |

## Best and Lowest Model Performances

### Best Model Performance Metrics

- **Overall Lowest Test Loss:** 0.36
- **Overall Highest Test Accuracy:** 83.90%
- **EfficientNet Variant:** b7
- **Optimizer:** SGD
- **Batch Size:** 8
- **Learning Rate:** 0.1
- **Train Loss:** 0.304
- **Test Loss:** 0.36
- **Train Accuracy:** 86.40%
- **Test Accuracy:** 83.90%
- **Model Training Time:** 84.87 mins

### Lowest Performing Model

- **EfficientNet Variant:** b0
- **Optimizer:** Adam
- **Batch Size:** 8
- **Reg. Lambda:** 0.1
- **Resize:** 224x224
- **Learning Rate:** 0.1
- **Train Loss:** 0.67
- **Test Loss:** 0.688
- **Train Accuracy:** 60.70%
- **Test Accuracy:** 56.30%
- **Training Time:** 6.52 mins

## Time-related Statistics

- **Total Time Taken:** 7742.69 mins (~5.3 days)
- **Maximum Time Taken by a Model:** 85.39 mins
- **Minimum Time Taken by a Model:** 1.86 mins
- **Average Time Taken:** 28.68 mins  

## Test Dataset Evaluation

Our model was evaluated on the test dataset using two approaches:

| Approach                        | Accuracy | Precision | Recall | True Negative Rate |
|---------------------------------|----------|-----------|--------|--------------------|
| Balanced Fake-to-Real Ratio (1.5:1) | 80.82%   | 80.97%    | 88.93% | 68.66%             |
| Whole Test Dataset              | 83.71%   | 94.03%    | 86.34% | 68.66%             |

### Confusion Matrix
<table>
  <tr>
    <td>
      <img src="https://github.com/suvanbalu/Deepfake-Detection-Microservice/assets/46626983/91780e93-ef05-4a47-8b33-935a86fe1e4c" alt="CM 1" width="500"/>
    </td>
    <td>
      <img src="https://github.com/suvanbalu/Deepfake-Detection-Microservice/assets/46626983/15008553-522a-43c3-8665-c57d803e8d7f" alt="CM 2" width="500"/>
    </td>
  </tr>
</table>

These results validate the model's effectiveness in accurately detecting deepfake content under varied test conditions.

## Conclusion

The statistical analysis and test outcomes underscore the robustness and reliability of our deepfake detection model. Through meticulous hyperparameter tuning and targeted training strategies, we have achieved significant accuracy and precision in identifying deepfake videos, positioning this model as a potent tool in the ongoing effort to combat digital misinformation

