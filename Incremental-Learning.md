# Training Incrementally

The Python script, `training/incremental_training.py`, is designed for performing incremental training of deep learning models using TensorFlow. It focuses on updating a previously trained model with new data or further tuning the model on the same dataset to improve performance. This approach is particularly useful in scenarios where new data becomes available after the initial training phase or when fine-tuning a model to specialize on more specific tasks.

## Key Functionalities :
- **Loading Configuration**: Utilizes a JSON configuration file to specify training parameters and data paths.
- **Data Preparation**: Loads and optionally partitions the dataset for training, supporting data augmentation to increase the diversity of the training set.
- **Model Loading and Freezing**: Loads a pre-trained model and freezes the base layers except for a specified number of top layers, making only the unfrozen layers trainable.
- **Model Compilation and Training**: Compiles the model with specified loss functions, optimizers, and metrics, and then trains it using the prepared dataset.
- **Results Plotting and Logging**: Generates plots for training metrics such as loss and accuracy, and logs the training process details.

## Configuration File Parameters:

The script operates based on settings defined in a JSON configuration file. Here is a documentation of expected parameters within this configuration file:

- **`model_path`**: Path to the pre-trained model to be incrementally trained.
- **`data_dir`**: Directory containing the dataset, with subdirectories for "REAL" and "FAKE" data indicating the binary classification labels.
- **`real_limit`**: Maximum number of real samples to use for training. A value of `-1` indicates no limit.
- **`fake_limit_scale`**: Multiplier to apply to the number of real samples to determine the number of fake samples to include in training.
- **`resize`** (optional): Target size to which all images are resized before training. Defaults to 224 if not specified.
- **`gpu_mem`** (optional): Amount of GPU memory to allocate for training. Defaults to 14GB if not specified.
- **`data_augmentation`**: 
  - **`flag`**: Boolean indicating whether data augmentation should be applied.
  - **`ratio`**: Augmentation ratio specifying how much augmented data to add to the dataset.
- **`partition`**:
  - **`flag`**: Boolean indicating whether to partition the dataset for training.
  - **`n`**: Total number of partitions.
  - **`p`**: Index of the partition to use for training.
  - **`real_limit_scale`**: Scaling factor to apply to the limit of real samples when partitioning.
  - **`fake_to_real_ratio`**: Desired ratio of fake to real samples in the partitioned dataset.
  - **`format`**: File format of the images in the dataset (e.g., "jpg", "png").
- **`val_split`**: Fraction of the dataset to reserve for validation during training.
- **`plot`**:
  - **`flag`**: Boolean indicating whether to generate and save training plots.
  - **`output_dir`**: Directory where plots should be saved.
  - **`new_folder_flag`**: Boolean indicating whether to create a new folder for each training run's plots.
  - **`types`**: Types of plots to generate (e.g., "loss", "accuracy").
  - **`title`**: Title prefix for the plots.

## Example Usage:
```shell
python incremental_training.py config/incremental_training/config.json logs/incremental_training
```

## Example Configuration JSON:
```json
{
  "model_path": "pre_trained_model/faces_model.h5",
  "data_dir": "dataset/faces_incremental",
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
  "val_split": 0.2,
  "model": {
    "epochs": 30,
    "batch_size": 32,
    "learning_rate": 0.01,
    "decay": 0.9,
    "optimizer": "adam",
    "loss": "binary_crossentropy",
    "metrics": ["accuracy"],
    "output_path": "./incremental_trained_model/faces_model_updated.h5",
    "regularization": {
      "flag": true,
      "type": "l2",
      "l2_lambda": 0.001
    }
  },
  "plot": {
    "flag": true,
    "output_dir": "plots/incremental_training",
    "new_folder_flag": true,
    "types": ["loss", "accuracy"],
    "title": "Incremental Training Results"
  }
}
```

### Additional Script Features:
- The script includes mechanisms for error handling and logging, ensuring that any issues during training are recorded for troubleshooting.
- It uses a flexible architecture to allow the addition of new data augmentation strategies, partitioning schemes, and plotting types through the configuration file, making it adaptable to a wide range of incremental training scenarios.

This script is a comprehensive tool for incrementally training machine learning models, with a focus on flexibility and configurability to adapt to various datasets and training requirements.

---
# Incremental Train Runner

This Python script,`training/incremental_train_runner.py`, is designed to automate the process of running training jobs for deep learning models across multiple datasets. It dynamically generates configuration files for each dataset and invokes a specified training script for each configuration. This approach is particularly useful when dealing with multiple subsets of data or when aiming to train models incrementally with different parameters.

## Main Components:

### `create_config(data_dir)`
- **Purpose**: Creates a configuration dictionary for training a model based on a specific dataset directory.
- **Parameters**:
  - `data_dir` (str): The directory containing the dataset to be used for training.
- **Returns**: A dictionary object representing the training configuration, which includes paths, data augmentation settings, model training parameters, and plotting options.

### `run_training(training_script, config, log_dir)`
- **Purpose**: Executes the training script for a given configuration and logs the process in a specified directory.
- **Parameters**:
  - `training_script` (str): Path to the Python script that will be executed for training. This script should be capable of reading the configuration file and executing the training process accordingly.
  - `config` (dict): The configuration dictionary generated by `create_config`. This will be dumped into a temporary JSON file that the training script reads.
  - `log_dir` (str): Directory where training logs will be stored. This path is passed to the training script, which should handle logging appropriately.
- **Behavior**: It writes the `config` dictionary to a temporary JSON file, then runs the `training_script` using `subprocess.run`, passing the path to the temporary config file and `log_dir` as arguments. After the script execution, it cleans up by deleting the temporary file.

### Automated Training Execution
The script lists all subdirectories in a specified "dataset" directory and iterates over them. For each subdirectory, it:
1. Generates a configuration dictionary tailored to that particular dataset.
2. Calls `run_training` with the generated configuration, the path to the training script, and the log directory.

This process facilitates batch training sessions across multiple datasets without manual intervention, streamlining experiments and model development.

## Example Usage:
Assuming the presence of multiple datasets organized in subdirectories under "dataset" and a training script `training/incremental_training.py` designed to accept a configuration file and a log directory as arguments, running this script will:
- Automatically detect each dataset.
- Create a custom configuration for each one.
- Execute the training script for each configuration, logging the output to a specified log directory.

This approach is highly beneficial for machine learning practitioners working with varied data sources or conducting extensive experiments to improve model performance across different training conditions.