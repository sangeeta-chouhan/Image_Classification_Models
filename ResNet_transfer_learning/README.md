# Fruit Classification Using ResNet Transfer Learning

## Project Overview

This project implements a fruit classification system using transfer learning with ResNet. A pretrained ResNet model was fine-tuned on a custom fruits dataset to classify different fruit categories.

## Features

* Transfer learning using ResNet
* Image classification on multiple fruit classes
* Model training and validation
* Model checkpoint saving and loading
* Evaluation on test dataset and valid dataset
* Single image prediction
* Performance analysis using validation and test data
* and also visualizing the images using matplotlib

## Technologies Used

* Python
* PyTorch
* Torchvision
* NumPy
* Matplotlib
* PIL
* os

## Workflow

1. Loaded a pretrained ResNet model.
2. Replaced the final classification layer to match the number of fruit classes.
3. Trained the model on the training dataset.
4. Evaluated performance on the validation dataset.
5. Saved the trained model weights.
6. Loaded the saved model for inference.
7. Performed predictions on:

   * Test dataset
   * Validation dataset
   * New unseen images

## Results

The model successfully learned fruit features through transfer learning and achieved accurate predictions on unseen images.

## Future Improvements

* Data augmentation
* Hyperparameter tuning
* Deploy using Gradio
* Export model for web applications

## Author

Sangeeta Chouhan
