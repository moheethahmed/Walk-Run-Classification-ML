
# Walk and Run Classification Using Machine Learning

## Project Overview

This project focuses on classifying human physical activities into **Walking** and **Running** using wrist-based motion sensor data. Machine learning classification algorithms are used to analyze accelerometer and gyroscope measurements and identify patterns associated with each activity.

## Problem Statement

The objective is to build a machine learning model that can accurately distinguish between walking and running based on wrist movement sensor readings.

## Dataset

The project uses the **Run or Walk Reduced Dataset**, containing wrist-based motion sensor measurements.

The dataset includes the following attributes:

| Attribute | Description |
|---|---|
| date | Date of data collection |
| time | Time of data collection |
| username | User identifier |
| wrist | Wrist used for data collection |
| activity | Target variable (0 = Walking, 1 = Running) |
| acceleration_x | X-axis accelerometer reading |
| acceleration_y | Y-axis accelerometer reading |
| acceleration_z | Z-axis accelerometer reading |
| gyro_x | X-axis gyroscope reading |
| gyro_y | Y-axis gyroscope reading |
| gyro_z | Z-axis gyroscope reading |

## Technologies Used

- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn
- Jupyter Notebook

## Project Workflow

1. Data loading and understanding
2. Exploratory Data Analysis (EDA)
3. Data cleaning and preprocessing
4. Feature selection
5. Training and testing data preparation
6. Machine learning model development
7. Model evaluation and comparison
8. Final model selection and conclusion

## Machine Learning Algorithms

The following classification algorithms are explored:

- Logistic Regression
- Decision Tree Classifier
- Random Forest Classifier
- K-Nearest Neighbors (KNN)
- Linear Support Vector Machine (SVM)
- Multi-Layer Perceptron (MLP) Neural Network

## Evaluation Metrics

The models are evaluated using:

- Accuracy
- Precision
- Recall
- F1-score
- ROC-AUC
- Confusion Matrix

## Project Structure

```text
Walk-Run-Classification-ML/
│
├── PRCP-1013-WalkRunClass.ipynb
├── README.md
├── requirements.txt
│
├── images/
│   ├── activity_distribution.png
│   ├── correlation_heatmap.png
│   └── confusion_matrix.png
│
└── data/
    └── README.md
```

## Results and Conclusion

The project compares multiple machine learning classification algorithms to identify the most suitable model for distinguishing walking from running activities. The final model should be selected based on its evaluation performance, particularly the F1-score and ROC-AUC.

The project demonstrates how accelerometer and gyroscope sensor data can be used for human activity recognition through machine learning.
<img width="584" height="384" alt="image" src="https://github.com/user-attachments/assets/2287bbc0-bced-486e-bf8a-4e2b6ab6ddbe" />
<img width="1383" height="1184" alt="image" src="https://github.com/user-attachments/assets/2a14c6ae-8d63-4c37-a34c-186b21eccc6b" />
<img width="1369" height="1184" alt="image" src="https://github.com/user-attachments/assets/f68a1a87-3c83-4274-8587-19a797df05cd" />
<img width="934" height="684" alt="image" src="https://github.com/user-attachments/assets/48298362-2565-4076-9705-0fe8cdd978b3" />
<img width="684" height="384" alt="image" src="https://github.com/user-attachments/assets/df83fbc4-94c0-407c-9ea8-2c1175fa406a" />
<img width="1280" height="584" alt="image" src="https://github.com/user-attachments/assets/bd120794-c8d8-49f4-b6da-f82906a69b61" />
<img width="578" height="484" alt="image" src="https://github.com/user-attachments/assets/533f1862-264c-413b-9079-65290d979882" />
<img width="459" height="464" alt="image" src="https://github.com/user-attachments/assets/e31d90a5-d195-4211-92b6-f2e8c268c999" />

## Future Improvements

- Evaluate the model using data from multiple users.
- Apply hyperparameter tuning and cross-validation.
- Explore additional feature engineering techniques.
- Test the model on real-time sensor data.

## Author

**Shaik Moheeth Ahmed**

B.Tech – Computer Science Engineering (AI & ML)
