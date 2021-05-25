## Hybrid Detection

project from March 2020

by Lee So-eun, Kim Joo-Hyun, Kim Ye-rin

---

### INDEX

- Purpose
- Modeling![](https://www.notion.so/Hybrid-Detection-3d9ff0bfb1c64ec89e6bc44f3aeed803#c7f04eb67e3b43ecbb31d4ec2abb35ac)
- Data Collection
- Process
- Result
- Developer

---

---

### PURPOSE

The number of cyber attacks is increasing, and methods of attack are diversifying into new attacks, not existing ones. Unlike conventional attacks, new attacks are not defined in ways that cannot be recognized, causing great damage because they cannot be recognized quickly after such attacks occur. That is why we must not only analyze patterns of existing attacks, but aㅇlso identify undefined ones. So our project aims to discriminate not only existing attacks but also new undefined attacks through machine learning.

---

### Data Collection

- Misuse detection:

Train Data Set: Dataset_Misuse_AttributeSelection.csv

source:   [https://github.com/kartik18/Machine-Learning-Project](https://github.com/kartik18/Machine-Learning-Project)

- Anomaly detection:

Train Data Set: Dataset_Anomaly_AttributeSelection.csv

Source: [http://205.174.165.80/CICDataset/NSL-KDD/Dataset/](http://205.174.165.80/CICDataset/NSL-KDD/Dataset/)

Test Data Set: testData.csv

Source:  [https://github.com/kartik18/Machine-Learning-Project](https://github.com/kartik18/Machine-Learning-Project)

- Data set

-Train Data

Misuse

![Hybrid%20Detection%20c7f04eb67e3b43ecbb31d4ec2abb35ac/Untitled.png](Hybrid%20Detection%20c7f04eb67e3b43ecbb31d4ec2abb35ac/Untitled.png)

Anomaly

![Hybrid%20Detection%20c7f04eb67e3b43ecbb31d4ec2abb35ac/Untitled%201.png](Hybrid%20Detection%20c7f04eb67e3b43ecbb31d4ec2abb35ac/Untitled%201.png)

-Test Data

![Hybrid%20Detection%20c7f04eb67e3b43ecbb31d4ec2abb35ac/Untitled%202.png](Hybrid%20Detection%20c7f04eb67e3b43ecbb31d4ec2abb35ac/Untitled%202.png)

---

### Process

- Method

Generates a model to classify attacks with Misuse detection train data collected through the Classification library. **(At this time, select the optimal parameter through Grid Search. (score-based))** Put Input data into the optimal model and determine whether to attack and extract the data that is judged to be an attack. Subsequently, the normal class of data not determined by the attack is stored as a single data frame again. Generate a model to classify attacks with Anomaly detection train data collected from multiple Classification libraries. **(at this time, we select the optimal parameters via Grid Search. (score-based))** Select the best model to predict whether an attack is made through normal data and extract the suspected attack data, which is determined to be anomaly. Finally, Misuse detection and Anomaly detection print out suspected attacks and notify the user.

- Meaning

After Misuse detection, we can detect not only previously known attacks, but also modified attacks, new unknown attacks, by detecting attacks with Anomaly detection once more.

- Used Models

Accuracy is very important to determine whether a security attack is made. Therefore, we wanted to use as many different models as possible, and since the data in all columns are in real form, we selected and used suitable models for analyzing real-world data. We selected the model with the highest accuracy by applying the various parameters applicable to each model one by one through each grid search.

- scaling : standard Scaler
- classification

LogisticRegression(‘C’, ‘solver’, ‘max_iter’)

Kneighbors(‘n_neighbors’, ’weights’, ‘metric’)

DecisionTree(‘max_depth’, ‘min_samples_split’, ‘criterion’)

randomForest(‘n_estimators’, ‘max_feautres’, ‘max_depth’, ‘criterion’)

gradientBoosting(‘n_estimators’, ‘max_depth’, ‘learning_rate’, ‘subsample’, ‘max_features’)

gaussianNB(‘priors’)

---

### Result

- Misuse detection result
- Score

[Score](https://www.notion.so/7692f9916a574763b24d8350cd3e20ff)

Random Forest scored the highest score of 0.997. Therefore, normal data was extracted using Random Forest.

- Confusion matrix

[Model&Screenshot](https://www.notion.so/6d484edaa6b64c7e93ba70f920d9a1c1)

As shown on the Confusion matrix, the results were accurate except for the logistic regression.

- ROC curve
1. AUC score

![Hybrid%20Detection%20c7f04eb67e3b43ecbb31d4ec2abb35ac/Untitled%203.png](Hybrid%20Detection%20c7f04eb67e3b43ecbb31d4ec2abb35ac/Untitled%203.png)

2.  Chart

![Hybrid%20Detection%20c7f04eb67e3b43ecbb31d4ec2abb35ac/Untitled%204.png](Hybrid%20Detection%20c7f04eb67e3b43ecbb31d4ec2abb35ac/Untitled%204.png)

The results of the ROC curve also showed accurate scores except for the logistic regression. Normal Log data using Misuse detection

![Hybrid%20Detection%20c7f04eb67e3b43ecbb31d4ec2abb35ac/Untitled%205.png](Hybrid%20Detection%20c7f04eb67e3b43ecbb31d4ec2abb35ac/Untitled%205.png)

The data has 3000 rows, 36 columns.- Anomaly detection result

- score

[Score](https://www.notion.so/f9bb3a29114745e2b4958128fc0a1860)

In anomaly detection, Decision Tree get the highest score with 0.985

- Confusion matrix

[Model&Screenshot](https://www.notion.so/4200a2b231e4408cb2a3f8baadbe60b2)

On the Confusion matrix, Random Forest and Gradient Boosting produce good results. However, the best model was selected based on the score, which is not significant and is easy to use as an indicator.

- Anomaly Log data using Anomaly detection

![Hybrid%20Detection%20c7f04eb67e3b43ecbb31d4ec2abb35ac/Untitled%206.png](Hybrid%20Detection%20c7f04eb67e3b43ecbb31d4ec2abb35ac/Untitled%206.png)

The data in the index was determined to be anomaly several times, and the data values in the index were output. This extracted data can be determined by discrimination from 12 out of 3000 normal data determined by Misuse detection as data at risk of attack in Anomaly detection.

---

### Developer

- Kim Ye-rin ([k67065411@gmail.com](mailto:k67065411@gmail.com))
- Kim Joo-Hyun ([kjh99723@gmail.com](mailto:kjh99723@gmail.com))
- Lee So-Eun ([soun0715@gmail.com](mailto:soun0715@gmail.com))