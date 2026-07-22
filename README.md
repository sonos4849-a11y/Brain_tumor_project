# Brain_tumor_project
I have done a Brain tumor project to determine wether tumor is present or not

## Executive Summary: Brain Tumor Classification Project

This project aimed to develop and evaluate a deep learning model for the binary classification of brain MRI images to detect the presence or absence of a tumor. The following steps were undertaken:

1.  **Data Loading and Preparation**: MRI images were uploaded, unzipped, and organized into 'no' and 'yes' classes representing the absence and presence of a tumor, respectively. The dataset contained 253 images.
2.  **Image Data Augmentation**: `ImageDataGenerator` from Keras was utilized to perform real-time data augmentation, including rescaling, shearing, zooming, and horizontal flipping for the training set. Both training and test data were rescaled to ensure pixel values were between 0 and 1. Images were resized to `224x224` pixels.
3.  **Model Architecture**: A transfer learning approach was employed using `MobileNetV2`, pre-trained on ImageNet, as the base model. The `include_top` parameter was set to `False` to remove the original classification head.
4.  **Custom Classification Head**: A custom classification head was added on top of the MobileNetV2 base model. This head consists of:
    *   A `GlobalAveragePooling2D` layer to reduce dimensionality.
    *   A `Dense` layer with 128 units and `relu` activation.
    *   A `Dropout` layer with a rate of 0.5 for regularization.
    *   A final `Dense` layer with 1 unit and `sigmoid` activation for binary classification.
5.  **Model Compilation**: The model was compiled using the `adam` optimizer, `binary_crossentropy` as the loss function (appropriate for binary classification), and `accuracy` as the evaluation metric.
6.  **Model Training**: The model was trained for 10 epochs using the augmented training data and validated against the test data. The training history shows fluctuating validation accuracy and loss, suggesting potential for further optimization.
7.  **Model Evaluation**: After training, the model achieved a test accuracy of approximately **85.38%** with a test loss of 1.2782.
8.  **Prediction and Visualization**: The model's predictions were demonstrated on individual images, correctly identifying the presence or absence of a tumor with a visual indication on the plotted image.
