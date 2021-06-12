# What is hybrid Detection
It is a combination of Misuse detection and Anomaly detection.

## purpose
After Misuse detection, we can detect not only previously known attacks, but also transformed attacks, new unknown attacks, by detecting attacks once more with Anomaly detection.

## process
We create a model that classifies attacks by misuse detection train data collected through the Classification library. (At this point, the Grid Search selects the optimal parameter. (score basis)) Input data (test data) is put into the optimal model and data is extracted to determine whether to attack or not. Afterwards, the normal class of data is saved as a single data frame. We create a model that classifies the stored data into an Anomaly detection train data collected through multiple Classification libraries (where we select the best parameter through Grid Search). (score basis)) Select Best model to predict whether to attack or not via normal data, and then extract the suspected attack data, which is determined by anomaly. Finally, we print out the suspected attack data extracted from Misuse detection and Anomaly detection and inform the user.