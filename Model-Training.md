# Training at Once
The model/model_training.py is designed for training a deep learning model to detect deepfakes, leveraging TensorFlow and EfficientNet architectures. It follows a structured approach to load configuration settings, prepare the dataset, build the model, and conduct training with validation. 

## Main Functionalities:
- **Configurable Model Selection**: Supports various EfficientNet variants (B0 to B7) for the backbone architecture.
- **Data Loading and Augmentation**: Loads real and fake data from specified directories, with optional data augmentation to enhance model robustness.
- **Model Regularization**: Applies L1 or L2 regularization based on configuration to mitigate overfitting.
- **Training and Validation**: Splits the dataset into training and validation sets, trains the model, and evaluates performance.
- **Plotting and Logging**: Offers detailed logging and plotting capabilities to visualize training progress and results.

## Configuration File Parameters:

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

## Example Usage:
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

---
# Hyperparameter Tuning

The `model/hyperparameter_tuning.py` script is designed to automate the process of hyperparameter tuning for a deep learning model, specifically aimed at optimizing the training of a TensorFlow model. This script systematically explores combinations of various hyperparameters, including learning rate, batch size, regularization settings, and optimizer choice, to identify the configuration that yields the best performance metrics. 

The script leverages Python's `subprocess` module to run a separate training script (`training/model_training.py`) for each hyperparameter combination, facilitating parallel or sequential execution of training jobs without modifying the core training logic. It employs temporary files to pass different configurations to the training script, ensuring that each training run is executed with a unique set of hyperparameters.

### Key Features:
- **Dynamic Hyperparameter Combination Generation**: Utilizes `itertools.product` to create every possible combination of provided hyperparameter values, such as learning rates, batch sizes, regularization parameters, and optimizers.
- **Automated Training Execution**: For each hyperparameter combination, it dynamically generates a configuration JSON, runs the specified training script with this configuration, and logs the process.
- **Resource Cleanup**: Ensures that temporary files are deleted after use and clears TensorFlow's session to free up resources.
- **Error Handling and Logging**: Captures and logs any errors encountered during the training of a particular hyperparameter set, aiding in debugging and optimization.

### Workflow:
1. **Hyperparameter Definition**: Defines lists of values for learning rates, batch sizes, regularization settings (including type and lambda value), and optimizers.
2. **Combination Generation**: Creates a list of all possible hyperparameter combinations.
3. **Configuration and Training**: Iterates over each combination, generating a custom configuration file and invoking the training script with subprocesses.
4. **Logging and Cleanup**: Logs the outcome of each training run, handles any exceptions, and ensures clean-up of temporary resources.

### Example Usage:
This script is typically executed directly from the command line or integrated into a larger machine learning pipeline. It's designed to run without manual intervention, although the user must ensure that the referenced training script (`training/model_training.py`) is correctly implemented and capable of accepting the generated JSON configurations.

The hyperparameter tuning process is critical in the development of high-performing machine learning models, as it allows for the systematic exploration of the hyperparameter space. This script facilitates such exploration by abstracting the complexity of managing multiple training runs, making it an essential tool for deep learning practitioners aiming to optimize their models' performance.