**As previously explained, there are two ways to determine if a gun is an alarm gun**
- If the gun is one of the 20 models defined as an alarm by French legislation.
- If the gun has the PTB marking.
    ![PTB marking](assets/PTB.png)

Therefore, there will be two different algorithm because the first method uses alphanumeric caracters and the latest consist in detecting graphic marking.

# How to automatically detect if the gun is an alarm gun model

## Using OCR (Optical Caracter Recognition) to read the name of the model and the brand of the gun
The model and brand of a gun are usually written on the weapon. Alarm guns are defined by a list of models according to French legislation. Therefore, the basic idea is to read the markings and engravings on the gun and compare them to the list of alarm gun models.

This method is quite simple but has some drawbacks. The markings may not be very clear, there might be reading errors for some characters, and it may require a close-up image of the markings.

This method requires Optical Character Recognition (OCR) algorithms. There are different types of algorithms:

- The text detection algorithm, which detects zones with text in an image.
- The text recognition algorithm, which recognizes the characters in the text zone.

![OCR explained](image-3.png)

For some use cases, such as document recognition, only the latter algorithm is necessary because the entire image contains text. However, in our use case, we need both.

### OCR models comparison

Different OCR models were tested and compared to select the most suitable one for our use case.

<table>
  <tr>
    <th>Model</th>
    <th>Description</th>
    <th>Task</th>
    <th>Ease of use</th>
    <th>GitHub stars</th>
  </tr>
  <tr>
    <td>Tesseract</td>
    <td>Tesseract is one of the most used OCR packages. Initially developed by HP and Google, it is now open-source.</td>
    <td>OCR</td>
    <td>Easy to use</td>
    <td>57.8k</td>
  </tr>
  <tr>
    <td>EasyOCR</td>
    <td>Easy OCR is an open-source package that allows text detection and recognition in real scenes, available in more than 80 languages.</td>
    <td>Text detection + OCR</td>
    <td>Easy to use</td>
    <td>21.8k</td>
  </tr>
  <tr>
    <td>PaddleOCR</td>
    <td>PaddleOCR is a very complete text recognition package with very good performance in many languages.</td>
    <td>Text detection + OCR</td>
    <td>Moderate</td>
    <td>38.2k</td>
  </tr>
  <tr>
    <td>EAST</td>
    <td>EAST is a fast and robust text detection model for natural scenes.</td>
    <td>Text detection</td>
    <td>-</td>
    <td>-</td>
  </tr>
  <tr>
    <td>DocTR</td>
    <td>DocTR is an open-source package specialized in document text recognition.</td>
    <td>Text detection + OCR</td>
    <td>Easy to use</td>
    <td>3k</td>
  </tr>
</table>

These models were evaluated on a small dataset using the Character Error Rate (CER) metric. The results showed that PaddleOCR was superior in both text detection and recognition, and it was also faster. Therefore, we chose this model for our subsequent work.

### Importance of quality of the image
As previously explained, image quality is crucial for accurately reading text. There are different methods to ensure good image quality before applying OCR algorithms.
![alt text](image-5.png)

The methods of Image Quality Analysis (IQA) are mainly divided into two categories:

- **Reference-based IQA**: This method requires a reference image to measure the quality of the target image. It is particularly used to evaluate the impact of compression on image quality.
- **Reference-free or blind IQA**:** These methods only require the target image to measure its quality. 

This is the approach we will explore, we tested 22 algorithms using the [pyiqa library](https://github.com/chaofengc/IQA-PyTorch/tree/main).
Here are some examples:

- **Brisque:** One of the most widely used blind IQA methods. It provides a global quality score for the image, with a single threshold for arbitration. The score ranges from 0 (very good quality) to 100 (poor quality).
- **CLIP-IQA:** This method is based on a similarity calculation between the target image’s passage through the CLIP model and prompts such as “good photo” or “bad photo.” It can provide a global metric for the photo or more precise metrics for brightness, noise, etc. It also works for more subjective criteria like “scary” or “peaceful.”
- **CNNIQA:** This method use a classic CNN network to determine a quality score for the image that allow it to be faster than the latter techniques.

**After experimenting with a small dataset, we chose to use CNNIQA due to its performance and inference speed.**



# How to automatically recognize PTB marking
**Work in progress**
