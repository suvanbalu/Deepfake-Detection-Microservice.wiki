# Face Extraction

The Python script, located at `preprocessing/face_extract.py`, is designed for extracting faces from videos and images using deep learning-based face detection methods. It supports both MTCNN (Multi-task Cascaded Convolutional Networks) and SSD (Single Shot MultiBox Detector) models for face detection. The script can process both video and image media types, offering the flexibility to extract frames uniformly or at random from videos before detecting and extracting faces. Extracted faces can be resized and saved in specified output directories, potentially organized into subdirectories based on metadata labels (e.g., REAL or FAKE).

Key functionalities include:
- Loading configuration from a JSON file.
- Setting up logging for tracking the process.
- Extracting frames from videos uniformly or randomly.
- Detecting faces using either MTCNN or SSD models.
- Resizing and saving extracted faces.
- Organizing output into directories based on media labels.

## Configuration File Parameters

The script operates based on a configuration file specified by the user. This JSON configuration file should contain the following key parameters:

- **`dataset_dir`**: Array of paths to directories containing the datasets. Each path is treated as a source of videos or images for processing.
- **`output_dir`**: Array of output directory paths corresponding to each `dataset_dir`, where the extracted faces will be saved. If only one output directory is specified, it will be used for all datasets.
- **`media_type`**: Specifies the type of media to process, either "video" or "image".
- **`meta_flag`**: Boolean flag indicating whether to organize output based on metadata labels (e.g., REAL or FAKE). If true, expects metadata to organize output into subdirectories.
- **`metadata_type`**: Specifies the type of metadata, guiding how to interpret and use it for organizing output directories.
- **`extract_method`**: For videos, defines the method of frame extraction: "uniform" for evenly spaced frames or "random" for a specified number of frames selected at random.
- **`interval_seconds`**: For the "uniform" method, specifies the interval in seconds between frames to extract.
- **`num_frames_to_select`**: For the "random" method, the number of frames to randomly select from the video.
- **`face_detection`**: A sub-object containing:
    - **`method`**: The face detection method, either "MTCNN" or "SSD".
    - **`margin`**: The margin to add around detected faces before extraction, to ensure the entire face is captured.
- **`resize`**: Specifies the size to which extracted faces should be resized. If set to 0, faces are saved in their original size.

### Example Usage:
```shell
python preprocesssing/face_extract.py config/face_extraction/config.json
```

## Example Configuration JSON

```json
{
  "dataset_dir": ["path/to/dataset1", "path/to/dataset2"],
  "output_dir": ["path/to/output1", "path/to/output2"],
  "media_type": "video",
  "meta_flag": true,
  "metadata_type": "simple",
  "extract_method": "uniform",
  "interval_seconds": 5,
  "num_frames_to_select": 10,
  "face_detection": {
    "method": "MTCNN",
    "margin": 10
  },
  "resize": 224
}
```

This configuration dictates how the script processes media, including where it looks for data, how it extracts frames or faces, and where it saves the results. By modifying these parameters, users can customize the face extraction process to suit their specific requirements for deepfake detection or any other application necessitating face extraction from multimedia content.

---
# Utils
The Python code, located at `preprocessing/utils.py` includes two functions, `load_metadata` and `convert_json_csv`, aimed at loading and converting multimedia metadata. These functions facilitate handling metadata in either JSON or CSV formats, commonly used in datasets for machine learning and data processing tasks, especially in the context of video and image analysis.

## `load_metadata(metadata_dir, metadata_type="json")`

This function loads metadata from a specified directory (`metadata_dir`) and returns it in the form of a Python dictionary. It supports both JSON and CSV formats, which can be specified using the `metadata_type` parameter.

### Parameters:
- **`metadata_dir`** (str): The directory path where the metadata file (`metadata.json` or `metadata.csv`) is located.
- **`metadata_type`** (str, optional): The format of the metadata file. It can be either `"json"` or `"csv"`. The default value is `"json"`.

### Returns:
- **dict**: A dictionary where each key-value pair corresponds to a filename and its associated label. For JSON files, labels are extracted directly from the `"label"` field within each item.

### Example Usage:
```python
metadata = load_metadata('/path/to/directory', metadata_type='csv')
```

## `convert_json_csv(metadata_path)`

This function converts a metadata file from JSON format to a Pandas DataFrame, structured in a way that is equivalent to a CSV. This can be particularly useful for analysis and manipulation using Pandas' extensive set of data processing features.

### Parameters:
- **`metadata_path`** (str): The file path of the metadata JSON file to be converted.

### Returns:
- **Pandas DataFrame**: A DataFrame where each row corresponds to a record in the original JSON file. The DataFrame has columns for filenames and their respective labels, along with any other data that was present in the JSON structure.

### Example Usage:
```python
df = convert_json_csv('/path/to/metadata.json')
```

