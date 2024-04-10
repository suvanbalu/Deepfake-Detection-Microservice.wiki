# Deepfake Detection API

The `app.py` Flask application offers a sophisticated solution for identifying deepfake content within both video and image files. Leveraging a pre-trained deep learning model, this API supports robust detection mechanisms accessible via HTTP POST requests:

## Features

1. **Deepfake Detection in Videos (`/detect_deepfake_video`)**:
   - Users upload a video file for analysis.
   - The application selects a specified number of frames at random for examination.
   - It incorporates an improved face detection mechanism with the option to use either MTCNN or SSD models, enhancing the versatility and accuracy of face extraction from video frames.
   - These faces are then preprocessed according to the EfficientNet model requirements and analyzed to predict the likelihood of deepfake content.
   - The service concludes by offering a JSON response that details the predictions for each detected face, including the decision (real or fake) and associated confidence scores, after which the temporary video file is deleted.

2. **Deepfake Detection in Images (`/detect_deepfake_image`)**:
   - Users submit an image file for detection purposes.
   - The image undergoes temporary storage with an optional face detection step, where users can choose between MTCNN or SSD methods for face extraction.
   - The specified region (the whole image or the detected face) is then preprocessed and evaluated by the model.
   - The prediction output mirrors that of video processing, providing a prediction alongside probability scores, before the temporary image file is removed.

## Additional Features

- **Improved Face Detection**: The application now supports SSD (Single Shot MultiBox Detector) in addition to MTCNN for face detection, offering users a choice based on their preference for speed or accuracy.
- **Model Loading and Efficiency**: At launch, the API loads a TensorFlow Keras model from a defined path for subsequent predictions, ensuring quick and efficient processing.
- **Flexible Face Detection Options**: For both videos and images, the API allows choosing between MTCNN and SSD models for face detection, accommodating various use cases and performance considerations.
- **Preprocessing and Prediction**: Adhering to the EfficientNet model's preprocessing standards, the application ensures optimal input quality for predictions, maintaining its core functionality in determining the presence of deepfake content.
- **CORS Support**: Enhanced with CORS (Cross-Origin Resource Sharing), the API ensures compatibility with web-based clients from different origins, facilitating broader application use.

## Testing with Postman
A Postman collection to explore the API's functionality is available [Here](https://github.com/suvanbalu/Deepfake-Detection-Microservice/blob/main/postman-collection.json).

This application stands as a valuable tool for the automatic detection of deepfake media, providing an accessible and efficient API for integrating deepfake detection into diverse digital environments.
