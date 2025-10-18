# Car Model Classification Notebook

This notebook demonstrates a complete workflow for classifying car models from images. The process involves:

1.  **Setting up the environment:** Installing necessary libraries and importing required modules.
2.  **Data Loading and Preparation:** Loading car image data from a CSV file, checking for missing values, and downloading the images.
3.  **YOLO Detection and Cropping:** Using a pre-trained YOLOv8 model to detect cars in images and cropping the detected car.
4.  **Dataset Creation:** Organizing the downloaded and cropped images into a dataset suitable for training, including handling image rotations and splitting data into training and validation sets.
5.  **Model Definition and Training:** Defining a ResNet50 model, adapting it for the classification task, and training it with a hyperparameter search.
6.  **Inference and Evaluation:** Using the trained model to predict car models on a test set and evaluating the model's performance using metrics like F1-score and accuracy.

## Data

The notebook assumes the car image data is provided in a CSV file with columns including `url`, `model`, and `rot_deg`. The notebook downloads images from the provided URLs.

## Usage

1.  Run the cells sequentially to set up the environment, load and prepare data, perform object detection and cropping, create the dataset, train the model, and evaluate its performance.
2.  Modify the `input_file` variable to point to your CSV data file.
3.  Adjust hyperparameters for training in the grid search section as needed.
4.  The trained model is saved as `mark_car_classifier.pth`.

## Model

The notebook uses a fine-tuned ResNet50 model for car model classification. The model is trained on the prepared dataset.

## Evaluation

The model's performance is evaluated using weighted F1-score and accuracy on a test set.
