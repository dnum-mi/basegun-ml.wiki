Welcome to the Basegun-ml wiki!
Basegun-ml repo contains all research code based on Machine Learning (ML) used in [Basegun app](https://github.com/datalab-mi/Basegun), a tool for helping at the identification and legal categorization of firearms in France.

# Classification

## General explanations
The classification algorithm aims at categorizing any firearm in a family representing generally its mechanism. This classification is based on descriptive, objective criteria which are independant from legal classification.

The output of a classification model applied on a image is a array size `number of classes` which contains for each class the probability that this image is of this class = the **confidence score**. For instance if we have 5 classes, the output [0.1, 0.2, 0.5, 0.05, 0.15] means that the algorithm thinks:
* there is 10% chance this image is of class 1
* there is 20% chance this image is of class 2
* etc.
Consequently, in this example we consider the image of probably of class 3, since it's the class with highest confidence score.

In Basegun app, in order to deliver an information easily understandable by the user:
* we **only return the name and confidence score of the class with the highest score**.

## Our researches
* [[General research on image classification | Classification-research]]
* Trainings of March 2022 on Dataset v0
* [[Trainings of March 2023 on Dataset v1 | Classification-training-v1]]

# Measure of firearm's length
[Repo here](https://github.com/datalab-mi/Basegun-measure)