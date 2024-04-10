# Deepfake Detection Model Overview

This README outlines the comprehensive approach taken in developing the deepfake detection model used within our application. Our methodology involves a rigorous process, from data preparation and preprocessing to hyperparameter tuning and incremental training.

## Dataset Preparation

The foundation of our model's training involved an extensive dataset split into 6 parts, totaling approximately 60GB of video data. For each video in the dataset, we:

- Extracted 3 frames.
- Utilized the MTCNN algorithm for face extraction due to its high accuracy, ensuring we only focused on relevant data.
- Saved the extracted faces to a directory named `faces{partname}` for organized storage. The extraction process was automated using the `preprocessing/face_extract.py` script.

## Hyperparameter Tuning

To optimize our model's performance, we conducted thorough hyperparameter tuning, identifying the best parameters for our needs. This process was facilitated by the `training/hyperparameter_tuning.py` script, ensuring that we embarked on the training phase with the most effective configuration.

## Data Segregation for Testing

From each `faces{partname}` folder, we moved 20% of the data into a dedicated `test_dataset` folder using `training/test_data_extraction.py'. This segregation was crucial for evaluating the model's performance on unseen data, and maintaining the integrity of our testing process.

## Training Process

The training of the base model was initiated with the data from the first part of our dataset, employing the `training/model_training.py` script. Subsequently, we leveraged the `training/incremental_train_runner.py` script for incremental training with the remaining datasets. This approach allowed us to refine and enhance the model progressively.

### Training Configuration

Below is the configuration file used during the model's training process, specifying details such as the EfficientNet variant, data augmentation policies, and training parameters:

```json
{
  "efficientnet_variant": "b7",
  "data_dir": "dataset/faces00",
  "data_augmentation": {
    "flag": true,
    "ratio": 0.5
  },
  "real_limit": -1,
  "fake_limit_scale": 1.5,
  "partition": {
    "flag": false,
    "n": 1,
    "p": 1,
    "real_limit_scale": -1,
    "fake_to_real_ratio": 1,
    "format": "jpg"
  },
  "gpu_mem": 14,
  "val_split": 0.2,
  "model": {
    "epochs": 30,
    "batch_size": 8,
    "learning_rate": 0.1,
    "decay": 0.9,
    "optimizer": "sgd",
    "loss": "binary_crossentropy",
    "metrics": ["accuracy"],
    "output_path": "./faces_trained_model.h5",
    "regularization": {
      "flag": false,
      "type": "l2",
      "l2_lambda": 0.001
    }
  },
  "plot": {
    "flag": true,
    "output_dir": "plots/final_training",
    "new_folder_flag": true,
    "types": ["loss", "accuracy"],
    "title": "Incremental Training faces00 Results"
  }
}
```

## Model Deployment

The final model is available for download [here](https://drive.google.com/file/d/1IPYlxYqiQ92cgLi7DAdkQUkfecjd8jX6/view?usp=sharing). Please place the downloaded model in the path `models/deepfake_detection_models/faces_trained_model.h5` to ensure the server runs correctly.

## Additional Resources

For further insight into our methodology, proof of concept (PoC) notebooks are available in the `notebooks` folder. These notebooks detail various experiments and findings throughout the development process. Access the notebooks [here](https://github.com/suvanbalu/Deepfake-Detection-Microservice/blob/main/notebooks).

