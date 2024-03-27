The model/model_training.py is designed for training a deep learning model to detect deepfakes, leveraging TensorFlow and EfficientNet architectures. It follows a structured approach to load configuration settings, prepare the dataset, build the model, and conduct training with validation. 

Key Functionalities:
- **Configurable Model Selection**: Supports various EfficientNet variants (B0 to B7) for the backbone architecture.
- **Data Loading and Augmentation**: Loads real and fake data from specified directories, with optional data augmentation to enhance model robustness.
- **Model Regularization**: Applies L1 or L2 regularization based on configuration to mitigate overfitting.
- **Training and Validation**: Splits the dataset into training and validation sets, trains the model, and evaluates performance.
- **Plotting and Logging**: Offers detailed logging and plotting capabilities to visualize training progress and results.

### Configuration File Parameters:

The script relies on a JSON configuration file containing the following parameters:

- **`efficientnet_variant`**: Specifies the EfficientNet variant to use (e.g., "b0", "b1", etc.).
- **`data_dir`**: Directory containing the dataset, with subdirectories for "REAL" and "FAKE" data.
- **`real_limit`**: Maximum number of real samples to load.
- **`fake_limit_scale`**: Scaling factor to determine the number of fake samples relative to real samples.
- **`data_augmentation`**: 
  - **`flag`**: Boolean indicating whether to perform data augmentation.
  - **`ratio`**: Ratio of augmented data to original data.
- **`partition`**:
  - **`flag`**: Boolean indicating whether to partition the dataset.
  - **`n`**: Total number of partitions.
  - **`p`**: The partition index to use for the current run.
  - **`real_limit_scale`**, **`fake_to_real_ratio`**, **`format`**: Parameters controlling the partitioning and data balance.
- **`val_split`**: Fraction of data to be used for validation.
- **`model`**:
  - **`regularization`**: 
    - **`flag`**: Boolean indicating whether to apply regularization.
    - **`type`**: "l1" or "l2".
    - **`l2_lambda`**: Regularization coefficient.
- **`gpu_mem`**: GPU memory limit in GB.
- **`plot`**:
  - **`flag`**: Boolean indicating whether to generate plots.
  - **`output_dir`**: Directory to save plots.
  - **`types`**: List of plot types (e.g., "loss", "accuracy").
  - **`title`**: Plot title prefix.
  - **`new_folder_flag`**: Boolean indicating whether to create a new folder for plots.

### Example Usage:
```shell
python face_detect_train.py config/model_training/config.json logs/model_training
```
## Example Configuration JSON
```json
{
  "efficientnet_variant": "b3",
  "data_dir": "path/to/your/dataset",
  "data_augmentation": {
    "flag": true,
    "ratio": 0.3
  },
  "real_limit": 500,
  "fake_limit_scale": 2.0,
  "partition": {
    "flag": true,
    "n": 5,
    "p": 2,
    "real_limit_scale": 1,
    "fake_to_real_ratio": 1.5,
    "format": "png"
  },
  "gpu_mem": 16,
  "val_split": 0.25,
  "model": {
    "epochs": 20,
    "batch_size": 16,
    "learning_rate": 0.0001,
    "decay": 0.8,
    "optimizer": "sgd",
    "loss": "binary_crossentropy",
    "metrics": ["accuracy"],
    "output_path": "models/deepfake_detection_model.h5",
    "regularization": {
      "flag": true,
      "type": "l2",
      "l2_lambda": 0.0001
    }
  },
  "plot": {
    "flag": true,
    "output_dir": "training_plots",
    "new_folder_flag": false,
    "types": ["loss", "accuracy", "roc_curve"],
    "title": "Model Training Results"
  }
}
```

This command specifies the path to the configuration file and the directory for logs. Additional arguments can include the name for a specific log file.

