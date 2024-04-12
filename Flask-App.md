# Deepfake Detection API

The `app.py` Flask application offers a sophisticated solution for identifying deepfake content within both video and image files. Leveraging a pre-trained deep learning model, this API supports robust detection mechanisms accessible via HTTP POST requests:

## Running without docker
```cmd
pip install -r requirements.txt
python app.py
```

## API Endpoints

### 1. Deepfake Detection in Videos

- **Endpoint**: `/detect_deepfake_video`
- **Method**: POST
- **Description**: This endpoint allows users to upload a video file for deepfake detection. The application extracts a specified number of frames, detects faces using either MTCNN or SSD methods, preprocesses them, and then predicts the likelihood of each being a deepfake.
- **Request Parameters**:
  - **video** (file): The video file to be analyzed.
  - **num_frames** (form-data, optional): The number of frames to extract for analysis. Default is 3.
  - **face_detection_method** (form-data, optional): The method for face detection (`MTCNN` or `SSD`). Default is `MTCNN`.
- **Response**: A JSON object containing the predictions for each detected face, including whether it's real or fake and the associated probability scores.

### 2. Deepfake Detection in Images

- **Endpoint**: `/detect_deepfake_image`
- **Method**: POST
- **Description**: Users can upload an image file for deepfake detection. The application can optionally detect faces before predicting, using the specified face detection method, and returns the prediction result for the image or detected face.
- **Request Parameters**:
  - **image** (file): The image file to be analyzed.
  - **face_detection** (form-data, optional): Indicates whether face detection should be performed (`1` for yes, `0` for no). Default is `1`.
  - **face_detection_method** (form-data, optional): The method for face detection (`MTCNN` or `SSD`). Default is `MTCNN`.
- **Response**: A JSON object containing the predictions, with the prediction result and the probability score for the image or each detected face. It also includes the face detection method used.

## General Information

- **Response Format**: All responses are returned as JSON objects.
- **Error Handling**: In case of an error (e.g., no file provided, file not found, no face detected), the API responds with an appropriate error message and a 400 or 404 status code.

## Sample cURL Requests

### Detect Deepfake in Video

```bash
curl -X POST \
  http://localhost:8080/detect_deepfake_video \
  -F 'video=@/path/to/video.mp4' \
  -F 'num_frames=5' \
  -F 'face_detection_method=MTCNN'
```

### Detect Deepfake in Image

```bash
curl -X POST \
  http://localhost:8080/detect_deepfake_image \
  -F 'image=@/path/to/image.jpg' \
  -F 'face_detection=1' \
  -F 'face_detection_method=SSD'
```

## Testing the API

A Postman collection for testing the API endpoints is available [Here](https://github.com/suvanbalu/Deepfake-Detection-Microservice/blob/main/postman-collection.json). This collection provides pre-configured requests for both endpoints, making it easier to explore the API's functionality.
