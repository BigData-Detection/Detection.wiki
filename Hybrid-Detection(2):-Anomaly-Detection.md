# What is Anomaly Detection
It is a method of detecting data that deviates from conventional usage patterns by suspecting it as an attack. Anomaly detection is intended to be implemented through classification. Using Train data, which will be the basis for Anomaly detection, we classify suspected and normal data. It is unknown that Anomaly detection is any attack because it is not detecting known attacks, but rather suspecting and detecting data that appears different from normal data away from conventional patterns.

## Purpose
- Change Discovery <br>
ex) discovery of new customer segments, development of insurance products, and segmentation are required.
- Fault Discovery <br>
ex) Equipment with increasing defect rate, fixed detection, etc. 
- Novelty Detection: To find something new. <br>
ex) Detect new intrusion patterns in security 
- Noise Removal: removing noise <br>
ex) Remove characters from extreme values that have no misentered values or representativeness

## Concepts and Attributes 
'anomaly' is often the opposite of 'normal', and the definition of 'normal' must be taken first. Since the concept of 'normal' can be defined differently depending on the problem in the domain, the concept of 'anomaly' can all be defined differently. <br>

While Classification is to find a boundary that can distinguish between two classes, Anomaly Detection is to find a set of data that is not ideal considering multiple classes.<br>

![Difference](https://user-images.githubusercontent.com/65495429/121763871-30328d00-cb7a-11eb-8335-3e6c5c0ebe5a.PNG)


Abnormal values are values that do not follow normal patterns within the data. The following figure shows the difference between outliers and noise. We can see that the outliers are significantly out of the distribution of the data. On the other hand, we can see that noise is a value that does not deviate significantly from the distribution of the entire data. <br>

Because noise interferes with normal analysis, it undergoes a denoising process that eliminates unnecessary objects or components in the pre-analysis phase. <br>

Novelty detection exists as a related field similar to anomaly detection. We aim to find new patterns that have not been discovered so far. The difference with anomaly detection is that the found pattern is included in the top. The relevant information will be addressed later. <br>

Abnormal detection is also studied in the Time-Series field, which has the characteristics of time. Given time as a contextual variable, the special nature of the anomaly detection problem is as follows. <br>

- In time series data, there is a continuity of time so that a particular point is greatly influenced by values before and after that point. In general, we need to proceed with the analysis by properly selecting Window Size for time. On the other hand, in general data, we can assume the independence of the properties and detect anomalies because they are not affected by temporal properties.
- It is classified according to whether it aims to find abnormal time points in time series data or to find patterns of abnormal changes.
- It is classified as supervised vs unsupervised learning based on whether labels for anomalies in historical data are available.

## Multiple elements of anomaly detection
### Properties of Input Data
The applicable anomaly detection techniques also vary depending on the nature of the variables in the data. Most statistical models can only be applied to continuous or categorical data. Furthermore, k-NN-based techniques require additional definitions of distance between observations. In particular, there is a problem that most statistical techniques requiring raw material values are difficult to apply, given only the distance between data observations in the form of a distance matrix or similarity matrix instead of the actual value of the data. Furthermore, the characteristics of the input data are classified according to whether the characteristics of the data correlate with each other. <br>

![KNN](https://user-images.githubusercontent.com/65495429/121763930-ad5e0200-cb7a-11eb-82b5-7891ddd2a115.PNG)

### Types of Anomaly
#### Point Anomaly
This is when one observation in the data is considered strange for the rest. The following illustration shows that points O1 and O2 are points that do not belong to a typical region, such as points within regions C1 and C2. <br>

![pointAnomaly](https://user-images.githubusercontent.com/65495429/121763979-0af24e80-cb7b-11eb-9a38-79ef8783e7b0.PNG)


#### Contextual Anomaly
This refers to cases in which data observations are considered strange in a particular context. Abnormalities should be judged by the value of the behavior variable in a particular context. Contextual anomalies are most commonly found in time series data and spatial data. The following picture is an example. It is understandable that the temperature is low in winter, but it would be very strange that summer temperatures are similar to winter temperatures. <br>

![contextualAnomaly](https://user-images.githubusercontent.com/65495429/121763993-29584a00-cb7b-11eb-8dd7-9b42776b125d.PNG)

### Labeling
Labels indicate whether the data are above the observed value. Labeling the entire training data for exactly anomalies is extremely challenging. In particular, it is more difficult to classify all kinds of course. Furthermore, when anomalies occur very rarely or new kinds of anomalies emerge, it is virtually impossible to obtain observations classified as new kinds of anomalies. Therefore, it is necessary to deal with unlabeled data, and it is divided into three categories depending on how much it is covered. <br>
1. Supervised Anomaly Detection <br>
2. Semi-Supervised Anomaly Detection <br>
3. Unsupervised Anomaly Detection <br<

### Output value of the detection model
The output of the anomaly detection model is used to determine whether each observation is abnormal. Mainly used methods include calculating the Anomaly Score with order of magnitude for each object and labeling it normal or above. If you use an anomaly score, you must give a specific threshold to distinguish between normal and abnormal. This threshold decision is an area that should be established by the analyst based on domain knowledge. On the other hand, the labeling scheme allows the analyst to adjust the parameter or hyperparameter values of the model to indirectly change the boundary between abnormal and normal.

