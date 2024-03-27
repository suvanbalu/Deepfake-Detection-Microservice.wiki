# Description of the `app.py`:

`app.py` Flask application is designed to detect deepfakes in both videos and images using a pre-trained deep learning model. It supports two primary functionalities accessible via HTTP POST requests:

1. **Deepfake Detection in Videos (`/detect_deepfake_video`)**:
   - Users can upload a video file to this endpoint.
   - The video is temporarily saved, and a specified number of frames are randomly selected.
   - Faces are extracted from these frames using the MTCNN detector, preprocessed, and passed to the deep learning model for prediction.
   - The application then interprets the model's predictions, deletes the temporary video file, and responds with the prediction results (real or fake) along with the associated probabilities.

2. **Deepfake Detection in Images (`/detect_deepfake_image`)**:
   - Users can upload an image file to this endpoint.
   - The image is temporarily saved, and an option is provided to detect faces using MTCNN before prediction.
   - The selected area (whole image or detected face) is preprocessed and evaluated by the model.
   - Similar to video processing, the application responds with the model's prediction and probability, then deletes the temporary image file.

The application uses CORS (Cross-Origin Resource Sharing) to allow requests from web applications hosted on different origins, enhancing its compatibility with web-based clients.

## Sample Postman Collection
Our Postman collection to test the service can be found [Here](https://github.com/suvanbalu/Deepfake-Detection-Microservice/blob/main/postman-collection.json)
## Additional Details:
- **Model Loading**: At startup, the application loads a TensorFlow Keras model from a specified path. This model is used for all incoming prediction requests.
- **Frame Extraction and Face Detection**: For video analysis, frames are randomly selected and processed to detect faces. This step aims to reduce computational load and focus the model's attention on relevant portions of the video.
- **Preprocessing**: Both for videos and images, preprocessing conforms to the requirements of the loaded EfficientNet model, including resizing and normalization.
- **Prediction**: The core functionality where the preprocessed inputs are fed into the model to determine the likelihood of being a deepfake.
- **Response**: For both endpoints, the application constructs a JSON response containing the prediction ("Real" or "Fake") and the probability score, providing clients with both a binary decision and a measure of confidence.

This application serves as a practical tool for automatically detecting deepfake content, offering an accessible API for integrating deepfake detection capabilities into various digital platforms.