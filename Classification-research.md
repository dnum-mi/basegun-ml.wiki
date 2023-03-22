# Machine Learning researches for Classification

# Models

### Codes

- Pytorch [https://github.com/rwightman/pytorch-image-models/](https://github.com/rwightman/pytorch-image-models/)

### Image classification

- [Comparison performances latest models](https://paperswithcode.com/sota/image-classification-on-imagenet)
- [NoisyStudent](https://paperswithcode.com/paper/self-training-with-noisy-student-improves) (on all EfficientNets)
    - We train a "teacher" model on labelized images, then we use it to predict the class of unlabelized images. Then we train a "student" model on the mix sure images + images labelized by the teacher. Le student model then becomes teacher : it is used to re-labelize uncertian images, then we train a new student. We do that on various iterations.
    - +3% accuracy on ImageNet
➡️ **For Basegun we are afraid of model derivation, this method seems too unreliable.**
- [FixEfficientNet](https://paperswithcode.com/paper/fixing-the-train-test-resolution-discrepancy-2) (on all EfficientNets)
    - Improved the training method, which usually takes a random crop of the input image to train while for test/inference images we take the middle crop of the image. [method details](https://arxiv.org/pdf/1906.06423.pdf): use a larger size for the crop of the input image to avoid taking into account only details. Quite effective
    - Uses a 2x bigger size for prediction than for training. To compensate for size difference, add a layer with parametric Fréchet model after max-pooling layer. Ineffective?
    - +3% accuracy on ImageNet
- [EfficientNetV2](https://paperswithcode.com/paper/efficientnetv2-smaller-models-and-faster)
    - Change the architecture of EfficientNet to have something lighter with less parameters which makes training much faster
    - During training, use “progressive learning” which consists in gradually increasing the size of the inputs as the epochs progress, while introducing more data augmentation=”regularizarion” (rotations for example) to avoid the overfitting
    - +2% accuracy on ImageNet but no improvement for transfer learning compared to B6 if we keep model <100M...
- EfficientNetL2 ➡️ **too large for Basegun** (several hundred million parameters, we want several tens max since we need to be able to run on CPU)

# ML Techniques

### Overcome label noise

- [Image classification with deep learning in the presence of noisy labels: A survey](https://sci-hub.hkvisa.net/https://doi.org/10.1016/j.knosys.2021.106771) → only when about 50% noisy data
- [Article medium on classification of noisy label data](https://medium.com/swlh/a-survey-of-image-classification-with-deep-learning-in-the-presence-of-noisy-labels-570d9a44dd40)
- Curriculum learning: start from easy to more complex examples
- Use 2 types of classifiers
➡️ Currently not explored for Basegun, we manually labeled all data

### Improve the reliability of confidence score
The output of a classification model applied on a image is a array size `number of classes` which contains for each class the probability that this image is of this class. For instance if we have 5 classes, the output `[0.1, 0.2, 0.5, 0.05, 0.15]` means that the algorithm thinks:
- there is 10% chance this image is of class 1
- there is 20% chance this image is of class 2
- etc.

Consequently, we consider the image of probably of class 3, since it's the class with highest confidence score.
However, reseach showed that usually the confidence scores of deep neural networks are deceiptful : it's not because a score is of 0.5 that it means that 50% of the time the algorithm would be correct for that image.
Therefore there is a technique called **callibration** which aims at correcting these scores so that they are more aligned with the statistics they are supposed to represent.
- [Base paper](https://arxiv.org/pdf/1706.04599.pdf)
- [Improvement paper 1](https://arxiv.org/abs/2002.09437)
- [Improvement paper 2](https://arxiv.org/abs/2106.07998)
➡️ When [trying calibration techniques](https://github.com/datalab-mi/Basegun-ml/blob/master/classification/notebooks/calibration.ipynb), results seemed to show that our network was already well-callibrated. It's surprising but we could not detect errors in our code.

### Improve prediction time

- Use ONNX format
➡️ [Tested on training VM](https://github.com/datalab-mi/Basegun-ml/blob/master/classification/notebooks/compare_pth_onnx.ipynb), less performant than using original .pth. **TODO : try on inference VM where maybe it could be better**

### Continue learning after training

- [Class-incremental learning: survey and performance evaluation](https://www.researchgate.net/profile/Xialei-Liu/publication/344971212_Class-incremental_learning_survey_and_performance_evaluation/links/5f9fdd6692851c14bcfc6dfe/Class-incremental-learning-survey-and-performance-evaluation.pdf)
➡️ Not explored yet. We thought of using inputs from users of Basegun app, where they can vote when they think the prediction result is right, but after analyzing their votes we saw that **the user inputs often contain mistakes -> fireams identification need too much knowledge so we need to double-check new images for dataset by experts**.