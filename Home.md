Welcome to the Basegun-ml wiki!  
Basegun-ml repo contains all research code based on Machine Learning (ML) used in [Basegun app](https://github.com/datalab-mi/Basegun), a tool for helping at the identification and legal categorization of firearms in France.

# Classification

## General explanations
### What is an image classification algorithm ?
The type of algorithm used in Basegun aims at assigning a category, called **label** or **class**, to **any image it sees**. This category can only be **one in a pre-defined list**, it cannot think of any class outside this scope.

In Basegun's case, it categorizes an image in a list of families representing (generally) firearm mechanismes. This classification is based on descriptive, objective criteria which are independant from legal classification. For more info on this point check the Dataset section.

ℹ️ Due to the way it works, the algorithm will try to **find the fittest firearm for any image**. Even a cat image will be categorized as a kind of firearm ! This is a technical choice we made to have better performance for distinguishing firearms.

This type of algorithm is called [Supervised classification](https://huggingface.co/tasks/image-classification) for Computer Vision (= for images/videos).

### Confidence score
The output of a classification model applied to a image is a array size `number of classes` which contains for each class the probability that this image is of this class = the **confidence score**. For instance if we have 5 classes, the output [0.1, 0.2, 0.5, 0.05, 0.15] means that the algorithm thinks:
* there is 10% chance this image is of class 1
* there is 20% chance this image is of class 2
* etc.
Consequently, in this example we consider the image of probably of class 3, since it's the class with highest confidence score.

In Basegun app, in order to deliver an information easily understandable by the user, we **only return the name and confidence score of the class with the highest score**.

### Dataset
The dataset is the collection of images used to train the algorithm. Indeed, since we use a supervised type of algorithm, we need to "teach" our algorithm how to recognize the images. For that purpose, we feed it a large (tens of thousands) number of pairs (image, label) where the label is the real class of the image. After this training we hope that for new images where we don't know the class, the algorithm will be able to guess it on its own.
[[More details about the dataset for classification | Classification-dataset]]

## Our works
* [[General research on image classification | Classification-research]]
* [[Trainings of March 2022 on Dataset v0 | Classification-training-v0]]
* [[Trainings of March 2023 on Dataset v1 | Classification-training-v1]]
* [[Trainings of January 2024 on Dataset v1 | Classification-training-v2]]

# Measure of firearm's length
Previous work available [here](https://github.com/datalab-mi/Basegun-measure)

## Why Measure Firearm Length?
Measuring the **overall length** of a firearm or its **barrel length** is crucial for its **legal classification**. In fact, in France, the classification of **long guns** is dependent on these lengths.

*For example, a long gun with a shorter barrel is easier to conceal and thus poses greater risks. Consequently, it will be assigned a higher legal class compared to a similar firearm with a longer barrel.*

## Different Ways to Measure Length Using Computer Vision 
Measuring length from images or videos is a common task in computer vision. We have studied several computer vision techniques to determine the best solution for the use-case. Some methods require a reference object to determine the actual length, while others do not.

In the case of measurement using a reference object, here is the primary strategy:
- Measure the reference object and the target object in the image in pixels.
- Using the known length of the reference object, determine a length factor in px/cm.
- Calculate the target length using the measurement in pixels and the length factor.

### Measurement Without Reference: Augmented Reality
One approach to measuring actual lengths in an application without a reference object is the use of augmented reality algorithms. This allows you to measure distances in your environment from your phone, in real time.

| **Advantages**  |**Drawbacks**   |
|---|---|
|  Precision of the measurement (Dependent on the user) | CPU usage, battery drain  |
| No need for a reference object   | User experience  |
|   | Hardware compatibility  |

**Useful Links**
- AR Apps: [WebXR-Measure](https://github.com/woll-an/WebXR-Measure), [Sizer](https://github.com/rtkCode/Sizer)
- Tutorial: [AR Measurement Application Development](https://mobidev.biz/blog/ar-measurement-application-development)
- How Does It Work? [AR Ruler App Review](https://medium.com/@stephanie.henry412/ar-ruler-app-review-45ff2799acaf), [How to Use Google Measure on Android](https://www.lifewire.com/how-to-use-google-measure-on-android-4771692)


### Measurement Without Reference: Using Focal Length
Another method for measuring actual lengths in an application without a reference object involves using the focal length and other parameters. This approach determines the real size of an object by proportionality, based on the following elements:

- Focal length -> Photo metadata (depends on the phone model)
- Sensor size -> Photo metadata
- Object distance from the camera -> LiDAR or MIDaS depth estimation algorithm
- Weapon size in pixels

|  Advantages  | Drawbacks  |
|---|---|
|  User experience (only a single photo is necessary) | Availability of metadata  |
| No need for a reference object  |  Availability of LiDAR |
|   |  Limited precision of depth estimation algorithms |

**Useful Links**
- [Theory](https://photo.stackexchange.com/questions/130532/calculating-the-size-of-an-object-from-a-single-image-given-the-distance-from-t)
- [Determining Sensor Size](https://photo.stackexchange.com/questions/80249/how-to-determine-film-size-from-smartphone-image-exif-data)
- [Depth Estimation](https://paperswithcode.com/task/depth-estimation)
- [LiDAR](https://blog.fenstermaker.com/what-cell-phones-have-lidar/)

### Measurement with a Reference: Segmentation
Segmentation involves determining whether each pixel in an image belongs to the object of interest. The result is a cutout of the weapon. 
It's possible to use SOD algorithms that segment the object in the foreground, which requires no specific training, or algorithms to be retrained for our use case, such as YOLOv8.

| Advantages  | Drawbacks  |
|---|---|
| Precision of the algorithm  |  Use of computational resources |
| No need for training with some models (SOD, SAM)  |  GPU may be necessary for training |

**Segmentation Models**
- [SOD-CNNs-based-code-summary](https://github.com/jiwei0921/SOD-CNNs-based-code-summary-)
- [UDASOD-UPL](https://github.com/Kinpzz/UDASOD-UPL)
- [PoolNet](https://github.com/backseason/PoolNet)
- [Image Background Remove Tool](https://github.com/OPHoperHPO/image-background-remove-tool)
- [TRACER](https://github.com/Karel911/TRACER)

### Measurement with a Reference: Object and Keypoint Detection
Object detection involves detecting the presence of an object in an image. The process is generally divided into two stages: 
- Determination of the object's potential locations, which are represented using bounding boxes, 
- Identification of the class of the object identified. 

This method can be complemented by keypoint detection, which involves detecting the object's points of interest in the image. For example, the eyes in the case of face detection.

|  Advantages | Drawbacks  |
|---|---|
| Inference time on CPU compatible with use case  |  Bounding box and keypoint precision |
|  Good performance for object detection | Transfer learning mandatory to specialize the models on the use-case  |

**Useful Links**
- [Benchmark](https://paperswithcode.com/sota/keypoint-detection-on-coco-test-dev)
- Tutorials 
    - [Custom Keypoint Detection](https://github.com/prabhakar-sivanesan/Custom-keypoint-detection), 
    - [Train YOLOv8 Pose Keypoint Detection Model on Your Own Data](https://www.trainyolo.com/blog/train-yolov8-pose-keypoint-detection-model-on-your-own-data),  
    - [YouTube Tutorial](https://www.youtube.com/watch?v=gA5N54IO1ko), 
    - [How to Train a Custom Keypoint Detection Model with PyTorch](https://medium.com/@alexppppp/how-to-train-a-custom-keypoint-detection-model-with-pytorch-d9af90e111da), 
    - [Human Pose Estimation Using Keypoint RCNN in PyTorch](https://learnopencv.com/human-pose-estimation-using-keypoint-rcnn-in-pytorch/)

### Measurement with a Reference: Computer Vision
To measure a distance in pixels on an image or detect an object, you don't necessarily need to use resource-intensive deep learning methods, as computer vision methods exist for shape recognition or contour detection.
Once the object has been detected, it's simply a matter of calculating the distance based on the position of its extremities.

|  Advantages |  Drawbacks |
|---|---|
| Inference time on CPU compatible with use case  | Precision of the algorithms  |
| Simplicity of treatments  |  Precision highly dependent on background |

**Useful Links**
- Haar Cascade
    - [OpenCV Haar Cascades](https://pyimagesearch.com/2021/04/12/opencv-haar-cascades/)
    - [OpenCV Gun Detection](https://github.com/Saksham00799/opencv-gun-detection/tree/master)
- Contour Detection 
    - [Contour Detection Using OpenCV](https://learnopencv.com/contour-detection-using-opencv-python-c/)
    - [Object Size](https://github.com/snsharma1311/object-size)

**The selected method to address the use case of measuring firearm length is keypoint detection.**

## Our works
* [[General research on keypoint detection | Keypoint-Detection-research]]
* [[General research on card detection | Card-Detection-research]]
* [[Trainings of keypoint detection | Keypoint-Detection-Training]]
* [[Trainings of Oriented Bounding Box | OBB-Training]]
